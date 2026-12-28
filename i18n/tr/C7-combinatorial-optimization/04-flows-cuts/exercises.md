---
title: Alıştırmalar
source: content/C7-combinatorial-optimization/04-flows-cuts/exercises.md
source_hash: "ffe4ce9a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:fcut-dual-four {level=1}
Bir ağın yayları, kapasitesi 3 olan $sa$, 1 olan $sb$, 1 olan $ab$, 2 olan $at$ ve 3 olan $bt$'dir. @eq:fcut-dual dualini yazın. Değerleri aynı olan bir akış ve bir kesim bulun. Sonra dualin, kesim olmayan bir optimal çözümünü bulun.
:::

::: exercise exr:fcut-preflow-not-flow {level=1}
1. @alg:fcut-push-relabel algoritmasını, yayları kapasitesi 2 olan $sa$ ve kapasitesi 1 olan $at$ olan ağda çalıştırın. Hangi adımdan sonra bir en küçük kesim bilinir? O zaman ön akış bir akış mıdır?
2. $f$, yükseklik fonksiyonu olan bir ön akış olsun ve $D_f$'de hiçbir etkin köşe $t$'ye ulaşmasın. $D_f$'de $t$'ye ulaşamayan köşelerin bir en küçük $s$-$t$ kesimi oluşturduğunu gösterin.
:::

::: exercise exr:fcut-tree-cut {level=1}
$G$, pozitif kapasiteleri ve en az iki köşesi olan bir ağaç olsun. $\lambda(G)$'yi ve global en küçük kesimlerinin sayısını bulun.
:::

::: exercise exr:fcut-two-decompositions {level=1}
Bir ağın yayları $sa$, $sb$, $ac$, $bc$, $cd$, $ce$, $dt$, $et$'dir ve her biri 1 birim akış taşır. Yollara bütün ayrışımlarını bulun. Hangilerinde yalnızca tam sayılar vardır?
:::

::: exercise exr:fcut-lower-bounds {level=2}
Maliyetli bir problemde her yayın bir alt sınırı da vardır: $0 \le \ell(a) < \infty$ olmak üzere $\ell(a) \le f(a) \le u(a)$. Problemi @def:fcut-min-cost tanımına indirgeyin. @eq:fcut-slack neye dönüşür?
:::

::: exercise exr:fcut-shortest-path {level=2}
$D$'nin maliyetleri olsun ve negatif döngüsü olmasın, bütün kapasiteler sonsuz olsun ve $t \ne s$, $s$'den ulaşılabilir olsun. $s$'den $t$'ye değeri 1 olan bir akışın en küçük maliyetinin $\delta(s, t)$ uzaklığı olduğunu gösterin. $D$'de bir negatif döngü varsa ne olur?
:::

::: exercise exr:fcut-vertex-capacities {level=2}
Her $v \ne s, t$ köşesinin bir $w(v)$ kapasitesi vardır ve $v$'den geçen her birimin maliyeti $q(v)$'dir. @def:fcut-min-cost yardımıyla $s$'den $t$'ye değeri $k$ olan bir en ucuz akış bulun. $k$ ve bütün kapasiteler tam sayıysa onun tam değerli seçilebildiğini gösterin.
:::

::: exercise exr:fcut-three-numbers {level=2}
$\lambda(x, y) = \lambda(y, x) \ge 0$, $n \ge 3$ köşenin çiftleri için sayılar olsun. Bunların, ancak ve ancak her üç köşe için üç sayının en küçük ikisi eşitse bir çizgenin en küçük kesimlerinin kapasiteleri olduğunu gösterin. Bir ağacın yettiğini gösterin.
:::

::: exercise exr:fcut-star {level=2}
$n \ge 3$ olsun. Bütün kapasiteleri 1 olan $K_n$ tam çizgesinin bütün Gomory-Hu ağaçlarını bulun.
:::

::: exercise exr:fcut-machines {level=2}
$i$ işi $a_i$ anında başlar ve $b_i > a_i$ anında biter. $i$ işinden sonra bir makinenin $j$ işine başlayabilmesi için $r_{ij} \ge 0$ süresi gerekir. Bütün işler için en küçük makine sayısını maliyetli bir akışla bulun. @exr:fcut-lower-bounds alıştırmasını kullanın. Bütün $r_{ij}$ sayıları 1 ise 8-10, 9-11, 10-12 ve 11-13 arasındaki işler için bu sayı nedir?
:::

::: exercise exr:fcut-planar {level=2}
$G$, $u \ge 0$ kapasiteleri olan bağlantılı bir düzlem çizgesi olsun ve $s \ne t$ dış yüzünün üzerinde olsun. Dış yüze yeni bir $e_0 = st$ ayrıtı çizin. $F_1$ ve $F_2$, $e_0$'daki iki yüz olsun. Dual çizgenin (@def:kur-dual) öbür her $e^*$ ayrıtına $u(e)$ uzunluğunu verin ve $e_0^*$'ı silin. $\lambda(s, t)$'nin $F_1^*$'dan $F_2^*$'a uzaklık olduğunu gösterin.
:::

::: exercise exr:fcut-random-st {level=2}
Bir çizgenin köşeleri $n \ge 7$ olmak üzere $s$, $t$ ve $v_1, \dots, v_{n-2}$'dir. Her $v_i$'nin $s$'ye kapasitesi 3 olan bir ayrıtı ve $t$'ye kapasitesi 1 olan bir ayrıtı vardır. $s$ ile $t$ arasındaki en küçük kesimi bulun ve @alg:fcut-contraction algoritmasının onu en çok $(3/4)^{n-2}$ olasılıkla döndürdüğünü gösterin. Bu neden @thm:fcut-karger ile çelişmez?
:::

