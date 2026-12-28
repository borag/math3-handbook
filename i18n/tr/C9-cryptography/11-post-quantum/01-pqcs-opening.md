---
title: Neden şimdi
source: content/C9-cryptography/11-post-quantum/01-pqcs-opening.md
source_hash: "a83accd0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 5-8 açık anahtarlı şemalar kurdu. Yalnızca özet fonksiyonlarından yapılan imzalar dışında bunların her biri iki problemden birine dayanır: büyük bir sayıyı çarpanlara ayırmak ya da bir grupta bir ayrık logaritma bulmak. Shor algoritması iki problemi de yeterli büyüklükte bir kuantum bilgisayarda polinom zamanda çözer [@shor1997]. @sec:rsac-factoring, çarpanlara ayırma için argümanın klasik yarısını ispatlar (@prop:rsac-order-factoring): rastgele tersinir bir elemanın mertebesi bir çarpan verir. Mertebeyi kuantum bilgisayar bulur. Bu büyüklükte bir makinenin ne zaman var olacağını, hatta var olup olmayacağını kimse bilmiyor. Öyleyse anahtarlar neden şimdi değişiyor?

## Şimdi kaydet, sonra çöz

Ağdaki bir saldırgan bugün şifreli metinleri kopyalayıp saklayabilir. Bir oturumun anahtar değişimi, oturum anahtarını, onun ayrık logaritmasını çözebilen herkese verir. Demek ki ileriki bir yılda bir kuantum bilgisayar edinen bir saldırgan, anahtar değişimini kırdığı bütün kayıtlı oturumları o yıl okur. İmza farklıdır. Kuantum bilgisayarı olan bir taklitçi o günden sonra metinler imzalayabilir, ama o günden önce kontrol edilmiş bir imzayı anahtarın sahibi atmıştır. Demek ki daha acil olan parça anahtar değişimidir. Uzun yıllar boyunca yeniden kontrol edilmesi gereken bir imzanın, örneğin cihazların her açılışta kontrol ettiği bir yazılımın imzasının sorunu, anahtar değişiminin sorunuyla aynıdır.

Bir sorun olup olmadığına üç sayı karar verir. $x$, bir metnin gizli kalması gereken yılların sayısı, $y$ de şemaların değiştirilmesinin sürdüğü yılların sayısı olsun. $z$, bir saldırganın büyük bir kuantum bilgisayar edinmesine kadar geçecek yılların sayısı olsun. Değişimin son gününde eski şema altında gönderilen bir metin, bugünden $y + x$ yıl sonrasına kadar gizli kalmalıdır. $x + y > z$ ise saldırgan onu, hâlâ gizli olması gerekirken okur. $z$'nin değeri bilinmiyor, ama $x$ ve $y$ çoğu zaman bilinir ve büyük olabilir. Bazı kayıtlar on yıllarca gizli kalmalıdır ve büyük bir sistemin yeni şemalara geçmesi yıllar sürer. Demek ki değişim $z$'den çok önce başlamalıdır.

Olağan bilgisayarlarda çalışan ve kuantum bilgisayarı olan saldırganlara direndiğine inanılan açık anahtarlı şemaların incelenmesine **kuantum sonrası kriptografi** (post-quantum cryptography) denir. Şemalar klasiktir. Yalnızca saldırgan kuantumdur. Güvenlikleri, verimli hiçbir kuantum algoritması bilinmeyen problemlere dayanır: kafeslerde kısa vektörler, rastgele doğrusal kodların çözülmesi ve özet fonksiyonlarının tersinin ve çakışmalarının bulunması.

Simetrik şemalar daha az değişiklik gerektirir. NIST, blok şifre ve özet fonksiyonu standartlarının kuantum saldırılarına karşı önemli bir direnci korumasını bekliyor. Anahtar aramanın bilinen kuantum yöntemi Grover algoritmasıdır. Bu, genel bir aramadır: bir adayın testi ne olursa olsun, $N$ adaydan birini yaklaşık $\sqrt{N}$ adımda bulur. Ama uzun ve sıralı bir hesaplama gerektirir ve paralel parçalara bölündüğünde kazancının çoğunu yitirir. Bu yüzden NIST, yeni açık anahtarlı şemaların gücünü AES ve SHA-2'ye saldırıların maliyetiyle ölçer [@nistpqccriteria2026].

## NIST'in yarışması

