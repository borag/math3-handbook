---
title: "Alıştırmalar"
source: content/A15-finite-group-theory/05-fusion/exercises.md
source_hash: "50b9b8dd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:fusn-sylow-three {level=1}
$G$, $A_4$, $S_4$ ve $A_5$ gruplarından biri, $P$ de onun bir Sylow 3-alt grubu olsun. Her durumda $P$'nin füzyon sınıflarını ve $\operatorname{Foc}_G(P)$ grubunu bulun.
:::

::: exercise exr:fusn-focal-symmetric {level=1}
$P = \langle (1\ 2\ 3\ 4), (1\ 3) \rangle \le S_5$ olsun.

1. $P \cap (S_5)'$ grubunu doğrudan bulun ve @ex:fusn-focal-five örneğindeki $\operatorname{Foc}_{S_5}(P)$ ile karşılaştırın.
2. $P_1 = P \times \langle (5\ 6) \rangle$ grubu $S_6$'nın bir Sylow 2-alt grubudur. $\operatorname{Foc}_{S_6}(P_1)$'in $D_4$'e izomorf olduğunu gösterin.
:::

::: exercise exr:fusn-normal-sylow {level=1}
$P$ Sylow $p$-alt grubu $G$'de normal olsun. $N_G(P)$'nin $P$'de füzyonu denetlediğini gösterin. Bir $W \le P$ alt grubunun, ancak ve ancak $W \trianglelefteq G$ ise $P$'de zayıf kapalı olduğunu da gösterin.
:::

::: exercise exr:fusn-semidihedral {level=1}
$P = \langle r, s : r^8 = s^2 = 1,\ srs = r^3 \rangle$, mertebesi 16 olan yarı dihedral grup olsun.

1. $P$'nin mertebesi 2 olan elemanlarını ve bunların $P$'deki eşlenik sınıflarını bulun.
2. $P$, $G$'nin bir Sylow 2-alt grubu olsun. $G$'nin mertebesi 2 olan elemanlarının kaç sınıfı olabilir?
3. Mertebesi 48 olan $\mathrm{GL}_2(3)$ grubunun böyle iki sınıfı olduğunu gösterin. Bu grubun Sylow 2-alt grubu yarı dihedraldir.
:::

::: exercise exr:fusn-index-p {level=2}
$P$, $G$'nin bir Sylow $p$-alt grubu ve $R = P \cap O^p(G)$ olsun.

1. Şu ifadelerin denk olduğunu gösterin: $G$'nin indeksi $p$ olan bir normal alt grubu vardır, $O^p(G) \ne G$'dir, $\operatorname{Foc}_G(P) \ne P$'dir.
2. $\operatorname{Foc}_G(P) = P'R$ olduğunu gösterin.
3. $p = 2$ ve $G = D_4$, $S_4$, $\mathrm{GL}_3(2)$ için $R$, $P'$ ve $\operatorname{Foc}_G(P)$ gruplarını bulun.
:::

::: exercise exr:fusn-dihedral {level=2}
$G$'nin $P$ Sylow 2-alt grubu, mertebesi $2^n \ge 8$ olan bir dihedral grup olsun ve $G$'nin indeksi 2 olan hiçbir alt grubu olmasın. $G$'nin mertebesi 2 olan bütün elemanlarının eşlenik olduğunu gösterin.
:::

::: exercise exr:fusn-trivial-intersection {level=2}
$gPg^{-1} \ne P$ olan her $g \in G$ için $P \cap gPg^{-1} = 1$ olsun. $N_G(P)$'nin $P$'de füzyonu denetlediğini gösterin. Bu özelliği olan bir $G$ grubu ve bir $p$ asalı bulun; $P$ devirli olmasın ve $G$'de normal olmasın.
:::

::: exercise exr:fusn-extensions {level=2}
$p$-nilpotent bir grubun alt gruplarının ve bölüm gruplarının $p$-nilpotent olduğunu @lem:fusn-inherit lemmasından biliyoruz.

1. $G$ ve $H$, $p$-nilpotent ise $G \times H$'nin de $p$-nilpotent olduğunu gösterin.
2. $N$ ve $G/N$ 3-nilpotent olacak, $G$ ise olmayacak biçimde bir $G$ grubu ve onun bir $N$ normal alt grubunu bulun.
3. $G/Z(G)$, $p$-nilpotent ise $G$'nin de $p$-nilpotent olduğunu gösterin.
:::

::: exercise exr:fusn-residual {level=2}
$G$'nin, ancak ve ancak $O^p(G)$'nin mertebesi $p$ ile aralarında asal ise $p$-nilpotent olduğunu gösterin. O zaman $O^p(G)$'nin normal $p$-tümleyeni olduğunu gösterin.
:::

::: exercise exr:fusn-nilpotent {level=2}
Sonlu bir grubun, ancak ve ancak her $p$ asalı için $p$-nilpotent ise nilpotent olduğunu gösterin.
:::

::: exercise exr:fusn-cyclic-two {level=2}
$G$'nin Sylow 2-alt grupları devirli olsun. $G$'nin 2-nilpotent olduğunu @thm:fusn-frobenius teoreminden çıkarın. Bu akıl yürütme $p = 3$ için neden geçerli olmaz?
:::

