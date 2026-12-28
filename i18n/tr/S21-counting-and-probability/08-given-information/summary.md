---
title: Özet
source: content/S21-counting-and-probability/08-given-information/summary.md
source_hash: "ad8f1361"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Bir $B$ olayının gerçekleştiğini öğrendiğimizde $B$ yeni örnek uzay olur. Eş olasılıklı çıktılar için $B$ verildiğinde $A$'nın olasılığı $\frac{|A \cap B|}{|B|}$ olur.
2. Genel olarak, $B$ verildiğinde $A$'nın koşullu olasılığı, $P(B) > 0$ için $P(A \mid B) = \frac{P(A \cap B)}{P(B)}$ ile bulunur. Bir sıklık tablosunda ilgili hücreyi, koşulun toplamına bölün.
3. $B$ koşulu sabit tutulduğunda koşullu olasılıklar olasılığın bütün kurallarına uyar. Örneğin $P(A^{c} \mid B) = 1 - P(A \mid B)$.
4. $P(A \mid B)$, $P(A \cap B)$ değildir. Bütünün ne olduğunu sorun: $B$ grubu mu, yoksa herkes mi.
5. Çarpma kuralı $P(A \cap B) = P(A) \cdot P(B \mid A)$ biçimindedir. Bir ağaç şemasında ikinci aşama dalları koşullu olasılıkları taşır ve bir yolun olasılığı, dallarının çarpımıdır.
6. Üç olay için $P(A \cap B \cap C) = P(A) \cdot P(B \mid A) \cdot P(C \mid A \cap B)$ olur. Geri koymadan yapılan çekilişlerde çarpanlar bir çekilişten ötekine değişir.
7. $\Omega$'nın bir $B_1, \dots, B_k$ parçalanışı için toplam olasılık kuralı $P(A) = \sum_i P(B_i) \cdot P(A \mid B_i)$ eşitliğini verir: ağaçta $A$ ile biten yolları toplayın. Bu, aritmetik ortalama değil, ağırlıklı bir ortalamadır.
8. $P(A \mid B)$ ile $P(B \mid A)$ genel olarak farklı sayılardır. İkisi $P(A \mid B) \cdot P(B) = P(B \mid A) \cdot P(A)$ ile bağlanır ve Bölüm 10 Bayes kuralını bunun üzerine kurar.

## Semboller

| Sembol | Anlam | Kısım |
|---|---|---|
| $P(A \mid B)$ | $B$ verildiğinde $A$'nın koşullu olasılığı | @sec:cnd-definition |
