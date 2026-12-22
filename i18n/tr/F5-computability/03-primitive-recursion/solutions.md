---
title: Çözümler
source: content/F5-computability/03-primitive-recursion/solutions.md
source_hash: "b87e470c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:prec-initial
1. $(x, y, z) \mapsto y$ fonksiyonu $\operatorname{proj}^3_2$'dir. İki argümanlı $2$ sabiti $\operatorname{succ} \circ \operatorname{succ} \circ \operatorname{zero} \circ \operatorname{proj}^2_1$'dir.
2. $h(5, 7) = \operatorname{succ}(\operatorname{succ}(7)) = 9$.
3. Başlangıç fonksiyonlarının her bileşkesi bir $c$ sabitidir ya da $x_i + c$ biçimindedir. $x + y$ bunların hiçbiri değildir: sabit değildir, $x + y = x_1 + c$ eşitliği $y = c + 1$ için, $x + y = x_2 + c$ eşitliği $x = c + 1$ için bozulur.
:::

::: answer chk:prec-recursion
1. $\operatorname{pow} = \operatorname{Rec}(\operatorname{succ} \circ \operatorname{zero}, \operatorname{mult} \circ (\operatorname{proj}^3_3, \operatorname{proj}^3_1))$.
2. $h(x, 0) = x$ ve $h(x, y + 1) = h(x, y)^2$ olduğundan $h(2, \cdot) = 2, 4, 16, 256$ ve $h(x, y) = x^{2^y}$ olur.
3. $3y + 2$ çağrı: $\operatorname{add}(5, 4)$ için $14$, $\operatorname{add}(4, 5)$ için $17$. Çağrı sayısı yalnızca ikinci argümana bağlıdır.
:::

::: answer chk:prec-predicates
1. $\mu y \le 10 \, [\, y^2 > 30 \,] = 6$, çünkü $5^2 = 25 \le 30 < 36$. Sınır $4$ olursa hiçbir $y$ koşulu sağlamaz ve değer $4 + 1 = 5$ olur.
2. $w = 0, 1, 2, 3$ için çarpımlar $1$, $1 \cdot 1 = 1$, $1 \cdot 1 \cdot 0 = 0$ ve $0$'dır, bu yüzden toplam $2$'dir.
3. $7 = T(3) + 1$ olduğundan $m + n = 3$ ve $n = 1$ olur: $\pi_1(7) = 2$ ve $\pi_2(7) = 1$. Sonra $\operatorname{code}(1, 0) = \operatorname{cons}(1, \operatorname{cons}(0, 0)) = \operatorname{cons}(1, 1) = 1 + \pi(1, 1) = 1 + T(2) + 1 = 5$ ve $\operatorname{lh}(5) = 2$ olur, çünkü $\operatorname{tl}(5) = 1$, $\operatorname{tl}(1) = 0$.
:::

::: answer chk:prec-loop
1. Program $2x$ hesaplar: $R_0$, $x$ ile başlar ve döngü ona $x$ kez $1$ ekler. Gövdede $R_1 \leftarrow R_1 + 1$ olsa da yine $2x$ hesaplar, çünkü döngü $R_1$'i yalnızca başlarken, bir kez okur.
2. $R_0 \leftarrow 0$; $R_2 \leftarrow 0$; $\mathrm{LOOP}\ R_1\ \mathrm{DO}\ R_0 \leftarrow R_2;\ R_2 \leftarrow R_2 + 1\ \mathrm{END}$. $i$. turdan sonra $R_2 = i$ ve $R_0 = i - 1$ olur. Bu yüzden program $x \ge 1$ için $R_0 = x - 1$ ile, $x = 0$ için $R_0 = 0$ ile biter.
3. Dış döngüden önceki komutlar $4$ tanedir ve $y$. turda $4 + y(1 + (y - 1)!)$ komut sayılır. Yani FactL, $0$ üzerinde $4$, $1$ üzerinde $4 + 6 = 10$, $2$ üzerinde $10 + 8 = 18$ komut yürütür.
:::

