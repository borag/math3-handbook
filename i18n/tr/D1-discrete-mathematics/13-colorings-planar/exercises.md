---
title: Alıştırmalar
source: content/D1-discrete-mathematics/13-colorings-planar/exercises.md
source_hash: "6812cf0b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:col-small-graphs {level=1}
Her çizgenin kromatik sayısını bulun. Her durumda bir boyama ve alt sınır için bir gerekçe verin.

1. $K_{2,3}$ tam iki parçalı çizgesi.
2. $W_6$ tekerlek çizgesi: bir merkez köşe, $C_6$ döngü çizgesinin altı köşesine bağlanmıştır.
3. Petersen çizgesi. (Dış köşeleri $0, \dots, 4$ olup ayrıtları $\{i, i+1 \bmod 5\}$'tir; iç köşeleri $5, \dots, 9$ olup ayrıtları $\{5 + i, 5 + (i + 2 \bmod 5)\}$'tir; ayrıca $\{i, 5 + i\}$ biçiminde kollar vardır.)
4. $C_5$ çizgesinin tümleyeni: iki köşe, döngü üzerinde komşu olmadıklarında birbirine bağlanır.
:::

::: exercise exr:col-greedy-run {level=1}
$G$ çizgesinin köşeleri $1, \dots, 6$, ayrıtları $12, 13, 23, 34, 45, 46, 56$'dır.

1. @alg:greedy-coloring algoritmasını $1, 2, 3, 4, 5, 6$ sırasıyla ve $5, 6, 4, 1, 2, 3$ sırasıyla çalıştırın. Her sıra kaç renk kullanır?
2. $\chi(G)$ değerini bulun.
3. Köşeleri Welsh ve Powell'ın yaptığı gibi sıralayın ve @eq:col-welsh-powell sınırını hesaplayın.
:::

::: exercise exr:col-euler-check {level=1}
1. Bağlantılı bir düzlem çizgesinin 8 köşesi var ve her yüzün uzunluğu 3. Kaç ayrıtı ve kaç yüzü vardır?
2. Bağlantılı bir düzlem çizgesinin 12 ayrıtı ve 5 yüzü var. Kaç köşesi vardır?
3. 5 köşeli ve 7 ayrıtlı bir düzlem çizgesi çizin, yüzlerini uzunluklarıyla birlikte listeleyin ve uzunlukların toplamının $2e$ olduğunu ve $v - e + f = 2$ olduğunu kontrol edin.
:::

::: exercise exr:col-edge-small {level=1}
Her çizgenin kromatik indeksini bir ayrıt boyaması ve bir alt sınırla birlikte bulun.

1. 6 köşeli yol çizgesi.
2. $K_4$ tam çizgesi ve $K_5$ tam çizgesi.
3. $K_{2,3}$ tam iki parçalı çizgesi.
4. $W_4$ tekerlek çizgesi: bir merkez köşe, $C_4$ döngü çizgesinin dört köşesine bağlanmıştır.
:::

::: exercise exr:col-euler-components {level=2}
$G$, $v$ köşeli, $e$ ayrıtlı, $f$ yüzlü ve $k$ bağlantılı bileşenli bir düzlem çizgesi olsun.

1. $v - e + f = 1 + k$ olduğunu ispatlayın. (İpucu: @thm:euler-formula ispatındaki gibi $e$ üzerinde tümevarım kullanın ve ispatın nerede değiştiğine dikkat edin.)
2. @prop:planar-edge-bound içindeki $e \le 3v - 6$ sınırının, $v \ge 3$ olan bütün düzlemsel çizgeler için, bağlantılı olsun ya da olmasın, geçerli olduğunu ispatlayın. (İpucu: sınırı en az 3 köşeli her bileşene uygulayın; bütün bileşenleri en çok 2 köşeli olan çizgeleri ayrıca ele alın.)
:::

::: exercise exr:col-petersen-nonplanar {level=2}
Bir döngüsü olan bir çizgenin çevresi, en kısa döngüsünün uzunluğudur.

1. $G$, çevresi $g \ge 3$ olan, döngüsü bulunan bağlantılı bir düzlemsel çizge olsun. $e \le \frac{g}{g - 2}(v - 2)$ olduğunu ispatlayın.
2. $g = 3$ ve $g = 4$ durumlarının @prop:planar-edge-bound içindeki iki sınırı verdiğini kontrol edin.
3. Petersen çizgesinde $v = 10$, $e = 15$ ve çevre 5'tir. Onun düzlemsel olmadığını ispatlayın.
:::

::: exercise exr:col-random-orders {level=2 compute=true}
@alg:greedy-coloring algoritmasını bir çizge üzerinde Welsh-Powell sırasıyla ve tohumlu bir üreteçten gelen $T$ rastgele sırayla çalıştıran ve bulunan en az renk sayısını bildiren bir program yazın. `examples/D1/coloring` içindeki `BestOfRandomOrders` bunu yapar.

