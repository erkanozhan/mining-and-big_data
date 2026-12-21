# Ek: Sanal Makinenin Hazırlanması

Bu not, ders notunun [17. bölümünde](../../bolumler/17-kurulum-ortaminin-hazirlanmasi.md) özetlenen sanal makine kurulumunu adım adım anlatır.

Bir sistemi öğrenmenin en güvenli yolu, onu ana bilgisayardan yalıtılmış bir ortamda denemektir. Bu yüzden kurulumu bir **sanal makinede (virtual machine)** yapacağız. **Sanallaştırma (virtualization)**, bir bilgisayarın içinde, kendi işletim sistemi olan ikinci bir sanal bilgisayar çalıştırmaktır. Ana bilgisayarın işletim sistemi Windows, macOS veya Linux olabilir.

**Gerekli dosyalar:**

1. **Sanallaştırma yazılımı (hypervisor):** Ana bilgisayarın donanımını (işlemci, bellek, disk) sanal makineyle paylaştıran yazılımdır. Ücretsiz ve yaygın olduğu için **Oracle VirtualBox** kullanılacaktır.
2. **İşletim sistemi kalıbı (ISO dosyası):** Sanal makineye takılacak "sanal DVD"dir. Ubuntu'nun web sitesinden **LTS (Long Term Support, uzun süreli destek)** ibaresi taşıyan bir masaüstü sürümü (22.04 veya 24.04) indirilmelidir. Ara sürümler daha yeni özellikler içerse de kısa süre desteklenir; bu ders için kararlılık yenilikten daha önemlidir.

> **BIOS/UEFI ayarı:** VirtualBox sanal makineyi başlatırken hata veriyorsa, en sık sebep bilgisayarın BIOS/UEFI ayarlarında **donanım sanallaştırmasının (Intel VT-x veya AMD-V)** kapalı olmasıdır. Bilgisayar yeniden başlatılıp BIOS ekranında bu özellik etkinleştirilmelidir; aksi hâlde 64 bitlik bir sanal makine çalıştırılamaz.

**Sanal makinenin oluşturulması:**

* **Bellek ve işlemci:** Hadoop ve Spark bellek ister, ama ana bilgisayarı da kaynaksız bırakmamak gerekir. 16 GB belleği olan bir bilgisayarda sanal makineye 4–6 GB, 8 GB belleği olan bir bilgisayarda en fazla 4 GB verilmelidir. En az 2 işlemci çekirdeği ayrılması önerilir.
* **Sanal disk:** VDI biçiminde ve **dinamik olarak ayrılan (dynamically allocated)** bir disk seçilmelidir. Bu tür disk, ayrılan boyuta (ör. 50 GB) kadar ihtiyaç oldukça büyür; başlangıçta yalnızca kullanılan alan kadar yer kaplar. Disk boyutu en az 40–50 GB olmalıdır.

**Ubuntu kurulumu:** Sanal makinenin *Ayarlar > Depolama* bölümünden ISO dosyası sanal optik sürücüye takılır ve makine başlatılır. Kurulumda şu noktalara dikkat edilmelidir:

* **Dil:** Sistem dilinin İngilizce seçilmesi önerilir. Hata mesajları İngilizce olduğunda internette yapılan aramalar çok daha isabetli sonuç verir.
* **Disk yapılandırması:** "Erase disk and install Ubuntu" seçeneği yalnızca sanal makineye ayrılan sanal diski biçimlendirir; ana bilgisayardaki dosyalara dokunmaz.
* **Kullanıcı adı:** Kullanıcı adı olarak `hduser` girilmelidir. Bu notta ve ek notta bütün yollar `/home/hduser` üzerinden verilmiştir.

**Anlık görüntü (snapshot):** Kurulum bittikten ve sistem ilk kez güncellendikten sonra VirtualBox'ta makinenin bir anlık görüntüsü alınmalı ve örneğin "Temiz kurulum" diye adlandırılmalıdır. İleride bir yapılandırma hatası sistemi kullanılamaz hâle getirirse, makine tek adımda bu ana geri döndürülebilir.

> **Linux kullanan bilgisayarlar için not:** Bilgisayarında zaten Linux kurulu olanlar da kurulumu bir sanal makinede yapmayı tercih etmelidir. Kurulum sırasında `/etc/hosts` ve `.bashrc` gibi sistem dosyalarında değişiklik yapılır; yalıtılmış bir ortamda (korumalı alan, sandbox) çalışmak ana sistemi koruma altına alır. Mevcut bir Linux sisteminde çalışılacaksa önce `sudo adduser hduser` komutuyla ayrı bir kullanıcı oluşturulmalı ve sonraki bütün adımlar `su - hduser` ile bu kullanıcıya geçildikten sonra yapılmalıdır.
