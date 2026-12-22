---
title: Çözümler
source: content/D3-graph-theory/05-vertex-coloring/solutions.md
source_hash: "fb851ecd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:vcol-degeneracy
1. $K_n$ $(n - 1)$-düzenlidir, bu yüzden dejenerelik değeri $n - 1$ ve $\operatorname{col}(K_n) = n$ olur. $W_n$ tekerleğinde $\delta = 3$ vardır ve her üretilmiş alt çizgede derecesi en çok 3 olan bir dış döngü köşesi bulunur, bu yüzden dejenerelik değeri 3 ve $\operatorname{col} = 4$ olur. Petersen çizgesi 3-düzenlidir: dejenerelik değeri 3 ve $\operatorname{col} = 4$ olur, oysa $\chi = 3$'tür.
2. En küçük en sonda sırasında her köşenin en çok $d$ tane önceki komşusu vardır ve her ayrıt, daha sonra gelen ucunda bir kez sayılır.
3. Üç: $3.5$ noktası üç aralıkta yer alır, hiçbir nokta dört aralıkta yer almaz ve @prop:vcol-interval uygulanır.
:::

::: answer chk:vcol-brooks
1. Yalnızca komşu olmayan $y$ ve $z$ aynı rengi paylaşabilir ve bu, $x$ köşesinde bir renk kazandırır. $x$ dışındaki her köşenin, $x$'e giden ve $y$ ile $z$'den geçmeyen bir yol üzerinde sonraki bir komşusu olmalıdır.
2. Tarafları $\{a_1, a_2, a_3\}$ ve $\{b_1, b_2, b_3\}$ olarak alın ve $x = a_1$, $y = b_1$, $z = b_2$ seçin. $b_1, b_2, a_2, a_3, b_3, a_1$ sıralaması $1, 1, 2, 2, 1, 2$ renklerini verir.
3. $\Delta \le 2$ durumunda uzunluğu tek sayı olan döngüler dışarıda bırakılır. Lemmada tam çizgeler dışarıda bırakılır, çünkü lemma komşu olmayan iki komşusu bulunan bir köşe ister.
:::

::: answer chk:vcol-mycielski
1. $M(K_2)$ çizgesinin ayrıtları $v_1 v_2$, $u_1 v_2$, $u_2 v_1$, $u_1 w$ ve $u_2 w$'dir. Bunlar $v_1 v_2 u_1 w u_2 v_1$ döngüsünü oluşturur.
2. $M(K_1)$ çizgesinin köşeleri $v_1$, $u_1$ ve $w$'dir ve tek ayrıtı $u_1 w$'dir. Klik sayısı 2'dir, oysa $\omega(K_1) = 1$. Klik iddiasının ispatı, $w$'den geçen bir kliği $2 \le \omega(G)$ ile sınırlar ve bunun için $G$'de bir ayrıt gerekir.
3. $M(C_5)$ çizgesinin 11 köşesi ve 20 ayrıtı vardır, bu yüzden $M(M(C_5))$ çizgesinin $2 \cdot 11 + 1 = 23$ köşesi ve $3 \cdot 20 + 11 = 71$ ayrıtı olur.
:::

::: answer chk:vcol-erdos-girth
1. $\mathbb{P}(X \ge n/2) \le 2g \, n^{\theta g - 1}$ sınırında. Bu, yalnızca $\theta g < 1$ ise 0'a yakınsar.
2. Bir $F$ ayrıt kümesi için $G - F$ çizgesinin bir bağımsız kümesi, $G$'de bağımsız olmak zorunda değildir. Bu yüzden ayrıtları silmek $\alpha$'yı büyütebilir ve $\chi$ üzerindeki sınır kaybolur. Köşeleri silmek ise $G'$ çizgesinin her bağımsız kümesinin $G$'de bağımsız kalmasını sağlar.
3. İspat, iki kötü olaydan da kaçınan bir çizgeye ihtiyaç duyar. Birinin gerçekleşme olasılığı, iki olasılığın toplamından büyük olamaz, bu yüzden bu toplam 1'den küçük olmalıdır.
:::

