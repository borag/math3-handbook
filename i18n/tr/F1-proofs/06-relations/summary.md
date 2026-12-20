---
title: Özet
source: content/F1-proofs/06-relations/summary.md
source_hash: "bdd0c02e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $A$'dan $B$'ye bir bağıntı, $A \times B$ kümesinin bir $R$ alt kümesidir ve $a \mathrel{R} b$ yazımı $(a, b) \in R$ demektir (@def:relation). Sonlu bir küme üzerindeki bir bağıntı, sıfırlardan ve birlerden oluşan bir tablo ya da bir yönlü çizgedir. Bir fonksiyonun grafiği, tanım kümesinin her elemanı için tek bir ikili içeren bir bağıntıdır. Her bağıntının bir $R^{-1}$ tersi vardır.
- $A$ üzerindeki bir bağıntı yansıyan, simetrik, ters simetrik ve geçişken olabilir (@def:reflexive, @def:rel-symmetric, @def:antisymmetric, @def:transitive). Her özelliği keyfî elemanlarla ispatlarsınız ve tek bir karşı örnekle çürütürsünüz.
- Denklik bağıntısı, yansıyan, simetrik ve geçişken olan bir bağıntıdır (@def:equivalence-relation). Sınıfları $[a]$ boş değildir ve iki sınıf ya eşittir ya da ayrıktır; $[a] = [b]$ eşitliği ancak ve ancak $a \sim b$ ise sağlanır (@prop:class-equal-or-disjoint). $n$ modülünde denklik başlıca örnektir.
- $A$'nın bir bölüntüsü, boş olmayan, ikişer ikişer ayrık ve birleşimi $A$ olan alt kümelerin kümesidir (@def:partition). Denklik bağıntıları ile bölüntüler aynı veridir (@thm:equivalence-partition).
- $A/{\sim}$ bölüm kümesi, sınıfların kümesidir (@def:quotient-set). Bu küme üzerindeki bir kural, denk temsilciler aynı değeri verdiğinde iyi tanımlıdır ve o zaman bir fonksiyondur (@prop:well-defined-quotient-map). $\mathbb{Z}_n$ üzerindeki toplama ve çarpma iyi tanımlıdır ve tam sayılar, doğal sayı ikililerinin sınıflarıdır (@def:int-pair, @prop:int-from-pairs).
- Kısmi sıralama, yansıyan, ters simetrik ve geçişken olan bir bağıntıdır (@def:partial-order). Tam sıralama ise herhangi iki elemanın karşılaştırılabildiği bir kısmi sıralamadır (@def:total-order). Bir Hasse diyagramı, sonlu bir kısmi sıralamayı örtme ikilileriyle çizer.
- Bir en büyük eleman her şeyin üstündedir; bir maksimal elemanın üstünde hiçbir şey yoktur. $S$'nin bir üst sınırı, $S$'nin her elemanının üstündedir ve en küçük üst sınır $\sup S$, üst sınırların en küçüğüdür (@def:least-upper-bound). Varsa tektir (@prop:lub-unique) ve $\mathbb{Q}$ içinde var olmayabilir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $a \mathrel{R} b$ | $a$, $R$ bağıntısıyla $b$ ile ilişkilidir | @sec:relations-as-pairs |
| $R^{-1}$ | $R$'nin ters bağıntısı | @sec:relations-as-pairs |
| $\Delta_A$ | $A$'nın köşegeni, eşitlik bağıntısı | @sec:relations-as-pairs |
| $a \sim b$ | $a$, $b$'ye denktir | @sec:equivalence-classes |
| $a \equiv b \pmod{n}$ | $a$, $n$ modülünde $b$'ye denktir | @sec:equivalence-classes |
| $[a]$ | $a$'nın denklik sınıfı | @sec:equivalence-classes |
| $A/{\sim}$ | $A$'nın $\sim$ bağıntısına göre bölüm kümesi | @sec:quotient-sets |
| $\mathbb{Z}_n$ | $n$ modülünde tam sayılar | @sec:quotient-sets |
| $a \preceq b$ | bir kısmi sıralamada $a$, $b$'nin altındadır | @sec:orders-hasse |
| $a \prec b$ | $a \preceq b$ ve $a \neq b$ | @sec:orders-hasse |
| $\sup S$ | $S$'nin en küçük üst sınırı | @sec:upper-bounds |
| $\inf S$ | $S$'nin en büyük alt sınırı | @sec:upper-bounds |
