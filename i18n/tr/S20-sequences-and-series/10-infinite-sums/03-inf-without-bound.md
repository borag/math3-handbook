---
title: "Sınırsız büyüyen toplamlar"
source: content/S20-sequences-and-series/10-infinite-sums/03-inf-without-bound.md
source_hash: "007baae6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı serilerin toplamı yoktur, çünkü kısmi toplamları her sayıyı aşacak kadar büyür. Bu kısım böyle serilere bir ad verir ve aritmetik seriler arasında bu tür serileri bulur. Sonra harmonik seriye geçer: bu serinin terimleri küçülür, ama kısmi toplamları yine de sınırsız büyür.

## Her sayıyı aşan kısmi toplamlar

$1 + 1 + 1 + \dots$ serisinin kısmi toplamları $S_n = n$'dir. Bir $S$ sayısının bu serinin toplamı olduğunu varsayın. Hata payını $\varepsilon = 1$ alın. $n > S + 1$ olan her $n$ için $S_n = n$ kısmi toplamı $S + 1$'den büyüktür, yani $S - 1$ ile $S + 1$ arasındaki şeridin dışındadır. Bu yüzden hiçbir $N$ işe yaramaz ve $S$ toplam değildir.

::: definition def:inf-divergent (Iraksak seri)
Toplamı olmayan bir seriye **ıraksak seri** denir. Seri ıraksar da deriz.
:::

$1 + 1 + 1 + \dots$ için kullandığımız akıl yürütme, kısmi toplamları her sayıyı aşacak kadar büyüyen her seri için geçerlidir.

::: proposition prop:inf-beyond (Sınırsız büyüyen kısmi toplamlar)
Her $M$ sayısı için, her $n \ge N$ için $S_n > M$ olacak biçimde bir $N$ bulunduğunu varsayın. O zaman seri ıraksaktır.
:::

::: proof
$S$ bir sayı olsun ve $M = S + 1$ alın. Her $n \ge N$ için $S_n > S + 1$ olacak biçimde bir $N$ vardır. Yani $\varepsilon = 1$ hata payıyla, $N$'den başlayarak kısmi toplamlar $S$'nin çevresindeki şeridin dışında kalır. $N$'den sonraki hiçbir kısmi toplam şeridin içinde değildir, bu yüzden $S$ serinin toplamı değildir. Bu, her $S$ sayısı için doğrudur, dolayısıyla serinin toplamı yoktur.
:::

Kısmi toplamlar aynı biçimde her sayının altına iniyorsa seri yine ıraksaktır. İspat aynıdır, yalnızca $M = S - 1$ alınır.

::: example ex:inf-arith (Aritmetik seriler)
$a_1, a_2, \dots$ ortak farkı $d > 0$ olan bir aritmetik dizi olsun. @prop:ari-unbounded gereğince öyle bir $K$ vardır ki her $k \ge K$ için $a_k > 1$ olur. Bu yüzden $n \ge K$ için $S_n$ kısmi toplamı en az $S_{K-1} + (n - K + 1)$ olur ve bu sayı her sayıyı aşacak kadar büyür. @prop:inf-beyond gereğince seri ıraksaktır. Örneğin @thm:gau-sum gereğince $3 + 7 + 11 + \dots$ serisinin kısmi toplamları $S_n = n(2n + 1)$'dir. $d < 0$ ise kısmi toplamlar her sayının altına iner. $d = 0$ ise $S_n = n a_1$ olur. Yani toplamı olan tek aritmetik seri $0 + 0 + 0 + \dots$ serisidir.
:::

## Harmonik seri

Şu seri harmonik seridir:

$$ 1 + \frac12 + \frac13 + \frac14 + \dots = \sum_{k=1}^{\infty} \frac1k $$

Bu serinin terimleri küçülür ve $H_n$ kısmi toplamları yavaş büyür.

| $n$ | 1 | 2 | 4 | 8 | 10 | 100 | 1000 | $10^6$ |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| $H_n$ | $1$ | $1.5$ | $2.083$ | $2.718$ | $2.929$ | $5.187$ | $7.485$ | $14.393$ |

Tablo, kısmi toplamların bir sayıya yaklaştığını söylüyor gibi görünür. $n = 1000$'den $n = 1\,000\,000$'a kadar 7'den az artarlar. Ama Nicole Oresme'nin 1350 dolaylarında ispatladığı gibi, her sayıyı aşarlar [@mazet2003, s. 70-71]. Onun fikri, terimleri her birinin toplamı en az $\frac12$ olan gruplara ayırmaktır (@fig:inf-oresme):

$$ 1 + \frac12 + \underbrace{\frac13 + \frac14}_{\ge\, 2 \cdot \frac14} + \underbrace{\frac15 + \frac16 + \frac17 + \frac18}_{\ge\, 4 \cdot \frac18} + \underbrace{\frac19 + \dots + \frac1{16}}_{\ge\, 8 \cdot \frac1{16}} + \dots $$

::: figure fig:inf-oresme {fig=s20-inf-oresme width=0.8}
$k = 1, \dots, 16$ için $\frac1k$ terimleri, sütunlar olarak. $2^{m} + 1$'den $2^{m+1}$'e kadar olan her sütun grubu sırayla boyalıdır. Her gruptaki kesikli çizgi, grubun son sütununun yüksekliğindedir. Grubun her sütunu bu çizgiye ulaşır, bu yüzden grup toplama en az $\frac12$ ekler.
:::