::: exercise exr:fusn-embedded-normalizers {level=2}
$M$, $H$'nin güçlü $p$-gömülü bir alt grubu olsun.

1. $M$'nin her $Q \ne 1$ $p$-alt grubu için $N_H(Q) \le M$ olduğunu gösterin.
2. $M$'nin mertebesi $p$ olan her elemanının $H$ içindeki merkezleyeninin $M$'nin içinde olduğunu gösterin.
3. $O_p(H) = 1$ olduğunu gösterin.
:::

::: exercise exr:fusn-minimal {level=3}
$G$, $p$-nilpotent olmayan sonlu bir grup olsun ve $G$'nin bütün has alt grupları $p$-nilpotent olsun. $G$'nin normal bir $P$ Sylow $p$-alt grubu olduğunu ve $Q$ devirli bir Sylow $q$-alt grubu olmak üzere $G = PQ$ olacak biçimde bir $q \ne p$ asalı olduğunu gösterin. $p = 2$ ile bir örnek, $p = 3$ ile bir örnek verin.
:::

::: exercise exr:fusn-essential-s6 {level=3}
$G = S_6$, $p = 2$ ve $P = \langle (1\ 2\ 3\ 4), (1\ 3), (5\ 6) \rangle$ olsun. $P$'nin bütün esas alt gruplarını ve bunların $G$ içindeki normalleyenlerini bulun.
:::

::: exercise exr:fusn-psl {level=1}
$p$ bir asal ve $G = \mathrm{PSL}_2(p)$ olsun. $G$'nin bir $P$ Sylow $p$-alt grubunun hiçbir esas alt grubu olmadığını gösterin. Tek sayı olan $p$ için $P$'nin füzyon sınıflarının sayısını bulun.
:::

::: exercise exr:fusn-burnside {level=3}
$P$, $G$'nin değişmeli bir Sylow $p$-alt grubu olsun.

1. @thm:fusn-frobenius teoreminden şunu çıkarın: $N_G(P) = C_G(P)$ ise $G$, $p$-nilpotenttir. Bu, @thm:tnsf-burnside teoremidir.
2. $p$ tek sayı ve $|G|$'nin en küçük asal böleni olsun, $P \cong \mathbb{Z}/p \times \mathbb{Z}/p$ olsun. $G$'nin $p$-nilpotent olduğunu gösterin. Bunun $p = 2$ için yanlış olduğunu gösterin.
:::

::: exercise exr:fusn-patterns {level=4 compute=true}
$P$ bir $p$-grubu olsun. $C_P(Q) \le Q$ olan her $Q \le P$ alt grubu için, $\operatorname{Aut}_P(Q)$, $B_Q$'nun bir Sylow $p$-alt grubu olacak biçimde $\operatorname{Aut}_P(Q) \le B_Q \le \operatorname{Aut}(Q)$ koşulunu sağlayan bir $B_Q$ grubu seçin. $B_Q$ gruplarındaki bütün dönüşümlerin kısıtlamaları, $P$ üzerinde bir füzyon örüntüsü üretir. $P = D_4$ ve $P = Q_8$ için bütün seçimleri ve her biri için füzyon sınıflarını bulan bir program yazın. Her örüntü için sonlu bir grup bulun. Hangi örüntüler birbirinden yalnızca $P$'nin bir otomorfizmasıyla ayrılır?
:::

::: exercise exr:fusn-lean {level=2 lean=true}
$P$, $G$'nin değişmeli ve normal bir Sylow $p$-alt grubu olsun.

1. $x, y \in P$ kaynaşık olsun. Mertebesi $p$ ile aralarında asal olan bir $h \in G$ için $y = hxh^{-1}$ olduğunu gösterin.
2. Bunun ardındaki olguyu Lean'de ifade edin ve ispatlayın: $g$ ve $h$, değişmeli bir $P$ alt grubunun aynı yan kümesindeyse bütün $x \in P$ için $gxg^{-1} = hxh^{-1}$ olur.
:::

## Konuşalım

- *Öğretin.* Bir arkadaşınıza, bir karenin yarım dönüşünün neden $S_4$ içinde bir yansımayla eşlenik olduğunu, $D_4$ içinde ise olmadığını açıklayın. Üzerinde 1'den 4'e kadar sayılar olan kartlar kullanın.
- Alperin teoremi, büyük alt gruplardan küçüklere giden bir tümevarımdır. Tümevarım $A = 1$ ile başlasaydı ne ters giderdi?
- $S_4$'ün ve $S_5$'in 2 asalındaki füzyon sistemleri eşittir. Bir grubun hangi özellikleri bütün asallardaki füzyon sistemlerinden okunabilir, hangileri okunamaz?
- Proje: Kısım 5.9'un programını kullanarak, tek sayı olan $q \le 17$ ile $\mathrm{PSL}_2(q)$ grupları için involüsyonların füzyon sınıflarını listeleyin. Hangi $q$ için Sylow 2-alt grubunun mertebesi 4, 8 ve 16'dır? @exr:fusn-dihedral ile karşılaştırın.
