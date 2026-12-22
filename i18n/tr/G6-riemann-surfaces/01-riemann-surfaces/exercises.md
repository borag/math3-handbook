---
title: "Alıştırmalar"
source: content/G6-riemann-surfaces/01-riemann-surfaces/exercises.md
source_hash: "05f4bc08"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:rsurf-sphere-transition {level=1}
$\mathbb{P}^1$ üzerinde, $\varphi_1(\infty) = 0$ olmak üzere, $\mathbb{C}$ üzerindeki $\varphi_0(z) = z$ ve $\mathbb{P}^1 \setminus \{ 0 \}$ üzerindeki $\varphi_1(z) = 1/z$ haritalarını alın.

1. $\mathbb{C} \setminus \{ 0 \}$'ın iki harita altındaki görüntülerini ve $\varphi_1 \circ \varphi_0^{-1}$ geçiş dönüşümünü bulun.
2. Bunun, tersi holomorf olan bir holomorf dönüşüm olduğunu gösterin.
3. $\mathbb{C}$ üzerindeki $\bar{z}$ haritası ile $1/z$ haritasının uyumlu olmadığını gösterin.
:::

::: exercise exr:rsurf-liouville {level=1}
$f$, $\mathbb{P}^1$ üzerinde holomorf bir fonksiyon olsun.

1. $\mathbb{P}^1$'in kompaktlığıyla, $f$'nin $\mathbb{C}$ üzerinde sınırlı olduğunu gösterin.
2. @thm:rsurf-compact-constant teoremini kullanmadan, Liouville teoreminden (@thm:cif-liouville) $f$'nin sabit olduğu sonucunu çıkarın.
:::

::: exercise exr:rsurf-order-rational {level=1}
$\mathbb{P}^1$ üzerinde $f(z) = (z^2 - 1)/z^3$ olsun.

1. $\operatorname{ord}_p f$'yi, $0$ olmadığı her $p \in \mathbb{C}$ noktasında bulun.
2. $\operatorname{ord}_\infty f$'yi $w = 1/z$ haritasında bulun.
3. @eq:rsurf-sphere-orders eşitliğinin söylediği gibi, mertebelerin toplamının $0$ olduğunu kontrol edin.
:::

::: exercise exr:rsurf-torus-orders {level=1}
$\Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$ olsun ve $\wp$, $\mathbb{C}/\Lambda$ üzerinde meromorf bir fonksiyon olan Weierstrass fonksiyonu (@def:ell-wp) olsun.

1. $\operatorname{ord}_{[0]} \wp$ ve $\operatorname{ord}_{[0]} \wp'$'yü bulun.
2. $\wp'$'nün tek fonksiyon olduğunu gösterin ve üç yarım periyotta sıfır olduğu sonucunu çıkarın. Oradaki mertebelerini bulun (@prop:ell-distinct-roots).
3. $\wp'$'nün $\mathbb{C}/\Lambda$ üzerindeki mertebelerinin toplamının $0$ olduğunu kontrol edin.
:::

::: exercise exr:rsurf-circle {level=2}
$C = \{ x^2 + y^2 = 1 \} \subset \mathbb{C}^2$ olsun.

1. $C$'nin pürüzsüz bir afin düzlem eğrisi olduğunu gösterin.
2. $(x, y) \mapsto x + i y$'nin $C$'yi $\mathbb{C} \setminus \{ 0 \}$ üzerine birebir örten biçimde gönderdiğini ve tersinin $t \mapsto ((t + t^{-1})/2, (t - t^{-1})/(2 i))$ olduğunu gösterin.
3. $C$'nin $\mathbb{C} \setminus \{ 0 \}$'a biholomorf olduğu sonucunu çıkarın.
:::

::: exercise exr:rsurf-fermat {level=2}
$C$, $d \ge 2$ olmak üzere $x^d + y^d = z^d$ Fermat eğrisi ve $\zeta = e^{2 \pi i/d}$ olsun.

1. Tekil noktalarını doğrudan bulun ve sonsuzdaki $d$ noktasını bulun.
2. $x^d \neq 1$ olan her $x$'in üzerinde afin eğrinin $d$ noktası, $(x, \zeta^k y)$ olduğunu gösterin.
3. $y$'yi $x = 1$'in çevresindeki küçük bir ilmek boyunca devam ettirin ve $\zeta y$ olarak geri döndüğünü gösterin. $C$'nin bağlantılı olduğu sonucunu çıkarın.
:::

::: exercise exr:rsurf-infinity {level=2}
$h$, derecesi $n \ge 1$ olan ve kökleri birbirinden farklı olan bir polinom ve $C$, $y^2 = h(x)$ afin eğrisi olsun.

1. $n = 2m - 1$ ve $n = 2m$ için $u = 1/x$ ve $v = y/x^m$ alın. $(u, v)$'de, $C$'yi $x = \infty$'un üzerine genişleten eğriyi bulun.
2. Bunun tek $n$ sayıları için yalnız bir nokta, çift $n$ sayıları için iki nokta eklediğini gösterin.
3. Yapıştırılmış uzayın Hausdorff olduğunu gösterin. Eklenen noktaları birbirinden ve $C$'nin noktalarından ayırın.
:::

