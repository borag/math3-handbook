---
title: Özet
source: content/N3-real-analysis/05-continuous-maps/summary.md
source_hash: "6f1b58cd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Metrik uzaylar arasındaki bir $f \colon X \to Y$ dönüşümü, her $\varepsilon > 0$ için, $d(x', x) < \delta$ olduğunda her zaman $d(f(x'), f(x)) < \varepsilon$ olacak biçimde bir $\delta > 0$ varsa $x$ noktasında süreklidir (@def:mcont-continuous). Bu koşul ancak ve ancak $f$ dönüşümü $x$'e yakınsayan her diziyi $f(x)$'e yakınsayan bir diziye götürüyorsa sağlanır (@prop:mcont-sequential). Sürekli dönüşümlerin bileşkeleri süreklidir (@prop:mcont-composition). Bir noktadan olan uzaklık, koordinatlar ve $d_\infty$ ile $C[a, b]$ uzayında bir noktada değerlendirme sürekli dönüşümlerdir. Değerlendirme $d_1$ için sürekli değildir (@ex:mcont-evaluation).
- Bir dönüşüm ancak ve ancak her açık kümenin ters görüntüsü açık ise süreklidir; aynı biçimde ancak ve ancak her kapalı kümenin ters görüntüsü kapalı ise süreklidir (@thm:mcont-open-preimage). Bu yüzden sürekli fonksiyonların düzey kümeleri kapalıdır ve süreklilik yalnızca açık kümelere bağlıdır (@cor:mcont-equivalent-metrics).
- Homeomorfizma, tersi de sürekli olan sürekli bir birebir örten dönüşümdür (@def:mcont-homeomorphism). $(-1, 1)$ aralığı $\mathbb{R}$ ile homeomorftur (@ex:mcont-line-homeomorphism). $[0, 2\pi)$ aralığını çembere gönderen $t \mapsto (\cos t, \sin t)$ dönüşümü, tersi sürekli olmayan sürekli bir birebir örten dönüşümdür (@ex:mcont-circle-bijection). Homeomorfizmalar yakınsamayı, açık, kapalı ve yoğun kümeleri, yalıtılmış noktaları, ayrılabilirliği ve kompaktlığı korur (@prop:mcont-topological). Tamlığı ya da sınırlılığı korumaları gerekmez.
- Sürekli bir dönüşüm kompakt kümeleri kompakt kümelere götürür (@thm:mcont-compact-image). Bu yüzden boş olmayan kompakt bir uzay üzerinde sürekli bir gerçek fonksiyonun en büyük ve en küçük değeri vardır (@thm:mcont-extreme-value). Her nokta için, boş olmayan kompakt bir kümenin o noktaya en yakın bir noktası vardır (@cor:mcont-nearest-point). Kompakt bir uzaydan bir metrik uzay üzerine sürekli bir birebir örten dönüşüm homeomorfizmadır (@thm:mcont-compact-bijection).
- Her $\varepsilon$ için bütün noktalarda işe yarayan ortak bir $\delta$ varsa dönüşüm düzgün süreklidir (@def:mcont-uniformly-continuous). Kompakt bir uzay üzerindeki her sürekli dönüşüm bu özelliğe sahiptir (@thm:mcont-heine-cantor). Lipschitz dönüşümleri (@def:mcont-lipschitz) ve Hölder sürekli dönüşümler (@def:mcont-holder) düzgün süreklidir. $x^\alpha$ fonksiyonu $[0, \infty)$ üzerinde $\alpha$ üssüyle Hölder süreklidir (@ex:mcont-powers).
- $\omega_f(\delta)$ süreklilik modülü, uzunluğu en çok $\delta$ olan bir adımda $f$'nin en büyük değişimidir (@def:mcont-modulus). Dönüşüm ancak ve ancak $\omega_f(\delta) \to 0$ ise düzgün süreklidir, ancak ve ancak $\omega_f(\delta) \le C\delta^\alpha$ ise Hölder süreklidir (@prop:mcont-modulus). $[0, 1]$ üzerinde $\sqrt{x}$ için modül $\sqrt{\delta}$'dır (@ex:mcont-sqrt-modulus). @alg:mcont-modulus algoritmasındaki kayan pencere, örneklenmiş verinin modülünü doğrusal zamanda hesaplar.
- Ayrık ve boş olmayan $A$ ve $B$ kapalı kümeleri için $d(x, A)/(d(x, A) + d(x, B))$ fonksiyonu süreklidir; değeri yalnızca $A$'nın noktalarında $0$, yalnızca $B$'nin noktalarında $1$'dir (@prop:mcont-urysohn). Bu yüzden her kapalı küme, sürekli bir fonksiyonun sıfır kümesidir ve ayrık kapalı kümeler ayrık açık kümelerin içinde yer alır (@cor:mcont-closed-sets).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\omega_f(\delta)$ | $f$'nin süreklilik modülü; $d(x, y) \le \delta$ olduğunda $d(f(x), f(y))$ değerlerinin supremumu | @sec:mcont-uniform |
