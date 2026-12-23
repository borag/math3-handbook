---
title: "Church-Turing tezi"
source: content/F5-computability/04-partial-recursive/06-murec-church-turing.md
source_hash: "d54ee57e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1, algoritmalarla biçimsel olmayan anlamda başlamıştı: bir kişinin kalem ve kâğıtla, adım adım, hiçbir sezgi ve şans kullanmadan uygulayabileceği sonlu komut listeleri. Sonra hesaplanabilir fonksiyonları tek bir makineyle tanımlamıştı. Açık bırakılan soru, bu tanımın bütün algoritmaları yakalayıp yakalamadığıydı.

::: definition def:murec-church-turing (Church-Turing tezi) {lean="none: it is a thesis, not a mathematical statement"}
Bir $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ kısmi fonksiyonunun ancak ve ancak hesaplanabilirse, yani kısmi özyinelemeli ya da Turing hesaplanabilir ya da bir yazmaç programıyla hesaplanabilir ise bir algoritmayla hesaplanabileceğini söyleyen iddiaya **Church-Turing tezi** (Church-Turing thesis) denir.
:::

Bir yön, adı dışında her yönüyle bir teoremdir: yazmaç programı bir algoritmadır, dolayısıyla her hesaplanabilir fonksiyon bir algoritmayla hesaplanır. Öbür yön ise iddianın kendisidir. Kesin bir kavramı biçimsel olmayan bir kavramla karşılaştırır ve biçimsel olmayan bir kavramın, üzerinden bir şeyler ispatlayabileceğimiz bir tanımı yoktur. Bu yüzden tez bir teorem değildir. Bir kavramın çözümlenmesidir, tıpkı sürekli fonksiyonun $\varepsilon$ ve $\delta$ ile tanımı gibi. Tezi, karşılaştığımız her duruma uyduğu için ve lehindeki argümanlar iyi olduğu için kabul ederiz.

## Deliller

Deliller üç türlüdür.

1. *Modellerin uyumu.* 1934 ile 1937 arasında birbirinden bağımsız çalışan kişiler dört tanım verdi. İkisi, Herbrand ve Gödel'in denklem sistemleriyle tanımlanan genel özyinelemeli fonksiyonları [@godel1934] ile Church ve Kleene'nin λ-tanımlanabilir fonksiyonlarıdır [@church1936a]. Diğerleri, Turing'in makineleri [@turing1937] ve Post'un kombinatoryal süreçleridir [@post1936]. Kleene ve Turing ilk üçünün aynı fonksiyonları verdiğini ispatladı, Post'un modeli de Turing'inkine yakındır. Daha sonraki modeller, aralarında Minsky'nin ve Shepherdson ile Sturgis'in yazmaç makineleri de olmak üzere [@minsky1961; @shepherdson1963], @thm:murec-equivalence ile üçü için gösterildiği gibi yine aynı sınıfı verdi. @fig:murec-thesis haritayı çiziyor.
2. *Turing'in çözümlemesi.* Turing bir biçimcilikten yola çıkmadı. Kâğıt ve kalemle hesap yapan bir kişiden yola çıktı. Böyle bir kişinin aynı anda yalnızca sınırlı sayıda simgeyi gözleyebildiğini, yalnızca sonlu sayıda zihin durumunda bulunabildiğini ve yalnızca gözlediği şeyi değiştirdiğini savundu [@turing1937]. Bu sınırların her biri makinenin değil, insanın özelliğidir. Bunlara uyan bir makine onun makinesidir. Bu, tezin yalnızca henüz çürütülmediğini değil, doğru olduğunu savunan bir argümandır.
3. *Karşı örneğin olmaması.* Matematikte ve programlamada o günden beri karşılaşılan her algoritma, bu modellerden birinin programı olarak yazılmıştır. Daha güçlü bir adım eklemeye yönelik her girişim, örneğin belirlenimsizlik, birden çok şerit ya da belleğe rastgele erişim, Bölüm 2'nin birden çok şeritle yaptığı gibi eski modellere geri derlenmiştir.

::: figure fig:murec-thesis {fig=f5-murec-thesis width=1.0}
1930'ların ve sonraki yılların hesaplama modelleri, yıllarıyla birlikte; hepsi aynı kısmi fonksiyon sınıfını veriyor. Düz çizgiler derleyicilerle ispatlanmış denkliklerdir. 1936'da genel özyinelemeli ve λ-tanımlanabilir fonksiyonlar için olanı Kleene, 1937'de λ-tanımlanabilir fonksiyonlar ve kendi makineleri için olanı Turing ispatladı. Bu cildin modelleri için bunu Bölüm 2 ve @sec:murec-equivalence yapar. Her çizgi bir teoremdir; tez, ortadaki kutudan biçimsel olmayan algoritma kavramına atılan adımdır.
:::

## Tez ne değildir

Tez çoğu zaman bundan daha güçlü biçimde ifade edilir ve daha güçlü biçimler başka iddialardır.

