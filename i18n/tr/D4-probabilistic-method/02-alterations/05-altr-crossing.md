---
title: "Kesişme lemması"
source: content/D4-probabilistic-method/02-alterations/05-altr-crossing.md
source_hash: "b658ca5e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çizgenin, düzlemde hiçbir iki ayrıtı kesişmeyen bir çizimi varsa çizge [[planar-graph|düzlemseldir]]. Kesişme lemması, çok ayrıtlı bir çizgenin çok kesişmesi olduğunu gösterir ve ispatı köşeleri rastgele siler.

Bir $G$ çizgesinin bir çizimi, her köşeyi düzlemin kendine ait bir noktasına, her ayrıtı da iki ucunu birleştiren ve başka hiçbir köşeden geçmeyen basit bir eğriye koyar. Şu üç özelliği olan bir çizime iyi deriz. Herhangi iki ayrıt sonlu sayıda noktada buluşur. Ortak bir ucu olan iki ayrıt yalnızca o uçta buluşur. Ortak ucu olmayan iki ayrıt en çok bir kez buluşur ve orada kesişir. Kesişme, ortak ucu olmayan ve buluşan bir ayrıt ikilisidir. Ayrıtları doğru parçaları olan ve hiçbir üç köşesi aynı doğru üzerinde olmayan çizimler iyidir. @fig:altr-crossing, $K_6$'nın böyle iki çizimini gösteriyor.

::: definition def:altr-crossing-number (Kesişme sayısı) {lean="none: drawings of graphs in the plane are not in Mathlib"}
Bir $G$ çizgesinin iyi bir çizimindeki kesişmelerin sayısının alabileceği en küçük değere $G$'nin **kesişme sayısı** (crossing number) denir ve $\operatorname{cr}(G)$ ile gösterilir.
:::

Kesişmesi olmayan iyi bir çizim bir düzlem çizgesinin çizimidir, dolayısıyla $\operatorname{cr}(G) = 0$ ancak ve ancak $G$ düzlemsel ise sağlanır. En az sayıda kesişmesi olan bir çizim, iki ayrıtın buluştukları bir noktada parçalarını değiş tokuş ederek her zaman iyi yapılabilir.

::: figure fig:altr-crossing {fig=d4-altr-crossing width=1}
$K_6$'nın ayrıtları doğru parçaları olan iki çizimi. (a) Düzgün altıgen üzerinde dört köşeli her küme bir kesişme verir, dolayısıyla $\binom{6}{4} = 15$ kesişme vardır. (b) Biri ötekinin içinde ve biraz döndürülmüş iki üçgen üzerinde, vurgu renginde noktalarla gösterilen 3 kesişme vardır.
:::

## Euler formülünden bir sınır

::: proposition prop:altr-crossing-euler (Euler formülünden kesişmeler) {lean="none: needs drawings in the plane and Euler's formula, not in Mathlib"}
$G$'nin $n \ge 3$ köşesi ve $m$ ayrıtı olsun. O zaman $\operatorname{cr}(G) \ge m - 3n + 6$. Demek ki her $G$ çizgesi için $\operatorname{cr}(G) \ge m - 3n$.
:::

::: proof
$G$'nin $\operatorname{cr}(G)$ kesişmeli iyi bir çizimini alın ve her kesişmenin iki ayrıtından birini çıkarın. En çok $\operatorname{cr}(G)$ ayrıt gider ve kalan $H$ çizgesinin çiziminde kesişme yoktur. Demek ki $H$ düzlemseldir, $n$ köşesi ve en az $m - \operatorname{cr}(G)$ ayrıtı vardır.

$H$'nin en çok $3n - 6$ ayrıtı olduğunu gösterelim. $H$ bağlantılıysa bu, Euler formülünden (@thm:euler-formula) gelen @prop:planar-edge-bound önermesidir. Aksi hâlde $H$'nin $n_1, \dots, n_c$ köşeli $c \ge 2$ bileşeni olsun. $n_i \ge 3$ köşeli bir bileşenin en çok $3 n_i - 6$, bir ya da iki köşeli bir bileşenin en çok $n_i - 1$ ayrıtı vardır. Her durumda bir bileşenin en çok $3 n_i - 3$ ayrıtı vardır ve toplam en çok $3n - 3c \le 3n - 6$'dır. Demek ki $m - \operatorname{cr}(G) \le 3n - 6$.

