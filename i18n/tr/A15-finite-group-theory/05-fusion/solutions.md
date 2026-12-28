---
title: "Çözümler"
source: content/A15-finite-group-theory/05-fusion/solutions.md
source_hash: "0b45b680"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fusn-opening
1. Satır, $S_4$ için olduğu gibi “3, 2”, “6”, “2” olur. $\mathbb{Z}/3$ çarpanı her şeyle değişmelidir, dolayısıyla $P$'de hiçbir eşleme eklemez.
2. Bu ikililer $r^2$ ile $rs$ ve $r^2$ ile $r^3s$'dir. Devir tipi aynı olan öteki permütasyon ikilileri, yani $rs$ ile $r^3s$ ve $s$ ile $r^2s$, $P$ içinde eşleniktir.
3. $r^2$'nin $S_4$ içindeki sınıfının üç elemanı vardır. Demek ki merkezleyeninin mertebesi 8'dir ve mertebesi 3 olan hiçbir elemanı yoktur.
:::

::: answer chk:fusn-fusion
1. $P$ değişmelidir, dolayısıyla $N_G(P)$ füzyonu denetler. $P$, 5 noktasını sabit bırakan permütasyonlardan oluşuyorsa $N_G(P)$ bu noktanın $A_4$ sabitleyenidir.
2. İkisi de öyledir. $V$ alt grubu $S_4$'te normaldir. $U$'nun bir eşleniğini iki ayrık transpozisyon üretir ve $P$ yalnızca $s$ ve $r^2s$ transpozisyonlarını içerir.
3. Evet. @def:fusn-control tanımındaki $h \in H$ elemanı $K$'nin de içindedir.
:::

::: answer chk:fusn-focal
1. $p = 2$ için $P = V_4 = G'$'dir, dolayısıyla $\operatorname{Foc}_G(P) = P$'dir. $p = 3$ için $P \cap G' = 1$'dir.
2. $\operatorname{Foc}_G(P) = P \cap G = P$'dir.
3. Sonunda: $|G : P|$, $p$ ile aralarında asaldır, dolayısıyla $x^{|G : P|} \in F$ olması $x \in F$ olmasını gerektirir.
:::

::: answer chk:fusn-alperin
1. Yalnızca $Q_1 = P$. $A = P$ olan bir dönüşüm $N_G(P)$'den gelir. $A = 1$ için dönüşüm, $P$ üzerindeki birim dönüşümün bir kısıtlamasıdır.
2. Önce $y \in P$, $xz$'yi $x$'e gönderir, çünkü $[y, x] = z$'dir. Sonra $g_1$, $x$'i $z$'ye; $g_2$, $z$'yi $y$'ye; $x \in P$ de $y$'yi $yz$'ye gönderir. Alt gruplar $P$, $V_1$, $V_2$, $P$'dir. $y \in N_G(V_1)$ ve $x \in N_G(V_2)$ olduğundan $g_1y$ ve $xg_2$ ile iki adım da kullanılabilir.
3. İki yerde. @lem:fusn-fully-normalized lemmasının 2. maddesi, $N_P(C)$'nin $N_G(C)$'nin bir Sylow alt grubu olmasını gerektirir. Ayrıca $c_w$ adımında $Q_1 = C$ alt grubunun tam normallenmiş olması gerekir.
:::

::: answer chk:fusn-essential
1. Dört grubun hepsinde 3 mertebeyi tam olarak bir kez böler. Demek ki ancak ve ancak Sylow 3-alt grubu normal değilse güçlü 3-gömülü bir alt grup vardır. Bu, $A_4$, $A_5$ ve $S_4$ için doğru, $S_3$ için yanlıştır.
2. Hiç yoktur, çünkü $P$ değişmelidir. @def:fusn-essential tanımının 2. maddesi gereğince esas bir $Q$, $C_P(Q) = P$'yi içerirdi.
3. Devirli bir 2-grubunun otomorfizma grubu bir 2-grubudur. Demek ki $N_G(Q)/QC_G(Q)$ bir 2-grubudur ve güçlü 2-gömülü hiçbir alt grubu yoktur.
:::

