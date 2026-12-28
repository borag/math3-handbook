---
title: Frattini argümanı
source: content/A3-groups/05-sylow/06-syl-frattini.md
source_hash: "d7acbc7e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İkinci teoremin, birçok yerde işe yarayan kısa bir sonucu vardır. $H$, $G$'nin normal bir alt grubu ve $P$, $H$'nin bir Sylow alt grubu olsun. $G$'nin bir elemanıyla eşleme, $P$'yi $H$'nin başka bir Sylow alt grubuna taşır ve $H$'nin bir elemanı onu geri taşıyabilir. Demek ki $G$'nin her elemanı, $H$'nin bir elemanı ile $P$'yi normalleyen bir elemanın çarpımıdır.

::: proposition prop:syl-frattini (Frattini argümanı)
$G$ sonlu bir grup, $H$ ise $G$'nin normal bir alt grubu olsun ve $P$, $H$'nin bir Sylow $p$-alt grubu olsun. O zaman
$$ G = H \, N_G(P) = \{ hx : h \in H, \ x \in N_G(P) \} . $$ {#eq:syl-frattini}
:::

::: proof
$g \in G$ olsun. $H$ normal olduğu için $gPg^{-1} \subseteq gHg^{-1} = H$ olur. Bu alt grubun mertebesi $P$'ninkiyle aynıdır, bu yüzden $H$'nin bir Sylow $p$-alt grubudur. @thm:syl-second teoremini $H$ grubunda uygularsak, $gPg^{-1} = hPh^{-1}$ olacak şekilde bir $h \in H$ vardır. O zaman $(h^{-1}g) P (h^{-1}g)^{-1} = P$ olur. Bu yüzden $x = h^{-1}g$ elemanı $N_G(P)$ içindedir ve $g = hx$ olur.
:::

::: lean prop:syl-frattini
:::

::: example ex:syl-frattini-s4 (S4 içinde Frattini argümanı)
$G = S_4$ ve $H = A_4$ olsun. $A_4$, indeksi 2 olan normal bir alt gruptur. $A_4$'ün bir Sylow 3-alt grubu olan $P = \langle (1\ 2\ 3) \rangle$ alt grubunu alın. Bu alt grubun $S_4$ içindeki normalleyeni, 4'ü sabit bırakan permütasyonların oluşturduğu $S_3$ kopyasıdır. Çünkü $P$'yi normalleyen bir permütasyon, $P$'nin hareket ettirdiği noktaların kümesi olan $\{1, 2, 3\}$ kümesini korumalıdır. $A_4 \cap S_3$ kesişimi, mertebesi 3 olan $P$'nin kendisidir. Çarpım formülüne (@prop:cos-product-formula) göre şu eşitlik geçerlidir:
$$ |A_4 \, S_3| = \frac{12 \cdot 6}{3} = 24 = |S_4| , $$
Yani Frattini argümanının söylediği gibi $S_4 = A_4 \, N_{S_4}(P)$ olur (@fig:syl-frattini).
:::

::: figure fig:syl-frattini {fig=a3-syl-frattini width=0.55}
Frattini argümanındaki alt gruplar. $H$ normal alt grubu ile $N_G(P)$ normalleyeni birlikte $G$'nin tamamını verir. Kesişimleri $N_H(P)$'dir ve $P$ ikisinin de içindedir. $G = S_4$, $H = A_4$ ve $P = \langle (1\ 2\ 3) \rangle$ için normalleyen bir $S_3$ kopyasıdır ve $|A_4 S_3| = 12 \cdot 6 / 3 = 24$ olur.
:::

## Sylow alt gruplarının normalleyenleri

::: proposition prop:syl-normalizer-self (Normalleyenin normalleyeni)
$P$, sonlu bir $G$ grubunun bir Sylow $p$-alt grubu olsun ve $N = N_G(P)$ alınsın. O zaman $N_G(N) = N$ olur.
:::

::: proof
$M = N_G(N)$ olsun. O zaman $N$, $M$ içinde normaldir. $P \subseteq N$ ve $|N|$ sayısı $|G|$'yi böldüğü için $P$, $N$'nin bir Sylow $p$-alt grubudur. @prop:syl-frattini önermesini $M$ grubuna ve onun normal alt grubu $N$'ye uygularsak $M = N \, N_M(P)$ buluruz. Ama $N_M(P) \subseteq N_G(P) = N$ olur. Böylece $M = N N \subseteq N$ elde edilir ve her zaman $N \subseteq M$ olduğundan $M = N$ olur.
:::

::: lean prop:syl-normalizer-self
:::

Demek ki bir Sylow alt grubunun normalleyeni, kendi normalleyenidir. $S_4$ içinde bir Sylow 2-alt grubunun normalleyeni alt grubun kendisidir ve bu bir $D_4$ kopyasıdır. $\langle (1\ 2\ 3) \rangle$ alt grubunun normalleyeni $S_3$'tür ve $S_3$'ün normalleyeni yine $S_3$'tür. @exr:syl-normalizer-overgroup, bu ifadeyi $N_G(P)$'yi içeren her alt gruba genişletir.

Argüman, onu 1885 tarihli bir makalede kullanan [Giovanni Frattini]{.idx}'nin adını taşır. Normal bir alt grubun bir Sylow alt grubu ortaya çıktığında, sonlu grupların incelenmesinde standart bir adımdır.

::: check chk:syl-frattini
1. @ex:syl-frattini-s4 içinde $(1\ 4)$ transpozisyonunu, $h \in A_4$ ve $x \in S_3$ olmak üzere $hx$ biçiminde yazın.
2. $H$, $G$'nin normal bir alt grubu olsun ve normal bir Sylow $p$-alt grubu $P$ içersin. $P$'nin $G$ içinde normal olduğunu gösterin.
3. $H = G$ olduğunda @prop:syl-frattini ne söyler?
:::
