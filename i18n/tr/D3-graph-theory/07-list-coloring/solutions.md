---
title: Çözümler
source: content/D3-graph-theory/07-list-coloring/solutions.md
source_hash: "f5d80fb3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lcol-lists
1. $K_n$ için @prop:lcol-choice-bounds ile $n = \chi(K_n) \le \operatorname{ch}(K_n) \le \Delta + 1 = n$ bulunur. Uzunluğu tek sayı olan bir döngü için $3 = \chi \le \operatorname{ch} \le \Delta + 1 = 3$.
2. Çizgenin hiç ayrıtı yoksa, büyüklüğü 1 olan her liste bir boyama verir. $uv$ ayrıtı varsa, $L(u) = L(v) = \{1\}$ listeleri hiçbir boyama vermez.
3. $G - v$ $k$-seçilebilir ise, onu listelerden boyayın, sonra $v$'yi boyayın: $k$'den az komşu, $L(v)$ içindeki en çok $k - 1$ rengi engeller. $G$ $k$-seçilebilir ise, $v$'ye büyüklüğü $k$ olan herhangi bir liste verin. $G$'nin bir boyaması, $G - v$'nin bir boyamasına kısıtlanır.
:::

::: answer chk:lcol-two-choosable
1. Hiçbir köşenin derecesi 1 değildir, bu yüzden göbek çizgenin tamamıdır. Göbek, $\{1, 2\}$ listeleriyle boyaması olmayan bir üçgen içerir, bu yüzden çizge 2-seçilebilir değildir.
2. Beş köşenin hepsinde $\{1, 2\}$ listeleri boyamaya izin vermez, çünkü $C_5$ 2 renkle boyanamaz. Döngü boyunca sırayla verilen $\{1, 2\}, \{2, 3\}, \{3, 4\}, \{4, 5\}, \{5, 1\}$ listelerinin hepsi farklıdır ve $1, 2, 3, 4, 5$ renkleri bu listelerden bir boyama oluşturur.
3. $v_{2n}$ köşesi en son boyanır ve iki boyalı komşusu vardır: $v_{2n-1}$ ve $v_1$. Listesindeki iki renk de engellenirse hiçbir rengi kalmaz. $c(v_1) \notin L(v_{2n})$ olduğunda yalnızca $v_{2n-1}$ bir rengi engeller.
:::

::: answer chk:lcol-degree
1. Yol $a b c$ olsun ve $L(a) = \{1\}$, $L(c) = \{2\}$, $L(b) = \{1, 2\}$ olsun. O zaman $a$ ve $c$, $b$'nin iki rengini de engeller. $P_3$'ün blokları $K_2$'nin iki kopyasıdır ve bunlar tamdır, bu yüzden $P_3$ bir Gallai ağacıdır ve teorem kötü listelere izin verir.
2. $K_4 - e$ ve Petersen çizgesi 2-bağlantılıdır, tam çizge ve döngü değildir, bu yüzden derece-seçilebilirdir. $K_4$ ve $C_5$ değildir: eşit $\{1, 2, 3\}$ ve $\{1, 2\}$ listeleri başarısız olur.
3. $G$ 2-bağlantılıdır, bu yüzden $G - u$ bağlantılıdır. Aksi hâlde $G - u$'nun $v$ içermeyen bir bileşeninde yedek renkli hiçbir köşe olmaz ve @lem:lcol-slack uygulanamazdı.
:::

::: answer chk:lcol-thomassen
1. $v_1$'in rengi önceden bilinir, bu yüzden ondan kaçınabiliriz. $v_{k-1}$'in rengi ancak tümevarımdan sonra bilinir ve listesi $\gamma$ ile $\delta$'yı kaybetmek için fazla kısa olabilir. $v_{k-1}$ bunlardan en çok birini engeller ve bu yeterlidir.
2. Aksi hâlde önerme yanlıştır. $v_1 v_2 v_3 v_4$ 4-döngüsünü $v_2 v_4$ kirişiyle alın, $v_1$ ve $v_3$'e 1 ve 2 renklerini verin, $v_2$ ve $v_4$'e $\{1, 2, 3\}$ listesini verin. İkisi de 3'ü almak zorundadır ama komşudurlar.
3. Dış döngünün kirişi yoktur, bu yüzden $v_4$'ü çıkarırız. Komşuları sırayla $v_1, z, v_3$'tür. $v_4$ için $\gamma, \delta = 2, 3$'ü saklarız, bu yüzden $z$'nin listesi $\{1, 4, 5\}$ olur. Şimdi $G - v_4$'ün dış döngüsü $v_1 v_2 v_3 z$ ve kirişi $v_2 z$'dir. $v_1 v_2 z$ üçgeni $z$'ye 4 rengini verir. Sonra $v_2 v_3 z$ üçgeni $v_3$'e 1 ya da 3 rengini verir, diyelim 1. Son olarak $v_3$, 2'yi de 3'ü de engellemez, bu yüzden $v_4$, 2'yi alır. Boyama $v_1, v_2, v_3, v_4, z = 1, 2, 1, 2, 4$ olur.
:::

