---
title: "Özet"
source: content/N7-functional-analysis/07-weak-topologies/summary.md
source_hash: "c76305b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sonsuz boyutlu bir uzayda sınırlı bir dizinin normda yakınsayan bir alt dizisi olmak zorunda değildir. Ortonormal bir dizi, her sabit vektörle eşleştirildiğinde $0$'a yakınsar (@prop:wtop-orthonormal) ve $c_0$ içindeki birim vektörlerin toplamlarının eşleşmeleri ikinci dualin bir noktasına yakınsar (@sec:wtop-examples).
- Bir normlu uzayın zayıf topolojisi, dualinin başlangıç topolojisidir (@def:wtop-weak). Zayıf yakınsak diziler sınırlıdır (@prop:wtop-bounded). Sonlu boyutta zayıf topoloji ile norm topolojisi çakışır (@prop:wtop-finite-dim), sonsuz boyutta ise birim küre birim yuvarda zayıf yoğundur (@prop:wtop-sphere-dense).
- Dışbükey bir küme, ancak ve ancak normda kapalı ise zayıf kapalıdır ve bir zayıf limit, dışbükey bileşimlerin normda bir limitidir (@thm:wtop-mazur). Sürekli dışbükey fonksiyonlar zayıf alttan yarı süreklidir ve bir zayıf limit norm kaybedebilir (@cor:wtop-lower-semicontinuous).
- $X^*$'ın zayıf-yıldız topolojisi $X$ üzerindeki noktasal yakınsama topolojisidir (@def:wtop-weak-star). $C(K)^*$ üzerinde bu, sürekli fonksiyonların integrallerinin yakınsamasıdır ve $t \mapsto \delta_t$ dönüşümü görüntüsü üzerine bir homeomorfizmadır (@prop:wtop-dirac). Kutupsal kümeler zayıf-yıldız kapalı ve dışbükeydir (@def:wtop-polar).
- Bir dual uzayın kapalı birim yuvarı, kompakt aralıkların bir çarpımının kapalı bir alt kümesi olduğundan zayıf-yıldız kompakttır (@thm:wtop-alaoglu). Ayrılabilir bir uzay için yuvar metriklenebilirdir ve sınırlı dizilerin zayıf-yıldız yakınsak alt dizileri vardır (@prop:wtop-sequential). Kompakt bir metrik uzayın her sürekli dönüşümünün değişmez bir olasılık ölçüsü vardır (@prop:wtop-invariant-measure) ve @alg:wtop-empirical bir dönmenin ampirik ölçülerini hesaplar.
- $X$'in yuvarı $X^{**}$'ın yuvarında zayıf-yıldız yoğundur (@thm:wtop-goldstine). Bir Banach uzayı, ancak ve ancak kapalı birim yuvarı zayıf kompakt ise refleksiftir ve o zaman her sınırlı dizinin zayıf yakınsak bir alt dizisi vardır (@thm:wtop-reflexive-ball). Sonsuzda büyüyen sürekli dışbükey bir fonksiyonun, refleksif bir uzayın kapalı dışbükey bir kümesi üzerinde bir minimumu vardır (@prop:wtop-direct-method).
- Zayıf ya da zayıf-yıldız topolojisinde kompakt dışbükey bir küme, uç noktalarının kapalı dışbükey örtüsüdür (@thm:wtop-krein-milman). $C(K)$'nin dual yuvarının uç noktaları $\pm \delta_t$'dir (@prop:wtop-extreme-ck). $c_0$'ın ve $L^1[0, 1]$'in yuvarlarının hiçbir uç noktası yoktur, dolayısıyla bu uzaylar dual uzaylara izometrik değildir (@prop:wtop-c0-not-dual). Bir cebir üzerinde sıfır olan ölçülerin bir uç noktası, Stone-Weierstrass teoremini verir (@thm:wtop-de-branges).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\overline{B}_X$ | bir $X$ normlu uzayının kapalı birim yuvarı | @sec:weak-topologies |
| $x_n \rightharpoonup x$ | $x_n$, $x$'e zayıf yakınsar | @sec:wtop-weak |
| $\overline{\operatorname{conv}} A$ | $A$'nın kapalı dışbükey örtüsü | @sec:wtop-mazur |
| $\delta_t$ | $t$'deki Dirac ölçüsü, $C(K)$ üzerindeki $u \mapsto u(t)$ fonksiyoneli | @sec:wtop-weak-star |
| $^\circ$ | bir $A$ kümesinin $X^*$ içindeki $A^\circ$ kutupsal kümesi | @sec:wtop-weak-star |
| $\operatorname{ext} A$ | dışbükey bir $A$ kümesinin uç noktalarının kümesi | @sec:wtop-krein-milman |
