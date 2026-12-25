---
title: "Eyer noktalarından kaçış"
source: content/C4-optimization/12-nonconvex/04-ncvx-escape.md
source_hash: "cf16ba5d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:ncvx-saddle üzerinde gradyan inişi rastgele bir başlangıçtan bir minimum noktasına ulaştı. Bu kısım genel teoremi ifade eder, eyer noktalarından sınırlı sayıda adımda kaçan bir yöntem verir ve eyer noktalarının Newton yöntemini çektiğini gösterir.

## Rastgele başlangıçlar kesin eyer noktalarından kaçınır

J. D. Lee, M. Simchowitz, M. I. Jordan ve B. Recht bunu 2016'da ispatladı [@lee2016].

::: theorem thm:ncvx-saddle-measure-zero (Gradyan inişi kesin eyer noktalarından kaçınır) {lean="none: Mathlib has no stable manifold theorem"}
$f \colon \mathbb{R}^n \to \mathbb{R}$, gradyanı L-Lipschitz olan, $C^2$ sınıfından bir fonksiyon olsun ve $0 < t < 1/L$ olsun. $x^*$, $f$'nin bir kesin eyer noktası olsun. $t$ adımlı gradyan inişinin $x^*$'a yakınsadığı $x_0$ başlangıçlarının kümesinin Lebesgue ölçüsü sıfırdır. $f$'nin kritik noktaları yalıtılmışsa, bir olasılık yoğunluğundan çekilen bir başlangıç için yinelemelerin bir kesin eyer noktasına yakınsama olasılığı $0$'dır.
:::

İspatın planı, tek adımın $g(x) = x - t \nabla f(x)$ dönüşümüyle, üç adımdan oluşur.

1. $g$ dönüşümü $\mathbb{R}^n$'den görüntüsü üzerine bir difeomorfizmadır. Birebirdir: $g(x) = g(y)$ ise $\lVert x - y \rVert = t \lVert \nabla f(x) - \nabla f(y) \rVert \le tL \lVert x - y \rVert$ olur ve $tL < 1$, $x = y$ olmasını zorunlu kılar. $I - t \nabla^2 f(x)$ türevinin özdeğerleri $1 - t \lambda_i \ge 1 - tL > 0$'dır, dolayısıyla türev tersinirdir. Bu yüzden $g^{-1}$ görüntü üzerinde $C^1$ sınıfındandır ve [[measure-zero|sıfır ölçülü]] bir kümenin $g$ altındaki ters görüntüsü sıfır ölçülüdür.
2. $Dg(x^*) = I - t \nabla^2 f(x^*)$ türevinin $1 - t \lambda_{\min} > 1$ özdeğeri vardır. Dönüşümler için merkez-kararlı manifold teoremi, $x^*$ merkezli bir $B$ yuvarı ve ileri yörüngesi $B$ içinde kalan her noktayı içeren, boyutu $n$'den küçük gömülü bir $W$ diski verir. $Dg(x^*)$'ın hiçbir özdeğeri $1$'e eşit olmadığında $x^*$ noktası $g$'nin hiperbolik bir sabit noktasıdır. O zaman N10, yerel kararlı kümesinin kararlı alt uzay üzerindeki bir dönüşümün grafiği olduğunu ispatlar (@thm:stm-unstable-manifold).
3. $x_k \to x^*$ ise bir $K$'den itibaren her $k \ge K$ için $x_k \in B$ olur, dolayısıyla $x_K = g^K(x_0) \in W$'dir. Böyle $x_0$'ların kümesi, sıfır ölçülü kümelerin sayılabilir $\bigcup_{K \ge 0} g^{-K}(W)$ birleşimi içindedir. Yalıtılmış kritik noktalar sayılabilirdir ve sıfır kümelerinin sayılabilir bir birleşimi sıfır kümesidir.

Teorem ne yinelemelerin yakınsadığını ne de bunun ne kadar sürdüğünü söyler. S. S. Du, C. Jin, J. D. Lee, M. I. Jordan, A. Singh ve B. Póczos 2017'de $\mathbb{R}^d$ üzerinde, bir zincir oluşturan $d$ eyer noktası olan pürüzsüz bir fonksiyon kurdu. Onun üzerinde, bir yuvardaki rastgele bir başlangıçtan gradyan inişinin bunları geçmesi $d$'ye göre üstel, pertürbasyonlu gradyan inişinin geçmesi ise $d$'ye göre polinom bir süre alır [@du2017]. Yol, her eyer noktasından bir sonrakinin kararlı manifolduna yakın ayrılır.

