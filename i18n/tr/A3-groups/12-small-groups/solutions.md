---
title: Çözümler
source: content/A3-groups/12-small-groups/solutions.md
source_hash: "ba5e6501"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cls-tools
1. $\mathbb{Z}/6$ içinde $0$'ın mertebesi 1, $3$'ün mertebesi 2, $2$ ve $4$'ün mertebesi 3, $1$ ve $5$'in mertebesi 6'dır. Profil $1{:}1 \ 2{:}1 \ 3{:}2 \ 6{:}2$'dir. $S_3$ içinde üç transpozisyonun mertebesi 2, iki 3-devrin mertebesi 3'tür, bu yüzden profil $1{:}1 \ 2{:}3 \ 3{:}2$'dir.
2. $0$ dışındaki her elemanın mertebesi 2'dir, bu yüzden profil $1{:}1 \ 2{:}7$'dir.
3. $8 = 2^3$ için $p(3) = 3$ grup vardır: $\mathbb{Z}/8$, $\mathbb{Z}/4 \times \mathbb{Z}/2$ ve $(\mathbb{Z}/2)^3$. $12 = 2^2 \cdot 3$ için $p(2) \cdot p(1) = 2$ grup vardır: $\mathbb{Z}/4 \times \mathbb{Z}/3 \cong \mathbb{Z}/12$ ve $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/3 \cong \mathbb{Z}/2 \times \mathbb{Z}/6$.
:::

::: answer chk:cls-prime-squares
1. $\mathbb{Z}/25$ içinde 5'in dört katı olan $5, 10, 15, 20$ elemanlarının mertebesi 5'tir ve $0$ dışındaki diğer 20 elemanın mertebesi 25'tir. Profil $1{:}1 \ 5{:}4 \ 25{:}20$'dir. $\mathbb{Z}/5 \times \mathbb{Z}/5$ içinde $0$ dışındaki her elemanın mertebesi 5'tir, bu yüzden profil $1{:}1 \ 5{:}24$'tür.
2. $U(10) = \{1, 3, 7, 9\}$ ve $3^2 = 9$, $3^4 = 81 = 1$, yani $3$'ün mertebesi 4'tür ve $U(10) \cong \mathbb{Z}/4$. $U(12) = \{1, 5, 7, 11\}$ içinde $25$, $49$ ve $121$ karelerinin hepsi $1$'dir, yani $U(12) \cong \mathbb{Z}/2 \times \mathbb{Z}/2$.
3. Mertebesi $p$ olan $p^2 - 1$ eleman vardır ve mertebesi $p$ olan her alt grup bunlardan $p - 1$ tanesini içerir. Mertebesi $p$ olan iki farklı alt grup yalnızca $0$'da kesişir. Böylece $(p^2 - 1)/(p - 1) = p + 1$ alt grup vardır.
:::

::: answer chk:cls-pq
1. $3 \mid 6$ olan $21 = 3 \cdot 7$, $3 \mid 12$ olan $39 = 3 \cdot 13$ ve $5 \mid 10$ olan $55 = 5 \cdot 11$ için değişmeli olmayan bir grup vardır. $15$, $33$ ve $35$ için $3 \nmid 4$, $3 \nmid 10$ ve $5 \nmid 6$ olduğundan bu mertebelerdeki her grup devirlidir.
2. $s r s^{-1} = r^{-1} = r^4$, yani $k = -1$ ya da $k = 4$.
3. $U(11)$ mertebesi 10 olan devirli bir gruptur. Mertebesi 2 olan eleman $10 = -1$'dir. Mertebesi 5 olan elemanlar $3, 4, 5, 9$'dur: örneğin $3^5 = 243 = 22 \cdot 11 + 1$.
:::