::: answer chk:vcol-critical
1. Çizge $C_5$ yüzünden üç renk ister ve üç renk yeter: yeni köşe, komşularının iki rengini kullanmaz. Öz alt çizgesi $C_5$'in de $\chi = 3$ olduğundan çizge 3-kritik değildir.
2. Hiçbiri. 3-kritik çizgeler, uzunluğu tek sayı olan döngülerdir ve bunlar 2-düzenlidir.
3. Bu, $K_4$'ün iki kopyasının Hajós birleşimidir, bu yüzden @prop:vcol-hajos-join ile $\chi \ge 4$ olur. $\Delta = 4$ vardır ve çizge tam değildir, bu yüzden Brooks teoremi ile $\chi \le 4$ olur.
:::

::: answer chk:vcol-chromatic-polynomial
1. Her ağaçta olduğu gibi $P(K_{1,3}, k) = k (k - 1)^3$. $K_4 - e$ çizgesinde, derecesi 3 olan iki köşe $k (k - 1)$ boyama alır ve diğer köşelerin her biri için $k - 2$ seçenek vardır, bu yüzden $P = k (k - 1)(k - 2)^2$ olur.
2. Hayır. $n = 4$, $m = 3$ ve $c_1 = 0$ olduğundan, @exr:vcol-components ile çizgenin en az iki bileşeni vardır. O zaman çizge bir üçgen ve bir köşedir ve polinomu $k^4 - 3k^3 + 2k^2$ olur.
3. $P(C_4, -1) = 14$: 16 yönlendirmenin, yönlü döngü olan ikisi dışındaki hepsi.
:::