1. Programı $m = 4, 8, 16$ için $2m$ köşeli taç çizgesi üzerinde ve $T = 100$ ile çalıştırın. 2 renk buluyor mu?
2. Programı Petersen çizgesi üzerinde ve $C_5$ çizgesinin Mycielski çizgesi üzerinde (bkz. @exr:col-mycielski) çalıştırın. Bu çizgelerin kromatik sayıları 3 ve 4'tür. Rastgele bir sıra kromatik sayıyı ne sıklıkla bulur?
3. Her çiftin $1/2$ olasılıkla ayrıt olduğu, 50 köşeli rastgele çizgeler için en iyi sayıyı $\Delta + 1$ ile ve @eq:col-welsh-powell sınırıyla karşılaştırın.
:::

::: exercise exr:col-lean-cycle {level=2 lean=true}
Mathlib ile Lean'de `SimpleGraph.cycleGraph n`, `Fin n` üzerindeki döngü çizgesidir ve `G.chromaticNumber`, `ℕ∞` içinde kromatik sayıdır. `SimpleGraph.chromaticNumber_cycleGraph_of_odd` teoremi, `2 ≤ n` ve `Odd n` olduğunda `(cycleGraph n).chromaticNumber = 3` olduğunu söyler.

1. `(SimpleGraph.cycleGraph 7).chromaticNumber = 3` olduğunu Lean'de ifade edin ve ispatlayın.
2. `SimpleGraph.Colorable.mono_left` teoremi, `n`-boyanabilir bir `G'` çizgesinin bir alt çizgesi olan `G ≤ G'` çizgesinin de `n`-boyanabilir olduğunu söyler. Bunu kullanarak `Fin 5` üzerinde `G ≤ completeGraph (Fin 5)` olan bir `G` çizgesinin 5-boyanabilir olduğunu ispatlayın.
3. Madde 2'nin @ex:col-wheel sonrasındaki açıklamayla nasıl uyuştuğunu açıklayın.
:::

::: lean exr:col-lean-cycle
:::

::: exercise exr:col-lean-bipartite {level=3 lean=true}
`SimpleGraph.Walk.three_le_chromaticNumber_of_odd_loop` teoremi, uzunluğu tek sayı olan kapalı bir yürüyüşü olan bir çizgenin kromatik sayısının en az 3 olduğunu söyler.

1. Bu teoremi ve `SimpleGraph.Walk` tanımını Mathlib içinde bulun ve uzunluğu tek sayı olan kapalı bir yürüyüşün ne olduğunu sözle yazın.
2. `Fin 3` üzerindeki tam çizgenin kromatik sayısının en az 3 olduğunu, uzunluğu 3 olan bir kapalı yürüyüşle Lean'de ispatlayın.
3. Uzunluğu tek sayı olan kapalı bir yürüyüş bir döngü olmak zorunda değildir. Uzunluğu tek sayı olan her kapalı yürüyüşün, uzunluğu tek sayı olan bir döngü içerdiğini kâğıt üzerinde ispatlayın. Böylece teorem @cor:col-three-odd-cycle ile uyuşur.
:::

::: lean exr:col-lean-bipartite
:::

::: exercise exr:col-degeneracy {level=3}
Bir $G$ çizgesinin en az bir köşeli her alt çizgesinde derecesi en çok $d$ olan bir köşe varsa $G$'ye $d$-dejenere denir.

1. $d$-dejenere bir $G$ çizgesinde $\chi(G) \le d + 1$ olduğunu ispatlayın. (İpucu: en küçük dereceli bir köşeyi tekrar tekrar çıkarın ve ters sırayla boyayın.)
2. Düzlemsel çizgelerin 5-dejenere olduğunu ispatlayın ve @prop:col-six-colors sonucunu yeniden çıkarın.
3. Ağaçların 1-dejenere olduğunu ve $n$ köşeli $d$-dejenere bir çizgenin en çok $dn$ ayrıtı olduğunu ispatlayın.
4. Madde 1'deki sınırın her çizge için en az @thm:greedy-bound kadar iyi olduğunu gösterin.
:::

::: exercise exr:col-five-color {level=3}
@thm:five-color ispatını bütün ayrıntılarıyla yazın.