::: answer chk:prec-course-of-values
1. $\overline{h}(3) = \operatorname{code}(F_2, F_1, F_0) = \operatorname{code}(1, 1, 0) = \operatorname{cons}(1, \operatorname{cons}(1, \operatorname{cons}(0, 0)))$.
2. $y = 0$ ise $g(y, z) = 1$, $y \ge 1$ ise $g(y, z) = \sum_{1 \le i \le y} \operatorname{entry}(z, i)$. Değerler $1, 1, 2, 4, 8$ olur, yani $h(4) = 8$.
3. $\overline{h}(x, y)$ geçmişinin uzunluğu $y$'dir, bu yüzden $1$'den $y$'ye kadar olan elemanlar $h(x, y - 1)$'den $h(x, 0)$'a kadar olan değerlerdir. $i > y$ için $\operatorname{entry}$, @prop:prec-coding içindeki tanımı gereği $0$'dır.
:::

::: answer chk:prec-ackermann
1. $A(1, 2) = A(0, A(1, 1)) = A(1, 1) + 1$, $A(1, 1) = A(1, 0) + 1$ ve $A(1, 0) = A(0, 1) = 2$, yani $A(1, 2) = 4 = 2 + 2$. Ayrıca $A(2, 0) = A(1, 1) = 3$, $A(2, 1) = A(1, 3) = 5$, $A(2, 2) = A(1, 5) = 7 = 2 \cdot 2 + 3$.
2. Yığınlar şöyledir: $1, 2$; $0, 1, 1$; $0, 0, 1, 0$; $0, 0, 0, 1$; $0, 0, 2$; $0, 3$; ve $4$. Çalışma $6$ adım sürer ve bu $N(1, 2) = 2 \cdot 2 + 2$'dir.
3. $\operatorname{proj}^1_1$ için sınır $0$'dır. $\operatorname{succ}$ için $1$, $\operatorname{proj}^3_3$ için $0$ olduğundan bileşke için $K + 2 = 3$ olur. Özyineleme için $M = 3$ ve $K = \max(4, 2) = 4$ olur, dolayısıyla ispat $6$ sınırını verir. $2$ sınırı da doğrudur: $t = \max(x, y)$ ile $x + y \le 2t < 2t + 3 = A(2, t)$. $1$ sınırı doğru değildir: $A(1, 2) = 4 = 2 + 2$.
:::

::: answer chk:prec-diagonal
1. $\operatorname{cons}(1, 0) = 1 + \pi(1, 0) = 1 + T(1) = 2$. $\operatorname{cons}(1, 2) = 1 + T(3) + 2 = 9$. $\operatorname{cons}(2, 9) = 1 + T(11) + 9 = 1 + 66 + 9 = 76$.
2. $f_7(7) = \operatorname{proj}^1_1(\operatorname{zero}(7)) = 0$, yani $d(7) = 1$.
3. Bu yöntem yalnızca ilkel özyinelemeli fonksiyonların $f_0, f_1, \dots$ listesine karşı köşegenleştirir ve $d$'nin bunların her birinden farklı olduğunu gösterir. Bir fonksiyonun hesaplanabilir her tam fonksiyondan farklı olduğunu göstermek için hepsinin hesaplanabilir bir listesi gerekirdi. @sec:prec-diagonal kısmındaki 1. madde böyle bir listenin olmadığını gösterir. Ayrıca $A(n, n)$ kendisi tam ve hesaplanabilirdir, bu yüzden kendisinden farklı olamaz.
:::

## Alıştırmalar

