---
title: Herhangi bir sayının n. dereceden kökleri
source: content/S23-vectors-and-complex-numbers/10-roots-of-unity/02-nth-roots.md
source_hash: "f1fc2122"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hangi $z$ sayıları için $z^3 = 8i$ olur? Gerçek sayılarda bu sorunun anlamı yoktur, çünkü $8i$ gerçek değildir. Karmaşık sayılarda üç cevabı vardır ve kutupsal biçim bunları Kısım 1'deki gibi bulur.

::: definition def:uni-nth-root (n. dereceden kök)
$w$ bir karmaşık sayı ve $n \ge 1$ bir doğal sayı olsun. $z^n = w$ olacak şekilde bir $z$ karmaşık sayısına $w$'nin bir **n. dereceden kök**ü denir. $n = 2$ ve $n = 3$ için karekök ve küpkök de deriz.
:::

::: lean def:uni-nth-root
:::

Pozitif bir gerçek $\rho$ sayısı için, önceki ciltlerdeki gibi, pozitif gerçek $n$. dereceden köküne $\rho^{1/n}$ yazarız. Yani $8^{1/3} = 2$ ve $16^{1/4} = 2$.

::: theorem thm:uni-nth-roots (Bir karmaşık sayının n. dereceden kökleri)
$w \ne 0$ sayısının kutupsal biçimi $w = \rho(\cos\varphi + i\sin\varphi)$ olsun ve $n \ge 1$ olsun. O zaman $w$'nin tam $n$ tane farklı $n$. dereceden kökü vardır:
$$ z_k = \rho^{1/n}\left(\cos\frac{\varphi + 2\pi k}{n} + i\sin\frac{\varphi + 2\pi k}{n}\right), \qquad k = 0, 1, \dots, n - 1. $$ {#eq:uni-nth-roots}
Bunlar $z_k = z_0\,\omega^k$ biçimindedir. $n \ge 3$ için bunlar, merkezi $0$ olan ve yarıçapı $\rho^{1/n}$ olan çember üzerindeki düzgün bir çokgenin köşeleridir.
:::

::: proof
De Moivre formülüne göre $z_0^n = \rho\,(\cos\varphi + i\sin\varphi) = w$. Yani $z_0$, $w$'nin bir $n$. dereceden köküdür ve $z_0 \ne 0$. Her $z$ karmaşık sayısı için
$$ z^n = w \iff z^n = z_0^n \iff \left(\frac{z}{z_0}\right)^n = 1. $$
@thm:uni-roots-of-unity gereğince son denklem, ancak ve ancak $0, 1, \dots, n - 1$ arasındaki bir $k$ için $\frac{z}{z_0} = \omega^k$ olduğunda sağlanır. Demek ki $w$'nin $n$. dereceden kökleri, $z_0\,\omega^k$ biçimindeki $n$ farklı sayıdır.

Kutupsal biçimde çarpmak için modülleri çarpın ve açıları toplayın (Bölüm 8). Böylece $z_0\,\omega^k$ sayısının modülü $\rho^{1/n}$, açısı $\frac{\varphi}{n} + \frac{2\pi k}{n}$ olur ve bu sayı, @eq:uni-nth-roots ile verilen $z_k$ sayısıdır. $z_0$ ile çarpma, düzlemi $0$ etrafında döndürür ve uzatır. Birim köklerin düzgün çokgenini aynı biçimdeki bir düzgün çokgene taşır.
:::

::: lean thm:uni-nth-roots
:::

$0$ sayısının yalnızca bir $n$. dereceden kökü vardır, $0$'ın kendisi, çünkü $z^n = 0$ olması $|z|^n = 0$ olmasını gerektirir. Böylece @thm:uni-nth-roots ve bu açıklama bütün karmaşık sayıları kapsar.

Teorem kısa bir yöntem verir: bir $n$. dereceden kök $z_0$ bulun ve diğerlerini elde etmek için onu $n$. dereceden birim köklerle çarpın (@fig:unity-copy).

::: figure fig:unity-copy {fig=s23-unity-copy width=0.9}
(a) Dördüncü dereceden birim kökler. (b) $-16$'nın dördüncü dereceden kökleri, aynı karenin $z_0 = \sqrt{2} + \sqrt{2}\,i$ ile çarpılmasıdır: kare $\frac{\pi}{4}$ kadar döner ve kenarları $2$ katına çıkar.
:::

::: example ex:uni-cube-roots-8i
$8i$ sayısının bütün küpköklerini bulun.

$8i$ sayısının modülü $8$, argümanı $\frac{\pi}{2}$'dir. @eq:uni-nth-roots gereğince küpköklerin modülü $8^{1/3} = 2$, açıları $\frac{\pi/2 + 2\pi k}{3}$ yani $\frac{\pi}{6}$, $\frac{5\pi}{6}$ ve $\frac{3\pi}{2}$'dir. Böylece kökler şunlardır:
$$ z_0 = 2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right) = \sqrt{3} + i, \quad z_1 = -\sqrt{3} + i, \quad z_2 = -2i. $$
Sonuncuyu kontrol edin: $(-2i)^3 = -8\,i^3 = -8 \cdot (-i) = 8i$. Üç kök, yarıçapı $2$ olan çembere çizilmiş bir eşkenar üçgenin köşeleridir (@fig:unity-cube-roots-8i).
:::

::: figure fig:unity-cube-roots-8i {fig=s23-unity-cube-roots-8i width=0.55}
$8i$ sayısının küpkökleri. İlkinin açısı $\frac{\pi}{6}$'dir, yani $8i$ sayısının $\frac{\pi}{2}$ açısının üçte biri. Diğerleri $\frac{2\pi}{3}$'lük adımlarla gelir.
:::

