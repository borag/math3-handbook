---
title: Hiçbir kod daha azını ödemez
source: content/P5-information-theory/06-universal-coding/04-lziv-price.md
source_hash: "80a9c159"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:lziv-kt kısmındaki tahmin edici, bilinmeyen bir madenî para için en çok $\frac12 \log n + 1$ bit öder. Daha akıllı bir dağılım daha iyisini, diyelim $\frac14 \log n$ biti başarabilir mi? Tek bir para için başarabilir: $q$ dağılımı $p_{0.3}$'ün kendisiyse $\theta = 0.3$ için hiçbir şey ödemez. Ama o zaman başka paralar için çok daha fazlasını öder. Her dağılımın bir parada, hatta bütün paralar üzerinden ortalamada, yaklaşık $\frac12 \log n$ bit ödediğini ispatlıyoruz.

## Bir ortalama için en iyi dağılım

$\theta$, $[0, 1]$ üzerinde düzgün dağılsın ve ortalama fazlalığı $\int_0^1 D(p_\theta \,\Vert\, q) \, d\theta$ en küçük olan $q$ dağılımını arayalım. Aday, $p_\theta$ dağılımlarının ortalamasıdır. @eq:lziv-uniform-mixture gereğince bu, @prop:lziv-two-part içindeki $q^*$ dağılımıdır.

