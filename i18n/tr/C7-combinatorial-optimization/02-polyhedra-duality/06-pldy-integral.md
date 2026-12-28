---
title: Tam sayılı çokyüzlüler
source: content/C7-combinatorial-optimization/02-polyhedra-duality/06-pldy-integral.md
source_hash: "9b085c18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Satırları $x_1 + x_2 \le 1$, $x_1 - x_2 \le 1$ ve $-x_1 \le 0$ olan çokyüzlüye bakın. Bu bir üçgendir. Her satır çifti bir köşe verir: $(1, 0)$, $(0, 1)$ ve $(0, -1)$. Üçü de tam sayı noktasıdır, dolayısıyla bu üçgen üzerindeki her doğrusal programın tam sayılı bir optimal çözümü vardır. Şimdi bir satırı $2x_1 + x_2 \le 1$ olarak değiştirin. Köşeler $(2/3, -1/3)$, $(0, 1)$ ve $(0, -1)$ olur ve bu özellik yitirilir.

## Tanım

::: definition def:pldy-integral-polyhedron (Tam sayılı çokyüzlü)
Bir $P \subseteq \mathbb{R}^n$ çokyüzlüsünün her minimal yüzü $\mathbb{Z}^n$'nin bir noktasını içeriyorsa $P$ bir **tam sayılı çokyüzlü**dür (integral polyhedron).
:::

Bir politop için bu, her köşenin bir tam sayı noktası olduğunu söyler. Boş çokyüzlünün minimal yüzü yoktur, dolayısıyla tam sayılıdır. Köşesi olmayan bir çokyüzlü tam sayılı olabilir: düzlemdeki $0 \le x_1 \le 1$ şeridinin minimal yüzleri $x_1 = 0$ ve $x_1 = 1$'dir ve ikisi de tam sayı noktaları içerir. Düzlemdeki $2x_1 = 1$ doğrusu tam sayılı değildir.

Bir $P$ çokyüzlüsünün *tam sayı zarfı* $P_I = \operatorname{conv}(P \cap \mathbb{Z}^n)$'dir. Bir politop ancak ve ancak $P = P_I$ ise tam sayılıdır. Çünkü köşeleri tam sayı noktalarıysa $P$, $P \cap \mathbb{Z}^n$'nin bazı noktalarının örtüsüdür. Tersine, $P = P_I$ olsun. O zaman $P$ sonlu bir tam sayı noktaları kümesinin örtüsüdür ve bir örtünün her köşesi bu noktalardan biridir.

@fig:pldy-integer-hull içindeki politopun dört satırı vardır ve tam sayılı değildir. Tam sayı zarfının altı faseti vardır. Yenileri $-x_1 + x_2 \le 1$, $x_2 \le 2$, $x_1 + x_2 \le 4$ ve $x_1 \le 3$'tür ve eski iki eğik satırın hiçbiri bir faset değildir. Bölüm 7 böyle satırların genel bir yöntemle nasıl bulunacağını gösterir.

::: figure fig:pldy-integer-hull {fig=c7-pldy-integer-hull width=0.8}
$x \ge 0$, $-x_1 + 2x_2 \le 3$, $2x_1 + x_2 \le 7$ politopu (açık renk, kesikli sınırlı) ve tam sayı zarfı (koyu, düz sınırlı). Politopun köşeleri $(0, 0)$, $(0, 3/2)$, $(11/5, 13/5)$, $(7/2, 0)$'dır. On tam sayı noktası içerir ve bunların örtüsünün, dolu noktalarla işaretli altı köşesi vardır. Öbür dördünün içi boştur.
:::

Neden tam sayılı bir çokyüzlü isteriz? @cor:pldy-optimal-face gereğince $cx$'in sonlu bir maksimumuna bütün bir minimal yüzde ulaşılır ve bu yüzde bir tam sayı noktası vardır. Demek ki tam sayılı bir çokyüzlü üzerindeki bir doğrusal program tam sayılı problemi çözer.

## Denklemlerin tam sayılı çözümleri

Bir minimal yüz, bir denklem sisteminin çözüm kümesidir. Bu yüzden doğrusal denklemlerin ne zaman tam sayılı bir çözümü olduğunu bilmemiz gerekir. $4x_1 + 6x_2 = 9$ denkleminin yoktur. Onu $1/2$ ile çarpın: tam sayılı $x$ için sol taraf $2x_1 + 3x_2$ bir tam sayıdır, sağ taraf ise $9/2$'dir. Sıradaki lemma, her zaman böyle bir ispat olduğunu söyler.

::: lemma lem:pldy-integer-farkas (Rasyonel denklemlerin tam sayılı çözümleri) {lean="none: not in Mathlib"}
$A$ rasyonel bir matris ve $b$ rasyonel bir sütun olsun. $Ax = b$ sisteminin ancak ve ancak, $yA$'nın bir tam sayı vektörü olduğu her rasyonel $y$ satırı için $yb$ bir tam sayıysa tam sayılı bir $x$ çözümü vardır.
:::