::: solution exr:prec-pred
1. Başlangıç fonksiyonlarının bir bileşkesi, @sec:prec-initial içinde gösterildiği gibi, bir sabit ya da $x_1 + c$'dir. $\operatorname{pred}$ sabit değildir, çünkü $\operatorname{pred}(0) = 0 \ne 1 = \operatorname{pred}(2)$. $x_1 + c$ da değildir, çünkü $\operatorname{pred}(0) = \operatorname{pred}(1)$.
2. $h(0) = 0$, $h(1) = \operatorname{proj}^2_1(0, 0) = 0$, $h(2) = \operatorname{proj}^2_1(1, 0) = 1$ ve $h(3) = \operatorname{proj}^2_1(2, 1) = 2$. Hesap, özyineleme için bir çağrı ve üç adımın her biri için bir çağrı yapar, toplam $4$.
:::

::: solution exr:prec-ackermann-hand
$A(1, 0) = A(0, 1) = 2$, $A(1, 1) = A(0, A(1, 0)) = 3$, $A(1, 2) = A(0, A(1, 1)) = 4$ ve $A(1, 3) = A(0, A(1, 2)) = 5 = 3 + 2$. Sonra $A(2, 0) = A(1, 1) = 3$, $A(2, 1) = A(1, A(2, 0)) = A(1, 3) = 5$ ve $A(2, 2) = A(1, A(2, 1)) = A(1, 5)$. Önceki gibi açarsak $A(1, 5) = 7 = 2 \cdot 2 + 3$ olur.
:::

::: solution exr:prec-loop-monus
$\operatorname{sg}$ için: $R_0 \leftarrow 0$; $\mathrm{LOOP}\ R_1\ \mathrm{DO}\ R_0 \leftarrow 0;\ R_0 \leftarrow R_0 + 1\ \mathrm{END}$. $x \mathbin{\dot -} y$ için, @chk:prec-loop içindeki $\operatorname{pred}$ programını $R_2$ üzerindeki bir döngünün içine koyun ve her turda temizlediği yeni yazmaçlar kullanın:
$$ R_0 \leftarrow R_1;\ \mathrm{LOOP}\ R_2\ \mathrm{DO}\ R_3 \leftarrow 0;\ R_4 \leftarrow 0;\ \mathrm{LOOP}\ R_0\ \mathrm{DO}\ R_3 \leftarrow R_4;\ R_4 \leftarrow R_4 + 1\ \mathrm{END};\ R_0 \leftarrow R_3\ \mathrm{END}. $$
$5, 2$ üzerinde $R_0$ sırasıyla $5, 4, 3$ olur ve sonuç $3$'tür. $2, 5$ üzerinde $2, 1, 0, 0, 0, 0$ olur ve sonuç $0$'dır.
:::

::: solution exr:prec-divides
Niceleyiciyle: $x \mid y$ ancak ve ancak $\exists q \le y \, [\, q \cdot x = y \,]$ ise geçerlidir. $x \ge 1$, $y$'yi bölüyorsa $q = y / x$ sayısı en çok $y$'dir, bu yüzden sınır bir şey kaybettirmez. $x = 0$ için formül $y = 0$ der. @thm:prec-closure teoreminin 2. ve 3. maddeleri gereğince yüklem ilkel özyinelemelidir.

Kalanla: $\chi(x, y) = \overline{\operatorname{sg}}(\operatorname{rem}(y, x))$. $x \ge 1$ için ancak ve ancak $x \mid y$ ise $\operatorname{rem}(y, x) = 0$ olur. $x = 0$ için @sec:prec-predicates içindeki formüller $\operatorname{rem}(y, 0) = y \mathbin{\dot -} 0 = y$ verir ve bu, ancak ve ancak $y = 0$ ise $0$'dır. Yani iki yol bütün $x$ ve $y$ için uyuşur.
:::

