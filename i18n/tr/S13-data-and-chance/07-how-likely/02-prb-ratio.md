---
title: Oran olarak olasılık
source: content/S13-data-and-chance/07-how-likely/02-prb-ratio.md
source_hash: "b99ad2e0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai'nin torbasında 6 pul var ve bunların 3'ü kırmızı. S8'de kırmızı gelme olasılığının “6'da 3” olduğunu söylemiştiniz. Yani kırmızı pullar bütün pulların yarısıdır ve birçok çekilişin yaklaşık yarısında kırmızı gelmelidir. Şimdi bu sayıyı kesin biçimde tanımlıyor ve ona bir işaret veriyoruz.

## Bir olayın olasılığı

Olay, bir deneyde gerçekleşebilecek bir durumdur. Mai'nin torbası için “kırmızı” ya da bir zar için “çift sayı” bir olaydır. Her olay bazı çıktılarda gerçekleşir, diğerlerinde gerçekleşmez. “Çift sayı” olayı 2, 4 ve 6 çıktılarında gerçekleşir. Bu çıktıların olayın içinde olduğunu söyleriz.

::: definition def:prb-probability (Olasılık) {lean="none: the school definition of the probability of an event as a ratio of counts of equally likely outcomes, the uniform measure on a finite set"}
Çıktıları eş olasılıklı bir deney ve bir A olayı alın. A içindeki çıktıların sayısının bütün çıktıların sayısına bölümüne A olayının **olasılık** denir. Bunu $P(A)$ ile yazarız:
$$P(A) = \frac{\text{şu olaydaki çıktıların sayısı: } A}{\text{bütün çıktıların sayısı}}.$$
:::

$P$ harfi “probability” sözcüğünü, yani olasılığı temsil eder. $P(A)$ ifadesini “A'nın olasılığı” diye okuruz. Harf yerine olayı sözcüklerle de yazabiliriz: $P(\text{kırmızı})$ ya da $P(\text{çift sayı})$ gibi.

Olasılık, S9'daki [[part-to-whole-ratio|parçanın bütüne oranı]]dır: parça olay içindeki çıktılardır, bütün ise bütün çıktılardır. Her oran gibi, olasılık da kesir, ondalık gösterim ya da [[percent|yüzde]] olarak yazılabilir.