::: answer chk:cls-order-eight
1. Birim elemanın mertebesi 1'dir, yarım dönüşün ve dört yansımanın mertebesi 2'dir, $90^\circ$ ve $270^\circ$'lik çeyrek dönüşlerin mertebesi 4'tür. Profil $1{:}1 \ 2{:}5 \ 4{:}2$'dir.
2. $(i j)^2 = k^2 = -1$. $i j i^{-1} = k (-i) = -k i = -j$. $k j = -i$.
3. $U(24) = \{1, 5, 7, 11, 13, 17, 19, 23\}$. Her kare 24 modülünde $1$'dir: $25 = 24 + 1$, $49 = 2 \cdot 24 + 1$, $121 = 5 \cdot 24 + 1$, $169 = 7 \cdot 24 + 1$, $289 = 12 \cdot 24 + 1$, $361 = 15 \cdot 24 + 1$ ve $529 = 22 \cdot 24 + 1$. Yani profil $1{:}1 \ 2{:}7$'dir ve $U(24) \cong (\mathbb{Z}/2)^3$.
:::

::: answer chk:cls-order-twelve
1. $60^\circ$'lik $r$ dönüşünün mertebesi 6'dır. Dönmelerin mertebeleri $1, 6, 3, 2, 3, 6$'dır ve altı yansımanın mertebesi 2'dir. Yani hiçbir elemanın mertebesi 4 değildir.
2. $(b y)^2 = b (y b y^{-1}) y^2 = b b^{-1} y^2 = y^2$. $y^2$'nin mertebesi 2 olduğundan $b y$'nin mertebesi 4'tür.
3. $\mathbb{Z}/12$ ve $\mathbb{Z}/2 \times \mathbb{Z}/6$ içinde her alt grup normaldir. $A_4$ içinde Sylow 2-alt grubu normaldir, bunu @sec:cls-order-twelve gösterir. $D_6$ içinde $i = 0, 1, 2$ için $\{e, r^3, s r^i, s r^{i+3}\}$ biçiminde üç Sylow 2-alt grubu vardır. $\mathrm{Dic}_3$ içinde $b y b^{-1} = b^2 y$ elemanı $\langle y \rangle$ içinde değildir. Yani cevap $\mathbb{Z}/12$, $\mathbb{Z}/2 \times \mathbb{Z}/6$ ve $A_4$'tür.
:::

::: answer chk:cls-table
1. $D_5$, profili $1{:}1 \ 2{:}5 \ 5{:}4$.
2. Mertebesi 12 olan gruplar arasında yalnızca $\mathbb{Z}/12$ ve $\mathrm{Dic}_3$ grubunun mertebesi 2 olan tek bir elemanı vardır ve yalnızca $\mathbb{Z}/12$ grubunun mertebesi 12 olan bir elemanı vardır. Yani grup $\mathrm{Dic}_3$'tür.
3. $D_3$, $D_5$, $D_7$ ve $A_4$.
:::

::: answer chk:cls-beyond
1. $32 = 2^5$ için $p(5) = 7$ değişmeli grup vardır. $24 = 2^3 \cdot 3$ için $p(3) \cdot p(1) = 3$ değişmeli grup vardır.
2. $y x y^{-1} = x^{-1}$ ve $x$'in mertebesi 4 olduğundan $x^{-1} \neq x$. Yani $y x \neq x y$.
3. Binom teoremine göre $(1 + p)^k = 1 + k p + \binom{k}{2} p^2 + \dots \equiv 1 + k p \pmod{p^2}$. Bu, ancak ve ancak $p \mid k$ olduğunda $p^2$ modülünde $1$'dir, yani $1 + p$'nin mertebesi $p$'dir.
:::

## Alıştırmalar

::: solution exr:cls-name-units
1. $U(7)$ içinde $6$'nın mertebesi 2, $2$ ve $4$'ün mertebesi 3, $3$ ve $5$'in mertebesi 6'dır. $U(9) = \{1, 2, 4, 5, 7, 8\}$ içinde $8$'in mertebesi 2, $4$ ve $7$'nin mertebesi 3, $2$ ve $5$'in mertebesi 6'dır. İkisinin de profili $1{:}1 \ 2{:}1 \ 3{:}2 \ 6{:}2$'dir, yani ikisi de $\mathbb{Z}/6$'dır.
2. $U(15)$ içinde $4, 11, 14$ elemanlarının mertebesi 2, $2, 7, 8, 13$ elemanlarının mertebesi 4'tür. $U(16)$ içinde $7, 9, 15$ elemanlarının mertebesi 2, $3, 5, 11, 13$ elemanlarının mertebesi 4'tür. İkisinin de profili $1{:}1 \ 2{:}3 \ 4{:}4$'tür, yani ikisi de $\mathbb{Z}/4 \times \mathbb{Z}/2$'dir.
:::

