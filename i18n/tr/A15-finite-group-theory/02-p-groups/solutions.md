---
title: Çözümler
source: content/A15-finite-group-theory/02-p-groups/solutions.md
source_hash: "a73d31a8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pgrp-opening
1. @ex:pgrp-look-alike içindeki gibi $(r^is)^2 = r^i\,r^{-i}s^2 = s^2$'dir. Demek ki $\langle r, s^2 \rangle$'nin dışındaki bütün elemanların mertebesi 4'tür. $\langle r, s^2 \rangle$ alt grubu, mertebesi 2 olan üç elemanı olan $\mathbb{Z}/4 \times \mathbb{Z}/2$'dir. Demek ki $B$'nin mertebesi 1, 2 ve 4 olan elemanlarının sayıları 1, 3 ve 12'dir. $\mathbb{Z}/4 \times \mathbb{Z}/4$ grubunda da aynı sayılar vardır.
2. @lem:pgrp-basic gereğince her $1, p, \dots, p^n$ mertebesinden normal bir alt grup vardır. Tam olarak $n + 1$ alt grup varsa ($n \ge 1$ için) tam olarak bir $M$ maksimal alt grubu vardır. $M$'nin dışındaki bir eleman, hiçbir maksimal alt grubun içinde olmayan bir alt grup üretir, dolayısıyla $P$'yi üretir ve $P$ devirlidir. Tersine, mertebesi $p^n$ olan devirli bir grubun tam olarak $n + 1$ alt grubu vardır.
3. Merkez ne 1'dir ne de $P$. Mertebesi $p^3$ olsaydı bölüm grubu devirli, $P$ de değişmeli olurdu. Demek ki mertebe $p$ ya da $p^2$'dir. $p = 2$ için ikisi de ortaya çıkar: $D_8$'in merkezinin mertebesi 2, $D_4 \times \mathbb{Z}/2$'ninkinin 4'tür.
:::

::: answer chk:pgrp-commutators
1. $[x^2, z] = x[x, z]x^{-1} \cdot [x, z]$'dir. $x$, $[x, z]$ ile değişmeliyse bu $[x, z]^2$'dir.
2. $[H, G] \le Z(G)$ olduğundan $[G, [G, H]]$ ve $[G, [H, G]]$ grupları aşikârdır. $A = B = G$, $C = H$ ve $N = 1$ ile @lem:pgrp-three-subgroups gereğince $[H, [G, G]] = 1$ de olur.
3. $[y, x]^2 = 1$ olduğundan @prop:pgrp-class-two gereğince $(xy)^4 = x^4y^4[y, x]^6 = 1$'dir. Demek ki mertebe en çok 4'tür ve örneğin $y = 1$ ise ve $x$'in mertebesi 4 ise 4'tür.
:::

::: answer chk:pgrp-frattini
1. Değişmeli bir 2-grubu için $\Phi(P)$ karelerin grubudur, burada $\{0, 2\} \times \{0\}$'dır. Demek ki $|P/\Phi(P)| = 4$, $d(P) = 2$'dir ve $2^2 - 1 = 3$ maksimal alt grup vardır.
2. $P' \le \Phi(P)$'dir, dolayısıyla $P/\Phi(P)$ devirlidir ve $d(P) \le 1$'dir. @thm:pgrp-burnside-basis gereğince $P$'yi tek bir eleman üretir.
3. Maksimal alt gruplar $A_3$ ve mertebesi 2 olan üç alt gruptur, dolayısıyla $\Phi(S_3) = 1$'dir. Bir üreteç kümesinin en az iki elemana ihtiyacı vardır. Üç elemanlı bir üreteç kümesinin her zaman gereksiz bir elemanı vardır. Bir 3-devir varsa bunu ve mertebesi 2 olan bir elemanı alın. Yoksa farklı iki transpozisyon alın. Demek ki $S_3$ bir $p$-grubu olmadığı hâlde bütün bu kümelerin büyüklüğü 2'dir.
:::