::: answer chk:fusn-frobenius
1. Yalnızca $D_4$. Öteki dört grupta $P$'nin, kaynaşık olan ama $P$ içinde eşlenik olmayan iki elemanı vardır.
2. $K$ bir normal $p$-tümleyeni ise iki çarpan da normal olmak üzere $K \cap P = 1$ ve $KP = G$'dir, dolayısıyla $G = P \times K$'dir. Tersine, $G = P \times K$ olsun. O zaman $p$, $|K|$'yi bölmez ve $K$ bir normal $p$-tümleyenidir.
3. 3'ten 4'e geçen adım. Alperin teoremi birtakım $Q_i$ alt grupları verir ve bunların hangileri olduğunu bilmeyiz.
:::

::: answer chk:fusn-thompson
1. Burada $J(P) = Z(P) = P$'dir. $P$ grubu $C_G(P)$'de merkezîdir, dolayısıyla @thm:tnsf-burnside gereğince $C_G(P)$, $p$-nilpotenttir. Öteki koşul $N_G(P) = P \times K$ olduğunu söyler ve bu, $P$'nin $N_G(P)$'de merkezî olması demektir. Demek ki tek sayı olan $p$ için @thm:tnsf-burnside teoremini elde ederiz.
2. Burada $P = A_3$'tür. $N_G(J(P)) = S_3$ grubu 3-nilpotent değildir. Öteki grup, $C_G(Z(P)) = A_3$, 3-nilpotenttir.
3. $A_1 = 1$ ve $p^k = 5$ ile @eq:fusn-orbit-count gereğince en az $5^4 = 625$'tir.
:::

::: answer chk:fusn-systems
1. Bir tane. $\operatorname{Aut}(P)$ grubunun mertebesi 2'dir ve $\operatorname{Aut}_P(P) = 1$, $\operatorname{Aut}_{\mathcal{F}}(P)$'nin bir Sylow 2-alt grubu olmak zorundadır. Demek ki $\operatorname{Aut}_{\mathcal{F}}(P) = 1$'dir. Mertebesi 1 ve 2 olan alt grupların tek otomorfizması birim dönüşümdür.
2. $B = P$ için koşul 1. $\operatorname{Aut}_P(P)$ grubunun mertebesi 1, $\operatorname{Aut}_{\mathcal{F}}(P)$'nin mertebesi 6'dır.
3. $P \to PK/K$ ile izomorfturlar. $g \in G$, $AK/K$'yi $BK/K$'ye götürsün. O zaman $gAg^{-1}$ ve $B$, $BK$'nin Sylow $p$-alt gruplarıdır. Demek ki bir $k \in K$ için $kgAg^{-1}k^{-1} = B$'dir ve $c_{kg}$ ile $c_g$, $K$ modülünde eşittir.
:::

::: answer chk:fusn-computing
1. $G' = A_6$ olmak üzere $P \cap G'$'dir.
2. $N_P(Q) = Q$ ise $Q = P$'dir, çünkü normalleyenler büyür. $P$ ise hiçbir zaman esas değildir.
3. $P \cong D_4$'ün beş involüsyonu kaynaşıktır, ama $P$ içinde üç sınıf oluştururlar. Demek ki $P$ füzyonu denetlemez ve @thm:fusn-frobenius bir normal 2-tümleyenini olanaksız kılar.
:::

## Alıştırmalar

::: solution exr:fusn-sylow-three
$x$ bir 3-devir ve $P = \{1, x, x^{-1}\}$ olsun. $S_4$'te ve $A_5$'te en az bir eleman $x$'i tersine götürür: $x = (1\ 2\ 3)$ için $S_4$'te $(1\ 2)$, $A_5$'te $(1\ 2)(4\ 5)$ alın. Demek ki füzyon sınıfları $\{1\}$ ve $\{x, x^{-1}\}$'dir. Odak alt grubu $x^{-1}x^{-1} = x$'i içerir, dolayısıyla $P$'dir. $A_4$'te $V$'ye göre bölüm grubu değişmelidir, mertebesi 3'tür ve $x$ ile $x^{-1}$'in görüntüleri farklıdır. Demek ki üç füzyon sınıfı vardır ve odak alt grubu 1'dir.
:::

