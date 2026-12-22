---
title: "Alıştırmalar"
source: content/C5-data-analysis/11-kernel-methods/exercises.md
source_hash: "f64326c7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:krn-gram-three {level=1}
1 genişlikli Gauss çekirdeğinin, doğrunun 0, 1 ve 2 noktalarındaki Gram matrisini yazın. Öncü esas minörleriyle pozitif tanımlı olduğunu gösterin.
:::

::: exercise exr:krn-square-features {level=1}
$\mathbb{R}^2$ üzerinde, $\varphi(x) = (x_1^2, \sqrt2 \, x_1 x_2, x_2^2)$ için $\langle x, y \rangle^2 = \langle \varphi(x), \varphi(y) \rangle$ olduğunu gösterin. $(\langle x, y \rangle + 1)^2$ çekirdeği için $\mathbb{R}^6$'ya giden bir öznitelik dönüşümü bulun.
:::

::: exercise exr:krn-hinge-margin {level=1}
Etiketi $-1$ olan bir eğitim noktasında $f(x) + \beta = -0.3$'tür. Nokta doğru sınıflandırılmış mıdır? Menteşe kaybını ve @prop:krn-support-vectors gereğince $\lambda^*_i$ çarpanının değerini bulun.
:::

::: exercise exr:krn-not-kernel {level=1}
$\mathbb{R} \times \mathbb{R}$ üzerindeki şu fonksiyonların hiçbirinin pozitif tanımlı bir çekirdek olmadığını gösterin: (a) $-x y$; (b) $\cos(x + y)$; (c) $|x - y| \le 1$ iken 1, değilse 0 olan fonksiyon. (c) için 0, 0.9 ve 1.8 noktalarını deneyin.
:::

::: exercise exr:krn-closure-tensor {level=2}
@prop:krn-closure önermesinin 3. maddesinin ikinci bir ispatını verin. $u(x) \in \mathbb{R}^a$ ile $k_1(x, y) = \langle u(x), u(y) \rangle$ ve $v(x) \in \mathbb{R}^b$ ile $k_2(x, y) = \langle v(x), v(y) \rangle$ ise $k_1 k_2$'nin, $\mathbb{R}^{ab}$ içindeki $(u_r(x) v_s(x))_{r, s}$ özniteliklerinin iç çarpımı olduğunu gösterin. Ardından $n \times n$ boyutlu her pozitif yarı tanımlı matrisin, $\mathbb{R}^n$'nin $n$ vektörünün Gram matrisi olduğunu gösterin ve buradan bütün çekirdekler için sonuca varın.
:::

::: exercise exr:krn-gaussian-second {level=2}
@prop:krn-gaussian önermesinin, @eq:krn-cos-normal eşitliğinden ikinci bir ispatını verin. Ortalaması 0 ve kovaryansı $\sigma^{-2} I$ olan normal $w$ için $c^{\mathsf T} K c = \mathbb{E} \big[ (\sum_i c_i \cos \langle w, x_i \rangle)^2 + (\sum_i c_i \sin \langle w, x_i \rangle)^2 \big]$ olduğunu gösterin.
:::

::: exercise exr:krn-ridge-linear {level=2}
$X \in \mathbb{R}^{n \times p}$ ve $\lambda > 0$ olsun. $X^{\mathsf T} (X X^{\mathsf T} + \lambda I)^{-1} = (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T}$ eşitliğini ispatlayın ve buradan, @sec:krn-representer kısmındaki doğrusal uyumun iki biçiminin aynı olduğu sonucuna varın. $n = 10^4$ ve $p = 10$ için hangi biçim daha ucuzdur?
:::

::: exercise exr:krn-centring {level=2}
$\operatorname{tr} K_c / n$'nin, $\lVert \tilde\varphi_i \rVert^2$'lerin ortalaması olduğunu ve Gauss çekirdeği için, $r$, $K$'nin bütün elemanlarının ortalaması olmak üzere, $\operatorname{tr} K_c = n (1 - r)$ olduğunu gösterin. $\sigma \to \infty$ iken $\operatorname{tr} K_c$'ye ne olur?
:::

::: exercise exr:krn-schur-strict {level=3}
$A$ pozitif tanımlı, $B$ ise her $i$ için $B_{ii} > 0$ olan pozitif yarı tanımlı bir matris olsun. $A \circ B$'nin pozitif tanımlı olduğunu gösterin. Bir $B_{ii} = 0$ olduğunda $A \circ B$'nin tekil olduğu bir örnek verin.
:::

::: exercise exr:krn-min-kernel {level=3}
$[0, 1]$ üzerinde $k(x, y) = \min(x, y)$ olsun. $k(\cdot, x)$ fonksiyonlarının gerdiği $\mathcal{H}_0$ uzayındaki her $f$'nin sürekli, parçalı doğrusal ve $f(0) = 0$ olduğunu ve $\langle f, g \rangle_0 = \int_0^1 f'(t) g'(t) \, dt$ olduğunu gösterin. Yeniden üretme özelliğini bu biçimde kontrol edin.
:::

