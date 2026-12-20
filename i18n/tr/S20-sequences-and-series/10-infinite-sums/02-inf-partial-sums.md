---
title: "Kısmi toplamlar ve bir serinin toplamı"
source: content/S20-sequences-and-series/10-infinite-sums/02-inf-partial-sums.md
source_hash: "14f2d124"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, bitmeyen bir toplama bir anlam verir. Fikir @sec:inf-zeno kısmından geliyor: ilk $n$ terimi toplayın ve $n$ büyüdükçe bu toplamların nereye gittiğini sorun.

## Seriler ve kısmi toplamlar

::: definition def:inf-series (Sonsuz seri ve kısmi toplamlar)
$a_1, a_2, a_3, \dots$ bir dizi olsun. $\sum_{k=1}^{\infty} a_k$ biçiminde de yazılan $a_1 + a_2 + a_3 + \dots$ ifadesine **sonsuz seri** denir. Serinin $n$. **kısmi toplam**ı, ilk $n$ teriminin toplamıdır:

$$ S_n = a_1 + a_2 + \dots + a_n = \sum_{k=1}^{n} a_k. $$
:::

Toplam sembolünün üstündeki $\infty$ işareti, terimlerin sonu gelmeden sürdüğünü söyler. Bu işaret bir sayı değildir ve onu hiçbir zaman $k$'nin yerine yazmayız. $S_1, S_2, S_3, \dots$ kısmi toplamları yeni bir dizi oluşturur. Her kısmi toplam sonlu bir toplamdır, bu yüzden Bölüm 3, 5 ve 6'daki araçlar ona uygulanabilir. Ayrıca şu eşitlik vardır:

$$ S_n = S_{n-1} + a_n \quad \text{şu değerler için: } n \ge 2, $$

çünkü $n$. kısmi toplam, kendinden önceki kısmi toplama bir terim daha ekler.

## Bir serinin toplamı

::: definition def:inf-sum (Bir serinin toplamı)
$a_1 + a_2 + a_3 + \dots$ bir seri, $S$ de bir sayı olsun. Serinin kısmi toplamları $S$'nin yakınında yerleşiyorsa $S$ sayısına bu **serinin toplamı** denir. Yerleşmek şu demektir: her $\varepsilon > 0$ hata payı için öyle bir $N$ doğal sayısı vardır ki şu eşitsizlik sağlanır:

$$ |S_n - S| < \varepsilon \quad \text{şu değerlerin her biri için: } n \ge N. $$

O zaman serinin bir toplamı var deriz ve $a_1 + a_2 + a_3 + \dots = S$ ya da $\sum_{k=1}^{\infty} a_k = S$ yazarız.
:::

$|S_n - S|$ sayısı, sayı doğrusunda $S_n$ ile $S$ arasındaki uzaklıktır. Yani $|S_n - S| < \varepsilon$ eşitsizliği, $S_n$'nin $S - \varepsilon$ ile $S + \varepsilon$ arasındaki şeritte olduğunu söyler. Tanımı bir oyun gibi okuyabilirsiniz. Arkadaşınız istediği kadar küçük bir $\varepsilon$ hata payı söyler. Siz de öyle bir $N$ yeri bulmalısınız ki bütün kısmi toplamlar oradan başlayarak şeritte kalsın. Her hata payı için kazanabiliyorsanız $S$ toplamdır. Daha küçük bir hata payı genellikle daha büyük bir $N$ gerektirir.

Bölüm 1, bir sayının yakınında yerleşen dizileri sözcüklerle anlattı. Yukarıdaki tanım, kısmi toplamlar dizisi için aynı şeyi sembollerle söyler.