1. $G - v$ çizgesinin neden düzlemsel olduğunu ve $v$ köşesinin komşularının saat yönündeki sırasının neden iyi tanımlı olduğunu açıklayın.
2. $v_3 \in K$ durumunda, $P$ yolunun ve $v v_1$ ile $v v_3$ ayrıtlarının bir döngü oluşturduğunu ispatlayın.
3. $v_2$ ve $v_4$ köşelerinin neden $C$ üzerinde olmadığını ve $G - v$ içinde $v_2$'den $v_4$'e giden her yolun neden $C$ ile kesiştiğini açıklayın.
4. İspat, $K$ zincirinin 1 ve 2 renklerinde değil de 1 ve 3 renklerinde olduğunu nerede kullanır?
5. İspatı, bir düzlem çizgesini 5 renkle boyayan bir algoritmaya dönüştürün ve adım sayısını tahmin edin.
:::

::: exercise exr:col-platonic {level=3}
Bir Platon cisminin yüzleri $p \ge 3$ kenarlı düzgün çokgenlerdir ve her köşede $q \ge 3$ yüz buluşur. Çizgesi, $q$-düzenli ve her yüzünün uzunluğu $p$ olan bağlantılı bir düzlem çizgesidir.

1. $qv = 2e = pf$ olduğunu ispatlayın.
2. @thm:euler-formula kullanarak $\frac{1}{p} + \frac{1}{q} = \frac12 + \frac1e$ olduğunu ispatlayın.
3. $(p, q)$ çiftinin $(3, 3)$, $(3, 4)$, $(4, 3)$, $(3, 5)$ ve $(5, 3)$ çiftlerinden biri olduğunu çıkarın ve her durumda $v$, $e$ ve $f$ değerlerini bulun. @fig:platonic-graphs ile karşılaştırın.
4. Bir futbol topu beşgenlerden ve altıgenlerden dikilir ve her köşede üç yüz bulunur. Tam 12 beşgeni olduğunu ispatlayın.
:::

::: exercise exr:col-konig-edge {level=3}
$G$, her köşesinin derecesi $d \ge 1$ olan iki parçalı bir çizge olsun.

1. Hall teoremini (@thm:hall) kullanarak $G$ çizgesinin bir mükemmel eşlemesi olduğunu ispatlayın.
2. Mükemmel eşlemeyi çıkarın ve $d$ üzerinde tümevarım kullanarak $\chi'(G) = d$ olduğunu ispatlayın.
3. Madde 2'yi kullanarak $Q_3$ küp çizgesi için 3 renkli bir ayrıt boyaması bulun.
:::

::: exercise exr:col-mycielski {level=4 source=mycielski1955}
$G$, köşeleri $x_1, \dots, x_n$ olan bir çizge olsun. $M(G)$ Mycielski çizgesinin köşeleri $x_1, \dots, x_n$, yeni köşeler $y_1, \dots, y_n$ ve bir köşe daha olan $z$'dir. Ayrıtları, $G$ çizgesinin ayrıtları, $G$ çizgesinin her $x_i x_j$ ayrıtı için bir $y_i x_j$ ayrıtı ve bütün $i$ için $y_i z$ ayrıtlarıdır.

1. $M(K_2)$ çizgesini çizin ve onun $C_5$ döngü çizgesi olduğunu gösterin. $M(C_5)$ çizgesinin 11 köşesi vardır ve ona Grötzsch çizgesi denir.
2. $G$ çizgesinde üçgen yoksa $M(G)$ çizgesinde de üçgen olmadığını ispatlayın.
3. $\chi(M(G)) \le \chi(G) + 1$ olduğunu ispatlayın.
4. $\chi(M(G)) \ge \chi(G) + 1$ olduğunu ispatlayın. (İpucu: $M(G)$ çizgesinin $k = \chi(G)$ renkle bir boyaması olduğunu varsayın ve $z$ köşesinin rengi $k$ olsun. Rengi $k$ olan her $x_i$ köşesini $y_i$ köşesinin rengiyle yeniden boyayın ve bunun $G$ çizgesinin $k - 1$ renkle bir boyamasını verdiğini gösterin.)
5. Her $k \ge 2$ için üçgeni olmayan ve kromatik sayısı $k$ olan bir çizge bulunduğunu çıkarın.
:::

## Konuşalım

- Açgözlü algoritma her köşeyi bir kez kullanır ve hiçbir rengi değiştirmez. @fig:greedy-order içindeki taç çizgesini örnek alarak bu kuralla neyi kazandığınızı ve neyi kaybettiğinizi tartışın.
- Dört renk teoremi ilk kez bir bilgisayarın yardımıyla ispatlandı. Bazı matematikçiler o dönemde ispatı kabul etmedi. Bir ispatı sizin için neyin ikna edici kıldığını ve bir ispat asistanında yapılan kontrolün cevabı değiştirip değiştirmediğini tartışın.
- Bir okul ders programı bir boyama problemidir. Bir boyama problemi olan başka bir planlama işi bulun ve köşelerin, ayrıtların ve renklerin neler olduğunu söyleyin.
