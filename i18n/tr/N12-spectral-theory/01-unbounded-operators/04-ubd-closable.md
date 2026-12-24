---
title: "Kapatılabilir operatörler ve öz tanım kümeleri"
source: content/N12-spectral-theory/01-unbounded-operators/04-ubd-closable.md
source_hash: "e0866c9c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A_c$ operatörü kapalı değildir, ama kapalı genişlemeleri vardır. Fiziğin operatörlerinin çoğu önce pürüzsüz fonksiyonlar üzerinde yazılır, kapalı operatör sonra bulunur. Bu kısım, bunun ne zaman olanaklı olduğunu ve ilk tanım kümesinin ne kadar küçük olabileceğini sorar.

## Kapatılabilir operatörler

::: definition def:ubd-closable (Kapatılabilir operatör)
$\mathcal{H}$'deki bir $A$ operatörünün kapalı bir genişlemesi, yani $A \subset B$ olan kapalı bir $B$ operatörü varsa $A$'ya **kapatılabilir operatör** (closable operator) denir.
:::

::: proposition prop:ubd-closable-criterion (Bir operatör ne zaman kapatılabilirdir)
$\mathcal{H}$'deki bir $A$ operatörü için şunlar denktir.

1. $A$ kapatılabilirdir.
2. $x_n \in D(A)$, $x_n \to 0$ ve $A x_n \to y$ ise $y = 0$'dır.
3. $\mathcal{H} \oplus \mathcal{H}$'deki $\overline{\Gamma(A)}$ kapanışı bir operatörün grafiğidir.

O zaman 3. maddedeki operatör $A$'nın kapalı bir genişlemesidir ve $A$'nın her kapalı genişlemesinin içindedir.
:::

::: proof
Madde 1'den 2'ye. $B$, $A \subset B$ olan kapalı bir operatör olsun ve $x_n \in D(A)$, $x_n \to 0$ ve $A x_n \to y$ olsun. O zaman $B x_n = A x_n \to y$ olur, dolayısıyla $B$ için @eq:ubd-closed-sequences gereğince $0 \in D(B)$ ve $y = B 0 = 0$'dır.

Madde 2'den 3'e. $G = \overline{\Gamma(A)}$ kapanışı kapalı bir alt uzaydır. $(x, y)$ ve $(x, y')$, $G$'de olsun. $x_n \to x$, $A x_n \to y$, $x_n' \to x$ ve $A x_n' \to y'$ olan $x_n, x_n' \in D(A)$ vardır. O zaman $x_n - x_n' \to 0$ ve $A (x_n - x_n') \to y - y'$ olur, dolayısıyla 2. madde gereğince $y = y'$'dür. Demek ki her $x$ için $(x, y) \in G$ olan en çok bir $y$ vardır. $D$, böyle bir $y$'si olan $x$'lerin kümesi ve $B x$ de bu $y$ olsun. $G$ bir alt uzay olduğundan $D$ bir alt uzay ve $B$ doğrusaldır ve $\Gamma(B) = G$ olur.

Madde 3'ten 1'e. $\overline{\Gamma(A)} = \Gamma(B)$ olsun. $B$'nin grafiği kapalıdır ve $\Gamma(A)$'yı içerir, dolayısıyla $B$, $A$'nın kapalı bir genişlemesidir.

Son iddia için $C$, $A \subset C$ olan kapalı bir operatör olsun. O zaman $\Gamma(C)$, $\Gamma(A)$'yı içeren kapalı bir kümedir, dolayısıyla $\overline{\Gamma(A)} = \Gamma(B)$'yi içerir, yani $B \subset C$ olur.
:::

@exr:ubd-closable-graph aynısını diziler olmadan, grafiğin kendisinden ispatlar.

::: definition def:ubd-closure (Bir operatörün kapanışı)
$A$ kapatılabilir bir operatör olsun. Bu **operatörün kapanışı** (closure of an operator), $\Gamma(\overline{A}) = \overline{\Gamma(A)}$ olan $\overline{A}$ operatörüdür; $\overline{A}$, @prop:ubd-closable-criterion gereğince $A$'nın en küçük kapalı genişlemesidir.
:::

Grafiği açarsak, $x_n \to x$ ve $A x_n$ yakınsak olan $x_n \in D(A)$ bulunduğunda $x \in D(\overline{A})$'dır ve o zaman $\overline{A} x = \lim A x_n$'dir. Demek ki $D(\overline{A})$, $D(A)$'nın $\overline{A}$'nın grafik normundaki kapanışıdır. Kapalı bir operatör kapatılabilirdir ve kendi kapanışına eşittir.

