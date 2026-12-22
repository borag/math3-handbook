---
title: Çözümler
source: content/D1-discrete-mathematics/09-graphs/solutions.md
source_hash: "a80f5f95"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:graph-models
1. Bu, kasabadan çıkan yolların sayısıdır, yani kasabanın derecesidir.
2. Tek-çift argümanı bunu yasaklamaz. Yalnızca 3 ve 5 köprüsü olan iki parçanın köprü sayısı tek sayıdır, bu yüzden böyle bir yürüyüş bu parçalardan birinde başlamalı ve ötekinde bitmelidir. Hierholzer'in ispatladığı karşıt gereğince, her parçadan her öbür parçaya köprülerle gidilebiliyorsa yürüyüş vardır.
3. Bir ayrıt yalnızca en az bir öğrencinin her iki sınava da girdiğini kaydeder, bu da aynı zaman diliminin kullanılmasını yasaklar. Bir öğrenci de çok öğrenci de aynı kuralı verir, bu yüzden bir ayrıt yeterlidir.
:::

::: answer chk:graph-simple
1. $N(1) = \{2, 3\}$, $N(2) = \{1, 3\}$, $N(3) = \{1, 2, 4\}$, $N(4) = \{3, 5\}$, $N(5) = \{4\}$; büyüklükler $2, 2, 3, 2, 1$.
2. $b$ ve $c$ köşelerinin derecesi 3, $a$ ve $d$ köşelerinin derecesi 2'dir. Derece dizisi $(3, 3, 2, 2)$'dir; $\delta(G) = 2$ ve $\Delta(G) = 3$.
3. Hayır. Simetriktir, çünkü $uv$ ve $vu$ aynı ayrıttır. Yansıyan değildir, çünkü hiçbir köşe kendi komşusu değildir; genel olarak geçişken de değildir: $P_3$ içinde uç köşeler orta köşenin komşusudur ama birbirlerinin komşusu değildir.
:::

::: answer chk:graph-handshake
1. Derecelerin toplamı $16$'dır, bu yüzden $8$ ayrıt vardır.
2. Hayır. Derecesi tek sayı olan beş köşe, derecesi tek sayı olan köşelerin sayısının tek sayı olması demektir; bu @thm:odd-degree-even ile çelişir.
3. $(3, 3, 3, 3)$: 3'ü atınca $(2, 2, 2)$, sonra 2'yi atınca $(1, 1)$, sonra $(0)$ elde edilir. Liste çizgeseldir ve çizge $K_4$'tür. $(3, 3, 1, 1)$: 3'ü atınca $(2, 0, 0)$ elde edilir; sonra 2'yi atın: sonraki iki terim 0'dır ve $-1$ olur. Liste çizgesel değildir.
:::

::: answer chk:graph-special
1. $K_{10}$'un $\binom{10}{2} = 45$ ayrıtı, $C_{10}$'un 10, $P_{10}$'un 9 ve $K_{4,6}$'nın $24$ ayrıtı vardır.
2. $K_3$ iki parçalı değildir: üç köşesinden ikisi aynı tarafta olurdu ve bunlar komşudur. $K_{1,5}$ tanım gereğince iki parçalıdır. $Q_1$, $K_2$'dir ve iki parçalıdır.
3. $\{1, 2\}$ köşesinin komşuları $\{3, 4, 5\}$ kümesinin 2 elemanlı alt kümeleridir: $\{3, 4\}$, $\{3, 5\}$, $\{4, 5\}$. $\{1, 2\}$ ile $\{1, 3\}$ köşelerinin ortak komşusu $1, 2, 3$ elemanlarını içermez, dolayısıyla yalnızca $\{4, 5\}$'tir.
:::

