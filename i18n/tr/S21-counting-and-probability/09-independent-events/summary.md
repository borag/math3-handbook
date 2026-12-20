---
title: Özet
source: content/S21-counting-and-probability/09-independent-events/summary.md
source_hash: "3d187ab7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. $A$ ve $B$ olayları, $P(A \cap B) = P(A) \cdot P(B)$ olduğunda bağımsızdır. $P(B) > 0$ için bu, $P(A \mid B) = P(A)$ demektir: $B$ haberi $A$'nın olasılığını değiştirmez.
2. Bağımsızlığı sınamak için $P(A)$, $P(B)$ ve $P(A \cap B)$ değerlerini hesaplayın ve karşılaştırın. Bir hikâye bir sınama değildir: “toplam 7” ile “kırmızı zar 6 gelir” olayları bağımsızdır, ama “toplam 8” ile “kırmızı zar 6 gelir” olayları bağımsız değildir.
3. $A$ ve $B$ bağımsızsa $A$ ile $B^{c}$, $A^{c}$ ile $B$ ve $A^{c}$ ile $B^{c}$ de bağımsızdır.
4. Olasılıkları pozitif olan ayrık olaylar hiçbir zaman bağımsız değildir, çünkü $P(A \cap B) = 0 < P(A) \cdot P(B)$ olur. Ayrık olaylar “ya da” için toplama kuralını, bağımsız olaylar “ve” için çarpma kuralını verir.
5. Olasılığı 0 ya da 1 olan olaylar her olaydan bağımsızdır.
6. Üç ya da daha fazla olay, çarpma kuralı bunların iki ya da daha fazla olaydan oluşan her grubu için geçerliyse karşılıklı bağımsızdır. İkişerli bağımsızlık yetmez.
7. Başarı olasılığı $p$ olan $n$ bağımsız denemede en az bir başarı olasılığı $1 - (1 - p)^n$ olur. Bu, de Méré'nin problemini çözer: bir zarın 4 atışı yaklaşık 0.518, iki zarın 24 atışı yaklaşık 0.491 verir.
8. Bir madenî para geçmişini hatırlamaz. Art arda gelen turalardan sonra yazı gelme olasılığı hâlâ $\frac{1}{2}$ olur.
9. Seri bağlı parçalar $p_1 p_2 \cdots p_n$ olasılığıyla, paralel bağlı parçalar $1 - (1 - p_1) \cdots (1 - p_n)$ olasılığıyla çalışır. Bir neden birkaç parçayı birden bozabiliyorsa bu formüller geçerli olmaz.
