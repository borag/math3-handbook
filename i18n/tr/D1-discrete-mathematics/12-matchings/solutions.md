---
title: Çözümler
source: content/D1-discrete-mathematics/12-matchings/solutions.md
source_hash: "a2e0c3e6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:match-basics
1. $P_5 = (v_1, \dots, v_5)$ için: $\{v_1 v_2, v_3 v_4\}$ bir eşlemedir ve $\{v_2, v_4\}$ bir köşe örtüsüdür, yani $\nu = \beta = 2$. $C_6$ için birer atlayarak alınan üç ayrıt bir mükemmel eşleme oluşturur ve birer atlayarak alınan üç köşe bir örtü oluşturur, yani $\nu = \beta = 3$.
2. $K_{3,3}$ çizgesinin $3! = 6$ mükemmel eşlemesi vardır, $K_6$ çizgesinin ise $5 \cdot 3 \cdot 1 = 15$.
3. Yıldızın bütün ayrıtları merkezde buluşur, bu yüzden bir eşlemede en çok bir ayrıt olur ve yalnızca merkezi içeren küme bir örtüdür. Yani $\nu = \beta = 1$. $K_3$ içinde herhangi iki ayrıt buluşur, bu yüzden $\nu(K_3) = 1$. Bir köşe karşısındaki ayrıtı örtmez ve iki köşe üç ayrıtın hepsini örter, yani $\beta(K_3) = 2$.
:::

::: answer chk:match-hall
1. $S = \{x_1, x_2, x_4, x_5\}$ için $N(S) = \{y_1, y_2, y_3\}$ olur.
2. $a$, $b$, $c$ köşelerinin her birinin iki komşusu vardır ve $1$, $2$, $3$ köşelerinin her birinin de iki komşusu vardır, bu yüzden çizge 2-düzenli ve iki parçalıdır. İki mükemmel eşleme $\{a1, b2, c3\}$ ve $\{a2, b3, c1\}$ kümeleridir.
3. $N(a) = N(b) = \{1\}$ ve $N(c) = \{1, 2, 3\}$ olsun. $\{a, b\}$ kümesinin bir komşusu vardır.
:::

::: answer chk:match-konig
1. $\nu(K_{m,n}) = \min(m, n)$. Küçük taraf bu büyüklükte bir köşe örtüsüdür ve bu büyüklükte bir eşleme küçük tarafı büyük tarafın bir kısmıyla eşler.
2. $P_6 = (v_1, \dots, v_6)$ içinde $\{v_1 v_2, v_3 v_4, v_5 v_6\}$ eşlemesinin ve $\{v_2, v_4, v_6\}$ örtüsünün büyüklüğü 3'tür.
3. Çift sayıda 1 içeren kelimeler 4 köşeli bir taraf oluşturur. @cor:match-regular gereğince $Q_3$ çizgesinin bir mükemmel eşlemesi vardır ve bir taraf bir örtüdür. Yani $\nu(Q_3) = \beta(Q_3) = 4$.
:::

::: answer chk:match-augmenting
1. $(x_5, y_1, x_1, y_2, x_3, y_4)$ yolu bir artırıcı yoldur. Değişim $\{x_2 y_3, x_5 y_1, x_1 y_2, x_3 y_4\}$ eşlemesini verir.
2. $v_1$ ve $v_6$ serbest olduğundan $(v_1, \dots, v_6)$ yolunun tamamı bir artırıcı yoldur. $M$ dışındaki her ayrıtın bir ucu $M$ tarafından örtülür, bu yüzden $M$ maksimaldir. Değişim, üç ayrıtlı $\{v_1 v_2, v_3 v_4, v_5 v_6\}$ eşlemesini verir.
3. $x_1$, $y_1$'i alır. $x_2$ için $y_1$ doludur ve arama $x_1$'i $y_2$'ye taşır, böylece $x_2$, $y_1$'i alır. $x_3$ için $y_1$, $x_2$ tarafından alınmıştır, $x_2$ de $y_2$'yi dener, o da $x_1$ tarafından alınmıştır, $x_1$ ise $y_3$'e geçer. Sonuç $\{x_1 y_3, x_2 y_2, x_3 y_1\}$ olur.
:::

