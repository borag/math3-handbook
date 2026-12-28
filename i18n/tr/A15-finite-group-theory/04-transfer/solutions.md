---
title: Çözümler
source: content/A15-finite-group-theory/04-transfer/solutions.md
source_hash: "723c1f83"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tnsf-opening
1. Sayılar 62, 66, 70, 74, 78, 82, 86, 90, 94 ve 98'dir. Hiçbiri bir basit grubun mertebesi değildir. Sylow 2-alt grubunun mertebesi 2'dir, dolayısıyla devirlidir ve @prop:tnsf-regular-sign gereğince indeksi 2 olan bir normal alt grup vardır.
2. Elemanın mertebesi 4'e bölünmelidir. 3 ve 9 elemanlarının mertebesi 4, 1, 5, 7 ve 11'in mertebesi 12'dir. Demek ki tek permütasyonlar altı tek sayıdır.
3. 1 için toplamlar $1 = 1 + 0$, $2 = 2 + 0$ ve $3 = 0 + 3$'tür. Düzeltmeler 0, 0 ve 3, toplamları 3'tür. 2 için toplamlar $2 = 2 + 0$, $3 = 0 + 3$ ve $4 = 1 + 3$'tür. Düzeltmeler 0, 3 ve 3, toplamları 0'dır.
:::

::: answer chk:tnsf-transfer
1. $t_1 = 1$ ve $t_2 = (1\ 2)$ temsilcilerini alın ve $g = (1\ 2)$ olsun. O zaman $gt_1 = t_2$ ve $gt_2 = t_1$ olur. İki düzeltme de 1'dir ve değer 1'dir.
2. $H = G$ için, temsilcisi 1 ve düzeltmesi $g$ olan bir yan küme vardır. Demek ki $V_{G \to G}$, $G \to G/G'$ izdüşümüdür. $H = 1$ için hedef aşikârdır, transfer de öyledir.
3. $g$'nin yan kümeler üzerindeki devirlerinin uzunluğu 1 ya da $p$'dir ve 1 uzunluğu ortaya çıkmaz. Demek ki @eq:tnsf-evaluation içindeki her çarpan $s_j^{-1}g^ps_j = 1$'dir ve değer aşikârdır.
:::

::: answer chk:tnsf-center
1. Merkezin indeksi 4'tür, dolayısıyla $g \mapsto g^4$ elde ederiz. Bu aşikâr homomorfizmadır, çünkü $D_4$'teki bütün mertebeler 4'ü böler. $g \mapsto g^2$ dönüşümü bir homomorfizma değildir. Mertebesi 4 olan $r$ dönmesi ve bir $s$ yansıması için $(rs)^2 = 1$'dir, ama $r^2s^2 = r^2 \ne 1$ olur.
2. Burada $S = \{1, 2, 3, 4, 5\}$'tir. 5'in katlarının kalanları 5, 10, 4, 9 ve 3'tür. Bunların ikisi 5'ten büyüktür. Demek ki $m = 2$'dir ve 5 bir karedir. Gerçekten de 11 modülünde $4^2 = 16 = 5$'tir.
3. $Q_8$ ve $D_4$ grupları örnektir. Teorem her $x \in G'$ için $x^4 = 1$ verir. İki örnekte de $G'$'nin mertebesi 2'dir, dolayısıyla yalnızca 1 ve 2 mertebeleri vardır.
:::

::: answer chk:tnsf-burnside
1. $S_3 \times S_3$ grubunun $A_3 \times A_3$ normal 2-tümleyeni, $D_5$'in de dönmeler grubu vardır. $A_4 \times \mathbb{Z}/2$'de mertebesi 3 olan elemanlar, mertebesi çift sayı olan $A_4 \times 1$ grubunu üretir. Demek ki normal 2-tümleyen yoktur.
2. Evet. $|N_G(P) : C_G(P)|$ indeksi $m$'yi böler. $|P| = p^e$ olmak üzere $|\operatorname{Aut}(P)| = p^{e-1}(p-1)$'i de böler. Demek ki 1'dir ve @thm:tnsf-burnside uygulanır.
3. Burada $P = V_4$ ve $N_G(P) = A_4$'tür. $A_4$'ün mertebesi 3 olan elemanları, $P$'nin mertebesi 2 olan üç elemanını permüte eder. Demek ki $s_j^{-1}x^{r_j}s_j$, $N_G(P)$'de $x^{r_j}$'ye eşleniktir, ama ona eşit olması gerekmez. Aslında $V$ aşikârdır, çünkü $A_5$ kendi komütatör alt grubuna eşittir.
:::

