---
title: "Frobenius teoremi"
source: content/A15-finite-group-theory/05-fusion/06-fusn-frobenius.md
source_hash: "4ec77fbe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S_4$ grubunun normal 2-tümleyeni yoktur, $\mathrm{SL}_2(3)$'ün de yoktur: iki grupta da mertebesi 3 olan elemanlar 1 ile birlikte bir alt grup oluşturmaz. Burnside teoremi normal bir tümleyen için yalnızca yeterli bir koşul verir. Şimdi böyle bir tümleyeni olan grupları karakterize edebiliriz. Bir yönde Alperin teoremini, öteki yönde odak alt grubunu kullanırız.

## Tanım ve ilk özellikler

::: definition def:fusn-p-nilpotent (p-nilpotent grup) {lean="none: not in Mathlib"}
Bir [[normal-p-complement|normal p-tümleyeni]] olan sonlu bir gruba **p-nilpotent grup** (p-nilpotent group) denir.
:::

Bir $K$ normal $p$-tümleyeni, mertebesi $p$ ile aralarında asal olan bütün elemanların kümesidir. Demek ki en çok bir tane vardır. $P$ bir Sylow $p$-alt grubu ise $G = K \rtimes P$'dir. Her $p$-grubu $K = 1$ ile, mertebesi $p$ ile aralarında asal olan her grup $K = G$ ile $p$-nilpotenttir. $S_3$ grubu 2-nilpotenttir ama 3-nilpotent değildir. Sözcük yerindedir, çünkü sonlu bir grup ancak ve ancak bütün $p$'ler için $p$-nilpotent ise nilpotenttir (@exr:fusn-nilpotent).

::: lemma lem:fusn-inherit (Alt gruplar ve bölüm grupları) {lean="none: not in Mathlib"}
$K$, $G$'nin bir normal $p$-tümleyeni olsun. $H \le G$ ise $H \cap K$, $H$'nin bir normal $p$-tümleyenidir. $N \trianglelefteq G$ ise $KN/N$, $G/N$'nin bir normal $p$-tümleyenidir.
:::

::: proof
$H \cap K$ grubu $H$'de normaldir ve mertebesi $|K|$'yi böler. $H/(H \cap K)$ bölüm grubu, $G/K$ $p$-grubunun $HK/K$ alt grubuna izomorftur. İkinci iddia için: $KN/N \cong K/(K \cap N)$'nin mertebesi $p$ ile aralarında asaldır. $|G : KN|$ indeksi $|G : K|$'yi böler.
:::

## Teorem

::: theorem thm:fusn-frobenius (Frobenius) {lean="none: not in Mathlib"}
$P$, sonlu bir $G$ grubunun bir Sylow $p$-alt grubu olsun. Aşağıdakiler denktir.

1. $G$, $p$-nilpotenttir.
2. $G$'nin her $Q \ne 1$ $p$-alt grubu için $N_G(Q)$, $p$-nilpotenttir.
3. $G$'nin her $Q$ $p$-alt grubu için $N_G(Q)/C_G(Q)$ bir $p$-grubudur.
4. $P$, $P$'de füzyonu denetler.
5. $P$'nin $G$ içinde eşlenik olan iki elemanı $P$ içinde eşleniktir.
:::

Plan şudur: @fig:fusn-frobenius içindeki gibi bir çember boyunca dolaşırız. 1'den 3'e kadar olan adımlar kısadır. 3'ten 4'e geçerken Alperin teoremini kullanırız. 5'ten 1'e geçen adım, bölüm grubu bir $p$-grubu olan en küçük normal alt gruba bakar ve onun odak alt grubunu Sylow alt grubuyla karşılaştırır.

::: figure fig:fusn-frobenius {fig=a15-fusn-frobenius width=0.95}
@thm:fusn-frobenius teoreminin beş ifadesi ve ispatın adımları. 5'ten 1'e geri dönen ok uzun olandır: orada elemanlar üzerindeki bir koşul bir normal alt grup verir.
:::