::: answer chk:vcol-perfect
1. $W_5$ çizgesinin dış döngüsü üretilmiş bir $C_5$'tir, bu yüzden $W_5$ mükemmel değildir. $W_6$ mükemmeldir: merkezsiz bir üretilmiş alt çizge iki parçalıdır ve merkezli olan, merkezin iki parçalı bir $H'$ çizgesine bağlanmasıdır ve $\chi = \omega(H') + 1 = \omega$ olur.
2. Yapraklar, çünkü bir köşenin iki komşusu hiçbir zaman komşu değildir. Bir genişlik öncelikli arama sıralamasının tersi, bir mükemmel eleme sıralamasıdır.
3. $uv$ ve $vw$ ayrıt ise ve $v$ simpleksel ise $uw$ da ayrıttır. Bu yüzden bir bileşenin hiçbir iki köşesi arasındaki uzaklık 2 olamaz ve her bileşen tamdır.
:::

## Alıştırmalar

::: solution exr:vcol-degeneracy-small
Oktahedron 4-düzenlidir: dejenerelik değeri 4, $\operatorname{col} = 5$ ve karşılıklı köşe çiftleri renk sınıfları olarak alınınca $\chi = 3$ olur. Izgaranın bir alt çizgesinde en soldaki sütunun en üstteki köşesinin en çok iki komşusu vardır ve ızgarada bir 4-döngü bulunur: dejenerelik değeri 2, $\operatorname{col} = 3$, $\chi = 2$. @ex:vcol-degeneracy-values ile $K_{3,5}$ için dejenerelik değeri 3, $\operatorname{col} = 4$ ve $\chi = 2$ olur.
:::

::: solution exr:vcol-mycielski-path
$M(P_3)$ çizgesinin $2 \cdot 3 + 1 = 7$ köşesi ve $3 \cdot 2 + 3 = 9$ ayrıtı vardır: $v_1 v_2$, $v_2 v_3$, $u_1 v_2$, $u_2 v_1$, $u_2 v_3$, $u_3 v_2$ ve $u_1 w$, $u_2 w$, $u_3 w$. @thm:vcol-mycielski ile $\chi = 3$ ve $\omega = 2$ olur. $w u_1 v_2 v_1 u_2 w$ döngüsünün uzunluğu 5'tir.
:::

::: solution exr:vcol-poly-small
$K_4 - e$ çizgesinde $f$, derecesi 3 olan iki köşeyi birleştiren ayrıt olsun. O zaman $(K_4 - e) - f = C_4$ olur ve $(K_4 - e)/f$, 3 köşeli bir yoldur, bu yüzden
$$ P(K_4 - e, k) = k (k - 1)(k^2 - 3k + 3) - k (k - 1)^2 = k (k - 1)(k - 2)^2 . $$
Papyon çizgesinde $f$, ortak köşeyi içermeyen bir ayrıt olsun. O zaman $P = k (k - 1)^3 (k - 2) - k (k - 1)^2 (k - 2) = k (k - 1)^2 (k - 2)^2$ olur.
:::

::: solution exr:vcol-petersen-girth
1. İkişer ikişer ayrık üç ikili 6 eleman ister. Bir $A B C D$ 4-döngüsünde, $B \ne D$ ikilileri ikisi de en az 3 elemanlı $A \cup C$ kümesinden kaçınır, bu yüzden 2 elemanlı bir kümede yer alırlar ve bu bir çelişkidir. $\{1,2\}, \{3,4\}, \{5,1\}, \{2,3\}, \{4,5\}$ döngüsünün uzunluğu 5'tir.
2. Bir köşe, onun 3 komşusu ve onların 6 başka komşusu ikişer ikişer farklıdır, çünkü bir çakışma, uzunluğu en çok 4 olan bir döngü kapatırdı.
:::

::: solution exr:vcol-edges-bound
$d = \max_H \delta(H)$ olsun ve $H$ bunu sağlasın. O zaman $H$'nin derecesi en az $d$ olan en az $d + 1$ köşesi vardır, bu yüzden $m \ge d (d + 1)/2$ olur. $x = d + 1 \ge \chi(G)$ ile bu, $x (x - 1)/2 \le m$ biçimine gelir ve $x \le \frac{1}{2} + \sqrt{2m + \frac{1}{4}}$ elde edilir. $K_n$ için sağ taraf $\frac{1}{2} + (n - \frac{1}{2}) = n = \chi$ olur. Eşitlik için $\chi = d + 1$ ve $m = d(d + 1)/2$ gerekir, bu yüzden $G$, $K_{d+1}$ ile yalıtılmış köşelerin birleşimidir.
:::

::: solution exr:vcol-critical-connected
1. Ayrık bir birleşimin kromatik sayısı, parçalarının kromatik sayılarının en büyüğüdür, bu yüzden bir parça $\chi = k$ olan bir öz alt çizge olurdu.
2. İkisi de öz alt çizgedir, bu yüzden $\chi \le k - 1$ olur. $v$ için ya da $e$'nin bir ucu için yeni bir renk, bir boyamayı $G$'ye genişletir, bu yüzden $\chi \ge k - 1$ olur.
3. Çizge bağlantılıdır ve derecesi $k - 1 \ge 3$ olduğundan uzunluğu tek sayı olan bir döngü değildir. Tam olmasaydı Brooks teoremi $\chi \le k - 1$ verirdi. Demek ki $K_k$'dir.
:::

::: solution exr:vcol-wheel-polynomial
Merkez $k$ renkten birini alır. Dış döngü onu kullanmamalıdır ve $k - 1$ renkle boyanan bir döngüdür, bu yüzden @eq:vcol-cycle-polynomial ile $(k - 2)^n + (-1)^n (k - 2)$ boyaması vardır. $k = 3$ için değer $3 (1 + (-1)^n)$ olur. Böylece çift $n$ için $\chi(W_n) = 3$ ve tek $n$ için $\chi(W_n) = 4$ olur. Örneğin $P(W_5, 4) = 120$ ve $P(W_6, 3) = 6$.
:::

::: solution exr:vcol-components
1. Parçalar birbirinden bağımsız boyanır.
2. Bir ağaç için $c_1 = (-1)^{n-1}$ olur. Aksi hâlde bir döngü üzerinde bir $e$ alın. O zaman $G - e$ ve $G/e$ bağlantılıdır, sırasıyla $n$ ve $n - 1$ köşelidir ve tümevarımla $(-1)^{n-1} c_1(G) = (-1)^{n-1} c_1(G - e) + (-1)^{n-2} c_1(G/e) > 0$ olur.
3. Bir çarpımın en düşük terimi, en düşük terimlerin çarpımıdır ve her bileşen $c_1 k$ katkısı yapar.
:::

::: solution exr:vcol-critical-small
1. Program iki çizge için de $\chi = 4$ bildirir ve her ayrıt çıkarıldıktan sonra $\chi = 3$ bildirir. $W_5$'in 10 ayrıtı, iğ çizgesinin 11 ayrıtı vardır.
2. İki çizgede de yalıtılmış köşe yoktur. Tüm ayrıtları içeren bir öz alt çizge tüm köşeleri de içerir, yani çizgenin kendisidir. Diğer her öz alt çizge bir $e$ ayrıtı için $G - e$ içinde yer alır ve $\chi(G - e) = 3$ olur.
3. @exr:vcol-wheel-polynomial ile dış döngüsünün uzunluğu çift sayı olan bir tekerlek için $\chi = 3$ olur.
:::

::: solution exr:vcol-zykov
Yeni bir köşenin komşuları farklı $H_i$ çizgelerinde yer alır, bu yüzden ikişer ikişer komşu değildir. Üçgensiz $H_i$ çizgeleriyle bu, $G$'nin üçgeni olmadığını gösterir. $H_i$'yi $1, \dots, i$ renkleriyle, yeni köşeleri $k + 1$ ile boyayın.

$c$'nin $G$'yi $k$ renkle boyadığını varsayın. $H_i$ en az $i$ renk kullanır, bu yüzden farklı renkli $x_1, \dots, x_{i-1}$ verildiğinde, bir $x_i \in H_i$ köşesinin rengi onlarda yoktur. O zaman $x_1, \dots, x_k$ tüm $k$ rengi kullanır ve ortak yeni komşularına renk kalmaz.
:::

::: solution exr:vcol-hajos-critical
@prop:vcol-hajos-join ile $\chi(G) \ge k$ olur. $G_i - x_i y_i$ çizgesinin $k - 1$ renkli bir boyaması $x_i$ ve $y_i$ köşelerine aynı rengi verir. Renkleri $x$ köşesinde uyumlu yapın ve $y_2$'ye yeni bir renk verin: böylece $\chi(G) = k$ olur.

$f$ bir ayrıt olsun. $f = y_1 y_2$ ise $k - 1$ renkli iki boyama birbirine uyar. $f$, $G_1$'den geliyorsa $G_1 - f$ çizgesini $k - 1$ renkle, $x$ ve $y_1$ farklı olacak biçimde boyayın ve $G_2 - x_2 y_2$ çizgesini $x$ ve $y_2$ aynı olacak biçimde boyayın. Böylece $\chi(G - f) \le k - 1$ olur. $\delta(G_i) \ge 2$ olduğundan $G$'nin hiçbir köşesi yalıtılmış değildir, bu yüzden ayrıtlar @exr:vcol-critical-small alıştırmasındaki gibi yeter.
:::

::: solution exr:vcol-chordal-polynomial
1. $v_n, \dots, v_1$ köşelerini sırayla boyayın. $v_i$'nin boyanmış komşuları sonraki $d_i$ komşusudur, bunlar bir klik oluşturur ve $d_i$ farklı renge sahiptir. Böylece $v_i$'nin $k - d_i$ seçeneği vardır.
2. $d_i$ değerleri $0, 1, 1, 2, 2, 2, 2, 3$'tür, bu yüzden program da doğruladığı gibi $P(G, k) = k (k - 1)^2 (k - 2)^4 (k - 3)$ olur.
3. $P(C_4, k) = k (k - 1)(k^2 - 3k + 3)$ polinomunun gerçek olmayan kökleri vardır.
:::

::: solution exr:vcol-interval-chordal
1. $J = [a', b']$, $I = [a, b]$ ile kesişiyorsa ve $b \le b'$ ise $J$, $b$'yi içerir. Bu yüzden $I$'nın komşuları bir klik oluşturur. Aralık çizgelerinin üretilmiş alt çizgeleri de aralık çizgeleridir, bu yüzden bu bir mükemmel eleme sıralaması verir.
2. Bir ağaç kirişlidir. $c$ merkez, $m_1, m_2, m_3$ orta köşeler ve $\ell_2$, $m_2$'deki yaprak olsun. $m_i$ aralıkları ayrıktır; $m_2$ diğer ikisinin arasında yer alsın. $c$'nin aralığı $m_1$ ve $m_3$'ün aralıklarıyla kesişir, bu yüzden $m_2$'ninkini içerir. O zaman $\ell_2$, $c$ ile kesişir ve bu yanlıştır.
:::

::: solution exr:vcol-brooks-paper
$H$, $G$'nin bir bileşeni olsun. $\Delta(H) < \Delta$ ise açgözlü boyama $H$'yi en çok $\Delta$ renkle boyar. $\Delta(H) = \Delta \ge 3$ ise $H$, uzunluğu tek sayı olan bir döngü değildir ve tam da değildir, çünkü derecesi $\Delta$ olan bir tam çizge $K_{\Delta+1}$'dir. @thm:vcol-brooks ile $\chi(H) \le \Delta$ olur. Bileşenler renkleri paylaşabilir. $\Delta = 2$ için $C_5$ döngüsü $K_3$ içermez ve $\chi = 3$ olur.
:::

::: solution exr:vcol-lovasz-paper
1. $G - y - z$ çizgesinin $x$ dışındaki her $v$ köşesinin, sonraki komşusu olarak ebeveyni vardır, bu yüzden ondan önce en çok $\Delta - 1$ komşusu boyanmıştır. Kök $x$ en son gelir ve $y$, $z$ bir rengi paylaşır.
2. Herhangi bir $r$ köşesinden arama yapın. $x$ üzerinden 2 uzaklıktaki bir $z$ köşesi $y = r$ verir. Aksi hâlde $r$ tüm köşelere komşudur ve derecesi $n - 1$'den küçük bir $y$ köşesinin komşu olmayan bir $z$ köşesi vardır; $x = r$ alın. İkinci bir arama $T$'yi kurar.
:::

::: solution exr:vcol-mycielski-critical
@thm:vcol-mycielski ile $\chi(M(G)) = k + 1$ olur. $M(G)$'nin yalıtılmış köşesi olmadığından, her $f$ ayrıtı için $M(G) - f$ çizgesini $k$ renkle boyamak yeter. Aşağıdaki her durumda $c$, $G$'nin bir alt çizgesini $1, \dots, k - 1$ renkleriyle boyar.

*$u_i w$ ayrıtı.* $c$, $G - v_i$ çizgesini boyasın. $j \ne i$ için $v_j$ ve $u_j$ köşelerine $c(v_j)$ rengini verin, $v_i$, $u_i$ ve $w$ köşelerine $k$ rengini verin. Bu üçü $M(G) - f$ içinde ikişer ikişer komşu değildir.

*$v_i v_j$ ayrıtı.* $c$, $G - f$ çizgesini boyasın, yani $c(v_i) = c(v_j) = a$ olsun. $v_l$ köşesine $c(v_l)$ rengini verin. $c(v_l) = a$ ise $u_l$ köşesine $k$ rengini, aksi hâlde $c(v_l)$ rengini verin ve $w$ köşesine $a$ rengini verin.

*$u_i v_j$ ayrıtı.* $c$, $G - v_i v_j$ çizgesini boyasın. $v_i$ köşesine $k$ rengini, diğer $v_l$ köşelerine $c(v_l)$ rengini, her $u_l$ köşesine $c(v_l)$ rengini ve $w$ köşesine $k$ rengini verin. $M(G) - f$ çizgesinin bir $u_l v_m$ ayrıtında ya $m = i$ olur ya da ayrıt $G - v_i v_j$ çizgesinin bir $v_l v_m$ ayrıtından gelir.

Program, Grötzsch çizgesinin 20 ayrıtından herhangi biri çıkarıldıktan sonra $\chi = 3$ olduğunu doğrular.
:::

::: solution exr:vcol-erdos-independence
$1 - \theta < 2/3 + \varepsilon$ olacak biçimde $\theta < 1/3$ sabitleyin. İspatı $g = 3$ ve $n = 2N$ ile uygulayın. Büyük $N$ için bu, $N$'den çok köşeli ve şu koşulu sağlayan üçgensiz bir $G'$ çizgesi verir:
$$ \alpha(G') < a \le 3 (2N)^{1 - \theta} \ln (2N) + 1 . $$
Köşelerinden $N$ tanesini alın. Üretilmiş alt çizge üçgensizdir ve bağımsızlık sayısı en çok $\alpha(G')$'dür. $1 - \theta < 2/3 + \varepsilon$ olduğundan sınır, büyük $N$ için $N^{2/3 + \varepsilon}$'den küçüktür.
:::

::: solution exr:vcol-dirac-small
$\chi(G) = n - 1$ ise $\overline{G}$'nin bir ayrıtı vardır. $\overline{G}$'nin ayrık iki $ab, cd$ ayrıtı $\{a, b\}$ ve $\{c, d\}$ renk sınıflarını verirdi ve bir üçgen, büyüklüğü 3 olan bir sınıf verirdi. Her iki durumda da $\chi \le n - 2$ olur. Demek ki $\overline{G}$'nin ayrıtları ikişer ikişer kesişir ve üçgen oluşturmaz: merkezi $x$ olan bir yıldız oluştururlar.

$G$, $k + 1$ köşeli $k$-kritik bir çizge olsun. O zaman $\overline{G} - x$ çizgesinin ayrıtı yoktur, bu yüzden $G - x = K_k$, $\chi = k$ olan bir öz alt çizgedir ve bu bir çelişkidir. $W_5$ tekerleği 6 köşeli 4-kritik bir çizgedir.
:::
