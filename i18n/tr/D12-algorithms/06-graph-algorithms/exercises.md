---
title: Alıştırmalar
source: content/D12-algorithms/06-graph-algorithms/exercises.md
source_hash: "0b34e66a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:gra-classify-hand {level=1}
@alg:gra-dfs-times algoritmasını $1, \dots, 6$ köşeleri ve $13, 14, 16, 21, 26, 32, 42, 45, 65$ yayları üzerinde, listeler artan sırada olacak şekilde çalıştırın. Her köşenin aralığını verin, dokuz yayı sınıflandırın ve güçlü bileşenleri bulun.
:::

::: exercise exr:gra-topo-hand {level=1}
Çizgenin $a, \dots, g$ köşeleri ve $ac, bc, bd, ce, de, df, eg, fg$ yayları var. Listeler ve köşeler alfabetik sırada olacak şekilde, bitiş zamanlarıyla bir topolojik sıra bulun ve @alg:gra-kahn ile bir tane daha bulun.
:::

::: exercise exr:gra-bellman-ford-hand {level=1}
@alg:gra-bellman-ford algoritmasını $s$ köşesinden, ağırlıkları $4, 2, -3, 2, 5, 1$ olan $sa, sb, ba, ac, bc, cb$ yayları üzerinde, $s, a, b, c$ listeleri bu sırada olacak şekilde çalıştırın. Her geçişten sonraki kestirimleri ve ebeveynler ağacını verin. $cb$ yayının hangi ağırlıkları için negatif bir döngü vardır?
:::

::: exercise exr:gra-count-orders {level=2}
1. $ab, ac, bd, cd, de, df$ yaylarına sahip çizgenin topolojik sıralarını sayın.
2. Sırasıyla $k$ ve $\ell$ köşeli iki ayrık yolun topolojik sıralarını sayın.
3. @exr:gra-topo-hand alıştırmasındaki çizgenin 14 sırası olduğunu gösterin.
:::

::: exercise exr:gra-acyclic-induction {level=2}
Derinlik öncelikli arama kullanmadan, yönlü bir çizgenin ancak ve ancak bir topolojik sırası varsa döngüsüz olduğunu ispatlayın. Önce döngüsüz bir çizgenin bir kuyusu, yani çıkış derecesi 0 olan bir köşesi olduğunu gösterin ve $n$ üzerinden tümevarım kullanın.
:::

::: exercise exr:gra-one-source {level=2}
Yönlü bir çizgede ancak ve ancak bileşen çizgesinin (@prop:gra-component-graph) tek bir kaynağı varsa bütün köşelere ulaşan bir köşe bulunduğunu gösterin. Bu durumda bir derinlik öncelikli aramada bitiş zamanı en büyük olan köşenin böyle bir köşe olduğunu gösterin ve $O(n + m)$ adımda çalışan bir test verin.
:::

::: exercise exr:gra-fw-negative {level=2}
@alg:gra-floyd-warshall algoritmasını $1, 2, 3, 1$ döngüsü üzerinde, ağırlıklar $1, 1, -3$ olacak şekilde çalıştırın ve her turdan sonraki tabloyu verin. Son elemanlar neden her yolun ağırlığından küçük olabilir? Negatif ağırlıklı kapalı bir yürüyüşün negatif bir döngü içerdiğini gösterin.
:::

::: exercise exr:gra-longest-path {level=2}
Bir projenin sırasıyla $3, 2, 4, 1, 2$ gün süren $A, B, C, D, E$ görevleri var. $C$ için $A$ ve $B$, $D$ için $B$, $E$ için $C$ ve $D$ gerekir. Böyle bir kuralı olmayan görevler aynı anda yapılabilir. Projenin en kısa süresini döngüsüz bir çizgenin en uzun yoluna dönüştürün, @alg:gra-dag-paths ile çözün ve gecikmesi projeyi geciktiren görevleri söyleyin.
:::

::: exercise exr:gra-shortest-cycle {level=2}
Ağırlıklar en az 0 olsun. Verilen bir $v$ köşesinden geçen bir döngünün en küçük ağırlığını $O((n + m) \log n)$ adımda bulun. Herhangi bir döngünün en küçük ağırlığını ve bütün ağırlıklar 1 olduğunda daha hızlı bir yöntemi bulun.
:::

::: exercise exr:gra-white-path {level=3}
1. @alg:gra-dfs-times algoritmasının her anında gri köşelerin, arama ormanında bir kökten o anki köşeye giden bir yol oluşturduğunu ispatlayın.
2. “Beyaz” yerine “siyah olmayan” yazılırsa @thm:gra-white-path teoreminin geçersiz olduğunu gösterin. ($wu, uw, wv$ yaylarını ve $w$ köşesinden başlayan bir aramayı deneyin.)
:::

::: exercise exr:gra-kosaraju-variants {level=3}
1. @alg:gra-kosaraju algoritmasının ikinci geçişinin $G^R$ yerine $G$ üzerinde başarısız olduğunu bir örnekle gösterin.
2. $G$ üzerinde bitiş zamanlarının artan sırasıyla yapılan ikinci bir geçişin de başarısız olduğunu bir örnekle gösterin.
3. Birinci geçişin $G^R$ üzerinde, ikinci geçişin $G$ üzerinde çalışabileceğini ispatlayın.
:::