::: solution exr:fusn-focal-symmetric
1. $S_5$'in komütatör alt grubu $A_5$'tir. $P$'deki çift permütasyonlar $1, r^2, rs, r^3s$'dir. Demek ki $P \cap A_5 = V$'dir ve bu, @ex:fusn-focal-five örneğinin sonucudur.
2. @thm:fusn-focal gereğince $\operatorname{Foc}_{S_6}(P_1) = P_1 \cap A_6$'dır. $u \in P$'yi, $u$ çift ise $u$'ya, $u$ tek ise $u(5\ 6)$'ya gönderen dönüşüm birebir bir $P \to P_1 \cap A_6$ homomorfizmasıdır. İki grubun da mertebesi 8'dir. Demek ki odak alt grubu $D_4$'e izomorftur.
:::

::: solution exr:fusn-normal-sylow
$N_G(P) = G$'dir ve $G$ füzyonu denetler. $W \trianglelefteq G$ ise $W$ kendisinin tek eşleniğidir. Tersine, $W$ zayıf kapalı ve $g \in G$ olsun. O zaman $gWg^{-1} \le gPg^{-1} = P$'dir, dolayısıyla $gWg^{-1} = W$'dir.
:::

::: solution exr:fusn-semidihedral
1. $srs = r^3$'ten $(r^is)^2 = r^{4i}$ elde ederiz. Demek ki $r^is$'nin mertebesi, ancak ve ancak $i$ çift sayı ise 2'dir. Mertebesi 2 olan elemanlar $r^4$ ve $s, r^2s, r^4s, r^6s$'dir. Birincisi merkezîdir. $r$ ile eşleme $rsr^{-1} = r^{-2}s$ verir, dolayısıyla öteki dördü bir sınıftır.
2. Sylow teoremi gereğince $G$'nin mertebesi 2 olan her elemanı $P$'deki bir elemanla eşleniktir. Demek ki $G$'nin bir ya da iki sınıfı vardır. İki sayı da ortaya çıkar: @ex:fusn-m11 örneğindeki $M_{11}$ için ve $G = P$ için.
3. $-I$ matrisi merkezîdir, dolayısıyla tek başına bir sınıftır. $g^2 = I$ olan bir $g \ne \pm I$ elemanı, 1 ve $-1$ özdeğerleriyle köşegenleştirilebilirdir. Bu elemanların hepsi eşleniktir. Demek ki iki sınıf vardır.
:::

::: solution exr:fusn-index-p
1. İndeksi $p$ olan bir normal alt grup @exr:tnsf-kernel gereğince $O^p(G)$'yi içerir, dolayısıyla $O^p(G) \ne G$'dir. $O^p(G) \ne G$ ise $G/O^p(G) \ne 1$ $p$-grubunun indeksi $p$ olan bir normal alt grubu vardır (@lem:pgrp-basic) ve bunun ters görüntüsü $G$'de normaldir ve indeksi $p$'dir. Odak alt grubuyla denklik @cor:fusn-abelian-quotient sonucudur.
2. $M \trianglelefteq G$, $G/M$ en büyük değişmeli $p$-bölüm grubu olacak biçimdeki alt grup olsun. O zaman $O^p(G) \le M$'dir, dolayısıyla $R \le P \cap M$'dir. Ayrıca $\operatorname{Foc}_G(P) \le G' \cap P \le P \cap M$'dir. $G = PM$ ve $|G : M| = |P : \operatorname{Foc}_G(P)|$ olduğundan $P \cap M = \operatorname{Foc}_G(P)$ çıkar. Demek ki $P'R \le \operatorname{Foc}_G(P)$'dir. Öte yandan $G = P\,O^p(G)$'dir, çünkü $PO^p(G)$'nin indeksi hem $p$ ile aralarında asaldır hem de $p$'nin bir kuvvetidir. Demek ki $G/O^p(G) \cong P/R$'dir. $P/R$'nin en büyük değişmeli bölüm grubu $P/P'R$'dir. Bu, $G$'nin değişmeli bir $p$-bölüm grubudur, dolayısıyla $|P : P'R| \le |P : \operatorname{Foc}_G(P)|$'dir. Demek ki iki grup eşittir.
3. $D_4$ için $R = 1$ ve $\operatorname{Foc}_G(P) = P' = \{1, r^2\}$'dir. $S_4$ için $O^2(G) = A_4$, $R = V$, $P' = \{1, r^2\}$ ve $\operatorname{Foc}_G(P) = V$'dir. $\mathrm{GL}_3(2)$ için $\operatorname{Foc}_G(P) = P$'dir, dolayısıyla $O^2(G) = G$ ve $R = P$'dir; $P'$'nin mertebesi ise 2'dir.
:::

