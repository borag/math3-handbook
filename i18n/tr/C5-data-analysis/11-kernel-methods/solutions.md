---
title: "Çözümler"
source: content/C5-data-analysis/11-kernel-methods/solutions.md
source_hash: "d3e26a34"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:krn-opening
1. $\varphi(x) = (1, 2, 5)$ ve $\varphi(y) = (0, -1, 1)$'dir, iç çarpımları $0 - 2 + 5 = 3$'tür. Ayrıca $\langle x, y \rangle = -2$ ve $\lVert x \rVert^2 \lVert y \rVert^2 = 5 \cdot 1 = 5$'tir, toplamları 3'tür.
2. $6 - x_1^2 - x_2^2$'nin sıfır kümesi, başlangıç noktası merkezli, $\sqrt6 \approx 2.449$ yarıçaplı çemberdir. Halkaları ayırır, çünkü $x_1^2 + x_2^2$ iç halkada en çok 1.75, dış halkada en az 7.31'dir.
3. $\binom{13}{3} = 286$.
:::

::: answer chk:krn-kernels
1. Gram matrisi, izi 3 ve determinantı 1 olan $\begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$'dir. İki özdeğer de pozitiftir.
2. Hayır. Yalnızca $x = 0$ noktasından oluşan durumda Gram matrisi $k(0, 0) = -1 < 0$'dır.
3. $\exp(-d^2 / (2 \sigma^2)) = 1/2$ eşitliği $d = \sigma \sqrt{2 \ln 2} \approx 1.177 \, \sigma$ verir.
:::

::: answer chk:krn-rkhs
1. $w = (3, -4)$ ile $f = f_w$'dir, dolayısıyla $\lVert f \rVert_{\mathcal{H}} = 5$'tir. $x = (1, 1)$'de $|f(x)| = 1 \le 5 \sqrt{k(x, x)} = 5 \sqrt2$'dir.
2. $\lVert f \rVert_{\mathcal{H}}^2 = k(0, 0) + k(1, 1) - 2 k(0, 1) = 2 - 2 e^{-1/2} \approx 0.787$.
3. @prop:krn-evaluation gereğince her $x$ için $|f(x)| \le \lVert f \rVert_{\mathcal{H}} \sqrt{k(x, x)} = \lVert f \rVert_{\mathcal{H}}$'dir.
:::

::: answer chk:krn-representer
1. $K = (1)$'dir, dolayısıyla $\alpha = 3 / (1 + \lambda)$ ve $\hat f(x_1) = 3 / (1 + \lambda)$ olur: $\lambda = 1$ için 1.5, $\lambda = 2$ için 1.
2. O zaman $J(f)$, $f$'ye yalnızca $f(x_i)$ değerleri aracılığıyla bağlıdır. Bir minimum noktasına, $S$'ye ortogonal herhangi bir $g \ne 0$ fonksiyonunu eklemek bu değerleri korur, çünkü $g(x_i) = \langle g, k(\cdot, x_i) \rangle_{\mathcal{H}} = 0$'dır; dolayısıyla başka bir minimum noktası verir.
3. Her $k(x, x_i)$ 0'a yakınsar, dolayısıyla uyum $m = \bar y$'ye yakınsar.
:::

::: answer chk:krn-svm
1. 2, 0.5 ve 0.
2. 8 destek vektörü. Marjini 1'in üstünde olan bir noktanın marjini küçük bir hareketten sonra da 1'in üstünde kalır, dolayısıyla aynı $(f^*, \beta^*)$ ve $\lambda^*$ KKT koşullarını hâlâ sağlar.
3. Adım, $\lambda_r$'yi $y_r t$ kadar, $\lambda_s$'yi $-y_s t$ kadar değiştirir, dolayısıyla $\sum_i \lambda_i y_i$'deki değişim $y_r^2 t - y_s^2 t = 0$'dır. $\lambda = 0$ başlangıcı denklemi sağlar.
:::

