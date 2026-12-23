---
title: Çözümler
source: content/D1-discrete-mathematics/10-connectivity/solutions.md
source_hash: "065b916f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:conn-walks
1. Evet: altı ayrıtı çizgede var ve ilk altı köşesi birbirinden farklı, bu yüzden uzunluğu 6 olan bir döngüdür. $(2, 3, 4, 5, 2, 1)$ listesi beş farklı ayrıt kullanır, bu yüzden bir patikadır, ama 2'den iki kez geçer, bu yüzden bir yol değildir.
2. 6 köşesi 0 ve 4 konumlarında yer alır. Kesme $(6, 5, 4)$ yolunu bırakır.
3. $(1, 2, 3, 1, 2, 3, 1)$ üçgenin çevresini iki kez dolaşır. Uzunluğu 6'dır, bir döngü değildir ve üçgen onun içindedir.
:::

::: answer chk:conn-components
1. Bileşenlerin köşe kümeleri $\{1, 2, 3\}$, $\{4, 5\}$, $\{6, 7\}$ ve $\{8\}$'dir, yani 4 tanedir.
2. @prop:conn-edges-components gereğince en az $20 - 15 = 5$. Beş mümkündür: $P_{16}$ yolunun 15 ayrıtı vardır ve 4 yalıtılmış köşeyle toplam 20 köşe olur.
3. $G$ bağlantılı olmayan bir çizge olsun ve $u$, $v$ iki köşe olsun. Bunlar $G$'nin farklı bileşenlerinde yer alıyorsa $uv$, $\overline{G}$'nin bir ayrıtıdır. Aynı bileşende yer alıyorlarsa başka bir bileşenden bir $w$ köşesi alın. O zaman $uw$ ve $wv$, $\overline{G}$'nin ayrıtlarıdır. Böylece $\overline{G}$ bağlantılıdır ve çapı en çok 2'dir.
:::

::: answer chk:conn-bfs
1. Bir köşeden: 0 uzaklıkta 1 köşe, 1 uzaklıkta 3 köşe ve 2 uzaklıkta 6 köşe. Bölüm 9'daki, $\{1, \dots, 5\}$ kümesinin 2 elemanlı alt kümeleriyle yapılan anlatımda, bir eleman paylaşan iki alt küme birlikte üç eleman içerir ve diğer iki eleman ortak bir komşu oluşturur. Yani bütün uzaklıklar en çok 2'dir ve çap 2'dir.
2. Kuyruk sırasıyla $(0)$, $(5, 1)$, $(1, 4)$, $(4, 2)$, $(2, 3)$, $(3)$ olur. Uzaklıklar değişmez ama ebeveynler boyunca 3'e giden yol artık $(0, 5, 4, 3)$ olur.
3. Bir yığıt, bir rotayı gidebildiği yere kadar izler ve bir köşeye uzun bir rotanın uzunluğunu verebilir. Köşeleri sırayla $0, \dots, 4$ olan $C_5$'te, 0'dan başlayınca yığıt önce 4'ü, sonra 3'ü alır ve 3, 2'yi 3 değeriyle bulur, oysa $d(0, 2) = 2$'dir.
:::

::: answer chk:conn-dfs
1. Köşeleri sırayla $1, \dots, 5$ diye numaralayın ve 1'den başlayın. Arama $1, 2, 3, 4, 5$ sırasıyla gider ve ağaç bir yoldur. $51$ ayrıtı ağaçta değildir ve 5'i kök olan atası 1'e bağlar.
2. $P_n$'nin $n - 1$ ayrıtının hepsi köprüdür, çünkü $P_n$'de döngü yoktur. $C_n$'nin hiçbir ayrıtı köprü değildir.
3. Kendi bileşeninin kökü dışındaki her köşenin ebeveynine giden bir ağaç ayrıtı vardır, yani $n - c$ ağaç ayrıtı vardır.
:::

::: answer chk:conn-euler
1. Tek sayı olan $n$ için $K_n$, çünkü o zaman bütün $n - 1$ dereceleri çifttir. $p$ ve $q$ ikisi de çift olduğunda $K_{p,q}$, çünkü dereceler $q$ ve $p$'dir.
2. Hayır: Petersen çizgesinin 10 köşesinin hepsinin derecesi tek sayı olan 3'tür. Evet: $Q_4$ bağlantılıdır ve 4-düzenlidir.
3. İki. Bir patikanın iki ucu vardır ve derecesi tek sayı olan her köşe bir uç olmalıdır, bu yüzden bir patika yetmez. Derecesi tek sayı olan dört köşeyi eşleyen iki yeni ayrıt ekleyin. Sonuçta bir Euler devresi vardır ve iki yeni ayrıt çıkarılınca devre iki patikaya ayrılır.
:::

