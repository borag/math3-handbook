---
title: "Yerleşmeyen kısmi toplamlar"
source: content/S20-sequences-and-series/10-infinite-sums/04-inf-no-sum.md
source_hash: "bf15be43"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir seri, kısmi toplamları iki sayı arasında kalsa bile ıraksak olabilir. Bu kısım böyle bir seriyi gösterir, sonsuz bir toplamda parantez kullanmaya karşı uyarır ve birçok ıraksak seriyi bir anda bulan bir test verir.

## Bir, sıfır, bir, sıfır

Şu serinin terimleri $a_k = (-1)^{k+1}$ biçimindedir:

$$ 1 - 1 + 1 - 1 + 1 - \dots $$

Kısmi toplamları $1, 0, 1, 0, \dots$ olur: tek $n$ için $S_n = 1$, çift $n$ için $S_n = 0$ olur. Kısmi toplamlar 0 ile 1 arasında kaldığı için her sayıyı aşacak kadar büyümez. Ama hiçbir zaman yerleşmez de, çünkü sonsuza dek iki değer arasında sıçrar (@fig:inf-zigzag).

::: proposition prop:inf-jump (Sıçrayan bir seri)
$1 - 1 + 1 - 1 + \dots$ serisi ıraksaktır.
:::

::: proof
Bir $S$ sayısının bu serinin toplamı olduğunu varsayalım. Hata payını $\varepsilon = \frac12$ alalım. Öyle bir $N$ vardır ki her $n \ge N$ için $|S_n - S| < \frac12$ olur. $n \ge N$ olan bir tek $n$ seçelim. O zaman $S_n = 1$ ve $S_{n+1} = 0$ olur, dolayısıyla $|1 - S| < \frac12$ ve $|0 - S| < \frac12$ olur. Birinci eşitsizlik $S > \frac12$ verir, ikincisi $S < \frac12$ verir. Bu imkânsızdır, bu yüzden serinin toplamı yoktur.
:::

::: figure fig:inf-zigzag {fig=s20-inf-zigzag width=0.7}
$1 - 1 + 1 - 1 + \dots$ serisinin kısmi toplamları 1 ile 0 arasında sıçrar. Bir $S$ sayısının çevresindeki genişliği 1 olan bir şerit, 1'deki noktaları ve 0'daki noktaları birlikte içine alamaz. Resimdeki şerit $S = \frac12$ çevresindeki şerittir ve bütün noktalar şeridin içinde değil, kenarlarındadır.
:::

::: pitfall pit:inf-brackets (Sonsuz bir toplamda parantezler)
Kenji parantezleri iki biçimde koyuyor:

$$ (1 - 1) + (1 - 1) + \dots = 0 + 0 + \dots = 0, \qquad 1 + (-1 + 1) + (-1 + 1) + \dots = 1 + 0 + 0 + \dots = 1. $$

Sonunda $0 = 1$ olduğu sonucuna varıyor. Hata şudur: parantezler seriyi değiştirir. Parantezli ilk serinin kısmi toplamları, eski serinin $S_2, S_4, S_6, \dots$ kısmi toplamlarıdır. İkincisininkiler ise $S_1, S_3, S_5, \dots$ kısmi toplamlarıdır. Yeni serilerin her birinin toplamı vardır, ama eski serinin toplamı yoktur. Bir serinin toplamı $S$ ise parantezler bu toplamı değiştiremez. Yeni serinin kısmi toplamları, eski kısmi toplamlardan bazılarıdır ve sırası aynıdır. Bu yüzden onlar da $S$'nin yakınında yerleşir. Iraksak bir seride ise parantezler birbirinden farklı cevaplar verebilir.
:::

## Toplamı olan bir serinin terimleri

Bir serinin toplamı varsa kısmi toplamları birbirine yaklaşır. Komşu iki kısmi toplam arasındaki fark bir terimdir, çünkü $a_n = S_n - S_{n-1}$ olur. Bu yüzden terimlerin küçülmesi gerekir.

