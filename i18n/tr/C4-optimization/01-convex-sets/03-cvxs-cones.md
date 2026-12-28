---
title: Koniler
source: content/C4-optimization/01-convex-sets/03-cvxs-cones.md
source_hash: "290eaae2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:cvxs-diet içindeki diyetler kümesi ölçekleme altında kapalı değildir: iyi bir diyetin yarısı yeterli olmaz. Ama bütün negatif olmayan $(x, y) \ge 0$ miktarlarının kümesi ölçekleme altında kapalıdır, bir matrisin sütunlarının bütün negatif olmayan toplamlarının kümesi de öyle. Bu tür kümeler konidir ve bölümün açılışındaki optimallik ispatını taşırlar. O ispat, kısıtların negatif olmayan bir toplamıydı.

::: definition def:cvxs-convex-cone (Dışbükey koni)
Boş olmayan bir $K \subseteq \mathbb{R}^n$ kümesi, $x \in K$ ve $t \ge 0$ iken $tx \in K$ oluyorsa bu kümeye koni denir. Dışbükey olan bir koniye **dışbükey koni** (convex cone) denir. $x_1, \dots, x_k$ noktalarının **konik bileşim**i (conic combination), bütün $\lambda_i \ge 0$ olmak üzere $\lambda_1 x_1 + \dots + \lambda_k x_k$ noktasıdır.
:::

::: lean def:cvxs-convex-cone
:::

Bir koni $0$ noktasını içerir, çünkü $0 = 0 \cdot x$. Bir $K$ konisi, ancak ve ancak $x, y \in K$ iken $x + y \in K$ oluyorsa dışbükeydir. Gerçekten, $K$ dışbükeyse $x + y = 2 (\frac12 x + \frac12 y) \in K$ olur. Tersine, $K$ toplam altında kapalıysa $(1 - t) x + t y$, $K$'nin $(1 - t) x$ ve $t y$ noktalarının toplamıdır. Yani bir dışbükey koni, noktalarının her konik bileşimini içerir. Örtüde olduğu gibi, $S$'nin noktalarının bütün konik bileşimlerinin kümesi de $S$'yi içeren en küçük dışbükey konidir. Bunu $\operatorname{cone} S$ diye yazarız.

İlk ikisi, sonlu üreteçli bir koninin yanında @fig:cvxs-cones içinde çizilmiştir.

1. Negatif olmayan ortant $\mathbb{R}^n_+ = \{ x : x \ge 0 \}$.
2. @eq:cvxs-soc içindeki ikinci mertebeden koni $\mathcal{Q}_n$.
3. Pozitif yarı tanımlı matrislerin $\mathbb{S}^n_+$ konisi: $X$ ve $Y$ pozitif yarı tanımlı ve $t \ge 0$ ise $tX$ ve $X + Y$ de öyledir.

::: figure fig:cvxs-cones {fig=c4-cvxs-cones width=0.95}
$\mathbb{R}^3$ içinde üç dışbükey koni. (a) Negatif olmayan ortant, köşesinin yakınında. (b) ve (c) panelleri 1 yüksekliğinde kesilmiştir. (b) Üst yüzü birim disk olan ikinci mertebeden koni $\mathcal{Q}_2$. (c) Üst yüzü bir kare olan, $(\pm 1, 0, 1)$ ve $(0, \pm 1, 1)$ dört vektörünün ürettiği koni. Üreteçler (b) konisinin sınırı üzerindedir, bu yüzden (c) konisi onun içinde kalır.
:::

## Sonlu üreteçli koniler