::: answer chk:krn-kpca
1. $J \mathbf{1} = 0$'dır, dolayısıyla $K_c \mathbf{1} = J K J \mathbf{1} = 0$ olur. $\mu_j > 0$ için $\mathbf{1}^{\mathsf T} u_j = \mathbf{1}^{\mathsf T} K_c u_j / \mu_j = (K_c \mathbf{1})^{\mathsf T} u_j / \mu_j = 0$'dır. Demek ki her bileşenin skorlarının ortalaması 0'dır.
2. O zaman $K = X X^{\mathsf T}$ olur ve $K_c = X_c X_c^{\mathsf T}$, merkezlenmiş verinin Gram matrisidir. @prop:eym-gram-trick gereğince skorlar, işaret farkıyla, Bölüm 3'ün temel bileşen skorlarıdır.
3. $\operatorname{tr} K_c \approx 41.64 / 0.167 \approx 249.3$ ve $(41.64 + 34.55) / 249.3 \approx 0.306$'dır, yani yaklaşık $\%30.6$.
:::

::: answer chk:krn-random-features
1. Bütün $b_j = 0$ iken @thm:krn-random-features teoreminin ispatı $\mathbb{E} \langle z(x), z(y) \rangle = \mathbb{E} \cos \langle w, x - y \rangle + \mathbb{E} \cos \langle w, x + y \rangle = k(x, y) + \exp(-\lVert x + y \rVert^2 / (2 \sigma^2))$ verir. İkinci terim kestirimi yanlı yapar.
2. $D \ge 8 \ln(200) / 0.05^2 \approx 16\,955$.
3. Beklenen değeri $k(x, x) = 1$'dir. $1 + \frac1D \sum_j \cos(2 \langle w_j, x \rangle + 2 b_j)$'ye eşittir ve bu, genel olarak 1'den farklıdır.
:::

## Alıştırmalar

::: solution exr:krn-gram-three
$a = e^{-1/2} \approx 0.6065$ ve $b = e^{-2} \approx 0.1353$ ile şu geçerlidir:
$$ K = \begin{pmatrix} 1 & a & b \\ a & 1 & a \\ b & a & 1 \end{pmatrix} . $$
Öncü esas minörler 1, $1 - a^2 = 1 - e^{-1} \approx 0.632$ ve $\det K = 1 - 2 a^2 - b^2 + 2 a^2 b \approx 0.345$'tir. Hepsi pozitiftir, dolayısıyla $K$ pozitif tanımlıdır.
:::

::: solution exr:krn-square-features
$\langle x, y \rangle^2 = x_1^2 y_1^2 + 2 x_1 x_2 y_1 y_2 + x_2^2 y_2^2 = \langle \varphi(x), \varphi(y) \rangle$. Sonra $(\langle x, y \rangle + 1)^2 = \langle x, y \rangle^2 + 2 \langle x, y \rangle + 1$'dir; bu, $(1, \sqrt2 \, x_1, \sqrt2 \, x_2, x_1^2, \sqrt2 \, x_1 x_2, x_2^2)$ özniteliklerinin iç çarpımıdır.
:::

::: solution exr:krn-hinge-margin
Marjin $(-1)(-0.3) = 0.3 > 0$'dır, dolayısıyla nokta doğru sınıflandırılmıştır. Menteşe kaybı $1 - 0.3 = 0.7$'dir. Marjini 1'in altındadır, dolayısıyla $\lambda^*_i = C$'dir.
:::

::: solution exr:krn-not-kernel
(a) $k(1, 1) = -1 < 0$. (b) $k(\pi/2, \pi/2) = \cos \pi = -1 < 0$. (c) 0, 0.9 ve 1.8'deki Gram matrisinin satırları $(1, 1, 0)$, $(1, 1, 1)$ ve $(0, 1, 1)$'dir, çünkü yalnızca 0 ve 1.8 noktalarının uzaklığı 1'den fazladır. $c = (1, -1, 1)$ için $c^{\mathsf T} K c = 3 - 2 - 2 = -1 < 0$ olur.
:::

