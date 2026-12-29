---
title: "Mükemmel eşleme politopu"
source: content/C7-combinatorial-optimization/06-matching-polytope/03-mpol-edmonds.md
source_hash: "a1b45ef0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Prizmanın, yani @sec:mpol-opening içindeki çizgenin dokuz ayrıtının her birine $\frac13$ koyun. Her köşenin toplamı 1'dir. $abc$ ve $def$ üçgenleri arasındaki kesimin değeri $3 \cdot \frac13 = 1$'dir, bu yüzden eşitsizliği sıkıdır. Bu noktayı, denklem çözmeden, mükemmel eşlemelerin bir karışımı olarak yazabilir misiniz?

$def$ üçgenini bir $z$ köşesine büzün. Geriye $a, b, c, z$ üzerinde, her ayrıtında $\frac13$ olan bir $K_4$ kalır. Bu, üç mükemmel eşlemesi olan $\{az, bc\}$, $\{bz, ac\}$ ve $\{cz, ab\}$'nin eşit ağırlıklı karışımıdır. Şimdi öbür üçgeni bir $y$ köşesine büzün. Bu taraftaki eşlemeler $\{dy, ef\}$, $\{ey, df\}$ ve $\{fy, de\}$'dir. $az$ ve $dy$ ayrıtlarının ikisi de prizmanın $ad$ ayrıtıdır. Demek ki iki taraftaki ilk eşlemeler birbirine uyar ve $\{ad, bc, ef\}$ olur. Öbürleri de aynı biçimde uyar ve nokta, prizmanın üç mükemmel eşlemesinin karışımıdır. @fig:mpol-tight-cut bunu gösteriyor.

::: figure fig:mpol-tight-cut {fig=c7-mpol-tight-cut width=0.95}
Üst: her ayrıtta 1/3 değeriyle prizma ve üçgenler arasındaki, kesikli bir çizgiyle çizilmiş sıkı kesim. Alt: bir taraf kare biçimli bir köşeye büzülünce ortaya çıkan çizgeler. Her birinde bir mükemmel eşleme kalındır. İki eşleme kesimin $ad$ ayrıtını paylaşır ve birlikte prizmanın bir mükemmel eşlemesidir.
:::

Bu hile, ana teoremin bir ispatının merkezidir.

::: theorem thm:mpol-edmonds (Edmonds: mükemmel eşleme politopu) {lean="none: Mathlib has no polytopes of matchings in general graphs"}
$G = (V, E)$ ilmeği olmayan bir çizge olsun. O zaman $\operatorname{PM}(G)$, şu koşulları sağlayan bütün $x \in \mathbb{R}^E$'lerin kümesidir:
$$ x \ge 0, \qquad x(\delta(v)) = 1 \ (v \in V), \qquad x(\delta(U)) \ge 1 \ (U \subseteq V \text{, köşe sayısı tek}) . $$
Özel olarak, $G$'nin ancak ve ancak bu sistemin bir çözümü varsa bir mükemmel eşlemesi vardır.
:::

$Q(G)$ çözümlerin kümesi olsun. Bu bir çokyüzlüdür ve sınırlıdır: her ayrıtın bir ucu vardır, bu yüzden $0 \le x_e \le 1$'dir. @eq:wmat-odd-cut gereğince her mükemmel eşlemenin geliş vektörü $Q(G)$'dedir, bu yüzden $\operatorname{PM}(G) \subseteq Q(G)$'dir. İki ispat da öbür kapsamayı gösterir. Bunun için $Q(G)$'nin her köşesinin $\operatorname{PM}(G)$'de olması yeter, çünkü sınırlı bir çokyüzlü, köşelerinin örtüsüdür (@prop:cvxs-minkowski-weyl-bounded).

## Birinci ispat: algoritmadan

::: proof
$x$, $Q(G)$'nin bir köşesi olsun. $\{x\}$ kümesi, @thm:pldy-faces gereğince $Q(G)$'nin bir yüzüdür. Demek ki öyle bir $c$ satırı vardır ki $x$, $Q(G)$'nin $cx$ değeri en küçük olan tek noktasıdır. $c$'yi ayrıtların maliyetleri olarak alın ve @thm:wmat-edmonds-weighted teoreminin algoritmasını çalıştırın.