::: solution exr:cls-name-shapes
1. Dönmeler, birim eleman ile karşılıklı yüzlerin merkezlerinden geçen üç eksen etrafındaki yarım dönüşlerdir. Yarım dönüşlerin mertebesi 2'dir, yani grup $\mathbb{Z}/2 \times \mathbb{Z}/2$'dir.
2. $r = (1\ 2\ 3\ 4)$ ve $s = (1\ 3)$ olsun. O zaman $s r s^{-1} = (3\ 2\ 1\ 4) = r^{-1}$ ve $s \notin \langle r \rangle$. Yani grup, mertebesi 8 olan ve değişmeli olmayan $\{r^i s^j\}$ kümesidir. Mertebesi 2 olan $s$ ve $r^2$ elemanları vardır, bu yüzden $Q_8$ değildir ve @thm:cls-order-eight gereğince $D_4$'tür.
3. Tersinir bir matrisin birinci sütunu $0$ dışındaki 3 vektörden biridir ve ikinci sütun, birincinin germesi dışındaki 2 vektörden biridir. Yani grubun 6 elemanı vardır. $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ ve $\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$ matrisleri değişmeli değildir, bu yüzden grup @prop:cls-2p gereğince $D_3 \cong S_3$'tür.
:::

::: solution exr:cls-profiles-ten
$D_5$ grubunun profili $1{:}1 \ 2{:}5 \ 5{:}4$'tür, $\mathbb{Z}/10$ grubunun profili ise $1{:}1 \ 2{:}1 \ 5{:}4 \ 10{:}4$'tür. $\mathbb{Z}/2 \times \mathbb{Z}/5$ içinde $(a, b)$'nin mertebesi, $a$ ve $b$'nin mertebelerinin en küçük ortak katıdır. Yani $(1, 0)$'ın mertebesi 2'dir, $b \neq 0$ olan dört $(0, b)$'nin mertebesi 5'tir ve $b \neq 0$ olan dört $(1, b)$'nin mertebesi 10'dur. Profil $\mathbb{Z}/10$'unkidir ve $(1, 1)$ grubu üretir, dolayısıyla $\mathbb{Z}/2 \times \mathbb{Z}/5 \cong \mathbb{Z}/10$.
:::

::: solution exr:cls-count-orders
22 ve 26 mertebelerinin her birinde, @prop:cls-2p gereğince iki grup vardır: $\mathbb{Z}/2p$ ve $D_p$. 25 mertebesinde, @prop:cls-p-squared gereğince iki grup vardır: $\mathbb{Z}/25$ ve $\mathbb{Z}/5 \times \mathbb{Z}/5$. 33 ve 35 mertebelerinin her birinde, $3 \nmid 10$ ve $5 \nmid 6$ olduğundan @thm:cls-pq teoreminin 1. maddesi gereğince bir grup vardır. 39 mertebesinde, $3 \mid 12$ olduğundan 2. madde gereğince iki grup vardır.
:::

::: solution exr:cls-order-nine
$e$ dışındaki her elemanın mertebesi 3'tür, bu yüzden $H = \langle a \rangle$ grubunun mertebesi 3 ve indeksi 3'tür. 3, 9'u bölen en küçük asaldır, bu yüzden @cor:act-smallest-prime-index gereğince $H$ normaldir. $b \in G$ için $c_b(h) = b h b^{-1}$ dönüşümü o zaman $H$'nin bir otomorfizmasıdır. $b^3 = e$ olduğundan $c_b^3 = c_{b^3} = \mathrm{id}$, yani $c_b$'nin mertebesi 3'ü böler. $H \cong \mathbb{Z}/3$ grubunun bir otomorfizması bir üreteci bir üretece götürür, yani $\operatorname{Aut}(H)$ grubunun $x \mapsto x$ ve $x \mapsto -x$ olmak üzere iki elemanı vardır (@prop:hom-aut-cyclic). $c_b$'nin mertebesi hem 2'yi hem 3'ü böler, bu yüzden $c_b$ birim dönüşümdür ve $b a = a b$. $a$ ve $b$ keyfî olduğundan $G$ değişmelidir.
:::

