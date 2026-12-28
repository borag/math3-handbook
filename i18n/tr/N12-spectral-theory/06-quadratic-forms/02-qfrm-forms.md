---
title: "Yarı çift doğrusal formlar"
source: content/N12-spectral-theory/06-quadratic-forms/02-qfrm-forms.md
source_hash: "21732528"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:qfrm-form (Yarı çift doğrusal form)
$Q$, $\mathcal{H}$'nin yoğun bir alt uzayı olsun. Birinci değişkende eşlenik doğrusal, ikincisinde doğrusal olan bir $q : Q \times Q \to \mathbb{C}$ dönüşümüne **yarı çift doğrusal form** (sesquilinear form), $Q(q) = Q$'ya da onun **form tanım kümesi** (form domain) denir. $q(u, v) = \overline{q(v, u)}$ ise form simetriktir; $q(u) = q(u, u)$ olmak üzere, bütün $u \in Q$ için $q(u) \ge m \lVert u \rVert^2$ ise form $m \in \mathbb{R}$ ile alttan sınırlıdır.
:::

Bu bölümde form, simetrik ve alttan sınırlı bir yarı çift doğrusal formdur. Her yarı çift doğrusal form, $q(u, v) = \frac14 \sum_{k=0}^{3} i^k q(i^k u + v)$ kutuplama özdeşliği gereğince, $q(u)$ değerleriyle belirlenir.

::: definition def:qfrm-semibounded (Yarı sınırlı operatör)
Bütün $u \in D(S)$ için $\langle u, S u \rangle \ge m \lVert u \rVert^2$ olan simetrik bir $S$ operatörüne, $m$ ile alttan sınırlı bir **yarı sınırlı operatör** (semibounded operator) denir. O zaman $S \ge m$ yazarız. $S$'nin formu, $Q(q_S) = D(S)$ ile $q_S(u, v) = \langle u, S v \rangle$'dir.
:::

