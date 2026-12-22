---
title: "Alıştırmalar"
source: content/C5-data-analysis/10-random-projections/exercises.md
source_hash: "72ea3dc4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:jll-mean-variance {level=1}
$f(x) = Gx/\sqrt{k}$ Gauss türünde bir rastgele izdüşüm ve $x \in \mathbb{R}^d$ sabit olsun. @eq:jll-chi eşitliğini kullanarak $\operatorname{E} \lVert f(x) \rVert^2 = \lVert x \rVert^2$ olduğunu ve $\lVert f(x) \rVert^2$'nin varyansının $2 \lVert x \rVert^4 / k$ olduğunu gösterin. Kaç satır, $\lVert f(x) \rVert^2 / \lVert x \rVert^2$ oranının standart sapmasını en çok 0.1 yapar?
:::

::: exercise exr:jll-million {level=1}
$n = 10^6$ ve $\varepsilon = 0.1$ iken @eq:jll-bound eşitsizliğinin 11842 satır istediğini kontrol edin. $n = 10^6$ ve $\varepsilon = 0.2$ iken ve $n = 10^9$ ve $\varepsilon = 0.1$ iken kaç satır ister? Hangi değişiklik daha çok satıra mal olur: nokta sayısının bin katına çıkması mı, bozulmanın yarıya inmesi mi?
:::

::: exercise exr:jll-sign-proxy {level=1}
$X$ rastgele bir işaret olsun. $X \in \operatorname{subG}(1)$ olduğunu Hoeffding lemması olmadan ispatlayın: $\cosh t$ ile $e^{t^2/2}$'nin kuvvet serilerini terim terim karşılaştırın.
:::

::: exercise exr:jll-uniform-proxy {level=1}
$U$, $[-1, 1]$ üzerinde düzgün dağılımlı olsun.

1. $t \ne 0$ için $\operatorname{E} e^{tU} = \sinh(t)/t$ olduğunu gösterin.
2. $\sinh(t)/t$ ile $e^{t^2/6}$'nın kuvvet serilerini terim terim karşılaştırın ve $U \in \operatorname{subG}(\frac13)$ olduğunu gösterin.
3. $\frac13$'ten küçük hiçbir vekilin işe yaramadığını gösterin.
:::

::: exercise exr:jll-coins {level=1}
Hilesiz bir parayı 1000 kez atın ve $S$ turaların sayısı olsun. @eq:jll-hoeffding eşitsizliğini kullanarak $P(\lvert S - 500 \rvert \ge 50)$'yi sınırlayın. $P(\lvert S - 500 \rvert \ge s)$ üzerindeki sınırın en çok 0.01 olduğu en küçük $s$ doğal sayısını bulun. $s$'yi $S$'nin standart sapmasıyla karşılaştırın.
:::

::: exercise exr:jll-variance-proxy {level=2}
$X \in \operatorname{subG}(\sigma^2)$ olsun. @eq:jll-subgaussian eşitsizliğinin iki tarafını $t = 0$ yakınında $t$'nin kuvvetlerine göre açın ve $\operatorname{E} X^2 \le \sigma^2$ olduğunu gösterin. @eq:jll-subgaussian eşitsizliğinin tek başına $\operatorname{E} X = 0$ olmasını zorunlu kıldığını da gösterin.
:::

::: exercise exr:jll-tail-moments {level=2}
$X$, her $s \ge 0$ için $P(\lvert X \rvert \ge s) \le 2 e^{-s^2/2}$ olan bir rastgele değişken olsun. $\operatorname{E} X^2 = \int_0^\infty 2s \, P(\lvert X \rvert \ge s) \, ds$ eşitliğini kullanarak $\operatorname{E} X^2 \le 4$ olduğunu gösterin. @prop:jll-subgaussian-tail gereğince bu, her $X \in \operatorname{subG}(1)$ için geçerlidir. @exr:jll-variance-proxy hangi daha iyi sınırı verir?
:::

::: exercise exr:jll-independence {level=2}
$X$ ve $X'$ bağımsız rastgele işaretler olsun.