::: proof
$x$ tam sayılı bir çözümse ve $yA$ bir tam sayı vektörüyse $yb = (yA)x$ bir tam sayıdır.

Karşıtı için $y$ üzerindeki koşulu varsayın. Denklemlerin $m$ sayısı üzerinden, bütün $n \ge 0$ bilinmeyen sayıları için tümevarım kullanırız. $m = 0$ için her tam sayı noktası bir çözümdür. $m \ge 1$ olsun ve birinci denklemi $a_1 x = b_1$ olarak yazın. Bir denklemi pozitif bir rasyonel sayıyla çarpabiliriz: bu ne çözümleri ne de koşulu değiştirir, çünkü $y$'nin bileşeni aynı sayıya bölünür. Demek ki $a_1$ bir tam sayı vektörü olsun.

*Bilinmeyenleri değiştirin.* $A$'nın iki sütunuyla şu adımları yapın: yerlerini değiştirin, birinin işaretini değiştirin ya da birinin bir tam sayı katını öbüründen çıkarın. Böyle bir adım $A$'nın yerine $AU$ koyar; burada $U$ ve $U^{-1}$ tam sayılı matrislerdir. $x' = U^{-1}x$ vektörü ancak ve ancak $x$ bir tam sayı vektörüyse bir tam sayı vektörüdür ve $AUx' = Ax$'tir. Ayrıca $yAU$ ancak ve ancak $yA$ bir tam sayı vektörüyse bir tam sayı vektörüdür. Demek ki bir adım ne koşulu ne de tam sayılı bir çözüm olup olmadığı sorusunu değiştirir. Birinci satırda 0'dan farklı iki eleman olduğu sürece, Öklid algoritmasındaki gibi, mutlak değeri küçük olan sütunun bir katını öbüründen çıkarın. Birinci satırdaki mutlak değerlerin toplamı küçülür. Demek ki bu durur ve birinci satır, $d \ge 0$ bir tam sayı olmak üzere $(d, 0, \dots, 0)$ olur. $n = 0$ için satır boştur ve $d = 0$ için olduğu gibi devam ederiz.

*$d = 0$ durumu.* Birinci denklem $0 = b_1$'dir. Her rasyonel $t$ için $y = (t, 0, \dots, 0)$ vektöründe $yA = 0$'dır, dolayısıyla $t b_1$ bir tam sayıdır. Demek ki $b_1 = 0$'dır ve denklem her zaman doğrudur. Öbür $m - 1$ denklem lemmanın koşulunu sağlar ve tümevarımla tam sayılı bir çözümleri vardır.

*$d > 0$ durumu.* $y = (1/d, 0, \dots, 0)$ vektöründe $yA = (1, 0, \dots, 0)$'dır. Demek ki $q = b_1 / d$ bir tam sayıdır ve birinci denklem $x_1 = q$ der. Öbür denklemleri $a' x_1 + A'' x'' = b''$ olarak yazın; burada $a'$ bir sütun, $x''$ ise öbür bilinmeyenlerdir. Geriye $A'' x'' = b'' - q a'$'nü çözmek kalır. Tümevarımı kullanmak için $y''$ rasyonel olsun ve $y'' A''$ bir tam sayı vektörü olsun. $t = -y'' a' / d$ ve $y = (t, y'')$ olsun. O zaman $yA = (td + y'' a', \ y'' A'') = (0, y'' A'')$ bir tam sayı vektörüdür. Koşul gereğince $yb = t b_1 + y'' b'' = y''(b'' - q a')$ sayısı bir tam sayıdır. Demek ki küçülen sistem koşulu sağlar ve tümevarımla tam sayılı bir $x''$ çözümü vardır. $x_1 = q$ ile birlikte bu, sistemi çözer.
:::

İspat, $Ax = b$'nin hiç çözümü olmadığı durumu kapsar. O zaman bazı adımlardan sonra $b_1 \ne 0$ olan bir $0 = b_1$ denklemi vardır ve koşul, bu denklem üzerinde $y = 1/(2b_1)$ için bozulur. İspat aynı zamanda bir algoritmadır. @exr:pldy-hermite onu matrisler için bir normal biçime dönüştürür.

## Edmonds ve Giles teoremi

::: theorem thm:pldy-edmonds-giles (Edmonds ve Giles) {lean="none: not in Mathlib"}
$A$ ve $b$ rasyonel olmak üzere $P = \{x \in \mathbb{R}^n : Ax \le b\}$ olsun. O zaman $P$, ancak ve ancak $\max \{cx : x \in P\}$'nin sonlu olduğu her tam sayılı $c$ satırı için bu maksimum bir tam sayıysa tam sayılı bir çokyüzlüdür.
:::

::: proof
$P$ boşsa tam sayılıdır ve hiçbir maksimum sonlu değildir. Demek ki $P$ boş olmasın.

