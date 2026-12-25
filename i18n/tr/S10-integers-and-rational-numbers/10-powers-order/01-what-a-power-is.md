---
title: Kuvvet nedir
source: content/S10-integers-and-rational-numbers/10-powers-order/01-what-a-power-is.md
source_hash: "89d795ed"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Açılıştaki hücrelerin sayısı her saat iki katına çıkar. 5 saat sonra sayıları $2 \times 2 \times 2 \times 2 \times 2$ olur. Bu, hepsi 2 olan beş çarpanın çarpımıdır. Eşit çarpanlardan oluşan bir diziyi yazmak uzun sürer ve çarpanları yanlış saymak kolaydır. Bu yüzden çarpanı bir kez yazar, çarpan sayısını da onun sağ üstüne küçük olarak yazarız.

::: definition def:pwr-power (Kuvvet, taban ve üs) {lean="none: the school definition as a repeated product for a whole exponent of at least 1; Mathlib defines Monoid.npow by recursion, with pow_succ"}
$a$ bir sayı ve $n \ge 1$ olmak üzere $n$ bir doğal sayı olsun. $a^{n}$ **kuvvet**i, her biri $a$'ya eşit olan $n$ çarpanın çarpımıdır:
$$a^{n} = a \times a \times \cdots \times a \quad (n \text{ çarpan}).$$
$a$ sayısına kuvvetin **taban**ı, $n$ sayısına da **üs** denir. $a^{n}$ biçimindeki ifadelere üslü ifade denir. $n = 1$ için çarpımda tek çarpan vardır, dolayısıyla $a^{1} = a$ olur.
:::

$2^{5}$ ifadesini “2 üssü 5” ya da “2'nin 5. kuvveti” diye okuruz. Üssü 2 olan bir kuvvete kare, üssü 3 olan bir kuvvete küp denir. @fig:pwr-square-cube içinde gösterildiği gibi, bu adlar geometriden gelir. Kenarı 4 olan bir karede $4^{2} = 16$ birim kare, ayrıtı 2 olan bir küpte $2^{3} = 8$ birim küp vardır.

::: figure fig:pwr-square-cube {fig=s10-pwr-square-cube width=0.6}
Sol: Kenarı 4 olan bir kare $4 \times 4 = 4^{2} = 16$ birim kare içerir. Sağ: Ayrıtı 2 olan bir küp $2 \times 2 \times 2 = 2^{3} = 8$ birim küp içerir.
:::

::: example ex:pwr-power (Kuvvetler)
1. $2^{5} = 2 \times 2 \times 2 \times 2 \times 2 = 32$. Taban 2, üs 5'tir.
2. $5^{2} = 5 \times 5 = 25$, “5'in karesi”.
3. $3^{4} = 3 \times 3 \times 3 \times 3 = 81$.
4. $1^{7} = 1$: 1'in her kuvveti 1'dir.
5. $0^{3} = 0 \times 0 \times 0 = 0$.
6. $(\tfrac{1}{2})^{3} = \tfrac{1}{2} \times \tfrac{1}{2} \times \tfrac{1}{2} = \tfrac{1}{8}$.
:::

::: example ex:pwr-power-non (Örnek olmayan bir durum)
Leo, $2^{5} = 10$ yazıyor. Tabanı üsle çarpıyor. Oysa $2 \times 5$, beş tane 2'nin toplamıdır; $2^{5}$ ise beş tane 2'nin çarpımıdır. Çarpım $2 \times 2 \times 2 \times 2 \times 2 = 32$'dir, 10 değil.
:::

## 10'un kuvvetleri

10'un kuvvetlerini yazmak kolaydır: $10^{1} = 10$, $10^{2} = 100$, $10^{3} = 1000$ ve $10^{6}$ bir milyondur. Bunları büyük ölçüler için kullanırız. Bir kilometre $10^{3}$ metre, bir kilometrekare $10^{6}$ metrekaredir.

::: proposition prop:pwr-ten (10'un kuvvetleri)
Her $n \ge 1$ doğal sayısı için $10^{n}$ sayısı, 1 rakamı ve ardından gelen $n$ tane sıfırla yazılır. En az 1 olan $m$ ve $n$ doğal sayıları için $10^{m} \times 10^{n} = 10^{m + n}$ olur.
:::

::: proof
Bir doğal sayıyı 10 ile çarpmak için sonuna bir 0 yazın. $10^{n}$ kuvveti 1 ile başlar ve toplam $n$ kez 10 ile çarpılır. Böylece 1'in ardına $n$ tane sıfır yazılır. İkinci kısım için $10^{m} \times 10^{n}$, önce $m$ tane 10 çarpanının, sonra $n$ tane daha 10 çarpanının çarpımıdır. Bu da toplam $m + n$ tane 10 çarpanı, yani $10^{m + n}$ demektir.
:::

Aynı sayım her taban için geçerlidir: $a^{m} \times a^{n} = a^{m + n}$, çünkü $m$ tane $a$ çarpanıyla $n$ tane $a$ çarpanı birlikte $m + n$ tane $a$ çarpanı eder. Örneğin $2^{3} \times 2^{2} = 2^{5} = 32$. S15'te bu kural ve üslerle ilgili diğer kurallar incelenir.

## Bir kuvveti hesaplama yöntemi

::: example ex:pwr-method-power (Bir kuvveti adım adım hesaplama)
Hesap makinesi kullanmadan $3^{5}$ değerini bulun.

Adım 1. Çarpımı yazın: $3^{5} = 3 \times 3 \times 3 \times 3 \times 3$.

Adım 2. Soldan başlayarak her seferinde bir çarpanla çarpın: $3 \times 3 = 9$, sonra $9 \times 3 = 27$, sonra $27 \times 3 = 81$.

Adım 3. Son çarpanla çarpın: $81 \times 3 = 243$.

Adım 4. Kontrol için çarpanları sayın: ilk 3'ten sonra dört kez 3 ile çarptınız, demek ki beş çarpan var. Sonuç olarak $3^{5} = 243$ olur.
:::

Her kuvvet, bir önceki kuvvetin tabanla çarpımıdır: $3^{5} = 3^{4} \times 3$. Bu yüzden bir kuvvet tablosu hızla büyür. 2'nin kuvvetleri 2, 4, 8, 16, 32, 64, 128, 256, 512 ve 1024'tür.

::: pitfall pit:pwr-swap (Taban ve üs yer değiştirmez)
$2^{3} = 8$ ama $3^{2} = 9$. Bir kuvvette tabanla üssün görevleri farklıdır, bu yüzden yerlerini değiştiremezsiniz. Küçük sayılar arasındaki tek istisna $2^{4} = 16 = 4^{2}$ eşitliğidir.
:::

::: check chk:pwr-what-a-power-is
1. Kuvvet biçiminde yazın: $7 \times 7 \times 7$ ve $\tfrac{2}{3} \times \tfrac{2}{3}$.
2. $2^{6}$, $4^{3}$ ve $10^{5}$ değerlerini bulun.
3. $9^{4}$ kuvvetinin tabanını ve üssünü söyleyin.
4. Hangisi daha büyüktür: $2^{10}$ mi, $10^{3}$ mü?
:::