::: solution exr:prec-prime-bound
1. $N = p_0 \cdots p_n + 1 \ge 2$ sayısının bir asal çarpanı $q$ vardır. $N$'nin her $p_i$'ye bölümünden kalan $1$'dir, bu yüzden $q$ bunların hiçbiri değildir ve $q > p_n$ olur. Yani $p_{n + 1} \le q \le N$. Şimdi $p_0 = 2 = 2^{2^0}$ ve her $i \le n$ için $p_i \le 2^{2^i}$ ise
$$ p_{n + 1} \le 2^{2^0 + 2^1 + \cdots + 2^n} + 1 = 2^{2^{n + 1} - 1} + 1 \le 2^{2^{n + 1}}. $$
2. $p_n$, altında tam $n$ tane asal bulunan tek $y$ asalıdır ve $p_n \le 2^{2^n}$. Bu yüzden şu olur:
$$ p_n = \mu y \le 2^{2^n} \, \Bigl[\, y \text{ asal} \wedge \sum_{z < y} \chi_{\mathrm{prime}}(z) = n \,\Bigr], $$
bu, @thm:prec-closure ile kurulan bir yüklemin, ilkel özyinelemeli $n \mapsto 2^{2^n}$ sınırıyla yapılan sınırlı minimizasyonudur.
:::

::: solution exr:prec-row-three
$n$ üzerinden tümevarımla. $A(3, 0) = A(2, 1) = 5 = 2^3 - 3$. $A(3, n) = 2^{n + 3} - 3$ ise $A(3, n + 1) = A(2, A(3, n)) = 2(2^{n + 3} - 3) + 3 = 2^{n + 4} - 3$.
:::

::: solution exr:prec-ackermann-rows
1. $n$ üzerinden tümevarımla. $A(4, 0) = A(3, 1) = 2^4 - 3 = 13$ ve $2 \uparrow\uparrow 3 = 2^{2^2} = 16$. $A(4, n) = 2 \uparrow\uparrow (n + 3) - 3$ ise @exr:prec-row-three gereğince şu olur:
$$ A(4, n + 1) = A(3, A(4, n)) = 2^{A(4, n) + 3} - 3 = 2^{2 \uparrow\uparrow (n + 3)} - 3 = 2 \uparrow\uparrow (n + 4) - 3. $$
2. $A(4, 2) = 2^{65\,536} - 3$. $65\,536 \log_{10} 2 \approx 19\,728.3$ olduğundan $2^{65\,536}$ yaklaşık $2.0 \cdot 10^{19\,728}$'dir ve $3$ çıkarmak basamak sayısını değiştirmez: $19\,729$.
:::

::: solution exr:prec-fibonacci
$y \le 1$ için $g(y, z) = y$, $y \ge 2$ için $g(y, z) = \operatorname{entry}(z, 1) + \operatorname{entry}(z, 2)$, yani durumlarla bir tanım. Sonra $\overline{F}(4)$, $(F_3, F_2, F_1, F_0) = (2, 1, 1, 0)$ dizisinin kodudur. Geçmiş, önceki bütün değerleri bir adımdan ötekine taşır, $a, b$ ikilisi ise yalnızca son ikisini. İkisi de ilkel özyinelemelidir ve ikili daha ucuzdur: kodları küçük kalır, geçmiş ise her adımla büyür.
:::

::: solution exr:prec-rows-pr
1. $0$. satır $\operatorname{succ}$'tır. $A_m$ satırının bir $t_m$ terimi varsa $m + 1$. satır $t_{m + 1} = \operatorname{Rec}(A(m, 1), t_m \circ \operatorname{proj}^2_2)$'dir: sabit bir sayı olan $A(m + 1, 0) = A(m, 1)$ ile başlar ve adımı $h(n + 1) = A_m(h(n))$'dir, bu da @eq:prec-ackermann eşitliğidir.
2. Her satırın kendi terimi vardır ve $t_{m + 1}$, $t_m$'yi içerir, bu yüzden terimler $m$ ile büyür. İki argümanlı ilkel özyinelemeli bir fonksiyon, $m$'nin terimin bir parçası değil bir argüman olduğu tek bir terimle verilmelidir. @thm:prec-ackermann-not-pr, tek bir terimin hiçbir zaman yetmediğini gösterir.
:::

