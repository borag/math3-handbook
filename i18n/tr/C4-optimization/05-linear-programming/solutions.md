---
title: Çözümler
source: content/C4-optimization/05-linear-programming/solutions.md
source_hash: "e61d4bc2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lpsx-programs
$x_1 - x_2$ ifadesini maksimize etmek, $-x_1 + x_2$ ifadesini minimize etmektir. $x_1 = u - v$ yazın ve $u, v \ge 0$ alın. Birinci kısıta bir aylak değişken $s_1$, ikinciye bir artık değişken $s_2$ ekleyin. $(u, v, x_2, s_1, s_2)$ değişkenleriyle,
$$ A = \begin{pmatrix} 1 & -1 & 1 & 1 & 0 \\ 1 & -1 & -1 & 0 & -1 \end{pmatrix} , \qquad b = \begin{pmatrix} 2 \\ -1 \end{pmatrix} , \qquad c = (-1, 1, 1, 0, 0) . $$
Birinci aşamanın istediği gibi $b \ge 0$ elde etmek için ikinci satır $-1$ ile çarpılabilir. Optimum $x = (2, 0)$ noktasıdır ve değeri $2$'dir.
:::

::: answer chk:lpsx-geometry
$x_1 = s_3 = 0$ iken üçüncü denklem $3x_2 = 6$ verir, yani $x_2 = 2$. Sonra $s_1 = 2 - 4 = -2$ ve $s_2 = 2 - 3 = -1$ olur. Bu temel çözüm olurlu değildir. Üçüncü doğrunun $x_1 = 0$ eksenini kestiği $(0, 2)$ noktasıdır ve birinci gereksinimi $2$, ikincisini $1$ birim eksik bırakır.
:::

::: answer chk:lpsx-simplex
$(6, 0)$ noktasında taban $x_1, s_1, s_2$'dir ve yalnızca üçüncü gereksinim sıkıdır. Çarpanlar $A_B^{\mathsf T} y = c_B = (3, 0, 0)$ denklemini çözer, yani $y = (0, 0, 3)$. $x_2$'nin indirgenmiş maliyeti $5 - \langle (1, 1, 3), y \rangle = 5 - 9 = -4$, $s_3$'ünkü ise $0 - \langle -e_3, y \rangle = 3$'tür. Yani tek aday $x_2$'dir ve daha önceki gibi tabana girer.
:::

::: answer chk:lpsx-degeneracy
Denklemler $x + s_1 = 1$, $y + s_2 = 1$ ve $x + y + s_3 = 2$'dir. $(1, 1)$ noktasında üç aylak değişkenin üçü de $0$'dır, bu yüzden bu köşeyi adlandıran bir taban $x$'i, $y$'yi ve bir aylak değişkeni içerir. $\{x, y, s_1\}$, $\{x, y, s_2\}$ ve $\{x, y, s_3\}$ tabanlarının determinantları $-1$, $-1$ ve $1$'dir, yani üçü de tersinirdir. Her birinde tabandaki aylak değişken $0$'dır, bu yüzden her temel olurlu çözüm dejeneredir.
:::

::: answer chk:lpsx-start
Son tablodaki $a_2$ satırı, $A_B^{-1}$'in $w^{\mathsf T}$ satırı için, özgün satırların $w^{\mathsf T}$ ile birleşimidir. $A$'nın sütunlarındaki $0$ elemanları $w^{\mathsf T} A = 0$ demektir ve $w \ne 0$'dır. Yani $A$'nın satırları doğrusal bağımlıdır ve $w_i \ne 0$ olan $i$. satır diğerlerinin bir birleşimidir. $P$ boş olmadığından $i$. denklem gereksizdir. Yöntem bu satırı ve $a_2$ değişkenini siler, $m - 1$ satırla devam eder.
:::

