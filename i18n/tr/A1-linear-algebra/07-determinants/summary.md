---
title: Özet
source: content/A1-linear-algebra/07-determinants/summary.md
source_hash: "bec1ac35"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $(a, b)$ ve $(c, d)$ vektörleri üzerindeki paralelkenarın işaretli alanı $ad - bc$'dir. İşareti, ikinci kenarın saat yönünün tersine sıralamada birinci kenardan sonra gelip gelmediğini söyler. Karma çarpım, bir paralelyüzün işaretli hacmini aynı biçimde verir.
- Determinant fonksiyonu her satırda doğrusaldır, iki satır eşit olduğunda 0 verir ve $I$ üzerinde 1 verir. Her $n$ boyutu için böyle tek bir fonksiyon vardır (@thm:det-unique) ve bu fonksiyon $\det$'tir.
- İki satırın yerini değiştirmek $\det A$'nın işaretini değiştirir. Bir satırı $c$ ile çarpmak $\det A$'yı $c$ ile çarpar. Bir satıra başka bir satırın katını eklemek $\det A$'yı değiştirmez.
- Üçgen bir matrisin determinantı köşegen elemanlarının çarpımıdır. Bu yüzden yok etme, $\det A$'yı pivotların çarpımının $\pm$ katı olarak, işareti yer değiştirme sayısından gelecek biçimde, yaklaşık $\tfrac13 n^3$ çarpmayla hesaplar.
- Determinant, her permütasyon için bir tane olmak üzere $n!$ terimin toplamıdır ve her terim kendi permütasyonunun işaretini taşır (@thm:det-formula). Bu formülden $\det A^{\mathsf T} = \det A$ çıkar, bu yüzden satırlarla ilgili her kural sütunlar için de geçerlidir.
- Kofaktör açılımı, $\det A$'yı herhangi bir satır ya da sütun boyunca, $n - 1$ boyutlu determinantlarla ve dama tahtası biçimindeki işaretlerle yazar. Çok sayıda sıfır içeren matrisler ve ispatlar için uygundur ama maliyeti $n!$ gibi büyür.
- Bir kare matris ancak ve ancak $\det A \neq 0$ ise tersinirdir. $\det AB = \det A \det B$ çarpım kuralı, aynı boyutlu bütün kare matrisler için geçerlidir ve $\det A^{-1} = 1/\det A$'dır.
- Ek matris $A^{-1} = \operatorname{adj} A / \det A$ eşitliğini verir ve Cramer kuralı her bilinmeyeni iki determinantın bölümü olarak verir. İkisi de ispatlar ve küçük sistemler için formüllerdir; büyük sistemlerde yok etme daha hızlı ve daha doğrudur.
- $A$ matrisi bütün alanları ya da hacimleri $|\det A|$ ile çarpar ve yönelimi ancak ve ancak $\det A > 0$ ise korur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\det A$ | $A$ kare matrisinin determinantı | @sec:three-rules |
| $\operatorname{sgn} \sigma$ | $\sigma$ permütasyonunun işareti | @sec:permutations |
| $M_{ij}$ | $A$'nın $i$. satırı ve $j$. sütunu için minörü | @sec:cofactors |
| $C_{ij}$ | $(-1)^{i+j} M_{ij}$ kofaktörü | @sec:cofactors |
| $\operatorname{adj} A$ | $A$'nın ek matrisi, kofaktörler matrisinin devriği | @sec:cramer |
| $\operatorname{vol} S$ | bir $S$ bölgesinin hacmi, düzlemde alanı | @sec:volume-scaling |
