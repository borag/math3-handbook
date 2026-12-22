---
title: Özet
source: content/F3-set-theory/07-axiom-of-choice/summary.md
source_hash: "1aacd616"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Boş olmayan kümelerden oluşan bir $\mathcal{F}$ kümesi için bir seçim fonksiyonu, her $X \in \mathcal{F}$ için bir $f(X) \in X$ elemanı seçer (@def:cho-choice-function). ZF üzerinde seçim aksiyomu; boş olmayan kümelerin çarpımının boş olmamasına, her örten fonksiyon için bir sağ tersin varlığına ve ayrık her ailenin bir transversaline denktir (@prop:cho-forms).
- Seçimle her kümenin bir iyi sıralaması vardır (@thm:cho-well-ordering). İspat, kümeyi kalan elemanlara bir seçim fonksiyonu uygulayan sonlu ötesi bir özyinelemeyle sıralar ve Hartogs teoremi bu işlemi durdurur. Böylece her kümenin bir kardinali vardır (@cor:cho-cardinal).
- Zincir, üzerinde sıralamanın tam olduğu bir alt kümedir (@def:cho-chain). Zorn lemması: bir kısmi sıralamanın her zincirinin bir üst sınırı varsa bir maksimal eleman vardır (@thm:cho-zorn). İspat, kesin üst sınırlarla tırmanır ve Hartogs teoremiyle durur. Sonlu kısmi sıralı kümelerde @alg:cho-maximal-chain, seçim kullanmadan bir maksimal zincir bulur.
- Herhangi iki kümenin karşılaştırılabilirliği iyi sıralamalar verir (@prop:cho-comparability). Seçim, iyi sıralama teoremi, Zorn lemması ve karşılaştırılabilirlik ZF üzerinde denktir (@thm:cho-equivalence).
- Her kısmi sıralamanın bir doğrusal genişlemesi vardır (@thm:cho-szpilrajn). @alg:cho-linear-extension sonlu bir kısmi sıralı küme için bir tane kurar. Bir ailenin sonlu karakter taşıması, bir kümenin ancak ve ancak bütün sonlu alt kümeleri ailedeyse ailede olması demektir (@def:cho-finite-character). Tukey lemması ve Hausdorff maksimallik ilkesi Zorn lemmasından çıkar (@prop:cho-tukey, @prop:cho-hausdorff) ve maksimal bağımsız kümeleri ile vektör uzaylarının tabanlarını verir.
- Sayılabilir seçim ve bağımlı seçim daha zayıf aksiyomlardır (@def:cho-countable-choice, @def:cho-dependent-choice). Sayılabilir seçim, sayılabilir kümelerin sayılabilir bir birleşiminin sayılabilir olduğunu ispatlar (@prop:cho-countable-union). Bağımlı seçim, sonsuz azalan dizisi olmayan bir bağıntının iyi temelli olduğunu ispatlar (@prop:cho-descending).
- ZF tutarlıysa ZF seçimi ne ispatlar ne de çürütür (Gödel, Cohen). Seçimle bir top, sonlu sayıda parçaya kesilip bu parçalardan iki top yapılabilir (Banach ve Tarski).
- Mathlib'de seçim, mantığın `Classical.choice` aksiyomudur. Bu bölümün sonuçlarını `zorn_le`, `zorn_subset`, `WellOrderingRel`, `Function.Embedding.total` ve `extend_partialOrder` ifade eder.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathsf{CC}$ | sayılabilir seçim aksiyomu | @sec:cho-weak-forms |
| $\mathsf{DC}$ | bağımlı seçim aksiyomu | @sec:cho-weak-forms |
