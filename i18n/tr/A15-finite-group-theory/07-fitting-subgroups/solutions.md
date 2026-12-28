---
title: "Çözümler"
source: content/A15-finite-group-theory/07-fitting-subgroups/solutions.md
source_hash: "84b17154"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gfit-opening
1. $(1\ 3)(2\ 4)$ elemanı $(1\ 2)(3\ 4)$ ile değişmelidir ve alt grubun içinde değildir. $(1\ 2)(3\ 4)$'ün $S_4$'teki sınıfının üç elemanı vardır, dolayısıyla merkezleyenin mertebesi $24/3 = 8$'dir.
2. Burada $Z(N) = N$'nin mertebesi 7, $\operatorname{Aut}(N)$'ninki 6'dır. Demek ki $|G|$, 7'nin 42'yi bölen bir katıdır, yani 7, 14, 21 ya da 42'dir.
3. Mertebesi 6 olan devirli $A_3 \times \mathbb{Z}/2$ grubu. Mertebesi 6 olan öteki normal alt gruplar $S_3$'e izomorftur.
:::

::: answer chk:gfit-fitting
1. $O_2 = V_4 \times 1$'in mertebesi 4, $O_3 = 1 \times A_3$'ün mertebesi 3'tür. Demek ki $F(A_4 \times S_3)$'ün mertebesi 12'dir.
2. $G \ne 1$ için seri $1 < G$'dir, $G = 1$ için yalnızca bir terimi vardır. Bunlar sonlu nilpotent gruplardır.
3. $G/F(G)$ grubu, mertebesi 4 olan $\operatorname{Aut}(\mathbb{Z}/5)$'e gömülür. Demek ki $|G|$ 5, 10 ya da 20'dir. $\mathbb{F}_5$'in, $a$ sayısı $\mathbb{F}_5^\times$'in bir alt grubunda olmak üzere $x \mapsto ax + b$ dönüşümleri, üçünün de ortaya çıktığını gösterir.
:::

::: answer chk:gfit-subnormal
1. Bir zincir $\langle (1\ 2)(3\ 4) \rangle \trianglelefteq V_4 \trianglelefteq S_4$'tür. Birinci grup $S_4$'te normal değildir, dolayısıyla iki adım gereklidir.
2. $A_5$ grubu basittir, dolayısıyla altnormal bir has alt grup $1$ normal alt grubunun içindedir.
3. $(1\ 2)(2\ 3) = (1\ 2\ 3)$ çarpımının mertebesi 3'tür. Demek ki $\langle x, y \rangle$, $S_3$'ün bir kopyasıdır ve nilpotent değildir. Baer teoremi gereğince $x \notin F(S_5)$'tir.
:::

::: answer chk:gfit-components
1. İki tane: $A_5 \times 1$ ve $1 \times A_5$. Katmanın mertebesi 3600'dür.
2. Hayır, çünkü mükemmel değildir. Komütatör alt grubu $Q_8$'dir.
3. @thm:gfit-layer teoreminin 1. maddesini $U = N$ ile kullanın. $K \le N$ durumu olanaksızdır, çünkü $1$'den farklı mükemmel bir grup çözülebilir değildir.
:::

::: answer chk:gfit-generalized
1. $F^* = A_5 \times A_3$'ün mertebesi 180'dir.
2. $G/F^*(G)$ grubu, mertebesi 2 olan $\operatorname{Aut}(\mathbb{Z}/3)$'e gömülür. Demek ki $|G|$ 3 ya da 6'dır. Gruplar $\mathbb{Z}/3$ ve $S_3$'tür, çünkü $\mathbb{Z}/6$ kendi Fitting alt grubudur.
3. Hayır. $a \in A_6$ gibi etki etseydi $a^{-1}(1\ 2)$, $A_6$'nın bütün elemanlarıyla değişmeli olurdu. Ama $A_6$'nın $S_6$'daki merkezleyeni $1$'dir ve $(1\ 2)$ tek permütasyondur.
:::

