---
title: Çok sayıda ayrıt üçgen zorlar
source: content/D11-olympiad-combinatorics/09-olympiad-graphs/03-ogr-many-edges.md
source_hash: "bdb9b062"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çizgedeki üçgen, herhangi ikisi birbirine bağlı üç köşeden oluşan kümedir. Pek çok olimpiyat problemi, yeterince tanışıklığı olan bir grubun içinde hepsi birbirini tanıyan üç kişinin bulunduğunu söyler. Bölüm 6, bu türden temel sınırı iki yoldan sayma ile ispatladı (@ex:dbc-mantel). Bu kısım sınırı bu kez tümevarımla yeniden ispatlar, sonra fazla ayrıtların kaç üçgen zorladığını sayar.

## Tümevarımla Mantel sınırı

::: proposition prop:ogr-triangle (Mantel)
$n$ köşeli ve üçgen içermeyen bir çizgenin en çok $n^2/4$ ayrıtı vardır.
:::

::: proof
$n$ üzerinden, ikişer adımla ilerleyen tümevarım kullanırız. Bir köşeli çizgenin $0 \le 1/4$ ayrıtı vardır, iki köşeli çizgenin ise en çok $1 = 4/4$ ayrıtı vardır. $n \ge 3$ olsun ve $G$, $n$ köşeli, üçgen içermeyen bir çizge olsun. $G$'nin hiç ayrıtı yoksa ispatlanacak bir şey yoktur. Aksi hâlde bir $uv$ ayrıtı alın.

Hiçbir köşe hem $u$'ya hem de $v$'ye bağlı değildir, çünkü böyle bir köşe bir üçgen oluştururdu. Demek ki $u$'nun komşuları ile $v$'nin komşuları ayrık köşe kümeleridir ve $\deg(u) + \deg(v) \le n$ olur. $u$ ya da $v$ üzerindeki ayrıtların sayısı $\deg(u) + \deg(v) - 1 \le n - 1$'dir, çünkü $uv$ ayrıtı iki kez sayılır. $u$ ve $v$'yi çıkarın. Geriye kalan, $n - 2$ köşeli ve üçgen içermeyen bir çizgedir ve tümevarım hipotezine göre en çok $(n - 2)^2/4$ ayrıtı vardır. Böylece
$$ e \le \frac{(n - 2)^2}{4} + n - 1 = \frac{n^2 - 4n + 4 + 4n - 4}{4} = \frac{n^2}{4} . $$
:::

::: lean prop:ogr-triangle
:::

Çift $n$ için sınıra [[complete-bipartite-graph|tam iki parçalı çizge]] $K_{n/2, n/2}$ ile ulaşılır. Bu çizgede üçgen yoktur, çünkü iki yanının içinde ayrıt yoktur ve bir üçgenin üç köşesinden ikisinin aynı yanda olması gerekirdi. @fig:ogr-triangle-free bu çizgeyi $n = 8$ için ve ispatın adımını gösteriyor.

::: figure fig:ogr-triangle-free {fig=d11-ogr-triangle-free}
Solda: $16 = 8^2/4$ ayrıtlı ve üçgensiz $K_{4,4}$ tam iki parçalı çizgesi. Üst yanın içine eklenen bir ayrıt daha (kesikli çizgi) renkli bir üçgen oluşturur. Sağda: sekiz köşeli ve üçgensiz bir çizgede bir $uv$ ayrıtı. Hiçbir köşe hem $u$'ya hem de $v$'ye bağlı değildir, bu yüzden $\deg(u) + \deg(v) \le 8$ olur. Burada toplam 7'dir.
:::

Mantel sınırı 1907'de ispatladı. Üçgen yerine $r$ köşeli bir [[clique|klik]] için ekstremal çizgeler köşeleri $r - 1$ hemen hemen eşit parçaya böler ve farklı parçalardaki herhangi iki köşeyi birleştirir. Bu, D3 Bölüm 8'in konusu olan Turán teoremidir ve @exr:ogr-k4-free, $r = 4$ durumunu ele alır.