$cx$'in $Q(G)$ üzerindeki minimumu, @def:wmat-dual içindeki eşleme programıdır. (O programda tek köşeli kümeler için eşitsizlik yoktur, ama bunlar denklemlerden çıkar.) Sonlu bir optimumu vardır, bu yüzden @prop:pldy-duality gereğince dual değerler sınırlıdır. O hâlde algoritma ikinci cevabını vermez. Bir $M$ mükemmel eşlemesi ve değeri $c(M)$ olan bir dual çözüm döndürür. $Q(G)$'nin hiçbir noktasının değeri bir dual çözümünkinden küçük değildir. Demek ki $\chi^M$, $Q(G)$'nin değeri en küçük olan bir noktasıdır ve $x = \chi^M$'dir.
:::

İspat kısadır, çünkü işi Bölüm 5 yaptı. Sonraki ispat hiçbir algoritma kullanmaz.

## İkinci ispat: sıkı bir kesimin iki tarafını da büzün

::: proof
$\lvert V \rvert + \lvert E \rvert$ üzerinden tümevarım kullanırız. $\lvert V \rvert$ tek sayıysa iki küme de boştur, çünkü $x(\delta(V)) = 0$'dır. $V$ boşsa yalnızca bir nokta vardır. Bu yüzden $\lvert V \rvert = n \ge 2$ çift ve $x$, $Q(G)$'nin bir köşesi olsun.

*Durum 1: bir ayrıtta $x_e = 0$.* $e$'yi silin. Öbür değerler $Q(G - e)$'nin bir noktasıdır. Tümevarımla bu, $G - e$'nin mükemmel eşlemelerinin bir karışımıdır ve bunlar $G$'nin de mükemmel eşlemeleridir.

*Durum 2: bütün $x_e$'ler pozitif ve köşe sayısı tek olan, $3 \le \lvert U \rvert \le n - 3$ koşulunu sağlayan bir $U$ kümesi için $x(\delta(U)) = 1$.* $V \setminus U$'yu bir $z$ köşesine büzün ve ilmekleri silin. Yeni $G_1$ çizgesinde $E[U]$'nun ve $\delta(U)$'nun ayrıtları vardır; $z$'de paralel ayrıtlar olabilir. $x_e$ değerleri, onun ayrıtlarında $Q(G_1)$'in bir $x^1$ noktasını oluşturur. Çünkü $z$'deki toplam $x(\delta(U)) = 1$'dir. Ayrıca $G_1$'in köşe sayısı tek olan bir kümesi ile tümleyeninden biri $z$'yi içermez. Bu, $U$'nun köşe sayısı tek olan bir alt kümesidir ve $G_1$'deki kesimi $G$'deki kesimidir. Aynı yoldan $U$'yu büzün ve $Q(G_2)$'nin bir $x^2$ noktasıyla bir $G_2$ çizgesi elde edin.

