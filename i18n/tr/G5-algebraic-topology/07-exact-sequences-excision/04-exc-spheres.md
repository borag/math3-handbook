---
title: "Küreler"
source: content/G5-algebraic-topology/07-exact-sequences-excision/04-exc-spheres.md
source_hash: "a0c44f30"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Eksizyon teoremi, süspansiyon aracılığıyla bütün kürelerin homolojisini bir defada verir. Onunla, Bölüm 2'nin disk ve düzlem hakkındaki sonuçları bütün boyutlara genişler. $D^n$'nin sınırı üzerine bir retraksiyonu yoktur, $D^n$'den kendisine giden her dönüşümün bir sabit noktası vardır ve $m \ne n$ için $\mathbb{R}^m$, $\mathbb{R}^n$ değildir.

## Süspansiyon

Bölüm 1'deki $C X = (X \times I) / (X \times \{ 1 \})$ konisini ve $S X$ süspansiyonunu hatırlayın (@prop:htpy-cone-contractible, @prop:htpy-suspension-sphere). $X$'i, koninin $X \times \{ 0 \}$ tabanı olarak görürüz.

::: proposition prop:exc-suspension (Süspansiyon homolojiyi kaydırır) {lean="none: Mathlib has no suspension of a space"}
Boş olmayan her $X$ uzayı ve her $k$ için $\tilde{H}_{k+1}(S X) \cong \tilde{H}_k(X)$'tir.
:::

::: proof
$(C X, X)$ çifti bir iyi çifttir. $V$, $X \times [0, \frac{1}{2}]$'nin görüntüsü olsun ve $((x, s), t) \mapsto (x, (1 - t) s)$ ile onun $X$ üzerine bir deformasyon retraksiyonunu alın. Bölüm dönüşümlerinin bir bileşkesi bir bölüm dönüşümü olduğundan, $X \times I$'da $X \times \{ 1 \}$'i, sonra $X \times \{ 0 \}$'ı çökertmek, ikisini birden çökertmekle aynıdır. Demek ki $C X / X$, $[-1, 1]$ yerine $[0, 1]$ ile, $S X$'e homeomorftur. @prop:exc-good-pair-quotient gereğince $H_{k+1}(C X, X) \cong \tilde{H}_{k+1}(S X)$'tir. Koni büzülebilirdir, dolayısıyla bütün $n$ için $\tilde{H}_n(C X) = 0$'dır (@cor:shom-contractible). O zaman çiftin indirgenmiş dizisi (@prop:exc-pair-sequence) şudur:
$$ 0 \to H_{k+1}(C X, X) \xrightarrow{\partial} \tilde{H}_k(X) \to 0 , $$
dolayısıyla $\partial$ bir izomorfizmadır.
:::

::: theorem thm:exc-spheres (Kürelerin homolojisi) {lean="none: the proof needs excision, which Mathlib does not have"}
$n \ge 0$ için $k = n$ ise $\tilde{H}_k(S^n) \cong \mathbb{Z}$, $k \ne n$ ise $\tilde{H}_k(S^n) = 0$'dır.
:::

::: proof
$n$ üzerinden tümevarım. $S^0$ küresi iki noktadır, dolayısıyla $H_0(S^0) \cong \mathbb{Z}^2$'dir ve öteki gruplar $0$'dır (@thm:shom-h0, @thm:shom-point). $\tilde{H}_0(S^0)$ indirgenmiş grubu, $\mathbb{Z}^2 \to \mathbb{Z}$ genişletme dönüşümünün çekirdeğidir ve bu $\mathbb{Z}$'dir. $n \ge 1$ için @prop:htpy-suspension-sphere gereğince $S^n \cong S(S^{n-1})$'dir, dolayısıyla @prop:exc-suspension gereğince $\tilde{H}_k(S^n) \cong \tilde{H}_{k-1}(S^{n-1})$'dir.
:::

İndirgenmemiş terimlerle, $n \ge 1$ için $H_0(S^n) \cong H_n(S^n) \cong \mathbb{Z}$'dir ve öteki gruplar $0$'dır. Demek ki $m \ne n$ için $S^m$ ve $S^n$ aynı homotopi tipinde değildir (@thm:shom-homotopy-invariance). $S^n$ küresi $\Delta^n / \partial \Delta^n$ bölüm uzayıdır. $\Delta^n \to S^n$ dönüşümü $\partial \Delta^n$'yi bir $s_0$ noktasına çökertsin ve geri kalanında birebir olsun. Bu, $(S^n, s_0)$'ın bir bağıl çevrimidir ve @lem:exc-simplex-pair ve @prop:exc-good-pair-quotient gereğince sınıfı $H_n(S^n, s_0)$'ı üretir. $n \ge 1$ için bu grup $H_n(S^n)$'dir. Bölüm 8 bu üreteci, bir $S^n \to S^n$ dönüşümünün derecesini tanımlamak için kullanır.

## Sabit nokta teoremi