İkinci iddia için, $n \le 2$ köşeli bir çizgede $m \le 1$'dir. O zaman $n \ge 1$ iken $m - 3n < 0$, $n = 0$ iken $m - 3n = 0$ olur.
:::

$K_6$ için sınır $15 - 18 + 6 = 3$'tür ve @fig:altr-crossing (b) içindeki çizimin 3 kesişmesi vardır. Demek ki $\operatorname{cr}(K_6) = 3$. Büyük $n$ için $K_n$'de sınır yaklaşık $n^2/2$'dir, altıgendekine benzer çizimin ise $\binom{n}{4}$ kesişmesi vardır. Gerçek değer $n^4$ mertebesindedir ve sıradaki teorem bunu ispatlar.

## Kesişme lemması

::: theorem thm:altr-crossing-lemma (Kesişme lemması) {lean="none: rests on the crossing number, which needs drawings in the plane"}
$G$'nin $n$ köşesi ve $m \ge 4n$ ayrıtı olsun. O zaman
$$ \operatorname{cr}(G) \ge \frac{m^3}{64 n^2} . $$
:::

::: proof
$G$'nin $\operatorname{cr}(G)$ kesişmeli iyi bir çizimini sabitleyin. $0 < p \le 1$ olsun ve her köşeyi, öteki köşelerden bağımsız olarak $p$ olasılıkla bir $S$ kümesine koyun. $H$, $S$'nin ürettiği alt çizge olsun ve $G$'nin çizimindeki gibi çizilsin. $H$'nin bu çizimi iyidir. $n_H$, $m_H$ ve $x_H$, $H$'nin bu çiziminin köşe, ayrıt ve kesişme sayıları olsun. @prop:altr-crossing-euler gereğince
$$ x_H \ge \operatorname{cr}(H) \ge m_H - 3 n_H . $$
Bu her sonuç için geçerlidir, dolayısıyla beklenen değerler için de geçerlidir.

Beklenen değerleri hesaplayalım. Bir köşe $p$ olasılıkla $S$'dedir, dolayısıyla $\mathbb{E}[n_H] = pn$. Bir ayrıt, iki ucu $S$'de olduğunda $H$'dedir, dolayısıyla $\mathbb{E}[m_H] = p^2 m$. Çizim iyi olduğundan bir kesişme, ortak ucu olmayan bir ayrıt ikilisidir. Bu yüzden birbirinden farklı dört köşe içerir ve dördü de $S$'de olduğunda $H$'nin çiziminin bir kesişmesidir. Demek ki $\mathbb{E}[x_H] = p^4 \operatorname{cr}(G)$. Beklenen değerin doğrusallığı gereğince
$$ p^4 \operatorname{cr}(G) \ge p^2 m - 3 p n , \qquad \operatorname{cr}(G) \ge \frac{m}{p^2} - \frac{3n}{p^3} . $$
$p = 4n/m$ alın; $m \ge 4n$ olduğundan bu en çok 1'dir. O zaman
$$ \operatorname{cr}(G) \ge \frac{m^3}{16 n^2} - \frac{3 m^3}{64 n^2} = \frac{m^3}{64 n^2} . $$
:::

$K_n$ için $m = n(n - 1)/2$'dir ve $n \ge 9$ olduğunda $m \ge 4n$ olur. Lemma $\operatorname{cr}(K_n) \ge n(n - 1)^3 / 512$ verir. A. Hill, $K_n$'nin
$$ H(n) = \frac{1}{4} \left\lfloor \frac{n}{2} \right\rfloor \left\lfloor \frac{n - 1}{2} \right\rfloor \left\lfloor \frac{n - 2}{2} \right\rfloor \left\lfloor \frac{n - 3}{2} \right\rfloor $$
kesişmeli, yani yaklaşık $n^4/64$ kesişmeli çizimlerini buldu ve R. K. Guy bunların en iyi olduğu sanısını ortaya attı. Sanı $n \le 12$ için ispatlanmıştır. Demek ki lemma doğru $n^4$ mertebesini verir ve sabiti, olması gerekenin yaklaşık sekizde biridir. OpenAI'ın 23 Eylül 2026 tarihli bir ön baskısı, sanının her $n$ için bir ispatını verdiğini öne sürüyor [@openai2026y]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz. @fig:altr-crossing-random iki sınırı $H(n)$ ile karşılaştırıyor.