::: answer chk:lpsx-duality
$x = (1, 2)$ noktası $4$, $3$ ve $7$ sol taraflarını verir, yani olurludur ve yalnızca üçüncü kısıt gevşektir. $y = (1, 1, 0)$ noktası $\ge 0$'dır ve $A^{\mathsf T} y = (2 + 1, 1 + 1) = (3, 2) = c$ verir, yani olurludur ve iki dual kısıt da sıkıdır. Tamamlayıcı gevşeklik sağlanır: gevşek kısıtta $y_3 = 0$'dır ve $x_1, x_2 > 0$ sıkı dual kısıtlarla eşleşir. Yani ikisi de optimaldir ve değer $7$'dir. $x_1, x_2, s_3$ tabanı dejenere değildir, bu yüzden @prop:lpsx-shadow-prices, $3.1$ gereksinimi için $7 + 0.1 \cdot 1 = 7.1$ maliyetini verir. Bu kesindir: $(0.9, 2.2)$ noktasının maliyeti $7.1$'dir.
:::

::: answer chk:lpsx-applications
Oyunun saf stratejilerde eyer noktası yoktur: satır minimumları $-1$ ve $-1$, sütun maksimumları $2$ ve $1$'dir. $y = (y_1, y_2)$ için iki sütuna karşı ödemeler $2y_1 - y_2$ ve $-y_1 + y_2$'dir. Bunlar $y = (\frac25, \frac35)$ için eşittir ve değer $\frac15$'tir. Aynı biçimde $x = (\frac25, \frac35)$ için $Px$'in elemanları eşittir ve değer $\frac15$'tir. O hâlde $\min_j (P^{\mathsf T} y)_j = \frac15 = \max_i (Px)_i$ olur, bu yüzden @eq:lpsx-minimax gereğince ikisi de optimaldir ve oyunun değeri $\frac15$'tir.
:::

::: answer chk:lpsx-link-c3
Eta matrisi, $3$. sütunu $d$ ile değiştirilmiş birim matristir:
$$ E = \begin{pmatrix} 1 & 0 & 3 \\ 0 & 1 & 5 \\ 0 & 0 & 2 \end{pmatrix} . $$
$A_B E$'nin ilk iki sütunu $x_1$ ve $s_1$'in sütunlarıdır. Üçüncüsü $3(2, 1, 1) + 5(-1, 0, 0) + 2(0, -1, 0) = (1, 1, 3)$ olur, yani $x_2$'nin sütunudur.
:::

## Alıştırmalar

::: solution exr:lpsx-standard-form
$-2x_1 + x_2 - x_3$ ifadesini minimize edin. Serbest değişkeni $x_2 = x_2^+ - x_2^-$ diye bölün, birinci kısıttan bir artık değişken $s_1$ çıkarın, ikinci kısıta bir aylak değişken $s_2$ ekleyin. $(x_1, x_2^+, x_2^-, x_3, s_1, s_2)$ değişkenleriyle,
$$ A = \begin{pmatrix} 1 & 1 & -1 & 0 & -1 & 0 \\ 1 & 0 & 0 & -1 & 0 & 1 \\ 0 & 1 & -1 & 1 & 0 & 0 \end{pmatrix} , \qquad b = \begin{pmatrix} 1 \\ 4 \\ 3 \end{pmatrix} , \qquad c = (-2, 1, -1, -1, 0, 0) . $$
Burada $s_1$ artık değişken, $s_2$ aylak değişken, $x_2^+, x_2^-$ ise bölünmüş değişkenlerdir. Özgün problemin maksimumu, bu problemin minimumunun ters işaretlisidir.
:::

::: solution exr:lpsx-basic-solutions
Altı taban şu $(x_1, x_2, s_1, s_2, s_3)$ noktalarını verir.

