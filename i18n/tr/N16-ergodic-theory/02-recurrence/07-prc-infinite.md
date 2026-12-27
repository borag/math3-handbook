---
title: "Sonsuz ölçü"
source: content/N16-ergodic-theory/02-recurrence/07-prc-infinite.md
source_hash: "563c2fb8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $\mu$, $\mu(X) = \infty$ de olabilen σ-sonlu bir ölçüdür (@def:salg-measure) ve $T \colon X \to X$, her $A \in \mathcal{B}$ için $\mu(T^{-1}A) = \mu(A)$ olan ölçülebilir bir dönüşümdür. Artık ölçüleri aynı olan sonsuz çoklukta ayrık küme uzaya sığabilir.

::: definition def:prc-wandering (Gezgin küme ve korunumlu dönüşüm)
$W, T^{-1}W, T^{-2}W, \dots$ ikişer ikişer ayrık olan bir $W \in \mathcal{B}$ kümesine **gezgin küme** (wandering set) denir. Her gezgin küme sıfır ölçülüyse $T$ dönüşümüne **korunumlu dönüşüm** (conservative map) denir.
:::

$\mu(X) = 1$ ise $\mu$'yü koruyan her dönüşüm korunumludur. $T$ korunumluysa @thm:prc-poincare ispatı hiç değişmeden işler, çünkü içindeki $B$ kümesi gezgindir.

::: theorem thm:prc-hopf (Hopf)
$T$, σ-sonlu $\mu$ ölçüsünü korusun. O zaman $X$, şu koşulları sağlayan iki $C$ ve $D$ kümesinin ayrık birleşimidir: $D$, gezgin kümelerin sayılabilir bir birleşimidir ve $C$, ölçüsü pozitif olan hiçbir gezgin küme içermez. Bunlar sıfır ölçülü kümeler farkıyla biriciktir ve şunlar geçerlidir:

1. Sıfır ölçülü kümeler farkıyla $T^{-1}C = C$ ve $T^{-1}D = D$'dir.
2. Her $A \in \mathcal{B}$ için $A \cap C$'nin hemen hemen her noktası $A$'ya sonsuz kez geri döner.
3. $T$ tersinirse öyle tek bir $W$ gezgin kümesi vardır ki $D$, sıfır ölçülü bir küme farkıyla, $n \in \mathbb{Z}$ olmak üzere $T^n W$ kümelerinin ayrık birleşimidir.
:::

Bu, $T$'nin $C$ korunumlu kısmına ve $D$ kayıplı kısmına **Hopf ayrışımı**dır (Hopf decomposition). Yalnızca madde 3 bir ters dönüşüm gerektirir ve onu @exr:prc-conservative ispatlar. Geri kalanı için, sonlu bir ölçüyle ölçülen, gezgin kümelerin en büyük birleşimini alırız.

::: proof
*$D$ kümesi.* $X$, ölçüsü sonlu olan $X_1, X_2, \dots$ kümelerinin ayrık birleşimi olsun. O zaman $\nu(E) = \sum_j 2^{-j} \frac{\mu(E \cap X_j)}{1 + \mu(X_j)}$, sıfır ölçülü kümeleri $\mu$'nünkilerle aynı olan sonlu bir ölçüdür. $s$, gezgin kümelerin bütün sayılabilir $E$ birleşimleri üzerinden $\nu(E)$'nin supremumu olsun ve $\nu(D_i) \to s$ olan böyle $D_i$ birleşimleri seçin. O zaman $D = \bigcup_i D_i$, $\nu(D) = s$ olan böyle bir birleşimdir. $C = X \setminus D$, ölçüsü pozitif olan bir $W$ gezgin kümesi içerseydi $\nu(D \cup W) > s$ olurdu.

*Teklik.* $C', D'$ böyle başka bir çift olsun. Gezgin bir kümenin bir alt kümesi gezgindir, dolayısıyla $C \cap D'$, $C$'nin gezgin alt kümelerinin sayılabilir bir birleşimidir, yani sıfır ölçülü bir kümedir. $C' \cap D$ de öyledir.

