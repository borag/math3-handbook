---
title: On iki kartın iki karıştırması
source: content/A15-finite-group-theory/01-permutation-groups/01-prim-opening.md
source_hash: "c6b84bb8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

On iki kartlık bir destenin yerlerini en üstteki 0'dan en alttaki 11'e kadar numaralayın. Karıştırma, yerlerin bir permütasyonudur: $t$ yerindeki kartı yeni bir yere gönderir. @fig:prim-opening içindeki iki karıştırma şunlardır:

$$
r(t) = 11 - t, \qquad s(t) = \min(2t, \, 23 - 2t) .
$$ {#eq:prim-shuffles}

$t \le 5$ için küçük olan sayı $2t$'dir, bu yüzden üst yarı $0, 2, 4, 6, 8, 10$ yerlerine gider. $t \ge 6$ için küçük olan $23 - 2t$'dir, bu yüzden alt yarı $11, 9, 7, 5, 3, 1$ yerlerine gider. Devirlerin çarpımı olarak iki karıştırma şöyledir:

$$
r = (0\ 11)(1\ 10)(2\ 9)(3\ 8)(4\ 7)(5\ 6), \qquad s = (1\ 2\ 4\ 8\ 7\ 9\ 5\ 10\ 3\ 6\ 11) .
$$ {#eq:prim-shuffle-cycles}

$r$ karıştırması kendi kendini geri alır, $s$'nin mertebesi ise 11'dir. Bir karıştırmalar dizisi, $r$ ve $s$ harflerinin bir çarpımıdır. $r^{-1} = r$ ve $s^{-1} = s^{10}$ olduğundan çarpımlar zaten bir grup oluşturur. Bu gruba $G$ deyin. Bölümün başındaki soru, $G$'nin mertebesini sorar.

## Elle görülenler

$s$ karıştırması 0 yerini sabit bırakır ve öbür on bir yeri tek bir devir içinde hareket ettirir. $r$ karıştırması 0'ı 11'e gönderir. Böylece $s$'nin kuvvetleri ve $r$ karıştırması bir kartı herhangi bir yerden herhangi bir başka yere getirir. Daha fazlası da doğrudur: herhangi iki kartı herhangi iki yere getirebiliriz. İki kart $x$ ve $y$ yerlerinde olsun. Birincisini bir çarpımla 0 yerine getirin. Şimdi ikinci kart 0'dan farklı bir yerdedir ve $s$'nin bir kuvveti, birinciyi oynatmadan onu 1 yerine götürür. Demek ki her yer ikilisi $(0, 1)$'e gider ve geriye doğru gidilirse $(0, 1)$ de her ikiliye gider.

Sayılar yörünge-sabitleyen teoreminden (@thm:act-orbit-stabilizer) çıkar. 0'ın yörüngesinde 12 yer vardır. 1'in, 0'ın sabitleyeni altındaki yörüngesinde 11 yer vardır. Bu yüzden $12 \cdot 11 = 132$, $G$'nin mertebesini böler. Sonraki adımlar elle o kadar kolay değildir, işi bir bilgisayara bırakıyoruz.

## Bir sabitleyen zinciri

Aracı A3 verdi: sabitleyen zinciri (@def:alt-stabilizer-chain). $0, 1, 2, \dots$ yerlerini birbiri ardından sabitleyin. Her adımda, sıradaki yerin, önceki bütün yerleri sabit bırakan alt grup altındaki yörüngesini bulun. Schreier ve Sims'in algoritması (@alg:alt-schreier-sims) bu alt grupların her biri için üreteçler hesaplar. Bu bölümün `TestTwoShuffles` ile test edilen programı tablodaki yörüngeleri bulur.

| Sabit bırakılan yerler | Sıradaki yer | Yörüngesinin uzunluğu | O ana kadarki çarpım |
| --- | --- | --- | --- |
| yok | 0 | 12 | 12 |
| 0 | 1 | 11 | 132 |
| 0, 1 | 2 | 10 | 1320 |
| 0, 1, 2 | 3 | 9 | 11 880 |
| 0, 1, 2, 3 | 4 | 8 | 95 040 |
| 0, 1, 2, 3, 4 | yok, alt grup aşikârdır | | 95 040 |

@prop:alt-chain-order gereğince $G$'nin mertebesi uzunlukların çarpımıdır: $12 \cdot 11 \cdot 10 \cdot 9 \cdot 8 = 95\,040$. Bu, beş farklı yeri sırayla seçmenin yollarının sayısıdır. $0, 1, 2, 3, 4$ yerlerini sabit bırakan tek eleman birim elemandır. Dolayısıyla $G$'nin bu beş yer üzerinde aynı olan iki elemanı eşittir. Böylece 95 040 eleman $(0, 1, 2, 3, 4)$'ü beş yerden oluşan 95 040 farklı diziye gönderir ve bunlar böyle dizilerin hepsidir. Bu, bölümün başındaki iddiayı ispatlar: herhangi beş kart herhangi beş yere gider ve $G$'nin bunu yapan tam olarak bir elemanı vardır.

Demek ki $G$, $S_{12}$'nin küçük bir parçasıdır. Beş kart yerleştirildikten sonra öbür yedisini yerleştirmenin $7! = 5040$ yolu vardır ve $G$ bunlardan yalnızca birine ulaşır. Bu olguyu bir bilgisayar bulmuştur ve bu bir açıklama değildir. Bölüm 11 grubu elle yeniden kurar ve grup orada adını alır.

::: example ex:prim-other-shuffles (İki kusursuz karıştırma)
Karıştırmaları biraz değiştirin. Desteyi yine ortadan kesin, ama iki yarıyı, hiçbirini ters çevirmeden iç içe geçirin. Bunu yapmanın iki yolu vardır: eski en üst kart en üstte kalır ya da ikinci yere gider. Dış karıştırma ve iç karıştırma şunlardır:
$$
o(t) = \begin{cases} 2t & t \le 5 \\ 2t - 11 & t \ge 6 , \end{cases} \qquad i(t) = \begin{cases} 2t + 1 & t \le 5 \\ 2t - 12 & t \ge 6 . \end{cases}
$$ {#eq:prim-perfect-shuffles}
Program $12, 10, 8, 2, 2, 2$ yörüngelerini ve $7680$ mertebesini bulur. Şimdi herhangi iki kart herhangi iki yere gitmez. İkinci sayı 11 değil 10'dur, demek ki $0$'ı sabit bırakan hiçbir elemanın $1$'i göndermediği bir yer vardır. $o(11 - t) = 11 - o(t)$ ve $i(11 - t) = 11 - i(t)$ olduğunu hesaplayın. $t$ ve $11 - t$ gibi ayna yerlerinde duran iki kart, her karıştırmadan sonra yine ayna yerlerinde durur. Böylece altı $\{t, 11 - t\}$ çifti sonsuza dek bir arada kalır. Kısım 1.4 böyle çiftlerin şanslı bir tahmin olmadan nasıl bulunacağını gösterir.
:::

## Bütün bölümde kullanılan sözler

*Metin başka bir şey söylemedikçe bu kitaptaki bütün gruplar sonludur.* Bir grubun üzerinde etki ettiği bütün kümeler de öyledir ve bunları boş olmayan kümeler olarak alırız. Bir grup soldan etki eder. $x$ noktasının $g$ altındaki görüntüsü için $gx$, $x$'in sabitleyeni için $G_x$ yazarız. Noktaların sayısı etkinin *derecesidir*. $X$ üzerinde bir *permütasyon grubu*, $X$'in bütün permütasyonlarının grubu olan $\operatorname{Sym}(X)$'in bir alt grubudur. $X$ üzerinde etki eden bir $G$ grubu bir permütasyon grubu verir; bu, $G \to \operatorname{Sym}(X)$ homomorfizmasının görüntüsüdür. 1'den farklı hiçbir eleman her noktayı sabit bırakmadığında etki sadıktır (@def:act-faithful). Yalnızca bir yörüngesi olan bir etki geçişlidir (@def:act-fixed-points).

$X$'in bir $Y$ alt kümesi için iki sabitleyen vardır. *Noktasal sabitleyen* $G_{(Y)}$, $Y$'nin her noktasını sabit bırakan elemanlardan oluşur. *Kümesel sabitleyen* $G_{\{Y\}}$, $gY = Y$ olan $g$ elemanlarından oluşur. Birincisi ikincisi içinde normaldir, çünkü $G_{\{Y\}}$'nin $Y$ üzerindeki etkisinin çekirdeğidir.

İki olgu neredeyse her ispatta geri gelir.

::: lemma lem:prim-transitive (Geçişli bir grupta sabitleyenler) {lean="none: two facts of one line, Mathlib has the first one as a lemma on conjugate stabilizers"}
$G$, $X$ üzerinde geçişli olarak etki etsin ve $x \in X$ olsun.

1. $g \in G$ için $gx$'in sabitleyeni $g G_x g^{-1}$'dir. Demek ki nokta sabitleyenleri, bir alt grubun bütün eşlenikleridir.
2. $G$'nin bir $H$ alt grubu ancak ve ancak $G = H G_x$ ise $X$ üzerinde geçişlidir.
:::

::: proof
Madde 1 için: bir $a$ elemanı ancak ve ancak $g^{-1}ag$ elemanı $x$'i sabit bırakıyorsa $gx$'i sabit bırakır. Bu, $g^{-1} a g \in G_x$, yani $a \in g G_x g^{-1}$ demektir. $X$'in her noktası bir $gx$'tir, dolayısıyla her sabitleyen bu eşleniklerden biridir.

Madde 2 için: $H$ geçişli olsun ve $g \in G$ olsun. $hx = gx$ olan bir $h \in H$ vardır. O zaman $h^{-1}g \in G_x$ ve $g = h (h^{-1} g) \in H G_x$ olur. Tersine, $G = HG_x$ olsun ve $y \in X$ olsun. O zaman $h \in H$ ve $k \in G_x$ olmak üzere bir $g = hk$ için $y = gx$ olur ve $y = hkx = hx$, $x$'in $H$ altındaki yörüngesindedir.
:::

Ters alma $G = HG_x$ eşitliğini $G = G_xH$ eşitliğine çevirir, bu yüzden çarpanların sırası önemli değildir.

::: check chk:prim-opening
1. 3 yerindeki kart, önce $s$ sonra $r$ olmak üzere $rs$ altında nereye gider? $sr$ altında nereye gider?
2. $r$'nin ve $s$'nin ikisinin de çift permütasyon olduğunu gösterin. Bu, ulaşabileceğiniz dizilişlerin sayısı hakkında ne söyler?
3. $G$'nin kaç elemanı 0 ve 1 yerlerini sabit bırakır? $G$'nin kaç elemanı bunların yerlerini değiştirir?
:::