::: lemma lem:lziv-mixture (Karışım en iyidir) {lean="none: not in Mathlib"}
$q$, $\{0, 1\}^n$ üzerinde bir dağılım olsun. O zaman
$$ \int_0^1 D(p_\theta \,\Vert\, q) \, d\theta = \int_0^1 D(p_\theta \,\Vert\, q^*) \, d\theta + D(q^* \,\Vert\, q) . $$ {#eq:lziv-compensation}
:::

::: proof
Bir kelime için $q(x^n) = 0$ ise $0 < \theta < 1$ için $D(p_\theta \,\Vert\, q) = \infty$'dur ve $D(q^* \,\Vert\, q) = \infty$'dur da. Şimdi $q > 0$ olsun. Her $\theta$ için
$$ D(p_\theta \,\Vert\, q) - D(p_\theta \,\Vert\, q^*) = \sum_{x^n} p_\theta(x^n) \log \frac{q^*(x^n)}{q(x^n)} . $$
olur. Bu, $\theta$'nın polinomlarının sonlu bir toplamıdır. $p_\theta(x^n)$'nin $\theta$ üzerinden integrali $q^*(x^n)$'dir, bu yüzden sağ tarafın integrali $D(q^* \,\Vert\, q)$'dur.
:::

Bir ıraksama en az 0 olduğundan (@thm:mutu-nonnegative) hiçbir dağılımın ortalama fazlalığı $q^*$'ınkinden küçük değildir. Demek ki yalnızca $q^*$'ın fazlalığına ihtiyacımız vardır ve bu hesaplanabilir. $K$, $\theta$ parasının $n$ atışındaki birlerin sayısı olsun. O zaman $k$ tane bir içeren her kelime için $p_\theta(x^n) \binom nk = \mathbb{P}(K = k)$'dir, bu yüzden şu elde edilir:
$$ D(p_\theta \,\Vert\, q^*) = \mathbb{E} \log \Big( (n + 1) \binom nK p_\theta(X^n) \Big) = \log (n + 1) - H(K) . $$ {#eq:lziv-mixture-redundancy}
Bunun anlamı açıktır. $q^*$ dağılımı sayım için $\log (n + 1)$ bit öder, $\theta$'yı bilen bir kodlayıcı ise bunun için $H(K)$ entropisini öderdi. $K$ sayımı genellikle ortalamasının $\sqrt n$'nin birkaç katı kadar yakınındadır, bu yüzden $H(K)$'nin $\log \sqrt n$'ye yakın olması beklenir.

::: lemma lem:lziv-binomial-entropy (Sayımın entropisi) {lean="none: not in Mathlib"}
$K$, $n \ge 1$ atışlı ve olasılığı $[0, 1]$'deki $\theta$ olan binom dağılımına sahip olsun. O zaman $H(K) \le \frac12 \log n + 1.9$'dur.
:::

::: proof
$K$'nin dağılımını çan biçimindeki ağırlıklarla karşılaştırıyoruz. $k = 0, \ldots, n$ için
$$ w(k) = e^{-2 (k - n \theta)^2 / n} , \qquad W = \sum_{k = 0}^n w(k) . $$
olsun. $w(k)/W$ sayıları bir dağılımdır. Gibbs eşitsizliği (@lem:entr-gibbs) şunu verir:
$$ H(K) \le \mathbb{E} \log \frac W{w(K)} = \log W + \frac{2 \log e}n \, \mathbb{E} (K - n \theta)^2 . $$
@thm:binomial-mean-variance gereğince son beklenen değer $n \theta (1 - \theta) \le \frac n4$'tür. Demek ki ikinci terim en çok $\frac12 \log e$'dir.

Geriye $W$'yi sınırlamak kalır. $w(t) = e^{-2 (t - n \theta)^2/n}$ fonksiyonu $t = n \theta$'ya kadar artar, ondan sonra azalır. Tepenin sağındaki bir $k$ tam sayısı için, $[k - 1, k]$ aralığı da tepenin sağındaysa, $w(k)$ en çok $w$'nin bu aralık üzerindeki integralidir. Aynısı solda $[k, k + 1]$ ile geçerlidir. Tepenin yanındaki bir ya da iki tam sayı kalır. Tepe $j$ ile $j + 1$ arasındaysa $[j, j + 1]$ üzerindeki integral en az $w(j)$ ile $w(j + 1)$'in küçüğüdür, büyüğü ise en çok 1'dir. Demek ki
$$ W \le 1 + \int_{-\infty}^\infty e^{-2 (t - n \theta)^2/n} \, dt = 1 + \sqrt{\frac{\pi n}2} , $$
olur; bu, $\frac n4$ varyansıyla @thm:normal-density-integrates teoreminden gelir. $1 \le \sqrt n$ olduğundan $\log W \le \frac12 \log n + \log \big( 1 + \sqrt{\pi/2} \big)$ elde ederiz. Sabitlerin toplamı $\log 2.2533 + \frac12 \log e = 1.172 + 0.721 < 1.9$'dur.
:::

@fig:lziv-binomial, sayımı $n$'nin iki değeri için ve $H(K)$ entropisini gösteriyor. $\theta = \frac12$ için lemmanın sınırı, büyük $n$ için gerçek değerin yaklaşık 0.85 bit üstündedir.

::: figure fig:lziv-binomial {fig=p5-lziv-binomial panels=2 width=1.0}
Sol: $\theta = 0.3$ için sayımların olasılıkları, $n = 25$ (daireler) ve $n = 100$ (noktalar) ile, $k - 0.3 n$'ye göre çizilmiş. Dört kat atış, tepeyi iki kat geniş ve yarı yükseklikte yapar ve bu bir bit daha entropidir. Sağ: sayımın iki maliyeti. Üstteki eğri $\log(n + 1)$, alttaki $\theta = \frac12$ için $H(K)$'dir. Aradaki fark, $q^*$'ın $\theta = \frac12$ için fazlalığıdır.
:::

::: theorem thm:lziv-minimax-lower (Bilinmeyen bir madenî paranın bedeli) {lean="none: not in Mathlib"}
$n \ge 1$ olsun ve $q$, $\{0, 1\}^n$ üzerinde herhangi bir dağılım olsun. O zaman
$$ \int_0^1 D(p_\theta \,\Vert\, q) \, d\theta \ge \frac12 \log n - 1.9 . $$ {#eq:lziv-lower}
olur. Demek ki bir $\theta$ parası için $D(p_\theta \,\Vert\, q) \ge \frac12 \log n - 1.9$'dur. Öte yandan Krichevsky ve Trofimov tahmin edicisi için, bütün $\theta$'larda $D(p_\theta \,\Vert\, q) \le \frac12 \log n + 1$'dir.
:::

::: proof
@lem:lziv-mixture gereğince integral en az $\int_0^1 D(p_\theta \,\Vert\, q^*) \, d\theta$'dır. @eq:lziv-mixture-redundancy ve @lem:lziv-binomial-entropy gereğince bu integralin altındaki fonksiyon en az $\log(n + 1) - \frac12 \log n - 1.9 \ge \frac12 \log n - 1.9$'dur. Bütün paraların fazlalığı daha küçük olsaydı integral bu sınırdan küçük olurdu. Üst sınır, @eq:lziv-red-reg ile birlikte @thm:lziv-kt teoremidir.
:::

Aynısı kodlar için de geçerlidir. @sec:lziv-redundancy kısmında gördüğümüz gibi, uzunlukları $\ell(x^n)$ olan, tek türlü çözülebilen bir kod için $\log \frac1{q(x^n)} \le \ell(x^n)$ olan bir $q$ dağılımı vardır. Demek ki bir para için ortalama uzunluk en az $n h(\theta) + \frac12 \log n - 1.9$'dur.

::: example ex:lziv-price (Bin atış)
$n = 1000$ olsun. Teorem $4.98 - 1.9 = 3.08$ bitlik alt sınırı verir. @eq:lziv-mixture-redundancy ile yapılan kesin bir hesap daha fazlasını söyler. $q^*$'ın ortalama fazlalığı 4.38 bittir, bu yüzden 1000 bitlik metinler üzerindeki her dağılım için fazlalığı en az 4.38 olan bir para vardır. Tahmin edici hiçbir zaman 5.81 bitten fazlasını ödemez. Bunu, sıfırlardan oluşan metnin kesin olduğu $\theta = 0$ için öder. Demek ki en kötü durumun mümkün olan en iyi değeri 4.38 ile 5.81 bit arasındadır.

Bunlar bütün metin için fazladan bitlerdir. Harf başına, bilinmeyen bir paranın bedeli yaklaşık 0.005 bittir.
:::

::: pitfall pit:lziv-price (Sınır en kötü para içindir)
Teorem her paranın $\frac12 \log n$ bit tuttuğunu söylemez. $p_{0.3}$ dağılımı $\theta = 0.3$'te hiçbir şey ödemez. Bir dağılım sonlu sayıda parayı kayırabilir ve bunların her birinde sabit sayıda bit ödeyebilir. Olamayacak şey, bütün paralarda küçük bir bedeldir.
:::

## Daha çok bilinmeyen sayı

Bir madenî paranın bir bilinmeyen sayısı vardır. $m$ harfli bir alfabeden bağımsız harfler üreten bir kaynağın $m - 1$ bilinmeyen sayısı vardır, çünkü olasılıkların toplamı 1'dir. Her harfin sayımına $\frac12$ ekleyen tahmin edicinin pişmanlığı en çok $\frac{m - 1}2 \log n$ ile yalnızca $m$'ye bağlı bir sabitin toplamıdır. @exr:lziv-letters, @sec:lziv-kt kısmının sonuçlarıyla bu biçimde bir sınır ispatlar. Öteki yönde, hiçbir dağılımın ilk terimi daha küçük değildir. Bunu ispatsız ifade ediyoruz: her sabit $m$ için en kötü fazlalığın mümkün olan en küçük değeri, $\frac{m - 1}2 \log n$ ile sınırlı bir sayının toplamıdır [@xiebarron2000].

Bitlerin $k$ mertebeli bir zincirinin, her bağlam için bir tane olmak üzere $2^k$ bilinmeyen sayısı vardır ve @eq:lziv-contexts içindeki bedeli yaklaşık $2^k \cdot \frac12 \log n$'dir. Rissanen, $r$ düzgün değişen bilinmeyen sayısı olan genel sınıflar için, burada sıralamadığımız koşullar altında bir alt sınır ispatladı. Her $\varepsilon > 0$ için, herhangi bir kodun bedeli, hacmi $n$ büyürken 0'a giden bir değerler kümesi dışında, en az $\frac{r - \varepsilon}2 \log n$'dir [@rissanen1984]. $k$ mertebeli zincirler, $r = 2^k$ ile böyle bir sınıftır.

Demek ki zengin bir sınıf pahalıdır. Bütün durağan kaynakların sınıfı bütün mertebelerin zincirlerini içerir. İspatlamadığımız bu alt sınır gereğince, sabit bir $c$ sayısıyla hiçbir $c \log n$ bedeli bu sınıfın tamamı için geçerli olamaz. Yine de her bir kaynak için entropi oranına ulaşabiliriz. Sonraki iki kısım bunu hepsi için tek bir yöntemle yapar.

::: check chk:lziv-price
1. $n = 1$ için $D(p_\theta \,\Vert\, q^*)$'yi hesaplayın. Hangi paralar için en büyüktür?
2. Kötü bir para bulmak için $\theta$ üzerinden ortalama neden yeter?
3. Bir $q$ dağılımı ağırlığının yarısını $p_{0.3}$'e, yarısını tahmin ediciye veriyor. $\theta = 0.3$'te en çok kaç bit, başka paralarda en çok kaç bit öder?
:::
