---
title: "Arayış neden zordur"
source: content/C6-signal-processing/09-sparse-representations/06-sprs-hardness.md
source_hash: "65e6d81b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:sprs-l0 probleminin doğrudan bir çözümü vardır. Önce $1$ sütunlu her $S$ kümesini, sonra $2$ sütunlu her kümeyi deneyin, böyle sürdürün ve $y$'nin, $A_S$'nin gerdiği uzayda olup olmadığını en küçük karelerle test edin. $N = 128$ ve $k = 10$ için $\binom{128}{10} = 226\,846\,154\,180\,800$ küme vardır. Saniyede bir milyon kümeyle bu, yedi yıldan uzun sürer.

Bütün matrisler için daha hızlı bir yöntem, kümeler üzerine, hızlı bir yöntemini kimsenin bilmediği bir bulmacayı da çözerdi.

Bulmaca şudur. $m = 3q$ elemanlı bir $M$ kümesi ve her biri üç elemanlı $T_1, \dots, T_N$ alt kümelerinin bir listesi verildiğinde, bunların arasında ayrık olan ve birleşimi $M$ olan $q$ tane var mıdır? Böyle bir seçime üçlülerle bir *tam örtü* denir.

$B$, $i$ elemanı $T_j$'deyse $b_{ij} = 1$, değilse $b_{ij} = 0$ olan $m \times N$ matris olsun. $\mathbf{1}$, $m$ elemanının hepsi 1 olan vektör olsun.

::: proposition prop:sprs-exact-cover (Tam örtüler seyrek çözümlerdir) {lean="none: the reduction from exact cover by triples to sparse solutions is a combinatorial construction of a matrix, and Mathlib has no exact cover problem to state it with"}
$Bx = \mathbf{1}$'in her çözümü için $\lVert x \rVert_0 \ge q$'dur. $\lVert x \rVert_0 = q$ olan bir çözüm, ancak ve ancak $M$'nin listedeki üçlülerle bir tam örtüsü varsa vardır.
:::

::: proof
$Bx = \mathbf{1}$ ve $S = \operatorname{supp} x$ olsun. Her $i$ satırında, $j \in S$ olan bir $b_{ij} \ne 0$ elemanı vardır, çünkü yoksa $(Bx)_i = 0$ olurdu. Demek ki $j \in S$ olan $T_j$ üçlüleri $M$'yi örter. Birlikte en çok $3 |S|$ elemanları vardır, dolayısıyla $3|S| \ge 3q$ olur. $|S| = q$ ise $q$ üçlü $3q$ elemanı örter, dolayısıyla hiçbir eleman iki kez örtülmez. Üçlüler ayrıktır ve bir tam örtü oluşturur.

Tersine, $j \in S$ olmak üzere $T_j$'ler bir tam örtü olsun. $j \in S$ için $x_j = 1$, ötekiler için $x_j = 0$ alın. O zaman $Bx$'in her elemanı $1$'dir ve $\lVert x \rVert_0 = |S| = q$ olur.
:::

$B$'nin sütunlarının normu $\sqrt3$'tür. $B$'yi $\sqrt3$'e bölmek ve $x$'i $\sqrt3$ ile çarpmak birim sütunlar ve aynı destekleri verir. Demek ki her matris için en seyrek çözümü bulan bir program bu türden her bulmacaya da karar verir.

::: example ex:sprs-cover (İki üçlü listesi)
$M = \{1, \dots, 6\}$ olsun; o zaman $q = 2$'dir.

$\{1,2,3\}, \{1,2,4\}, \{3,5,6\}, \{4,5,6\}$ listesinin $\{1,2,3\}, \{4,5,6\}$ tam örtüsü, ayrıca $\{1,2,4\}, \{3,5,6\}$ tam örtüsü vardır. İkisi de sıfırdan farklı $2$ elemanı olan çözümler verir.

$\{1,2,3\}, \{1,4,5\}, \{2,4,6\}, \{3,5,6\}$ listesinin tam örtüsü yoktur, çünkü üçlülerinin herhangi ikisinin tek bir ortak elemanı vardır. Burada $B$'nin sütunları bağımsızdır ve her eleman iki üçlüdedir. Demek ki $x = (\frac12, \frac12, \frac12, \frac12)$ biricik çözümdür ve sıfırdan farklı $4$ elemanı vardır.
:::

Önerme, elemanları $0$ ve $1$ olan ve her sütununda üç tane 1 bulunan matrislerle ilgilidir. Problemin @sec:sprs-dictionary kısmının sözlükleri için zor olduğunu söylemez. $\mu$ küçükse ve $y$'nin yeterince seyrek bir gösterimi varsa iki hızlı yöntem onu bulur. Sonraki iki kısım bunu ispatlar. Bölümün sonundaki Bağlantı kısmı zorluğa geri döner.

::: check chk:sprs-hardness
1. $N$'yi iki katına çıkarır ve $k = 2$'yi korursak $k$ sütunlu kümelerin sayısı nasıl büyür?
2. @ex:sprs-cover örneğinin birinci listesinde, $Bx = \mathbf{1}$'in sıfırdan farklı $4$ elemanı olan bir çözümünü bulun.
3. $Bx = \mathbf{1}$'in her çözümü için $\sum_j x_j$ nedir?
:::