Öz-eşlenik bir $A$ için alt sınır spektrumdan okunur: $A \ge m$, ancak ve ancak $\sigma(A) \subset [m, \infty)$ ise geçerlidir ve şu eşitlik sağlanır:
$$ \inf \sigma(A) = \inf \{ \langle x, A x \rangle : x \in D(A), \ \lVert x \rVert = 1 \} . $$ {#eq:qfrm-bottom}
Gerçekten, $\mu_x$, $\sigma(A)$ üzerinde olmak üzere (@prop:spub-spectrum-support) $\langle x, A x \rangle = \int \lambda \, d\mu_x(\lambda)$'dır (@prop:spub-integral) ve $\lambda_0 \in \sigma(A)$ için $E((\lambda_0 - \varepsilon, \lambda_0 + \varepsilon)) \ne 0$'ın görüntüsündeki bir $x$ birim vektörü $\langle x, A x \rangle \le \lambda_0 + \varepsilon$ eşitsizliğini sağlar.

## Kapalı formlar

$q$, $m$ ile alttan sınırlı olsun. $Q(q)$ üzerindeki $\langle u, v \rangle_q = q(u, v) + (1 - m) \langle u, v \rangle$ iç çarpımının form normu şudur:
$$ \lVert u \rVert_q = \big( q(u) + (1 - m) \lVert u \rVert^2 \big)^{1/2} \ge \lVert u \rVert . $$
$q(u) + (1 - m') \lVert u \rVert^2 \le (1 + m - m') \lVert u \rVert_q^2$ olduğundan başka bir $m' < m$ alt sınırı denk bir norm verir.

::: definition def:qfrm-closed (Kapalı form)
Alttan sınırlı bir $q$ formunun $Q(q)$ tanım kümesi form normunda tamsa, $q$'ya **kapalı yarı çift doğrusal form** (closed sesquilinear form), kısaca kapalı denir.
:::

::: definition def:qfrm-form-core (Kapatılabilir form, formun öz tanım kümesi)
Bir $q$ formunun kapalı bir genişlemesi, yani $Q(q) \subset Q(p)$ ve $Q(q)$ üzerinde $p = q$ olan kapalı bir $p$ formu varsa $q$ kapatılabilirdir. En küçük kapalı genişleme $\bar q$ kapanışıdır. $p$ kapalı bir form olsun; form normu için $Q(p)$'de yoğun olan bir $D \subset Q(p)$ alt uzayına bu **formun öz tanım kümesi** (form core) denir.
:::

$m$ ile alttan sınırlı bir $q$ formu, ancak ve ancak şu koşul sağlanıyorsa kapatılabilirdir:
$$ u_n \in Q(q) , \quad \lVert u_n \rVert \to 0 , \quad q(u_n - u_k) \to 0 \text{, } n, k \to \infty \quad \text{iken; o zaman} \quad q(u_n) \to 0 . $$ {#eq:qfrm-closable}
Gerçekten, $Q(q)$'nun $\mathcal{H}$ içine kapsama dönüşümü, $Q(q)$'nun form normundaki $\hat Q$ tamlaması üzerinde, normu en çok $1$ olan bir $\iota$ dönüşümüne genişler ve @eq:qfrm-closable, $\iota$'nın birebir olduğunu söyler. O zaman $\iota(\hat Q)$ üzerinde $\bar q(\iota x) = \lVert x \rVert_{\hat Q}^2 - (1 - m) \lVert \iota x \rVert^2$, öz tanım kümesi $Q(q)$ olan kapalı bir genişlemedir; $Q(q)$'daki form Cauchy dizileri $Q(p)$'de yakınsadığından her kapalı $p$ genişlemesinin içindedir. Tersine, kapalı bir genişlemede @eq:qfrm-closable içindeki gibi bir dizi $Q(p)$'de, $\mathcal{H}$'deki limiti olan $0$'a yakınsar.

Sonraki önerme, kapalı bir formun bir limitte yukarı sıçrayamayacağını söyler (@fig:qfrm-closed).

::: proposition prop:qfrm-lower-semicontinuous (Kapalı olmak, alttan yarı sürekli olmak demektir)
Alttan sınırlı bir $q$ formu, ancak ve ancak şu özelliği taşıyorsa kapalıdır: $u_n \in Q(q)$, $\mathcal{H}$'de $u_n \to u$ ve $L = \liminf q(u_n) < \infty$ ise $u \in Q(q)$ ve $q(u) \le L$'dir.
:::

::: proof
$q$'ya $c \lVert u \rVert^2$ eklendiğinde iki özellik de aynı kalır, dolayısıyla $q(u) \ge \lVert u \rVert^2$ ve $\lVert u \rVert_q^2 = q(u)$ olduğunu varsayabiliriz.

Özelliği varsayalım ve $(u_n)$ form normunda Cauchy olsun. $\mathcal{H}$'de de Cauchy'dir ve bir $u$ limiti vardır. $\varepsilon > 0$ verildiğinde, $k, n \ge N$ için $q(u_k - u_n) \le \varepsilon^2$ olan bir $N$ seçin. Bir $n \ge N$'yi sabit tutalım; $k \to \infty$ iken $u_k - u_n \to u - u_n$'dir, dolayısıyla özellik $u - u_n \in Q(q)$ ve $q(u - u_n) \le \varepsilon^2$ verir. Demek ki $u \in Q(q)$'dur ve form normunda $u_n \to u$ olur.

Tersine $q$ kapalı, $\mathcal{H}$'de $u_n \to u$ ve $L < \infty$ olsun. $q(u_n) \to L$ olan bir alt diziye geçelim. $C_N$, $n \ge N$ olan $u_n$'lerin dışbükey bileşimlerinin kümesi ve $d_N = \inf \{ \lVert v \rVert_q : v \in C_N \}$ olsun. O zaman $d_N^2 \le \inf_{n \ge N} q(u_n)$ olduğundan $d_N$, $d^2 \le L$ olan bir $d$'ye artarak yakınsar. $\lVert v_N \rVert_q^2 \le d_N^2 + 1/N$ olan bir $v_N \in C_N$ seçin. $M \ge N$ için $\frac12 (v_N + v_M)$ orta noktası $C_N$'dedir, dolayısıyla form normu en az $d_N$'dir ve paralelkenar yasası şunu verir:
$$ \lVert v_N - v_M \rVert_q^2 = 2 \lVert v_N \rVert_q^2 + 2 \lVert v_M \rVert_q^2 - 4 \big\lVert \tfrac12 (v_N + v_M) \big\rVert_q^2 \le 2 (d_M^2 - d_N^2) + \tfrac{2}{N} + \tfrac{2}{M} . $$
Demek ki $(v_N)$ form normunda Cauchy'dir ve $Q(q)$'da, $\lVert w \rVert_q = d$ olan bir $w$'ye yakınsar. $\mathcal{H}$'de $v_N$, $n \ge N$ olan $u_n$ noktalarının dışbükey bir bileşimidir, dolayısıyla $\lVert v_N - u \rVert \le \sup_{n \ge N} \lVert u_n - u \rVert \to 0$'dır. Buradan $w = u$, $u \in Q(q)$ ve $q(u) = d^2 \le L$ çıkar.
:::

::: figure fig:qfrm-closed {fig=n12-qfrm-closed width=0.95}
$L^2$'de $u_n \to u$ boyunca $q(u_n)$ değerleri ve $q(u)$. (a) $H_0^1(0, 1)$ üzerinde kapalı $\int_0^1 |u'|^2$ formu ve $u_n = \sin \pi x + \frac1n \sin n\pi x$: $n \ge 2$ için $q(u_n) = \pi^2$ ve $q(u) = \pi^2/2$'dir. (b) @ex:qfrm-point-form örneğinin $|u(0)|^2$ nokta formu ve $u_n = (1 - e^{-n^2 x^2}) e^{-x^2}$: $q(u_n) = 0$'dır ve limitin değeri daha büyüktür, $1$'dir.
:::

::: example ex:qfrm-point-form (Bir uzayda kapatılabilir olan, başka birinde olmayan bir form)
$H^1(\mathbb{R})$'nin elemanları süreklidir ve N8'in $\lVert u \rVert_{H^1}^2 = \int (1 + |\xi|^2) |\hat u(\xi)|^2 \, d\xi$ normu için, $s = 1$ ile @thm:tdis-sobolev-embedding gereğince, $C^2 = \int (1 + |\xi|^2)^{-1} \, d\xi = \pi$ olmak üzere $\sup |u|^2 \le C^2 \lVert u \rVert_{H^1}^2$'dir. Form normunun karesi olan $\lVert u' \rVert^2 + \lVert u \rVert^2$, $\int (1 + 4\pi^2 |\xi|^2) |\hat u|^2$'dir ve aynı argüman onun için $\int (1 + 4\pi^2 |\xi|^2)^{-1} \, d\xi = \frac12$ sabitini verir; bu sabit keskindir, eşitlik $e^{-|x|}$ için sağlanır. $p(u) = |u(0)|^2$ olsun.

$Q(p) = H^1(\mathbb{R})$ ile $L^2(\mathbb{R})$'de $p$ kapatılabilir değildir: $u_n = e^{-n^2 x^2}$ için $\lVert u_n \rVert^2 = \sqrt{\pi/2} / n \to 0$ ve $p(u_n - u_k) = 0$'dır, ama $p(u_n) = 1$'dir, dolayısıyla @eq:qfrm-closable bozulur. $H^1(\mathbb{R})$ Hilbert uzayında ise $p(u) \le \pi \lVert u \rVert_{H^1}^2$'dir, dolayısıyla $p$ kapalıdır.
:::

::: check chk:qfrm-forms
1. $\mathcal{H}$'nin tamamı üzerinde $|q(u, v)| \le C \lVert u \rVert \lVert v \rVert$ olan sınırlı bir $q$ formunun kapalı olduğunu gösterin.
2. @fig:qfrm-closed içindeki resmin (a) panelinde $\lVert u_n - u \rVert$'yi bulun ve $u_n \to u$'nun $L^2$'de geçerli olduğunu, form normunda ise geçerli olmadığını kontrol edin.
:::
