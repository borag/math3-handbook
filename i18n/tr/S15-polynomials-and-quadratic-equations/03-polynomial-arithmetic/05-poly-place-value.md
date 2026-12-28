---
title: Polinomlar ve basamak değeri
source: content/S15-polynomials-and-quadratic-equations/03-polynomial-arithmetic/05-poly-place-value.md
source_hash: "984d6cd2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

3572 sayısını basamak değerleriyle yazın:
$$ 3572 = 3 \cdot 10^3 + 5 \cdot 10^2 + 7 \cdot 10 + 2. $$
Bu, $p(x) = 3x^3 + 5x^2 + 7x + 2$ polinomunun $x = 10$ için değeridir. Sayının rakamları polinomun katsayılarıdır. Yani onluk tabanda yazılan her doğal sayı, $x$'in yerine 10 sayısı konmuş bir polinomdur. Bu kısımda bu bağı iki yönde kullanacağız: sayılar polinomları anlamamıza yardım eder, polinomlar da aritmetiğin kurallarını açıklar.

## Sayıları çarpmak, polinomları çarpmaktır

$12 \cdot 13$ çarpımını polinomlar olarak yapalım. Sayılar, $x + 2$ ve $x + 3$ polinomlarının $x = 10$ için değerleridir ve
$$ (x + 2)(x + 3) = x^2 + 5x + 6. $$
$x = 10$ için bu, $100 + 50 + 6 = 156$ verir ve gerçekten $12 \cdot 13 = 156$'dır. @fig:poly-blocks aynı çarpımı bir alan olarak gösterir. $x = 10$ iken Kısım 4'teki alan modeli, 12 × 13 küçük kareden oluşan bir dikdörtgendir. Bu dikdörtgen, 100'lük bir kareden, beş tane 10'luk şeritten ve altı küçük kareden oluşur.

::: figure fig:poly-blocks {fig=s15-poly-blocks width=0.7}
$(x + 2)(x + 3)$ için alan modeli, $x = 10$ ile çizilmiş: 12 × 13 küçük kareden oluşan bir dikdörtgen. Dikdörtgen, $10 \cdot 10 = 100$'lük bir kareye (boyalı), $3 + 2 = 5$ tane 10'luk şeride ve $2 \cdot 3 = 6$ küçük kareye ayrılır. Böylece $12 \cdot 13 = 100 + 50 + 6 = 156$ olur. Bu, $x^2 + 5x + 6$ polinomunun 10 için değeridir.
:::

Bu neden işe yarar? Bir çarpımın değeri, değerlerin çarpımıdır. Bu kısımdaki her kontrolün temeli budur, bu yüzden bunu bir önerme olarak yazıp ispatlayalım.

::: proposition prop:poly-value-product (Bir çarpımın değeri)
$p$ ve $q$ polinomlar, $r$ bir sayı olsun. O zaman $p + q$ polinomunun $r$ için değeri $p(r) + q(r)$'dir ve $pq$ polinomunun $r$ için değeri $p(r)\,q(r)$'dir.
:::

::: proof
Bir polinom ile onun standart biçimi $r$ için aynı değeri alır, çünkü birinden ötekine sayıların kurallarıyla geçeriz. Bu yüzden $p + q$ ve $pq$ polinomlarını istediğimiz biçimde hesaplayabiliriz.

Toplam için: $p$ ve $q$ polinomlarının bütün terimlerinin toplamında $x$ yerine $r$ koyun. $p$'nin terimleri $p(r)$'yi, $q$'nun terimleri $q(r)$'yi verir. Böylece $p + q$ polinomunun $r$ için değeri $p(r) + q(r)$'dir.

Çarpım için: dağılma özelliğine göre $p(r)\,q(r)$, $p$'nin her teriminin $r$ için değeri ile $q$'nun her teriminin $r$ için değerinin çarpımlarının toplamıdır. Bunlar, $pq$ için kurulan ızgaranın hücrelerinin $r$ için değerleridir. Hücrelerin toplamı $pq$'dur. Böylece $pq$ polinomunun $r$ için değeri $p(r)\,q(r)$'dir.
:::

