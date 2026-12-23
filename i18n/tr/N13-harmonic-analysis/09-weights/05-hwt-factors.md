---
title: "Çarpanlar"
source: content/N13-harmonic-analysis/09-weights/05-hwt-factors.md
source_hash: "48af1034"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$w_1$ ve $w_2$, $A_1$ ağırlıklarıysa $w_1 w_2^{1-p}$ bir $A_p$ ağırlığıdır. Jones bütün $A_p$ ağırlıklarının bu biçimde olduğunu ispatladı. İspat, büyüklüğü önceden belirlenmiş $A_1$ ağırlıkları yapmak için bir yöntem gerektirir.

## Majorantlar için bir algoritma

::: lemma lem:hwt-algorithm (Rubio de Francia algoritması) {lean="none: new; the series is not in Mathlib"}
$\mu$ bir ölçü ve $1 \le p < \infty$ olsun. $S$, $L^p(\mu)$'nün $h \ge 0$ fonksiyonlarını $L^p(\mu)$'nün $Sh \ge 0$ fonksiyonlarına götürsün; hemen her yerde $S(h_1 + h_2) \le S h_1 + S h_2$ ve $c \ge 0$ için $S(ch) = c \, S h$ olsun. $B > 0$ ile $\lVert Sh \rVert_p \le B \lVert h \rVert_p$ olsun. $L^p(\mu)$'deki $h \ge 0$ için şöyle tanımlayalım:
$$ \mathcal{R} h = \sum_{k=0}^\infty \frac{S^k h}{(2B)^k} , \qquad S^0 h = h . $$ {#eq:hwt-algorithm}
Seri hemen her yerde ve $L^p(\mu)$'de yakınsar ve

1. $h \le \mathcal{R} h$;
2. $\lVert \mathcal{R} h \rVert_p \le 2 \lVert h \rVert_p$;
3. hemen her yerde $S(\mathcal{R} h) \le 2B \, \mathcal{R} h$.
:::

Buna **Rubio de Francia algoritması** (Rubio de Francia algorithm) denir. $L^p(\mathbb{R}^n)$, $p > 1$, üzerinde $S = M$ için 3. özellik @eq:hwt-a1-maximal koşuludur. Demek ki $h$ hemen her yerde $0$ olan bir fonksiyon değilse $\mathcal{R} h$ bir $A_1$ ağırlığıdır (@fig:hwt-algorithm).

::: proof
$\lVert S^k h \rVert_p \le B^k \lVert h \rVert_p$'dir, dolayısıyla terimlerin normlarının toplamı en çok $\sum_k 2^{-k} \lVert h \rVert_p = 2 \lVert h \rVert_p$'dir. Minkowski eşitsizliği ve monoton yakınsaklık gereğince seri $L^p(\mu)$'de ve hemen her yerde yakınsar. Bu, 2'yi verir; 1 ise bütün terimler $\ge 0$ olduğu için geçerlidir.

3 için $h_N$, $k \le N$ olan terimlerin toplamı olsun. $S$ alt toplamsal olduğundan
$$ S(\mathcal{R} h) \le S(h_N) + S(\mathcal{R} h - h_N) \le \sum_{k=0}^N \frac{S^{k+1} h}{(2B)^k} + S(\mathcal{R} h - h_N) \le 2B \, \mathcal{R} h + S(\mathcal{R} h - h_N) . $$
Son terimin normu en çok $B \lVert \mathcal{R} h - h_N \rVert_p$'dir ve bu $0$'a yakınsar. Demek ki bu terimlerin bir alt dizisi hemen her yerde $0$'a yakınsar.
:::

::: figure fig:hwt-algorithm {fig=n13-hwt-algorithm width=0.95}
Solda: $[0, 1]$ üzerinde bir $h$ fonksiyonu (gri) ve, bir tablonun maksimal fonksiyonu ile $B = 4$ için, $\mathcal{R} h$'nin iki ile beş arasında terimli kısmi toplamları. Sağda: $\mathcal{R} h$ ve kesikli çizgiyle, hiçbir yerde ondan büyük olmayan $\frac18 M(\mathcal{R} h)$.
:::

## Jones teoremi

::: theorem thm:hwt-jones (Jones çarpanlara ayırması) {lean="none: new; Mathlib has no classes of weights"}
$1 < p < \infty$ ve $w$ bir ağırlık olsun. O zaman ancak ve ancak $w = w_1 w_2^{1 - p}$ olacak biçimde $A_1$'de $w_1$ ve $w_2$ ağırlıkları varsa $w \in A_p$'dir. $A_1$'deki bütün $w_1$ ve $w_2$ ağırlıkları için
$$ [w_1 w_2^{1-p}]_{A_p} \le [w_1]_{A_1} \, [w_2]_{A_1}^{p-1} . $$ {#eq:hwt-jones}
:::

Buna $w$'nin **Jones çarpanlara ayırması** (Jones factorization) denir. İspatta tek bir $g$ fonksiyonunun $A_1$ türünden iki koşulu sağlaması gerekir. İkisini de tek bir $S$ operatörünün içine koyarız.

::: proof
*Çarpımlar.* $w = w_1 w_2^{1-p}$ ve $v = w^{1 - p'} = w_1^{1 - p'} w_2$ olsun. Bir $Q$ küpü üzerinde hemen her yerde $\frac{1}{w_i} \le \frac{[w_i]_{A_1}}{(w_i)_Q}$'dur. Demek ki
$$ w_Q \le (w_1)_Q \Big( \frac{[w_2]_{A_1}}{(w_2)_Q} \Big)^{p-1} , \qquad v_Q \le \Big( \frac{[w_1]_{A_1}}{(w_1)_Q} \Big)^{p' - 1} (w_2)_Q . $$
$w_Q (v_Q)^{p-1}$'de bütün ortalamalar sadeleşir ve bu, @eq:hwt-jones eşitsizliğidir. Özel olarak $w$ yerel integrallenebilirdir.

*$p \ge 2$ için çarpanlar.* $w \in A_p$ ve $s = p - 1 \ge 1$ olsun. $L^p(dx)$'teki $f \ge 0$ için şöyle tanımlayalım:
$$ S_1 f = \Big( w^{-1/p} \, M(f^s w^{1/p}) \Big)^{1/s} , \qquad S_2 f = w^{1/p} \, M(f w^{-1/p}) . $$ {#eq:hwt-two-operators}
@thm:hwt-muckenhoupt gereğince $M$, $L^p(w)$ üzerinde sınırlıdır ve $\int (S_2 f)^p \, dx = \int M(f w^{-1/p})^p \, w \, dx \le C \int f^p \, dx$'tir. $M$, $L^{p'}(v)$ üzerinde de sınırlıdır, çünkü $v \in A_{p'}$'dür. $\frac ps = p'$ ve $w^{-p'/p} = v$ olduğundan şunu elde ederiz:
$$ \int (S_1 f)^p \, dx = \int M(f^s w^{1/p})^{p'} \, v \, dx \le C \int f^{s p'} \, w^{p'/p} \, v \, dx = C \int f^p \, dx . $$
İki operatör de $c \ge 0$ çarpanlarını korur. $S_2$ alt toplamsaldır, çünkü $M$ öyledir. $S_1$ için $u = w^{1/p}$ olsun. Her $B_r(x)$ yuvarı için $\big( \frac{1}{|B_r|} \int_{B_r(x)} f^s u \, dy \big)^{1/s}$ sayısı, $f$'nin bir ölçünün $L^s$ uzayındaki bir normudur. $s \ge 1$ olduğundan bu, Minkowski eşitsizliği gereğince $f$'ye göre alt toplamsaldır. $r$ üzerinden supremum da alt toplamsaldır, $S_1 f = w^{-1/(ps)} M(f^s u)^{1/s}$ de öyledir.

Demek ki @lem:hwt-algorithm, $L^p(dx)$ üzerinde $S = S_1 + S_2$ için bir $B$ sınırıyla geçerlidir. $h(x) = e^{-|x|^2}$ ve $g = \mathcal{R} h$ olsun. O zaman hemen her yerde $0 < h \le g < \infty$ ve $Sg \le 2B g$'dir. Buradan $S_1 g \le 2B g$ ve $S_2 g \le 2B g$, yani
$$ M(g^{p-1} w^{1/p}) \le (2B)^{p-1} \, g^{p-1} w^{1/p} , \qquad M(g w^{-1/p}) \le 2B \, g w^{-1/p} . $$
Sağ tarafların ikisi de hemen her yerde sonludur, dolayısıyla $w_1 = g^{p-1} w^{1/p}$ ve $w_2 = g w^{-1/p}$ fonksiyonları yerel integrallenebilirdir. @eq:hwt-a1-maximal gereğince bunlar $A_1$ ağırlıklarıdır. $w_1 w_2^{1-p}$'de $g$'nin kuvvetleri sadeleşir ve $\frac1p + \frac{p-1}{p} = 1$'dir. Demek ki $w_1 w_2^{1-p} = w$'dir.

*$p < 2$ için çarpanlar.* O zaman $p' > 2$ ve $v \in A_{p'}$'dür. Bir önceki durum gereğince, $A_1$'deki $u_1, u_2$ ağırlıklarıyla $v = u_1 u_2^{1 - p'}$'dür. $(1-p)(1-p') = 1$ olduğundan $w = v^{1-p} = u_2 \, u_1^{1-p}$ elde ederiz.
:::

$p < 2$ durumu dual ağırlığı gerektirir, çünkü $s < 1$ için $S_1$ operatörü alt toplamsal değildir. $p = 2$ için teorem, $w$'nin bir $\frac{w_1}{w_2}$ oranı olduğunu söyler.

::: example ex:hwt-factor-power (Bir kuvvetin çarpanları)
$0 < a < n(p - 1)$ olmak üzere $w = |x|^a$ olsun. O zaman $w = 1 \cdot \big( |x|^{-a/(p-1)} \big)^{1-p}$ ve $-\frac{a}{p-1} > -n$'dir. Demek ki $0 \le b < n$ için $|x|^{-b} \in A_1$ olduğunu bildiğimizde $w_1 = 1$ ve $w_2 = |x|^{-a/(p-1)}$'dir. $-n < a \le 0$ için $w_1 = |x|^a$ ve $w_2 = 1$ alın.
:::

## Bir ağırlığın logaritması

::: proposition prop:hwt-log (Ağırlıklar ve BMO) {lean="none: Mathlib has neither BMO nor classes of weights"}
1. $w \in A_2$ olsun. O zaman $\log w \in \mathrm{BMO}(\mathbb{R}^n)$ ve $\lVert \log w \rVert_{\mathrm{BMO}} \le \log (2 [w]_{A_2})$'dir.
2. $b \in \mathrm{BMO}(\mathbb{R}^n)$ gerçek olsun ve $c > 0$, $a = 2^n e \, c \, \lVert b \rVert_{\mathrm{BMO}} < 1$ olacak biçimde olsun. O zaman $e^{cb} \in A_2$ ve $[e^{cb}]_{A_2} \le \big( 1 + \frac{ea}{1 - a} \big)^2$'dir.
:::

Birinci madde Jensen eşitsizliğidir, ikincisi ise @eq:hbm-exponential üstel integrallenebilirliğidir. İspat @exr:hwt-log içindedir. Herhangi bir $p < \infty$ ile $w \in A_p$ için de logaritma BMO'dadır. Gerçekten, $p > 2$ ise $v \in A_{p'} \subseteq A_2$ ve $\log w = -(p - 1) \log v$'dir.

$c$ üzerindeki kısıtlama gereklidir. Doğru üzerinde $b = \log |x|$ için $e^{cb} = |x|^c$ yalnızca $|c| < 1$ için $A_2$'dedir.

::: check chk:hwt-factors
1. @lem:hwt-algorithm, $S = 0$ için ve $B = 1$ ile $Sh = h$ için ne verir?
2. Doğru üzerinde $|x|^{1/2}$'yi iki $A_1$ ağırlığının oranı olarak yazın.
3. @thm:hwt-jones teoreminin ispatında $h = 0$'a neden izin verilmez?
:::