::: answer chk:graph-subgraphs
1. $G[\{3, 4, 5\}]$ çizgesinin ayrıtları $34$, $35$, $45$'tir: bir üçgendir. $G - 3$ çizgesinin köşeleri $1, 2, 4, 5$ ve ayrıtları $12$, $14$, $45$'tir.
2. $C_6$'nın 6 ayrıtı ve $\binom{6}{2} = 15$ köşe çifti vardır, bu yüzden tümleyeninin $9$ ayrıtı vardır. Her köşenin derecesi $5 - 2 = 3$'tür, dolayısıyla derece dizisi $(3, 3, 3, 3, 3, 3)$'tür.
3. Evet: $G$'nin bir iki parçalı bölüntüsünün $S$ ile kısıtlanışı $G[S]$'nin bir iki parçalı bölüntüsüdür, çünkü $G[S]$'de yeni ayrıt yoktur. Aynı argüman her alt çizge için geçerlidir.
:::

::: answer chk:graph-isomorphism
1. Hayır. $K_{1,3}$'ün derecesi 3 olan bir köşesi vardır, $P_4$'ün yoktur.
2. Böyle $\binom{6}{2} = 15$ çizge vardır. İki ayrıt ya bir uç paylaşır, yani bir $P_3$ yolu ve bir yalıtılmış köşe olur, ya da paylaşmaz, yani iki ayrık ayrıt olur. Dolayısıyla 12 ve 3 etiketli çizgeden oluşan 2 sınıf vardır.
3. $P_4$'ün ayrıtları $12$, $23$, $34$ olsun. Tümleyeninin ayrıtları $13$, $14$, $24$'tür ve bunlar $3, 1, 4, 2$ yolunu oluşturur. $1 \mapsto 3$, $2 \mapsto 1$, $3 \mapsto 4$, $4 \mapsto 2$ fonksiyonu $12, 23, 34$ ayrıtlarını $31, 14, 42$ ayrıtlarına gönderir, yani $P_4$'ten $\overline{P_4}$'e bir izomorfizmadır.
:::

::: answer chk:graph-adjacency
1. Listeler $1\colon 2, 4$; $2\colon 1, 3$; $3\colon 2, 4$; $4\colon 1, 3$'tür. Tablonun satırları $0101$, $1010$, $0101$, $1010$'dur.
2. Listeler birlikte $2 \cdot 3000 = 6000$ eleman ve ayrıca 1000 liste başı içerir. Tabloda $10^6$ hücre vardır.
3. Bütün elemanları toplayın ve 2'ye bölün, çünkü her ayrıt iki tane 1 verir.
:::

## Alıştırmalar

::: solution exr:graph-degrees
1. $\deg a = 2$, $\deg b = 3$, $\deg c = 3$, $\deg d = 3$, $\deg e = 2$, $\deg f = 1$. Derece dizisi $(3, 3, 3, 2, 2, 1)$'dir; $\delta(G) = 1$ ve $\Delta(G) = 3$.
2. Toplam $14 = 2 \cdot 7$'dir ve 7 ayrıt vardır.
3. Derecesi tek sayı olan köşeler $b$, $c$, $d$, $f$'dir: dört tane, yani çift sayıda.
:::

::: solution exr:graph-complement-count
1. Dereceler toplamı $22$'dir, bu yüzden $G$'nin $11$ ayrıtı vardır ve $\overline{G}$'nin $\binom{8}{2} - 11 = 28 - 11 = 17$ ayrıtı vardır.
2. @eq:graph-complement-counts gereğince her $d$ derecesi $7 - d$ olur. $\overline{G}$'nin derece dizisi $(6, 5, 5, 4, 4, 4, 3, 3)$'tür.
3. Hayır. İzomorf çizgelerin ayrıt sayıları aynıdır ve $11 \ne 17$.
:::

