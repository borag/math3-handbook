---
title: Burnside teoremi
source: content/A15-finite-group-theory/04-transfer/04-tnsf-burnside.md
source_hash: "189ecb72"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $H$, sonlu bir grubun bir $P$ Sylow $p$-alt grubu olsun. $P/P'$'ye transfer ne zaman aşikâr değildir? @lem:tnsf-evaluation formülündeki $s_j^{-1}g^{r_j}s_j$ çarpanları, $g$'nin kuvvetlerinin $P$'de olan eşlenikleridir. $g \in P$ ise ve bütün bu çarpanlar $g^{r_j}$'ye eşitse, önceki kısımdaki gibi $g^{|G : P|}$ kuvvetini elde ederiz. Demek ki $P$'nin hangi elemanlarının $G$'de eşlenik olduğunu bilmek zorundayız.

## Normal tümleyenler

::: definition def:tnsf-normal-complement (Normal p-tümleyeni) {lean="none: Mathlib has no name for it, its transfer theorem speaks about a complement of the kernel"}
$p$ bir asal ve $G$ sonlu bir grup olsun. $G$'nin, $p$'nin $|K|$'yi bölmediği ve $|G : K|$'nin $p$'nin bir kuvveti olduğu bir $K$ normal alt grubuna $G$'nin bir **normal p-tümleyeni** (normal p-complement) denir.
:::

$P$ bir Sylow $p$-alt grubu ise tanım $G = KP$ ve $K \cap P = 1$ olduğunu söyler. Demek ki $G = K \rtimes P$ ve $G/K \cong P$ olur, bkz. @fig:tnsf-complement. $K$ alt grubu, $G$'nin, mertebesi $p$ ile aralarında asal olan bütün elemanlarından oluşur: böyle bir elemanın $G/K$ $p$-grubundaki görüntüsü aşikârdır. Böylece en çok bir normal $p$-tümleyeni vardır. Bir tane varsa, mertebesi $p$ ile aralarında asal olan iki elemanın çarpımının mertebesi de $p$ ile aralarında asaldır. $p$, $|G|$'yi bölmüyorsa $K = G$ olur.

::: figure fig:tnsf-complement {fig=a15-tnsf-complement width=0.85}
$G = D_6$'nın $K = \langle r^2 \rangle$ normal 2-tümleyeni. Her sütun $K$'nin bir yan kümesidir ve $P = \{1, r^3, s, r^3s\}$'nin tam olarak bir elemanını, dolu bir kutuda içerir. Alttaki satırdaki $G/K$ bölüm grubu, $P$'nin bir kopyasıdır.
:::

::: example ex:tnsf-complements (Hangi gruplarda vardır?)
$S_3$ grubunun $A_3$ normal 2-tümleyeni vardır. Normal 3-tümleyeni yoktur, çünkü mertebesi 2 olan elemanlar bütün grubu üretir. $A_4$ grubunun $V_4$ normal 3-tümleyeni vardır ve normal 2-tümleyeni yoktur. Nilpotent bir grubun her $p$ için bir normal $p$-tümleyeni, yani öbür Sylow alt gruplarının çarpımı vardır (@thm:solv-finite-nilpotent). Değişmeli olmayan bir basit grubun, mertebesinin hiçbir asal böleni için normal tümleyeni yoktur.
:::

## Bir Sylow alt grubunun merkezindeki eşlenik elemanlar

::: lemma lem:tnsf-burnside-fusion (Burnside) {lean="none: a step in the Mathlib proof of the transfer theorem, not stated in this form"}
$P$, sonlu bir $G$ grubunun bir Sylow $p$-alt grubu olsun. $Z(P)$'nin iki elemanı $G$'de eşlenikse $N_G(P)$'de de eşleniktir.
:::

::: proof
$x, y \in Z(P)$ ve $y = gxg^{-1}$ olsun. $g$'yi, $P$'yi normalleyecek biçimde değiştirmek istiyoruz. $g$'yi soldan, $y$ ile değişmeli olan bir elemanla çarpabiliriz.

$y \in Z(P)$ olduğundan $P$ grubu $C_G(y)$'nin içindedir. $x \in Z(P)$ olduğundan $gPg^{-1}$ grubu $gxg^{-1} = y$'yi merkezler ve o da $C_G(y)$'nin içindedir. İki grup da $C_G(y)$'nin Sylow $p$-alt grubudur. @thm:syl-second gereğince $cgPg^{-1}c^{-1} = P$ olan bir $c \in C_G(y)$ elemanı vardır. O zaman $n = cg$, $N_G(P)$'dedir ve $nxn^{-1} = cyc^{-1} = y$ olur.
:::

