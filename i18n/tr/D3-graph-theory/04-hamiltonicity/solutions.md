---
title: Çözümler
source: content/D3-graph-theory/04-hamiltonicity/solutions.md
source_hash: "6acce493"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ham-ore
1. $K_{3,3}$ içinde komşu olmayan iki köşe aynı parçada yer alır ve dereceleri $3 + 3 = 6 = n$'dir, bu yüzden teorem uygulanır. $K_{3,4}$ içinde 4 köşeli parçadaki iki köşenin dereceleri $3 + 3 = 6 < 7$'dir, bu yüzden teorem uygulanmaz. Gerçekten de @prop:ham-bipartite-count gereğince $K_{3,4}$ bir Hamilton çizgesi değildir.
2. $n - 1$ indisi, $A$ kümesinde ancak ve ancak $v_1 v_n$ bir ayrıt ise bulunur. Lemma ise bunun ayrıt olmadığını varsayar.
3. Çizgenin $n = 7$ köşesi vardır ve $\deg(x) + \deg(y) = 4 < 7$'dir, bu yüzden Ore teoremi uygulanmaz. Çizge Hamilton çizgesi değildir: $a$ ve $b$ çıkarılınca üç bileşen kalır; bunlar bir üçgen, $x$ ve $y$'dir. @prop:conn-hamilton-components ise en çok iki bileşene izin verir.
:::

::: answer chk:ham-closure
1. $P_4$ içinde komşu olmayan çiftlerin derece toplamları 2 ve 3'tür, yani 4'ten küçüktür. $C_5$ içinde bu toplamlar 4'tür, yani 5'ten küçüktür. Dolayısıyla iki çizge de kendi kapanışıdır.
2. Parçalar $\{u, x_1, x_2\}$ ve $\{v, y_1, y_2\}$ olsun ve $uv$ çıkarılmış olsun. Önce $x_1 x_2$ ve $y_1 y_2$ için toplam $3 + 3 = 6$ olur, bu yüzden bu ayrıtlar eklenir. Sonra $x_1$, $x_2$, $y_1$, $y_2$ köşelerinin derecesi 4 olur ve $2 + 4 = 6$ toplamıyla $u x_1$, $u x_2$, $v y_1$, $v y_2$ ayrıtları gelir. Son olarak $u$ ve $v$ köşelerinin derecesi 4 olur, bu yüzden $uv$ eklenir. Kapanış $K_6$'dır.
3. $2, 2, 4, 4, 4, 4$ için: $d_1 = 2 > 1$ ve $d_2 = 2 \le 2$ iken $d_4 = 4 \ge 4$'tür. Koşul sağlanır. Sekiz tane 3 için: $d_3 = 3 \le 3$ ama $d_5 = 3 < 5$'tir. Koşul sağlanmaz. $Q_3$ küpü bu derecelere sahiptir ve Hamilton çizgesidir. $K_4$'ün iki ayrık kopyası da bu derecelere sahiptir ve Hamilton çizgesi değildir.
:::

::: answer chk:ham-chvatal-erdos
1. $C_n$ için: $\kappa = 2$ ve $\alpha = \lfloor n/2 \rfloor$'dir, bu yüzden teorem $n \le 5$ için uygulanır. $W_n$ için: $\kappa = 3$'tür ve $n \ge 4$ için $\alpha = \lfloor n/2 \rfloor$'dir, oysa $W_3 = K_4$ için $\alpha = 1$'dir. Teorem $n \le 7$ için uygulanır. $Q_3$ için: $\kappa = 3$ ve $\alpha = 4$'tür, bu yüzden teorem uygulanmaz; yine de $Q_3$ Hamilton çizgesidir.
2. Her $u_i^+$ köşesi $C$ üzerindedir, $x$ ise değildir.
3. @cor:ham-path-chvatal-erdos, çünkü $\kappa = 3 \ge \alpha - 1 = 3$'tür.
:::