::: corollary cor:exc-brouwer (Brouwer sabit nokta teoremi) {lean="none: the proof needs the homology of spheres, which this library has not stated yet"}
$n \ge 1$ olsun.

1. Hiçbir $r \colon D^n \to S^{n-1}$ retraksiyonu yoktur.
2. Her $f \colon D^n \to D^n$ dönüşümünün bir sabit noktası vardır.
:::

::: proof
1. $i \colon S^{n-1} \to D^n$ içerme dönüşümü olsun ve $r i = \mathrm{id}$ olduğunu varsayın. O zaman $\tilde{H}_{n-1}(S^{n-1})$'in birim dönüşümü $r_* i_*$'dır ve bu, $\tilde{H}_{n-1}(D^n) = 0$ üzerinden çarpanlara ayrılır. Ama @thm:exc-spheres gereğince $\tilde{H}_{n-1}(S^{n-1}) \cong \mathbb{Z}$'dir, dolayısıyla bu olanaksızdır.
2. Bütün $x$ için $f(x) \ne x$ olduğunu varsayın. $r(x)$, $f(x)$'ten çıkıp $x$'ten geçen ışının diskten çıktığı nokta olsun. $r$ için @thm:fgrp-brouwer teoreminin ispatındaki formül boyuta bağlı değildir. $r \colon D^n \to S^{n-1}$'in sürekli olduğunu ve $x \in S^{n-1}$ için $r(x) = x$ olduğunu gösterir. Bu, madde 1 ile çelişir.
:::

$n = 1$ için madde 2 ara değer teoremidir, $n = 2$ için ise @thm:fgrp-brouwer teoremidir. Teorem, $D^n$'ye homeomorf olan her uzay için, örneğin bir küp ya da iç noktaları olan kompakt dışbükey bir küme için geçerlidir.

## Boyutun değişmezliği

N3, Bölüm 6, bir noktası çıkarılmış $\mathbb{R}$ bağlantılı olmadığından, $\mathbb{R}$ ile $\mathbb{R}^2$'nin homeomorf olmadığını gösterir. $\mathbb{R}^2$ ile $\mathbb{R}^3$'ü cebirsel topolojiye bırakır. Homoloji argümanı tamamlar: $\mathbb{R}^n$'nin bir noktasını çevreleyen $S^{n-1}$ küresini görür.

::: corollary cor:exc-invariance-dimension (Boyutun değişmezliği) {lean="none: the proof needs the homology of spheres, which this library has not stated yet"}
$U \subseteq \mathbb{R}^m$ ve $V \subseteq \mathbb{R}^n$ boş olmayan açık kümeler olsun. $U$ ve $V$ homeomorf ise $m = n$'dir. Özellikle $m \ne n$ için $\mathbb{R}^m$ ve $\mathbb{R}^n$ homeomorf değildir.
:::

::: proof
$m = 0$ ise $U$ bir noktadır ve bir nokta $\mathbb{R}^n$'de yalnızca $n = 0$ için açıktır. Demek ki $m, n \ge 1$ olsun ve $x \in U$ olsun. $\mathbb{R}^m \setminus \{ x \}$ açık kümesinde bulunan $\mathbb{R}^m \setminus U$ kapalı kümesinin eksizyonu $H_k(U, U \setminus x) \cong H_k(\mathbb{R}^m, \mathbb{R}^m \setminus x)$ verir. $\mathbb{R}^m$ uzayı büzülebilirdir ve $\mathbb{R}^m \setminus x$, $S^{m-1}$'in homotopi tipine sahiptir (@prop:htpy-punctured-space). Demek ki çiftin indirgenmiş homolojideki dizisi şunu verir:
$$ H_k(U, U \setminus x) \cong \tilde{H}_{k-1}(S^{m-1}) , $$ {#eq:exc-local-euclidean}
bu grup @thm:exc-spheres gereğince $k = m$ için $\mathbb{Z}$, öteki durumlarda $0$'dır. Bir $h \colon U \to V$ homeomorfizması, $(U, U \setminus x) \to (V, V \setminus h(x))$ çiftlerinin bir homeomorfizmasıdır, dolayısıyla bütün $H_k$'ler üzerinde izomorfizmalar indükler. Grup $U$ için $m$ derecesinde, $V$ için $n$ derecesinde $\mathbb{Z}$'dir, dolayısıyla $m = n$'dir.
:::

@eq:exc-local-euclidean içindeki grup yerel bir değişmezdir: yalnızca $x$'in bir komşuluğuna bağlıdır. Kısım 7.6 onu adlandırır ve manifoldlar için kullanır.

::: check chk:exc-spheres
1. Bütün $k$ için $H_k(S^1 \times \mathbb{R}^5)$'i hesaplayın.
2. $X$ büzülebilir olsun. Bütün $k$ için $\tilde{H}_k(S X)$'i hesaplayın.
3. $\{ x \in \mathbb{R}^2 : |x| < 1 \}$ açık diskinden kendisine giden her dönüşümün bir sabit noktası var mıdır?
:::
