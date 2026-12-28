---
title: "Alıştırmalar"
source: content/C4-optimization/12-nonconvex/exercises.md
source_hash: "4cec2837"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ncvx-quartic-critical {level=1}
$f(x) = x^4 - 2x^2$ fonksiyonunun kritik noktalarını ve türlerini, oradaki $f$ ve $f''$ değerleriyle birlikte bulun. Bunlardan hangileri global minimum noktasıdır? Sonra aynısını $g(x) = 3x^4 - 4x^3$ için yapın ve $g$'nin, $g'' = 0$ olan ve ne minimum ne maksimum olan bir kritik noktası olduğunu gösterin.
:::

::: exercise exr:ncvx-saddle-critical {level=1}
@eq:ncvx-saddle içindeki gibi $f(x, y) = \frac12 x^2 - \frac12 y^2 + \frac14 y^4$ olsun.

1. $f$'nin kritik noktalarını ve her birindeki Hesse matrisini bulun. $f \ge -\frac14$ olduğunu gösterin.
2. Hesse matrisinin pozitif yarı tanımlı olmadığı noktaların kümesini bulun.
3. $f$'nin iki minimum noktasının orta noktasındaki değerini minimum noktalarındaki değeriyle karşılaştırın ve $f$'nin dışbükey olmadığı sonucuna varın.
:::

::: exercise exr:ncvx-pl-not-convex {level=1}
$f(x) = x^2 + 3 \sin^2 x$ olsun.

1. $f''(x) < 0$ olan $x$'lerin kümesini bulun.
2. $0$'ın $f$'nin tek minimum noktası olduğunu gösterin.
3. PL eşitsizliği altında her kritik noktanın global bir minimum noktası olduğunu gösterin. $x^4 - 2x^2$ fonksiyonunun PL eşitsizliğini hiçbir $\mu > 0$ için sağlamadığını çıkarın.
:::

::: exercise exr:ncvx-strongly-convex-pl {level=2}
@prop:ncvx-strongly-convex-pl önermesini @eq:cvxf-strong-lower eşitsizliğinden ispatlayın: sağ tarafı $y$ üzerinde minimize edin. Sonra $f$ L-pürüzsüz olsun, sabit olmasın ve PL eşitsizliğini $\mu$ sabitiyle sağlasın. @eq:cvxf-sufficient-decrease eşitsizliğini kullanarak $\mu \le L$ olduğunu gösterin. PL eşitsizliğini sağlayan ve kuvvetli dışbükey olmayan iki fonksiyon verin.
:::

::: exercise exr:ncvx-pl-example {level=2}
$f(x) = x^2 + 3 \sin^2 x$ için @prop:ncvx-pl-example önermesinin ispatını tamamlayın. $f(x) \le 4x^2$ olduğunu ve plandaki üç aralığın her birinde $\lvert f'(x) \rvert \ge \lvert x \rvert/2$ olduğunu gösterin. $\mu = \frac{1}{32}$ ile PL eşitsizliğini çıkarın.
:::

::: exercise exr:ncvx-rayleigh-critical {level=2}
$A$ simetrik bir $n \times n$ matris ve birim küre üzerinde $R(x) = x^{\mathsf T} A x$ olsun.

1. Metindeki tanımdan, $x$'in $R$'nin küre üzerindeki bir kritik noktası olmasının, ancak ve ancak bir $\lambda$ sayısı için $Ax = \lambda x$ ise geçerli olduğunu ve o zaman $\lambda = R(x)$ olduğunu gösterin. Bir minimum noktasında $x^{\mathsf T} x = 1$ kısıtı için @thm:kkt-licq teoreminin koşuluyla karşılaştırın.
2. $A$'nın satırları $(2, 1)$ ve $(1, 2)$ olsun. $x = (\cos \theta, \sin \theta)$ alın ve $R$'yi $\theta$'nın bir fonksiyonu olarak yazın. Kritik noktalarını ve türlerini bulun ve $A$'nın özvektörleriyle karşılaştırın.
:::

::: exercise exr:ncvx-factorization {level=2}
$\mathbb{R}^2$ üzerinde $f(u, v) = (uv - 1)^2$ olsun.

