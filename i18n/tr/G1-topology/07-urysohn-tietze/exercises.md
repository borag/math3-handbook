---
title: Alıştırmalar
source: content/G1-topology/07-urysohn-tietze/exercises.md
source_hash: "27a30cc1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ury-metric-formula {level=1}
$\mathbb{R}$ içinde $A = (-\infty, 0]$ ve $B = [2, 3]$ olsun. @sec:ury-metric kısmındaki $g(x) = d(x, A)/(d(x, A) + d(x, B))$ fonksiyonunu her aralıkta bir formül olarak yazın ve grafiğini çizin. $r = \tfrac14, \tfrac12, \tfrac34$ için $\{ g < r \}$ kümelerini bulun.
:::

::: exercise exr:ury-partition-03 {level=1}
$X = [0, 3]$ olsun ve açık örtü $U_1 = [0, 2)$ ile $U_2 = (1, 3]$ olsun. Bu örtüye bağlı bir $\varphi_1, \varphi_2$ birimin ayrışımı verin. Her $\varphi_i$, $[0, \tfrac54]$, $[\tfrac54, \tfrac74]$ ve $[\tfrac74, 3]$ aralıklarının her birinde doğrusal olsun.
:::

::: exercise exr:ury-supports {level=1}
$\mathbb{R} \to \mathbb{R}$ biçimindeki şu fonksiyonların her birinin desteğini bulun.

1. $f(x) = \max(0, 1 - |x|)$.
2. $x \ne 0$ için $f(x) = x \sin(1/x)$ ve $f(0) = 0$.
3. $x \le 0$ için $f(x) = 0$ ve $x > 0$ için $f(x) = x^2$.
:::

::: exercise exr:ury-converse-proof {level=2}
@prop:ury-converse önermesini ispatlayın. $\{ f < \tfrac12 \}$ ve $\{ f > \tfrac12 \}$ kümelerini kullanın.
:::

::: exercise exr:ury-cr-regular {level=2}
@prop:ury-hierarchy önermesinin 2. maddesini ispatlayın: tam regüler bir uzay regülerdir.
:::

::: exercise exr:ury-extend-gap {level=2}
$A = \{ 0, 1 \} \cup [2, 3]$ olsun ve $f \colon A \to [-1, 1]$ fonksiyonu $f(0) = 1$, $f(1) = -1$ ve $[2, 3]$ üzerinde $f(x) = 2x - 5$ ile verilsin. @ex:ury-line örneğindeki yöntemle sürekli bir $F \colon \mathbb{R} \to [-1, 1]$ genişlemesi verin. Ayrıca $(0, 1)$ boşluğunda doğrusal olmayan ikinci bir genişleme verin.
:::

::: exercise exr:ury-tietze-normal {level=2}
$X$, kapalı bir kümeden $[0, 1]$ aralığına giden her sürekli fonksiyonun $X$ üzerinde sürekli bir fonksiyona genişlediği bir $T_1$ uzayı olsun. $X$'in normal olduğunu gösterin. ($A \cup B$ kapalı kümesini kullanın.)
:::

::: exercise exr:ury-sorgenfrey-cr {level=2}
Sorgenfrey doğrusunun tam regüler olduğunu gösterin. Bunun için bir $[a, b)$ taban kümesi üzerinde $0$, başka yerlerde $1$ olan fonksiyonu kullanın. Bu fonksiyon neden $\mathbb{R}$ üzerinde sürekli değildir?
:::

::: exercise exr:ury-dyadic-compute {level=2 compute=true}
@alg:ury-dyadic algoritmasının programını genişliği $120$ ve yüksekliği $60$ olan ızgarada, $A = \{ x \le 5 \}$ ve $B = \{ x \ge 114 \}$ şeritleriyle kullanın.

1. Programı $3$ ve $6$ derinliğinde çalıştırın. Fonksiyonun yalnızca $x$'e bağlı olduğunu gösterin.
2. Programın $7$ derinliğinde başarısız olması gerektiğini gösterin. Her $U_{k+1}$ kümesi $U_k$'nin kapanışını içerir, bu yüzden en az bir sütun daha içerir.
3. $6$ derinliğindeki fonksiyonu, adımlarla ölçülen uzaklık için @sec:ury-metric kısmındaki metrik fonksiyon olan $(x - 5)/109$ ile karşılaştırın.
:::

::: exercise exr:ury-lean {level=2 lean=true}
Lean'de Mathlib ile, normal bir uzayın iki ayrık kapalı kümesinin ayrık açık kümeler içinde yer aldığını, Urysohn lemması `exists_continuous_zero_one_of_isClosed` ile ispatlayın. Bu lemma, birinci küme üzerinde $0$, ikinci küme üzerinde $1$ olan ve değerlerini $[0, 1]$ aralığında alan bir `f : C(X, ℝ)` fonksiyonu verir.
:::

