---
title: Sol ve sağ özvektörler
source: content/C3-numerical-linear-algebra/06-eigenvalue-perturbation/02-ept-left-right.md
source_hash: "a53cf043"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde $A$ karmaşık bir $n \times n$ matristir, $x^{*}$ eşlenik devriktir ve $\lVert \cdot \rVert$ 2-normdur.

## Sol özvektörler

::: definition def:ept-left-eigenvector (Sol özvektör)
$A$ matrisinin $\lambda$ özdeğeri için **sol özvektör** (left eigenvector), $y^{*} A = \lambda y^{*}$ koşulunu sağlayan sıfırdan farklı bir $y \in \mathbb{C}^n$ vektörüdür. Aynı şey şöyle de söylenir: $A^{*} y = \bar{\lambda} y$.
:::

::: lean def:ept-left-eigenvector
:::

Bu durumda sıradan bir özvektöre sağ özvektör denir. Her özdeğerin sol özvektörleri vardır, çünkü $A^{*}$ matrisinin özdeğerleri eşlenik özdeğerlerdir.

Farklı özdeğerlere ait bir sol ve bir sağ özvektör ortogonaldir: $y^{*} A = \lambda y^{*}$ ve $A x = \mu x$ ise $\lambda y^{*} x = y^{*} A x = \mu y^{*} x$ olur. $A = V \Lambda V^{-1}$ için $V^{-1}$ matrisinin satırları, $y_i^{*} x_i = 1$ olacak biçimde sol özvektörlerdir.