| taban | nokta | doğrular | karşılanmayan gereksinimler |
| --- | --- | --- | --- |
| $x_1, x_2, s_2$ | $(\frac65, \frac85, 0, -\frac15, 0)$ | $s_1 = 0$, $s_3 = 0$ | ikinci, $\frac15$ kadar |
| $x_1, s_1, s_3$ | $(3, 0, 2, 0, -3)$ | $x_2 = 0$, $s_2 = 0$ | üçüncü, $3$ kadar |
| $x_1, s_2, s_3$ | $(2, 0, 0, -1, -4)$ | $x_2 = 0$, $s_1 = 0$ | ikinci ve üçüncü |
| $x_2, s_1, s_2$ | $(0, 2, -2, -1, 0)$ | $x_1 = 0$, $s_3 = 0$ | birinci ve ikinci |
| $x_2, s_1, s_3$ | $(0, 3, -1, 0, 3)$ | $x_1 = 0$, $s_2 = 0$ | birinci, $1$ kadar |
| $s_1, s_2, s_3$ | $(0, 0, -4, -3, -6)$ | $x_1 = 0$, $x_2 = 0$ | üçü de |

Temel olmayan iki değişken $0$'dır, bu yüzden her nokta beş doğrudan ikisinin üzerindedir. Beş doğru $\binom52 = 10$ noktada kesişir, kalan dördü bölgenin köşeleridir.
:::

::: solution exr:lpsx-dual-max
Minimizasyon olarak problem “$-x_1 - x_2$ ifadesini minimize edin; kısıtlar: $-x_1 - 2x_2 \ge -4$, $-3x_1 - x_2 \ge -6$, $x \ge 0$” biçimindedir. Tablo “$-4u_1 - 6u_2$ ifadesini maksimize edin; kısıtlar: $-u_1 - 3u_2 \le -1$, $-2u_1 - u_2 \le -1$, $u \ge 0$” verir. Sade biçimde dual problem şudur:
$$ \text{minimize edin: } 4y_1 + 6y_2 \quad \text{kısıtlar: } \quad y_1 + 3y_2 \ge 1 , \quad 2y_1 + y_2 \ge 1 , \quad y \ge 0 . $$
Primal optimum, iki kısıtın da sıkı olduğu $x = (\frac85, \frac65)$ köşesidir ve değeri $\frac{14}5$'tir. İki $x_j$ de $> 0$ olduğundan iki dual kısıt da sıkıdır: $y_1 + 3y_2 = 1$ ve $2y_1 + y_2 = 1$. Bu, $y = (\frac25, \frac15) \ge 0$ verir ve değer $\frac85 + \frac65 = \frac{14}5$'tir.
:::

::: solution exr:lpsx-transport-small
$x_{11} = t$ olsun. Dört denklem $x_{12} = 10 - t$, $x_{21} = 12 - t$ ve $x_{22} = 3 + t$ verir, $x \ge 0$ ise $0 \le t \le 10$ demektir. Maliyet şudur:
$$ 2t + 4(10 - t) + 3(12 - t) + (3 + t) = 79 - 4t , $$
bu yüzden en iyi plan $t = 10$'dur: $x_{11} = 10$, $x_{12} = 0$, $x_{21} = 2$, $x_{22} = 13$ ve maliyet $39$'dur. $w = (0, -1)$ ve $v = (2, 0)$ alın. O zaman kullanılan üç güzergâhta $v_1 - w_1 = 2 = c_{11}$, $v_1 - w_2 = 3 = c_{21}$ ve $v_2 - w_2 = 1 = c_{22}$ olur, ayrıca $v_2 - w_1 = 0 \le 4$'tür. Yani fiyatlar olurludur ve @prop:lpsx-transport-dual koşulunu sağlar, plan optimaldir. Dual değer $12 \cdot 2 + 13 \cdot 0 - (10 \cdot 0 - 15) = 39$'dur.
:::