## Pertürbasyonlu gradyan inişi

Bir ε-durağan noktada küçük rastgele bir itme, yinelemeyi kararlı manifolddan, çok küçük olmayan bir uzaklık kadar dışarı taşır ve kaçış o zaman sınırlı bir süre alır. İtmeden sonra $f$ düşmezse nokta ikinci mertebeden bir durağan noktaya yakındı.

::: algorithm alg:ncvx-perturbed (Pertürbasyonlu gradyan inişi) {lean="none: the routine draws random perturbations, so its output is random and has no exact value to prove"}
Girdi: $f$ ve gradyanı, bir $x_0$ başlangıç noktası, bir $t$ adımı, bir $\varepsilon$ toleransı, bir $r$ yarıçapı, bir $f_{\mathrm{drop}}$ azalması ve bir $T$ bekleme süresi.
1. $x = x_0$ olsun ve henüz pertürbasyon yapılmadığını işaretleyin
2. $k = 0, 1, 2, \dots$ için:
3. | $\tilde x$ noktasındaki son pertürbasyondan bu yana $T$ adım geçmişse ve $f(x) > f(\tilde x) - f_{\mathrm{drop}}$ ise $\tilde x$ döndürün
4. | $\lVert \nabla f(x) \rVert \le \varepsilon$ ise ve son pertürbasyondan bu yana $T$'den çok adım geçmişse:
5. | | $\tilde x = x$ olsun, birim yuvardan düzgün dağılımla $u$ çekin ve $x = \tilde x + r u$ olsun
6. | değilse $x = x - t \nabla f(x)$ olsun
:::

`PGD` tipinin `Run` fonksiyonu 3 ile 6 arasındaki satırların bir geçişini yürütür. $u$'yu $[-1, 1]^n$ küpünden reddetme yöntemiyle çeker:

```go file=examples/C4/nonconvex/nonconvex.go region=perturbed
if k-last == p.Wait && f(x) > fbase-p.Drop {
    return base, k, kicks // the perturbation did not help: base is nearly second-order stationary
}
g := grad(x)
if Norm(g) <= p.Eps && k-last > p.Wait {
    base, fbase, last = append([]float64(nil), x...), f(x), k
    kicks++
    u := make([]float64, n)
    for { // a uniform point of the unit ball, by rejection from the cube
        for i := range u {
            u[i] = r.Uniform()
        }
        if Norm(u) <= 1 {
            break
        }
    }
    for i := range x {
        x[i] += p.Radius * u[i]
    }
    continue
}
for i := range x {
    x[i] -= p.Step * g[i]
}
```

@eq:ncvx-saddle üzerinde $3$ tohumuyla $t = \frac18$, $\varepsilon = 10^{-3}$, $r = 10^{-2}$, $f_{\mathrm{drop}} = 10^{-4}$ ve $T = 200$ alın (`TestPerturbed`). Yalın gradyan inişi $(0, 0)$'dan başlayınca eyer noktasında kalır, kararlı manifold üzerindeki $(1, 0)$'dan başlayınca eyer noktasına gider. Pertürbasyonlu gradyan inişi eyer noktasında bir itme yapar, oradan ayrılır ve minimum noktasına ulaşır. Orada ikinci bir itme yapar, $f$ $200$ adım içinde $f_{\mathrm{drop}}$ kadar düşmez ve yöntem, her birinde $2$ pertürbasyonla, $401$ ve $453$ adımdan sonra $(0, 1.00000)$ döndürür.

C. Jin, R. Ge, P. Netrapalli, S. M. Kakade ve M. I. Jordan'ın çözümlemesi parametreleri $L$, $\rho$, $\varepsilon$, $n$ boyutu ve bir $\delta$ başarısızlık olasılığının fonksiyonları olarak belirler [@jin2017]. İtme, kararlı manifoldun çevresindeki ince bir dilime küçük bir olasılıkla düşer ve dilimin dışından başlayınca negatif eğrilik $f$'yi $T$ adım içinde $f_{\mathrm{drop}}$ kadar düşürür. $f$ toplamda en çok $f(x_0) - f_{\inf}$ kadar düşebildiğinden az sayıda itme vardır.

