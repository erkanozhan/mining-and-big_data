# 17. Kurulum Ortamının Hazırlanması

Bu bölümden itibaren Hadoop'u ve Spark'ı kendi bilgisayarımıza kuracağız. Bütün kurulum, ek notta anlatılan laboratuvar kümesiyle aynı sürümleri ve aynı klasör düzenini kullanır:

| Bileşen | Sürüm | Not |
|---|---|---|
| İşletim sistemi | Ubuntu 22.04 LTS veya 24.04 LTS | Laboratuvar kümesinde Ubuntu tabanlı Linux Mint 22 kullanılmıştır |
| Java | OpenJDK 17 | Hadoop 3.5 ve Spark 4.x için gereklidir |
| Hadoop | 3.5.0 | |
| Spark | 4.1.3 (Hadoop 3 için derlenmiş paket) | |
| Kullanıcı ve klasör | `hduser`, `~/bigdata` | Bütün yazılımlar kullanıcının ev dizinine kurulur |

## 17.1 Sanal Makinenin Hazırlanması

Kurulum, ana bilgisayardan yalıtılmış bir **sanal makinede (virtual machine)** yapılır; böylece bir yapılandırma hatası ana sistemi etkilemez. Sanal makineye Ubuntu LTS kurulur, kullanıcı adı olarak `hduser` girilir ve en az 4 GB bellek, 2 işlemci çekirdeği ve 40–50 GB disk ayrılır. Kurulum bittikten sonra alınan bir anlık görüntü (snapshot), hatalı bir yapılandırmadan tek adımda geri dönmeyi sağlar. VirtualBox ile adım adım kurulum [Ek: Sanal Makinenin Hazırlanması](../uygulamalar/sanal_makine_kurulumu/README.md) notunda anlatılmıştır.

## 17.2 Java ve SSH

Hadoop ve Spark Java ile yazılmıştır ve Java Sanal Makinesi (JVM) üzerinde çalışır. Hadoop'un başlatma betikleri ise servisleri, tek makinede bile, **SSH (Secure Shell)** ile bağlanarak başlatır. Bu yüzden önce bu iki bileşen kurulmalıdır:

```bash
sudo apt update && sudo apt upgrade -y         # paket listesini ve sistemi güncelle
sudo apt install -y openjdk-17-jdk openssh-server
java -version                                   # çıktıda 'openjdk version "17...' görülmelidir
readlink -f "$(which java)"                     # Java'nın kurulduğu gerçek yol
```

Sistemde birden fazla Java sürümü kuruluysa etkin sürüm `sudo update-alternatives --config java` komutuyla seçilir.

**Parolasız SSH.** Başlatma betiklerinin her seferinde parola sormadan bağlanabilmesi için bir anahtar çifti oluşturulur ve açık anahtar, "güvenilen anahtarlar" listesine eklenir:

```bash
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519    # parolasız anahtar çifti
cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys  # açık anahtarı güvenilenlere ekle
chmod 600 ~/.ssh/authorized_keys                     # SSH, başkalarının yazabildiği dosyayı reddeder
ssh localhost                                        # parola sorulmamalıdır; çıkmak için: exit
```

İlk bağlantıda sunucunun tanınmadığına dair bir soru gelir; `yes` yazılarak devam edilir. Parola hâlâ soruluyorsa `authorized_keys` adımı ve dosya izinleri kontrol edilmelidir. Bu adım çalışmazsa Hadoop servisleri de başlatılamaz.

## 17.3 Klasör Düzeni ve Ortam Değişkenleri

Bütün yazılımlar `~/bigdata` klasörüne kurulur. Sürüm numaralı klasörlere sürümden bağımsız kısa yollar (sembolik bağlantı) verilir; ileride yeni bir sürüme geçmek yalnızca bağlantıyı değiştirmekten ibaret olur. Ortam değişkenleri tek bir `~/bigdata/ortam.sh` dosyasında toplanır:

```bash
mkdir -p ~/bigdata/indirilen ~/bigdata/veri
nano ~/bigdata/ortam.sh
```

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export HADOOP_HOME=$HOME/bigdata/hadoop
export HADOOP_CONF_DIR=$HADOOP_HOME/etc/hadoop
export SPARK_HOME=$HOME/bigdata/spark
export PYSPARK_PYTHON=python3
export PATH=$HADOOP_HOME/bin:$HADOOP_HOME/sbin:$SPARK_HOME/bin:$PATH
```

Dosya kaydedilir (nano'da `Ctrl+O`, `Enter`, çıkmak için `Ctrl+X`) ve her yeni terminalde okunması için `~/.bashrc` dosyasına bağlanır:

```bash
echo '. "$HOME/bigdata/ortam.sh"' >> ~/.bashrc
source ~/.bashrc
echo $HADOOP_HOME                      # /home/hduser/bigdata/hadoop yazmalıdır
```

`JAVA_HOME` yolu, bir önceki adımda `readlink` komutunun gösterdiği yoldan sondaki `/bin/java` kısmı çıkarılarak doğrulanabilir.

---

[← 16. Hadoop Ekosistemi](16-hadoop-ekosistemi.md) · [İçindekiler](../ders_notu.md) · [18. Hadoop Kurulumu: Tek Makinede Sözde Dağıtık Mod →](18-hadoop-kurulumu.md)