::: solution exr:fusn-dihedral
$P = \langle r, s \rangle$ olsun; $r$'nin mertebesi $2^{n-1} \ge 4$ ve $srs = r^{-1}$ olsun. O zaman $P' = \langle r^2 \rangle$'dir. Mertebesi 2 olan elemanlar $z = r^{2^{n-2}}$, $r^{2i}s$ elemanları ve $r^{2i+1}s$ elemanlarıdır. Son iki küme $P$'nin sınıflarıdır. $n \ge 3$ olduğundan $z \in P'$'dir.

@cor:fusn-abelian-quotient gereğince $\operatorname{Foc}_G(P) = P$'dir. $x^{-1}y$ üreteçlerine $P'$ modülünde bakalım. $x$ ve $y$'nin mertebesi 2'den büyükse bunlar $r$'nin kuvvetleridir ve aynı alt grubu üretir. Demek ki üslerinin ikisi de çift ya da ikisi de tek sayıdır ve $x^{-1}y \in P'$'dir. $s$'nin $z$ ile kaynaşık olmadığını varsayın. O zaman yalnızca $z$ ile $rs$ ya da yalnızca $s$ ile $rs$ kaynaşık olabilir. Demek ki mertebesi 2 olan elemanlardan gelen üreteçler $P'$ modülünde $\{1, rs\}$'nin ya da $\{1, r\}$'nin içindedir. Demek ki odak alt grubu, indeksi 2 olan bir alt grubun içindedir; bu bir çelişkidir. Aynı biçimde $rs$, $z$ ile kaynaşıktır. Demek ki $P$'nin mertebesi 2 olan bütün elemanları kaynaşıktır ve $G$'nin mertebesi 2 olan her elemanı bunlardan biriyle eşleniktir.
:::

::: solution exr:fusn-trivial-intersection
$A \le P$ ve $gAg^{-1} \le P$ olsun. $A = 1$ ise $h = 1$ alırız. $A \ne 1$ ise $gAg^{-1} \ne 1$, $P \cap gPg^{-1}$'in içindedir. Demek ki $gPg^{-1} = P$ ve $g \in N_G(P)$'dir. Bir örnek, $G = A_5$ ve $p = 2$'dir. Beş Sylow 2-alt grubu $V_4$'e izomorftur ve her biri beş noktadan birini sabit bırakır, başka hiçbirini bırakmaz. Bunların herhangi ikisi yalnızca 1'de kesişir.
:::

::: solution exr:fusn-extensions
1. $K$ ve $L$, $G$'nin ve $H$'nin normal $p$-tümleyenleri ise $K \times L$, $G \times H$'nin bir normal $p$-tümleyenidir.
2. $G = S_3$ ve $N = A_3$ alın. $N$ grubu bir 3-grubudur ve $G/N$'nin mertebesi 2'dir. İkisi de 3-nilpotenttir. Ama $G$'nin mertebesi 2 olan hiçbir normal alt grubu yoktur.
3. $Z = Z(G)$ ve $K/Z$, $G/Z$'nin normal $p$-tümleyeni olsun. O zaman $Z$'nin $Z_p$ Sylow $p$-alt grubu $K$'nin bir Sylow $p$-alt grubudur ve merkezîdir. @thm:schz-abelian gereğince $K = Z_p \times L$'dir. Burada $L$, $K$'nin mertebesi $p$ ile aralarında asal olan elemanlarının kümesidir, dolayısıyla $L \trianglelefteq G$'dir. $|G : L| = |G : K|\,|Z_p|$ indeksi $p$'nin bir kuvvetidir.
:::

::: solution exr:fusn-residual
$K$ bir normal $p$-tümleyeni olsun. O zaman $K$, mertebesi $p$ ile aralarında asal olan bütün elemanların kümesidir ve bu elemanlar $O^p(G)$'yi üretir. Demek ki $O^p(G) = K$'dir. Tersine, $|O^p(G)|$, $p$ ile aralarında asal olsun. $G/O^p(G)$ bölüm grubu bir $p$-grubudur, dolayısıyla $O^p(G)$ bir normal $p$-tümleyenidir.
:::