1. $f$'nin bütün kritik noktalarını bulun ve her yerel minimum noktasının global bir minimum noktası olduğunu gösterin.
2. $uv = 1$ hiperbolünün bir noktasındaki Hesse matrisini bulun. Bu matris neden tekildir?
3. $t$ adımlı gradyan inişinin $u = -v$ doğrusunu kendi içine götürdüğünü gösterin. $(s, -s)$'den başlayınca hangi adımlar için orijine yakınsar?
4. $c \ne 0$ için $f(cu, v/c) = f(u, v)$ olduğunu gösterin. Bu, metindeki hangi $G$ matrisini verir?
:::

::: exercise exr:ncvx-piyavskii-hand {level=2}
@alg:ncvx-piyavskii algoritmasını $[0, 1]$ üzerinde $f(x) = \lvert x - 0.3 \rvert$ için $\varepsilon = 10^{-4}$ ile elle çalıştırın.

1. $L = 1$ ile üçüncü noktanın $0.3$ olduğunu ve yöntemin üç değerlendirmeden sonra durduğunu gösterin.
2. $L = 2$ ile sonraki iki noktayı ve bu dört değerlendirmeden sonraki en iyi değeri ve testere dişinin en küçük değerini bulun. İki aralığın en küçük değeri aynı olduğunda soldakini alın.
:::

::: exercise exr:ncvx-branch-bound-hand {level=2}
Şu tam sayılı programı
$$ \text{maksimize edin:} \quad 3x_1 + 2x_2 \quad \text{kısıtlar:} \quad 2x_1 + 2x_2 \le 9 , \quad 3x_1 + x_2 \le 9 , \quad x_1, x_2 \ge 0 \text{ tam sayı} $$
@alg:ncvx-branch-bound algoritmasıyla çözün. Her gevşetmeyi köşelerinden elle çözün, ağacı önce $x_j \le \lfloor x_j \rfloor$ çocuğuyla, derinlik öncelikli gezin ve ağacı her düğümün sonucuyla birlikte çizin. Optimumu, kök gevşetmesinin yuvarlanmış çözümüyle karşılaştırın.
:::

::: exercise exr:ncvx-gd-stationary-proof {level=3}
@thm:ncvx-gd-stationary teoremini ispatlayın. Sonra yinelemelerin $\sum_{j \ge 0} \lVert \nabla f(x_j) \rVert^2 < \infty$ koşulunu sağladığını, dolayısıyla her $t \in (0, 2/L)$ adımı için $\nabla f(x_k) \to 0$ olduğunu gösterin.
:::

::: exercise exr:ncvx-pl-linear-proof {level=3}
@thm:ncvx-pl-linear teoremini ispatlayın ve $C = \sqrt{2(f(x_0) - f_{\inf})/L} / (1 - q)$ alınabileceğini gösterin.
:::

::: exercise exr:ncvx-rayleigh-landscape-proof {level=3}
@thm:ncvx-rayleigh-landscape teoremini ispatlayın. Ayrıca $\pm v_i$'nin $R$'nin küre üzerindeki bir yerel maksimum noktası olmasının yalnızca $i = 1$ için, yerel minimum noktası olmasının ise yalnızca $i = n$ için geçerli olduğunu gösterin.
:::

::: exercise exr:ncvx-piyavskii-count-proof {level=3}
@prop:ncvx-piyavskii-count önermesini ispatlayın. Madde 2 için iki komşu arasındaki tümsek fonksiyonunu açıkça yazın ve L-Lipschitz olduğunu gösterin.
:::

::: exercise exr:ncvx-lojasiewicz {level=4 source=lojasiewicz1963}
S. Łojasiewicz, @eq:ncvx-lojasiewicz eşitsizliğini gerçek analitik fonksiyonlar için ispatladı [@lojasiewicz1963]. Tek değişkenli üç durum, üssün neyi ölçtüğünü gösterir.