::: answer chk:lcol-voigt
1. $w = 1$, $x_1 = a$, $x_2 = 3$, $x_3 = b$, $y_1 = 5$, $y_2 = 6$ ve $y_3 = 2$ alın. $x_1$ köşesi, rengi şimdi $b$ olan $u$'ya komşudur, bu yüzden $a$'yı alabilir. Aynı şekilde $x_3$, $b$'yi alabilir.
2. Ayrıt olmasaydı $u$ ve $v$ aynı rengi alabilirdi. Böyle bir ikili için hiçbir düzenek yapılmaz ve o zaman her düzeneğin bir boyaması olur.
3. 4-döngüsünü döngü boyunca yönlendirin. Her köşenin çıkış derecesi 1'dir. Euler alt çizgeleri boş küme ve döngünün tamamıdır, ikisi de çifttir ve tek olan yoktur. Bu yüzden büyüklüğü 2 olan listeler yeterlidir.
:::

::: answer chk:lcol-galvin
1. 4 köşesinin çıkış yayı yoktur, bu yüzden her çekirdekte yer alır. O zaman $3 \to 4$ olduğundan 3 hiçbir çekirdekte değildir. 2 köşesinin tek yayı 3'e gider, bu yüzden 2 çekirdektedir ve 1 değildir. Tek çekirdek $\{2, 4\}$'tür.
2. $X$ içindeki ucunda bir ayrıt, daha büyük renkli ayrıtlara işaret eder. $\Delta$'dan büyük renk yoktur.
3. $D$'nin bir çekirdeği, listesi $\alpha$ içermeyen bir köşe içerebilir ve bu köşe $\alpha$'yı alamaz. Ayrıca yalnızca $\alpha$'yı kaybeden köşelerin bir çıkış komşusunu kaybetmesi gerekir. Bunlar $S \setminus K$ köşeleridir, bu yüzden çekirdek tam olarak bunları emmelidir.
:::

## Alıştırmalar

::: solution exr:lcol-small
Değerler $\operatorname{ch}(P_4) = \operatorname{ch}(K_{1,4}) = \operatorname{ch}(C_4) = 2$, $\operatorname{ch}(C_5) = 3$, $\operatorname{ch}(K_4) = 4$ ve $\operatorname{ch}(W_4) = 3$'tür; bunlar @exr:lcol-trees, @prop:lcol-even-cycle ve @chk:lcol-lists ile bulunur. $W_4$ için alt sınırı $\chi = 3$ verir. Üst sınır için merkeze listesinden herhangi bir $\alpha$ rengi verin ve $\alpha$'yı dış döngüdeki listelerden çıkarın. Dış döngüdeki her liste en az 2 renk tutar ve dış döngü, 2-seçilebilir olan bir 4-döngüdür. `Choosable` bütün değerleri doğrular.
:::

::: solution exr:lcol-c4-lists
$v_1 = 1$ ise $v_4 = 4$, $v_3 = 3$ ve $v_2 = 2$ olur. $v_1 = 2$ ise $v_2 = 3$, $v_3 = 4$ ve $v_4 = 1$ olur. Yani iki boyama vardır.
:::

::: solution exr:lcol-kernel-small
Tek çekirdek $\{3, 5\}$'tir: bağımsızdır ve $1 \to 3$, $2 \to 3$, $4 \to 5$. $13$ yayı olmazsa çekirdek yoktur. Çekirdeğin dışındaki bir köşenin ardılı çekirdektedir, çekirdekteki bir köşenin ardılı ise çekirdeğin dışındadır, çünkü çekirdek bağımsızdır. Yani köşeler döngü boyunca dönüşümlü olur ve bu, uzunluğu 5 olan döngü için mümkün değildir.
:::

