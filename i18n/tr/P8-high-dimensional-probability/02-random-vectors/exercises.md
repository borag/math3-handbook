---
title: Alıştırmalar
source: content/P8-high-dimensional-probability/02-random-vectors/exercises.md
source_hash: "3b3d4daa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:rvd-cube {level=1}
$U$, $[-1, 1]^n$ küpünde düzgün dağılımlı olsun; yani koordinatları bağımsız ve $[-1, 1]$ üzerinde düzgün dağılımlıdır.

1. $\mathbb{E} \lvert U \rvert^2$ değerini hesaplayın ve $sU$ vektörünü izotrop yapan $s > 0$ sayısını bulun.
2. $sU$ vektörünün uzunluğunu $[-s, s]^n$ küpünün bir köşesinin uzunluğuyla karşılaştırın. Büyük $n$ için hacmin neredeyse tamamı nerededir?
:::

::: exercise exr:rvd-diagonal {level=1}
$d = (1, 1, \ldots, 1) \in \mathbb{R}^n$ olsun.

1. $d$ ile standart tabanın $e_1$ vektörü arasındaki açıyı $n = 10^4$ için hesaplayın.
2. Sıfırdan farklı hiçbir vektörün, bütün $e_i$ vektörleriyle yaptığı açıların kosinüslerinin hepsinin birden mutlak değerce $1/\sqrt n$ sayısından küçük olamayacağını ispatlayın.
:::

::: exercise exr:rvd-three-points {level=1}
$X$, düzlemin üç noktası $a_1, a_2, a_3$ üzerinde düzgün dağılımlı olsun.

1. $a_1 + a_2 + a_3 = 0$ olsun. $X$'in ancak ve ancak bu noktalar $\sqrt2$ yarıçaplı çember üzerindeki bir eşkenar üçgenin köşeleri ise izotrop olduğunu ispatlayın. İpucu: sütunları $(a_i, 1)/\sqrt3$ olan $3 \times 3$ matrisi kullanın.
2. Düzlemin iki noktası üzerinde ortalaması $0$ olan hiçbir dağılımın izotrop olmadığını gösterin. İki nokta üzerinde, ortalaması başka olan izotrop bir dağılım bulun.
:::

::: exercise exr:rvd-sum-isotropic {level=1}
$X$ ve $Y$, $\mathbb{R}^n$ içinde bağımsız ve izotrop olsun; ortalamaları $\mu$ ve $\nu$ olsun.

1. $\mathbb{E}[(X + Y)(X + Y)^{\mathsf T}]$ matrisini hesaplayın.
2. $\mu = 0$ olduğunu varsayın. Hangi $s > 0$ için $s(X + Y)$ izotroptur?
3. Boyut $1$ iken, $X + Y$ toplamının kendisini izotrop yapan $X$ ve $Y$ bulun.
:::

::: exercise exr:rvd-isotropic-proof {level=2}
@prop:rvd-isotropic önermesinin üç maddesini ispatlayın. Madde 1 için, simetrik bir matris için geçerli olan $4 x^{\mathsf T} \Sigma y = (x + y)^{\mathsf T} \Sigma (x + y) - (x - y)^{\mathsf T} \Sigma (x - y)$ formülünü kullanın.
:::

::: exercise exr:rvd-whitening {level=2}
$X$, $\mathbb{R}^n$ içinde, $\Sigma = \mathbb{E}[X X^{\mathsf T}]$ matrisi tersinir olan bir rastgele vektör olsun.

1. $A$ gerçek bir $n \times n$ matris olsun. $AX$'in ancak ve ancak bir $Q$ ortogonal matrisi ile $A = Q \Sigma^{-1/2}$ ise izotrop olduğunu ispatlayın.
2. $n = 2$, $\delta = \sqrt{\det \Sigma}$ ve $\tau = \sqrt{\operatorname{tr} \Sigma + 2 \delta}$ olsun. Cayley-Hamilton teoremini kullanarak $\Sigma^{1/2} = (\Sigma + \delta I) / \tau$ olduğunu ispatlayın.
3. @fig:rvd-isotropic içindeki matris için $\Sigma^{-1/2}$ matrisini hesaplayın.
:::

