---
title: Kesitler ve çatılar
source: content/G4-manifolds/06-vector-bundles/03-vbd-sections.md
source_hash: "d62375f7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $M$ üzerindeki vektör alanı, her noktada bir teğet vektör seçer (@def:vff-vector-field). Aynı fikir her demette işe yarar.

::: definition def:vbd-section (Kesit)
$\pi \colon E \to M$ bir vektör demeti olsun. $\pi \circ s = \mathrm{id}_M$ olan, yani her $p$ için $s(p) \in E_p$ olan bir $s \colon M \to E$ dönüşümüne $E$ demetinin bir **kesit**i (section of a bundle) denir. $s$ pürüzsüz ise buna pürüzsüz kesit denir. Bir $U$ açık kümesi üzerindeki kesit, $\pi^{-1}(U) \to U$ demetinin bir kesitidir ve yerel kesit adını alır. $E$'nin pürüzsüz kesitleri, işlemler her lifte yapılarak, bir $\Gamma(E)$ vektör uzayı oluşturur. Bu kesitleri pürüzsüz fonksiyonlarla da çarpabiliriz: $(fs)(p) = f(p) s(p)$.
:::

Her demetin sıfır kesiti vardır: $p \mapsto 0_p$, yani $E_p$'nin sıfırı. Bu kesit pürüzsüzdür, çünkü bir yerel aşikârlaştırmada $p \mapsto (p, \mathbf{0})$ biçiminde yazılır. Genel olarak, $U$ üzerindeki bir yerel aşikârlaştırma $\Phi$, $U$ üzerindeki bir $s$ kesitini $\Phi(s(p)) = (p, \sigma(p))$ olacak şekilde bir $\sigma \colon U \to \mathbb{R}^k$ dönüşümüne çevirir. $s$, ancak ve ancak $\sigma$ pürüzsüzse pürüzsüzdür. $TM$'nin kesitleri Bölüm 5'teki vektör alanlarıdır. $T^*M$'nin kesitleri ise kovektör alanlarıdır. Bölüm 8 bunlara $1$-form der.

::: definition def:vbd-frame (Yerel çatı)
$E$, rankı $k$ olan bir demet olsun. $E$'nin bir $U$ açık kümesi üzerindeki **yerel çatı**sı (local frame), her $p \in U$ için $s_1(p), \dots, s_k(p)$ kümesinin $E_p$'nin bir tabanı olduğu, $U$ üzerindeki $s_1, \dots, s_k$ pürüzsüz kesitlerinin bir ailesidir. $U = M$ ise buna global çatı denir.
:::

::: example ex:vbd-coordinate-frame (Koordinat çatıları)
Bir $(U, (x^i))$ haritası, $TM$'nin $U$ üzerindeki $\partial/\partial x^1, \dots, \partial/\partial x^n$ yerel çatısını ve $T^*M$'nin $dx^1, \dots, dx^n$ yerel çatısını verir. $U$ üzerindeki bir yerel aşikârlaştırma $\Phi$, $s_i(p) = \Phi^{-1}(p, \mathbf{e}_i)$ yerel çatısını verir. @eq:vbd-tangent-trivialization aşikârlaştırmaları için bu yine koordinat çatısıdır.
:::

::: definition def:vbd-trivial (Aşikâr demet)
$M$ üzerindeki rankı $k$ olan bir $E$ vektör demeti, $M \times \mathbb{R}^k$ çarpımına izomorfsa, yani bir global aşikârlaştırması varsa **aşikâr demet** (trivial bundle) adını alır. $M \times \mathbb{R}^k$ çarpım demeti için $\varepsilon^k$ yazarız.
:::

Aşağıdaki teorem, aşikârlık sorusunu kesitler hakkında bir soruya çevirir.

::: theorem thm:vbd-frame-trivial (Çatılar ve aşikârlaştırmalar)
$E$, $M$ üzerinde rankı $k$ olan bir vektör demeti ve $U \subseteq M$ açık olsun. $U$ üzerindeki her $s_1, \dots, s_k$ yerel çatısı için, $\Phi(s_i(p)) = (p, \mathbf{e}_i)$ koşulunu sağlayan, $U$ üzerinde tek bir $\Phi$ yerel aşikârlaştırması vardır. Özel olarak, $E$ ancak ve ancak bir global çatısı varsa aşikârdır.
:::