::: solution exr:graph-special-counts
$K_n$: $n$ köşe, $\binom{n}{2}$ ayrıt, her derece $n - 1$. $P_n$: $n$ köşe, $n - 1$ ayrıt, iki uç köşenin derecesi 1, diğerlerinin derecesi 2 ($n \ge 2$ için). $C_n$: $n$ köşe, $n$ ayrıt, her derece 2. $K_{p,q}$: $p + q$ köşe, $pq$ ayrıt, $p$ köşeli tarafta derece $q$, öbür tarafta $p$. $Q_d$: $2^d$ köşe, her birinin derecesi $d$, dolayısıyla @thm:handshake gereğince $d \, 2^{d-1}$ ayrıt. Petersen çizgesi: 10 köşe, 15 ayrıt, her derece 3. Düzenli olanlar $K_n$, $C_n$, $Q_d$, Petersen çizgesi, $p = q$ olduğunda $K_{p,q}$ ve yalnızca $n \le 2$ için $P_n$'dir.
:::

::: solution exr:graph-iso-small
1. Hayır: $C_4$ 2-düzenlidir ve $K_{1,3}$'ün derecesi 3 olan bir köşesi vardır.
2. Evet. $C_4$ çizgesi $1, 2, 3, 4$ olsun. Ayrıtları, $\{1, 3\}$ kümesinin bir elemanı ile $\{2, 4\}$ kümesinin bir elemanından oluşan dört çifttir; yani $C_4$, tarafları $\{1, 3\}$ ve $\{2, 4\}$ olan $K_{2,2}$'dir.
3. Hayır. İkisi de 6 köşeli ve 6 ayrıtlı 2-düzenli çizgedir, ama $C_6$'da üçgen yoktur, öbür çizgede iki üçgen vardır.
4. Evet. İkisinin de 4 köşesi ve 5 ayrıtı vardır, bu yüzden ikisi de bir ayrıtı çıkarılmış $K_4$'tür. Birincide $uv$, ikincide $xy$ ayrıtı eksik olsun. $u$ ve $v$'yi $x$ ve $y$'ye gönderen her birebir örten fonksiyon, eksik çifti eksik çifte gönderir; dolayısıyla beş ayrıtı beş ayrıta gönderir ve bir izomorfizmadır.
:::

::: solution exr:graph-adjacency-matrix
1. Listeler $1\colon 2, 3, 4$; $2\colon 1$; $3\colon 1$; $4\colon 1$'dir. Tablonun satırları $0111$, $1000$, $1000$, $1000$'dir.
2. Satırlar $12$, $15$, $23$, $34$, $45$ ayrıtlarını verir. Bu, $1, 2, 3, 4, 5$ döngüsüdür, yani $C_5$ çizgesidir.
:::

::: solution exr:graph-no-3331
1. 4 köşeli bir çizgede dereceler en çok 3'tür. Derecesi 3 olan üç köşe diğer bütün köşelere komşudur, bu yüzden her diğer köşenin derecesi en az 3'tür. Dördüncü köşenin derecesi 1'dir, bu bir çelişkidir.
2. Derecesi 5 olan iki köşe diğer 5 köşenin hepsine komşudur, bu yüzden her diğer köşenin derecesi en az 2'dir. Ama bir köşenin derecesi 1'dir.
3. Evet. $ab$ çift ayrıtını ve $ac$, $bc$, $cd$ ayrıtlarını alın. O zaman $a$, $b$ ve $c$'nin derecesi 3, $d$'nin derecesi 1'dir.
:::

::: solution exr:graph-labelled-count
1. $\{1, \dots, n\}$ üzerinde $m$ ayrıtlı bir çizge, $\binom{n}{2}$ çiftin $m$ elemanlı bir alt kümesidir. Dolayısıyla $\binom{\binom{n}{2}}{m}$ tane vardır.
2. $m$ üzerinden toplayın: binom teoremi $x = y = 1$ ile $N = \binom{n}{2}$ için $\sum_{m} \binom{N}{m} = 2^N$ verir.
3. $\binom{10}{5} = 252$. $\{1, \dots, 5\}$ üzerinde bir döngü, 5 köşenin başlangıcı ve yönü olmayan devirli bir sıralamasıdır. Bunlardan $5!/(5 \cdot 2) = 12$ tane vardır.
:::