::: theorem thm:inf-oresme (Oresme'nin gruplaması)
Her $m \ge 0$ doğal sayısı için şu eşitsizlik geçerlidir:

$$ H_{2^m} = 1 + \frac12 + \dots + \frac1{2^m} \ge 1 + \frac m2. $$
:::

::: proof
$m$ üzerinde tümevarım kullanırız. Başlangıç adımı: $m = 0$ için $H_1 = 1 = 1 + \frac02$ olur.

Tümevarım adımı. Bir $m \ge 0$ için $H_{2^m} \ge 1 + \frac m2$ olduğunu varsayın. $H_{2^{m+1}}$ kısmi toplamı, $H_{2^m}$'ye $\frac1{2^m + 1}$'den $\frac1{2^{m+1}}$'e kadar olan terimleri ekler. Bu terimlerden $2^{m+1} - 2^m = 2^m$ tane vardır ve her biri en az sonuncusu, yani $\frac1{2^{m+1}}$ kadardır. Böylece bu terimler en az $2^m \cdot \frac1{2^{m+1}} = \frac12$ ekler ve şu eşitsizlik elde edilir:

$$ H_{2^{m+1}} \ge 1 + \frac m2 + \frac12 = 1 + \frac{m + 1}2. $$

Tümevarımla eşitsizlik her $m \ge 0$ için geçerlidir.
:::

::: theorem thm:inf-harmonic (Harmonik seri ıraksar)
$1 + \frac12 + \frac13 + \dots$ harmonik serisi ıraksaktır.
:::

::: proof
Terimler pozitiftir, bu yüzden kısmi toplamlar artar: $H_{n+1} = H_n + \frac1{n+1} > H_n$. $M$ bir sayı olsun ve $m > 2M$ olan bir $m$ doğal sayısı seçin. O zaman @thm:inf-oresme gereğince $H_{2^m} \ge 1 + \frac m2 > M$ olur. Her $n \ge 2^m$ için $H_n \ge H_{2^m} > M$ olur. @prop:inf-beyond gereğince seri ıraksaktır.
:::

## Harmonik seri ne kadar yavaş büyür?

$1 + \frac{18}{2} = 10$ olduğundan teorem, $n = 2^{18} = 262\,144$'ten başlayarak $H_n \ge 10$ olduğunu söyler. Aslında $H_n$, 10'u ilk kez $n = 12\,367$'de aşar. 100'ü aşmak için $10^{43}$'ten fazla terim gerekir. Grupları öbür yönde kurmak bir üst sınır verir: $H_{2^m} \le 1 + m$ (@exr:inf-upper). Yani $H_{2^m}$, $1 + \frac m2$ ile $1 + m$ arasındadır. Kısmi toplamlar $2^m$ gibi değil, üs olan $m$ gibi büyür.

Daha keskin bir sonuç da vardır. Leonhard Euler, 1734'te yazdığı bir makalede $H_n - \ln n$ farkının bir sabite yaklaştığını gösterdi ve bu sabiti beş ondalık basamağa kadar hesapladı [@euler1740]. Bugün şöyle yazarız:

$$ H_n \approx \ln n + 0.5772. $$

| $n$ | 10 | 100 | 1000 | $10^6$ |
|:-:|:-:|:-:|:-:|:-:|
| $H_n - \ln n$ | $0.6264$ | $0.5822$ | $0.5777$ | $0.5772$ |

@fig:inf-harmonic-log içindeki resim, kısmi toplamları $y = \ln x + 0.5772$ eğrisiyle karşılaştırıyor.

::: figure fig:inf-harmonic-log {fig=s20-inf-harmonic-log width=0.65}
Harmonik serinin $n = 1, \dots, 40$ için $H_n$ kısmi toplamları (noktalar) ve $y = \ln x + 0.5772$ eğrisi. Noktalar yavaş yükselir ama hiç durmaz ve eğriye yaklaşır.
:::

Bunu burada ispatlamıyoruz. Logaritma her sayıyı aşacak kadar büyür, ama yavaş büyür: $\ln n > 100$ için $n > e^{100}$ gerekir. Harmonik seri bir uyarıdır: bir kısmi toplamlar tablosu, bir serinin toplamı olup olmadığını gösteremez.

::: check chk:inf-without-bound
1. $2 + 2 + 2 + \dots$ serisinin kısmi toplamlarını yazın. Serinin neden toplamı olmadığını @prop:inf-beyond ile açıklayın.
2. $5 + 8 + 11 + \dots$ serisinin kısmi toplamları için bir formül bulun. Kısmi toplamlar hangi $n$'den başlayarak 1000'den büyüktür?
3. @thm:inf-oresme teoremini kullanarak $H_n > 6$ olan bir $n$ doğal sayısı verin.
4. Ayşe şöyle diyor: “Harmonik serinin terimleri 0'a gidiyor, bu yüzden serinin toplamı vardır.” Ayşe'nin dediği doğru mu? Bir gerekçe verin.
:::
