---
title: "Rezolvent anlamında yakınsama"
source: content/N12-spectral-theory/07-perturbation-theory/08-krel-convergence.md
source_hash: "24e002c3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sınırsız operatörler normda yakınsamaz, ama rezolventleri yakınsayabilir. Burada $A_n$ ve $A$, rezolventleri $R_n(z)$ ve $R(z)$ olan öz-eşlenik operatörlerdir.

::: definition def:krel-norm-resolvent (Norm rezolvent yakınsaması)
Her $z \in \mathbb{C} \setminus \mathbb{R}$ için $\lVert R_n(z) - R(z) \rVert \to 0$ ise norm rezolvent anlamında $A_n \to A$'dır. Buna **norm rezolvent yakınsaması** (norm resolvent convergence) denir.
:::

::: definition def:krel-strong-resolvent (Güçlü rezolvent yakınsaması)
Her $x \in \mathcal{H}$ ve her $z \in \mathbb{C} \setminus \mathbb{R}$ için $R_n(z) x \to R(z) x$ ise güçlü rezolvent anlamında $A_n \to A$'dır. Buna **güçlü rezolvent yakınsaması** (strong resolvent convergence) denir.
:::

Norm rezolvent yakınsaması güçlü rezolvent yakınsamasını gerektirir. Norm anlamı için $z = i$ yeter: $\lVert R_n(i) - R(i) \rVert \to 0$ ise @eq:krel-resolvent-at-i içinde normda $W_n(z) \to W(z)$'dir, dolayısıyla $W_n(z)^{-1} \to W(z)^{-1}$ ve $R_n(z) \to R(z)$'dir. Demek ki @thm:krel-stability, norm rezolvent yakınsaması üzerine bir teoremdir.

Öz-eşlenik $A$ için $\lVert R(z) x \rVert^2 = \int |z - t|^{-2} \, d\mu_x(t)$ (@prop:spub-integral), $\lVert R(z) \rVert \le 1 / \operatorname{dist}(z, \sigma(A))$ verir.

::: theorem thm:krel-spectral-continuity (Limitte spektrum)
1. Güçlü rezolvent anlamında $A_n \to A$ ve $\lambda \in \sigma(A)$ ise $\lambda_n \to \lambda$ olan $\lambda_n \in \sigma(A_n)$ vardır.
2. Norm rezolvent anlamında $A_n \to A$ ve $\lambda \in \mathbb{R} \setminus \sigma(A)$ ise öyle bir $\delta > 0$ vardır ki bütün büyük $n$ için $(\lambda - \delta, \lambda + \delta) \cap \sigma(A_n) = \emptyset$'dir. Demek ki bir $\lambda_{n_k} \in \sigma(A_{n_k})$ dizisinin her limiti $\sigma(A)$'da yatar.
:::

::: proof
*Madde 1.* Öyle değilse, $\operatorname{dist}(\lambda, \sigma(A_n)) \ge \delta$ olan bir $\delta > 0$ ve yine $A_n$ ile gösterdiğimiz bir alt dizi vardır. $0 < \eta < \delta / \sqrt2$ ve $z = \lambda + i\eta$ olsun. O zaman $\lVert R_n(z) \rVert \le (\delta^2 + \eta^2)^{-1/2} < \delta^{-1}$'dir. $\lambda$, $A$'nın $E$ izdüşüm değerli ölçüsünün desteğinde olduğundan (@prop:spub-spectrum-support), $E((\lambda - \eta, \lambda + \eta)) x = x$ olan bir $x$ birim vektörü vardır. Onun $\mu_x$ ölçüsü $(\lambda - \eta, \lambda + \eta)$ üzerinde taşınır ve orada $|z - t|^2 \le 2\eta^2$'dir, dolayısıyla
$$ \lVert R(z) x \rVert^2 = \int |z - t|^{-2} \, d\mu_x(t) \ge \frac{1}{2\eta^2} > \frac{1}{\delta^2} . $$
Ama $\lVert R(z) x \rVert = \lim_n \lVert R_n(z) x \rVert \le \delta^{-1}$'dir; bu bir çelişkidir.

*Madde 2.* $2\delta = \operatorname{dist}(\lambda, \sigma(A))$ ve $I = [\lambda - \delta, \lambda + \delta]$ olsun. $t \in I$ için @eq:krel-resolvent-at-i içindeki $W(t)$ tersinirdir ve $t$'ye göre süreklidir, dolayısıyla $I$ üzerinde $\lVert W(t)^{-1} \rVert \le M$'dir. $I$ üzerinde düzgün olarak $\lVert W_n(t) - W(t) \rVert \le |t - i| \, \lVert R_n(i) - R(i) \rVert \to 0$ olduğundan, $n$ yeterince büyük olunca $W_n(t)$ bütün $t \in I$ için tersinirdir ve @eq:krel-resolvent-at-i gereğince $I \subset \rho(A_n)$'dir. $\lambda_{n_k} \to \lambda \notin \sigma(A)$ ise bu, büyük $k$ için yanlış olur.
:::