$P$ tam sayılı olsun ve tam sayılı bir $c$ satırı için $\max \{cx : x \in P\}$ sonlu olsun. @cor:pldy-optimal-face gereğince maksimuma, bir minimal yüzün her noktasında ulaşılır. Bu yüz bir $x$ tam sayı noktası içerir ve $cx$ bir tam sayıdır.

Şimdi $P$'nin tam sayılı olmadığını varsayın. Maksimumu sonlu olan ve tam sayı olmayan bir tam sayılı $c$ satırı arıyoruz. $A$ ve $b$ tam sayılı olacak biçimde satırları pozitif tam sayılarla çarpın. $F$, tam sayı noktası olmayan bir minimal yüz olsun. @thm:pldy-faces gereğince bir $I$ satır kümesi için $F = \{x \in \mathbb{R}^n : A_I x = b_I\}$'dir. @lem:pldy-integer-farkas gereğince, $I$'deki her satır için bir elemanı olan öyle bir rasyonel $y$ satırı vardır ki $yA_I$ bir tam sayı vektörüdür ve $yb_I$ bir tam sayı değildir. $y$'nin her elemanına büyük bir $k$ tam sayısı ekleyin. $A_I$ ve $b_I$ tam sayılı olduğundan bu, $yA_I$'yi bir tam sayı vektörü kadar, $yb_I$'yi bir tam sayı kadar değiştirir. Demek ki $y \ge 0$ olduğunu varsayabiliriz.

$c = yA_I$ olsun. $x \in P$ için $cx = yA_I x \le yb_I$'dir ve her $x \in F$ için eşitlik geçerlidir. Demek ki $\max \{cx : x \in P\} = yb_I$'dir ve bu bir tam sayı değildir.
:::

Demek ki bütün köşelerin tam sayı noktaları olduğunu ispatlamak için köşeleri bilmemiz gerekmez. Her tam sayılı $c$ satırı için optimal *değeri* bilmek yeterlidir ve onu sık sık bir dualite gerekçesi ya da bir algoritma verir.

::: example ex:pldy-star (En çok bir eleman)
$E$ boş olmayan sonlu bir küme ve $P = \{x \in \mathbb{R}^E : x \ge 0, \ x(E) \le 1\}$ olsun. Tam sayılı bir $c$ satırı için $\gamma = \max(0, \max_e c_e)$ olsun. $x \in P$ için $cx \le \gamma\, x(E) \le \gamma$'dır. $\gamma$ değerine 0'da ya da bir birim vektörde ulaşılır. Demek ki her maksimum bir tam sayıdır ve $P$ tam sayılıdır. Üç eleman için bu, Kısım 2.1'in onarılmış politopudur; bu kez köşelerin listesi olmadan.
:::

::: example ex:pldy-plane-values (Tam sayılı olmayan bir politop üzerinde test)
@fig:pldy-integer-hull içindeki politop ve $c = (1, 0)$ için maksimum, $(7/2, 0)$ köşesinde $7/2$'dir. Yalnızca bu değer, politopun tam sayılı olmadığını ispatlar. $c = (-1, 2)$ için maksimum 3 tam sayısıdır. Teorem bütün tam sayılı satırlardan birlikte söz eder.
:::

::: pitfall pit:pldy-irrational (Rasyonel veriler gereklidir)
İspat, satırları tam sayılara ölçekler. Gerçek satırlar için teorem yanlıştır. $P \subset \mathbb{R}^2$, iki satırlı bir çokyüzlü olan $x_2 = \sqrt{2}\, x_1 + 1/2$ doğrusu olsun. Bu doğru kendi minimal yüzüdür. Tam sayı noktası yoktur: $x_1 = 0$ için $x_2 = 1/2$ elde ederiz ve $x_1 \ne 0$ tam sayısı için $x_2$ sayısı irrasyoneldir. Demek ki $P$ tam sayılı değildir. Ama bir $cx$ fonksiyonu bir doğru üzerinde yalnızca orada sabitse üstten sınırlıdır, dolayısıyla $c$, $(-\sqrt{2}, 1)$'in bir katıdır. Bu türden tek tam sayılı satır $c = 0$'dır ve onun maksimumu 0 tam sayısıdır.
:::

::: check chk:pldy-integral
1. $\{x \in \mathbb{R}^2 : 4x_1 + 6x_2 = b\}$ çokyüzlüsü hangi $b$ sayıları için tam sayılıdır?
2. Köşeleri $(0, 0)$, $(2, 0)$ ve $(0, 1/2)$ olan üçgen veriliyor. Maksimumu tam sayı olmayan tam sayılı bir $c$ satırı bulun.
3. $\{x \in \mathbb{R}^2 : 2x_1 + 2x_2 \le 3\}$ yarı düzlemi tam sayılı mıdır? Tam sayı zarfı nedir?
:::
