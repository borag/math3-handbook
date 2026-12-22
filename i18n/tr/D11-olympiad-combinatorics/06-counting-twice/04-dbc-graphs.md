---
title: Çizgelerde sayma
source: content/D11-olympiad-combinatorics/06-counting-twice/04-dbc-graphs.md
source_hash: "9bf9753d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çizge, kümeleri çizgenin ayrıtları olan bir küme sistemidir ve bu kümelerin her biri 2 elemanlıdır. El sıkışma lemması (@thm:handshake), bu sistem için @eq:dbc-rows-columns eşitliğidir: dereceler toplamı ayrıt sayısının iki katıdır. Bu kısım bir sonraki daha büyük örüntüyü sayar: iki ayrıtlı bir yol.

## Kirazlar

Bir basit çizgede, $uv$ ve $vw$ gibi iki ayrıtı olan ve $u \ne w$ olan bir $u - v - w$ yoluna kiraz denir. $v$ köşesi kirazın ortasıdır ve $\{u, w\}$ ikilisi uçlarıdır. $u$ ile $w$'nin sırası önemli değildir, bu yüzden $u - v - w$ ve $w - v - u$ aynı kirazdır. @fig:dbc-cherries bir çizgenin kirazlarını iki yoldan sayar.

::: figure fig:dbc-cherries {fig=d11-dbc-cherries}
Solda: altı köşeli bir çizge. Her köşe, ortası $v$ olan kirazların sayısı $\binom{\deg(v)}{2}$ ile işaretlenmiştir. $1 - 0 - 5$ kirazı kalın çizilmiştir. İşaretlerin toplamı $6 + 3 + 3 + 3 + 3 + 1 = 19$'dur. Sağda: aynı çizge, $\{1, 3\}$ ikilisi ve onun üç ortak komşusu $0$, $2$ ve $4$ ile. Bu ikili üç kirazın ucudur. 15 ikilinin ortak komşuları da toplamda 19 eder.
:::