::: example ex:prb-bag (Mai'nin torbası)
Torbada eş olasılıklı 6 pul var. Bunların 3'ü kırmızı, 2'si mavi, 1'i yeşil. Buna göre
$$P(\text{kırmızı}) = \frac{3}{6} = \frac{1}{2} = 0.5 = 50\%,$$
ayrıca $P(\text{mavi}) = \tfrac{2}{6} = \tfrac{1}{3}$ ve $P(\text{yeşil}) = \tfrac{1}{6}$. Bunlar @fig:prb-opening içindeki üç noktadır.
:::

Bir çark için @sec:prb-outcomes içindeki eşit parçaları kullanırız. @fig:prb-spinners ile gösterilen çarkın dört eşit parçası var ve kırmızı bunlardan ikisini kaplıyor. Bu yüzden $P(\text{kırmızı}) = \tfrac{2}{4} = \tfrac{1}{2}$ olur. Bu, dairenin kırmızı olan payıdır.

## Daha ince çıktılar aynı olasılığı verir

Çarkı 8 eşit parçaya da bölebilirdik. O zaman kırmızı bunlardan 4'ünü kaplar ve $P(\text{kırmızı}) = \tfrac{4}{8}$ olur. Bu da yine $\tfrac{1}{2}$'dir. Bu bir rastlantı değildir. Sıradaki önerme, çıktılar eş olasılıklı kaldığı sürece olasılığın çıktıları ne kadar ince böldüğümüze bağlı olmadığını gösterir.

::: proposition prop:prb-finer (Çıktıları eşit parçalara bölmek)
$n$ eş olasılıklı çıktısı olan bir deney ve bunlardan $a$ tanesini içeren bir A olayı alın. Her çıktıyı $k$ tane daha küçük çıktıya bölün; böylece $k \times n$ küçük çıktının hepsi eş olasılıklı olsun. O zaman A olayı küçük çıktılardan $k \times a$ tanesini içerir ve olasılığı aynı kalır:
$$\frac{k \times a}{k \times n} = \frac{a}{n}.$$
:::

::: proof
A içindeki $a$ çıktının her biri $k$ küçük çıktı olur, bu yüzden A olayı $k \times a$ küçük çıktı içerir. Toplam $k \times n$ küçük çıktı vardır. $\dfrac{k \times a}{k \times n}$ kesrinin payında ve paydasında ortak çarpan $k$ vardır, bu yüzden bu kesir $\dfrac{a}{n}$ kesrine eşittir. Bunlar S9'daki [[equivalent-ratios|denk oranlar]]dır.
:::

Aynı önerme Mai'nin torbasını da açıklar. Her puldan bir tane daha koyarsa torbada 6 kırmızı, 4 mavi ve 2 yeşil pul olur. Her rengin olasılığı aynı kalır.

::: example ex:prb-letters (STATISTICS sözcüğünden bir harf)
STATISTICS sözcüğünün on harfi on eşit karta yazılmıştır ve Leo bakmadan bir kart çekiyor. $P(\text{T})$ ve $P(\text{ünlü})$ değerlerini bulun.

Adım 1. Çıktılar 10 karttır ve eş olasılıklıdır.

Adım 2. Her olaydaki kartları sayın. Harfler S, T, A, T, I, S, T, I, C, S. T harfi 3 kartta var. Ünlüler A, I ve I'dır ve 3 kartta bulunur.

Adım 3. Bütün kartların sayısına bölün: $P(\text{T}) = \tfrac{3}{10} = 0.3 = \%30$ ve $P(\text{ünlü}) = \tfrac{3}{10} = \%30$.

Adım 4. Kontrol edin: S 3 kartta, T 3 kartta, A 1 kartta, I 2 kartta ve C 1 kartta var ve $3 + 3 + 1 + 2 + 1 = 10$.
:::

::: example ex:prb-rain (Örnek olmayan bir durum: yağmur yağar ya da yağmaz)
Leo şöyle diyor: “Yarın ya yağmur yağar ya da yağmaz. Bu iki çıktı eder, o hâlde $P(\text{yağmur}) = \tfrac{1}{2}$.” Tanım burada geçerli değildir. Yağmur ve yağmursuzluk eş olasılıklı değildir: kurak bir ayda yağmur nadirdir, yağışlı bir ayda yaygındır. Yağmur olasılığı, Bölüm 8'deki gibi birçok günün verisinden gelir; iki çıktının sayılmasından gelmez.
:::

::: pitfall pit:prb-part-part (Kırmızının bütüne değil, maviye oranı)
Bir torbada 2 kırmızı ve 3 mavi pul var. Leo $P(\text{kırmızı}) = \tfrac{2}{3}$ yazıyor. Kırmızı pulları mavi pullara bölmüş, yani parçanın parçaya oranını almış. Olasılık parçayı bütünle karşılaştırır: $P(\text{kırmızı}) = \tfrac{2}{2 + 3} = \tfrac{2}{5}$. Her zaman bütün çıktıların sayısına bölün.
:::

::: check chk:prb-ratio
1. Bir zar atılıyor. $P(\text{4'ten büyük bir sayı})$ değerini kesir ve yüzde olarak bulun.
2. Bir torbada 4 kırmızı, 5 beyaz ve 1 siyah pul var. $P(\text{beyaz})$ ve $P(\text{siyah})$ değerlerini bulun.
3. Bir çarkın 8 eşit parçası var: 3 sarı, 4 mavi ve 1 kırmızı. $P(\text{mavi})$ değerini ondalık gösterim olarak bulun.
4. Bir sınıfta 12 kız ve 18 erkek öğrenci var. Rastgele bir öğrenci seçiliyor. Leo $P(\text{kız}) = \tfrac{12}{18}$ olduğunu söylüyor. Hatasını ve doğru olasılığı bulun.
:::