- Tez, bir *algoritmanın* hesapladığı fonksiyonlarla ilgilidir, yani bir kişinin ilke olarak uygulayabileceği bir yöntemle. Fiziksel bir aygıtın neler yapabileceğiyle ilgili değildir. Her fiziksel sürecin bir Turing makinesiyle simüle edilip edilemeyeceği fizikle ilgili bir sorudur, çoğu zaman fiziksel Church-Turing tezi diye anılır ve hâlâ açıktır.
- Tez hızla ilgili değildir. @thm:murec-equivalence içindeki modeller birbirini büyük bir zaman kaybıyla simüle eder, @sec:murec-to-machines içindeki tablonun gösterdiği gibi. Hepsinin zamanda bir polinom farkıyla uyuştuğu iddiası başka bir tezdir ve Bölüm 14 ona döner.
- Tez her fonksiyonun hesaplanabilir olduğunu söylemez. Bölüm 1 programları saydı ve hiçbir programın hesaplamadığı fonksiyonlar buldu, Bölüm 6 ise doğal olanlarını bulur.
- Tez zihinler hakkında hiçbir şey söylemez. Turing'in çözümlemesi kuralları izleyen bir kişiyle ilgilidir, düşünen bir kişiyle değil.

## Gandy'nin ilkeleri

Turing'in çözümlemesi adım adım çalışan tek bir kişiyle ilgilidir. Bir makine paralel çalışabilir, birçok parçası aynı anda değişebilir ve Gandy bu durumda onu neyin sınırladığını sordu. Kesikli belirlenimci mekanizmalar için dört ilke ortaya koydu [@gandy1980]. Özetle, bir durumun sonlu sayıda parçayla sonlu bir tarifi vardır ve parçalar sınırlı sayıda düzeyde bir araya getirilir. Bir durum, sınırlı büyüklükteki parçalarıyla belirlenir. Her parçanın bir sonraki durumu yalnızca onun sınırlı bir komşuluğuna bağlıdır, buna yerel nedensellik denir. Bu ilkeleri sağlayan bir mekanizmanın yalnızca Turing hesaplanabilir fonksiyonları hesapladığını ispatladı. Dolayısıyla tez, parçaları sonlu ve yerel etki eden paralel makineleri de kapsar.

Hücresel otomat en basit örnektir. Her biri $0$ ya da $1$ olan bir hücre sırası aynı anda değişir ve her hücrenin yeni değeri kendi değerine ve iki komşusuna bağlıdır. @fig:murec-gandy, her hücreyi paralel olarak değiştiren 110 kuralının bir adımını gösteriyor. Cook bu kuralın herhangi bir Turing makinesini simüle edebildiğini ispatladı [@cook2004]. Onun simülasyonu, iki yanda uzaklarda sabit bir örüntüyü tekrarlayan sonsuz bir sıra gerektirir ve bunun yine de sonlu bir tarifi vardır. Yani 110 kuralı her hesaplanabilir fonksiyonu hesaplar ve böyle bir sırada tek bir adım da kendi başına hesaplanabilir olduğundan, Gandy'nin bu türden bütün mekanizmalar için söylediği gibi, fazlasını hesaplamaz.

::: figure fig:murec-gandy {fig=f5-murec-gandy width=1.0}
$16$ hücrelik bir sırada 110 kuralının bir adımı. Üstte kural bir tablo olarak: üç hücrelik sekiz komşuluğun her biri ortadaki hücrenin yeni değerini verir. $111$ komşuluğundan $000$'a doğru okunan $0, 1, 1, 0, 1, 1, 1, 0$ bitleri ikili sistemde $110$'u oluşturur. Altta bir sıra ve bir adım sonraki sıra; bütün hücreler, üstlerindeki üçer hücreden aynı anda güncellenir, uçların ötesi $0$ alınır. Kural yereldir ve sıra sonludur, Gandy'nin ilkelerinin gerektirdiği gibi.
:::

## Cilt tezi nasıl kullanıyor

Kesin konuşmak gerekirse, bir fonksiyonun hesaplanabilir olduğunun ispatı bir program vermelidir. Programlar uzundur ve @sec:murec-to-machines ne kadar uzun olduklarını gösterdi. Bu yüzden cildin geri kalanı bir algoritmayı çoğu zaman sözcüklerle, sonlu veri üzerinde bir adım listesi olarak anlatır ve fonksiyonun *teze göre* hesaplanabilir olduğunu söyler. Böyle bir ifade şu anlama gelir: bu tariften bir program yazılabilir ve okur onu Bölüm 1'den 4'e kadarki bölümlerin araçlarıyla, yani makrolar, kodlamalar ve minimizasyonla yazabilir. Bu, tutulabilecek bir sözdür, inanca başvuru değildir. Program önemli olduğunda metin onu yazar, Bölüm 6'nın evrensel program için yaptığı gibi.

::: check chk:murec-church-turing
1. Tezin hangi yönü bir teoremdir ve neden?
2. 110 kuralı $110$'u $1$'e, $100$'ü $0$'a götürür. @fig:murec-gandy içindeki tabloyu kullanarak $0\,0\,0\,1\,0\,0\,0$ sırasının bir adımını hesaplayın, uçların ötesi $0$ alınsın.
3. Bir metin bir fonksiyonun “teze göre” hesaplanabilir olduğunu söylüyor. Bu başvuruyu ortadan kaldırmak için ne yapmak gerekir?
:::