Ortalara göre: derecesi $\deg(v)$ olan bir $v$ köşesi, komşularının her ikilisi için bir kirazın ortasıdır, yani $\binom{\deg(v)}{2}$ kirazın ortasıdır. Uçlara göre: birbirinden farklı $u$ ve $w$ köşelerinin ikilisi $\{u, w\}$, her ortak komşu için bir kirazın ucudur. Böylece şu eşitlik elde edilir:
$$ \sum_{v} \binom{\deg(v)}{2} = \sum_{\{u, w\}} \lvert N(u) \cap N(w) \rvert , $$ {#eq:dbc-cherries}
Burada $N(u)$, $u$'nun komşularının kümesidir ve sağdaki toplam, birbirinden farklı köşelerin $\binom{n}{2}$ ikilisi üzerinden alınır. Bu, kümeleri $N(v)$ komşulukları olan küme sistemi için @eq:dbc-pairs eşitliğidir: $N(v)$ kümesi, $\{u, w\}$ ikilisini ancak ve ancak $v$ bir ortak komşuysa içerir.

@eq:dbc-cherries eşitliğinin sol tarafı yalnızca derecelere bağlıdır ve @lem:dbc-convex onu alttan sınırlar. Çizgede küçük döngüler yoksa sağ taraf küçüktür. Aşağıdaki iki sınır bu gerilimden doğar.

## Üçgensiz çizgeler

::: example ex:dbc-mantel (Mantel sınırı)
Üçgeni olmayan, $n$ köşeli bir çizgenin en çok $n^2/4$ ayrıtı vardır. Ayrıt sayısına $e$ deyin. $uv$ bir ayrıtsa $u$ ile $v$'nin ortak komşusu yoktur, çünkü bir ortak komşu bir üçgen oluştururdu. Yani $N(u)$ ve $N(v)$ ayrıktır ve $\deg(u) + \deg(v) \le n$ olur. Bunu $e$ ayrıt üzerinden toplayın:
$$ \sum_{uv} \bigl( \deg(u) + \deg(v) \bigr) \le n e . $$
Solda her $v$ köşesi, $\deg(v)$ ayrıtının her biri için bir kez görünür, bu yüzden sol taraf $\sum_v \deg(v)^2$'dir. @lem:dbc-convex ispatına ve el sıkışma lemmasına göre $\sum_v \deg(v)^2 \ge (\sum_v \deg(v))^2 / n = 4e^2/n$ olur. Böylece $4e^2/n \le ne$ ve $e \le n^2/4$ bulunur.
:::

Sınır, çift $n$ için keskindir. Tam iki parçalı çizge $K_{n/2, n/2}$'nin $n^2/4$ ayrıtı vardır ve üçgeni yoktur, çünkü bir üçgen, uzunluğu tek sayı olan bir döngü gerektirirdi. $n$'nin tek sayı olduğu durumu @exr:dbc-mantel-sharp ele alır. W. Mantel sınırı 1907'de ispatladı. $r$ köşeli tam alt çizgesi olmayan çizgeler için genel biçimi Turán teoremidir ve D3 Bölüm 8'in konusudur.

İspat, her $uv$ ayrıtını $\deg(u) + \deg(v)$ ağırlığıyla saydı, sonra aynı toplamı köşelere göre saydı. Bu, köşeler ve ayrıtlar tablosu için @eq:dbc-swap eşitliğidir: $v$ köşesinin ve $v$'deki bir ayrıtın hücresinde ağırlık $\deg(v)$'dir.

## 4 uzunluğunda döngüsü olmayan çizgeler

Bir çizgede $u - w - v - w' - u$ biçiminde 4 uzunluğunda bir döngü ancak ve ancak birbirinden farklı iki $u$ ve $v$ köşesinin $w \ne w'$ olan iki ortak komşusu varsa vardır. Yani 4 uzunluğunda döngüsü olmayan bir çizgede her ikili için $\lvert N(u) \cap N(w) \rvert \le 1$ olur ve @eq:dbc-cherries eşitliğinin sağ tarafı en çok $\binom{n}{2}$'dir. @fig:dbc-no-c4 içindeki Petersen çizgesi bir örnektir. 3 ya da 4 uzunluğunda döngüsü yoktur ve 30 kirazının uçları 30 farklı ikilidir.

::: figure fig:dbc-no-c4 {fig=d11-dbc-no-c4}
Petersen çizgesi: derecesi 3 olan on köşe, on beş ayrıt ve 3 ya da 4 uzunluğunda döngü yok. $10 \binom{3}{2} = 30$ kirazı, $\binom{10}{2} = 45$ köşe ikilisi arasında 30 farklı ikilide biter. İşaretli iki köşe komşu değildir ve kalın kiraz onları birleştiren tek kirazdır.
:::

::: proposition prop:dbc-no-c4 (4 uzunluğunda döngüsü olmayan çizgeler)
4 uzunluğunda döngüsü olmayan, $n$ köşeli bir çizgenin en çok
$$ \frac{n}{4} \bigl( 1 + \sqrt{4n - 3} \bigr) $$
ayrıtı vardır.
:::

::: proof
Ayrıt sayısına $e$ deyin. El sıkışma lemmasına göre ortalama derece $d = 2e/n$ olur. Birbirinden farklı iki köşenin en çok bir ortak komşusu vardır, bu yüzden @eq:dbc-cherries eşitliğinin sağ tarafı en çok $\binom{n}{2}$'dir. @lem:dbc-convex gereğince sol taraf en az $n \binom{d}{2}$'dir. Böylece şu eşitsizlik elde edilir:
$$ n \cdot \frac{d (d - 1)}{2} \le \frac{n (n - 1)}{2} , \qquad \text{yani,} \qquad d^2 - d - (n - 1) \le 0 . $$
$t^2 - t - (n - 1)$ polinomunun kökleri $\frac12 (1 \pm \sqrt{4n - 3})$'tür ve $d$ bunların arasındadır. Yani $d \le \frac12 (1 + \sqrt{4n - 3})$ olur ve $e = nd/2$ sınırı verir.
:::

Büyük $n$ için sınır yaklaşık $\frac12 n^{3/2}$'dir. Bu, üçgeni olmayan bir çizgenin sahip olabileceği $n^2/4$ ayrıttan çok daha azdır. Petersen çizgesi için $n = 10$ sınırı $\frac{10}{4}(1 + \sqrt{37}) \approx 17.7$ verir ve çizgenin 15 ayrıtı vardır. Kısım 1'deki Fano düzlemi gibi sonlu düzlemlerin noktalarından ve doğrularından kurulan çizgeler, büyük $n$ için sınıra yaklaşır. @exr:dbc-bipartite-c4, iki parçalı çizgeler için aynı türden bir sınır ispatlar. Orada Fano düzleminin geliş çizgesi sınıra tam olarak ulaşır.

Aynı sayım başka örüntüler için de işe yarar. Her köşe ikilisinin en çok $s$ ortak komşusu varsa @eq:dbc-cherries eşitliğinin sağ tarafı en çok $s \binom{n}{2}$'dir. @exr:dbc-imo1989 bunu, düzlemdeki noktalar ve çemberler için $s = 2$ ile kullanır. Örüntü $K_{t,t}$ tam iki parçalı çizgesiyse ikililer $t$ köşeli kümeler olur ve sayım, Kővári, Sós ve Turán'ın sınırını verir (@exr:dbc-kst).

::: check chk:dbc-graphs
1. 8 köşeli ve 3-düzenli olan $Q_3$ küp çizgesinin kirazlarını ortalara göre sayın. Sonra uçlara göre sayın. Hangi köşe ikililerinin ortak komşusu var ve kaç tane?
2. @eq:dbc-cherries eşitliğini $C_5$ döngüsü için kontrol edin. Kaç köşe ikilisinin ortak komşusu yoktur?
3. @prop:dbc-no-c4 sınırını $n = 5$ için hesaplayın ve 5 köşeli, 6 ayrıtlı, 4 uzunluğunda döngüsü olmayan bir çizge bulun.
:::