::: example ex:ubd-not-closable
$h \ne 0$ olan bir $h \in L^2(\mathbb{R})$'yi sabit tutalım ve $D(A) = C_c(\mathbb{R})$ üzerinde $A f = f(0) h$ olsun; bu küme, $C_c^\infty(\mathbb{R})$'yi içerdiğinden (@prop:ftr-schwartz-dense) $L^2(\mathbb{R})$'de yoğundur. $f_n(x) = \max(0, 1 - n |x|)$, yani $[-\frac1n, \frac1n]$ üzerinde yüksekliği $1$ olan bir çadır olsun. O zaman şunlar geçerlidir:
$$ \lVert f_n \rVert_2^2 = 2 \int_0^{1/n} (1 - n x)^2 \, dx = \frac{2}{3n} \to 0 , \qquad A f_n = h \ \text{ şu değerlerin her biri için: } n . $$
Demek ki $f_n \to 0$ ve $A f_n \to h \ne 0$ olur ve @prop:ubd-closable-criterion gereğince $A$ kapatılabilir değildir (@fig:ubd-not-closable).
:::

::: figure fig:ubd-not-closable {fig=n12-ubd-not-closable width=0.95}
(a) $n = 1, 2, 4, 8$ için $f_n$ çadırları. (b) $f_n$'nin gerdiği uzay üzerinde $A$'nın grafiği; koordinatlar $\lVert f \rVert_2$ ile $h$'nin $A f$'deki katsayısıdır. Grafik, eğimi $\sqrt{3n/2}$ olan doğrudur ve üzerindeki $(f_n, h)$ noktası $(0, h)$'ye yakınsar.
:::

Örnek bir rastlantı değildir. $\varphi$, $\mathcal{H}$'nin bir $D$ alt uzayı üzerinde sınırlı olmayan doğrusal bir fonksiyonel ve $A x = \varphi(x) h$ olsun. $\lVert x_n \rVert < \frac1n$ ve $|\varphi(x_n)| \ge 1$ olan $x_n \in D$ vardır ve $y_n = x_n / \varphi(x_n)$ için $y_n \to 0$ ve $A y_n = h$ olur. Demek ki $A$ kapatılabilir değildir.

## Öz tanım kümeleri

::: definition def:ubd-core (Öz tanım kümesi)
$A$ kapatılabilir bir operatör olsun. $A|_D$ kısıtlamasının kapanışı $\overline{A}$ ise $D \subset D(A)$ alt uzayına bu **operatörün öz tanım kümesi** (core of an operator) denir.
:::

Her zaman $\overline{A|_D} \subset \overline{A}$ olduğundan $D$, ancak ve ancak $\overline{A}$'nın grafik normuna göre $D(\overline{A})$'da yoğunsa bir öz tanım kümesidir. Tanım gereğince $D(A)$'nın kendisi $\overline{A}$'nın bir öz tanım kümesidir. Bir öz tanım kümesi üzerindeki $\lVert A x \rVert \le c \lVert x \rVert$ sınırı $D(\overline{A})$ üzerinde de geçerlidir.

::: example ex:ubd-core-interval
@ex:ubd-cc-not-closed ve @exr:ubd-closure-cc gereğince $C_c^\infty(0, 1)$, $A_{00}$ operatörünün, yani $u(0) = u(1) = 0$ olan $u \in H^1(0, 1)$ fonksiyonları üzerindeki türevin bir öz tanım kümesidir. $A_0$'ın öz tanım kümesi değildir: @eq:ubd-sup-bound gereğince grafik normu $u(1)$'i denetler, dolayısıyla $u(1) = 0$ limitte korunur. Gerçekten de $u(x) = x$, $D(A_0)$'dadır ve $v \in C_c^\infty(0, 1)$ için @eq:ubd-sup-bound, $1 = |u(1) - v(1)| \le \sqrt 2 \lVert u - v \rVert_{A_0}$ verir.
:::

