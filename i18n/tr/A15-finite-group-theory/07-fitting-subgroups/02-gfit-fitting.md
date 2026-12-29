---
title: "Fitting alt grubu"
source: content/A15-finite-group-theory/07-fitting-subgroups/02-gfit-fitting.md
source_hash: "dec10c94"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S_4$'te en büyük nilpotent normal alt grup $V_4$ grubudur. Her sonlu grubun bir en büyük nilpotent normal alt grubu var mıdır? Soru aşikâr değildir, çünkü iki nilpotent alt grup nilpotent olmayan bir grup üretebilir. $S_3$'te $\langle (1\ 2\ 3) \rangle$ ve $\langle (1\ 2) \rangle$ alt grupları devirlidir ve birlikte $S_3$'ü verirler. Burada ikincisi normal değildir. İkisi de normalse çarpım nilpotent kalır.

## En büyük normal p-alt grubu

Tek bir asalla başlıyoruz. $P$ ve $Q$, sonlu bir $G$ grubunun normal $p$-alt grupları olsun. O zaman $PQ$ normaldir ve mertebesi $|P| \cdot |Q| / |P \cap Q|$, yani yine $p$'nin bir kuvvetidir. Demek ki bütün normal $p$-alt gruplarının çarpımı bir normal $p$-alt grubudur ve ötekilerin hepsini içerir.

::: definition def:gfit-core (p-özü) {lean="none: Mathlib has no name for the largest normal p-subgroup"}
$G$ sonlu bir grup ve $p$ bir asal olsun. $G$'nin en büyük normal $p$-alt grubuna $G$'nin **p-özü** (p-core) denir. Bunu $O_p(G)$ ile gösteririz.
:::