::: solution exr:graph-same-degree
1. Her derece $n$ değerli $\{0, 1, \dots, n - 1\}$ kümesindedir. Derecesi $n - 1$ olan bir köşe diğer hepsine komşudur, bu yüzden o zaman derecesi 0 olan köşe yoktur. Dolayısıyla $n$ derece en çok $n - 1$ değer alır ve güvercin yuvası ilkesi gereğince ikisi eşittir.
2. $G_2 = K_2$ olsun. Yalıtılmış köşesi olmayan ve tek bir çift eşit derecesi bulunan $G_n$ verildiğinde, $G_{n+1}$ çizgesi $\overline{G_n}$ ile bütün köşelere komşu bir yeni köşeden oluşsun. Eski bir $v$ köşesinin derecesi $(n - 1 - \deg v) + 1 = n - \deg v$ olur ve bu $\{1, \dots, n - 1\}$ kümesindedir. Bu değerlerde, $G_n$'nin derecelerinde olduğu gibi, tek bir çift eşit değer vardır. Yeni köşenin derecesi $n$'dir, başka hiçbir köşede bu yoktur ve $G_{n+1}$'in yalıtılmış köşesi yoktur. Bu, $n = 3$ için $P_3$'ü, $n = 4$ için de kuyruklu $\{1,2,3\}$ üçgenini verir.
:::

::: solution exr:graph-bipartite-edges
1. Tarafların $p$ ve $q = n - p$ köşesi olsun. Her ayrıt iki tarafı birleştirir, bu yüzden $m \le pq$. $(p - q)^2 \ge 0$ olduğundan $4pq \le (p + q)^2 = n^2$ elde ederiz, yani $m \le n^2 / 4$.
2. Eşitlik için $m = pq$ ve $p = q$ gerekir. Demek ki $n$ çifttir ve çizge $K_{n/2, n/2}$'dir.
:::

::: solution exr:graph-regular-exists
$n$ köşeli bir $r$-düzenli çizge varsa @thm:handshake gereğince $nr = 2m$'dir, yani $nr$ çifttir. Tersine, $0, \dots, n - 1$ köşelerini bir çemberin çevresine yerleştirin. $r = 2s$ çiftse, her $i$ köşesini $i \pm 1, \dots, i \pm s$ köşelerine bağlayın; sayılar mod $n$ alınır. $2s \le n - 1$ olduğundan bunlar $2s$ farklı köşedir, dolayısıyla her derece $r$'dir. $r = 2s + 1$ tek sayıysa $n$ çift sayıdır. Her $i$'yi önceki gibi ve ayrıca $i + n/2$'ye bağlayın. $2s + 1 \le n - 1$ olduğundan $s < n/2$'dir, bu yüzden karşıdaki köşe yenidir ve her derece $2s + 1$'dir.
:::

::: solution exr:graph-petersen
1. $\binom{5}{2} = 10$ köşe vardır. Bir $\{a, b\}$ 2 elemanlı alt kümesi, diğer üç elemanın 2 elemanlı alt kümeleriyle ayrıktır ve bunlardan $\binom{3}{2} = 3$ tane vardır. Dolayısıyla çizge 3-düzenlidir ve $10 \cdot 3 / 2 = 15$ ayrıtı vardır.
2. Bir üçgen, $\{1, \dots, 5\}$ kümesinin ikişerli ayrık üç 2 elemanlı alt kümesi olurdu; bunlar için 6 eleman gerekir.
3. Farklı ve komşu olmayan iki köşe bir eleman paylaşır, örneğin $\{a, b\}$ ve $\{a, c\}$. Ortak komşu $\{a, b, c\}$ ile ayrıktır, bu yüzden öteki iki elemanın 2 elemanlı alt kümesidir ve tektir. $u, v, w, x$ bir $C_4$ döngüsü olsun. $u$ ve $w$ komşu değildir, çünkü aksi hâlde $u, v, w$ bir üçgen olurdu. Ama $v$ ve $x$, $u$ ile $w$'nin iki farklı ortak komşusudur, bu bir çelişkidir.
:::