::: answer chk:tnsf-cyclic-sylow
1. $D_{15}$ için $m = 15$, $n = 2$ ve $r = 14$'tür. Devirli grup için $m = 1$ ve $n = 12$'dir ve $r = 1$ alabiliriz, çünkü 1 modülünde bütün sayılar eşittir. Son grup için $m = 3$, $n = 4$ ve $r = 2$'dir.
2. 6 tane vardır. 0'dan farklı terimler $d = 42$ için 1, $d = 21$ için $(2^2 - 1)/(2 - 1) = 3$, $d = 14$ için 1 ve $d = 7$ için 1'dir.
3. Yalnızca 15, 33 ve 35 için. $n$ çift sayı ise ve asal değilse $D_{n/2}$ ikinci bir gruptur. 40'tan küçük, asal olmayan ve tek sayı olan öbür karesiz sayılar 21 ve 39'dur. Onlar için 3, $7 - 1$'i ve $13 - 1$'i böler, dolayısıyla ikinci bir grup vardır.
:::

::: answer chk:tnsf-abelian-sylow
1. $S_5$ grubunun altı Sylow 5-alt grubu vardır, dolayısıyla $|N| = 20$'dir. $N$'de mertebesi 4 olan bir eleman $P$ üzerinde, $\operatorname{Aut}(P)$'nin bir üreteci olarak etki eder. Demek ki $N' = P$ ve $Z(N) = 1$'dir. Böylece $P \cap G' = P$ ve $P \cap Z(N) = 1$ olur.
2. $u \in N$, $P$ üzerinde mertebesi 2 olan bir eleman olarak etki etsin. O zaman $P \cap G'$, $uyu^{-1} = y^{-1}$ olan $y$ elemanlarından oluşur. Gerçekten de böyle bir $y$ için $uyu^{-1}y^{-1} = y^{-2}$ komütatörü $N'$'dedir ve $p$ tek sayı olduğundan $y$ onun bir kuvvetidir. Demek ki $y \in P \cap G'$ olur. Tersine $x \in P \cap G'$ olsun. $x \cdot uxu^{-1}$ elemanı $P \cap G'$'dedir; $u$ ile ve $C_G(P)$ ile değişmelidir, dolayısıyla $Z(N)$'dedir. @thm:tnsf-abelian-sylow teoreminin 3. maddesi gereğince 1'dir.
3. Hayır. @cor:tnsf-cyclic-either sonucu ve ispatı gereğince $P \cap G'$, 1 ya da $P$'dir.
:::

::: answer chk:tnsf-sieve
1. 495'i transfer testi eler. Sylow testi her asal için 1'den başka bir aday bırakır. $p = 11$ için tek aday 45'tir ve $495/(45 \cdot 11) = 1$'dir. $1001 = 7 \cdot 11 \cdot 13$ sayısını Sylow testi eler. $p = 13$ için 77'nin bölenleri 1, 7, 11 ve 77'dir ve 13 modülünde yalnızca 1 sayısı 1'dir.
2. 7 asalı. Tek aday $d = 8$'dir ve $56/(8 \cdot 7) = 1$'dir.
3. $G$'nin $S_d$'deki görüntüsü $A_d$'nin içindedir, çünkü $G$'nin indeksi 2 olan bir alt grubu yoktur. $n = 112$ için $d = 7$ sayısı $7! = 5040 = 45 \cdot 112$ verir. Ama $7!/2 = 2520$, 112'nin bir katı değildir.
:::

::: answer chk:tnsf-multiplier
1. Hayır, $\mathbb{Z}/3$ bölüm grubu vardır. Homomorfizma $x \mapsto (x, 1)$'dir. Örten değildir ve bu @thm:tnsf-universal ile çelişmez, çünkü büyük grup mükemmel değildir.
2. Hayır. $G$'nin Sylow $p$-alt gruplarının mertebesi 1 ya da $p$'dir, dolayısıyla devirlidirler. @thm:tnsf-universal teoreminin 3. maddesi gereğince $p$, $|M(G)|$'yi bölmez.
3. Yalnızca $-1$'in. $\mathbb{F}_5$ üzerinde $M^2 = 1$ olan ve determinantı 1 olan bir $M$ matrisi, 1 ve $-1$ özdeğerleriyle köşegenleştirilebilir ve determinant geriye yalnızca $1$ ve $-1$'i bırakır. Ayrık iki transpozisyonun bir çarpımının üzerindeki bir matris için $M^2 = \pm 1$'dir. Matris 1 ya da $-1$ değildir, dolayısıyla $M^2 = -1$ olur ve $M$'nin mertebesi 4'tür.
:::

::: answer chk:tnsf-computing
1. $720/9 = 80$ yan küme listeler. $S_6/S_6'$ grubunun mertebesi 2'dir, dolayısıyla $S_6$'nın mertebesi 3 olan bir bölüm grubu yoktur. @prop:tnsf-largest-quotient gereğince görüntü aşikârdır.
2. İndeksi 3 olan bir normal alt grup yoktur. Daha genel olarak, 1'den başka hiçbir bölüm grubu bir 3-grubu değildir, çünkü 1'den farklı her 3-grubunun mertebesi 3 olan bir bölüm grubu vardır.
3. Devirleri bulmak için her $t_i$ için $gt_i$'nin yan kümesinin indeksi gerekir. Bunlar, önceki gibi, listede $n$ aramadır. Ondan sonra $s_j^{-1}g^{r_j}s_j$ elemanları ucuzdur, çünkü hiç arama gerektirmezler.
:::

