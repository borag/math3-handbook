---
title: Alt tabanlar ve sıralama topolojileri
source: content/G1-topology/01-spaces-and-bases/05-tsp-subbases.md
source_hash: "b0bc23cc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tabanın kesişim kuralına uyması gerekir. Bir alt tabanın buna uyması gerekmez ve yine de bir topoloji verir.

::: definition def:tsp-subbasis (Alt taban)
Bir $X$ kümesi üzerinde bir **alt taban** (subbasis), $X$'in alt kümelerinden oluşan bir $\mathcal{S}$ ailesidir. $\mathcal{S}$'nin ürettiği topoloji, $\mathcal{S}$'nin üyelerinin $k \ge 0$ için $S_1 \cap \dots \cap S_k$ biçimindeki sonlu kesişimlerinden oluşan $\mathcal{B}$ ailesinin ürettiği topolojidir. $k = 0$ için boş kesişim $X$'tir.
:::

::: lean def:tsp-subbasis
:::

::: proposition prop:tsp-subbasis-generates (Alt tabanlar topoloji üretir)
$\mathcal{S}$'nin üyelerinin sonlu kesişimlerinden oluşan $\mathcal{B}$ ailesi bir tabandır. Bu ailenin ürettiği topoloji, $X$ üzerinde $\mathcal{S}$'yi içeren en kaba topolojidir.
:::

::: proof
Taban tanımındaki özellik 1 sağlanır, çünkü $X \in \mathcal{B}$. İki sonlu kesişimin kesişimi de bir sonlu kesişimdir, bu yüzden özellik 2 $B_3 = B_1 \cap B_2$ ile sağlanır. $\mathcal{S}$'yi içeren bir topoloji, üyelerinin her sonlu kesişimini ve bunların her birleşimini de içerir. @thm:tsp-basis-criterion gereğince bu birleşimler, üretilen topolojinin açık kümeleridir.
:::

::: lean prop:tsp-subbasis-generates
:::

::: definition def:tsp-order-topology (Sıralama topolojisi)
$X$, tam sıralaması $<$ olan ve en az iki noktası bulunan bir küme olsun. $X$ üzerindeki **sıralama topolojisi** (order topology), $a, b \in X$ için $(a, \to) = \{x : x > a\}$ ve $(\leftarrow, b) = \{x : x < b\}$ açık ışınlarından oluşan alt tabanın ürettiği topolojidir.
:::

::: lean def:tsp-order-topology
:::

Sonlu kesişimlerden oluşan taban; ışınları, $X$'i ve $(a, b)$ açık aralıklarını içerir. $X$'in bir en küçük elemanı $m$ varsa $[m, b) = (\leftarrow, b)$ aralıkları açıktır. $\mathbb{R}$ üzerinde açık aralıklar bir tabandır, bu yüzden sıralama topolojisi standart topolojidir. $\mathbb{Z}$ üzerinde her $\{n\} = (n - 1, n + 1)$ açıktır, bu yüzden sıralama topolojisi ayrıktır.

::: example ex:tsp-ordered-square (Sıralı kare)
$[0, 1]^2$ karesini sözlük sıralamasıyla sıralayın: $s < s'$ ise ya da $s = s'$ ve $t < t'$ ise $(s, t) < (s', t')$ olsun. Sıralama topolojisiyle bu uzaya sıralı kare deyin. $p_1 < q_1$ ise $p$ ile $q$ arasındaki aralık, uçlarında iki yarım doğru parçası bulunan düşey doğru parçalarından oluşan bir banttır. $t < u$ ise $(s, t)$ ile $(s, u)$ arasındaki aralık, $\{s\} \times (t, u)$ düşey doğru parçasıdır (@fig:tsp-ordered-square). Bu yüzden her $s$ için $\{s\} \times (0, 1)$ kümesi açıktır ve bunlar sayılamaz sayıda, ayrık ve boş olmayan açık kümedir. Sayılabilir bir küme ailesi bunların yalnızca sayılabilir sayıdakiyle kesişebilir, bu yüzden düzlemdeki $[0, 1]^2$'nin tersine sıralı karenin sayılabilir bir tabanı yoktur.
:::

::: figure fig:tsp-ordered-square {fig=g1-tsp-ordered-square width=0.7}
Sıralı karede iki açık aralık. Solda: $p_1 < q_1$ iken $p$ ile $q$ arasındaki aralık. Sağda: $(s, t)$ ile $(s, u)$ arasındaki aralık, bir düşey doğru parçası.
:::

::: example ex:tsp-omega-one ($\omega_1$'in altındaki ordinaller)
$\omega_1$ ilk sayılamaz ordinal olsun ve sayılabilir ordinallerin $[0, \omega_1)$ kümesine sıralama topolojisini verin. Bir $\beta + 1$ ardılı yalıtılmış bir noktadır: $\{\beta + 1\} = (\beta, \beta + 2)$ açıktır. $0$ ordinali de yalıtılmış bir noktadır, çünkü $\{0\} = [0, 1)$. Bir $\lambda$ limit ordinali yalıtılmış bir nokta değildir. $\lambda$'yı içeren her açık küme, $\beta < \lambda$ olmak üzere bir $(\beta, \lambda]$ aralığı içerir, dolayısıyla sonsuz sayıda daha küçük ordinal içerir. Bu yüzden limit ordinaller $[0, \omega_1)$'in yığılma noktalarıdır. Bu uzay Bölüm 5 ve 6'da yeniden karşımıza çıkacak.
:::

::: check chk:tsp-subbases
1. $(a, \infty)$ ışınları alt taban olarak $\mathbb{R}$ üzerinde hangi topolojiyi üretir? $[a, \infty)$ ve $(-\infty, b]$ kapalı ışınları hangi topolojiyi üretir?
2. $[0, \omega_1)$ içinde limit ordinallerin kümesi kapalı mıdır?
3. $(1/2 + 1/n, 0)$ dizisi sıralı karede yakınsar mı? Yakınsarsa hangi noktaya yakınsar?
:::