::: exercise exr:rsurf-compact-onto {level=2}
$X$ kompakt olmak üzere $F \colon X \to Y$ holomorf bir dönüşüm olsun.

1. @thm:rsurf-open-mapping teoremini kullanmadan, @thm:rsurf-local-normal-form ile, $F$ sabit olmadığında $F(X)$'in $Y$ içinde açık olduğunu gösterin.
2. $F$'nin örten ya da sabit olduğu ve o zaman $Y$'nin kompakt olduğu sonucunu çıkarın.
3. Kompakt bir Riemann yüzeyi üzerindeki, sabit olmayan bir meromorf fonksiyonun bir sıfırı ve bir kutbu olduğunu gösterin.
:::

::: exercise exr:rsurf-klein-points {level=2}
$C$, $x^3 y + y^3 z + z^3 x = 0$ Klein kuartiği olsun.

1. $z = 0$ sonsuzdaki doğrusu üzerindeki ve $x = 0$ ile $y = 0$ doğruları üzerindeki noktalarını bulun.
2. $\mathbb{F}_2$ ve $\mathbb{F}_3$ üzerindeki noktalarını elle sayın ve @alg:rsurf-singular ile karşılaştırın.
3. $(x : y : z) \mapsto (y : z : x)$'in $C$'yi kendisi üzerine gönderdiğini gösterin.
:::

::: exercise exr:rsurf-pole-orders {level=2}
$X$, $x = \infty$'un üzerindeki noktası $\infty$ olan, Kısım 1.7'deki $y^2 = x^5 - 1$ kompakt yüzeyi olsun.

1. $(1, 0)$ noktasında, $\operatorname{ord}_{(1, 0)} (x - 1)$ ve $\operatorname{ord}_{(1, 0)} y$'yi bulmak için @eq:rsurf-branch-chart eşitliğini kullanın.
2. $\infty$'da, @eq:rsurf-second-chart içindeki $v$ haritasını kullanarak $\operatorname{ord}_\infty x = -2$ ve $\operatorname{ord}_\infty y = -5$ olduğunu gösterin.
3. $j \le 1$ olan $x^i y^j$ fonksiyonları için $\infty$'da hangi kutup mertebeleri ortaya çıkar?
:::

::: exercise exr:rsurf-irreducible {level=3}
Bu alıştırma @thm:rsurf-projective-curve teoremini tamamlar. $C$, $F$ ile verilen pürüzsüz bir projektif düzlem eğrisi olsun.

1. $C \cap U_z$'nin $x/z$ haritasından $C \cap U_x$'in $z/x$ haritasına geçiş dönüşümünün, ikisinin de harita olduğu yerde $t \mapsto 1/t$ olduğunu gösterin.
2. $G$ ve $H$ homojen ve dereceleri pozitif olmak üzere $F = G H$ olsun. $F$'nin ve kısmi türevlerinin, $G$ ile $H$'nin her ortak sıfırında sıfır olduğunu gösterin.
3. $x, y, z$'deki, dereceleri pozitif iki homojen polinomun $\mathbb{P}^2$ içinde bir ortak sıfırı olduğunu, doğrusal bir koordinat değişiminden sonra $z$'ye göre resültantla gösterin. $F$'nin indirgenemez olduğu sonucunu çıkarın.
:::

::: exercise exr:rsurf-klein-mod-p {level=3}
$F = x^3 y + y^3 z + z^3 x$ olsun ve $p$ bir asal olsun.

1. @prop:rsurf-fermat-klein-smooth ispatını, karakteristiği $p$ olan cebirsel kapalı bir cisim üzerinde yineleyin ve $p \neq 2, 7$ iken $F_x$, $F_y$ ve $F_z$'nin $0$'dan başka ortak sıfırı olmadığını gösterin.
2. $(1 : 2 : 4)$'ün, $7$ modülünde $F$'nin ve kısmi türevlerinin ortak bir sıfırı olduğunu kontrol edin.
3. $(x : y : z) \mapsto (y : z : x)$'in $7$ modülünde $(1 : 2 : 4)$'ü sabit bıraktığını gösterin.
:::

::: exercise exr:rsurf-aut-c {level=3}
Bu alıştırma $\operatorname{Aut}(\mathbb{C})$'yi ikinci bir yolla bulur. $F$, $\mathbb{C}$'nin bir otomorfizması olsun.

1. $|z| \to \infty$ iken $|F(z)| \to \infty$ olduğunu gösterin. Kapalı bir diskin $F^{-1}$ altındaki görüntüsünün kompaktlığını kullanın.
2. $1/F(1/w)$'ye uygulanan @thm:laur-riemann-removable ile, $F$'nin $F(\infty) = \infty$ olan bir $\mathbb{P}^1 \to \mathbb{P}^1$ holomorf dönüşümüne genişlediği sonucunu çıkarın.
3. @prop:rsurf-meromorphic-maps ve @prop:rsurf-sphere-functions gereğince $F$'nin bir polinom olduğunu gösterin. @thm:rsurf-local-normal-form ile, $a \neq 0$ olmak üzere $F(z) = a z + b$ olduğu sonucuna varın.
:::