::: proof
$F \colon U \times \mathbb{R}^k \to \pi^{-1}(U)$, $F(p, c) = \sum_i c^i s_i(p)$ olsun. $F$ her lifte doğrusaldır ve $s_i(p)$ kümesi $E_p$'nin bir tabanı olduğundan bire bir örtendir. $F$ pürüzsüzdür: $V \subseteq U$ üzerindeki bir yerel aşikârlaştırma $\Psi$ için, $\Psi(s_i(p)) = (p, \sigma_i(p))$ olmak üzere, $F$ burada $(p, c) \mapsto (p, S(p) c)$ biçiminde yazılır. Burada $S(p)$, sütunları $\sigma_i(p)$ olan matristir. Böylece $F$, $U$ üzerinde bir demet homomorfizmasıdır, her lifte bir izomorfizmadır ve @lem:vbd-fibrewise-iso gereğince bir demet izomorfizmasıdır. Tersi $\Phi = F^{-1}$, $\Phi(s_i(p)) = (p, \mathbf{e}_i)$ koşulunu sağlayan bir yerel aşikârlaştırmadır ve bu koşul, doğrusallık nedeniyle $\Phi$'yi her lifte belirler. Tersine, bir global aşikârlaştırma $\Phi$, @ex:vbd-coordinate-frame içindeki $\Phi^{-1}(p, \mathbf{e}_i)$ global çatısını verir.
:::

Demek ki bir doğru demeti, ancak ve ancak hiçbir yerde sıfır olmayan pürüzsüz bir kesiti varsa aşikârdır. @ex:vbd-mobius-section gereğince Möbius şeridinin böyle bir kesiti yoktur ve bildiğimiz gibi şerit aşikâr değildir.

## Paralelleştirilebilir manifoldlar

::: definition def:vbd-parallelizable (Paralelleştirilebilir manifold)
Pürüzsüz bir $M$ manifoldunun $TM$ teğet demeti aşikârsa, yani $TM$'nin bir global çatısı varsa, $M$'ye **paralelleştirilebilir** (parallelizable) manifold denir.
:::

$\mathbb{R}^n$'nin her açık kümesi, $\partial/\partial x^1, \dots, \partial/\partial x^n$ çatısıyla paralelleştirilebilirdir. Çember, @sec:vbd-pictures içindeki $\partial_\theta$ çatısıyla paralelleştirilebilirdir. @eq:smf-torus ile verilen dönel simitte, $\partial/\partial u$ ve $\partial/\partial v$ açı alanları bütün $T^2$ üzerinde pürüzsüzdür, çünkü iki açı haritası arasındaki fark bir ötelemedir. Bu alanlar her teğet düzlemin bir tabanıdır. Böylece simit paralelleştirilebilirdir (@exr:vbd-tt2). Sıradaki örnek $S^3$ küresidir. $\mathbb{R}^4$'ün bir noktasını $i^2 = j^2 = k^2 = ijk = -1$ olmak üzere $q = x_1 + x_2 i + x_3 j + x_4 k$ kuaterniyonu olarak yazın.