::: figure fig:altr-crossing-random {fig=d4-altr-crossing-random width=1}
$9 \le n \le 80$ için $\operatorname{cr}(K_n)$'nin alt sınırları, Hill'in $H(n)$ sayısının kesirleri olarak. Düz eğri kesişme lemmasıdır ve $1/8$'e yakınsar. Kesikli eğri @prop:altr-crossing-euler önermesinin $m - 3n + 6$ sınırıdır ve 0'a yakınsar.
:::

Lemma bütün $m \ge 4n$ için sabit bir çarpan farkıyla keskindir. $k$ yaklaşık $2m/n$ olmak üzere $K_k$'nin $n/k$ ayrık kopyasını alın. Çizgenin yaklaşık $m$ ayrıtı vardır. Her kopyayı $\binom{k}{4}$ kesişmeyle düzgün bir çokgen üzerine çizin ve kopyaları birbirinden ayrı tutun. Toplam yaklaşık $(n/k) k^4 / 24 = m^3 / (3 n^2)$'dir.

## Kesişmeleri bir programla sayma

@alg:altr-crossings, ayrıtları doğru parçaları olan bir çizimin kesişmelerini sayar. Ortak ucu olmayan $ab$ ve $cd$ doğru parçaları, $c$ ile $d$ $ab$ doğrusunun farklı taraflarında ve $a$ ile $b$ $cd$ doğrusunun farklı taraflarında olduğunda kesişir. Taraf, $2 \times 2$ bir determinantın işaretidir.

::: algorithm alg:altr-crossings (Doğru parçalarıyla yapılmış bir çizimin kesişmeleri)
1. $x = 0$ olsun
2. ortak ucu olmayan her $ab$ ve $cd$ ayrıt ikilisi için: $ab$ doğrusu $c$'yi $d$'den ayırıyorsa ve $cd$ doğrusu $a$'yı $b$'den ayırıyorsa $x$'i 1 artırın
3. $x$'i döndürün
:::

```go file=examples/D4/deletion/deletion.go region=crossings
count := 0
for i, e := range edges {
    for _, f := range edges[i+1:] {
        if e[0] == f[0] || e[0] == f[1] || e[1] == f[0] || e[1] == f[1] {
            continue // edges with a common end do not cross
        }
        a, b, c, d := pts[e[0]], pts[e[1]], pts[f[0]], pts[f[1]]
        if orient(a, b, c)*orient(a, b, d) < 0 && orient(c, d, a)*orient(c, d, b) < 0 {
            count++
        }
    }
}
return count
```

Programın testleri, düzgün altıgen üzerindeki $K_6$ için 15, düzgün beşgen üzerindeki $K_5$ için 5 ve $K_6$'nın iki üçgen üzerindeki çizimi için 3 kesişme sayar.

## Noktalar ve doğrular

$P$ düzlemde sonlu bir nokta kümesi, $L$ de sonlu bir doğru kümesi olsun. Geliş, $q \in P$, $\ell \in L$ ve $q$, $\ell$ üzerinde olan bir $(q, \ell)$ ikilisidir. $I(P, L)$ gelişlerin sayısı olsun. İki noktadan tek bir doğru geçer, bu yüzden kısa bir sayım $I(P, L) \le \lvert P \rvert \lvert L \rvert^{1/2} + \lvert L \rvert$ verir; E. Szemerédi ve W. T. Trotter doğru mertebeyi buldu [@szemereditrotter1983]. L. A. Székely, kesişme lemmasının kısa bir ispat verdiğini gördü [@szekely1997].

::: theorem thm:altr-szemeredi-trotter (Szemerédi ve Trotter) {lean="none: rests on the crossing lemma"}
Düzlemde sonlu bir $P$ nokta kümesi ve sonlu bir $L$ doğru kümesi için
$$ I(P, L) \le 4 \bigl( \lvert P \rvert \lvert L \rvert \bigr)^{2/3} + 4 \lvert P \rvert + \lvert L \rvert . $$
:::

