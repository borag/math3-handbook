---
title: Özet
source: content/A15-finite-group-theory/02-p-groups/summary.md
source_hash: "8b338bda"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $p$-grubunda 1'den farklı her normal alt grup merkezi aşikâr olmayan bir alt grupta keser ve her maksimal alt grup normaldir, indeksi de $p$'dir (@lem:pgrp-basic).
- Üç alt grup lemması $[\gamma_i, \gamma_j] \le \gamma_{i+j}$ verir. Sınıf 2'de komütatör çift doğrusaldır ve $(xy)^n = x^ny^n[y, x]^{n(n-1)/2}$ olur (@lem:pgrp-three-subgroups, @thm:pgrp-lower-central, @prop:pgrp-class-two).
- Frattini alt grubu, hiçbir üreteç kümesinin ihtiyaç duymadığı elemanlardan oluşur. Nilpotenttir (@thm:pgrp-nongenerators, @thm:pgrp-frattini-nilpotent).
- Bir $p$-grubu için $P/\Phi(P)$, $\mathbb{F}_p$ üzerinde bir vektör uzayıdır. Tabanları, gereksiz elemanı olmayan üreteç kümelerinin görüntüleridir. Mertebesi $p$ ile aralarında asal olan ve bunun üzerinde aşikâr olan bir otomorfizma aşikârdır (@thm:pgrp-burnside-basis, @thm:pgrp-coprime-automorphism).
- Maksimal bir değişmeli normal $A$ alt grubu kendi merkezleyenidir ve $|P| = p^n$ ve $|A| = p^a$ için $n \le a(a+1)/2$ olur (@thm:pgrp-self-centralizing, @cor:pgrp-abelian-bound).
- İndeksi $p$ olan devirli bir alt grubu olan ve değişmeli olmayan bir $p$-grubu $M_{p^n}$'dir, ya da $p = 2$'dir ve grup dihedral, yarı dihedral ya da genelleştirilmiş kuaterniyondur. Mertebesi $p$ olan yalnızca bir alt grubu olan bir $p$-grubu devirli ya da genelleştirilmiş kuaterniyondur (@thm:pgrp-cyclic-maximal, @thm:pgrp-unique-subgroup).
- Ekstra özel bir grup, kuvvet dönüşümü olan simplektik bir uzaydır. Her $p^{1+2n}$ mertebesi için bunlardan iki tane vardır (@thm:pgrp-extraspecial).
- Mertebesi $p^n$ olan en az $p^{(2/27)n^3 - 2n^2}$ grup vardır; bu kadarı, Frattini alt grubu merkezî ve elemanter değişmeli olanlar arasında bile vardır (@thm:pgrp-higman).
- $|P : P'| = 4$ olan ve değişmeli olmayan bir 2-grubu dihedral, yarı dihedral ya da genelleştirilmiş kuaterniyondur (@thm:pgrp-maximal-class).
- $S_n$'nin Sylow $p$-alt grupları yinelenen çelenk çarpımların çarpımlarıdır; $n$'nin $p$ tabanındaki basamaklarında her birim için bir tane vardır (@thm:pgrp-sylow-symmetric).
- Derleme, bir $p$-grubunda merkezî bir serinin kurallarıyla çarpma yapar (@alg:pgrp-collection).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\gamma_i(G)$ | $G$'nin alt merkezî serisinin $i$ numaralı terimi | @sec:pgrp-commutators |
| $\Phi(G)$ | $G$'nin Frattini alt grubu | @sec:pgrp-frattini |
| $P^p$ | $P$'deki $p$. kuvvetlerin ürettiği alt grup | @sec:pgrp-frattini |
| $d(P)$ | $P$'nin en küçük üreteç sayısı | @sec:pgrp-frattini |
| $\mathcal{A}(P)$ | $P$'nin, mertebesi en büyük olan değişmeli alt gruplarının kümesi | @sec:pgrp-abelian |
| $J(P)$ | $P$'nin Thompson alt grubu | @sec:pgrp-abelian |
| $SD_{2^n}$ | mertebesi $2^n$ olan yarı dihedral grup | @sec:pgrp-cyclic |
| $Q_{2^n}$ | mertebesi $2^n$ olan genelleştirilmiş kuaterniyon grubu | @sec:pgrp-cyclic |
| $M_{p^n}$ | mertebesi $p^n$ olan, $srs^{-1} = r^{1 + p^{n-2}}$ ve $s^p = 1$ olan, değişmeli olmayan grup | @sec:pgrp-cyclic |
| $H \circ K$ | $H$ ile $K$'nin merkezî çarpımı | @sec:pgrp-extraspecial |
| $p_+^{1+2n}$, $p_-^{1+2n}$ | mertebesi $p^{1+2n}$ olan iki ekstra özel grup | @sec:pgrp-extraspecial |
| $P_k$ | $\mathbb{Z}/p$'nin $k$ kopyasının yinelenen çelenk çarpımı | @sec:pgrp-symmetric |
| $\nu_p(m)$ | $p$'nin $m$ içindeki üssü | @sec:pgrp-symmetric |
