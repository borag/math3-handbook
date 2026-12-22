---
title: Alıştırmalar
source: content/D1-discrete-mathematics/10-connectivity/exercises.md
source_hash: "5ff6f728"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:conn-find-paths {level=1}
@fig:walk-trail-path içindeki çizgeyi kullanın.

1. 1'den 4'e giden bütün yolları listeleyin.
2. Bütün döngüleri listeleyin, her birini bir kez yazın.
3. $d(1, 4)$ değerini ve çizgenin çapını bulun.
:::

::: exercise exr:conn-components-count {level=1}
$G$ çizgesinin köşeleri $2, 3, \dots, 15$'tir ve $u$ ile $v$, 1'den büyük bir ortak çarpanları olduğunda komşudur. $G$'nin bileşenlerini bulun. $G$'yi olabildiğince az yeni ayrıt ekleyerek bağlantılı yapmak için hangi ayrıtları eklersiniz?
:::

::: exercise exr:conn-distances {level=1}
$Q_3$ hiperküpünde $000$ kelimesinden başlayarak genişlik öncelikli arama yapın. Her uzaklıkta kaç köşe vardır? $Q_d$'nin kaç kelimesi $00 \cdots 0$ kelimesine $k$ uzaklıktadır?
:::

::: exercise exr:conn-euler-given {level=1}
Bu çizgelerden hangilerinin Euler devresi vardır, hangilerinin kapalı olmayan bir Euler patikası vardır, hangilerinin ikisi de yoktur? Çizgeler $K_6$, $K_{2,5}$, Petersen çizgesi, sekizyüzlü (6 köşe, her köşe biri hariç hepsine komşu) ve $W_5$ tekerleğidir. Tekerlek, $C_5$ döngüsüne beşinin hepsine komşu bir köşe daha eklenerek elde edilir.
:::

::: exercise exr:conn-min-degree-path {level=2}
$G$, $\delta(G) \ge k \ge 1$ olan bir çizge olsun.

1. $G$'nin $k$ uzunluğunda bir yolu olduğunu gösterin. (İpucu: en uzun bir yolun son köşesine bakın.)
2. $k \ge 2$ için $G$'nin uzunluğu en az $k + 1$ olan bir döngüsü olduğunu gösterin.
3. İki sınırın da en iyi sınır olduğunu gösterin.
:::

::: exercise exr:conn-dominoes {level=2}
Bir domino takımında $0$ ile $6$ arasındaki sayılardan her $\{a, b\}$ çifti için bir taş vardır, $a = b$ de olabilir, yani 28 taş. Bir domino halkasında komşu taşlar eşit sayılarla birbirine değer.

1. Takımı $0, \dots, 6$ köşeleri üzerinde ilmekleri olan bir çoklu çizge olarak modelleyin ve 28 taşın hepsinin tek bir halkaya sığdığını gösterin.
2. $0$ ile $5$ arasındaki sayılardan oluşan, 21 taşlı takım için, hiçbir halkanın ve hiçbir tek sıranın bütün taşları kullanmadığını gösterin.
3. Bu 21 taşın hepsini birlikte kullanan sıraların sayısı en az kaçtır?
:::

::: exercise exr:conn-two-regular {level=2}
Her 2-düzenli çizgenin, ortak köşesi olmayan döngülerin birleşimi olduğunu gösterin. (İpucu: her bileşenin bir döngü olduğunu gösterin.)
:::

::: exercise exr:conn-bridge-even {level=2}
$G$, her köşesinin derecesi çift olan bir çizge olsun. $G$'nin köprüsü olmadığını gösterin. (İpucu: $uv$ bir köprüyse, $G - uv$ içinde $u$'nun bileşenine bakın ve derecesi tek sayı olan köşelerini sayın.)
:::

::: exercise exr:conn-gray-code {level=2}
Uzunluğu $d$ olan $2^d$ ikili kelimenin hepsinden oluşan ve ardışık herhangi iki kelimenin, ayrıca sonuncu ile birincinin, tek bir yerde farklı olduğu listeye $d$ mertebeli bir [Gray kodu]{.idx} denir.

1. $d \ge 2$ için $d$ mertebeli bir Gray kodunun $Q_d$'nin bir Hamilton döngüsü olduğunu gösterin.
2. $d$ mertebeli bir $w_1, \dots, w_{2^d}$ Gray kodundan $d + 1$ mertebeli bir kod kurun: önce $0 w_1, \dots, 0 w_{2^d}$, sonra $1 w_{2^d}, \dots, 1 w_1$ yazın. Bunun işe yaradığını ispatlayın ve 3. mertebeden kodu yazın.
:::

::: exercise exr:conn-bfs-maze {level=2 compute=true}
İşte bir labirent. `#` bir duvardır, öteki hücreler açıktır; yalnızca bir kenarı ortak olan açık hücreler arasında hareket edersiniz.