::: solution exr:lcol-k33
Alt sınır, $k = 2$ için @thm:lcol-bipartite-not-choosable ya da @ex:lcol-k33 ile bulunur. Üst sınır için taraflar $A = \{a_1, a_2, a_3\}$ ve $B$ olsun ve listelerin büyüklüğü 3 olsun. $A$ üzerindeki iki liste bir $\gamma$ rengini paylaşıyorsa, ikisine de $\gamma$'yı verin, üçüncü köşeye herhangi bir renk verin. O zaman $A$ en çok 2 renk kullanır ve $B$'nin her köşesinin boş bir rengi kalır. Aksi hâlde $A$ üzerindeki listeler ayrıktır ve $A$'yı boyamanın $27$ yolu vardır. Bir $b \in B$ köşesi yalnızca $A$ üzerindeki üç renk $L(b)$ kümesini oluşturursa engellenir. $A$ üzerindeki listeler ayrık olduğundan 27 boyamadan en çok biri bunu yapar. Yani $A$'nın en çok 3 boyaması kötüdür ve diğerlerinden biri $B$'ye genişler.
:::

::: solution exr:lcol-k24
@sec:lcol-two-choosable, $K_{2,4}$ üzerinde boyaması olmayan büyüklüğü 2 olan listeler verir, bu yüzden $\operatorname{ch}(K_{2,4}) \ge 3$. Büyük taraftaki bir köşe içeren her alt çizgenin derecesi en çok 2 olan bir köşesi vardır ve küçük taraf içindeki bir alt çizgenin ayrıtı yoktur. Bu yüzden boyama sayısı en çok 3'tür ve $\operatorname{ch}(K_{2,4}) \le 3$. `BadLists`, @prop:lcol-k23 önermesinin dediği gibi $K_{2,3}$ için kötü liste bulmaz.
:::

::: solution exr:lcol-trees
Bir ağacın her alt çizgesi bir ormandır ve ayrıtı olan bir ormanın derecesi 1 olan bir köşesi vardır. Bu yüzden bir ağacın boyama sayısı 2'dir ve $\operatorname{ch} \le 2$. Ayrıtı olan bir ağaç için $\chi = 2$'dir, bu yüzden $\operatorname{ch} = 2$. @chk:lcol-lists gereğince bir orman ancak ve ancak ayrıtı yoksa 1-seçilebilirdir.
:::

::: solution exr:lcol-planar-bipartite
1. İki parçalı çizgenin bir tarafında $G$'nin ayrıtları, öbür tarafında $(v, 1), (v, 2)$ yerleri vardır ve bir $e$ ayrıtı, iki ucunun dört yerine bağlanır. Bir $S$ ayrıt kümesinin komşuları, uçlarının $2|V(S)|$ yeridir ve varsayımdan $2|V(S)| \ge |S|$ olur. Bu yüzden @thm:hall ile her ayrıtı örten bir eşleme vardır. Her ayrıtı, yerini aldığı uçtan uzağa doğru yönlendirin. Her köşenin iki yeri vardır, bu yüzden çıkış derecesi en çok 2'dir.
2. $F$ boş olmayan bir Euler alt çizgesi olsun. Bir köşeden başlayıp $F$'nin yaylarını, bir köşe tekrarlanana kadar izleyin. Bu, $F$ içinde yönlü bir döngü verir. Yaylarını çıkarmak her köşedeki dengeyi korur, bu yüzden $F$, ortak yayı olmayan yönlü döngülerin birleşimidir. Her biri iki parçalı çizgenin bir döngüsüdür, bu yüzden uzunluğu çifttir ve $|F|$ çifttir.
:::

::: solution exr:lcol-acyclic-kernel
1. Herhangi bir köşeden yayları izleyin. Yönlü döngü olmadığı için hiçbir köşe tekrarlanmaz, bu yüzden yürüyüş çıkış derecesi 0 olan bir köşede durur.
2. $Z$ çıkış derecesi 0 olan köşelerin kümesi, $N$ ise $Z$'ye yayı olan köşelerin kümesi olsun. $D'$, $D$'den $Z$ ve $N$ çıkarılarak elde edilsin. Tümevarımla $D'$'nin bir $K'$ çekirdeği vardır. O zaman $Z \cup K'$, $D$'nin bir çekirdeğidir. Bağımsızdır, çünkü $Z$ köşelerinin çıkış yayı yoktur ve $K'$ köşeleri $N$ içinde değildir. $N$ içindeki bir köşenin $Z$'ye yayı vardır ve diğer köşelerin $K'$'ye yayı vardır.
3. $D$'nin üretilmiş bir alt çizgesinde yönlü döngü yoktur, bu yüzden madde 2 gereğince bir çekirdeği vardır. Her köşede $\operatorname{col}(G)$'den az önceki komşusu olan bir sıra alın ve her ayrıtı sonraki uçtan önceki uca doğru yönlendirin. Bu yönlendirmede yönlü döngü yoktur ve çıkış dereceleri $\operatorname{col}(G)$'den küçüktür. Böylece @thm:lcol-kernel-coloring, $\operatorname{ch}(G) \le \operatorname{col}(G)$ verir.
:::

