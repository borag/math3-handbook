---
title: Terimler ve katsayılar
source: content/S11-expressions-and-equations/03-like-terms/01-terms-and-coefficients.md
source_hash: "bbfc3d42"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Leo bir zemini, her birinin kenarı $x$ desimetre olan 5 kare tahtayla kaplıyor. Tahtalardan, her biri $x$ uzunluğunda ve $1$ genişliğinde 3 şerit kesip çıkarıyor ve 7 desimetrekarelik küçük bir parça ekliyor. Kapladığı alan $5x^2 - 3x + 7$ desimetrekaredir. İfadenin üç parçası vardır ve @fig:lik-terms bu parçaları işaretliyor.

::: figure fig:lik-terms {fig=s11-lik-terms width=0.6}
$5x^2 - 3x + 7$ ifadesinin üç terimi vardır. Bir terimin önündeki işaret ona aittir: ikinci terim $-3x$ olup katsayısı $-3$'tür. Son terimde harf yoktur.
:::

Her eksi işaretini “tersini ekle” diye okuyabiliriz: $5x^2 - 3x + 7 = 5x^2 + (-3x) + 7$. Böylece ifade üç parçanın toplamı olur ve her parçanın kendine ait bir adı vardır.

::: definition def:lik-term (Terim, katsayı, sabit terim) {lean="none: words for the parts of an expression, not a statement"}
Bir ifade toplam biçiminde yazıldığında, toplanan her parçaya **terim** denir. Bir sayı ile harflerin çarpımı olan bir terimde sayı, terimin **katsayı**sıdır. Harf içermeyen terime **sabit terim** denir.
:::

::: example ex:lik-terms (Terimler ve katsayılar)
Terimleri, katsayıları ve sabit terimi belirtin.

- $4a + b - 9$ ifadesinin terimleri $4a$, $b$ ve $-9$'dur. $4a$ teriminin katsayısı $4$'tür. $b$ teriminin katsayısı $1$'dir, çünkü $b = 1 \cdot b$. Sabit terim $-9$'dur.
- $7 - x$ ifadesinin terimleri $7$ ve $-x$'tir. $-x$ teriminin katsayısı $-1$'dir, çünkü $-x = (-1) \cdot x$.
- $\frac{x}{2} + 3xy$ ifadesinin terimleri $\frac{x}{2}$ ve $3xy$'dir. $\frac{x}{2}$ teriminin katsayısı $\frac{1}{2}$'dir, çünkü $\frac{x}{2} = \frac{1}{2} \cdot x$. $3xy$ teriminin katsayısı $3$'tür. Sabit terim yoktur, bu yüzden sabit terimin $0$ olduğunu söyleyebiliriz.
:::

“Terim” sözcüğü bir toplamın parçaları içindir. Bir çarpımda parçalar çarpanlardır. $2 \cdot x \cdot y$ ifadesi, $2$, $x$ ve $y$ çarpanlarından oluşan tek bir terimdir; başka terimi yoktur. $3(x + 2)$ ifadesi de tek bir terimdir: $3$ ile bir parantezin çarpımıdır. Parantezin içinde $x$ ve $2$ olmak üzere iki terim vardır. @sec:distributive-law içinde $3(x + 2)$ ifadesini iki terimin toplamı olarak yazmayı öğreneceksiniz.

::: pitfall pit:lik-sign-belongs (İşaret, kendinden sonraki terime aittir)
$7 - 3x$ ifadesinde $x$'in katsayısı $3$ değil, $-3$'tür. İşareti kaybederseniz anlamı da kaybedersiniz: $x = 2$ için $7 - 3x$ ifadesi $1$'dir ama $7 + 3x$ ifadesi $13$'tür. Bir terimin yerini değiştirirken ya da onu kopyalarken işaretini de birlikte götürün.
:::

::: check chk:lik-terms
1. $6m - 2n + 1$ ifadesinin terimlerini yazın.
2. $8 - y$ ifadesinde $y$'nin katsayısı nedir?
3. $3x^2 + x$ ifadesinin sabit terimi nedir?
4. $5(a - b)$ ifadesinin kaç terimi vardır?
:::