$\mathbb{R}^n$ üzerinde sınır yoktur ve kompakt destekli pürüzsüz fonksiyonlar Laplasyenin bir öz tanım kümesidir. $-\Delta$ şu küme üzerinde etki etsin:
$$ D(-\Delta) = H^2(\mathbb{R}^n) = \{ u \in L^2(\mathbb{R}^n) : (1 + |\xi|^2) \hat u \in L^2 \} , $$ {#eq:ubd-laplacian-domain}
bu, @def:tdis-sobolev tanımındaki Sobolev uzayıdır. @prop:tdis-sobolev-integer gereğince $u \in H^2(\mathbb{R}^n)$ için $\Delta u \in L^2$'dir ve @prop:fpde-laplacian-multiplier gereğince, N8'in dönüşümüyle, $\widehat{-\Delta u}(\xi) = 4\pi^2 |\xi|^2 \hat u(\xi)$ olur.

::: proposition prop:ubd-laplacian-core (Laplasyenin bir öz tanım kümesi)
$H^2(\mathbb{R}^n)$ üzerindeki $-\Delta$ operatörü kapalıdır, grafik normu $H^2(\mathbb{R}^n)$'nin normuna denktir ve $C_c^\infty(\mathbb{R}^n)$ onun bir öz tanım kümesidir.
:::

::: proof
Plancherel teoremi (@thm:plch-plancherel) gereğince şu geçerlidir:
$$ \lVert u \rVert^2 + \lVert \Delta u \rVert^2 = \int_{\mathbb{R}^n} (1 + 16 \pi^4 |\xi|^4) \, |\hat u(\xi)|^2 \, d\xi . $$
$t = |\xi|^2$ ile $(1 + 16\pi^4 t^2) / (1 + t)^2$ oranı süreklidir, pozitiftir ve $16\pi^4$'e yakınsar, dolayısıyla $c, C > 0$ sabitlerinin arasında kalır. Buradan $c \lVert u \rVert_{H^2}^2 \le \lVert u \rVert_{-\Delta}^2 \le C \lVert u \rVert_{H^2}^2$ çıkar. $H^2(\mathbb{R}^n)$ uzayı tamdır, dolayısıyla $D(-\Delta)$ grafik normunda tamdır ve @prop:ubd-closed-graph-norm gereğince $-\Delta$ kapalıdır.

Geriye $C_c^\infty(\mathbb{R}^n)$'nin $H^2(\mathbb{R}^n)$'de yoğun olduğunu göstermek kalıyor. Önce, $\mathcal{S}(\mathbb{R}^n)$ yoğundur. $u \in H^2$ ve $w = (1 + |\xi|^2) \hat u \in L^2$ olsun. @prop:ftr-schwartz-dense gereğince $L^2$'de $\psi_k \to w$ olan $\psi_k \in C_c^\infty(\mathbb{R}^n)$ vardır. $\psi_k / (1 + |\xi|^2)$ fonksiyonu $C_c^\infty \subset \mathcal{S}$'dedir, dolayısıyla bir $u_k \in \mathcal{S}(\mathbb{R}^n)$ için $\hat u_k$'dir ve $\lVert u_k - u \rVert_{H^2} = \lVert \psi_k - w \rVert_2 \to 0$ olur.

İkinci olarak, her $\varphi \in \mathcal{S}(\mathbb{R}^n)$, $C_c^\infty$'daki fonksiyonların bir limitidir. $\chi \in C_c^\infty(\mathbb{R}^n)$, $0 \le \chi \le 1$ olan ve $|x| \le 1$ yuvarı üzerinde $\chi = 1$ olan bir fonksiyon olsun ve $\varphi_R(x) = \chi(x / R) \varphi(x)$ olsun. O zaman baskın yakınsaklık (@thm:mct-dominated) gereğince $L^2$'de $\varphi_R \to \varphi$ olur ve şu geçerlidir:
$$ \Delta \varphi_R - \Delta \varphi = \big( \chi(x/R) - 1 \big) \Delta \varphi + \frac{2}{R} \nabla \chi(x/R) \cdot \nabla \varphi + \frac{1}{R^2} (\Delta \chi)(x/R) \, \varphi . $$ {#eq:ubd-cutoff-laplacian}
Her terim $L^2$'de $0$'a yakınsar: birincisi baskın yakınsaklık gereğince, öteki ikisi ise $\nabla \chi$ ve $\Delta \chi$ sınırlı ve $\nabla \varphi, \varphi \in L^2$ olduğu için. Demek ki grafik normunda $\varphi_R \to \varphi$ olur. İkisi birlikte, $C_c^\infty(\mathbb{R}^n)$'nin grafik normuna göre $D(-\Delta)$'da yoğun olduğunu verir; iddia da budur.
:::

@fig:ubd-core, ikinci adımı, $H^2(\mathbb{R})$'de olan ama $\mathcal{S}(\mathbb{R})$'de olmayan $\varphi(x) = 1 / (1 + x^2)$ için gösteriyor. @exr:ubd-graph-norm-h2, ispattaki $c$ ve $C$ sabitlerinin $n = 1$ için en iyi değerlerini bulur.

::: figure fig:ubd-core {fig=n12-ubd-core width=0.95}
(a) $\varphi(x) = 1/(1 + x^2)$ ve $R = 1, 2$ için $\chi(x/R) \varphi$ kesilmiş fonksiyonları; burada $\chi$, $[-1, 1]$ üzerinde $1$, $[-2, 2]$ dışında $0$'dır. (b) $-d^2/dx^2$'nin grafik normunda $\lVert \chi(\cdot / R) \varphi - \varphi \rVert$ uzaklığı, logaritmik ölçeklerde. $R^{-3/2}$ gibi azalır.
:::

::: pitfall
$D(A)$'nın yoğun bir alt uzayının öz tanım kümesi olması gerekmez, çünkü yoğunluk grafik normunda geçerli olmalıdır. $C_c^\infty(0, 1)$ uzayı $L^2(0, 1)$'de yoğundur ama $A_0$'ın öz tanım kümesi değildir (@ex:ubd-core-interval).
:::

::: check chk:ubd-closable
1. $A$ kapatılabilir olsun. $D(\overline{A})$ her zaman $D(A)$'dan büyük müdür?
2. @ex:ubd-not-closable örneğindeki $A f = f(0) h$ operatörü, @prop:ubd-closable-criterion önermesinin 3. maddesini neden sağlamaz?
3. $C_c^\infty(\mathbb{R})$, $L^2(\mathbb{R})$ üzerindeki $M_x$'in bir öz tanım kümesi midir?
:::