::: example ex:uni-fourth-roots
$z^4 = -16$ denklemini çözün.

$-16$ sayısının modülü $16$, argümanı $\pi$'dir. Dördüncü dereceden köklerden biri $z_0 = 2\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right) = \sqrt{2} + \sqrt{2}\,i$ sayısıdır. Dördüncü dereceden birim kökler $1, i, -1, -i$'dir. Böylece dört çözüm şunlardır:
$$ \sqrt{2} + \sqrt{2}\,i, \quad -\sqrt{2} + \sqrt{2}\,i, \quad -\sqrt{2} - \sqrt{2}\,i, \quad \sqrt{2} - \sqrt{2}\,i. $$
:::

## a + bi biçiminde karekökler

Karekökler için açı kullanmayan ikinci bir yöntem vardır. $w$'nin açısı bilinen bir açı olmadığında tam cevaplar verir.

::: example ex:uni-square-root
$w = 3 + 4i$ sayısının kareköklerini bulun.

$a$ ve $b$ gerçek olmak üzere $z = a + bi$ olsun. O zaman $z^2 = a^2 - b^2 + 2abi$ olur, yani $z^2 = w$ eşitliği $a^2 - b^2 = 3$ ve $2ab = 4$ demektir. Üçüncü bir denklem modülden gelir: $|z|^2 = |z^2| = |w| = 5$, yani $a^2 + b^2 = 5$. Birinci ve üçüncü denklemi toplayın: $2a^2 = 8$, yani $a = 2$ ya da $a = -2$. Sonra $b = \frac{2}{a}$ ile $b = 1$ ya da $b = -1$ bulunur. Kareköklerden biri $2 + i$, diğeri $-2 - i$'dir.

Kontrol kısa bir hesaptır: $(2 + i)^2 = 4 + 4i + i^2 = 3 + 4i$. $2 + i$ kökünün açısı, $w$'nin açısının yarısıdır (@fig:unity-square-root).
:::

::: figure fig:unity-square-root {fig=s23-unity-square-root width=0.55}
$w = 3 + 4i$ sayısının kareköklerinden biri $2 + i$'dir: açısı $w$'nin $\varphi$ açısının yarısıdır ve modülü $\sqrt{5}$, $|w| = 5$ sayısının karekökündür. Diğer kök $-2 - i$'dir.
:::

## Karmaşık katsayılı ikinci dereceden denklemler

$a \ne 0$, $b$ ve $c$ karmaşık sayılar olsun. Tam kareye tamamlama gerçek sayılardaki gibi işler:
$$ az^2 + bz + c = 0 \iff \left(z + \frac{b}{2a}\right)^2 = \frac{b^2 - 4ac}{4a^2}. $$
$s$, $D = b^2 - 4ac$ diskriminantının bir karekökü olsun. O zaman sağ tarafın iki karekökü $\pm\frac{s}{2a}$ olur ve çözümler şunlardır:
$$ z = \frac{-b \pm s}{2a}. $$ {#eq:uni-quadratic}
Bu, $\sqrt{D}$ yerine $s$ konmuş kök formülüdür. Her karmaşık sayının bir karekökü olduğundan her ikinci dereceden denklemin $\mathbb{C}$ içinde bir çözümü vardır. İki çözümü vardır, $D = 0$ olduğunda bir tane.

::: example ex:uni-quadratic
$z^2 - 2z + (1 - 2i) = 0$ denklemini çözün.

Burada $D = 4 - 4(1 - 2i) = 8i$. $8i$ sayısının bir karekökü $s = 2 + 2i$'dir, çünkü $(2 + 2i)^2 = 4 + 8i - 4 = 8i$. @eq:uni-quadratic gereğince $z = \frac{2 \pm (2 + 2i)}{2}$, yani $z = 2 + i$ ya da $z = -i$. İkincisini kontrol edin: $(-i)^2 - 2(-i) + 1 - 2i = -1 + 2i + 1 - 2i = 0$.

İki çözüm birbirinin eşleniği değildir. Eşlenik kök çiftleri, Bölüm 11'in gösterdiği gibi, gerçek katsayılı denklemlerden gelir.
:::

::: pitfall pit:uni-root-sign (Kök işareti)
Pozitif bir gerçek $\rho$ sayısı için $\sqrt{\rho}$ pozitif karekökü gösterir. Negatif gerçek sayılar için Bölüm 6'daki gibi $\sqrt{-a} = i\sqrt{a}$ yazarız ($a > 0$). Diğer karmaşık sayılar için bu kitap $\sqrt{\phantom{x}}$ işaretini kullanmaz, çünkü iki karekökten birini seçmenin doğal bir yolu yoktur. $\sqrt{a}\,\sqrt{b} = \sqrt{ab}$ kuralı pozitif $a$ ve $b$ için geçerlidir ve genel olarak geçersizdir: $\sqrt{-1} = i$ ile bu kural $i \cdot i = \sqrt{(-1)(-1)} = \sqrt{1} = 1$ verirdi, ama $i \cdot i = -1$.
:::

::: check chk:uni-nth-roots
1. $-8$ sayısının küpköklerini bulun.
2. $-5 + 12i$ sayısının kareköklerini $a + bi$ biçiminde bulun.
3. Bir $w$ sayısının altıncı dereceden köklerinden biri $1 + i$'dir. $w$'yi hesaplamadan $w$'nin altıncı dereceden iki kökünü daha söyleyin.
:::