*Madde 1.* $W$ gezginse $T^{-1}W$ de gezgindir. Demek ki sıfır ölçülü bir küme farkıyla $T^{-1}D \subseteq D$'dir. Geriye $D \cap T^{-1}C$'nin sıfır ölçülü bir küme olduğunu göstermek kalır. $A \subseteq C$'nin ölçüsü sonlu olsun ve $F = D \cap T^{-1}A$ olsun. Sıfır ölçülü bir küme farkıyla, bir $x \in T^{-n}F$ noktası için $0 \le j \le n$ iken $T^j x \in D$ ve $T^{n+1}x \in A \subseteq C$'dir. Demek ki @eq:prc-entry-sets gösterimiyle $x \in E_{n+1}$'dir ve $\mu(F) = \mu(T^{-n}F) \le \mu(E_{n+1})$'dir. Bütün $A$ kümesi için @eq:prc-entry-sum gereğince $\mu(E_{n+1}) = \mu(A \cap \{ r_A > n + 1 \})$'dir ve bu, $\mu( A \cap \{ r_A = \infty \} )$'a yakınsar. Son küme $C$'nin gezgin bir alt kümesidir, dolayısıyla $\mu(F) = 0$'dır. $C$ böyle $A$ kümelerinin sayılabilir bir birleşimi olduğundan iddia çıkar.

*Madde 2.* $A' = A \cap C$ ve $B = A' \setminus \bigcup_{n \ge 1} T^{-n}A'$ olsun. Bu, $C$'nin gezgin bir alt kümesidir, dolayısıyla $\mu(B) = 0$'dır. $A'$'nün, $A'$'ye yalnızca sonlu kez geri dönen bir noktası, sıfır ölçülü bir küme olan $\bigcup_{n \ge 0} T^{-n}B$'dedir.
:::

$x \mapsto x + 1$ için $W = [0, 1)$ ve $C = \emptyset$ alabiliriz (@fig:prc-hopf). Ama sonsuz bir ölçüyü koruyan bir dönüşüm korunumlu olabilir.

::: example ex:prc-boole (Boole dönüşümü)
$x \ne 0$ için $Tx = x - \frac1x$ ve $T0 = 0$ olsun. $x - \frac1x = y$'nin iki çözümü, $x^2 - yx - 1 = 0$'ın kökleridir. Biri negatif, biri pozitiftir, ikisi de $y$ ile büyür ve toplamları $y$'dir. Demek ki $[a, b]$'nin ters görüntüsü, $0$ noktası farkıyla, toplam uzunluğu $b - a$ olan iki aralıktan oluşur. Bu yüzden $T$, $m$ Lebesgue ölçüsünü önce aralıklarda, sonra bütün Borel kümelerinde korur (@prop:salg-sigma-finite-uniqueness).

$A = [-1, 1]$ olsun. $x > 1$ ise $0 < Tx < x$'tir. Yörünge $1$'in üstünde kalamaz, çünkü $L \ge 1$ limiti $L = L - \frac1L$ eşitliğini sağlardı. Demek ki $A$'ya girer. Simetri gereğince aynısı $x < -1$ için de geçerlidir, dolayısıyla *her* yörünge $A$'ya sonsuz kez uğrar. Şimdi $W$ gezgin olsun. Her $N$ için
$$ \int_W \sum_{n=0}^{N} 1_A(T^n x) \, dm = \sum_{n=0}^N m(W \cap T^{-n}A) = \sum_{n=0}^N m( T^{-(N-n)}W \cap T^{-N}A ) \le m(T^{-N}A) = 2 , $$
çünkü $T^{-(N-n)}W$ kümeleri ayrıktır. $N \to \infty$ için soldaki toplam her noktada $\infty$'a gider. Demek ki $m(W) = 0$'dır ve $T$ korunumludur.
:::

::: figure fig:prc-hopf {fig=n16-prc-hopf width=0.95}
Doğrunun, uzunluğu koruyan iki dönüşümü. (a) $x \mapsto x + 1$: $W = [0, 1)$ kümesi gezgindir ve bir yörünge ondan uzaklaşır. (b) Boole dönüşümü: bir yörüngenin, $[-1, 1]$'e on kez uğradığı $55$ adımı.
:::

::: pitfall pit:prc-infinite (Ortalama zamanı olmayan dönüş)
Korunumlu bir sistemde ortalama dönüş zamanı sonsuz olabilir. Boole dönüşümü ve $A = [-1, 1]$ için @thm:prc-kac ispatı geçerlidir, çünkü @eq:prc-entry-sum gereğince $\mu(E_n) \to 0$'dır. İspat $\int_A r_A \, dm = m(\mathbb{R}) = \infty$ verir.
:::

::: check chk:prc-infinite
1. Lebesgue ölçüsüyle $\mathbb{R}^2$'nin $T(x, y) = (x + y, y)$ dönüşümü için $C$ ve $D$'yi bulun.
2. $T^{-1}W, T^{-2}W, \dots$ ters görüntülerinin hiçbiriyle kesişmeyen bir küme her zaman gezgin midir?
:::
