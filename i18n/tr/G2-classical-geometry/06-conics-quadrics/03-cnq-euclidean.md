---
title: Öklid sınıflandırması
source: content/G2-classical-geometry/06-conics-quadrics/03-cnq-euclidean.md
source_hash: "d0686ec1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1 içindeki @ex:sym-ellipse örneğinde bir dönme, $5x^2 + 4xy + 2y^2 = 6$ denklemini $xy$ terimi olmayan bir elipse dönüştürür. Orada koniğin merkezi $0$ noktasındaydı. Şimdi doğrusal terimlere de izin veriyoruz. Düzlemin bir izometrisi, $R$ ortogonal bir matris olmak üzere $x \mapsto R x + t$ biçimindedir (@thm:ipl-affine). Bir koniğin matrisleri, $M = R$ alınarak @eq:cnq-change ile değişir.

::: theorem thm:cnq-euclidean-normal-form (Öklid normal biçimi) {lean="none: the proof needs the spectral theorem for symmetric matrices, and it is long"}
Her $q$ koniği için, sıfırdan farklı bir çarpandan sonra $q$'yu aşağıdaki koniklerden birine taşıyan bir izometri vardır. Burada $a \ge b > 0$ ve $p > 0$'dır.

| Normal biçim | Ad | Normal biçim | Ad |
| --- | --- | --- | --- |
| $x^2/a^2 + y^2/b^2 - 1$ | elips | $x^2/a^2 + y^2/b^2$ | nokta |
| $x^2/a^2 + y^2/b^2 + 1$ | sanal elips | $x^2/a^2 - y^2/b^2$ | birbirini kesen iki doğru |
| $x^2/a^2 - y^2/b^2 - 1$ | hiperbol | $x^2 - a^2$ | paralel iki doğru |
| $y^2 - 2 p x$ | parabol | $x^2 + a^2$ | sanal paralel iki doğru |
| | | $x^2$ | çift doğru |

Hiperbolde $a \ge b$ koşulu aranmaz. Nokta ve birbirini kesen doğrular için $b = 1$'dir.
:::

::: proof
Spektral teoremle (@thm:spectral-real) $R^{\mathsf T} A R = \operatorname{diag}(\lambda_1, \lambda_2)$ olan bir ortogonal $R$ matrisi vardır. Bir sütunun işaretini değiştirerek $\det R = 1$ alabiliriz. $x = R x'$ dönmesinden sonra şu elde edilir:
$$ q = \lambda_1 x_1^2 + \lambda_2 x_2^2 + 2 b_1' x_1 + 2 b_2' x_2 + c , $$
burada $x$ üzerindeki ' işaretlerini yazmıyoruz. $A \ne 0$ olduğundan $\lambda_k$ değerlerinden en az biri sıfır değildir. $\lambda_1 \ne 0$ olsun.

$\lambda_2$ de sıfır değilse $x_k \mapsto x_k - b_k' / \lambda_k$ ötelemesi iki tam kareyi de tamamlar ve $\lambda_1 x_1^2 + \lambda_2 x_2^2 + k$ verir. $k \ne 0$ ise $q$'yu $\pm 1/|k|$ ile çarpın. $\lambda_1$ ve $\lambda_2$ aynı işaretliyse elips, sanal elips ya da nokta elde ederiz. Zıt işaretliyse, eksenlerin yerini değiştirdikten sonra hiperbol ya da birbirini kesen doğrular elde ederiz. Yer değiştirme $\pi/2$ kadar bir dönmedir ve $a \ge b$ koşulunu da sağlar.