1. $p$, $p(0) = p'(0) = 0$ olan ve özdeş olarak sıfır olmayan bir polinom olsun ve $m \ge 2$, onun $0$'daki sıfırının katlılığı olsun. @eq:ncvx-lojasiewicz eşitsizliğinin $0$ yakınında $\theta = 1 - 1/m$ ile sağlandığını gösterin.
2. $x \ne 0$ için $f(x) = e^{-1/x^2}$ ve $f(0) = 0$ olsun. Bu fonksiyon pürüzsüzdür ama analitik değildir. @eq:ncvx-lojasiewicz eşitsizliğinin $0$ yakınında her $\theta \in [\frac12, 1)$ için geçersiz olduğunu gösterin.
3. $f(x) = x^4$ üzerinde $t$ adımlı gradyan inişini, $8t x_0^2 \le 1$ olan $x_0 > 0$'dan çalıştırın. $x_0^{-2} + 8tk \le x_k^{-2} \le x_0^{-2} + 24tk$ olduğunu, dolayısıyla $x_k$'nin $k^{-1/2}$ mertebesinde olduğunu gösterin. Bunun $\theta = \frac34$ üssüyle ilişkisi nedir?
:::

::: exercise exr:ncvx-murty-kabadi {level=4 source=murty1987}
K. G. Murty ve S. N. Kabadi, @thm:ncvx-local-min-hard teoremini alt küme toplamı probleminden bir indirgemeyle ispatladı [@murty1987].

1. $D$'nin ancak ve ancak $x^{\mathsf T} D x$'in $\{ x \ge 0 : x_1 + \dots + x_n = 1 \}$ simpleksi üzerindeki en küçük değeri en az $0$ ise kopozitif olduğunu gösterin.
2. $(a, b)$ ve $(b, c)$ satırlarında $a$, $b$ ve $c$ elemanları olan simetrik bir $2 \times 2$ matrisin ancak ve ancak $a \ge 0$, $c \ge 0$ ve $b \ge -\sqrt{ac}$ ise kopozitif olduğunu gösterin.
3. $D$'nin elemanları tam sayıysa ve $D$ kopozitif değilse, elemanları rasyonel olan ve $x^{\mathsf T} D x < 0$ koşulunu sağlayan bir $x \ge 0$ bulunduğunu gösterin. Bu, $x$ verildiğinde “$D$ kopozitif değil midir?” sorusunu kontrol etmeyi neden kolaylaştırır? Murty ve Kabadi, böyle bir $x$'in var olup olmadığına karar vermek hakkında ne gösterir?
:::

::: exercise exr:ncvx-random-starts-compute {level=2 compute=true}
@eq:ncvx-saddle üzerinde gradyan inişini $[-2, 2]^2$ içindeki $1000$ rastgele başlangıçtan, $12$ tohumuyla, $t = \frac14$ ve $t = \frac12$ adımları için çalıştırın. $(0, 1)$'de biten, $(0, -1)$'de biten ve $y = 0$ doğrusunun başlangıçlarına göre öteki tarafında biten başlangıçları sayın. Eyer noktasına $\frac12$ uzaklığın içindeki yinelemelerin ortalama ve en büyük sayısını bulun. Sayıları, $y$'deki tek adımın $\varphi$ dönüşümüyle açıklayın. Karede $t > 1/L$ olan bir adım burada @thm:ncvx-saddle-measure-zero teoreminin sonucunu bozar mı?
:::

::: exercise exr:ncvx-piyavskii-compute {level=2 compute=true}
Piyavskii algoritmasını $[0, 1]$ üzerinde $f(x) = \cos(20 \pi x) + (x - 0.62)^2$ için $\varepsilon = 10^{-4}$ ile, önce $L = 65$, sonra $L = 130$ alarak çalıştırın. Değerlendirme sayılarını birbiriyle ve @prop:ncvx-piyavskii-count önermesinin sınırıyla karşılaştırın. İki değer de geçerli Lipschitz sabitleri olduğu hâlde daha büyük bir $L$ neden daha çok değerlendirmeye mal olur?
:::

::: exercise exr:ncvx-lean-cubic {level=2 lean=true}
$x^3$ fonksiyonunun $0$'da, yerel minimum noktası olmayan bir kritik noktası vardır. Bunu Lean'de ispatlayın: `simp` türevi hesaplar; ikinci kısım için `Metric.eventually_nhds_iff` ile verilen yuvarda $-\varepsilon/2$ noktasını alın.
```lean
import Mathlib
theorem ncvx_cube_critical :
    deriv (fun x : ℝ => x ^ 3) 0 = 0 ∧ ¬ IsLocalMin (fun x : ℝ => x ^ 3) 0 := by
  sorry
```
:::

::: lean exr:ncvx-lean-cubic
:::