::: answer chk:ham-toughness
1. $C_n$ çizgesinden $s$ köşe çıkarılınca en çok $s$ bileşen kalır; komşu olmayan iki köşe çıkarılınca iki bileşen kalır. Böylece $t(C_n) = 1$'dir. $P_n$ çizgesinden $s$ köşe çıkarılınca en çok $s + 1$ bileşen kalır, bu yüzden oran en az $s/(s + 1) \ge 1/2$'dir. Bir iç köşe $1/2$ verir, dolayısıyla $t(P_n) = 1/2$'dir.
2. $v$ köşesinin derecesi $\delta = \delta(G)$ olsun. $\delta = n - 1$ ise her köşenin derecesi $n - 1$'dir ve $G$ tam çizgedir. Demek ki $v$ köşesinin komşusu olmayan bir köşe vardır ve $G - N(v)$ çizgesinde $\{v\}$ bileşeni ile en az bir bileşen daha bulunur. Bu, $t(G) \le \delta/2$ verir.
3. Örneğin $f, s, d, e, t, c, a, b$.
:::

::: answer chk:ham-obstructions
1. Izgara iki parçalıdır. $(i, j)$ köşesini $i + j$ toplamının paritesine göre boyayın. Parçalardan birinde 5 köşe (dört köşe noktası ve merkez), öbüründe 4 köşe vardır. @prop:ham-bipartite-count gereğince ızgara bir Hamilton çizgesi değildir.
2. Kollar, dış ve iç köşeler arasındaki ayrıtların tamamıdır ve bir döngü iki küme arasında çift sayıda geçiş yapar. Bir ve beş ise tek sayıdır.
3. Döngünün içinde $\sum (k - 2) f'_k = 2 f'_4 = n - 2 = 6$ olur. Bu yüzden üç yüz içeride, üç yüz dışarıdadır.
:::

::: answer chk:ham-algorithms
1. $0$ içeren $2^{19}$ küme ve $v$ için 20 seçim vardır, yani yaklaşık $10^7$ değer. Bu, $19! \approx 1.2 \cdot 10^{17}$ sayısından çok daha azdır.
2. $6$ ucu $3$ ile komşudur, bu yüzden yeni yol $1, 2, 3, 6, 5, 4$ olur ve yeni uç $4$'tür.
3. $v$'den önceki köşede yapılan döndürme, tek köşeli bir kısmı ters çevirir. Yol değişmez.
:::

## Alıştırmalar

::: solution exr:ham-small
$K_{1,3}$ yıldızı izlenebilir değildir: merkez çıkarılınca üç bileşen kalır; bu, $1 + 1$'den fazladır (@thm:ham-tough-necessary). $K_{2,3}$ çizgesi $y_1 x_1 y_2 x_2 y_3$ yoluyla izlenebilirdir ama parçalarının büyüklükleri farklı olduğu için Hamilton çizgesi değildir. $W_n$ tekerleği Hamilton çizgesidir: $h$ merkezi ve $v_1 \dots v_n$ çevresiyle $h, v_1, \dots, v_n, h$ alınır. Küp, $000, 001, 011, 010, 110, 111, 101, 100$ Gray koduyla Hamilton çizgesidir. Prizma, @fig:ham-grinberg içindeki döngüyle Hamilton çizgesidir. Her Hamilton çizgesi izlenebilirdir.
:::

::: solution exr:ham-closure-small
1. `Closure`, $\binom{7}{2} = 21$ ayrıtlı bir çizge döndürür. `Chvatal` yanlış döndürür, çünkü $2, 3, 3, 3, 3, 4, 4$ dereceleri $i = 3$ için koşulu sağlamaz.
2. `HeldKarp`, ilk çizge için @cor:ham-dirac-again sonucunun öngördüğü gibi bir Hamilton döngüsü döndürür; Petersen çizgesi için @thm:ham-petersen teoreminin öngördüğü gibi nil döndürür.
3. `Toughness`, $C_8$ için 1'e, $K_{3,5}$ için $3/5$'e eşit bir kesir döndürür.
:::