::: answer chk:conn-hamilton
1. $K_{3,3}$ Hamilton çizgesidir: $\{a_1, a_2, a_3\}$ ve $\{b_1, b_2, b_3\}$ tarafları için $(a_1, b_1, a_2, b_2, a_3, b_3, a_1)$ alın. $K_{3,4}$ değildir: 7 köşeli bir iki parçalı çizgedir.
2. Hayır: $Q_3$ için $n = 8$ ve $\delta = 3 < 4$'tür. Yine de Hamilton çizgesidir: $000, 001, 011, 010, 110, 111, 101, 100$ bir döngüdür.
3. $\delta \ge 5 = n/2$, bu yüzden @thm:dirac gereğince çizgenin bir Hamilton döngüsü vardır. Bir Hamilton yolu elde etmek için döngünün bir ayrıtını çıkarın.
:::

::: answer chk:conn-bipartite
1. Evet, $\{1, 3, 5\}$ ve $\{2, 4, 6\}$ taraflarıyla. Yedi ayrıtın hepsi iki tarafı birleştirir.
2. Hayır. $34$ ayrıtı çıkarılınca $1, 2, 3$ üçgeni hâlâ oradadır.
3. Tek bir biçimde. Her yürüyüş her adımda taraf değiştirir, bu yüzden her köşenin tarafı, bir $s$ köşesinin tarafı ve $s$'den uzaklığın tek ya da çift oluşu ile belirlenir. Tarafların sırasını da hesaba katarsanız iki biçim vardır.
:::

## Alıştırmalar

::: solution exr:conn-find-paths
1. $(1, 2, 3, 4)$, $(1, 2, 5, 4)$, $(1, 6, 5, 4)$ ve $(1, 6, 5, 2, 3, 4)$.
2. Uzunluğu 4 olan $(1, 2, 5, 6, 1)$ ve $(2, 3, 4, 5, 2)$, uzunluğu 6 olan $(1, 2, 3, 4, 5, 6, 1)$.
3. $d(1, 4) = 3$: 1'in $2, 6$ komşularıyla 4'ün $3, 5$ komşularının ortak elemanı yoktur, bu yüzden uzunluğu 2 olan bir yol yoktur. Çap 3'tür ve $1, 4$ ile $3, 6$ ikilileri bunu verir; diğer her ikilinin uzaklığı en çok 2'dir.
:::

::: solution exr:conn-components-count
$2, 4, \dots, 14$ çift sayıları tek bir parça oluşturur. 3, 9 ve 15 sayıları 6 üzerinden, 5 sayısı 10 üzerinden ve 7 sayısı 14 üzerinden ona katılır. 11 ve 13 sayılarının kendilerinden başka 15'e kadar katı yoktur, bu yüzden yalıtılmış köşelerdir. Bileşenlerin köşe kümeleri $\{2, \dots, 10, 12, 14, 15\}$, $\{11\}$ ve $\{13\}$'tür. Her yeni ayrıt bileşen sayısını en çok 1 azaltır, bu yüzden iki yeni ayrıt gerekir ve $\{2, 11\}$ ile $\{2, 13\}$ yeter.
:::

::: solution exr:conn-distances
Katmanlar $\{000\}$, $\{100, 010, 001\}$, $\{110, 101, 011\}$ ve $\{111\}$'dir ve sırasıyla 1, 3, 3 ve 1 köşe içerir. $Q_d$'de $00 \cdots 0$'dan bir kelimeye uzaklık kelimedeki 1'lerin sayısıdır, bu yüzden $\binom{d}{k}$ kelime $k$ uzaklıktadır.
:::

::: solution exr:conn-euler-given
$K_6$: altı derecenin hepsi 5'tir, bu yüzden ikisi de yoktur. $K_{2,5}$: küçük taraftaki iki köşenin derecesi 5, diğerlerinin derecesi 2'dir, bu yüzden bu ikisi arasında bir Euler patikası vardır, devre yoktur. Petersen çizgesi: on derecenin hepsi tek sayıdır, ikisi de yoktur. Sekizyüzlü: bütün dereceler 4'tür, bu yüzden bir Euler devresi vardır. $W_5$: beş dış köşenin derecesi 3, merkezin derecesi 5'tir, bu yüzden ikisi de yoktur.
:::