::: answer chk:pgrp-abelian
1. Mertebesi 4 olan $\langle i \rangle$, $\langle j \rangle$ ve $\langle k \rangle$ alt grupları normal ve değişmelidir, $Q_8$ ise değişmeli değildir. Demek ki maksimal olanlar bu üçüdür. Sınır $n = 3$ ve $a = 2$ ile geçerlidir; burada $a(a + 1)/2 = 3$'tür.
2. $a = 3$ için sınır $n \le 6$ verir. Demek ki $a \ge 4$'tür ve mertebe en az $p^4$'tür.
3. $A \le P \times Q$ değişmeli olsun ve izdüşümleri $A_1$ ve $A_2$ olsun. Bunlar değişmelidir ve $A \le A_1 \times A_2$'dir. Demek ki $\mathcal{A}(P \times Q)$'nun üyeleri, $A_1 \in \mathcal{A}(P)$ ve $A_2 \in \mathcal{A}(Q)$ olan $A_1 \times A_2$ çarpımlarıdır. Bunlar $J(P) \times J(Q)$'yu üretir.
:::

::: answer chk:pgrp-cyclic
1. $t$ elemanı $r$ ile değişmeli değildir ve $r \mapsto r^5$ ile etki eder. $(rt)^2 = r \cdot r^5 \cdot t^2 = r^8 = 1$'dir. Demek ki grup, $s = rt$ ile $M_{16}$'dır.
2. Bölüm grubunda $r^{2^{n-2}} = 1$'dir. Üç grubun hepsi, $r$'nin mertebesi $2^{n-2}$, $srs^{-1} = r^{-1}$ ve $s^2 = 1$ olan gruba dönüşür. $n \ge 4$ için bu, mertebesi $2^{n-1}$ olan $D_{2^{n-2}}$'dir.
3. Hiçbir $n$ için. Maksimal alt gruplar $\langle r \rangle$, $\langle r^2, s \rangle$ ve $\langle r^2, rs \rangle$'dir. Son ikisinde $\langle r^2 \rangle$'nin dışındaki bir eleman $r^2$'yi $r^{2u} = r^{-2} \ne r^2$'ye gönderir, dolayısıyla bunlar değişmeli değildir.
:::

::: answer chk:pgrp-extraspecial
1. $A$ değişmeli olsun. O zaman $AZ(P)$ de değişmelidir ve $V$ içindeki $W$ görüntüsü $\beta(W, W) = 0$ koşulunu sağlar. Demek ki $W$, boyutu $2n - \dim W$ olan kendi ortogonal uzayının içindedir. Dolayısıyla $\dim W \le n$ ve $|A| \le p^{1+n}$'dir.
2. Evet. İki grup da mertebesi $3^5$ olan ekstra özel gruplardır ve mertebesi 9 olan elemanları vardır. @thm:pgrp-extraspecial gereğince böyle yalnızca bir grup vardır.
3. $x^2 = 1$'in $2^6 - 2^3 = 56$ çözümü vardır, dolayısıyla mertebesi 2 olan 55 eleman vardır.
:::

::: answer chk:pgrp-counting
1. Sınır $p^{(27 - 3)/6} = p^4$'tür. Üç değişmeli grup ve iki başka grup, yani beş grup vardır.
2. $r = 1$ için $m = 1$ ve $G_1 = \mathbb{Z}/p^2$'dir. $r = 2$ için $m = 3$'tür, dolayısıyla $G_2$'nin mertebesi $2^5 = 32$'dir.
3. $U \le \Phi(G_r)$ olduğundan $G_r/U$'da Frattini alt grubu $W/U$'dur. Demek ki $d(G_r/U) = r$'dir ve $r$ sayısı gruptan okunabilir.
:::

::: answer chk:pgrp-maximal-class
1. Devirli bir grubun sınıfı 1'dir, dolayısıyla $n \ge 2$ için eş sınıfı $n - 1$'dir. Ekstra özel grubun sınıfı 2, mertebesi $p^{1 + 2n}$'dir, dolayısıyla eş sınıfı $2n - 1$'dir.
2. @thm:pgrp-maximal-class gereğince $P$ dihedral, yarı dihedral ya da genelleştirilmiş kuaterniyondur, ya da değişmelidir. Bu bölüm grubu olan değişmeli bir grup, mertebesi 2 olan üç elemanı olan $\mathbb{Z}/2 \times \mathbb{Z}/2$'dir. $D_{2^{n-1}}$ için $2^{n-1} + 1 = 5$, yani $n = 3$ gerekir. $SD_{2^n}$ için $2^{n-2} + 1 = 5$, yani $n = 4$ gerekir. Demek ki $P$, $D_4$ ya da $SD_{16}$'dır. İkisi arasında mertebe karar verir.
3. Her $1, 2, \dots, 2^{n-2}$ mertebesinden bir normal alt grup, sonra üç maksimal alt grup ve $P$ vardır. Bunlar birlikte $(n - 1) + 3 + 1 = n + 3$ eder.
:::