::: exercise exr:rvd-variance-half {level=2}
1. $\log \Gamma$ fonksiyonunun dışbükeyliğini kullanarak $(\mathbb{E} \lvert g \rvert)^2 \ge n - 1$ eşitsizliğinin $n \ge 2$ için geçerli olduğunu gösterin. Demek ki her boyutta $\operatorname{Var} \lvert g \rvert \le 1$ olur.
2. $\big\lvert \sqrt a - 1 - \frac{a - 1}{2} + \frac{(a-1)^2}{8} \big\rvert \le \frac12 \lvert a - 1 \rvert^3$ eşitsizliğini $a \ge 0$ için ispatlayın. İpucu: $a = z^2$ koyun ve $(z - 1)^3$ çarpanını dışarı alın.
3. $a = \lvert g \rvert^2 / n$ olsun. $\mathbb{E}[(a - 1)^2] = \frac2n$ ve $\mathbb{E}[(a - 1)^4] = \frac{12 n^2 + 48 n}{n^4}$ olduğunu gösterin. Buradan $\operatorname{Var} \lvert g \rvert \to \frac12$ sonucunu çıkarın.
:::

::: exercise exr:rvd-archimedes {level=2}
$\theta$, $\mathbb{R}^3$ içindeki $S^2$ küresi üzerinde düzgün dağılımlı olsun.

1. $\theta_1$ koordinatının $[-1, 1]$ üzerinde düzgün dağılımlı olduğunu gösterin. Buradan şu sonucu çıkarın: kürenin, onu kesen ve aralarındaki uzaklık $h$ olan iki paralel düzlem arasında kalan parçasının alanı, düzlemler nerede olursa olsun $2 \pi h$ olur.
2. Yeryüzünün ne kadarlık bir payı $30$ derece güney ile $30$ derece kuzey enlemleri arasındadır? Dünyayı bir yuvar olarak alın.
3. Hangi $n$ için $\theta_1$ koordinatının $S^{n-1}$ üzerindeki dağılımı, $[-1, 1]$ aralığının ortasından çok uçlarında yoğunlaşır?
:::

::: exercise exr:rvd-two-random {level=2}
$\theta$ ve $\theta'$ bağımsız ve $S^{n-1}$ üzerinde düzgün dağılımlı olsun.