::: solution exr:krn-closure-tensor
$\sum_{r, s} u_r(x) v_s(x) u_r(y) v_s(y) = \sum_r u_r(x) u_r(y) \sum_s v_s(x) v_s(y) = k_1(x, y) k_2(x, y)$'dir, dolayısıyla @prop:krn-closure önermesinin 1. maddesi uygulanır. Pozitif yarı tanımlı bir $M = \sum_l \mu_l v_l v_l^{\mathsf T}$ matrisi, @thm:krn-svm-dual teoreminin ispatındaki gibi, $a_i = (\sqrt{\mu_l} \, v_{li})_l$ vektörlerinin Gram matrisidir. Genel çekirdekler için $x_1, \dots, x_n$ noktalarını sabitleyin. O zaman $K_1$ ve $K_2$, $\mathbb{R}^n$ içindeki vektörlerin Gram matrisleridir; $n$ noktanın kümesi üzerinde $u(x_i) = a_i$ ve $v(x_i) = b_i$'ye uygulanan ilk adım, $K_1 \circ K_2$'nin bir Gram matrisi olduğunu gösterir.
:::

::: solution exr:krn-gaussian-second
@eq:krn-cos-normal gereğince $k(x_i, x_l) = \mathbb{E} \cos \langle w, x_i - x_l \rangle = \mathbb{E} [\cos \langle w, x_i \rangle \cos \langle w, x_l \rangle + \sin \langle w, x_i \rangle \sin \langle w, x_l \rangle]$'dir. $c_i c_l$ ile çarpıp toplayın. İki karenin toplamının beklenen değeri en az 0'dır ve $k$ simetriktir.
:::

::: solution exr:krn-ridge-linear
$(X^{\mathsf T} X + \lambda I) X^{\mathsf T} = X^{\mathsf T} X X^{\mathsf T} + \lambda X^{\mathsf T} = X^{\mathsf T} (X X^{\mathsf T} + \lambda I)$. $\lambda I$ içeren iki matris de pozitif tanımlıdır, dolayısıyla tersinirdir. Soldan $(X^{\mathsf T} X + \lambda I)^{-1}$ ile, sağdan $(X X^{\mathsf T} + \lambda I)^{-1}$ ile çarpın. Özdeşliği $y$'ye uygulayın ve $x$ ile iç çarpım alın. $n = 10^4$ ve $p = 10$ için ikinci biçim daha ucuzdur. $X^{\mathsf T} X$'i yaklaşık $n p^2 = 10^6$ işlemde oluşturur ve 10 boyutlu bir sistem çözer; birincisi ise $10^4$ boyutlu bir matrisi yaklaşık $3 \cdot 10^{11}$ işlemde çarpanlarına ayırır.
:::

::: solution exr:krn-centring
@prop:krn-centring gereğince $(K_c)_{ii} = \lVert \tilde\varphi_i \rVert^2$'dir. $K_{il} - r_i - r_l + r$ elemanlarından $\operatorname{tr} K_c = \sum_i K_{ii} - 2 n r + n r = \sum_i K_{ii} - n r$ çıkar. Gauss çekirdeği için $K_{ii} = 1$'dir, dolayısıyla $\operatorname{tr} K_c = n (1 - r)$ olur. $\sigma \to \infty$ iken $K$'nin her elemanı 1'e yakınsar, dolayısıyla $r \to 1$ ve $\operatorname{tr} K_c \to 0$ olur: bütün öznitelikler bir araya gelir.
:::

::: solution exr:krn-schur-strict
$c^{\mathsf T} (A \circ B) c = 0$ olsun. @thm:krn-schur teoreminin ispatında her $\mu_l (c \circ v_l)^{\mathsf T} A (c \circ v_l)$ terimi en az 0'dır, dolayısıyla her biri 0'dır. $A$ pozitif tanımlı olduğundan $\mu_l > 0$ olan her $l$ için $c \circ v_l = 0$ olur. O zaman $B_{ii} c_i^2 = \sum_l \mu_l v_{li}^2 c_i^2 = 0$'dır ve $B_{ii} > 0$, $c_i = 0$ verir. Örnek için $A = I$ ve $B$'yi, elemanları 1 ve 0 olan köşegen matris alın. O zaman $A \circ B = B$ tekildir.
:::

