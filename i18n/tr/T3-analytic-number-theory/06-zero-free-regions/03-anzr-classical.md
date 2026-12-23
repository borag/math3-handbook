---
title: "Zeta için klasik bölge"
source: content/T3-analytic-number-theory/06-zero-free-regions/03-anzr-classical.md
source_hash: "3c6dc342"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Açı eşitsizliği

@thm:gz-no-zeros-line teoreminin ispatı, $\sigma = 1$ doğrusunu şu eşitsizlikle sıfırlardan arındırdı:
$$ 3 + 4 \cos\theta + \cos 2\theta = 2 (1 + \cos\theta)^2 \ge 0 . $$ {#eq:anzr-angle}
$\sigma > 1$ için $-\operatorname{Re} \frac{\zeta'}{\zeta}(\sigma + it) = \sum_n \Lambda(n) n^{-\sigma} \cos(t \log n)$'dir. Demek ki $\theta = t \log n$ ile @eq:anzr-angle, bütün gerçek $t$'ler için şunu verir:
$$ -3 \, \frac{\zeta'}{\zeta}(\sigma) - 4 \operatorname{Re} \frac{\zeta'}{\zeta}(\sigma + it) - \operatorname{Re} \frac{\zeta'}{\zeta}(\sigma + 2it) \ge 0 . $$ {#eq:anzr-three-four-one}
Eşitlik durumu önemlidir (@fig:anzr-trigonometric): $\sigma = 1$ yakınında bir sıfır, asalların çoğu için $\cos(\gamma \log p)$'nin $-1$'e yakın olmasını gerektirir ve o zaman $\cos(2\gamma \log p)$, $1$'e yakındır.

::: figure fig:anzr-trigonometric {fig=t3-anzr-trigonometric width=0.8}
$3 + 4\cos\theta + \cos 2\theta$ toplamı (düz çizgi) ve parçaları $3$ (noktalı), $4\cos\theta$ (kesikli) ve $\cos 2\theta$ (kesikli-noktalı). Toplam yalnızca $\theta = \pi$'de $0$'dır.
:::

$\sigma = 1 + \delta$ ve $\beta + i\gamma$ bir sıfır olsun. $1$'deki kutup, birinci terimde yaklaşık $\frac3\delta$ verir. Sıfır, ikinci terimde yaklaşık $-\frac{4}{\delta + 1 - \beta}$ verir. $1 - \beta$, $\delta$'dan çok daha küçükse toplam yaklaşık $-\frac1\delta$'dır ve bunun bedelini formülün kalanı ödemelidir. Kalanın büyüklüğü $\log|\gamma|$'dır. Demek ki $1 - \beta$, bir sabit bölü $\log|\gamma|$'dan küçük olamaz.

## Zeta için iki sınır

Sabit için bir sayı elde etmek üzere, sayılar içeren iki kestirime ihtiyacımız var. Birincisi şudur:
$$ - \frac{\zeta'}{\zeta}(\sigma) < \frac{1}{\sigma - 1} \qquad (1 < \sigma \le 2) . $$ {#eq:anzr-pole}
$x^{-\sigma}$ fonksiyonu dışbükeydir. Demek ki $[n, n + 1]$ üzerindeki integrali, iki uçtaki değerlerinin ortalamasından büyük değildir ve $n \ge 1$ üzerinden toplam $\zeta(\sigma) \ge \frac{1}{\sigma - 1} + \frac12$ verir. $x^{-\sigma} \log x$ fonksiyonu önce artar, sonra azalır ve en büyük değeri $\frac{1}{e\sigma}$'dır. Demek ki $n$ üzerinden toplamı en çok integrali artı bu değerdir ve $-\zeta'(\sigma) \le \frac{1}{(\sigma - 1)^2} + \frac{1}{e\sigma}$ olur. $\frac{1}{e\sigma} < \frac12 \le \frac{1}{2(\sigma - 1)}$ olduğundan bu, $\frac{1}{\sigma - 1} \zeta(\sigma)$'dan küçüktür.

İkincisi, $\zeta(s)$'nin @eq:anzr-center ile verilen disklerdeki büyüklüğü için bir sınırdır:
$$ |\zeta(s)| \le 2.4 \, |t|^{7/16} \qquad \big( \tfrac{9}{16} \le \sigma \le \tfrac{25}{16} , \ |t| \ge 13 \big) . $$ {#eq:anzr-zeta-size}
$t > 0$ olsun ve @eq:anzf-zeta-em içinde $K = 0$ ile en küçük $N \ge t$ tam sayısını alın. $n < N$ üzerinden toplam en çok $1 + \int_1^t x^{-9/16} dx = \frac{16}{7} t^{7/16} - \frac97$'dir. Sonraki iki terim en çok $\frac{(t + 1)^{7/16}}{t} + \frac12 t^{-9/16}$'dır ve bu $\frac97$'den küçüktür. @eq:anzf-em-bound gereğince kalan en çok şudur:
$$ \frac{|s| |s + 1|}{12 (\sigma + 1)} N^{-\sigma - 1} \le \frac{(t + 3)^2}{18.75} \, t^{-25/16} \le \frac{(16/13)^2}{18.75} \, t^{7/16} < 0.081 \, t^{7/16} . $$
Birlikte bu, $2.37 \, t^{7/16}$'dan küçüktür.

$\sigma > 1$ için ayrıca $\big| \frac{1}{\zeta(s)} \big| = \big| \sum_n \mu(n) n^{-s} \big| \le \zeta(\sigma)$ gerekir. $\sigma = \frac{17}{16}$'da bu en çok $1 + \frac{1}{\sigma - 1} = 17$'dir.

## Teorem

Pozitif bir $\eta$ fonksiyonuyla $\sigma \ge 1 - \eta(t)$ biçiminde olan ve $\zeta(s)$'nin hiçbir sıfırını içermeyen bir kümeye $\zeta(s)$'nin bir **sıfırsız bölge**si (zero-free region) denir.

::: theorem thm:anzr-zeta (Klasik bölge, de la Vallée Poussin)
Öyle bir $c > 0$ sabiti vardır ki, şu koşulu sağlayan bütün $s \neq 1$ için $\zeta(s) \neq 0$'dır:
$$ \sigma \ge 1 - \frac{c}{\log(|t| + 2)} . $$ {#eq:anzr-zeta}
$c = \frac{1}{4100}$ alınabilir.
:::

::: proof
*Alçak sıfırlar.* Bölge $\sigma > 0$ içindedir ve $\zeta$'nın $\sigma \ge 1$ olan sıfırı yoktur. Demek ki yalnızca aşikâr olmayan sıfırlar gerekir. @prop:anzf-no-low-zero gereğince bunlar için $|\gamma| > 14$'tür. Demek ki $1$'deki kutup disklerimize hiçbir zaman yaklaşmaz. $\zeta(\bar s) = \overline{\zeta(s)}$ olduğundan $\rho = \beta + i\gamma$, $\gamma > 14$ olan bir sıfır olsun. $\beta \ge \frac{13}{16}$ olduğunu varsayabiliriz, çünkü aksi hâlde ispatlanacak bir şey yoktur.

*Yerel formül.* @lem:anzr-local lemmasını $R = \frac12$ ve $s_0 = \frac{17}{16} + i\gamma$ merkeziyle kullanın. Büyük diskte yükseklikler $13$ ile $\gamma + \frac12$ arasındadır. @eq:anzr-zeta-size ve $\frac{1}{|\zeta(s_0)|} \le 17$ gereğince $M = M_1 = \log 40.8 + \frac{7}{16} \log(\gamma + \frac12)$ alabiliriz. $\rho$ sıfırının $s_0$'a uzaklığı en çok $\frac14$'tür. $0 < \delta \le \frac{3}{16}$ ile $\sigma = 1 + \delta$ olsun. @eq:anzr-one-sided içinde $\rho$ sıfırını tutun ve öbürlerini atın. $\frac{17}{16} + 2i\gamma$ merkezi için bütün sıfırları atın:
$$ -\operatorname{Re} \frac{\zeta'}{\zeta}(\sigma + i\gamma) \le 32 M_1 - \frac{1}{\sigma - \beta} , \qquad -\operatorname{Re} \frac{\zeta'}{\zeta}(\sigma + 2i\gamma) \le 32 M_2 , $$
burada $M_2 = \log 40.8 + \frac{7}{16} \log(2\gamma + \frac12)$'dir.

*Bir araya getirin.* $t = \gamma$'da @eq:anzr-three-four-one ile ve @eq:anzr-pole ile şunu elde ederiz:
$$ \frac{4}{\delta + 1 - \beta} < \frac3\delta + 32 (4 M_1 + M_2) . $$ {#eq:anzr-main-inequality}
$U = \log(\gamma + 2)$ olsun. O zaman $\log(2\gamma + \frac12) \le U + \log 2$'dir ve $4 M_1 + M_2 \le 5 \log 40.8 + \frac{7}{16} \log 2 + \frac{35}{16} U < 18.85 + 2.1875 \, U < 9U$ olur, çünkü $U > \log 16$ ve $6.8125 \cdot \log 16 = 18.88\ldots$'dir. Demek ki @eq:anzr-main-inequality içindeki son terim $288 U$'dan küçüktür.

*$\delta$'yı seçin.* $0$ ile $1$ arasında bir $u$ sayısıyla $\delta = \frac{u}{288 U}$ koyun. O zaman $\frac{4}{\delta + 1 - \beta} < \frac{3 + u}{\delta}$'dır, dolayısıyla
$$ 1 - \beta > \delta \Big( \frac{4}{3 + u} - 1 \Big) = \frac{u (1 - u)}{3 + u} \cdot \frac{1}{288 U} . $$ {#eq:anzr-choice}
Birinci çarpan $u = \sqrt{12} - 3 = 0.4641\ldots$'de en büyüktür ve orada $(2 - \sqrt3)^2 = 0.07179\ldots$'dur. Demek ki $1 - \beta > \frac{1}{4012 \, U} > \frac{1}{4100 \, U}$'dur ve gerektiği gibi $\delta < \frac{3}{16}$'dır.
:::

::: example ex:anzr-constant (Sabit nereden gelir)
$4100$'ü üç sayı verir. $32$ çarpanı $\frac{16}{R}$'dir. $9$, $\frac{4M_1 + M_2}{U}$ için sınırdır; bu oran $\gamma = 14$'te $8.905$'tir ve $\gamma \to \infty$ için $\frac{35}{16}$'ya iner. Üçüncüsü $(2 - \sqrt3)^{-2} = 13.93$'tür. Büyük yükseklikler için çarpım $32 \cdot \frac{35}{16} \cdot 13.93 = 975$'tir.
:::

Genel olarak, hiçbir zaman negatif olmayan bir $a_0 + a_1 \cos\theta + \dots$ trigonometrik toplamı, @eq:anzr-choice içinde $\frac{u (a_1 - a_0 - u)}{a_0 + u}$ çarpanına götürür. Programda bunun en büyük değeri ve en iyi $u$ vardır:

```go file=examples/T3/regions/regions.go region=gain
d := math.Sqrt(a1) - math.Sqrt(a0)
return d * d, math.Sqrt(a0) * d
```

Öbür katsayılar hatayı çarpar ve @exr:anzr-polynomials iki toplamı karşılaştırır. $a_1 > a_0$ koşulu gereklidir (@exr:anzr-coefficients).

## Daha iyi sabitler

Daha iyi yöntemler başka fikirler ekler ve hesaplanmış sıfırları kullanır. Kadiri 2005'te, $\zeta(s)$'nin
$$ \sigma \ge 1 - \frac{1}{5.69693 \, \log|t|} , \qquad |t| \ge 2 $$ {#eq:anzr-kadiri}
olan hiçbir sıfırı olmadığını ispatladı [@kadiri2005]. Bunu ispatsız ifade ediyoruz. Tablo genişlikleri karşılaştırır.

| $t$ | $10^3$ | $10^6$ | $10^{12}$ |
|---|---|---|---|
| $\frac{1}{5.69693 \log t}$ | $0.0254$ | $0.0127$ | $0.00635$ |
| $\frac{1}{4100 \log(t + 2)}$ | $0.0000353$ | $0.0000177$ | $0.00000883$ |

İki sabitten biri öbürünün $720$ katıdır, ama biçim aynıdır: $t$'nin karesi alınınca genişlik yarıya iner.

::: check chk:anzr-classical
1. İspat $2\gamma$ yüksekliğini neden kullanır ki?
2. @eq:anzr-main-inequality içinde $4$ yerine $3$ koyun. O zaman eşitsizlik ne söyler?
3. $\sigma \ge \frac{9}{16}$ ve büyük $|t|$ için $|\zeta(s)| \le e^{\sqrt{\log|t|}}$ olduğunun bilindiğini varsayın. İspat hangi genişliği verirdi?
:::