::: solution exr:conn-min-degree-path
1. $(v_0, \dots, v_l)$ en uzun bir yol olsun. $v_l$'nin her komşusu yolun üzerindedir, yoksa yol daha uzun olurdu. Bu yüzden $v_l$'nin $v_0, \dots, v_{l-1}$ arasında en az $k$ komşusu vardır ve $l \ge k$'dir.
2. $v_i$, $v_l$'nin en küçük indisli komşusu olsun. $v_l$'nin $l$ köşe arasında en az $k$ komşusu olduğundan $i \le l - k$'dir. O zaman $(v_i, v_{i+1}, \dots, v_l, v_i)$, uzunluğu $l - i + 1 \ge k + 1 \ge 3$ olan bir döngüdür.
3. $K_{k+1}$'de $\delta = k$'dir, en uzun yolun uzunluğu $k$'dir ve en uzun döngünün uzunluğu $k + 1$'dir.
:::

::: solution exr:conn-dominoes
1. Her $\{a, b\}$ taşı $a$'dan $b$'ye bir ayrıttır ve bir çift taş bir ilmektir. Her köşenin diğer köşelere 6 ayrıtı ve bir ilmeği vardır, bu yüzden derecesi $6 + 2 = 8$'dir. Çoklu çizge bağlantılıdır, bu yüzden @thm:euler-trail gereğince bir Euler devresi vardır. Devrenin ardışık ayrıtları bir köşeyi paylaşır, bu da iki taşın birbirine değdiği sayıdır.
2. Şimdi her derece $5 + 2 = 7$'dir, bu yüzden altı köşenin hepsinin derecesi tek sayıdır. Bir Euler patikası en çok ikisine izin verir, bu yüzden ne bir sıra ne de bir halka vardır.
3. Üç. Her sıra bir patikadır ve derecesi tek sayı olan altı köşenin her biri bir sıranın ucu olmalıdır, bu yüzden iki sıra yetmez. $01$, $23$, $45$ ayrıtlarını ekleyin. Bütün dereceler çift olur ve üç yeni ayrıt çıkarılınca bir Euler devresi en çok üç sıraya ayrılır.
:::

::: solution exr:conn-two-regular
$K$ bir bileşen ve $(v_0, \dots, v_l)$, $K$'deki en uzun bir yol olsun. $v_l$ köşesinin ikisi de yolun üzerinde olan iki komşusu vardır: $v_{l-1}$ ve $i < l - 1$ olan bir $v_i$. $i > 0$ ise $v_i$'nin $v_{i-1}$, $v_{i+1}$ ve $v_l$ diye üç komşusu olur, bu imkânsızdır. Bu yüzden $i = 0$'dır ve $C = (v_0, \dots, v_l, v_0)$ bir döngüdür. $C$'nin her köşesinin iki komşusu da $C$ üzerindedir, bu yüzden hiçbir ayrıt $C$'den çıkmaz. $K$ bağlantılı olduğundan $K = C$'dir.
:::

::: solution exr:conn-bridge-even
$uv$ bir köprü olsun ve $H$, $G - uv$ içinde $u$'nun bileşeni olsun. O zaman $v$, $H$'de değildir. $H$'nin $u$ dışındaki her köşesinin $H$'deki derecesi $G$'deki derecesiyle aynıdır ve çift sayıdır; $u$'nun derecesi ise tek sayı olan $\deg(u) - 1$'dir. Böylece $H$'nin derecesi tek sayı olan tek bir köşesi vardır, bu da @thm:odd-degree-even ile çelişir.
:::

::: solution exr:conn-gray-code
1. Liste $Q_d$'nin her köşesini bir kez içerir ve listedeki herhangi iki komşu, son ile ilk dahil, $Q_d$'de komşudur. $d \ge 2$ için listede $2^d \ge 4$ eleman vardır, bu yüzden bütün köşelerden geçen bir döngüdür.
2. Yeni liste, uzunluğu $d + 1$ olan her kelimeyi bir kez içerir. Her yarının içinde komşular, eski kodda olduğu gibi tek bir yerde farklıdır. Ortada $0 w_{2^d}$ ve $1 w_{2^d}$ yalnızca ilk yerde farklıdır; son kelime $1 w_1$ ile ilk kelime $0 w_1$ de öyledir. 1. mertebeden $0, 1$ kodundan $00, 01, 11, 10$ ve sonra $000, 001, 011, 010, 110, 111, 101, 100$ elde ederiz.
:::

