---
title: "Bu kitabın verileri"
source: content/P4-stochastic-processes/00-front/03-p4-data.md
source_hash: "69a5dece"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kitabın her süreci, bir teoremle karşılaşmadan önce somut bir örnekle karşılaşır. Örnek ya herkese açık gerçek veridir ya da simüle edilmiş veridir ve metin hangisi olduğunu her zaman söyler. Bu sayfa altı gerçek veri kümesini verir. Her biri için kaynağını, büyüklüğünü, lisansını, bir kaydın ne anlama geldiğini ve onu kullanan bölümleri verir. Sonra kitabın simüle edilmiş verilerini nasıl ürettiğini söyler. Dosyalar kitabın kaynağındaki `examples/P4/data` klasöründedir; bir `README.md` dosyası her dosyada yapılan değişiklikleri ve dosyanın SHA-256 özetini verir. Go paketi `examples/P4/data` her dosyayı okur ve testleri bu sayfanın yazdığı her sayıyı kontrol eder.

## Los Angeles'ta kış yağmuru

Gabriel ve Neumann, Tel Aviv'deki yağışlı ve kuru günleri iki durumlu bir Markov zinciriyle modelledi [@gabrielneumann1962]. Sayımları okumaya açık olmayan bir makalededir, bu yüzden kitap onları kopyalamaz. Aynı modeli açık bir kayda uydurur: NOAA'nın Global Historical Climatology Network Daily veri tabanındaki, kimliği `USW00093134` olan LOS ANGELES DOWNTOWN/USC istasyonunun günlük yağışı [@noaaghcnd2026; @menne2012].

`la-rain-djf.csv` dosyası, 1991/92'den 2020/21'e kadar 30 kışın 1 Aralık'tan Şubat'ın sonuna kadarki 2708 gününü içerir. Hiçbir gün eksik değildir. Bir kayıt bir gündür; tarihi, mm cinsinden yağışı ve iz miktarda yağmur için bir `T` işaretini verir. Yağışı 0'dan büyük olan bir gün yağışlıdır. Yağmurölçer 0.01 inçlik adımlarla ölçer, dolayısıyla en küçük yağışlı değer 0.3 mm'dir. İz miktarda yağış olan 98 gün kuru sayılır. 2708 günün 536'sı yağışlıdır, bu da $0.1979$ oranıdır, ve bir kış ortalama 236.7 mm yağmur getirir.

Zincir, aynı kıştaki ardışık gün ikililerini sayar. Böyle $2708 - 30 = 2678$ ikili vardır.

| | kuru güne | yağışlı güne |
| --- | --- | --- |
| kuru günden | 1879 | 269 |
| yağışlı günden | 265 | 265 |

Demek ki kuru bir günü $a = 269/2148 \approx 0.1252$ olasılıkla yağışlı bir gün, yağışlı bir günü ise $b = 265/530 = 0.5$ olasılıkla kuru bir gün izler. Bir yağışlı dönem ortalama 2 gün sürer. Zincirin durağan dağılımı yağışlı günlere $a/(a + b) \approx 0.2003$ oranını verir; gözlenen oran $0.1979$'dur. Zincirin dağılımı durağan dağılımına, $1 - a - b \approx 0.3748$ olmak üzere, $(1 - a - b)^n$ hızıyla yaklaşır. Bölüm 2 bu kaydı ergodik teorem için, Bölüm 7 ise, bir kıştaki yağışlı günlerin sayısı yoluyla, zincirler için merkezî limit teoremi için kullanır.

Lisans: kamu malı. Kayıtlar, Amerika Birleşik Devletleri hükûmetinin bir çalışması olan Amerika Birleşik Devletleri Ulusal Hava Durumu Servisi'nin kayıtlarıdır ve NOAA yukarıdaki kaynağın gösterilmesini ister.

## Londra üzerinde uçan bombalar

Clarke, güney Londra'nın bir bölgesini her biri çeyrek kilometrekare olan 576 kareye ayırdı ve her kareye düşen uçan bombaları saydı [@clarke1946]. `clarke1946.csv` dosyası onun tablosunu içerir. Bir kayıt, bir kare sınıfıdır: isabet sayısı, o kadar isabet alan karelerin sayısı ve Poisson dağılımının öngördüğü sayı. 537 isabet, kare başına $537/576 \approx 0.9323$ hızını verir.

