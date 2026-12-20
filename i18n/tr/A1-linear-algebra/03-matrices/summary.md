---
title: Özet
source: content/A1-linear-algebra/03-matrices/summary.md
source_hash: "73d3a9aa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $m \times n$ boyutlu bir $A$ matrisi bir sayı tablosudur ve $\mathbb{R}^n$ üzerinde etki eder. $A\mathbf{x}$ vektörü, $A$'nın sütunlarının, $\mathbf{x}$'in elemanları ağırlık olarak alınarak yapılan doğrusal bileşimidir. Sütunlar $\mathbf{e}_1, \dots, \mathbf{e}_n$ vektörlerinin görüntüleridir, bu yüzden dönüşümü belirler.
- Düzlemin dönmeleri, yansımaları, kaymaları, uzatmaları ve izdüşümleri birer matristir. Her biri ızgara doğrularını doğru, paralel ve eşit aralıklı tutar.
- $AB$ çarpımı, “önce $B$, sonra $A$” dönüşümünün matrisidir (@thm:product-composition). Sütunları $A\mathbf{b}_j$'dir ve elemanlarla, satırlarla ya da sütunlar çarpı satırlar toplamı olarak da hesaplanabilir. Genel olarak $AB \neq BA$.
- Bir kare $A$ matrisi, bir $B$ matrisi için $AB = BA = I$ olduğunda tersinirdir. Kare matrislerde iki denklemden biri yeter (@thm:one-sided-inverse). Bir çarpımın tersi $(AB)^{-1} = B^{-1}A^{-1}$ olup sıra tersine döner.
- Her satır işlemi, soldan bir elemanter matrisle çarpmadır. Bir kare matris, ancak ve ancak elemanter matrislerin çarpımı ise tersinirdir. Bu da ancak ve ancak indirgenmiş basamak biçiminin $I$ olmasına denktir. $[\,A \;\, I\,]$ üzerinde Gauss-Jordan yöntemi tersi bulur.
- Devrik, satırları sütunlara çevirir ve $(AB)^{\mathsf T} = B^{\mathsf T}A^{\mathsf T}$. $A^{\mathsf T}A$ matrisi her $A$ için simetriktir.
- Kesimler uyuşuyorsa matrisler bloklara bölünebilir ve blok blok çarpılabilir. Karolu çarpımlar bilgisayarın belleğini iyi kullanır.
- Yok etme bir satır değişimi gerektirmiyorsa $A = LU$ olur. Çarpanlar $L$'de, yok etmenin sonucu $U$'dadır. Satır değişimleri varsa $PA = LU$ olur. Tek bir ayrışım birçok sistemi çözer; her sistem için iki üçgen sistem çözülür.
- Bir çizgenin $A$ komşuluk matrisi için $A^k$ matrisinin $(i, j)$ elemanı, $i$'den $j$'ye uzunluğu $k$ olan yürüyüşlerin sayısını verir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $AB$ | matrislerin çarpımı, önce $B$ sonra $A$ | @sec:product |
| $I_n$ | $n \times n$ boyutlu birim matris | @sec:product |
| $I$ | boyutu açık olduğunda birim matris | @sec:product |
| $A^{-1}$ | $A$'nın tersi | @sec:inverses |
| $P_{ij}$ | $i$. ve $j$. satırların yerini değiştiren elemanter matris | @sec:elementary-matrices |
| $D_i(c)$ | $i$. satırı $c \neq 0$ ile çarpan elemanter matris | @sec:elementary-matrices |
| $E_{ij}(c)$ | $R_i \to R_i + cR_j$ işleminin elemanter matrisi | @sec:elementary-matrices |
| $A^{\mathsf T}$ | $A$'nın devriği | @sec:transpose |