::: solution exr:fusn-nilpotent
$G$ nilpotent ise Sylow alt gruplarının direkt çarpımıdır (@thm:solv-finite-nilpotent). $q \ne p$ olan Sylow $q$-alt gruplarının çarpımı bir normal $p$-tümleyenidir. Tersine, $|G|$'nin her $p$ asal böleni için $K_p$ bir normal $p$-tümleyeni olsun. $\bigcap_p K_p$'nin mertebesi $|G|$'nin bütün asal bölenleriyle aralarında asaldır, dolayısıyla bu kesişim 1'dir. Demek ki $G$, $G/K_p$ $p$-gruplarının çarpımına gömülür. Bu çarpım nilpotenttir, alt grupları da öyledir.
:::

::: solution exr:fusn-cyclic-two
$Q$ bir 2-alt grup olsun. Devirlidir ve mertebesi $2^k$'dir. $N_G(Q)/C_G(Q)$ grubu $\operatorname{Aut}(Q)$ içine gömülür. Bu grubun mertebesi $k \ge 1$ ise $2^{k-1}$, $k = 0$ ise 1'dir (@prop:hom-aut-cyclic). Demek ki @thm:fusn-frobenius teoreminin 3. maddesi geçerlidir. $p = 3$ için $\operatorname{Aut}(\mathbb{Z}/3^k)$ grubunun mertebesi $2 \cdot 3^{k-1}$'dir ve bu, 3'ün bir kuvveti değildir. $S_3$ grubu bir örnektir.
:::

::: solution exr:fusn-embedded-normalizers
1. $n \in N_H(Q)$ olsun. O zaman $Q = nQn^{-1}$, $M \cap nMn^{-1}$'in içindedir, dolayısıyla $p$ bu grubun mertebesini böler. Demek ki $n \in M$'dir.
2. $x \in M$'nin mertebesi $p$ olsun. O zaman 1 gereğince $C_H(x) \le N_H(\langle x \rangle) \le M$'dir.
3. $O = O_p(H)$ ve $T$, $M$'nin bir Sylow $p$-alt grubu olsun; demek ki $T \ne 1$'dir. 1 ve @lem:fusn-embedded lemmasının ispatı gereğince $T$, $H$'nin bir Sylow $p$-alt grubudur. Demek ki $O \le T \le M$'dir. $O \ne 1$ ise 1 gereğince $H = N_H(O) \le M$ olur; bu bir çelişkidir.
:::

::: solution exr:fusn-minimal
@thm:fusn-frobenius teoreminin 3. maddesi gereğince, $N_G(R)/C_G(R)$ bir $p$-grubu olmayacak biçimde bir $R$ $p$-alt grubu vardır. $N_G(R) < G$ ise $N_G(R)$, $p$-nilpotenttir. Teorem bu gruba ve onun $R$ normal alt grubuna uygulanınca bölüm grubunun bir $p$-grubu olduğunu verir; bu bir çelişkidir. Demek ki $R \trianglelefteq G$'dir.

$G/C_G(R)$'nin mertebesi bir $q \ne p$ asalıyla bölünür. Demek ki mertebesi $q$'nun bir kuvveti olan ve $C_G(R)$'nin içinde olmayan bir $y \in G$ elemanı vardır. $R\langle y \rangle < G$ ise bu grup $p$-nilpotenttir. Normal $p$-tümleyeninin mertebesi $\langle y \rangle$'ninkiyle aynıdır ve $y$'yi içerir, dolayısıyla $\langle y \rangle$'dir. $R$ de $\langle y \rangle$ de normaldir ve 1'de kesişirler, dolayısıyla $y$, $R$'yi merkezler; bu bir çelişkidir. Demek ki $G = R\langle y \rangle$'dir ve $P = R$ ile $Q = \langle y \rangle$ alırız.

$p = 2$ için $A_4$ ve $\mathrm{SL}_2(3)$, $p = 3$ için $S_3$ örnektir.
:::