::: answer chk:pgrp-symmetric
1. 3 tabanında $15 = 9 + 2 \cdot 3$'tür. Demek ki grup, $P_2 = \mathbb{Z}/3 \wr \mathbb{Z}/3$'ün mertebesi $3^4$ olmak üzere $P_2 \times P_1 \times P_1$'dir. Mertebesi $3^6$'dır.
2. $P_2$ grubu değişmeli değildir ve $n \ge p^2$ olur olmaz çarpımda ortaya çıkar, çünkü o zaman $a_i > 0$ olan bir $i$ için $P_2 \le P_i$'dir. $n < p^2$ için grup $(\mathbb{Z}/p)^{a_1}$'dir. Demek ki ancak ve ancak $n < p^2$ ise değişmelidir.
3. Kurallar $g_1^2 = g_3$, $g_2^2 = g_3$, $g_3^2 = 1$, $g_2g_1 = g_1g_2g_3$'tür ve $g_3$ öbürleriyle değişmelidir. Demek ki $g_2g_1$, $g_1g_2g_3$ olarak derlenir. Bu, $ij = -ji$ der.
:::

## Alıştırmalar

::: solution exr:pgrp-frattini-cyclic
$\mathbb{Z}/m$'nin maksimal alt grupları, $m$'yi bölen $q$ asalları için $q\mathbb{Z}/m$'lerdir. Kesişimleri, $k$ bu asalların çarpımı olmak üzere $k\mathbb{Z}/m$'dir. Demek ki $|\Phi(\mathbb{Z}/m)| = m/k$'dir. $m = 72 = 2^3 \cdot 3^2$ için $k = 6$ elde ederiz ve $\Phi(\mathbb{Z}/72)$, 6'nın katlarından oluşan, mertebesi 12 olan alt gruptur. Ancak ve ancak $m = k$ ise, yani hiçbir asalın karesi $m$'yi bölmüyorsa aşikârdır.
:::

::: solution exr:pgrp-center-semidihedral
Burada $srs^{-1} = r^3$'tür. Demek ki $r^i$'nin eşlenikleri $r^i$ ve $r^{3i}$'dir. Bu, $\{1\}$, $\{r^4\}$, $\{r, r^3\}$, $\{r^2, r^6\}$ ve $\{r^5, r^7\}$ sınıflarını verir. Sonra $r(r^is)r^{-1} = r^{i+1}(sr^{-1}s^{-1})s = r^{i+1-3}s = r^{i-2}s$ ve $s(r^is)s^{-1} = r^{3i}s$'dir. İkisi de $i$'yi bir çift sayı kadar değiştirir. Demek ki öbür elemanlar iki sınıf oluşturur: $\{s, r^2s, r^4s, r^6s\}$ ve $\{rs, r^3s, r^5s, r^7s\}$. Yedi sınıf vardır. Merkez, bir elemanlı sınıflardan oluşur, dolayısıyla $\{1, r^4\}$'tür.
:::

::: solution exr:pgrp-quaternion-involutions
Mertebesi 8 olan devirli $\langle r \rangle$ grubunun mertebesi 1 olan bir, 2 olan bir, 4 olan iki ve 8 olan dört elemanı vardır. Sekiz $r^is$ elemanının hepsinin karesi $z = r^4$'tür, dolayısıyla mertebeleri 4'tür. Birlikte, mertebesi 1, 2, 4 ve 8 olan elemanların sayıları sırasıyla 1, 1, 10 ve 4'tür.

Bir $H \ne 1$ alt grubunun mertebesi çift sayıdır, bu yüzden Cauchy teoremi gereğince mertebesi 2 olan bir eleman içerir. Böyle tek eleman $z$'dir.
:::

::: solution exr:pgrp-sylow-hundred
@eq:pgrp-legendre gereğince üs $50 + 25 + 12 + 6 + 3 + 1 = 97$'dir. 2 tabanında $100 = 64 + 32 + 4$'tür. Demek ki @thm:pgrp-sylow-symmetric gereğince bir Sylow 2-alt grubu $P_6 \times P_5 \times P_2$'dir; burada $P_k$, $\mathbb{Z}/2$'nin $k$ kopyasının çelenk çarpımıdır. Burada $P_2 = D_4$'tür. Üsler $63 + 31 + 3 = 97$'dir ve bu uyuşur.
:::

