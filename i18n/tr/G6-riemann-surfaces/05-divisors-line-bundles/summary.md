---
title: "Özet"
source: content/G6-riemann-surfaces/05-divisors-line-bundles/summary.md
source_hash: "e1f56c12"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir bölen, noktaların tam sayı katsayılı sonlu bir toplamıdır ve derecesi katsayıların toplamıdır. Kompakt bir yüzey üzerinde sıfırdan farklı bir fonksiyonun böleninin derecesi $0$'dır ve bu bölen, fonksiyonu sabit bir çarpan farkıyla belirler (@def:divl-divisor, @def:divl-degree, @def:divl-principal, @thm:divl-principal-degree).
- İki bölen, bir fonksiyonun böleni kadar farklı iseler doğrusal denktir. Kanonik bölenler, derecesi $2g - 2$ olan tek bir sınıf oluşturur (@def:divl-linear-equivalence, @def:divl-canonical).
- $\mathbb{P}^1$ üzerinde bir bölen ancak ve ancak derecesi $0$ ise esastır. $\mathbb{C}/\Lambda$ üzerinde noktalarının toplamı da $0$ olmalıdır ve $\operatorname{Cl}^0(\mathbb{C}/\Lambda)$, $\mathbb{C}/\Lambda$'ya izomorftur (@prop:divl-sphere-classes, @prop:divl-torus-classes).
- $L(D)$, $\operatorname{div} f + D \geq 0$ olan $f$ fonksiyonlarının uzayıdır. $l(D)$ boyutu yalnızca $D$'nin sınıfına bağlıdır, $\deg D < 0$ için $0$'dır ve $\deg D \geq 0$ için en çok $\deg D + 1$'dir (@def:divl-space, @thm:divl-dimension-bound).
- $\deg D = d > 0$ için $l(D)$, küre üzerinde $d + 1$ ve bir simit üzerinde $d$'dir. $\deg h = 2g + 1$ olan $y^2 = h(x)$ üzerinde, $j \leq 1$ ve $2i + (2g + 1) j \leq n$ olan $x^i y^j$'ler $L(n \infty)$'un bir tabanını oluşturur (@prop:divl-sphere-spaces, @prop:divl-torus-spaces, @prop:divl-hyperelliptic-basis, @alg:divl-basis, @alg:divl-divisor).
- $O(D)$ doğru demetinin geçiş fonksiyonları, yerel denklemlerin $f_i/f_j$ oranlarıdır. Holomorf kesitleri $L(D)$'dir ve $O(D) \cong O(E)$ ancak ve ancak $D \sim E$ ise sağlanır (@def:divl-line-bundle, @def:divl-bundle-of-divisor, @thm:divl-bundle-divisor).
- Kompakt bir yüzey üzerindeki her holomorf doğru demetinin sıfırdan farklı meromorf bir kesiti vardır, dolayısıyla bu demet bir $O(D)$'dir. Bu, ispatsız ifade edilmiştir (@thm:divl-meromorphic-section).
- $K_X$'in kesitleri diferansiyellerdir. $\mathbb{P}^1$ üzerinde totolojik demet $O(-1)$, kanonik demet $O(-2)$'dir (@prop:divl-canonical-bundle, @ex:divl-tautological, @ex:divl-canonical-sphere).
- Sıfırdan farklı meromorf bir kesiti olan bir doğru demetinin derecesi, her $h$ Hermitsel metriği için $\frac{i}{2 \pi} \int_X \bar{\partial} \partial \log h$'dir. Fubini-Study metriği $\deg O(1) = 1$ verir (@def:divl-bundle-degree, @thm:divl-degree-curvature, @prop:divl-fubini-study).
- $L(D)$'nin $l(D) = n + 1 \geq 1$ olan bir tabanı, $\mathbb{P}^n$'ye giden holomorf bir $\varphi_D$ dönüşümü verir. $|D|$ taban noktasız ise hiperdüzlemler $|D|$'deki bölenlere geri çekilir. Bir simit üzerinde $|3 [0]|$, pürüzsüz bir kübik olarak bir gömme verir (@def:divl-linear-system, @thm:divl-linear-system-map, @prop:divl-torus-cubic).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{Div}(X)$ | $X$ üzerindeki bölenlerin grubu | @sec:divl-divisors |
| $\deg(D)$ | $D$ böleninin derecesi, $\deg D$ olarak da yazılır; $\deg L$, bir $L$ doğru demetinin derecesidir | @sec:divl-divisors |
| $D \ge E$ | $D - E$ böleninin negatif katsayısı yoktur | @sec:divl-divisors |
| $\operatorname{div} f$ | bir fonksiyonun, bir diferansiyelin ya da bir doğru demetinin bir kesitinin böleni | @sec:divl-divisors |
| $D \sim E$ | $D$ ve $E$ doğrusal denktir | @sec:divl-divisors |
| $\operatorname{Cl}(X)$ | bölen sınıfları grubu; $\operatorname{Cl}^0(X)$, derecesi $0$ olan kısımdır | @sec:divl-divisors |
| $K$ | bir kanonik bölen | @sec:divl-divisors |
| $S(D)$ | $\mathbb{C}/\Lambda$ üzerindeki bir bölenin noktalarının toplamı | @sec:divl-divisors |
| $L(D)$, $l(D)$ | $\operatorname{div} f + D \geq 0$ olan $f$ fonksiyonlarının uzayı ve boyutu | @sec:divl-spaces |
| $O(D)$ | $D$'nin doğru demeti; $\mathbb{P}^1$ üzerinde $O(n) = O(n \infty)$ | @sec:divl-bundles |
| $K_X$ | $X$'in kanonik demeti | @sec:divl-bundles |
| $\Theta$ | bir Hermitsel metriğin $\bar{\partial} \partial \log h_i$ eğriliği | @sec:divl-degree |
| $\lvert D \rvert$ | $D$'nin tam doğrusal sistemi | @sec:divl-linear-systems |
| $\varphi_D$ | $L(D)$'nin bir tabanının verdiği, projektif uzaya giden dönüşüm | @sec:divl-linear-systems |
