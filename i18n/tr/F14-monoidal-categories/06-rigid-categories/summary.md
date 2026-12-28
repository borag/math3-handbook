---
title: Özet
source: content/F14-monoidal-categories/06-rigid-categories/summary.md
source_hash: "07ef37a3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $X$'in bir $X^*$ sol duali, zikzak denklemlerini sağlayan iki dönüşle verilir. Tam olarak bir uyumlu izomorfizma farkıyla tektir (@prop:rgpv-dual-unique) ve $- \otimes X^*$'ı $- \otimes X$'in sağ eşleniği yapar (@thm:rgpv-dual-adjunction).
- Her $f \colon X \to Y$ morfizmasının, $(gf)^* = f^* g^*$ olmak üzere, bir $f^* \colon Y^* \to X^*$ eşi vardır (@prop:rgpv-mates).
- Değişmeli bir halka üzerindeki bir modülün ancak ve ancak sonlu üreteçli ve projektif ise bir duali vardır (@thm:rgpv-dualizable-modules). Bağıntılarda her küme kendisinin dualidir (@prop:rgpv-sets-relations).
- Güçlü monoidal funktörler arasındaki bir monoidal doğal dönüşüm, duali olan her nesne üzerinde tersinirdir (@thm:rgpv-transformation-iso).
- $\otimes$'i toplamsal olan bir rijit Abel kategorisinde tensör çarpımı iki yandan tamdır (@prop:rgpv-exact). $\operatorname{End}(I)$ bir cisimse $I$ basittir (@prop:rgpv-unit-simple).
- Morfizma uzayları sonlu boyutlu olan ve bir projektif üreteci bulunan, $K$-doğrusal bir Abel kategorisi bir modül kategorisidir (@lem:rgpv-generator).
- Işınlama, düzeltmesi olan bir zikzak denklemidir (@prop:rgpv-teleportation).
- Bir kompakt kapalı kategorinin kanonik bir izi vardır (@thm:rgpv-symmetric-pivotal). İzler $\operatorname{tr}(gf) = \operatorname{tr}(fg)$ eşitliğini, bir küresel kategoride ayrıca $\operatorname{tr}(f \otimes g) = \operatorname{tr}(f) \operatorname{tr}(g)$ eşitliğini sağlar (@prop:rgpv-trace-rules).
- Temperley-Lieb cebirinin boyutu $C_n$'dir ve üç tür bağıntısı vardır (@thm:rgpv-temperley-lieb). $\delta = -A^2 - A^{-2}$ için $A + A^{-1} e_i$ elemanları örgü bağıntılarını sağlar (@prop:rgpv-bracket).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $X^*$, ${}^*X$ | $X$'in sol ve sağ duali | @sec:rgpv-duals |
| $\operatorname{ev}_X$, $\operatorname{coev}_X$ | değerlendirme ve kodeğerlendirme | @sec:rgpv-duals |
| $f^*$ | $f$'nin eşi | @sec:rgpv-duals |
| $a_X$ | bir pivotal yapının $X \to X^{**}$ bileşeni | @sec:rgpv-trace |
| $\widetilde{\operatorname{ev}}_X$, $\widetilde{\operatorname{coev}}_X$ | öbür yöndeki dönüşler | @sec:rgpv-trace |
| $\operatorname{tr}_r$, $\operatorname{tr}_l$, $\operatorname{tr} f$ | sağ iz, sol iz, iz | @sec:rgpv-trace |
| $\dim_r$, $\dim_l$, $\dim X$ | bir nesnenin boyutları | @sec:rgpv-trace |
| $\mathsf{TL}(\delta)$, $\mathrm{TL}_n(\delta)$ | Temperley-Lieb kategorisi ve cebiri | @sec:rgpv-temperley-lieb |
| $e_i$, $b_j$ | $i$ ve $i + 1$'de yayları olan eşleme, $e_{n-1} e_{n-2} \cdots e_j$ çarpımı | @sec:rgpv-temperley-lieb |
