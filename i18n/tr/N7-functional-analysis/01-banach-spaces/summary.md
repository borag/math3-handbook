---
title: Özet
source: content/N7-functional-analysis/01-banach-spaces/summary.md
source_hash: "239c7566"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- İlk uzaylar, sup normlu $C[0, 1]$, $1 \le p \le \infty$ için $\ell^p$ dizi uzayları ve $\ell^\infty$ uzayının $c$, $c_0$ ve $c_{00}$ alt uzaylarıdır (@sec:bsp-examples). $p < q$ için $\ell^p \subseteq \ell^q$ olur ve her kapsama kesindir (@ex:bsp-inclusions). Sonlu bir dizinin $\ell^p$ normu, dizi en büyük terimine göre ölçeklendikten sonra hesaplanır (@alg:bsp-pnorm).
- Bir normlu uzay ancak ve ancak her mutlak yakınsak seri yakınsak ise tamdır. Bu testle $\ell^p$ tamdır, $c_0$ ve $c$ ise $\ell^\infty$ içinde kapalıdır (@thm:bsp-ellp-complete). Her normlu uzayın bir tamlaması vardır ve bu tamlama, izometrik bir izomorfizma farkıyla tektir (@thm:bsp-completion). Sup normlu polinomların tamlaması $C[0, 1]$ uzayıdır.
- Sonlu boyutta bütün normlar denktir ve her doğrusal dönüşüm sınırlıdır. Sonsuz boyutta Riesz lemması gereğince birim yuvar kompakt değildir ve bir Banach uzayının sayılabilir bir Hamel tabanı yoktur (@sec:bsp-finite-dim).
- $x + M$ sınıfının bölüm normu, $x$ noktasının $M$ kapalı alt uzayına uzaklığıdır (@def:bsp-quotient-norm). $X$ bir Banach uzayı ise $X/M$ de bir Banach uzayıdır (@thm:bsp-quotient-banach). Sonlu koboyutlu kapalı bir alt uzay tümlenmiştir (@def:bsp-complemented, @prop:bsp-finite-codim). @alg:bsp-quotient, $\mathbb{R}^n$ içinde bir doğruya göre bölüm normunu bulur.
- Kesin dışbükey bir uzayda birim kürenin doğru parçası yoktur. Düzgün dışbükey bir uzayda birbirinden uzak iki noktanın orta noktası yuvarın iyice içinde kalır (@def:bsp-uniformly-convex). $\ell^1$, $\ell^\infty$, $c_0$, $C[0, 1]$ ve $L^1[0, 1]$ kesin dışbükey değildir (@prop:bsp-not-strictly-convex). Clarkson eşitsizlikleri gereğince $1 < p < \infty$ için $L^p$ düzgün dışbükeydir (@prop:bsp-clarkson). Düzgün dışbükey bir Banach uzayında her noktanın, kapalı bir dışbükey kümede tek bir en yakın noktası vardır (@thm:bsp-nearest-point).
- $p < \infty$ için $\ell^p$, $c_0$ ve $C[0, 1]$ ayrılabilirdir. $\ell^\infty$ ve $L^\infty[0, 1]$ ise ayrılabilir değildir (@prop:bsp-ellinfty-nonseparable). Faber-Schauder sisteminin şapkaları $C[0, 1]$ uzayının bir Schauder tabanını oluşturur. Katsayılar, dyadik noktalardaki değerlerden elde edilir (@thm:bsp-faber-schauder, @alg:bsp-faber). Schauder tabanı olan bir uzay ayrılabilirdir (@thm:bsp-basis-separable). Enflo uzayı bunun karşıtının doğru olmadığını gösterir.
- Normlu uzayların bir izomorfizması, her iki yönde sınırlı olan doğrusal bir birebir örten dönüşümdür (@def:bsp-isomorphism). $c$ ve $c_0$ uzayları izomorftur ama izometrik değildir: $c$ uzayının birim yuvarının bir uç noktası vardır, $c_0$ uzayının birim yuvarının ise yoktur (@prop:bsp-c-c0).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $c$ | yakınsak gerçek dizilerin uzayı, sup normuyla | @sec:bsp-examples |
| $c_0$ | 0'a yakınsayan gerçek dizilerin uzayı, sup normuyla | @sec:bsp-examples |
| $c_{00}$ | yalnızca sonlu sayıda terimi 0 olmayan gerçek dizilerin uzayı | @sec:bsp-examples |
| $X/M$ | bir normlu $X$ uzayının kapalı bir $M$ alt uzayına göre bölüm uzayı, bölüm normuyla | @sec:bsp-quotient |
| $L_n f$ | $(m/2^n, f(m/2^n))$ noktalarından geçen kırık doğru, $f$ fonksiyonunun $n$ düzeyindeki Faber-Schauder interpolantı | @sec:bsp-bases |