::: answer chk:match-stable
1. $(B, 1)$, çünkü $B$, $1$'i $2$'ye tercih eder ve $1$, $B$'yi $A$'ya tercih eder; ve $(C, 2)$, çünkü $C$, $2$'yi $3$'e tercih eder ve $2$, $C$'yi $B$'ye tercih eder. $A$ ilk tercihini almıştır, $3$ de ilk tercihi olan $C$'yi almıştır; bu yüzden başka çift yoktur.
2. İlk $n$ teklifte her teklif alan tek bir teklif alır ve onu tutar. O zaman serbest teklif eden kalmaz.
3. $\{pr, qs\}$ içinde iki teklif eden de ilk tercihini, $\{ps, qr\}$ içinde ise iki teklif alan da ilk tercihini almıştır, bu yüzden ikisi de kararlıdır. Algoritma $p \to r$ ve $q \to s$ tekliflerinden sonra $\{pr, qs\}$ ile durur.
:::

::: answer chk:match-tutte
1. $K_{1,5}$ için $S$ merkez olsun: $\operatorname{odd}(G - S) = 5 > 1$. $P_5$ için $S = \emptyset$ olsun: $P_5$, 5 köşeli tek bir bileşendir, yani $\operatorname{odd}(P_5) = 1 > 0$.
2. Beş iç köşe uzunluğu 5 olan tek bir döngü oluşturur, yani $\operatorname{odd}(G - S) = 1$.
3. $G - v$ çizgesinin köşe sayısı tek sayıdır. Bileşenlerinin büyüklüklerinin toplamı bu tek sayıdır, bu yüzden bu büyüklüklerin tek sayıda tanesi tek sayıdır.
:::

## Alıştırmalar

::: solution exr:match-find
1. $\{b1, d2, c3\}$ bir eşlemedir ve $\{1, 2, c\}$ bir örtüdür. Yani $\nu = \beta = 3$. $\{a, b, d\}$ kümesinin yalnızca $1$ ve $2$ komşuları vardır.
2. Bir kelimenin ilk yerini değiştiren dört ayrıt bir mükemmel eşleme oluşturur ve çift sayıda 1 içeren dört kelime bir örtü oluşturur. Yani $\nu(Q_3) = \beta(Q_3) = 4$.
3. $C_7$ çizgesinin bir eşlemesinde en çok 3 ayrıt vardır, çünkü 4 ayrıt için 8 uç gerekir ve $\{v_1 v_2, v_3 v_4, v_5 v_6\}$ kümesinde 3 ayrıt vardır. Üç köşe 7 ayrıtın en çok 6'sını örter ve $\{v_1, v_3, v_5, v_7\}$ hepsini örter. Yani $\nu(C_7) = 3$ ve $\beta(C_7) = 4$.
:::

::: solution exr:match-hall-check
1. Evet: $1 \in A_1$, $2 \in A_2$, $4 \in A_3$, $3 \in A_4$.
2. Hayır: $A_1$, $A_2$, $A_3$, $A_5$ dört kümesi $\{1, 2, 3\}$ içinde yer alır, bu yüzden birleşimlerinde yalnızca 3 eleman vardır.
:::