::: proof
$P$'nin hiçbir noktasını içermeyen bir doğru $I(P, L)$'ye bir şey eklemez ve sağ taraf $\lvert L \rvert$ ile büyür. Bu yüzden her doğrunun $P$'nin bir noktasını içerdiğini varsayabiliriz. Köşe kümesi $P$ olan bir $G$ çizgesi kurun. $k_\ell$ noktalı her $\ell$ doğrusu üzerinde her noktayı $\ell$ boyunca sonraki noktaya birleştirin; bu $k_\ell - 1$ ayrıt verir. İki nokta yalnızca bir doğru üzerindedir, bu yüzden hiçbir ikili iki kez birleştirilmez. Demek ki $G$'nin $n = \lvert P \rvert$ köşesi ve
$$ m = \sum_{\ell \in L} (k_\ell - 1) = I(P, L) - \lvert L \rvert $$
ayrıtı vardır. Her ayrıtı, uçları arasındaki doğru parçası olarak çizin. Bir doğru parçası $P$'nin, uçları dışında hiçbir noktasını içermez ve her doğru üzerinde doğru parçaları yalnızca ortak uçlarda buluşur. Demek ki çizim iyidir ve her kesişme iki doğrunun buluşma noktasındadır. İki doğru en çok bir kez buluşur ve o noktadan her doğrunun en çok bir doğru parçası geçer. Demek ki
$$ \operatorname{cr}(G) \le \binom{\lvert L \rvert}{2} < \frac{\lvert L \rvert^2}{2} . $$
$m < 4n$ ise $I(P, L) = m + \lvert L \rvert < 4 \lvert P \rvert + \lvert L \rvert$. $m \ge 4n$ ise kesişme lemması $m^3 / (64 n^2) < \lvert L \rvert^2 / 2$ verir, dolayısıyla
$$ m < \bigl( 32 \, \lvert P \rvert^2 \lvert L \rvert^2 \bigr)^{1/3} < 4 \bigl( \lvert P \rvert \lvert L \rvert \bigr)^{2/3} , $$
ve $I(P, L) = m + \lvert L \rvert < 4 (\lvert P \rvert \lvert L \rvert)^{2/3} + \lvert L \rvert$ olur. Sınır iki durumda da geçerlidir.
:::

$2/3$ üssü düşürülemez; bunu bir ızgara gösterir.

::: example ex:altr-grid-lines (Çok gelişli bir ızgara)
$k \ge 1$ olsun. $P = \{1, \dots, k\} \times \{1, \dots, 2k^2\}$ noktalarını ve $a \in \{1, \dots, k\}$, $b \in \{1, \dots, k^2\}$ olan $y = ax + b$ doğrularını alın. $x = 1, \dots, k$ için $ax + b$ değeri 2 ile $2k^2$ arasındadır, bu yüzden her doğru $P$'nin $k$ noktasını içerir. O zaman $\lvert P \rvert = 2k^3$, $\lvert L \rvert = k^3$ ve $I(P, L) = k^4$ olur. $(\lvert P \rvert \lvert L \rvert)^{2/3} = 2^{2/3} k^4$ olduğundan
$$ I(P, L) = 2^{-2/3} \bigl( \lvert P \rvert \lvert L \rvert \bigr)^{2/3} \approx 0.63 \bigl( \lvert P \rvert \lvert L \rvert \bigr)^{2/3} . $$
Demek ki teorem sabit bir çarpan farkıyla keskindir. @fig:altr-incidences $k = 3$ durumunu gösteriyor.
:::

::: figure fig:altr-incidences {fig=d4-altr-incidences width=1}
@ex:altr-grid-lines örneğinin $k = 3$ için ızgarası: 54 nokta ve 27 doğru, 81 gelişle. $(2, 9)$ noktasından geçen üç doğru vurgu rengindedir. Yatay ölçek düşey ölçekten büyüktür.
:::

::: check chk:altr-crossing
1. @prop:altr-crossing-euler önermesinin sınırını $K_{3,3}$ için ve 10 köşesi ile 15 ayrıtı olan Petersen çizgesi için hesaplayın.
2. Kesişme lemmasının ispatında çizimin iyi olması nerede kullanılıyor?
3. @thm:altr-szemeredi-trotter teoreminin ispatı neden her doğru üzerinde bütün ikilileri değil de yalnızca ardışık noktaları birleştiriyor?
:::
