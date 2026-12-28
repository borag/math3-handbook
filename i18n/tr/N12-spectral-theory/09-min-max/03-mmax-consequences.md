---
title: "Sonuçlar"
source: content/N12-spectral-theory/09-min-max/03-mmax-consequences.md
source_hash: "42387df8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A$ ve $A'$, $\mathcal{H}$'de öz-eşlenik ve alttan sınırlı olsun; formları $q$ ve $q'$ olsun. $Q(A') \subset Q(A)$ ise ve bütün $u \in Q(A')$ için $q(u) \le q'(u)$ ise formlar anlamında $A \le A'$ yazarız. Daha büyük bir form tanım kümesi daha az kısıt demektir ve min-maks ilkesi bunu özdeğerler arasındaki eşitsizliklere dönüştürür.

::: corollary cor:mmax-monotone (Monotonluk)
1. Formlar anlamında $A \le A'$ ise her $k$ için $\mu_k(A) \le \mu_k(A')$'dür. $q'$ formunun $Q(A)$'nın içinde olan bir öz tanım kümesi üzerinde $q \le q'$ olması yeter.
2. $U \subset V$, $\mathbb{R}^n$'de açık kümelerse her $k$ için $\mu_k(-\Delta_V) \le \mu_k(-\Delta_U)$'dur.
:::

İspat @exr:mmax-monotone alıştırmasıdır; 2. madde için, $0$ ile genişletme $Q_U$'yu $q_V = q_U$ ile $Q_V$'nin içine götürür (@prop:qfrm-domain-inclusion). Demek ki daha büyük bir bölge, her modda, daha pes titreşir. $(0, a) \times (0, 1)$ dikdörtgeni için @ex:qfrm-box, $\pi^2 (j^2 / a^2 + k^2)$ özdeğerlerini verir ve bunlar $a$ büyüdükçe azalır (@fig:mmax-monotone).

::: figure fig:mmax-monotone {fig=n12-mmax-monotone width=0.95}
(a) $a = 1, 1.5, 2, 3$ için, her biri bir sonrakinin içinde olan $(0, a) \times (0, 1)$ dikdörtgenleri. (b) Dikdörtgenin ilk üç Dirichlet özdeğeri $\mu_1, \mu_2, \mu_3$'ün $\pi^2$'ye bölümü, $a \in [1, 3]$'e karşı. Azalırlar. $a = 1$'de $\mu_2 = \mu_3$'tür; $a = \sqrt{8/3}$'te $\mu_3$ eğrisinin bir köşesi vardır, orada $(j, k) = (1, 2)$ modu yerini $(3, 1)$'e bırakır.
:::

Bir düzeyin altındaki özdeğerleri saymak çoğu zaman onları bulmaktan kolaydır.

::: definition def:mmax-counting-function (Sayma fonksiyonu)
$A$'nın **özdeğer sayma fonksiyonu** (eigenvalue counting function), $\lambda \in \mathbb{R}$ için $N(\lambda, A) = \dim \operatorname{ran} E((-\infty, \lambda))$'dır; bu, $\{0, 1, 2, \ldots\} \cup \{\infty\}$'da bir sayıdır.
:::

$\lambda \le \Sigma$ için $N(\lambda, A)$, $\lambda$'nın altındaki özdeğerlerin katlılıklarıyla sayılmış sayısıdır ve $\lambda > \Sigma$ için $\infty$'dur (@prop:essp-characterization önermesinin 2. maddesi). @thm:mmax-min-max ile
$$ N(\lambda, A) = \# \{ k \ge 1 : \mu_k(A) < \lambda \} , $$ {#eq:mmax-counting-mu}
ve $N(\cdot, A)$, soldan sürekli, artan bir basamak fonksiyonudur.

::: lemma lem:mmax-glazman (Glazman lemması)
$N(\lambda, A)$, bütün $u \in L$, $u \ne 0$ için $q(u) < \lambda \lVert u \rVert^2$ olan $L \subset Q(A)$ alt uzaylarının boyutlarının supremumudur.
:::

