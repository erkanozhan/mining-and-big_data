# 18. Hadoop Kurulumu: Tek Makinede Sözde Dağıtık Mod

Gerçek bir küme kurmadan önce bütün Hadoop servisleri tek bir makinede çalıştırılarak sistem öğrenilebilir. Bu kipe **sözde dağıtık mod (pseudo-distributed mode)** denir: Servisler aynı makinede çalışır, ama birbirleriyle gerçek bir kümedeki gibi ağ üzerinden haberleşir.

## 18.1 İndirme ve Yerleştirme

Hadoop, `.tar.gz` biçiminde sıkıştırılmış bir arşiv olarak dağıtılır. Apache'nin hızlı indirme sunucusu (`dlcdn.apache.org`) yalnızca en güncel sürümleri barındırır; eski sürümler kaldırıldığında bağlantılar çalışmaz hâle gelir. Belirli bir sürüm için kalıcı adres `archive.apache.org/dist` altındadır:

```bash
cd ~/bigdata/indirilen
wget https://archive.apache.org/dist/hadoop/common/hadoop-3.5.0/hadoop-3.5.0.tar.gz
wget https://archive.apache.org/dist/hadoop/common/hadoop-3.5.0/hadoop-3.5.0.tar.gz.sha512
sha512sum -c hadoop-3.5.0.tar.gz.sha512       # "OK" yazmalıdır: dosya bozulmadan inmiştir

cd ~/bigdata
tar xzf indirilen/hadoop-3.5.0.tar.gz         # x: aç, z: gzip, f: dosya adı
ln -s hadoop-3.5.0 hadoop                     # sürümden bağımsız kısa yol
hadoop version                                # Hadoop 3.5.0 yazmalıdır
```

## 18.2 Yapılandırma Dosyaları

Yapılandırma dosyaları `$HADOOP_HOME/etc/hadoop` klasöründedir. Bir XML dosyasında unutulan tek bir kapanış etiketi (`</property>`) veya yanlış yazılmış bir yol, servislerin başlamamasına yol açar. Aşağıdaki dosyalarda `<configuration>` öğesinin **tam içeriği** verilmiştir; dosyadaki boş `<configuration></configuration>` öğesi bununla değiştirilmelidir.

**`hadoop-env.sh`** dosyasının sonuna Java'nın yolu eklenir. Hadoop servisleri SSH ile başlatıldığında `.bashrc` okunmayabileceği için bu satır gereklidir:

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
```

**`core-site.xml`:** Varsayılan dosya sistemini, yani NameNode'un adresini belirtir. NameNode bu makinede 9000 numaralı portu dinleyecektir.

```xml
<configuration>
    <property>
        <name>fs.defaultFS</name>
        <value>hdfs://localhost:9000</value>
    </property>
    <property>
        <name>hadoop.tmp.dir</name>
        <value>/home/hduser/bigdata/veri/tmp</value>
    </property>
</configuration>
```

**`hdfs-site.xml`:** Kopya sayısını ve NameNode ile DataNode verilerinin diskte nerede tutulacağını belirtir. Hadoop varsayılan olarak her bloğun 3 kopyasını tutar; tek makinede kopyaların yerleştirilebileceği başka düğüm olmadığı için bu değer 1'e indirilir. İndirilmezse bütün bloklar "eksik kopyalı" (under-replicated) olarak raporlanır.

```xml
<configuration>
    <property>
        <name>dfs.replication</name>
        <value>1</value>
    </property>
    <property>
        <name>dfs.namenode.name.dir</name>
        <value>file:///home/hduser/bigdata/veri/namenode</value>
    </property>
    <property>
        <name>dfs.datanode.data.dir</name>
        <value>file:///home/hduser/bigdata/veri/datanode</value>
    </property>
