---
title: Özet
source: content/D2-combinatorics/01-involutions/summary.md
source_hash: "af8c43d7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir eşleme yoluyla ispat bir özdeşliği açıklar, nesnelerin kaydını tutar ve bir algoritma verir. Ağırlıklı bir kümenin üreteç fonksiyonu $\sum_a x^{w(a)}$ ifadesidir ve ağırlığı koruyan bir eşleme, seriler arasında bir özdeşliği ispatlar.
- İşaretli bir küme her elemana $1$ ya da $-1$ işaretini verir. Kümenin işaretli toplamı, pozitif elemanların sayısından negatif elemanların sayısının çıkarılmasıyla bulunur.
- Bir involüsyon $\iota(\iota(a)) = a$ koşulunu sağlar. Sabit noktaları dışında işareti değiştiriyorsa, işaretli toplam sabit noktalar üzerindeki işaretli toplama eşittir. İnvolüsyonun koruduğu ağırlıklarla da aynı sonuç geçerlidir.
- Bir involüsyon, değişikliğin yerinden oynatmadığı bir yerde elemanı değiştirmelidir: $n$'nin ekle-çıkar dönüşümü ya da en küçük kötü özelliğin ekle-çıkar dönüşümü.
- İçerme ve dışlama ilkesi, $T \subseteq P(x)$ olan $(x, T)$ ikilileri üzerinde tek bir işaret değiştiren involüsyondur. Düzensiz sıralamaları ve örten fonksiyonları sayar ve binom ters çevirmesinin arkasındaki özdeşliği ispatlar.
- Determinant, permütasyonlar üzerinden alınan işaretli bir toplamdır. Gessel'in involüsyonu, bir turnuvada puanları eşit olan ilk iki oyuncunun adlarının yerini değiştirir ve Vandermonde determinantını ispatlar.
- Garsia ve Milne'in involüsyon ilkesi, işaret değiştiren iki involüsyonu ve işaretleri koruyan bir eşlemeyi, sabit noktaların kümeleri arasında bir eşlemeye dönüştürür.
- Dyck yolları, düzlem ağaçları, ikili ağaçlar, üçgenlemeler ve kesişmeyen bölüntüler $C_n$ ile sayılır ve açık dönüşümler bunları birbirine bağlar.
- Devir lemması: her biri en çok 1 olan ve toplamı $k \ge 1$ olan bir tam sayı dizisinin, bütün kısmi toplamları pozitif olan tam olarak $k$ döndürmesi vardır. Bu lemma $C_n = \frac{1}{2n+1}\binom{2n+1}{n}$ eşitliğini ve oy sayımı teoremini verir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{sgn} a$ | işaretli bir kümenin bir elemanının işareti | @sec:invol-signed-sets |
| $\operatorname{Fix} \iota$ | bir involüsyonun sabit noktalarının kümesi | @sec:invol-signed-sets |