::: solution exr:krn-min-kernel
$k(\cdot, x)$ fonksiyonu $[0, x]$ üzerinde $t$, $[x, 1]$ üzerinde $x$'tir. Süreklidir, parçalı doğrusaldır, 0'daki değeri 0'dır; eğimi $(0, x)$ üzerinde 1, $(x, 1)$ üzerinde 0'dır. Sonlu toplamlar bu özellikleri korur. O zaman $\int_0^1 k(\cdot, x)' k(\cdot, y)' \, dt$, $[0, \min(x, y)]$ aralığının uzunluğudur; bu da $k(x, y) = \langle k(\cdot, x), k(\cdot, y) \rangle_0$'dır. İki taraf da bilineerdir, dolayısıyla $\mathcal{H}_0$ üzerinde aynıdırlar. Bu biçimde yeniden üretme özelliği $\int_0^x f'(t) \, dt = f(x) - f(0) = f(x)$ olur. Tamlama, $\int_0^1 g^2$ sonlu olmak üzere $f(x) = \int_0^x g(t) \, dt$ fonksiyonlarının uzayıdır.
:::

::: solution exr:krn-representer-offset
Sabit $\beta$ için problem, yanıtları $u = y - \beta \mathbf{1}$ olan çekirdek ridge regresyonudur, dolayısıyla @prop:krn-ridge $\alpha = A^{-1} u$ verir. $I - K A^{-1} = (A - K) A^{-1}$ olduğundan artık $u - K A^{-1} u = \lambda A^{-1} u$'dur. Amaç fonksiyonu şuna dönüşür:
$$ \lambda^2 u^{\mathsf T} A^{-2} u + \lambda u^{\mathsf T} A^{-1} K A^{-1} u = \lambda u^{\mathsf T} A^{-1} (\lambda I + K) A^{-1} u = \lambda u^{\mathsf T} A^{-1} u . $$
Bu, $\beta$'ya göre dışbükey bir kuadratik fonksiyondur ve $\mathbf{1}^{\mathsf T} A^{-1} (y - \beta \mathbf{1}) = 0$ olan yerde en küçüktür. Genel olarak $\beta \ne \bar y$'dir. $\mathbf{1}$, $K$'nin bir özvektörü olduğunda ve $\lambda \to \infty$ limitinde ikisi aynıdır.
:::

::: solution exr:krn-svm-dual-direct
$\lambda_i, \eta_i \ge 0$ çarpanlarıyla Lagrange fonksiyonu şudur:
$$ \frac12 \lVert f \rVert_{\mathcal{H}}^2 + C \sum_i \xi_i - \sum_i \lambda_i \big(y_i (f(x_i) + \beta) - 1 + \xi_i\big) - \sum_i \eta_i \xi_i . $$
$h = \sum_i \lambda_i y_i k(\cdot, x_i)$ olsun. Yeniden üretme özelliği gereğince $\sum_i \lambda_i y_i f(x_i) = \langle f, h \rangle_{\mathcal{H}}$'dir, dolayısıyla $f$ içeren terimler $\frac12 \lVert f - h \rVert^2 - \frac12 \lVert h \rVert^2$'dir ve $f = h$'de en küçüktür. $\beta$ içeren terimler $-\beta \sum_i \lambda_i y_i$'dir ve yalnızca $\sum_i \lambda_i y_i = 0$ ise alttan sınırlıdır. $\xi_i$ içeren terimler $(C - \lambda_i - \eta_i) \xi_i$'dir ve yalnızca $\lambda_i + \eta_i = C$ ise alttan sınırlıdır; bu, $\eta_i \ge 0$ ile $\lambda_i \le C$ verir. O zaman dual fonksiyon $\sum_i \lambda_i - \frac12 \lVert h \rVert^2$'dir ve @eq:krn-finite gereğince $\lVert h \rVert^2 = \sum_{i, l} \lambda_i \lambda_l y_i y_l K_{il}$ olur. Güçlü dualite, @thm:krn-svm-dual teoreminin ispatındaki gibi, Slater koşulundan çıkar.
:::

