---
title: "Bir sıfırın yakınında bir fonksiyon"
source: content/N15-several-complex-variables/07-weierstrass-preparation/01-wprp-opening.md
source_hash: "3b12a6de"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f$, düzlemde $0$ yakınında holomorf olsun, özdeş olarak $0$ olmasın ve $f(0) = 0$ olsun. O zaman bir $k \ge 1$ sayısı ve $u(0) \ne 0$ olan holomorf bir $u$ fonksiyonu ile $f(z) = z^k u(z)$'dir. Sıfırlar ve bölme üzerine bütün sorularda $u$'yu unutabiliriz. Her fonksiyon, $z$'nin bir kuvveti kadar iyidir.

İki değişken için aynı ifade nedir? Şunu alın:

$$ f(z, w) = e^w - 1 - w + z = z + \frac{w^2}{2} + \frac{w^3}{6} + \frac{w^4}{24} + \cdots . $$ {#eq:wprp-opening}

$f = 0$ kümesi, $w$-doğrusu üzerinde $z = 1 + w - e^w$ grafiğidir. Ona öteki taraftan bakıyoruz: verilen küçük bir $z$'ye hangi $w$'ler aittir? $|w| = 1$ çemberi üzerinde şu geçerlidir:

$$ |e^w - 1 - w| \ge \frac{1}{2} - \sum_{m \ge 3} \frac{1}{m!} = \frac12 - \left(e - \frac52\right) = 3 - e > 0.28 . $$

Demek ki $|z| < 0.28$ için $z$ sayısı orada mutlak değerce $e^w - 1 - w$'den küçüktür. Rouché teoremi gereğince $f(z, \cdot)$'nin $|w| < 1$ diskindeki sıfırlarının sayısı $f(0, \cdot)$'nin sıfırlarının sayısına eşittir ve bu sayı, mertebeleriyle birlikte, ikidir. $z \ne 0$ için iki sıfır farklıdır, çünkü $\partial f/\partial w = e^w - 1$ bu diskte yalnızca $w = 0$ için $0$'dır ve $f(z, 0) = z$'dir.

$z = 0.1$ için sıfırlar, yuvarlanmış olarak, $0.0332 \pm 0.4447i$'dir. İkisinden hiçbiri $0$ yakınında $z$'nin holomorf bir fonksiyonu değildir: $z$, @fig:wprp-zeros içindeki çemberi bir kez dolaşırsa iki sıfır yer değiştirir. Ama ikisinin toplamı ve çarpımı bu değişimi görmez. $z = 0.1$ için bunlar $0.0664$ ve $0.1989$'dur. $w_1(z)$ ve $w_2(z)$ sıfırlar ise

$$ W(z, w) = (w - w_1(z))(w - w_2(z)) = w^2 + a_1(z) \, w + a_2(z) $$ {#eq:wprp-two-roots}

polinomunun, küçük her $z$ için, diskte $f$ ile aynı sıfırları vardır. $a_1 = -(w_1 + w_2)$ ve $a_2 = w_1w_2$ katsayıları holomorfsa aradığımız polinomu bulmuş oluruz. Öyle olduklarını @sec:wprp-preparation kısmında göreceğiz ve şunları da:

$$ a_1(z) = -\frac{2}{3}z + \frac{4}{135}z^2 + \frac{8}{8505}z^3 + \cdots, \qquad a_2(z) = 2z - \frac{1}{9}z^2 + 0 \cdot z^3 + \cdots . $$ {#eq:wprp-coefficients}

Öyle fonksiyonlar vardır ki en az bir $z$ üzerinde sonsuz sayıda $w$ sıfırları vardır. $zw$ fonksiyonu $z = 0$ üzerindeki bütün $w$-doğrusunda sıfırdır. Burada suç koordinatlardadır ve sonraki kısım onları değiştirir.

::: check chk:wprp-opening
$z = 0.1$ için $z$'yi @eq:wprp-coefficients içindeki terimlerde yerine koyun ve sonucu sıfırların toplamı ve çarpımıyla karşılaştırın. Neden $a_1(0) = a_2(0) = 0$ olmak zorundadır?
:::
