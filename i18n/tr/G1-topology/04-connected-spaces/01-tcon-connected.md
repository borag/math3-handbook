---
title: Bağlantılı uzaylar
source: content/G1-topology/04-connected-spaces/01-tcon-connected.md
source_hash: "6d68d541"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N3, bir metrik uzayın açık kümelerle ayrışımını tanımlar (@def:mcon-separation). Tanım hiçbir uzaklık kullanmaz, bu yüzden her topolojik uzayda çalışır.

::: definition def:tcon-connected (Bağlantılı uzay)
$X$ bir topolojik uzay olsun. $X$'in bir ayrışımı, $U \cup V = X$ olan, ayrık ve boş olmayan iki açık kümeden oluşan bir $(U, V)$ ikilisidir. Hiç ayrışımı olmayan $X$ uzayına **bağlantılı** (connected) denir. $X$'in bir alt kümesi, alt uzay olarak bağlantılıysa bağlantılıdır.
:::

::: lean def:tcon-connected
:::

Metrik uzay için bu, @def:mcon-connected ile aynıdır, çünkü iki tanım da aynı açık kümeleri kullanır. @def:spq-subspace gereğince, $X$'in bir $A$ alt kümesi ancak ve ancak $X$'in, ikisi de $A$ ile kesişen, $A \subseteq U \cup V$ ve $A \cap U \cap V = \varnothing$ koşullarını sağlayan $U$ ve $V$ açık kümeleri varsa bağlantılı değildir. @fig:tcon-separation içindeki resim böyle bir ikiliyi gösterir. $U$ ve $V$ kümeleri $A$'nın dışında kesişebilir.

::: figure fig:tcon-separation {fig=g1-tcon-separation width=0.8}
Düzlemin iki parçalı bir $A$ alt kümesi ve onu ayıran $U$ ile $V$ açık kümeleri. $U$ ve $V$ kesişir ama $A$ içinde kesişmez.
:::

::: proposition prop:tcon-clopen (Hem açık hem kapalı kümelerle ve dönüşümlerle bağlantılılık)
Bir $X$ topolojik uzayı için aşağıdakiler denktir.

1. $X$ uzayı bağlantılıdır.
2. $X$'in hem açık hem kapalı olan tek alt kümeleri $\varnothing$ ve $X$'tir.
3. $X$'ten $\{ 0, 1 \}$ ayrık uzayına giden her sürekli dönüşüm sabittir.
:::

::: proof
$(U, V)$ bir ayrışım ise $U$ açıktır ve $V$'nin tümleyeni olarak kapalıdır. Tersine, $U$ hem açık hem kapalı ve $U \ne \varnothing, X$ ise $(U, X \setminus U)$ bir ayrışımdır. Demek ki 1 ile 2 denktir. Sürekli bir $g \colon X \to \{ 0, 1 \}$ dönüşümü hem açık hem kapalı olan $g^{-1}(0)$ kümesini verir. Hem açık hem kapalı bir $U$ kümesi de $U$ üzerinde $0$, $U$ dışında $1$ olan sürekli dönüşümü verir. Demek ki 2 ile 3 denktir.
:::

::: lean prop:tcon-clopen
:::

Hem açık hem kapalı olan bir kümeye açık-kapalı küme deriz. Bazı örnekler:

- Aşikâr topolojili bir uzay bağlantılıdır, çünkü tek açık kümeleri $\varnothing$ ve $X$'tir. Açık kümeleri $\varnothing$, $\{ 1 \}$ ve $\{ 0, 1 \}$ olan $\{ 0, 1 \}$ Sierpiński uzayı da bağlantılıdır, çünkü $\{ 1 \}$ kapalı değildir.
- İki ya da daha fazla noktalı bir ayrık uzay bağlantılı değildir, çünkü her nokta açık-kapalıdır.
- Sorgenfrey doğrusu bağlantılı değildir: $[0, \infty)$ kümesi $[a, b)$ biçimindeki taban kümelerinin birleşimidir ve tümleyeni $(-\infty, 0)$ da öyledir.
- Olağan topolojisiyle $\mathbb{R}$'nin bir alt kümesi ancak ve ancak bir aralıksa bağlantılıdır (@thm:mcon-intervals).