$\lambda_2 = 0$ ise $x_1$ için tam kareyi tamamlayarak $\lambda_1 x_1^2 + 2 b_2' x_2 + c'$ elde ederiz. $b_2' \ne 0$ ise $c'$ sabitini yok etmek için $x_2$'yi $c' / (2 b_2')$ kadar öteleyin. Geriye $\lambda_1 x_1^2 + 2 b_2' x_2$ kalır. $\pm\pi/2$ kadar bir dönme ve $1/\lambda_1$ çarpanı, $p = |b_2' / \lambda_1|$ olmak üzere $y^2 - 2 p x$ verir. $b_2' = 0$ ise $\lambda_1 x_1^2 + c'$ elde ederiz ve bu, son üç biçimi verir.
:::

@fig:cnq-normal-form içindeki resim bir örnek gösterir. Merkezli bir koniğin eksenleri onun esas eksenleridir, yani $A$'nın özvektörleridir (@cor:principal-axes).

::: example ex:cnq-euclidean (Bir normal biçim)
$q = 5x^2 + 4xy + 8y^2 - 18x - 36y + 9$ olsun. Burada $A$'nın satırları $(5, 2)$ ve $(2, 8)$'dir. Özdeğerleri $4$ ve $9$, birim özvektörleri $u_1 = (2, -1)/\sqrt5$ ve $u_2 = (1, 2)/\sqrt5$'tir. Merkez $A t = (9, 18)$ denklemini çözer, yani $t = (1, 2)$ ve $q(t) = -36$'dır. $x = t + s_1 u_1 + s_2 u_2$ koordinatlarında şu elde edilir:
$$ q = 4 s_1^2 + 9 s_2^2 - 36 , \qquad \text{ya da} \qquad \frac{s_1^2}{9} + \frac{s_2^2}{4} = 1 . $$
Demek ki $q$, merkezi $(1, 2)$, yarı eksenleri $3$ ve $2$, büyük ekseni $u_1$ boyunca ve dış merkezliği $\sqrt5/3$ olan bir elipstir.
:::

::: figure fig:cnq-normal-form {fig=g2-cnq-normal-form}
Öklid normal biçimi. (a) @ex:cnq-euclidean örneğindeki $5x^2 + 4xy + 8y^2 - 18x - 36y + 9 = 0$ elipsi; merkezi $(1, 2)$ ve eksenleri $u_1$ ile $u_2$ özvektörleri boyunca. (b) Bir öteleme ve bir dönmeden sonra normal biçimi $x^2/9 + y^2/4 = 1$.
:::

## Değişmezler

Bir koniğin normal biçimi tektir. Bunu ispatlamak için bir izometrinin değiştirmediği sayıları ararız.

::: proposition prop:cnq-invariants (Bir koniğin değişmezleri) {lean="none: the proof needs the Euclidean normal form, which this library has not stated yet"}
Bir izometri altında $\operatorname{tr} A$, $\det A$ ve $\det \hat A$ sayıları değişmez. $q \mapsto \lambda q$ altında bu sayılar sırasıyla $\lambda$, $\lambda^2$ ve $\lambda^3$ ile çarpılır. Özellikle:

1. $\det A \ne 0$ ise normal biçim $\lambda_1 x^2 + \lambda_2 y^2 + k$'dir. Burada $\lambda_1$, $\lambda_2$ sayıları $\lambda^2 - (\operatorname{tr} A) \lambda + \det A$ polinomunun kökleridir ve $k = \det \hat A / \det A$'dır.
2. $\det A = 0$ ve $\det \hat A \ne 0$ ise konik, $p^2 = -\det \hat A / (\operatorname{tr} A)^3$ olan bir paraboldür.
:::

::: proof
$x = R x' + t$ izometrisi için @eq:cnq-change, $A' = R^{\mathsf T} A R = R^{-1} A R$ verir. Bu matris $A$'ya benzerdir, dolayısıyla izi ve determinantı $A$'nınkilerle aynıdır. Ayrıca $\det \hat A' = (\det R)^2 \det \hat A = \det \hat A$'dır. $\lambda$ çarpanı $2 \times 2$ bir determinantı $\lambda^2$, $3 \times 3$ bir determinantı $\lambda^3$ ile çarpar.

Madde 1 için $\lambda_1 x^2 + \lambda_2 y^2 + k$ biçiminde $\operatorname{tr} A = \lambda_1 + \lambda_2$, $\det A = \lambda_1 \lambda_2$ ve $\det \hat A = \lambda_1 \lambda_2 k$'dir. Madde 2 için @thm:cnq-euclidean-normal-form ispatı $q$'yu çarpan olmadan $\lambda x^2 + 2 \beta y$ biçimine taşır. Bunun matrisinde $\operatorname{tr} A = \lambda$ ve $\det \hat A = -\lambda \beta^2$'dir. Bu, $x^2 = -2(\beta/\lambda) y$ parabolüdür, dolayısıyla $p^2 = \beta^2 / \lambda^2 = -\det \hat A / (\operatorname{tr} A)^3$'tür.
:::

Böylece değişmezler, $\det A \ne 0$ olduğunda ve parabol için normal biçimi belirler. @thm:cnq-euclidean-normal-form içindeki son üç biçim için iki doğru arasındaki $2a$ uzaklığı onu belirler. Örneğin @ex:cnq-euclidean örneğindeki elipste $\operatorname{tr} A = 13$, $\det A = 36$ ve $\det \hat A = -1296$'dır. Dolayısıyla $k = -36$'dır ve $\lambda_1$, $\lambda_2$, $\lambda^2 - 13 \lambda + 36$ polinomunun kökleri olan $4$ ve $9$'dur. $(\operatorname{tr} A)^2 / \det A$ ve $(\det \hat A)^2 / (\det A)^3$ sayıları $q \mapsto \lambda q$ altında değişmez. Birincisi $\lambda_1 / \lambda_2$ oranını, dolayısıyla merkezli bir koniğin benzerlik farkıyla şeklini belirler. $x^2/a^2 + y^2/b^2 = 1$ elipsi için ikincisi $a^2 b^2$'dir ve bu, $\pi a b$ alanını verir (@exr:cnq-invariant-shape).

::: check chk:cnq-euclidean
1. $xy - 1$ koniği için $\operatorname{tr} A$, $\det A$ ve $\det \hat A$ değerlerini bulun.
2. $xy - 1$ koniğinin Öklid normal biçimini bulun.
3. $x^2 - y$ parabolünün normal biçimindeki $p$ değerini bulun.
:::