İki çizgenin de $G$'den daha az köşesi vardır ve ayrıtları $G$'ninkinden çok değildir. Tümevarımla şunu elde ederiz:
$$ x^1 = \sum_M \lambda_M \chi^M, \qquad x^2 = \sum_N \mu_N \chi^N , $$
burada $M$ ve $N$, sırasıyla $G_1$ ve $G_2$'nin mükemmel eşlemelerini dolaşır. Her $M$ ve her $N$, $\delta(U)$'nun tam olarak bir ayrıtını içerir, çünkü bu, yeni köşenin yıldızıdır. $f \in \delta(U)$ için, $f$'yi içeren bütün $M$'lerin $\lambda_M$ ağırlıklarının toplamı $x_f$'dir; $f$'yi içeren bütün $N$'lerin $\mu_N$ ağırlıklarının toplamı da öyledir. $M$ ve $N$, $f$ ayrıtını paylaşıyorsa $M \cup N$, $G$'nin bir mükemmel eşlemesidir. Ona şu ağırlığı verin:
$$ \frac{\lambda_M \mu_N}{x_f} . $$ {#eq:mpol-glue}
$f$ ayrıtını içeren sabit bir $M$ için, bu ağırlıkların $f$ ayrıtını içeren bütün $N$'ler üzerinden toplamı $\lambda_M x_f / x_f = \lambda_M$'dir. Demek ki bütün ağırlıkların toplamı 1'dir ve $G_1$'in her $e$ ayrıtı $\sum_{M \ni e} \lambda_M = x_e$ değerini alır. Simetriden aynısı $G_2$'nin her ayrıtı için geçerlidir. Demek ki $x$ mükemmel eşlemelerin bir karışımıdır.

*Durum 3: ikisi de değil.* O zaman $x$'te sıkı olan bütün kısıtlar köşelerin denklemleridir ya da böyle bir denklemle aynı şeyi söyler. @prop:cvxs-extreme-active gereğince bunların arasında $\lvert E \rvert$ bağımsız kısıt vardır, bu yüzden $\lvert E \rvert \le n$'dir. Çizgenin her köşesinin en az bir ayrıtı vardır, çünkü toplamı 1'dir. Bir köşenin yalnızca bir ayrıtı olduğunu ileri sürüyoruz. Öyle değilse her köşenin en az iki ayrıtı vardır ve $2 \lvert E \rvert \ge 2n$'dir. Demek ki $\lvert E \rvert = n$'dir, $n$ denklemin hepsi bağımsızdır ve her köşenin tam olarak iki ayrıtı vardır. O zaman $G$, ortak köşesi olmayan döngülerden oluşur. Bir döngünün $U$ köşe kümesinin eleman sayısı tekse $x(\delta(U)) = 0$ olur ve $x$, $Q(G)$'de değildir. Bir döngünün uzunluğu çiftse köşelerinin denklemlerini sırayla toplayın ve çıkarın. Her ayrıt her işaretle bir kez geçer, bu yüzden sonuç $0 = 0$'dır ve denklemler bağımlıdır. İkisi de olanaksızdır.

Demek ki bir $v$ köşesinin yalnızca bir $e = uv$ ayrıtı vardır ve $x_e = 1$'dir. $u$'daki toplam 1'dir ve hiçbir değer 0 değildir, bu yüzden $u$'nun başka ayrıtı yoktur. $u$ ve $v$'yi silin. Öbür değerler $Q(G - u - v)$'nin bir noktasını oluşturur, çünkü bütün öbür toplamlar ve kesimler aynıdır. Tümevarımla bu, $G - u - v$'nin mükemmel eşlemelerinin bir karışımıdır. Her birine $e$'yi ekleyin.
:::

Durum 3'te $x$'in bir köşe olduğunu kullandık. Durum 2'de $x^1$ ve $x^2$ noktaları köşe olmayabilir. Bunun zararı yoktur, çünkü tümevarım varsayımı $Q(G_1)$ ve $Q(G_2)$'nin bütün noktaları hakkındadır.

## Teorem ne verir?

Teorem, bir eşlemenin varlığı hakkındaki bir soruyu bir nokta aramaya dönüştürür. Örneğin her köşenin $r$ ayrıtı olsun, $n$ çift olsun ve her tek pariteli kesimin en az $r$ ayrıtı olsun. Her ayrıtta $\frac1r$ olan nokta sistemi sağlar. Demek ki çizgenin bir mükemmel eşlemesi vardır; hatta her ayrıt bir mükemmel eşlemededir (@exr:mpol-regular). Bu, @exr:mpol-cubic alıştırmasında Petersen'in bir teoremini ispatlar.

::: pitfall pit:mpol-even-sets (Köşe sayısı çift olan kümeler için eşitsizlik yoktur)
$x(\delta(U)) \ge 1$ eşitsizliği köşe sayısı çift olan kümeler için yanlıştır. $K_4$'te $\{12, 34\}$ mükemmel eşlemesinin $\{1, 2\}$'nin kesiminde ayrıtı yoktur. Bu yüzden ihlal edilen kesimleri ekleyen bir program, tarafın paritesine bakmak zorundadır. *Bütün* kesimler arasında bir en küçük kesimin taraflarının köşe sayısı sık sık çifttir ve o zaman kesim işe yaramaz.
:::

::: check chk:mpol-edmonds
1. Durum 2'de $U$ kümesinin neden en az üç ve en çok $n - 3$ köşesi olmalıdır?
2. Dört köşeli döngünün her ayrıtında $x_e = \frac12$ var. Bu, $Q(G)$'nin bir köşesi midir? İspatın hangi durumu ona uygulanmaz ve neden?
3. $n = 6$ olan bir çizge ve çizgenin mükemmel eşlemesi olmadığı hâlde bütün denklemleri ve $x \ge 0$'ı sağlayan bir nokta bulun.
4. İkinci ispat, $x$'in sıkı olmayan tek pariteli kesim eşitsizliklerini sağladığını nerede kullanır?
:::
