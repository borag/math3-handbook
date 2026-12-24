---
title: "Özet"
source: content/N7-functional-analysis/06-lp-duals-reflexivity/summary.md
source_hash: "d7ea76bf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $1 < p < \infty$ için $L^p$ içindeki her $f \ne 0$'ın, $\lVert u_f \rVert_q = 1$ ve $\int f u_f = \lVert f \rVert_p$ olan bir $u_f \in L^q$ normlayan fonksiyonu vardır (@def:refl-norming). $\varphi_g(f) = \int f g$ fonksiyonelinin normu $\lVert g \rVert_q$'dur ve bu norma yalnızca $u_g$'de ulaşılır (@prop:refl-holder-norm). @alg:refl-norming bir basamak fonksiyonu için $u_f$'yi hesaplar.
- $1 < p < \infty$ ve her ölçü için $g \mapsto \varphi_g$ dönüşümü, $L^q$'dan $(L^p)^*$ üzerine bir izometrik izomorfizmadır (@thm:refl-lp-dual). İspat, sonlu bir ölçü için Radon-Nikodym teoremini kullanır, sonra $\sigma$-sonlu ve keyfî ölçülere geçer. Bir fonksiyonelin yoğunluğu $F(x) = \varphi(\mathbf{1}_{[0, x]})$ ile bulunabilir (@ex:refl-volterra-density).
- $\sigma$-sonlu bir ölçü için $L^1$'in duali $L^\infty$'dur (@thm:refl-l1-dual) ve $\sigma$-sonluluk olmadan bu bozulabilir (@ex:refl-infinite-atom). $L^\infty[0, 1]$'in duali $L^1[0, 1]$'den daha büyüktür: $0$ yakınındaki ortalamaların bir Banach limiti, hiçbir $h \in L^1$'in vermediği bir fonksiyoneldir (@prop:refl-linfty-dual). $L^\infty(\mu)$'nün duali $\operatorname{ba}(\mu)$, yani sınırlı toplamsal küme fonksiyonlarıdır (@thm:refl-ba).
- Bir normlu uzay, $J$ kanonik gömmesi $X^{**}$ üzerine örten olduğunda refleksiftir (@def:refl-reflexive). $1 < p < \infty$ iken $L^p$ ve $\ell^p$ uzayları refleksiftir (@prop:refl-ellp). $c_0$'ın ikinci duali $\ell^\infty$'dur (@prop:refl-c0-bidual). Ayrılabilir refleksif bir uzayın duali ayrılabilirdir (@lem:refl-separable), dolayısıyla $c_0$, $\ell^1$, $L^1[0, 1]$ ve $C[0, 1]$ refleksif değildir (@thm:refl-not-reflexive). James uzayı ikinci dualine izometriktir ve yine de refleksif değildir.
- Helly lemması, $X$'in, $X^{**}$'ın bir vektörüyle sonlu sayıda fonksiyonel üzerinde çakışan, hemen hemen aynı normlu vektörlerini bulur (@lem:refl-helly). $\delta_X(\varepsilon)$ dışbükeylik modülü, birim yuvarın ne kadar yuvarlak olduğunu ölçer (@def:refl-modulus) ve @alg:refl-modulus onu düzlemde $\ell^p$ için hesaplar. Her düzgün dışbükey Banach uzayı refleksiftir (@thm:refl-milman-pettis).
- Refleksif uzayların kapalı alt uzayları, onlara izomorf uzaylar ve onların bölüm uzayları refleksiftir (@thm:refl-subspace, @prop:refl-isomorphic, @cor:refl-quotient). Türevi $L^p$ içinde olan mutlak sürekli fonksiyonların $W^{1,p}$ uzayı $1 < p < \infty$ için refleksiftir, $p = 1$ için değildir (@ex:refl-sobolev). Bir Banach uzayı, ancak ve ancak duali refleksif ise refleksiftir (@thm:refl-dual-reflexive), dolayısıyla $\ell^\infty$ ve $L^\infty[0, 1]$ refleksif değildir.
- Refleksif bir uzayda her sınırlı fonksiyonelin normuna kapalı birim yuvarda ulaşılır (@prop:refl-attain) ve James karşıtını ispatladı. $C[0, 1]$ üzerinde $\int_0^{1/2} f - \int_{1/2}^1 f$ fonksiyonelinin normuna ulaşılmaz. $x_0$'ın $\ker \varphi$'ye uzaklığı $|\varphi(x_0)| / \lVert \varphi \rVert$'dir ve bu uzaklığa, ancak ve ancak $\varphi$'nin normuna ulaşılıyorsa ulaşılır (@prop:refl-no-nearest). @alg:refl-attain, $C[0, 1]$ üzerinde norma yaklaşan fonksiyonları hesaplar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $u_f$ | $L^p$ içindeki $f$'nin normlayan fonksiyonu, yani $\lvert f \rvert^{p - 1} \operatorname{sgn} f$ fonksiyonunun, $f$'nin normunun $p - 1$ kuvvetine bölünmüş hâli | @sec:refl-examples |
| $\varphi_g$ | $L^q$ içindeki bir $g$ fonksiyonu için, $L^p$ üzerinde $f \mapsto \int f g$ fonksiyoneli | @sec:refl-examples |
| $W^{1,p}$ | $[0, 1]$ üzerinde $f'$ türevi $L^p$ içinde olan mutlak sürekli $f$ fonksiyonlarının uzayı; normu, $f$'nin ve $f'$ türevinin $L^p$ içindeki normlarının toplamı | @sec:refl-properties |
| $\operatorname{ba}(\mu)$ | bir $\mu$ ölçüsünün sıfır kümelerinde sıfır olan sınırlı toplamsal küme fonksiyonlarının, toplam değişim normlu uzayı | @sec:refl-l1-dual |
| $\delta_X(\varepsilon)$ | bir $X$ normlu uzayının dışbükeylik modülü | @sec:refl-milman-pettis |