::: answer chk:gfit-p-solvable
1. Bütün $p > 5$ asalları için, çünkü o zaman $S_5$ bir $p'$-grubudur. $p \in \{2, 3, 5\}$ için $A_5$ adımı ne bir $p$-grubu ne de bir $p'$-grubudur.
2. $O_{3'}(S_4) = V_4$ ve $O_{3',3}(S_4) = A_4$'tür. Sonraki adımın mertebesi 2'dir.
3. $N_G(R) = A_4 \times R$'dir ve bu grubun $1$'den başka, mertebesi tek sayı olan normal alt grubu yoktur. Demek ki $O_{2'}(N_G(R)) = 1$'dir. Bu, teoremle uyumludur, çünkü $O_{2'}(G) = 1 \times A_3$ onu içerir.
:::

::: answer chk:gfit-almost-simple
1. Yalnızca $S_5$ ve $S_6$. Öteki ikisi için $F^* = A_5 \times \mathbb{Z}/2$ ve $F^* = A_5 \times A_5$'tir ve bu gruplar basit değildir.
2. @thm:gfit-power gereğince $120^2 \cdot 2 = 28\,800$'dür.
3. $12|34|56$, $13|26|45$, $14|25|36$, $15|23|46$, $16|24|35$ totalidir.
:::

::: answer chk:gfit-radical
1. $R = 1 \times S_4$'ün mertebesi 24'tür. Öteki katmanların mertebeleri 60, 2 ve 1'dir.
2. $60^k \le |G| < 60$ olduğundan $k = 0$'dır. Demek ki $G = R(G)$ çözülebilirdir.
3. $R = 1$, $k = 1$ ve $K = G$'dir.
:::

::: answer chk:gfit-computing
1. $a = (1\ 2\ 3\ 4)$ ve $b = (1\ 2)$ olsun. $axa^{-1}$ elemanı ancak ve ancak $x$, $a^{-1}(4) = 3$'ü sabit bırakıyorsa 4'ü sabit bırakır. $bxb^{-1}$ elemanı her $x \in H$ için 4'ü sabit bırakır. Demek ki ilk tur 3'ü ve 4'ü sabit bırakan elemanları, yani $1$ ve $(1\ 2)$'yi bırakır. İkinci tur $(1\ 2)$'yi çıkarır, çünkü $a(1\ 2)a^{-1} = (2\ 3)$ artık kümede değildir. Öz $1$'dir.
2. @cor:gfit-socle gereğince $G$'nin kaidesidir ve değişmeli olmayan basit grupların bir direkt çarpımıdır.
3. İlk iki satırda. Bu satırlarda $|R(G)| = |G|$'dir.
:::

## Alıştırmalar

::: solution exr:gfit-dihedral
Dönmelerin $\langle r \rangle$ grubu devirli ve normaldir, dolayısıyla $\langle r \rangle \le F(D_n)$'dir. İndeksi 2'dir, dolayısıyla $F(D_n)$, $\langle r \rangle$ ya da $D_n$'dir.

$n$, 2'nin bir kuvveti ise $D_n$ bir 2-grubudur ve nilpotenttir. Demek ki $F(D_n) = D_n$'dir.

Tek sayı olan bir $q$ asalı $n$'yi bölüyorsa $x = r^{n/q}$'nun mertebesi $q$'dur. Bir $s$ yansıması için $sxs^{-1} = x^{-1} \ne x$'tir. Sonlu bir nilpotent grupta mertebeleri aralarında asal olan iki eleman birbiriyle değişmelidir, çünkü grup, Sylow alt gruplarının direkt çarpımıdır. Demek ki $D_n$ nilpotent değildir ve $F(D_n) = \langle r \rangle$'dir.
:::

::: solution exr:gfit-direct-product
$F(G) \times F(H)$ grubu $G \times H$'nin nilpotent bir normal alt grubudur, dolayısıyla $F(G \times H)$'nin içindedir. Öteki kapsama için $N = F(G \times H)$ olsun. $G \times H \to G$ izdüşümü örtendir. Demek ki $N$'nin görüntüsü $G$'nin nilpotent bir normal alt grubudur ve $F(G)$'nin içindedir. Aynı biçimde $H$'deki görüntü $F(H)$'nin içindedir. Böylece $N \le F(G) \times F(H)$ olur.
:::

::: solution exr:gfit-two-core
$F(G)$'nin Sylow $p$-alt grubu $O_p(G)$'dir. Demek ki @exr:gfit-direct-product gereğince $O_p(G \times H) = O_p(G) \times O_p(H)$'dir. Şimdi $O_2(S_4) = V_4$, $O_3(S_4) = 1$, $O_2(S_3) = 1$ ve $O_3(S_3) = A_3$'tür. Böylece $O_2(S_4 \times S_3) = V_4 \times 1$'in mertebesi 4, $O_3(S_4 \times S_3) = 1 \times A_3$'ün mertebesi 3'tür. Fitting alt grubunun mertebesi 12'dir.
:::

::: solution exr:gfit-not-quasisimple
Merkez $1 \times \mathbb{Z}/2$'dir ve ona göre bölüm grubu, basit bir grup olan $A_5$'tir. Ama $[G, G] = A_5 \times 1 \ne G$'dir, dolayısıyla $G$ mükemmel değildir.

$A_5 \times 1$ normal alt grubu basittir ve değişmeli değildir, dolayısıyla bir bileşendir. Başka bir bileşen onunla değişmeli olurdu ve böylece değişmeli $1 \times \mathbb{Z}/2$ grubunun içinde olurdu. Demek ki tek bileşen budur.
:::

::: solution exr:gfit-subnormal-nilpotent
$S$ nilpotent olsun ve $S = S_0 \trianglelefteq S_1 \trianglelefteq \dots \trianglelefteq S_m = G$ onun bir zinciri olsun. $S \le F(S_i)$ olduğunu $i$ üzerinde tümevarımla gösteriyoruz. $i = 0$ için $F(S) = S$'dir. $i < m$ ile $S \le F(S_i)$ olsun. $F(S_i)$ grubu $S_i$'de karakteristiktir ve $S_i$, $S_{i+1}$'de normaldir. Demek ki $F(S_i)$, $S_{i+1}$'in nilpotent bir normal alt grubudur (@lem:prim-characteristic) ve $S \le F(S_i) \le F(S_{i+1})$ olur. $i = m$ için $S \le F(G)$ elde ederiz.
:::

::: solution exr:gfit-star-quotients
1. $G$ çözülebilirse her $H$ bölüm grubu çözülebilirdir ve bileşeni yoktur. Demek ki $F^*(H) = F(H)$'dir.

   Karşıtı için $|G|$ üzerinde tümevarım kullanıyoruz. $G = 1$ grubu çözülebilirdir. $G \ne 1$ olsun. @thm:gfit-bender gereğince $F^*(G) \ne 1$'dir, dolayısıyla $F(G) = F^*(G) \ne 1$'dir. $G/F(G)$'nin her bölüm grubu $G$'nin bir bölüm grubudur, dolayısıyla tümevarımla $G/F(G)$ çözülebilirdir. $F(G)$ de çözülebilir olduğundan $G$ çözülebilirdir (@thm:solv-closure).
2. $V$, 25 ötelemenin grubu olsun. Değişmeli bir normal alt gruptur, dolayısıyla $V \le F(G)$'dir. Bir $v \mapsto Av + b$ dönüşümü, ancak ve ancak $Aw = w$ ise $w$ ile yapılan ötelemeyle değişmelidir. Bu bütün $w$'ler için geçerliyse $A = I$'dır. Demek ki $C_G(V) = V$'dir. $G$'nin bir bileşeni $F(G)$ ile, dolayısıyla $V$ ile değişmeli olurdu ve $V$'nin içinde olurdu. $V$ değişmeli olduğundan bu olanaksızdır. Demek ki $E(G) = 1$ ve $F^*(G) = F(G)$'dir. $G/V \cong \mathrm{SL}_2(5)$ bölüm grubu çözülebilir değildir, dolayısıyla $G$ çözülebilir değildir.
:::

::: solution exr:gfit-cyclic
$F = F(G)$ olsun. $F$ değişmelidir, dolayısıyla $F \le C_G(F)$'dir; @thm:gfit-solvable gereğince de $C_G(F) \le F$'dir. Demek ki $C_G(F) = F$'dir ve @eq:gfit-action gereğince $G/F$, $\operatorname{Aut}(F)$'ye gömülür. Devirli bir grubun otomorfizma grubu değişmelidir (@prop:hom-aut-cyclic). Demek ki $G/F$ değişmelidir ve $G' \le F$ devirlidir.
:::

::: solution exr:gfit-perfect-center
$W/Z(G)$, $G/Z(G)$'nin merkezi olsun. O zaman $[G, W] = [W, G] \le Z(G)$'dir ve böylece
$$
[[G, W], G] = 1 \quad \text{ve} \quad [[W, G], G] = 1 .
$$ {#eq:gfit-perfect-center}
@lem:pgrp-three-subgroups gereğince $[[G, G], W] = 1$ elde ederiz. $[G, G] = G$ olduğundan $W$ grubu $G$'de merkezîdir. Demek ki $W = Z(G)$'dir.
:::

::: solution exr:gfit-wreath
$B = T_1 \times \dots \times T_k$, $W = T \wr S_k$'nin taban grubu olsun. Her $T_i$, $B$'de normaldir ve $B$, $W$'de normaldir. Demek ki $T_i$ basit grupları bileşendir.

$K$ başka bir bileşen olsun. @thm:gfit-layer gereğince her $T_i$ ile değişmelidir, dolayısıyla $K \le C_W(B)$'dir. $b \in B$ ve $\sigma \ne 1$ olan bir $b\sigma$ elemanı en az bir $T_i$'yi başka bir çarpana gönderir, dolayısıyla $B$'yi merkezlemez. Böylece $C_W(B) = Z(B) = 1$ ve $K = 1$ olur; bu bir çelişkidir.

Demek ki $E(W) = B$'dir. $F(W)$ grubu @eq:gfit-ef gereğince $E(W)$ ile değişmelidir, dolayısıyla $F(W) \le C_W(B) = 1$'dir. Böylece $F^*(W) = B$'dir.
:::

::: solution exr:gfit-solvable-core
Çözülebilir bir grup $p$-çözülebilirdir. $O_{p'}(G) = 1$ ise @thm:gfit-hall-higman teoreminin 1. maddesi $C_G(O_p(G)) \le O_p(G)$ verir.

Tersine, $C_G(O_p(G)) \le O_p(G)$ olsun. $O_{p'}(G)$ ve $O_p(G)$ normal alt gruplarının mertebeleri aralarında asaldır, dolayısıyla $1$'de kesişirler ve birbirleriyle değişmelidirler (@lem:sdp-commute). Demek ki $O_{p'}(G) \le C_G(O_p(G)) \le O_p(G)$ ve $O_{p'}(G) = 1$ olur.

İkinci argüman $G$'nin çözülebilir olduğunu kullanmaz, dolayısıyla bu yön her sonlu grup için doğrudur. Birincisi $G = A_5$ ve $p = 2$ için yanlıştır: $O_2(G)$ ile $O_{2'}(G)$'nin ikisi de $1$'dir, ama $C_G(1) = G$'dir.
:::

::: solution exr:gfit-aut-a5
Eşleme, çekirdeği $C_{S_5}(A_5)$ olan bir $S_5 \to \operatorname{Aut}(A_5)$ homomorfizması verir. Bu çekirdek, $S_5$'in $A_5$'i içermeyen bir normal alt grubudur, dolayısıyla @cor:alt-normal-sn gereğince $1$'dir.

Dönüşüm örtendir. $A_5$'te mertebesi 3 olan bir eleman bir 3-devirdir, çünkü iki ayrık 3-devir altı nokta gerektirir. Demek ki $A_5$'in her $\alpha$ otomorfizması 3-devirleri 3-devirlere gönderir. @lem:gfit-transpositions lemmasının 2. maddesi gereğince bir $g \in S_5$ ile eşlemedir. Özel olarak $|\operatorname{Aut}(A_5)| = 120$'dir.
:::

::: solution exr:gfit-normal-fitting
$F(N)$ grubu $N$'de karakteristiktir, dolayısıyla $G$'de normaldir (@lem:prim-characteristic). Nilpotenttir, dolayısıyla $F(N) \le N \cap F(G)$'dir. Öteki yönde $N \cap F(G)$, $N$'nin bir normal alt grubudur ve $F(G)$'nin bir alt grubu olarak nilpotenttir. Demek ki $F(N)$'nin içindedir.

$G = S_3$ ve $H = \langle (1\ 2) \rangle$ için $F(H) = H$'dir, ama $H \cap F(G) = H \cap A_3 = 1$'dir.
:::

::: solution exr:gfit-s6-classes
1. Bir sınıfı, 1'den uzun devirlerin uzunluklarıyla yazıyoruz.

   | Tip | Mertebe | Büyüklük | Tip | Mertebe | Büyüklük |
   | --- | --- | --- | --- | --- | --- |
   | $()$ | 1 | 1 | $(4)$ | 4 | 90 |
   | $(2)$ | 2 | 15 | $(4, 2)$ | 4 | 90 |
   | $(2, 2)$ | 2 | 45 | $(5)$ | 5 | 144 |
   | $(2, 2, 2)$ | 2 | 15 | $(6)$ | 6 | 120 |
   | $(3)$ | 3 | 40 | $(3, 2)$ | 6 | 120 |
   | $(3, 3)$ | 3 | 40 | | | |

   Bir otomorfizma bir elemanın mertebesini ve bir sınıfın büyüklüğünü korur. Demek ki yalnızca $(2)$ ile $(2, 2, 2)$, $(3)$ ile $(3, 3)$, $(4)$ ile $(4, 2)$, $(6)$ ile $(3, 2)$ yer değiştirebilir. Ama $\varphi$, indeksi 2 olan tek alt grup $A_6$'yı kendisine gönderir, dolayısıyla işareti korur. 4-devirler tek permütasyondur, $(4, 2)$ tipindeki elemanlar çift permütasyondur. Demek ki geriye üç çift kalır.
2. Birinci çift @thm:gfit-s6 gereğince yer değiştirir.

   $\varphi$'nin 3-devirleri 3-devirlere gönderdiğini varsayalım. @lem:gfit-transpositions lemmasının 2. maddesi gereğince bütün $x \in A_6$ için $\varphi(x) = gxg^{-1}$ olan bir $g \in S_6$ vardır. $\psi(s) = g^{-1}\varphi(s)g$ olsun; o zaman $\psi$, $A_6$ üzerinde birim dönüşümdür. $s \in S_6$ ve $x \in A_6$ için $\psi(s)x\psi(s)^{-1} = \psi(sxs^{-1}) = sxs^{-1}$ elde ederiz. Demek ki $s^{-1}\psi(s)$, $A_6$'yı merkezler ve $1$'dir. Böylece $\varphi$, $g$ ile eşlemedir, ama $\varphi$ iç değildir. Demek ki ikinci çift yer değiştirir.

   $c$ bir 6-devir olsun. O zaman $c^3$, $(2, 2, 2)$ tipindedir, dolayısıyla $\varphi(c)^3 = \varphi(c^3)$ bir transpozisyondur. Bir 6-devrin küpü bir transpozisyon değildir. Demek ki $\varphi(c)$, mertebesi 6 olan ve öteki $(3, 2)$ tipinde bir elemandır.
:::

::: solution exr:gfit-all-subnormal
$P$, $G$'nin bir Sylow alt grubu olsun ve $N_G(P) \ne G$ olduğunu varsayalım. $N_G(P)$ alt grubu altnormal bir has alt gruptur, dolayısıyla $G$'nin bir $M$ has normal alt grubunun içindedir. O zaman $P \le M$, $M$'nin bir Sylow alt grubudur. Frattini argümanı (@prop:syl-frattini) $G = M \cdot N_G(P) = M$ verir; bu bir çelişkidir. Demek ki her Sylow alt grubu normaldir ve @thm:solv-finite-nilpotent gereğince $G$ nilpotenttir.
:::

::: solution exr:gfit-involutions
1. $x \in K$ olsun. Her $g \in G$ için $\langle x, gxg^{-1} \rangle$ grubu bir 2-grubudur, dolayısıyla nilpotenttir. @thm:gfit-baer gereğince $x \in F(G)$'dir. $F(G)$'nin Sylow 2-alt grubu $O_2(G)$'dir ve $F(G)$'nin mertebesi 2 olan bütün elemanlarını içerir. Demek ki $K \subseteq O_2(G)$'dir. $K$, $G$'yi ürettiğinden $G = O_2(G)$ elde ederiz.
2. $x, y \in K$, $x \ne y$ olsun ve $z = xy$'nin mertebesi $m$ olsun. O zaman $xzx^{-1} = yx = z^{-1}$'dir. Demek ki $\langle z \rangle$, $\langle x, y \rangle = \langle z, x \rangle$'te normaldir ve bu grubun mertebesi $2m$'yi böler. $m$, 2'nin bir kuvveti ise bu bir 2-grubudur ve madde 1'i kullanabiliriz. $x = y$ için grubun mertebesi 2'dir.
:::

::: solution exr:gfit-complete
$I = \operatorname{Inn}(T) \cong T$ olsun. $A$ grubu hemen hemen basittir, dolayısıyla @prop:gfit-almost-simple gereğince $F^*(A) = I$'dır. @thm:gfit-bender gereğince $C_A(I) \le I$'dır, dolayısıyla $C_A(I) = Z(I) = 1$'dir. Özel olarak $Z(A) = 1$'dir.

$\beta$, $A$'nın bir otomorfizması olsun. $F^*(A) = I$ karakteristik alt grubunu kendisine gönderir. $t \mapsto c_t$, $T$'den $I$'ya bir izomorfizma olduğundan, bütün $t \in T$ için $\beta(c_t) = c_{\alpha(t)}$ olan bir $\alpha \in \operatorname{Aut}(T) = A$ vardır. @eq:gfit-inner-conjugate gereğince bu $\alpha c_t \alpha^{-1}$'dir.

$a \in A$ için $\psi(a) = \alpha^{-1}\beta(a)\alpha$ olsun. Bu, $A$'nın bir otomorfizmasıdır ve $I$ üzerinde birim dönüşümdür. $a \in A$ ve $i \in I$ için $aia^{-1} \in I$'dır, dolayısıyla $\psi(a)i\psi(a)^{-1} = \psi(aia^{-1}) = aia^{-1}$ olur. Demek ki $a^{-1}\psi(a)$, $I$'yı merkezler ve $1$'dir. Böylece $\psi$ birim dönüşümdür ve $\beta$, $\alpha$ ile eşlemedir.
:::

::: solution exr:gfit-transitive-six
Bir yol, bütün alt grupları devirli olanlardan kurmaktır. $1$ ile başlayın ve bulunan her $H$ alt grubuna bir $x$ elemanı daha ekleyin. Her eşlenik sınıfından bir alt grup tutun. Bu, $S_6$'nın alt gruplarının 56 sınıfını verir ve bunların 16'sı geçişlidir. `fitting` paketindeki `TestTransitiveSix` testi şu listeyi bulur:

| $\lvert G \rvert$ | $\lvert F(G) \rvert$ | $\lvert F^*(G) \rvert$ | Grup sayısı |
| --- | --- | --- | --- |
| 6 | 3 | 3 | 1 |
| 6 | 6 | 6 | 1 |
| 12 | 4 | 4 | 1 |
| 12 | 6 | 6 | 1 |
| 18 | 9 | 9 | 1 |
| 24 | 4 | 4 | 2 |
| 24 | 8 | 8 | 1 |
| 36 | 9 | 9 | 2 |
| 48 | 8 | 8 | 1 |
| 60 | 1 | 60 | 1 |
| 72 | 9 | 9 | 1 |
| 120 | 1 | 60 | 1 |
| 360 | 1 | 360 | 1 |
| 720 | 1 | 360 | 1 |

Dört satırda $F(G) = 1$'dir. O zaman $F^*(G)$, değişmeli olmayan basit grupların bir çarpımıdır ve 60 ya da 360 olan mertebesi yalnızca bir çarpana izin verir. Demek ki bu dört grup @prop:gfit-almost-simple gereğince hemen hemen basittir. Öteki on iki grup için $F(G) \ne 1$'dir ve bunlar hemen hemen basit değildir.
:::

::: solution exr:gfit-lean
1. 4 ve 9 mertebeleri aralarında asaldır, dolayısıyla $M \cap N = 1$ ve $|MN| = 36$'dır. Demek ki $G = MN$, nilpotent iki normal alt grubun bir çarpımıdır ve @thm:gfit-fitting gereğince nilpotenttir. Bu durumda genel teoreme gerek yoktur: $M$ ile $N$ birbiriyle değişmelidir, dolayısıyla $G \cong M \times N$'dir.
2. Lean'deki ispat bu ikinci yolu izler.

```lean
import Mathlib

/-- A group of order 36 with normal subgroups of orders 4 and 9 is nilpotent. -/
theorem nilpotent_of_card_36 {G : Type*} [Group G] [Finite G]
    (h : Nat.card G = 36) (M N : Subgroup G) [M.Normal] [N.Normal]
    (hM : Nat.card M = 4) (hN : Nat.card N = 9) : Group.IsNilpotent G := by
  -- M and N are a 2-group and a 3-group, so they are nilpotent.
  have : Fact (Nat.Prime 2) := ⟨Nat.prime_two⟩
  have : Fact (Nat.Prime 3) := ⟨Nat.prime_three⟩
  have : Group.IsNilpotent M :=
    (IsPGroup.of_card (n := 2) (by rw [hM]; norm_num) : IsPGroup 2 M).isNilpotent
  have : Group.IsNilpotent N :=
    (IsPGroup.of_card (n := 2) (by rw [hN]; norm_num) : IsPGroup 3 N).isNilpotent
  -- The orders are coprime, so M and N meet in 1 and commute.
  have hc : M.IsComplement' N :=
    Subgroup.isComplement'_of_coprime (by rw [hM, hN, h]) (by rw [hM, hN]; decide)
  have hcomm : ∀ (m : M) (n : N), Commute (m : G) (n : G) := fun m n =>
    Subgroup.commute_of_normal_of_disjoint M N inferInstance inferInstance
      hc.disjoint m n m.2 n.2
  -- So (m, n) ↦ mn is a homomorphism of M × N onto G.
  let f : M × N →* G := MonoidHom.noncommCoprod M.subtype N.subtype hcomm
  refine Group.nilpotent_of_surjective f fun g => ?_
  obtain ⟨p, hp⟩ := hc.surjective g
  exact ⟨p, hp⟩
```
:::