::: exercise exr:fcut-random-trees {level=2 compute=true}
On köşeli rastgele çizgeler yapın; her çiftin $p$ olasılıkla bir ayrıtı ve 1'den 9'a kadar rastgele bir kapasitesi olsun. $p = 0.2, 0.3, 0.5$ için, bağlantılı 1000 tanesinin Gomory-Hu ağaçlarını hesaplayın. Bir ağacın ortalama kaç farklı etiketi vardır? Tek bir köşe ne sıklıkla bir global en küçük kesimdir?
:::

::: exercise exr:fcut-lean-cut {level=2 lean=true}
$w(v, x) \ge 0$, köşelerin her sıralı ikilisi için bir ağırlık olsun ve $U$'nun kesimi, $w(v, x)$'in $v \in U$ ve $x \notin U$ üzerinden toplamı olsun. Bu sayının @eq:fcut-submodular eşitsizliğini sağladığını Lean'de ispatlayın.
:::

::: exercise exr:fcut-fifo {level=3}
@alg:fcut-push-relabel algoritmasında etkin köşeleri bir kuyrukta tutun. İlkini alın, fazlalığı 0 olana kadar ondan itin ve onu yeniden etiketleyin, yeni etkin köşeleri de sona koyun. İlk geçiş başta etkin olan köşeleri ele alır, sonraki her geçiş de bir önceki geçiş sırasında kuyruğa girenleri. En çok $4n^2$ geçiş olduğunu gösterin. $O(nm + n^3)$ adımın yettiği sonucuna varın. Etkin bir köşenin en büyük yüksekliğini izleyin.
:::

::: exercise exr:fcut-tree-separation {level=3}
$G = (V, E)$ ilmeksiz bir çizge olsun ve $x \in \mathbb{Q}^E$, $x \ge 0$ ve $x(E) = n - 1$ olsun. Kapsayan ağaç politopu (@thm:spst-tree-polytope) için ayırma problemini (@def:pldy-separation-problem) $n$ en küçük kesim hesabıyla çözün. $2x(E[U]) = \sum_{v \in U} x(\delta(v)) - x(\delta(U))$ ile başlayın.
:::

::: exercise exr:fcut-alpha-cuts {level=3}
$G$, @thm:fcut-karger teoremindeki gibi olsun ve $r = 2\alpha$, $2 \le r \le n$ olan bir tam sayı olsun. $G$'nin kapasitesi en çok $\alpha \lambda(G)$ olan en çok $(2^{r-1} - 1) \binom{n}{r} \le n^{2\alpha}$ kesimi olduğunu gösterin. Daraltmayı $r$ köşede durdurun.
:::

::: exercise exr:fcut-hu {level=4 source=hu1963}
İki mal, $u \ge 0$ sonlu kapasiteleri olan yönsüz bir $G$ çizgesini paylaşıyor. Birincisi $s_1$'den $t_1 \ne s_1$'e, ikincisi $s_2$'den $t_2 \ne s_2$'ye gider. Her ayrıta bir yön verin. Malların, işaretleri serbest olan ve $\lvert f_1(e) \rvert + \lvert f_2(e) \rvert \le u(e)$ sağlayan $f_1, f_2$ akışları vardır. $M$, iki çifti de ayıran bir $U$ kümesinin en küçük $u(\delta(U))$ kapasitesi olsun. Hu teoremini [@hu1963] ispatlayın: iki değerin en büyük toplamı $M$'dir.

1. Toplamın en çok $M$ olduğunu gösterin.
2. $k_1 = \min(\lambda(s_1, t_1), M)$ ve $k_2 = M - k_1$ olsun. $k_2 \le \lambda(s_2, t_2)$ olduğunu gösterin.
3. Kapasiteler içinde kalan, $s_1$'den $k_1$ ve $s_2$'den $k_2$ gönderen, $t_1$'e $k_1$ ve $t_2$'ye $k_2$ getiren bir $f$ akışının var olduğunu gösterin. Hangi birimin nereye gittiğini sormuyoruz. $s_2$ ve $t_2$ yer değiştirdiğinde bu türden bir $g$ akışının var olduğunu gösterin.
4. $\frac12(f + g)$ ve $\frac12(f - g)$'ye bakın. Tam sayı kapasiteler için ne çıkar? Tam sayı kapasiteli olup tam değerli akışların $M$'ye ulaşmadığı bir çizge bulun.
:::

## Konuşalım

- *Öğretin.* Haritayı kapasiteleriyle çizin ve birinden en zayıf kasaba grubunu bulmasını isteyin. Sonra yedi sayının 28 sorunun hepsini neden cevapladığını ağaçla açıklayın.
- Kentinizde iki semt arasındaki trafik için en dar kesim nerededir? Cevabınızı hangi ölçüm test ederdi?
- Rastgele seçimler yapan bir algoritma milyon çalışmada bir kez yanılıyor. Bu ne zaman yeterince iyidir ve ne zaman bir sertifika istersiniz?
- Proje: Borular, kablolar ya da otobüs hatları gibi gözlemleyebileceğiniz bir ağ alın. Kapasiteleri tahmin edin, kesimlerin ağacını hesaplayın ve en zayıf iki yer üzerine bir sayfa yazın.