1. $X + X'$'nün $\operatorname{subG}(2)$ içinde olduğunu gösterin.
2. $X + X = 2X$ için $\operatorname{E} e^{t \cdot 2X} = \cosh 2t$ olduğunu ve küçük $t \ne 0$ için $\cosh 2t > e^{t^2}$ olduğunu gösterin. $2X$'in $\operatorname{subG}(2)$ içinde olmadığı sonucuna varın.
3. $2X$'in en küçük vekili hangisidir?
:::

::: exercise exr:jll-signs-mean {level=2}
$R$, bağımsız rastgele işaretlerden oluşan $k \times d$ boyutlu bir matris ve $x \in \mathbb{R}^d$ olsun. $\operatorname{E} \lVert Rx \rVert^2 / k = \lVert x \rVert^2$ olduğunu ve aşağıdaki eşitliği gösterin:
$$ \operatorname{Var} \frac{\lVert Rx \rVert^2}{k} = \frac{2}{k} \Big( \lVert x \rVert^4 - \sum_{j=1}^d x_j^4 \Big) . $$
Bunu @exr:jll-mean-variance alıştırmasındaki Gauss varyansıyla karşılaştırın. Bir işaret izdüşümü hangi $x$ için $\lVert x \rVert^2$'yi kesin olarak korur?
:::

::: exercise exr:jll-inner-products {level=2}
$f$, $v = x + y$ ve $v = x - y$ için $(1 - \varepsilon) \lVert v \rVert^2 \le \lVert f(v) \rVert^2 \le (1 + \varepsilon) \lVert v \rVert^2$ olan bir doğrusal dönüşüm olsun. $4 x^{\mathsf T} y = \lVert x + y \rVert^2 - \lVert x - y \rVert^2$ özdeşliğini kullanarak şunu gösterin:
$$ \lvert f(x)^{\mathsf T} f(y) - x^{\mathsf T} y \rvert \le \frac{\varepsilon}{2} \big( \lVert x \rVert^2 + \lVert y \rVert^2 \big) . $$
Dönüşümün, $n$ birim vektörün bütün $x_i^{\mathsf T} x_j$ iç çarpımlarını en çok $\varepsilon$ hatayla koruması için @thm:jll-lemma teoremi hangi nokta kümesine uygulanmalıdır?
:::

::: exercise exr:jll-lean-mgf {level=2 lean=true}
Mathlib ile Lean'de `gaussianReal μ v`, $\mathbb{R}$ üzerinde beklenen değeri $\mu$ ve varyansı $v \ge 0$ olan normal dağılımdır. `mgf id P t` terimi, $P$ dağılımının moment üreten fonksiyonunun $t$'deki değeridir. @prop:mgf-normal önermesini bu biçimde, sonra da standart normal dağılım durumunu ispatlayın; bu durum @prop:jll-gaussian-bounded önermesinin eşitlikle sağlanan 1. maddesidir. Mathlib'in `mgf_id_gaussianReal` lemmasını kullanın.

```lean
import Mathlib.Probability.Distributions.Gaussian.Real

open ProbabilityTheory

theorem jll_mgf_normal (μ : ℝ) (v : NNReal) (t : ℝ) :
    mgf id (gaussianReal μ v) t = Real.exp (μ * t + v * t ^ 2 / 2) := by
  sorry

theorem jll_mgf_std_normal (t : ℝ) :
    mgf id (gaussianReal 0 1) t = Real.exp (t ^ 2 / 2) := by
  sorry
```
:::

::: lean exr:jll-lean-mgf
:::

::: exercise exr:jll-chi-best {level=3}
$Q \sim \chi^2(k)$ ve $0 < \varepsilon < 1$ olsun.