::: solution exr:conn-bfs-maze
1. En kısa yol 20 adımdır.
2. 50 açık hücre vardır ve hepsine `S`'den erişilebilir. İki hücre en uzaktır, 24 uzaklıktadır: 5. satır ve 9. sütundaki çıkmaz ve 7. satır ve 7. sütundaki hücre. Satırlar ve sütunlar sol üstte 0'dan başlayarak sayılmıştır.
3. `Maze`'in kurduğu listelerin sırasıyla, derinlik öncelikli aramanın ebeveynleri boyunca giden yolun uzunluğu 28'dir. Derinlik öncelikli ağaç, aramanın her hücreye ilk izlediği rotayı kaydeder ve aramada bu rotayı kısa yapan hiçbir şey yoktur. Labirentte koridor halkaları vardır ve arama bunlardan birinin çevresinde uzun yoldan gider.
:::

::: solution exr:conn-dirac-sharp
$n = 2k - 1$ tek sayı ve $k \ge 2$ için, $K_k$'nin, bir $w$ köşesini paylaşan iki kopyasını alın. $w$ dışındaki her köşenin derecesi $k - 1 = (n - 1)/2 = \lceil n/2 \rceil - 1$'dir. $w$ olmadan çizgenin 2 bileşeni vardır, bu 1'den çoktur, bu yüzden @prop:conn-hamilton-components gereğince Hamilton çizgesi değildir. $n = 2k$ çift ve $k \ge 2$ için $K_{k-1, k+1}$ alın. En küçük derecesi $k - 1 = n/2 - 1$'dir ve küçük tarafın $k - 1$ köşesi olmadan $k + 1$ bileşeni vardır.
:::

::: solution exr:conn-petersen-hamilton
1. $C$ üzerindeki her kol dış köşelerden iç köşelere ya da tersine geçer. $C$ başladığı yerde biter, bu yüzden çift sayıda geçer. İki türü de ziyaret ettiği için en az bir kez geçer ve 5 kol vardır, bu yüzden 2 ya da 4 kol kullanır.
2. İki kol $C$'yi, beş dış köşeden geçen bir yola ve beş iç köşeden geçen bir yola böler. Dış yol, bir $u_j u_{j+1}$ ayrıtı çıkarılmış dış döngüdür, bu yüzden uçları $u_j$ ve $u_{j+1}$'dir. Bu uçlardaki kollar iç yolun uçları olan $v_j$ ve $v_{j+1}$'e gider. İç köşeler $(v_0, v_2, v_4, v_1, v_3, v_0)$ döngüsünü oluşturur, bu yüzden hepsinden geçen bir yolun uçları komşudur. Ama $v_j$ ve $v_{j+1}$ komşu değildir.
3. $u_0$ köşesinin $u_4 u_0$, $u_0 u_1$ ayrıtları ve kolu vardır ve $C$ bu kolu kullanmaz, bu yüzden diğer ikisini kullanır. Aynı şekilde $C$, $v_0 v_2$ ve $v_0 v_3$'ü kullanır. $u_1$ köşesinin artık $C$'den iki ayrıtı vardır, kolu ve $u_0 u_1$, bu yüzden $u_1 u_2 \notin C$'dir; aynı şekilde $u_3 u_4 \notin C$, $v_2 v_4 \notin C$ ve $v_1 v_3 \notin C$. $v_1$ köşesinin kolunun yanında ikinci bir ayrıta ihtiyacı vardır ve yalnızca $v_1 v_4$ kalmıştır. Böylece $C$, uzunluğu 5 olan bir döngü olan $(u_0, u_1, v_1, v_4, u_4, u_0)$'ı içerir ve $C$ 10 köşe yerine 5 köşeden sonra kapanırdı.
:::

::: solution exr:conn-max-cut
Köşelerin iki tarafa her bölünüşü için taraflar arasındaki ayrıtları sayın. Kendi tarafında $a$, öbür tarafta $b < a$ komşusu olan bir $v$ köşesinin taşınması sayıyı $a - b \ge 1$ kadar değiştirir. Sayı en çok $m$'dir, bu yüzden taşımalar durur. Sonunda her $v$ köşesinin öbür tarafta en az $\deg(v)/2$ komşusu vardır. $v$ üzerinden toplamak taraflar arasındaki her ayrıtı iki kez sayar, bu yüzden bu ayrıtların sayısı en az $\frac{1}{2} \sum_v \deg(v)/2 = m/2$'dir. Bu ayrıtlar, bütün köşelerle birlikte, iki parçalı bir alt çizge oluşturur.
:::

