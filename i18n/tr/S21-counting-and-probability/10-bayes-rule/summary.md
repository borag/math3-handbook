---
title: Özet
source: content/S21-counting-and-probability/10-bayes-rule/summary.md
source_hash: "16af92e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Bir tıbbi testin duyarlılığı $P(T \mid I)$, özgüllüğü $P(T^{c} \mid I^{c})$ ile gösterilir. Temel oran $P(I)$ teste değil, test ettiğimiz kişilerin grubuna aittir.
2. 10 000 kişilik bir tablo, “pozitif sonuç ne anlama gelir?” sorusunu doğal sayılarla cevaplar. Tabloyu şu sırayla doldurun: önce temel oran, sonra duyarlılık, sonra özgüllük. Sonra pozitif sonuçların sütununu okuyun.
3. Bayes kuralı: $P(A \mid B) = \dfrac{P(B \mid A) \, P(A)}{P(B \mid A) \, P(A) + P(B \mid A^{c}) \, P(A^{c})}$. Pay, ağaç şemasının bir yoludur; payda ise $B$'ye giden bütün yolların toplamıdır.
4. Nadir görülen bir hastalıkta, iyi bir test için bile pozitif sonuçların çoğu yanlış pozitif olabilir. $P(T \mid I)$ ile $P(I \mid T)$'yi karıştırmak, temel oranı unutma hatasıdır.
5. $A_1, \dots, A_k$ bir parçalanış ise $P(A_j \mid B)$, $A_j$ üzerinden geçen yolun $B$'ye giden bütün yolların toplamına bölünmesidir.
6. Üç kapı oyununda, arabanın yerini bilen ve her zaman bir keçi gösteren bir sunucu varsa kapıyı değiştirmek $\frac{2}{3}$ olasılıkla kazandırır. Cevap, kanıtın nasıl oluşturulduğuna bağlıdır.
7. Sonuçlar her hasta kişi için ve her sağlıklı kişi için bağımsız ise bir adımın sonsal olasılığı, sonraki adımın önsel olasılığıdır.
8. $A$'nın bahis oranı $\frac{P(A)}{1 - P(A)}$ olur. Bir sonuçtan sonraki bahis oranı, olabilirlik oranı ile sonuçtan önceki bahis oranının çarpımıdır.

## Semboller

Bu bölümde yeni sembol tanıtılmaz.
