---
title: Ters işlemler
source: content/S11-expressions-and-equations/06-undo-it/01-inverse-operations.md
source_hash: "496d2ef4"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

7 adım ileri yürüyün, sonra 7 adım geri yürüyün. Başladığınız yerde durursunuz. Sayılar da aynı şekilde davranır. 4'e 7 ekleyince 11 elde edersiniz. 11'den 7 çıkarınca yeniden 4'e dönersiniz. 6'yı 3 ile çarpınca 18 elde edersiniz. 18'i 3'e bölünce yeniden 6'ya dönersiniz. @fig:und-pairs bu iki gidiş dönüşü gösteriyor.

::: figure fig:und-pairs {fig=s11-und-pairs width=0.6}
İki gidiş dönüş. (a) 7 eklemek 4'ü 11'e götürür, 7 çıkarmak 11'i yeniden 4'e getirir. (b) 3 ile çarpmak 6'yı 18'e götürür, 3'e bölmek 18'i yeniden 6'ya getirir.
:::

::: definition def:und-inverse (Ters işlem) {lean="none: a word for a pair of operations; the facts are in the proposition below"}
Bir işlemin sonucundan başlangıçtaki sayıya geri götüren işleme o işlemin **ters işlem**i denir. Bir sayı eklemek ve aynı sayıyı çıkarmak **ters işlemler**dir. $0$'dan farklı bir sayıyla çarpmak ve aynı sayıya bölmek ters işlemlerdir.
:::

Ters işlem iki yönde de çalışır. 7 çıkarmak 7 eklemenin, 7 eklemek de 7 çıkarmanın ters işlemidir. Aynı şekilde 3'e bölmek 3 ile çarpmanın, 3 ile çarpmak da 3'e bölmenin ters işlemidir.

::: proposition prop:und-undo (Bir işlem ve ardından tersi, sayıyı değiştirmez)
$x$ ve $a$ birer sayı olsun. O zaman

$$
(x + a) - a = x \quad \text{ve} \quad (x - a) + a = x.
$$

$a \ne 0$ ise ayrıca

$$
(x \cdot a) \div a = x \quad \text{ve} \quad (x \div a) \cdot a = x.
$$
:::

::: proof
$a$ çıkarmak, $-a$ eklemek demektir. Bu yüzden $(x + a) - a = x + (a + (-a)) = x + 0 = x$. Aynı şekilde $(x - a) + a = x + ((-a) + a) = x + 0 = x$. $a$'ya bölmek, $\frac{1}{a}$ ile çarpmak demektir. $a \ne 0$ olduğu için bu sayı vardır. Bu yüzden $(x \cdot a) \div a = x \cdot (a \cdot \frac{1}{a}) = x \cdot 1 = x$. Aynı şekilde $(x \div a) \cdot a = x \cdot (\frac{1}{a} \cdot a) = x \cdot 1 = x$.
:::

::: lean prop:und-undo
:::

## Tek adımlı denklemler

$x + 7 = 12$ gibi bir [[equation|denklem]], [[unknown|bilinmeyene]] bir adım uygulandığını söyler: 7 eklemek. $x$'i bulmak için bu adımın ters işlemini yaparız: eşitliğin iki tarafından da 7 çıkarırız. Bölüm 5, bu hamlenin [[solution-set|çözüm kümesini]] değiştirmediğini ispatladı (@thm:bal-moves). Böylece yeni denklem, ilk denklemle [[equivalent-equations|denktir]] ve aynı çözüme sahiptir.

::: example ex:und-add (Toplamanın ters işlemini kullanın)
$x + 7 = 12$ denklemini çözün.

$$
\begin{aligned} x + 7 &= 12 && \text{denklem} \\ x + 7 - 7 &= 12 - 7 && \text{iki taraftan da 7 çıkarın} \\ x &= 5 && \text{iki tarafı da hesaplayın} \end{aligned}
$$

Kontrol: $5 + 7 = 12$. Çözüm $5$'tir. Sağdaki açıklamaları kapatın ve adımları kâğıt üzerinde yeniden yapın.
:::

Sayı doğrusunda $x + 7 = 12$ denklemi, $x$'ten sağa doğru atılan 7 birimlik sıçramanın 12'ye ulaştığını söyler. @fig:und-jump bu sıçramayı ve geri sıçramayı gösteriyor.