## Alıştırmalar

::: solution exr:tnsf-cyclic
$0 \le i < k$ için $t_i = g^i$ olsun. $i < k - 1$ için $gt_i = t_{i+1}$ olur ve düzeltme 1'dir. $i = k - 1$ için $gt_{k-1} = g^k = t_0g^k$ olur ve düzeltme $g^k$'dir. Demek ki $V_{G \to H}(g) = g^k$ ve her $x \in G$ için $V_{G \to H}(x) = x^k$ olur. Bu, @thm:tnsf-center ile uyuşur. Görüntü $\langle g^k \rangle = H$'dir. Çekirdek, $x^k = 1$ olan $x$'lerden oluşur. Bu, mertebesi $k$ olan ve $g^{n/k}$'nin ürettiği alt gruptur.
:::

::: solution exr:tnsf-twice-odd
Sylow 2-alt grubunun mertebesi 2'dir, dolayısıyla devirlidir. @cor:tnsf-smallest-prime gereğince mertebesi $m$ olan bir $K$ normal 2-tümleyeni vardır. $m > 1$ ve $m < 2m$ olduğundan $G$ grubu basit değildir.

Mertebesi tek sayı olan bir elemanın, mertebesi 2 olan $G/K$ grubundaki görüntüsü 1'dir, dolayısıyla eleman $K$'dedir. Tersine $K$'nin bütün elemanlarının mertebesi tek sayıdır. Demek ki $K$, mertebesi tek sayı olan elemanların kümesidir ve mertebesi 2 olan elemanlar $K$'nin dışındadır.
:::

::: solution exr:tnsf-84
$84 = 12 \cdot 7$'dir. Sylow 7-alt gruplarının sayısı 12'yi böler ve 7 modülünde 1'dir. Demek ki 1'dir ve $P$ Sylow 7-alt grubu normaldir. Böylece $G$ basit değildir.

$G/P$ bölüm grubunun mertebesi $12 = 2^2 \cdot 3$'tür. @cor:solv-pq gereğince çözülebilirdir ve $P$ devirlidir. @thm:solv-closure gereğince $G$ çözülebilirdir.
:::

::: solution exr:tnsf-normal-abelian
$a \in A$ olsun. $A$ normal olduğundan $at_iA = t_i(t_i^{-1}at_i)A = t_iA$ olur. Demek ki $a$ her yan kümeyi sabit bırakır. Bütün devirlerin uzunluğu 1'dir ve @lem:tnsf-evaluation formülü verir.

$u \in G$ ve $V = V_{G \to A}$ olsun. $gt_i = t_{i'}h_i$ ise $ugu^{-1} \cdot ut_iu^{-1} = ut_{i'}u^{-1} \cdot uh_iu^{-1}$ olur. $ut_iu^{-1}$ elemanları yine $A = uAu^{-1}$'nin yan kümelerinin temsilcileridir. Demek ki $V(ugu^{-1}) = uV(g)u^{-1}$ olur. Ama $V$ değişmeli bir gruba bir homomorfizmadır, dolayısıyla $V(ugu^{-1}) = V(g)$ olur. Böylece $V(g)$ her $u \in G$ ile değişmelidir.

$G = D_n$ olsun, $A$ dönmeler grubu olsun ve bir $s$ yansımasıyla 1 ve $s$ temsilcilerini alın. Bir $a$ dönmesi için $V(a) = a \cdot s^{-1}as = aa^{-1} = 1$ elde ederiz. Bir $t$ yansıması iki yan kümenin yerlerini değiştirir. Demek ki uzunluğu 2 olan bir devir vardır ve $V(t) = t^2 = 1$ olur. Transfer aşikârdır.
:::

::: solution exr:tnsf-steps
$t_1, \dots, t_n$, $H$'nin $G$'deki yan kümelerinin temsilcileri, $u_1, \dots, u_l$ de $K$'nin $H$'deki yan kümelerinin temsilcileri olsun. O zaman $t_iu_j$ çarpımları $K$'nin $G$'deki yan kümelerinin temsilcileridir.