::: theorem thm:ncvx-perturbed (Pertürbasyonlu gradyan inişi) {lean="none: the claim is about a random method, and Mathlib has no results on its runs"}
$f$ L-pürüzsüz ve alttan sınırlı olsun ve Hesse matrisi $\rho$-Lipschitz olsun. Her $\varepsilon \le L^2/\rho$ ve $\delta \in (0, 1)$ için satır 4'teki eşiğin, $r$'nin, $f_{\mathrm{drop}}$'un ve $T$'nin, sabitleri [@jin2017] çalışmasındaki gibi olan, şu özellikte seçimleri vardır. $t = 1/L$ adımıyla @alg:ncvx-perturbed, en az $1 - \delta$ olasılıkla ikinci mertebeden ε-durağan bir nokta döndürür; bunun için gereken adım sayısı şudur:
$$ O \Big( \frac{L \big( f(x_0) - f_{\inf} \big)}{\varepsilon^2} \log^4 \Big( \frac{n L \big( f(x_0) - f_{\inf} \big)}{\varepsilon^2 \delta} \Big) \Big) $$ {#eq:ncvx-perturbed}
:::

Logaritma farkıyla bu, yalnızca küçük bir gradyanı garanti eden @thm:ncvx-gd-stationary teoreminin adım sayısıdır ve boyut yalnızca logaritmanın içine girer.

## Newton yöntemi eyer noktalarına gider

Newton yöntemi $\nabla f(x) = 0$ denklemini çözer ve bir eyer noktası onu bir minimum noktası kadar iyi çözer.

::: proposition prop:ncvx-newton-saddle (Newton yöntemi eyer noktasına yakınsar) {lean="none: the proof needs a long analysis of the Newton iterates for this function"}
@eq:ncvx-saddle üzerinde $x^+ = x - \nabla^2 f(x)^{-1} \nabla f(x)$ Newton yöntemi (@def:qnwt-newton-step), $\lvert y_0 \rvert < 1/\sqrt5$ olan her başlangıçtan $(0, 0)$ eyer noktasına yakınsar.
:::

::: proof
$\operatorname{diag}(1, 3y^2 - 1)$ Hesse matrisiyle adım $x^+ = 0$ ve şunu verir:
$$ y^+ = y - \frac{y^3 - y}{3y^2 - 1} = \frac{2y^3}{3y^2 - 1} . $$
$\lvert y \rvert < 1/\sqrt5$ için $1 - 3y^2 > \frac25$'tir, dolayısıyla $\lvert y^+ \rvert < 5 \lvert y \rvert^3 < \lvert y \rvert$ olur. Böylece $\lvert y_k \rvert$ azalır ve $1/\sqrt5$'in altında kalır ve $\lvert y_{k+1} \rvert < 5 \lvert y_k \rvert^3$ onu $0$'a götürür.
:::

Eyer noktasının çekim havzası pozitif alanlı bir şerittir ve eyer noktasının yakınında yakınsama kübiktir. Hesse matrisi belirsiz olduğu için Newton yönü $y$'de yokuş yukarıyı gösterir.

@sec:qnwt-modified kısmındaki değişikliklerin nedeni budur. Özdeğer değişikliğiyle Hesse matrisi $\operatorname{diag}(1, \lvert 3y^2 - 1 \rvert)$ olur ve $\lvert y \rvert < 1/\sqrt3$ için yeni adım $y^+ = y + (y - y^3)/(1 - 3y^2)$'dir; bu, $0$'dan uzaklaşır ve küçük bir $\lvert y \rvert$'yi yaklaşık iki katına çıkarır. Bir güven bölgesi yöntemi (@def:qnwt-trust-region), modelin negatif eğrilikli bir yönü olduğunda bu yönü kullanır, bu yüzden kararlı manifolddan bile kaçar.

::: check chk:ncvx-escape
$t = \frac18$ ile @eq:ncvx-saddle için eyer noktasında ve $(0, 1)$ minimum noktasında $Dg$'yi ve her birinin özdeğerlerini bulun. Sonra $(1, 0.1)$'den Newton yönteminin iki adımını çalıştırın ve metindeki değiştirilmiş Newton yönteminin aynı noktadan iki adımıyla karşılaştırın.
:::