::: lean exr:ury-lean
:::

::: exercise exr:ury-manifold-proof {level=3}
@thm:ury-manifold-embedding teoremini @sec:ury-partitions kısmındaki $F$ dönüşümüyle ispatlayın.

1. $U_i$ dışında $0$ olarak tanımlanan $\varphi_i h_i$ fonksiyonunun $X$ üzerinde sürekli olduğunu gösterin. $U_i$ ve $X \setminus \operatorname{supp} \varphi_i$ açık kümelerini ve @thm:tmap-pasting teoremini kullanın.
2. $F$'nin birebir olduğunu gösterin. $F(x) = F(y)$ ise $\varphi_i(x) > 0$ olacak şekilde bir $i$ alın.
3. @thm:tcpt-homeomorphism teoremiyle sonuçlandırın.
:::

::: exercise exr:ury-cube-proof {level=3}
@thm:ury-cube-embedding teoremini ispatlayın.

1. $[0, 1]^J$ uzayının tam regüler olduğunu gösterin ve kolay yönü çıkarın.
2. $X$ tam regüler olsun ve $e$, @sec:ury-completely-regular kısmındaki dönüşüm olsun. $e$'nin birebir olduğunu gösterin.
3. $U$, $X$'te açık olsun ve $x \in U$ olsun. $f(x) = 0$ ve $U$ dışında $f = 1$ olacak şekilde bir $f$ seçin. $e(U)$ kümesinin, $p_f(e(y)) < 1$ olan $e(y)$ noktalarının kümesini içerdiğini gösterin. Buradan $e$'nin bir gömme olduğunu çıkarın.
:::

::: exercise exr:ury-moore-cr {level=3}
Moore düzleminin tam regüler olduğunu gösterin. Eksenin bir $p = (a, 0)$ noktası ve $D$, merkezi $(a, \varepsilon)$ ve yarıçapı $\varepsilon$ olan açık disk olmak üzere $\{ p \} \cup D$ taban kümesi için $f(p) = 0$ alın. Düzlemde eksenin üstünde kalan diğer noktalarda şunu alın:
$$ f(u, v) = \min \Big( 1, \frac{(u - a)^2 + v^2}{2 \varepsilon v} \Big) $$
Eksenin diğer noktalarında $f = 1$ alın. $f$'nin sürekli olduğunu ve $f < 1$ koşulunun tam olarak $\{ p \} \cup D$ üzerinde sağlandığını gösterin. Eksenin üstündeki noktaları da ele alın.
:::

::: exercise exr:ury-urysohn-paper {level=4 source=urysohn1925}
Urysohn lemması, onun Ağustos 1924'teki ölümünden sonra 1925'te yayımlanan, bağlantılı kümelerin gücü (kardinalitesi) üzerine uzun makalesinde yer alır. Lemmayı bağlantılı bir uzayın noktalarını saymak için kullandı.

1. $X$, $x \ne y$ olan iki noktası bulunan bağlantılı normal bir uzay olsun. $X$'in en az $\mathfrak{c}$ noktası olduğunu gösterin. $\{ x \}$ ve $\{ y \}$ için bir Urysohn fonksiyonu kullanın ve bu fonksiyonun $[0, 1]$ üzerine örten olduğunu gösterin.
2. Sayılabilir bağlantılı bir regüler uzayın en çok bir noktası olduğunu çıkarın. @thm:sax-lindelof-normal teoremini kullanın.
3. Urysohn ayrıca sayılabilir bağlantılı bir Hausdorff uzayı verdi. Bu neden madde 2 ile çelişmez?
:::

::: exercise exr:ury-tietze-paper {level=4 source=tietze1915}
Tietze'nin 1915 tarihli makalesi, bir $X$ metrik uzayının kapalı bir kümesi için genişleme teoremini ispatladı. Metrik, bir formülle kısa bir ispat verir. $A$, $X$'in boş olmayan kapalı bir kümesi olsun ve $f \colon A \to [1, 2]$ sürekli olsun. $A$ üzerinde $F = f$ olsun ve $A$ dışında $F$ şöyle tanımlansın:
$$ F(x) = \inf_{a \in A} \frac{f(a)\, d(x, a)}{d(x, A)} \qquad \text{şu değerler için: } x \notin A . $$

1. $1 \le F \le 2$ olduğunu gösterin.
2. $F$'nin $X \setminus A$ açık kümesi üzerinde sürekli olduğunu gösterin.
3. $a_0 \in A$ ve $\varepsilon > 0$ olsun. $a_0$'a yakın $x$ için $|F(x) - f(a_0)| < \varepsilon$ olduğunu gösterin. İnfimumu, $a_0$'a yakın $a$ noktalarına ve ondan uzak noktalara ayırın.
:::