::: solution exr:match-gs-run
1. Teklif alanlar $1$, $2$, $3$, ilk tercihleri olan $B$, $A$, $C$'ye teklif eder. Bunlar farklıdır, bu yüzden her teklif eden tek teklifini tutar ve sonuç 3 tekliften sonra $\{A2, B1, C3\}$ olur.
2. Teklifler şunlardır: $a \to 1$, $b \to 1$ ($1$, $b$'yi tutar ve $a$'yı reddeder), $c \to 2$, $d \to 4$, $a \to 2$ ($2$, $c$'yi reddeder), $c \to 1$ ($1$, $b$'yi reddeder), $b \to 4$ ($4$, $d$'yi reddeder), $d \to 2$ (reddedilir) ve $d \to 3$. Yani 9 teklif vardır ve sonuç $\{a2, b4, c1, d3\}$ olur. Teklif alanlar teklif eden olduğunda ilk tercihler olan $d$, $a$, $b$, $c$ hep farklıdır ve sonuç 4 tekliften sonra $\{a2, b3, c4, d1\}$ olur. Sonuçlar farklıdır, bu yüzden bu listelerin en az iki kararlı eşlemesi vardır.
:::

::: solution exr:match-tutte-small
1. $S = \{s\}$ olsun. O zaman $G - S$ üç üçgenden oluşur, yani $\operatorname{odd}(G - S) = 3 > 1$.
2. $S$, iki köşeli taraf olsun. O zaman $G - S$ çizgesinin dört yalıtılmış köşesi vardır, yani $\operatorname{odd}(G - S) = 4 > 2$.
3. $S = \{2\}$ olsun. $T - 2$ çizgesinin bileşenleri $\{1\}$, $\{3\}$ ve $\{4, 5, 6\}$ kümeleridir, yani $\operatorname{odd}(T - 2) = 3 > 1$.
:::

::: solution exr:match-regular
1. $S \subseteq X$ olsun. $S$ içinden en az $k \lvert S \rvert$ ayrıt çıkar ve hepsi $N(S)$ içinde biter. $N(S)$ köşeleri en çok $k \lvert N(S) \rvert$ ayrıtın ucudur. Yani $k \lvert S \rvert \le k \lvert N(S) \rvert$ ve @thm:hall eşlemeyi verir.
2. Her kulübü üyelerine bağlayın. Her kulübün derecesi en az 3, her öğrencinin derecesi en çok 3'tür, bu yüzden madde 1 kulüpleri örten bir eşleme verir. Bir kulübün eşi onun başkanıdır.
3. Dış döngüyü iç yıldıza bağlayan beş ayrıt bir mükemmel eşleme oluşturur. Ayrıtların $M_1$, $M_2$, $M_3$ mükemmel eşlemelerine ayrıldığını varsayın. Her köşe, $M_1$'in tek bir ayrıtının ve $M_2$'nin tek bir ayrıtının ucudur. Bu yüzden $M_1 \cup M_2$, on köşenin hepsinden geçen ayrık döngülerin birleşimidir ve ayrıtları sırayla $M_1$ ve $M_2$'dendir. Dolayısıyla her döngünün uzunluğu çifttir ve en az 5, yani en az 6'dır. Her biri en az 6 olan ve toplamı 10 eden uzunluklar ancak uzunluğu 10 olan tek bir döngü verebilir. Bu bir Hamilton döngüsüdür; Petersen çizgesinde ise Hamilton döngüsü yoktur.
:::

::: solution exr:match-latin-square
1. Dikdörtgenin $r < n$ satırı olsun. @sec:hall-theorem içindeki gibi, her sütunu eksik simgelerine bağlayan çizge $(n - r)$-düzenli ve iki parçalıdır. @cor:match-regular gereğince bir mükemmel eşlemesi vardır ve bu yeni bir satır verir. $r = n$ olana kadar yineleyin.
2. Sütunlarda eksik olanlar $\{4, 5\}$, $\{4, 5\}$, $\{1, 2\}$, $\{2, 3\}$, $\{1, 3\}$ kümeleridir. $4\,5\,1\,2\,3$ ve $5\,4\,2\,3\,1$ satırları kareyi tamamlar.
3. Kareyi $r = 0$'dan başlayarak satır satır kurun. $r = 0$ için çizge $K_{n,n}$'dir ve genel olarak $(n - r)$-düzenlidir, bu yüzden $r + 1$. satır için en az $(n - r)!$ seçenek vardır. Farklı seçenekler farklı kareler verir. Yani en az $n! \, (n-1)! \cdots 1!$ kare vardır.
:::

::: solution exr:match-greedy-half
1. Bir ayrıtın hiçbir ucu $M$ ayrıtlarının uçları arasında olmasaydı, bu ayrıt $M$'ye eklenebilirdi ve $M$ maksimal olmazdı.
2. @prop:match-weak-duality ve madde 1 gereğince $\lvert M^* \rvert \le 2 \lvert M \rvert$. Bir en büyük eşleme maksimaldir, bu yüzden onun için madde 1 $\beta(G) \le 2 \nu(G)$ verir.
3. $(a, b, c, d)$ yolunda $\{bc\}$ maksimaldir ve $\{ab, cd\}$ en büyüktür.
:::

::: solution exr:match-chessboard
1. Kareleri satranç tahtasındaki gibi siyah ve beyaz boyayın. Bir kenarı paylaşan iki karenin renkleri farklıdır, bu yüzden renkler iki taraftır.
2. Karşıt köşelerdeki iki karenin rengi aynıdır, örneğin siyah. O zaman 30 siyah ve 32 beyaz kare kalır. Bir döşeme, siyah ve beyaz kareleri eşit sayıda içeren bir mükemmel eşleme olurdu. $S$ için 32 beyaz karenin hepsini alın: $N(S)$ kümesinin en çok 30 elemanı vardır.
3. $t_n$, $2 \times n$ tahtasının döşeme sayısı olsun. Bir döşemede ilk sütun ya tek bir dikey dominodur ve geri kalanın $t_{n-1}$ döşemesi vardır, ya da sol üst kare yatay bir dominoda yer alır. O zaman sol alt kare de yatay bir dominoda yer alır ve geri kalanın $t_{n-2}$ döşemesi vardır. Yani $t_n = t_{n-1} + t_{n-2}$, ayrıca $t_1 = 1 = F_2$ ve $t_2 = 2 = F_3$. Tümevarımla $t_n = F_{n+1}$.
:::

::: solution exr:match-sdr
1. Bir yığını, o yığında bu değerde bir kart varsa o değere bağlayın. $S$ bir yığın kümesi olsun. Bu yığınlar $4 \lvert S \rvert$ kart tutar ve hepsinin değeri $N(S)$ içindedir, bu değerlerde ise yalnızca $4 \lvert N(S) \rvert$ kart vardır. Yani $\lvert S \rvert \le \lvert N(S) \rvert$ ve @thm:hall, her yığın için, değerleri farklı birer kart verir.
2. $A_i$'yi elemanlarına bağlayın. Kümelerin bir $S$ ailesinin $k \lvert S \rvert$ tane (küme, eleman) çifti vardır ve birleşimin her elemanı bu çiftlerin en çok $k$ tanesinde yer alır. Yani birleşimin en az $\lvert S \rvert$ elemanı vardır ve @thm:hall uygulanır.
:::

::: solution exr:match-tutte-hall
1. $S$ içindeki bir köşenin bütün komşuları $N(S)$ içindedir, bu yüzden $G - N(S)$ içinde ayrıtı yoktur. Yani $\operatorname{odd}(G - N(S)) \ge \lvert S \rvert$ ve @eq:match-tutte-condition, $\lvert S \rvert \le \lvert N(S) \rvert$ verir.
2. Madde 1 ve @thm:hall gereğince $G$ çizgesinin $X$'i örten bir eşlemesi vardır, yani $\lvert X \rvert \le \lvert Y \rvert$. Aynı şekilde $\lvert Y \rvert \le \lvert X \rvert$. Yani tarafların büyüklüğü aynıdır ve $X$'i örten eşleme mükemmeldir.
:::

::: solution exr:match-bipartite-compute
1. ve 2. Her $c$ için 2000 çizgelik bir çalıştırma $0.336$, $0.523$, $0.688$ ve $0.805$ sıklıklarını verdi. $e^{-2 e^{-c}}$ limitleri $0.297$, $0.479$, $0.640$ ve $0.763$'tür. Sıklıklar biraz daha büyüktür, çünkü $n = 100$ limitten uzaktır.
3. Derecesi 0 olan köşesi bulunmayan çizgelerin sıklıkları $0.376$, $0.546$, $0.701$ ve $0.809$ oldu. Derecesi 0 olan bir köşe mükemmel eşlemeyi engeller ve mükemmel eşlemesi olmayan çizgelerin çoğunda böyle bir köşe vardı. Bu, yalıtılmış köşelerin rastgele bir çizgede ana engel olduğunu düşündürür ve Erdős ile Rényi bunun büyük $n$ için doğru olduğunu ispatladı.
:::

::: solution exr:match-gs-compute
1. Bir deneyde ortalamalar $n = 100$ için yaklaşık 475 teklif ve $n = 1000$ için 7594 teklif oldu. $n \ln n$ değerleri 461 ve 6908'dir. Büyük $n$ için ortalamanın $n \ln n$'ye yakın olduğu bilinir ama bu değere yavaş yaklaşır.
2. Toplam teklif sayısı, eşlerin teklif edenlerin listelerindeki yerlerinin toplamıdır, bu yüzden ortalama yer yaklaşık $4.75$ ve $7.59$'dur ve $\ln n = 4.61$ ile $6.91$'e yakındır. Teklif alanlar için ortalama yer yaklaşık $20.3$ ve $133.4$ oldu ve $n / \ln n = 21.7$ ile $144.8$'e yakındır. Teklif edenler çok daha iyi durumdadır.
:::

::: solution exr:match-konig-hall
1. $x \in S$ olan bir $xy$ ayrıtı $C$ tarafından örtülmelidir ve $x \notin C$. Yani $y \in C$.
2. Hall koşulu gereğince $\lvert C \rvert = \lvert C \cap X \rvert + \lvert C \cap Y \rvert \ge (\lvert X \rvert - \lvert S \rvert) + \lvert N(S) \rvert \ge \lvert X \rvert$. @thm:konig gereğince $\nu(G) = \lvert C \rvert \ge \lvert X \rvert$. Bir eşlemede en çok $\lvert X \rvert$ ayrıt vardır, bu yüzden bir en büyük eşleme $X$'i örter.
:::

::: solution exr:match-gs-optimal
1. Bir teklif edenin, kendisi için mümkün bir teklif alan tarafından reddedildiğini varsayın ve bunun ilk olduğu ana bakın. $r$, $p$'yi $q$ için reddetsin ve $M$, eşleri $p$ ve $r$ olan kararlı bir eşleme olsun. $M$ içinde $q$ teklif edeninin $r' \ne r$ eşi vardır. Şimdiye kadar $q$, listesinde $r$'den önceki bütün teklif alanlar tarafından reddedildi. Bunların hiçbiri $q$ için mümkün değildir, çünkü bu, bu türden ilk rettir; $r'$ ise mümkündür. Yani $q$, $r$'yi $r'$'ye tercih eder. Ayrıca $r$, $q$'yu $p$'ye tercih eder. Yani $(q, r)$, $M$'yi engeller, bu bir çelişkidir.
2. Her teklif eden, daha iyi olan ve hiçbiri mümkün olmayan bütün teklif alanlar tarafından reddedildikten sonra bir teklif alanda kalır. Sonuç kararlı olduğu için son eşi mümkündür. Yani bu, mümkün olan en iyi teklif alandır ve sıraya bağlı değildir.
3. $r$ sonunda $p$'yi tutsun ve $M$, $r$'ye $p'$ eşini veren kararlı bir eşleme olsun. $r$'nin $p$'yi $p'$'ye tercih ettiğini varsayın. $M$ içinde $p$'nin $r$'den başka bir eşi vardır ve bu eş $p$ için mümkündür, bu yüzden madde 2 gereğince $p$, $r$'yi ona tercih eder. O zaman $(p, r)$, $M$'yi engeller, bu bir çelişkidir.
4. Madde 2 ve @fig:gale-shapley-rounds gereğince her teklif eden $\{A2, B1, C3\}$ içinde mümkün olan en iyi teklif alanını alır. @exr:match-gs-run alıştırmasının 1. maddesine göre teklif alanlar teklif eden olduğunda aynı eşleme çıkar ve rolleri değiştirilmiş madde 3'e göre bu eşleme her teklif edene mümkün olan en kötü teklif alanını verir. Yani her teklif edenin yalnızca bir mümkün teklif alanı vardır ve yalnızca bir kararlı eşleme vardır.
:::

::: solution exr:match-tree-perfect
1. $M$ ve $M'$ mükemmel eşlemeler olsun. Her köşe, $M$'nin bir ayrıtının ve $M'$ eşlemesinin bir ayrıtının ucudur, bu yüzden $M \mathbin{\triangle} M'$ içinde her köşenin derecesi 0 ya da 2'dir. Bu küme boş değilse bir döngü içerir ve bir ağaçta döngü yoktur. Yani $M = M'$.
2. $M$ bir mükemmel eşleme ve $u$, $v$'nin eşi olsun. $uv$ dışındaki bir $M$ ayrıtı, $T - v$ çizgesinin bir bileşeninde yer alır. Yani $u$'yu içermeyen $T - v$ bileşenlerinin her biri kendi içinde eşlenir ve çift sayıda köşesi vardır, $u$'nun bileşeninin ise tek sayıda köşesi vardır. Tersine, her $v$ için $\operatorname{odd}(T - v) = 1$ olsun. $T$ bir ağaç olduğundan $T - v$ çizgesinin her bileşeni $v$'nin tek bir komşusunu içerir. $u(v)$, tek sayıda köşesi olan $C$ bileşenindeki komşu olsun. O zaman $T - v$ çizgesinin köşe sayısı tek sayı olduğundan $T$ çizgesinin köşe sayısı çift sayıdır. $T - u(v)$ çizgesinin $v$'yi içeren bileşeni, $C$ çıkarılmış $T$'dir, yani çift eksi tek sayıda köşesi vardır. Bu yüzden bu bileşen, $T - u(v)$ çizgesinin tek sayıda köşesi olan bileşenidir ve $u(u(v)) = v$ olur. Yani $v \, u(v)$ ayrıtları köşeleri çiftler ve bir mükemmel eşleme oluşturur.
:::

::: solution exr:match-receiver-lies
1. $A \to 3$, $B \to 3$ ($3$, $A$'yı tutar), $C \to 2$, $B \to 2$ (reddedilir), $B \to 1$. Sonuç $\{A3, B1, C2\}$ olur ve teklif alan $2$, $C$'yi alır.
2. $A \to 3$, $B \to 3$ ($3$, $A$'yı tutar), $C \to 2$, $B \to 2$ ($2$ artık $B$'yi tutar ve $C$'yi reddeder), $C \to 3$ ($3$, $C$'yi tutar ve $A$'yı reddeder), $A \to 2$ ($2$, $A$'yı tutar ve $B$'yi reddeder), $B \to 1$. Sonuç $\{A2, B1, C3\}$ olur ve $2$, gerçek ilk tercihi olan $A$'yı alır.
3. Altı mükemmel eşlemeyi kontrol etmek iki kararlı eşleme bırakır: teklif edenler için en iyi olan $\{A3, B1, C2\}$ ve teklif alanlar için en iyi olan $\{A2, B1, C3\}$. Yanlış liste, algoritmanın ikincisini döndürmesine yol açar.
:::

::: solution exr:match-birkhoff
1. $S$ satırlarındaki elemanların toplamı $\lvert S \rvert$'dir. Bunların sıfırdan farklı elemanları $N(S)$ sütunlarında yer alır ve bu sütunlardaki elemanların toplamı $\lvert N(S) \rvert$'dir. Bütün elemanlar en az 0'dır, bu yüzden $\lvert S \rvert \le \lvert N(S) \rvert$. @thm:hall gereğince çizgenin bir mükemmel eşlemesi vardır, yani bir $P$ permütasyon matrisinin birleri $A$'nın sıfırdan farklı elemanlarında yer alır.
2. O zaman $t > 0$. $t = 1$ ise $A$'nın her satırında, $P$'nin 1'inin bulunduğu yerde 1 elemanı vardır ve $A = P$. $t < 1$ ise $A - tP$ matrisinin elemanları en az 0'dır ve satır ve sütun toplamları $1 - t$'dir. Yani $(A - tP)/(1 - t)$ çift stokastiktir ve $A$'nın $t$ elemanının bulunduğu yerde 0 vardır. Tümevarımla bu, teoremdeki gibi bir $s_1 Q_1 + \dots + s_l Q_l$ toplamıdır ve $A = tP + (1 - t) s_1 Q_1 + \dots + (1 - t) s_l Q_l$ olur, katsayıların toplamı $t + (1 - t) = 1$'dir.
3. Matris $\tfrac12 I + \tfrac12 Q$'dur; burada $I$ birim matristir ve $Q$'nun birleri $(1, 2)$, $(2, 3)$ ve $(3, 1)$ yerlerindedir.
:::
