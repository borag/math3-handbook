---
title: Özet
source: content/G9-differential-topology/11-immersions-h-principle/summary.md
source_hash: "deac534c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Düzenli homotopi, daldırmalar üzerinden giden bir pürüzsüz homotopidir. Biçimsel daldırma, teğet uzayların birebir doğrusal dönüşümleriyle birlikte verilen bir dönüşümdür; bu doğrusal dönüşümlerin onun diferansiyelleri olması gerekmez (@def:hpri-regular-homotopy, @def:hpri-formal-immersion).
- Düzlemdeki iki regüler kapalı eğri, ancak ve ancak dönme sayıları aynı ise düzenli homotoptur (@thm:hpri-whitney-graustein). $n \geq 3$ olmak üzere $\mathbb{R}^n$ içinde bunların hepsi düzenli homotoptur ($n = 3$ için @prop:hpri-space-curves, bütün $n$ için @exr:hpri-space-classes).
- Birinci mertebeden bir bağıntı, jetlerden oluşan bir kümedir. Her biçimsel çözüm bir çözüme deforme edilebiliyorsa bağıntı h-ilkesini sağlar (@def:hpri-relation, @def:hpri-h-principle).
- $g$, bağlantılı bir açık kümenin dışbükey örtüsünün bir iç noktasıysa, bu kümedeki pürüzsüz bir ilmeğin ortalamasıdır. İlmekler parametrelere pürüzsüz biçimde bağlı olabilir ve başlangıcın $g$ olduğu yerde sabit kalabilir (@lem:hpri-loop).
- Bir oluklama, bir dönüşümü $O(1/N)$ kadar değiştirir. Bir yöndeki türev bir ilmeğin değeri olur, öteki türevler ise $O(1/N)$ kadar değişir (@prop:hpri-corrugation).
- Açık bir bol bağıntı h-ilkesini sağlar; bu, uzaklık bakımından ilk dönüşümün yakınında, parametrelerle ve kapalı bir kümenin yakınında sabit tutulan değerlerle de geçerlidir (@def:hpri-ample, @thm:hpri-ample).
- $m < n$ için $M$'nin $N$ içine daldırmaları, düzenli homotopi farkıyla, birebir demet homomorfizmalarının homotopi sınıflarıyla sınıflandırılır (@prop:hpri-immersions-ample, @thm:hpri-smale-hirsch).
- $S^2$'nin $\mathbb{R}^3$ içine bütün daldırmaları düzenli homotoptur, bu yüzden kürenin içi dışına çevrilebilir (@cor:hpri-smale-sphere, @thm:hpri-eversion). $\mathbb{R}^{n+1}$ içindeki $S^n$ küresinin içi yalnızca $n = 0, 2, 6$ için dışına çevrilebilir (@thm:hpri-which-spheres).
- Açık manifoldlar üzerinde h-ilkesi, birçok bağıntı için bolluk olmadan da geçerlidir (@thm:hpri-open-manifolds). $C^1$ sınıfından izometrik gömmeler de esnektir (@thm:hpri-nash-kuiper).
- Kürenin içini dışına çevirmenin formüllerle verilen bir yolu vardır ve aralık aritmetiği, bir aşamada kırışık olmadığını ispatlar (@prop:hpri-explicit, @lem:hpri-clear, @alg:hpri-crease-test).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{tn}(c)$ | $c$ regüler kapalı eğrisinin dönme sayısı | @sec:hpri-regular |
| $\mathcal{R}$ | birinci mertebeden bir bağıntı, 1-jetler manifoldunun bir alt kümesi | @sec:hpri-relations |
| $\operatorname{conv} S$ | $S$ kümesinin dışbükey örtüsü | @sec:hpri-loops |
| $\overline{\gamma}$ | $\gamma$ ilmeğinin bir periyot üzerindeki ortalaması | @sec:hpri-loops |