::: solution exr:ham-tough-kmn
$X$ ve $Y$ parçalar olsun ve $\lvert X \rvert = m$ olsun. $X$ çıkarılınca $n$ yalıtılmış köşe kalır, bu yüzden $t \le m/n$'dir. $S$, $c(G - S) \ge 2$ olan bir küme olsun. İki parçada da en az bir köşe kalıyorsa $G - S$ tam iki parçalı bir çizgedir ve bağlantılıdır. Demek ki $S$ bir parçanın tamamını içerir. $X \subseteq S$ ve $a = \lvert S \cap Y \rvert$ ise oran $(m + a)/(n - a) \ge m/n$'dir. $Y \subseteq S$ ve $b = \lvert S \cap X \rvert$ ise oran $(n + b)/(m - b) \ge n/m \ge m/n$'dir. Böylece $t(K_{m,n}) = m/n$'dir ve $K_{m,n}$ ancak ve ancak $m = n$ ise 1-dayanıklıdır.
:::

::: solution exr:ham-ore-edges
$u$ ve $v$ komşu olmayan iki köşe olsun. $G - u - v$ çizgesinin en çok $\binom{n-2}{2}$ ayrıtı vardır ve $G$'nin diğer ayrıtları $u$ ya da $v$ köşelerinden birine değer, ikisine birden değmez. Bu nedenle şu eşitsizlik elde edilir:
$$ \binom{n-1}{2} + 2 \le e(G) \le \binom{n-2}{2} + \deg(u) + \deg(v) = \binom{n-1}{2} - (n - 2) + \deg(u) + \deg(v) . $$
Bu, $\deg(u) + \deg(v) \ge n$ verir ve @thm:ham-ore uygulanır. $K_{n-1}$ çizgesine, köşelerinden birine komşu bir köşe daha eklenirse $\binom{n-1}{2} + 1$ ayrıt elde edilir. Bu çizgenin derecesi 1 olan bir köşesi vardır, bu yüzden Hamilton çizgesi değildir.
:::

::: solution exr:ham-kmn
$K_{m,n}$ Hamilton çizgesi ise @prop:ham-bipartite-count gereğince $m = n$'dir ve bir döngünün en az 3 köşesi olduğundan $n \ge 2$'dir. İzlenebilir ise $\lvert m - n \rvert \le 1$'dir. Tersine, $X = \{x_1, \dots, x_m\}$ ve $Y = \{y_1, \dots, y_n\}$ olsun. $m = n \ge 2$ için $x_1 y_1 x_2 y_2 \dots x_n y_n x_1$ döngüsü Hamilton döngüsüdür. $n = m + 1$ için $y_1 x_1 y_2 x_2 \dots x_m y_{m+1}$ yolu Hamilton yoludur. $m = n$ için döngüden bir ayrıt çıkarın; $m = n = 1$ ise $x_1 y_1$ ayrıtını alın.
:::

::: solution exr:ham-petersen-path
$u_0 u_1 u_2 u_3 u_4 v_4 v_1 v_3 v_0 v_2$ yolu işe yarar: $v_4 v_1$, $v_1 v_3$, $v_3 v_0$ ve $v_0 v_2$, indisleri arasındaki fark 2 olan iç köşeleri birleştirir. Bir Hamilton yolunun uçları komşu olsaydı, aralarındaki ayrıt yolu bir Hamilton döngüsüne tamamlardı; bu da @thm:ham-petersen ile çelişirdi.
:::

