---
title: İki teklik teoremi
source: content/N23-special-functions-asymptotics-approximation/01-gamma-and-beta/02-gmfn-bohr-mollerup.md
source_hash: "dbd758a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Logaritması dışbükey olan fonksiyonlar

::: definition def:gmfn-log-convex (Logaritmik dışbükey fonksiyon) {lean="none: Mathlib has no name for this property"}
$I$ bir aralık olsun. $\ln f$, $I$ üzerinde dışbükeyse $f \colon I \to (0, \infty)$ fonksiyonuna **logaritmik dışbükey fonksiyon** (log-convex function) denir. Bu şu demektir:
$$ f\big( \lambda x + (1 - \lambda) y \big) \le f(x)^\lambda f(y)^{1 - \lambda} \qquad \text{şu değerlerin her biri için: } x, y \in I \text{ ve } 0 \le \lambda \le 1 . $$ {#eq:gmfn-log-convex}
:::

Sağ taraf ağırlıklı bir geometrik ortalamadır. Üstel fonksiyonun dışbükeyliği gereğince (@prop:jensen-finite) en çok $\lambda f(x) + (1 - \lambda) f(y)$ aritmetik ortalamasıdır. Demek ki logaritmik dışbükey bir fonksiyon dışbükeydir. Karşıtı yanlıştır: $f(x) = x$, $(0, \infty)$ üzerinde dışbükeydir, $\ln x$ ise içbükeydir.

$f$ açık bir aralıkta iki kez türevlenebilirse $(\ln f)'' = (f'' f - f'^2) / f^2$'dir. Demek ki @prop:convex-second-derivative gereğince $f$ ancak ve ancak $f'' f \ge f'^2$ ise logaritmik dışbükeydir.

::: proposition prop:gmfn-gamma-log-convex (Gama fonksiyonu logaritmik dışbükeydir) {lean="none: the tie to Real.convexOn_log_Gamma comes with the Lean module"}
$\Gamma$ fonksiyonu $(0, \infty)$ üzerinde logaritmik dışbükeydir.
:::

::: proof
$x, y > 0$ ve $0 < \lambda < 1$ olsun. Euler integralinde integrandı iki çarpana ayırırız:
$$ \Gamma\big( \lambda x + (1 - \lambda) y \big) = \int_0^\infty \big( t^{x - 1} e^{-t} \big)^\lambda \big( t^{y - 1} e^{-t} \big)^{1 - \lambda} \, dt . $$
Eşlenik $\frac1\lambda$ ve $\frac{1}{1 - \lambda}$ üsleriyle Hölder eşitsizliğini (@thm:lsp-holder) uygularız. Sağ taraf en çok $\Gamma(x)^\lambda \Gamma(y)^{1 - \lambda}$'dır. $\lambda = 0$ ve $\lambda = 1$ için ispatlanacak bir şey yoktur.
:::

## Bohr ve Mollerup teoremi

$n \ge 1$ ve $x > 0$ için şu olsun:
$$ L_n(x) = \frac{n^x \, n!}{x (x + 1) \cdots (x + n)} . $$ {#eq:gmfn-gauss-quotient}
Bu, Gauss'un limit formülündeki (@eq:gz-gauss) kesirdir. Sıradaki ispat onu yeniden, yalnızca dışbükeylikten bulur.

::: theorem thm:gmfn-bohr-mollerup (Bohr ve Mollerup) {lean="none: the tie to Real.eq_Gamma_of_log_convex comes with the Lean module"}
$f \colon (0, \infty) \to (0, \infty)$, $f(1) = 1$ ve her $x > 0$ için $f(x + 1) = x f(x)$ olan logaritmik dışbükey bir fonksiyon olsun. O zaman $(0, \infty)$ üzerinde $f = \Gamma$'dır.
:::

Bu, **Bohr-Mollerup teoremi**dir (Bohr-Mollerup theorem). N5'te @exr:gz-bohr-mollerup alıştırması olarak vardır. Burada tam ispatı veririz, çünkü bölüm hem teoremi hem de ispatındaki eşitsizlikleri kullanır.

Plan şudur. İki tam sayı arasındaki bir aralıkta $\ln f$'nin eğimleri, yalnızca faktöriyellerin belirlediği iki eğim arasında kalır. Aralığı çok sağda, iki eğimin neredeyse eşit olduğu yerde alırız. Sonra $f(x + 1) = x f(x)$ kuralı sonucu $(0, 1]$'e geri taşır. @fig:gmfn-chords ilk durum olan $n = 1$ için iki eğimi gösterir.

::: figure fig:gmfn-chords {fig=n23-gmfn-chords width=0.72}
$[1, 3]$ üzerinde $\ln \Gamma$ fonksiyonu (kalın) ve onu $[2, 3]$ üzerinde aralarına alan iki doğru. Alttaki doğru $1$ ve $2$'deki noktalardan geçer ve eğimi $\ln 1 = 0$'dır. Üstteki doğru $2$ ve $3$'teki noktalardan geçer ve eğimi $\ln 2$'dir. $x = 2.4$'te değerler $0$, $\ln \Gamma(2.4) = 0.2169$ ve $0.4 \ln 2 = 0.2773$'tür.
:::

::: proof
$g = \ln f$ olsun. Kural, her $m \ge 1$ tam sayısı için $f(m) = (m - 1)!$ verir, dolayısıyla $g(m + 1) - g(m) = \ln m$'dir. $n \ge 1$ ve $0 < x \le 1$ sabitleyin.

*İki eğim.* $n$, $n + 1$, $n + 1 + x$ ve $n + 2$ noktalarının hepsi pozitiftir. Dışbükey $g$ fonksiyonunun kirişlerinin eğimleri artar (@lem:mvt-three-chords); bunu önce $n < n + 1 < n + 1 + x$ noktaları, sonra $n + 1 < n + 1 + x \le n + 2$ noktaları için kullanırız. Demek ki
$$ \ln n \le \frac{g(n + 1 + x) - g(n + 1)}{x} \le \ln (n + 1) . $$
$x = 1$ için ikinci eşitsizlik bir eşitliktir. $x$ ile çarpar, $g(n + 1) = \ln n!$ ekler ve üstel fonksiyonu uygularız:
$$ n^x \, n! \le f(n + 1 + x) \le (n + 1)^x \, n! . $$ {#eq:gmfn-two-slopes}

*$(0, 1]$'e dönüş.* Kural $n + 1$ kez kullanılınca $f(n + 1 + x) = x (x + 1) \cdots (x + n) f(x)$ verir. Bu çarpıma böleriz:
$$ L_n(x) \le f(x) \le L_n(x) \Big( 1 + \frac1n \Big)^x . $$ {#eq:gmfn-gauss-bounds}

*Limit.* $n \to \infty$ iken $(1 + \frac1n)^x \to 1$ olduğundan $L_n(x)$ sayıları yakınsar ve $0 < x \le 1$ için $f(x) = \lim_{n \to \infty} L_n(x)$'tir. Limit $f$'ye bağlı değildir. $\Gamma$ fonksiyonu, @prop:gmfn-gamma-log-convex gereğince, bütün hipotezleri sağlar, dolayısıyla $(0, 1]$ üzerinde $f = \Gamma$'dır. Kural bundan sonra $(1, 2]$ üzerinde, $(2, 3]$ üzerinde ve böyle devam ederek $f = \Gamma$ verir.
:::

İspat teoremden fazlasını verir. @eq:gmfn-gauss-bounds içinde $f = \Gamma$ alabiliriz.

::: corollary cor:gmfn-gauss-bounds (Gama fonksiyonu için sınırlar) {lean="none: Mathlib has no statement with these two sides"}
$0 < x \le 1$ ve her $n \ge 1$ tam sayısı için
$$ L_n(x) \le \Gamma(x) \le L_n(x) \Big( 1 + \frac1n \Big)^x . $$
:::

::: example ex:gmfn-gamma-half (Yarımdaki değer için sınırlar)
$x = \frac12$ olsun. $n = 1$ için $L_1(\frac12) = \frac{1}{\frac12 \cdot \frac32} = \frac43$'tür ve üst sınır $\frac43 \sqrt2 = 1.8856$'dır. $n = 10$ için sınırlar $1.70928$ ve $1.79270$, $n = 100$ için $1.76584$ ve $1.77465$'tir. Kesin değer $\Gamma(\frac12) = \sqrt\pi = 1.7724539$'dur. İki sınırın oranı $(1 + \frac1n)^{1/2} \approx 1 + \frac{1}{2n}$'dir. Demek ki 100 çarpan yaklaşık iki doğru ondalık basamak verir. @sec:gmfn-computing kısmında daha hızlı yöntemler vardır.
:::

::: pitfall pit:gmfn-convex-not-enough (Fonksiyonun kendisinin dışbükeyliği yetmez)
$f$'nin dışbükey olması yetmez. $\varepsilon > 0$ ile $f(x) = \Gamma(x) (1 + \varepsilon \sin 2\pi x)$ olsun. O zaman
$$ \frac{f''}{\Gamma} = \frac{\Gamma''}{\Gamma} \, (1 + \varepsilon \sin 2\pi x) + 4\pi \varepsilon \, \frac{\Gamma'}{\Gamma} \cos 2\pi x - 4\pi^2 \varepsilon \sin 2\pi x . $$
$\varepsilon = 0.005$ için bu, @exr:gmfn-digamma-shape alıştırmasının gösterdiği gibi, her $x > 0$ için pozitiftir. Demek ki $f$ dışbükeydir, $f(1) = 1$ ve $f(x + 1) = x f(x)$'tir, ama $f \ne \Gamma$'dır. Teorem gereğince $\ln f$ dışbükey değildir. Bu teoremi kullanan bir ispatta logaritmayı kontrol edin.
:::

## Wielandt teoremi

Karmaşık düzlemde dışbükeylik yoktur. Onun yerini bir sınır alır.

::: theorem thm:gmfn-wielandt (Wielandt) {lean="none: Mathlib does not have this theorem"}
$F$, $\operatorname{Re} z > 0$ yarı düzleminde holomorf olsun, orada $F(z + 1) = z F(z)$ olsun ve $F$, $1 \le \operatorname{Re} z < 2$ şeridinde sınırlı olsun. O zaman $\operatorname{Re} z > 0$ için $F(z) = F(1) \Gamma(z)$'dir.
:::

Plan, $v = F - F(1) \Gamma$ farkına bakmaktır. Bu farkın 1'deki değeri 0'dır ve bu, $\Gamma$'da bulunan bütün kutupları yok eder. Demek ki $v$ bir tam fonksiyondur. Sonra $v$'den, bütün düzlemde sınırlı olan bir tam fonksiyon kurarız ve Liouville teoremi ispatı bitirir. @fig:gmfn-strip sınırın şeritten şeride nasıl taşındığını gösterir.

::: figure fig:gmfn-strip {fig=n23-gmfn-strip width=0.8}
Hipotezdeki $1 \le \operatorname{Re} z < 2$ şeridi (koyu) ve iki yanındaki şeritler. $v(z) = v(z + 1)/z$ kuralı sınırı bir adım sola taşır. $0 \le \operatorname{Re} z \le 1$ şeridinde $|z| < 1$ yarım diski için ayrı bir gerekçe gerekir, çünkü $1/z$ orada büyüktür. Noktalar $0, -1, -2$ noktalarıdır; oralarda $\Gamma$'nın kutupları vardır, $v$'nin yoktur.
:::

::: proof
*Sınırlı bir fark.* $\operatorname{Re} z > 0$ için $v(z) = F(z) - F(1) \Gamma(z)$ olsun. O zaman $v(z + 1) = z v(z)$ ve $v(1) = 0$'dır. $1 \le \operatorname{Re} z \le 2$ için $|\Gamma(z)| \le \int_0^\infty e^{-t} t^{\operatorname{Re} z - 1} \, dt = \Gamma(\operatorname{Re} z)$'dir ve $\Gamma$, $[1, 2]$ üzerinde sürekli olduğundan bu sınırlıdır. Demek ki $1 \le \operatorname{Re} z < 2$ için, süreklilikten dolayı $\operatorname{Re} z = 2$ için de, $|v(z)| \le M$ olan bir $M$ sayısı vardır.

*Fark bir tam fonksiyondur.* $v$'yi adım adım genişletiriz. Bir $n \ge 0$ tam sayısı için $v$'nin $\operatorname{Re} z > -n$ üzerinde holomorf olduğunu, $v(1) = 0$ olduğunu ve $\operatorname{Re} z > -n$ için $v(z + 1) = z v(z)$ olduğunu varsayın. $\operatorname{Re} z > -n - 1$ ve $z \ne 0$ için $w(z) = v(z + 1)/z$ koyun. Bu holomorftur ve $\operatorname{Re} z > -n$, $z \ne 0$ için $v$'ye eşittir. $z = 0$ noktasında $v(z + 1)$ payının değeri $v(1) = 0$'dır, dolayısıyla $v(z + 1)/z$, 0'ın yakınında sınırlı kalır. Tekil nokta kaldırılabilirdir (@thm:laur-riemann-removable). Demek ki $v$, $\operatorname{Re} z > -n - 1$ için holomorf bir fonksiyona genişler ve özdeşlik teoremi (@thm:cif-identity) gereğince kural orada da geçerlidir. Tümevarımla $v$, her $z \in \mathbb{C}$ için $v(z + 1) = z v(z)$ olan bir tam fonksiyona genişler.

*$0 \le \operatorname{Re} z \le 1$ için bir sınır.* Bu şeritte $|z| \ge 1$ ise $|v(z)| = |v(z + 1)| / |z| \le M$'dir. Şeridin $|z| \le 1$ olan noktaları kompakt bir küme oluşturur ve $v$ süreklidir. Demek ki bir $M'$ sayısıyla $0 \le \operatorname{Re} z \le 1$ şeridinde $|v| \le M'$'dür.

*Periyodik bir çarpım.* $S(z) = v(z) \, v(1 - z)$ olsun. Bu bir tam fonksiyondur. $0 \le \operatorname{Re} z \le 1$ ise $0 \le \operatorname{Re}(1 - z) \le 1$ de geçerlidir, dolayısıyla orada $|S(z)| \le M'^2$'dir. $z$'deki kural $v(z + 1) = z v(z)$, $-z$'deki kural $v(1 - z) = -z v(-z)$'dir. Demek ki
$$ S(z + 1) = v(z + 1) \, v(-z) = z v(z) \, v(-z) = -v(z) \, v(1 - z) = -S(z) . $$
Buna göre $|S|$'nin periyodu 1'dir ve $\mathbb{C}$ üzerinde $|S| \le M'^2$'dir. Liouville teoremi (@thm:cif-liouville) gereğince $S$ sabittir. O zaman $S(z + 1) = -S(z)$ eşitliği $S = 0$ verir.

*Bitiş.* $v$ sıfır fonksiyonu olmasaydı $v(z)$ ve $v(1 - z)$ tam fonksiyonlarının sıfırları yalıtılmış olurdu (@prop:cif-zeros-isolated), dolayısıyla çarpımlarının sıfırları da öyle olurdu. Ama her yerde $S = 0$'dır. Demek ki $v = 0$ ve $F = F(1) \Gamma$'dır.
:::

Hipotez, genişliği 1 olan bir şeritte bir sınır ister ve bu sınır her $\operatorname{Im} z$ için geçerli olmalıdır. $G(z) = \Gamma(z) (1 + 0.1 \sin 2\pi z)$ fonksiyonu $\operatorname{Re} z > 0$ için kuralı sağlar, ama orada sınırlı değildir: @exr:gz-gamma-critical alıştırması $|\Gamma(\frac12 + iy)| \sim \sqrt{2\pi} \, e^{-\pi |y|/2}$ verir ve $|\sin 2\pi (\frac12 + iy)| = \sinh 2\pi |y|$'dir. Demek ki $|G(\frac32 + iy)| = |\frac12 + iy| \, |G(\frac12 + iy)|$, bir sabit çarpı $|y| e^{3\pi |y|/2}$ gibi büyür.

::: example ex:gmfn-wielandt-euler (Euler'in iki integralinin teoremle karşılaştırılması)
$\operatorname{Re} b > 0$ sabit olsun. $\operatorname{Re} z > 0$ için, [[beta-function]] ile, $F(z) = B(z, b) \, \Gamma(z + b)$ koyun. Kısmi integrasyon $B(z + 1, b) = \frac{z}{z + b} B(z, b)$ verir, dolayısıyla $F(z + 1) = z F(z)$'dir. $1 \le \operatorname{Re} z < 2$ için $|B(z, b)| \le \int_0^1 (1 - t)^{\operatorname{Re} b - 1} \, dt = \frac{1}{\operatorname{Re} b}$'dir. $|\Gamma(z + b)| \le \Gamma(\operatorname{Re} z + \operatorname{Re} b)$ çarpanı da sınırlıdır. @thm:gmfn-wielandt gereğince $F(z) = F(1) \Gamma(z)$'dir. $B(1, b) = \frac1b$ olduğundan $F(1) = \frac{\Gamma(1 + b)}{b} = \Gamma(b)$'dir. Bu, @prop:gz-beta-gamma formülü olan $B(z, b) = \Gamma(z) \Gamma(b) / \Gamma(z + b)$'dir ve hiçbir çift katlı integral kullanılmamıştır. $B(z, b)$ fonksiyonu $z$'ye göre holomorftur: $[\frac1n, 1 - \frac1n]$ üzerindeki integraller holomorftur (@prop:cif-integral-holomorphic) ve $\operatorname{Re} z > 0$ için ona yerel düzgün yakınsar (@thm:cif-weierstrass).
:::

::: check chk:gmfn-bohr-mollerup
1. $f(x) = 2^{x - 1} \Gamma(x)$, $(0, \infty)$ üzerinde logaritmik dışbükey midir? @thm:gmfn-bohr-mollerup teoreminin hangi hipotezi sağlanmaz?
2. $x = 1$ için @cor:gmfn-gauss-bounds sonucundaki iki sınırı hesaplayın. Hangisi kesin değerdir?
3. @thm:gmfn-wielandt teoreminin ispatında $v(1) = 0$ nerede kullanılır?
:::