::: exercise exr:gra-tarjan-correct {level=3}
@alg:gra-tarjan-scc algoritmasının güçlü bileşenleri bulduğunu ispatlayın. @sec:gra-strong kısmındaki değişmezi gösterin ve bir köşenin, çağrısı bittikten sonra ancak ve ancak daha küçük numaralı bir gri köşeye ulaşıyorsa yığıtta kaldığını gösterin.
:::

::: exercise exr:gra-two-sat {level=3}
Bir 2-sağlanabilirlik formülünün çıkarım çizgesi $H$ olsun.

1. $H$'de ancak ve ancak $\lnot b$'den $\lnot a$'ya bir yol varsa $a$'dan $b$'ye bir yol olduğunu gösterin.
2. $x_i$ ve $\lnot x_i$ aynı güçlü bileşende ise formülün çözümü olmadığını gösterin.
3. Aksi durumda @sec:gra-strong kısmındaki kuralın bir çözüm verdiğini gösterin.
:::

::: exercise exr:gra-johnson-potential {level=3}
Ağırlıklı bir çizgenin potansiyeli, her yay için $w(u, v) + h(u) - h(v) \ge 0$ koşulunu sağlayan bir $h$ fonksiyonudur. @prop:gra-difference-constraints yardımıyla ancak ve ancak negatif döngü yoksa bir potansiyelin var olduğunu gösterin. $w_h$ için bir en kısa yollar ağacının $w$ için de en kısa yollar ağacı olduğunu gösterin; böylece Johnson'ın yeniden ağırlıklandırması en kısa yolları korur.
:::

::: exercise exr:gra-tarjan-paper {level=4 source=tarjan1972}
Tarjan [@tarjan1972] yönsüz bir çizgenin iki bağlantılı bileşenlerini de LOWPT adlı bir sayıyla derinlik öncelikli arama yoluyla bulur. Yöntemi okuyun ve tek bir köşeyi paylaşan iki üçgen üzerinde çalıştırın. LOWPT sayısını, onun @alg:gra-tarjan-scc algoritmasındaki $\mathrm{low}$ için kullandığı ad olan LOWLINK ile karşılaştırın.
:::

::: exercise exr:gra-sharir-paper {level=4 source=sharir1981}
Sharir [@sharir1981] programlar için iki geçişli algoritmayı verir. Makaleyi okuyun ve @alg:gra-kosaraju ile karşılaştırın. Bir programın akış çizgesinde köşeler kod blokları, yaylar atlamalardır. Her program döngüsünün tek bir güçlü bileşenin içinde kaldığını gösterin. İç içe iki döngülü bir programın bileşenlerini bulun.
:::

::: exercise exr:gra-bellman-routing {level=4 source=bellman1958}
Bellman [@bellman1958], $i$ şehrinden $N$ şehrine giden $f_i$ sürelerini, $t_{ij} \ge 0$ olmak üzere $f_i = \min_{j \ne i} (t_{ij} + f_j)$, $f_N = 0$ denkleminin çözümü olarak yazar. Ardışık yaklaşımlar yöntemini okuyun. $k$. yaklaşımın en çok $k + 1$ yay kullanan en kısa süre olduğunu ve her döngünün süresi pozitifse çözümün tek olduğunu gösterin.
:::

::: exercise exr:gra-floyd-warshall-paper {level=4 source=floyd1962}
Floyd'un yordamı [@floyd1962] birkaç satırdan oluşur ve Warshall'ın teoremi [@warshall1962] Boole sürümünü verir. Yordamı @alg:gra-floyd-warshall algoritmasının gösterimine çevirin. Sonra $k$ üzerindeki döngüyü en içe koyun ve ağırlığı 1 olan $12, 24, 43$ yayları için sonucun yanlış olduğunu gösterin.
:::

::: exercise exr:gra-aspvall-paper {level=4 source=aspvall1979}
Aspvall, Plass ve Tarjan [@aspvall1979] 2-sağlanabilirliğe doğrusal sürede karar verir. $(x_1 \lor x_2) \land (\lnot x_1 \lor x_3) \land (\lnot x_2 \lor \lnot x_3) \land (x_1 \lor \lnot x_3)$ formülünü onların yöntemiyle çözün. Sonra niceleyicili formülleri nasıl ele aldıklarını okuyun.
:::

::: exercise exr:gra-giant-compute {level=2 compute=true}
$n = 10^4$ köşeli rastgele bir yönlü çizge kurun. Her $(u, v)$, $u \ne v$ yayı $c/(n - 1)$ olasılıkla bulunsun ve $c = 0.5, 0.8, 1, 1.2, 1.5, 2, 3$ olsun. En büyük güçlü bileşenin büyüklüğünü `TarjanSCC` ya da `Kosaraju` ile bulun. Bunu $\theta^2 n$ ile karşılaştırın; burada $c > 1$ için $\theta > 0$, $\theta = 1 - e^{-c\theta}$ denkleminin çözümüdür [@karp1990].
:::