$a_1, \dots, a_k \in \mathbb{R}^m$, $m \times k$ boyutlu bir $A$ matrisinin sütunları olsun. Bunların ürettiği koni şudur:
$$ \operatorname{cone} \{ a_1, \dots, a_k \} = \{ A x : x \in \mathbb{R}^k , \ x \ge 0 \} . $$ {#eq:cvxs-finite-cone}
Örnek: $(1, 0)$, $(1, 1)$ ve $(0, 1)$ sütunları $\mathbb{R}^2_+$ birinci bölgesini üretir ve $(1, 1)$ sütununa gerek yoktur. $(1, 0)$ ve $(-1, 0)$ sütunları bütün $x$ eksenini, yani bir doğruyu üretir. Bu da bir dışbükey konidir.

Carathéodory teoreminin koni sürümü, bağımsız üreteçlerin yeterli olduğunu söyler.

::: lemma lem:cvxs-caratheodory-cone (Koniler için Carathéodory teoremi) {lean="none: Mathlib has no conic form of the Caratheodory theorem"}
$\operatorname{cone} \{ a_1, \dots, a_k \}$ konisinin her noktası, $\{ a_1, \dots, a_k \}$ kümesinin doğrusal bağımsız bir alt kümesinin konik bileşimidir. Özel olarak, üreteçlerden en çok $m$ tanesi gerekir.
:::

::: proof
Bütün $\lambda_i > 0$ olmak üzere $b = \sum_{i \in I} \lambda_i a_i$ olsun ve $I$ kümesi en küçük olacak biçimde böyle bir bileşim seçin. $a_i$, $i \in I$ vektörlerinin doğrusal bağımlı olduğunu varsayın: $\mu_i$'lerin en az biri sıfırdan farklı olmak üzere $\sum_{i \in I} \mu_i a_i = 0$. Gerekirse $\mu$ yerine $-\mu$ alın, böylece bir $\mu_i$ pozitif olsun. $t = \min \{ \lambda_i / \mu_i : \mu_i > 0 \}$ olsun. O zaman $b = \sum_{i \in I} (\lambda_i - t \mu_i) a_i$ olur, yeni ağırlıkların hiçbiri negatif değildir ve en az biri 0'dır. Onu atmak daha kısa bir bileşim verir. Bu da $I$'nın seçimine aykırıdır. Demek ki $i \in I$ için $a_i$ vektörleri doğrusal bağımsızdır. $b = 0$ ise boş küme işe yarar.
:::

İspat, ağırlıkların toplamının 1 olması koşulu olmadan @thm:cvxs-caratheodory ispatının aynısıdır. Lemma, @sec:cvxs-farkas kısmındaki Farkas lemması ispatının ihtiyaç duyduğu bir özelliği verir.

::: proposition prop:cvxs-cone-closed (Sonlu üreteçli koniler kapalıdır) {lean="none: Mathlib has no proof that a finitely generated cone is closed"}
Her $m \times k$ boyutlu $A$ matrisi için $\{ Ax : x \ge 0 \}$ konisi kapalıdır.
:::

::: proof
Önce $A$'nın sütunları doğrusal bağımsız olsun. O zaman $A^{\mathsf T} A$ tersinirdir ve her $x$ için $x = (A^{\mathsf T} A)^{-1} A^{\mathsf T} (Ax)$ olur. $x_j \ge 0$ iken $A x_j \to y$ olsun. O zaman $x_j = (A^{\mathsf T} A)^{-1} A^{\mathsf T} (A x_j)$, $x = (A^{\mathsf T} A)^{-1} A^{\mathsf T} y$ değerine yakınsar. Limit $x$, $x \ge 0$ koşulunu sağlar ve $Ax = \lim A x_j = y$ olur, yani $y$ konidedir.

Genel durumda, @lem:cvxs-caratheodory-cone gereğince koni, doğrusal bağımsız sütun kümelerinin ürettiği konilerin birleşimidir. Böyle kümeler sonlu sayıdadır, bu konilerin her biri ispatın ilk kısmı gereğince kapalıdır ve kapalı kümelerin sonlu birleşimi kapalıdır.
:::

Önerme, sonsuz sayıda vektörün ürettiği koniler için geçerli değildir. $j = 1, 2, 3, \dots$ için $(1, j)$ vektörleri, $(\frac1j, 1)$ noktalarını içeren ama onların limiti $(0, 1)$ noktasını içermeyen bir koni üretir.

## Dual koni

Bölümün açılışında $(1, 1, 0)$ çarpanları üç talebi maliyet üzerinde bir sınıra çevirdi. Koniler için aynı rolü, koninin her noktasıyla negatif olmayan iç çarpımı olan vektörler oynar.

::: definition def:cvxs-dual-cone (Dual koni)
Bir $K \subseteq \mathbb{R}^n$ kümesinin **dual koni**si (dual cone) şu kümedir:
$$ K^* = \{ y \in \mathbb{R}^n : \langle y, x \rangle \ge 0 \text{, şu noktaların her biri için: } x \in K \} . $$ {#eq:cvxs-dual-cone}
:::

::: lean def:cvxs-dual-cone
:::

Her $x$ için $\langle y, x \rangle \ge 0$ koşulunu sağlayan $y$'lerin kümesi, 0'dan geçen kapalı bir yarı uzaydır; $x = 0$ ise bütün $\mathbb{R}^n$ olur. Yani $K^*$, 0'dan geçen kapalı yarı uzayların bir kesişimidir. $K$ dışbükey olmasa bile, her $K$ kümesi için kapalı bir dışbükey konidir. $K \subseteq L$ ise $L^* \subseteq K^*$ olur: daha büyük bir küme daha çok koşul getirir. Sonlu üreteçli bir koni için üreteçleri test etmek yeterlidir:
$$ \big( \operatorname{cone} \{ a_1, \dots, a_k \} \big)^* = \{ y : \langle a_i, y \rangle \ge 0 \text{, şu değerler için: } i = 1, \dots, k \} = \{ y : A^{\mathsf T} y \ge 0 \} , $$ {#eq:cvxs-dual-finite}
çünkü $\langle y, \sum_i \lambda_i a_i \rangle = \sum_i \lambda_i \langle y, a_i \rangle$. Düzlemde, iki ışın arasındaki bir koninin duali, bu ışınlara dik olan iki ışın arasındaki konidir; @fig:cvxs-dual-cone içindeki resim bunu gösterir. Koni ne kadar dar olursa duali o kadar geniştir.

::: figure fig:cvxs-dual-cone {fig=c4-cvxs-dual-cone width=0.6}
$(2, 1)$ ve $(1, 2)$ vektörlerinin ürettiği $K$ konisi ve $(2, -1)$ ile $(-1, 2)$ vektörlerinin ürettiği dual konisi $K^*$. $K^*$'nin her kenarı, 0'daki dik açıların gösterdiği gibi, $K$'nin bir kenarına diktir. Burada $K$, $K^*$'nin içinde kalır.
:::

Bazı koniler kendi dualleridir. $K^* = K$ olan koniye **öz-dual koni** (self-dual cone) denir.

::: proposition prop:cvxs-self-dual (Üç öz-dual koni) {lean="none: the parts on the semidefinite cone and the second order cone need much work that Mathlib does not have"}
$\mathbb{R}^n_+$ ortantı, $\mathcal{Q}_n$ ikinci mertebeden konisi ve $\mathbb{S}^n_+$ konisi öz-dualdir. $\mathbb{S}^n_+$ için $\mathbb{S}^n$ uzayının iç çarpımı $\langle X, Y \rangle = \operatorname{tr}(XY) = \sum_{i,j} x_{ij} y_{ij}$ ifadesidir.
:::

::: proof
Ortant. $y \ge 0$ ve $x \ge 0$ ise $\langle y, x \rangle = \sum_i y_i x_i \ge 0$ olur, yani $\mathbb{R}^n_+ \subseteq (\mathbb{R}^n_+)^*$. $y \in (\mathbb{R}^n_+)^*$ ise her $i$ için $y_i = \langle y, e_i \rangle \ge 0$ olur.

İkinci mertebeden koni. $\lVert y \rVert \le s$ ve $\lVert x \rVert \le t$ olsun. Cauchy-Schwarz eşitsizliği gereğince şu geçerlidir:
$$ \langle (y, s), (x, t) \rangle = \langle y, x \rangle + st \ge -\lVert y \rVert \, \lVert x \rVert + st \ge 0 , $$
yani $\mathcal{Q}_n \subseteq \mathcal{Q}_n^*$. Tersine $(y, s) \in \mathcal{Q}_n^*$ olsun. $(0, 1)$ noktası $\mathcal{Q}_n$ içindedir, bu yüzden $s \ge 0$ olur ve bu $y = 0$ durumunu çözer. $y \ne 0$ ise $(-y, \lVert y \rVert)$ noktası $\mathcal{Q}_n$ içindedir ve $\langle (y, s), (-y, \lVert y \rVert) \rangle = -\lVert y \rVert^2 + s \lVert y \rVert \ge 0$ eşitsizliği $s \ge \lVert y \rVert$ verir.

Yarı tanımlı koni. Bir $v$ vektörü için $v v^{\mathsf T}$ matrisi pozitif yarı tanımlıdır ve $\operatorname{tr}(X v v^{\mathsf T}) = v^{\mathsf T} X v$ olur. $Y \in (\mathbb{S}^n_+)^*$ ise her $v$ için $v^{\mathsf T} Y v = \operatorname{tr}(v v^{\mathsf T} Y) \ge 0$ olur, yani $Y$ pozitif yarı tanımlıdır. Tersine $X, Y \in \mathbb{S}^n_+$ olsun. Spektral teoreme (@thm:spectral-real) göre $Y = \sum_i \mu_i v_i v_i^{\mathsf T}$ yazılır. Burada özdeğerler $\mu_i \ge 0$ ve özvektörler $v_i$ ortonormaldir. O zaman $\operatorname{tr}(XY) = \sum_i \mu_i v_i^{\mathsf T} X v_i \ge 0$ olur.
:::

Öz-dual olmayan koniler de vardır. $(1, 0)$ ve $(1, 1)$ vektörlerinin ürettiği koninin duali, $(0, 1)$ ve $(1, -1)$ vektörleriyle üretilir ve daha büyüktür. 0'dan geçen bir doğrunun duali, ona dik olan ve 0'dan geçen hiperdüzlemdir. Bir $V$ alt uzayının duali, onun ortogonal tümleyeni $V^\perp$'dir.

Koni kapalı ve dışbükeyse, dualinin duali koninin kendisidir. İspat için @sec:cvxs-separation kısmındaki ayırma gerekir ve orada @prop:cvxs-bidual-cone olarak verilir.

::: check chk:cvxs-cones
1. Şu kümelerden hangileri dışbükey konidir: $\{ (x, y) : y \ge |x| \}$, $\{ (x, y) : xy \ge 0 \}$, $\{ (x, y) : x \ge 0 , \ y = 0 \}$?
2. $(1, 3)$ ve $(3, 1)$ vektörlerinin ürettiği koninin dual konisini bulun.
3. $(3, 1, 3)$ vektörünü, $(1, 0, 1)$, $(0, 1, 1)$, $(1, 1, 2)$ ve $(2, 0, 1)$ vektörleri arasından doğrusal bağımsız olanların konik bileşimi olarak yazın.
:::
