---
title: Sembol
source: content/N24-integral-equations/09-wiener-hopf/02-whop-symbol.md
source_hash: "c2b1fcdd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde bir $f \in L^1(\mathbb{R})$ fonksiyonu için şöyle yazarız:
$$ \hat f(\omega) = \int_{-\infty}^\infty f(x) \, e^{i\omega x} \, dx , \qquad \omega \in \mathbb{R} . $$ {#eq:whop-transform}

::: remark rem:whop-transform (Bu bölümün dönüşümü ve N8'inki)
N8'de dönüşüm $\int f(x) e^{-2\pi i x \xi} \, dx$'tir. $\xi = -\frac{\omega}{2\pi}$'de değeri @eq:whop-transform ile tanımlanan $\hat f(\omega)$'dır. Demek ki N8'in her sonucu, bu değişken değiştirmesinden sonra burada da geçerlidir:

- $\hat f$ süreklidir, $|\hat f(\omega)| \le \lVert f \rVert_1$'dir ve $\omega \to \pm\infty$ iken $\hat f(\omega) \to 0$'dır (@thm:ftr-riemann-lebesgue);
- $\widehat{f * g} = \hat f \, \hat g$'dir (@thm:ftr-convolution) ve $\hat f = 0$ yalnızca hemen hemen her yerde $f = 0$ ise olur (@cor:ftr-injective);
- $\hat f \in L^1$ ise hemen hemen her yerde $f(x) = \frac{1}{2\pi} \int \hat f(\omega) \, e^{-i\omega x} \, d\omega$'dır (@thm:ftr-inversion);
- $f \in L^2$ için $\int |f|^2 \, dx = \frac{1}{2\pi} \int |\hat f|^2 \, d\omega$'dır (@thm:plch-plancherel).

$e^{i\omega x}$'teki işaretin tek bir nedeni vardır. $x < 0$ için $f(x) = 0$ ise $\hat f$, *üst* yarı düzlemde bir holomorf fonksiyona genişler.
:::

İki dönüşüm tekrar tekrar ortaya çıkar. $\operatorname{Re} a > 0$ için
$$ f(x) = \begin{cases} e^{-ax} & (x > 0) \\ 0 & (x < 0) \end{cases} \ \text{ ise } \ \hat f(\omega) = \frac{i}{\omega + ia} , \qquad f(x) = e^{-a|x|} \ \text{ ise } \ \hat f(\omega) = \frac{2a}{\omega^2 + a^2} . $$ {#eq:whop-two-transforms}

## Operatör ve sembolü

$(0, \infty)$ yarı doğrusu üzerindeki bir fonksiyonu, bütün doğru üzerinde gerektiğinde, 0 ile $\mathbb{R}$'ye genişletiriz.

::: definition def:whop-operator (Wiener-Hopf operatörü ve sembolü) {lean="none: Mathlib has the convolution, but not its restriction to a half-line as an operator"}
$k \in L^1(\mathbb{R})$ ve $1 \le p \le \infty$ olsun. $k$ çekirdekli **Wiener-Hopf operatörü** (Wiener-Hopf operator), $L^p(0, \infty)$ üzerinde şu operatördür:
$$ W_\sigma u(x) = u(x) - \int_0^\infty k(x - y) \, u(y) \, dy , \qquad x > 0 . $$ {#eq:whop-operator}
Şu fonksiyona
$$ \sigma(\omega) = 1 - \hat k(\omega) = 1 - \int_{-\infty}^\infty k(x) \, e^{i\omega x} \, dx $$ {#eq:whop-symbol}
**Wiener-Hopf operatörünün sembolü** (symbol of a Wiener-Hopf operator) denir, burada $W_\sigma$'nın sembolü. $W_\sigma u = g$ denklemi bir *Wiener-Hopf denklemi*dir.
:::

İntegral hemen hemen her $x$ için yakınsar ve Young eşitsizliği (@prop:lsp-young-convolution) gereğince $\lVert W_\sigma u \rVert_p \le (1 + \lVert k \rVert_1) \lVert u \rVert_p$'dir. Sembol süreklidir ve $\omega \to \pm\infty$ iken $\sigma(\omega) \to 1$'dir. $\sigma(\pm\infty) = 1$ koyarız. @cor:ftr-injective gereğince sembol $k$'yi belirler, dolayısıyla $W_\sigma$ gösterimi belirsiz değildir.

Bütün doğru üzerinde aynı formül, $L^p(\mathbb{R})$ üzerinde bir operatör, *evrişim operatörü*nü tanımlar:
$$ C_\sigma u = u - k * u . $$ {#eq:whop-convolution-operator}
Bu, $W_\sigma$'dan çok daha basittir, çünkü $u \in L^1(\mathbb{R})$ için $\widehat{C_\sigma u} = \sigma \hat u$'dur. Bu yüzden önce onu inceleriz.

## Sembollerin cebiri

$\mathcal{W}$, $\alpha \in \mathbb{C}$ ve $f \in L^1(\mathbb{R})$ ile, $\mathbb{R}$ üzerindeki $\alpha + \hat f$ fonksiyonlarının kümesi olsun. $\alpha$ sayısı $\pm\infty$'daki limittir ve o zaman $\hat f$, $f$'yi belirler. Demek ki
$$ \lVert \alpha + \hat f \rVert = |\alpha| + \lVert f \rVert_1 $$ {#eq:whop-norm}
normu iyi tanımlıdır. Bu normla $\mathcal{W}$ tamdır. İki elemanın çarpımı $\mathcal{W}$'dedir, çünkü $\hat f \hat g = \widehat{f * g}$'dir; çarpımın normu da en çok normların çarpımıdır. Demek ki $\mathcal{W}$, birimi 1 olan değişmeli bir [[banach-algebra]]dir. @sec:volt-paley-wiener kısmındaki gibi $\mathbb{C}\delta \oplus L^1(\mathbb{R})$ olarak da yazılabilir. Ayrıca her $\tau \in \mathcal{W}$ ve her $\omega$ için $|\tau(\omega)| \le \lVert \tau \rVert$'dur.

$\mathcal{W}$'deki $\tau = \alpha + \hat f$ için $L^p(\mathbb{R})$ üzerinde $C_\tau u = \alpha u + f * u$ olsun. Young eşitsizliği ve Fubini teoremi gereğince
$$ \lVert C_\tau u \rVert_p \le \lVert \tau \rVert \, \lVert u \rVert_p , \qquad C_{\sigma\tau} = C_\sigma C_\tau . $$ {#eq:whop-convolution-product}

Bir $\sigma \in \mathcal{W}$ fonksiyonunun bir sıfırı varsa $\frac1\sigma$ sınırlı bir fonksiyon değildir. Sıradaki teorem, $\mathcal{W}$'de bir tersin önündeki tek engelin bu olduğunu söyler. Fourier serileri için aynısı Wiener lemması (@thm:gelf-wiener) gereğince doğrudur. İspat için bütün karakterlerin listesi gerekir.

::: lemma lem:whop-characters (Karakterler) {lean="none: Mathlib does not have this algebra"}
$\mathcal{W}$'nin karakterleri, $\omega \in \mathbb{R}$ ile $\tau \mapsto \tau(\omega)$ dönüşümleri ve $\pm\infty$'daki değer olan $\alpha + \hat f \mapsto \alpha$ dönüşümüdür.
:::

::: proof
Bu dönüşümler karakterdir. $\varphi$ herhangi bir karakter olsun. $(-\infty, 0)$ üzerinde $f = 0$ olan $\alpha + \hat f$ elemanları bir cebir oluşturur. Bu, @sec:volt-paley-wiener kısmının $\mathcal{A}$ cebiridir ve $\varphi$ onun üzerinde bir karakterdir. @lem:volt-characters gereğince böyle $f$'ler için iki olanak vardır. Ya her $f$ için $\varphi(\hat f) = 0$'dır ya da $\operatorname{Re} z \ge 0$ olan ve şunu sağlayan bir $z$ vardır:
$$ \varphi(\hat f) = \int_0^\infty f(x) \, e^{-zx} \, dx \quad \text{her fonksiyon için: } f . $$
Aynı biçimde, $(0, \infty)$ üzerinde $f = 0$ olan $f$'ler için ya $\varphi(\hat f) = 0$'dır ya da $\operatorname{Re} z' \ge 0$ ve $\varphi(\hat f) = \int_{-\infty}^0 f(x) \, e^{z' x} \, dx$ olan bir $z'$ vardır.

Şimdi iki tarafı bağlıyoruz. $x > 0$ için $g(x) = e^{-x}$ ve $x < 0$ için $h(x) = e^x$ olsun, ikisi de başka yerlerde 0 olsun. @eq:whop-two-transforms gereğince
$$ \hat g(\omega) \, \hat h(\omega) = \frac{i}{\omega + i} \cdot \frac{-i}{\omega - i} = \frac{1}{\omega^2 + 1} = \tfrac12 \big( \hat g(\omega) + \hat h(\omega) \big) . $$
Demek ki $G = \varphi(\hat g)$ ve $H = \varphi(\hat h)$ sayıları $GH = \frac12 (G + H)$ eşitliğini sağlar. Biri 0 ise öteki de 0'dır. Ama $G$ ya 0 ya da $\frac{1}{1 + z} \ne 0$'dır, $H$ ise ya 0 ya da $\frac{1}{1 + z'} \ne 0$'dır. Demek ki $G = H = 0$, iki tarafta da birinci olanaktır ve o zaman $\varphi(\alpha + \hat f) = \alpha$'dır. Aksi hâlde $GH$'ye bölüp $2 = \frac1G + \frac1H = 2 + z + z'$ elde ederiz. İki gerçek kısım da $\ge 0$ olduğundan ikisi de 0'dır ve gerçek bir $\omega$ ile $z = -i\omega$, $z' = i\omega$'dır. O zaman her $f \in L^1(\mathbb{R})$ için $\varphi(\hat f) = \int f(x) \, e^{i\omega x} \, dx$'tir.
:::

::: theorem thm:whop-wiener (Doğru üzerinde Wiener teoremi) {lean="none: Mathlib does not have this algebra"}
$\alpha \ne 0$ ve $f \in L^1(\mathbb{R})$ olsun ve $\sigma = \alpha + \hat f$'nin $\mathbb{R}$ üzerinde sıfırı olmasın. O zaman şunu sağlayan bir $r \in L^1(\mathbb{R})$ fonksiyonu vardır:
$$ \frac{1}{\sigma(\omega)} = \frac1\alpha + \hat r(\omega) \qquad (\omega \in \mathbb{R}) . $$ {#eq:whop-wiener}
:::

::: proof
@lem:whop-characters gereğince $\mathcal{W}$'nin hiçbir karakteri $\sigma$'da 0 değildir. Demek ki $\sigma$, $\mathcal{W}$'de tersinirdir (@prop:gelf-maximal). Tersi, $\sigma \cdot (\beta + \hat r) = 1$ olan bir $\beta + \hat r$ fonksiyonudur ve $\infty$'daki limit $\alpha\beta = 1$ verir.
:::

Teorem $\lVert r \rVert_1$ için ne bir formül ne de bir sınır verir. Rasyonel bir sembol için $r$'yi basit kesirlere ayırma verir.

::: example ex:whop-whole-line (λ = 3/8 için bütün doğru)
$k(x) = \frac38 e^{-|x|}$ olsun. @eq:whop-two-transforms gereğince $\hat k(\omega) = \frac{3/4}{\omega^2 + 1}$'dir, dolayısıyla
$$ \sigma(\omega) = \frac{\omega^2 + \frac14}{\omega^2 + 1} , \qquad \frac{1}{\sigma(\omega)} = 1 + \frac{\frac34}{\omega^2 + \frac14} , \qquad r(x) = \tfrac34 e^{-|x|/2} . $$
Bütün doğru üzerinde $u - k * u = g$'nin çözümü şudur:
$$ u(x) = g(x) + \tfrac34 \int_{-\infty}^\infty e^{-|x-y|/2} \, g(y) \, dy . $$
$g = 1$ için bu $1 + \frac34 \cdot 4 = 4$'tür. $(0, \infty)$ üzerinde $g = 1$ ve $(-\infty, 0)$ üzerinde $g = 0$ için, $x > 0$ iken $4 - \frac32 e^{-x/2}$'dir. Bu, yarı doğrunun $4 - 2e^{-x/2}$ çözümü değildir. Bütün doğru üzerinde parçacık $x < 0$'a gidip geri dönebilir.
:::

## Bütün doğru üzerindeki denklem

$\sigma$'nın bir $\omega_0$ sıfırında ne olur? $e^{-i\omega_0 x}$ dalgası sınırlıdır ve $C_\sigma$ onu $\sigma(\omega_0) e^{-i\omega_0 x} = 0$'a gönderir. $p < \infty$ için dalga $L^p(\mathbb{R})$'de değildir. Onu yavaşça keseriz.

::: lemma lem:whop-almost-null (Neredeyse sıfır uzayında olan fonksiyonlar) {lean="none: rests on def:whop-operator"}
$\sigma(\omega_0) = 0$ olsun, $\varphi \ne 0$ kompakt destekli sürekli bir fonksiyon ve $1 \le p \le \infty$ olsun. $n \ge 1$ için, $n^{-1/\infty} = 1$ anlaşmasıyla, şöyle koyalım:
$$ v_n(x) = n^{-1/p} \, e^{-i\omega_0 x} \, \varphi \big( \tfrac xn \big) , $$
O zaman her $n$ için $\lVert v_n \rVert_p = \lVert \varphi \rVert_p$'dir ve $\lVert C_\sigma v_n \rVert_p \to 0$'dır.
:::

::: proof
$x = ns$ değişken değiştirmesi normu verir. $\int k(y) \, e^{i\omega_0 y} \, dy = 1$ olduğundan
$$ C_\sigma v_n(x) = n^{-1/p} \, e^{-i\omega_0 x} \int_{-\infty}^\infty k(y) \, e^{i\omega_0 y} \Big( \varphi \big( \tfrac xn \big) - \varphi \big( \tfrac{x - y}{n} \big) \Big) \, dy . $$
$\tau_h \varphi(s) = \varphi(s - h)$ koyalım ve $\frac1p + \frac1q = 1$ ile $w \in L^q(\mathbb{R})$ olsun. Tonelli teoremi, Hölder eşitsizliği ve aynı değişken değiştirmesiyle
$$ \int |C_\sigma v_n| \, |w| \, dx \le \int |k(y)| \, \lVert \varphi - \tau_{y/n} \varphi \rVert_p \, dy \cdot \lVert w \rVert_q . $$
Demek ki sağdaki birinci çarpan $\lVert C_\sigma v_n \rVert_p$ için bir sınırdır (@prop:refl-holder-norm). İntegralin içindeki norm en çok $2 \lVert \varphi \rVert_p$'dir ve her $y$ için 0'a yakınsar. $p < \infty$ için bu @prop:lsp-translation önermesidir, $p = \infty$ için ise $\varphi$ düzgün sürekli olduğundan geçerlidir. Baskın yakınsaklık iddiayı verir.
:::

::: proposition prop:whop-line (Bütün doğru üzerinde çözülebilirlik) {lean="none: rests on thm:whop-wiener"}
$1 \le p \le \infty$ ve $k \in L^1(\mathbb{R})$ olsun.

1. $\sigma$'nın sıfırı yoksa $C_\sigma$, $L^p(\mathbb{R})$'nin birebir örten bir dönüşümüdür. Tersi $C_{1/\sigma}$'dır, yani @eq:whop-wiener içindeki $r$ fonksiyonuyla $u = g + r * g$'dir.
2. $\sigma$'nın bir sıfırı varsa $C_\sigma$ örten değildir. $u - k * u = g$'nin $L^p(\mathbb{R})$'de hiçbir çözümünün olmadığı bir $g \in L^p(\mathbb{R})$ vardır.
:::

::: proof
*Madde 1.* @thm:whop-wiener gereğince $\frac1\sigma \in \mathcal{W}$'dir ve @eq:whop-convolution-product gereğince $C_\sigma C_{1/\sigma} = C_{1/\sigma} C_\sigma = I$'dır.

*Madde 2.* $C_\sigma$'nın örten olduğunu varsayın. Açık dönüşüm teoremi (@thm:omap-open-mapping) gereğince öyle bir $c$ sabiti vardır ki her $g \in L^p(\mathbb{R})$, $\lVert u \rVert_p \le c \lVert g \rVert_p$ olan bir $u$ ile $C_\sigma u$'dur. $q$ eşlenik üs, yani $\frac1p + \frac1q = 1$, ve $v \in L^q(\mathbb{R})$ olsun. Fubini teoremi şunu verir:
$$ \int g v \, dx = \int (C_\sigma u) \, v \, dx = \int u \, (C_{\tilde\sigma} v) \, dx , \qquad \tilde\sigma(\omega) = \sigma(-\omega) , $$
çünkü $\int \int k(x - y) \, u(y) \, v(x) \, dy \, dx = \int u(y) \int k(-(y - x)) \, v(x) \, dx \, dy$'dir ve $k(-x)$ çekirdeğinin dönüşümü $\hat k(-\omega)$'dır. Demek ki her $g$ için $\big| \int g v \, dx \big| \le c \lVert g \rVert_p \lVert C_{\tilde\sigma} v \rVert_q$'dur. @prop:refl-holder-norm gereğince bu, her $v \in L^q(\mathbb{R})$ için $\lVert v \rVert_q \le c \lVert C_{\tilde\sigma} v \rVert_q$ verir.

Ama $\sigma(\omega_0) = 0$ ise $\tilde\sigma(-\omega_0) = 0$'dır. @lem:whop-almost-null gereğince, $L^q$'daki normu sabit olan ve $\lVert C_{\tilde\sigma} v_n \rVert_q \to 0$ olan $v_n$ fonksiyonları vardır. Bu bir çelişkidir.
:::

Demek ki bütün doğru üzerinde bir soru vardır: “$\sigma$'nın bir sıfırı var mı?” Cevap da bütün $p$'ler için aynıdır. Yarı doğru üzerinde de ilk soru budur. @exr:whop-closed-range bir sıfırda neyin bozulduğunu gösterir. Ama $\sigma$'nın sıfırı yoksa ikinci bir soru ortaya çıkar ve o, $\sigma$'nın eğrisini gerektirir.

::: check chk:whop-symbol
1. $c$ gerçek olsun; $(0, 1)$ üzerinde $k = c$ ve başka yerlerde $k = 0$ olsun. Bütün doğru üzerindeki denklem hangi $c$'ler için her $g \in L^p(\mathbb{R})$ ile çözülebilir?
2. Hangi çekirdeğin sembolü $\frac{\omega - 2i}{\omega + i}$'dir?
3. $\lVert k \rVert_1 < 1$ olsun. @prop:whop-line içindeki madde 1'i Wiener teoremi olmadan ispatlayın ve $r$'yi bir seri olarak yazın.
:::
