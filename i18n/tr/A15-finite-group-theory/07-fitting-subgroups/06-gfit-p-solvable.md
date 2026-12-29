---
title: "p-çözülebilir gruplar"
source: content/A15-finite-group-theory/07-fitting-subgroups/06-gfit-p-solvable.md
source_hash: "c0c424f3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yalnızca bir $p$ asalıyla ilgileniyorsak bir grup, çözülebilir olmasa da çözülebilir bir grup gibi davranabilir. $A_5$'te 7 asalının hiçbir rolü yoktur. $A_5 \times S_4$ gibi bir grupta $p = 7$ ile söylenecek bir şey yoktur. Daha ilginç olanlar, $p$ asalının geçtiği, ama hiçbir zaman değişmeli olmayan basit bir parçanın içinde geçmediği gruplardır. Bunlar için $p$-özü, $F(G)$'ninkinden bile güçlü bir denetim verir.

## İki tür adım

Mertebesi $p$ ile aralarında asal olan sonlu bir gruba *$p'$-grubu* denir. İki normal $p'$-alt grubunun çarpımı bir normal $p'$-alt grubudur, çünkü $|MN|$, $|M| \cdot |N|$'yi böler. Demek ki $G$'nin bir en büyük normal $p'$-alt grubu vardır. Bunu $O_{p'}(G)$ ile gösteririz.

::: definition def:gfit-p-solvable (p-çözülebilir grup) {lean="none: not in Mathlib"}
$p$ bir asal olsun. $G$'nin normal alt gruplarından oluşan şu seri varsa sonlu bir $G$ grubuna **p-çözülebilir grup** (p-solvable group) denir:
$$
1 = G_0 \le G_1 \le \dots \le G_n = G
$$ {#eq:gfit-p-series}
burada her $G_i/G_{i-1}$ bölüm grubu bir $p$-grubu ya da bir $p'$-grubudur.
:::

Her çözülebilir grup her $p$ için $p$-çözülebilirdir: bir ana seri alın. $A_5 \times \mathbb{Z}/7$ grubu $7$-çözülebilirdir ve çözülebilir değildir. $S_5$ grubu $2$-çözülebilir değildir, çünkü $A_5$'in bir adım olması gerekirdi. Seriyi bir alt grupla kesiştirirsek ya da bir bölüm grubundaki görüntüsünü alırsak adımlar $p$-grubu ya da $p'$-grubu kalır. Demek ki $p$-çözülebilir grupların alt grupları ve bölüm grupları $p$-çözülebilirdir. Alt gruplar için $H$ ile kesiştiririz ve $H \cap G_i$, $H$'de normaldir.

$N$, $p$-çözülebilir bir $G$ grubunun bir minimal normal alt grubu olsun. $i$, $N \cap G_i \ne 1$ olan en küçük indis olsun. O zaman $N \cap G_i = N$ ve $N \cap G_{i-1} = 1$ olur, dolayısıyla $N$, $G_i/G_{i-1}$'e gömülür. Demek ki
$$
\text{minimal normal bir alt grup, grup } p\text{-çözülebilirse bir } p\text{-grubudur ya da bir } p'\text{-grubudur.}
$$ {#eq:gfit-p-minimal}
Özel olarak $G \ne 1$ ise $O_p(G) \ne 1$ ya da $O_{p'}(G) \ne 1$'dir.

Şimdi olabilecek en büyük adımlarla tırmanabiliriz. $O_{p',p}(G)$, $O_p(G/O_{p'}(G))$'nin $G$'deki ters görüntüsü olsun. Bunun üzerinde yine bölüm grubunun en büyük normal $p'$-alt grubunu alırız ve böyle sürdürürüz. $p$-çözülebilir bir grupta bu seri $G$'ye ulaşır.

::: example ex:gfit-order-72 ($A_4 \times S_3$ grubu)
$G = A_4 \times S_3$, mertebesi 72 olan bir grup olsun ve $S_3$'ün mertebesi 3 olan normal alt grubu için $A_3 = \langle (1\ 2\ 3) \rangle$ yazın.

*2 asalı.* Mertebesi tek sayı olan en büyük normal alt grup $1 \times A_3$'tür. Bölüm grubu $A_4 \times \mathbb{Z}/2$'dir ve onun 2-özü, mertebesi 8 olan $V_4 \times \mathbb{Z}/2$'dir. Demek ki $O_{2',2}(G) = V_4 \times S_3$'ün mertebesi 24'tür. Sonraki adımın mertebesi 3'tür ve $G$'ye ulaşır.

*3 asalı.* Şimdi $O_{3'}(G) = V_4 \times 1$'dir. Bölüm grubu $\mathbb{Z}/3 \times S_3$'tür ve onun 3-özünün mertebesi 9'dur. Demek ki $O_{3',3}(G) = A_4 \times A_3$'ün mertebesi 36'dır. Son adımın mertebesi 2'dir. @fig:gfit-p-solvable iki seriyi de gösterir.
:::

::: figure fig:gfit-p-solvable {fig=a15-gfit-p-solvable width=0.8}
$A_4 \times S_3$ için iki seri, solda $p = 2$, sağda $p = 3$ için. Çizgilerin yanındaki sayılar adımların mertebeleridir. $p$-grubu olan adımların çizgisi kalındır.
:::

## Hall ile Higman'ın lemması

Örnekteki $\bar{G} = G/O_{2'}(G) = A_4 \times \mathbb{Z}/2$ bölüm grubunda $V_4 \times \mathbb{Z}/2$ 2-özü kendi merkezleyenidir. Bu genel bir olgudur.

::: theorem thm:gfit-hall-higman (Hall ve Higman) {lean="none: not in Mathlib"}
$G$, $p$-çözülebilir bir grup olsun.

1. $O_{p'}(G) = 1$ ise $C_G(O_p(G)) \le O_p(G)$ olur.
2. Genel durumda $P$, $O_{p',p}(G)$'nin bir Sylow $p$-alt grubu olsun. O zaman $C_G(P) \le O_{p',p}(G)$ olur.
:::

1\. maddenin ispatı yine @thm:gfit-solvable teoreminin argümanıdır. Yeni durum, $M/Z$'nin bir $p'$-grubu olmasıdır. O zaman $M$ parçalanır ve onun $p'$-kısmı $G$'nin bir normal $p'$-alt grubu olurdu.

::: proof
*Madde 1.* $P = O_p(G)$, $C = C_G(P)$ ve $Z = C \cap P$ olsun. Bunlar $G$'nin normal alt gruplarıdır ve $Z$, $C$'de merkezîdir. $C \ne Z$ olduğunu varsayalım ve $M/Z$, $G/Z$'nin $C/Z$ içindeki bir minimal normal alt grubu olsun. $G/Z$ grubu $p$-çözülebilirdir, dolayısıyla @eq:gfit-p-minimal gereğince iki durum vardır.

$M/Z$ bir $p$-grubu ise $M$, $G$'nin bir normal $p$-alt grubudur. Demek ki $M \le P$ ve $M \le C \cap P = Z$ olur; bu yanlıştır.

$M/Z$ bir $p'$-grubu olsun. O zaman $Z$, $M$'nin değişmeli bir normal alt grubudur ve $|Z|$ ile $|M/Z|$ aralarında asaldır. @thm:schz-abelian gereğince $Z$'nin $M$'de bir $K$ tümleyeni vardır. $Z$, $M$'de merkezî olduğundan $M = Z \times K$'dir. Demek ki $K$, $M$'nin, mertebesi $p$ ile aralarında asal olan bütün elemanlarının kümesidir. $M$'de karakteristik ve $G$'de normaldir. Böylece $K \le O_{p'}(G) = 1$ ve $M = Z$ olur; bu yanlıştır.

*Madde 2.* $\bar{G} = G/O_{p'}(G)$ olsun. Bu, $O_{p'}(\bar{G}) = 1$ olan $p$-çözülebilir bir gruptur, çünkü $O_{p'}(\bar{G})$'nin ters görüntüsü $G$'nin bir normal $p'$-alt grubudur. $P$'nin görüntüsü $O_p(\bar{G})$'dir, çünkü $P$, $O_{p',p}(G)$'nin bir Sylow $p$-alt grubudur. $g$, $P$'yi merkezliyorsa görüntüsü $O_p(\bar{G})$'yi merkezler. Madde 1 gereğince görüntü $O_p(\bar{G})$'dedir, dolayısıyla $g \in O_{p',p}(G)$ olur.
:::

$G$'nin $p$-çözülebilir olduğu varsayımı olmadan lemma geçerli değildir. $G = A_5$ ve $p = 2$ için $O_2(G)$ ile $O_{2'}(G)$'nin ikisi de $1$'dir ve $1$'in merkezleyeni $G$'dir. $O_{p'}(G) = 1$ koşulu da gereklidir: $S_3$ ve $p = 2$ için $O_2(S_3) = 1$'dir.

$O_{p'}(G) = 1$ olan çözülebilir bir $G$ grubu için teorem yeni bir şey söylemez, çünkü o zaman $F(G) = O_p(G)$'dir. $p$-çözülebilir gruplar için @thm:gfit-bender teoreminden fazlasını söyler. $O_{p'}(G) = 1$ ise bir bileşen @eq:gfit-ef gereğince $O_p(G)$ ile değişmeli olurdu ve böylece $O_p(G)$'nin içinde olurdu. Bu, $1$'den farklı mükemmel bir grup için olanaksızdır. Demek ki hiç bileşen yoktur ve $F^*(G) = O_p(G)$'dir.

## Birlikte etki eden iki grup

Bir $A$ $p'$-grubu bir $P$ $p$-grubu üzerinde etki etsin. Etkinin aşikâr olduğunu görmek için $P$'nin küçük bir parçasına bakmak yetebilir. Böyle bir sonucu zaten biliyoruz: $A$, $A$-değişmez bir serinin çarpanları üzerinde birim dönüşüm olarak etki ediyorsa $P$ üzerinde de öyle etki eder (@cor:schz-trivial-series). Sıradaki lemma ikinci bir grup kullanır: $P$ üzerinde etki eden ve $A$ ile değişmeli olan bir $B$ $p$-grubu. $A$, $B$'nin sabit bıraktığı noktaları sabit bırakıyorsa her şeyi sabit bırakır.

::: lemma lem:gfit-thompson (Thompson'ın $A \times B$ lemması) {lean="none: not in Mathlib"}
$P$ sonlu bir $p$-grubu olsun ve $A$ bir $p'$-grubu, $B$ bir $p$-grubu olmak üzere $A \times B$ grubu $P$ üzerinde otomorfizmalarla etki etsin. $A$, $C_P(B)$ üzerinde birim dönüşüm olarak etki ediyorsa $P$ üzerinde de birim dönüşüm olarak etki eder.
:::

İspat, $P$'nin iki alt grubunu karşılaştırır: $A$'nın etkisini ölçen $[P, A]$ komütatörünü ve $[P, B]$'yi. Bunlardan biri $P$'den küçükse onda tümevarım kullanabiliriz.

::: proof
$P \rtimes (A \times B)$ yarı direkt çarpımında hesaplıyor ve $|P|$ üzerinde tümevarım kullanıyoruz. $P = 1$ için gösterilecek bir şey yoktur. $P$'nin bir $R$ alt grubu $A$ ve $B$ altında değişmezse $C_R(B) \le C_P(B)$ olur. Demek ki $A$, $C_R(B)$ üzerinde birim dönüşüm olarak etki eder ve $R < P$ ise lemma tümevarımla $R$ için geçerlidir.

*$[P, A] < P$ durumu.* $[P, A]$ grubu $P$'de normaldir ve $A$ altında değişmezdir. $B$ altında da değişmezdir, çünkü $B$, $A$ ile değişmelidir ve $P$'yi kendisine gönderir. Tümevarımla $A$ onun üzerinde birim dönüşüm olarak etki eder, dolayısıyla $[[P, A], A] = 1$'dir. $P$ ile $A$'nın mertebeleri aralarında asaldır ve $P$ çözülebilirdir, dolayısıyla @thm:schz-coprime-action $[[P, A], A] = [P, A]$ verir. Demek ki $[P, A] = 1$'dir.

*$[P, A] = P$ durumu.* Bu durumun ortaya çıkmadığını gösteriyoruz. $PB$ grubu bir $p$-grubudur, dolayısıyla nilpotenttir ve $P \ne 1$ onda normaldir. $[P, PB] = P$ ise $P$, $PB$'nin alt merkezî serisinin her teriminin içindedir; bu yanlıştır. Demek ki $[P, B] \le [P, PB] < P$ olur. $[P, B]$ grubu $P$'de normaldir ve $B$ ile $A$ altında değişmezdir. Tümevarımla $A$ onun üzerinde birim dönüşüm olarak etki eder:
$$
[[P, B], A] = 1 \quad \text{ve} \quad [[B, A], P] = 1 .
$$ {#eq:gfit-ab}
İkinci eşitlik $A$ ile $B$ birbiriyle değişmeli olduğundan doğrudur. @lem:pgrp-three-subgroups gereğince $[[A, P], B] = 1$ elde ederiz. $[A, P] = P$ olduğundan $B$ grubu $P$ üzerinde birim dönüşüm olarak etki eder. Demek ki $C_P(B) = P$'dir ve varsayım gereğince $A$ onun üzerinde birim dönüşüm olarak etki eder. O zaman $[P, A] = 1 \ne P$ olur; bu bir çelişkidir.
:::

$B$'nin bir $p$-grubu olduğu varsayımı yalnızca $[P, B] < P$ için kullanılır. Bu varsayım gereklidir. $p = 2$ ile $P = \mathbb{F}_4$ olsun ve $A = B = \mathbb{F}_4^\times$ çarpmayla etki etsin. $A \times B$'nin etkisi iyi tanımlıdır, çünkü iki kopya birbiriyle değişmelidir. O zaman $C_P(B) = 0$'dır ve $A$ onun üzerinde birim dönüşüm olarak etki eder, ama $P$ üzerinde etmez.

## Yerel alt gruplar

Bir $R \ne 1$ $p$-alt grubunun normalleyeni bir $p$-yerel alt gruptur. Sık sık $G$'den küçüktür ve incelenmesi daha kolaydır. $p$-çözülebilir bir grupta onun en büyük normal $p'$-alt grubu yeni bir şey getirmez.

::: theorem thm:gfit-local-core ($p$-çözülebilir grupların yerel alt grupları) {lean="none: not in Mathlib"}
$G$, $p$-çözülebilir bir grup ve $R$, $G$'nin bir $p$-alt grubu olsun. O zaman $O_{p'}(N_G(R)) \le O_{p'}(G)$ olur.
:::

::: proof
$Q = O_{p'}(N_G(R))$ olsun. Teoremi önce $O_{p'}(G) = 1$ durumu için ispatlıyor, sonra genel durumu ona indirgiyoruz.

*$O_{p'}(G) = 1$ durumu.* $Q$ ve $R$'nin ikisi de $N_G(R)$'de normaldir ve mertebeleri aralarında asaldır. Demek ki $Q \cap R = 1$'dir ve $Q$ ile $R$ birbiriyle değişmelidir (@lem:sdp-commute). $P = O_p(G)$ olsun. $Q \times R$ grubu $P$ üzerinde eşlemeyle etki eder.

$C_P(R)$ grubu, $Q$'yu normalleyen $N_G(R)$'nin içindedir. Demek ki $[C_P(R), Q] \le Q$ olur. $P$, $G$'de normal olduğundan $[C_P(R), Q] \le P$ de olur. $P \cap Q = 1$ olduğundan $Q$ grubu $C_P(R)$'yi merkezler. $A = Q$ ve $B = R$ ile @lem:gfit-thompson gereğince $P$'yi merkezler. Şimdi @thm:gfit-hall-higman $Q \le C_G(P) \le P$ verir. Demek ki $Q = 1$'dir.

*Genel durum.* $N = O_{p'}(G)$ ve $\bar{G} = G/N$ olsun. $\bar{R} = RN/N$ olmak üzere, $N_G(R)$'nin $\bar{G}$'deki görüntüsünün $N_{\bar{G}}(\bar{R})$ olduğunu öne sürüyoruz. $H$, $N_{\bar{G}}(\bar{R})$'nin ters görüntüsü, yani $RN$'nin $G$'deki normalleyeni olsun. $R$ grubu $RN$'nin bir Sylow $p$-alt grubudur ve $RN$, $H$'de normaldir. Frattini argümanıyla (@prop:syl-frattini) $H = RN \cdot N_H(R) = N \cdot N_H(R)$ elde ederiz. Demek ki $H = N \cdot N_G(R)$'dir ve bu, iddiayı ispatlar.

Böylece $Q$'nun $\bar{Q}$ görüntüsü $N_{\bar{G}}(\bar{R})$'nin bir normal $p'$-alt grubudur ve $O_{p'}(N_{\bar{G}}(\bar{R}))$'nin içindedir. $\bar{G}$ grubu, $O_{p'}(\bar{G}) = 1$ olan $p$-çözülebilir bir gruptur. Birinci durum gereğince $\bar{Q} = 1$'dir, dolayısıyla $Q \le N = O_{p'}(G)$ olur.
:::

::: pitfall pit:gfit-local-core (Teorem $p$-çözülebilir bir grup gerektirir)
$G = S_5$, $p = 2$ ve $R = \langle (1\ 2) \rangle$ olsun. O zaman $N_G(R) = \langle (1\ 2) \rangle \times \operatorname{Sym}(\{3, 4, 5\})$'tir ve $O_{2'}(N_G(R)) = \langle (3\ 4\ 5) \rangle$'in mertebesi 3'tür. Ama $O_{2'}(S_5) = 1$'dir. Demek ki 2-yerel bir alt gruptaki, mertebesi tek sayı olan bir normal alt grup, basit bir gruptan gelebilir.
:::

::: check chk:gfit-p-solvable
1. $S_5$ hangi $p$ asalları için $p$-çözülebilir bir gruptur?
2. $O_{3'}(S_4)$ ile $O_{3',3}(S_4)$'ü ve sonraki adımın mertebesini bulun.
3. $A_4 \times S_3$'te $R$'yi $S_3$'ün bir transpozisyonu üretsin. $O_{2'}(N_G(R))$'yi bulun ve @thm:gfit-local-core ile karşılaştırın.
:::