| isabet | 0 | 1 | 2 | 3 | 4 | 5 ya da daha çok |
| --- | --- | --- | --- | --- | --- | --- |
| kareler | 229 | 211 | 93 | 35 | 7 | 1 |
| Poisson dağılımı | 226.74 | 211.39 | 98.54 | 30.62 | 7.14 | 1.57 |

Altı sınıfın ki-kare istatistiği $1.17$'dir. Bölüm 5 tabloyu düzlemdeki Poisson nokta süreçleri için kullanır.

Lisans: dosya, yayımlanmış bir tablonun sayılarını içerir; bunlar olgulardır, telif hakkı altında bir eser değildir. Makalenin metni kopyalanmamıştır.

## Büyük depremler

`earthquakes-m7.csv` dosyası, 1990'dan 2019'a kadar dünyada büyüklüğü 7 ya da daha fazla olan 457 depremi, Amerika Birleşik Devletleri Jeoloji Araştırmaları Kurumu'nun kataloğundan [@usgs2026] içerir. Bunların 427'sinin büyüklüğü 7 ile 7.99 arasındadır, 30'unun büyüklüğü 8 ya da daha fazladır. Bir kayıt bir depremdir; UTC cinsinden zamanı, enlemi, boylamı, km cinsinden derinliği, büyüklüğü, büyüklüğün türünü, katalogdaki kimliği ve yeri verir. 30 yıl boyunca yılda ortalama $15.23$ böyle deprem vardır ve örneklem varyansı $12.87$'dir. En azı, 7 deprem, 2017'de, en çoğu, 24 deprem, 2010'da olmuştur. Bölüm 5 sayıları Poisson dağılımına karşı ve büyüklükleri işaretler olarak test eder, Bölüm 7 ise depremler arasındaki süreleri bir yenileme süreci olarak kullanır. Bölüm 13 zamanları sabit bir hıza karşı test eder.

Lisans: kamu malı, Amerika Birleşik Devletleri hükûmetinin bir çalışması. Katalog, bir olayı indirme tarihinden sonra düzeltebilir, dolayısıyla yeni bir indirme dosyadan farklı olabilir.

## Kömür madenlerindeki felaketler

`coal.csv` dosyası, 15 Mart 1851'den 22 Mart 1962'ye kadar Britanya kömür madenlerinde 10 ya da daha çok insanı öldüren 191 patlamanın tarihlerini içerir. Liste Jarrett'ın listesidir [@jarrett1979] ve R paketi boot'taki kopyadan [@canty2025] alınmıştır. Bir kayıt bir felakettir ve tarihi ondalık yıl olarak verilir. Ondalık yıl, 31 Aralık 1850'den sonraki günlerin sayısının 365.25'e bölümünün 1851'e eklenmesiyle bulunur. 191 felaketin 125'i 1891'den önce olmuştur. İki felaket arasındaki ortalama aralık 213.4 gündür ve iki felaketin tarihi aynıdır: 6 Aralık 1875. Bölüm 5 tarihleri, hızı değişen ve bu hızı 1890 yakınında düşen bir Poisson süreci için kullanır. Bölüm 13'ün bir alıştırması, aralıkların dağılımlarının aynı olup olmadığını test eder.

Lisans: Unlimited; boot paketinin lisansı.

## Amerikalı erkeklerin oğulları

Lotka, Amerika Birleşik Devletleri'nin 1920'deki hayatta kalma ve doğum oranlarından, yeni doğan beyaz bir erkek çocuğun kaç oğlu olacağını hesapladı [@lotka1931]. `lotka1920.csv` dosyası onun tablosunu içerir: yeni doğan 10 000 erkek çocuktan, 0'dan 10'a kadar $k$ için, $k$ oğlu olacakların sayısı.

| oğul | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 10 000 çocukta | 4981 | 2103 | 1270 | 730 | 418 | 241 | 132 | 69 | 35 | 15 | 5 |