::: solution exr:pgrp-frattini-product
$\Phi(N)$ grubu $N$'de karakteristiktir, bu yüzden @lem:prim-characteristic gereğince $G$'de normaldir. $\Phi(N) \not\le \Phi(G)$ olduğunu varsayalım. O zaman $G$'nin, $\Phi(N) \not\le M$ olan bir $M$ maksimal alt grubu vardır, dolayısıyla $G = \Phi(N)M$'dir. Her $x \in N$, $y \in \Phi(N)$ ve $m \in M$ olmak üzere $x = ym$'dir. O zaman $m = y^{-1}x \in N \cap M$'dir. Demek ki $N = \Phi(N)(N \cap M)$ olur. @thm:pgrp-nongenerators gereğince $N = N \cap M$'dir, dolayısıyla $\Phi(N) \le N \le M$ olur. Bu bir çelişkidir.

Çarpım için, iki çarpan da normal olduğundan $\Phi(G) \times \Phi(H) \le \Phi(G \times H)$ elde ederiz. Öbür yön için $M$, $G$'de maksimal olsun. O zaman $M \times H$, $G \times H$'de maksimaldir. Demek ki $\Phi(G \times H)$ bütün $M \times H$'lerin, dolayısıyla $\Phi(G) \times H$'nin içindedir. Aynı biçimde $G \times \Phi(H)$'nin içindedir. İkisinin kesişimi $\Phi(G) \times \Phi(H)$'dir. $G$ ya da $H$ aşikârsa ifade açıktır.
:::

::: solution exr:pgrp-frattini-derived
$G$ nilpotent olsun ve $M$ maksimal bir alt grup olsun. @prop:solv-normalizers-grow gereğince $M$ normaldir. $G/M$ grubunun iki aşikâr alt gruptan başka alt grubu yoktur, dolayısıyla devirlidir ve mertebesi asaldır. Demek ki $G' \le M$'dir. Bu, her $M$ için geçerlidir, dolayısıyla $G' \le \Phi(G)$ olur. Tersine, $G' \le \Phi(G)$ ise $G/\Phi(G)$ değişmelidir, dolayısıyla nilpotenttir. $N = G$ ile @thm:pgrp-frattini-nilpotent gereğince $G$ grubu nilpotenttir.
:::

::: solution exr:pgrp-automorphism-order
$K$, $\operatorname{Aut}(P) \to \mathrm{GL}_d(p)$ homomorfizmasının çekirdeği olsun. $\operatorname{Aut}(P)$'nin mertebesi, $|K|$ ile görüntünün mertebesinin çarpımıdır ve ikincisi $|\mathrm{GL}_d(p)|$'yi böler. @thm:pgrp-coprime-automorphism ispatındaki gibi $K$, $x_i$'ler $P$'yi üretmek üzere $X = x_1\Phi(P) \times \dots \times x_d\Phi(P)$ kümesi üzerinde etki etsin. $X$'teki her dizi $P$'yi üretir, dolayısıyla bir diziyi yalnızca özdeşlik sabit bırakır. Demek ki bütün yörüngelerin $|K|$ elemanı vardır ve $|K|$, $|X| = |\Phi(P)|^d = p^{(n-d)d}$'yi böler.

$D_4$ ve $Q_8$ için $n = 3$ ve $d = 2$'dir. Sınır $2^2 \cdot 6 = 24$'tür. $Q_8$ için bu sınıra, @exr:pgrp-outer-quaternion gereğince, ulaşılır. $D_4$ için bir otomorfizma $\langle \rho \rangle$'yu sabit bırakır, $\rho$'yu $\rho^{\pm1}$'e, $\sigma$'yı dört yansımadan birine gönderir. Sekiz seçimin hepsi olanaklıdır, dolayısıyla $|\operatorname{Aut}(D_4)| = 8$'dir ve bu, 24'ün bir bölenidir.
:::

