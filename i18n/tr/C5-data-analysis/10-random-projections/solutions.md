---
title: "Çözümler"
source: content/C5-data-analysis/10-random-projections/solutions.md
source_hash: "fb5a2987"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:jll-opening
1. Bir bit eşlemin her pikseli 0 ya da 1'dir, dolayısıyla $x - y$'nin her elemanı $-1$, 0 ya da 1'dir. Bu elemanın karesi ancak ve ancak pikseller farklıysa 1'dir ve $\lVert x - y \rVert^2$ bu kareleri toplar.
2. Bir doğrusal dönüşüm için $f(x) - f(y) = f(x - y)$'dir. Dolayısıyla görüntülerin uzaklığının karesi $f(x - y)$'nin uzunluğunun karesidir ve bu, ortalamada $\lVert x - y \rVert^2$'ye eşittir.
3. İki skorun farkı, $x - y$'nin ilk $k$ temel doğrultunun gerdiği uzay üzerine ortogonal izdüşümünün bir ortonormal tabanda yazılmış hâlidir. Bir ortogonal izdüşüm bir vektörü hiçbir zaman uzatmaz. Ortalama iki noktadan da çıkarılır, bu yüzden $x - y$'de sadeleşir.
:::

::: answer chk:jll-subgaussian
1. $\operatorname{E} e^{tX} = \frac12 e^t + \frac12 e^{-t} = \cosh t$'dir. Değişken $[-1, 1]$ içindedir, dolayısıyla @prop:jll-gaussian-bounded $2^2/4 = 1$ vekilini verir. $3X$ değişkeni $[-3, 3]$ içindedir ve önerme $6^2/4 = 9$ verir; bu aynı zamanda $3^2 \cdot 1$'dir.
2. Genel olarak hayır. $X + X = 2X$, $\operatorname{subG}(4\sigma^2)$ içindedir ve rastgele bir işaret için daha küçük hiçbir vekil işe yaramaz (@exr:jll-independence). İki terim bağımsız değildir.
3. $P(\lvert S - 50 \rvert \ge 20) \le 2 e^{-2 \cdot 400/100} = 2 e^{-8}$ olur; bu, yaklaşık $6.7 \cdot 10^{-4}$'tür.
:::

::: answer chk:jll-norm
1. @eq:jll-chi gereğince $Q \sim \chi^2(k)$ olmak üzere $\lVert f(x) \rVert^2 = \lVert x \rVert^2 Q/k$'dir. Dolayısıyla beklenen değer $\lVert x \rVert^2$, varyans $\lVert x \rVert^4 \cdot 2k/k^2 = 2 \lVert x \rVert^4 / k$'dir.
2. Sınır 1.318'dir; bu 1'den büyüktür ve her olasılık en çok 1'dir.
3. $(r^{\mathsf T} x)^2 = (r_1 + r_2)^2$, iki işaret aynıysa 4, farklıysa 0'dır; her birinin olasılığı $\frac12$'dir. Dolayısıyla $\operatorname{E} (r^{\mathsf T} x)^2 = 2 = \lVert x \rVert^2$ ve $\operatorname{E} \lVert Rx \rVert^2 / k = 2$'dir.
:::

::: answer chk:jll-lemma
1. $x_i = x_j$ olan bir çift, her $f$ için @eq:jll-keep koşulunu $0 \le 0 \le 0$ olarak sağlar, dolayısıyla hiçbir zaman başarısız olmaz. İspat doğrusallığı $f(x_i) - f(x_j) = f(x_i - x_j)$ eşitliğinde kullanır; bu, çifti sabit bir vektör hakkında bir soruya dönüştürür.
2. $\ln n^2 = 2 \ln n$ olduğundan sağ taraf iki katına çıkar. $\varepsilon = 0.25$ için payda $\frac1{12}$ yerine $\frac1{32} - \frac1{192} = \frac5{192}$'dir. Dolayısıyla sağ taraf $\frac{192}{60} = 3.2$ katına çıkar.
3. $48 \ln n < 1024$ olduğunda, yani $n < e^{64/3}$ olduğunda; bu sayı yaklaşık $1.8 \cdot 10^9$'dur.
:::