::: proof
Supremuma $d$ diyelim. $L$ böyle bir alt uzay ve $\dim L > N(\lambda, A)$ ise, @thm:mmax-min-max ispatındaki gibi, $L$ üzerindeki $u \mapsto E((-\infty, \lambda)) u$ dönüşümünün sıfırdan farklı bir çekirdeği vardır ve onun içindeki bir $u \ne 0$ için, @eq:mmax-form-measure gereğince, $q(u) \ge \lambda \lVert u \rVert^2$'dir. Demek ki $d \le N(\lambda, A)$'dır. Tersine, $L$, $\operatorname{ran} E((-\infty, \lambda))$'nın sonlu boyutlu bir alt uzayı olsun. $u \in L$ için $\mu_u$ ölçüsü $[m, \lambda)$ üzerinde taşınır, dolayısıyla $u \in D(A)$'dır ve $u \ne 0$ için
$$ \lambda \lVert u \rVert^2 - q(u) = \int_{[m, \lambda)} (\lambda - t) \, d\mu_u(t) > 0 , $$
çünkü integrali alınan fonksiyon pozitiftir ve $\mu_u \ne 0$'dır. Demek ki $d \ge \dim L$ ve $d \ge N(\lambda, A)$'dır; $N(\lambda, A) = \infty$ iken de böyledir.
:::

Buna **Glazman lemması** (Glazman's lemma) denir: $Q(A)$'daki bağımsız $n$ fonksiyonun gerdiği uzayda form $\lambda$'nın altında olur olmaz $A$'nın $\lambda \le \Sigma$'nın altında en az $n$ özdeğeri vardır. Formlar anlamında $A \le A'$ ise $N(\lambda, A') \le N(\lambda, A)$'dır ve $U \subset V$ için $N(\lambda, -\Delta_U) \le N(\lambda, -\Delta_V)$'dir.

::: example ex:mmax-square-second (Karenin ikinci özdeğeri)
$R = (0, 1)^2$, $f(t) = t(1 - t)$ ve $g(t) = t(1 - t)(2t - 1)$ olsun. $s = t - \frac12$ ile, $s$'ye göre $f$ çift fonksiyon, $g$ tek fonksiyondur ve
$$ \int_0^1 f^2 = \frac{1}{30} , \quad \int_0^1 f'^2 = \frac13 , \quad \int_0^1 g^2 = \frac{1}{210} , \quad \int_0^1 g'^2 = \frac15 . $$
@ex:qfrm-box örneğindeki gibi, $\varphi_1(x, y) = f(x) f(y)$ ve $\varphi_2(x, y) = g(x) f(y)$, $Q_R$'dedir. $fg$ ve $f'g'$, $s$'ye göre tek fonksiyon olduğundan $\varphi_1$, $\varphi_2$ fonksiyonları hem $L^2(R)$'de hem $q_R$ için ortogonaldir, dolayısıyla $u = \alpha \varphi_1 + \beta \varphi_2$ üzerinde
$$ \frac{q_R(u)}{\lVert u \rVert^2} = \frac{|\alpha|^2 q_R(\varphi_1) + |\beta|^2 q_R(\varphi_2)}{|\alpha|^2 \lVert \varphi_1 \rVert^2 + |\beta|^2 \lVert \varphi_2 \rVert^2} \le \max \Big( \frac{2 \cdot \frac13}{\frac1{30}} , \ \frac{\frac15}{\frac1{210}} + \frac{\frac13}{\frac1{30}} \Big) = \max(20, 52) . $$
Demek ki $\mu_1(-\Delta_R) \le 20$ ve $\mu_2(-\Delta_R) \le 52$'dir; gerçek değerler $2\pi^2 \approx 19.74$ ve $5\pi^2 \approx 49.35$'tir. İkinci sınır, birinci özfonksiyon hakkında hiçbir bilgi gerektirmez.
:::

::: check chk:mmax-consequences
1. Özdeğerleri $\pi^2 k^2$ olan $(0, 1)$ aralığının $A$ Dirichlet Laplasyeni için $N(\lambda, A)$'yı bulun ve $N(100, A)$'yı hesaplayın.
2. Formlar anlamında $A \le A'$ olsun. $N(\lambda, A') \le N(\lambda, A)$ eşitsizliğini, min-maks ilkesi olmadan, Glazman lemmasından ispatlayın.
:::