::: solution exr:graph-triangle-six
1. Bir $v$ köşesi alın. Diğer 5 köşenin her biri $v$'nin $G$'de ya da $\overline{G}$'de komşusudur; dolayısıyla birinde, diyelim $G$'de, $v$'nin en az 3 komşusu $a, b, c$ vardır. $ab$, $ac$, $bc$ çiftlerinden biri $G$'nin ayrıtıysa $v$ ile birlikte $G$'nin bir üçgenini oluşturur. Hiçbiri değilse $a, b, c$, $\overline{G}$'nin bir üçgenidir. $\overline{G}$ durumu, roller değiştirilerek aynıdır.
2. $C_5$. Üçgeni yoktur ve tümleyeni, @ex:graph-c5-self-complementary gereğince yine bir $C_5$'tir.
:::

::: solution exr:graph-self-complementary
1. $G$ ve $\overline{G}$'nin ayrıt sayısı aynı $m$'dir ve $2m = \binom{n}{2}$'dir. Demek ki $m = n(n-1)/4$ ve 4, $n(n - 1)$'i böler. $n$ ile $n - 1$'den biri tek sayıdır, dolayısıyla 4 diğerini böler ve $n \equiv 0$ ya da $1 \pmod 4$'tür.
2. @chk:graph-isomorphism gereğince $P_4$ ve @ex:graph-c5-self-complementary gereğince $C_5$.
3. Her biri iki köşeli dört küme $A$, $B$, $C$, $D$ alın. $B$'nin iki köşesini ve $C$'nin iki köşesini birleştirin. $A$'nın her köşesini $B$'nin her köşesine, $B$'nin her köşesini $C$'nin her köşesine ve $C$'nin her köşesini $D$'nin her köşesine bağlayın. Bu, $1 + 1 + 4 + 4 + 4 = 14 = 28/2$ ayrıt verir. Tümleyende, iç ayrıtı olan kümeler $A$ ve $D$'dir ve kümeler $C$, $A$, $D$, $B$ sırasıyla bağlıdır. Dolayısıyla $A, B, C, D$ kümelerini bu sırayla $C, A, D, B$ kümelerine, ikişer ikişer gönderen fonksiyon, $G$'den $\overline{G}$'ye bir izomorfizmadır.
:::

::: solution exr:graph-hypercube
1. Komşu iki kelime bir konumda farklıdır, bu yüzden 1'lerinin sayıları 1 farklıdır ve pariteleri farklıdır. Dolayısıyla her ayrıt, 1'lerinin sayısı çift olan bir kelimeyi 1'lerinin sayısı tek olan bir kelimeye bağlar.
2. $x$ ve $y$ kelimeleri $k \ge 1$ konumda farklı olsun. Bir ortak komşu $x$'ten bir konumda, $y$'den bir konumda farklıdır, bu yüzden $k \le 2$. $k = 1$ ise $x$ ve $y$ iki parçalı bölüntünün farklı taraflarındadır ve bir ortak komşu iki tarafta da bulunurdu, dolayısıyla yoktur. $k = 2$ ise ortak komşular, iki konumdan birinde $x$ ile, ötekinde $y$ ile uyuşan iki kelimedir.
3. Bir $u, v, w, x$ döngüsünde $u$ ve $w$ iki konumda farklıdır ve $v$ ile $x$ onların iki ortak komşusudur. Dolayısıyla iki konumda farklı her kelime çifti tek bir $C_4$ verir ve her $C_4$, iki köşegeninden ortaya çıkar. Bu tür $2^d \binom{d}{2} / 2$ çift vardır, bu yüzden $Q_d$'nin $2^{d-2} \binom{d}{2}$ tane $C_4$ döngüsü vardır. $Q_3$ için bu, küpün 6 yüzünü verir.
:::