$G$'nin her otomorfizması normal $p$-alt gruplarını permüte eder, dolayısıyla $O_p(G)$ bir [[characteristic-subgroup|karakteristik alt grup]]tur. Sylow teoremleri ikinci bir betimleme verir. @thm:syl-second gereğince $O_p(G)$ normal $p$-alt grubu bir Sylow $p$-alt grubunun içindedir, dolayısıyla onun bütün eşleniklerinin de içindedir. Bütün Sylow $p$-alt gruplarının kesişimi bir normal $p$-alt grubudur. Demek ki
$$
O_p(G) = \bigcap_{P \in \operatorname{Syl}_p(G)} P .
$$ {#eq:gfit-core}
$p$, $|G|$'yi bölmüyorsa iki yan da $1$'dir. $S_4$'te üç Sylow 2-alt grubu $D_4$'ün kopyalarıdır ve $V_4$'te kesişirler. Dört Sylow 3-alt grubu $1$'de kesişir. Demek ki $O_2(S_4) = V_4$ ve $O_3(S_4) = 1$'dir.

## Bütün asallar birlikte

::: theorem thm:gfit-fitting (Fitting) {lean="none: no statement on the product of two nilpotent normal subgroups in Mathlib"}
$M$ ve $N$, sonlu bir $G$ grubunun nilpotent normal alt grupları olsun. O zaman $MN$, $G$'nin nilpotent bir normal alt grubudur.
:::

::: proof
Sonlu bir grup ancak ve ancak bütün Sylow alt grupları normalse nilpotenttir (@thm:solv-finite-nilpotent). Bu yüzden her $p$ asalı için $MN$'nin normal bir Sylow $p$-alt grubunu arıyoruz.

$P$, $M$'nin Sylow $p$-alt grubu, $Q$ da $N$'ninki olsun. Her biri kendi grubunun tek Sylow $p$-alt grubudur, dolayısıyla $P$, $M$'de; $Q$, $N$'de karakteristiktir. @lem:prim-characteristic gereğince ikisi de $G$'de normaldir. Demek ki $PQ$, $G$'nin bir normal $p$-alt grubudur.

Geriye $PQ$'nun $MN$'nin bir Sylow $p$-alt grubu olduğunu görmek kalır. Elimizde şu vardır:
$$
|MN : PQ| = \frac{|M| \, |N|}{|P| \, |Q|} \cdot \frac{|P \cap Q|}{|M \cap N|} .
$$ {#eq:gfit-index}
Şimdi $P \cap (M \cap N)$, $M \cap N$'nin mertebesi $p$'nin kuvveti olan elemanlarından oluşur ve $Q \cap (M \cap N)$ de öyledir. Demek ki ikisi de $P \cap Q$'dur ve bu, $M \cap N$'nin Sylow $p$-alt grubudur. Böylece @eq:gfit-index içindeki ikinci çarpan, 1'in $p$ ile aralarında asal bir sayıya oranıdır. Birinci çarpan da $p$ ile aralarında asaldır. İndeks bir tam sayıdır, dolayısıyla $p$ onu bölmez.
:::

::: definition def:gfit-fitting (Fitting alt grubu) {lean="none: Mathlib has no Fitting subgroup"}
Sonlu bir $G$ grubunun bütün nilpotent normal alt gruplarının çarpımına $G$'nin **Fitting alt grubu** (Fitting subgroup) denir ve bu grup $F(G)$ ile gösterilir.
:::

@thm:gfit-fitting gereğince bu grup nilpotenttir, dolayısıyla $G$'nin en büyük nilpotent normal alt grubudur. $G$'de karakteristiktir. $F(G)$'nin Sylow $p$-alt grubu $F(G)$'de karakteristiktir, dolayısıyla $G$'de normaldir ve $O_p(G)$'nin içindedir. Öteki yönde, $O_p(G)$ nilpotent ve normaldir, dolayısıyla $F(G)$'nin içindedir. Demek ki $F(G)$, kendi $O_p(G)$ Sylow alt gruplarının direkt çarpımıdır:
$$
F(G) = \prod_{p \,\mid\, |G|} O_p(G) .
$$ {#eq:gfit-product}

::: example ex:gfit-fitting (Dört Fitting alt grubu)
*$S_3$ grubu.* Burada $O_3(S_3) = \langle (1\ 2\ 3) \rangle$ ve $O_2(S_3) = 1$'dir, dolayısıyla $F(S_3)$'ün mertebesi 3'tür.

*$S_4$ grubu.* $F(S_4) = V_4 \times 1 = V_4$ olduğunu bulduk.

*Mertebesi 48 olan $\mathrm{GL}_2(3)$ grubu.* Bu grup $\mathbb{F}_3^2$'nin dört doğrusu üzerinde etki eder. Bütün doğruları yalnızca $\pm I$ sabit bırakır, dolayısıyla $\mathrm{GL}_2(3)/\{\pm I\}$'nın mertebesi 24'tür ve bu grup $S_4$'tür. $V_4$'ün $Q$ ters görüntüsü normaldir ve mertebesi 8'dir. Onu şunlar üretir:
$$
i = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \qquad j = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}, \qquad i^2 = j^2 = -I, \quad ji = -ij ,
$$ {#eq:gfit-q8}
dolayısıyla $Q \cong Q_8$'dir. $F(\mathrm{GL}_2(3))$'ün $S_4$'teki görüntüsü nilpotent ve normaldir, dolayısıyla $V_4$'ün içindedir. Demek ki $F(\mathrm{GL}_2(3)) = Q$'dur.

*Mertebesi 21 olan bir Frobenius grubu.* $\mathbb{F}_7$'nin, $a \in \{1, 2, 4\}$ olan $x \mapsto ax + b$ dönüşümleri bir $G$ grubu oluşturur. Ötelemeler, mertebesi 7 olan bir normal alt gruptur. İki farklı noktanın sabitleyenleri, $1$'de kesişen iki Sylow 3-alt grubudur. Demek ki $F(G) = O_7(G)$, ötelemeler grubudur.
:::

Dört örneğin hepsinde $F(G)$, $1$ değildir. Bu, her çözülebilir $G \ne 1$ grubu için böyledir: $G$'nin bir minimal normal alt grubu elemanter değişmeli bir $p$-grubudur (@thm:prim-minimal-normal) ve $F(G)$'nin içindedir. Genel bir grup için, ancak ve ancak $G$'nin $1$'den başka değişmeli normal alt grubu yoksa $F(G) = 1$'dir. Gerçekten de $F(G) \ne 1$ ise $Z(F(G)) \ne 1$, $G$'nin değişmeli bir normal alt grubudur.

## Ana çarpanlar üzerindeki etki

Bir $1 = G_0 < G_1 < \dots < G_n = G$ [[chief-series|ana serisi]], $G$'yi $G_i/G_{i-1}$ ana çarpanlarına ayırır (@def:schz-chief). $G$ grubu bunların her biri üzerinde eşlemeyle etki eder. Bütün $x \in H$ için $gxg^{-1}x^{-1} \in K$ ise bir $g$ elemanı $H/K$ çarpanını merkezler.

$S_4$'e $1 < V_4 < A_4 < S_4$ ile bakın. Birinci çarpan olan $V_4$'ü merkezleyen elemanlar $V_4$'ü oluşturur. $A_4/V_4$ çarpanının mertebesi 3, merkezleyeni $A_4$'tür. En üstteki çarpanın mertebesi 2'dir ve $S_4$'ün tamamı onu merkezler. $V_4 \cap A_4 \cap S_4$ kesişimi $V_4 = F(S_4)$'tür.

::: theorem thm:gfit-chief (Ana çarpanlar) {lean="none: Mathlib has no chief series and no Fitting subgroup"}
$1 = G_0 < G_1 < \dots < G_n = G$, sonlu bir $G$ grubunun bir ana serisi ve $C_i$, $G_i/G_{i-1}$'i merkezleyen elemanların grubu olsun. O zaman
$$
F(G) = \bigcap_{i=1}^{n} C_i .
$$ {#eq:gfit-chief}
Özel olarak $F(G)$, $G$'nin her ana çarpanını merkezler.
:::

::: proof
$G = 1$ için çarpan yoktur ve iki yan da $1$'dir. $G \ne 1$ ve $F = F(G)$ olsun.

*$F$, her $H/K$ ana çarpanını merkezler.* $[H, F]K$ alt grubu $G$'de normaldir ve $K$ ile $H$ arasındadır. Demek ki $K$ ya da $H$'dir. Birinci durumda $F$, istediğimiz gibi, $H/K$'yi merkezler. $H = [H, F]K$ olduğunu varsayalım. $F$'nin alt merkezî serisiyle, her $m \ge 1$ için $H \le \gamma_m(F)K$ olduğunu tümevarımla gösteriyoruz. $m = 1$ için bu doğrudur, çünkü $[H, F] \le F = \gamma_1(F)$'dir. $m$ için doğruysa $K$ modülünde $[H, F] \le [\gamma_m(F), F] = \gamma_{m+1}(F)$ olur. Demek ki $H = [H, F]K \le \gamma_{m+1}(F)K$ olur. $F$ nilpotent olduğundan $\gamma_m(F)$'lerden biri $1$'dir ve $H \le K$ elde ederiz. Bu bir çelişkidir.

*Kesişim $F$'nin içindedir.* $C = \bigcap C_i$ olsun. Her $C_i$, $G$'nin $G_i/G_{i-1}$ üzerindeki etkisinin çekirdeğidir, dolayısıyla $C$, $G$'de normaldir. $D_i = C \cap G_i$ alın. $1 = D_0 \le D_1 \le \dots \le D_n = C$ grupları $C$'de normaldir. $C \le C_i$ olduğundan $[C, D_i] \le C \cap G_{i-1} = D_{i-1}$ olur. Demek ki bu, $C$'nin bir merkezî serisidir ve $C$ nilpotenttir. Böylece $C \le F$ olur.
:::

## Çözülebilir gruplar

::: theorem thm:gfit-solvable (Çözülebilir bir grubun Fitting alt grubu) {lean="none: Mathlib has no Fitting subgroup"}
$G$ sonlu bir çözülebilir grup olsun. O zaman $C_G(F(G)) \le F(G)$ olur.
:::

::: proof
$F = F(G)$, $C = C_G(F)$ ve $Z = C \cap F$ olsun. Bunlar $G$'nin normal alt gruplarıdır ve $Z$, $F$'nin merkezidir. $C \ne Z$ olduğunu varsayalım. O zaman $C/Z$, $G/Z$'nin bir $M/Z$ minimal normal alt grubunu içerir. $G/Z$ çözülebilir olduğundan @thm:prim-minimal-normal gereğince $M/Z$ değişmelidir. Demek ki $[M, M] \le Z$ olur. Ayrıca $[Z, M] = 1$'dir, çünkü $Z \le F$ ve $M \le C$'dir. Böylece $1 \le Z \le M$ bir merkezî seridir ve $M$ nilpotenttir. O zaman $M \le F$ ve $M \le C \cap F = Z$ olur. Bu, $M$'nin seçimiyle çelişir.
:::

İspat çözülebilirliği bir yerde kullanır: $M/Z$ değişmelidir. $G = S_5$ için $F = Z = 1$ ve $C = S_5$'tir ve $M = A_5$ minimal normal alt grubu değişmeli değildir. Kısım 7.5 ispatı bu yerde onaracaktır.

@eq:gfit-bound gereğince Fitting alt grubu $F$ olan çözülebilir bir grubun en çok $|Z(F)| \cdot |\operatorname{Aut}(F)|$ elemanı vardır. Örneğin $F(G)$'nin mertebesi 7 olsun. O zaman $G/F(G)$, $\operatorname{Aut}(\mathbb{Z}/7) \cong \mathbb{Z}/6$'ya gömülür. Demek ki $G$'nin mertebesi 7, 14, 21 ya da 42'dir.

$G$ çözülebilir ve $F(G) \ne G$ ise adımı $G/F(G)$'de tekrarlayabiliriz. $F_0 = 1$ alın ve $F_{i+1}/F_i$, $G/F_i$'nin Fitting alt grubu olsun. Bu, $G$'nin *Fitting serisi*dir. $1$'den farklı çözülebilir bir grubun Fitting alt grubu $1$'den farklı olduğundan seri $G$'ye ulaşır. @fig:gfit-series ile gösterildiği gibi, $S_4$ için bu seri $1 < V_4 < A_4 < S_4$'tür. $\mathrm{GL}_2(3)$ için mertebeler 1, 8, 24 ve 48'dir.

::: figure fig:gfit-series {fig=a15-gfit-series width=0.75}
$S_4$'ün Fitting serisi. Her bölüm grubunda boyalı kısım en büyük nilpotent normal alt gruptur ve sayı onun mertebesidir.
:::

## Frattini bölüm grubu

Bir bölüm grubunda $F(G)$'ye ne olur? $F(G)$'nin $G/N$'deki görüntüsü nilpotent ve normaldir, dolayısıyla $F(G)N/N \le F(G/N)$ olur. Genel olarak $F(G/N)$ daha büyüktür: $G = S_4$ ve $N = V_4$ için sol yan $1$'dir, sağ yanın mertebesi ise 3'tür. Kısım 2.3'ün $\Phi(G)$ [[frattini-subgroup|Frattini alt grubu]] için iki yan eşittir.

::: proposition prop:gfit-frattini (Fitting ve Frattini alt grupları) {lean="none: Mathlib has no Fitting subgroup"}
$G$ sonlu bir grup olsun. O zaman $\Phi(G) \le F(G)$ ve $F(G/\Phi(G)) = F(G)/\Phi(G)$ olur.
:::

::: proof
$\Phi(G)$ grubu normaldir ve @thm:pgrp-frattini-nilpotent gereğince nilpotenttir. Demek ki $F(G)$'nin içindedir ve $F(G)/\Phi(G)$, $G/\Phi(G)$'nin nilpotent bir normal alt grubudur. Bu, $F(G)/\Phi(G) \le F(G/\Phi(G))$ verir. Öteki kapsama için, $G$'nin bir $N$ normal alt grubuyla $F(G/\Phi(G)) = N/\Phi(G)$ yazın. Aynı teorem gereğince $N$ nilpotenttir, çünkü $N/\Phi(G)$ nilpotenttir. Demek ki $N \le F(G)$ olur.
:::

::: check chk:gfit-fitting
1. $O_2(A_4 \times S_3)$ ile $O_3(A_4 \times S_3)$'ü, sonra da $F(A_4 \times S_3)$'ün mertebesini bulun.
2. $G$, $F(G) = G$ olan sonlu bir grup olsun. $G$'nin Fitting serisi nedir ve bunlar hangi gruplardır?
3. Sonlu bir çözülebilir $G$ grubu için $F(G) \cong \mathbb{Z}/5$'tir. $G$'nin hangi mertebeleri olabilir?
:::