N3'teki görüntüler, birleşimler ve kapanışlar için ispatlar $\{ 0, 1 \}$'e giden dönüşümleri ve kapanışı kullanır, bu yüzden aynen aktarılır. Kullanacağımız biçim şudur.

::: theorem thm:tcon-image (Sürekli görüntüler)
$f \colon X \to Y$ sürekli ve $A \subseteq X$ bağlantılı olsun. O zaman $f(A)$ bağlantılıdır.
:::

::: proof
$g \colon f(A) \to \{ 0, 1 \}$ sürekli olsun. O zaman $g \circ f$, $A$ üzerinde süreklidir, dolayısıyla sabittir. $f(A)$'nın her noktası $f(a)$ biçiminde olduğundan $g$ de sabittir.
:::

::: lean thm:tcon-image
:::

Demek ki bağlantılılık topolojik bir özelliktir: bağlantılı bir uzaya homeomorf olan uzay bağlantılıdır. Bağlantılı bir uzayın bir bölüm uzayı, bölüm dönüşümünün görüntüsü olarak bağlantılıdır. Bölüm 3'teki çember, simit ve projektif düzlem bu nedenle bağlantılıdır.

::: theorem thm:tcon-union (Bağlantılı kümelerin birleşimleri)
1. $(A_i)_{i \in I}$, $X$'in ortak bir $p$ noktası olan bağlantılı alt kümeleri olsun. O zaman $\bigcup_i A_i$ bağlantılıdır.
2. $A_1, A_2, \dots$, $X$'in her $n$ için $A_n \cap A_{n+1} \ne \varnothing$ olan bağlantılı alt kümeleri olsun. O zaman $\bigcup_n A_n$ bağlantılıdır.
:::

::: proof
Madde 1 için $g$, $B = \bigcup_i A_i$'den $\{ 0, 1 \}$'e giden sürekli bir dönüşüm olsun. Her $A_i$ üzerinde $g(p)$ değerini alarak sabittir, dolayısıyla $B$ üzerinde de sabittir. Madde 2, @exr:tcon-union-proof alıştırmasıdır.
:::

::: lean thm:tcon-union
:::

@fig:tcon-chain içindeki resim iki maddeyi gösterir. Madde 2'de kümelerin ortak bir noktası olması gerekmez.

::: figure fig:tcon-chain {fig=g1-tcon-chain width=0.95}
(a) Ortak bir $p$ noktası olan bağlantılı kümeler. (b) Her kümenin bir sonrakiyle kesiştiği bağlantılı kümelerden oluşan bir zincir. İki durumda da birleşim bağlantılıdır.
:::

::: theorem thm:tcon-closure (Kapanışlar)
$A$, $X$'in bağlantılı bir alt kümesi olsun ve $A \subseteq B \subseteq \overline{A}$ olsun. O zaman $B$ bağlantılıdır.
:::

::: proof
$g \colon B \to \{ 0, 1 \}$ sürekli olsun ve $g$'nin $A$ üzerinde $0$ değerini aldığını, $B$ üzerinde ise sabit olmadığını varsayalım. $W = g^{-1}(1)$ kümesi $B$ içinde açıktır, dolayısıyla $X$'in bir $U$ açık kümesi için $W = B \cap U$ olur. Bir $b \in W$ noktası $\overline{A}$ içindedir, bu yüzden $b$'yi içeren $U$ açık kümesi $A$ ile kesişir. $A \cap U$ içindeki bir noktada $g$'nin değeri $1$ olur, ki bu yanlıştır. Demek ki $g$, $B$ üzerinde sabittir.
:::

::: lean thm:tcon-closure
:::

N3'teki ispat dizileri kullanmıştı. Burada açık kümeleri kullandık, çünkü topolojik uzayda diziler kapanışı bulmaya yetmeyebilir.

::: check chk:tcon-connected
1. Açık kümeleri $\varnothing$, $\{ 0 \}$, $\{ 1 \}$, $\{ 0, 1 \}$ olan $\{ 0, 1 \}$ kümesi bağlantılı mıdır? Açık kümeleri $\varnothing$, $\{ 0 \}$, $\{ 0, 1 \}$ olursa bağlantılı mıdır?
2. $X$ bağlantılı ve $f \colon X \to \mathbb{R}$ sürekli olsun. $f(X)$'in bir aralık olduğunu gösterin.
3. Sekiz rakamının iki çemberinin birleşiminin bağlantılı olduğunu gösterin.
:::