::: solution exr:graph-unlabelled-four
1. 0 ayrıt: boş çizge. 1 ayrıt: bir ayrıt ve iki yalıtılmış köşe. 2 ayrıt: iki ayrık ayrıt ya da bir $P_3$ yolu ve bir yalıtılmış köşe. 3 ayrıt: üçgen ve bir yalıtılmış köşe, $K_{1,3}$ yıldızı ya da $P_4$ yolu. 4 ayrıt: $C_4$ döngüsü ya da kuyruklu üçgen. 5 ayrıt: bir ayrıtı çıkarılmış $K_4$. 6 ayrıt: $K_4$. Bunlar $1 + 1 + 2 + 3 + 2 + 1 + 1 = 11$ çizgedir.
2. $m$ ayrıtlı bir çizgenin tümleyeninin $6 - m$ ayrıtı vardır. Çiftler şunlardır: boş çizge ile $K_4$, tek ayrıt ile bir ayrıtı çıkarılmış $K_4$, iki ayrık ayrıt ile $C_4$. Ayrıca yalıtılmış köşeli $P_3$ ile kuyruklu üçgen, yalıtılmış köşeli üçgen ile $K_{1,3}$ eşleşir. $P_4$ yolu kendi tümleyenine izomorftur ve bu özelliğe sahip tek çizgedir.
3. Sayılar, madde 1'deki sırayla 1; 6; 3 ve 12; 4, 4 ve 12; 3 ve 12; 6; 1'dir. Toplamları $1 + 6 + 15 + 20 + 15 + 6 + 1 = 64 = 2^6$'dır.
:::

::: solution exr:graph-havel-hakimi-compute
1. Program, terimleri $\{0, \dots, n - 1\}$ kümesinde olan, $n$ uzunluğundaki artmayan listeleri tek tek üretir ve her birine `IsGraphic` uygular. $n = 1, \dots, 9$ için çizgesel listelerin sayıları $1, 2, 4, 11, 31, 102, 342, 1213, 4361$'dir.
2. Aday sayıları $\binom{2n - 1}{n}$'dir, yani $1, 3, 10, 35, 126, 462, 1716, 6435, 24310$. Toplamı çift olan adaylar $1, 2, 6, 19, 66, 236, 868, 3235, 12190$ tanedir. $n = 9$ için oran $4361 / 12190 \approx 0.36$'dır ve $n$ büyüdükçe azalır.
3. $n = 4$ için @exr:graph-unlabelled-four alıştırmasındaki 11 çizge, 11 farklı derece dizisine sahiptir: $(0,0,0,0)$, $(1,1,0,0)$, $(1,1,1,1)$, $(2,1,1,0)$, $(2,2,2,0)$, $(3,1,1,1)$, $(2,2,1,1)$, $(2,2,2,2)$, $(3,2,2,1)$, $(3,3,2,2)$ ve $(3,3,3,3)$.
:::

::: solution exr:graph-erdos-gallai
1. $S$, ilk $k$ köşe olsun. Sol taraf $S$ içindeki ayrıtların uçlarını sayar. $S$ içindeki bir ayrıt 2 uç verir ve bunlardan en çok $\binom{k}{2}$ tane vardır; bu da en çok $k(k - 1)$ eder. $i > k$ olan bir köşenin $S$'ye giden ayrıtları en çok $\min(d_i, k)$ tanedir.
2. $(3, 3, 3, 3)$ için dört eşitsizlik $3 \le 3$, $6 \le 6$, $9 \le 9$ ve $12 \le 12$ olur. $(4, 4, 4, 1, 1)$ için $k = 2$'de sol taraf $8$, sağ taraf $2 + 2 + 1 + 1 = 6$'dır; dolayısıyla koşul $k = 2$'de sağlanmaz.
3. İki tarafı $L(k)$ ve $R(k)$ ile gösterin. $\sum d_i$ üzerinden tümevarım kullanırız. Sondaki 0 terimleri daha küçük bir $k$ için hiçbir eşitsizliği değiştirmez, bu yüzden onları çıkarır ve sona yalıtılmış köşeler ekleriz. Hiç terim kalmazsa boş çizge işe yarar. O hâlde $d_n \ge 1$ olsun. $k = 1$ için eşitsizlik $d_1 \le n - 1$ verir, yani $n \ge 2$.

