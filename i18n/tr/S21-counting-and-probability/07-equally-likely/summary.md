---
title: Özet
source: content/S21-counting-and-probability/07-equally-likely/summary.md
source_hash: "bf84d72c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Bir deneyin örnek uzayı $\Omega$, bütün çıktılarının kümesidir. Olay, $\Omega$'nın bir alt kümesidir ve çıktı bu alt kümede olduğunda gerçekleşir.
2. “veya”, “ve” ve “değil” sözcükleri; birleşim $A \cup B$, kesişim $A \cap B$ ve tümleyen $A^{c}$ olur. İmkânsız olay $\varnothing$, kesin olay $\Omega$'dır.
3. Çıktılar eş olasılıklı olduğunda $P(A) = \frac{|A|}{|\Omega|}$ ve $0 \le P(A) \le 1$ olur.
4. $A \cap B = \varnothing$ olduğunda iki olay ayrıktır. O zaman $P(A \cup B) = P(A) + P(B)$ olur: toplama kuralı.
5. Bütün olaylar için $P(A^{c}) = 1 - P(A)$ ve $P(A \cup B) = P(A) + P(B) - P(A \cap B)$ olur. $A \subseteq B$ ise $P(A) \le P(B)$ olur.
6. Sayarak bir olasılık bulmak için $\Omega$'yı ve $A$'yı aynı yolla sayın: ikisini de sıralı ya da ikisini de sırasız. Soruyu yine de cevaplayan, çıktıları eş olasılıklı en küçük örnek uzayı seçin.
7. “En az bir” için tümleyeni sayın. Aynı kart ya da aynı kişi iki kez sayılmamalıdır.
8. 23 kişilik bir grupta ortak bir doğum günü olma olasılığı yaklaşık 0.507'dir, çünkü 23 kişi 253 çift oluşturur.
9. Doğal bir örnek uzayın çıktıları eş olasılıklı olmak zorunda değildir: iki zarın toplamları öyle değildir. Toplamı 1 olan $p(\omega) \ge 0$ ağırlıklarına sahip bir modelde $P(A)$, $A$ içindeki çıktıların ağırlıkları toplamıdır ve aynı kurallar geçerlidir.

## Semboller

| Sembol | Anlam | Kısım |
|---|---|---|
| $\Omega$ | örnek uzay, bütün çıktıların kümesi | @sec:eql-space |
| $\lvert A \rvert$ | $A$ olayındaki çıktıların sayısı | @sec:eql-space |
| $P(A)$ | $A$ olayının olasılığı | @sec:eql-space |
| $A \cup B$ | “$A$ veya $B$” olayı | @sec:eql-space |
| $A \cap B$ | “$A$ ve $B$” olayı | @sec:eql-space |
| $A^{c}$ | tümleyen, “$A$ değil” olayı | @sec:eql-space |
| $\varnothing$ | boş küme, hiç elemanı olmayan küme | @sec:eql-space |
