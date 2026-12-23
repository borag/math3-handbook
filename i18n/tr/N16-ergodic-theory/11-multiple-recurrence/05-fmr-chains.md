---
title: Çarpan zincirleri
source: content/N16-ergodic-theory/11-multiple-recurrence/05-fmr-chains.md
source_hash: "ab172020"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Buradan @sec:fmr-dichotomy kısmına kadar $(X, \mathcal{B}, \mu, T)$ sistemi standart, tersinir ve ergodiktir. Her $\mathcal{Y} \subseteq \mathcal{B}$ σ-cebiri, $\mathcal{B}$'nin bütün sıfır ölçülü kümelerini içerir. @sec:edc-factors kısmındaki gibi, sıfır ölçülü kümeler farkıyla $T^{-1}\mathcal{Y} = \mathcal{Y}$ ise $\mathcal{Y}$ değişmezdir. Bir $C$ kümesi için $TC$'yi de sıfır ölçülü kümeler farkıyla okuruz. Bir sonuç daha azını gerektiriyorsa bunu söyleriz.

::: definition def:fmr-sz (SZ σ-cebiri)
@eq:fmr-positive, $\mu(A) > 0$ olan her $A \in \mathcal{Y}$ ve her $k \ge 1$ için sağlanıyorsa değişmez $\mathcal{Y} \subseteq \mathcal{B}$ σ-cebiri bir *SZ σ-cebiridir*.
:::

