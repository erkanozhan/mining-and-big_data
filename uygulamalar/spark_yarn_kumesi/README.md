# Uygulama: Spark ve YARN ile Dağıtık Veri Madenciliği

Bu klasör, [**Spark ve YARN ile Dağıtık Veri Madenciliği**](../../spark_ders_notu.md) ders notunun uygulama dosyalarını içerir. Ders notu kavramları, kurulumu ve sonuçların yorumunu anlatır. Buradaki betikler de laboratuvardaki üç makineli Hadoop + Spark kümesinde çalıştırılıp ölçülmüştür.

![Laboratuvar kümesi](../../images/sp-lab-kumesi.svg)

## Klasör yapısı

```text
uygulamalar/spark_yarn_kumesi/
├── yapilandirma/                  ← kümenin gerçek yapılandırma dosyaları
│   ├── hadoop/                    ← core-site, hdfs-site, yarn-site, mapred-site, workers, hadoop-env eki
│   ├── spark/                     ← spark-env.sh, spark-defaults.conf
│   ├── ortam.sh                   ← JAVA_HOME, HADOOP_HOME, SPARK_HOME, PATH
│   └── kume                       ← kümeyi başlatma/durdurma/durum betiği
├── betikler/veri_hazirla.sh       ← verileri indirir/üretir ve HDFS'e koyar
├── python/
│   ├── ortak.py                   ← ortak yardımcılar (HDFS yolları, süre ölçümü, sonuç kaydı)
│   ├── 00_kume_testi.py           ← her düğüm işe katılıyor mu?
│   ├── 01_olcum_verisi_uret.py    ← 100 milyon satırlık 1BRC verisini küme üzerinde üretir
│   ├── 02_1brc_spark.py           ← 1BRC: CSV, bellek (cache) ve Parquet karşılaştırması
│   ├── 03_kelime_sayma.py         ← Hadoop MapReduce ile Spark RDD/DataFrame yarışı
│   ├── 04_mllib_hiperparametre.py ← MLlib Rastgele Orman + çapraz doğrulamalı arama
│   ├── 04b_tek_makine_sklearn.py  ← aynı aramanın tek makinede scikit-learn ile yapılması
│   ├── 05_olcekleme_deneyi.py     ← 1-6 executor ile hızlanma ve yavaş düğüm ölçümü
│   └── 06_grafikler.py            ← sonuclar.json → SVG grafikler
└── ciktilar/                      ← laboratuvarda alınan çıktılar, sonuclar.json ve grafikler
```

## Çalıştırma sırası

Küme açık olmalıdır (`kume durum`; kapalıysa `kume baslat`). Komutlar herhangi bir lab makinesinde, bu klasörün içinden çalıştırılır:

```bash
source ~/bigdata/ortam.sh
spark-submit python/00_kume_testi.py              # 1 dk
bash betikler/veri_hazirla.sh                     # 3-5 dk (01 numaralı betiği de çalıştırır)
spark-submit python/02_1brc_spark.py              # 2-3 dk
spark-submit python/03_kelime_sayma.py            # 2 dk
spark-submit python/04_mllib_hiperparametre.py 1  # 6-7 dk
spark-submit python/04_mllib_hiperparametre.py 4  # 4-5 dk
spark-submit python/05_olcekleme_deneyi.py        # 6-8 dk
hdfs dfs -get /veri/covtype/covtype.data /tmp/ && python python/04b_tek_makine_sklearn.py /tmp/covtype.data
python python/06_grafikler.py                     # matplotlib gerekir
```

Her betik ölçtüğü süreleri `ciktilar/sonuclar.json` dosyasına yazar. Laboratuvarda alınan çıktılar `ciktilar/*_cikti.txt` dosyalarındadır.

Kendi kümenizi kurarken `yapilandirma/` klasöründeki dosyalarda IP adreslerini, kullanıcı adını (`/home/hduser`) ve düğüm başına bellek/çekirdek değerlerini kendi makinelerinize göre değiştirmeniz yeterlidir. Adımlar ders notunun **5. Kurulum** bölümünde açıklanmıştır.

## Kurulum ayrıntıları

Bu bölüm, ders notunun 5. bölümünden taşınan komutları ve yapılandırma listelerini içerir. Kararların gerekçeleri ders notunda anlatılmıştır.

### İndirme ve ortam değişkenleri

```bash
mkdir -p ~/bigdata/indirilen && cd ~/bigdata/indirilen
# archive.apache.org eski sürümleri de kalıcı olarak saklar; dlcdn.apache.org yalnızca güncel sürümleri tutar
wget https://archive.apache.org/dist/hadoop/common/hadoop-3.5.0/hadoop-3.5.0.tar.gz
wget https://archive.apache.org/dist/spark/spark-4.1.3/spark-4.1.3-bin-hadoop3.tgz
# İndirilen dosyanın bozulmadığını SHA-512 özetiyle doğrulamak iyi bir alışkanlıktır
wget https://archive.apache.org/dist/hadoop/common/hadoop-3.5.0/hadoop-3.5.0.tar.gz.sha512
sha512sum -c hadoop-3.5.0.tar.gz.sha512

cd ~/bigdata
tar xzf indirilen/hadoop-3.5.0.tar.gz
tar xzf indirilen/spark-4.1.3-bin-hadoop3.tgz
ln -s hadoop-3.5.0 hadoop                    # sürümden bağımsız kısa yol
ln -s spark-4.1.3-bin-hadoop3 spark
```