::: figure fig:und-jump {fig=s11-und-jump width=0.7}
$x$'ten sağa atılan 7 birimlik sıçrama 12'ye ulaşır. 12'den sola atılan kesik çizgili 7 birimlik sıçrama $x = 5$ noktasına ulaşır.
:::

::: example ex:und-subtract (Çıkarmanın ters işlemini kullanın)
$x - 4 = 9$ denklemini çözün.

$$
\begin{aligned} x - 4 &= 9 && \text{denklem} \\ x - 4 + 4 &= 9 + 4 && \text{iki tarafa da 4 ekleyin} \\ x &= 13 && \text{iki tarafı da hesaplayın} \end{aligned}
$$

Kontrol: $13 - 4 = 9$.
:::

$4x = 28$ denklemi, $x$'in 4 ile çarpıldığını söyler. Ters işlem 4'e bölmektir. @fig:und-bar-times nedenini gösterir: dört eşit parça 28 eder, bu yüzden bir parça 28'in dörtte biridir.

::: figure fig:und-bar-times {fig=s11-und-bar-times width=0.6}
(a) Her biri $x$ olan dört eşit parça, 28'lik bir şerit oluşturur. (b) 28'lik şeridi 4 eşit parçaya ayırın: bir parça 7'dir.
:::

::: example ex:und-multiply (Çarpmanın ters işlemini kullanın)
$4x = 28$ denklemini çözün.

$$
\begin{aligned} 4x &= 28 && \text{denklem} \\ 4x \div 4 &= 28 \div 4 && \text{iki tarafı da 4'e bölün} \\ x &= 7 && \text{iki tarafı da hesaplayın} \end{aligned}
$$

Kontrol: $4 \cdot 7 = 28$.
:::

::: example ex:und-divide (Bölmenin ters işlemini kullanın)
$\frac{x}{5} = 3$ denklemini çözün.

$$
\begin{aligned} \frac{x}{5} &= 3 && \text{denklem} \\ \frac{x}{5} \cdot 5 &= 3 \cdot 5 && \text{iki tarafı da 5 ile çarpın} \\ x &= 15 && \text{iki tarafı da hesaplayın} \end{aligned}
$$

Kontrol: $15 \div 5 = 3$.
:::

## 0 ile çarpmanın tersi yoktur

Herhangi bir sayıyı 0 ile çarpınca 0 elde edersiniz. Bu yüzden $1 \cdot 0$, $2 \cdot 0$, $3 \cdot 0$ ve $4 \cdot 0$ ifadelerinin hepsi 0 verir. @fig:und-zero 0'da buluşan dört oku gösteriyor.

::: figure fig:und-zero {fig=s11-und-zero width=0.45}
1, 2, 3 ve 4 sayılarının hepsi 0 ile çarpıldığında 0'a gider. 0'dan geriye tek bir dönüş yolu yoktur.
:::

::: example ex:und-zero (Ters işlemi olmayan bir işlem: 0 ile çarpma)
0 ile çarpmanın ters işlemi yoktur. 0'ı başlangıca geri götüren bir işlem olsaydı, bu işlemin aynı anda 1, 2, 3 ve 4 vermesi gerekirdi. Bu yüzden asla 0'a bölmeyiz. Bölüm 5'teki iki hamlede de çarpma yapılırken 0'dan farklı bir sayı gerekir.
:::

::: pitfall pit:und-same-sign (Aynı adımı değil, ters işlemi uygulayın)
$x - 4 = 9$ denklemini çözmek için bazı öğrenciler yeniden 4 çıkarır ve $x = 5$ yazar. Ama 4 çıkarmak, 4 çıkarmanın ters işlemi değildir: böylece toplamda 8 çıkarılmış olur. “4 çıkar” adımının tersi “4 ekle” adımıdır, bu yüzden $x = 13$ olur. Kontrol hatayı ortaya çıkarır: $5 - 4 = 1$, $9$ değil.
:::

::: check chk:und-inverse
1. Her adımın ters işlemini söyleyin: 9 eklemek, 2 çıkarmak, 6 ile çarpmak, 10'a bölmek.
2. $x + 15 = 40$ ve $x - 8 = 3$ denklemlerini çözün.
3. $6x = 54$ ve $\frac{x}{7} = 4$ denklemlerini çözün.
4. “0 ile çarp” adımının neden tersi yoktur?
:::