::: solution exr:krn-aronszajn
$\langle (f_1, f_2), (g_1, g_2) \rangle = \langle f_1, g_1 \rangle + \langle f_2, g_2 \rangle$ ile $P = \mathcal{H}_1 \times \mathcal{H}_2$ olsun. Bu uzay tamdır. $T(f_1, f_2) = f_1 + f_2$ ve $e_x = (k_1(\cdot, x), k_2(\cdot, x))$ olsun. Yeniden üretme özelliği gereğince $\langle u, e_x \rangle = (T u)(x)$'tir, dolayısıyla $T$'nin $N$ sıfır uzayı, bütün $e_x$'lere ortogonal olan $u$'ların kümesidir ve $N$ kapalıdır. $M$, $N$'ye ortogonal olan $u$'ların kümesi olsun. Kapalıdır, dolayısıyla tamdır; @thm:krn-moore-aronszajn teoreminin ispatındaki, paralelkenar yasasıyla yapılan akıl yürütme her $u$'yu, $u_M \in M$ ve $u_N \in N$ olmak üzere $u_M + u_N$ olarak ayırır. O zaman $T u = T u_M$ olur, $T$ $M$ üzerinde birebirdir ve Pisagor teoremi gereğince $\lVert u_M \rVert \le \lVert u \rVert$'dur. Demek ki $\lVert T u \rVert = \lVert u_M \rVert$ normu iddiadaki minimumdur ve $T$, $M$'yi iç çarpımları koruyarak $\mathcal{H} = T(P)$ üzerine götürür. Dolayısıyla $\mathcal{H}$ tamdır. Her $e_x$ $M$ içindedir ve $T e_x = k_1(\cdot, x) + k_2(\cdot, x)$'tir. $f = T u$ için $\langle f, T e_x \rangle_{\mathcal{H}} = \langle u_M, e_x \rangle = \langle u, e_x \rangle = f(x)$ olur. Demek ki $\mathcal{H}$'nin yeniden üreten çekirdeği $k_1 + k_2$'dir ve @thm:krn-moore-aronszajn teoremindeki teklik gereğince $\mathcal{H}$, $\mathcal{H}_{k_1 + k_2}$'dir.
:::

::: solution exr:krn-rahimi
$\cos a \cos b + \sin a \sin b = \cos(a - b)$ gereğince $\langle \tilde z(x), \tilde z(y) \rangle = \frac1D \sum_j \cos \langle w_j, x - y \rangle$'dir. Terimler bağımsızdır, değerleri $[-1, 1]$ içindedir ve @eq:krn-cos-normal gereğince beklenen değerleri $k(x, y)$'dir. $b - a = 2$ ile @thm:hoeffding, $2 \exp(-2 D \varepsilon^2 / 4) = 2 \exp(-D \varepsilon^2 / 2)$ verir. $2D$ koordinatla, @def:krn-random-features tanımındaki $z$ dönüşümünün sınırı $2 \exp(-2 D \varepsilon^2 / 8) = 2 \exp(-D \varepsilon^2 / 4)$'tür, dolayısıyla $\tilde z$'nin sınırı daha iyidir.
:::

::: hint exr:krn-tumour-cv
400 tümörü, sabit bir tohumla, bir kez 5 kata ayırın. Her katı öteki dördünün ortalamaları ve standart sapmalarıyla standartlaştırın. Izgaranın en küçük test hatasını değil, seçilen ikilinin test hatalarını bildirin. Rastgele öznitelikler için seçilen genişliği kullanın.
:::

::: hint exr:krn-cars-width
Modeli, 294 otomobilin ortalamasından sapmalara uydurun ve ortalamayı geri ekleyin. Test hatasının geniş bir minimumu vardır. Küçük $\lambda$ ve büyük genişlikler için $K + \lambda I$ tekil olmaya yakındır, bu yüzden Cholesky çarpanını kontrol edin.
:::

::: hint exr:krn-smo-steps
Dual amaç fonksiyonu $\frac12 \sum_i \lambda_i (1 + G_i)$'dir, dolayısıyla adım başına maliyeti $O(n)$'dir. $\log_{10} \delta$'yı adıma karşı çizin.
:::

::: solution exr:krn-lean-gram
Matris $\varphi(x_i)$ vektörlerinin Gram matrisidir, dolayısıyla Mathlib'deki olgu $\varphi \circ x$ bileşke dönüşümüne uygulanır.

```lean
import Mathlib.Analysis.InnerProductSpace.GramMatrix

open Matrix
open scoped InnerProductSpace

theorem krn_feature_gram {X E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
    (φ : X → E) {n : ℕ} (x : Fin n → X) :
    (Matrix.of fun i j => ⟪φ (x i), φ (x j)⟫_ℝ).PosSemidef :=
  Matrix.posSemidef_gram ℝ (φ ∘ x)
```
:::