1. $(0, \frac12)$ üzerindeki $\lambda \mapsto e^{-\lambda (1 + \varepsilon) k} (1 - 2\lambda)^{-k/2}$ fonksiyonunun en küçük değerini $\lambda = \varepsilon / (2(1 + \varepsilon))$ noktasında aldığını gösterin. Demek ki @eq:jll-chi-upper, Chernoff yönteminin verdiği en iyi sınırdır.
2. Aynısını alt kuyruk için yapın ve en iyi sınırın $\exp\big( \frac{k}{2} (\varepsilon + \ln(1 - \varepsilon)) \big)$ olduğunu gösterin.
3. Alt kuyruğun sınırının daha küçük olduğunu gösterin ve @eq:jll-chi-tail içindeki kübik terimin neden üst kuyruktan geldiğini açıklayın.
:::

::: exercise exr:jll-beta {level=3}
$\beta > 0$ ve $k \ge (4 + 2\beta) \ln n / (\varepsilon^2/2 - \varepsilon^3/3)$ olsun. @thm:jll-lemma teoreminin ispatını değiştirerek, Gauss türünde rastgele izdüşümün en az $1 - n^{-\beta}$ olasılıkla bütün çiftler için @eq:jll-keep koşulunu sağladığını gösterin. Bu, bit eşlemler için $\varepsilon = 0.5$ ve $\beta = 1$ ile kaç satır ister?
:::

::: exercise exr:jll-net-lower {level=3}
$\mathbb{R}^d$'nin $B$ birim yuvarının bir $\rho$-ağı, her $y \in B$ için $\lVert y - t \rVert < \rho$ olan bir $t \in T$ bulunan sonlu bir $T \subseteq B$ kümesidir.

1. Hacimleri karşılaştırarak $B$'nin her $\rho$-ağının en az $\rho^{-d}$ noktası olduğunu gösterin.
2. @thm:jll-net teoreminin ispatını değiştirerek $B$'nin en çok $(1 + 2/\rho)^d$ noktalı bir $\rho$-ağı olduğunu gösterin.
3. Sabit bir $\rho < 1$ için, $B$'nin bir $\rho$-ağının en küçük büyüklüğünün $d$'ye göre üstel olarak büyüdüğü sonucuna varın.
:::

::: exercise exr:jll-sketch-coefficients {level=3}
@thm:jll-sketch teoreminin koşullarında $\hat r = X \hat b - y$ olsun.

1. $X(\tilde b - \hat b)$'nin $\hat r$'ye dik olduğunu ve $\lVert X \tilde b - y \rVert^2 = \lVert X (\tilde b - \hat b) \rVert^2 + \lVert \hat r \rVert^2$ olduğunu gösterin.
2. $\lVert X (\tilde b - \hat b) \rVert^2 \le \frac{2\varepsilon}{1 - \varepsilon} \lVert \hat r \rVert^2$ olduğunu çıkarın.
3. $X$'in en küçük tekil değerini kullanarak $\lVert \tilde b - \hat b \rVert$'yi sınırlayın. $X$ kötü koşullu olduğunda, artık neredeyse en küçük artık olsa bile, katsayılar neden uzağa gidebilir?
:::

::: exercise exr:jll-random-subspace {level=4 source=dasgupta2003}
Johnson ve Lindenstrauss rastgele bir alt uzay üzerine izdüşürdü. Sabit bir birim vektör ve boyutu $k$ olan, düzgün dağılımlı rastgele bir alt uzay alın. Simetri gereğince, vektörün alt uzay üzerine ortogonal izdüşümünün uzunluğunun karesi, $y = g / \lVert g \rVert$ ve $g \in \mathbb{R}^d$'nin elemanları bağımsız standart normal olmak üzere, $L = y_1^2 + \dots + y_k^2$ ile aynı dağılıma sahiptir. Bunu verilmiş kabul edin.

1. $Q_1 \sim \chi^2(k)$ ve $Q_2 \sim \chi^2(d - k)$ bağımsız olmak üzere $L = Q_1 / (Q_1 + Q_2)$ olduğunu ve $\operatorname{E} L = k/d$ olduğunu gösterin.
2. $0 < a < 1$ olsun. $Q_1 \le (1 + a) k$ ile $Q_1 + Q_2 \ge (1 - a) d$'nin birlikte $L \le \frac{1 + a}{1 - a} \cdot \frac{k}{d}$ verdiğini gösterin.
3. $\frac{1 + a}{1 - a} = 1 + \varepsilon$ olan $a$'yı seçin ve @thm:jll-chi-squared teoremini kullanarak $P\big( L > (1 + \varepsilon) k/d \big)$'yi sınırlayın. Alt kuyruğu da aynı yolla ele alın.
4. $P$, boyutu $k$ olan rastgele bir alt uzay üzerine ortogonal izdüşüm olmak üzere, $x \mapsto \sqrt{d/k} \, Px$ dönüşümü için @thm:jll-lemma teoreminin bir biçimini çıkarın.
:::