::: solution exr:prec-ackermann-steps
$N(1, 0) = 1 + N(0, 1) = 2$ ve $N(1, n + 1) = 1 + N(1, n) + N(0, A(1, n)) = N(1, n) + 2$, yani $N(1, n) = 2n + 2$. Sonra $N(2, 0) = 1 + N(1, 1) = 5$ ve
$$ N(2, n + 1) = 1 + N(2, n) + N(1, 2n + 3) = N(2, n) + 4n + 9. $$
$2n^2 + 7n + 5$ formülü $n = 0$ için $5$'tir ve $n$'den $n + 1$'e $2(2n + 1) + 7 = 4n + 9$ kadar artar. $n \le 5$ için $5, 14, 27, 44, 65, 90$ değerleri tablodakilerdir.
:::

::: solution exr:prec-diagonal-max
1. $D(x)$'i hesaplamak için, @thm:prec-diagonal ispatındaki gibi $f_0, \dots, f_x$ fonksiyonlarının kodlarını bulun, her birini $x$'te hesaplayın ve en büyük değerin $1$ fazlasını alın. Tek argümanlı her ilkel özyinelemeli $f$ bir $f_e$'dir ve $x \ge e$ için maksimum $f_e(x)$'i içerir, bu yüzden $D(x) > f(x)$.
2. $D = f_e$ ise 1. madde gereğince $D(e) > f_e(e) = D(e)$ olur ve bu yanlıştır. Akıl yürütme köşegen yöntemine dayanır ama sonucu, @thm:prec-ackermann-dominates içindeki gibi, büyümeyle ilgilidir: $D$, $n \mapsto A(n, n)$ gibi, sonunda her ilkel özyinelemeli fonksiyonu aşar.
:::

::: solution exr:prec-loop-depth-one
Derinliği en çok $1$ olan her $P$ programı için şu özelliği taşıyan bir $c_P \ge 1$ sabiti olduğunu gösteriyoruz. Başlangıçta her yazmaç en çok $B \ge 1$ ise bitişte her yazmaç en çok $c_P B$'dir. $R_i \leftarrow 0$ ve $R_i \leftarrow R_j$ için $c = 1$. $R_i \leftarrow R_i + 1$ için $B + 1 \le 2B$, yani $c = 2$. Bir komut listesi için sabitleri çarpın. $Q$'nun derinliği $0$ ve komut sayısı $q$ olmak üzere bir $\mathrm{LOOP}\ R_i\ \mathrm{DO}\ Q\ \mathrm{END}$ döngüsü için: bir tur en büyük yazmacı en çok $q$ artırır, çünkü yalnızca artırmalar yükseltir ve bir kopyalama onu aşmaz. Döngü en çok $B$ tur yapar, bu yüzden sonunda her yazmaç en çok $B + qB$'dir ve $c = 1 + q$.

Başlangıçta yazmaçlar $x_1, \dots, x_k$ ve sıfırları tutar, hepsi en çok $B = \max x + 1$'dir. Yani $f(x) \le c_P (\max x + 1)$. Derinliği $1$ olan bir program $x \cdot y$'yi hesaplasaydı her $n$ için $n^2 \le c_P (n + 1)$ olurdu. Bu $n = c_P + 1$ için bozulur, çünkü orada $n^2 = c_P n + n > c_P n + c_P$.
:::