NIST Aralık 2016'da dünyadan bu tür açık anahtarlı şemalar istedi ve 30 Kasım 2017'deki son tarihe kadar 82 başvuru aldı [@nistir8240]. Adaylara herkes saldırabilirdi. Bölümün açılışındaki @fig:pqcs-timeline turları gösterir. 1. tur Aralık 2017'de 69 şemayı kabul etti. 2. tur Ocak 2019'da 26 şemayı tuttu. 3. tur Temmuz 2020'de 7 finalist ve 8 yedek tuttu. NIST 5 Temmuz 2022'de dört şema seçti: anahtar kapsülleme için CRYSTALS-Kyber, imzalar için CRYSTALS-Dilithium, Falcon ve SPHINCS+ [@nistpqc2022]. Bunu 24 Ağustos 2023'te üç standardın taslakları, 13 Ağustos 2024'te de son hâlleri izledi.

| Standart | Ad | Amaç | Zor problem | Kaynak |
| --- | --- | --- | --- | --- |
| FIPS 203 [@fips203] | ML-KEM | anahtar kapsülleme | modül kafesleri | CRYSTALS-Kyber |
| FIPS 204 [@fips204] | ML-DSA | imzalar | modül kafesleri | CRYSTALS-Dilithium |
| FIPS 205 [@fips205] | SLH-DSA | imzalar | özet fonksiyonları | SPHINCS+ |

Tablo üç standardı listeler. Adlar, standartların başlıklarının kısaltmalarıdır: modül kafesi tabanlı anahtar kapsülleme mekanizması, modül kafesi tabanlı dijital imza algoritması ve durumsuz, özet tabanlı dijital imza algoritması. NIST bunların “şimdiden kullanıma alınabileceğini ve alınması gerektiğini” ve kuantuma karşı zayıf algoritmaları 2035'e kadar standartlarından çıkaracağını söylüyor [@nistpqc2026]. @sec:pqcs-next, diğer şemaların Aralık 2026'daki durumunu verir.

## Beş güç düzeyi

Bir güvenlik ispatı, bir saldırganın avantajını zor bir probleme karşı avantajla sınırlar ve zor problemin, uzmanların tahmin ettiği bir maliyeti vardır. NIST, bir şemanın her parametre kümesinin beş kategoriden birine girmesini istedi [@nistpqccriteria2026]. Bir parametre kümesi, ona karşı her saldırı en az ikinci sütundaki saldırınınkilerle karşılaştırılabilir kaynaklar gerektiriyorsa bir kategoridedir.

| Kategori | Aynı maliyetli saldırı |
| --- | --- |
| 1 | AES-128 gibi 128 bit anahtarlı bir blok şifrede anahtar arama |
| 2 | SHA-256 gibi 256 bitlik bir özet fonksiyonunda çakışma arama |
| 3 | AES-192 gibi 192 bit anahtarlı bir blok şifrede anahtar arama |
| 4 | SHA-384 gibi 384 bitlik bir özet fonksiyonunda çakışma arama |
| 5 | AES-256 gibi 256 bit anahtarlı bir blok şifrede anahtar arama |

Kategoriler adım sayılarını değil, maliyetleri karşılaştırır; bu yüzden hesaplama modelleri değiştiğinde de anlamlı kalırlar. Her standart, birkaç kategoride parametre kümeleri verir. ML-KEM-512, ML-KEM-768 ve ML-KEM-1024 için öne sürülen kategoriler 1, 3 ve 5'tir [@fips203]. ML-DSA-44, ML-DSA-65 ve ML-DSA-87 için 2, 3 ve 5'tir [@fips204]. SLH-DSA'nın özet çıktıları 16, 24 ve 32 bayt olan kümeleri için 1, 3 ve 5'tir [@fips205].

::: check chk:pqcs-opening
1. Kayıtların 10 yıl gizli kalması gerekiyor ve şemaların değiştirilmesi 5 yıl sürüyor. $z$'nin hangi değerine kadar bir sorun vardır?
2. Bir imza şeması ve bir anahtar değişimi 2040'ta birlikte kırılıyor. Bu, 2025'te kontrol edilmiş bir sözleşmeyi anahtarın sahibinin imzaladığı olgusunu neden değiştirmez de 2025'teki bir mesajı açar?
3. En iyi saldırısı AES-192'de bir anahtar arama kadar pahalı olan bir parametre kümesi hangi kategoridedir?
:::