::: solution exr:fusn-essential-s6
$r = (1\ 2\ 3\ 4)$, $s = (1\ 3)$ ve $t = (5\ 6)$ olsun. O zaman $|P| = 16$ ve $Z(P) = \{1, r^2, t, r^2t\}$'dir. Esas bir $Q$, $C_P(Q) \ge Z(P)$'yi içerir. $P/Z(P)$ bölüm grubu $V_4$'e izomorftur. Demek ki $Q$; $Z(P)$, mertebesi 8 olan üç alt gruptan biri ya da $P$'dir. $Q \ne P$ olduğunu biliyoruz. $Q = Z(P)$ için $C_P(Q) = P \not\le Q$'dur. Mertebesi 8 olan alt gruplar $P$'de normaldir, dolayısıyla tam normallenmiştir. Bunlar şunlardır:
$$
Q_1 = V \times \langle t \rangle, \qquad Q_2 = U \times \langle t \rangle, \qquad Q_3 = \langle r \rangle \times \langle t \rangle .
$$
Üçü de değişmelidir ve $P$ içindeki merkezleyenlerine eşittir.

*$Q_3$ esas değildir.* $\mathbb{Z}/4 \times \mathbb{Z}/2$ grubunun mertebesi 4 olan dört elemanı vardır. Bu grubu bunların biri ve mertebesi 2 olan, onun karesine eşit olmayan bir eleman üretir. Böyle $4 \cdot 2 = 8$ ikili vardır, dolayısıyla otomorfizma grubunun mertebesi 8'dir. Demek ki $N_G(Q_3)/C_G(Q_3)$ bir 2-grubudur.

*$Q_1$ esastır.* $Q_1$'deki tek transpozisyon $t$'dir. Demek ki $N_G(Q_1) \le C_G(t) = S_4 \times \langle t \rangle$'dir ve bu grupta $Q_1$ normaldir. Demek ki normalleyenin mertebesi 48'dir. $Q_1$'in merkezleyeni $Q_1$'dir ve bölüm grubu $S_4/V \cong S_3$'tür. Bu grubun güçlü 2-gömülü bir alt grubu vardır.

*$Q_2$ esastır.* $Q_2$ grubunu onun $(1\ 3)$, $(2\ 4)$ ve $(5\ 6)$ transpozisyonları üretir. Normalleyeni $\{1, 3\}$, $\{2, 4\}$, $\{5, 6\}$ kümelerini permüte eden permütasyonlardan oluşur. Bu, mertebesi 48 olan $S_2 \wr S_3$'tür. Merkezleyen $Q_2$'dir ve bölüm grubu yine $S_3$'tür.
:::

::: solution exr:fusn-psl
$\mathrm{PSL}_2(p)$'nin mertebesi tek sayı olan $p$ için $p(p^2 - 1)/2$, $p = 2$ için 6'dır. Demek ki $|P| = p$'dir ve $P$ değişmelidir. @def:fusn-essential tanımı gereğince hiçbir esas alt grup yoktur.

$p$ tek sayı olsun ve $P$, köşegeninde birler, sağ üst köşesinde $t$ olan $u_t$ matrislerinden $\pm I$ modülünde oluşsun. Normalleyeni üst üçgensel matrislerden oluşur. Köşegeni $a, a^{-1}$ olan bir matris $u_t$'yi $u_{a^2t}$'ye götürür. @thm:fusn-abelian gereğince $N_G(P)$ füzyonu denetler. Demek ki $t, t' \ne 0$ olan $u_t$ ve $u_{t'}$, ancak ve ancak $t'/t$ bir kare ise kaynaşıktır. Büyüklükleri 1, $(p - 1)/2$ ve $(p - 1)/2$ olan üç füzyon sınıfı vardır.
:::

::: solution exr:fusn-burnside
1. @thm:fusn-abelian gereğince $N_G(P)$ alt grubu $P$'de füzyonu denetler. $N_G(P) = C_G(P)$'nin elemanları $P$ üzerinde birim dönüşüm olarak etki eder. Demek ki füzyondaki her dönüşüm bir içermedir ve $P$ füzyonu denetler. @thm:fusn-frobenius gereğince $G$, $p$-nilpotenttir.
2. $N_G(P)/C_G(P)$ grubu, mertebesi $p(p-1)^2(p+1)$ olan $\mathrm{GL}_2(p)$ içine gömülür (@prop:syl-gl-order). $P \le C_G(P)$ olduğundan mertebesi $p$ ile aralarında asaldır. $\ell$, mertebesinin bir asal böleni olsun. O zaman $\ell > p$'dir, dolayısıyla $\ell$, $p + 1$'i böler ve $\ell = p + 1$'dir. Tek sayı olan $p$ için bu sayı çift sayıdır ve 2'den büyüktür; bu bir çelişkidir. Demek ki $N_G(P) = C_G(P)$'dir ve 1'i kullanırız. $p = 2$ için $A_4$ grubu bir karşı örnektir.
:::

