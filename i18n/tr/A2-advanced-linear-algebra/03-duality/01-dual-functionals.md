---
title: Doğrusal fonksiyoneller
source: content/A2-advanced-linear-algebra/03-duality/01-dual-functionals.md
source_hash: "84a8c697"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Skalerler cismine giden bir doğrusal dönüşüm, bütün doğrusal dönüşümlerin en basitidir. Her vektörü tek bir sayıya gönderir. Bu kısım bu dönüşümleri tanımlar, başlıca örnekleri toplar ve onları düzlemde nasıl göreceğinizi gösterir.

## Fonksiyoneller ve dual uzay

$V$, bir $F$ cismi üzerinde bir vektör uzayı olsun. $F$ cismi, kendi üzerinde 1 boyutlu bir vektör uzayıdır.

::: definition def:dual-functional (Doğrusal fonksiyonel)
$V$ üzerinde bir **doğrusal fonksiyonel** (linear functional), $\varphi \colon V \to F$ biçiminde bir doğrusal dönüşümdür.
:::

::: lean def:dual-functional
:::

::: definition def:dual-space (Dual uzay)
$V$'nin **dual uzay**ı (dual space), $V$ üzerindeki doğrusal fonksiyonellerin $V^{*} = \operatorname{Hom}(V, F)$ uzayıdır.
:::

::: lean def:dual-space
:::

@def:fld-hom-space gereğince $V^{*}$ bir vektör uzayıdır: $(\varphi + \psi)(v) = \varphi(v) + \psi(v)$ ve $(c\varphi)(v) = c\,\varphi(v)$. Sıfırı, her vektörü 0'a gönderen fonksiyoneldir. Bir fonksiyonele kovektör ya da doğrusal form da denir.