::: answer chk:jll-subspace
1. $v$ yerine $cv$ konduğunda @eq:jll-embedding koşulunun bütün tarafları $c^2$ ile çarpılır. Dolayısıyla eşitsizlik, $v / \lVert v \rVert$ için geçerliyse $v \ne 0$ için de geçerlidir; $v = 0$ için de geçerlidir.
2. İki nokta birbirinden 2 uzaklığındadır. $\rho \le 2$ için bir $\rho$-ağı iki noktayı da içermelidir, $\rho > 2$ için ise tek bir nokta yeter. $1 + 2/\rho$ sınırı ancak ve ancak $\rho \le 2$ ise en az 2'dir.
3. $GU$'nun $i$ numaralı satırı $g_i^{\mathsf T} U$'dur; burada $g_i$, $G$'nin $i$ numaralı satırıdır. Onun $j$ numaralı elemanı $g_i^{\mathsf T} u_j$'dir ve @thm:normal-affine gereğince varyansı $\lVert u_j \rVert^2 = 1$ olan bir normal değişkendir. Aynı satırın iki elemanının kovaryansı $u_j^{\mathsf T} u_l = 0$'dır ve elemanları korelasyonsuz olan, birlikte normal dağılımlı bir vektörün elemanları bağımsızdır. Farklı satırlar bağımsızdır.
:::

::: answer chk:jll-sketch
1. $Xb - y = [X \ y] \begin{bmatrix} b \\ -1 \end{bmatrix}$, $[X \ y]$'nin sütunlarının bir doğrusal bileşimidir.
2. Çarpan, her $b$ için $\lVert S(Xb - y) \rVert$'yi $1/\sqrt{m}$ ile çarpar. Pozitif bir çarpan, hangi $b$'nin minimize ettiğini değiştirmez.
3. Oranın karesi en çok $(1 + 0.5)/(1 - 0.5) = 3$'tür, dolayısıyla normların oranı en çok $\sqrt{3}$'tür.
:::

