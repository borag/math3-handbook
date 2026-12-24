---
title: Enerji
source: content/D7-extremal-combinatorics/04-regularity-lemma/03-szrl-energy.md
source_hash: "a6d8d28c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bütün köşeleri, parça ikililerinin hemen hemen hepsi düzenli olacak biçimde parçalara ayırmak istiyoruz. İlerlemeyi bir sayı, yani enerji ölçecek.

## Düzenli bölüntüler

$\mathcal{P} = \{V_1, \dots, V_k\}$, $V$ köşe kümesinin bir bölüntüsü olsun. $i = j$ durumuna da izin vererek $k^2$ sıralı ikilinin, yani $(V_i, V_j)$ ikililerinin hepsine bakarız. Matriste bunlar $k^2$ bloktur. $(V_i, V_j)$ ikilisinin bloğu, matrisin $\lvert V_i \rvert \, \lvert V_j \rvert / n^2$ kadarlık payını kaplar. Bu sayıya ikilinin *ağırlığı* deriz. Bütün ikililerin ağırlıklarının toplamı 1'dir.

::: definition def:szrl-regular-partition (Düzenli bölüntü)
$\varepsilon > 0$ olsun. $n$ köşeli bir çizgenin köşe kümesinin bir $\mathcal{P} = \{V_1, \dots, V_k\}$ bölüntüsüne, aşağıdaki koşul sağlanıyorsa $\varepsilon$ parametreli bir **düzenli bölüntü** (regular partition) ya da *$\varepsilon$-düzenli* denir:
$$ \sum_{(i, j) \in I} \lvert V_i \rvert \, \lvert V_j \rvert \le \varepsilon n^2 , $$
burada $I$, $(V_i, V_j)$ ikilisinin $\varepsilon$-düzenli olmadığı $(i, j)$ sıralı ikililerinin kümesidir.
:::

Demek ki kötü bloklar matrisin en çok $\varepsilon$ kadarlık payını kaplayabilir. $(V_i, V_i)$ ikilileri de sayılır. Tek köşeli parçalara bölüntü her $\varepsilon > 0$ için $\varepsilon$-düzenlidir, çünkü bloklarının her biri bir hücredir.

$\mathcal{Q}$ bölüntüsünün her parçası $\mathcal{P}$ bölüntüsünün bir parçasının alt kümesiyse, $\mathcal{Q}$ bölüntüsü $\mathcal{P}$ bölüntüsünü *inceltir* deriz. Birkaç bölüntünün *ortak inceltmesi*, her birinden bir parça alınarak elde edilen boş olmayan bütün kesişimlerden oluşur.

## Enerji

::: definition def:szrl-energy (Bir bölüntünün enerjisi)
$n \ge 1$ köşeli bir çizgenin köşe kümesinin bir $\mathcal{P} = \{V_1, \dots, V_k\}$ bölüntüsü verilsin. Bu **bölüntünün enerjisi** (energy of a partition) şudur:
$$ q(\mathcal{P}) = \sum_{i=1}^k \sum_{j=1}^k \frac{\lvert V_i \rvert \, \lvert V_j \rvert}{n^2} \, d(V_i, V_j)^2 . $$
:::

