---
title: Çözümler
source: content/N6-measure/12-riesz-representation/solutions.md
source_hash: "c192f1db"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rmk-radon
1. $\mu((0, 1]) = 1$, bu değer $1$ noktasından gelir. $U = (0, 2)$ açık kümesi $(0, 1]$ kümesini içerir ve $\mu(U) = 1$'dir.
2. Her küme, kompakt olan sonlu alt kümelerinin birleşimidir ve sonsuz bir kümenin sonlu alt kümelerinin ölçüleri sınırlı değildir.
3. $\mu(U \setminus E) = \mu(U) - \mu(E)$ adımında. $\mu(E) = \infty$ ise bu farkın bir anlamı yoktur.
:::

::: answer chk:rmk-cc
1. Hayır. Fonksiyon hiçbir yerde $0$ olmaz, bu yüzden desteği $\mathbb{R}$'dir ve $\mathbb{R}$ kompakt değildir.
2. $f$, $[0, 1]$ üzerinde $1$, $(-\frac12, \frac32)$ dışında $0$ ve arada doğrusal olsun. Desteği $[-\frac12, \frac32]$'dir.
3. $K \subseteq \{f = 1\} \subseteq \operatorname{supp} f$ ve $f \prec U$ tanımı gereğince $\operatorname{supp} f \subseteq U$.
:::

::: answer chk:rmk-functionals
1. Hayır. $C_c(\mathbb{R})$ içinde $f(0) = 0$ ve $f(1) = 1$ olan bir $f \ge 0$ fonksiyonu $\Lambda f = -1$ verir.
2. $\Lambda 1 = \int_0^1 2x \, dx + \frac12 = \frac32$ ve $\Lambda g = \int_0^1 2x^2 \, dx + \frac14 = \frac{11}{12}$.
3. $\varphi$, $[0, 2]$ üzerinde $1$, $(-\frac12, \frac52)$ dışında $0$ ve arada doğrusal olsun. O zaman $\Lambda \varphi = \varphi(0) + \varphi(1) + \varphi(2) = 3$ olur. Dolayısıyla $\operatorname{supp} f \subseteq [0, 2]$ iken $|\Lambda f| \le 3 \lVert f \rVert_X$.
:::

::: answer chk:rmk-theorem
1. $\mu((-1, 1)) = 1$: $f(0) = 1$ olan bir $f \prec (-1, 1)$ fonksiyonu vardır. $\mu((0, 1)) = 0$: her $f \prec (0, 1)$ için $f(0) = 0$'dır. Yani bu kümelerde $\mu = \delta_0$.
2. İkisi de en çok $1$'dir ve her noktada biri $0$'dır, çünkü $\operatorname{supp} g \subseteq U \setminus \operatorname{supp} f$.
3. $K_0 = [-1, 1]$, $K_1 = [-\frac12, \frac12]$ ve $K_2 = \{0\}$ olur; ölçüleri $2$, $1$, $0$'dır. Sınırlar $\frac12 (1 + 0) = \frac12$ ve $\frac12 (2 + 1) = \frac32$'dir ve $\Lambda f = 1$ bunların arasındadır.
:::

::: answer chk:rmk-regularity
1. $U$, $k \ge 3$ için $[\frac1k, 1 - \frac1k]$ kümelerinin birleşimidir.
2. Kompakt $[0, 1]$ kümesine $\infty$ ölçüsünü verir.
3. $\mu(U \setminus K) > 0$ olduğunda her zaman $\lVert \mathbf{1}_{U \setminus K} \rVert_\infty = 1$ olur, bu yüzden sınır küçülmez.
:::

::: answer chk:rmk-dual
1. $\{|f| \ge \varepsilon\}$ kapalı ve sınırlı bir aralıktır ya da boştur, bu yüzden $f \in C_0(\mathbb{R})$. $\sin x$ fonksiyonu değildir: $\{|\sin x| \ge \frac12\}$ sınırlı değildir.
2. $\mu = 2 \delta_0$ ve $\lVert \Lambda \rVert = \mu(\mathbb{R}) = 2$.
3. $\delta_0$, çünkü her sürekli $f$ için $\frac12 (f(-1/n) + f(1/n)) \to f(0)$.
:::

