---
title: Özet
source: content/A1-linear-algebra/02-systems/summary.md
source_hash: "f1ca05f7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Bir doğrusal denklem sistemi iki biçimde okunabilir. Satır resminde her denklem bir doğru ya da bir düzlemdir ve bir çözüm hepsinin üzerindeki bir noktadır. Sütun resminde bir çözüm, sütunların bir bileşimini sağ tarafa eşit yapan ağırlıkların listesidir.
2. Sistem $A\mathbf{x} = \mathbf{b}$ biçimindedir. Burada $A\mathbf{x}$, $A$'nın sütunlarının, $\mathbf{x}$'in elemanları ağırlık olarak alınarak oluşturulan bileşimidir. $\mathbf{x} \mapsto A\mathbf{x}$ dönüşümü toplamlara ve katlara uyar.
3. Üç satır işlemi (iki satırın yerini değiştirmek, bir satırı sıfırdan farklı bir sayıyla çarpmak, bir satıra başka bir satırın katını eklemek) geri alınabilir ve çözüm kümesini değiştirmez. Bunlarla yapılan yok etme ve ardından geriye doğru yerine koyma, açılıştaki tahıl problemini çözer: üç ürün demet başına $9\frac{1}{4}$, $4\frac{1}{4}$ ve $2\frac{3}{4}$ ölçek verir.
4. Gauss-Jordan algoritması her matrisi indirgenmiş basamak biçimine getirir ve bu biçim tektir. Bu biçimin pivotları matrisin pivotlarıdır ve sayıları ranktır.
5. Pivot sütunlarının bilinmeyenleri pivot değişkenlerdir, diğerleri serbesttir. Her serbest değişken $A\mathbf{x} = \mathbf{0}$ için bir temel çözüm verir ve $A\mathbf{x} = \mathbf{0}$ sisteminin her çözümü, $n - \operatorname{rank} A$ tane temel çözümün tek bir biçimde bir bileşimidir.
6. $A\mathbf{x} = \mathbf{b}$ sisteminin ancak ve ancak $\operatorname{rank}[A \mid \mathbf{b}] = \operatorname{rank} A$ ise çözümü vardır; aksi hâlde satır indirgeme $0 = 1$ denklemini üretir.
7. Tutarlı bir sistemin genel çözümü, bir özel çözüm artı $A\mathbf{x} = \mathbf{0}$ sisteminin her çözümüdür: $\mathbf{x} = \mathbf{x}_p + c_1\mathbf{s}_1 + \dots + c_k\mathbf{s}_k$. Bu yüzden gerçek sayılar üzerindeki bir sistemin ya hiç çözümü yoktur ya tek bir çözümü vardır ya da sonsuz çoklukta çözümü vardır.
8. Bilinmeyeni denklemden fazla olan bir homojen sistemin $\mathbf{0}$'dan başka bir çözümü vardır. Bir temel çözüm, bir serbest sütunun pivot sütunlarından nasıl kurulduğunu kaydeder.
9. Korunum yasaları doğrusal denklem sistemleri verir: akımlar için Kirchhoff yasaları, kavşaklardaki akışlar, bir tepkimedeki atomlar. Rank, bilgi taşıyan denklemleri sayar; serbest değişkenler ise verinin belirleyemediği şeyleri sayar.
10. $n$ denklem üzerinde yok etme yaklaşık $\frac{2}{3}n^3$ işlem tutar. Kesin kesirler kesin cevaplar verir; kayan noktalı aritmetik yuvarlar, kısmi pivotlama yuvarlamayı denetim altında tutar ve neredeyse tekil bir sistem her aritmetikte duyarlıdır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $A\mathbf{x}$ | matris-vektör çarpımı, $A$'nın sütunlarının bir bileşimi | @sec:two-pictures |
| $a_{ij}$ | $A$'nın $i$. satır ve $j$. sütunundaki elemanı | @sec:two-pictures |
| $[A \mid \mathbf{b}]$ | genişletilmiş matris | @sec:elimination |
| $R_i \leftrightarrow R_j$ | $i$. ve $j$. satırların yerini değiştirmek | @sec:elimination |
| $R_i \to cR_i$ | $i$. satırı $c \ne 0$ ile çarpmak | @sec:elimination |
| $R_i \to R_i + cR_j$ | $i$. satıra $j$. satırın $c$ katını eklemek | @sec:elimination |
| $A \sim B$ | $A$ ve $B$ satırca denktir | @sec:elimination |
| $\operatorname{rref}(A)$ | $A$'nın indirgenmiş basamak biçimi | @sec:row-reduction |
| $\operatorname{rank} A$ | $A$'nın rankı, pivot sayısı | @sec:row-reduction |
| $\mathbf{s}_f$ | $x_f$ serbest değişkeni için temel çözüm | @sec:row-reduction |
| $\mathbf{x}_p$ | bir özel çözüm | @sec:general-solution |