::: answer chk:jll-randomized
1. $A \Omega$'nın $i$ numaralı satırı $a_i^{\mathsf T} \Omega = (\Omega^{\mathsf T} a_i)^{\mathsf T}$'dir. $\Omega^{\mathsf T}$, elemanları bağımsız standart normal olan $\ell \times n$ boyutlu bir matristir ve her satır için aynıdır. Dolayısıyla her satır, $1/\sqrt{\ell}$ çarpanı olmadan, $a_i$'nin aynı Gauss türünde rastgele izdüşüm altındaki görüntüsüdür.
2. Ortadaki eşitsizlik, $\lVert f(x_i) - f(x_{j'}) \rVert^2 \le \lVert f(x_i) - f(x_j) \rVert^2$.
3. Bit eşlemlerin birçok uzaklık karesi birbirine eşittir. Bu durumda en yakın 10 indisin kümesi tek değildir ve 10. komşuyla aynı uzaklıktaki bir komşu, onların herhangi biri kadar yakındır.
:::

## Çözümler

::: solution exr:jll-mean-variance
@eq:jll-chi gereğince $Q \sim \chi^2(k)$ olmak üzere $\lVert f(x) \rVert^2 = \lVert x \rVert^2 Q / k$'dir ve $Q$'nun beklenen değeri $k$, varyansı $2k$'dir (@prop:sdist-chi-squared-mgf). Buradan şu çıkar:
$$ \operatorname{E} \lVert f(x) \rVert^2 = \lVert x \rVert^2 , \qquad \operatorname{Var} \lVert f(x) \rVert^2 = \frac{\lVert x \rVert^4}{k^2} \cdot 2k = \frac{2 \lVert x \rVert^4}{k} . $$
Oranın standart sapması $\sqrt{2/k}$'dir; bu, $k \ge 200$ olduğunda en çok 0.1'dir.
:::

::: solution exr:jll-million
$\varepsilon = 0.1$ için payda $\frac{1}{200} - \frac{1}{3000} = \frac{7}{1500}$'dür ve $4 \ln 10^6 = 24 \ln 10$'dur. Dolayısıyla $k \ge 24 \ln 10 \cdot \frac{1500}{7} = 11841.9$ olur ve 11842 satır gerekir. $\varepsilon = 0.2$ için payda $\frac{13}{750}$'dir ve $k \ge 24 \ln 10 \cdot \frac{750}{13} = 3188.2$ olur, yani 3189 satır gerekir. $n = 10^9$ ve $\varepsilon = 0.1$ için $4 \ln n = 36 \ln 10$ ve $k \ge 17762.8$ olur, yani 17763 satır gerekir. Nokta sayısının bin katına çıkması, satır sayısını 1.5 katına çıkarır. Bozulmanın yarıya inmesi ise satır sayısını üç katından fazlasına çıkarır.
:::

::: solution exr:jll-sign-proxy
$\operatorname{E} X = 0$ ve $\operatorname{E} e^{tX} = \cosh t$'dir. İki seri şudur:
$$ \cosh t = \sum_{j \ge 0} \frac{t^{2j}}{(2j)!} , \qquad e^{t^2/2} = \sum_{j \ge 0} \frac{t^{2j}}{2^j \, j!} . $$
$(2j)!$ çarpımı $j$ tane çift çarpan, yani $2, 4, \dots, 2j$ çarpanlarını içerir ve bunların çarpımı $2^j j!$'dir. Dolayısıyla $(2j)! \ge 2^j j!$ olur, birinci serinin her terimi ikincinin aynı terimini aşmaz ve $\cosh t \le e^{t^2/2}$'dir.
:::

::: solution exr:jll-uniform-proxy
1. $\operatorname{E} e^{tU} = \frac12 \int_{-1}^1 e^{tu} \, du = \frac{e^t - e^{-t}}{2t} = \frac{\sinh t}{t}$.
2. İki seri şudur:
$$ \frac{\sinh t}{t} = \sum_{j \ge 0} \frac{t^{2j}}{(2j + 1)!} , \qquad e^{t^2/6} = \sum_{j \ge 0} \frac{t^{2j}}{6^j \, j!} . $$
$(2j + 1)! \ge 6^j j!$ olduğunu gösterelim. $j = 0$ için iki taraf da 1'dir. $j$'den $j + 1$'e geçerken sol taraf $(2j + 2)(2j + 3) = 2(j + 1)(2j + 3)$ çarpanını, sağ taraf ise $6(j + 1)$ çarpanını kazanır; $2j + 3 \ge 3$ olduğundan bu ikincisi daha büyük değildir. Bütün terimler negatif olmayan sayılardır, dolayısıyla $\sinh(t)/t \le e^{t^2/6}$'dır. $\operatorname{E} U = 0$ ile birlikte bu, $U \in \operatorname{subG}(\frac13)$ demektir.
3. @exr:jll-variance-proxy gereğince her vekil en az $\operatorname{Var} U = \frac13$'tür.
:::

::: solution exr:jll-coins
Her atış $[0, 1]$ içindedir, dolayısıyla $\sum_i (b_i - a_i)^2 = 1000$'dir ve @eq:jll-hoeffding eşitsizliğinin iki kuyruğu şunu verir:
$$ P(\lvert S - 500 \rvert \ge s) \le 2 e^{-2 s^2 / 1000} = 2 e^{-s^2/500} . $$
$s = 50$ için sınır $2 e^{-5} = 0.0135$'tir. Sınır, $s^2 \ge 500 \ln 200$ olduğunda, yani $s \ge 51.47$ olduğunda en çok 0.01'dir, dolayısıyla en küçük doğal sayı $s = 52$'dir. $S$'nin standart sapması $\sqrt{250}$'dir ve 52, 3 ile 4 standart sapma arasındadır.
:::

::: solution exr:jll-variance-proxy
$t$'de ve $-t$'de @eq:jll-subgaussian sınırı $\operatorname{E} e^{\lvert tX \rvert} \le \operatorname{E} e^{tX} + \operatorname{E} e^{-tX} < \infty$ verir. Dolayısıyla moment üreten fonksiyon 0 yakınında sonludur ve şunlar geçerlidir:
$$ \operatorname{E} e^{tX} = 1 + t \operatorname{E} X + \frac{t^2}{2} \operatorname{E} X^2 + o(t^2) , \qquad e^{\sigma^2 t^2 / 2} = 1 + \frac{\sigma^2 t^2}{2} + o(t^2) . $$
$\operatorname{E} X = \mu \ne 0$ ise, $\mu$ ile aynı işaretli küçük $t$ için sol taraf $1 + t\mu + o(t)$'dir ve sağ taraftan büyüktür. Demek ki @eq:jll-subgaussian, $\mu = 0$ olmasını zorunlu kılar. Sonra 1 çıkarın, $t^2$'ye bölün ve $t \to 0$ alın: $\operatorname{E} X^2 \le \sigma^2$. Beklenen değer 0 olduğundan bu, varyanstır.
:::

::: solution exr:jll-tail-moments
$$ \operatorname{E} X^2 = \int_0^\infty 2s \, P(\lvert X \rvert \ge s) \, ds \le \int_0^\infty 4s \, e^{-s^2/2} \, ds = \Big[ -4 e^{-s^2/2} \Big]_0^\infty = 4 . $$
@exr:jll-variance-proxy daha iyi olan $\operatorname{E} X^2 \le 1$ sınırını verir. Kuyruk sınırı moment üreten fonksiyonu unuttuğu için bir çarpan kaybeder.
:::

::: solution exr:jll-independence
1. Rastgele bir işaret, @prop:jll-gaussian-bounded gereğince $\operatorname{subG}(1)$ içindedir ve $a_1 = a_2 = 1$ ile @thm:jll-subgaussian-sum, $X + X' \in \operatorname{subG}(2)$ verir.
2. $\operatorname{E} e^{2tX} = \frac12 (e^{2t} + e^{-2t}) = \cosh 2t$'dir. Seriler
$$ \cosh 2t - e^{t^2} = (1 + 2t^2 + O(t^4)) - (1 + t^2 + O(t^4)) = t^2 + O(t^4) , $$
verir; bu, küçük $t \ne 0$ için pozitiftir. Demek ki @eq:jll-subgaussian, $\sigma^2 = 2$ için geçersizdir.
3. En küçük vekil 4'tür: ölçekleme gereğince $2X \in \operatorname{subG}(4)$'tür ve $\operatorname{Var} 2X = 4$'tür, dolayısıyla @exr:jll-variance-proxy gereğince daha küçük hiçbir vekil işe yaramaz.
:::

::: solution exr:jll-signs-mean
Bir $r$ satırı için $Y = (r^{\mathsf T} x)^2 = \sum_j x_j^2 + 2 \sum_{j < l} r_j r_l x_j x_l$ olsun. $j < l$ olan her $r_j r_l$ çarpımı rastgele bir işarettir. Farklı çiftlere ait böyle iki çarpım korelasyonsuzdur, çünkü çiftler eşit olmadıkça $\operatorname{E} r_j r_l r_{j'} r_{l'} = 0$'dır. Dolayısıyla $\operatorname{E} Y = \lVert x \rVert^2$'dir ve şu geçerlidir:
$$ \operatorname{Var} Y = 4 \sum_{j < l} x_j^2 x_l^2 = 2 \Big( \lVert x \rVert^4 - \sum_j x_j^4 \Big) . $$
$k$ satır bağımsızdır, dolayısıyla $\lVert Rx \rVert^2 / k$'nin beklenen değeri $\lVert x \rVert^2$, varyansı $\operatorname{Var} Y / k$'dir. Bu, hiçbir zaman $2 \lVert x \rVert^4 / k$ Gauss varyansından büyük değildir. Ancak ve ancak $\sum_j x_j^4 = \lVert x \rVert^4$ ise, yani $x$'in sıfırdan farklı en çok bir elemanı varsa 0'dır. O zaman her $R$ için $\lVert Rx \rVert^2 = k \lVert x \rVert^2$ olur.
:::

::: solution exr:jll-inner-products
Doğrusallıktan $f(x)^{\mathsf T} f(y) = \frac14 (\lVert f(x + y) \rVert^2 - \lVert f(x - y) \rVert^2)$ olur. $x^{\mathsf T} y = \frac14 (\lVert x + y \rVert^2 - \lVert x - y \rVert^2)$'yi çıkarın:
$$ \lvert f(x)^{\mathsf T} f(y) - x^{\mathsf T} y \rvert \le \frac{\varepsilon}{4} \big( \lVert x + y \rVert^2 + \lVert x - y \rVert^2 \big) = \frac{\varepsilon}{4} \big( 2 \lVert x \rVert^2 + 2 \lVert y \rVert^2 \big) . $$
@thm:jll-lemma teoremini $x_1, \dots, x_n, -x_1, \dots, -x_n$ biçimindeki $2n$ noktaya uygulayın. Bunların farkları arasında $x_i - x_j$ ve $x_i + x_j$ vardır. O zaman birim vektörler için hata en çok $\varepsilon$'dur ve @eq:jll-bound içinde $\ln n$ yerine $\ln (2n)$ vardır.
:::

::: solution exr:jll-lean-mgf
Mathlib'in `mgf_id_gaussianReal` lemması, `gaussianReal μ v`'nin moment üreten fonksiyonunu `fun t => Real.exp (μ * t + v * t ^ 2 / 2)` fonksiyonu olarak ifade eder. Dolayısıyla bir yeniden yazma birinci hedefi kapatır. Standart normal dağılım için yeniden yazma, `v`'nin gerçek sayılara dönüştürülmesi farkıyla, geriye `Real.exp (0 * t + 1 * t ^ 2 / 2) = Real.exp (t ^ 2 / 2)` bırakır. Sonra `simp`, 0 ve 1 çarpanlarını kaldırır.

```lean
import Mathlib.Probability.Distributions.Gaussian.Real

open ProbabilityTheory

theorem jll_mgf_normal (μ : ℝ) (v : NNReal) (t : ℝ) :
    mgf id (gaussianReal μ v) t = Real.exp (μ * t + v * t ^ 2 / 2) := by
  rw [mgf_id_gaussianReal]

theorem jll_mgf_std_normal (t : ℝ) :
    mgf id (gaussianReal 0 1) t = Real.exp (t ^ 2 / 2) := by
  rw [mgf_id_gaussianReal]
  simp
```
:::

::: solution exr:jll-chi-best
1. $\varphi(\lambda) = -\lambda (1 + \varepsilon) k - \frac{k}{2} \ln (1 - 2\lambda)$, sınırın logaritması olsun. O zaman $\varphi'(\lambda) = -(1 + \varepsilon) k + k/(1 - 2\lambda)$ ve $\varphi''(\lambda) = 2k/(1 - 2\lambda)^2 > 0$'dır. Dolayısıyla $\varphi$ dışbükeydir ve en küçük değerini $1 - 2\lambda = 1/(1 + \varepsilon)$ olduğu yerde, yani $\lambda = \varepsilon / (2(1 + \varepsilon))$ noktasında alır. Orada $\varphi = -\frac{k}{2} (\varepsilon - \ln (1 + \varepsilon))$'dur ve bu, @eq:jll-chi-upper sınırıdır.
2. $\lambda > 0$ için $\psi(\lambda) = \lambda (1 - \varepsilon) k - \frac{k}{2} \ln (1 + 2\lambda)$ olsun. Bu fonksiyon dışbükeydir ve $\psi'(\lambda) = 0$ denklemi $1 + 2\lambda = 1/(1 - \varepsilon)$ verir, dolayısıyla $\lambda = \varepsilon/(2(1 - \varepsilon))$ ve $\psi = \frac{k}{2} (\varepsilon + \ln (1 - \varepsilon))$ olur.
3. $\varepsilon + \ln (1 - \varepsilon) \le -(\varepsilon - \ln (1 + \varepsilon))$ olduğunda, yani $\ln \frac{1 + \varepsilon}{1 - \varepsilon} \ge 2\varepsilon$ olduğunda alt kuyruğun sınırı daha küçüktür. Bu geçerlidir, çünkü $\ln \frac{1 + \varepsilon}{1 - \varepsilon} = 2 \sum_{j \ge 0} \frac{\varepsilon^{2j+1}}{2j+1}$'dir ve serinin her terimi pozitiftir. @thm:jll-chi-squared teoreminin ispatı, alt kuyruğun üssünün en çok $-\varepsilon^2/2$ olduğunu gösterir. Üst kuyruğun $\varepsilon - \ln(1 + \varepsilon)$ üssü ise $\varepsilon^2/2$'den küçüktür, çünkü $\varepsilon > 0$ için $\ln(1 + \varepsilon) > \varepsilon - \varepsilon^2/2$'dir. Demek ki üst kuyruk kübik terimi gerektirir.
:::

::: solution exr:jll-beta
Yeni $k$ ile $k (\varepsilon^2/2 - \varepsilon^3/3)/2 \ge (2 + \beta) \ln n$ olur. Dolayısıyla bir çiftin başarısız olma olasılığı en çok $2 e^{-(2 + \beta) \ln n} = 2 n^{-2-\beta}$'dır. Birleşim sınırı gereğince en az bir çiftin başarısız olma olasılığı en çok şudur:
$$ \frac{n (n - 1)}{2} \cdot 2 n^{-2-\beta} < n^{-\beta} . $$
$\beta = 1$ ile bit eşlemler için sağ taraf $359.706$'nın $\frac{6}{4}$ katıdır, yani 539.56'dır, dolayısıyla 540 satır gerekir.
:::

::: solution exr:jll-net-lower
1. $t \in T$ olan $B(t, \rho)$ açık yuvarları $B$'yi örter. Dolayısıyla hacimlerinin toplamı en az $B$'nin hacmidir: $\lvert T \rvert c_d \rho^d \ge c_d$ ve $\lvert T \rvert \ge \rho^{-d}$.
2. @thm:jll-net teoreminin ispatındaki gibi maksimal bir ayrılmış $T \subseteq B$ kümesi alın. Bir $y \in B$ için her $t \in T$ ile $\lVert y - t \rVert \ge \rho$ olsaydı $y$'yi $T$'ye ekleyebilirdik. Demek ki $T$ bir $\rho$-ağıdır. $B(t, \rho/2)$ yuvarları ikişer ikişer ayrıktır ve $B(0, 1 + \rho/2)$ içinde kalır; hacimler $\lvert T \rvert \le (1 + 2/\rho)^d$ verir.
3. En küçük büyüklük $(1/\rho)^d$ ile $(1 + 2/\rho)^d$ arasındadır. $\rho < 1$ için ikisi de 1'den büyük bir sayının kuvvetidir, dolayısıyla ikisi de $d$'ye göre üstel olarak büyür.
:::

::: solution exr:jll-sketch-coefficients
1. $X \tilde b - y = X (\tilde b - \hat b) + \hat r$'dir. Normal denklemler (@thm:normal-equations) gereğince $X^{\mathsf T} \hat r = 0$'dır, dolayısıyla her $c$ için $(Xc)^{\mathsf T} \hat r = c^{\mathsf T} X^{\mathsf T} \hat r = 0$ olur. Pisagor teoremi özdeşliği verir.
2. @eq:jll-sketch ve madde 1 gereğince $\lVert X (\tilde b - \hat b) \rVert^2 \le \big( \frac{1 + \varepsilon}{1 - \varepsilon} - 1 \big) \lVert \hat r \rVert^2 = \frac{2\varepsilon}{1 - \varepsilon} \lVert \hat r \rVert^2$ olur.
3. $\sigma_p$, $X$'in en küçük tekil değeri olsun. O zaman $\lVert Xc \rVert \ge \sigma_p \lVert c \rVert$'dir, dolayısıyla şu geçerlidir:
$$ \lVert \tilde b - \hat b \rVert \le \frac{1}{\sigma_p} \sqrt{\frac{2\varepsilon}{1 - \varepsilon}} \, \lVert \hat r \rVert . $$
$X$ kötü koşullu olduğunda $\sigma_p$ küçüktür. $b$'nin, $\sigma_p$'nin sağ tekil vektörü boyunca değişmesi $Xb$'yi az değiştirir, bu yüzden artık bunu neredeyse hiç görmez ve katsayılar uzağa gidebilir.
:::

::: solution exr:jll-random-subspace
1. $Q_1 = g_1^2 + \dots + g_k^2$ ve $Q_2 = g_{k+1}^2 + \dots + g_d^2$ olsun. Bunlar bağımsızdır, dağılımları $\chi^2(k)$ ve $\chi^2(d - k)$'dir ve $\lVert g \rVert^2 = Q_1 + Q_2$'dir, dolayısıyla $L = Q_1/(Q_1 + Q_2)$'dir. Simetri gereğince $\operatorname{E} y_i^2$ sayıları eşittir ve toplamları $\operatorname{E} \lVert y \rVert^2 = 1$'dir. Dolayısıyla her biri $1/d$'dir ve $\operatorname{E} L = k/d$ olur.
2. O zaman $L = Q_1 / (Q_1 + Q_2) \le (1 + a) k / ((1 - a) d)$ olur.
3. $a = \varepsilon / (2 + \varepsilon)$ ve $h(a) = a^2/2 - a^3/3$ olsun. $L > (1 + \varepsilon) k/d$ ise $Q_1 > (1 + a) k$ ya da $Q_1 + Q_2 < (1 - a) d$'dir. $Q_1 + Q_2 \sim \chi^2(d)$ ve $d \ge k$ olduğundan @thm:jll-chi-squared ve birleşim sınırı şunu verir:
$$ P\big( L > (1 + \varepsilon) k/d \big) \le e^{-k h(a)/2} + e^{-d h(a)/2} \le 2 e^{-k h(a)/2} . $$
Alt kuyruk için $a' = \varepsilon/(2 - \varepsilon)$ olsun; o zaman $(1 - a')/(1 + a') = 1 - \varepsilon$ olur. $L < (1 - \varepsilon) k/d$ olayı $Q_1 < (1 - a') k$ ya da $Q_1 + Q_2 > (1 + a') d$ olmasını gerektirir ve olasılığı en çok $2 e^{-k h(a')/2}$'dir. $a \le a'$ ve $h$, $(0, 1)$ üzerinde artan olduğundan iki kuyruk da en çok $2 e^{-k h(a)/2}$'dir.
4. $x_i \ne x_j$ olan bir çift için $u = (x_i - x_j) / \lVert x_i - x_j \rVert$ olsun. O zaman $\lVert \sqrt{d/k} \, P u \rVert^2$'nin dağılımı $(d/k) L$'nin dağılımıdır, dolayısıyla çiftin başarısız olma olasılığı en çok $4 e^{-k h(a)/2}$'dir. $k \ge (4 \ln n + 2 \ln 2) / h(\varepsilon/(2 + \varepsilon))$ ise bu en çok $2/n^2$'dir ve çiftler üzerinde birleşim sınırı, @thm:jll-lemma teoremindeki gibi, en az $1/n$ başarı olasılığını verir. Küçük $\varepsilon$ için $h(\varepsilon/(2 + \varepsilon))$, $\varepsilon^2/8$'e yakındır, dolayısıyla bu basit ispat @eq:jll-bound eşitsizliğinin istediğinin yaklaşık dört katı satır ister. Dasgupta ve Gupta, $L$'nin dağılımını doğrudan sınırlar ve böyle bir çarpan kaybetmez [@dasgupta2003].
:::