::: answer chk:rmk-haar
1. $\int_1^e dx/x = 1$ ve $3E = [3, 3e]$ için de $\int_3^{3e} dx/x = 1$.
2. Evet. Bu bir Radon ölçüsüdür (@ex:rmk-radon-examples) ve $\#(k + E) = \#E$.
3. $\mathbb{R} \setminus \{0\}$ üzerinde $\mu(E) = \int_E dx/|x|$.
:::

## Alıştırmalar

::: solution exr:rmk-which-radon
$\mathbb{R}$'nin her açık kümesi $\sigma$-kompakttır, bu yüzden @thm:rmk-regular gereğince bir Borel ölçüsü ancak ve ancak kompakt kümelerde sonlu ise Radon ölçüsüdür. (a) Evet: $\delta_0(K) + m(K) \le 1 + m(K) < \infty$. (b) Evet: kompakt bir küme sonlu sayıda tam sayı içerir. (c) Hayır: $\mu([-1, 1]) = 2 \int_0^1 x^{-2} \, dx = \infty$.
:::

::: solution exr:rmk-urysohn-explicit
Fonksiyon $x \le -\frac12$ ve $x \ge 2$ için $0$, $[0, 1]$ üzerinde $1$'dir. $-\frac12 \le x \le 0$ için $d(x, \mathbb{R} \setminus V) = x + \frac12$ ve $d(x, K) = -x$ olduğundan $f(x) = 2x + 1$. $1 \le x \le 2$ için $d(x, \mathbb{R} \setminus V) = 2 - x$ ve $d(x, K) = x - 1$ olduğundan $f(x) = 2 - x$. Böylece $0 \le f \le 1$, $K$ üzerinde $f = 1$ ve $\operatorname{supp} f = [-\frac12, 2]$ kompakttır ve $(-1, 3)$ içinde kalır.
:::

::: solution exr:rmk-not-positive
(a) Pozitif. (b) Pozitif değil: desteği $(-1, 0)$ içinde olan ve $f \ne 0$ olan bir $f \ge 0$ fonksiyonu negatif bir değer verir. (c) Pozitif değil: $f(x) = \max(0, 1 - |x|/r)$ fonksiyonu $r < 1$ için $r - 1 < 0$ verir.
:::

::: solution exr:rmk-sum-measure
$\nu = \mu_1 + c \mu_2$ olsun. $\nu$ kompakt kümelerde sonludur ve $\int f \, d\nu = \int f \, d\mu_1 + c \int f \, d\mu_2$; bu önce basit fonksiyonlar için, sonra monoton yakınsaklıkla $f \ge 0$ için, sonra doğrusallıkla $f \in C_c(X)$ için geçerlidir. Yani $\nu$, $\Lambda_1 + c \Lambda_2$'yi temsil eder. $\nu$, $E$ üzerinde dıştan düzenlidir: $\nu(E) < \infty$ ve $c > 0$ ise $\mu_i(U_i) < \mu_i(E) + \varepsilon$ olacak biçimde $E$'yi içeren açık $U_i$ kümelerini ve $U = U_1 \cap U_2$ kümesini alın. O zaman $\nu(U) < \nu(E) + (1 + c) \varepsilon$. $\nu$, açık bir $U$ üzerinde içten düzenlidir: $\mu_i(K_i)$ değeri $\mu_i(U)$'ya yakın olan (ya da $\mu_i(U) = \infty$ ise büyük olan) $U$ içindeki kompakt $K_i$ kümeleri, kompakt $K_1 \cup K_2$ kümesini verir. Böylece $\nu$ bir Radon ölçüsüdür ve @thm:rmk-riesz teoremindeki teklik gereğince $\Lambda_1 + c \Lambda_2$'nin ölçüsüdür.
:::

::: solution exr:rmk-compact-space
$X$'in her kapalı alt kümesi kompakttır, bu yüzden $C_c(X)$ her sürekli fonksiyonu, bunların arasında $1$'i de içerir. $-\lVert f \rVert_X \le f \le \lVert f \rVert_X$ eşitsizliğinden $|\Lambda f| \le \lVert f \rVert_X \Lambda 1$ elde ederiz; $f = 1$ için eşitlik olur. Yani $\lVert \Lambda \rVert = \Lambda 1$. Son olarak $\mu(X) = \int 1 \, d\mu = \Lambda 1$.
:::