::: exercise exr:rsurf-triangulable {level=3}
$X$ kompakt bir Riemann yüzeyi olsun.

1. $X$'in atlasının pürüzsüz bir atlas olduğunu ve holomorf bir haritanın tersinin pürüzsüz bir parametrizasyon olduğunu gösterin.
2. $X$'e sonlu sayıda üçgenli bir üçgenleme vermek için @thm:pou-triangulation teoremini kullanın.
3. Her üçgenin, @prop:rsurf-orientable önermesindeki yönlendirmeyle, komşularıyla tutarlı biçimde yönlendirilebileceğini gösterin. $X$'in @lem:cw-one-polygon lemmasından gelen kelimesinin yönlendirilebilir olduğu sonucunu çıkarın.
:::

::: exercise exr:rsurf-rado {level=4 source=rado1925}
Bu alıştırma Radó teoreminin ana hatlarını verir: her $X$ Riemann yüzeyinin sayılabilir bir tabanı vardır.

1. $Y$, yerel olarak $\mathbb{R}^2$'ye homeomorf olan bağlantılı bir Hausdorff uzayı ve $f \colon Y \to \mathbb{C}$, lifleri ayrık topolojili olan sürekli bir dönüşüm olsun. $Y$'nin sayılabilir bir tabanı olduğunu gösterin. Rasyonel disklerin ters görüntülerinin bileşenlerinden, sayılabilir bir tabanı olanların ailesini alın ve bu ailenin sayılabilir olduğunu gösterin.
2. $D \subset X$ kapalı bir koordinat diski olsun. $X \setminus D$ üzerinde, sabit olmayan bir $u$ harmonik fonksiyonunun varlığını Bölüm 9'daki Perron yönteminden kabul edin.
3. $\partial u$ formu holomorf bir diferansiyeldir. Holomorf bir fonksiyon elde etmek için $X \setminus D$'nin evrensel örtüsü üzerinde integralini alın ve madde 1'i uygulayın. $X$'in sayılabilir bir tabanı olduğu sonucunu çıkarın.
:::

::: exercise exr:rsurf-polynomial-inverse {level=4 source=forster1981}
$P$, derecesi $n \ge 2$ olan bir polinom ve $X$, $\mathbb{C}^2$ içindeki $P(w) = z$ eğrisi olsun.

1. $X$'in pürüzsüz olduğunu ve $(z, w) \mapsto w$'nin biholomorf bir $X \to \mathbb{C}$ dönüşümü olduğunu gösterin. $X$ üzerinde $P$'nin tersi $w$ fonksiyonudur.
2. $(z, w) \mapsto z$ dönüşümünün, $P'(w_0) = 0$ olan bir $P(w_0)$ kritik değeri olmayan her $z$'nin üzerinde $n$ ters görüntüsü olduğunu gösterin.
3. $P'$'nin $w_0$'da $k - 1$ mertebeli bir sıfırı olsun. $(P(w_0), w_0)$ yakınında $w - w_0$'ın, $(z - P(w_0))^{1/k}$'nin bir kuvvet serisi olduğunu gösterin.
4. $P(w) = w^3 - 3 w$ için kritik değerleri bulun ve bunlardan birinin çevresindeki bir ilmeğin, $w$'nin üç değerinden ikisinin yerini değiştirdiğini gösterin.
:::

::: exercise exr:rsurf-compute {level=2 compute=true}
$F = y^2 - x^5 + 1$ üzerinde Go paketi `continuation`'ı ya da @alg:rsurf-continue algoritmasını izleyen kendi programınızı kullanın.

1. $y_0 = i \sqrt{31/32}$ ile $x = 1/2$'den başlayın. $y$'yi $|x - 1| = 1/2$ çemberi boyunca bir kez izleyin ve $y_0$'a mı yoksa $- y_0$'a mı döndüğünü bildirin.
2. $y_0 = \sqrt{31}$ ile $x = 2$'den başlayın ve $y$'yi, beş kökün hepsinin çevresinde dönen $|x| = 2$ çemberi boyunca bir kez izleyin.
3. İki cevabı da Kısım 1.6'nın dal noktalarıyla ve Kısım 1.7'nin sonsuzdaki noktasıyla açıklayın.
:::

::: exercise exr:rsurf-lean {level=2 lean=true}
@thm:rsurf-compact-constant teoreminin söylediği gibi, $1$ boyutlu, kompakt ve bağlantılı bir karmaşık manifold üzerindeki holomorf bir fonksiyon sabittir. Bunu Lean'de `MDifferentiable.exists_eq_const_of_compactSpace` ile ispatlayın.

```lean
import Mathlib.Geometry.Manifold.Complex

open scoped Manifold

example {M : Type*} [TopologicalSpace M] [ChartedSpace ℂ M] [IsManifold 𝓘(ℂ) 1 M]
    [CompactSpace M] [ConnectedSpace M] (f : M → ℂ) (hf : MDifferentiable 𝓘(ℂ) 𝓘(ℂ) f) :
    ∃ c : ℂ, ∀ x, f x = c := by
  sorry
```
:::