::: solution exr:lpsx-phase-one-example
Birinci aşama $a_1 + a_2 = 5 - 2x_1 - 3x_3$ ifadesini minimize eder. İndirgenmiş maliyetler $-2$, $0$ ve $-3$'tür, bu yüzden $x_3$ girer. Oranlar $4$ ve $\frac12$'dir ve $a_2$ çıkar. Şimdi $a_1 = \frac72 - \frac12 x_1 - \frac32 x_2 + \frac12 a_2$ olur ve toplam $(0, 0, \frac12)$ noktasında $\frac72$'dir. $x_2$'nin indirgenmiş maliyeti $-\frac32$ ile en negatif olandır, bu yüzden $x_2$ girer ve $x_2 = \frac73$ olduğunda $a_1$ çıkar. Nokta $(0, \frac73, \frac53)$'tür ve toplam $0$'dır.

İkinci aşamada $x_2, x_3$ tabanı $x_2 = \frac73 - \frac13 x_1$ ve $x_3 = \frac53 - \frac23 x_1$ verir, maliyet $\frac{19}3 - \frac13 x_1$'dir. Yani $x_1$ girer. Oranlar $7$ ve $\frac52$'dir ve $x_3$ çıkar. Nokta $(\frac52, \frac32, 0)$'dır ve maliyet $\frac{11}2$'dir. Olurlu kümede $x_3 = t$ için maliyet $\frac{11}2 + \frac12 t$ olur, bu yüzden bu nokta optimaldir. Çarpanlar $y = (\frac32, -\frac12)$'dir ve $\langle b, y \rangle = 6 - \frac12 = \frac{11}2$'dir.
:::

::: solution exr:lpsx-rps
Satırlar ve sütunlar taş, kâğıt, makas sırasıyla dizilirse matris şudur:
$$ P = \begin{pmatrix} 0 & -1 & 2 \\ 1 & 0 & -1 \\ -2 & 1 & 0 \end{pmatrix} . $$
Bu matris çarpık simetriktir, bu yüzden değer olağan oyundaki gibi $0$'dır. $P^{\mathsf T} y = 0$ denklemleri $y_2 = 2y_3$ ve $y_1 = y_3$ der, yani $y = (\frac14, \frac12, \frac14)$. O zaman $\min_j (P^{\mathsf T} y)_j = 0$ olur ve $x = y$ için $Px = -P^{\mathsf T} y = 0$ olduğundan $\max_i (Px)_i = 0$ olur. @eq:lpsx-minimax gereğince iki strateji de optimaldir. Satır oyuncusu zamanın yarısında kâğıt oynar. Strateji tektir: $y'$ optimalse $P^{\mathsf T} y' \ge 0$ ve $x > 0$ için $\langle P^{\mathsf T} y', x \rangle = \langle y', Px \rangle = 0$ olur, dolayısıyla $P^{\mathsf T} y' = 0$'dır.
:::

::: solution exr:lpsx-complementary-check
Nokta olurludur: sol taraflar $2 + 2 = 4$ ve $4 + 1 = 5$'tir, maliyet $16$'dır. $x_1, x_3 > 0$ olduğundan optimal bir $y$, birinci ve üçüncü dual kısıtları sıkı yapmalıdır: $y_1 + 2y_2 = 5$ ve $2y_1 + y_2 = 6$. Yani $y = (\frac73, \frac43)$'tür. Bu $\ge 0$'dır ve ikinci dual kısıt $y_1 + y_2 = \frac{11}3 \le 4$ olur. Yani $y$ dual olurludur. İki primal kısıt da sıkıdır, bu yüzden tamamlayıcı gevşeklik sağlanır ve $x$ ile $y$ optimaldir. Kontrol: $4 \cdot \frac73 + 5 \cdot \frac43 = \frac{48}3 = 16$.
:::

::: solution exr:lpsx-beale-pivots
İndirgenmiş maliyet satırları $(\bar c_1, \dots, \bar c_7)$ şöyledir.

| taban | indirgenmiş maliyetler |
| --- | --- |
| $x_1, x_2, x_3$ | $(0, 0, 0, -\frac34, 20, -\frac12, 6)$ |
| $x_4, x_2, x_3$ | $(3, 0, 0, 0, -4, -\frac72, 33)$ |
| $x_4, x_5, x_3$ | $(1, 1, 0, 0, 0, -2, 18)$ |
| $x_6, x_5, x_3$ | $(-2, 3, 0, \frac14, 0, 0, -3)$ |