::: proof
*1, 2'yi gerektirir.* Bu, $N_G(Q)$ alt grubu için @lem:fusn-inherit lemmasıdır.

*2, 3'ü gerektirir.* $Q = 1$ için bölüm grubu 1'dir. $Q \ne 1$ olsun ve $K$, $N_G(Q)$'nun normal $p$-tümleyeni olsun. $K$ da $Q$ da $N_G(Q)$'da normaldir. Demek ki $[K, Q] \le K \cap Q = 1$ ve $K \le C_G(Q)$'dur. Böylece $N_G(Q)/C_G(Q)$, $N_G(Q)/K$ $p$-grubunun bir bölüm grubudur.

*3, 4'ü gerektirir.* $c_g : A \to P$, $A \le P$ ve $gAg^{-1} \le P$ olan bir dönüşüm olsun. @thm:fusn-alperin gereğince bu, $g_i \in N_G(Q_i)$ ve $Q_i$ tam normallenmiş olmak üzere $c_{g_i}$ dönüşümlerinin bir çarpımıdır. O zaman $N_P(Q_i)$, $N_G(Q_i)$'nin bir Sylow $p$-alt grubudur. Bunun $N_G(Q_i)/C_G(Q_i)$ $p$-grubundaki görüntüsü bir Sylow $p$-alt grubudur, dolayısıyla bölüm grubunun tamamıdır. Demek ki $N_G(Q_i) = N_P(Q_i)C_G(Q_i)$'dir. $u_i \in P$ ve $c_i \in C_G(Q_i)$ ile $g_i = u_ic_i$ yazın. $Q_i$ üzerinde $g_i$'nin ve $u_i$'nin dönüşümleri eşittir. Demek ki $c_g$, $A$ üzerinde $u_m \cdots u_1 \in P$ ile eşlemedir.

*4, 5'i gerektirir.* @def:fusn-control tanımında $A = \langle x \rangle$ alın.

*5, 1'i gerektirir.* $K = O^p(G)$, $G/K$ bir $p$-grubu olacak biçimde $G$'nin en küçük normal alt grubu olsun (@exr:tnsf-kernel). O zaman $R = P \cap K$, $K$'nin bir Sylow $p$-alt grubudur. $R = 1$ olduğunu gösterelim. O zaman $p$, $|K|$'yi bölmez ve $K$ bir normal $p$-tümleyenidir.

Önce, $K$'nin indeksi $p$ olan hiçbir normal alt grubu yoktur. Olsaydı $O^p(K) < K$ olurdu. $O^p(K)$ grubu $K$'de karakteristiktir, dolayısıyla $G$'de normaldir (@lem:prim-characteristic). $|G : O^p(K)|$ indeksi $p$'nin bir kuvvetidir ve bu, $K$'nin seçimiyle çelişir. $K$ grubu ve onun $R$ Sylow alt grubu için @cor:fusn-abelian-quotient gereğince $\operatorname{Foc}_K(R) = R$ elde ederiz.

Şimdi $k \in K$ olmak üzere $x$ ve $y = kxk^{-1}$, $R$'nin elemanları olsun. 5 gereğince $y = uxu^{-1}$ olan bir $u \in P$ vardır. Demek ki $x^{-1}y = [x^{-1}, u] \in [R, P]$'dir. Bu elemanlar $\operatorname{Foc}_K(R)$'yi üretir. Böylece $R \le [R, P]$ olur.

$R$ grubu $P$'de normaldir. $R \ne 1$ ise @lem:pgrp-basic gereğince $P$'nin, $P$ grubu $R/R_1$ üzerinde birim dönüşüm olarak etki edecek biçimde bir $R_1 < R$ normal alt grubu vardır. Demek ki $[R, P] \le R_1 < R$ olur; bu bir çelişkidir. Demek ki $R = 1$'dir.
:::