::: solution exr:pgrp-abelian-index-p
$t \in P$, $A$'nın dışında olsun, dolayısıyla $P = A\langle t \rangle$'dir. $A$ normal ve değişmeli olduğundan $f(a) = [t, a] = (tat^{-1})a^{-1}$ bir $A \to A$ homomorfizmasıdır. Çekirdeği $C_A(t)$'dir ve $B$ görüntüsü $tBt^{-1} = B$ koşulunu sağlar. Demek ki $B$, $P$'de normaldir. $P/B$'de $t$'nin sınıfı $A$'nın görüntüsüyle değişmelidir, dolayısıyla $P/B$ değişmelidir. Demek ki $P' \le B$'dir. $B$ komütatörlerden oluştuğu için $B \le P'$ de olur.

$A$'nın dışında merkezî bir $x$ elemanı olsaydı $P = A\langle x \rangle$ değişmeli olurdu. Demek ki $Z(P) \le A$ ve $Z(P) = C_A(t)$'dir. Şimdi $|P| = p|A| = p\,|B|\,|C_A(t)| = p\,|P'|\,|Z(P)|$ olur.

$M_{p^n}$ için $|P'| = p$ ve $|Z(P)| = p^{n-2}$'dir. $D_{2^{n-1}}$ için $|P'| = 2^{n-2}$ ve $|Z(P)| = 2$'dir. İki çarpım da $p^n$'dir.
:::

::: solution exr:pgrp-unitriangular
$M_k$, $j - i < k$ olan bütün yerlerinde sıfır bulunan bütün matrislerin kümesi olsun. O zaman $M_kM_l \subseteq M_{k+l}$ ve $N_k = 1 + M_k$'dir. $a \in M_k$ verilmişse $(1 + a)^{-1} = 1 - a + a^2 - \dots$, $N_k$'dedir ve $N_k$ çarpma altında kapalıdır. Demek ki $N_k$ bir alt gruptur. $a \in M_1$ olan $x = 1 + a$ ve $b \in M_k$ olan $y = 1 + b$ için
$$
[x, y] = 1 + (xy - yx)x^{-1}y^{-1} = 1 + (ab - ba)x^{-1}y^{-1} \in N_{k+1} .
$$
Demek ki $[U, N_k] \le N_{k+1}$'dir ve $\gamma_1(U) = N_1 = U$'dan tümevarımla $\gamma_k(U) \le N_k$ çıkar.

Öbür kapsama için $E_{ij}(a)$, köşegeninde birler, $(i, j)$ yerinde $a$ ve başka yerlerde sıfırlar olan matris olsun. $i < j < l$ için doğrudan bir hesap $[E_{ij}(a), E_{jl}(b)] = E_{il}(ab)$ verir. $N_{k+1}$ grubunu $l - i \ge k + 1$ olan $E_{il}(a)$'lar üretir, çünkü bir matrisin elemanları köşegen köşegen sıfırlanabilir. Böyle bir çift için $E_{il}(a) = [E_{i,i+1}(a), E_{i+1,l}(1)]$'dir ve ikinci matris $N_k$'dedir. $\gamma_k(U) = N_k$ ise $E_{il}(a) \in \gamma_{k+1}(U)$'dur, dolayısıyla $N_{k+1} \le \gamma_{k+1}(U)$ olur.

$\gamma_n(U) = N_n = 1$ ve $\gamma_{n-1}(U) = N_{n-1} \ne 1$ elde ederiz, dolayısıyla sınıf $n - 1$'dir.
:::

::: solution exr:pgrp-omega-class-two
$x^p = y^p = 1$ olsun. @prop:pgrp-class-two gereğince $[y, x]^p = [y^p, x] = 1$'dir. $p$ tek sayı olduğundan $p(p-1)/2$, $p$'nin bir katıdır. Demek ki $(xy)^p = x^py^p[y, x]^{p(p-1)/2} = 1$ olur. $x$'in tersi için de $(x^{-1})^p = 1$'dir. Demek ki bu elemanlar bir alt grup oluşturur.

$D_4$'te yansımalar için $x^2 = 1$'dir, ama yansımalar bütün grubu üretir ve 90 derecelik dönmenin mertebesi 4'tür.
:::

