---
title: Karmaşık katsayılı polinomlar
source: content/S23-vectors-and-complex-numbers/11-every-polynomial/01-polynomials.md
source_hash: "cab8c5ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki ciltlerde bir polinomun katsayıları gerçek sayılardı ve gerçek kökleri arıyorduk. Şimdi katsayılar ve kökler karmaşık sayılar olabilir. Kuralların çoğu aynı kalır. İspatlar yalnızca toplama ve çarpma kullanır, bu yüzden $\mathbb{C}$ üzerinde de geçerlidir.

::: definition def:fta-polynomial (Polinomlar ve kökler)
Karmaşık katsayılı bir [polinom]{.idx}, şu biçimde bir ifadedir:
$$ p(z) = a_n z^n + a_{n - 1} z^{n - 1} + \dots + a_1 z + a_0, $$ {#eq:fta-polynomial}
Burada $a_0, a_1, \dots, a_n$ karmaşık sayılardır ve bunlara [katsayı]{.idx}lar denir. $a_n \ne 0$ ise $n$ sayısı $p$'nin [derece]{.idx}sidir ve $a_n$ onun *baş katsayısı*dır. $p(c) = 0$ olan bir $c$ karmaşık sayısı, $p$'nin bir [kök]{.idx}üdür.
:::

::: lean def:fta-polynomial
:::

$a_0 \ne 0$ olan bir sabit, $0$. dereceden bir polinomdur ve kökü yoktur. Bütün katsayıları $0$ olan sıfır polinomunun derecesi yoktur ve her sayı onun bir köküdür. Bu bölümde “$n$. dereceden bir polinom” ifadesinde her zaman $a_n \ne 0$ alınır.

::: example ex:fta-quadratic
Bölüm 10, $z^2 - 2z + (1 - 2i) = 0$ denklemini kök formülüyle çözdü. Kökler $2 + i$ ve $-i$'dir. İlkini kontrol edin:
$$ (2 + i)^2 - 2(2 + i) + 1 - 2i = (3 + 4i) - (4 + 2i) + 1 - 2i = 0. $$
Şimdi köklere ait iki çarpanı çarpın. Şunu buluruz:
$$ (z - (2 + i))(z + i) = z^2 + iz - (2 + i)z - (2 + i)i = z^2 - 2z + (1 - 2i). $$
Demek ki polinom, $z - (2 + i)$ ile $z - (-i)$ çarpanlarının çarpımıdır. İki kök, orta noktaları olan $1$'e göre simetriktir (@fig:fta-quadratic).
:::

::: figure fig:fta-quadratic {fig=s23-fta-quadratic width=0.45}
$z^2 - 2z + (1 - 2i)$ polinomunun $2 + i$ ve $-i$ kökleri. Orta noktaları $1$'dir, yani köklerin toplamının yarısıdır. Kısım 4, köklerin toplamının neden $2$ olduğunu açıklar.
:::

## Çarpan teoremi

Örnek genel bir kuralı gösteriyor: her $c$ kökü bir $z - c$ çarpanı verir. İspat için bir özdeşlik gerekir. $k \ge 1$ için şu eşitlik geçerlidir:
$$ z^k - c^k = (z - c)\left(z^{k - 1} + z^{k - 2}c + \dots + z c^{k - 2} + c^{k - 1}\right). $$ {#eq:fta-difference}
Bunu ispatlamak için sağ tarafı çarpın. $z \cdot z^{k - 1 - j}c^j$ ve $c \cdot z^{k - j}c^{j - 1}$ terimleri ikişer ikişer sadeleşir ve geriye yalnızca $z^k - c^k$ kalır. $k = 2$ için bu, $z^2 - c^2 = (z - c)(z + c)$ kuralıdır.

::: theorem thm:fta-factor (Çarpan teoremi)
$p$, derecesi $n \ge 1$ olan karmaşık katsayılı bir polinom olsun ve $c$ bir karmaşık sayı olsun. O zaman ancak ve ancak derecesi $n - 1$ olan bir $q$ polinomu için şu eşitlik sağlanıyorsa $p(c) = 0$ olur:
$$ p(z) = (z - c)\,q(z) $$
$q$'nun baş katsayısı $p$'nin baş katsayısıdır.
:::

::: proof
$p(z) = (z - c)\,q(z)$ ise $p(c) = 0 \cdot q(c) = 0$ olur.

Tersine, $p(c) = 0$ olsun ve $p$'yi @eq:fta-polynomial biçiminde yazın. O zaman şu eşitlik geçerlidir:
$$ p(z) = p(z) - p(c) = a_n(z^n - c^n) + a_{n - 1}(z^{n - 1} - c^{n - 1}) + \dots + a_1(z - c). $$
$a_0$ terimi sadeleşir. @eq:fta-difference gereğince her $z^k - c^k$ parantezi, $z - c$ ile baş katsayısı $1$ olan, derecesi $k - 1$ olan bir polinomun çarpımıdır. Bütün terimlerden $z - c$ çarpanını dışarı alın. Geriye kalan bir $q$ polinomudur ve onun derecesi $n - 1$ olan tek terimi $a_n z^{n - 1}$'dir.
:::

::: lean thm:fta-factor
:::

::: example ex:fta-factor-cubic
$p(z) = z^3 - z^2 + z - 1$ polinomunu çarpanlarına ayırın.

$p(1) = 1 - 1 + 1 - 1 = 0$ olduğundan $1$ bir köktür ve $z - 1$ bir çarpandır. Terimleri gruplayın: $p(z) = z^2(z - 1) + (z - 1) = (z - 1)(z^2 + 1)$. $z^2 + 1$'in kökleri $i$ ve $-i$'dir. Bu yüzden şu eşitlik geçerlidir:
$$ z^3 - z^2 + z - 1 = (z - 1)(z - i)(z + i). $$
Bu gerçek katsayılı polinomun tek bir gerçek kökü ve gerçek olmayan iki kökü vardır.
:::

::: pitfall pit:fta-factor-sign ($-c$ kökünün çarpanı)
$c$ kökü $z - c$ çarpanını verir. Yani $-i$ kökü $z - (-i) = z + i$ çarpanını, $-2 + 3i$ kökü $z + 2 - 3i$ çarpanını verir. İşareti yanlış olan bir çarpan, kökleri yanlış olan bir polinom verir. Bir $z - c$ çarpanını kontrol etmek için $z = c$ koyun: çarpan $0$ olmalıdır.
:::

## En çok n kök

::: corollary cor:fta-at-most-n (En çok n kök)
Derecesi $n \ge 1$ olan karmaşık katsayılı bir polinomun en çok $n$ farklı kökü vardır.
:::

::: proof
$n$ üzerinden tümevarım kullanırız. $1$. dereceden $a_1 z + a_0$ polinomunun tek kökü $-\frac{a_0}{a_1}$'dir. $n \ge 2$ olsun ve önermenin derecesi $n - 1$ olan polinomlar için doğru olduğunu varsayın. $p$'nin kökü yoksa ispatlanacak bir şey yoktur. Aksi hâlde $c$ bir kök olsun ve @thm:fta-factor gereğince $p(z) = (z - c)\,q(z)$ yazın. $d \ne c$ başka bir kök olsun. O zaman $(d - c)\,q(d) = 0$ ve $d - c \ne 0$ olduğundan $q(d) = 0$ olur. İki karmaşık sayının çarpımı yalnızca çarpanlardan biri $0$ ise $0$'dır, çünkü $|uv| = |u|\,|v|$. Yani $c$'den başka her kök $q$'nun da köküdür. Tümevarım hipotezine göre $q$'nun en çok $n - 1$ farklı kökü vardır, dolayısıyla $p$'nin en çok $n$ farklı kökü vardır.
:::

::: lean cor:fta-at-most-n
:::

@cor:fta-at-most-n sonucu, Bölüm 10'daki bir sayımı tamamlar. $z^n - 1$ polinomunun derecesi $n$'dir, bu yüzden en çok $n$ kökü vardır ve $\omega^k$ biçimindeki $n$ farklı sayı bunların hepsidir. Sonuç bir üst sınır verir. Bir kökün var olduğunu söylemez. Bir sonraki kısım, bir kökün her zaman var olduğunu ifade eder.

::: check chk:fta-polynomials
1. $(z - i)^2(2z + 1)$ ifadesinin derecesini ve baş katsayısını yazın.
2. $1 + i$, $z^2 - 2z + 2$ polinomunun bir kökü müdür? Öyleyse polinomu $(z - 1 - i)\,q(z)$ biçiminde yazın.
3. $z^3 + 4z$ polinomunu $1$. dereceden çarpanlara ayırın.
:::
