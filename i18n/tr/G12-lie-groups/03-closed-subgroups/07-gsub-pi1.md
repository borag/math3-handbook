---
title: "Kompakt klasik grupların temel grupları"
source: content/G12-lie-groups/03-closed-subgroups/07-gsub-pi1.md
source_hash: "a5c330dc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Küreler $SU(n)$, $Sp(n)$ ve $SO(n)$'nin bölüm uzaylarıdır. Tam dizi, küreler hakkında bildiklerimizi, birbiri ardına her büyüklükte gruplara taşır.

::: lemma lem:gsub-sphere-maps (2-kürenin kürelere dönüşümleri) {lean="none: the proof needs smooth approximation of continuous maps, which Mathlib does not have"}
$m \ge 3$ olsun. Her sürekli $S^2 \to S^m$ dönüşümü bir sabit dönüşüme homotoptur.
:::

::: proof
Dönüşüm pürüzsüz bir $f$ dönüşümüne homotoptur (@prop:pou-approximation; G4 bunu ispatsız ifade eder). $2 < m$ olduğundan, [[sard-theorem|Sard teoreminin]] kolay durumu olan @prop:pou-mini-sard gereğince $f(S^2)$ görüntüsünün $S^m$ içindeki ölçüsü sıfırdır. Demek ki bir $q \in S^m$ noktası görüntüde değildir. $S^m \setminus \{q\}$ uzayı stereografik izdüşümle $\mathbb{R}^m$'ye homeomorftur. $\mathbb{R}^m$ içinde her dönüşüm, $(x, s) \mapsto (1 - s)f(x)$ ile bir sabit dönüşüme homotoptur.
:::

::: theorem thm:gsub-pi1-classical (Kompakt klasik grupların temel grupları) {lean="none: the proof needs the long exact sequence of a fibration, which Mathlib does not have"}
1. $n \ge 1$ için $SU(n)$ ve $Sp(n)$ [[simply-connected-space|basit bağlantılıdır]].
2. $n \ge 1$ için $\pi_1(U(n)) \cong \mathbb{Z}$'dir ve $\det \colon U(n) \to U(1)$ temel grupların bir izomorfizmasını indükler.
3. $\pi_1(SO(2)) \cong \mathbb{Z}$'dir. $n \ge 3$ için $\pi_1(SO(n)) \cong \mathbb{Z}/2$'dir ve bir koordinat düzlemindeki tam tur, sınıfı aşikâr olmayan bir ilmektir.
:::

::: proof
Bu grupların hepsi bağlantılıdır (@prop:gliea-connected).

1\. $n$ üzerinden tümevarım kullanıyoruz. $SU(1)$ bir noktadır ve $Sp(1) = SU(2)$, basit bağlantılı olan $S^3$ küresidir (@prop:fgrp-sphere). $n \ge 2$ olsun. $SU(n)/SU(n - 1) \cong S^{2n-1}$'in dizisinde,
$$ \pi_1(SU(n - 1)) \to \pi_1(SU(n)) \to \pi_1(S^{2n-1}) , $$
birinci grup tümevarımla aşikârdır. Sonuncusu, $2n - 1 \ge 3$ olduğundan aşikârdır. Tamlık gereğince ortadaki grup aşikârdır. $Sp(n)/Sp(n - 1) \cong S^{4n-1}$ için argüman aynıdır.

2\. @exr:gliea-un-quotient gereğince, $D(z) = \operatorname{diag}(z, 1, \dots, 1)$ olmak üzere $B \mapsto (B D(\det B)^{-1}, \det B)$ dönüşümü bir $U(n) \to SU(n) \times U(1)$ difeomorfizmasıdır. @prop:fgrp-product ve 1. madde gereğince, ikinci bileşen olan $\det$, $\pi_1(U(1)) \cong \mathbb{Z}$ üzerine bir izomorfizma indükler (@thm:fgrp-circle).

3\. $SO(2)$ bir çemberdir. $SO(3)$ için iddia @prop:covr-so3 önermesidir. $n \ge 4$ olsun ve $n - 1 \ge 3$ olmak üzere $SO(n)/SO(n - 1) \cong S^{n-1}$'i alalım. $\pi_1(S^{n-1})$ aşikâr olduğundan $i_* \colon \pi_1(SO(n - 1)) \to \pi_1(SO(n))$ örtendir. @lem:gsub-sphere-maps ve @thm:gsub-exact-sequence gereğince birebirdir. Demek ki $i_*$ her $n \ge 4$ için bir izomorfizmadır. Bu izomorfizma, $\mathbb{R}^{n-1}$'in bir koordinat düzlemindeki tam turu, $\mathbb{R}^n$'nin aynı düzlemindeki tam tura götürür. $\mathbb{R}^n$'nin farklı bir düzlemi için, $SO(n)$ içinde $I$'dan, yönlü bir düzlemi ötekine götüren bir matrise giden bir yolla eşleyin. Bu, $I$'daki ilmeklerin bir homotopisidir.
:::

@fig:gsub-chain, $SO(n)$ için adımları gösterir. @ex:gsub-sequence-so3 gereğince ilk adım farklıdır.

::: figure fig:gsub-chain {fig=g12-gsub-chain width=1.0}
$SO(3) \subset SO(4) \subset SO(5)$ zinciri. Her grup bir küre üzerinde etki eder ve ondan önceki grup bir noktanın sabitleyenidir. $S^3$ ve $S^4$ küreleri basit bağlantılıdır ve $S^2$'nin bunların içine dönüşümleri sabit dönüşümlere homotoptur. Demek ki içerme dönüşümleri $\pi_1$'i değiştirmez. İlk adım olan $SO(2) \subset SO(3)$'ün küresi $S^2$'dir ve orada $\mathbb{Z}$, $\mathbb{Z}/2$ olur.
:::

Bölüm 4, $SO(n)$ üzerindeki basit bağlantılı grubu iki yapraklı bir örtü olarak kurar.

::: check chk:gsub-pi1
1. 3\. maddenin ispatının hangi adımı $n = 3$ için geçersizdir?
2. $\pi_1(U(2) \times SO(5))$'i bulun.
3. $V_2(\mathbb{C}^3)$'ün basit bağlantılı olduğunu gösterin.
:::
