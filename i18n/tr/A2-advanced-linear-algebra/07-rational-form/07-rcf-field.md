---
title: Benzerlik cisme bağlı değildir
source: content/A2-advanced-linear-algebra/07-rational-form/07-rcf-field.md
source_hash: "2d1843e7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir gerçek matris aynı zamanda bir karmaşık matristir. İki gerçek matris, bir karmaşık $S$ matrisiyle $\mathbb{C}$ üzerinde benzer olabilir. Peki gerçek bir $S$ ile $\mathbb{R}$ üzerinde de benzer midirler? Jordan biçimi buna doğrudan cevap veremez, çünkü $\mathbb{C}$ üzerinde yaşar. Değişmez çarpanlar ise hemen cevap verir.

::: theorem thm:rcf-field-independent (Benzerlik cisme bağlı değildir)
$F \subseteq K$ cisimler olsun ve $A$ ile $B$, $F$ üzerinde $n \times n$ matrisler olsun.

1. $A$'nın $K$ üzerindeki değişmez çarpanları, $F$ üzerindeki değişmez çarpanlarıdır.
2. $A$ ve $B$, $K$ üzerinde benzerse $F$ üzerinde de benzerdir.
3. $A$'nın minimal polinomu $F$ üzerinde ve $K$ üzerinde aynıdır.
:::

::: proof
1. @alg:rcf-smith yöntemini $xI - A$ üzerinde $F[x]$ içinde uygulayın. $F[x] \subseteq K[x]$ olduğu için her işlem $K[x]$ üzerinde de bir elemanter işlemdir. Sonuç, elemanları $F[x]$ içinde olan ve $K[x]$ üzerinde $xI - A$'ya denk olan, Smith biçiminde bir matristir. $K$ üzerinde @thm:rcf-smith-form içindeki teklik gereğince bu matris, $K$ üzerindeki Smith biçimidir.
2. $A$ ve $B$, $K$ üzerinde benzerse, $K$ üzerinde @thm:rcf-similarity gereğince $K$ üzerindeki değişmez çarpanları aynıdır. Madde 1 gereğince $F$ üzerindeki değişmez çarpanları da aynıdır. $F$ üzerinde @thm:rcf-similarity gereğince $F$ üzerinde benzerdirler.
3. @thm:rcf-rational-form gereğince $m_A$ son değişmez çarpandır.
:::

::: lean thm:rcf-field-independent
:::

İspat, $K$ üzerindeki matristen hiçbir zaman $F$ üzerinde bir $S$ matrisi kurmaz. Her iki cismin de aynı biçimde hesapladığı değişmezleri karşılaştırır. $F = \mathbb{R}$ ve $K = \mathbb{C}$ için doğrudan bir ispat da mümkündür: $S = S_1 + i S_2$ yazın, burada $S_1, S_2$ gerçektir, ve $S_1 + t S_2$ tersinir olacak biçimde gerçek bir $t$ bulun.

::: example ex:rcf-field-rotation (Çeyrek turluk iki dönme)
$A = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ ve $B = \begin{bmatrix} 1 & -2 \\ 1 & -1 \end{bmatrix}$ olsun. $\mathbb{C}$ üzerinde ikisinin de özdeğerleri $i$ ve $-i$'dir, bu yüzden ikisi de $\operatorname{diag}(i, -i)$'ye ve dolayısıyla birbirine benzerdir. $\mathbb{Q}$ üzerinde ikisinin de $\chi = x^2 + 1$ polinomu vardır ve özdeğerleri yoktur. $\chi$ derecesi $2$ olan ve kökü bulunmayan bir polinom olduğundan $m = \chi$ olur, yani her birinin tek değişmez çarpanı $x^2 + 1$'dir. Böylece $A$ ve $B$, $\mathbb{Q}$ üzerinde benzerdir. $B$'nin devirli vektörü $e_1$, $S = [e_1 \; Be_1] = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ matrisini verir ve $S^{-1} B S = C(x^2 + 1) = A$ olur.
:::

Dolayısıyla “$A$ ve $B$ benzer mi?” sorusunun tek bir cevabı vardır ve bu cevap, matrislerin elemanlarını içeren en küçük cisimde bulunur. Tam sayı matrisleri için bu cisim, aritmetiğin kesin olduğu $\mathbb{Q}$'dur. `examples/A2/smith` paketinin kayan noktalı sayılar üzerinde değil de $\mathbb{Q}$ üzerinde çalışmasının nedeni budur. Kısım 6.6, kayan noktanın Jordan biçimini güvenilir biçimde vermediğini göstermişti. Rasyonel kanonik biçim ise $A$'nın elemanlarından, $\mathbb{Q}$ üzerinde kesin olarak hesaplanabilir.

@thm:rcf-field-independent teoremi, Bölüm 6'dan bir olguyu da açıklar. Bir gerçek matris ile onun gerçek Jordan biçimi (@def:jor-real-form) aynı karmaşık Jordan biçimine sahip olduğu için $\mathbb{C}$ üzerinde benzerdir. Bu yüzden $\mathbb{R}$ üzerinde de benzerdir.

::: example ex:rcf-field-finite ($\mathbb{F}_2$ üzerinde bir matris)
$\mathbb{F}_2$ üzerinde $A = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}$ olsun. O zaman $\chi_A = x^2 + x + 1$ olur ve bu polinomun $\mathbb{F}_2$ içinde kökü yoktur: $0 + 0 + 1 = 1$ ve $1 + 1 + 1 = 1$. Yani $x^2 + x + 1$ indirgenemezdir, $m_A = \chi_A$ olur ve $\mathbb{F}_2$ içinde $-1 = 1$ olduğundan rasyonel kanonik biçim $C(x^2 + x + 1) = \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$ olur. $A$'nın Jordan biçimi, $x^2 + x + 1$ polinomunun iki köke sahip olduğu $\mathbb{F}_4$ cismini gerektirir. Rasyonel kanonik biçim ise $\mathbb{F}_2$ içinde kalır.
:::

Cisimle birlikte değişen şey, değişmez çarpanların çarpanlarına ayrılışıdır. Bu yüzden elemanter bölenler cisme bağlıdır (@pit:rcf-elementary-field) ve Jordan biçimi yalnızca $\chi_A$'nın parçalandığı bir cisim üzerinde vardır. Değişmez çarpanlar, yapının her cismin gördüğü kısmıdır.

::: check chk:rcf-field
1. $\mathbb{Q}$ üzerindeki iki matris, $\mathbb{C}$ üzerinde aynı Jordan biçimine sahip. $\mathbb{Q}$ üzerinde benzer midirler?
2. $\begin{bmatrix} 0 & 2 \\ 1 & 0 \end{bmatrix}$ matrisi $\mathbb{R}$ üzerinde $\operatorname{diag}(\sqrt{2}, -\sqrt{2})$ matrisine benzer mi? $\mathbb{Q}$ üzerinde, elemanları $\mathbb{Q}$ içinde olan köşegen bir matrise benzer mi?
:::