Her oran testinde minimum, $x_{B(i)} = 0$ olan bir satırda $0$'dır, bu yüzden her pivot dejeneredir. Nokta $(0, 0, 1, 0, 0, 0, 0)$'da kalır ve maliyet $0$ kalır. $x_6, x_5, x_3$ tabanında iki indirgenmiş maliyet negatiftir. Dantzig kuralı $-3$ ile $x_7$'yi getirir ve döngüye girer. Bland kuralı daha küçük indisli $x_1$'i getirir ve $x_5$ çıkar. Buradan Bland kuralı, toplam altı pivotla $-\frac54$ optimal değerine ulaşır.
:::

::: solution exr:lpsx-unique-dual
$x$, $B$ tabanının temel olurlu çözümü olsun ve her $i$ için $x_{B(i)} > 0$ olsun, $y'$ de herhangi bir optimal dual çözüm olsun. Tamamlayıcı gevşeklik (@prop:lpsx-complementary-slackness) gereğince $x_j > 0$ iken $(c - A^{\mathsf T} y')_j = 0$ olmak zorundadır. Yani $A_B^{\mathsf T} y' = c_B$ olur ve $A_B$ tersinir olduğundan $y' = A_B^{-\mathsf T} c_B = y$'dir. Örnek için $x_1 + x_2 = 0$, $x \ge 0$ kısıtlarıyla $x_1$'i minimize edin. Tek olurlu nokta $0$'dır ve $x_2$ tabanı optimal ve dejeneredir. Dual problem “$0 \cdot y$ ifadesini maksimize edin; kısıtlar: $y \le 1$, $y \le 0$” biçimindedir ve her $y \le 0$ optimaldir, örneğin $y = 0$ ve $y = -1$.
:::

::: solution exr:lpsx-dominance
$v$, $P$'nin değeri ve $v'$, $k$ sütunu olmadan $P$'nin değeri olsun. Küçük oyunun bir stratejisi, büyük oyunun $x_k = 0$ olan bir stratejisidir, bu yüzden $v \le v'$'dür. Tersine, $x$, $P$ için optimal olsun. $x_k$ ağırlığını $j$ sütununa taşıyın: yeni $x'$ için her $i$'de $(Px')_i = (Px)_i - x_k (P_{ik} - P_{ij}) \le (Px)_i$ olur. Yani $\max_i (Px')_i \le v$ olur ve $x'$ küçük oyunun bir stratejisidir, bu da $v' \le v$ verir.

Örnekte $(3, 2)$ sütunu $(1, 0)$ sütununa baskındır, bu yüzden ikinci sütun atılır. $\begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix}$ oyununun optimal stratejileri $y = (\frac23, \frac13)$ ve $x = (\frac23, \frac13)$'tür ve değeri $\frac23$'tür. Tam oyun için $x = (\frac23, 0, \frac13)$ stratejisi $Px = (\frac23, \frac23)$ verir ve $P^{\mathsf T} y = (\frac23, \frac83, \frac23)$'ün minimumu $\frac23$'tür. Yani değer $\frac23$'tür.
:::