$g \in G$ ve $h_i \in H$ olmak üzere $gt_i = t_{i'}h_i$ olsun. Her $h \in H$ için $k_j(h) \in K$ olmak üzere $hu_j = u_{j'}k_j(h)$ yazın; burada $j'$, $j$'ye ve $h$'ye bağlıdır. O zaman
$$
gt_iu_j = t_{i'}h_iu_j = t_{i'}u_{j'}\,k_j(h_i) .
$$
Demek ki $g$'nin $K$ için düzeltmeleri $k_j(h_i)$ elemanlarıdır. Sabit bir $i$ için bunların bütün $j$'ler üzerinden çarpımı $V_{H \to K}(h_i)$'dir. Böylece
$$
V_{G \to K}(g) = \prod_i V_{H \to K}(h_i) = \bar V\Bigl(\prod_i h_iH'\Bigr) = \bar V(V_{G \to H}(g)) .
$$
:::

::: solution exr:tnsf-kernel
1. Eşleme, mertebesi $p$ ile aralarında asal olan elemanları permüte eder. Demek ki $O = O^p(G)$ normaldir. Bir $q \ne p$ asalı için $G$'nin Sylow $q$-alt grupları $O$'nun içindedir. Demek ki $|G : O|$, $q$'ya bölünmez ve $G/O$ bir $p$-grubudur. $M$ bir normal alt grup ve $G/M$ bir $p$-grubu ise mertebesi $p$ ile aralarında asal olan bir elemanın $G/M$'deki görüntüsü 1'dir. Demek ki $M$, $O$'nun bütün üreteçlerini içerir ve $O \le M$ olur.
2. $M = G'O$ olsun. $G/M$ bölüm grubu değişmelidir ve 1. madde gereğince bir $p$-grubudur. Demek ki @prop:tnsf-largest-quotient gereğince $\ker V \le M$ olur. Tersine $G/\ker V$, $P/P'$'nin bir alt grubuna izomorftur, dolayısıyla değişmeli bir $p$-grubudur. Böylece $G' \le \ker V$ ve 1. madde gereğince $O \le \ker V$ olur. Demek ki $\ker V = M$'dir.
3. $G/O$ bir $p$-grubu olduğundan $P$ Sylow alt grubunun ondaki görüntüsü grubun tamamıdır. Demek ki $P$ değişmeliyse $G/O \cong P/(P \cap O)$ değişmelidir. O zaman $G' \le O$ olur ve çekirdek $O$'dur. $D_4$'te mertebesi tek sayı olan tek eleman 1'dir, dolayısıyla $O^2(D_4) = 1$'dir. Çekirdek, mertebesi 2 olan $D_4'$ grubudur.
:::

::: solution exr:tnsf-pqr
$p$, üç asalın en küçüğü olsun. Sylow $p$-alt gruplarının mertebesi $p$'dir ve bunlar devirlidir. @cor:tnsf-smallest-prime gereğince mertebesi $qr$ olan bir $K$ normal alt grubu vardır. $K$, @cor:solv-pq gereğince çözülebilirdir ve $G/K$'nin mertebesi $p$'dir. @thm:solv-closure gereğince $G$ çözülebilirdir. (Bütün Sylow alt grupları devirli olduğundan çözülebilirlik @thm:tnsf-metacyclic teoreminden de çıkar.)
:::

::: solution exr:tnsf-torsion-free
$n = |G : Z|$ olsun. @thm:tnsf-center gereğince $g \mapsto g^n$ dönüşümü bir $G \to Z$ homomorfizmasıdır. Çekirdeği, mertebesi sonlu olan elemanlardan oluşur, dolayısıyla 1'dir. Böylece $G$, $Z \cong \mathbb{Z}$'nin bir alt grubuna izomorftur. $G$ sonsuz olduğundan bu alt grup 1 değildir. $\mathbb{Z}$'nin 0'dan farklı her alt grubu $\mathbb{Z}$'ye izomorftur.
:::

::: solution exr:tnsf-396
$G$'nin, mertebesi 396 olan bir basit grup olduğunu varsayın. 36'nın bölenleri 1, 2, 3, 4, 6, 9, 12, 18 ve 36'dır. Bunların yalnızca 1 ve 12'si 11 modülünde 1'dir. Demek ki 12 Sylow 11-alt grubu vardır. Bunlardan biri olan $P$ için $|N_G(P)| = 396/12 = 33$'tür. $|N_G(P) : C_G(P)|$ indeksi $33/11 = 3$'ü ve $|\operatorname{Aut}(P)| = 10$'u böler. Demek ki 1'dir. @thm:tnsf-burnside gereğince $G$'nin mertebesi 36 olan bir normal alt grubu vardır; bu bir çelişkidir.
:::

::: solution exr:tnsf-420
$G$'nin, mertebesi 420 olan bir basit grup olduğunu varsayın. 60'ın, 7 modülünde 1 olan bölenleri 1 ve 15'tir. Demek ki 15 Sylow 7-alt grubu vardır. $P$ bunlardan biri olsun. O zaman $|N_G(P)| = 28$'dir. $|N_G(P) : C_G(P)|$ indeksi 4'ü ve $|\operatorname{Aut}(P)| = 6$'yı böler, dolayısıyla 1 ya da 2'dir. @thm:tnsf-burnside gereğince 1 değildir. Demek ki $|C_G(P)| = 14$'tür ve mertebesi 2 olan, $P$ ile değişmeli bir $u$ elemanı vardır.

$G$, 15 Sylow 7-alt grubu üzerinde eşlemeyle etki etsin. $G$ basit olduğundan etki sadıktır. $P$ grubu $P$ noktasını sabit bırakır ve başka hiçbir $Q$ noktasını sabit bırakmaz, çünkü $Q$, $N_G(Q)$'nun tek Sylow 7-alt grubudur. Demek ki $P$'nin öbür noktalar üzerinde uzunluğu 7 olan iki yörüngesi vardır.

$u$ elemanı $P$ noktasını sabit bırakır ve $P$'nin yörüngelerini permüte eder. $u$'nun bir $B$ yörüngesini kendisine gönderdiğini varsayın. $y \in B$ için $uy = xy$ olan bir $x \in P$ vardır. $z \in P$ için $u(zy) = zuy = x(zy)$ elde ederiz, dolayısıyla $u$, $B$ üzerinde $x$ gibi etki eder. $u^2 = 1$'den $B$ üzerinde $x^2 = 1$, dolayısıyla $x = 1$ elde ederiz. Böylece $u$, $B$'nin her noktasını sabit bırakır. Bu bir yörünge için olursa $u$ öbür yörüngeyi de kendisine gönderir ve 15 noktanın hepsini sabit bırakır. Bu olanaksızdır.

Demek ki $u$ iki yörüngenin yerlerini değiştirir. 7 transpozisyonun bir çarpımı, yani tek permütasyondur. Çift permütasyon veren elemanlar $G$'de indeksi 2 olan bir normal alt grup oluşturur; bu bir çelişkidir.
:::

::: solution exr:tnsf-order-four
$P$ devirli olsaydı @cor:tnsf-smallest-prime gereğince $G$'nin bir normal 2-tümleyeni olurdu. Bu, 1'den ve $G$'den farklı bir normal alt grup olurdu, çünkü değişmeli olmayan bir grubun mertebesi 4 değildir. Demek ki $P \cong V_4$'tür ve $\operatorname{Aut}(P)$'nin mertebesi 6'dır. $P$ grubu değişmelidir, dolayısıyla $P \le C_G(P)$ olur ve $|N_G(P) : C_G(P)|$ tek sayıdır. 6'yı böler, dolayısıyla 1 ya da 3'tür. @thm:tnsf-burnside gereğince 1 değildir.

Demek ki 3, $|G|$'yi böler, 4 de böler. $N_G(P)$'nin, $\operatorname{Aut}(P)$'deki görüntüsünün mertebesi 3 olan bir elemanı, $P$'nin mertebesi 2 olan üç elemanını bir devirle permüte eder. Demek ki bunlar $G$'de eşleniktir. $G$'nin mertebesi 2 olan her elemanı bir Sylow 2-alt grubunun içindedir ve @thm:syl-second gereğince $P$'nin bir elemanına eşleniktir. Böylece mertebesi 2 olan bütün elemanlar eşleniktir.
:::

::: solution exr:tnsf-cyclic-numbers
$n$ ile $\varphi(n)$'nin ortak asal böleni olmasın. $p^2$, $n$'yi bölseydi $p$, $\varphi(n)$'yi bölerdi. Demek ki $n$ karesizdir. $|G| = n$ olsun. Bütün Sylow alt grupları devirlidir ve @thm:tnsf-metacyclic, mertebeleri $m$ ve $k$ olan, $n = mk$ ve $bab^{-1} = a^r$ koşullarını sağlayan $a$ ve $b$ elemanlarını verir. $r^k$, $m$ modülünde 1 olduğundan $r$'nin $m$ modülündeki tersinir elemanlar grubundaki mertebesi $k$'yi böler. $\varphi(m)$'yi de böler ve $\varphi(m)$, $\varphi(n)$'yi böler. Demek ki $n$ ile $\varphi(n)$'nin bir ortak bölenidir ve 1'dir. Böylece $m$, $r - 1$'i böler. Ama $m$ ile $r - 1$ aralarında asaldır, dolayısıyla $m = 1$ olur ve $G = \langle b \rangle$ devirlidir.

Tersine $p$ asalı $n$'yi ve $\varphi(n)$'yi bölsün. O zaman $p^2$, $n$'yi böler ya da $n$'nin bir $q$ asal böleni için $p$, $q - 1$'i böler. Birinci durumda $\mathbb{Z}/p \times \mathbb{Z}/(n/p)$ grubunun mertebesi $n$'dir. Mertebesi $p$ olan iki alt grup içerdiğinden devirli değildir. İkinci durumda $\operatorname{Aut}(\mathbb{Z}/q)$'nun mertebesi $p$ olan bir elemanı vardır. Demek ki değişmeli olmayan bir $\mathbb{Z}/q \rtimes \mathbb{Z}/p$ grubu vardır. Bunun $\mathbb{Z}/(n/(pq))$ ile çarpımının mertebesi $n$'dir ve bu çarpım devirli değildir.
:::

::: solution exr:tnsf-perfect-quotients
1. $\pi : G \to G/N$ izdüşüm olsun. $G$'nin komütatörlerinin görüntüleri $G/N$'nin komütatörleridir. Demek ki $(G/N)' = \pi(G') = \pi(G) = G/N$ olur. $\mathrm{SL}_2(5)$ grubu @prop:tnsf-a5-cover gereğince mükemmeldir. Normal alt grubu $\{1, -1\}$ değişmelidir ve 1 değildir, dolayısıyla mükemmel değildir.
2. $G'$'nin $G/N$'deki görüntüsü $(G/N)' = G/N$'dir. Demek ki $G = G'N$ olur. Ama $N = N' \le G'$, dolayısıyla $G = G'$ olur.
3. Cevap 60'tır. $A_5$ grubu basittir ve değişmeli değildir, dolayısıyla mükemmeldir. $G \ne 1$ sonlu bir mükemmel grup olsun ve $M$, $G$'nin, $G$'ye eşit olmayan ve mertebesi olabildiğince büyük olan bir normal alt grubu olsun. O zaman $G/M$ basittir ve 1. madde gereğince mükemmeldir, dolayısıyla değişmeli değildir. @prop:syl-not-simple gereğince mertebesi en az 60'tır.
:::

::: solution exr:tnsf-264
$G$'nin, mertebesi 264 olan bir basit grup olduğunu varsayın. 24'ün, 11 modülünde 1 olan bölenleri 1 ve 12'dir. Demek ki 12 Sylow 11-alt grubu vardır. $P$ bunlardan biri olsun. O zaman $|N_G(P)| = 22$'dir. $|N_G(P) : C_G(P)|$ indeksi 2'yi böler ve @thm:tnsf-burnside gereğince 1 değildir. Demek ki $C_G(P) = P$'dir ve $N_G(P)$, mertebesi 2 olan ve $P$ ile değişmeli olmayan bir $u$ elemanı içerir. Mertebesi 11 olan devirli bir grubun mertebesi 2 olan tek otomorfizması $x \mapsto x^{-1}$'dir. Demek ki $x \in P$ için $uxu^{-1} = x^{-1}$ olur.

$G$, 12 Sylow 11-alt grubu üzerinde eşlemeyle etki etsin. $P$ grubu $P$ noktasını sabit bırakır ve başka hiçbir noktayı sabit bırakmaz, dolayısıyla öbür 11 nokta $P$'nin bir $B$ yörüngesidir. $u$, $P$'yi normallediğinden $P$ noktasını sabit bırakır ve $B$'yi kendisine gönderir. $B$'nin noktalarının sayısı tek sayıdır, dolayısıyla $u$ bir $y \in B$ noktasını sabit bırakır. $B$'nin her noktası tam olarak bir $x \in P$ için $xy$'dir ve
$$
u(xy) = uxu^{-1}\,uy = x^{-1}y .
$$
Bu yalnızca $x = 1$ için $xy$'dir. Demek ki $u$'nun iki sabit noktası ve 5 transpozisyonu vardır ve $u$ tek permütasyondur. O zaman $G$'nin indeksi 2 olan bir alt grubu vardır; bu bir çelişkidir.
:::

::: solution exr:tnsf-756
$G$'nin, mertebesi 756 olan bir basit grup olduğunu varsayın. Plan, birbirinden farklı herhangi iki Sylow 3-alt grubunun kesişiminin küçük olduğunu ve böyle her kesişimin, mertebesi 6 olan yeterince eleman verdiğini göstermektir. O zaman eleman sayısı fazla gelir. Kısım 4.7'deki gibi, $G$'nin indeksi $d > 1$ olan bir alt grubu varsa $|G|$, $d!/2$'yi böler. $2!/2 = 1$, $4!/2 = 12$ ve $7!/2 = 2520$ olduğundan indeksi 2, 4 ya da 7 olan alt grup yoktur.

*Mertebesi 7 olan elemanlar.* 108'in, 7 modülünde 1 olan bölenleri 1 ve 36'dır. Demek ki 36 Sylow 7-alt grubu vardır ve bunlar mertebesi 7 olan $36 \cdot 6 = 216$ eleman içerir. Bunlardan biri olan $S$ için $|N_G(S)| = 21$'dir. @thm:tnsf-burnside gereğince $N_G(S) \ne C_G(S)$, dolayısıyla $C_G(S) = S$ olur. Özel olarak mertebesi 3 olan hiçbir eleman, mertebesi 7 olan bir elemanla değişmeli değildir.

*Sylow 3-alt grupları.* Sayıları 28'i böler ve 3 modülünde 1'dir, dolayısıyla 4, 7 ya da 28'dir. Bu sayı bir normalleyenin indeksidir, dolayısıyla 28'dir. $P$ ve $Q$ farklı iki Sylow 3-alt grubu ve $D = P \cap Q$ olsun.

*$D$'nin mertebesi 9 değildir.* 9 olduğunu varsayın. O zaman $D$'nin $P$'deki ve $Q$'daki indeksi 3'tür, dolayısıyla @prop:solv-normalizers-grow gereğince ikisinde de normaldir. $H = N_G(D)$ grubu $P$'yi ve $Q$'yu içerir. Mertebesi, $j \mid 28$ olmak üzere $27j$'dir. Sylow 3-alt gruplarının sayısı 4, 7 ya da 28'dir ve $j$'yi böler. Demek ki $j$, 4, 7, 14 ya da 28'dir ve $H$'nin indeksi 7, 4, 2 ya da 1'dir. İlk üçü olanaksızdır. Son durumda $D$, $G$'de normaldir ve bu da olanaksızdır.

*$|D| = 3$ için $D$'nin normalleyeni.* $H = N_G(D)$ olsun. @prop:solv-normalizers-grow gereğince $N_P(D)$ ve $N_Q(D)$ gruplarının mertebesi en az 9'dur. $H$'nin yalnızca bir $R$ Sylow 3-alt grubu olsaydı $R$ ikisini de içerirdi. $|R| = 27$ ise $R$, $P$ ve $Q$ ile en az 9 elemanda kesişir, dolayısıyla önceki adım gereğince $P = R = Q$ olur. $|R| = 9$ ise $R = N_P(D) = N_Q(D)$, $P \cap Q$'nun içindedir. İki durum da olanaksızdır.

$H$'de mertebesi 7 olan bir eleman $D$ ile değişmeli olurdu, çünkü $\operatorname{Aut}(D)$'nin mertebesi 2'dir. Demek ki 7, $|H|$'yi bölmez. Böylece $H$'nin tam olarak 4 Sylow 3-alt grubu vardır ve $|H|$, $4 \cdot 9$ ya da $4 \cdot 27$'dir. İkinci sayı 7 indeksini verir. Demek ki $|H| = 36$'dır.

*Mertebesi 6 olan elemanlar.* $H$ grubu 4 Sylow 3-alt grubu üzerinde eşlemeyle etki eder. Bunların her birinin mertebesi 9'dur ve her biri $H$'de kendi normalleyenidir. Demek ki $H \to S_4$'ün çekirdeği bu dört grubun kesişimidir. Normal $D$ alt grubunu içerir ve mertebesi 9'dan küçüktür, dolayısıyla $D$'dir. Görüntünün mertebesi 12'dir ve görüntü $A_4$'tür. $C_H(D)$ merkezleyeni $D$'yi içerir ve $H$'deki indeksi 1 ya da 2'dir. Ama $A_4$'ün indeksi 2 olan bir alt grubu yoktur, dolayısıyla $C_H(D) = H$ olur.

$W$, $V_4$'ün $H$'deki ters görüntüsü olsun. $D$ alt grubu $W$'de merkezîdir, $|D| = 3$ ve $W/D \cong V_4$'tür. @cor:tnsf-central-factor gereğince $T \cong V_4$ olmak üzere $W = D \times T$ olur. $D$'nin bir $z$ üreteci ve $T$'de mertebesi 2 olan bir $u$ elemanı için $zu$ çarpımının mertebesi 6'dır. Böyle $2 \cdot 3 = 6$ çarpım vardır. $x = zu$'dan $z = x^4$ ve $u = x^3$'ü, dolayısıyla $D$'yi geri elde ederiz. Böylece farklı $D$ grupları, mertebesi 6 olan farklı elemanlar verir.

*Sayma.* $\mathcal{D}$, iki Sylow 3-alt grubunun mertebesi 3 olan bütün kesişimlerinin kümesi olsun. $D \in \mathcal{D}$ olsun. $D$ bir $P$ Sylow 3-alt grubunun içindeyse $N_P(D)$, $N_G(D)$'nin 4 Sylow 3-alt grubundan biridir. Farklı $P$'ler farklı gruplar verir, çünkü bunlardan ikisinin hiçbir zaman 9 ortak elemanı yoktur. Demek ki $D$ en çok 4 Sylow 3-alt grubunun içindedir.

Her elemanı her grup için bir kez sayarsak 28 Sylow 3-alt grubunun 1'den farklı $28 \cdot 26 = 728$ elemanı vardır. Birden çok grubun içinde olan bir eleman bir $D \in \mathcal{D}$ grubunu üretir ve en çok 4 kez sayılır. Böyle $2\,|\mathcal{D}|$ eleman vardır. Demek ki mertebesi 3'ün bir kuvveti olan $x \ne 1$ elemanlarının sayısı en az $728 - 3 \cdot 2\,|\mathcal{D}|$'dir. Mertebesi 6 olan en az $6\,|\mathcal{D}|$ eleman vardır. Mertebesi 7 olan elemanlarla birlikte en az
$$
728 - 6\,|\mathcal{D}| + 6\,|\mathcal{D}| + 216 = 944
$$
eleman elde ederiz. Ama $G$'nin yalnızca 756 elemanı vardır; bu bir çelişkidir.
:::

::: solution exr:tnsf-stem-cyclic
$Z = \ker \pi$ olsun. $Z$, $E$'de merkezîdir ve indeksi $|G|$'dir. Demek ki $E$'nin merkezinin indeksi sonludur ve @thm:tnsf-schur gereğince $E'$ sonludur. $Z \le E'$ olduğundan $Z$ grubu, dolayısıyla $E$ de sonludur.

$p$ bir asal ve $\hat P$, $E$'nin bir Sylow $p$-alt grubu olsun. $G$'deki görüntüsü $G$'nin bir Sylow $p$-alt grubudur ve bu devirlidir. Demek ki $\hat P/(\hat P \cap Z)$ devirlidir ve $\hat P \cap Z$, $\hat P$'de merkezîdir. Böylece $\hat P$ değişmelidir. @thm:tnsf-stem gereğince $p$, $|Z|$'yi bölmez. Bu her $p$ asalı için geçerlidir, dolayısıyla $Z = 1$ olur. $\pi$ örten olduğundan bir izomorfizmadır.
:::

::: solution exr:tnsf-squarefree-count
1. 1'i de sayarsak 1000'den küçük 608 karesiz sayı vardır. Tablo her değerin kaç kez ortaya çıktığını ve bu değeri alan en küçük mertebeyi gösterir.

| $f$'nin değeri | Kaç kez | En küçük mertebe |
| --- | --- | --- |
| 1 | 325 | 1 |
| 2 | 165 | 6 |
| 3 | 1 | 609 |
| 4 | 68 | 30 |
| 5 | 5 | 273 |
| 6 | 27 | 42 |
| 7 | 1 | 903 |
| 8 | 4 | 510 |
| 12 | 9 | 210 |
| 18 | 1 | 930 |
| 24 | 2 | 546 |

2. En büyük değer 24'tür ve $546 = 2 \cdot 3 \cdot 7 \cdot 13$ ile $798 = 2 \cdot 3 \cdot 7 \cdot 19$ mertebeleri için ortaya çıkar.
3. 3 ve 7 değerleri birer kez ortaya çıkar. $609 = 3 \cdot 7 \cdot 29$ için 3 asalı 7 üzerinde, 7 de 29 üzerinde etki edebilir, ama 3, 29 üzerinde etki edemez. Terimler $d = 609$ için 1, $d = 203$ için 1 ve $d = 87$ için 1'dir. $903 = 3 \cdot 7 \cdot 43$ için 3 asalı 43 üzerinde de etki edebilir. Terimler $d = 903$ için 1, $d = 301$ için $(3^2 - 1)/(3 - 1) = 4$, $d = 129$ için 1 ve $d = 43$ için 1'dir.

Program, $n$'nin her $d$ böleni için bir terim ekler. `Factors(n)` çağrısı `P` asallarını üsleriyle birlikte verir. Terim şöyle hesaplanır.

```go file=examples/A15/transfer/holder.go region=holder
term := 1
for _, x := range Factors(n / d) {
    pc := 1 // p^c with the number c of the primes q = 1 mod p in d
    for _, y := range Factors(d) {
        if y.P%x.P == 1 {
            pc *= x.P
        }
    }
    term *= (pc - 1) / (x.P - 1)
}
sum += term
```
:::

::: solution exr:tnsf-lean-transfer
Değişmeli bir grupta eşleme hiçbir şeyi değiştirmez. Demek ki her $s_j^{-1}g^{r_j}s_j$ çarpanı $g^{r_j}$'dir ve Mathlib'deki teorem $g^{|G : H|}$ verir. İndeks $6/2 = 3$'tür. $g$'nin mertebesi 6 ise $g^3 \ne 1$ olur.

```lean
import Mathlib

variable {G : Type*} [CommGroup G] [Finite G] (H : Subgroup G)

theorem transfer_pow (g : G) :
    ((MonoidHom.transfer (MonoidHom.id H) g : H) : G) = g ^ H.index := by
  -- every conjugate of a power of g is this power
  have key : ∀ (k : ℕ) (s : G), s⁻¹ * g ^ k * s ∈ H → s⁻¹ * g ^ k * s = g ^ k := by
    intro k s _
    rw [mul_comm s⁻¹, inv_mul_cancel_right]
  rw [MonoidHom.transfer_eq_pow (MonoidHom.id H) g key]
  rfl

theorem transfer_cube (hG : Nat.card G = 6) (hH : Nat.card H = 2) (g : G) :
    ((MonoidHom.transfer (MonoidHom.id H) g : H) : G) = g ^ 3 := by
  have h := H.card_mul_index
  have hi : H.index = 3 := by rw [hG, hH] at h; omega
  rw [transfer_pow, hi]

theorem transfer_ne_one (hG : Nat.card G = 6) (hH : Nat.card H = 2) (g : G)
    (hg : orderOf g = 6) : MonoidHom.transfer (MonoidHom.id H) g ≠ 1 := by
  intro h
  have h3 : g ^ 3 = 1 := by rw [← transfer_cube H hG hH g, h]; rfl
  have := orderOf_dvd_of_pow_eq_one h3
  rw [hg] at this
  omega
```
:::