## Üçgenleri saymak

$n^2/4$'ten çok ayrıtı olan $n$ köşeli bir çizgede üçgen vardır. Daha çok ayrıtı olan çizgede daha çok üçgen vardır ve @prop:ogr-triangle ispatı bunları nasıl sayacağınızı gösterir. $t$, üçgenlerin sayısı olsun.

::: proposition prop:ogr-many-triangles (Ayrıtlardan üçgenler)
$n$ köşeli ve $m$ ayrıtlı bir çizgenin en az
$$ t \ge \frac{m (4m - n^2)}{3n} $$ {#eq:ogr-many-triangles}
üçgeni vardır.
:::

::: proof
Bir $uv$ ayrıtı alın. $u$'nun komşuları ile $v$'nin komşuları $n$ köşe arasındadır. Bu yüzden en az $\deg(u) + \deg(v) - n$ köşe her ikisinin de komşusudur ve bunların her biri $u$ ve $v$ ile bir üçgen oluşturur. Bunu $m$ ayrıt üzerinden toplayın. Bir üçgenin üç ayrıtı vardır, bu yüzden her üçgen üç kez sayılır:
$$ 3t \ge \sum_{uv} \bigl( \deg(u) + \deg(v) \bigr) - mn = \sum_{v} \deg(v)^2 - mn . $$
İkinci adım, @ex:dbc-mantel içindeki gibi, her $v$ köşesini kendi $\deg(v)$ ayrıtının her biri için bir kez sayar. Derecelerin toplamı $2m$'dir ve ortalamaları $d = 2m/n$'dir. O zaman
$$ 0 \le \sum_v \bigl( \deg(v) - d \bigr)^2 = \sum_v \deg(v)^2 - 2d \cdot 2m + n d^2 = \sum_v \deg(v)^2 - \frac{4m^2}{n} . $$
Böylece $3t \ge 4m^2/n - mn = m(4m - n^2)/n$ bulunur.
:::

$m \le n^2/4$ için sınır hiçbir şey söylemez ve bu, $K_{n/2, n/2}$ ile uyumludur. $n^2/4$'ün üstünde sınır hızla büyür.

::: example ex:ogr-ten-people (On kişi, 26 arkadaşlık)
10 kişilik bir grupta 26 arkadaş ikilisi var. O zaman @eq:ogr-many-triangles şunu verir:
$$ t \ge \frac{26 \cdot (104 - 100)}{30} = \frac{104}{30} > 3 , $$
yani içindeki herhangi iki kişinin arkadaş olduğu en az dört üçlü vardır. $n^2/4 = 25$ sınırı yalnızca bir tanesini güvence eder.
:::

Sınır her zaman keskin değildir ama bazı çizgeler için keskindir. Her ayrıtı tam olarak $2d - n$ üçgen içinde bulunan bir [[regular-graph|düzenli çizge]] sınıra ulaşır, çünkü o zaman ispattaki iki eşitsizliğin ikisi de eşitliktir. $K_n$ tam çizgesi bir örnektir: $m = \binom{n}{2}$, $d = n - 1$ ve sınır, üçgenlerinin sayısı olan $\binom{n}{3}$'ü verir. Daha keskin bir sayım @exr:ogr-rademacher alıştırmasının konusudur.

::: check chk:ogr-many-edges
1. 5 köşeli, 6 ayrıtlı ve üçgensiz bir çizge bulun. Böyle hiçbir çizgenin neden 7 ayrıtı olamaz?
2. @prop:ogr-triangle ispatında $n = 6$ için $u$'ya ya da $v$'ye en çok kaç ayrıt değebilir?
3. @eq:ogr-many-triangles ifadesini $K_4$ için hesaplayın ve $K_4$'ün üçgen sayısıyla karşılaştırın.
4. 8 köşeli bir çizgenin 20 ayrıtı var. @prop:ogr-many-triangles kaç üçgeni güvence eder?
:::