::: solution exr:rmk-haar-positive-reals
$f$, $[a, b] \subseteq (0, \infty)$ dışında $0$ olsun. Riemann integralinde $x = e^t$, $dx/x = dt$ değişken değiştirmesi şunu verir:
$$ \int_0^\infty f(cx) \, \frac{dx}{x} = \int_{\mathbb{R}} f(c e^t) \, dt = \int_{\mathbb{R}} f(e^{t + \log c}) \, dt = \int_{\mathbb{R}} f(e^u) \, du = \int_0^\infty f(x) \, \frac{dx}{x} , $$
burada $u = t + \log c$. Lebesgue ölçüsü değişmez değildir: $m([1, 2]) = 1$ ama $m(2 \cdot [1, 2]) = m([2, 4]) = 2$.
:::

::: solution exr:rmk-weak-riemann
$f$, $L$ sabitiyle Lipschitz olsun. $\nu_n$ için her hücre en çok $\int_{(k-1)/n}^{k/n} L (x - \frac{k-1}{n}) \, dx = \frac{L}{2n^2}$ verir, bu yüzden hata en çok $\frac{L}{2n}$'dir. $\rho_n$ için orta noktaya olan uzaklık hücre başına $\frac{L}{4n^2}$, toplamda $\frac{L}{4n}$ verir. Zayıf limitler @prop:rmk-riemann-sums ispatındaki gibi çıkar. $f(x) = x^2$ için şunu buluruz:
$$ \int f \, d\nu_n = \frac{(n - 1)(2n - 1)}{6 n^2} = \frac13 - \frac1{2n} + \frac1{6n^2} , \qquad \int f \, d\rho_n = \frac1{n^3} \sum_{k=1}^{n} \Big( k - \frac12 \Big)^2 = \frac13 - \frac1{12 n^2} . $$
Hatalar $\frac1{2n} - \frac1{6n^2}$ ve $\frac1{12 n^2}$'dir.
:::

::: solution exr:rmk-dirac-limit
Sınırlı sürekli bir $f$ için $\int f \, d\delta_{1/n} = f(1/n) \to f(0)$. $f \in C_c(\mathbb{R})$ ise büyük $n$ için $f(n) = 0$. $\delta_n$ dizisinin sonlu bir Radon ölçüsü $\mu$'ye zayıf yakınsadığını varsayalım. O zaman her $f \in C_c(\mathbb{R})$ için $\int f \, d\mu = 0$ olur, dolayısıyla @thm:rmk-riesz teoremindeki teklik gereğince $\mu = 0$. Ama $f = 1$ için $\mu(\mathbb{R}) = \lim_n 1 = 1$ çıkar.
:::

::: solution exr:rmk-cc-dense-l1
$m(\mathbb{Q}) = 0$ olduğundan $m$ için hemen her yerde $f = 0$'dır, ama $f(0) = 1$ değeri $\delta_0$ için sayılır. $g(x) = \max(0, 1 - |x|/r)$ olsun. O zaman $\int |f - g| \, d\mu = |1 - g(0)| + \int |f - g| \, dm = 0 + \int g \, dm = r$. $r < \varepsilon$ alın.
:::

::: solution exr:rmk-cc-not-dense-linf
$d = \lVert \mathbf{1}_{[0, \infty)} - g \rVert_\infty < \frac12$ olduğunu varsayalım. $|1 - g(x)| \le d$ olan $x > 0$ noktalarının $A$ kümesi, $g$ sürekli olduğundan $(0, \infty)$ içinde kapalıdır ve $(0, \infty)$ içindeki tümleyeni sıfır ölçülüdür, bu yüzden $A$ yoğundur. Yani $A = (0, \infty)$ ve süreklilikle $|1 - g(0)| \le d$. Aynı biçimde $|g(0)| \le d$. O zaman $1 \le |1 - g(0)| + |g(0)| \le 2d < 1$ olur, ki bu olanaksızdır. Özellikle bu, her $g \in C_c(\mathbb{R})$ için geçerlidir.
:::

::: solution exr:rmk-dual-signed
$\nu = \delta_0 - \delta_1$ olur; $\nu^+ = \delta_0$ ve $\nu^- = \delta_1$ olduğundan $|\nu| = \delta_0 + \delta_1$ ve $|\nu|(\mathbb{R}) = 2$. Bu $|\nu|$, @thm:rmk-regular gereğince bir Radon ölçüsüdür. $|\Lambda f| \le 2 \lVert f \rVert_X$ olduğundan $\lVert \Lambda \rVert \le 2$. $f(x) = \max(0, 1 - 2|x|) - \max(0, 1 - 2|x - 1|)$ fonksiyonu için $\lVert f \rVert_X = 1$ ve $\Lambda f = 2$. Yani $\lVert \Lambda \rVert = 2 = |\nu|(\mathbb{R})$.
:::