::: solution exr:cls-order-21
$G$ içinde çarpım $(a, i)(c, j) = (a + 2^i c, \ i + j)$'dir.

1. $U(7)$ içinde $2^3 = 8 = 1$ ve $2 \neq 1$, yani $2$'nin mertebesi 3'tür ve $j \mapsto (x \mapsto 2^j x)$ dönüşümü $\mathbb{Z}/3$'ten $\operatorname{Aut}(\mathbb{Z}/7)$'ye bir homomorfizmadır. $(0, 1)(1, 0) = (2, 1)$ ve $(1, 0)(0, 1) = (1, 1)$ olduğundan $G$ değişmeli değildir.
2. $k = 2^j$ olsun. O zaman $(a, j)^3 = ((1 + k + k^2) a, \ 3j) = ((1 + k + k^2) a, 0)$. $j \neq 0$ ise $k \neq 1$ ve $\mathbb{Z}/7$ içinde $(k - 1)(1 + k + k^2) = k^3 - 1 = 0$, yani $1 + k + k^2 = 0$ ve $(a, j)$'nin mertebesi 3'tür. $a \neq 0$ olan altı $(a, 0)$ elemanının mertebesi 7'dir. Profil $1{:}1 \ 3{:}14 \ 7{:}6$'dır.
3. $G'$ içinde çarpım $(a, i)(c, j) = (a + 4^i c, \ i + j)$'dir. $f(a, j) = (a, 2j)$ olsun. O zaman $f(a, i) f(c, j) = (a + 2^{2i} c, \ 2i + 2j) = f(a + 4^i c, \ i + j)$, yani $f$ bir homomorfizmadır. $2$, 3 modülünde tersinir olduğundan $f$ birebir örtendir. Yani $G' \cong G$.
:::

::: solution exr:cls-tell-twelve
$D_6$ grubunun mertebesi 2 olan 7 elemanı (yarım dönüş ve altı yansıma), mertebesi 3 olan 2 elemanı ve $\{e, r^3\}$ merkezi vardır. $A_4$ grubunun mertebesi 2 olan 3, mertebesi 3 olan 8 elemanı ve $\{e\}$ merkezi vardır. $\mathrm{Dic}_3$ grubunun mertebesi 2 olan 1, mertebesi 3 olan 2 elemanı ve $\{e, y^2\}$ merkezi vardır. Mertebesi 2 olan elemanların sayısı üçünü birbirinden ayırır. Mertebesi 3 olan elemanların sayısı ve merkez yalnızca $A_4$'ü diğer ikisinden ayırır.
:::

::: solution exr:cls-two-p
Mertebesi 2 olan bir eleman, mertebesi 2 olan bir alt grup üretir. Bu alt grup bir Sylow 2-alt grubudur ve böyle her alt grup mertebesi 2 olan tek bir eleman içerir. Yani mertebesi 2 olan elemanların sayısı $n_2$'dir. @thm:syl-third gereğince $n_2$, $p$'yi böler, bu yüzden $n_2 = 1$ ya da $n_2 = p$.

Mertebesi 2 olan tek eleman $t$ olsun. Her $g$ için $g t g^{-1}$ elemanının mertebesi 2'dir, yani o $t$'dir ve $t$ merkezdedir. @thm:act-cauchy gereğince mertebesi $p$ olan bir $r$ elemanı vardır. O zaman $(r t)^j = r^j t^j$ ve bu, yalnızca $p \mid j$ ve $2 \mid j$ olduğunda $e$'dir. Yani $r t$'nin mertebesi $2p$'dir ve $G$ devirlidir.
:::

