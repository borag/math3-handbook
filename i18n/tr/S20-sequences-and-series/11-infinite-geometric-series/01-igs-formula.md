---
title: "Sonsuz bir geometrik serinin toplamı"
source: content/S20-sequences-and-series/11-infinite-geometric-series/01-igs-formula.md
source_hash: "2ae40cab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 5'te bir geometrik dizinin ilk $n$ terimini topladık. Şimdi bütün terimleri, @def:inf-sum tanımındaki anlamıyla toplayacağız. Her $\varepsilon > 0$ için, her $n \ge N$ için $|S_n - S| < \varepsilon$ olacak biçimde bir $N$ varsa $S$ sayısı bir serinin [[sum-of-infinite-series|toplamıdır]]. Burada $S_n$ sayıları [[series-partial-sum|kısmi toplamlardır]].

::: definition def:igs-series (Sonsuz geometrik seri)
Terimleri, ilk terimi $a$ ve oranı $r$ olan bir geometrik dizinin terimleri olan $a + ar + ar^2 + \dots$ [[infinite-series|sonsuz serisine]] **sonsuz geometrik seri** denir. Bu serinin kısmi toplamları $S_n = a + ar + \dots + ar^{n-1}$ olur.
:::

@thm:inf-halves teoremindeki $\frac12 + \frac14 + \frac18 + \dots$ Zenon serisinde $a = \frac12$ ve $r = \frac12$ olur. Bu serinin toplamı 1'dir. $1 - S_n = \frac{1}{2^n}$ farkı her adımda yarıya iner. Aynı fikir $-1$ ile 1 arasındaki her oran için işe yarar.

## Formül

::: theorem thm:igs-sum (Sonsuz bir geometrik serinin toplamı)
$|r| < 1$ olsun. O zaman $a + ar + ar^2 + \dots$ serisinin bir toplamı vardır ve şu eşitlik sağlanır:
$$ a + ar + ar^2 + \dots = \frac{a}{1 - r}. $$
:::

::: proof
$S = \frac{a}{1 - r}$ olsun. $r \ne 1$ olduğundan @thm:gsm-sum şunu verir:
$$ S_n = \frac{a(1 - r^n)}{1 - r} = S - \frac{a}{1 - r}\,r^n, \quad\text{yani}\quad S - S_n = \frac{a}{1 - r}\,r^n. $$
$a = 0$ ise her $S_n$ sıfırdır ve $S$ de sıfırdır. Şimdi $a \ne 0$ olsun. $b_n = \frac{ar}{1 - r}\,r^{n-1}$ farkları, oranı $r$ olan bir geometrik dizi oluşturur. $|r| < 1$ olduğundan @thm:gsq-size teoreminin 2. maddesi, her $\varepsilon > 0$ için öyle bir $N$ verir ki her $n \ge N$ için $|b_n| < \varepsilon$ olur. Böylece her $n \ge N$ için $|S_n - S| < \varepsilon$ olur ve $S$ serinin toplamıdır.
:::

Sözle söylersek: toplam, ilk terimin “1 eksi oran” sayısına bölümüdür. İspat toplamdan fazlasını verir: $n$ terimden sonraki tam farkı da verir:
$$ S - S_n = \frac{ar^n}{1 - r}. $$
Bu, dışarıda bıraktığımız ilk terim $ar^n$'in $1 - r$'ye bölünmesidir. $0 < r < 1$ ve $a > 0$ ise her fark pozitiftir. Bu yüzden kısmi toplamlar $S$'ye yukarı doğru tırmanır ve onu hiç geçmez. $r < 0$ ise farkın işareti her adımda değişir. Bu yüzden kısmi toplamlar $S$'nin bir yukarısına bir aşağısına sıçrar. @fig:igs-partial içindeki resim iki durumu da gösteriyor.

::: figure fig:igs-partial {fig=s20-igs-partial width=1}
İlk terim 1 iken $S_1$'den $S_8$'e kadar kısmi toplamlar (noktalar). (a) $r = \frac12$ için 2 değerindeki kesikli doğruya tırmanırlar. (b) $r = -\frac12$ için $\frac23$ değerindeki kesikli doğrunun yukarısına ve aşağısına sıçrarlar ve sıçramalar küçülür. (c) $r = -1$ için $1, 0, 1, 0, \dots$ olurlar ve hiçbir sayıya yaklaşmazlar.
:::