Harfler Szemerédi'yi anlatır. Özelliğin fonksiyonlar için bir biçimi vardır: *$\mathcal{Y}$ ancak ve ancak, $\int f \, d\mu > 0$ olan her sınırlı $\mathcal{Y}$-ölçülebilir $f \ge 0$ ve her $k \ge 1$ için aşağıdaki sağlanıyorsa SZ'dir:*
$$ \liminf_{N \to \infty} \frac1N \sum_{n=0}^{N-1} \int f \cdot U^n f \cdot U^{2n} f \cdots U^{(k-1)n} f \, d\mu > 0 . $$ {#eq:fmr-sz-functions}
$f = 1_A$ için bu, @eq:fmr-positive koşuludur. Tersine, $\mathcal{Y}$ SZ olsun ve $f$ anlatıldığı gibi olsun. Bir $c > 0$ için $A = \{ f > c \}$ kümesinin ölçüsü pozitiftir. O zaman $f \ge c 1_A$'dır, dolayısıyla @eq:fmr-sz-functions içindeki integral en az $c^k \mu(A \cap T^{-n}A \cap \dots \cap T^{-(k-1)n}A)$'dır.

Ölçüsü $0$ ya da $1$ olan kümelerin σ-cebiri SZ'dir, çünkü o zaman bütün $T^{-jn}A$ kümelerinin ölçüsü $1$'dir. Bu, planın 1. adımıdır. Amacımız $\mathcal{B}$'nin SZ olduğunu göstermektir.

::: example ex:fmr-odometer (Odometrede bir zincir)
$T$, basamakları $x_i \in \{0, 1\}$ olan $x = \sum_i x_i 2^i$ 2-adik tam sayılarında $1$ eklesin (@def:uqe-odometer). $\mathcal{Y}_m$, sıfır ölçülü kümelerle birlikte, ilk $m$ basamağın σ-cebiri olsun. İlk $m$ basamak $2^m$ adımlık bir döngü dolaşır. Demek ki $A \in \mathcal{Y}_m$ ve $2^m$'nin her $n$ katı için @eq:fmr-positive içindeki ölçü $\mu(A)$'dır. Alt limit en az $2^{-m} \mu(A)$'dır ve $\mathcal{Y}_m$ SZ'dir. Bu sınır, $m \to \infty$ iken $0$'a yakınsar. Yine de sonraki lemma $\mathcal{B}$'nin SZ olduğunu gösterir, çünkü $\mathcal{Y}_m$'lerin birleşimi $\mathcal{B}$'yi üretir.
:::

::: lemma lem:fmr-chain (SZ σ-cebirlerinin zincirleri)
SZ σ-cebirlerinden oluşan, boş olmayan ve herhangi iki üyesinden biri öbürünü içeren bir aile alalım. Ailenin birleşiminin ürettiği $\mathcal{Y}$ σ-cebiri değişmez ve SZ'dir. Bunun için ne uzayın standart olması ne de $T$'nin ergodik olması gerekir.
:::

::: proof
*Değişmezlik.* $\mathcal{U}$ birleşim olsun. $C \in \mathcal{U}$ için $T^{-1}C$ ve $TC$ kümeleri $\mathcal{U}$'dadır. $T^{-1}C \in \mathcal{Y}$ ve $TC \in \mathcal{Y}$ olan $C$ kümeleri, $\mathcal{U}$'yu içeren bir σ-cebir oluşturur, dolayısıyla bu σ-cebir $\mathcal{Y}$'yi içerir. Böylece $T^{-1}\mathcal{Y} = \mathcal{Y}$'dir.

*Bir küme için bir üye yeterlidir.* $\mu(A) > 0$ olan $A \in \mathcal{Y}$ ve $k \ge 1$ alalım. $\mathcal{U}$'nun herhangi iki kümesi ailenin ortak bir üyesinde yatar, dolayısıyla $\mathcal{U}$ onların kesişimini içerir. @lem:wmx-pi-dense gereğince, $C \in \mathcal{U}$ olmak üzere $1_C$ fonksiyonlarının doğrusal bileşimleri $L^2(X, \mathcal{Y}, \mu)$'de yoğundur. $\lVert 1_A - g \rVert^2 < \frac{\mu(A)}{8k^2}$ olan böyle bir $g$ bileşimi alalım. Bu bileşim sonlu sayıda küme kullanır, dolayısıyla bir $\mathcal{Y}'$ üyesine göre ölçülebilirdir. $f = \mathbb{E}[1_A \mid \mathcal{Y}']$ fonksiyonu, $L^2(X, \mathcal{Y}', \mu)$'nün $1_A$'ya en yakın noktasıdır. Demek ki
$$ \lVert 1_A - f \rVert^2 \le \lVert 1_A - g \rVert^2 < \frac{\mu(A)}{8 k^2} . $$ {#eq:fmr-chain-near}

*Üyenin bir kümesi.* $B = \{ f > 1 - \frac{1}{2k} \}$ olsun. Bu küme $\mathcal{Y}'$'dedir. $A \setminus B$ üzerinde $\lvert 1_A - f \rvert \ge \frac{1}{2k}$'dir. Demek ki $\mu(A \setminus B) \le 4k^2 \lVert 1_A - f \rVert^2 \le \frac12 \mu(A)$ ve $\mu(B) \ge \frac12 \mu(A) > 0$'dır.

*Dönüşler.* $n \ge 0$ olsun ve $W = B \cap T^{-n}B \cap \dots \cap T^{-(k-1)n}B$ olsun; bu, $\mathcal{Y}'$'nin bir kümesidir. @prop:edc-equivariance gereğince $\mathbb{E}[1_{T^{-jn}A} \mid \mathcal{Y}'] = f \circ T^{jn}$'dir. $W$ üzerinde bu, her $j < k$ için $1 - \frac{1}{2k}$'den büyüktür. Böylece $\mu(W \setminus T^{-jn}A) = \int_W (1 - f \circ T^{jn}) \, d\mu \le \frac{1}{2k} \mu(W)$'dir. $k$ tane $W \setminus T^{-jn}A$ kümesi birlikte $W$'nin ölçüsünün en çok yarısını tutar. Demek ki
$$ \mu\big( A \cap T^{-n}A \cap \dots \cap T^{-(k-1)n}A \big) \ge \tfrac12 \, \mu\big( B \cap T^{-n}B \cap \dots \cap T^{-(k-1)n}B \big) . $$ {#eq:fmr-chain-half}
$\mathcal{Y}'$ σ-cebiri SZ'dir, dolayısıyla sağ tarafın ortalamalarının alt limiti pozitiftir.
:::

Aile sayılamaz olabilir. $\mathcal{Y}'$ üyesi $A$'ya ve $k$'ye bağlıdır ve bütün $A$'lar için ortak bir alt sınır elde etmeyiz. Tanımın yalnızca pozitif bir alt limit istemesinin nedeni budur.

::: check chk:fmr-chains
1. $A$'nın kendisinin $\mathcal{Y}'$'de olduğunu varsayın. $f$ ve $B$ nedir ve @eq:fmr-chain-half ne söyler?
2. @ex:fmr-odometer içinde $A$, $x_0 = 1$ olan $x$'lerin kümesi olsun. Her $k \ge 2$ için @eq:fmr-positive içindeki limiti hesaplayın.
3. $B = \{ f > \frac12 \}$ alırsak ispat $k = 3$ için nerede bozulur?
:::