::: solution exr:pgrp-order-p-cubed
$P$, mertebesi $p^3$ olan ve değişmeli olmayan bir grup olsun. @lem:pgrp-basic gereğince merkez 1 değildir ve $P/Z(P)$ devirli değildir. Demek ki $|P/Z(P)| \ge p^2$ ve $|Z(P)| = p$'dir. Bölüm grubunun mertebesi $p^2$'dir ve devirli değildir. Mertebesi $p^2$ olan her grup gibi değişmelidir, dolayısıyla $\mathbb{Z}/p \times \mathbb{Z}/p$'dir. Demek ki $P$ ekstra özeldir. $n = 1$ ile @thm:pgrp-extraspecial gereğince her $p$ için böyle iki grup vardır. $p = 2$ için $2_+^{1+2}$ grubunda $x^2 = 1$'in $4 + 2 = 6$ çözümü vardır, dolayısıyla bu $D_4$'tür. Öbüründe, $2_-^{1+2} = Q_8$'de, $4 - 2 = 2$ çözüm vardır.
:::

::: solution exr:pgrp-outer-quaternion
Bir otomorfizma $V = Q_8/\{1, -1\} = \mathbb{F}_2^2$ üzerinde etki eder. Bu, bir $f : \operatorname{Aut}(Q_8) \to \mathrm{GL}_2(2)$ homomorfizması verir ve $\mathrm{GL}_2(2) \cong S_3$, sıfırdan farklı üç vektörü, yani $i$, $j$ ve $k$'nin sınıflarını permüte eder.

*Çekirdek.* Çekirdekteki bir otomorfizma $i$'yi $\pm i$'ye, $j$'yi $\pm j$'ye gönderir. Demek ki en çok dört tane vardır. İç otomorfizmalar değişmeli $V$ grubu üzerinde özdeşlik olarak etki eder ve bunlardan $|Q_8/Z(Q_8)| = 4$ tane vardır. Demek ki çekirdek, iç otomorfizmaların grubudur.

*Görüntü.* $j^2 = k^2 = -1$ ve $kj k^{-1} = j^{-1}$ olduğundan, $Q_8$'in bağıntıları gereğince $i \mapsto j$, $j \mapsto k$ bir otomorfizma tanımlar. Bu, üç sınıfı bir devir içinde permüte eder. $iji^{-1} = j^{-1}$ olduğundan $i \mapsto j$, $j \mapsto i$ de bir otomorfizma tanımlar. Bu, iki sınıfın yerlerini değiştirir. Demek ki $f$ örtendir.

Dolayısıyla $|\operatorname{Aut}(Q_8)| = 4 \cdot 6 = 24$'tür ve iç otomorfizmalara göre bölüm grubu $S_3$'tür.
:::

::: solution exr:pgrp-extraspecial-characters
$\chi$, indirgenemez bir temsilin karakteri olsun. Schur lemması, @thm:ssm-schur gereğince $Z = Z(P)$'nin $z$ üreteci, $\zeta^p = 1$ olan bir $\zeta$ sayısıyla etki eder.

$\zeta = 1$ ise $\chi$, değişmeli $P/Z$ grubunun bir karakteridir, dolayısıyla derecesi 1'dir. Böyle $p^{2n}$ karakter vardır.

$\zeta \ne 1$ olsun ve $x \in P$, $Z$'nin dışında olsun. @lem:pgrp-commutator-form gereğince bir $y$ için $[y, x] = z$, dolayısıyla $yxy^{-1} = zx$ olur. Eşlenik elemanların değeri aynıdır, dolayısıyla $\chi(x) = \chi(zx) = \zeta\chi(x)$ ve $\chi(x) = 0$ olur. $Z$ üzerinde $|\chi(c)| = \chi(1)$'dir. Ortogonallik bağıntıları, @thm:chor-orthogonality, şunu verir:
$$
1 = \langle \chi, \chi \rangle = \frac{1}{|P|}\sum_{c \in Z} |\chi(c)|^2 = \frac{p\,\chi(1)^2}{p^{1+2n}} .
$$
Demek ki $\chi(1) = p^n$'dir. @cor:chor-sum-squares gereğince bütün derecelerin karelerinin toplamı $|P|$'dir. Demek ki bu karakterlerin $N$ sayısı $p^{2n} + Np^{2n} = p^{1+2n}$ denklemini sağlar ve $N = p - 1$'dir.
:::

::: solution exr:pgrp-abelian-maximal
$A \ne B$, indeksi $p$ olan iki değişmeli alt grup olsun. O zaman $P = AB$'dir ve $D = A \cap B$'nin indeksi $p^2$'dir. $D$'nin elemanları $A$ ile ve $B$ ile değişmelidir, dolayısıyla $D \le Z(P)$'dir. $P/Z(P)$ devirli olmadığından $|P : Z(P)| \ge p^2$'dir. Demek ki $Z(P) = D$'dir ve $P/Z(P)$, mertebesi $p^2$ olan ve devirli olmayan bir gruptur, dolayısıyla $\mathbb{Z}/p \times \mathbb{Z}/p$'dir.