::: example ex:fusn-not-nilpotent (Koşulun bozulduğu yer)
$S_4$ içinde $V$ alt grubu normaldir ve $N_G(V)/C_G(V) \cong S_3$ bir 2-grubu değildir. $\mathrm{SL}_2(3)$ içinde $Q_8$ Sylow alt grubu normaldir. $Q_8$'in merkezleyeni $\{I, -I\}$'dır ve bölüm grubunun mertebesi 12'dir. Demek ki iki grup da 2-nilpotent değildir. İki durumda da bir alt grup 3'ü bozar ve öteki bütün alt gruplar onu sağlar. $S_4$ içinde öteki her $Q \ne 1$ 2-alt grubunun normalleyeni bir 2-grubudur: $P$'nin ya da $U$'nun bir eşleniği. $\mathrm{SL}_2(3)$ için, mertebesi 4 olan devirli bir alt grubun normalleyeni $Q_8$'dir. Demek ki koşul 3'ü küçük $Q$ alt grupları için test etmek yetmez.

$\mathrm{SL}_2(3)$ grubu bir şey daha gösterir. Sylow 2-alt grubunun mertebesi 2 olan tek bir $-I$ elemanı vardır ve bu eleman başka hiçbir elemanla kaynaşık değildir. Füzyon, mertebesi 4 olan elemanlar arasında gerçekleşir: bunların altısı da eşleniktir.
:::

## Daha kısa bir koşul listesi

Koşul 3 bütün $p$-alt gruplardan söz eder. @thm:fusn-essential ile daha azı yeter.

::: corollary cor:fusn-few-conditions (Esas alt gruplarla Frobenius) {lean="none: not in Mathlib"}
$G$ grubu, ancak ve ancak $N_G(P) = PC_G(P)$ ise ve $P$'nin hiçbir alt grubu esas değilse $p$-nilpotenttir.
:::

::: proof
$G$, $p$-nilpotent olsun. Teoremin 3. maddesi gereğince $N_G(P)/PC_G(P)$ bir $p$-grubudur. Mertebesi $p$ ile aralarında asaldır, dolayısıyla bu grup 1'dir. Her $Q \le P$ için $N_G(Q)/QC_G(Q)$ bölüm grubu bir $p$-grubudur. Bu grup 1 ise tanım gereği güçlü $p$-gömülü hiçbir alt grubu yoktur. Değilse @lem:fusn-embedded gereğince yine yoktur, çünkü bir $p$-grubunun yalnızca bir Sylow $p$-alt grubu vardır. Demek ki $Q$ esas değildir.

Tersine, iki koşul geçerli olsun. @thm:fusn-essential gereğince her $c_g : A \to P$ dönüşümü $N_G(P) = PC_G(P)$'den gelen dönüşümlerin bir çarpımıdır ve bunlar $P$'den gelen dönüşümlerdir. Demek ki $P$ füzyonu denetler ve $G$, $p$-nilpotenttir.
:::

::: example ex:fusn-order-prime-to-three (3 ile bölünmeyen mertebeler)
$G$'nin Sylow 2-alt grubu $D_4$'e izomorf olsun ve 3, $|G|$'yi bölmesin. @cor:fusn-dihedral gereğince $|N_G(V)/C_G(V)|$ ve $|N_G(U)/C_G(U)|$ sayıları 2 ya da 6'dır, dolayısıyla ikisi de 2'dir. O zaman $P$'nin hiçbir alt grubu esas değildir ve oradaki ispatta olduğu gibi $N_G(P) = PC_G(P)$'dir. Demek ki $G$'nin bir normal 2-tümleyeni vardır. $S_4$, $\mathrm{GL}_3(2)$ ve $A_6$ gruplarının hepsinin mertebesi 3 ile bölünür ve şimdi bunun zorunlu olduğunu biliyoruz.
:::

::: check chk:fusn-frobenius
1. Kısım 5.1'deki beş gruptan hangileri 2-nilpotenttir?
2. $P$, $G$'nin normal bir Sylow $p$-alt grubu olsun. $G$'nin, ancak ve ancak bir $K$ alt grubu için $G = P \times K$ ise $p$-nilpotent olduğunu gösterin.
3. @thm:fusn-frobenius teoreminin ispatının hangi adımı, 3'te bütün $Q$ alt gruplarına izin verilmesini kullanır?
:::