::: solution exr:conn-hierholzer-compute
1. `Complete(7).Edges()` ayrıtlarının sırasıyla `Circuit` şunu verir:
   $$ (0, 6, 5, 4, 6, 3, 5, 2, 4, 3, 2, 6, 1, 5, 0, 4, 1, 3, 0, 2, 1, 0) . $$
   21 komşu ikilisi, $K_7$'nin her biri bir kez olmak üzere 21 ayrıtıdır.
2. Bir halka $(0, 6, 6, 5, 5, 4, 4, 6, 3, 5, 2, 4, 3, 3, 2, 2, 6, 1, 5, 0, 4, 1, 3, 0, 2, 1, 1, 0, 0)$'dır: taşlar $06, 66, 65, \dots, 10, 00$'dır.
3. Königsberg'de dört derecenin hepsi tek sayıdır, bu yüzden `Trail` `nil` döndürür. $C$ ile $D$ arasına yeni bir köprü $A$ ve $B$'nin derecelerini tek sayı olarak bırakır ve `Trail` birinden ötekine giden bir patika döndürür.
:::

::: solution exr:conn-ore-closure
1. $G$'nin koşulu sağladığını ve Hamilton çizgesi olmadığını varsayın. Çizge Hamilton çizgesi olmadığı sürece komşu olmayan köşeler arasına ayrıtlar ekleyin. Dereceler yalnızca artar, bu yüzden koşul hâlâ geçerlidir. Sonuç $H$, $K_n$ değildir, çünkü $K_n$, $n \ge 3$ için Hamilton çizgesidir. $H$'de komşu olmayan $u$ ve $v$ alın. $H + uv$ çizgesinin bir Hamilton döngüsü vardır ve döngü $uv$'yi kullanır, bu yüzden $H$'nin bir Hamilton yolu $(u = v_1, v_2, \dots, v_n = v)$ vardır. @thm:dirac ispatındaki gibi, $A$, $v_1 v_{i+1} \in E(H)$ olan $i \in \{1, \dots, n - 1\}$ sayılarının kümesi ve $B$, $v_i v_n \in E(H)$ olan $i$ sayılarının kümesi olsun. O zaman $n - 1$ elemanlı bir kümede $\lvert A \rvert + \lvert B \rvert = \deg u + \deg v \ge n$ olur, bu yüzden bir $i$ ikisinde de bulunur. @fig:dirac-rotation içindeki $(v_1, \dots, v_i, v_n, v_{n-1}, \dots, v_{i+1}, v_1)$ döngüsü $H$'nin bir Hamilton döngüsüdür, bu bir çelişkidir.
2. $G + uv$'nin bir Hamilton döngüsünü alın. Döngü $uv$'yi kullanmıyorsa $G$'nin bir Hamilton döngüsüdür. $uv$'yi kullanıyorsa $G$'nin $u$'dan $v$'ye giden bir Hamilton yolu vardır ve $\deg u + \deg v \ge n$ ile madde 1'deki sayım $G$'nin bir Hamilton döngüsünü verir.
3. $G = G_0, G_1, \dots, G_m$ sürecin çizgeleri olsun; burada $G_{j+1} = G_j + u_j v_j$ ve $G_j$'de $\deg u_j + \deg v_j \ge n$'dir. Son çizge $G_m$ tamdır, bu yüzden Hamilton çizgesidir. $G_{j+1}$ Hamilton çizgesiyse, madde 2'nin $G_j$ ve $u_j v_j$ ayrıtına uygulanması $G_j$'nin Hamilton çizgesi olduğunu gösterir. $j = m - 1$'den $j = 0$'a geri gitmek $G$'nin Hamilton çizgesi olduğunu gösterir.
4. $13$ kirişi olan $(1, 2, 3, 4, 5, 1)$ döngüsünü alın. 2 ve 4 köşeleri komşu değildir ve $\deg 2 + \deg 4 = 4 < 5$'tir, bu yüzden Ore teoremi uygulanamaz. Kapanış önce $14$ (dereceler $3 + 2$), sonra $35$ (dereceler $3 + 2$), sonra $24$ (dereceler $2 + 3$), sonra $25$ (dereceler $3 + 3$) ayrıtlarını ekler. Sonuç $K_5$'tir, bu yüzden madde 3 uygulanır.
:::
