---
title: Makinelerden önce algoritmalar
source: content/F5-computability/01-register-machines/01-rgm-algorithms.md
source_hash: "bd567b8b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İnsanlar, kimse bir hesaplama kuralının ne olduğunu tanımlamadan önce binlerce yıl boyunca sabit kurallarla hesap yaptı. Bu kısımda bu tür üç kurala, bir tanımı gerekli kılan 1928 tarihli soruya ve tanımın neyi sağlaması gerektiğine bakıyoruz.

## Üç eski algoritma

Öklid'in *Elements* adlı eserinin VII. kitabı, iki sayının en büyük ortak bölenini sabit bir komut listesiyle bulur [@heath1908, Cilt 2, Kitap VII, Önerme 2]. Kalanlı biçimiyle şöyledir.

::: example ex:rgm-euclid
$a$ ve $b$ doğal sayıları için $\gcd(a, b)$ değerini bulmak için:

1. $b = 0$ ise cevap $a$'dır; durun;
2. $(a, b)$ ikilisini $(b, r)$ ile değiştirin. Burada $r$, $a$'nın $b$'ye bölümünden kalandır. Sonra 1. adıma gidin.

$84$ ve $36$ için ikililer $(84, 36)$, $(36, 12)$ ve $(12, 0)$'dır, bu yüzden $\gcd(84, 36) = 12$ olur. Çalışma her girdi için durur, çünkü ikinci sayı 2. adımdan her geçişte azalır ve doğal sayılardan oluşan azalan bir dizi sonludur.
:::

Okuldaki alt alta çarpma ikinci bir örnektir. Onluk tabanda yazılmış iki sayıyı, rakamların çarpım tablosu, elde kuralı ve satırları toplama kuralıyla çarpar. Eratosthenes kalburu üçüncüsüdür. $N$'ye kadar olan asal sayıları listelemek için $2, 3, \dots, N$ sayılarını yazın ve üzeri çizilmemiş her sayı için, kendisinden büyük katlarının üzerini çizin. Geriye kalan sayılar asal sayılardır.

Bu üç kuralın ortak bir biçimi vardır. Her biri sonlu bir metindir. Her biri sonlu nesneler üzerinde, yani sayılar ya da basamak listeleri üzerinde, ayrık adımlarla çalışır. Her adım, metin ve eldeki nesneler tarafından belirlenir. İçinde seçim de şans da yoktur. Metni izleyen kişinin problemi kavramasına gerek yoktur, yalnızca dikkatli olması yeterlidir. Her çalışma ya bir cevapla durur ya da sürer. Metin, adım sayısı ya da nesnelerin büyüklüğü için önceden bir sınır belirlemez.

Bu türden sonlu bir komut listesine **algoritma** (algorithm) denir. Algoritma sonlu veriler üzerinde ayrık adımlarla işler, her adım komutlar ve eldeki veriler tarafından belirlenir ve duran bir çalışma bir cevap verir. Bu bir betimlemedir, henüz bir tanım değildir. Belirli hiçbir komutu adlandırmaz ve “tarafından belirlenir” ifadesinin ne demek olduğunu söylemez.

## Karar problemi

1928'de Hilbert ve Ackermann yeni bir kapsamda bir algoritma istedi [@hilbert1928]. *Entscheidungsproblem* adlı karar problemi, birinci mertebeden mantığın herhangi bir formülünü alıp onun geçerli olup olmadığına sonlu sayıda adımda karar veren bir algoritma ister. Onu matematiksel mantığın ana problemi olarak adlandırdılar. Önerme mantığı için böyle bir algoritma vardır: F2'nin doğruluk tablosu (@alg:plf-truth-table), bir formülün $n$ değişkeninin $2^n$ atamasının hepsini dolaşır ve formülü her birinde hesaplar.

F2'den Gödel'in tamlık teoremi, istenenin yarısını verir: bir formül geçerliyse, bütün türetimler üzerinde yapılan bir arama sonlu sayıda adımda bir türetim bulur. Formül geçerli değilse arama hiç bitmez. Bir algoritmanın iki durumda da cevap vermesi gerekir.

Church ve Turing 1936'da karar probleminin çözümü olmadığını ispatladı [@church1936; @turing1937]. F2 bu sonucu @cor:inc-church olarak belirtir ve “karar verilebilir” sözcüğünü gayriresmî bir anlamda alarak eksiklik teoreminden ispatlar. Bu cilt, anlamı kesin kılar.

## Neden bir tanım gerekir

Bir problemin algoritması olduğunu göstermek için bir algoritma yazmak ve onun çalıştığını kontrol etmek yeter. Bunun için kimsenin genel bir tanıma ihtiyacı yoktur. Bir problemin algoritması olmadığını göstermek için bütün algoritmalar hakkında bir ifadeyi ispatlamak gerekir ve bu, bütün algoritmaların sınıfının bir tanımını ister. Bir tanım, zıt yönlere çeken iki isteği karşılamalıdır:

1. Hakkında teorem ispatlayacak kadar dar olmalıdır: nesneleri basit ve türce az olmalıdır, böylece hepsi hakkında aynı anda akıl yürütülebilsin.
2. Henüz kimsenin yazmadığı algoritmalar dahil her algoritmayı kapsayacak kadar geniş olmalıdır. Aksi hâlde, tanımın hiçbir nesnesinin bir problemi çözmediğini gösteren bir ispat, genel olarak algoritmalar hakkında hiçbir şey söylemez.

Bu bölüm, birinci isteği, programları üç tür komuttan oluşan bir makineyle karşılar. İkinci istek ispatlanamaz, çünkü “her algoritma” matematiksel bir sınıf değildir. Bölüm 2 ile 5 arası bunu destekleyen bulgular sunar: dört farklı biçimde tanımlanan dört hesaplama modeli tamamen aynı fonksiyonları hesaplar. Bölüm 4'teki Church-Turing tezinin içeriği budur.

Bir algoritmanın betimlemesinin iki özelliği hemen önem kazanacak. Zaman ya da bellek için önceden belirlenmiş bir sınır yoktur, bu yüzden bir çalışma sonsuza kadar sürebilir ve bir tanım buna izin vermelidir. Sonsuza kadar süren bir çalışma cevap vermez, bu yüzden algoritmaların hesapladığı fonksiyonlar, çalışmanın durduğu yerde tanımlı olan kısmi fonksiyonlardır.

::: check chk:rgm-algorithms
1. @ex:rgm-euclid örneğindeki algoritmayı $105$ ve $45$ için çalıştırın ve ikilileri listeleyin.
2. “Bir formülün geçerli olup olmadığına karar vermek için bütün yorumlarına bakın” kuralında, bir algoritmanın betimlemesinin hangi özelliği sağlanmaz?
3. Bütün türetimler üzerinde yapılan bir arama, birinci mertebeden mantıkta geçerliliğe neden karar vermez?
:::