::: solution exr:cls-matrices
1. $A$, $90^\circ$'lik dönmedir ve $B$, birinci eksene göre yansımadır. $B A B^{-1} = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} = A^{-1}$, yani grup 8 elemanlı $\{A^i B^j\}$ kümesidir, bir karenin simetrileridir. Bu $D_4$'tür ve profili $1{:}1 \ 2{:}5 \ 4{:}2$'dir: $A^2$, $B$, $AB$, $A^2 B$ ve $A^3 B$'nin mertebesi 2, $A$ ve $A^3$'ün mertebesi 4'tür.
2. $I^2 = J^2 = -1$, $I J = \begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix}$ ve $(I J)^2 = -1$, ayrıca $J I J^{-1} = I^{-1}$. Yani grup $\{\pm 1, \pm I, \pm J, \pm I J\}$ kümesidir; mertebesi 2 olan tek eleman $-1$, mertebesi 4 olan altı eleman vardır. Profil $1{:}1 \ 2{:}1 \ 4{:}6$'dır ve grup $Q_8$'dir.
:::

::: solution exr:cls-compute
`All()` üzerinde bir döngü 28 satırı yazdırır. Her profil, merkez ve alt grup sayısı tabloyla uyuşur, örneğin `Dic_3` için `1:1 2:1 3:2 4:6 6:2`, merkez 2 ve 8 alt grup çıkar. Paketin `TestPairwise` testi aynı mertebedeki ikililer üzerinde `Isomorphism` çalıştırır ve hiçbir izomorfizma bulmaz. 3. madde için $U(21)$'in 12 elemanını $0, \dots, 11$ olarak numaralandırın ve tabloyu 21 modülünde çarparak doldurun. `Isomorphism`, $\mathbb{Z}/2 \times \mathbb{Z}/6$'ya bir dönüşüm bulur ve $\mathbb{Z}/12$'ye hiçbir dönüşüm bulmaz. Bu, $U(21) \cong U(3) \times U(7) \cong \mathbb{Z}/2 \times \mathbb{Z}/6$ ile ve $1{:}1 \ 2{:}3 \ 3{:}2 \ 6{:}6$ profiliyle uyuşur.
:::

::: solution exr:cls-pq-choice
@prop:fab-field-cyclic gereğince $U(q)$ mertebesi $q - 1$ olan devirli bir gruptur, bu yüzden mertebesi $p$ olan tek bir alt grubu vardır (@thm:cos-cyclic-subgroups). Bu alt grup $\langle b \rangle$'dir ve $c$'yi içerir, yani $1 \leq j < p$ için $c = b^j$. $G_b$ ve $G_c$ iki grup olsun. $f : G_c \to G_b$ dönüşümünü $f(a, s) = (a, j s)$ ile tanımlayın. $G_c$ içinde $(a, s)(a', t) = (a + c^s a', \ s + t)$. O zaman
$$ f(a, s) f(a', t) = (a + b^{j s} a', \ j s + j t) = (a + c^s a', \ j (s + t)) = f((a, s)(a', t)) . $$
Yani $f$ bir homomorfizmadır. $j$, $p$ modülünde tersinir olduğundan birebir örtendir.
:::

::: solution exr:cls-abelian-p-cubed
$\mathbb{Z}/p^3$ içinde $p x = 0$ denkleminin çözümleri $p^2$'nin $p$ tane katıdır. $\mathbb{Z}/p^2 \times \mathbb{Z}/p$ içinde çözümler, $u$'su $p$'nin katı olan $(u, v)$ ikilileridir ve bu $p \cdot p = p^2$ eleman verir. $(\mathbb{Z}/p)^3$ içinde her eleman bir çözümdür, yani $p^3$ eleman vardır. Bir izomorfizma, $p x = 0$ çözümlerini çözümlere götürür, bu yüzden üç grubun hiçbir ikisi izomorf değildir. @thm:fab-structure gereğince mertebesi $p^3$ olan bir değişmeli grup, asal kuvvet mertebeli devirli grupların çarpımıdır. Bunların mertebeleri çarpımı $p^3$ olan $p$ kuvvetleridir, yani üsler $3$, $2 + 1$ ve $1 + 1 + 1$ bölüntülerinden biridir ve bunlar üç grubu verir.
:::

