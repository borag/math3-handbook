---
title: "Eksik çözüm"
source: content/T2-algebraic-number-theory/03-ideal-factorization/01-idfn-opening.md
source_hash: "8eb83f1d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:nfld-opening kısmında
$$ y^2 + 26 = x^3 $$ {#eq:idfn-26}
denkleminin $(3, \pm 1)$ ve $(35, \pm 207)$ çözümleri vardı. Oradaki ispat $\mathbb{Z}[\sqrt{-26}]$ içinde tek türlü çarpanlamayı varsaydı ve yalnızca ikinci çifti buldu. $(3, 1)$ çözümü @eq:nfld-27 içindeki iki ayrılışa aittir:
$$ 3 \cdot 3 \cdot 3 = 27 = \beta\beta', \qquad \beta = 1 + \sqrt{-26}, \quad \beta' = 1 - \sqrt{-26} , $$
burada bütün çarpanlar indirgenemezdir (@ex:nfld-27).

## Sayı olmayan bir ortak bölen

$3$ ve $\beta$ sayıları indirgenemezdir ve hiçbiri ötekini bölmez. Demek ki $\mathbb{Z}[\sqrt{-26}]$ içindeki ortak bölenleri $1$ ve $-1$'dir. Yine de ortak bir şeyleri varmış gibi davranırlar, çünkü $\beta\beta'$'nün $3$ böleni ne $\beta$'yı ne de $\beta'$'nü böler.

$\mathbb{Z}$ içinde $a$ ile $b$'nin en büyük ortak böleni, bütün $ra + sb$'lerin idealini üretir. Bu yüzden eksik sayının yerine idealin kendisini alıyoruz:
$$ \mathfrak{q} = (3, \beta), \qquad \mathfrak{q}' = (3, \beta') . $$
Üreteçlerin çarpımları iki idealin çarpımını üretir. $\beta + \beta' = 2$ ve $\beta\beta' = 27$'yi, dolayısıyla $\beta^2 = 2\beta - 27$'yi kullanıyoruz.