$C$, indeksi $p$ olan herhangi bir değişmeli alt grup olsun. $Z(P) \not\le C$ ise $P = CZ(P)$ değişmelidir ve bu yanlıştır. Demek ki $C$, $P/Z(P)$'nin mertebesi $p$ olan bir alt grubunun ters görüntüsüdür. Tersine, böyle bir ters görüntü bir $x$ için $Z(P)\langle x \rangle$'tir, dolayısıyla değişmelidir. $\mathbb{Z}/p \times \mathbb{Z}/p$ grubunun mertebesi $p$ olan $p + 1$ alt grubu vardır. Demek ki indeksi $p$ olan iki değişmeli alt grup varsa bunlardan tam olarak $p + 1$ tane vardır.

$p = 2$ için $D_4 \circ D_4$ grubunda hiç yoktur, çünkü değişmeli bir alt grubun en çok $2^3$ elemanı vardır. $D_8$ grubunda bir, $D_4$'te üç tane vardır.
:::

::: solution exr:pgrp-baer
1. $\{x, y\} = \frac12b(x, y)$ yazın. O zaman $b(x + y, x + y) = 0$ olduğundan $\{y, x\} = -\{x, y\}$'dir. Her $\{\{x, y\}, w\}$ ifadesi 0'dır. Demek ki
$$
(xy)w = x + y + \{x, y\} + w + \{x, w\} + \{y, w\} = x(yw) .
$$
0 elemanı birim elemandır ve $b(x, -x) = 0$ olduğundan $-x$, $x$'in tersidir. Tümevarımla $x^k = kx$'tir, dolayısıyla $x^p = 0$, yani birim elemandır. $xy = b(x, y) \cdot (yx)$'tir: $b(b(x, y), \cdot) = 0$ olduğundan sağ taraf $b(x, y) + y + x + \{y, x\}$'tir ve $b(x, y) - \{x, y\} = \{x, y\}$'dir. Demek ki bu grupta $x$ ile $y$'nin komütatörü $b(x, y)$'dir. Bütün elemanlarla değişmelidir, dolayısıyla sınıf en çok 2'dir.