::: theorem thm:inf-term-test (Toplamı olan bir serinin terimleri)
$a_1 + a_2 + \dots$ serisinin toplamı varsa terimleri 0'ın yakınında yerleşir: her $\varepsilon > 0$ için öyle bir $N$ vardır ki her $n \ge N$ için $|a_n| < \varepsilon$ olur.
:::

::: proof
Toplam $S$ olsun ve $\varepsilon > 0$ olsun. Öyle bir $M$ vardır ki her $n \ge M$ için $|S_n - S| < \frac\varepsilon2$ olur. $N = M + 1$ olsun. $n \ge N$ için hem $n$ hem $n - 1$ en az $M$'dir. Böylece şu eşitsizlik vardır:

$$ |a_n| = |S_n - S_{n-1}| = |(S_n - S) - (S_{n-1} - S)| \le |S_n - S| + |S_{n-1} - S| < \frac\varepsilon2 + \frac\varepsilon2 = \varepsilon. $$
:::

Teoremi ters yönde kullanırız: terimler 0'ın yakınında yerleşmiyorsa serinin toplamı yoktur.

::: example ex:inf-term-test (Hemen ıraksak)
$1 - 1 + 1 - \dots$ serisinin terimleri $1$ ya da $-1$'dir. Yani her $n$ için $|a_n| = 1$ olur ve terimler 0'ın yakınında yerleşmez. Seri ıraksaktır. Aynı test, @prop:inf-jump önermesinin ikinci bir ispatıdır.

$\frac12 + \frac23 + \frac34 + \dots = \sum_{k=1}^{\infty} \frac{k}{k + 1}$ serisinin terimleri $1 - \frac1{k + 1}$'dir ve 1'in yakınında yerleşir. Bu yüzden seri ıraksaktır. $0 + 0 + \dots$ dışındaki her aritmetik seri de bu testten geçemez. Bu da @ex:inf-arith örneği için ikinci bir ispat verir.
:::

::: pitfall pit:inf-converse (Küçük terimler yetmez)
Sara şöyle diyor: “$\frac1n$ terimleri 0'ın yakınında yerleşiyor, o hâlde harmonik serinin toplamı vardır.” Bu, @thm:inf-term-test teoremini yanlış yönde kullanmaktır. Teorem, bir toplam için terimlerin 0'ın yakınında yerleşmesinin gerekli olduğunu söyler. Bunun yeterli olduğunu söylemez. Harmonik serinin terimleri 0'ın yakınında yerleşir, ama @thm:inf-harmonic gereğince serinin toplamı yoktur. Bu test bir serinin ıraksak olduğunu ispatlayabilir. Bir serinin toplamı olduğunu hiçbir zaman ispatlayamaz.
:::

Şimdiye kadar üç tür davranış gördük. Kısmi toplamlar bir sayının yakınında yerleşebilir, her sayıyı aşacak kadar büyüyebilir ya da @fig:inf-zigzag içindeki gibi bunların hiçbirini yapmayabilir. Sonraki kısım, bütün terimler pozitif olduğunda üçüncü türün olamayacağını gösterir.

::: check chk:inf-no-sum
1. Terimleri sırayla $2$ ve $-3$ olan $2 - 3 + 2 - 3 + \dots$ serisinin ilk altı kısmi toplamını yazın. Serinin toplamı var mı?
2. @thm:inf-term-test teoremini kullanarak $\sum_{k=1}^{\infty} \frac{2k}{k + 3}$ serisinin ıraksak olduğunu gösterin.
3. Mai şöyle diyor: “$\sum_{k=1}^{\infty} \frac1{k^2}$ serisinin terimleri 0'ın yakınında yerleşiyor, o hâlde bu serinin toplamı vardır.” Mai'nin gerekçesi doğru mu?
4. $1 - 1 + 1 - 1 + \dots$ serisine parantezler koyarak $1 + 0 + 0 + \dots$ toplamını elde edin ve yeni serinin hangi kısmi toplamları koruduğunu söyleyin.
:::