::: theorem thm:inf-halves (Zenon'un serisi)
$$ \frac12 + \frac14 + \frac18 + \dots = 1. $$
:::

::: proof
@prop:dmn-halves gereğince $S_n = 1 - \frac1{2^n}$ olur, dolayısıyla $|S_n - 1| = \frac1{2^n}$ olur. $\varepsilon > 0$ bir hata payı olsun ve $N > \frac1\varepsilon$ olan bir $N$ doğal sayısı seçin. Tümevarımla her $n \ge 1$ için $2^n \ge n + 1$ olur, çünkü $2^{n+1} = 2 \cdot 2^n \ge 2n + 2 \ge n + 2$ olur. Böylece her $n \ge N$ için şu eşitsizlik vardır:

$$ |S_n - 1| = \frac1{2^n} \le \frac1{2^N} < \frac1N < \varepsilon. $$
:::

@fig:inf-band içindeki resim, oyunun bir turunu $\varepsilon = 0.05$ hata payıyla gösteriyor.

::: figure fig:inf-band {fig=s20-inf-band width=0.65}
Zenon'un serisinin $n = 1, \dots, 12$ için $S_n = 1 - \frac1{2^n}$ kısmi toplamları. Taralı şerit $0.95$ ile $1.05$ arasındaki sayıları içerir; bu, $\varepsilon = 0.05$ hata payının şerididir. $n = 5$'ten başlayarak her kısmi toplam şeridin içindedir.
:::

İspat işe yarayan bir $N$ verir, ama çoğu zaman daha küçük bir $N$ de işe yarar. $\varepsilon = 0.05$ için $\frac1{2^n} < 0.05$, yani $2^n > 20$ olmalıdır. Buna göre en küçük seçim $N = 5$ olur (@fig:inf-band). $\varepsilon = 0.001$ için $2^n > 1000$ olmalıdır, yani $N = 10$ olur.

::: example ex:inf-unit (Teleskop gibi katlanan birim kesirler)
Bölüm 6, @ex:sig-unit-fractions örneğinde şu eşitliği buldu:

$$ \frac1{1 \cdot 2} + \frac1{2 \cdot 3} + \dots + \frac1{n(n + 1)} = 1 - \frac1{n + 1}. $$

Bu yüzden $\sum_{k=1}^{\infty} \frac{1}{k(k + 1)}$ serisinin kısmi toplamları $S_n = 1 - \frac1{n + 1}$ olur ve $|S_n - 1| = \frac1{n + 1}$ olur. Bir $\varepsilon$ hata payı için $N > \frac1\varepsilon$ olan bir $N$ doğal sayısı seçin. $n \ge N$ için $\frac1{n + 1} < \frac1N < \varepsilon$ olur. Demek ki serinin toplamı 1'dir. $\varepsilon = 0.01$ için $n + 1 > 100$ olmalıdır, yani kısmi toplamlar $n = 100$'den başlayarak şeritte kalır. Bu seri şeride Zenon'un serisinden çok daha geç girer.
:::

::: example ex:inf-thirds (Devirli bir ondalık gösterim)
$0.333\dots$ ondalık gösterimi $0.3 + 0.03 + 0.003 + \dots$ serisidir. Kısmi toplamları, $a = 0.3$ ve $r = 0.1$ olan bir geometrik seridir. Bu yüzden @thm:gsm-sum gereğince şu eşitlik vardır:

$$ S_n = 0.3 \cdot \frac{1 - 0.1^n}{1 - 0.1} = \frac13\left(1 - \frac1{10^n}\right). $$

Böylece $\left|S_n - \frac13\right| = \frac1{3 \cdot 10^n} < \frac1{10^n}$ olur. Bu sayı, $10^n > \frac1\varepsilon$ olduğunda $\varepsilon$'dan küçüktür. Toplam $\frac13$'tür.
:::

## Toplamlar için kurallar

Bir serinin iki toplamı olabilir mi? Cevap hayırdır. İspat, ortak noktası olmayan iki şerit kullanır.

::: proposition prop:inf-unique (En çok bir toplam)
Bir serinin en çok bir toplamı vardır.
:::

::: proof
$S$ ve $T$ sayılarının ikisinin de serinin toplamı olduğunu ve $S < T$ olduğunu varsayalım. $\varepsilon = \frac{T - S}{2}$ olsun ve $S$ ile $T$'nin orta noktası $m = \frac{S + T}{2}$ olsun. Öyle bir $N_1$ vardır ki $n \ge N_1$ için $|S_n - S| < \varepsilon$ olur. Öyle bir $N_2$ de vardır ki $n \ge N_2$ için $|S_n - T| < \varepsilon$ olur. $n$, hem $N_1$'den hem $N_2$'den büyük olsun. O zaman $S_n < S + \varepsilon = m$ ve $S_n > T - \varepsilon = m$ olur. Hiçbir sayı hem $m$'den küçük hem $m$'den büyük olamaz, bu yüzden bu imkânsızdır.
:::

Serilerin toplamları, Bölüm 6'daki sonlu toplam kurallarına uyar.

::: proposition prop:inf-rules (Toplamlar ve çarpanlar)
$\sum_{k=1}^{\infty} a_k = A$ ve $\sum_{k=1}^{\infty} b_k = B$ olsun, $c$ de bir sayı olsun. O zaman şu eşitlikler vardır:

$$ \sum_{k=1}^{\infty} (a_k + b_k) = A + B \quad \text{ve} \quad \sum_{k=1}^{\infty} c\,a_k = cA. $$
:::

::: proof
$S_n$ ve $T_n$ iki serinin kısmi toplamları olsun. @prop:sig-add gereğince $\sum (a_k + b_k)$ serisinin kısmi toplamları $S_n + T_n$'dir. $\varepsilon > 0$ olsun. $N$ sayısını, her $n \ge N$ için $|S_n - A| < \frac\varepsilon2$ ve $|T_n - B| < \frac\varepsilon2$ olacak kadar büyük seçin. $S_n + T_n$ ile $A + B$ arasındaki uzaklık, iki uzaklığın toplamından büyük değildir. Bu yüzden $n \ge N$ için şu eşitsizlik vardır:

$$ |(S_n + T_n) - (A + B)| \le |S_n - A| + |T_n - B| < \frac\varepsilon2 + \frac\varepsilon2 = \varepsilon. $$

@prop:sig-factor gereğince $\sum c\,a_k$ serisinin kısmi toplamları $c S_n$'dir. $c = 0$ ise bunların hepsi 0'dır. $c \ne 0$ ise $N$ sayısını, $n \ge N$ için $|S_n - A| < \frac{\varepsilon}{|c|}$ olacak biçimde seçin. O zaman $|cS_n - cA| = |c| \cdot |S_n - A| < \varepsilon$ olur.
:::

Örneğin $\frac32 + \frac34 + \frac38 + \dots = 3 \cdot 1 = 3$ olur. Şu eşitlik de vardır:

$$ \sum_{k=1}^{\infty} \left(\frac1{2^k} + \frac1{k(k + 1)}\right) = 1 + 1 = 2. $$

::: pitfall pit:inf-reach (Toplam bir kısmi toplam değildir)
Tom şöyle diyor: “$0.999\dots$ sayısı 1'den biraz küçüktür. $0.9$, $0.99$, $0.999$ ve öteki bütün sayılar 1'den küçüktür.” Her kısmi toplam 1'den küçüktür, ama toplam, kısmi toplamlardan biri değildir. Toplam, kısmi toplamların yakınında yerleştiği sayıdır. @thm:gsm-sum gereğince $0.9 + 0.09 + 0.009 + \dots$ serisinin kısmi toplamları $1 - \frac1{10^n}$'dir ve bunlar 1'in yakınında yerleşir. Yani $0.999\dots = 1$ olur. @prop:inf-rules önermesiyle $0.333\dots = \frac13$ eşitliğini 3 ile çarparak da bunu bulabilirsiniz.
:::

::: check chk:inf-partial-sums
1. $\sum_{k=1}^{\infty} \frac{1}{k(k + 1)}$ serisinin ilk dört kısmi toplamını kesir olarak yazın.
2. $\sum_{k=1}^{\infty} \frac{1}{k(k + 1)}$ serisi ve $\varepsilon = 0.001$ hata payı için, @def:inf-sum tanımında işe yarayan en küçük $N$ sayısını bulun.
3. @prop:inf-rules önermesini kullanarak $\frac52 + \frac54 + \frac58 + \dots$ serisinin toplamını bulun.
4. $0.777\dots$ sayısını bir seri olarak yazın. @thm:gsm-sum ile kısmi toplamları için bir formül bulun, sonra serinin toplamını bulun.
:::
