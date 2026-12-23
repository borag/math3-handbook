---
title: "Özet"
source: content/G13-schemes/01-locally-ringed-spaces/summary.md
source_hash: "c4b0231c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir doğru $y = x^2$ parabolünü, $k$ üzerindeki boyutu $2$ olan bir halkada keser. Bir teğet doğru $k[x]/(x^2)$'yi verir; orada $0$ olmayan bir fonksiyonun yalnızca $0$ değeri olabilir (@ex:lrs-parabola, @pit:lrs-values).
- Sonlu kesişimler altında kapalı bir taban üzerindeki bir demet, sapları aynı olan yalnız bir demete genişler. Morfizmalar da genişler (@thm:lrs-basis).
- Bir açık örtünün kümeleri üzerindeki demetler, ortak kısımlardaki izomorfizmalar koçevrim koşulunu sağladığında yapışır (@thm:lrs-glue-sheaves). Bir örtünün her kümesi üzerinde izomorf olan iki demet izomorf olmak zorunda değildir (@ex:lrs-twisted).
- Bir kesitin desteği kapalıdır (@prop:lrs-support).
- $f^{-1}\mathcal{G}$'nin $x$'teki sapı $\mathcal{G}_{f(x)}$'tir, dolayısıyla $f^{-1}$ iki yandan tamdır. $f_\ast$ direkt görüntüsü soldan tamdır ve kapalı bir alt kümenin içermesi için iki yandan tamdır (@prop:lrs-exact).
- Bir yerel halkalı uzay, sapları yerel halkalar olan bir halka demetini taşıyan bir uzaydır. Bir morfizma, $f(x)$'teki değeri $0$ olan bir fonksiyonu, $x$'teki değeri $0$ olan bir fonksiyona geri çeker (@prop:lrs-vanish).
- Yerel halkalı uzaylar ve morfizmaları açık kümeler boyunca yapışır (@thm:lrs-glue-spaces, @prop:lrs-glue-morphisms).
- $X_f$ kümesi, üzerinde $f$'nin bir tersi olan en büyük açık kümedir (@prop:lrs-invertible).
- $\Gamma(X, \mathcal{O}_X)$'in idempotentleri, $X$'in hem açık hem kapalı alt kümelerine karşılık gelir (@prop:lrs-idempotents).
- Sonlu bir uzay üzerinde, bir açık küme üzerindeki kesitler bir matrisin çekirdeğidir (@alg:lrs-sections).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $k[\varepsilon]$ | $\varepsilon$, $x$'in sınıfı olmak üzere $k[x]/(x^2)$ halkası | @sec:lrs-opening |
| $\Gamma(U, \mathcal{F})$ | $\mathcal{F}$'nin $U$ üzerindeki kesitleri | @sec:lrs-basis |
| $s_x$ | $s$ kesitinin $x$'teki filizi | @sec:lrs-basis |
| $\{s, \eta\}$ | bir $s$ kapalı noktası ve bir $\eta$ açık noktası olan uzay | @sec:lrs-basis |
| $\varphi_{ij}$ | $i$ parçasından $j$ parçasına bir izomorfizma | @sec:lrs-gluing |
| $\mathcal{T}$ | $\underline{\mathbb{Z}}$'nin bir çember üzerindeki burulmuş biçimi | @sec:lrs-gluing |
| $\operatorname{supp} s$ | $s$'nin desteği | @sec:lrs-gluing |
| $\mathcal{O}_X$, $\mathcal{O}_{X,x}$ | yapı demeti ve $x$'teki sapı | @sec:lrs-ringed |
| $f^\flat$, $f^\flat_x$ | bir $f$ morfizmasının geri çekmesi ve saplar üzerindeki dönüşümü | @sec:lrs-ringed |
| $\mathcal{C}_X$ | sürekli gerçek fonksiyonların demeti | @sec:lrs-ringed |
| $\mathfrak{m}_x$, $\kappa(x)$ | $\mathcal{O}_{X,x}$'in maksimal ideali ve $h(x)$ değerlerini barındıran kalan sınıfı cismi | @sec:lrs-local |
| $X_f$ | $f(x) \ne 0$ olan $x$ noktalarının açık kümesi | @sec:lrs-values |
| $U_x$ | sonlu bir uzayda $x$ çevresindeki en küçük açık küme | @sec:lrs-computing |
| $r_{xy}$ | $U_x$'ten $U_y$'ye kısıtlamanın matrisi | @sec:lrs-computing |