::: solution exr:fusn-patterns
$P = D_4$ için $C_P(Q) \le Q$ olan alt gruplar $V$, $U$, $\langle r \rangle$ ve $P$'dir. $\operatorname{Aut}(\langle r \rangle)$ ve $\operatorname{Aut}(P)$ grupları 2-grubudur, dolayısıyla bu ikisinin her biri için bir seçim vardır. $\operatorname{Aut}(V)$ ve $\operatorname{Aut}(U)$ grupları $S_3$'e izomorftur ve $\operatorname{Aut}_P(Q)$'nun mertebesi 2'dir. Demek ki $V$ için iki, $U$ için iki seçim vardır.

$P = Q_8$ için alt gruplar, mertebesi 4 olan üç devirli alt grup ve $P$'dir. Devirli olanların her biri bir seçim verir. $\operatorname{Aut}(P)$ grubunun mertebesi 24'tür ve $S_4$'e izomorftur; $\operatorname{Aut}_P(P) \cong V_4$'tür. Demek ki $B_P$, $V_4$ ya da $A_4$'tür.

`examples/A15/fusion` içindeki `Patterns` programı seçimleri listeler ve sınıfları hesaplar. Tablo, 1'den farklı elemanların sınıflarının büyüklüklerini gösterir.

| $P$ | Daha büyük $B_Q$ grupları | Mertebesi 2 olanların sınıfları | Mertebesi 4 olanların sınıfları | Bir grup |
| --- | --- | --- | --- | --- |
| $D_4$ | yok | 1, 2, 2 | 2 | $D_4$ |
| $D_4$ | $V$ | 2, 3 | 2 | $S_4$ |
| $D_4$ | $U$ | 2, 3 | 2 | $S_4$ |
| $D_4$ | $V$ ve $U$ | 5 | 2 | $\mathrm{GL}_3(2)$ |
| $Q_8$ | yok | 1 | 2, 2, 2 | $Q_8$ |
| $Q_8$ | $P$ | 1 | 6 | $\mathrm{SL}_2(3)$ |

İkinci ve üçüncü örüntü birbirinden, $D_4$'ün $V$ ile $U$'nun yerlerini değiştiren bir otomorfizmasıyla ayrılır. Demek ki otomorfizmalar farkıyla $D_4$ için üç, $Q_8$ için iki örüntü vardır.
:::

::: solution exr:fusn-lean
1. $y = gxg^{-1}$ olsun. @thm:schz-existence gereğince $P$ normal alt grubunun bir $K$ tümleyeni vardır, dolayısıyla $h \in K$ ve $u \in P$ ile $g = hu$'dur. $P$ değişmeli olduğundan $y = huxu^{-1}h^{-1} = hxh^{-1}$'dir. $h$'nin mertebesi, $p$ ile aralarında asal olan $|K|$'yi böler.
2. $g$ ve $h$'nin aynı yan kümede olduğu varsayımı $g^{-1}h \in P$ ifadesidir ve bu elemanın $x$ ile değişmeli olmasını kullanırız.

```lean
import Mathlib

theorem conj_eq_of_same_coset {G : Type*} [Group G] (P : Subgroup G)
    (hP : ∀ a ∈ P, ∀ b ∈ P, a * b = b * a) {g h x : G}
    (hgh : g⁻¹ * h ∈ P) (hx : x ∈ P) : g * x * g⁻¹ = h * x * h⁻¹ := by
  have hc := hP _ hgh _ hx
  calc g * x * g⁻¹ = g * (x * (g⁻¹ * h)) * h⁻¹ := by group
    _ = g * ((g⁻¹ * h) * x) * h⁻¹ := by rw [hc]
    _ = h * x * h⁻¹ := by group
```
:::
