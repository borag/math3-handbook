---
title: Düzlem çizgeleri ve Euler formülü
source: content/D1-discrete-mathematics/13-colorings-planar/05-plane-graphs.md
source_hash: "b7dacea5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir haritanın çizgesi özel bir özelliğe sahiptir. Her ülkeye bir başkent koyun ve her ayrıtı, bir başkentten ortak sınırı geçerek öbür başkente giden bir yol olarak çizin. Farklı ülkelerdeki yollar hiçbir zaman kesişmez, bu yüzden çizge düzlemde kesişmeler olmadan çizilmiş olur. Bu biçimde çizilebilen çizgeler düzlemsel çizgelerdir.

## Çizimler

Geometriyi basit tutmak için ayrıtları çokgensel yaylar olarak çizeriz. Çokgensel yay, uç uca eklenmiş sonlu sayıda doğru parçasından oluşan ve kendini kesmeyen bir eğridir.

::: definition def:plane-graph (Düzlem çizgesi)
Bir $G$ çizgesinin düzlemde çizimi, her köşeyi bir noktaya yerleştirir ve farklı köşeler için farklı noktalar kullanır. Her $uv$ ayrıtını, $u$'nun noktasından $v$'nin noktasına giden bir çokgensel yay olarak çizer. İki yay yalnızca ortak bir uçta buluşabilir ve bir yay, kendi iki ucu dışında hiçbir köşeden geçmez. Böyle bir çizimle birlikte verilen çizgeye **düzlem çizgesi** (plane graph) denir. Düzlemde bir çizimi olan çizgeye **düzlemsel çizge** (planar graph) denir.
:::

Bir düzlemsel çizgenin birçok çizimi vardır ve bir düzlem çizgesi bunlardan biridir. @fig:map-coloring içindeki haritanın çizgesinin bir çizimi (b) resminde verilmiştir, yani o çizge düzlemseldir. $K_4$ tam çizgesi düzlemseldir: bir üçgen çizin ve dördüncü köşeyi içine koyup üç köşeye bağlayın. Kısım 6, $K_5$'in düzlemsel olmadığını ispatlar.

## Yüzler

Bir çizimin noktalarını ve yaylarını düzlemden çıkarın. Geriye kalan kısım bölgelere ayrılır: iki nokta, çizime değmeyen bir çokgensel yayla birleştirilebiliyorsa aynı bölgededir.

::: definition def:face (Yüz)
Bir düzlem çizgesinin **yüz**leri (face), çiziminin düzlemin geri kalanını böldüğü bölgelerdir. Sınırsız olan tek bir yüz vardır; ona dış yüz denir. Bir yüzün uzunluğu, sınırındaki ayrıt sayısıdır; yüz bir ayrıtın her iki yanında da bulunuyorsa o ayrıt iki kez sayılır.
:::

@fig:plane-graph-faces içindeki resim, bir düzlem çizgesini dört yüzüyle birlikte gösteriyor.

::: figure fig:plane-graph-faces {fig=d1-plane-graph-faces width=0.55}
$v = 7$ köşesi, $e = 9$ ayrıtı ve $f = 4$ yüzü $f_1, \dots, f_4$ olan bir düzlem çizgesi; $f_4$ yüzü dış yüzdür. $f_1$ ve $f_3$ yüzlerinin uzunluğu 3'tür. $f_2$ yüzünün uzunluğu 5'tir, çünkü 3'ten 6'ya giden ayrıt onun içinde kalır ve iki kez sayılır. Dış yüzün uzunluğu 7'dir, çünkü 1'den 5'e giden ayrıt iki kez sayılır.
:::

Her ayrıt boyunca iki yanının her birinde bir kez yürüyün. Her yan tek bir yüzde bulunur, bu yüzden her ayrıt yüzlerin uzunlukları toplamına 2 ekler. Böylece yüzlerin uzunlukları toplamı $2e$ eder; bu, yüzler için bir el sıkışma sayımıdır. Resimde $3 + 5 + 3 + 7 = 18 = 2 \cdot 9$ olur.

Düzlemin geometrisinden bir olguya ihtiyacımız var. Kapalı çokgen, sonlu sayıda doğru parçasından oluşan ve kendini kesmeyen kapalı bir eğridir.

::: theorem thm:col-jordan (Çokgenler için Jordan eğri teoremi)
Kapalı bir çokgen, düzlemin geri kalanını tam iki bölgeye ayırır: sınırlı bir iç bölge ve sınırsız bir dış bölge. İçteki bir noktadan dıştaki bir noktaya giden her çokgensel yay çokgenle kesişir.
:::

C. Jordan teoremi 1887'de bütün kapalı eğriler için ifade etti. Çokgenler için ispat temel düzeydedir ama uzundur ve onu burada vermiyoruz; bkz. [@diestel2017, Kısım 4.1]. Bir düzlem çizgesinde, çizgenin bir döngüsü kapalı bir çokgen olarak çizilir. Bu yüzden bir döngü üzerindeki bir ayrıtın iki yanı farklı yüzlerde bulunur: bir yan döngünün içinde, öbür yan dışındadır.

## Euler formülü