::: solution exr:prec-loop-while
1. $T$ ve $U$ yeni yazmaçlarıyla, $R_i \leftarrow R_i \mathbin{\dot -} 1$ komutu $T \leftarrow 0;\ U \leftarrow 0;\ \mathrm{LOOP}\ R_i\ \mathrm{DO}\ T \leftarrow U;\ U \leftarrow U + 1\ \mathrm{END};\ R_i \leftarrow T$ olur ve $\mathrm{IF}\ R_i = 0\ \mathrm{THEN}\ Q\ \mathrm{END}$ komutu $T \leftarrow 0;\ T \leftarrow T + 1;\ \mathrm{LOOP}\ R_i\ \mathrm{DO}\ T \leftarrow 0\ \mathrm{END};\ \mathrm{LOOP}\ T\ \mathrm{DO}\ Q\ \mathrm{END}$ olur. Son döngü, $R_i = 0$ ise $Q$'yu bir kez çalıştırır, değilse hiç çalıştırmaz. Her çeviri önce yeni yazmaçlarını temizler, bu yüzden döngülerin içinde de çalışır. Her yeni komutu değiştirmek aynı fonksiyon için bir LOOP programı verir.
2. @alg:prec-ackermann içindeki yığını bir $Z$ yazmacında, en üstteki ilk olmak üzere bir kod olarak tutun. Kodlar üzerindeki adım, @exr:prec-ackermann-graph içindeki gibi, $\operatorname{hd}(\operatorname{tl}(z)) = 0$ ve $\operatorname{hd}(z) = 0$ durumlarına göre $\operatorname{cons}$ ile kurulan ilkel özyinelemeli bir $\operatorname{step}(z)$ fonksiyonudur, $\operatorname{sg}(\operatorname{lh}(z) \mathbin{\dot -} 1)$ de öyledir. @thm:prec-loop gereğince her birinin bir LOOP programı vardır ve oradaki ispattaki gibi bir alt program olarak çalışır. Program $Z \leftarrow \operatorname{code}(R_2, R_1)$ ve $F \leftarrow \operatorname{sg}(\operatorname{lh}(Z) \mathbin{\dot -} 1)$ atar, sonra $\mathrm{WHILE}\ F \ne 0\ \mathrm{DO}\ Z \leftarrow \operatorname{step}(Z);\ F \leftarrow \operatorname{sg}(\operatorname{lh}(Z) \mathbin{\dot -} 1)\ \mathrm{END}$ çalıştırır ve $R_0 \leftarrow \operatorname{hd}(Z)$ ile biter. @prop:prec-ackermann-computable gereğince $A(x_1, x_2)$ ile durur. $R_0 \leftarrow 0;\ R_0 \leftarrow R_0 + 1;\ \mathrm{WHILE}\ R_0 \ne 0\ \mathrm{DO}\ R_0 \leftarrow R_0 + 1\ \mathrm{END}$ programı hiç durmaz. Yani WHILE programları LOOP programlarından daha fazla fonksiyon hesaplar ve bazı çalışmaları sona ermez.
:::