::: proposition prop:vbd-ts3-trivial (S^3 küresi paralelleştirilebilirdir)
$q \in S^3$ için $X_1(q) = iq$, $X_2(q) = jq$ ve $X_3(q) = kq$ olsun; bunlar kuaterniyon çarpımlarıdır. Koordinatlarda,
$$ X_1 = (-x_2, x_1, -x_4, x_3) , \quad X_2 = (-x_3, x_4, x_1, -x_2) , \quad X_3 = (-x_4, -x_3, x_2, x_1) . $$ {#eq:vbd-s3-frame}
Bunlar $S^3$ üzerinde pürüzsüz vektör alanlarıdır ve her $q$ noktasında $T_qS^3$'ün bir ortonormal tabanıdır. Böylece $TS^3$ aşikârdır.
:::

::: proof
Çarpımı açın: $ij = k$ ve $ik = -j$ olduğundan $iq = x_1 i - x_2 + x_3 ij + x_4 ik = -x_2 + x_1 i - x_4 j + x_3 k$ olur. Bu $X_1$'dir; $X_2$ ve $X_3$ de aynı yolla bulunur. Dönüşümler doğrusaldır, bu yüzden $\mathbb{R}^4$ üzerinde pürüzsüzdür. $\mathbb{R}^4$'ün iç çarpımı $\langle a, b \rangle = \operatorname{Re}(a\bar{b})$'dir ve $\lvert ab \rvert = \lvert a \rvert \lvert b \rvert$ olur. Böylece $q \in S^3$ için $\lvert X_m(q) \rvert = 1$ olur. Ayrıca $\langle iq, q \rangle = \operatorname{Re}(i q \bar{q}) = \operatorname{Re}(i) = 0$ ve $\langle iq, jq \rangle = \operatorname{Re}(i q \bar{q} \bar{j}) = \operatorname{Re}(-ij) = \operatorname{Re}(-k) = 0$ olur. Öbür çiftler de benzerdir. Böylece $q, X_1(q), X_2(q), X_3(q)$ ortonormaldir. @thm:sie-regular-level-set gereğince $T_qS^3 = q^\perp$ olduğundan üç alan $S^3$'e teğettir ve @prop:vff-restriction gereğince $S^3$ üzerinde pürüzsüz vektör alanlarıdır. Bunlar $3$ boyutlu $T_qS^3$ uzayının bir tabanıdır ve @thm:vbd-frame-trivial uygulanır.
:::

Bunlar @exr:vff-s3-frame içindeki alanlardır. $X_1$ alanı, @prop:vff-odd-spheres içindeki Hopf alanıdır ve Hopf dönüşümünün çemberlerine teğettir. @fig:vbd-ts3-frame, $S^3$'ün $\mathbb{R}^3$'e stereografik izdüşümünden sonra, böyle bir çember boyunca çatıyı çiziyor.

::: figure fig:vbd-ts3-frame {fig=g4-vbd-ts3-frame width=0.8}
@prop:vbd-ts3-trivial içindeki $X_1, X_2, X_3$ çatısı, $S^3$'ün bir Hopf çemberinin sekiz noktasında, $(0, 0, 0, 1)$ noktasından stereografik izdüşümle $\mathbb{R}^3$ içinde çizilmiştir. $X_1$ okları çembere teğettir. Çatı çember boyunca döner ama her noktada bir taban olarak kalır.
:::

Aynı yapı oktonyonlarla, $S^7$'nin paralelleştirilebilir olduğunu gösterir. Bott ile Milnor'a ve Kervaire'e ait 1958 tarihli bir teorem, paralelleştirilebilir kürelerin yalnızca $S^0$, $S^1$, $S^3$ ve $S^7$ olduğunu söyler. Bölüm 12, sol değişmez alanlarla her Lie grubunun paralelleştirilebilir olduğunu gösterir. $S^2$ küresi paralelleştirilebilir değildir.

::: theorem thm:vbd-ts2-nontrivial (S^2 küresinin teğet demeti)
$TS^2$ teğet demeti aşikâr değildir: $S^2$ üzerinde, her $p$ noktasında $T_pS^2$'nin bir tabanı olan iki pürüzsüz vektör alanı yoktur.
:::

::: proof
İspat, ekvator üzerindeki @eq:vbd-ts2-transition geçiş fonksiyonunu ve matrislerden oluşan bir döngünün dolanım sayısını kullanır. İspat, @sec:vbd-clutching kısmının sonunda, @prop:vbd-clutching-degree önermesinden sonra verilir. Özetle: bir global çatı, geçiş fonksiyonunu ekvator boyunca tersinir matrisler içinden sabit bir matrise deforme etmemizi sağlardı. Ama onun ilk sütunu orijin etrafında iki kez döner ve hiçbir deformasyon bunu değiştiremez.
:::

$S^2$ üzerinde hiçbir yerde sıfır olmayan pürüzsüz bir $X$ vektör alanı, $X(p)$, $p \times X(p)$ çatısını verirdi, çünkü $p \times X(p)$ teğettir ve $X(p)$'ye diktir. Böylece @thm:vbd-ts2-nontrivial şunu da söyler: $S^2$ üzerindeki her pürüzsüz vektör alanının bir sıfırı vardır. Boyutu tek olan küreler farklı davranır: @prop:vff-odd-spheres her birinde hiçbir yerde sıfır olmayan bir alan verir.

::: check chk:vbd-sections
1. $S^1$ üzerinde, $TS^1$'in bir kesiti olarak $s = (-y, x)$ ve $f(x, y) = 2 + x$ olsun. $fs$'yi $c(p) \, \partial_\theta|_p$ biçiminde yazın. Bu bir çatı mıdır?
2. $\partial/\partial x$ ve $x \, \partial/\partial y$ alanlarının $T\mathbb{R}^2$'nin bir çatısı olmadığını, $\partial/\partial x$ ve $\partial/\partial y + x \, \partial/\partial x$ alanlarının ise olduğunu gösterin.
3. @eq:vbd-s3-frame içindeki $X_1$, $X_2$ ve $X_3$ alanlarını $q = (1, 0, 0, 0)$ noktasında hesaplayın.
:::

## G3'ten ilk bir ispat {#sec:vbd-sections-g3 link=G3}

G3, [[hairy-ball-theorem|tüylü top teoremini]] (@thm:ggb-hairy-ball) ispatladı: $\chi(S) \ne 0$ olan kompakt yönlendirilmiş bir $S$ yüzeyi üzerindeki her vektör alanının bir sıfırı vardır ve $S^2$ böyle bir yüzeydir. Bu, [[poincare-hopf-theorem|Poincaré-Hopf teoreminden]] (@thm:ggb-poincare-hopf) çıkar, çünkü sıfırların indekslerinin toplamı [[euler-characteristic|Euler karakteristiği]] $\chi(S^2) = 2 \ne 0$ eder. @thm:vbd-ts2-nontrivial sonrasındaki not ile birlikte bu, $TS^2$'nin aşikâr olmadığının ilk ispatını verir: bir global çatının ilk alanının sıfırı olmazdı. Aynı argüman, $\chi \ne 0$ olan kompakt yönlendirilmiş bir yüzeyin teğet demetinin aşikâr olmadığını gösterir. $\chi = 0$ olan simit paralelleştirilebilirdir. Bölüm 10, bir dönüşümün derecesiyle, çift boyutlu her $S^{2k}$ küresi üzerindeki her alanın bir sıfırı olduğunu ispatlar.