::: example ex:igs-alternate (Değişen işaretler)
$1 - \frac12 + \frac14 - \frac18 + \dots$ için $a = 1$ ve $r = -\frac12$ olur. Toplam $\frac{1}{1 + \frac12} = \frac23$ olur. Kısmi toplamlar $1$, $0.5$, $0.75$, $0.625$, $0.6875$, ... olur. $\frac23$'e olan her fark, bir önceki farkın yarısıdır ve işareti terstir.
:::

## Kaç terim yeter?

@thm:gsq-size teoreminin ispatı, hesap makinesi kullanmadan bir $N$ verir. $\frac{1}{|r|} = 1 + h$ yazın. Bernoulli eşitsizliği (@prop:dbl-bernoulli) $(1 + h)^n \ge 1 + nh$ verir, yani $|r|^n \le \frac{1}{1 + nh}$ olur.

::: example ex:igs-how-many (0.9 oranı)
$1 + 0.9 + 0.81 + \dots$ için toplam $\frac{1}{0.1} = 10$'dur ve $n$ terimden sonraki fark $\frac{0.9^n}{0.1} = 10 \cdot 0.9^n$ olur. Fark ne zaman $0.01$'den küçük olur? Burada $\frac{1}{0.9} = 1 + \frac19$ olduğundan $h = \frac19$ olur ve şu eşitsizlik geçerlidir:
$$ 10 \cdot 0.9^n \le \frac{10}{1 + \frac{n}{9}} = \frac{90}{9 + n}. $$
Bu, $9 + n > 9000$ olduğunda $0.01$'den küçüktür. Yani $n = 8992$ terim yeter. Hesap makinesi $0.9^{65} \approx 0.00106$ ve $0.9^{66} \approx 0.00096$ olduğunu gösterir. Yani 66 terim zaten yeter. Sınır kabadır ama bir $N$'nin var olduğunu ispatlar.
:::

## Toplamın olmadığı durum

::: proposition prop:igs-no-sum (Büyük bir oranda toplam yok)
$a \ne 0$ ve $|r| \ge 1$ olsun. O zaman $a + ar + ar^2 + \dots$ serisi [[divergent-infinite-series|ıraksaktır]].
:::

::: proof
Her terim için $|ar^{n-1}| = |a| \cdot |r|^{n-1} \ge |a|$ olur. Bu yüzden $\varepsilon = |a| > 0$ alınırsa hiçbir terim $\varepsilon$'dan küçük olmaz, yani terimler 0'a yaklaşmaz. @thm:inf-term-test gereğince serinin toplamı yoktur.
:::

$r = 1$ için $na$ kısmi toplamları sonsuza kadar büyür. $r = -1$ için kısmi toplamlar @prop:inf-jump ve @fig:igs-partial (c) içindeki gibi $a, 0, a, 0, \dots$ olur ve sonsuza kadar sıçrar.

::: pitfall pit:igs-minus-one ($1 + 2 + 4 + 8 + \dots$ toplamı $-1$'e eşit mi?)
Tom formülde $a = 1$ ve $r = 2$ yazar ve $\frac{1}{1 - 2} = -1$ bulur. Pozitif sayıların toplamı negatif olamaz. Kısmi toplamlar $2^n - 1$'dir ve sonsuza kadar büyür. @prop:igs-no-sum gereğince serinin toplamı yoktur ve @thm:igs-sum teoremindeki formül $r = 2$ için doğru değildir.
:::

Kısa bir yol da formülü verir. $S = a + ar + ar^2 + \dots$ ise $S = a + r(a + ar + \dots) = a + rS$ olur, yani $S = \frac{a}{1 - r}$ çıkar. $r = 2$ için aynı kısa yol $S = 1 + 2S$ ve $S = -1$ verir. Hata ilk adımdadır: bu yol $S$'yi bir sayı olarak alır, ama $r = 2$ için böyle bir sayı yoktur. Bu yüzden önce @thm:igs-sum ile toplamın var olduğunu ispatlayın. Ondan sonra bu kısa yol, formülü hatırlamanın iyi bir yoludur.

::: check chk:igs-formula
1. $6 + 2 + \frac23 + \dots$ toplamını bulun.
2. $5 - \frac54 + \frac{5}{16} - \dots$ toplamını bulun.
3. $1 - 1.1 + 1.21 - \dots$ serisinin toplamı var mı?
4. $1 + \frac13 + \frac19 + \dots$ için $S - S_n$ farkını ve bu farkın $0.001$'den küçük olduğu ilk $n$ değerini bulun.
:::
