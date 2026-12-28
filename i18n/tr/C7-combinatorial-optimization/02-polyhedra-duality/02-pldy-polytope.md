---
title: Bir problemin politopu
source: content/C7-combinatorial-optimization/02-polyhedra-duality/02-pldy-polytope.md
source_hash: "e3902da3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dört kasabayı (1, 2, 3, 4) ve aralarındaki altı yolu alın. Bir mükemmel eşleme kasabaları iki çifte ayırır. Bunun üç yolu vardır: $\{12, 34\}$, $\{13, 24\}$ ve $\{14, 23\}$. Yolların maliyetleri şunlar olsun.

| yol | 12 | 13 | 14 | 23 | 24 | 34 |
| --- | --- | --- | --- | --- | --- | --- |
| maliyet | 3 | 2 | 5 | 1 | 2 | 4 |

Üç eşlemenin maliyetleri 7, 4 ve 6'dır, dolayısıyla ikincisi en iyisidir. Böyle bir soru için doğrusal programlamayı kullanmak üzere her eşlemeyi bir noktaya dönüştürürüz.

## Noktalar olarak kümeler

::: definition def:pldy-incidence-vector (Geliş vektörü)
$E$ sonlu bir küme ve $F \subseteq E$ olsun. $e \in F$ için $\chi^F_e = 1$ ve $e \in E \setminus F$ için $\chi^F_e = 0$ olan $\chi^F \in \mathbb{R}^E$ vektörüne $F$'nin **geliş vektörü** (incidence vector) denir. $x \in \mathbb{R}^E$ için $x(F) = \sum_{e \in F} x_e$ yazarız.
:::

$\mathbb{R}^E$'nin koordinatlarının adları $E$'nin elemanlarıdır. Örnekte $E$ altı yolun kümesidir ve üç eşleme şunlardır:
$$ (1, 0, 0, 0, 0, 1), \qquad (0, 1, 0, 0, 1, 0), \qquad (0, 0, 1, 1, 0, 0) $$
Koordinatların sırası $12, 13, 14, 23, 24, 34$'tür. Maliyetleri, çarpanları ve öbür katsayı vektörlerini satır olarak, noktaları sütun olarak yazarız. Demek ki $cx = \sum_e c_e x_e$ bir sayıdır ve
$$ c \chi^F = c(F) = \sum_{e \in F} c_e $$
$F$'nin maliyetidir. *Bir kümenin maliyeti, geliş vektörünün doğrusal bir fonksiyonudur.* Bundan sonraki her şeyin nedeni budur.

::: definition def:pldy-polytope-of-problem (Bir problemin politopu)
$\mathcal{F}$, sonlu bir $E$ kümesinin alt kümelerinden oluşan bir aile, yani bir problemin bir örneğinin olurlu kümeleri olsun (@def:gopt-problem). *Problemin politopu* şudur:
$$ P_{\mathcal{F}} = \operatorname{conv} \{ \chi^F : F \in \mathcal{F} \} \subseteq \mathbb{R}^E . $$
$\mathcal{F}$ boşsa bu politop boştur.
:::

$\mathcal{F}$ sonlu bir aile olduğundan bu, C4'teki anlamda bir [[polytope|politop]]tur. Sıradaki önerme, maliyeti doğrusal olan bir problem için doğru nesnenin bu olduğunu söyler.

::: proposition prop:pldy-linear-over-hull (Bir örtü üzerinde doğrusal bir fonksiyon) {lean="none: exercise exr:pldy-lean-hull-min proves a part"}
1. $S \subseteq \mathbb{R}^n$ sonlu olsun ve boş olmasın, $c$ de bir satır vektörü olsun. O zaman $\min \{cx : x \in \operatorname{conv} S\}$ vardır ve $\min \{cs : s \in S\}$'ye eşittir. $\operatorname{conv} S$'nin değeri en küçük olan noktaları, $S$'nin bu değeri alan noktalarının örtüsünü oluşturur. Aynısı maksimum için de geçerlidir.
2. $\mathcal{F}$, sonlu bir $E$ kümesinin alt kümelerinden oluşan bir aile olsun. $P_{\mathcal{F}}$'nin köşeleri $F \in \mathcal{F}$ olan $\chi^F$ geliş vektörleridir ve bunların her biri bir köşedir.
:::