- $\mathfrak{q}^2 = (9, 3\beta, \beta^2) = (9, 3\beta, 2\beta) = (9, \beta)$, çünkü $27$, $9$'un bir katıdır.
- $\mathfrak{q}^3 = (3, \beta)(9, \beta)$, $3\beta$'yı ve $\beta^2 + 27 = 2\beta$'yı, dolayısıyla $\beta$'yı içerir. Bütün $27, 3\beta, 9\beta, \beta^2$ üreteçleri $\beta$'nın katlarıdır. Demek ki $\mathfrak{q}^3 = (\beta)$ olur.
- $\mathfrak{q}\mathfrak{q}' = (9, 3\beta, 3\beta', 27) = 3(3, \beta, \beta', 9)$. Sondaki ideal $3$'ü ve $\beta + \beta' = 2$'yi, dolayısıyla $1$'i içerir. Demek ki $\mathfrak{q}\mathfrak{q}' = (3)$ olur.

Aynı biçimde $\mathfrak{q}'^3 = (\beta')$ olur. Şimdi her iki ayrılışın da kaynağı aynıdır:
$$ (3)(3)(3) = (\mathfrak{q}\mathfrak{q}')^3 = \mathfrak{q}^3\mathfrak{q}'^3 = (\beta)(\beta') . $$ {#eq:idfn-27}
@fig:idfn-opening iki gruplamayı gösterir. $\mathfrak{q}$ idealinin üreteci yoktur. Bir üreteç $3$'ü ve $\beta$'yı bölerdi, dolayısıyla $\pm 1$ olurdu. O zaman $\mathfrak{q}$ ve $\mathfrak{q}^3 = (\beta)$ halkanın tamamı olurdu, ama $\beta$ bir birim değildir.

## Yanlış adım

Eski ispat şöyle diyordu: $y + \sqrt{-26}$ ve $y - \sqrt{-26}$ çarpanlarının ortak böleni yoktur ve çarpımları bir küptür, dolayısıyla her biri bir küptür. Bunun idealler için doğru olduğunu göreceğiz. $(y + \sqrt{-26})$ ve $(y - \sqrt{-26})$ ideallerinin ortak çarpanı yoksa, bir $\mathfrak{a}$ ideali için şu geçerlidir:
$$ (y + \sqrt{-26}) = \mathfrak{a}^3 $$ {#eq:idfn-cube}
İspat bir adım daha gerektirir: “$\mathfrak{a}^3$'ün bir üreteci vardır” sözünden “$\mathfrak{a}$'nın bir üreteci vardır” sözüne. $y = 1$ için bu adım yanlıştır, çünkü $\mathfrak{a} = \mathfrak{q}$'dur.

## Yanlış bir nedenle doğru bir cevap

$y^2 + 5 = x^3$ denklemini alın. $\mathbb{Z}[\sqrt{-5}]$ içindeki aynı ispat $y + \sqrt{-5} = (a + b\sqrt{-5})^3$ koyar. $\sqrt{-5}$'in katsayıları $b(3a^2 - 5b^2) = 1$ verir. Demek ki $b = \pm 1$ ve $3a^2 = 5 \pm 1$ olur; bunu hiçbir $a$ tam sayısı sağlamaz. İspat hiç çözüm olmadığını söyler ve bir arama da hiç çözüm bulmaz. Ama ispatın nedeni yanlıştır, çünkü $\mathbb{Z}[\sqrt{-5}]$ içinde de tek türlü çarpanlama yoktur. T1 orada $6$'nın iki ayrılışını buldu (T1, @exr:sqs-sqrt-minus-5) ve idealler bunları da açıklar.

::: example ex:idfn-six (6'nın iki ayrılışı)
$\alpha = 1 + \sqrt{-5}$ ve $\alpha' = 1 - \sqrt{-5}$ olsun, dolayısıyla $6 = 2 \cdot 3 = \alpha\alpha'$ olur. Şunları koyun:
$$ \mathfrak{p}_2 = (2, \alpha), \qquad \mathfrak{p}_3 = (3, \alpha), \qquad \mathfrak{p}_3' = (3, \alpha') . $$
O zaman $\mathfrak{p}_2\mathfrak{p}_3 = (6, 2\alpha, 3\alpha, \alpha^2)$ olur. Bütün üreteçler $\alpha$'nın katlarıdır ve $3\alpha - 2\alpha = \alpha$'dır. Demek ki $\mathfrak{p}_2\mathfrak{p}_3 = (\alpha)$ olur. $\alpha' = 2 - \alpha$ olduğundan $\mathfrak{p}_2$'nin eşleniği $(2, \alpha') = \mathfrak{p}_2$'dir. Demek ki $\mathfrak{p}_2\mathfrak{p}_3' = (\alpha')$ olur. A7, @prop:dede-quadratic-primes gereğince $\mathfrak{p}_2^2 = (2)$ ve $\mathfrak{p}_3\mathfrak{p}_3' = (3)$'tür. $6$'nın her iki ayrılışı da $\mathfrak{p}_2\,\mathfrak{p}_2\,\mathfrak{p}_3\,\mathfrak{p}_3'$'nün gruplamalarıdır.
:::

@eq:idfn-cube eşitliğinden sonraki adım neden $-26$ için bozulur da $-5$ için zarar vermez? Cevap, cisme ait olan sonlu bir gruptur. Mertebesi $\sqrt{-26}$ için $6$, $\sqrt{-5}$ için $2$'dir ve bunlardan yalnızca $6$, $3$'e bölünür. Sonraki kısımlar bunu kesinleştirir, @sec:idfn-equations ise ardından her iki denkleme geri döner.

::: check chk:idfn-opening
1. $\mathfrak{q} = (3, 2 - \sqrt{-26})$ olduğunu gösterin.
2. $\mathfrak{q}^2\mathfrak{q}'$ ideali, $27$'nin arkasındaki altı idealden üçünü gruplamanın üçüncü bir yoludur. Bu ideal esas mıdır?
3. $3$ ve $7$ sayıları $\mathbb{Z}[\sqrt{-5}]$ içinde indirgenemezdir ve $21 = 3 \cdot 7 = (4 + \sqrt{-5})(4 - \sqrt{-5})$'tir. $(3, 4 + \sqrt{-5})(7, 4 + \sqrt{-5})$ çarpımını hesaplayın.
:::