2. $c(x, y) = [x, y]^{1/2}$ yazın. Komütatörler merkezî ve çift doğrusaldır ve $[x, y]^p = [x^p, y] = 1$'dir. Demek ki $c$ de çift doğrusaldır ve $c(y, x) = c(x, y)^{-1}$'dir. O zaman $x + y = xy\,c(x, y)^{-1}$ ve
$$
y + x = yx\,c(y, x)^{-1} = xy\,[x, y]^{-1}c(x, y) = xy\,c(x, y)^{-1} = x + y .
$$
Hem $(x + y) + w$ hem $x + (y + w)$, $xyw\,c(x, y)^{-1}c(x, w)^{-1}c(y, w)^{-1}$'dir. Demek ki $+$, birim elemanı 1 olan, değişmeli bir grup işlemidir. $c(x, x) = 1$ olduğundan $x$'in $k$ kez kendisiyle toplamı $x^k$'dir. Demek ki $px = x^p = 1$'dir ve $P$, $\mathbb{F}_p$ üzerinde bir vektör uzayıdır. $b(x, y) = [x, y]$ dönüşümü toplamsaldır: $[x + x', y] = [xx', y] = [x, y][x', y]$'dir ve merkezî elemanlar için çarpım toplamdır. 1 sıfır vektörü olmak üzere $b(x, x) = 1$ ve $b(b(x, y), w) = 1$'dir.

3. Bir $P$ grubundan başlayın. Madde 2'deki çift için madde 1'deki çarpım, $c(x, y)$ merkezî olduğundan, $x + y + \frac12b(x, y) = (xy\,c(x, y)^{-1}) + c(x, y) = xy$'dir. Bir Baer çiftinden başlayın. Grubunda $[x, y] = b(x, y)$ ve $[x, y]^{1/2} = \{x, y\}$'dir. Demek ki madde 2'deki toplam $xy \cdot (-\{x, y\}) = x + y + \{x, y\} - \{x, y\} = x + y$'dir.
:::

::: solution exr:pgrp-sylow-p-squared
Taban grubuna $B = (\mathbb{Z}/p)^p$ yazın ve $t$ üstteki $\mathbb{Z}/p$'yi üretsin. $t$ elemanı koordinatları bir devir içinde permüte eder. Demek ki $B$, $R = \mathbb{F}_p[t]/(t^p - 1)$'in toplamsal grubudur ve $t$, $t$ ile çarpma olarak etki eder. $p$ karakteristiğinde $t^p - 1 = (t - 1)^p$'dir. Demek ki $0 \le i \le p$ için $(t - 1)^iR$ idealleri, her adımının indeksi $p$ olan bir zincir oluşturur.

Toplamsal yazılan $b \in B$ için $[t, b] = tb - b = (t - 1)b$'dir. $(t - 1)R$ grubu $P$'de normaldir ve $t$, $R/(t-1)R$ üzerinde özdeşlik olarak etki ettiğinden $P/(t - 1)R$ değişmelidir. Demek ki $\gamma_2(P) = (t - 1)R$'dir. Bir $i \ge 2$ için $\gamma_i(P) = (t - 1)^{i-1}R$ olduğunu varsayalım. $P$'nin bir elemanı, $a \in B$ olmak üzere $at^k$'dir ve $[at^k, b] = (t^k - 1)b$, $(t - 1)b$'nin bir katıdır. Demek ki $\gamma_{i+1}(P) = (t - 1)^iR$'dir. Bu grup $i = p$ için 0'dır, $i = p - 1$ için 0 değildir. Demek ki sınıf $p$'dir. $|P| = p^{p+1}$ olduğundan grup maksimal sınıflıdır.
:::

::: solution exr:pgrp-higman-numbers
$\mathbb{F}_2$ üzerinde boyutu $m$ olan bir uzayda koboyutu $s$ olan alt uzayların sayısı $\prod_{i=0}^{s-1} (2^{m-i} - 1)/(2^{i+1} - 1)$'dir. `examples/A15/pgroup` içindeki `Higman` fonksiyonu $\lceil N/|\mathrm{GL}_r(2)| \rceil$ tam sayılarını toplar.

| $n$ | en iyi $r$ | bütün $r$'ler için toplam | mertebesi $2^n$ olan gruplar |
| --- | --- | --- | --- |
| 1 | 1 | 1 | 1 |
| 2 | 1 ve 2 | 2 | 2 |
| 3 | 2 | 3 | 5 |
| 4 | 2 | 4 | 14 |
| 5 | 3 | 7 | 51 |
| 6 | 4 | 20 | 267 |
| 7 | 4 | 339 | 2328 |
| 8 | 5 | 23 646 | 56 092 |
| 9 | 5 | 8 445 532 | 10 494 213 |
| 10 | 6 | 48 675 385 828 | 49 487 367 289 |
| 11 | 7 | 1 773 495 872 887 972 | bilinmiyor |
| 12 | 7 | 1 057 757 010 876 089 922 270 | bilinmiyor |

@thm:pgrp-higman ispatı gereğince her toplam, grup sayısı için bir alt sınırdır. 1024 mertebesi için gerçek sayının $\%98$'inden fazladır. $2^{11}$ mertebesi için yöntem en az 1 773 495 872 887 972 grup verir. Bu, @sec:pgrp-opening kısmındaki 1 774 274 800 863 737 sınırının binde birinden daha az altındadır.
:::

::: solution exr:pgrp-lean-frattini
Grup sonludur, bu yüzden $H$ bir $M$ maksimal alt grubunun içindedir. Frattini alt grubu da $M$'nin içindedir. Demek ki ikisi de $M$'nin içindedir ve $G$'yi üretmezler.

```lean
import Mathlib

theorem sup_frattini_ne_top {G : Type*} [Group G] [Finite G]
    (H : Subgroup G) (hH : H ≠ ⊤) : H ⊔ frattini G ≠ ⊤ := by
  -- a maximal subgroup M that contains H
  obtain ⟨M, hM, hHM⟩ := (eq_top_or_exists_le_coatom H).resolve_left hH
  intro h
  have hle : H ⊔ frattini G ≤ M := sup_le hHM (frattini_le_coatom hM)
  exact hM.1 (top_le_iff.mp (h ▸ hle))
```
:::
