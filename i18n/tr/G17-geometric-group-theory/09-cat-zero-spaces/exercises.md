---
title: Alıştırmalar
source: content/G17-geometric-group-theory/09-cat-zero-spaces/exercises.md
source_hash: "544d104e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:catz-tripod {level=1}
Bir tripodun bacakları $1, 2, 3$ uzunluğundadır. Üç kenarortayını hesaplayın ve bunları karşılaştırma üçgeninin kenarortaylarıyla karşılaştırın.
:::

::: exercise exr:catz-circle {level=1}
Uzunluğu $L$ olan bir çemberin CAT(0) uzayı olmadığını gösterin. @eq:catz-cn eşitsizliğinin yanlış olduğu $p, x, y$ noktalarını ve bir $m$ orta noktasını bulun.
:::

::: exercise exr:catz-max-norm {level=1}
$\mathbb{R}^2$'nin $\max(|x_1 - y_1|, |x_2 - y_2|)$ uzaklığıyla bir CAT(0) uzayı olmadığını gösterin. $(0, 0)$ ile $(2, 0)$ noktalarının bütün orta noktalarını bulun.
:::

::: exercise exr:catz-tree-lengths {level=1}
$a, b$ üzerindeki serbest grup, Cayley çizgesinin ağacı üzerinde etki eder. $a$, $ab$ ve $aba^{-1}$ elemanlarının öteleme uzunluklarını ve eksenlerini bulun.
:::

::: exercise exr:catz-convex-subset {level=2}
Bir CAT(0) uzayının dışbükey bir alt kümesinin CAT(0) uzayı olduğunu gösterin. Bir açık diski çıkarılmış düzlem, uzaklık olarak yolların uzunlukları alındığında, böyle bir uzay mıdır?
:::

::: exercise exr:catz-limit {level=2}
$g$, bir $X$ CAT(0) uzayının bir izometrisi ve $x \in X$ olsun. $\frac1n d(x, g^nx) \to \ell(g)$ olduğunu gösterin. $[x, gx]$ doğru parçasının $m$ orta noktası için $m$ ile $gm$'yi karşılaştırın.
:::

::: exercise exr:catz-convex-distance {level=2}
@eq:catz-convex eşitsizliğini ispatlayın. $C$, bir CAT(0) uzayının dışbükey bir alt kümesi olsun. $C$'ye uzaklığın her jeodezik üzerinde dışbükey bir fonksiyon olduğunu gösterin.
:::

::: exercise exr:catz-genus-two {level=2}
Üç kareyi $abAP$, $pBqD$ ve $cdCQ$ kelimeleri boyunca yapıştırın. Sonucun, cinsi $2$ olan ve bir tek köşesi bulunan bir yüzey olduğunu gösterin. Cinsi $g \geq 2$ olan kapalı bir yüzey, her köşede en az beş kare olacak şekilde karelerden oluşuyor. Bu yüzeyin en çok kaç köşesi olabilir?
:::

::: exercise exr:catz-two-trees {level=3}
$F$, rankı $2$ olan serbest grup ve $T$ onun ağacı olsun. $F \times F$'nin $T \times T$ üzerinde geometrik olarak etki ettiğini gösterin. $T$'nin $1$ köşesinden geçen $c, c'$ doğruları için $c \times c'$ düz bir düzlemdir. $F \times F$'nin bir $\mathbb{Z}^2$ alt grubu ne zaman bu düzlem üzerinde kompakt bir bölümle etki eder?
:::

::: exercise exr:catz-central {level=3}
$z$, bir $G$ CAT(0) grubunun sonsuz mertebeli merkezî bir elemanı olsun. $\varphi(z) \neq 0$ olan bir $\varphi \colon G \to \mathbb{Z}$ homomorfizması ve sonlu indeksli bir $N \times \langle z \rangle$ alt grubu bulun. Bu, Heisenberg grubunu neden bir kez daha dışlar?
:::

::: exercise exr:catz-braids {level=3}
@eq:pres-braid-group ile verilen $B_3$ örgü grubunun $\langle x, y \mid x^2 = y^3 \rangle$ olduğunu gösterin. Genişliği $1$ olan bir şeridi iki çembere yapıştırın: bir kenarı birincinin çevresini iki kez, öbür kenarı ikincinin çevresini üç kez dolansın. $B_3$'ün, bir ağaç ile bir doğrunun çarpımı üzerinde geometrik olarak etki ettiğini gösterin.
:::

::: exercise exr:catz-solvable {level=4 source=gromollwolf1971}
$S$, bir $G$ CAT(0) grubunun çözülebilir bir alt grubu olsun. $S$'nin sonlu üreteçli olduğunu ve sonlu indeksli değişmeli bir alt grubu bulunduğunu gösterin. Önce, her birinin sonlu indeksli değişmeli bir alt grubu olan alt grupların artan bir dizisinin durduğunu gösterin.
:::

::: exercise exr:catz-random-centre {level=2 compute=true}
$5000$ köşeli rastgele bir ağacın $1000$ rastgele köşesini ve $\mathbb{H}^2$ içinde yarıçapı $3$ olan bir diskin $1000$ rastgele noktasını alın. Çevrel yarıçapı ve en büyük uzaklığın yarısını hesaplayın.
:::

::: exercise exr:catz-lean-cn {level=2 lean=true}
@eq:catz-cn eşitsizliğinin, iç çarpımı olan her gerçek vektör uzayında bir eşitlik olduğunu Lean'de ispatlayın.
:::

## Konuşalım

1. Bir haritacı yalnızca noktalar arasındaki uzaklıkları biliyor. Bir küre üzerinde yaşamadığını nasıl anlayabilir?
2. İki karınca bir CAT(0) uzayında paralel doğrular boyunca yürüyor. Aralarındaki uzay hakkında ne söyleyebilirler?