Basit bir özdeğer için $y^{*} x \ne 0$ olur. Bunu görmek için birim bir sağ özvektör $x$ ve üniter bir $Q = [x, Q_2]$ alın. O zaman
$$ Q^{*} A Q = \begin{pmatrix} \lambda & w^{*} \\ 0 & B \end{pmatrix} , \qquad w^{*} = x^{*} A Q_2 , \quad B = Q_2^{*} A Q_2 . $$ {#eq:ept-block}
$\lambda$ basit olduğunda $\lambda I - B$ tersinirdir ve $(1, w^{*} (\lambda I - B)^{-1})$ blok matrisin bir sol özvektörüdür. Özgün tabana dönülünce şu elde edilir:
$$ y = x + Q_2 (\lambda I - B)^{-*} w , \qquad y^{*} x = 1 . $$ {#eq:ept-left-formula}
Tek bir Jordan bloğu olan katlı bir özdeğer için ise $y^{*} x = 0$ olur (@exr:ept-kappa-2x2).

## Basit bir özdeğerin koşul sayısı

C1, basit bir özdeğerin [[eigenvalue-condition-number|koşul sayısını]] $\kappa(\lambda) = \lVert y \rVert \lVert x \rVert / \lvert y^{*} x \rvert$ olarak tanımladı (@def:evc-eigenvalue-condition). Orada $A + tE$ matrisinin, $\lambda'(0) = y^{*} E x / y^{*} x$ olan bir $\lambda(t)$ özdeğerine sahip olduğu ispatlandı (@prop:evc-condition-first-order). Basit bir kök için pürüzsüz olan $(A + t E) x(t) = \lambda(t) x(t)$ eşitliğinin türevi şunu verir:
$$ E x + A x'(0) = \lambda'(0) x + \lambda x'(0) . $$
$y^{*}$ ile çarpmak, $x'(0)$ içeren terimleri götürür ve $y^{*} E x = \lambda'(0) \, y^{*} x$ kalır.

$\lvert \lambda'(0) \rvert \le \kappa(\lambda) \lVert E \rVert$ sınırına $E = y x^{*} / (\lVert y \rVert \lVert x \rVert)$ ile ulaşılır. En küçük değeri olan 1'e, normal bir matrisin her özdeğerinde olduğu gibi, $y$ vektörü $x$'in bir katı olduğunda ulaşılır.

Satırları $(1, c)$ ve $(0, 2)$ olan matris için 1 özdeğerinin $x = e_1$ ve $y = (1, -c)$ vektörleri vardır, dolayısıyla
$$ \kappa(1) = \sqrt{1 + c^{2}} . $$ {#eq:ept-kappa-2x2}
2 özdeğerinin koşul sayısı da aynıdır.

@fig:ept-random-perturbations içindeki (b) panelinin üst üçgensel $T$ matrisinin özdeğerlerinin koşul sayıları 15.8, 76.7, 177.8, 195.9 ve 79.8'dir. Özdeğerler en çok $0.105$ kadar kayar. Bu, birinci mertebeden $195.9 \cdot 10^{-3}$ kestiriminin yaklaşık yarısıdır.

::: figure fig:ept-random-perturbations {fig=c3-ept-random-perturbations width=0.9}
$\lVert E \rVert = 10^{-3}$ olan 100 rastgele karmaşık $E$ için $A + E$ matrisinin özdeğerleri (gri) ve $A$ matrisinin özdeğerleri (siyah). (a) $A = \operatorname{diag}(1, 2, 3, 4, 5)$: bulutların yarıçapı en çok $10^{-3}$'tür. (b) $A = T$: köşegeni aynı olan ve köşegenin üstündeki her elemanı 5 olan üst üçgensel matris. Bulutlar $\kappa(\lambda_i)$ ile büyür ve en büyük kayma $0.105$'tir.
:::

$V$ matrisinin sütunları $x_i$ birim vektörler ise $V^{-1}$ matrisinin $y_i^{*}$ satırları $\kappa(\lambda_i) = \lVert y_i \rVert \le \kappa(V)$ eşitsizliğini verir. Yani $\kappa(V)$, bütün özdeğer koşul sayılarını aynı anda sınırlar.

## Büyük bir koşul sayısı, yakında çift katlı bir özdeğer demektir

Büyük bir $\kappa(\lambda)$, $A$ matrisinin katlı bir özdeğeri olan bir matrise yakın olduğu anlamına gelir. Wilkinson şunu ispatladı [@wilkinson1972]: $\kappa(\lambda) > 1$ ise
$$ \lVert E \rVert \le \frac{\lVert A \rVert}{\sqrt{\kappa(\lambda)^{2} - 1}} $$ {#eq:ept-wilkinson}
koşulunu sağlayan ve $A + E$ matrisinin katlı bir özdeğeri olmasını sağlayan bir $E$ vardır. Büyük $c$ için @eq:ept-kappa-2x2 matrisinde sınır yaklaşık $\lVert A \rVert / c \approx 1$ olur, ama köşe elemanı $-1 / (4 c)$ yeterlidir (@exr:ept-wilkinson).

## Bir özvektörün koşulu

Başka özdeğerler yakınsa özvektör duyarlıdır. @eq:ept-block tabanında $Q^{*} E Q$ matrisini $e_{11}$, $e_{12}^{*}$, $e_{21}$ ve $E_{22}$ bloklarıyla yazın. Pertürbe edilmiş özvektör, $p(0) = 0$ olan $Q (1, p(t))$ biçimindedir. Özdeğer denkleminin ikinci blok satırı şöyledir:
$$ t e_{21} + (B + t E_{22}) p(t) = \lambda(t) p(t) . $$
$t = 0$ noktasında türev almak $(\lambda I - B) p'(0) = e_{21}$ verir, dolayısıyla
$$ \lVert p'(0) \rVert \le \frac{\lVert E \rVert}{\sigma_{\min}(B - \lambda I)} . $$ {#eq:ept-eigenvector-condition}
$x$ ile pertürbe edilmiş özvektör arasındaki açının tanjantı $\lVert p(t) \rVert$ değeridir. Hermitsel $A$ için $\sigma_{\min}(B - \lambda I)$, $\lambda$ değerinin diğer özdeğerlere uzaklığıdır. Birbirine yakın iki özdeğer her iki özvektörü de duyarlı yapar, ama onların gerdiği düzlemi duyarlı yapmaz (@sec:ept-subspaces).

`examples/C3/pspec/` içindeki `EigenCondition`, hesaplanmış bir $\mu$ özdeğerinde $\kappa(\lambda)$ değerini hesaplar.

::: algorithm alg:ept-eigencondition (Bir özdeğerin koşul sayısı)
1. $A - \mu I = P L U$ ayrışımını kısmi pivotlamayla yapın; $\varepsilon_{\mathrm{mach}} \lVert A \rVert_F$ değerinden küçük bir pivotu bu değerle değiştirin
2. $x \leftarrow$ birim bir başlangıç vektörü olsun; üç kez: $(A - \mu I) z = x$ sistemini çözün, $x \leftarrow z / \lVert z \rVert$ yapın
3. $A^{*} - \bar{\mu} I$ matrisini aynı biçimde ayrıştırın ve aynı yinelemenin üç adımıyla birim bir $y$ bulun
4. $x$ ve $y$ vektörleriyle birlikte $\kappa = 1 / \lvert y^{*} x \rvert$ değerini döndürün
:::

Testler @eq:ept-kappa-2x2 eşitliğini kontrol eder ve @sec:ept-pseudospectra içindeki Grcar matrisi için 16 ile $1.5 \cdot 10^{4}$ arasında değişen koşul sayıları bulur.

::: check chk:ept-left-right
1. Satırları $(1, c)$ ve $(0, 2)$ olan matrisin 2 özdeğeri için bir sol özvektör bulun ve koşul sayısının $\sqrt{1 + c^{2}}$ olduğunu kontrol edin.
2. Hermitsel bir matrisin her özdeğeri için neden $\kappa(\lambda) = 1$ olur?
3. Özdeğerleri 1, 1.001 ve 5 olan Hermitsel bir matriste $\lVert E \rVert = 10^{-6}$ iken 1 özdeğerinin özvektörünün birinci mertebeden açısı en çok ne kadar büyük olabilir?
:::