```text
###########
#S..#.....#
#.#.#.###.#
#.#...#...#
#.#####.###
#...#...#.#
###.#.###.#
#...#.....#
#.#######.#
#........E#
###########
```

1. `examples/D1/bfs` içindeki `Maze` ile çizgeyi kurun ve `Path` ile `S`'den `E`'ye giden en kısa yolun uzunluğunu bulun.
2. Kaç açık hücre vardır ve `S`'den kaçına ulaşabilirsiniz? Hangi açık hücre `S`'ye en uzaktır?
3. `examples/D1/dfs` içindeki `Search`'i kullanın ve ebeveynleri izleyerek `E`'den `S`'ye dönün. Bu yol ne kadar uzundur? Neden daha uzundur?
:::

::: exercise exr:conn-dirac-sharp {level=3}
@thm:dirac teoremindeki sınırın her $n \ge 3$ için keskin olduğunu gösterin: $n$ köşeli, $\delta = \lceil n/2 \rceil - 1$ olan ve Hamilton çizgesi olmayan bir çizge verin. (İpucu: tek sayı olan $n$ için tek bir ortak köşesi olan iki tam çizge kullanın; çift sayı olan $n$ için @prop:conn-hamilton-components kullanın.)
:::

::: exercise exr:conn-petersen-hamilton {level=3}
Petersen çizgesini Bölüm 9'daki gibi çizin: $u_0, \dots, u_4$ dış döngüsü, $v_i$'nin $v_{i+2}$'ye komşu olduğu (indisler mod 5) $v_0, \dots, v_4$ iç köşeleri ve $u_i v_i$ kolları. $C$ bir Hamilton döngüsü olsun.

1. $C$'nin çift sayıda kol, yani 2 ya da 4 kol kullandığını gösterin.
2. $C$'nin iki kol kullandığını varsayın. $C$'nin beş dış köşenin hepsinden geçen, uçları dış döngüde komşu olan bir yol kullandığını ve aynısının iç köşeler için de geçerli olduğunu gösterin. Bir çelişki elde edin.
3. $C$'nin $u_0 v_0$ dışındaki bütün kolları kullandığını varsayın. $C$'nin $u_4 u_0$, $u_0 u_1$, $v_1 v_4$ ayrıtlarını ve $u_1$ ile $u_4$ köşelerindeki kolları içermesi gerektiğini gösterin ve bir çelişki elde edin.
:::

::: exercise exr:conn-max-cut {level=3}
$m$ ayrıtlı her çizgenin, en az $m/2$ ayrıtlı iki parçalı bir alt çizgesi olduğunu gösterin. (İpucu: köşeleri iki tarafa bölün. Bir köşenin kendi tarafında öbür taraftan daha çok komşusu olduğu sürece onu taşıyın. Bunun bittiğini gösterin ve sonunda her köşeye bakın.)
:::

::: exercise exr:conn-hierholzer-compute {level=3 compute=true}
`examples/D1/euler` içindeki `Circuit` ve `Trail`'i kullanın.

1. $K_7$'nin bir Euler devresini bulun, 22 köşelik bir liste. Bir programla, 21 köşe çiftinin her birinin listede tam bir kez iki komşu olarak göründüğünü kontrol edin.
2. @exr:conn-dominoes alıştırmasındaki 28 dominonun hepsinin bir halkasını bulun.
3. `Trail` ile Königsberg çoklu çizgesinin Euler patikası olmadığını ve $B$, $C$, $D$ kara parçalarından ikisi arasına yeni bir köprü eklenince bir Euler patikası olduğunu kontrol edin.
:::

::: exercise exr:conn-ore-closure {level=4}
$G$, $n \ge 3$ köşeli bir çizge olsun.

1. Ore teoremini [@ore1960] ispatlayın: komşu olmayan her $u$ ve $v$ köşe çifti için $\deg u + \deg v \ge n$ ise $G$ bir Hamilton çizgesidir. (İpucu: ayrıt sayısı olabildiğince çok bir karşı örnek alın, böylece her yeni $uv$ ayrıtı için $G + uv$ Hamilton çizgesi olsun; sonra @fig:dirac-rotation içindeki adımı tekrarlayın.)
2. Bondy ve Chvátal [@bondy1976] bunu keskinleştirir. Gösterin: $u$ ve $v$ komşu değilse, $\deg u + \deg v \ge n$ ise ve $G + uv$ bir Hamilton çizgesiyse, $G$ bir Hamilton çizgesidir.
3. $G$'nin kapanışı, $G$'ye, mevcut çizgenin dereceleriyle $\deg u + \deg v \ge n$ olan $uv$ ayrıtları, böyle bir ayrıt olduğu sürece eklenerek elde edilir. Kapanışı tam çizge ise $G$'nin bir Hamilton çizgesi olduğunu gösterin.
4. Madde 3'teki teoremin uygulanabildiği ama Ore teoreminin uygulanamadığı bir çizge verin.
:::