$t$, $t \le n - 1$ ve $d_t = d_1$ olan en büyük indis olsun. $d'$, $d$ dizisinin $d_t$ ve $d_n$ terimleri 1 azaltılmış hâli olsun. O zaman $d'_1 \ge \dots \ge d'_n$ hâlâ geçerlidir ve $d'$'nin toplamı çifttir. $d'$ dizisinin koşulu sağladığını gösteririz. $d \le k$ ise $\min(d - 1, k) = \min(d, k) - 1$, $d > k$ ise $\min(d - 1, k) = \min(d, k)$ olduğuna dikkat edin.

$k \ge t$ ise toplamı yalnızca $n$. terim değiştirebileceğinden $L'(k) \le L(k) - 1$ ve $R'(k) \ge R(k) - 1$ olur. $k = n$ ise $L'(n) = L(n) - 2$ ve $R'(n) = R(n)$ olur.

$k < t$ ise $L'(k) = L(k) = k d_1$'dir. $d_1 \le k - 1$ ise $L'(k) \le k(k - 1)$ olur ve $R'(k)$ içindeki toplam negatif değildir. $d_1 = k$ ise bütün terimler en çok $k$'dir ve $R'(k) = k(k - 1) + \sum_{i > k} d_i - 2$ olur. $\sum_{i > k} d_i \ge k + 2$ olmasına ihtiyacımız var. $t \ge k + 2$ ise $d_{k+1} = d_{k+2} = k$ ve $d_n \ge 1$ bize $2k + 1$ verir. $t = k + 1$ ise $d_{k+1} = k$'dır ve $t$'den sonraki terimler en az 2 verir: ya iki terim vardır ya da tek terim, $d_n$ vardır ve $(k + 1)k + d_n$ toplamı çift olduğundan $d_n$ çifttir.

$k < t$ ve $d_1 > k$ ise $t$. terim $\min(d_t - 1, k) = k$ değerini korur ve $R'(k) \ge R(k) - 1$ olur. Bir başarısızlık için $L(k) = R(k)$ olmalıdır, yani $k(d_1 - t + 1) = \sum_{i > t} \min(d_i, k)$. $k + 1 \le t$ için eşitsizlik $(k + 1)(d_1 - t + 1) \le \sum_{i > t} \min(d_i, k + 1)$ verir. $m$, $d_i \ge k + 1$ olan $i > t$ sayısı olsun. Çıkarma $d_1 - t + 1 \le m$ verir. Bu $m$ terim toplama $k m$ katar, dolayısıyla $m = d_1 - t + 1$ olur ve $i > t$ olan diğer terimler 0 katar. Ama bir başarısızlık için ayrıca $d_n \le k$ gerekir ve o zaman $d_n$ toplama $d_n \ge 1$ katar; bu bir çelişkidir.

Tümevarımla $v_1, \dots, v_n$ üzerinde dereceleri $d'$ olan bir $G'$ çizgesi vardır. $v_t v_n$ bir ayrıt değilse onu ekleyin. Bir ayrıtsa $\deg v_t = d_t - 1 \le n - 2$ olduğundan $v_t$'ye komşu olmayan bir $v_r \ne v_t$ vardır ve $r \ne n$'dir. O zaman $\deg v_r = d_r \ge d_n > \deg v_n$ ve $v_t$, $v_n$'nin komşusudur ama $v_r$'nin değildir. Dolayısıyla $v_r$'nin, $v_n$'nin komşusu olmayan en az iki komşusu vardır ve bunlardan biri, $w$, $v_n$ değildir. $v_r w$ ayrıtını çıkarın, $v_r v_t$ ve $w v_n$ ayrıtlarını ekleyin. $v_r$ ve $w$'nin dereceleri aynı kalır, $v_t$ ve $v_n$'nin dereceleri 1 artar.
:::