</configuration>
```

**`mapred-site.xml`:** MapReduce işlerinin YARN üzerinde çalışacağını ve MapReduce kütüphanelerinin nerede olduğunu belirtir. İkinci özellik eksik olursa ilk iş, `MRAppMaster` sınıfının bulunamadığını bildiren bir hatayla başarısız olur.

```xml
<configuration>
    <property>
        <name>mapreduce.framework.name</name>
        <value>yarn</value>
    </property>
    <property>
        <name>mapreduce.application.classpath</name>
        <value>$HADOOP_MAPRED_HOME/share/hadoop/mapreduce/*:$HADOOP_MAPRED_HOME/share/hadoop/mapreduce/lib/*</value>
    </property>
</configuration>
```

**`yarn-site.xml`:** Map ve reduce aşamaları arasındaki veri aktarımını (shuffle) sağlayan yardımcı servisi etkinleştirir ve konteynerlere aktarılacak ortam değişkenlerini listeler.

```xml
<configuration>
    <property>
        <name>yarn.nodemanager.aux-services</name>
        <value>mapreduce_shuffle</value>
    </property>
    <property>
        <name>yarn.nodemanager.env-whitelist</name>
        <value>JAVA_HOME,HADOOP_COMMON_HOME,HADOOP_HDFS_HOME,HADOOP_CONF_DIR,CLASSPATH_PREPEND_DISTCACHE,HADOOP_YARN_HOME,HADOOP_HOME,PATH,LANG,TZ,HADOOP_MAPRED_HOME</value>
    </property>
</configuration>
```

## 18.3 Biçimlendirme ve Başlatma

HDFS ilk kullanımdan önce **bir kez** biçimlendirilir. Bu komut NameNode'un boş meta veri yapısını oluşturur. Veri içeren bir sistemde tekrarlanırsa mevcut bütün veriye erişim kaybedilir.

```bash
hdfs namenode -format
```

Çıktıda "Storage directory … has been successfully formatted" ifadesi görülmelidir. Ardından servisler başlatılır ve çalışan Java süreçleri `jps` (Java Process Status) komutuyla listelenir:

```bash
start-dfs.sh          # NameNode, DataNode, SecondaryNameNode
start-yarn.sh         # ResourceManager, NodeManager
jps
```

`jps` çıktısında **NameNode, DataNode, SecondaryNameNode, ResourceManager, NodeManager** (ve `Jps`'in kendisi) görülmelidir. Bunlardan biri eksikse, o servisin `$HADOOP_HOME/logs` klasöründeki günlük dosyası incelenmelidir.

Hadoop, kümenin durumunu izlemek için web arayüzleri sunar:

| Arayüz | Adres | Ne gösterir? |
|---|---|---|
| HDFS NameNode | http://localhost:9870 | Canlı DataNode'lar, disk doluluğu, dosyalar ve bloklar |
| YARN ResourceManager | http://localhost:8088 | Çalışan ve biten uygulamalar, düğümlerin kaynak kullanımı |

NameNode arayüzündeki "Live Nodes" değeri 1 ise kurulum başarılıdır. Çalışma bitince servisler ters sırayla kapatılır:

```bash
stop-yarn.sh
stop-dfs.sh
```

## 18.4 Sorun Giderme

Bir servis başlamıyorsa ilk bakılacak yer, `$HADOOP_HOME/logs` klasöründeki ilgili günlük dosyasıdır. Hata mesajlarını dikkatle okumak, dağıtık sistemlerde sorun çözmenin en önemli alışkanlığıdır. Sık karşılaşılan sorunlar şunlardır:

| Belirti | Sebep | Çözüm |
|---|---|---|
| `start-dfs.sh` parola soruyor veya bağlanamıyor | Parolasız SSH eksik | Bölüm 17.2'deki adımlar ve `chmod 600 ~/.ssh/authorized_keys` |
| `rcmd: socket: Permission denied` | Sistemde `pdsh` kurulu; Hadoop betikleri SSH yerine pdsh kullanır, pdsh'ın varsayılan bağlantı türü ise `rsh`'tır | `ortam.sh` dosyasına `export PDSH_RCMD_TYPE=ssh` eklemek veya `pdsh`'ı kaldırmak |
| `JAVA_HOME is not set` | `hadoop-env.sh` içinde Java yolu yok | Bölüm 18.2'deki `export JAVA_HOME=...` satırı |
| DataNode başlamıyor; günlükte `Incompatible clusterIDs` | NameNode yeniden biçimlendirilmiş, DataNode klasöründe eski kümenin kimliği kalmış | Servisleri durdurup `~/bigdata/veri/datanode` klasörünü boşaltmak, sonra yeniden başlatmak (içindeki veri silinir) |
| İşçi makinedeki DataNode yöneticiye bağlanamıyor | Güvenlik duvarı portları engelliyor | Küme üyelerine izin vermek (Bölüm 18.5) |

## 18.5 Çok Düğümlü Kümeye Geçiş

Tek makinede çalışan kurulum, birkaç ek adımla iki veya daha fazla makineli bir kümeye dönüştürülebilir. Tek makineli kurulumdan farkları şunlardır:

* **Aynı ortam:** Her makinede aynı kullanıcı adı (`hduser`), aynı Java sürümü ve aynı klasör düzeni bulunur. Hadoop'un başlatma betikleri diğer makinelerde aynı yolları arar.
* **Ad çözümleme:** Her makinenin `/etc/hosts` dosyasına bütün küme üyeleri eklenir. Ubuntu'nun makine adını `127.0.1.1` (geri döngü) adresine bağlayan satırı kaldırılır; aksi hâlde servis kendini bu adresle tanıtır ve diğer makineler ona ulaşamaz.
* **Parolasız SSH:** Yönetici makineden her işçi makineye parolasız SSH bağlantısı kurulur (`ssh-copy-id`).
* **Yapılandırma:** `fs.defaultFS` ve `yarn.resourcemanager.hostname` yönetici makinenin adını gösterir. `workers` dosyasına işçi makineler yazılır ve `dfs.replication` artırılabilir.
* **Dağıtma ve başlatma:** `~/bigdata` klasörü işçi makinelere `rsync` ile kopyalanır. NameNode yönetici makinede yeniden biçimlendirilir ve servisler yalnızca yönetici makineden başlatılır.
* **Güvenlik duvarı:** Hadoop servisleri çok sayıda port kullanır ve bunların bir kısmı her çalıştırmada rastgele seçilir. Bu yüzden portları tek tek açmak yerine, her makinede yalnızca küme üyelerinden gelen bağlantılara izin verilir. Güvenlik duvarını tümüyle kapatmak, ağdaki herkesin HDFS'e erişebilmesi demektir; bu yüzden önerilmez.

Üç makineli laboratuvar kümesinin bütün komutları, yapılandırma dosyaları ve karşılaşılan sorunlar ek notta adım adım anlatılmıştır: [Kurulum: Adım Adım](../spark_ders_notu.md#5-kurulum-adım-adım).

---

[← 17. Kurulum Ortamının Hazırlanması](17-kurulum-ortaminin-hazirlanmasi.md) · [İçindekiler](../ders_notu.md) · [19. Uygulama: İlk MapReduce İşi (WordCount) →](19-ilk-mapreduce-isi-wordcount.md)
