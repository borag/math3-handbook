---
title: Bir cisim üzerinde vektör uzayları
source: content/A2-advanced-linear-algebra/01-vector-spaces/index.md
source_hash: "40081f4d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{F}_3$ cismi üzerindeki düzlemin dokuz noktası vardır. Her koordinat 0, 1 ya da 2'dir ve aritmetik, 3'e bölümden kalanların aritmetiğidir. Orijinden geçen bir doğru, sıfırdan farklı bir vektörün $t(a, b)$ katlarının kümesidir, dolayısıyla üç noktası vardır. @fig:fld-opening içindeki resim, bu düzlemde orijinden geçen dört doğruyu gösteriyor. Doğrular kopuk görünür, çünkü bir doğru kareyi bir kenardan terk eder ve karşı kenardan geri girer. Ama her biri A1 anlamında bir alt uzaydır: $0$'ı içerir, toplamlar ve katlar altında kapalıdır.

::: figure fig:fld-opening {fig=a2-fld-opening width=0.95}
$\mathbb{F}_3$ üzerindeki düzlem. (a) Dokuz nokta ve orijinden geçen dört doğru: $(1, 0)$, $(0, 1)$, $(1, 1)$ ve $(1, 2)$ vektörlerinin katları. $(1, 2)$ doğrusu kareyi terk edip geri girdiği için iki parça olarak çizilmiştir. (b) $y = 2x$ gerçek doğrusu $(0, 0)$, $(1, 2)$ ve $(2, 4)$ noktalarından geçer. 3 modülünde $(2, 4)$ noktası $(2, 1)$ olur. Bu, $\mathbb{F}_3$ üzerinde $(1, 2)$ doğrusunun üçüncü noktasıdır.
:::

A1, $\mathbb{R}$ dışındaki cisimleri yalnızca Kısım 4.7'de, $\mathbb{F}_2$ üzerindeki bir kod için kullandı. Bu cilt en baştan herhangi bir cisim üzerinde çalışır ve A1'in çoğu değişmeden aktarılır. İki şey yenidir. Sonlu bir cisim sonlu uzaylar verir, bu yüzden vektörleri, doğruları ve alt uzayları sayabiliriz. Ayrıca bir uzayın, polinomlarda ve dizilerde olduğu gibi, sonlu bir tabanı olmayabilir. O zaman taban için sonsuz aileler gerekir ve varlığı bir küme teorisi aksiyomuna, Zorn lemmasına dayanır.

Bölüm önce $\mathbb{F}_p$ sonlu cisimlerini kurar ve bir cismin karakteristiğini tanımlar. Sonra bağımsızlığı ve tabanları herhangi bir kümeyle indislenen ailelere genişletir, Zorn lemması ile her uzayın bir tabanı olduğunu ispatlar ve herhangi iki tabanın aynı büyüklükte olduğunu gösterir. Son iki kısım $V$'den $W$'ye giden doğrusal dönüşümleri tek bir uzayda toplar ve cismin değişmesine izin verir. O zaman $\mathbb{C}^n$, $\mathbb{R}$ üzerinde $2n$ boyutlu bir uzay olur ve bir sonlu cismin eleman sayısı bir asalın kuvvetidir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{F}_p$ içinde hesap yapmak, genişletilmiş Öklid algoritması ile elemanların terslerini bulmak ve $\mathbb{Z}/n\mathbb{Z}$'nin ancak ve ancak $n$ asal olduğunda bir cisim olduğunu ispatlamak;
- bir cismin karakteristiğini ve asal cismini bulmak;
- $\mathbb{F}_p$ ve $\mathbb{Q}$ üzerinde doğrusal denklem sistemlerini çözmek ve rankları bulmak, tam sayılardan oluşan bir matrisin rankının neden cisme bağlı olabileceğini açıklamak;
- sonsuz bir kümeyle indislenen vektör aileleriyle ve sonlu destekli bileşimlerle çalışmak;
- Zorn lemmasını ifade etmek ve onunla her vektör uzayının bir tabanı olduğunu ispatlamak;
- bir uzayın iki tabanının kardinalitelerinin aynı olduğunu ispatlamak ve $\mathbb{R}$'nin $\mathbb{Q}$ üzerinde sayılamaz boyutlu olduğunu göstermek;
- $\mathbb{F}_q^n$ içindeki $k$ boyutlu alt uzayları saymak;
- $\operatorname{Hom}(V, W)$'ye vektör uzayı yapısını vermek ve boyutunu bulmak;
- skalerler cismini değiştirmek ve kule yasası ile bir sonlu cismin elemanlarını saymak.

## Ön koşullar

A1'den şunlara ihtiyacınız var: [[vector-space|vektör uzayları]] ve [[subspace|alt uzaylar]] (Bölüm 4), bir [[field|cismin]] tanımı ve $\mathbb{F}_2$ cismi (Kısım 4.7), [[linear-independence|bağımsızlık]], [[basis|tabanlar]] ve [[dimension|boyut]] (Bölüm 5), ayrıca [[linear-map|doğrusal dönüşümler]] ve onların [[matrix-of-map|matrisleri]] (Bölüm 6). İspatlar üzerine eşlik eden ciltten şunlara ihtiyacınız var: [[congruence>|denklikler]] ve [[bezout-identity>|Bézout özdeşliği]] (Bölüm 8 ve 9), [[indexed-family>|indisli aileler]], [[partial-order>|kısmi sıralamalar]] ve [[maximal-element>|maksimal elemanlar]] (Bölüm 6), ayrıca [[countable-set>|sayılabilir kümeler]] ve [[cardinality>|kardinalite]] (Bölüm 10).
