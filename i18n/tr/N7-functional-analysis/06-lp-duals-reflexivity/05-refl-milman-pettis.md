---
title: "Düzgün dışbükeylik refleksifliği gerektirir"
source: content/N7-functional-analysis/06-lp-duals-reflexivity/05-refl-milman-pettis.md
source_hash: "6941c816"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 6.4, $L^p$'nin refleksif olduğunu dualini ve ikinci dualini hesaplayarak ispatladı. Bu kısım, hiçbir şey hesaplamayan ikinci bir yol verir. Düzgün dışbükey bir uzay refleksiftir. İspat, $X$'in, verilen bir $\Phi \in X^{**}$ ile sonlu sayıda fonksiyonel üzerinde çakışan bir vektörünü gerektirir.

## Helly lemması

::: lemma lem:refl-helly (Helly lemması)
$X$ bir normlu uzay, $f_1, \dots, f_n \in X^*$, $c_1, \dots, c_n$ gerçek sayılar ve $M \ge 0$ olsun. Aşağıdakiler denktir.

1. Her $\eta > 0$ için $\lVert x \rVert \le M + \eta$ ve $i = 1, \dots, n$ için $f_i(x) = c_i$ olan bir $x \in X$ vardır.
2. Bütün gerçek $a_1, \dots, a_n$ sayıları için şu geçerlidir:
$$ \Big| \sum_{i=1}^n a_i c_i \Big| \le M \, \Big\lVert \sum_{i=1}^n a_i f_i \Big\rVert . $$
:::

::: lean lem:refl-helly
:::

@exr:refl-helly lemmayı ispatlar.