## Elde

$23 \cdot 47$ çarpımı yeni bir adım gösterir. Polinomlar $2x + 3$ ve $4x + 7$'dir ve
$$ (2x + 3)(4x + 7) = 8x^2 + 14x + 12x + 21 = 8x^2 + 26x + 21. $$
$x = 10$ için değer $800 + 260 + 21 = 1081$'dir. Ama 26 ve 21 katsayıları birer rakam değildir. Rakamları bulmak için *elde* aktarırız: $21 = 2 \cdot 10 + 1$, yani 2 onluk bir sonraki basamağa geçer. @fig:poly-check adımları gösterir.

::: figure fig:poly-check {fig=s15-poly-check width=0.9}
Polinomların çarpımından $23 \cdot 47$ çarpımının rakamlarına. Her satır $x^3$, $x^2$, $x$ ve 1 katsayılarını sıralar. İlk satır $8x^2 + 26x + 21$'dir. Her ok, bir basamağın onluklarını soldaki basamağa taşır. Son satırda yalnızca rakamlar vardır: $1081$.
:::

Sembollerle, $x = 10$ için:
$$ 8x^2 + 26x + 21 = 8x^2 + 28x + 1 = 10x^2 + 8x + 1 = x^3 + 0x^2 + 8x + 1. $$
Böylece $23 \cdot 47 = 1081$ olur. Her adım $x = 10$ değerini kullanır, bu yüzden bu eşitlikler yalnızca $x = 10$ için geçerlidir, her $x$ için değil.

Demek ki okulda öğrendiğimiz alt alta çarpma, önce polinomları çarpmak, sonra eldeleri aktarmaktır. Polinomlarda elde gerekmez, çünkü bir katsayı herhangi bir sayı olabilir.

::: example ex:poly-carry
$34 \cdot 56$ çarpımını polinomlar olarak hesaplayın. $(3x + 4)(5x + 6) = 15x^2 + 18x + 20x + 24 = 15x^2 + 38x + 24$ olur. Birler basamağından eldeyi aktaralım: $24 = 2 \cdot 10 + 4$, böylece $15x^2 + 40x + 4$ elde ederiz. Onlar basamağından eldeyi aktaralım: $40 = 4 \cdot 10$, böylece $19x^2 + 0x + 4$ elde ederiz. Yüzler basamağından eldeyi aktaralım: $19 = 1 \cdot 10 + 9$. Sonuç $x^3 + 9x^2 + 0x + 4$'tür ve $34 \cdot 56 = 1904$'tür.
:::

## Bir açılımı değerlerle kontrol etmek

@prop:poly-value-product, bir açılımı kontrol etmenin hızlı bir yolunu verir. İki polinom eşitse her sayı için aynı değeri alırlar. Bu yüzden bir sayı seçip iki tarafı da hesaplayabilir ve karşılaştırabiliriz. En kolay seçim 1 sayısıdır, çünkü 1 için değer katsayıların toplamıdır:
$$ p(1) = a_n + a_{n-1} + \cdots + a_1 + a_0. $$
İkinci iyi seçim $-1$ sayısıdır: $p(-1) = a_0 - a_1 + a_2 - a_3 + \cdots$, yani işaretleri değişen katsayıların toplamı.

::: example ex:poly-check-values
$(2x - 1)(x^2 + 3x - 2) = 2x^3 + 5x^2 - 7x + 2$ eşitliği doğru mu?

$x = 1$ için: sol taraf $1 \cdot 2 = 2$, sağ taraf $2 + 5 - 7 + 2 = 2$'dir. Taraflar uyuşur.

$x = -1$ için: sol taraf $(-3)(-4) = 12$, sağ taraf $-2 + 5 + 7 + 2 = 12$'dir. Taraflar uyuşur.

$x = 2$ için: sol taraf $3 \cdot 8 = 24$, sağ taraf $16 + 20 - 14 + 2 = 24$'tür. Taraflar yine uyuşur. Bir ızgaranın da göstereceği gibi açılım doğrudur.
:::