::: proof
1. $\mu = \min \{cs : s \in S\}$ olsun. Bu, sonlu sayıda sayının minimumudur. Bir $x \in \operatorname{conv} S$ noktası, $\lambda_s \ge 0$ ve $\sum_s \lambda_s = 1$ olmak üzere bir $x = \sum_{s \in S} \lambda_s s$ dışbükey bileşimidir. Demek ki
$$ cx - \mu = \sum_{s \in S} \lambda_s (cs - \mu) \ge 0 , $$
çünkü her terim en az 0 olan iki sayının çarpımıdır. $\mu$ değerine $S$'nin bir noktasında ulaşılır. Toplam ancak ve ancak $cs > \mu$ olan her $s$ için $\lambda_s = 0$ ise 0'dır. O zaman $x$, $cs = \mu$ olan noktaların örtüsündedir. Tersine, bu örtüdeki her $x$ için $cx = \mu$'dür. Maksimum için $-c$ alın.
2. Önce $F \in \mathcal{F}$ olsun ve $\chi^F$, $p, q \in P_{\mathcal{F}}$ noktalarının orta noktası olsun. $P_{\mathcal{F}}$'nin bütün noktalarının koordinatları 0 ile 1 arasındadır. Böyle iki sayının ortalaması yalnızca ikisi de 0 ise 0'dır ve yalnızca ikisi de 1 ise 1'dir. Demek ki $p = q = \chi^F$'dir ve $\chi^F$ bir köşedir. Şimdi $x$ bir köşe olsun ve onu $x = \sum_F \lambda_F \chi^F$ dışbükey bileşimi olarak yazın. $\lambda_G > 0$ olan bir $G$ kümesi alın. $\lambda_G = 1$ ise $x = \chi^G$'dir. $\lambda_G < 1$ ise $r = \sum_{F \ne G} \frac{\lambda_F}{1 - \lambda_G} \chi^F \in P_{\mathcal{F}}$ olmak üzere $x = \lambda_G \chi^G + (1 - \lambda_G) r$'dir. $x$ bir köşe olduğundan $\chi^G = r = x$ olur.
:::

@fig:pldy-hull örneği gösterir. Geliş vektörlerinin herhangi ikisi dört koordinatta 1 kadar farklıdır, dolayısıyla uzaklıkları $\sqrt{4} = 2$'dir. Politop altı boyutlu bir uzayda bulunur, ama düz bir üçgendir.

::: figure fig:pldy-hull {fig=c7-pldy-hull width=0.9}
Dört köşeli tam çizgenin üç mükemmel eşlemesi, $\mathbb{R}^6$'da kenarı 2 olan bir üçgenin köşeleri olarak. Kesikli doğrular maliyeti aynı olan noktaları birleştirir. 7 maliyeti sol köşededir ve maliyet okun yönünde düşer; son doğru üçgene, maliyeti 4 olan $\{13, 24\}$ eşlemesinde değer.
:::

## Doğru eşitsizlik sistemi

Şimdi $cx$'in bir politop üzerindeki en küçük değerini arıyoruz. Politop için bir eşitsizlik sistemi biliyorsak bir doğrusal program bunu yapar. @prop:cvxs-minkowski-weyl-bounded gereğince sonlu sayıda satırı olan bir sistem vardır, ama onu bütün bir problem ailesi için nasıl buluruz? İşin kolay bir yarısı ve zor bir yarısı vardır. Her olurlu kümenin sağladığı doğrusal koşullar yazın ve $Q$, bu koşulları sağlayan bütün $x$'lerin kümesi olsun. O zaman $Q$ her $\chi^F$'yi içerir ve $Q$ dışbükey olduğundan $P_{\mathcal{F}} \subseteq Q$'dur. Demek ki $cx$'in $Q$ üzerindeki en küçük değeri bir gevşetmenin değeridir (@def:gopt-relaxation). Zor yarı $Q \subseteq P_{\mathcal{F}}$'dir, yani “hiçbir eşitsizlik eksik değil” iddiasıdır. Bu cildin çokyüzlüleri için köşeleri kullanırız.

