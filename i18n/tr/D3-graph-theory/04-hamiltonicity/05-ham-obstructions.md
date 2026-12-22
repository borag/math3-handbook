---
title: Döngünün var olmadığının ispatları
source: content/D3-graph-theory/04-hamiltonicity/05-ham-obstructions.md
source_hash: "afb2dad3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki teoremler yeter koşullar verir. Bir çizgenin Hamilton döngüsü olmadığını göstermek için her döngüyü dışarıda bırakan bir argüman gerekir. Bu kısım böyle üç argüman verir: iki parçalı bir çizgenin iki parçasının sayımı, bir durum incelemesi ve düzlem çizgeleri için bir formül.

## İki parçalı çizgeler

İki parçalı bir çizgedeki bir döngü iki parça arasında sırayla gidip gelir, bu yüzden her parçada aynı sayıda köşesi vardır. Bir yolda bu sayılar en çok bir farklıdır.

::: proposition prop:ham-bipartite-count
$G$, parçalarının büyüklükleri $a$ ve $b$ olan iki parçalı bir çizge olsun. $G$ bir Hamilton çizgesi ise $a = b$ olur. $G$ izlenebilir ise $\lvert a - b \rvert \le 1$ olur.
:::

::: lean prop:ham-bipartite-count
:::

Bu önerme @thm:ham-tough-necessary teoreminin özel bir durumudur. $a < b$ ise $a$ köşeli parçayı çıkarmak $b$ tane yalıtılmış köşe bırakır, bu yüzden $t(G) \le a/b < 1$ olur. @fig:ham-opening içindeki Herschel çizgesi bunun standart örneğidir. 11 köşesi, 18 ayrıtı ve 5 ile 6 köşeli iki parçası vardır, bu yüzden Hamilton döngüsü yoktur. Düzlemsel ve 3-bağlantılıdır, yani bir çokyüzlünün çizgesidir. Bir Hamilton yolu vardır; bu, önermeyle uyumludur.

## Petersen çizgesi

Petersen çizgesi iki parçalı değildir ve $4/3$-dayanıklıdır. Şimdiye kadarki testler uygulanamaz, bu yüzden bir durum incelemesi yaparız. Köşelerini @fig:ham-petersen içindeki gibi numaralayın: dış döngü $u_0 u_1 u_2 u_3 u_4$'tür, iç köşelerde her $v_i$ köşesi $v_{i+2}$'ye komşudur ve kollar $u_i v_i$ ayrıtlarıdır. Bütün indisler 5 modülündedir.

::: theorem thm:ham-petersen {lean="none: D1 has the Petersen graph, but a check with decide is too slow and a proof by hand is long"}
Petersen çizgesi Hamilton çizgesi değildir.
:::

::: proof
$C$'nin bir Hamilton döngüsü olduğunu varsayalım. Beş kol, dış ve iç köşeler arasındaki ayrıtların tamamıdır. Bir döngü iki küme arasında çift sayıda geçiş yapar ve geçmek zorundadır, bu yüzden $C$ iki ya da dört kol içerir.

$C$'nin iki kol içerdiğini varsayalım. O zaman dış köşeler $C$'nin tek bir yolunu oluşturur ve bu yol, dış döngüden bir $u_j u_{j+1}$ ayrıtı çıkarılarak elde edilir. Yolun uçları $u_j$ ve $u_{j+1}$'dir, bu yüzden $C$, $u_j v_j$ ve $u_{j+1} v_{j+1}$ kollarını içerir. Bu durumda iç köşeler, beşinin hepsinden geçen ve $v_j$'den $v_{j+1}$'e giden bir yol oluşturur. İç çizge $v_0 v_2 v_4 v_1 v_3$ 5-döngüsüdür ve bu döngünün bütün köşelerinden geçen bir yolun uçları komşudur. Ama $v_j$ ve $v_{j+1}$ komşu değildir. Bu bir çelişkidir.

$C$'nin dört kol içerdiğini varsayalım. Çizgede $u_i$'yi $u_{i+1}$'e, $v_i$'yi $v_{i+1}$'e götüren bir dönme vardır, bu yüzden $C$ üzerinde olmayan kolun $u_0 v_0$ olduğunu varsayabiliriz. Her köşenin derecesi 3'tür ve $C$ üzerindeki derecesi 2'dir. Bu yüzden $C$, $u_0 u_1$, $u_0 u_4$, $v_0 v_2$ ve $v_0 v_3$ ayrıtlarını içerir. $u_1$ köşesinde $u_1 v_1$ kolu ve $u_0 u_1$ ayrıtı vardır, bu yüzden $u_1 u_2$ ayrıtı $C$ üzerinde değildir. Aynı biçimde $v_3$ köşesinde kendi kolu ve $v_0 v_3$ ayrıtı vardır, bu yüzden $v_1 v_3$ ayrıtı $C$ üzerinde değildir. O zaman $v_1$ köşesi öbür ayrıtı olan $v_1 v_4$'ü kullanmak zorundadır. Şimdi $C$, $u_0 u_1$, $u_1 v_1$, $v_1 v_4$, $v_4 u_4$ ve $u_4 u_0$ ayrıtlarını, yani uzunluğu 5 olan bir döngüyü içerir. Bir Hamilton döngüsü daha kısa bir döngü içeremez. Bu bir çelişkidir.
:::