::: solution exr:rmk-support
Bir $x$ noktası ancak ve ancak $x$'i içeren bir açık $U$ kümesi için $\mu(U) = 0$ ise $S$ içinde değildir. Yani $X \setminus S$, ölçüsü $0$ olan açık kümelerin birleşimi $W$'dir ve açıktır. $W$ içindeki kompakt bir $K$ kümesi, ölçüsü $0$ olan sonlu sayıda açık kümeyle örtülür, bu yüzden $\mu(K) = 0$. $W$ üzerinde içten düzenlilik $\mu(W) = 0$ verir. $\mathbb{R}$ üzerindeki $m$ için boş olmayan her açık kümenin ölçüsü pozitiftir, bu yüzden $S = \mathbb{R}$. $\delta_x$ için $S = \{x\}$. $[0, 1]$ üzerindeki $\mu_n$ için $S = \{\frac1n, \frac2n, \dots, 1\}$.
:::

::: solution exr:rmk-lusin
Adım 1. $0 \le f < 1$ olsun ve $f$, bir $C$ kompakt kümesinin dışında $0$ olsun. $s_0 = 0$ ve $s_k = \lfloor 2^k f \rfloor / 2^k$ olsun. O zaman $s_k - s_{k-1}$ yalnızca $0$ ve $2^{-k}$ değerlerini alır, yani $C$ içinde bir Borel kümesi $T_k$ için $2^{-k} \mathbf{1}_{T_k}$'dir ve $0 \le f - s_k < 2^{-k}$ olduğundan $f = \sum_k 2^{-k} \mathbf{1}_{T_k}$. @thm:rmk-urysohn-lch gereğince kapanışı kompakt olan, $C$'yi içeren bir açık $V$ vardır. @prop:rmk-inner-finite ve dıştan düzenlilik, $C_k \subseteq T_k \subseteq V_k \subseteq V$ ve $\mu(V_k \setminus C_k) < 2^{-k} \varepsilon$ olacak biçimde kompakt $C_k$ ve açık $V_k$ kümelerini verir. $C_k \prec h_k \prec V_k$ olan $h_k$ fonksiyonlarını alın ve $g = \sum_k 2^{-k} h_k$ olsun. Seri düzgün yakınsar, bu yüzden $g$ süreklidir ve $V$ dışında $g = 0$ olduğundan $g \in C_c(X)$. $V_k \setminus C_k$ dışında $h_k = \mathbf{1}_{T_k}$. Dolayısıyla ölçüsü $\varepsilon$'dan küçük olan $\bigcup_k (V_k \setminus C_k)$ kümesinin dışında $g = f$ olur.

Adım 2. $f$, $\mu(A) < \infty$ olan bir $A$ dışında $0$ olsun. $A \cap \{|f| > M\}$ kümeleri $M \to \infty$ iken $\varnothing$'ye azalır, bu yüzden birinin ölçüsü $\varepsilon/3$'ten küçüktür. @prop:rmk-inner-finite gereğince $\mu(A \setminus C) < \varepsilon/3$ olan kompakt bir $C \subseteq A$ vardır. $f_1 = f \mathbf{1}_{C \cap \{|f| \le M\}}$ olsun; bu, ölçüsü $2 \varepsilon/3$'ten küçük bir küme dışında $f$'ye eşittir. Adım 1'i, değerleri $[0, \frac12]$ içinde olan $f_1^+/(2M)$ ve $f_1^-/(2M)$ fonksiyonlarına $\varepsilon/6$ ile uygulayın. Bu, $g^+$ ve $g^-$ verir ve $g = 2M (g^+ - g^-)$, ölçüsü $\varepsilon/3$'ten küçük bir küme dışında $f_1$'e eşittir.
:::

::: solution exr:rmk-weak-cdf
$x$ ve $h > 0$ sabit olsun. $g$, $(-\infty, x]$ üzerinde $1$, $[x + h, \infty)$ üzerinde $0$ ve arada doğrusal olsun; $G(y) = g(y + h)$ olsun. İkisi de sınırlı ve süreklidir ve $G \le \mathbf{1}_{(-\infty, x]} \le g$. Dolayısıyla şu sağlanır:
$$ \begin{aligned} F(x - h) &\le \int G \, d\mu = \lim_n \int G \, d\mu_n \le \liminf_n F_n(x) \\ &\le \limsup_n F_n(x) \le \lim_n \int g \, d\mu_n = \int g \, d\mu \le F(x + h) . \end{aligned} $$
$h \to 0$ alın. $F$, $x$ noktasında sürekli ise iki uç da $F(x)$'e yakınsar.
:::