::: corollary cor:pldy-right-system (Bir sistem ne zaman doğrudur) {lean="none: a short consequence of the proposition"}
$Q = \{x \in \mathbb{R}^E : Ax \le b\}$ sınırlı olsun ve $Q$'nun köşeleri tam olarak $F \in \mathcal{F}$ olan $\chi^F$ vektörleri olsun. O zaman $Q = P_{\mathcal{F}}$'dir. $Q$'nun her köşesi bir tam sayı noktasıysa, $Q \subseteq [0, 1]^E$ ise ve $Q$'nun tam sayı noktaları $F \in \mathcal{F}$ olan $\chi^F$ vektörleriyse, yine $Q = P_{\mathcal{F}}$'dir.
:::

::: proof
@prop:cvxs-minkowski-weyl-bounded gereğince sınırlı bir çokyüzlü, köşelerinin örtüsüdür. Bu birinci iddiayı verir. İkinci durumda $Q$'nun her köşesi $Q$'nun bir tam sayı noktasıdır, dolayısıyla bir $\chi^F$'dir ve $Q \subseteq P_{\mathcal{F}}$'dir. Öbür kapsama, $Q$ dışbükey olduğu ve her $\chi^F$'yi içerdiği için geçerlidir.
:::

::: example ex:pldy-k4 (Dört kasabanın mükemmel eşlemeleri)
Bir mükemmel eşlemenin her $v$ köşesinde tam olarak bir ayrıtı vardır. $\delta(v)$, $v$'deki ayrıtların kümesi olsun. Demek ki geliş vektörleri şunları sağlar:
$$ x(\delta(v)) = 1 \quad (v = 1, 2, 3, 4), \qquad x \ge 0 . $$
Bu sistem doğru mudur? Denklemler şunlardır:
$$ \begin{aligned} x_{12} + x_{13} + x_{14} &= 1, & \quad x_{12} + x_{23} + x_{24} &= 1, \\ x_{13} + x_{23} + x_{34} &= 1, & \quad x_{14} + x_{24} + x_{34} &= 1 . \end{aligned} $$
İlk ikisini toplayın ve son ikisini çıkarın. Bu $2x_{12} - 2x_{34} = 0$, dolayısıyla $x_{12} = x_{34}$ verir. Aynı şekilde $x_{13} = x_{24}$ ve $x_{14} = x_{23}$'tür. Demek ki bir çözümde yalnızca üç serbest sayı vardır: hepsi en az 0 ve toplamları 1 olan $\alpha = x_{12}$, $\beta = x_{13}$ ve $\gamma = x_{14}$. O zaman
$$ x = \alpha\, \chi^{\{12, 34\}} + \beta\, \chi^{\{13, 24\}} + \gamma\, \chi^{\{14, 23\}} $$
üç eşlemenin bir dışbükey bileşimidir. Sistem doğrudur.
:::

Aynı sistem 6 köşeli tam çizge için yanlıştır. Ortak köşesi olmayan iki üçgen alın ve bunların altı ayrıtında $x_e = 1/2$, öbür dokuz ayrıtta $x_e = 0$ olsun. O zaman her köşenin toplamı 1'dir. Ama 6 köşeli bir mükemmel eşlemenin iki üçgen arasındaki ayrıtlarının sayısı tek sayıdır, dolayısıyla en az birdir. Demek ki aralarındaki dokuz ayrıtın $D$ kümesi için $x(D) \ge 1$ geçerlidir, bizim noktamızda ise $x(D) = 0$'dır. Bölüm 6 eksik olan eşitsizlikleri bulur.

::: check chk:pldy-polytope
1. $E = \{1, 2, 3\}$ olsun ve $\mathcal{F}$, tam olarak iki elemanlı kümelerin ailesi olsun. Üç geliş vektörünü yazın ve politop için bir denklem ve eşitsizlik sistemi bulun.
2. Yolların hangi maliyetleri, dört kasabanın üç eşlemesinin hepsini aynı anda optimal yapar? Maliyetleri birbirinden farklı olan bir örnek verin.
3. $\mathcal{F}$ ailesi boş değildir ve her $F \in \mathcal{F}$ için $c(F) \ge 5$'tir. Neden her $x \in P_{\mathcal{F}}$ için $cx \ge 5$'tir?
:::