::: figure fig:ham-petersen {fig=d3-ham-petersen width=0.5}
Dört kol durumu; $u_0 v_0$ döngü üzerinde değildir. Düz çizilen ayrıtlar zorunludur, renkli olanlar $u_0 u_1 v_1 v_4 u_4$ 5-döngüsünü kapatır. Kesikli ayrıtlar döngü üzerinde değildir.
:::

Petersen çizgesi Hamilton çizgesi olmaya yakındır. Herhangi bir köşesi çıkarılınca bir Hamilton çizgesi kalır ve Petersen çizgesi izlenebilirdir (@exr:ham-petersen-minus ve @exr:ham-petersen-path).

## Grinberg formülü

$G$, bir $C$ Hamilton döngüsü olan bir düzlem çizgesi olsun. Döngü kapalı bir eğridir ve $G$'nin yüzlerini $C$'nin içindeki ve dışındaki yüzler olarak ikiye ayırır. Uzunluğu $k$ olan yüzlerin içerideki sayısı $f'_k$, dışarıdaki sayısı $f''_k$ olsun.

::: theorem thm:ham-grinberg (Grinberg) {lean="none: needs the faces of plane graphs, which Mathlib does not have"}
$C$, bir $G$ düzlem çizgesinin bir Hamilton döngüsü ise şu eşitlik sağlanır:
$$ \sum_{k \ge 3} (k - 2) (f'_k - f''_k) = 0 . $$
:::

::: proof
$n$ köşe sayısı olsun. $G$'nin $C$ içindeki ayrıtları $C$'nin kirişleridir; sayılarına $d'$ diyelim. Kirişler kesişmez ve her kiriş bir bölgeyi ikiye ayırır, bu yüzden $C$'nin içinde $d' + 1$ yüz vardır. $C$'nin her ayrıtı bir iç yüzün, her kiriş ise iki iç yüzün üzerindedir. Böylece iç yüzlerin uzunluklarının toplamı $n + 2d'$ olur. Bu şunu verir:
$$ \sum_k (k - 2) f'_k = (n + 2d') - 2(d' + 1) = n - 2 . $$
Aynı sayım, dış yüz de dâhil edilerek $C$'nin dışında da uygulanır, bu yüzden $\sum_k (k - 2) f''_k = n - 2$ olur. Fark 0'dır.
:::

Bu özdeşliğe **Grinberg formülü** (Grinberg's formula) denir [@grinberg1968]. @fig:ham-grinberg içindeki resim formülü beşgen prizma üzerinde kontrol ediyor. Formül bir test olarak yararlıdır: yüzlerin iki tarafa hiçbir ayrılışı formülü sağlamıyorsa $G$'nin Hamilton döngüsü yoktur. Küçük bir sayı modülünde yapılan aritmetik çoğu zaman bütün ayrılışları dışarıda bırakır (@exr:ham-grinberg-mod3).

::: figure fig:ham-grinberg {fig=d3-ham-grinberg width=0.5}
Beşgen prizma üzerinde Grinberg formülü, $n = 10$. Renkli döngünün içinde uzunluğu 4 olan dört yüz vardır ve $4 \cdot 2 = 8$. Dışında uzunluğu 4 olan bir yüz ve uzunluğu 5 olan iki yüz vardır ve $2 + 3 + 3 = 8$.
:::

Formülün tarihi Tait'in bir sanısına uzanır. Tait, 3-düzenli ve 3-bağlantılı her düzlemsel çizgenin Hamilton çizgesi olduğunu ileri sürmüştü; bu doğru olsaydı dört renk teoremi bundan çıkardı. Tutte 46 köşeli bir karşı örnek buldu [@tutte1946]. Onun argümanı, çizgenin hiçbir Hamilton döngüsünün gereken biçimde geçemeyeceği bir kısmı üzerinde yapılan bir durum incelemesidir. Grinberg formülü bu türden başka karşı örnekler için kısa ispatlar verir.

::: check chk:ham-obstructions
1. $3 \times 3$ ızgarasının, yani $1 \le i, j \le 3$ için $(i, j)$ köşelerinden ve uzaklığı 1 olan noktalar arasındaki ayrıtlardan oluşan çizgenin, Hamilton çizgesi olmadığını gösterin.
2. @thm:ham-petersen ispatında $C$ neden tek bir kol ya da beş kolun hepsini içeremez?
3. $Q_3$ küpü, uzunluğu 4 olan altı yüzlü bir düzlem çizgesidir. Bir Hamilton döngüsünün içinde kaç yüz bulunur?
:::
