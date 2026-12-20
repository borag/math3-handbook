---
title: Özet
source: content/F2-logic/07-first-order-completeness/summary.md
source_hash: "53e5b144"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Gödel'in tamlık teoremi, $T \models \varphi$ ise $T \vdash \varphi$ olduğunu söyler (@thm:henk-completeness). Bu teorem, model varlığı teoremine denktir: her tutarlı teorinin bir modeli vardır (@thm:henk-model-existence). Sağlamlıkla birlikte $\vdash$ ve $\models$ aynı bağıntıdır (@cor:henk-strong-completeness).
- İspat dört adımdan oluşur (@fig:henk-plan): tanıklar, maksimal tutarlı bir teori, terim modeli ve doğruluk lemması.
- Her $\exists x \, \varphi$ cümlesine yeni bir $c$ sabiti ve $\exists x \, \varphi \to \varphi[c/x]$ tanık aksiyomu verilir. Bu işlem $\mathcal{L} \subseteq \mathcal{L}_1 \subseteq \mathcal{L}_2 \subseteq \cdots$ aşamalarında yapılır (@def:henk-witness). Yeni bir sabit değişken gibi davranır (@lem:henk-new-constant). Bu yüzden tanık aksiyomları bir teoriyi tutarlı tutar ve $\mathcal{L}$ dilinde yeni hiçbir cümleyi ispatlamaz (@thm:henk-witness-conservative).
- Bölüm 4'teki Lindenbaum lemması, $\mathcal{L}^{+}$ dilinin cümlelerinin bir listesine uygulandığında maksimal tutarlı bir $T^{*}$ Henkin teorisi verir (@thm:henk-lindenbaum). Bu teori $\exists x \, \varphi$ cümlesini ancak ve ancak bir $\varphi[t/x]$ örneğini içeriyorsa içerir (@prop:henk-maximal-properties).
- Terim modelinin elemanları, ispatlanabilir eşitlik modülünde kapalı terimlerdir (@def:henk-term-model). Eşitlik kuralları modeli iyi tanımlı yapar; model bir atomik cümleyi ancak ve ancak teori onu türetiyorsa doğru yapar (@prop:henk-well-defined).
- Doğruluk lemması, $T^{*}$ teorisinin terim modelinin tam olarak $T^{*}$ içindeki cümleleri sağladığını söyler (@thm:henk-truth-lemma). Lemma, bağlaçların ve niceleyicilerin sayısı üzerinde tümevarımla ispatlanır. $\exists$ durumunda tanıklar kullanılır.
- Sayılabilir bir dildeki tutarlı bir teorinin sayılabilir bir modeli vardır (@cor:henk-countable-model). Zorn lemması ile teorem her büyüklükteki diller için doğrudur (@prop:henk-any-language).
- Kongrüans kapanışı, sonlu bir kapalı denklem kümesinin hangi kapalı denklemleri türettiğini birleştir-bul (union-find) yapısıyla hesaplar (@alg:henk-congruence-closure, @prop:henk-closure-correct).
- Bir program geçerli cümleleri listeleyebilir (@prop:henk-listable), ama hiçbir program geçerliliğe karar veremez (@thm:henk-church). Tamlık mantıkla ilgilidir. Bölüm 11'deki eksiklik ise teorilerle ilgilidir.