::: solution exr:ham-herschel
1. 5 köşeli parça çıkarılınca 6 yalıtılmış köşe kalır, bu yüzden $t(G) \le 5/6$'dır.
2. Bir yol iki parça arasında sırayla gidip gelir. 5 köşeli parçada başlayan 11 köşeli bir yol, öbür parçadan en çok 5 köşe kullanır. Dolayısıyla yol 6 köşeli parçada başlar ve aynı gerekçeyle orada biter.
3. Hayır. Sonuç $\kappa \ge \alpha - 1 = 5$ ister, oysa $\kappa = 3$'tür. Yine de çizge izlenebilirdir.
:::

::: solution exr:ham-degree-sequences
İkinci dizi koşulu sağlar, diğerleri sağlamaz: $2, 2, 2, 2, 2$ dizisi $i = 2$ için, çünkü $d_3 = 2 < 3$; $1, 3, 3, 3, 4, 4$ dizisi $i = 1$ için, çünkü $d_5 = 4 < 5$; $2, 2, 3, 4, 4, 5, 5, 5$ dizisi $i = 2$ için, çünkü $d_6 = 5 < 6$. İkinci dizi için bir $v_1 \dots v_5$ 5-döngüsü ve $v_1, \dots, v_4$ köşelerine komşu bir $h$ köşesi alın. $v_5 v_1 h v_2 v_3 v_4 v_5$ döngüsü Hamilton döngüsüdür. Birinci dizi $C_5$ çizgesine aittir ve o da Hamilton çizgesidir. Demek ki Chvátal koşulunun sağlanmaması hiçbir şey söylemez: koşul yeterlidir, gerekli değildir.
:::

::: solution exr:ham-closure-traceable
$G' = G \vee K_1$ olsun; $n + 1 \ge 3$ köşesi vardır. $G'$ içinde $u$ ve $v$ köşelerinin dereceleri birer artar, bu yüzden toplamları en az $n + 1$'dir. @thm:ham-closure gereğince $G'$ ancak ve ancak $G' + uv$ Hamilton çizgesi ise Hamilton çizgesidir. $G' + uv = (G + uv) \vee K_1$ olduğundan @prop:ham-traceable iddiayı verir. Son cümledeki koşul altında eksik ayrıtların hepsi eklenebilir, bu yüzden $G$ ancak ve ancak $K_n$ izlenebilir ise izlenebilirdir ve $K_n$ izlenebilirdir.
:::

::: solution exr:ham-posa
Chvátal koşulunu kontrol ederiz. $1 \le i < n/2$ ve $d_i \le i$ olsun. O zaman en az $i$ köşenin derecesi en çok $i$'dir. Birinci koşul gereğince bu, $i < (n - 1)/2$ için olanaksızdır. Demek ki $i = (n - 1)/2$'dir ve $n$ tek sayıdır. İkinci koşul gereğince derecesi en çok $i$ olan köşeler en çok $i$ tanedir, bu yüzden $d_{i+1} \ge i + 1$'dir. $n - i = i + 1$ olduğundan bu, $d_{n-i} \ge n - i$ demektir. İspatı @thm:ham-chvatal-degree tamamlar.
:::