::: solution exr:jll-achlioptas
1. Multinom teoremi gereğince $(r^{\mathsf T} x)^{2q}$, $c_\alpha > 0$ ve $\sum_j \alpha_j = 2q$ olan $c_\alpha \prod_j (r_j x_j)^{\alpha_j}$ terimlerinin bir toplamıdır; $(g^{\mathsf T} x)^{2q}$'nun terimleri de, $r$ yerine $g$ konmuş olarak, aynıdır. Bağımsızlık gereğince bir terimin beklenen değeri $c_\alpha \prod_j x_j^{\alpha_j} \operatorname{E} r_j^{\alpha_j}$'dir. Bir $\alpha_j$ tek sayıysa $\operatorname{E} r_j^{\alpha_j} = \operatorname{E} g_j^{\alpha_j} = 0$'dır. Hepsi çift sayıysa $\prod_j x_j^{\alpha_j} \ge 0$ ve $\operatorname{E} r_j^{\alpha_j} = 1 \le \operatorname{E} g_j^{\alpha_j}$'dir. Demek ki $r$ için her terim, $g$ için aynı terimden büyük değildir.
2. $t \ge 0$ için $e^{tY} = \sum_q t^q Y^q / q!$ serisinin terimleri negatif değildir, dolayısıyla madde 1, $\operatorname{E} e^{tY} \le \operatorname{E} e^{t (g^{\mathsf T} x)^2}$ verir. $g^{\mathsf T} x$ değişkeni standart normaldir (@thm:normal-affine), dolayısıyla karesinin dağılımı $\chi^2(1)$'dir ve sağ taraf $(1 - 2t)^{-1/2}$'dir. $R$'nin satırları bağımsızdır, dolayısıyla $\operatorname{E} e^{t \lVert Rx \rVert^2} \le (1 - 2t)^{-k/2}$ olur ve @thm:jll-chi-squared teoreminin üst kuyruk ispatı hiç değişmeden geçerlidir.
3. $Y$'nin çapraz terimlerinin beklenen değeri 0'dır, dolayısıyla $\operatorname{E} Y = \lVert x \rVert^2 = 1$'dir ve madde 1, $\operatorname{E} Y^2 \le \operatorname{E} (g^{\mathsf T} x)^4 = 3$ verir. Demek ki $\operatorname{E} e^{-\lambda Y} \le 1 - \lambda + \frac32 \lambda^2$ olur. $e^{-\lambda \lVert Rx \rVert^2}$ için Markov eşitsizliği, alt kuyruğun ispatındaki gibi, şunu verir:
$$ P\big( \lVert Rx \rVert^2 \le (1 - \varepsilon) k \big) \le e^{\lambda (1 - \varepsilon) k} \big( \operatorname{E} e^{-\lambda Y} \big)^k \le \Big( e^{\lambda (1 - \varepsilon)} \big( 1 - \lambda + \tfrac32 \lambda^2 \big) \Big)^k . $$
4. Artık iki kuyruk da en çok $e^{-k (\varepsilon^2/2 - \varepsilon^3/3)/2}$'dir, dolayısıyla @eq:jll-one-vector, uzunluğu 1'e ölçekledikten sonra her $x$ için, $Rx/\sqrt{k}$ ile geçerlidir. O zaman @exr:jll-beta alıştırmasının ispatı $1 - n^{-\beta}$ başarı olasılığını verir.
:::

::: hint exr:jll-bitmaps-draws
Her tohum için 400 satırlı bir matris kullanın ve her $k$ için, `Extremes` fonksiyonunun yaptığı gibi, onun ilk $k$ satırını alın. Bozulma, $1 - \min r_{ij}$ ile $\max r_{ij} - 1$'in büyüğüdür. Her tohum her $k$ için 1613706 çiftin tümünü gerektirir, bu yüzden uzaklık karelerini, `Recall` fonksiyonunun yaptığı gibi, satır satır güncelleyin.
:::