$P$ değişmeliyse $Z(P) = P$'dir ve lemma $P$'nin bütün elemanlarından söz eder. Öbür gruplar için kısıtlama gereklidir. $S_4$'te $P$, @ex:tnsf-s4 örneğindeki, $N_G(P) = P$ olan Sylow 2-alt grubu olsun. $P$'nin $(1\ 2)(3\ 4)$ ve $(1\ 3)(2\ 4)$ elemanları $S_4$'te eşleniktir. $P$'de eşlenik değildirler, çünkü ikincisi $P$'de merkezîdir, birincisi değildir. Bölüm 5 bu problemi inceler.

## Teorem

::: theorem thm:tnsf-burnside (Burnside'ın normal p-tümleyeni teoremi) {lean="none: Mathlib has it as MonoidHom.ker_transferSylow_isComplement' and MonoidHom.not_dvd_card_ker_transferSylow"}
$P$, sonlu bir $G$ grubunun bir Sylow $p$-alt grubu olsun. $P$, $N_G(P)$'nin merkezinin içindeyse $G$'nin bir normal $p$-tümleyeni vardır.
:::

::: proof
$P$ grubu değişmelidir. Demek ki transfer bir $V : G \to P$ homomorfizmasıdır. $P$ üzerinde birebir örten olduğunu gösteriyoruz. O zaman çekirdeği tümleyendir.

$x \in P$ olsun. @lem:tnsf-evaluation gereğince $V(x)$, $s_j^{-1}x^{r_j}s_j \in P$ elemanlarının çarpımıdır. $x^{r_j}$ ve $s_j^{-1}x^{r_j}s_j$ elemanlarının ikisi de $P = Z(P)$'dedir ve $G$'de eşleniktir. @lem:tnsf-burnside-fusion gereğince $N_G(P)$'nin bir elemanıyla eşleniktirler. Ama böyle bir eleman $P$'nin bütün elemanlarıyla değişmelidir, dolayısıyla $s_j^{-1}x^{r_j}s_j = x^{r_j}$ olur. Böylece
$$
V(x) = \prod_j x^{r_j} = x^{|G : P|} .
$$ {#eq:tnsf-burnside-power}
$|G : P|$ sayısı $p$ ile aralarında asaldır, dolayısıyla kuvvet dönüşümü $P$ üzerinde birebir örtendir.

$K$, $V$'nin çekirdeği olsun. O zaman $V(G) = P$ ve $|G : K| = |P|$ olur. Demek ki $|K| = |G : P|$, $p$ ile aralarında asaldır ve $K$ bir normal $p$-tümleyenidir.
:::

$P$ üzerindeki varsayım, $N_G(P) = C_G(P)$ ile aynıdır. $P \le N_G(P)$ olduğundan $P$'nin değişmeli olmasını da içerir. $P$'nin kendi normalleyeni olması yetmez; bunu $S_4$'ün bir Sylow 2-alt grubu gösterir. $P$'nin değişmeli olması da yetmez; bunu $N_G(P) \cong A_4$ olan $p = 2$ için $A_5$ gösterir. Bu iki gruptan hiçbirinin normal 2-tümleyeni yoktur.

## En küçük asal

$G$'yi bilmeden $N_G(P) = C_G(P)$ nasıl doğrulanabilir? $N_G(P)/C_G(P)$ bölüm grubu, $\operatorname{Aut}(P)$'nin bir alt grubuna izomorftur. $P$ değişmeliyse $P \le C_G(P)$ olur ve bölüm grubunun mertebesi $p$ ile aralarında asaldır. Demek ki $|G|$ ile $|\operatorname{Aut}(P)|$'nin $p$'den başka ortak asal böleni olmaması yeter.

::: corollary cor:tnsf-smallest-prime (En küçük asal için devirli Sylow alt grubu) {lean="none: Mathlib has IsCyclic.isComplement' for the smallest prime divisor"}
$p$, $|G|$'nin en küçük asal böleni olsun ve $G$'nin Sylow $p$-alt grupları devirli olsun. O zaman $G$'nin bir normal $p$-tümleyeni vardır.
:::

::: proof
$P$, mertebesi $p^e$ olan bir Sylow $p$-alt grubu olsun. @prop:hom-aut-cyclic gereğince $\operatorname{Aut}(P)$ grubunun mertebesi $p^{e-1}(p-1)$'dir. $|N_G(P) : C_G(P)|$ indeksi bu sayıyı böler ve $p$ ile aralarında asaldır, dolayısıyla $p - 1$'i böler. $|G|$'yi de böler ve $|G|$'nin bütün asal bölenleri en az $p$'dir. Demek ki indeks 1'dir ve @thm:tnsf-burnside uygulanır.
:::

$p = 2$ için bu, @prop:tnsf-regular-sign önermesindeki indeksi 2 olan normal alt grubu yeniden, üstelik daha fazlasını verir: mertebesi, tek sayı olan $|G : P|$'ye eşit bir normal alt grup vardır. Sonraki sonuç, devirli olmayan Sylow alt gruplarını kullanır.

::: corollary cor:tnsf-eight-or-twelve (Sekiz ya da on iki) {lean="none: not in Mathlib"}
$G$ sonlu, değişmeli olmayan bir basit grup ve $p$, $|G|$'nin en küçük asal böleni olsun. O zaman $p^3$, $|G|$'yi böler ya da $p = 2$'dir ve 12, $|G|$'yi böler. Özel olarak $|G|$ çift sayı ise 8'e ya da 12'ye bölünür.
:::

::: proof
$P$ bir Sylow $p$-alt grubu olsun. $G$ grubunun $K$ normal $p$-tümleyeni yoktur. Gerçekten de $K$, 1 ya da $G$ olurdu. $p$, $|G|$'yi böldüğünden $K = G$ durumu olanaksızdır. $K = 1$ ise $G$, merkezi 1'den farklı olan bir $p$-grubudur, dolayısıyla $G$ değişmeli olurdu.

@cor:tnsf-smallest-prime gereğince $P$ devirli değildir, dolayısıyla $|P| \ge p^2$ olur. $|P| = p^2$ olduğunu varsayın. O zaman $P \cong \mathbb{Z}/p \times \mathbb{Z}/p$'dir, çünkü @cor:act-order-p-squared gereğince $P$ değişmelidir. $\operatorname{Aut}(P)$ grubu $\mathrm{GL}_2(\mathbb{F}_p)$'dir ve @prop:syl-gl-order gereğince mertebesi $p(p-1)^2(p+1)$'dir.

@thm:tnsf-burnside gereğince $N_G(P) \ne C_G(P)$ olur. Demek ki $|N_G(P) : C_G(P)|$'yi bölen bir $q$ asalı vardır. Bu asal $p$ değildir, dolayısıyla $q > p$'dir ve $q$, $(p-1)^2(p+1)$'i böler. O zaman $q$, $p + 1$'i böler ve $q = p + 1$ olur. Ardışık iki sayının ikisi birden yalnızca $p = 2$ ve $q = 3$ için asaldır. Demek ki 4 ve 3, $|G|$'yi böler.
:::

$A_5$'in mertebesi $60 = 4 \cdot 15$'tir ve 8'e bölünmez. $\mathrm{GL}_3(2)$'nin mertebesi $168 = 8 \cdot 21$'dir. Tek mertebeli gruplar teoremi gereğince değişmeli olmayan bir basit grubun mertebesi her zaman çift sayıdır [@feitthompson1963], ama bunu burada kullanmıyoruz.

::: example ex:tnsf-order-495 (495 mertebesi)
$|G| = 495 = 9 \cdot 5 \cdot 11$ olsun. Sylow 11-alt gruplarının sayısı 45'i böler ve 11 modülünde 1'dir, dolayısıyla 1 ya da 45'tir. İkinci durumda bir $P$ Sylow 11-alt grubu için $|N_G(P)| = 11$ olur, dolayısıyla $N_G(P) = P$ değişmelidir. @thm:tnsf-burnside gereğince mertebesi 45 olan bir normal alt grup vardır. İki durumda da $G$ basit değildir. Burnside teoremi olmadan saymak gerekir: mertebesi 11 olan 45 alt grup, mertebesi 11 olan 450 eleman içerir ve geriye yalnızca 45 eleman kalır. Sayım bunların bir alt grup oluşturduğunu göstermez. Bunu teorem gösterir.
:::

::: check chk:tnsf-burnside
1. $S_3 \times S_3$, $A_4 \times \mathbb{Z}/2$ ve $D_5$ gruplarından hangilerinin normal 2-tümleyeni vardır?
2. $G$'nin mertebesi $p^am$ ve $P$ Sylow $p$-alt grubu devirli olsun; $m$ ile $p(p-1)$ aralarında asal olsun. $G$'nin normal bir $p$-tümleyeni var mıdır?
3. @thm:tnsf-burnside teoreminin ispatı $G = A_5$ ve $p = 2$ için nerede başarısız olur?
:::