::: exercise exr:jll-achlioptas {level=4 source=achlioptas2003}
$r \in \mathbb{R}^d$'nin elemanları bağımsız rastgele işaretler, $g \in \mathbb{R}^d$'nin elemanları bağımsız standart normal ve $\lVert x \rVert = 1$ olsun. $Y = (r^{\mathsf T} x)^2$ olsun.

1. $(r^{\mathsf T} x)^{2q}$ ve $(g^{\mathsf T} x)^{2q}$'yu multinom teoremiyle açın. $\operatorname{E} r_j^{2a} = 1 \le \operatorname{E} g_j^{2a}$ eşitsizliğini ve mertebesi tek sayı olan momentlerin sıfır olmasını kullanarak her $q \ge 1$ için $\operatorname{E} Y^q \le \operatorname{E} (g^{\mathsf T} x)^{2q}$ olduğunu gösterin.
2. $0 \le t < \frac12$ için $\operatorname{E} e^{tY} \le (1 - 2t)^{-1/2}$ olduğunu çıkarın. $R$, $k \times d$ boyutlu bir işaret matrisi olmak üzere, @thm:jll-chi-squared teoremindeki üst kuyruk sınırının $\lVert Rx \rVert^2$ için geçerli olduğu sonucuna varın.
3. $\operatorname{E} Y = 1$ ve $\operatorname{E} Y^2 \le 3$ olduğunu gösterin. $u \ge 0$ için $e^{-u} \le 1 - u + u^2/2$ eşitsizliğini kullanarak her $\lambda > 0$ için $P(\lVert Rx \rVert^2 \le (1 - \varepsilon) k) \le \big( e^{\lambda (1 - \varepsilon)} (1 - \lambda + \frac32 \lambda^2) \big)^k$ olduğunu gösterin.
4. Achlioptas, $\lambda = \varepsilon / (2(1 + \varepsilon))$ seçiminin bunu en çok $e^{-k(\varepsilon^2/2 - \varepsilon^3/3)/2}$ yaptığını gösterir. Bunu verilmiş kabul edin ve @prop:jll-signs önermesini işaretler için ispatlayın.
:::

::: exercise exr:jll-bitmaps-draws {level=2 compute=true}
@fig:jll-distortion içindeki resmi, farklı tohumlu 20 Gauss ve 20 işaret matrisi için, $k = 40, 80, \dots, 400$ değerlerinde yineleyin. Her $k$ ve her tür için 20 çekilişin en küçük, orta ve en büyük bozulmasını @thm:jll-lemma teoreminin eğrisiyle birlikte çizin. 360 satırlı herhangi bir çekilişin bozulması 0.5'in üstünde midir? Matris türlerinden biri ötekinden daha iyi midir?
:::

## Konuşalım

- Lemma herhangi bir boyuttaki herhangi $n$ nokta için geçerlidir, ama bit eşlemler üzerinde temel bileşenler uzaklıkları daha iyi korur. Veriyi göz ardı eden bir dönüşümü ne zaman veriden öğrenen bir dönüşüme tercih ederdiniz?
- Rastgele bir izdüşüm her tohum için farklı bir cevap verir. Rastgele bir çekilişe bağlı bir sonuç bir raporda kabul edilebilir mi ve rapor çekiliş hakkında ne söylemelidir?
- Lemmanın sınırı, bit eşlemlerin gerektirdiği satır sayısından çok daha büyüktür. Veri en kötü durumdan uzakken, en kötü nokta kümesi için bir garanti yararlı mıdır?
