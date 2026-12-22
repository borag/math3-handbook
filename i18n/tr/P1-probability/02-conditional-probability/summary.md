---
title: Özet
source: content/P1-probability/02-conditional-probability/summary.md
source_hash: "1738ca29"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\mathbb{P}(B) > 0$ olan bir $B$ olayı için, $B$ verildiğinde $A$'nın koşullu olasılığı $\mathbb{P}(A \mid B) = \mathbb{P}(A \cap B)/\mathbb{P}(B)$ ile tanımlanır (@def:conditional-probability). $A$'nın fonksiyonu olarak bu, $B$ üzerinde yaşayan yeni bir olasılık ölçüsüdür (@thm:conditional-is-probability).
- Çarpma kuralı, bir kesişimin olasılığını koşullu olasılıkların çarpımı olarak yazar (@prop:cp-multiplication-rule). Bu, ağaç şemasının kuralıdır.
- Sonlu ya da sayılabilir bir $B_1, B_2, \dots$ bölüntüsü için toplam olasılık kuralı $\mathbb{P}(A) = \sum_i \mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i)$ eşitliğini verir (@thm:total-probability). Bayes kuralı da $\mathbb{P}(A \mid B_j)$ değerini $\mathbb{P}(B_j \mid A)$ değerine çevirir (@thm:bayes).
- $\mathbb{P}(A \mid B)$ ve $\mathbb{P}(B \mid A)$ farklı soruları yanıtlar. Hata payı küçük bir test, hastalık nadir olduğunda yine de çoğunlukla yanlış alarm verebilir. 1000 kişilik sayımlar bunu görünür kılar.
- $\mathbb{P}(A \cap B) = \mathbb{P}(A) \, \mathbb{P}(B)$ olduğunda $A$ ve $B$ olayları bağımsızdır (@def:independent-events-general). Çarpım kuralı her sonlu alt aile için geçerliyse aile karşılıklı bağımsızdır (@def:mutually-independent). İkişerli bağımsızlık daha zayıftır (@prop:pairwise-not-mutual).
- Karşılıklı bağımsız olayların tümleyenleri de karşılıklı bağımsızdır (@prop:cp-independent-complements).
- Bir madenî paranın sonsuz sayıda bağımsız atışı için bir model vardır (@thm:cp-coin-tossing). Bu modelde ilk tura, 1 olasılıkla sonlu sayıda atıştan sonra gelir.
- Olayların üst limiti, $\limsup A_n = \bigcap_m \bigcup_{n \ge m} A_n$, $A_n$ olaylarından sonsuz tanesinun gerçekleştiği olaydır (@def:limsup-events).
- Borel ve Cantelli'nin birinci lemması: $\sum \mathbb{P}(A_n) < \infty$ ise $\mathbb{P}(\limsup A_n) = 0$ olur (@thm:borel-cantelli-first). İkinci lemma: $A_n$ olayları karşılıklı bağımsızsa ve $\sum \mathbb{P}(A_n) = \infty$ ise $\mathbb{P}(\limsup A_n) = 1$ olur (@thm:borel-cantelli-second).
- Üç kapı, iki çocuk ve savcı bilmeceleri ancak modeli yazdıktan sonra yanıt bulur. Bir olguyu öğrenme biçimimiz modelin parçasıdır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{P}(A \mid B)$ | $B$ verildiğinde $A$'nın koşullu olasılığı | @sec:cp-conditioning |
| $\limsup_{n \to \infty} A_n$ | $A_n$ olaylarının üst limiti, bunlardan sonsuz tanesinun gerçekleştiği olay | @sec:cp-borel-cantelli |