::: example ex:dual-rows (F^n üzerindeki fonksiyoneller satırlardır)
$F^n$ üzerinde $a_1, \dots, a_n$ skalerlerini sabitleyin ve şunu tanımlayın:
$$ \varphi(x) = a_1 x_1 + a_2 x_2 + \dots + a_n x_n . $$ {#eq:dual-row}
Bu dönüşüm doğrusaldır, yani bir fonksiyoneldir. $F^n$ üzerindeki her fonksiyonel bu biçimdedir. $e_1, \dots, e_n$ [[standard-basis|standart taban]] olsun ve $a_j = \varphi(e_j)$ alın. O zaman $\varphi(x) = \varphi(\sum_j x_j e_j) = \sum_j a_j x_j$ olur. Yani $F^n$ üzerindeki bir fonksiyonel bir $(a_1, \dots, a_n)$ satırıdır ve $\varphi(x)$, bu satırın $x$ sütunuyla çarpımıdır. Özel olarak $x \mapsto x_j$ koordinat fonksiyonları birer fonksiyoneldir.
:::

Fonksiyonellerin satırlarla eşleşmesi, bir doğrusal denklem sistemine ikinci bir bakış sağlar. $a_1 x_1 + \dots + a_n x_n = b$ denklemi, bir $\varphi$ fonksiyoneli için $\varphi(x) = b$ demektir. $m$ denklemli bir sistem, değerleri önceden verilmiş $m$ fonksiyoneldir.

::: example ex:dual-evaluation (Bir noktada değerlendirme)
$V = F[x]$ polinomlar uzayı olsun ve $F$ içinde bir $t$ sabitleyin. $\operatorname{ev}_t(p) = p(t)$ dönüşümü bir fonksiyoneldir, çünkü $(p + q)(t) = p(t) + q(t)$ ve $(cp)(t) = c\,p(t)$. Türevi $t$ noktasında okuyan $p \mapsto p'(t)$ dönüşümü de bir fonksiyoneldir.
:::

::: example ex:dual-integral (İntegral)
$V = C[0, 1]$, $[0, 1]$ üzerindeki sürekli fonksiyonların gerçek vektör uzayı olsun. Şu integral
$$ I(f) = \int_0^1 f(x) \, dx $$
bir fonksiyoneldir, çünkü integral doğrusaldır. Sabit her sürekli $g$ için $f \mapsto \int_0^1 g(x) f(x) \, dx$ dönüşümü de öyledir. Burada $V$ sonsuz boyutludur ve fonksiyonelleri satır değildir.
:::

::: example ex:dual-trace (İz)
$F^{n \times n}$ kare matrisler uzayında [[trace|iz]] $\operatorname{tr} X = x_{11} + x_{22} + \dots + x_{nn}$ bir fonksiyoneldir. Sabit her $i, j$ çifti için $X \mapsto x_{ij}$ ve sabit her $A$ matrisi için $X \mapsto \operatorname{tr}(AX)$ de birer fonksiyoneldir.
:::

$p \mapsto p(0)^2$ ya da $n \geq 2$ iken $X \mapsto \det X$ gibi bir dönüşümün fonksiyonel olmadığına dikkat edin: bunlar doğrusal değildir. Bir fonksiyonel toplamlara ve katlara uymalıdır.

## Seviye doğruları

$\mathbb{R}^2$ üzerindeki sıfırdan farklı bir fonksiyonel, $(a, b) \neq (0, 0)$ olmak üzere $\varphi(x, y) = ax + by$ biçimindedir. Her $k$ sayısı için $\varphi = k$ kümesi bir doğrudur ve bu doğrular paraleldir. $\varphi = 0$ doğrusu çekirdektir ve $\varphi = k$ doğrusu, Bölüm 2'deki anlamda çekirdeğin bir yan kümesidir. @fig:dual-opening içindeki resim bunları $k$ tam sayıları için gösteriyor. Doğrular eşit aralıklıdır, çünkü $\varphi(v + w) = \varphi(v) + \varphi(w)$: sabit bir vektör kadar ilerlemek $\varphi$'yi sabit bir miktar artırır.

Yani düzlemdeki bir fonksiyonel paralel doğrulardan oluşan bir yığındır, bir vektör bir oktur ve $\varphi(v)$, $v$'nin kestiği doğruları işaretiyle birlikte sayar. Doğrular ne kadar sıksa fonksiyonel o kadar büyüktür. $\varphi$'yi iki katına çıkarmak doğrularının aralığını yarıya indirir.

Fonksiyonellerin toplamının da bir resmi vardır. @fig:dual-functional-sum içindeki resimde düşey doğrular $\varphi(x, y) = x$ fonksiyonelinin, yatay doğrular $\psi(x, y) = y$ fonksiyonelinin seviye doğrularıdır. $\varphi = i$ doğrusunun $\psi = j$ doğrusuyla kesiştiği nokta, $\varphi + \psi$ için $i + j$ değerini verir. Böylece $\varphi + \psi = k$ seviye doğrusu, $i + j = k$ olan bütün kesişimlerden geçer ve ızgaranın bir köşegenidir.

::: figure fig:dual-functional-sum {fig=a2-dual-functional-sum width=0.6}
$\varphi(x, y) = x$ ve $\psi(x, y) = y$ fonksiyonellerinin toplamı. $\varphi + \psi$ fonksiyonelinin seviye doğruları, ızgaranın kesişimlerinden geçen köşegenlerdir. İşaretli $\varphi + \psi = 1$ doğrusu $(0, 1)$, $(1, 0)$ ve $(2, -1)$ noktalarından geçer.
:::

## Bir fonksiyonelin çekirdeği

Sıfırdan farklı bir $\varphi$ fonksiyoneli, sıfırdan farklı bir $\varphi(v) = c$ değeri alır. O zaman her $a$ skaleri için $\varphi(a c^{-1} v) = a$ olur, yani $\varphi$, $F$ üzerine örtendir. Birinci izomorfizma teoremi (@thm:quo-first-isomorphism) gereğince $V / \ker \varphi \cong F$. Dolayısıyla sıfırdan farklı bir fonksiyonelin çekirdeğinin [[codimension|koboyutu]] 1'dir. $\mathbb{R}^3$ içinde çekirdek orijinden geçen bir düzlemdir, $\mathbb{R}^n$ içinde ise boyutu $n - 1$ olan bir alt uzaydır. @sec:dual-interpolation kısmında bu, koboyutu 1 olan bütün alt uzayların bir betimlemesine dönüştürülür.

::: pitfall pit:dual-not-vectors (Bir fonksiyonel, uzayın bir vektörü değildir)
$\mathbb{R}^n$ üzerinde $\varphi(x) = a \cdot x$ fonksiyoneli ile $a$ vektörünün elemanları aynıdır, bu yüzden ikisinin aynı olduğunu söylemek cazip gelir. Aynı değillerdir. Vektör bir oktur, fonksiyonel ise seviye kümelerinden oluşan bir yığındır. $a \mapsto (x \mapsto a \cdot x)$ eşleşmesi standart iç çarpımı kullanır ve standart iç çarpımı korumayan bir taban değişimi bu eşleşmeyi bozar. $F[x]$ ya da $\mathbb{F}_5^3$ gibi iç çarpımı olmayan bir uzayda ayrıcalıklı hiçbir eşleşme yoktur. Bölüm 8, bir iç çarpımın böyle bir eşleşme verdiğini ve yalnızca o zaman verdiğini gösterir.
:::

::: check chk:dual-functionals
1. $\mathbb{R}^3$ üzerindeki şu dönüşümlerden hangileri fonksiyoneldir: $x_1 - 2x_3$, $x_1 x_2$, $x_2 + 1$, $0$?
2. $\mathbb{R}^2$ üzerinde $\varphi$ fonksiyoneli için $\varphi(1, 0) = 3$ ve $\varphi(0, 1) = -1$ olsun. $\varphi(2, 5)$ değerini ve $\varphi$'nin çekirdeğini bulun.
3. Derecesi en çok 2 olan polinomlar üzerindeki $p \mapsto p(1) + p'(0)$ fonksiyonelini, $1, x, x^2$ tabanında bir satır olarak yazın.
:::
