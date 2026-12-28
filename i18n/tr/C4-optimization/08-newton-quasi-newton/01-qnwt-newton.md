---
title: Minimizasyon için Newton yöntemi
source: content/C4-optimization/08-newton-quasi-newton/01-qnwt-newton.md
source_hash: "8ad065df"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f \colon \mathbb{R}^n \to \mathbb{R}$ iki kez sürekli türevlenebilir olsun. Gradyan inişi, $x_k$ yakınında $f$ yerine onun teğet düzlemini ve sabit bir $\frac{1}{2t} \lVert p \rVert^2$ kasesini koyar. Newton yöntemi ise $f$'nin $x_k$ noktasında kendisinin sahip olduğu kaseyi kullanır. Bu kaseyi [[hessian-matrix|Hesse matrisi]] verir.

## Newton adımı

İkinci mertebeden Taylor formülüne göre, $x_k$ yakınında $f(x_k + p)$ fonksiyonu şu kuadratik modele yakındır:
$$ m_k(p) = f(x_k) + \nabla f(x_k)^{\mathsf T} p + \frac12 p^{\mathsf T} \nabla^2 f(x_k) p . $$ {#eq:qnwt-model}
Hata $o(\lVert p \rVert^2)$ mertebesindedir. $\nabla^2 f(x_k)$ pozitif tanımlı ise model kesin dışbükeydir ve minimum noktası, $\nabla f(x_k) + \nabla^2 f(x_k) p = 0$ eşitliğini sağlayan noktadır.

::: definition def:qnwt-newton-step (Newton adımı)
$\nabla^2 f(x_k)$ pozitif tanımlı olsun. $x_k$ noktasındaki **Newton adımı** (Newton step), şu doğrusal denklem sisteminin $p_k$ çözümüdür:
$$ \nabla^2 f(x_k) \, p = - \nabla f(x_k) , $$ {#eq:qnwt-newton-system}
yani @eq:qnwt-model modelinin minimum noktasıdır. $x_0$ noktasından başlayıp $k = 0, 1, 2, \dots$ için $x_{k+1} = x_k + p_k$ alan yönteme **minimizasyon için Newton yöntemi** (Newton's method for minimization) denir.
:::

::: lean def:qnwt-newton-step
:::

Demek ki bu, N1'deki (@alg:newton) ve N2'deki (@alg:newton-rn) [[newton-method|Newton yönteminin]] $\nabla f = 0$ denklemine uygulanmasıdır; bu denklemin Jacobi matrisi Hesse matrisidir. Tek değişkende adım $x_{k+1} = x_k - f'(x_k) / f''(x_k)$ olur. Minimizasyon üç şey ekler: Hesse matrisi simetriktir, kesin bir minimum noktasının yakınında pozitif tanımlıdır (@prop:kkt-second-order-unconstrained) ve $f$'nin değerleri bir adımı değerlendirmeye yarar.

Örnek olarak $x > 0$ üzerinde $f(x) = x - \log x$ olsun. O zaman $f'(x) = 1 - 1/x$ ve $f''(x) = 1/x^2$ olur. Yani $f$ kesin dışbükeydir ve minimum noktası $x^* = 1$'dir. $x_0 = 0.5$ noktasında $f'(0.5) = -1$ ve $f''(0.5) = 4$ olur. Bu yüzden model $f(0.5) - (x - 0.5) + 2 (x - 0.5)^2$ ifadesidir. Modelin minimum noktası $x_1 = 0.5 + \frac14 = 0.75$'tir. @fig:qnwt-model içindeki resim modeli ve fonksiyonu gösterir.

::: figure fig:qnwt-model {fig=c4-qnwt-model width=0.8}
$f(x) = x - \log x$ fonksiyonu (sürekli çizgi) ve onun $x_0 = 0.5$ noktasındaki kuadratik modeli $m_0$ (kesikli çizgi). İki eğri $x_0$ noktasında ikinci mertebeye kadar birbirine değer. Model daha hızlı yukarı kıvrılır, bu yüzden modelin minimum noktası $x_1 = 0.75$, $x_0$ ile $f$'nin minimum noktası $x^* = 1$ arasında kalır. $f(x_1) \approx 1.038$ değeri $f(x_0) \approx 1.193$ değerinin altındadır.
:::

$A$ pozitif tanımlı olmak üzere $f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$ ise model kesindir ve herhangi bir noktadan atılan tek bir Newton adımı $x^* = A^{-1} b$ noktasına ulaşır. @eq:gdes-valley vadisinde bu tek adım, her basamak için yaklaşık $\kappa$ gradyan adımının yerini tutar.

## Afin değişmezlik

Gradyan inişi koordinatlara bağlıdır: $z = \sqrt{\kappa} \, y$ ile vadi, gradyan inişinin tek adımda çözdüğü yuvarlak $\frac12 (x^2 + z^2)$ kasesine dönüşür. Newton yöntemi böyle bir değişimi görmez.

::: proposition prop:qnwt-affine-invariance (Afin değişmezlik) {lean="none: the proof needs the chain rule for the Hessian, which Mathlib does not give in matrix form"}
$A$ tersinir bir $n \times n$ matris olsun, $b \in \mathbb{R}^n$ ve $g(y) = f(Ay + b)$ olsun. $y_0 \in \mathbb{R}^n$ ve $x_0 = A y_0 + b$ alalım. $f$'nin $x_0$'dan başlayan Newton yinelemeleri $x_k$ tanımlı ise $g$'nin $y_0$'dan başlayan Newton yinelemeleri $y_k$ de tanımlıdır ve her $k$ için $x_k = A y_k + b$ olur.
:::

::: proof
Zincir kuralına göre $\nabla g(y) = A^{\mathsf T} \nabla f(Ay + b)$ ve $\nabla^2 g(y) = A^{\mathsf T} \nabla^2 f(Ay + b) A$ olur. $x_k = A y_k + b$ olsun ve $H = \nabla^2 f(x_k)$, $p_k = -H^{-1} \nabla f(x_k)$ yazalım. $z \ne 0$ için $(Az)^{\mathsf T} H (Az) > 0$ olduğundan $A^{\mathsf T} H A$ pozitif tanımlıdır. $g$'nin $y_k$ noktasındaki Newton adımı şudur:
$$ q_k = - (A^{\mathsf T} H A)^{-1} A^{\mathsf T} \nabla f(x_k) = - A^{-1} H^{-1} \nabla f(x_k) = A^{-1} p_k . $$
Böylece $A y_{k+1} + b = A y_k + b + A q_k = x_k + p_k = x_{k+1}$ bulunur. İddia $k$ üzerinden tümevarımla çıkar.
:::

$g$'nin gradyan adımı, $f$'nin koordinatlarında $-t A A^{\mathsf T} \nabla f(x_k)$ olur. $A$ ortogonal değilse bu farklı bir adımdır. Bu yüzden Bölüm 6'daki $\kappa$ koşul sayısı Newton yöntemi için hiçbir rol oynamaz. Aşağıdaki teorem yine koordinatlara bağlı olan normları kullanır. @sec:qnwt-damped kısmı bu noktaya döner.

## Karesel yakınsama

Aşağıda bir matrisin normu, $\lVert H \rVert = \max_{\lVert v \rVert = 1} \lVert H v \rVert$ operatör normudur. Simetrik bir $H$ için bu, $H$'nin özdeğerleri $\lambda$ üzerinden en büyük $\lvert \lambda \rvert$ değeridir.

::: theorem thm:qnwt-local-quadratic (Yerel karesel yakınsama) {lean="none: Mathlib has no convergence results for the Newton method in several variables"}
$\mu > 0$ ve $L > 0$ olsun, $x^* \in \mathbb{R}^n$ alalım ve $f$, $\bar B = \{ x : \lVert x - x^* \rVert \le \mu / (2L) \}$ kapalı yuvarını içeren bir açık küme üzerinde $C^2$ sınıfından olsun. $\nabla f(x^*) = 0$ ve $\nabla^2 f(x^*) \succeq \mu I$ olduğunu ve şu koşulun sağlandığını varsayalım:
$$ \lVert \nabla^2 f(x) - \nabla^2 f(y) \rVert \le L \lVert x - y \rVert \qquad \text{şu noktaların her biri için: } x, y \in \bar B . $$
$x_k \in \bar B$ ise $\nabla^2 f(x_k) \succeq \frac{\mu}{2} I$ olur, $x_k$ noktasındaki Newton adımı tanımlıdır ve
$$ \lVert x_{k+1} - x^* \rVert \le \frac{L}{\mu} \lVert x_k - x^* \rVert^2 . $$ {#eq:qnwt-quadratic}
Dolayısıyla $x_0 \in \bar B$ ise her $x_k$ noktası $\bar B$ içinde kalır ve $\frac{L}{\mu} \lVert x_k - x^* \rVert \le \big( \frac{L}{\mu} \lVert x_0 - x^* \rVert \big)^{2^k} \le 2^{-2^k}$ olur.
:::

İspatın planı iki adımdan oluşur. Ayrıntılar @exr:qnwt-local-quadratic-proof alıştırmasında istenir. $e = x_k - x^*$ ve $A_k = \nabla^2 f(x_k)$ yazalım.

1. Bir birim vektör $v$ için Lipschitz sınırı $v^{\mathsf T} A_k v \ge v^{\mathsf T} \nabla^2 f(x^*) v - L \lVert e \rVert \ge \mu - \frac{\mu}{2}$ verir. Yani $A_k \succeq \frac{\mu}{2} I$ olur ve $\lVert A_k^{-1} \rVert \le 2/\mu$ çıkar.
2. $\nabla f(x^*) = 0$ olduğundan, $x^*$ ile $x_k$ arasındaki doğru parçası boyunca analizin temel teoremi şunu verir:
$$ x_{k+1} - x^* = e - A_k^{-1} \nabla f(x_k) = A_k^{-1} \int_0^1 \big( A_k - \nabla^2 f(x^* + s e) \big) e \, ds . $$
İntegrandın normu en çok $L (1 - s) \lVert e \rVert^2$ kadardır ve integrali $\frac{L}{2} \lVert e \rVert^2$ olur. Birinci adımla birlikte bu, @eq:qnwt-quadratic eşitsizliğini verir. Gerisi tümevarımla çıkar, çünkü $\bar B$ içinde $\frac{L}{\mu} \lVert e \rVert \le \frac12$ olur.

$n = 1$ için bu, N1'deki @thm:newton-quadratic teoreminin $f' = 0$ denklemine uygulanmış hâlidir; burada $m = \mu/2$ ve $M_2 = L$ alınır. N3'teki @thm:bder-newton teoremi ise Banach uzaylarındaki sürümüdür. Yöntemin [[order-of-convergence|yakınsama mertebesi]] $2$'dir: $x^*$ yakınında doğru basamak sayısı her adımda yaklaşık iki katına çıkar.

$f(x) = x - \log x$ için adım $x_{k+1} = x_k - (1 - 1/x_k) x_k^2 = 2 x_k - x_k^2$ olur. Bu yüzden
$$ 1 - x_{k+1} = (1 - x_k)^2 $$
eşitliği tam olarak sağlanır. $x_0 = 0.5$ noktasından yinelemeler $0.75$, $0.9375$, $0.99609375$, $0.9999847412109375$ olur ve $1 - x_k$ hatası $0.5^{2^k}$ değerindedir (`TestXMinusLog`). @fig:qnwt-quadratic içindeki resim bu hatayı çizer.

::: figure fig:qnwt-quadratic {fig=c4-qnwt-quadratic width=0.8}
$f(x) = x - \log x$ için $x_0 = 0.5$ noktasından başlayan $1 - x_k$ hatası, logaritmik ölçekte. Newton yönteminde $\log_{10} (1 - x_k)$ değeri $k = 1, \dots, 5$ için $-0.6$, $-1.2$, $-2.4$, $-4.8$, $-9.6$ olur. $\frac14 = 1/L$ adımıyla gradyan inişi (burada $L = 4$, $[0.5, \infty)$ üzerinde $f''$ için bir sınırdır) her adımda hatayı yaklaşık $\frac34$ katına indirir ve $k = 12$ iken hâlâ $0.0076$ değerindedir.
:::

Teorem ihtiyatlıdır. Burada $\mu = f''(1) = 1$ ve $[1 - r, 1 + r]$ üzerinde $L = \max \lvert f''' \rvert = 2/(1 - r)^3$ olur, dolayısıyla $r = \mu/(2L)$ için $r \approx 0.152$ çıkar. Oysa kesin formül, $(0, 2)$ aralığındaki her $x_0$ için yakınsama olduğunu gösterir.

## Minimum noktasından uzaktaki başarısızlıklar

$x^*$ noktasından uzakta model kötü bir rehber olabilir ve bu üç biçimde görülür. Birincisi, Hesse matrisi pozitif tanımlı değilse @eq:qnwt-newton-system denkleminin çözümü modelin bir maksimumu ya da bir [[saddle-point|eyer noktası]] olabilir. @sec:qnwt-modified kısmı bir örnek verir ve Hesse matrisini onarır.

İkincisi, $f$ kesin dışbükey olsa bile yöntem ıraksayabilir. $f(x) = \sqrt{1 + x^2}$ için Newton dönüşümü $x \mapsto -x^3$ olur. Bu yüzden $\lvert x_0 \rvert > 1$ iken yinelemeler sınırsız büyür (@exr:qnwt-sqrt-diverge). $0$'dan uzakta model, dibi çok uzakta olan yassı bir kasedir.

Üçüncüsü, yol üzerindeki her Hesse matrisi pozitif tanımlı olsa bile bir adım $f$'yi yükseltebilir. Rosenbrock fonksiyonuna $(-1.2, 1)$ noktasından uygulanan saf Newton yöntemi şu değerleri verir:
$$ 24.2, \; 4.73, \; 1411.8, \; 0.056, \; 0.313, \; 1.85 \cdot 10^{-11}, \; 3.4 \cdot 10^{-20} . $$
İkinci adım, $x_1 = (-1.175, 1.381)$ noktasından vadinin dışına, $x_2 = (0.763, -3.175)$ noktasına sıçrar. Yöntem sonra şans eseri toparlanır ve $x_6$ ile $(1, 1)$ arasındaki uzaklık $10^{-8}$'den küçüktür (`TestPureRosenbrock`). $f$'nin değerleri üzerinde yapılan bir doğru araması bu sıçramayı yasaklar. @sec:qnwt-damped kısmı böyle bir arama ekler.

## Bir adımın maliyeti

Bir Newton adımı için gradyan, Hesse matrisinin birbirinden farklı $n(n + 1)/2$ elemanı ve @eq:qnwt-newton-system sisteminin çözümü gerekir. [[cholesky-factorization|Cholesky ayrışımı]] $\nabla^2 f(x_k) = L_k L_k^{\mathsf T}$ (@def:cholesky-factorization), sistemi yaklaşık $n^3/3$ işlemle ve iki üçgen sistem çözümüyle çözer. Ayrışım ayrıca varsayımı da test eder: ancak ve ancak matris pozitif tanımlı değilse çöker. `examples/C4/newton/` içindeki `Pure` fonksiyonu bunu kullanır. Büyük $n$ için bu maliyet çok yüksektir ve @sec:qnwt-bfgs kısmındaki yarı Newton yöntemleri onu adım başına $n^2$ mertebesine indirir.

::: check chk:qnwt-newton
$f(x, y) = x^4 + y^2$ olsun. $(1, 1)$ noktasından Newton adımını ve $x_k$ yinelemelerini hesaplayın. Bunların minimum noktası $0$'a yalnızca doğrusal olarak yakınsadığını gösterin ve @thm:qnwt-local-quadratic teoreminin hangi varsayımının sağlanmadığını söyleyin.
:::