Demek ki limitte spektrum birden büyüyemez, norm anlamında ise birden küçülemez de. Güçlü anlamda küçülebilir; aşağıdaki örnek bunu gösterir.

Güçlü yakınsamayı kontrol etmek kolaydır. $D$, $A$'nın bir öz tanım kümesi olsun; her $\varphi \in D$ bütün büyük $n$ için $D(A_n)$'de olsun ve $A_n \varphi \to A \varphi$ olsun. $z \notin \mathbb{R}$ ve $y = (A - z) \varphi$ için
$$ R_n(z) y - R(z) y = R_n(z) \big( (A - z) \varphi - (A_n - z) \varphi \big) = R_n(z) (A - A_n) \varphi \to 0 , $$ {#eq:krel-core-test}
çünkü $\lVert R_n(z) \rVert \le 1 / |\operatorname{Im} z|$'dir (@prop:sadj-resolvent-bound). $D$ bir öz tanım kümesi ve $\operatorname{ran}(A - z) = \mathcal{H}$ olduğundan bu $y$'ler yoğundur ve aynı sınır her $x$ için $R_n(z) x \to R(z) x$ verir.

::: example ex:krel-boxes (Büyüyen kutular)
$H^2(\mathbb{R})$ üzerinde $A = -\frac{d^2}{dx^2}$ olsun; $\sigma(A) = [0, \infty)$'dur. $L > 0$ için $H_L$, $L^2(-L, L)$ üzerinde $(-L, L)$'nin Dirichlet Laplasyeni (@def:qfrm-dirichlet-laplacian), $L^2(\mathbb{R} \setminus (-L, L))$ üzerinde ise birim dönüşümün $-1$ katı olsun. $a = 2L$ ile, $L$ kadar ötelenmiş @ex:qfrm-box gereğince
$$ \sigma(H_L) = \{ -1 \} \cup \Big\{ \Big( \frac{k \pi}{2L} \Big)^2 : k \ge 1 \Big\} . $$
Desteği $(-L, L)$'de olan $\varphi \in C_c^\infty(\mathbb{R})$ için $H_L \varphi = -\varphi'' = A \varphi$'dir. $C_c^\infty(\mathbb{R})$, $A$'nın bir öz tanım kümesidir (@prop:ubd-laplacian-core), dolayısıyla @eq:krel-core-test, $L \to \infty$ iken güçlü rezolvent anlamında $H_L \to A$ verir. @thm:krel-spectral-continuity teoreminin 1. maddesinin gerektirdiği gibi, özdeğerler $[0, \infty)$'u doldurur (@fig:krel-convergence): $\lambda$ yakınındaki aralıkları yaklaşık $\pi \sqrt\lambda / L$'dir. Ama her $L$ için $-1 \in \sigma(H_L)$ ve $-1 \notin \sigma(A)$'dır, dolayısıyla 2. madde gereğince yakınsama normda değildir.
:::

::: figure fig:krel-convergence {fig=n12-krel-convergence width=0.95}
(a) $L = 1, 2, 4, 8$ için @ex:krel-boxes örneğindeki $H_L$'nin $[-1.5, 10]$'daki spektrumları. Özdeğerler $[0, \infty)$'u doldurur ve $-1$ noktası kalır. (b) $\varphi = e^{-x^2}$ için $\lVert R_L(i) \varphi - R(i) \varphi \rVert$ hatası, logaritmik ölçekte $L$'ye göre; adımı $0.01$ olan sonlu farklarla hesaplanmıştır. $R(i)\varphi$ üstel olarak azaldığından $e^{-cL}$ gibi azalır.
:::

::: proposition prop:krel-strong-functions (Güçlü yakınsama altında fonksiyonlar)
Güçlü rezolvent anlamında $A_n \to A$ ise her sınırlı sürekli $f \colon \mathbb{R} \to \mathbb{C}$ ve her $x \in \mathcal{H}$ için $f(A_n) x \to f(A) x$'tir.
:::

@exr:krel-strong-functions bunu ispatlar. $f(t) = e^{-ist}$ ile $e^{-isA_n} x \to e^{-isA} x$ verir: @thm:ston-stone teoremindeki üniter gruplar da güçlü olarak yakınsar.

::: check chk:krel-convergence
1. $A_n = n I$ olsun. Normda $R_n(i) \to 0$ olduğunu ve $0$'ın öz-eşlenik bir operatörün rezolventi olmadığını gösterin.
2. @ex:krel-boxes örneğinde desteği $(-1, 1)$'de olan bir $\varphi \in C_c^\infty(\mathbb{R})$ alın. Hangi $L$ için $(H_L - A) \varphi = 0$'dır?
:::
