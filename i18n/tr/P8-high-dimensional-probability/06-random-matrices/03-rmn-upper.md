---
title: Bir ağ üzerinde norm
source: content/P8-high-dimensional-probability/06-random-matrices/03-rmn-upper.md
source_hash: "457c7620"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $m \times n$ matrisin normu, $\langle Ax, y \rangle$ ifadesinin iki küre üzerindeki maksimumudur. Bu normu bir çarpan farkıyla bulmak için kürelerin ağları yeterlidir.

::: lemma lem:rmn-net-norm (Bir ağ üzerinde norm) {lean="none: a new tie, planned for this chapter"}
$0 < \varepsilon < \frac12$ olsun. $\mathcal N$, $S^{n-1}$'in noktalarından oluşan bir $\varepsilon$-ağı ($S^{n-1}$ için), $\mathcal M$ de $S^{m-1}$'in noktalarından oluşan bir $\varepsilon$-ağı ($S^{m-1}$ için) olsun.

1. Her gerçek $m \times n$ matris $A$ için
$$ \sup_{x \in \mathcal N, \, y \in \mathcal M} \lvert \langle Ax, y \rangle \rvert \le \lVert A \rVert \le \frac{1}{1 - 2 \varepsilon} \sup_{x \in \mathcal N, \, y \in \mathcal M} \lvert \langle Ax, y \rangle \rvert . $$ {#eq:rmn-net-norm}
2. Her gerçek simetrik $n \times n$ matris $S$ için
$$ \sup_{x \in \mathcal N} \lvert \langle Sx, x \rangle \rvert \le \lVert S \rVert \le \frac{1}{1 - 2 \varepsilon} \sup_{x \in \mathcal N} \lvert \langle Sx, x \rangle \rvert . $$ {#eq:rmn-net-symmetric}
:::

Fikir şudur: iki birim vektörden birini $\varepsilon$ kadar kaydırıp ağın bir noktasına götürmek, formu en çok $\varepsilon \lVert A \rVert$ kadar değiştirir. İspat @exr:rmn-net-norm alıştırmasında istenir. Madde 2, simetrik olmayan matrisler için yanlıştır. Düzlemin $90$ derecelik dönmesinin normu $1$'dir ve her $x$ için $\langle Sx, x \rangle = 0$ olur. @fig:rmn-net-norm, madde 2'yi çember için gösterir.

::: figure fig:rmn-net-norm {fig=p8-rmn-net-norm width=0.85}
Birim çember üzerinde $\langle Sx, x \rangle$ formu; burada $x = (\cos \varphi, \sin \varphi)$ ve $S$, satırları $(2, 0.8)$ ile $(0.8, -1)$ olan simetrik matristir. Noktalar, formun $\varepsilon = \frac14$ olan bir ağ üzerindeki değerleridir. Üstteki kesikli çizgi $\lVert S \rVert = 2.2$ düzeyinde, alttaki ise ağ üzerindeki en büyük değer olan $2.06$ düzeyindedir.
:::

::: theorem thm:rmn-upper (Rastgele bir matrisin normu) {lean="none: the sub-Gaussian norm is not in Mathlib"}
$A$, elemanları bağımsız ve ortalaması $0$ olan bir $m \times n$ matris olsun ve bütün $i$ ve $j$ için $\lVert a_{ij} \rVert_{\psi_2} \le K$ olsun. O zaman her $t \ge 0$ için
$$ \mathbb{P}\big( \lVert A \rVert \le C K ( \sqrt m + \sqrt n + t ) \big) \ge 1 - 2 e^{-t^2} . $$ {#eq:rmn-upper}
$C = 6$ sabiti yeterlidir.
:::

::: proof
$K > 0$ olduğunu varsayabiliriz. *Bir ikili.* $x$ ve $y$ birim vektörleri için $\langle Ax, y \rangle = \sum_{i,j} a_{ij} y_i x_j$ değişkeni, ağırlıkları $y_i x_j$ olan bağımsız terimlerin bir toplamıdır. Ağırlıkların karelerinin toplamı $\lvert x \rvert^2 \lvert y \rvert^2 = 1$ olur. Böylece @eq:sgv-hoeffding-weights eşitsizliği, $\mathbb{P}( \lvert \langle Ax, y \rangle \rvert \ge u ) \le 2 e^{-u^2/(4K^2)}$ sınırını $u \ge 0$ için verir.

*Bir ağın bütün ikilileri.* @prop:rmn-volume gereğince iki kürenin, $\varepsilon = \frac14$ için, en çok $9^n$ ve $9^m$ noktalı $\mathcal N$ ve $\mathcal M$ ağları vardır. $u = 2K \sqrt{(m + n) \log 9 + t^2}$ alalım. $9^{m+n}$ ikili üzerinden birleşim sınırı şunu verir:
$$ \mathbb{P}\Big( \max_{x \in \mathcal N, \, y \in \mathcal M} \lvert \langle Ax, y \rangle \rvert \ge u \Big) \le 9^{m+n} \cdot 2 e^{-u^2/(4K^2)} = 2 e^{-t^2} . $$ {#eq:rmn-union}

*Bütün ikililer.* Bu olayın dışında, @lem:rmn-net-norm gereğince $\lVert A \rVert \le 2u$ olur. $m + n \le (\sqrt m + \sqrt n)^2$ ve $\log 9 > 1$ olduğundan $2u \le 4 \sqrt{\log 9} \, K (\sqrt m + \sqrt n + t)$ olur ve $4 \sqrt{\log 9} < 6$ sağlanır.
:::

Büyüklük mertebesi doğrudur. Elemanların varyansı $1$ ise $\mathbb{E} \lvert A e_1 \rvert^2 = m$ ve $\mathbb{E} \lvert A^{\mathsf T} e_1 \rvert^2 = n$ olur. Böylece $\mathbb{E} \lVert A \rVert^2 \ge \max(m, n) \ge \frac14 (\sqrt m + \sqrt n)^2$ olur. Normun ortalaması @exr:rmn-mean-norm ve @exr:rmn-lower alıştırmalarındadır.

::: example ex:rmn-union-cost (Birleşim sınırının bedeli)
İşaretlerden oluşan $1000 \times 250$ matris için iki ağ en çok $9^{1250}$ ikili verir; bu, $1193$ basamaklı bir sayıdır. Bir ikili için @eq:sgv-signs eşitsizliği $2e^{-u^2/2}$ kuyruğunu verir. $9^{1250} \cdot 2 e^{-u^2/2}$ çarpımı, $u = 74.1$ için $1$'in üstünde, $u = 74.2$ için ise $0.01$'in altındadır. Böylece $\lVert A \rVert \le 148.4$ eşitsizliği en az $0.99$ olasılıkla sağlanır. $10^{1000}$'den fazla olay üzerinden alınan birleşimin bedeli yalnızca sabit bir çarpandır: sınır, @ex:rmn-signs içindeki değerin $3.1$ katıdır; o değer $47.4$'tür.
:::

::: pitfall pit:rmn-independence (Bağımsızlık gereklidir)
$A$'nın bütün elemanları aynı rastgele işarete, $\varepsilon_1$'e eşit olsun. Her elemanın dağılımı @ex:rmn-signs içindekiyle aynıdır. Ama $A = \varepsilon_1 e f^{\mathsf T}$ olur; burada $e = (1, \ldots, 1) \in \mathbb{R}^m$ ve $f = (1, \ldots, 1) \in \mathbb{R}^n$ alınır. Bu yüzden her durumda $\lVert A \rVert = \lvert e \rvert \lvert f \rvert = \sqrt{mn}$ olur. $m = 1000$ ve $n = 250$ için bu değer $500$'dür.
:::

$[-1, 1]$ aralığındaki bağımsız elemanlar için normun ortancasından $t$ veya daha fazla farklı olma olasılığı en çok $4e^{-t^2/16}$ olur (@cor:tcd-matrix-norm). Bu, ortancanın nerede olduğunu söylemez; @thm:rmn-upper ise onu sınırlar.

::: check chk:rmn-upper
1. İspat neden verilen $A$ için bir ağ değil de bütün matrisler için bir ağ seçer?
2. Ağlar için $\varepsilon = \frac18$ alınırsa ispat $6$ yerine hangi sabiti verir?
3. @eq:rmn-upper eşitsizliği hangi $t$ için bir şey söyler?
:::