::: solution exr:rmk-riesz1909
$a < t < b$ için @eq:bv-riesz-ramp eşitliğindeki $h_{t, n}$ rampaları $n \to \infty$ iken $\mathbf{1}_{[a, t]}$'ye azalır ve $0 \le h_{t, n} \le 1$; $\mu([a, b]) < \infty$ olduğundan $1$ integrallenebilirdir. Baskın yakınsaklık teoremi gereğince $\alpha(t) = \lim_n \Lambda h_{t, n} = \lim_n \int h_{t, n} \, d\mu = \mu([a, t])$. Ayrıca $\alpha(b) = \Lambda 1 = \mu([a, b])$. $\alpha(a) = 0$ olduğundan, $a$ noktasındaki bir nokta kütlesi $\alpha$'nın $a$'da sağdan bir sıçraması olarak görünür: @thm:salg-continuity gereğince $\lim_{t \downarrow a} \alpha(t) = \mu(\{a\})$.
:::

::: solution exr:rmk-haar1933
$V_N$'nin $k$ ötelemesi $[0, a]$'yı örtsün. Bunların birleşimi $[0, a]$'yı içeren açık bir kümedir, bu yüzden bir $\eta > 0$ için $[-\eta, a + \eta]$'yı içerir ve $k/N \ge a + 2\eta > a$. Yani $k \ge \lfloor aN \rfloor + 1$. Tersine, $k = \lfloor aN \rfloor + 1$ olsun, yani $k/N > a$. Küçük $\eta > 0$ için $-\eta + j (\frac1N - \eta)$, $j = 0, \dots, k - 1$ ötelemeleri üst üste biner ve $[0, a]$'yı içeren $(-\eta, k/N - k \eta)$ aralığını örter. $K$, $i = 1, \dots, q$ için ayrık kapalı $[a_i, b_i]$ aralıklarının birleşimi olsun. $1/N$ aralarındaki her boşluktan küçük olduğunda, $V_N$'nin bir ötelemesi bunlardan en çok biriyle kesişir. Yani $(K : V_N) = \sum_i (\lfloor (b_i - a_i) N \rfloor + 1)$ ve
$$ \frac{(K : V_N)}{([0, 1] : V_N)} = \frac{\sum_i (\lfloor (b_i - a_i) N \rfloor + 1)}{N + 1} \to \sum_i (b_i - a_i) = m(K) . $$
:::

::: solution exr:rmk-compute
Go programı $k = 2$ için $0.375$ ve $2.875$ sınırlarını, $k = 12$ için $1.49890137$ ve $2.50036621$ sınırlarını verir. Bunlar $\frac32 (1 - 3h)$ ve $\frac32 (1 + h) + 1$'dir. Çadırlar $\frac32$ etrafında simetriktir, bu yüzden $\int x \, t_h(x) \, dx = \frac32 \int t_h \, dx$ ve $t_h(1) = 0$ iken $T_h(1) = 1$. Limitler $\mu((1, 2)) = \int_1^2 x \, dx = \frac32$ ve $\mu([1, 2]) = \frac32 + 1 = \frac52$'dir. $1$ noktasındaki nokta kütlesi $[1, 2]$ içindedir ama $(1, 2)$ içinde değildir. $\Lambda f = f(1)$ için sınırlar her $h$ için $0$ ve $1$'dir: ölçü $\delta_1$'dir.
:::

::: solution exr:rmk-lean
Bir Dirac ölçüsü sonludur, bu yüzden kompakt kümelerde sonludur.

```lean
import Mathlib.MeasureTheory.Integral.RieszMarkovKakutani.Real

open MeasureTheory

#check @RealRMK.rieszMeasure
#check @RealRMK.integral_rieszMeasure

example {X : Type*} [TopologicalSpace X] [MeasurableSpace X] (x : X) :
    IsFiniteMeasureOnCompacts (Measure.dirac x) :=
  ⟨fun K _ => measure_lt_top (Measure.dirac x) K⟩
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
