---
title: "Noether halkaları"
source: content/A7-commutative-algebra/03-noetherian-artinian/02-nart-noetherian.md
source_hash: "294a201f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hilbert taban teoremi (A4, @thm:noeth-hilbert-basis), cebirin ve geometrinin çoğu halkasını Noether halkası yapar. Sıradaki önerme, eski Noether halkalarından yenilerini kurmanın yollarını bir araya toplar.

::: proposition prop:nart-stability (Eskilerinden yeni Noether halkaları)
$A$ bir Noether halkası olsun.

1. Her $I$ ideali için $A/I$ halkası Noether halkasıdır.
2. Her $S$ çarpımsal kümesi için $S^{-1}A$ halkası Noether halkasıdır.
3. Sonlu üreteçli her $B = A[b_1, \dots, b_n]$ $A$-cebiri Noether halkasıdır.
4. $A'$ da Noether halkası ise $A \times A'$ de öyledir.
:::

::: proof
1\. madde A4, @prop:noeth-quotient önermesidir, 2. madde ise @prop:lclz-noetherian önermesidir. 3. madde için, $x_i \mapsto b_i$ olan $A[x_1, \dots, x_n] \to B$ dönüşümü örtendir. Polinom halkası A4, @cor:noeth-polynomials gereğince Noether halkasıdır, dolayısıyla 1. madde gereğince $B$ de Noether halkasıdır. 4. madde için, $A \times A'$'nün her ideali $I \times I'$ biçimindedir, çünkü ideal, $(a, a')$ elemanlarının her biriyle birlikte $(1, 0)(a, a') = (a, 0)$ elemanını da içerir. Artan bir $I_n \times I'_n$ zinciri, $I_n$ ve $I'_n$ zincirlerinin her ikisi de durduğunda durur.
:::

::: lean prop:nart-stability
:::

Demek ki $\mathbb{Z}[i]$, $k[x, y]/(xy)$, $\mathbb{Z}[\tfrac12]$ ve $\mathbb{Z}[x]_{(2, x)}$ Noether halkalarıdır. Bir Noether halkasının bir alt halkası Noether halkası olmayabilir (A4, @pit:noeth-subring).

## Noether tümevarımı

Zincir koşulunun maksimal biçimi, bütün idealler hakkındaki iddiaları bir kerede ispatlamanın bir yolunu verir.

::: definition def:nart-noetherian-induction (Noether tümevarımı)
$A$ bir halka ve $P$, $A$'nın ideallerinin bir özelliği olsun. $P$'yi her ideal için **Noether tümevarımı** (Noetherian induction) ile ispatlamak, bir tek adımı ispatlamaktır: $P$, $I$'yı kesin olarak içeren her ideal için geçerliyse $I$ için de geçerlidir.
:::

::: lean def:nart-noetherian-induction
:::

Bu adım, hiçbir şeyin $I$'yı kesin olarak içermediği $I = A$ durumunu kapsar, dolayısıyla $P(A)$ doğrudan ispatlanmalıdır. Bu, $\mathbb{N}$ üzerindeki güçlü tümevarımın benzeridir ve en büyük idealden aşağıya doğru yürütülür. Adım çoğu kez has idealler için ifade edilir ve $P(A)$ elle kontrol edilir.

::: proposition prop:nart-noetherian-induction (Noether tümevarımı işe yarar)
$A$ bir Noether halkası olsun. @def:nart-noetherian-induction içindeki adım $P$ için geçerliyse $P$, $A$'nın her ideali için geçerlidir.
:::

::: proof
$P$'yi sağlamayan ideallerin $\Sigma$ kümesinin boş olmadığını varsayalım. $A$ Noether halkası olduğundan $\Sigma$'nın bir $I$ maksimal elemanı vardır. $I$'yı kesin olarak içeren her ideal $\Sigma$'nın dışındadır, dolayısıyla $P$'yi sağlar. Adım gereğince $I$ da $P$'yi sağlar; bu bir çelişkidir.
:::

::: lean prop:nart-noetherian-induction
:::

Aynı argüman, minimal elemanlarla, bir Noether uzayının kapalı kümeleri için de işe yarar. @thm:prsp-components ispatının varlık kısmı buydu. @exr:nart-product-primes başka bir kullanım verir: bir Noether halkasında her has ideal, kendisini içeren asalların bir çarpımını içerir.

## Radikaller ve kuvvetleri

Genel bir halkada $I$'nın radikali $I$'dan uzak olabilir. Bir Noether halkasında radikalin belirli bir kuvveti $I$'nın içine düşer.

::: proposition prop:nart-radical-power (Radikalin bir kuvveti)
$A$ bir Noether halkası ve $I$ bir ideal olsun. O zaman bir $N \ge 1$ için $\operatorname{rad}(I)^N \subseteq I$ olur. Özel olarak $\operatorname{nil}(A)$ nilradikali nilpotenttir.
:::

::: lean prop:nart-radical-power
:::

İspat @exr:nart-radical-power alıştırmasıdır. $\operatorname{rad}(I)$ idealinin sonlu sayıda üreteci vardır, her birinin $I$ içinde bir kuvveti vardır ve idealin yüksek bir kuvveti, içinde bir üretecin çok kez geçtiği çarpımların toplamlarından oluşur. $I = 0$ durumu ikinci iddiayı verir, çünkü $\operatorname{rad}(0) = \operatorname{nil}(A)$ olur.

::: example ex:nart-staircase (Düzlemde bir merdiven)
$k[x, y]$ içinde $I = (x^2, xy, y^3)$ olsun. $x^2$ ve $y^3$, $I$ içinde olduğundan $\operatorname{rad}(I) = (x, y)$ olur. Derecesi $3$ olan dört tek terimli $x^3$, $x^2 y$, $x y^2$, $y^3$, $I$ içindedir, dolayısıyla $(x, y)^3 \subseteq I$ olur. Ama $y^2 \notin I$, dolayısıyla $(x, y)^2 \not\subseteq I$ olur ve en küçük $N$, $3$'tür. @fig:nart-staircase, $I$'nın tek terimlilerini ve onun dışındaki dört tek terimliyi, yani $1, x, y, y^2$'yi çizer.
:::

::: figure fig:nart-staircase {fig=a7-nart-staircase width=0.6}
$x^a y^b$ tek terimlisi $(a, b)$ noktasında durur. İçi boş noktalar $I = (x^2, xy, y^3)$ içindedir, çember içine alınmış noktalar ise onun üreteçleridir. Dört dolu nokta, $I$'nın dışındaki tek terimlilerdir. Derece $3$'ün kesikli doğrusu bütünüyle içi boş kısımda yer alır.
:::

Noether koşulu gereklidir. $A = k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$ içinde her $x_i$ nilpotenttir ve $\operatorname{nil}(A) = (x_1, x_2, \dots)$ olur, çünkü bu ideale göre bölüm halkası $k$'dir. Yine de her $n$ için $x_1 x_2 \cdots x_n \neq 0$ elemanı $\operatorname{nil}(A)^n$ içindedir. Demek ki nilradikal nilpotent değildir.

::: check chk:nart-noetherian
1. $\mathbb{Z}[\sqrt{2}, \tfrac13]$'ün Noether halkası olduğunu gösterin.
2. $\mathbb{Z}$ içinde $I = (72)$ için $\operatorname{rad}(I)^N \subseteq I$ olan en küçük $N$'yi bulun.
3. $x_1 x_2 \cdots x_n$, $k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$ içinde neden $0$ değildir?
:::