Enerji, tonların karelerinin bütün matris üzerinden alınan ortalamasıdır. Dolayısıyla şu geçerlidir:
$$ 0 \le q(\mathcal{P}) \le 1 . $$ {#eq:szrl-energy-range}

Neden kareler? Yoğunlukların kendilerinin ağırlıklı ortalaması, @eq:szrl-density-mean gereğince her bölüntü için $d(V, V)$'dir. Bu ortalama ilerlemeyi gösteremez. Karelerin ortalaması ise bloklar yoğun ve seyrek bölgeleri birbirinden ayırdığında büyüktür.

::: example ex:szrl-checkerboard (1/4'ten 1/2'ye)
$(A, B)$, @fig:szrl-regular-pair içindeki ikinci ikili olsun; $A = A_1 \cup A_2$ ve $B = B_1 \cup B_2$ yarılara ayrılmış olsun. $(A_1, B_1)$ ve $(A_2, B_2)$ ikililerinin yoğunluğu 1, öbür ikisinin yoğunluğu 0'dır. Yalnızca bu bloğa bakarız ve alanını 1 alırız. Ayırmadan önce enerji $\left( \frac{1}{2} \right)^2 = \frac{1}{4}$'dir. Ayırmadan sonra alanı $\frac{1}{4}$ olan dört blok vardır ve enerji $\frac{1}{4} \left( 1^2 + 0^2 + 0^2 + 1^2 \right) = \frac{1}{2}$'dir. Enerji iki katına çıkmıştır, ortalama yoğunluk ise önceki gibi $\frac{1}{2}$'dir. Bu, $\frac{1}{2}$ ortalaması için olabilecek en büyük değerdir, çünkü her $d$ yoğunluğu için $d^2 \le d$ olur.
:::

@fig:szrl-energy enerjiyi bir alan olarak gösteriyor. Ağırlığı $w$ ve yoğunluğu $d$ olan bir blok, kenarları $w$ ve $d^2$ olan bir dikdörtgen verir.

::: figure fig:szrl-energy {fig=d7-szrl-energy width=1}
Alan olarak enerji. Bir sütunun genişliği bir bloğun ağırlığı, yüksekliği ise $d^2$'dir. (a) Yoğunluğu $\frac{1}{2}$ olan bir blok: alan $0.25$'tir. (b) Bu bloğun yoğunlukları $0.8$, $0.6$, $0.4$ ve $0.2$ olan dört çeyreği: alan $0.30$'dur. (c) Yoğunlukları $1$, $1$, $0$, $0$ olan dört çeyrek: alan $0.50$'dir. Kesikli çizginin yüksekliği $0.25$'tir. Ortalama yoğunluk her zaman $\frac{1}{2}$'dir.
:::

## Bir ikiliyi inceltmek

Sıradaki lemma, enerjinin bir blok içindeki değişimi için kesin bir formül verir.

::: lemma lem:szrl-energy-pair (İnceltme altında enerji)
$A$ ve $B$ boş olmayan köşe kümeleri ve $d = d(A, B)$ olsun. $A$ kümesi boş olmayan $A_1, \dots, A_r$ parçalarına, $B$ kümesi de boş olmayan $B_1, \dots, B_s$ parçalarına ayrılmış olsun. O hâlde şu eşitlik geçerlidir:
$$ \sum_{i, j} \lvert A_i \rvert \, \lvert B_j \rvert \, d(A_i, B_j)^2 = \lvert A \rvert \, \lvert B \rvert \, d^2 + \sum_{i, j} \lvert A_i \rvert \, \lvert B_j \rvert \, \big( d(A_i, B_j) - d \big)^2 . $$ {#eq:szrl-energy-pair}
Özel olarak, bir $\mathcal{Q}$ bölüntüsü $\mathcal{P}$ bölüntüsünü inceltiyorsa $q(\mathcal{Q}) \ge q(\mathcal{P})$ olur.
:::

::: proof
$w_{ij} = \lvert A_i \rvert \, \lvert B_j \rvert$ ve $d_{ij} = d(A_i, B_j)$ olsun. Bütün $w_{ij}$ sayılarının toplamı $\lvert A \rvert \, \lvert B \rvert$'dir ve $\sum w_{ij} d_{ij} = e(A, B) = \lvert A \rvert \, \lvert B \rvert \, d$ olur. Buradan şunu buluruz:
$$ \sum_{i,j} w_{ij} (d_{ij} - d)^2 = \sum_{i,j} w_{ij} d_{ij}^2 - 2d \cdot \lvert A \rvert \, \lvert B \rvert \, d + d^2 \lvert A \rvert \, \lvert B \rvert = \sum_{i,j} w_{ij} d_{ij}^2 - \lvert A \rvert \, \lvert B \rvert \, d^2 . $$
Son iddia için bunu $\mathcal{P}$ bölüntüsünün her parça ikilisine, içlerindeki $\mathcal{Q}$ parçalarıyla uygulayın. @eq:szrl-energy-pair eşitliğindeki son toplam negatif değildir. Bütün ikililer üzerinden toplayın ve $n^2$'ye bölün.
:::

Örnekte son toplam $4 \cdot \frac{1}{4} \cdot \left( \frac{1}{2} \right)^2 = \frac{1}{4}$'dir, bu da enerjideki artıştır. Bir ikili düzenli değilse, @fig:szrl-boost içindeki gibi, tanığı nereden kesileceğini gösterir.

::: figure fig:szrl-boost {fig=d7-szrl-boost width=0.95}
Düzenli olmayan bir ikili ve tanığı. (a) 32 ve 32 köşeli, yoğunluğu $d = 0.408$ olan bir $(A, B)$ ikilisi, rastgele bir sırayla. (b) $X$'in satırları ve $Y$'nin sütunları önce gelir, her birinden 12 tane. Çerçeve bu ikiliyi gösterir. (c) Dört bloğun yoğunlukları. Bloğun alanı 1 ise enerjisi kesmeden önce 0.167, kesmeden sonra 0.195'tir.
:::

$(A, B)$ ikilisinin $\varepsilon$-düzenli olmadığını ve tanığının $(X, Y)$ olduğunu varsayalım. $A$'yı $X$ ve $A \setminus X$ kümelerine, $B$'yi $Y$ ve $B \setminus Y$ kümelerine ayırırız ve boş kümeleri dışarıda bırakırız. @eq:szrl-energy-pair eşitliğinin son toplamında $(X, Y)$ ikilisinin terimi şunu sağlar:
$$ \lvert X \rvert \, \lvert Y \rvert \, \big( d(X, Y) - d \big)^2 > \varepsilon \lvert A \rvert \cdot \varepsilon \lvert B \rvert \cdot \varepsilon^2 = \varepsilon^4 \lvert A \rvert \, \lvert B \rvert . $$ {#eq:szrl-gain}
Demek ki ağırlığı $w$ olan düzenli olmayan bir ikili, enerjiyi $\varepsilon^4 w$'den fazla artırır. Sıradaki lemma, düzenli olmayan bütün ikililer için kesmeleri aynı anda yapar.

::: lemma lem:szrl-energy-boost (Enerji artışı)
$0 < \varepsilon \le 1$ olsun, $\mathcal{P} = \{V_1, \dots, V_k\}$, $V$ köşe kümesinin bir bölüntüsü olsun ve $I$, $(V_i, V_j)$ ikilisinin $\varepsilon$-düzenli olmadığı $(i, j)$ sıralı ikililerinin kümesi olsun. O hâlde $\mathcal{P}$ bölüntüsünün en çok $k \, 2^{k+1}$ parçalı öyle bir $\mathcal{Q}$ inceltmesi vardır ki şu eşitsizlik geçerlidir:
$$ q(\mathcal{Q}) \ge q(\mathcal{P}) + \varepsilon^4 \sum_{(i, j) \in I} \frac{\lvert V_i \rvert \, \lvert V_j \rvert}{n^2} . $$ {#eq:szrl-boost}
Özel olarak, $\mathcal{P}$ bölüntüsü $\varepsilon$-düzenli değilse $q(\mathcal{Q}) > q(\mathcal{P}) + \varepsilon^5$ olur.
:::

::: proof
Plan: düzenli olmayan her ikili için bir tanık seçeriz ve her parçayı, ona değen bütün tanıklarla keseriz. Hiçbir kesme bir başkasının kazancını yok etmez, çünkü enerji inceltme altında azalmaz.

$I$ kümesindeki $i \le j$ olan her ikili için bir $X_{ij} \subseteq V_i$, $Y_{ij} \subseteq V_j$ tanığı seçin. $(j, i)$ ikilisi de $I$ kümesindedir ve $(Y_{ij}, X_{ij})$ onun için bir tanıktır, çünkü $d(X, Y) = d(Y, X)$ olur. Bir $V_i$ parçası, seçilen kümelerden her $j \ne i$ için en çok birini, $j = i$ için en çok ikisini içerir. Demek ki bunlar en çok $k + 1$ kümedir. $V_i$'yi sınıflara ayırın: iki köşe, bu kümelerin aynı olanlarında bulunuyorsa aynı sınıftadır. En çok $2^{k+1}$ sınıf vardır ve seçilen her küme sınıfların bir birleşimidir. $\mathcal{Q}$, bütün parçaların boş olmayan sınıflarından oluşsun. En çok $k \, 2^{k+1}$ parçası vardır.

Tanığı $(X, Y)$ olan bir $(i, j) \in I$ ikilisini sabit tutalım. $\mathcal{Q}$ bölüntüsünün $V_i$ içindeki parçaları $X$ ve $V_i \setminus X$ bölüntüsünü, $V_j$ içindeki parçaları da $Y$ ve $V_j \setminus Y$ bölüntüsünü inceltir. $(V_i, V_j)$ ikilisinden bu en çok dört bloğa, sonra da $\mathcal{Q}$ bölüntüsünün bloklarına geçeriz. @lem:szrl-energy-pair ve @eq:szrl-gain gereğince, $\lvert A \rvert \, \lvert B \rvert \, d(A, B)^2$ ifadesinin $(V_i, V_j)$ içindeki bloklar üzerinden toplamı birinci adımda en az $\varepsilon^4 \lvert V_i \rvert \, \lvert V_j \rvert$ kadar artar, ikinci adımda ise azalmaz. $I$ kümesinin dışındaki bir ikili için bu toplam azalmaz. Bütün ikililer üzerinden toplayın ve $n^2$'ye bölün. Bu, @eq:szrl-boost eşitsizliğidir. $\mathcal{P}$ bölüntüsü $\varepsilon$-düzenli değilse $I$ üzerinden toplam $\varepsilon$'dan büyüktür.
:::

Bir adımda $k$ parça $k \, 2^{k+1}$ parçaya dönüşebilir. @sec:szrl-bounds kısmındaki çok büyük sayıların nedeni budur.

::: check chk:szrl-energy
1. Bir çizgenin köşe kümesi eşit büyüklükte $V_1$ ve $V_2$ kümelerine ayrılmıştır; $d(V_1, V_1) = d(V_2, V_2) = 0.2$ ve $d(V_1, V_2) = 0.6$ olur. Bunun enerjisini ve tek parçalı bölüntünün enerjisini bulun.
2. @lem:szrl-energy-boost ispatında neden “dört blok” değil de “en çok dört blok” deniyor?
3. $V$'nin hangi bölüntüleri için enerji $d(V, V)^2$'ye eşittir?
:::
