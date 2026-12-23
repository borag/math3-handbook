---
title: "Schubert varyeteleri"
source: content/G7-algebraic-varieties/10-grassmannians/06-grsm-schubert.md
source_hash: "65872804"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Pivotlar

Satır indirgeme, her alt uzaya indirgenmiş basamak biçiminde tek bir matris verir. Alt uzayları pivotların yerlerine göre sınıflandırırsak Grassmann varyetesi basit parçalara ayrılır.

$\mathrm{Gr}(2, 4)$'e bakın. İki pivot dört sütunun ikisinde bulunur, dolayısıyla altı durum vardır (@fig:grsm-cells). Her durumda yıldızla işaretlenmiş elemanlar serbesttir.

::: figure fig:grsm-cells {fig=g7-grsm-cells width=0.95}
$\mathrm{Gr}(2, 4)$'ün, sütunları $0, 1, 2, 3$ olan ve serbest elemanların sayısına göre sıralanmış altı indirgenmiş basamak biçimi. Bir biçimden yukarıya, limitte ona dönüşebilen bir biçime bir doğru parçası gider. O zaman aşağıdaki hücrenin noktaları yukarıdakinin kapanışındadır.
:::

Pivotların matrissiz bir anlamı da vardır. $E_i = \langle e_i, \dots, e_{n - 1} \rangle$, $k^n$'de ilk $i$ elemanı $0$ olan vektörlerin uzayı olsun. Bu alt uzaylar bir bayrak oluşturur:
$$ k^n = E_0 \supset E_1 \supset \dots \supset E_{n - 1} \supset E_n = 0 , \qquad \dim E_i = n - i . $$ {#eq:grsm-flag}
Bu bayrağı sabit tutalım. $W \in \mathrm{Gr}(r, n)$ için $\dim (W \cap E_i)$ sayıları $r$'den $0$'a iner. Her adımda $0$ ya da $1$ düşerler. Demek ki tam $r$ sıçrama vardır.

::: definition def:grsm-schubert (Schubert hücresi)
$0 < r < n$ olsun ve $I \subset \{ 0, \dots, n - 1 \}$'in $r$ elemanı olsun. $W \cap E_i \ne W \cap E_{i + 1}$ olan $i$ sayılarının $I$'nın elemanları olduğu bütün $W \in \mathrm{Gr}(r, n)$'lerin $C_I$ kümesine **Schubert hücresi** (Schubert cell) denir. $C_I$'nın $\mathrm{Gr}(r, n)$ içindeki $X_I$ kapanışına bir **Schubert varyetesi** (Schubert variety) denir.
:::

::: lean def:grsm-schubert
:::

::: theorem thm:grsm-cells (Grassmann varyetesinin hücreleri) {lean="none: Mathlib has no reduced echelon form of subspaces and no Grassmannian as a variety, so the cells and their dimensions have no statement there"}
$0 < r < n$ olsun ve $I = \{ i_1 < \dots < i_r \}$, $\{ 0, \dots, n - 1 \}$'in bir alt kümesi olsun.

1. $W \in C_I$ ancak ve ancak $W$'nin indirgenmiş basamak matrisinin pivotları $I$ sütunlarında ise doğrudur. $C_I$ hücresi $G_I$ haritasının kapalı bir alt kümesidir. $d(I)$, $i \in I$, $j \notin I$ ve $i < j$ olan $(i, j)$ ikililerinin sayısı olmak üzere $\mathbb{A}^{d(I)}$'ya izomorftur.
2. $\mathrm{Gr}(r, n)$, $\binom{n}{r}$ tane Schubert hücresinin ayrık birleşimidir.
3. $k$, $\mathbb{F}_q$'nun bir cebirsel kapanışı olsun. $\mathrm{Gr}(r, n)$'nin koordinatları $\mathbb{F}_q$ içinde olan noktalarının sayısı şudur:
$$ \sum_I q^{d(I)} = \prod_{i = 0}^{r - 1} \frac{q^n - q^i}{q^r - q^i} . $$ {#eq:grsm-count}
:::

::: proof
1. $W \in C_I$ olsun. Her $l$ için, $E_{i_l + 1}$ içinde olmayan bir $w_l \in W \cap E_{i_l}$ vektörü seçin ve onu $i_l$ sütunundaki elemanı $1$ olacak biçimde ölçekleyin. $w_l$'nin daha önceki sütunlardaki elemanları $0$'dır. Demek ki satırları $w_1, \dots, w_r$ olan matris, pivotları $I$ sütunlarında olan bir basamak matrisidir. $I$ içindeki sütunlar birim matrisi oluşturana kadar aşağıdaki satırların katlarını yukarıdaki satırlardan çıkarın. $W$'nin indirgenmiş basamak matrisi olan $X$'i elde ederiz.

   Tersine, $X$ pivotları $I$ içinde olan indirgenmiş bir basamak matrisi ve $W$ onun satır uzayı olsun. Satırların, bir katsayısı $\ne 0$ olan bir bileşiminde, $l$, katsayısı $\ne 0$ olan ilk satır olsun. O zaman bileşimin $\ne 0$ olan ilk elemanı $i_l$ sütunundadır. Demek ki $W$'nin sıçramaları $I$'nın elemanlarıdır.

   $X$'in $I$ sütunları birim matrisi oluşturur. Demek ki $W$, $G_I$ haritasındadır ve $X$, @prop:grsm-charts önermesindeki matristir. Haritanın $x_{lj}$ koordinatlarında hücre, $j < i_l$ için $x_{lj} = 0$ denklemleriyle verilir. Bu, $\mathbb{A}^{r(n - r)}$'nin bir doğrusal alt uzayıdır. Serbest koordinatları, $j \notin I$ ve $j > i_l$ olan $x_{lj}$'lerdir, dolayısıyla bunlardan $d(I)$ tane vardır.
2. Her $W$'nin tek bir sıçrama kümesi vardır.
3. *Neyi sayıyoruz?* $W$'nin, ortak bir çarpanla çarptıktan sonra, $\mathbb{F}_q$ içinde Plücker koordinatları olsun. $W$'yi içeren bir $G_I$ haritasında $X$ matrisinin elemanları $\pm p_J/p_I$ ya da $0$ ya da $1$'dir. Demek ki $W$'nin $\mathbb{F}_q^n$ içinde bir tabanı vardır. Tersine, $\mathbb{F}_q^n$'nin $r$ boyutlu bir alt uzayının $\mathbb{F}_q$ üzerinde indirgenmiş bir basamak matrisi vardır ve bu matris $\mathrm{Gr}(r, n)$'nin koordinatları $\mathbb{F}_q$ içinde olan bir noktasını verir. İndirgenmiş basamak matrisi alt uzay tarafından belirlenir. Demek ki $\mathbb{F}_q^n$'nin $r$ boyutlu alt uzaylarını sayıyoruz.

   *İki sayım.* 1. madde gereğince bunların $q^{d(I)}$ tanesinin pivotları $I$ içindedir. Bu, toplamı verir. Çarpım için, $\mathbb{F}_q^n$'deki $r$ bağımsız vektörden oluşan listeleri sayın. $i$ vektörden sonra gelen vektör, $q^i$ elemanlı bir uzayın dışında olmalıdır. Demek ki $\prod_{i = 0}^{r - 1} (q^n - q^i)$ liste vardır. Her alt uzayın, tabanları olarak böyle $\prod_{i = 0}^{r - 1} (q^r - q^i)$ listesi vardır.
:::

::: example ex:grsm-count (Sonlu bir cisim üzerinde uzaydaki doğrular)
$C_{\{ 0, 1 \}}$ için $C_{01}$ yazarız, ötekiler için de böyle yaparız. $\mathrm{Gr}(2, 4)$ için $d(I)$ sayıları şunlardır:
$$ d(01) = 4 , \quad d(02) = 3 , \quad d(03) = d(12) = 2 , \quad d(13) = 1 , \quad d(23) = 0 . $$
Demek ki $\mathbb{F}_q$ üzerinde $\mathbb{P}^3$ içindeki doğruların sayısı şudur:
$$ q^4 + q^3 + 2q^2 + q + 1 = (q^2 + 1)(q^2 + q + 1) . $$ {#eq:grsm-lines-count}
Çarpım formülü de aynısını verir: $(q^4 - 1)(q^4 - q)/((q^2 - 1)(q^2 - q)) = (q^2 + 1)(q^3 - 1)/(q - 1)$. $q = 2, 3, 4, 5$ için bunlar $35$, $130$, $357$ ve $806$ doğrudur (@fig:grsm-count). `examples/G7/grassmannian` içindeki program $q = 2$ ve $q = 3$ için bütün nokta ikililerini listeler, Plücker koordinatlarını hesaplar ve $35$ ve $130$ farklı doğru bulur.
:::

::: figure fig:grsm-count {fig=g7-grsm-count width=0.85}
$\mathbb{F}_q$ üzerinde $\mathbb{P}^3$'ün, Schubert hücrelerine göre sınıflandırılmış doğruları. Her şerit hücrelerin paylarını gösterir, toplam sayı ise sağdadır. Açık hücrenin payı $q$ ile büyür.
:::

## Bir doğrunun altı konumu

$\mathbb{P}^3$'ün doğruları için @eq:grsm-flag bayrağı, bir düzlemdeki bir doğrunun üzerindeki bir noktadan oluşur:
$$ P = [e_3] , \qquad M = \{ x_0 = x_1 = 0 \} , \qquad H = \{ x_0 = 0 \} , \qquad P \in M \subset H . $$
Bir $L$ doğrusunun hücresi, $L$'nin bu bayrağa göre nasıl durduğunu söyler. Örneğin $L \in C_{12}$ şu demektir: $L$, $H = \mathbb{P}(E_1)$ içinde bulunur, $M = \mathbb{P}(E_2)$'yi tek bir noktada keser ve $P$'yi içermez. Schubert varyeteleri daha zayıf koşullarla verilir.

| Hücre | $d(I)$ | $C_I$ hücresindeki $L$ doğruları | $X_I$ kapanışındaki $L$ doğruları |
| --- | --- | --- | --- |
| $C_{01}$ | $4$ | $L \cap M = \emptyset$ | bütün doğrular |
| $C_{02}$ | $3$ | $L$, $M$'yi tek bir noktada keser, bu nokta $P$ değildir ve $L \not\subset H$ | $L$, $M$'yi keser |
| $C_{03}$ | $2$ | $P \in L$, $L \not\subset H$ | $P \in L$ |
| $C_{12}$ | $2$ | $L \subset H$, $P \notin L$ | $L \subset H$ |
| $C_{13}$ | $1$ | $P \in L \subset H$, $L \ne M$ | $P \in L \subset H$ |
| $C_{23}$ | $0$ | $L = M$ | $L = M$ |

Son sütun için kapanışlar gerekir. İki kümenin elemanları da artan sırada olmak üzere, bütün $l$'ler için $j_l \ge i_l$ ise $J \ge I$ yazın. $\{ 0, 1, 2, 3 \}$'ün iki elemanlı alt kümeleri için bu, büyük kümeler aşağıda olmak üzere, @fig:grsm-cells içindeki sıralamadır.

::: proposition prop:grsm-closure (Hücrelerin kapanışları) {lean="none: Mathlib has no Zariski topology on the Grassmannian, so the closures of the Schubert cells have no statement there"}
1. Her $I$ kümesi için $J \ge I$ olan $C_J$ hücrelerinin birleşimi $\mathrm{Gr}(r, n)$ içinde kapalıdır. Bu birleşim, $J \ge I$'yı sağlamayan bütün $J$'ler için $p_J = 0$ olan noktalardan oluşur. $X_I$'yı içerir.
2. $\mathrm{Gr}(2, 4)$ için bu birleşim $X_I$'ya eşittir.
:::

::: proof
1\. maddeyi ispatlayalım. 2. madde @exr:grsm-closure alıştırmasıdır.

$W \in C_I$'nın indirgenmiş basamak matrisi $X$ olsun ve $J$, bir $l$ için $j_l < i_l$ olan bir küme olsun. $X$'in $l, \dots, r$ satırlarında, $i_l$'den önceki sütunlardaki bütün elemanlar $0$'dır. Demek ki $J$ sütunlarından oluşan $r \times r$ matriste bu $r - l + 1$ satır, ilk $l$ sütunda $0$'dır. Bunların geriye en çok $r - l$ sütunu kalır, dolayısıyla bağımlıdırlar ve $p_J(W) = 0$'dır. Bu nedenle $C_I$ üzerinde $p_J \ne 0$ yalnızca $J \ge I$ için olanaklıdır. Öte yandan $p_I(W) = 1$'dir.

$Z_I$, bütün $J \not\ge I$'ler için $p_J = 0$ olan noktaların kapalı kümesi olsun. $I' \ge I$ olan bir $C_{I'}$ hücresinin bir $W$ noktası $Z_I$ içindedir: $p_J(W) \ne 0$ ise $J \ge I' \ge I$ olur. $I' \not\ge I$ olan bir $C_{I'}$ hücresinin bir $W$ noktası $Z_I$ içinde değildir, çünkü $p_{I'}(W) \ne 0$'dır. Demek ki $Z_I$, önermedeki birleşimdir. $C_I$'yı içerir ve kapalıdır, dolayısıyla $X_I$'yı içerir.
:::

Her hücre, bir afin uzaya izomorf olduğundan, pürüzsüzdür. Ama bir Schubert varyetesi tekil olabilir: $M$'yi kesen doğruların kümesi olan $X_{02}$'nin $M$'de bir tekil noktası vardır (@exr:grsm-cone).

::: check chk:grsm-schubert
1. $[0 : 1 : 1 : 0]$ ve $[0 : 1 : 0 : 1]$'den geçen doğru hangi hücrededir? İndirgenmiş basamak matrisi nedir?
2. $\mathrm{Gr}(2, 5)$ için $d(I)$ sayılarını listeleyin ve $\mathbb{F}_2$ üzerinde $\mathbb{P}^4$ içindeki doğruların sayısını iki yolla bulun.
3. $\mathbb{F}_q$ üzerinde kaç doğru, $\mathbb{P}^3$ içindeki sabit tutulan $M$ doğrusunu, $M$'nin kendisi de sayılmak üzere, keser? Hücreleri kullanın.
:::
