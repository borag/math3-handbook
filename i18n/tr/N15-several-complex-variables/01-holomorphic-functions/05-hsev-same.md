---
title: "Ne aynı kalır, ne kalmaz"
source: content/N15-several-complex-variables/01-holomorphic-functions/05-hsev-same.md
source_hash: "4c9db9ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek değişkenin birçok teoremi $\mathbb{C}^n$'ye tek bir yöntemle geçer: açık kümeyi karmaşık doğrularla kesin. $a \in \mathbb{C}^n$ ve $v \ne 0$ için, $a$'dan geçen ve yönü $v$ olan *karmaşık doğru* $\{ a + \tau v : \tau \in \mathbb{C} \}$'dir. $f \in \mathcal{O}(\Omega)$ ise
$$ \tau \mapsto f(a + \tau v) $$ {#eq:hsev-slice}
$a + \tau v \in \Omega$ olan bütün $\tau$'ların açık kümesi üzerinde tek değişkenli holomorf bir fonksiyondur. Bu, @eq:hsev-derivative eşitliğinden çıkar ve türevi $\sum_j v_j \partial_j f$'dir. Ona $f$'nin bir *dilimi* deriz. @fig:hsev-lines bir yuvarın dilimlerini gösterir.

::: figure fig:hsev-lines {fig=n15-hsev-lines width=0.62}
$\Omega$ içindeki $B(a, \varepsilon)$ yuvarı, $a$'dan geçen karmaşık doğrularla kesiliyor. Her doğru yuvarla, merkezi $a$ olan bir disk boyunca kesişir. Bu diskler yuvarı doldurur ve herhangi ikisinin tek ortak noktası $a$'dır.
:::

## Özdeşlik, maksimum, açık dönüşümler

::: theorem thm:hsev-identity (Özdeşlik teoremi) {lean="none: Mathlib has it for analytic functions as AnalyticOnNhd.eqOn_of_preconnected_of_eventuallyEq"}
$\Omega \subseteq \mathbb{C}^n$ bir bölge ve $f, g \in \mathcal{O}(\Omega)$ olsun. $\Omega$'nın boş olmayan bir açık alt kümesi üzerinde $f = g$ olsun ya da bir $a \in \Omega$ ve bütün $\nu$'ler için $\partial^\nu f(a) = \partial^\nu g(a)$ olsun. O zaman $\Omega$ üzerinde $f = g$'dir.
:::

::: proof
$h = f - g$ koyun ve $A$, bütün $\nu$'ler için $\partial^\nu h(z) = 0$ olan bütün $z \in \Omega$'ların kümesi olsun. İki durumda da $A$ boş değildir. $A$, $\Omega$ içinde kapalıdır, çünkü bütün $\partial^\nu h$'ler süreklidir. $z \in A$ ise $h$'nin $z$'deki @eq:hsev-taylor serisi 0'dır, dolayısıyla $z$ merkezli bir polidisk üzerinde $h = 0$'dır. Bu polidiskin bütün noktaları $A$'dadır. Demek ki $A$ aynı zamanda açıktır ve $\Omega$ bağlantılı olduğundan $A = \Omega$'dır.
:::

::: theorem thm:hsev-maximum (Maksimum ilkesi) {lean="none: Mathlib has it as Complex.eqOn_of_isPreconnected_of_isMaxOn_norm"}
$\Omega \subseteq \mathbb{C}^n$ bir bölge ve $f \in \mathcal{O}(\Omega)$ olsun. $\lvert f \rvert$'nin bir $a \in \Omega$ noktasında yerel maksimumu varsa $f$ sabittir. $\Omega$ sınırlıysa ve $f$, $\overline\Omega$ üzerinde sürekliyse $\lvert f \rvert$, $\overline\Omega$ üzerindeki maksimumunu sınırın bir noktasında alır.
:::

::: proof
$B(a, \varepsilon) \subseteq \Omega$ üzerinde $\lvert f \rvert \le \lvert f(a) \rvert$ olsun. $\lvert v \rvert = 1$ olan her $v$ için, $\lvert \tau \rvert < \varepsilon$ diski üzerindeki @eq:hsev-slice diliminin mutlak değerinin $\tau = 0$'da yerel maksimumu vardır. @thm:cif-maximum-modulus gereğince dilim sabittir. Demek ki yuvar üzerinde ve @thm:hsev-identity gereğince $\Omega$ üzerinde $f = f(a)$'dır.

$\Omega$ sınırlıysa $\overline\Omega$ kompakttır ve $\lvert f \rvert$'nin bir $p \in \overline\Omega$ noktasında maksimumu vardır. $p \in \Omega$ ise $f$, $\Omega$ üzerinde ve süreklilikle $\overline\Omega$ üzerinde sabittir. $\Omega$ sınırlı olduğundan sınırı boş değildir, dolayısıyla her sınır noktası da bir maksimum noktasıdır.
:::

::: theorem thm:hsev-open (Fonksiyonlar için açık dönüşüm teoremi) {lean="none: Mathlib has it as AnalyticOnNhd.is_constant_or_isOpen"}
$f$, $\Omega \subseteq \mathbb{C}^n$ bölgesi üzerinde holomorf olsun ve sabit olmasın. O zaman her açık $U \subseteq \Omega$ için $f(U)$, $\mathbb{C}$ içinde açıktır.
:::

::: proof
$a \in U$ ve $B(a, \varepsilon) \subseteq U$ olsun. @thm:hsev-identity gereğince $f$ bu yuvar üzerinde sabit değildir. Demek ki $a$'dan geçen ve $\lvert \tau \rvert < \varepsilon$ üzerinde sabit olmayan bir dilim vardır. @thm:argp-open-mapping gereğince bu dilimin görüntüsü açık bir kümedir. Bu küme $f(a)$'yı içerir ve $f(U)$ içindedir.
:::

Değerleri $\mathbb{C}^2$'de olan dönüşümler için teorem yanlıştır ve @sec:hsev-maps bir örnek verir.

## Limitler ve kompaktlık

Bir $f_k$ dizisi $\Omega$'nın her kompakt alt kümesi üzerinde düzgün yakınsıyorsa $\Omega$ üzerinde *yerel düzgün* yakınsar.

::: theorem thm:hsev-weierstrass (Weierstrass teoremi) {lean="none: Mathlib has only the case of one variable, TendstoLocallyUniformlyOn.differentiableOn"}
$\Omega \subseteq \mathbb{C}^n$ açık, $f_k \in \mathcal{O}(\Omega)$ olsun ve $f_k \to f$ yakınsaması $\Omega$ üzerinde yerel düzgün olsun. O zaman $f \in \mathcal{O}(\Omega)$'dır ve her $\nu$ için $\Omega$ üzerinde yerel düzgün olarak $\partial^\nu f_k \to \partial^\nu f$'dir.
:::

::: proof
Limit süreklidir. @thm:cif-weierstrass gereğince her değişkene göre holomorftur. Demek ki @thm:hsev-equivalent gereğince $f \in \mathcal{O}(\Omega)$'dır. $K \subset \Omega$ kompakt olsun. @cor:mcont-nearest-point gereğince $K$'nin $\Omega$'nın tümleyenine uzaklığı pozitiftir, dolayısıyla @eq:hsev-compact-estimate içindeki $K_\delta$'nın $\Omega$'nın kompakt bir alt kümesi olduğu bir $\delta > 0$ vardır. $\Omega = \mathbb{C}^n$ için her $\delta$ işe yarar. $f_k - f$ için kestirim $\sup_K \lvert \partial^\nu (f_k - f) \rvert \le \nu! \, \delta^{-\lvert \nu \rvert} \sup_{K_\delta} \lvert f_k - f \rvert \to 0$ verir.
:::

Bunu $\mathcal{O}(\Omega)$ üzerinde bir topolojiyle söyleyebiliriz. Şunları tanımlayalım:
$$ K_m = \{ z \in \Omega : \lvert z \rvert \le m , \ \lvert z - w \rvert \ge \tfrac1m \text{ bütün şu noktalar için: } w \notin \Omega \} , \qquad \lVert f \rVert_m = \sup_{K_m} \lvert f \rvert , $$ {#eq:hsev-exhaustion}
burada $K_m$ boşsa $\lVert f \rVert_m = 0$'dır. $K_m$ kümeleri kompakttır, birleşimleri $\Omega$'dır ve $K_m$, $K_{m+1}$'in içinin (iç noktalarının kümesinin) içindedir. Demek ki $\Omega$'nın her kompakt alt kümesi bir $K_m$ içindedir ve $f_k \to f$ yakınsamasının yerel düzgün olması, her $m$ için $\lVert f_k - f \rVert_m \to 0$ demektir.

::: proposition prop:hsev-frechet (Holomorf fonksiyonların uzayı) {lean="none: not in Mathlib for several complex variables"}
$\Omega \subseteq \mathbb{C}^n$ açık olsun. @eq:hsev-exhaustion içindeki $\lVert \cdot \rVert_m$ yarı normlarıyla $\mathcal{O}(\Omega)$ bir Fréchet uzayıdır, @def:lcvx-frechet.
:::

::: proof
Bütün $\lVert f \rVert_m$'ler 0 ise $f = 0$'dır. $(f_k)$ her yarı norm için bir Cauchy dizisi olsun. O zaman her $K_m$ üzerinde bir $f$ fonksiyonuna düzgün yakınsar ve @thm:hsev-weierstrass gereğince $f \in \mathcal{O}(\Omega)$'dır. Demek ki uzay tamdır.
:::

Her $K \subset \Omega$ kompakt kümesi için, bütün $f \in \mathcal{F}$'ler $K$ üzerinde $\lvert f \rvert \le M_K$ koşulunu sağlayacak biçimde bir $M_K$ sayısı varsa $\mathcal{F} \subseteq \mathcal{O}(\Omega)$ ailesi *yerel sınırlıdır*.

::: theorem thm:hsev-montel (Montel teoremi) {lean="none: not in Mathlib for several complex variables"}
$\Omega \subseteq \mathbb{C}^n$ açık ve $\mathcal{F} \subseteq \mathcal{O}(\Omega)$ yerel sınırlı olsun. O zaman $\mathcal{F}$ içindeki her dizinin, $\Omega$ üzerinde yerel düzgün yakınsayan bir alt dizisi vardır ve bu alt dizinin limiti $\mathcal{O}(\Omega)$ içindedir.
:::

::: proof
Fonksiyonların her $K_m$ üzerinde ortak bir süreklilik modülü olduğunu gösteririz. Sonra Arzelà-Ascoli teoremini kullanırız.

$m$'yi sabitleyin ve $K = K_m$ yazın. $K_\delta$, $\Omega$'nın kompakt bir alt kümesi olacak biçimde $\delta > 0$ alın ve bütün $f \in \mathcal{F}$'ler için $K_\delta$ üzerinde $\lvert f \rvert \le M$ olsun. $z, w \in K$, $\lvert z - w \rvert_\infty < \frac12 \delta$ ile verilsin. Merkezi $w$ ve bütün yarıçapları $\delta$ olan polidisk üzerinde $\lvert f \rvert \le M$'dir. @eq:hsev-osgood gereğince
$$ \lvert f(z) - f(w) \rvert \le \frac{4M}{\delta} \sum_{j=1}^n \lvert z_j - w_j \rvert \qquad \text{bütün şu fonksiyonlar için: } f \in \mathcal{F} . $$
Demek ki $\mathcal{F}$ içindeki fonksiyonların gerçek kısımları ve sanal kısımları $K_m$ üzerinde sınırlı ve eş süreklidir. İki kez kullanılan @thm:asc-arzela-ascoli gereğince $\mathcal{F}$ içindeki her dizinin $K_m$ üzerinde düzgün yakınsayan bir alt dizisi vardır.

Bir dizi verildiğinde, $K_1$ üzerinde düzgün yakınsayan bir alt dizi seçin, ondan $K_2$ üzerinde düzgün yakınsayan bir alt dizi seçin ve böyle devam edin. $m$ numaralı terimi, $m$ numaralı alt dizinin $m$ numaralı terimi olan dizi, her $K_m$ üzerinde düzgün yakınsar. Limit @thm:hsev-weierstrass gereğince holomorftur.
:::

Sıfırı olmayan fonksiyonların limitleri üzerine Hurwitz teoremi $\mathbb{C}^n$'de de geçerlidir, bkz. @exr:hsev-hurwitz.

## Sıfırlar

$n = 1$ için, bir bölge üzerindeki bir $f \ne 0$ fonksiyonunun sıfırlarının bölge içinde yığılma noktası yoktur. $n \ge 2$ için, @exr:hsev-hurwitz içinde göstereceğiniz gibi, hiçbir sıfır yalıtılmış değildir.

::: example ex:hsev-zero (zw'nin sıfırları)
$f(z, w) = zw$'nin sıfır kümesi, $z = 0$ ve $w = 0$ karmaşık doğrularının birleşimidir. @fig:hsev-zero onun gerçek noktalarını gösterir.

Demek ki $f$, birçok yığılma noktası olan bir küme üzerinde sıfırdır, ama 0 fonksiyonu değildir. N5'in özdeşlik teoremi, @thm:cif-identity, bir yığılma noktası ister ve $\mathbb{C}^n$'de bu yetmez. @thm:hsev-identity bir açık küme ya da bir noktadaki bütün türevleri ister.
:::

::: figure fig:hsev-zero {fig=n15-hsev-zero width=0.55}
$zw$'nin sıfır kümesinin gerçek noktaları iki eksendir. $c$'nin dört küçük değeri için $zw = c$ eğrileri haça yaklaşır. Bu eğrilerin köşesi ve çift noktası yoktur.
:::

$c \ne 0$ iken $zw = c$ kümesi bir grafiktir, $w = c/z$. Haç ise orijin yakınında, hiçbir holomorf koordinat sisteminde, holomorf bir fonksiyonun grafiği değildir. Bunu sonraki kısım gösterir.

::: check chk:hsev-same
1. $\mathbb{C}^n \setminus \{ z : z_1 = 0 \}$ bağlantılı mıdır? Noktalarından ikisi arasında bir yol bulmak için dilimleri kullanın.
2. $f \in \mathcal{O}(B_2)$ olsun ve bütün $\lvert z \rvert < 1$ için $f(z, 0) = 0$ olsun. $f$, 0 olmak zorunda mıdır? Bütün $k$'ler için $\partial_1^k f(0) = 0$ olmak zorunda mıdır?
3. Bütün $f_k(z, w) = z^k w$ fonksiyonlarının ailesi $\Delta^2$ üzerinde yerel sınırlı mıdır? $\mathbb{C}^2$ üzerinde yerel sınırlı mıdır?
:::