::: solution exr:ham-grinberg-mod3
$k - 2$ değerleri 3, 6 ve 7'dir. $G$'nin bir Hamilton döngüsü olduğunu varsayalım ve uzunluğu 9 olan yüzü bir tarafa koyalım. O zaman şu elde edilir:
$$ \sum_k (k - 2)(f'_k - f''_k) = 3 (f'_5 - f''_5) + 6 (f'_8 - f''_8) \pm 7 \equiv \pm 7 \equiv \pm 1 \pmod 3 . $$
Bu 0 değildir ve @thm:ham-grinberg ile çelişir.
:::

::: solution exr:ham-petersen-minus
1. $u_1 u_2 u_3 u_4 v_4 v_2 v_0 v_3 v_1 u_1$ döngüsü $u_0$ dışındaki bütün köşelerden geçer. Bir otomorfizma bu döngüyü, her $v$ için $G - v$ çizgesinin bir Hamilton döngüsüne taşır. @thm:ham-petersen ile birlikte Petersen çizgesi hipohamiltoniyendir.
2. $G$ hipohamiltoniyen olsun. $K_n$ Hamilton çizgesi olduğundan $G$ tam çizge değildir. Bir $a$ köşesi için $G - a$ çizgesinin $n - 1 \ge 3$ köşeli bir Hamilton döngüsü vardır, bu yüzden 2-bağlantılıdır. Dolayısıyla her $a, b$ köşe çifti için $G - a - b$ bağlantılıdır ve $G - a$ da bağlantılıdır. Demek ki en çok iki köşeli hiçbir küme $G$'yi ayırmaz ve $\kappa(G) \ge 3$'tür.
:::

::: solution exr:ham-line-graph
$T = e_1 e_2 \dots e_k$ olsun; burada $e_i$ ve $e_{i+1}$ ayrıtları $x_i$ köşesini paylaşır ve indisler $k$ modülündedir. Basit bir çizgenin kapalı patikasında $k \ge 3$'tür. $T$ üzerinde olmayan her $f$ ayrıtının bir ucu $T$ üzerindedir ve bu uç bir $x_i$'dir. $f$ ayrıtını, böyle bir $i$ için $F_i$ kümesine koyun. Ayrıtları $e_1, F_1, e_2, F_2, \dots, e_k, F_k$ sırasıyla dizin. Listede yan yana gelen iki ayrıt, uygun $i$ için $x_i$ köşesini içerir; $F_k$ ve $e_1$ için de durum böyledir. Böylece liste, $L(G)$ çizgesinin bir Hamilton döngüsüdür. Harary ve Nash-Williams bu ölçütü bir karşıtıyla birlikte ispatladılar.
:::

::: solution exr:ham-tough-bounds
$S$, $c(G - S) \ge 2$ olan bir küme olsun. O zaman $S$, $G$'yi ayırır, bu yüzden $\lvert S \rvert \ge \kappa(G)$'dir. $G - S$ çizgesinin her bileşeninden birer köşe almak bir bağımsız küme verir, bu yüzden $c(G - S) \le \alpha(G)$'dir. Dolayısıyla $\lvert S \rvert / c(G - S) \ge \kappa/\alpha$'dır. Büyüklüğü $\kappa$ olan bir ayırıcı küme en az iki bileşen bırakır, bu yüzden $t \le \kappa/2$'dir. Petersen çizgesi için $3/4 \le 4/3 \le 3/2$'dir ve iki sınıra da ulaşılmaz.
:::

::: solution exr:ham-bondy-paper
$G$ Hamilton-bağlantılı ise $G + uv$ de öyledir. Tersine, $x \ne y$ olsun ve $G'$, $x$ ile $y$'ye komşu yeni bir $z$ köşesi eklenmiş $G$ olsun. $G'$ çizgesinin bir Hamilton döngüsü $z$ köşesindeki iki ayrıtı da kullanır, bu yüzden $G'$ ancak ve ancak $G$ çizgesinde $x$'ten $y$'ye bir Hamilton yolu varsa Hamilton çizgesidir. Aynısı $G' + uv = (G + uv) + z$ için de geçerlidir. $G'$ çizgesinin $n + 1$ köşesi vardır ve $\deg_{G'}(u) + \deg_{G'}(v) \ge n + 1$'dir. @thm:ham-closure gereğince $G'$ ancak ve ancak $G' + uv$ Hamilton çizgesi ise Hamilton çizgesidir. Böylece $G + uv$ çizgesindeki Hamilton $x$, $y$ yolu, $G$ çizgesinde de böyle bir yol verir.
:::

::: solution exr:ham-chvatal-erdos-paper
$G$ tam çizge ise Hamilton-bağlantılıdır. Değilse $\alpha \ge 2$ ve $k = \kappa(G) \ge 3$'tür. $x \ne y$ olsun, $P$, $x$'ten $y$'ye en uzun bir yol olsun ve bir $w$ köşesinin $P$ üzerinde olmadığını varsayın. $P$'yi $x$'ten $y$'ye sıralayın ve $u^+$, $u$'dan sonraki köşe olsun.

$P$'nin $k$'den az köşesi varsa yelpaze lemması (@lem:kcon-fan), $w$'den $P$'nin bütün köşelerine giden yollar verir ve bunların uçlarından ikisi $P$ üzerinde ardışıktır. Aksi hâlde $w$'den $P$'ye giden, uçları $P$ boyunca sırayla $u_1, \dots, u_k$ olan $k$ yol, yani $P_1, \dots, P_k$ verir. $u_1^+, \dots, u_{k-1}^+$ köşeleri vardır ve birbirinden farklıdır. @thm:ham-chvatal-erdos ispatındaki gibi, aşağıdakilerin her biri $x$'ten $y$'ye daha uzun bir yol verir:

1. Bir $u_i^+$ köşesi bir $u_j$ ucudur: $u_i$'den $P_i$ boyunca $w$'ye, oradan $P_j$ boyunca $u_j$'ye gidin.
2. Bir $u_i^+$ köşesi $w$ ile komşudur: $u_i$'den $P_i$ boyunca $w$'ye, sonra $u_i^+$'ya gidin.
3. $i < j$ olmak üzere bir $u_i^+$ ve $u_j^+$ komşudur. $x$'ten $P$ boyunca $u_i$'ye, $P_i$ ve $P_j$ boyunca $u_j$'ye, $P$ boyunca geri $u_i^+$'ya, ayrıt boyunca $u_j^+$'ya ve $P$ boyunca $y$'ye gidin.

Böylece $\{w, u_1^+, \dots, u_{k-1}^+\}$, $k \ge \alpha + 1$ köşeli bir bağımsız kümedir; bu bir çelişkidir. Dolayısıyla $P$ bir Hamilton yoludur.
:::

::: solution exr:ham-posa-lemma
Süreçteki her yolun köşe kümesi $P$'nin köşe kümesidir, bu yüzden her yol en uzun yoldur ve uçlarının bütün komşuları o yol üzerindedir. $x_i$ köşesinde yapılan bir döndürme, $x_i$ ile sonraki köşe arasındaki ayrıtı kaldırır ve bu sonraki köşe uç olur, yani $R$ içinde yer alır. Dolayısıyla $P$'nin $R$ içinde ucu olmayan bir ayrıtı, sürecin her yolunda kalır.

$u \in N(R)$ olsun ve $u \notin R^- \cup R^+$ olduğunu varsayın. O zaman $u$'nun $P$ üzerindeki komşuları $R$ içinde değildir ve $u \notin R$'dir, bu yüzden $P$'nin $u$'daki ayrıtları sürecin her yolunda bulunur. $v \in R$, $u$'nun bir komşusu olsun ve $Q$, sürecin, ucu $v$ olan bir yolu olsun. $Q$'nun $u$'daki ayrıtları, $u$'nun $P$ üzerindeki komşularına gider ve bunlar $v$'den farklıdır. Dolayısıyla $u$, $Q$ üzerinde $v$'den önceki köşe değildir ve $Q$'yu $u$'da döndürebiliriz. Yeni uç, $Q$ üzerinde $u$'dan sonraki köşedir; bu, $u$'nun $P$ üzerindeki bir komşusudur ve $R$ içindedir. Bu bir çelişkidir.

Demek ki $N(R) \subseteq R^- \cup R^+$'dır. $R$'nin her köşesinin en çok bir önceki ve bir sonraki köşesi vardır ve $x_k \in R$ köşesinin sonraki köşesi yoktur. Dolayısıyla $\lvert R^- \cup R^+ \rvert \le \lvert R \rvert + \lvert R \rvert - 1$'dir.
:::
