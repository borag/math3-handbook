---
title: Tennenbaum teoremi
source: content/F5-computability/09-incompleteness-theorems/07-ginc-tennenbaum.md
source_hash: "f535803f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathsf{PA}$'nın sayılabilir standart olmayan modelleri vardır (@thm:pa-nonstandard-exists) ve her birinin evreni $\mathbb{N}$ olan bir kopyası bulunur. F2, bunların hiçbirinin hesaplanamayacağını belirtmişti (@thm:pa-tennenbaum). Bu sonuca **Tennenbaum teoremi** (Tennenbaum's theorem) denir ve bu kısım teoremi toplama için ispatlar. İspat, standart olmayan tek bir elemana kodlanmış ayrılamaz bir ikilidir.

$p_x$, $p_0 = 2$ olmak üzere $x$. asal olsun. Grafiği tanımlanabilirdir ve $\mathsf{PA}$ asallarla ilgili olarak aşağıda kullanılan olguları ispatlar: kalanlı bölme (@prop:pa-division) ve bir asalın bir çarpımı bölüyorsa bir çarpanı da böldüğünü söyleyen Öklid lemması. $\varphi(x)$, parametreli olabilen bir formül olsun. $N$ üzerinden tümevarımla $\mathsf{PA}$, her $x$ için $p_x \mid a \leftrightarrow (x < N \wedge \varphi(x))$ özelliğini sağlayan bir $a$ bulunduğunu ispatlar. $N = 0$ için $a = 1$ alın. Tümevarım adımında, $\varphi(N)$ sağlanmıyorsa $a$'yı tutun, sağlanıyorsa $a \cdot p_N$ alın: Öklid lemması gereğince ancak ve ancak $p_x \mid a$ ya da $x = N$ ise $p_x \mid a \cdot p_N$ olur.

::: theorem thm:ginc-tennenbaum (Tennenbaum teoremi) {lean="none: the proof needs the coding of finite sets inside a nonstandard model, and it is long"}
$\mathfrak{M}$, evreni $\mathbb{N}$ olan ve $\mathsf{PA}$'nın standart olmayan bir modeli olsun. O zaman $+^{\mathfrak{M}}$ toplaması hesaplanabilir değildir.
:::

::: proof
$A$ ve $B$, @thm:cenum-inseparable içindeki özyinelemeli ayrılamaz kümeler olsun. Bunlar, $\theta_A$ ve $\theta_B$ sınırlı olmak üzere $\exists w \, \theta_A(x, w)$ ve $\exists w \, \theta_B(x, w)$ ile tanımlansın. $\delta(y)$, şu sınırlı formül olsun:
$$ \forall x < y \; \neg \bigl( \exists w < y \; \theta_A(x, w) \wedge \exists w < y \; \theta_B(x, w) \bigr) . $$
Her $n$ için $\delta(\bar{n})$ cümlesi doğrudur, çünkü $A \cap B = \emptyset$. Dolayısıyla @prop:pa-delta-zero-absolute gereğince $\mathfrak{M} \models \delta(\bar{n})$ olur. Taşma ile (@thm:pa-overspill) standart olmayan bir $N$ için $\mathfrak{M} \models \delta(N)$ olur. $p_x \mid a \leftrightarrow (x < N \wedge \exists w < N \, \theta_A(x, w))$ koşulunu her $x$ için sağlayan bir $a \in \mathfrak{M}$ alın ve $C = \{ n : \mathfrak{M} \models p_{\bar{n}} \mid a \}$ olsun.

$C$, $A$'yı $B$'den ayırır. $n \in A$ olsun ve tanık $w$ olsun. O zaman $\mathfrak{M} \models \theta_A(\bar{n}, \bar{w})$ olur. $N$ standart olmadığı için $\bar{n}, \bar{w} < N$ olur, dolayısıyla $n \in C$ olur. Şimdi $n \in B$ olsun. Aynı biçimde $\mathfrak{M} \models \exists w < N \, \theta_B(\bar{n}, w)$ olur. Bu yüzden $\delta(N)$, $\exists w < N \, \theta_A(\bar{n}, w)$ ifadesini yasaklar ve $n \notin C$ olur. Demek ki $C$ karar verilebilir değildir.

Şimdi $+^{\mathfrak{M}}$ toplamasının hesaplanabilir olduğunu varsayalım. Sayı terimleri hesaplanabilirdir: $\bar{n}^{\mathfrak{M}}$, sabit $\bar{1}^{\mathfrak{M}}$ sayısının $n$ kopyasının toplamıdır. $\mathfrak{M}$ içindeki bölme ile $a = q \cdot \bar{p}_n + r$ ve $r < \bar{p}_n$ olur. @prop:pa-numerals gereğince $r$, $\bar{0}, \dots, \overline{p_n - 1}$ sayılarından biridir. Burada $q \cdot \bar{p}_n$, $q$'nun $p_n$ kopyasının toplamıdır. Dolayısıyla $+^{\mathfrak{M}}$ ile hesaplanan $a = q + \dots + q + \bar{j}$ eşitliğini sağlayan $q \in \mathbb{N}$ ve $j < p_n$ için yapılan arama durur ve ancak ve ancak $j = 0$ ise $n \in C$ olur. Bu, $C$'ye karar verir ve bir çelişkidir.
:::

@fig:ginc-tennenbaum ispatı çizer. Tennenbaum, $\cdot^{\mathfrak{M}}$ çarpmasının da hesaplanabilir olmadığını ispatlamıştır (@thm:pa-tennenbaum) [@tennenbaum1959]. İkinci bir $b$ elemanı, $p_x \nmid a$ olan $x < N$ değerlerini kodlar. Her $n$ için $a$ ile $b$'den tek biri $\bar{p}_n \cdot c$ biçiminde bir çarpımdır ve $\cdot^{\mathfrak{M}}$ ile yapılan bir arama hangisinin olduğunu bulur. Ek iş, $\bar{p}_n$ sayı terimlerine $+$ kullanmadan ulaşmaktır [@kaye1991].

::: figure fig:ginc-tennenbaum {fig=f5-ginc-tennenbaum width=1.0}
Standart olmayan bir model: önce standart sayılar, sonra standart olmayan sayıların blokları. Taşma, altında $A$ ve $B$'nin ayrık kaldığı standart olmayan bir $N$ verir ve tek bir $a$ elemanı, $N$'nin altında $A$'yı kendisini bölen asallarla kodlar. $p_n \mid a$ olan standart $n$ sayıları, $A$'yı kapsayan ve $B$ ile kesişmeyen bir $C$ kümesi oluşturur.
:::

Standart olmayan bir modelin sıralaması ise ayrı bir konudur. Sıra tipi, $\mathbb{N}$ ve onu izleyen $\mathbb{Q}$ tane $\mathbb{Z}$ kopyasıdır (@thm:pa-order-type) ve bir program bu tipte bir sıralamayı hesaplayabilir. Demek ki bir modelin sıralaması hesaplanabilir olabilir ama toplaması hiçbir zaman hesaplanabilir olamaz. İzomorfizma farkıyla, bir programın hesaplayabileceği tek $\mathsf{PA}$ modeli standart modeldir.

::: check chk:ginc-tennenbaum
1. İspat, $N$'nin standart olmadığını nerede kullanır?
2. $+^{\mathfrak{M}}$ hesaplanabilir olduğunda $\bar{n}^{\mathfrak{M}}$ neden $n$'den hesaplanabilir?
3. $+^{\mathfrak{M}}$ hesaplanabilir olduğunda ardıl fonksiyonu $S^{\mathfrak{M}}$ de hesaplanabilir mi?
:::