::: pitfall pit:poly-one-value
Değerlerle yapılan bir kontrol, bir açılımın yanlış olduğunu gösterebilir. Ama bir açılımın doğru olduğunu ispatlayamaz. Yanlış $(x + 1)^2 = x^2 + 1$ iddiası $x = 0$ için yapılan kontrolden geçer: iki taraf da 1'dir. Yanlış $x^2 = x$ iddiası $x = 0$ ve $x = 1$ için yapılan kontrollerden geçer. Yani geçen bir kontrol hata olasılığını azaltır, ispat ise açılımın kendisini ister. Bölüm 6'da, birbirinden farklı iki ikinci dereceden polinomun en fazla iki sayıda aynı değeri aldığını göreceğiz. Yani derecesi en fazla 2 olan iki polinom üç sayıda aynı değeri alıyorsa eşittir.
:::

## 9 ile bölünebilme kuralı neden işe yarar

Bilinen bir kural şöyle der: bir doğal sayı, ancak ve ancak rakamları toplamı 9'a bölünüyorsa 9'a bölünür. Örneğin 3572 sayısının rakamları toplamı $3 + 5 + 7 + 2 = 17$'dir ve 9'a bölünmez, bu yüzden 3572 de 9'a bölünmez. Polinomlar kısa bir ispat verir.

::: proposition prop:poly-nine (Bir sayı ve rakamları toplamı)
$N$, rakamları toplamı $s$ olan bir doğal sayı olsun. O zaman $N - s$ sayısı 9'a bölünür. Yani $N$ ve $s$ sayılarını 9'a böldüğümüzde aynı kalanı elde ederiz.
:::

::: proof
$N$ sayısının rakamları $a_n, \ldots, a_1, a_0$ olsun ve $p(x) = a_nx^n + \cdots + a_1x + a_0$ olsun. O zaman $N = p(10)$ ve $s = p(1)$'dir. Terim terim çıkaralım:
$$ N - s = a_n\left(10^n - 1\right) + \cdots + a_2\left(10^2 - 1\right) + a_1\left(10 - 1\right). $$
Her $10^k - 1$ sayısı $k$ tane dokuzla, $99\ldots9$ biçiminde yazılır. Yani $k$ tane birli $11\ldots1$ sayısının 9 katıdır. Bu yüzden her terim 9'a bölünür ve toplamları $N - s$ de 9'a bölünür.
:::

3572 için $3572 - 17 = 3555 = 9 \cdot 395$ buluruz. 17'nin 9'a bölümünden kalan 8 olduğundan, 3572'nin 9'a bölümünden kalan da 8'dir.

Bu önerme, çarpmayı kontrol etmenin eski bir yolunu verir: *dokuz sağlaması*. Her sayıyı, rakamları toplamının 9'a bölümünden kalanla değiştirin ve kalanları çarpın. $23 \cdot 47 = 1081$ için: 23'ün kalanı 5, 47'nin kalanı 2'dir ve $5 \cdot 2 = 10$ sayısının kalanı 1'dir. 1081 çarpımının rakamları toplamı 10'dur ve bunun da kalanı 1'dir. Kontrol tutar. Değerlerle yapılan her kontrol gibi bu da bir hatayı bulabilir ama bir sonucu ispatlayamaz: yanlış 1018 çarpımının rakamları toplamı aynıdır ve o da kontrolden geçer.

::: check chk:poly-place-value
1. Katsayıları rakam olan ve $x = 10$ için değeri 4027 olan polinom hangisidir?
2. $(x + 4)(x + 5)$ çarpımını hesaplayın ve bunu kullanarak $14 \cdot 15$ çarpımını bulun.
3. $(x - 2)(x^2 + 2x + 4) = x^3 - 8$ eşitliğini $x = 1$ ve $x = -1$ için kontrol edin.
4. 123 456 sayısını 9'a böldüğümüzde kalan kaçtır?
:::