::: solution exr:lpsx-support
1. $S$, $x$'in desteği olsun. Bazı $z_j \ne 0$ olan bir $\sum_{j \in S} z_j A_j = 0$ doğrusal bağımlılığı, $j \notin S$ için $z_j = 0$ alındığında $Az = 0$ verir.
2. Gerekirse $z$ yerine $-z$ alın ki $\langle c, z \rangle < 0$ olsun. $t \ge 0$ için $x + tz$ noktası denklemleri sağlar ve $z_j \ne 0$ olan her yerde $x_j > 0$ olduğundan küçük $t$ için $\ge 0$ kalır. Maliyeti $\langle c, x \rangle + t \langle c, z \rangle$ azalır. $z \ge 0$ ise her $t \ge 0$ için $x + tz \in P$ olur ve $p^* = -\infty$'dur. Aksi hâlde $t^* = \min \{ x_j / (-z_j) : z_j < 0 \}$ olsun. $x + t^* z$ noktası $P$'dedir, daha düşük maliyetlidir ve minimumun elde edildiği yerde yeni bir $0$ elemanı vardır.
3. Şimdi $z$ yerine gerekirse $-z$ alın ki $z$'nin negatif bir elemanı olsun. Aynı $t^*$, $P$'de aynı maliyetli ve daha küçük destekli bir nokta verir.
4. $p^*$ sonluysa madde 2'deki $z \ge 0$ durumu oluşmaz. Desteğin sütunları bağımlı olduğu sürece madde 2 ve 3'ü yineleyin. Destek her adımda küçülür, bu yüzden süreç, destek sütunları bağımsız olan ve $\langle c, x' \rangle \le \langle c, x \rangle$ sağlayan bir $x'$ noktasında durur. @prop:lpsx-bfs-extreme gereğince $x'$ bir temel olurlu çözümdür. Sonlu sayıda temel olurlu çözüm vardır. $v$, bunlardan en az maliyetli olan olsun. O zaman her $x \in P$ için $\langle c, v \rangle \le \langle c, x \rangle$ olur, yani $p^*$ değerine $v$'de ulaşılır.
:::

::: solution exr:lpsx-farkas-from-duality
“$\langle 0, x \rangle$ ifadesini minimize edin; kısıtlar: $Ax = b$, $x \ge 0$” probleminin duali “$\langle b, y \rangle$ ifadesini maksimize edin; kısıtlar: $A^{\mathsf T} y \le 0$” problemidir. Dual, $y = 0$ ile olurludur, bu yüzden @prop:lpsx-four-cases içindeki durum 2 ve 4 oluşmaz. Durum 1'de primal olurludur, yani $Ax = b$, $x \ge 0$ bir çözüme sahiptir. Ayrıca $d^* = 0$'dır, yani hiçbir $y$ için $A^{\mathsf T} y \le 0$ ve $\langle b, y \rangle > 0$ olmaz. Durum 3'te primalin olurlu noktası yoktur ve dual sınırsızdır, bu yüzden bir $y$ için $A^{\mathsf T} y \le 0$ ve $\langle b, y \rangle > 0$ olur. O zaman $-y$, $A^{\mathsf T}(-y) \ge 0$ ve $\langle b, -y \rangle < 0$ koşullarını sağlar. Durumlardan tek biri geçerlidir ve bu da @thm:cvxs-farkas teoremidir.

@prop:lpsx-four-cases önermesinin ispatı @thm:lpsx-duality teoremini ve zayıf dualiteyi kullanır. @thm:lpsx-duality teoreminin ikinci ispatı Bland kuralıyla iki aşamalı yöntemi kullanır. Bu, her biri rasyonel işlemlerle yapılan sonlu bir hesap olan pivotların sonlu bir dizisidir. Yani ispata hiçbir ayıran hiperdüzlem, kapalı küme ya da limit girmez.
:::

::: solution exr:lpsx-bland-reverse
Değişkenleri ters sırayla numaralayın: $x_j$ yeni $n + 1 - j$ indisini alır. Problem ve simpleks yönteminin tablo dizisi değişkenlerin adlarına bağlı değildir. Eski sıradaki en büyük indis, her iki yerde de yeni sıradaki en küçük indistir. Yani alıştırmadaki kural, sütunları ters sırada olan problem için Bland kuralıdır ve @thm:lpsx-bland gereğince hiçbir zaman döngüye girmez. Aynı argüman, iki seçim de aynı sırayı kullanıyorsa değişkenlerin herhangi bir sabit sırası için çalışır.
:::

