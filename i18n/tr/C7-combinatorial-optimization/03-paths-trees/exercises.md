---
title: Alıştırmalar
source: content/C7-combinatorial-optimization/03-paths-trees/exercises.md
source_hash: "b82122ab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:spst-one-negative {level=1}
Bir yönlü çizgede maliyeti 2 olan $s \to a$, maliyeti 6 olan $s \to b$, maliyeti 3 olan $a \to b$, maliyeti $-2$ olan $b \to a$, maliyeti 2 olan $b \to t$ ve maliyeti 7 olan $a \to t$ yayları var. $s$'den $t$'ye giden bir en kısa yol ve bunu ispatlayan bir olurlu potansiyel bulun. Hangi yaylar sıkıdır?
:::

::: exercise exr:spst-mean-shift {level=1}
Döngüsü olan bir yönlü çizgenin bütün yayları 1 pahalanıyor. $\mu^*$'a ve en küçük ortalamalı döngülere ne olur? $s$'den $t$'ye giden en kısa yollar aynı kalır mı?
:::

::: exercise exr:spst-two-guesses {level=1}
Bütün tam sayı noktalarının ızgarasında her noktadan dört komşusuna maliyeti 1 olan yaylar gider. Bir arama $s = (0, 0)$'dan $t = (10, 10)$'a gidiyor. Bir tahmin $t$'ye yatay uzaklık artı düşey uzaklıktır, öbürü düz doğru boyunca uzaklıktır. İkisine de izin var mı? Her tahmin için $(-1, 0)$ noktasının bitirilip bitirilmediğine karar verin.
:::

::: exercise exr:spst-k4 {level=1}
Dört köşeli tam çizgenin kapsayan ağaç politopunun kaç köşesi vardır? Her köşe için, üç köşeli kümelerin eşitsizliklerinden sıkı olanları sayın.
:::

::: exercise exr:spst-max-potential {level=2}
1. İki olurlu potansiyelin her köşede alınan maksimumunun ve minimumunun olurlu potansiyeller olduğunu gösterin.
2. Negatif döngü olmasın, her köşeye $s$'den ve $t$'ye her köşeden ulaşılabilsin. $\pi(s) = 0$ ve $\pi(t) = \delta(s, t)$ olan bütün olurlu potansiyeller arasında en büyüğünü ve en küçüğünü bulun.
:::

::: exercise exr:spst-ratio {level=2}
$C$ ve $T$ pozitif tam sayılar olsun. $n$ köşeli bir yönlü çizgenin bir döngüsü olsun. Her $a$ yayının, $\lvert c(a) \rvert \le C$ olan bir tam sayı maliyeti ve $1 \le \tau(a) \le T$ olan bir $\tau(a)$ tam sayı süresi vardır. Bir döngünün oranı, maliyetinin süresine bölümüdür. Oranı en küçük olan bir döngüyü $O(1 + \log(nCT))$ negatif döngü testiyle bulun.
:::

::: exercise exr:spst-uniform {level=2}
$n \ge 2$ olsun. Her ayrıt için $x_e = 2/n$ olan vektörün $K_n$'nin kapsayan ağaç politopunda olduğunu gösterin. En az iki köşeli kümelerin eşitsizliklerinden hangileri sıkıdır? $x$'i kapsayan ağaçların bir karışımı olarak yazın.
:::

::: exercise exr:spst-ring-corners {level=2}
$G$, $n \ge 3$ ayrıtlı bir döngü olsun. @eq:spst-cut-relaxation kesim gevşetmesinin kısıtlarının $x \ge 0$ ve herhangi iki $e \ne f$ ayrıtı için $x_e + x_f \ge 1$ dediğini gösterin. Bu çokyüzlünün bütün köşelerini bulun.
:::

::: exercise exr:spst-dimension {level=2}
$G$; ilmeksiz, $n \ge 2$ köşeli, $m$ ayrıtlı ve $b$ bloklu (@def:kcon-block) bağlantılı bir çizge olsun. Kapsayan ağaç politopunun boyutunun $m - b$ olduğunu gösterin. Bir blokla başlayın. Bir bloğun herhangi iki ayrıtının ortak bir döngü üzerinde olduğunu kullanabilirsiniz; burada iki paralel ayrıt da bir döngü oluşturur.
:::

::: exercise exr:spst-free-root {level=2}
Kök serbestken bir yönlü çizgenin bir en ucuz köklü yönlü ağacını, @alg:spst-edmonds-arborescence algoritmasını $n$ kez değil, bir kez çalıştırarak bulun. Hiçbir kökün mümkün olmadığını nasıl fark edersiniz?
:::

::: exercise exr:spst-acyclic {level=2}
$D$ döngüsüz bir yönlü çizge olsun ve her $v \ne r$ köşesine en az bir yay girsin. $D$'nin $r$ köklü bir köklü yönlü ağacı olduğunu ve köşelere giren en ucuz yayların bir en ucuz köklü yönlü ağaç oluşturduğunu gösterin; bütün en ucuz köklü yönlü ağaçları sayın.
:::