::: exercise exr:krn-representer-offset {level=3}
Sabit terimli çekirdek ridge regresyonu, $f$ ve $\beta$ üzerinde $\sum_i (y_i - f(x_i) - \beta)^2 + \lambda \lVert f \rVert_{\mathcal{H}}^2$ ifadesini minimize eder. $A = K + \lambda I$ olsun. Minimumda $\beta = \mathbf{1}^{\mathsf T} A^{-1} y / \mathbf{1}^{\mathsf T} A^{-1} \mathbf{1}$ ve $\alpha = A^{-1} (y - \beta \mathbf{1})$ olduğunu gösterin. @alg:krn-ridge algoritmasındaki gibi $\beta = \bar y$ midir?
:::

::: exercise exr:krn-svm-dual-direct {level=3}
@eq:krn-svm-dual problemini $a_i$ noktaları olmadan türetin. @eq:krn-soft-svm probleminin, $\xi_i$ gevşek değişkenleriyle, $\mathcal{H} \times \mathbb{R} \times \mathbb{R}^n$ içindeki Lagrange fonksiyonunu yazın ve onu $f$ üzerinde, $\mathcal{H}$ içinde kareye tamamlayarak minimize edin.
:::

::: exercise exr:krn-aronszajn {level=4 source=aronszajn1950}
$k_1$ ve $k_2$, uzayları $\mathcal{H}_1$ ve $\mathcal{H}_2$ olan çekirdekler olsun. $\mathcal{H}_{k_1 + k_2}$'nin, $f_i \in \mathcal{H}_i$ olan $f_1 + f_2$ toplamlarının kümesi olduğunu ve normunun $\lVert f \rVert^2 = \min \{ \lVert f_1 \rVert^2 + \lVert f_2 \rVert^2 : f_1 + f_2 = f \}$ olduğunu gösterin.
:::

::: exercise exr:krn-rahimi {level=4 source=rahimi2007}
$w_j$'ler @def:krn-random-features tanımındaki gibi olmak üzere $\tilde z(x) = D^{-1/2} (\cos \langle w_j, x \rangle, \sin \langle w_j, x \rangle)_{j = 1, \dots, D} \in \mathbb{R}^{2D}$ olsun. $\mathbb{E} \langle \tilde z(x), \tilde z(y) \rangle = k(x, y)$ olduğunu ve hatanın en çok $2 \exp(-D \varepsilon^2 / 2)$ olasılıkla $\varepsilon$'u aştığını gösterin. Aynı sayıda koordinatla $z$ ve $\tilde z$'den hangisinin sınırı daha iyidir?
:::

::: exercise exr:krn-tumour-cv {level=2 compute=true}
@sec:krn-svm kısmındaki 400 eğitim tümörü üzerinde, Gauss çekirdekli destek vektör makinesinin $\sigma$ ve $C$'sini @fig:krn-tumours içindeki ızgara üzerinde 5 katlı çapraz doğrulamayla seçin ve test hatalarını sayın. Aynısını, $\pm 1$ etiketleri üzerinde uydurulup işaretle sınıflandıran çekirdek ridge regresyonu için ve $D = 100$ ve $D = 1000$ rastgele Fourier özniteliği üzerindeki doğrusal destek vektör makinesi için yapın.
:::

::: exercise exr:krn-cars-width {level=2 compute=true}
@fig:krn-ridge içindeki otomobiller için, @sec:krn-representer kısmındaki ayırmada, çekirdek ridge regresyonunun test ortalama karesel hatasını 1'den 200'e kadar genişlikler ve $\lambda = 0.1$, 1 ve 10 için hesaplayın. En iyisini, aynı ayırmada Bölüm 2'nin kübik spline'ıyla karşılaştırın.
:::

::: exercise exr:krn-smo-steps {level=2 compute=true}
@alg:krn-svm-smo algoritmasını halkalar üzerinde $\sigma = 1$ ve $C = 10$ ile çalıştırın ve her adımda $\delta$'yı ve dual amaç fonksiyonunu kaydedin. Kaç adımda $\delta \le 10^{-3}$, $10^{-6}$ ve $10^{-9}$'a ulaşılır? Çiftleri sırayla alan @alg:ldual-svm-coordinate ile karşılaştırın.
:::

::: exercise exr:krn-lean-gram {level=2 lean=true}
Mathlib ile Lean'de @prop:krn-closure önermesinin 1. maddesini ispatlayın: özniteliklerin gerçek bir iç çarpım uzayındaki Gram matrisi pozitif yarı tanımlıdır. Mathlib'de bu olgu vektörler için `Matrix.posSemidef_gram` adıyla vardır.

```lean
import Mathlib.Analysis.InnerProductSpace.GramMatrix

open Matrix
open scoped InnerProductSpace

theorem krn_feature_gram {X E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
    (φ : X → E) {n : ℕ} (x : Fin n → X) :
    (Matrix.of fun i j => ⟪φ (x i), φ (x j)⟫_ℝ).PosSemidef := by
  sorry
```
:::

::: lean exr:krn-lean-gram
:::

## Konuşalım

- Tümörlerdeki sonucun çoğunu genişlik ve ceza belirler. Onları kim, hangi veri üzerinde seçmelidir?
- Bir çekirdek yöntemi, yeni bir noktayı sınıflandırmak için bütün eğitim noktalarını saklar. Bu, verideki insanların mahremiyeti için ne anlama gelir?
- Gauss çekirdekli destek vektör makinesi, hiç kimsenin formül olarak yazmadığı bir sınır çizer. Bir doktorun okuyabileceği doğrusal bir kuralı ne zaman yeğlersiniz?