::: solution exr:cls-dic3-order
$x a x^{-1} = a^{-1}$ bağıntısı $x a^m = a^{-m} x$ verir, yani bir kelimedeki her $x$'i her $a$'nın sağına taşıyabilirsiniz. Ayrıca $x^4 = a^6 = e$, yani $x^{-1} = x^3$ ve $x^2 = a^3$ olduğundan $x$'in her kuvveti $n \leq 1$ için $a^{3m} x^n$ biçimine iner. Sonra $a^6 = e$, $a$'nın kuvvetini indirger. Yani her eleman $0 \leq m < 6$ ve $n \leq 1$ için $a^m x^n$ biçimindedir ve $|G| \leq 12$. @sec:cls-order-twelve kısmına göre von Dyck teoremi, $G$'den $\mathrm{Dic}_3$'e $a \mapsto b y^2$ ve $x \mapsto y$ olan bir homomorfizma verir. Görüntüsü $y$'yi ve $b = (b y^2) y^{-2}$'yi içerir, bu yüzden örtendir ve $|G| \geq 12$. Yani $|G| = 12$ ve homomorfizma bir izomorfizmadır.
:::

::: solution exr:cls-twelve-no-six
1. Dört Sylow 3-alt grubunun her birinin mertebesi 3 olan iki elemanı vardır ve bu alt grupların herhangi ikisi yalnızca $e$'de kesişir. Yani bunlarda mertebesi 3 olan 8 eleman vardır ve mertebesi 3 olan her eleman bir Sylow 3-alt grubu üretir.
2. Bir Sylow 2-alt grubunun 4 elemanı vardır ve bunların hiçbirinin mertebesi 3 değildir. Yani o, mertebesi 3 olmayan dört elemandan oluşur. Her Sylow 2-alt grubu bu kümedir, bu yüzden $n_2 = 1$ ve o normaldir.
3. $g$'nin mertebesi 6 ve $P = \langle g^2 \rangle$ (mertebesi 3) olsun. $g$ elemanı $g^2$ ile değişmelidir, yani $\langle g \rangle \subseteq N_G(P)$ ve $|N_G(P)| \geq 6$. Ama @thm:syl-third gereğince $|N_G(P)| = 12 / n_3 = 3$. Bu bir çelişkidir.
:::

::: solution exr:cls-abelianization
$\mathbb{Z}/12$ ve $\mathbb{Z}/2 \times \mathbb{Z}/6$ değişmeli grupları için $G' = \{e\}$ ve $G/G' = G$.

