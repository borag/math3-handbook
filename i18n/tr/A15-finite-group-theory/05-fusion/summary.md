---
title: "Özet"
source: content/A15-finite-group-theory/05-fusion/summary.md
source_hash: "c7c560dc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $P$ Sylow alt grubunun alt grupları arasındaki $c_g : A \to P$ dönüşümleri, $G$'nin $P$'deki füzyonudur (@def:fusn-fusion). Bir $H \ge P$ alt grubu bu dönüşümlerin hepsini veriyorsa füzyonu denetler (@def:fusn-control).
- $P$ değişmeli ise $N_G(P)$ füzyonu denetler (@thm:fusn-abelian). $W \le Z(P)$, $P$'de zayıf kapalı ise $N_G(W)$ füzyonu denetler (@thm:fusn-grun).
- $P \cap G'$ grubunu, $x, y \in P$, $G$ içinde kaynaşık olmak üzere $x^{-1}y$ elemanları üretir (@thm:fusn-focal). $G$'nin en büyük değişmeli $p$-bölüm grubu $P/\operatorname{Foc}_G(P)$'ye izomorftur (@cor:fusn-abelian-quotient).
- Alperin teoremi: her $c_g : A \to P$ dönüşümü, $Q_i \le P$ tam normallenmiş olmak üzere $N_G(Q_i)$ normalleyenlerinin elemanlarıyla eşlemelerin bir çarpımıdır (@thm:fusn-alperin).
- Yalnızca $P$ ve esas alt gruplar gerekir (@thm:fusn-essential). Esas bir $Q$ alt grubu için $N_G(Q)/QC_G(Q)$ grubunun güçlü $p$-gömülü bir alt grubu vardır, dolayısıyla Sylow $p$-alt gruplarının çizgesinin birkaç parçası vardır (@lem:fusn-embedded).
- $P = D_4$ için üç örüntü vardır (@cor:fusn-dihedral).
- Frobenius: $G$, ancak ve ancak bütün $N_G(Q)/C_G(Q)$'lar $p$-grubu ise, ayrıca ancak ve ancak $P$ kendi füzyonunu denetliyorsa $p$-nilpotenttir (@thm:fusn-frobenius).
- Thompson: tek sayı olan $p$ için $N_G(J(P))$ ve $C_G(Z(P))$'nin $p$-nilpotent olması yeter (@thm:fusn-thompson). Bunun nedeni, değişmeli bir $p$-grubunun çok fazla vektörü sabit bırakamamasıdır (@lem:fusn-fixed-vectors). $p = 2$ için $S_4$ grubu bir karşı örnektir.
- Sonlu bir grubun füzyonu doygun bir füzyon sistemidir (@thm:fusn-saturated). Bazı doygun sistemler hiçbir sonlu gruptan gelmez.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $c_g$ | $x \mapsto gxg^{-1}$ eşlemesi, sık sık $P$'nin bir alt grubu üzerinde | 5.2 |
| $\operatorname{Foc}_G(P)$ | odak alt grubu; $x, y \in P$, $G$ içinde kaynaşık olmak üzere $x^{-1}y$ elemanlarınca üretilir | @def:fusn-focal |
| $V_1$, $V_2$ | $\mathrm{GL}_3(2)$'nin üçgensel matrislerinde $V_4$'e izomorf iki alt grup | @eq:fusn-v1-v2 |
| $\mathcal{A}(P)$ | $P$'nin en büyük mertebeli değişmeli alt gruplarının kümesi | @def:pgrp-thompson-subgroup |
| $J(P)$ | $P$'nin Thompson alt grubu; $\mathcal{A}(P)$'nin üyelerince üretilir | @def:pgrp-thompson-subgroup |
| $O^p(G)$ | bölüm grubu bir $p$-grubu olan en küçük normal alt grup | @exr:tnsf-kernel |
| $\mathcal{F}_P(G)$ | $G$'nin $P$ üzerindeki füzyon sistemi | @def:fusn-system |
| $\operatorname{Hom}_{\mathcal{F}}(A, B)$ | bir füzyon sisteminde $A \to B$ morfizmaları | @def:fusn-system |
| $\operatorname{Aut}_{\mathcal{F}}(A)$ | bir füzyon sisteminde $A \to A$ morfizmalarının grubu | 5.8 |
| $N_\varphi$ | $\varphi$'nin genişleyebileceği en büyük alt grup | @eq:fusn-extension |