::: solution exr:prec-ackermann-graph
1. Bir adım yalnızca en içteki $A(a_j, b)$ uygulamasını değiştirir. $a_j = 0$ ise onu $b + 1 = A(0, b)$ ile değiştirir. $a_j > 0$ ve $b = 0$ ise $A(a_j - 1, 1) = A(a_j, 0)$ ile, aksi hâlde $A(a_j - 1, A(a_j, b - 1)) = A(a_j, b)$ ile. Her biri @eq:prec-ackermann denklemlerinden biridir, bu yüzden değer değişmez. @prop:prec-ackermann-monotone önermesinin 1. maddesi gereğince $j$ uygulamanın her biri en az $1$ ekler, bu yüzden değer en az $b + j$'dir.
2. İlk $m, n$ yığınının değeri $A(m, n) = v$'dir ve sonraki her yığınınki de öyledir. Yani $b + j \le v$: yığında $j + 1 \le v + 1$ sayı vardır ve $b \le v$. En üsttekinin altındaki $a_i$ sayıları en çok $m$'dir, çünkü bir adım en üstün altına yalnızca $m' - 1$ ve $m'$ sayılarını koyar, burada $m'$ daha önce oradaydı. En üstün altında $j$ sayı bulunan bir yığın en çok $(m + 1)^j (v + 1)$ biçimde seçilebilir ve $\sum_{j \le v} (m + 1)^j (v + 1) \le (v + 1)^2 (m + 1)^v$. Çalışma durur, bu yüzden hiçbir yığın iki kez görünmez: tekrar eden bir yığın, ondan sonraki bütün çalışmayı tekrar ederdi. Yani çalışma $K(m, v)$'den az adım sürer.
3. $a_1, \dots, a_j, b$ yığınını $z = \operatorname{code}(b, a_j, \dots, a_1)$ olarak kodlayın. $b = \operatorname{hd}(z)$, $a = \operatorname{hd}(\operatorname{tl}(z))$ ve $r = \operatorname{tl}(\operatorname{tl}(z))$ ile $\operatorname{step}(z)$ şöyle olsun: $\operatorname{lh}(z) < 2$ ise $z$; aksi hâlde $a = 0$ ise $\operatorname{cons}(b + 1, r)$, $a > 0 = b$ ise $\operatorname{cons}(1, \operatorname{cons}(a - 1, r))$, $a, b > 0$ ise $\operatorname{cons}(b - 1, \operatorname{cons}(a, \operatorname{cons}(a - 1, r)))$. Bu, durumlarla bir tanımdır, bu yüzden ilkel özyinelemelidir; adımın $t$ kez uygulanması olan $\operatorname{run}(z, t)$ de $t$ üzerinde bir ilkel özyinelemeyle öyledir. Şimdi şu geçerlidir:
$$ A(m, n) = v \iff \operatorname{run}\bigl(\operatorname{code}(n, m), K(m, v)\bigr) = \operatorname{code}(v). $$
Sol taraf geçerliyse, 2. madde gereğince çalışma $K(m, v)$ adım içinde $v$ ile biter ve sonra öyle kalır. Sağ taraf geçerliyse çalışma $v$ ile bitmiştir, yani $A(m, n) = v$. Sağ taraf, $m, n, v$'nin ilkel özyinelemeli bir yüklemidir.
4. $\mu v \le b(m, n) \, [A(m, n) = v]$ araması, $b(m, n) \ge A(m, n)$ olan ilkel özyinelemeli bir sınır ister. Böyle bir sınırla $n \mapsto A(n, n)$ ilkel özyinelemeli olurdu ve bu @thm:prec-ackermann-not-pr ile çelişir. Yani hiçbir ilkel özyinelemeli fonksiyon $A$'yı sınırlamaz: grafik kolaydır, fonksiyon değildir.
:::

::: solution exr:prec-ackermann1928
1. Makale $\varphi(a, b, 0) = a + b$, $\varphi(a, 0, 1) = 0$, $\varphi(a, 0, 2) = 1$, $n \ge 3$ için $\varphi(a, 0, n) = a$ ve $\varphi(a, b + 1, n + 1) = \varphi(a, \varphi(a, b, n + 1), n)$ tanımlar. $1$. düzey, $0$'dan başlayarak önceki değere $a$ ekler, yani $\varphi(a, b, 1) = a \cdot b$. $2$. düzey, $1$'den başlayarak $a$ ile çarpar, yani $\varphi(a, b, 2) = a^b$. $3$. düzey, $a$'dan başlayarak $a$'yı önceki değerin kuvvetine yükseltir, yani $\varphi(a, b, 3)$, $b + 1$ tane $a$'dan oluşan bir kuleye eşittir.
2. Özetle, Ackermann bu bölümdeki özyinelemelerle kurulan her fonksiyonun, tanımı üzerinden tümevarımla, $\varphi$'nin sabit bir düzeyiyle sınırlandığını gösterir. $\varphi$ fonksiyonunun kendisi böyle sınırlanmaz, çünkü onun düzeyi bir argümandır. Bu, $A$'nın satırlarının yerine $\varphi$'nin düzeyleri konmuş hâliyle @thm:prec-ackermann-dominates planıdır.
:::

