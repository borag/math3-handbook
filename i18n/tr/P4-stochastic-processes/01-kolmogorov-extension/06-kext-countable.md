---
title: "Çarpım σ-cebirinin göremedikleri"
source: content/P4-stochastic-processes/01-kolmogorov-extension/06-kext-countable.md
source_hash: "9c29daff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir silindir sonlu sayıda ana bakar. Silindirlerin sayılabilir birleşimleri ve kesişimleri sayılabilir sayıda ana bakar. Sıradaki teorem, çarpım σ-cebirinin bundan fazlasını içermediğini söyler.

::: theorem thm:kext-countable-coordinates (Olaylar sayılabilir sayıda koordinata bağlıdır)
$(E, \mathcal{E})$ bir ölçülebilir uzay ve $T$ boş olmayan bir küme olsun. Her $A \in \mathcal{E}^{\otimes T}$ için $A = \pi_{T_0}^{-1}(B)$ olan sayılabilir bir $T_0 \subseteq T$ kümesi ve bir $B \in \mathcal{E}^{\otimes T_0}$ kümesi vardır. Dolayısıyla $\omega \in A$ ise ve $\omega'$, $T_0$ üzerinde $\omega$ ile uyuşuyorsa $\omega' \in A$'dır.
:::

::: proof
$\mathcal{G}$, $T_0$ sayılabilir ve $B \in \mathcal{E}^{\otimes T_0}$ olmak üzere $\pi_{T_0}^{-1}(B)$ biçimindeki $A \subseteq E^T$ kümelerinin ailesi olsun. Her ölçülebilir silindir, sonlu bir $T_0$ ile, $\mathcal{G}$'dedir. $A = \pi_{T_0}^{-1}(B)$ ise $E^T \setminus A = \pi_{T_0}^{-1}(E^{T_0} \setminus B)$'dir. $n \ge 1$ için $A_n = \pi_{T_n}^{-1}(B_n)$ olsun ve $U = \bigcup_n T_n$ olsun; $U$ sayılabilir bir kümedir. $U$'dan $T_n$'ye kısıtlama, @prop:kext-cylinder-product önermesinin 1. maddesindeki gibi, ölçülebilirdir. Dolayısıyla $C_n \in \mathcal{E}^{\otimes U}$ olmak üzere $A_n = \pi_U^{-1}(C_n)$ ve $\bigcup_n A_n = \pi_U^{-1}(\bigcup_n C_n)$'dir. Demek ki $\mathcal{G}$, ölçülebilir silindirleri içeren bir σ-cebirdir ve @prop:kext-cylinder-product gereğince $\mathcal{E}^{\otimes T}$'yi içerir. Son iddia geçerlidir, çünkü $\omega' \in A$ olması yalnızca $\omega'|_{T_0} = \omega|_{T_0}$'a bağlıdır.
:::

::: lean thm:kext-countable-coordinates
:::

@fig:kext-countable içindeki resim, teoremin $T = [0, 1]$ için ne demek olduğunu gösterir.

::: figure fig:kext-countable {fig=p4-kext-countable width=1.0 panels=2}
Sayılabilir bir küme üzerinde uyuşan yollar. (a) Sürekli bir $\omega$ yolu ve ondan yalnızca $s$ anında farklı olan $\omega'$ yolu. (b) $\omega$ yolu ve onunla bir $T_0$ dizisinin ilk $16$ noktasında uyuşan, bu noktaların arasında ise onun yukarısına çıkan ikinci bir $\omega''$ yolu.
:::

::: proposition prop:kext-continuous-not-measurable (Süreklilik bir olay değildir)
$T = [0, 1]$ ve $S = \mathbb{R}$ olsun.

1. Sürekli yolların $C[0, 1]$ kümesi $\mathcal{B}(\mathbb{R})^{\otimes [0, 1]}$'de değildir.
2. Aynı olasılık uzayı üzerinde, sonlu boyutlu dağılımları aynı olan öyle iki $(B_t)$ ve $(B'_t)$ süreci vardır ki $B$'nin her yolu süreklidir ve $B'$'nün hiçbir yolu sürekli değildir.
:::

::: proof
1. @thm:kext-countable-coordinates teoremindeki gibi, sayılabilir bir $T_0$ ile $C[0, 1] = \pi_{T_0}^{-1}(B)$ olduğunu varsayın. Bir $s \in [0, 1] \setminus T_0$ seçin; $[0, 1]$ sayılamaz olduğundan böyle bir $s$ vardır. $\omega = 0$ yolu süreklidir ve $\omega' = \mathbf{1}_{\{s\}}$ onunla $T_0$ üzerinde uyuşur. Dolayısıyla $\omega' \in C[0, 1]$'dir ve bu yanlıştır.
2. $(B_t)$, $[0, 1]$ üzerinde yolları sürekli olan bir Brown hareketi (@thm:brown-levy-construction) ve $U$, $[0, 1]$ üzerinde düzgün ve ondan bağımsız olsun. $B'_t = B_t + \mathbf{1}_{\{t = U\}}$ olsun. Sabit tutulan bir $t$ için $\mathbb{P}(B'_t \ne B_t) = \mathbb{P}(U = t) = 0$'dır, dolayısıyla her sonlu $J$ için $(B_t)_{t \in J}$ ve $(B'_t)_{t \in J}$ vektörleri hemen hemen kesin olarak eşittir. $B'$'nün her yolu $U$ anında $1$ kadar sıçrar.
:::

::: lean prop:kext-continuous-not-measurable
:::

@prop:kext-unique gereğince madde 2'deki iki sürecin $\mathcal{B}(\mathbb{R})^{\otimes [0, 1]}$ üzerindeki dağılımı aynıdır. Dolayısıyla bu σ-cebirin hiçbir olayı onları birbirinden ayırt etmez. P3 bu örnekle @def:brown-brownian tanımından sonra karşılaştı; orada $B'$'nün hemen hemen hiçbir yolu sürekli değildir. Aynısı $\{\sup_t X_t \le 1\}$ kümesi için (@exr:kext-sup-not-measurable) ve sınırlı ya da artan yollar için (@exr:kext-not-measurable-sets) geçerlidir.

Çarpım üzerindeki ölçü bilgiyi yine de taşır. $\mu$, $[0, 1]$ üzerinde Brown kovaryansına sahip kanonik sürecin dağılımı olsun. $A \supseteq C[0, 1]$ olan her $A \in \mathcal{B}(\mathbb{R})^{\otimes [0, 1]}$ kümesi için, @prop:kext-unique gereğince, $\mu(A) = \mathbb{P}(B \in A) = 1$'dir, çünkü $B$'nin yolları süreklidir. Demek ki $C[0, 1]$'in dış ölçüsü $1$'dir. Bu cildin Bölüm 10'u, Kolmogorov-Chentsov teoremiyle, sürekli yollar elde etmek için her $X_t$'yi bir sıfır kümesi üzerinde değiştirir.

::: check chk:kext-countable
1. $\{\omega : \omega(q) > 0 \text{, her rasyonel } q \in [0, 1] \text{ için}\}$ kümesinin $\mathcal{B}(\mathbb{R})^{\otimes [0, 1]}$'de olduğunu gösterin. Hangi $T_0$ kümesi işe yarar?
2. Yukarıdaki madde 2'nin süreçleri için $\mathbb{P}(\sup_{t \in [0, 1]} (B'_t - B_t) = 1)$ değerini bulun.
3. $\mathbb{R}^{[0, 1]}$'in tek noktalı $\{0\}$ kümesinin $\mathcal{B}(\mathbb{R})^{\otimes [0, 1]}$'de olmadığını gösterin.
:::
