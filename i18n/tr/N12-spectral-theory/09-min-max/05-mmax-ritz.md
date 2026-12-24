---
title: "Rayleigh-Ritz ve Temple"
source: content/N12-spectral-theory/09-min-max/05-mmax-ritz.md
source_hash: "6beac0d6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A$ öz-eşlenik ve alttan sınırlı olsun; $L \subset Q(A)$'nın boyutu $n$, bir ortonormal tabanı $\varphi_1, \ldots, \varphi_n$ olsun. $A$'nın $L$'ye sıkıştırması $h = (q(\varphi_i, \varphi_j))_{i, j \le n}$ Hermitsel matrisidir ve onun $\nu_1 \le \cdots \le \nu_n$ özdeğerleri $L$'nin Ritz değerleridir. $u = \sum_j c_j \varphi_j$ için $q(u) = \langle c, h c \rangle$ ve $\lVert u \rVert = |c|$'dir.

::: proposition prop:mmax-ritz (Rayleigh-Ritz sınırları)
$k = 1, \ldots, n$ için $\mu_k(A) \le \nu_k$'dir. $\dim L' = n'$ olmak üzere $L \subset L'$ ise $L'$'nün $\nu'_k$ Ritz değerleri $k \le n$ için $\nu'_k \le \nu_k$'yi sağlar.
:::

İspat, $h$ için @thm:man-courant-fischer ile, @exr:mmax-ritz alıştırmasıdır. Demek ki artan bir $L_1 \subset L_2 \subset \cdots$ alt uzaylar dizisinin Ritz değerleri azalır. $L_n$'lerin $C$ birleşimi formun bir öz tanım kümesiyse Ritz değerleri $\mu_k(A)$'lara yakınsar. Gerçekten, $C$'nin $k$ boyutlu bir alt uzayı bir $L_n$'nin içindedir, dolayısıyla $k$ numaralı Ritz değerlerinin limiti @prop:mmax-core içindeki infimumdur. @ex:sadj-oscillator örneğinin $g_0, \ldots, g_{n-1}$ Hermite fonksiyonlarının gerdiği uzayda $-\frac{d^2}{dx^2} + x^4$ için $h$, $c_2 = 0$, $c_4 = 1$ ile @alg:krel-hermite-matrix algoritmasının matrisidir. @fig:mmax-ritz ilk dört Ritz değerini gösteriyor.

::: figure fig:mmax-ritz {fig=n12-mmax-ritz width=0.95}
(a) $-\frac{d^2}{dx^2} + x^4$'ün $g_0, \ldots, g_{n-1}$'in gerdiği uzaydaki $\nu_1, \ldots, \nu_4$ Ritz değerleri, $n = 1, \ldots, 24$'e karşı. Her biri $n = k$'de ortaya çıkar ve $\mu_k$ özdeğerine (kesikli) doğru azalır: $1.0604$, $3.7997$, $7.4557$, $11.6447$ (`Quartic` ile, $n = 60$ için Ritz değerleri). (b) $\nu_k - \mu_k$ hataları, logaritmik ölçekte, $n$'ye karşı.
:::

Bir Ritz değeri ne kadar yakın olduğunu söylemez. Bir alt sınır, spektrumun geri kalanının altında olan bir $\nu$ sayısı gerektirir.

::: theorem thm:mmax-temple (Temple eşitsizliği)
$A$ öz-eşlenik ve alttan sınırlı olsun, $\mu_1 = \inf \sigma(A)$ olsun ve $\nu \le \inf (\sigma(A) \setminus \{ \mu_1 \})$ olsun. $u \in D(A)$ için $\lVert u \rVert = 1$ ve $e = \langle u, A u \rangle < \nu$ olsun. O zaman
$$ e - \frac{\lVert A u \rVert^2 - e^2}{\nu - e} \le \mu_1 \le e . $$ {#eq:mmax-temple}
:::

::: proof
Üst sınır, @eq:qfrm-bottom ile verilir. $t \in \sigma(A)$ için ya $t = \mu_1$ ya da $t \ge \nu$'dür ve iki durumda da $(t - \mu_1)(t - \nu) \ge 0$'dır. $\mu_u$ spektral ölçüsü $\sigma(A)$ üzerinde taşınır, bir olasılık ölçüsüdür ve @prop:spub-integral gereğince $\int t \, d\mu_u = e$ ve $\int t^2 \, d\mu_u = \lVert A u \rVert^2$'dir. Demek ki
$$ 0 \le \int (t - \mu_1)(t - \nu) \, d\mu_u(t) = \lVert A u \rVert^2 - (\mu_1 + \nu) e + \mu_1 \nu , $$
yani $\mu_1 (\nu - e) \ge \nu e - \lVert A u \rVert^2$'dir. $\nu - e > 0$'a bölün ve $\nu e - \lVert A u \rVert^2 = e(\nu - e) - (\lVert A u \rVert^2 - e^2)$ yazın.
:::

Buna **Temple eşitsizliği** (Temple's inequality) denir. $\lVert A u \rVert^2 - e^2 = \lVert (A - e) u \rVert^2$ payı artığın karesidir, dolayısıyla $u$ neredeyse bir özvektör olduğunda ve $\nu$, $e$'nin epeyce üstünde olduğunda alt sınır $e$'ye yakındır. $\nu$ sayısı, bir karşılaştırma operatöründen (@cor:mmax-monotone) ya da bir simetriden elde edilen, $\mu_2$ için bir alt sınır olmalıdır; @sec:mmax-computing kuartik salınıcı için bir tane bulur.

::: example ex:mmax-temple-oscillator (Salınıcı için Temple sınırı)
$A = -\frac{d^2}{dx^2} + x^2$ olsun; özdeğerleri $1, 3, 5, \ldots$'tir (@ex:sadj-oscillator). $u$, normlanmış $e^{-x^2}$ Gauss fonksiyonu olsun; bu, $e^{-a x^2/2}$'nin $a = 2$ durumudur ve bir özvektör değildir. @ex:mmax-gaussian örneğindeki momentlerle, $A e^{-ax^2/2} = (a + (1 - a^2) x^2) e^{-ax^2/2}$ şunu verir:
$$ e = \frac{a^2 + 1}{2a} = \frac54 , \qquad \lVert A u \rVert^2 - e^2 = \frac{(1 - a^2)^2}{2a^2} = \frac98 . $$
$\nu = 3$ ile @eq:mmax-temple, $\mu_1 \ge \frac54 - \frac{9/8}{7/4} = \frac{17}{28} \approx 0.61$ verir. Gauss fonksiyonu çift fonksiyondur ve $A$'nın çift fonksiyonlara kısıtlaması, özdeğerleri $1, 5, 9, \ldots$ olan öz-eşlenik bir operatördür. Demek ki onun için @thm:mmax-temple, $\nu = 5$ ile, $\mu_1 \ge \frac54 - \frac{9/8}{15/4} = \frac{19}{20}$ verir. Demek ki $0.95 \le 1 \le 1.25$'tir.
:::

::: check chk:mmax-ritz
1. $-\frac{d^2}{dx^2} + x^2$'nin, $e^{-x^2/2}$ ve $x^2 e^{-x^2/2}$'nin gerdiği uzaydaki Ritz değerlerini bulun.
2. $A = -\frac{d^2}{dx^2} + x^2$ ve $u = (g_0 + g_1)/\sqrt2$ için @eq:mmax-temple, $\nu = 5$ ile ne verir ve yanlış giden nedir?
:::