1750'de L. Euler, bir dışbükey cismin köşe, ayrıt ve yüz sayılarının $v - e + f = 2$ eşitliğini sağladığını fark etti. Bir küpte $8 - 12 + 6 = 2$ olur. Aynısı her bağlantılı düzlem çizgesi için de geçerlidir. Yukarıdaki resimde $7 - 9 + 4 = 2$ olur.

::: theorem thm:euler-formula (Euler formülü)
$G$, $v$ köşeli, $e$ ayrıtlı ve $f$ yüzlü bağlantılı bir düzlem çizgesi olsun. O zaman şu eşitlik geçerlidir:
$$ v - e + f = 2 . $$ {#eq:col-euler}
:::

::: proof
$e$ üzerinden tümevarım kullanırız. $e = 0$ ise $G$ bağlantılı olduğu için tek bir köşedir. Çizimi bir noktadır, düzlemin geri kalanı tek bir yüzdür ve $1 - 0 + 1 = 2$.

$e \ge 1$ olsun ve formülün daha az ayrıtlı bağlantılı düzlem çizgeleri için geçerli olduğunu varsayın. @fig:euler-formula-steps içindeki resimde gösterilen iki durum vardır.

Önce $G$'nin bir döngüsü olsun ve $xy$ bu döngü üzerinde bir ayrıt olsun. @thm:col-jordan gereğince $xy$'nin iki yanındaki yüzler farklıdır: biri döngünün içinde, biri dışındadır. $xy$'nin yayını kaldırın. $G - xy$ çizgesi hâlâ bağlantılıdır, çünkü $x$ ile $y$ döngünün geri kalanıyla hâlâ birbirine bağlıdır. Yayın iki yanındaki yüzler tek bir bölge olur, çünkü yayın iki yanındaki yakın noktalar artık birleştirilebilir. Öbür yüzler değişmez. Böylece $G - xy$ çizgesinin $v$ köşesi, $e - 1$ ayrıtı ve $f - 1$ yüzü vardır ve tümevarımla $v - (e - 1) + (f - 1) = 2$ olur. Bu, $G$ için @eq:col-euler eşitliğidir.

Şimdi $G$'nin döngüsü olmasın. O zaman $G$ bir ağaçtır ve $e \ge 1$ olduğu için @prop:tree-two-leaves gereğince bir $x$ yaprağı vardır. $x$'e değen ayrıt $xy$ olsun. Aynı yüz $xy$ yayının her iki yanında bulunur, çünkü serbest uç $x$'in çevresinde kısa bir yürüyüş iki yanı birleştirir. $x$'i ve yayını kaldırın. $G - x$ çizgesi bağlantılıdır ve yüzler değişmez. Böylece $G - x$ çizgesinin $v - 1$ köşesi, $e - 1$ ayrıtı ve $f$ yüzü vardır ve tümevarımla $(v - 1) - (e - 1) + f = 2$ olur; bu da yine @eq:col-euler eşitliğidir.
:::

::: figure fig:euler-formula-steps {fig=d1-euler-formula-steps width=1.0}
Euler formülünün ispatındaki iki adım. (a) Kesikli ayrıt bir döngü üzerindedir, bu yüzden iki yanındaki yüzler farklıdır. (b) Bu ayrıt olmadan iki yüz tek bir yüz olur: ayrıt sayısı ve yüz sayısı 1'er azalır. (c) Bir ağaçta tek yüz vardır; bir yaprağı ve kesikli ayrıtını kaldırmak $v$ ve $e$ değerlerini 1'er azaltır.
:::

İspat formülden fazlasını gösterir. Yüz sayısı çizime bağlı değildir: bağlantılı bir düzlemsel çizgenin her çiziminin $f = 2 - v + e$ yüzü vardır.

::: example ex:col-euler-examples (Örneklerde Euler formülü)
1. $v$ köşeli bir ağacın $e = v - 1$ ayrıtı ve bir yüzü vardır: $v - (v - 1) + 1 = 2$.
2. Çokgen olarak çizilen $C_n$ döngüsünün iç ve dış olmak üzere iki yüzü vardır: $n - n + 2 = 2$.
3. $K_4$'ün, içinde bir köşe olan üçgen olarak çizimi, her birinin uzunluğu 3 olan 4 yüzü vardır: $4 - 6 + 4 = 2$.
:::

::: pitfall pit:col-euler-connected (Euler formülü bağlantılı bir çizge ister)
Yan yana iki üçgen çizin. Çizimde $v = 6$, $e = 6$ ve $f = 3$ yüz vardır: iki iç ve bir dış. O zaman $v - e + f = 3$ olur, 2 değil. İspat, bağlantılılığı başlangıç adımında ve bir döngü üzerindeki ayrıtı kaldırırken kullandı. $k$ bileşenli bir düzlem çizgesi için doğru formül $v - e + f = 1 + k$'dır; bu, @exr:col-euler-components alıştırmasının konusudur.
:::

::: check chk:col-plane
1. Bağlantılı bir düzlem çizgesinin 10 köşesi ve 15 ayrıtı var. Kaç yüzü vardır?
2. Bir düzlem çizgesinin yüzlerinin uzunlukları 3, 4, 4 ve 5'tir. Kaç ayrıtı vardır?
3. Bağlantılı bir düzlem çizgesinin 5 köşesi, 4 ayrıtı ve 2 yüzü olabilir mi?
:::