::: exercise exr:spst-menger {level=2}
$r \ne t$ bir yönlü çizgenin köşeleri olsun. @thm:spst-disjoint-arborescences teoreminden şunu çıkarın: ancak ve ancak $t \in U$ ve $r \notin U$ olan her $U$ kümesine en az $k$ yay giriyorsa, $r$'den $t$'ye ortak yayı olmayan $k$ yol vardır. $t$'den çıkan yaylar ekleyin.
:::

::: exercise exr:spst-path-polyhedron {level=2}
$t \ne s$ köşesine $s$'den ulaşılabilsin ve $H$, $s$'den $t$'ye giden ve köşe tekrarı olmayan yolların geliş vektörlerinin dışbükey örtüsü olsun. @eq:spst-cut-program içindeki kısıtların, $p \in H$ ve $q \ge 0$ olan bütün $p + q$ vektörlerinin kümesini betimlediğini gösterin. Bu kümenin köşeleri nelerdir?
:::

::: exercise exr:spst-few-cuts {level=3}
$n \ge 2$ için, @thm:spst-arborescence teoreminin ispatının $y_U \ne 0$ olan en çok $2n - 3$ küme gerektirdiğini gösterin. Her $n \ge 2$ için, algoritmanın tam olarak $2n - 3$ küme kullandığı bir yönlü çizge bulun.
:::

::: exercise exr:spst-forest-system {level=3}
$G = (V, E)$, bağlantılı olan ya da olmayan bir çizge olsun. $x \ge 0$ ve boş olmayan bütün $U \subseteq V$ için $x(E[U]) \le \lvert U \rvert - 1$ sisteminin tümüyle dual tam sayılı olduğunu ve $G$'nin ormanlarının geliş vektörlerinin dışbükey örtüsünü betimlediğini gösterin. En büyük maliyet için Kruskal algoritmasıyla başlayın.
:::

::: exercise exr:spst-tree-facets {level=3}
$G = (V, E)$; $n \ge 3$ köşeli, ilmeği, paralel ayrıtı ve kesim köşesi olmayan bağlantılı bir çizge olsun. $2 \le \lvert U \rvert < n$ olsun. $x(E[U]) \le \lvert U \rvert - 1$ eşitsizliğinin, ancak ve ancak $(U, E[U])$ çizgesi bağlantılı ve kesim köşesiz ise ve $G - U$ bağlantılıysa kapsayan ağaç politopunun bir fasetini tanımladığını gösterin. @exr:spst-dimension alıştırmasını kullanın.
:::

::: exercise exr:spst-frank {level=4 source=frank1979}
Bir yönlü çizgenin *dallanması*, döngü içermeyen ve her köşeye en çok bir yayı giren bir yay kümesidir. $k \ge 1$ olsun. $D = (V, A)$'nın yaylarının ancak ve ancak şu iki koşul sağlanıyorsa $k$ dallanmayla örtülebildiğini gösterin:

- her köşeye en çok $k$ yay girer ve
- boş olmayan her $U \subseteq V$ için en çok $k(\lvert U \rvert - 1)$ yayın iki ucu da $U$'dadır.

$D$'ye bir $r$ kökü ekleyin; $r$'den her köşeye doğru sayıda yay gitsin.
:::

::: exercise exr:spst-random-potentials {level=2 compute=true}
Haritada A'dan G'ye arama için rastgele tahminler üretin. Her kasaba için 0 ile 39 arasında (uçlar dâhil) bir rastgele $q(u)$ tam sayısı seçin ve $\pi(v) = \min_u (q(u) + \delta(u, v))$ alın. $\pi$ neden bir olurlu potansiyeldir ve hangi tahmin ona karşılık gelir? Aramayı bunların birçoğu için çalıştırın ve bitirilen kasabaları sayın. Neden hiçbir zaman dörtten az değildir?
:::

::: exercise exr:spst-lean-potential {level=2 lean=true}
Basit bir çizgede $s$'den $t$'ye giden bir $p$ yürüyüşü için Lean'de şunu ispatlayın: bütün $v$ ve $w$ komşuları için $\pi(w) - \pi(v) \le c(v, w)$ ise $\pi(t) - \pi(s)$ en çok $p$'nin maliyetidir. Bir yürüyüşün maliyetini özyinelemeyle tanımlayın.
:::

## Konuşalım

- *Öğretin.* Haritanın ağını iplerle kurun ya da @fig:spst-opening içindeki iki resmi de çizin. Gevşek iplerin neden hiçbir en kısa rotanın üzerinde olmadığını açıklayın.
- Bir navigasyon programı hedefe olan düz uzaklığı biliyor. Hangi yollar bu tahmini kötü yapar ve bir program daha iyi tahmin etmek için başka ne saklayabilir?
- Elle kontrol edebileceğiniz bir sertifikayı, bir milyon kez test edilmiş bir programa ne zaman tercih edersiniz?
- Proje: Bildiğiniz on yer arasındaki yolları ve yolculuk sürelerini bulun. Evinizden uzaklıkları ve bir en ucuz ağı hesaplayın ve bu iki sayının her biri için bir ispat içeren bir sayfa yazın.