::: solution exr:lcol-even-cycle-kernel
Yaylar $v_i \to v_{i+1}$ olsun, indisler $2n$ modülünde alınsın. Köşelerin öz bir alt kümesi üzerindeki üretilmiş alt çizge, yönlü yolların birleşimidir, bu yüzden @exr:lcol-acyclic-kernel ile bir çekirdeği vardır. Döngünün tamamının çekirdeği $\{v_2, v_4, \dots, v_{2n}\}$'dir: bu köşelerden hiçbir ikisini bir yay birleştirmez ve her $v_{2i-1}$'in $v_{2i}$'ye yayı vardır. Bütün çıkış dereceleri 1'dir, bu yüzden büyüklüğü 2 olan listeler yeterlidir. Uzunluğu tek sayı olan bir döngü için, bütün çıkış dereceleri en çok 1 olan bir yönlendirmede her köşeden tam olarak bir yay çıkar, çünkü yay ve köşe sayıları eşittir. Yani yönlendirme döngüsel yönlendirmedir ve @exr:lcol-kernel-small alıştırmasındaki argümanla çekirdeği yoktur.
:::

::: solution exr:lcol-precolor
$G$'nin en az üç köşesi olduğunu varsayabiliriz. $G$ bir $T$ düzlem üçgenlemesi olana kadar ayrıt ekleyin. Bir çizimin dış yüzü herhangi bir yüz olabilir (Bölüm 12 bunu gösterir), bu yüzden $v$ üzerindeki bir yüzü dış yüz olarak alabiliriz. Köşelerini $v_1 = v$, $v_2$ ve $v_3$ diye adlandırın. $v_1$'e seçilen $\alpha$ rengini, $v_2$'ye $L(v_2) \setminus \{\alpha\}$ içinden bir renk verin ve @thm:lcol-thomassen teoremini uygulayın. $\alpha \ne \beta$ renkli bir $uv$ ayrıtı için, $T$'nin $uv$ ayrıtındaki iki yüzünden birini dış yüz olarak alın ve $v_1 = u$, $v_2 = v$ koyun.
:::

::: solution exr:lcol-many-sides
Her $A_i$'den birer renk içeren $k^k$ küme vardır ve bunlar büyük tarafın listeleridir. Küçük tarafın bir boyaması $c(a_i) \in A_i$ seçer ve $\{c(a_1), \dots, c(a_k)\}$ kümesi, büyük taraftaki bir $b$ köşesinin listesidir. $L(b)$'nin bütün renkleri $b$'nin komşularında kullanılır, bu yüzden $b$'nin rengi kalmaz.
:::

::: solution exr:lcol-thomassen-paper
Makale, @thm:lcol-thomassen teoreminin önermesini aynı iki durumla ispatlar ve genel bir düzlem çizgesine, @thm:lcol-five-choosable teoremindeki gibi ayrıt ekleyerek ulaşır.
:::

::: solution exr:lcol-voigt-paper
Voigt'un çizgesinin 238 köşesi, $H$'nin ise 86 köşesi vardır. İkisi de birkaç köşede kötü bir renk ikilisini zorlar ve bu ikili için başarısız olan bir düzenek bağlar.
:::

::: solution exr:lcol-galvin-paper
Makale @lem:lcol-stable-kernel ve @thm:lcol-kernel-coloring sonuçlarını izler. İki paralel ayrıta her yönde bir yay verilir ve çıkış dereceleri en çok $\Delta - 1$ kalır.
:::

::: solution exr:lcol-alon-tarsi-paper
Derecesi $d_1 + \dots + d_n$ olan bir polinomda $x_1^{d_1} \cdots x_n^{d_n}$'nin katsayısı sıfır değilse, $|S_i| > d_i$ olduğunda polinom $S_1 \times \dots \times S_n$ üzerinde sıfır değildir. Yaylar üzerinden $\prod (x_u - x_v)$ için bu katsayı, işaret farkıyla, çift Euler alt çizgelerinin sayısı eksi tek olanların sayısıdır.
:::