`~/bigdata/ortam.sh` (`~/.bashrc` içinden okunur):

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export HADOOP_HOME=$HOME/bigdata/hadoop
export HADOOP_CONF_DIR=$HADOOP_HOME/etc/hadoop
export SPARK_HOME=$HOME/bigdata/spark
export PYSPARK_PYTHON=$HOME/bigdata/venv/bin/python
export PATH=$HOME/bigdata:$HADOOP_HOME/bin:$HADOOP_HOME/sbin:$SPARK_HOME/bin:$PATH
```

### Hadoop yapılandırması

`hadoop-env.sh` dosyasının sonuna eklenenler: Her düğüm kendi IP adresini bulur ve kaynak payını bu adrese göre seçer.

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export HADOOP_SSH_OPTS="-i $HOME/.ssh/id_lab -o BatchMode=yes"
# Her düğüm kendini yerel ağ IP'siyle tanıtır
export FX_IP=$(ip -4 -o addr show | grep -oE '192\.168\.1\.[0-9]+' | head -1)
case "$FX_IP" in
  192.168.1.10) export FX_NM_MB=8192 FX_NM_CORES=9 ;;   # Gigabyte
  192.168.1.11) export FX_NM_MB=4096 FX_NM_CORES=5 ;;   # Mini
  192.168.1.12) export FX_NM_MB=3072 FX_NM_CORES=3 ;;   # Vento
esac
```

`core-site.xml`:

```xml
<property><name>fs.defaultFS</name><value>hdfs://192.168.1.10:9000</value></property>
<property><name>hadoop.tmp.dir</name><value>/home/hduser/bigdata/veri/tmp</value></property>
```

`hdfs-site.xml` (yönetici makinede `~/bigdata/veri`, 1 TB'lık ayrı bir diske bağlantıdır; diğer makinelerde sistem diskindedir):

```xml
<property><name>dfs.replication</name><value>2</value></property>
<property><name>dfs.namenode.name.dir</name><value>file:///home/hduser/bigdata/veri/namenode</value></property>
<property><name>dfs.datanode.data.dir</name><value>file:///home/hduser/bigdata/veri/datanode</value></property>
<!-- DNS lab makinelerinin adlarını çözmediği için IP ile kayda izin ver -->
<property><name>dfs.namenode.datanode.registration.ip-hostname-check</name><value>false</value></property>
```

`yarn-site.xml` (`${env.FX_IP}` gibi ifadeler, değeri `hadoop-env.sh`'ta tanımlanan ortam değişkeninden alır):

```xml
<property><name>yarn.resourcemanager.hostname</name><value>192.168.1.10</value></property>
<property><name>yarn.nodemanager.hostname</name><value>${env.FX_IP}</value></property>
<property><name>yarn.nodemanager.resource.memory-mb</name><value>${env.FX_NM_MB}</value></property>
<property><name>yarn.nodemanager.resource.cpu-vcores</name><value>${env.FX_NM_CORES}</value></property>
<property><name>yarn.scheduler.minimum-allocation-mb</name><value>512</value></property>
<property><name>yarn.nodemanager.vmem-check-enabled</name><value>false</value></property>
<property><name>yarn.nodemanager.aux-services</name><value>mapreduce_shuffle</value></property>
<property><name>yarn.log-aggregation-enable</name><value>true</value></property>
```

### Spark yapılandırması

`$SPARK_HOME/conf/spark-defaults.conf`:

```properties
spark.master                      yarn
spark.submit.deployMode           client
spark.yarn.archive                hdfs:///spark/spark-jars.zip
spark.executor.cores              2
spark.executor.memory             1g
spark.executor.instances          7
spark.eventLog.enabled            true
spark.eventLog.dir                hdfs:///spark-logs
spark.history.fs.logDirectory     hdfs:///spark-logs
spark.yarn.historyServer.address  192.168.1.10:18080
```

Spark kütüphanelerinin bir kez HDFS'e konması (`spark.yarn.archive`):

```bash
cd $SPARK_HOME/jars && zip -q -0 /tmp/spark-jars.zip *.jar && hdfs dfs -put /tmp/spark-jars.zip /spark/
```

### Diğer düğümlere dağıtma ve Python ortamı

```bash
for h in 192.168.1.11 192.168.1.12; do
    rsync -a --exclude veri --exclude indirilen --exclude venv ~/bigdata/ $h:bigdata/
done
```

`python3-venv` paketi olmayan ve `sudo` yetkisi bulunmayan makinelerde sanal ortam `uv` ile kurulur. NumPy ve pandas sürüm sınırları, SSE4.2 desteklemeyen en eski makineden kaynaklanır:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh                            # uv'yi ~/.local/bin altına kurar
uv venv --python 3.12 ~/bigdata/venv
uv pip install --python ~/bigdata/venv/bin/python "numpy<2.3" "pandas<2.3"
```