::: solution exr:prec-peter1935
1. Péter satırları $\varphi_m$ fonksiyonları olarak yazar ve $\varphi_0(n) = 2n + 1$ ile başlar; $\varphi_{m + 1}(0) = \varphi_m(1)$ ve $\varphi_{m + 1}(n + 1) = \varphi_m(\varphi_{m + 1}(n))$ [@peter1935, s. 56]. Robinson son iki denklemi korur, satırları iki argümanlı tek bir fonksiyon olarak yazar ve ilk satırı $A(0, n) = n + 1$ ile değiştirir [@robinson1948]. Bu seçimlerle her satır, @eq:prec-ackermann-iterate içindeki gibi, bir öncekinin $1$'den başlayan yinelemesidir. $1$. ve $2$. satırlar $n + 2$ ve $2n + 3$ çıkar ve @sec:prec-ackermann ispatları yalnızca üç denkleme ihtiyaç duyar.
2. Bir köşegen yöntemi, ilkel özyinelemeli fonksiyonların bir listesini ve $e$. fonksiyonu $x$'te hesaplamanın bir yolunu ister. @thm:prec-diagonal listeyi terimlerin kodlarından alır ve bir yığınlı programla hesaplar. Péter, 1936'daki hesaplanabilirlik tanımlarından önce yazdı, bu yüzden bir programa başvuramazdı. Köşegen fonksiyonunun, ilkel özyinelemeden daha genel türde bir özyinelemenin denklemleriyle verildiğini göstermesi gerekti. Fikir aynıdır: $e$. fonksiyonun $e$. değerini değiştirmek.
:::

::: solution exr:prec-compute
1. `TestAckermann` testi `AckStack`'i `Ack` ile, @eq:prec-ackermann-iterate satırlarıyla ve $m \le 3$, $n \le 6$ için `AckSteps` ile karşılaştırır; `TestStackTrace` ise $n \le 5$ için adımları ve yükseklikleri yazdırır. $m \ge 1$ için yükseklik $A(m, n)$'dir; $m = 0$ için yığın ilk iki sayısının ötesine hiç büyümez, bu yüzden yükseklik $2$'dir.
2. `-short` olmadan `TestAckermann`, `AckStack(4, 1, nil)` çalıştırır: $65\,533$ için $2\,862\,984\,010$ adım, en yüksek yığın $65\,533$ sayı. Test meşgul bir sunucuda yaklaşık bir dakika sürdü. Bir adım, çıkardıklarından büyük en çok bir sayı koyar, yani $n' + 1$'i; bu yüzden yığındaki en büyük sayı adım başına en çok $1$ büyür. $4$'ten başlar ve $A(4, 2) = 2^{65\,536} - 3$'te biter, dolayısıyla çalışma en az $2^{65\,536} - 7$ adım sürer ve bu, hiçbir bilgisayarın yapamayacağı kadar çoktur.
3. `TestCalls` testi, $\operatorname{mult}(3, 4) = 12$ için $58$ çağrıyı, küçük $x$ ve $y$ için $2 + y(3x + 5)$ sayısını ve $4! = 24$ için $178$ çağrıyı kontrol eder.
:::

::: solution exr:prec-lean
`exists_lt_ack_of_nat_primrec` şunu söyler: `f : ℕ → ℕ` için `Nat.Primrec f` ise `∃ m, ∀ n, f n < ack m n`. Bu, $k = 1$ için @thm:prec-ackermann-dominates teoremidir. Mathlib'in `Nat.Primrec` tanımı tek argümanlı fonksiyonlarla çalışır ve birkaç argümanı bir eşleme fonksiyonuyla kodlar, bu yüzden bir argüman yeter. `ack_three`, `ack 3 n = 2 ^ (n + 3) - 3` der; `norm_num` onunla yeniden yazar ve aritmetiği bitirir. (`ack_three` bir `simp` lemmasıdır, bu yüzden tek başına `simp` de hedefi kapatır.)

```lean
import Mathlib

example : ack 3 2 = 29 := by
  norm_num [ack_three]

#check @exists_lt_ack_of_nat_primrec
#check @not_primrec₂_ack
```
:::