$\Phi \in X^{**}$, $f_1, \dots, f_n \in X^*$ ve $c_i = \Phi(f_i)$ olsun. O zaman $\big| \sum_i a_i \Phi(f_i) \big| = \big| \Phi \big( \sum_i a_i f_i \big) \big| \le \lVert \Phi \rVert \, \big\lVert \sum_i a_i f_i \big\rVert$ olduğundan, 2. koşul $M = \lVert \Phi \rVert$ ile sağlanır. Demek ki her $\eta > 0$ için bir $x \in X$ şunları sağlar:
$$ \lVert x \rVert \le \lVert \Phi \rVert + \eta \quad \text{ve} \quad f_i(x) = \Phi(f_i) \ \text{ şu değerler için: } i = 1, \dots, n . $$ {#eq:refl-helly-bidual}
İkinci dualin bir vektörü, fonksiyonellerin her sonlu kümesinde, $X$'in hemen hemen aynı normlu bir vektörüyle çakışır. Bölüm 7 bunu, $X^{**}$ üzerindeki bir topoloji hakkında bir önermeye dönüştürür. Refleksif bir uzayda $\Phi = J x$ olan $x$'i ve $\eta = 0$ alabiliriz.

## Dışbükeylik modülü

Düzgün dışbükeylik (@def:bsp-uniformly-convex), her $\varepsilon \in (0, 2]$ için bir $\delta > 0$ sayısı ister. Böyle sayıların en büyüğü, birim yuvarın ne kadar yuvarlak olduğunu ölçer.

::: definition def:refl-modulus (Dışbükeylik modülü)
$X$, $X \ne \{ 0 \}$ olan bir normlu uzay olsun. Aşağıdaki fonksiyona $X$'in **dışbükeylik modülü** (modulus of convexity) denir:
$$ \delta_X(\varepsilon) = \inf \Big\{ 1 - \Big\lVert \frac{x + y}{2} \Big\rVert : \lVert x \rVert \le 1, \ \lVert y \rVert \le 1, \ \lVert x - y \rVert \ge \varepsilon \Big\} \qquad (0 < \varepsilon \le 2) . $$
:::

::: lean def:refl-modulus
:::

Demek ki $X$, ancak ve ancak her $\varepsilon \in (0, 2]$ için $\delta_X(\varepsilon) > 0$ ise düzgün dışbükeydir. Bir Hilbert uzayı için @ex:bsp-l2-uniformly-convex, $\delta_X(\varepsilon) \ge 1 - \sqrt{1 - \varepsilon^2/4}$ verir. Boyut en az $2$ ise, paralelkenar yasası gereğince, $\lVert x - y \rVert = \varepsilon$ olan her birim vektör çifti eşitliği gösterir. $\lVert \cdot \rVert_\infty$ normlu $\mathbb{R}^2$ için $(1, 1)$ ve $(1, -1)$ noktalarının $(1, 0)$ orta noktası birim küre üzerindedir, dolayısıyla her $\varepsilon \le 2$ için $\delta_X(\varepsilon) = 0$ olur. @fig:refl-uniform-convex içindeki resim iki durumu $\varepsilon = 1$ için gösteriyor.

::: figure fig:refl-uniform-convex {fig=n7-refl-uniform-convex width=0.9}
Aralarındaki uzaklık $1$ olan $x$ ve $y$ birim vektörleri ve orta noktaları $m$. Solda: diskte $m$, kürenin $\delta_X(1)$ kadar altında, kesikli çember üzerindedir. Aralarındaki uzaklık $1$ olan her birim vektör çiftinin orta noktası bu çember üzerindedir. Sağda: karede $x = (1, \frac12)$ ve $y = (1, -\frac12)$ vektörlerinin $(1, 0)$ orta noktası küre üzerindedir.
:::

Düzlemde $\ell^p$ için, $p < 2$ iken modülün basit bir formülü yoktur, ama bir program onu bulabilir. Boyutu en az $2$ olan bir uzayda infimum, $\lVert x - y \rVert = \varepsilon$ olan birim vektör çiftleri üzerinden alındığında da aynıdır [@goebelkirk1990]. Düzlemde, birim kürenin bir $x$ vektörü ve küre boyunca $\varepsilon$ uzaklığındaki $y$ vektörüne kadar bir dönüş böyle bir çifti betimler.

::: algorithm alg:refl-modulus (Düzlemde $\ell^p$'nin dışbükeylik modülü)
1. girdi: $1 < p < \infty$, $0 < \varepsilon < 2$ ve açıların $K$ sayısı
2. $k = 0, \dots, K - 1$ için $x$, $\lVert \cdot \rVert_p$ normunun $\theta_k = 2 \pi k / K$ açısı yönündeki birim vektörü olsun
3. ikiye bölme yöntemiyle, $\theta_k + u$ yönündeki $y$ birim vektörü için $\lVert x - y \rVert_p = \varepsilon$ olan $u \in (0, \pi)$ açısını bulun
4. $1 - \lVert (x + y)/2 \rVert_p$ sayılarının en küçüğünü döndürün
:::

```go file=examples/N7/lpdual/lpdual.go region=modulus
best := 1.0
for k := 0; k < K; k++ {
    t := 2 * math.Pi * float64(k) / float64(K)
    x := unit(p, t)
    lo, hi := 0.0, math.Pi // the distance from x grows with the turn u
    for range 60 {
        mid := (lo + hi) / 2
        if norm(p, sub(x, unit(p, t+mid))) < eps {
            lo = mid
        } else {
            hi = mid
        }
    }
    y := unit(p, t+hi)
    best = math.Min(best, 1-norm(p, mid2(x, y)))
}
return best
```

$p = 2$ ve $\varepsilon = 1$ için program, @ex:bsp-delta-numbers örneğindeki gibi, Hilbert uzayları formülünün $1 - \sqrt3/2$ değeri olan $0.13397$'yi döndürür. @fig:refl-modulus içindeki resim, $p$'nin dört değeri için modülü gösteriyor. Bunların en yuvarlağı $\ell^2$'nin yuvarıdır ve $p = 3$ ile $p = 4$ için modüller daha küçüktür.

::: figure fig:refl-modulus {fig=n7-refl-modulus width=0.8}
Düzlemde $\ell^p$'nin, @alg:refl-modulus algoritmasıyla $p = 1.5$, $2$, $3$ ve $4$ için hesaplanan $\delta_X(\varepsilon)$ dışbükeylik modülü. Her eğri $\varepsilon = 0$'da $0$ ve $\varepsilon = 2$'de $1$'dir.
:::

## Milman-Pettis teoremi

Düzgün dışbükey bir uzayda, birim yuvarın, normu $1$ olan bir fonksiyonelin $1$'e yakın olduğu iki vektörü birbirine yakındır. Orta noktalarının normu $1$'e yakındır, dolayısıyla orta nokta kürenin çok altında değildir ve @def:refl-modulus aralarındaki uzaklığı sınırlar.

::: theorem thm:refl-milman-pettis (Düzgün dışbükey uzaylar refleksiftir)
Her düzgün dışbükey Banach uzayı refleksiftir.
:::

::: lean thm:refl-milman-pettis
:::

Bu, **Milman-Pettis teoremi**dir (Milman-Pettis theorem) [@milman1938; @pettis1939]. Aşağıdaki ispat [@brezis2011, Kısım 3.7] kaynağını izler.

::: proof
$X$ düzgün dışbükey olsun ve $\lVert \Phi \rVert = 1$ olmak üzere $\Phi \in X^{**}$ olsun. $J(X)$, $X^{**}$ içinde kapalı olduğundan (@prop:hahn-bidual-isometry), her $\varepsilon \in (0, 2]$ için $\lVert \Phi - J x_0 \rVert \le 2 \varepsilon$ olan bir $x_0 \in X$ bulmak yeter.

$\delta = \delta_X(\varepsilon) > 0$ olsun. $\lVert f_0 \rVert = 1$ ve $\Phi(f_0) > 1 - \delta$ olan bir $f_0 \in X^*$, sonra da $\Phi(f_0) > (1 + \eta)(1 - \delta)$ olan bir $\eta \in (0, 1)$ seçin. $\lVert x \rVert, \lVert y \rVert \le 1 + \eta$ ve $f_0(x) = f_0(y) = \Phi(f_0)$ olmak üzere $x, y \in X$ olsun. O zaman $f_0 \big( (x + y)/2 \big) > (1 + \eta)(1 - \delta)$ olur, dolayısıyla şu geçerlidir:
$$ \Big\lVert \frac{x + y}{2(1 + \eta)} \Big\rVert > 1 - \delta . $$
$\delta$'nın tanımı gereğince, birim yuvarın $x/(1 + \eta)$ ve $y/(1 + \eta)$ vektörleri arasındaki uzaklık $< \varepsilon$'dur. Demek ki $\lVert x - y \rVert < (1 + \eta) \varepsilon \le 2 \varepsilon$ olur.

$f_0$ ile @eq:refl-helly-bidual gereğince, $\lVert x_0 \rVert \le 1 + \eta$ ve $f_0(x_0) = \Phi(f_0)$ olan bir $x_0$ vardır. Şimdi $f \in X^*$ olsun. $f_0$ ve $f$ ile @eq:refl-helly-bidual gereğince, $\lVert x_f \rVert \le 1 + \eta$, $f_0(x_f) = \Phi(f_0)$ ve $f(x_f) = \Phi(f)$ olan bir $x_f$ vardır. O zaman $\lVert x_f - x_0 \rVert < 2 \varepsilon$ olur ve şu geçerlidir:
$$ |\Phi(f) - f(x_0)| = |f(x_f - x_0)| \le 2 \varepsilon \lVert f \rVert . $$
Demek ki $\lVert \Phi - J x_0 \rVert \le 2 \varepsilon$ olur.
:::

$x_0$ vektörü $f$'ye bağlı değildir. Düzgün dışbükeylik burada devreye girer: $f_0$'da $\Phi$ ile çakışan bütün vektörler birbirine yakındır.

Clarkson teoremi (@prop:bsp-clarkson) gereğince $L^p(\mu)$, $1 < p < \infty$ için düzgün dışbükeydir. Demek ki Milman-Pettis teoremi $L^p(\mu)$'nin refleksif olduğunu, @thm:refl-lp-dual olmadan, yeniden ispatlar. Her Hilbert uzayı düzgün dışbükeydir, dolayısıyla o da refleksiftir. Karşıtı doğru değildir. $\lVert \cdot \rVert_\infty$ normlu düzlem refleksiftir ve düzgün dışbükey değildir.

::: check chk:refl-milman-pettis
1. $X = c_0$ olsun; $\Phi \in c_0^{**}$, @prop:refl-c0-bidual önermesindeki gibi $\mathbf{1} \in \ell^\infty$ ile verilsin ve $i = 1, \dots, n$ için $f_i = \varphi_{e_i}$ olsun. $\eta = 0$ ile @eq:refl-helly-bidual içindeki gibi bir $x$ vektörü bulun.
2. $\lVert \cdot \rVert_1$ normlu düzlem için $\delta_X(1)$ değerini bulun.
3. @thm:refl-milman-pettis teoreminin ispatı $X$'in tam olduğunu nerede kullanır?
:::