::: solution exr:lpsx-kantorovich
1. Problem şudur:
$$ \text{maksimize edin: } z \quad \text{kısıtlar: } \quad z - \sum_i a_i t_i \le 0 , \quad z + \sum_i b_i t_i \le \sum_i b_i , \quad t_i \le 1 , \quad t \ge 0 , $$
burada $z$ serbesttir. Üç tür kısıta $\lambda$, $\mu$ ve $\nu_i$ çarpanlarını verin, hepsi $\ge 0$ olsun. Dual problem, serbest değişken $z$'den gelen $\lambda + \mu = 1$ ve $t_i \ge 0$'dan gelen $-a_i \lambda + b_i \mu + \nu_i \ge 0$ kısıtlarıyla $\mu \sum_i b_i + \sum_i \nu_i$ ifadesini minimize eder. Sabit $\lambda, \mu$ için en iyi $\nu_i$, $\max(0, a_i \lambda - b_i \mu)$'dür ve amaç $\sum_i \max(a_i \lambda, b_i \mu)$ olur.
2. Tamamlayıcı gevşeklik gereğince $t_i > 0$ iken $a_i \lambda - b_i \mu = \nu_i \ge 0$ olur, $t_i < 1$ iken $\nu_i = 0$ olur, yani $a_i \lambda \le b_i \mu$'dür. Dolayısıyla $a_i \lambda > b_i \mu$ ise $t_i = 1$, $a_i \lambda < b_i \mu$ ise $t_i = 0$ olur. $0 < t_i < 1$ olan bir makinede $a_i \lambda = b_i \mu$'dür, yani oranı $a_i / b_i$, $\mu / \lambda$'ya eşittir. Oranlar farklıysa en çok bir makine gününü paylaşır. Örnekte oranlar $2$, $1$ ve $\frac12$'dir. Makine 1 birinci parçayı, makine 3 ikinciyi yapar ve $t = (1, s, 0)$, birinci parçadan $4 + 3s$, ikinciden $5 - 3s$ birim verir. Bunlar $s = \frac16$ için eşittir ve $z = \frac92$'dir.
3. Makine 2 gününü paylaşır, bu yüzden $3\lambda = 3\mu$ ve $\lambda = \mu = \frac12$'dir. Dual değer $\max(2, 1) + \max(\frac32, \frac32) + \max(\frac12, 1) = \frac92 = z$'dir. Fiyat okumasında, her parçanın bir birimi tam bir ürünün $\frac12$'si değerindedir. Her makine bir günde yapabileceği en büyük değer kadar değerlidir ve plan bir makineyi yalnızca değerinin en büyük olduğu parçada çalıştırır.
:::

::: solution exr:lpsx-hitchcock
1. $x_{ij}$ sütununda $i$. arz satırında ve $j$. talep satırında $1$ vardır. Yani arz satırlarının toplamı talep satırlarının toplamına eşittir ve rank en çok $p + q - 1$'dir. $q$. talep satırını silin. $j < q$ için $x_{1j}$ sütunları ve her $i$ için $x_{iq}$ sütunları $p + q - 1$ sütundur. $1, \dots, q - 1$ talep satırlarında birinci grup birim matristir, ikinci grup $0$'dır. Arz satırlarında ikinci grup birim matristir. Yani bu sütunlar birim bloklu bir blok üçgen matris oluşturur ve rank $p + q - 1$'dir.
2. $T$ güzergâh kümesinin bir $i_1 j_1 i_2 j_2 \dots i_k j_k i_1$ döngüsü içerdiğini varsayın. Ayrıtlarına dönüşümlü olarak $+1$ ve $-1$ işaretlerini verin. Döngünün her düğümü ayrıtlarından ikisiyle zıt işaretlerle karşılaşır, bu yüzden sütunların işaretli toplamı $0$'dır ve $T$ bir taban değildir. Şimdi $T$ kapsayan bir ağaç olsun ve $\sum_{e \in T} \alpha_e A_e = 0$ olsun. En az bir ayrıtlı bir ağacın iki yaprağı vardır, yani talep düğümü $q$ dışında bir yaprağı vardır. O yaprağın satırı $T$ içinde yalnızca kendi ayrıtıyla karşılaşır, bu yüzden o ayrıt için $\alpha_e = 0$'dır. Ayrıtı kaldırın ve yineleyin. Böylece tüm $\alpha_e = 0$ olur ve $T$ bir tabandır. $p + q$ düğüm üzerinde döngüsüz $p + q - 1$ ayrıtlık bir küme kapsayan bir ağaçtır, bu yüzden tabanlar tam olarak kapsayan ağaçlardır.
3. Temel değişkenleri aynı soyma yöntemiyle çözün. $q$ dışındaki bir yaprakta, ayrıtı kendi satırındaki tek temel değişkendir, bu yüzden değeri yaprağın arzı ya da talebidir, yani bir tam sayıdır. Bunu ayrıtın öbür ucundaki denklemden çıkarın ve yaprağı kaldırın. Her adım tam sayıları çıkarır, bu yüzden her temel değişken bir tam sayıdır.
:::