1. $\mathbb{E} \langle \theta, \theta' \rangle^2 = \frac1n$ olduğunu gösterin.
2. $n \ge 3$ olsun. $\frac{1}{2 \sqrt n} < \lvert \langle \theta, \theta' \rangle \rvert < \frac{2}{\sqrt n}$ eşitsizliğinin en az $0.35$ olasılıkla sağlandığını gösterin.
3. $n = 2$ için @eq:rvd-one-coordinate ile verilen yoğunluk $c_n$ ile sınırlı değildir. Neden? $\mathbb{P}\big( \lvert \langle \theta, \theta' \rangle \rvert \le \frac{1}{2 \sqrt2} \big)$ olasılığını hesaplayın.
:::

::: exercise exr:rvd-basis-norm {level=3}
$X = \sqrt n \, e_J$, @ex:rvd-basis örneğindeki rastgele vektör olsun.

1. $\lVert X \rVert_{\psi_2} = \sqrt{n / \log(n + 1)}$ olduğunu ispatlayın. İpucu: $s$'yi sabit tutunca $\exp(\langle X, x \rangle^2/s^2)$ ifadesinin ortalaması $(x_1^2, \ldots, x_n^2)$ vektörünün dışbükey bir fonksiyonudur.
2. Sonucu, $K$ için @eq:rvd-few-points eşitsizliğinin $N = n$ nokta için verdiği alt sınırla karşılaştırın.
3. $2n$ nokta üzerinde, ortalaması $0$ ve normu aynı olan izotrop bir dağılım bulun.
:::

::: exercise exr:rvd-small-ball {level=3}
$X_1, \ldots, X_n$ bağımsız olsun ve her $X_i$'nin en çok $M$ olan bir yoğunluğu olsun.

1. $\mathbb{E} e^{-\lambda X_i^2} \le M \sqrt{\pi / \lambda}$ eşitsizliğinin $\lambda > 0$ için geçerli olduğunu gösterin.
2. $\mathbb{P}(\lvert X \rvert \le t \sqrt n) \le (C M t)^n$ eşitsizliğini bütün $t > 0$ için, $C = \sqrt{2 \pi e}$ ile ispatlayın. Bunu standart Gauss vektörü ve $t = 0.1$ için @eq:rvd-norm-tail eşitsizliğinden gelen sınırla karşılaştırın.
3. @ex:rvd-sparse örneğini kullanarak sınırlı yoğunlukların gerekli olduğunu gösterin.
:::

::: exercise exr:rvd-ball {level=3}
$U$, $\mathbb{R}^n$ uzayının birim yuvarında düzgün dağılımlı ve $X = \sqrt{n + 2} \; U$ olsun.

1. $X$'in izotrop olduğunu gösterin.
2. $\lVert X \rVert_{\psi_2} \le \sqrt8$ eşitsizliğinin her $n$ için geçerli olduğunu gösterin. İpucu: @alg:rvd-sphere ve @thm:rvd-sphere.
:::

::: exercise exr:rvd-five-cycle {level=3}
Çizge, $5$ köşeli ve ağırlıkları $1$ olan döngü olsun.

1. $u_k = (\cos \frac{4 \pi k}{5}, \sin \frac{4 \pi k}{5})$ vektörleri $k = 0, \ldots, 4$ için verilsin. Bu vektörler için @eq:rvd-cut içindeki ayrıtlar üzerinden toplamı hesaplayın.
2. Bunun $M_v$ maksimumu olduğunu ispatlayın. İpucu: ayrıtlar üzerinden $\sum \langle u_i, u_j \rangle$ toplamını komşuluk matrisiyle yazın ve bu matrisin en küçük özdeğeri olan $2 \cos \frac{4\pi}{5}$ sayısını kullanın.
3. Yuvarlanmış kesimin ortalama değerini, en büyük kesim $M$'yi ve bu ikisinin $M_v$'ye oranlarını hesaplayın. Yuvarlamanın hemen hemen kesin olarak bir en büyük kesim bulduğunu gösterin.
:::

::: exercise exr:rvd-psd-grothendieck {level=3}
$A = (a_{ij})$, bütün $s \in \{-1, 1\}^N$ için $\sum a_{ij} s_i s_j \le 1$ koşulunu sağlayan pozitif yarı tanımlı bir $N \times N$ matris olsun.

1. $B$ pozitif yarı tanımlı başka bir $N \times N$ matris olsun. $\sum a_{ij} b_{ij} \ge 0$ olduğunu gösterin.
2. $\sum a_{ij} \langle u_i, u_j \rangle \le \frac\pi2$ eşitsizliğini, gerçek bir Hilbert uzayındaki bütün $u_1, \ldots, u_N$ birim vektörleri için ispatlayın. İpucu: arksinüsün pozitif katsayılı bir kuvvet serisi vardır; @eq:rvd-tensor-power eşitliğini kullanın.
3. Aynı sınırı, iki birim vektör ailesiyle $\big\lvert \sum a_{ij} \langle u_i, v_j \rangle \big\rvert$ için ispatlayın.
:::

::: exercise exr:rvd-frame {level=3}
$u_1, \ldots, u_N \in \mathbb{R}^n$ vektörleri için $\sum u_i u_i^{\mathsf T} = A I_n$ ve $A > 0$ olsun.

1. $x$'i $\langle x, u_i \rangle$ sayılarından veren bir formül yazın ve $N \ge n$ olduğunu gösterin.
2. Sayılar hatalarla ölçülüyor: $b_i = \langle x, u_i \rangle + z_i$ ve buradaki $z_i$'ler bağımsız, ortalamaları $0$, varyansları $\sigma^2$. Formülünüzde $b_i$'leri yerine koyun ve hatanın karesinin ortalamasını hesaplayın. Bu, $u_i$ birim vektörleri için ne söyler?
3. $\langle x, u_j \rangle$ sayısı kayboluyor. $\lvert u_j \rvert^2 \le A$ olduğunu ve öbür sayıların $x$'i ancak ve ancak $\lvert u_j \rvert^2 < A$ ise belirlediğini ispatlayın.
:::

::: exercise exr:rvd-total-variation {level=4 source=diaconisfreedman1987}
$f_n$, $\sqrt n \, \theta$ vektörünün ilk $k$ koordinatının yoğunluğu ve $\varphi_k$, $\mathbb{R}^k$ içindeki bir standart Gauss vektörünün yoğunluğu olsun. Bu alıştırma $\int \lvert f_n - \varphi_k \rvert \, dx \le 40k/n$ eşitsizliğini $1 \le k < n$ için ispatlar.

1. $n \ge 20 k$ almanın yeterli olduğunu ve integralin en çok $2 (\sup f_n / \varphi_k - 1)$ olduğunu gösterin.
2. $h(s) = \frac{n - k - 2}{2} \log(1 - \frac sn) + \frac s2$ fonksiyonu $0 \le s < n$ için tanımlı ve $s_0 = k + 2$ olsun. $h$'nin maksimumunu $s_0$ noktasında aldığını ve $h(s) - h(s_0) \ge - \frac{(s - s_0)^2}{n}$ eşitsizliğinin $0 \le s \le \frac n2$ için geçerli olduğunu gösterin.
3. $\varphi_k$ dağılımı altında $S = \lvert x \rvert^2$ olsun. $\sup f_n / \varphi_k = 1 / \mathbb{E} e^{h(S) - h(s_0)}$ olduğunu gösterin; burada $s \ge n$ için $e^{h(s)} = 0$ alınır. İspatı $\mathbb{E}[(S - k - 2)^2] = 2k + 4$ ve Chebyshev eşitsizliği ile bitirin.
4. $X_1, X_2, \ldots$ öyle bir dizi olsun ki her $(X_1, \ldots, X_n)$ vektörünün dağılımı dönmeler altında değişmez olsun. Sınırı kullanarak $(X_1, \ldots, X_k)$ vektörünün dağılımını betimleyin ve makaleyle karşılaştırın.
:::

::: exercise exr:rvd-greedy {level=2 compute=true}
`examples/P8/vectors/` içindeki `Greedy` fonksiyonu birim vektörleri birbiri ardına çeker. Bir vektörü, daha önce tutulan bütün vektörlerle çarpımlarının mutlak değeri $\varepsilon$'dan küçükse tutar.

1. $n = 50$ ve $\varepsilon = 0.3$ alın ve fonksiyonu $1000$, $10\,000$ ve $100\,000$ denemeyle çalıştırın. Tutulan vektörlerin sayısı nasıl büyüyor?
2. Sayıları @prop:rvd-almost-orthogonal ile karşılaştırın. Önermenin ispatı en çok nerede kaybediyor?
3. Boyut $1$ iken neden en çok bir vektör tutulduğunu açıklayın ve $n = 50$ ve $\varepsilon = 0.1$ için ne olacağını tahmin edin. Tahmini test edin.
:::

::: exercise exr:rvd-lean-trace {level=2 lean=true}
@prop:rvd-isotropic önermesinin 2 numaralı maddesini Lean'de ispatlayın. `hiso` varsayımı, ikinci momentlerin matrisinin birim matris olduğunu söyler. Yararlı adlar `EuclideanSpace.real_norm_sq_eq`, `integral_finsetSum` ve `Matrix.trace_one` adlarıdır.

```lean
open MeasureTheory

example {Ω : Type*} {mΩ : MeasurableSpace Ω} {P : Measure Ω} {n : ℕ}
    {X : Ω → EuclideanSpace ℝ (Fin n)}
    (hint : ∀ i, Integrable (fun ω ↦ X ω i * X ω i) P)
    (hiso : (Matrix.of fun i j ↦ ∫ ω, X ω i * X ω j ∂P) = (1 : Matrix (Fin n) (Fin n) ℝ)) :
    ∫ ω, ‖X ω‖ ^ 2 ∂P = n := by
  sorry
```
:::

## Konuşalım

- **Bir arkadaşınıza öğretin.** Her koordinat rastgele olduğu ve yoğunluk en büyük değerini orijinde aldığı hâlde, $1000$ boyutta bir Gauss vektörünün uzunluğunun neden neredeyse sabit olduğunu açıklayın.
- **Tartışın.** Bir program, insanları $500$ ölçümün Öklid uzaklığıyla karşılaştırıyor. @thm:rvd-norm ne zaman bu uzaklığın hiçbir bilgi taşımadığını söyler ve gerçek veriler hangi varsayımı bozar?
- **Proje.** $20$ köşeli bir çizge için @eq:rvd-cut içindeki vektör değerini arayın: $u_i$'leri birer birer en iyi yere taşıyın. Sonucu $100$ Gauss vektörüyle yuvarlayın ve en iyi kesimi, tam bir aramadan gelen en büyük kesimle karşılaştırın.
