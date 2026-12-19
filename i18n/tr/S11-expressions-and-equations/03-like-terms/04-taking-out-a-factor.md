---
title: Ortak çarpanı dışarı almak
source: content/S11-expressions-and-equations/03-like-terms/04-taking-out-a-factor.md
source_hash: "0a854275"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bir dikdörtgenin alanı $4x + 12$, bir kenarı da $4$'tür. Diğer kenarın uzunluğu nedir? @fig:lik-factor-area, dikdörtgeni alanları $4x$ ve $12$ olan iki parça hâlinde gösteriyor. Alanı $4x$ olan parçanın yüksekliği $4$ olduğundan genişliği $x$'tir. Alanı $12$ olan parçanın yüksekliği $4$ olduğundan genişliği $3$'tür. Diğer kenar $x + 3$'tür ve $4x + 12 = 4(x + 3)$ olur.

::: figure fig:lik-factor-area {fig=s11-lik-factor-area width=0.75}
Tersten okunan bir alan modeli. (a)'da yükseklik $4$ ile alanların $4x$ ve $12$ olduğu biliniyor. (b)'de her genişlik, alanın $4$'e bölünmesiyle bulunur. Böylece dikdörtgenin kenarları $4$ ve $x + 3$ olur.
:::

Bu, dağılma özelliğinin sağdan sola okunmasıdır: $ab + ac = a(b + c)$. Her terimde bulunan bir çarpan, parantezin önüne alınır.

::: definition def:lik-factorize (Çarpanlarına ayırma) {lean="none: the name of a step of work, not a statement"}
Bir toplamın terimlerinin **ortak çarpan**ı, her terimin çarpanı olan bir sayı ya da harftir. Bir toplamı **çarpanlarına ayırmak**, onu bir çarpım biçiminde yazmak demektir. Burada ortak çarpanı dışarı alarak çarpanlarına ayırırız: $ab + ac = a(b + c)$.
:::

::: example ex:lik-factor (Ortak çarpanı dışarı alın)
$6a - 9$ ifadesini çarpanlarına ayırın.

Adım 1. Terimlerin bir ortak çarpanını bulun: $6a = 3 \cdot 2a$ ve $9 = 3 \cdot 3$, bu yüzden $3$ bir ortak çarpandır.

Adım 2. Her terimi $3$ ile bir parçanın çarpımı olarak yazın: $6a - 9 = 3 \cdot 2a - 3 \cdot 3$.

Adım 3. Dağılma özelliğini sağdan sola kullanın: $3 \cdot 2a - 3 \cdot 3 = 3(2a - 3)$.

Adım 4. Açarak kontrol edin: $3(2a - 3) = 6a - 9$.
:::

Ortak çarpan bir harf olduğunda da aynı adımlar işe yarar:

$$
\begin{aligned} x^2 + 3x &= x \cdot x + x \cdot 3 && \text{her terim, } x \text{ ile bir parçanın çarpımıdır} \\ &= x(x + 3) && \text{dışarı alınan } x \end{aligned}
$$

## En büyük ortak çarpan

$12x + 18$ ifadesinin terimlerinin birçok ortak çarpanı vardır: $2$, $3$ ve $6$. Her biri bir çarpım verir:

$$
12x + 18 = 2(6x + 9) = 3(4x + 6) = 6(2x + 3)
$$

Üçü de doğrudur ama $2(6x + 9)$ ifadesinde parantezin içinde hâlâ $3$ ortak çarpanı vardır. Burada $6$ olan en büyük ortak çarpanı dışarı alın. Böylece parantezin içinde $1$ ve $-1$ dışında ortak çarpan kalmaz.

Her toplamın ortak çarpanı yoktur. $4x + 7$ ifadesinin terimlerinin yalnızca $1$ ve $-1$ ortak çarpanları vardır, çünkü $7$, $2$'nin katı değildir ve $4x$ ifadesinde $7$ çarpanı yoktur. $1$'i dışarı almak $1 \cdot (4x + 7)$ verir ve bu hiçbir şeyi değiştirmez. Bu yüzden $4x + 7$ toplamını olduğu gibi bırakırız.

::: pitfall pit:lik-lost-one (5x + 5, 5(x + 1) olur, 5x olmaz)
$5$ teriminden $5$'i dışarı aldığınızda geriye $1$ parçası kalır, çünkü $5 = 5 \cdot 1$. Bu yüzden $5x + 5 = 5(x + 1)$. $5x$ ya da $5(x)$ yazarsanız $5$ terimi kaybolur: $x = 2$ için $5x + 5 = 15$, ama $5x = 10$. Sonucunuzu açarak kontrol edin.
:::

Çarpanı dışarı almak sayı toplamlarında da işe yarar. $37 \cdot 4 + 37 \cdot 6$ ifadesinde $37$ çarpanı ortaktır, bu yüzden toplam $37(4 + 6) = 37 \cdot 10 = 370$ olur.

::: check chk:lik-factor
1. $7x + 14$ ifadesini çarpanlarına ayırın.
2. $10a - 15$ ifadesini en büyük ortak çarpanla çarpanlarına ayırın.
3. $y^2 - 4y$ ifadesini çarpanlarına ayırın.
4. $23 \cdot 8 + 23 \cdot 2$ işlemini zihinden yapın.
:::