$A_4$ için $V = \{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$ alın. $V$'ye göre bölüm grubunun mertebesi 3'tür, yani değişmelidir ve @prop:hom-abelianization gereğince $A_4' \subseteq V$. $A_4'$ normaldir ve $\{e\}$ değildir. $(1\ 2\ 3)$ ile eşleme, $V$'nin mertebesi 2 olan üç elemanını bir devir içinde hareket ettirir, bu yüzden mertebesi 2 olan hiçbir alt grup normal değildir. Yani $A_4' = V$ ve $A_4 / A_4' \cong \mathbb{Z}/3$.

$D_6$ için $s r s^{-1} r^{-1} = r^{-2}$, yani $\langle r^2 \rangle \subseteq D_6'$. $D_6 / \langle r^2 \rangle$ içinde $r$ ve $s$'nin görüntülerinin mertebesi 2'dir ve bunlar değişmelidir, çünkü $s r s^{-1} = r^{-1} = r \cdot r^{-2}$. Yani bölüm grubu değişmelidir, $D_6' = \langle r^2 \rangle$ olur ve mertebesi 3'tür ve $D_6 / D_6' \cong \mathbb{Z}/2 \times \mathbb{Z}/2$.

$\mathrm{Dic}_3$ için $y b y^{-1} b^{-1} = b^{-2} = b$, yani $\langle b \rangle \subseteq \mathrm{Dic}_3'$. $\langle b \rangle$'ye göre bölüm grubu, $\langle y \rangle$'nin görüntüsüdür; bu $\mathbb{Z}/4$'tür ve değişmelidir. Yani $\mathrm{Dic}_3' = \langle b \rangle$ ve $\mathrm{Dic}_3 / \mathrm{Dic}_3' \cong \mathbb{Z}/4$.

$\mathbb{Z}/3$, $\mathbb{Z}/2 \times \mathbb{Z}/2$ ve $\mathbb{Z}/4$ bölüm gruplarının hiçbir ikisi izomorf değildir, bu yüzden $A_4$, $D_6$ ve $\mathrm{Dic}_3$ gruplarını birbirinden ayırırlar.
:::

::: solution exr:cls-sixteen-compute
Profiller şunlardır:

| grup | profil | merkez | alt gruplar |
| --- | --- | --- | --- |
| $\mathbb{Z}/16$ | $1{:}1 \ 2{:}1 \ 4{:}2 \ 8{:}4 \ 16{:}8$ | 16 | 5 |
| $\mathbb{Z}/8 \times \mathbb{Z}/2$ | $1{:}1 \ 2{:}3 \ 4{:}4 \ 8{:}8$ | 16 | 11 |
| $\mathbb{Z}/4 \times \mathbb{Z}/4$ | $1{:}1 \ 2{:}3 \ 4{:}12$ | 16 | 15 |
| $\mathbb{Z}/4 \times (\mathbb{Z}/2)^2$ | $1{:}1 \ 2{:}7 \ 4{:}8$ | 16 | 27 |
| $(\mathbb{Z}/2)^4$ | $1{:}1 \ 2{:}15$ | 16 | 67 |
| $D_4 \times \mathbb{Z}/2$ | $1{:}1 \ 2{:}11 \ 4{:}4$ | 4 | 35 |
| $Q_8 \times \mathbb{Z}/2$ | $1{:}1 \ 2{:}3 \ 4{:}12$ | 4 | 19 |
| `Twist(8, 2, 3)` | $1{:}1 \ 2{:}5 \ 4{:}6 \ 8{:}4$ | 2 | 15 |
| `Twist(8, 2, 5)` | $1{:}1 \ 2{:}3 \ 4{:}4 \ 8{:}8$ | 4 | 11 |
| `Twist(8, 2, 7)` $= D_8$ | $1{:}1 \ 2{:}9 \ 4{:}2 \ 8{:}4$ | 2 | 19 |
| `Twist(4, 4, 3)` | $1{:}1 \ 2{:}3 \ 4{:}12$ | 4 | 15 |

1. Sekiz farklı profil vardır. $\mathbb{Z}/8 \times \mathbb{Z}/2$ ve `Twist(8, 2, 5)` bir profili paylaşır. $\mathbb{Z}/4 \times \mathbb{Z}/4$, $Q_8 \times \mathbb{Z}/2$ ve `Twist(4, 4, 3)` bir başkasını paylaşır.
2. İlk ikilide merkezler 16 ve 4 elemanlıdır. Üçlüde $\mathbb{Z}/4 \times \mathbb{Z}/4$ grubunun merkezi 16 elemanlıdır, diğer ikisinin 4 elemanlıdır ve $Q_8 \times \mathbb{Z}/2$ grubunun 19 alt grubu varken `Twist(4, 4, 3)` grubunun 15'tir. Yani on bir grubun hiçbir ikisi izomorf değildir. Üç grup daha, mertebesi 16 olan on dördü tamamlar.
:::

::: solution exr:cls-p-cubed
1. @prop:act-p-group-center gereğince $Z(G) \neq \{e\}$ ve $Z(G) \neq G$. $|Z(G)| = p^2$ ise $G/Z(G)$'nin mertebesi $p$'dir, yani devirlidir ve @exr:hom-center-cyclic-quotient gereğince $G$ değişmelidir. Yani $|Z(G)| = p$. O zaman $G/Z(G)$'nin mertebesi $p^2$'dir ve devirli değildir, bu yüzden @prop:cls-p-squared gereğince $\mathbb{Z}/p \times \mathbb{Z}/p$'dir.
2. $G/Z(G)$ değişmelidir, bu yüzden $[x, y]$ birim elemana gider ve $Z(G)$ içindedir. $c = [y, x]$ olsun, yani $y x y^{-1} = c x$ ve $y^n x = c^n x y^n$. Tümevarımla $(x y)^{n+1} = x^n y^n c^{n(n-1)/2} x y = x^{n+1} y^{n+1} c^{n(n+1)/2}$. $n = p$ için $c^p = e$ ve $p - 1$ çift olduğundan $p$, $p(p - 1)/2$'yi böler. Yani $(x y)^p = x^p y^p$. $G/Z(G)$'nin üssü $p$ olduğundan $x^p \in Z(G)$, yani $x \mapsto x^p$ dönüşümü $Z(G)$'ye bir homomorfizmadır.
3. $z = [x, y]$ olsun. $z = e$ ise $x$ ve $y$ değişmelidir ve $x$, $y$ ile $Z(G)$ tarafından üretilen $G$ değişmelidir. Yani $z \neq e$ ve $Z(G) = \langle z \rangle$. O zaman $\langle x, y \rangle$, $Z(G)$'yi içerir ve $G/Z(G)$'ye örten biçimde gider, yani $G$'dir. $x^p = y^p = z^p = e$, $z = x y x^{-1} y^{-1}$ ve $z$'nin merkezî olması bağıntıları her kelimeyi $x^a y^b z^c$ biçiminde yazmanızı sağlar, bu yüzden sunumla verilen grubun en çok $p^3$ elemanı vardır. $U_3(\mathbb{F}_p)$ içinde $a = 1$ olan $X$ ve $b = 1$ olan $Y$ matrislerinin komütatörü $c = 1$ olan $Z$'dir ve aynı bağıntıları sağlarlar (@exr:act-heisenberg). Von Dyck teoremi gereğince sunumla verilen grup hem $G$'ye hem $U_3(\mathbb{F}_p)$'ye örten biçimde gider ve ikisinin de mertebesi $p^3$'tür. Yani iki dönüşüm de izomorfizmadır ve $G \cong U_3(\mathbb{F}_p)$.
4. Bir $a$ için $a^p \neq e$ ve $G$ devirli olmadığından $a$'nın mertebesi $p^2$'dir. $N = \langle a \rangle$ indeksi $p$ olduğundan normaldir. $x \mapsto x^p$ dönüşümünün görüntüsü $a^p \neq e$'yi içerir, yani $Z(G) = \langle a^p \rangle$'dir ve çekirdek $K$'nin mertebesi $p^2$'dir. $K \cap N = \langle a^p \rangle$ olur ve mertebesi $p$'dir, bu yüzden $b \in K$ ve $b \notin N$ olan bir $b$ vardır ve $b$'nin mertebesi $p$'dir. O zaman $N \cap \langle b \rangle = \{e\}$ ve $G = N \rtimes \langle b \rangle$ (@thm:sdp-internal-semidirect). $[b, a] \in Z(G) = \langle a^p \rangle$ olduğundan $b a b^{-1} = a^{1 + jp}$ ve $G$ değişmeli olmadığından $j \not\equiv 0 \pmod p$. $m j \equiv 1 \pmod p$ olacak şekilde $m$ seçin. O zaman @chk:cls-beyond içindeki gibi $b^m a b^{-m} = a^{(1 + jp)^m} = a^{1 + p}$ ve $b^m$ da $K$ içindedir, $N$ içinde değildir. Yani $G \cong \mathbb{Z}/p^2 \rtimes_\varphi \mathbb{Z}/p$ ve $\varphi_1(x) = (1 + p) x$.
5. 3\. maddedeki grupta $e$ dışındaki her elemanın mertebesi $p$'dir. 4. maddedeki grupta mertebesi $p^2$ olan $a$ elemanı vardır.
:::

::: solution exr:cls-abelian-counts
1. $1024 = 2^{10}$ için $p(10) = 42$. $1728 = 2^6 \cdot 3^3$ için $p(6) \cdot p(3) = 11 \cdot 3 = 33$. $2000 = 2^4 \cdot 5^3$ için $p(4) \cdot p(3) = 5 \cdot 3 = 15$.
2. $n = p_1^{e_1} \cdots p_r^{e_r}$ olarak çarpanlarına ayırın ve $p(e_1) \cdots p(e_r)$ çarpımını alın. En çok değişmeli grubu olan mertebe 42 ile 1024'tür. Sonra 33 ile 1728, ardından 30'ar ile 512, 1152 ve 1536 gelir. Sayı, ancak ve ancak her $e_i = 1$ olduğunda, yani $n$ kareden arındırılmış olduğunda 1'dir ve bu, $n = 1$ dahil, $n \leq 2000$ olan 1215 mertebe için olur.
3. Pay yaklaşık $42 / (4.9 \cdot 10^{10}) \approx 8.6 \cdot 10^{-10}$'dur, yani milyarda birden azdır.
:::
