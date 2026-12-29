---
title: Gauss'un çarpma formülü
source: content/N23-special-functions-asymptotics-approximation/01-gamma-and-beta/04-gmfn-multiplication.md
source_hash: "28588592"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Formül

Legendre'ın ikileme formülü (@thm:gz-duplication), $\Gamma(z) \Gamma(z + \frac12)$ çarpımını $\Gamma(2z)$ ile yazar. Gauss, eşit aralıklı $m$ çarpan için formülü buldu. Bohr ve Mollerup teoremi kısa bir ispat verir: teoremin hipotezlerini sağlayan bir fonksiyon yazarız, o zaman bu fonksiyon $\Gamma$ olmak zorundadır.

::: theorem thm:gmfn-multiplication (Gauss'un çarpma formülü) {lean="none: Mathlib has only the case m = 2, as Complex.Gamma_mul_Gamma_add_half"}
$m \ge 1$ bir tam sayı olsun ve $z \in \mathbb{C}$, $mz$ sayısı $\{0, -1, -2, \dots\}$ içinde olmayacak biçimde verilsin. O zaman
$$ \prod_{k=0}^{m-1} \Gamma \Big( z + \frac km \Big) = (2\pi)^{\frac{m-1}{2}} \, m^{\frac12 - mz} \, \Gamma(mz) . $$ {#eq:gmfn-multiplication}
:::

Bu, **Gauss çarpma formülü**dür (Gauss multiplication formula). Ancak ve ancak $mz$, $\le 0$ olan bir tam sayıysa, $0 \le k < m$ olan en az bir $k$ için $z + \frac km$ sayısı da $\le 0$ olan bir tam sayıdır. Demek ki teorem, tam olarak sol taraftaki çarpanların kutuplarını dışarıda bırakır ve bunlar sağ tarafın kutuplarıdır.

İspat için bir sabit gerekir; önce onu hesaplarız.

::: lemma lem:gmfn-sine-product (Sinüslerin bir çarpımı) {lean="none: Mathlib does not have this product"}
Her $m \ge 1$ tam sayısı için $\displaystyle \prod_{k=1}^{m-1} \sin \frac{\pi k}{m} = \frac{m}{2^{m-1}}$.
:::

::: proof
$\omega = e^{2\pi i/m}$ olsun. $w^m - 1$'in kökleri, $0 \le k < m$ olmak üzere $m$ farklı $\omega^k$ sayısıdır. $w^m - 1 = \prod_{k=0}^{m-1} (w - \omega^k)$ eşitliğini $w - 1$'e böler ve $1 + w + \dots + w^{m-1} = \prod_{k=1}^{m-1} (w - \omega^k)$ elde ederiz. $w = 1$'de bu, $m = \prod_{k=1}^{m-1} (1 - \omega^k)$ der. $|1 - e^{i\theta}| = 2 |\sin \frac\theta2|$ olduğundan $k$ numaralı çarpanın modülü $2 \sin \frac{\pi k}{m} > 0$'dır.
:::

::: proof (@thm:gmfn-multiplication teoreminin ispatı)
*Fonksiyon.* $x > 0$ için şu olsun:
$$ f(x) = (2\pi)^{\frac{1-m}{2}} \, m^{x - \frac12} \prod_{k=0}^{m-1} \Gamma \Big( \frac{x + k}{m} \Big) . $$
$f = \Gamma$ olduğunu gösteririz. $x = mz$ için bu, $z > 0$ olduğunda @eq:gmfn-multiplication eşitliğidir.

*Kural.* $f(x + 1)$'de argümanlar $\frac{x + 1}{m}, \dots, \frac{x + m}{m}$'dir. $f(x)$ ile karşılaştırıldığında $\frac xm$ argümanının yerine $\frac xm + 1$ gelmiştir, öteki argümanlar aynıdır. Demek ki gamaların çarpımı $\frac xm$ ile, $m$'nin kuvveti $m$ ile çarpılır ve $f(x + 1) = x f(x)$'tir.

*Dışbükeylik.* $\ln f$ fonksiyonu bir sabitin, $x$'in doğrusal bir fonksiyonunun ve $\ln \Gamma(\frac{x + k}{m})$ fonksiyonlarının toplamıdır. Bu sonuncular @prop:gmfn-gamma-log-convex gereğince dışbükeydir, çünkü doğrusal bir fonksiyonun dışbükey bir fonksiyonu dışbükeydir. Demek ki $f$ logaritmik dışbükeydir.

*1'deki değer.* $P = \prod_{k=1}^{m} \Gamma(\frac km) = \prod_{k=1}^{m-1} \Gamma(\frac km)$ ile $f(1) = (2\pi)^{(1-m)/2} m^{1/2} P$'dir. $\frac km$ sayıları ile $1 - \frac km$ sayıları aynı kümeyi tarar. Demek ki yansıma formülü ve @lem:gmfn-sine-product şunu verir:
$$ P^2 = \prod_{k=1}^{m-1} \Gamma \Big( \frac km \Big) \Gamma \Big( 1 - \frac km \Big) = \prod_{k=1}^{m-1} \frac{\pi}{\sin (\pi k/m)} = \frac{(2\pi)^{m-1}}{m} . $$ {#eq:gmfn-multiplication-constant}
$P > 0$ olduğundan bu, $f(1) = 1$ demektir. @thm:gmfn-bohr-mollerup gereğince $(0, \infty)$ üzerinde $f = \Gamma$'dır.

*Karmaşık sayılar.* @eq:gmfn-multiplication eşitliğinin iki tarafı da $mz \notin \{0, -1, -2, \dots\}$ olan bütün $z$'lerin kümesi üzerinde holomorftur. Bu küme açık ve bağlantılıdır ve iki taraf $z > 0$ için eşittir. Özdeşlik teoremi (@thm:cif-identity) formülü bütün küme üzerinde verir.
:::

Formül $m = 1$ için bir şey söylemez, $m = 2$ için ikileme formülüdür. @eq:gmfn-multiplication eşitliğinin logaritmik türevi, [[digamma-function]] için bir formüldür:
$$ \psi(mz) = \ln m + \frac1m \sum_{k=0}^{m-1} \psi \Big( z + \frac km \Big) , \qquad mz \notin \{0, -1, -2, \dots\} . $$ {#eq:gmfn-digamma-multiplication}

::: example ex:gmfn-multiplication-check (Üç çarpanlı bir test)
$m = 3$ ve $z = 0.7$ olsun. Sol taraf $\Gamma(0.7) \, \Gamma(1.0333\ldots) \, \Gamma(1.3666\ldots) = 1.2980553 \cdot 0.9818260 \cdot 0.8895933$'tür. Sağ taraf $2\pi \cdot 3^{-1.6} \cdot \Gamma(2.1)$'dir. 30 basamaklı bir hesap iki taraf için de $1.1337550119$ verir. $m = 3$ ve $z = 1$ için formül $\Gamma(\frac43) \, \Gamma(\frac53) = 2\pi \cdot 3^{-5/2} \cdot 2 = \frac{4\pi}{9 \sqrt3}$ der. Bu, yansıma formülüyle uyuşur, çünkü $\Gamma(\frac43) \Gamma(\frac53) = \frac13 \cdot \frac23 \cdot \Gamma(\frac13) \Gamma(\frac23)$ ve $\Gamma(\frac13) \Gamma(\frac23) = \frac{2\pi}{\sqrt3}$'tür.
:::

## Rasyonel fonksiyonların sonsuz çarpımları

Wallis'in $\prod_{n \ge 1} \frac{4n^2}{4n^2 - 1} = \frac\pi2$ çarpımının çarpanları $n$'nin rasyonel fonksiyonlarıdır. Sıradaki teorem, bu türden olup mutlak yakınsayan bütün çarpımları hesaplar. $1/\Gamma$ bir tam fonksiyondur ve sıfırları $0, -1, -2, \dots$ noktalarıdır. Bu noktalarda $1/\Gamma$'yı 0 olarak okuruz.

::: theorem thm:gmfn-rational-product (Rasyonel fonksiyonların çarpımları) {lean="none: Mathlib has no statement on products of this kind"}
$a_1, \dots, a_r$ ve $b_1, \dots, b_r$, $\sum_i a_i = \sum_i b_i$ olan karmaşık sayılar olsun ve hiçbir $b_i$, $\{0, -1, -2, \dots\}$ içinde olmasın. O zaman
$$ \prod_{n=0}^{\infty} \, \prod_{i=1}^{r} \frac{n + a_i}{n + b_i} = \prod_{i=1}^{r} \frac{\Gamma(b_i)}{\Gamma(a_i)} , $$ {#eq:gmfn-rational-product}
ve $n$ üzerinden sonsuz çarpım mutlak yakınsar.
:::

::: proof
*Yakınsaklık.* $n$'nin $\prod_i (n + a_i)$ ve $\prod_i (n + b_i)$ polinomlarında $n^r$'nin katsayıları ve $n^{r-1}$'in katsayıları aynıdır. Demek ki farklarının derecesi en çok $r - 2$'dir ($r = 1$ için fark 0'dır). $n$ numaralı çarpan $1 + c_n$'dir; burada $n \ge 1$ için, $a_i$ ve $b_i$'lere bağlı bir $C$ sabitiyle, $|c_n| \le C/n^2$'dir. Çarpım mutlak yakınsar (@thm:ent-product-convergence).

*Değer.* Her $w \in \mathbb{C}$ için Gauss'un limit formülü (@eq:gz-gauss) şunu verir:
$$ \frac{1}{N! \, N^w} \prod_{n=0}^{N} (n + w) \longrightarrow \frac{1}{\Gamma(w)} \qquad (N \to \infty) . $$ {#eq:gmfn-gauss-inverse}
$w$, $0, -1, -2, \dots$ noktalarından biriyse $N \ge |w|$ için sol taraf 0'dır ve bu, sağ tarafla uyuşur. Bu kesirlerin $w = a_1, \dots, a_r$ için çarpımını alır ve $w = b_1, \dots, b_r$ için çarpımına böleriz. Paydaların limitleri 0 değildir. Faktöriyeller sadeleşir; $N^{\sum a_i} = N^{\sum b_i}$ olduğundan $N$'nin kuvvetleri de sadeleşir. Geriye @eq:gmfn-rational-product içindeki kısmi çarpım kalır ve limiti $\prod_i \Gamma(b_i)/\Gamma(a_i)$'dir.
:::

Limitin 0'dan farklı bir sayı olması için toplamlar hakkındaki hipotez gereklidir. $s = \sum_i a_i - \sum_i b_i$ ise aynı ispat, kısmi çarpımların $N^s$'ye bölününce @eq:gmfn-rational-product eşitliğinin sağ tarafına yakınsadığını gösterir.

::: example ex:gmfn-rational-products (Üç çarpım)
1. $a = (\frac14, \frac34)$ ve $b = (\frac12, \frac12)$ olsun. İki toplam da 1'dir. Yansıma formülüyle
$$ \prod_{n=0}^{\infty} \frac{(n + \frac14)(n + \frac34)}{(n + \frac12)^2} = \frac{\Gamma(\frac12)^2}{\Gamma(\frac14) \Gamma(\frac34)} = \frac{\pi}{\pi / \sin \frac\pi4} = \frac{1}{\sqrt2} . $$
2. Wallis çarpımı $\prod_{n \ge 0} \frac{(n + 1)^2}{(n + \frac12)(n + \frac32)} = \Gamma(\frac12) \Gamma(\frac32) = \frac\pi2$'dir.
3. $a = (1 + i, 1 - i)$ ve $b = (1, 1)$ olsun. O zaman $\prod_{n \ge 1} \big( 1 + \frac{1}{n^2} \big) = \frac{1}{\Gamma(1 + i) \Gamma(1 - i)}$'dir. $\Gamma(1 + i) = i \, \Gamma(i)$ olduğundan $z = i$'deki yansıma formülü $\frac{\sin \pi i}{\pi i} = \frac{\sinh \pi}{\pi} = 3.6760779$ değerini verir. Bu, sinüs çarpımıyla (@thm:ent-sine-product) uyuşur.
:::

::: check chk:gmfn-multiplication
1. $\Gamma(\frac14) \Gamma(\frac12) \Gamma(\frac34)$ değerini @eq:gmfn-multiplication-constant eşitliğinden yazın ve yansıma formülüyle kontrol edin.
2. $\prod_{n \ge 0} \frac{(n + 1)(n + 2)}{(n + \frac12)(n + \frac32)}$ bir sayıya yakınsar mı?
3. $\prod_{n \ge 0} \frac{(n - 2)(n + 5)}{(n + 1)(n + 2)}$ çarpımını iki yolla bulun.
:::