Sayıların toplamı, Lotka'nın yazdığı gibi, 9999'dur. Toplama, yani 9999'a bölmek, oğul sayısının bir dağılımını verir. Bu dağılımda hiç oğul olmamasının olasılığı $0.4981$, ortalama $1.1451$'dir. Ortalama 1'den büyüktür, dolayısıyla bir erkek soyunun sonsuza kadar yaşama olasılığı pozitiftir. Tükenme olasılığı, yani tablonun $f$ üreten fonksiyonu için $f(s) = s$ denkleminin en küçük kökü, Lotka'nın bulduğu gibi $0.8797$'dir. Lotka ikinci bir makalede [@lotka1931b] tabloya pürüzsüz bir dağılım da uydurdu; kitap onu kullanmaz. Bölüm 8 tabloyu soyadlarının tükenmesi için kullanır.

Lisans: dosya, yayımlanmış bir tablonun sayılarını içerir; bunlar olgulardır, telif hakkı altında bir eser değildir. Makalenin metni kopyalanmamıştır.

## Mauna Loa'da karbondioksit

`co2_mm_mlo.txt` dosyası, Mart 1958'den Aralık 2025'e kadar Hawaii'deki Mauna Loa'da havadaki karbondioksitin aylık ortalama derişimini, milyonda bir birim (ppm) cinsinden, içerir [@noaagml2026]. Mart 1958'den Nisan 1974'e kadarki aylar Scripps Oşinografi Enstitüsü'nden C. David Keeling'den, sonraki aylar NOAA'dan gelir. Bir kayıt bir aydır; yılı, ayı, ondalık tarihi, aylık ortalamayı ve mevsimsel döngüsü çıkarılmış ortalamayı verir. Sonra veri bulunan günlerin sayısı, günlerin standart sapması ve ortalamanın belirsizliği gelir. $-1$, $-9.99$ ya da $-0.99$ değeri, sayının bilinmediğini söyler.

Dosyada boşluksuz 814 ay vardır. İlk ortalama 315.71 ppm, son ortalama 427.49 ppm'dir. 1959'un on iki ayının ortalaması 315.98 ppm, 2025'inki 427.35 ppm'dir. Scripps'ten gelen 194 ay için günlerin sayısı, standart sapma ve belirsizlik bilinmemektedir. Dosyanın başlığının söylediği gibi, bazı aylar ara değerlemeyle doldurulmuştur. NOAA ayları için onları negatif bir standart sapma işaretler ve bunlar Aralık 1975 ve Nisan 1984'tür. Aralık 2022'den Temmuz 2023'ün başına kadarki veriler, Mauna Loa'nın püskürmesinden sonra, Maunakea'dan gelir. Bölüm 9 kayda bir eğilimi ve bir mevsimsel döngüsü olan bir Gauss süreci uydurur ve sonraki ayları öngörür.

Lisans: dosya, verilerin halka ve bilime serbestçe açık olduğunu söyler ve NOAA GML ile ortaklarının anılmasını ister.

## Simüle edilmiş veriler

Bir teorem bazen bilinen bir gerçeğe ihtiyaç duyar: hızları bilinen bir kuyruk, durağan dağılımı bilinen bir zincir ya da bir Brown yolu. O zaman kitap simüle edilmiş veriler kullanır. Bölüm 1 madenî para atışlarını ve bir Gauss rastgele yürüyüşünü simüle eder. Bölüm 2 ve 3 rastgele yürüyüşleri ve kuyrukları simüle eder, Bölüm 4 kart destelerini karıştırır, Bölüm 5-8 ise nokta süreçlerini, kuyrukları, yenilemeleri ve dallanma süreçlerini simüle eder. Bölüm 9-13 Gauss süreçlerini, Brown yollarını ve uzun rastgele yürüyüşleri simüle eder.

Metin, resim altı yazısı ve program bu verilere simüle edilmiş der ve her çalıştırma tohumunu sabitler, dolayısıyla her seferinde aynı sayıları verir. Bir Go programı bir tohum alır ve üretecini, P3'teki gibi, `math/rand/v2` paketinden `rand.New(rand.NewPCG(seed, 2026))` olarak kurar. Bir resim programı `numpy.random.default_rng(seed)` ile çizer. Bu yüzden bir resimdeki örneklemler, aynı tohumlu bir Go örneğininkilerden farklıdır. Metin tohumu ve çalıştırma sayısını verir ve her paketin testleri metnin yazdığı sayıları kontrol eder.