::: solution exr:lpsx-random-pivots
@fig:lpsx-pivots içindeki program, her $m$ için on problemle bu hesabı yapar ve Go testi `TestRandomPivots`, Bland kuralıyla $m = 20$ olan $20$ problemi çalıştırır. Başka bir tohumla $m = 20$ için $20$ problemde Dantzig kuralı $2$ ile $9$ arası pivot yaptı, ortalama $4.75$; Bland kuralı $4$ ile $22$ arası yaptı, ortalama $10.85$. $m = 40$ için ortalamalar $8.2$ ve $25.4$ oldu. Tabanların sayısı $m = 20$ için $\binom{40}{20} \approx 1.4 \cdot 10^{11}$, $m = 40$ için $\binom{80}{40} \approx 1.1 \cdot 10^{23}$'tür. Sayılar $m$ ile yavaş artar ve Dantzig kuralı Bland kuralından daha az pivot yapar.
:::

::: solution exr:lpsx-klee-minty-compute
Go paketinin `KleeMinty` fonksiyonu problemi kurar ve `TestKleeMinty` sayıları kontrol eder. Dantzig kuralı $n = 3, \dots, 10$ için $7, 15, 31, \dots, 1023$ pivot yapar, yani $2^n - 1$. $n = 3$ için yol boyunca değerler $0$, $100$, $900$, $1000$, $9000$, $9100$, $9900$ ve $10\,000$'dir: yol küpün $8$ köşesinin hepsini dolaşır. Bland kuralı, @fig:lpsx-klee-minty içinde görüldüğü gibi $5, 9, 15, 25, 41, 67, 109$ ve $177$ pivot yapar.
:::

::: solution exr:lpsx-lean-weak
İspat @eq:lpsx-gap eşitsizliğini izler: $A$'yı iç çarpımın öbür tarafına taşıyın, sonra toplamları terim terim karşılaştırın.

```lean
import Mathlib

theorem lp_weak_duality {m n : ℕ} (A : Matrix (Fin m) (Fin n) ℝ) (b : Fin m → ℝ)
    (c x : Fin n → ℝ) (y : Fin m → ℝ) (hx : 0 ≤ x) (hAx : A.mulVec x = b)
    (hy : ∀ j, (A.transpose.mulVec y) j ≤ c j) :
    b ⬝ᵥ y ≤ c ⬝ᵥ x := by
  calc b ⬝ᵥ y = y ⬝ᵥ A.mulVec x := by rw [hAx, dotProduct_comm]
    _ = A.transpose.mulVec y ⬝ᵥ x := by rw [Matrix.dotProduct_mulVec, Matrix.mulVec_transpose]
    _ ≤ c ⬝ᵥ x := Finset.sum_le_sum fun j _ => mul_le_mul_of_nonneg_right (hy j) (hx j)
```
:::
