---
title: "Boyut"
source: content/N13-harmonic-analysis/12-kakeya/06-hkk-dimension.md
source_hash: "11a0dbf9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemdeki bir Besicovitch kümesinin alanı $0$'dır. Bir eğri kadar küçük müdür? Bunu boyut ölçer, maksimal fonksiyon da belirler.

$E_\delta$, her yönde bir birim doğru parçası içeren bir kümenin komşuluğuysa düzlemde $|E_\delta| \ge c / \log \frac1\delta$'dır. Bu, kutu sayma boyutunun $2$ olduğunu hemen gösterir. Hausdorff boyutu daha zordur, çünkü bir örtü birçok büyüklükte küme kullanabilir. O zaman bir doğru parçası, her büyüklükteki kümelerle uzunluğunun yalnızca bir parçasında kesişir. Demek ki bir tüpün $\lambda$ payını içeren kümeler için bir sınır gerekir.

::: lemma lem:hkk-dimension (Maksimal fonksiyondan boyuta) {lean="none: new; Mathlib has Hausdorff dimension but no maximal function over tubes"}
$0 < s_0 \le n$ ve $M > 0$ olsun. Her $\varepsilon > 0$ için öyle $c_\varepsilon > 0$ ve $\delta_\varepsilon > 0$ var olsun ki bütün $E \subseteq \mathbb{R}^n$ Borel kümeleri, $0 < \delta < \delta_\varepsilon$ ve $0 < \lambda \le 1$ için
$$ |E| \ge c_\varepsilon \, \delta^{n - s_0 + \varepsilon} \, \lambda^M \, \sigma(S)^M , \qquad S = \{ e \in S^{n-1} : K_\delta 1_E(e) \ge \lambda \} , $$ {#eq:hkk-dimension}
geçerli olsun. O zaman $\mathbb{R}^n$'de her yönde bir birim doğru parçası içeren her kümenin Hausdorff boyutu en az $s_0$'dır.
:::

İspat @exr:hkk-dimension alıştırmasındadır. $B$ kümesini yuvarlarla örteriz ve yarıçapı $2^{-k}$ ile $2^{-k+1}$ arasında olan yuvarları $E_k$'de toplarız. Her yön için, $B$'deki doğru parçası bir $E_k$ ile en az $\frac{1}{2k^2}$ uzunluğunda kesişir, çünkü $\sum \frac{1}{2k^2} < 1$'dir. O zaman $k$'lerden biri, $\sigma(S_k) \ge \frac{c}{k^2}$ olan bir $S_k$ yön kümesi için iyidir. Bu $k$ için varsayım, $|E_k|$ için ve böylece onun yuvarlarının sayısı için bir alt sınır verir. $k^{-2}$ çarpanları zarar vermez, çünkü $2^{\varepsilon k}$, $k$'nin her kuvvetinden büyüktür.

::: theorem thm:hkk-davies (Davies) {lean="none: new; Mathlib has no Besicovitch sets"}
$\mathbb{R}^2$'de her yönde bir birim doğru parçası içeren her kümenin Hausdorff boyutu $2$'dir. Özel olarak bu, düzlemdeki her Besicovitch kümesi için geçerlidir.
:::

::: proof
$E$, $|E| < \infty$ olan bir Borel kümesi, $0 < \delta \le \frac12$ ve $S$, @eq:hkk-dimension içindeki gibi olsun. Markov eşitsizliği ve $f = 1_E$ için @thm:hkk-cordoba şunu verir:
$$ \lambda^2 \sigma(S) \le \int_{S^1} (K_\delta 1_E)^2 \, d\sigma \le C \log \frac1\delta \, |E| . $$ {#eq:hkk-restricted}
$\sigma(S) \ge \frac{1}{2\pi} \sigma(S)^2$ ve $\log \frac1\delta \le C_\varepsilon \delta^{-\varepsilon}$ olduğundan bu, $n = 2$, $s_0 = 2$ ve $M = 2$ ile @eq:hkk-dimension olur. Demek ki @lem:hkk-dimension gereğince boyut en az $2$'dir ve düzlemdeki her küme için en çok $2$'dir (@prop:haus-countable-stability, @thm:haus-box-compare).
:::

Son satırın ikinci yarısı, düzlemin sınırlı kümelerin sayılabilir bir birleşimi olmasını kullanır. Demek ki düzlemdeki bir Besicovitch kümesi alan bakımından küçüktür, ama boyut bakımından değildir. @eq:hkk-cordoba içindeki logaritma alanın $0$ olmasına izin verir; boyutu ise yalnızca $\frac1\delta$'nın bir kuvveti düşürürdü.

::: example ex:hkk-scales (Küçük bir alan ve tam bir boyut)
$T$'nin alanı $\frac12$ ve tabanı $1$ olsun ve yine @exr:hkk-best-ratio alıştırmasının oranlarıyla ağacı alın. Doğal ölçeği, ince bir üçgenin $\delta = 2^{-k}$ tabanıdır. Ağacın alanını $\delta^\kappa$ olarak yazın. $E_\delta$ komşuluklarının alanı bütün küçük ölçeklerde $\delta^\kappa$ olan bir kümenin kutu sayma boyutu $2 - \kappa$'dır. Demek ki $\kappa$, ağacın $\delta$ ölçeğinde boyuttan ne kadar tasarruf ettiğini ölçer.

Alan en çok $\frac{1}{k+2}$'dir, dolayısıyla $\kappa \ge \frac{\log_2(k+2)}{k}$'dir. Bu, $k = 10$ için $0.358$, $k = 100$ için $0.067$ ve $k = 1000$ için $0.010$'dur. @exr:hkk-tubes gereğince alan en az $\frac{c}{k}$'dir, dolayısıyla $\kappa \le \frac{\log_2 (k/c)}{k}$ de geçerlidir. İki sınır da $0$'a yakınsar. Alan $0$'a düşer, ama $\delta$'nın her kuvvetinden daha yavaş, ve limitte boyuttan hiç tasarruf edilmez.
:::

::: check chk:hkk-dimension
1. @lem:hkk-dimension için @eq:hkk-dimension sınırını $\lambda = 1$ için bilmek neden yetmez?
2. Lemma, $n = 2$ için $\lVert K_\delta f \rVert_2 \le C \delta^{-1/4} \lVert f \rVert_2$ sınırından hangi boyutu verir?
3. $B$ düzlemde bir Besicovitch kümesi olsun. $B \times [0, 1]$'in Hausdorff boyutu nedir? @thm:hkk-davies teoremini ve $\dim_H (B \times [0, 1]) \ge \dim_H B + 1$ olgusunu kullanın.
:::
