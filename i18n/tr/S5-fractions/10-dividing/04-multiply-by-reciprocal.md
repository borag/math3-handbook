---
title: Bölmeyi çarparak yapmak
source: content/S5-fractions/10-dividing/04-multiply-by-reciprocal.md
source_hash: "0071d521"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık herhangi bir kesre bölmenin kuralı için bütün parçalara sahibiz.

## İki adım

2 içinde kaç tane $\frac{2}{3}$ var? @fig:fdiv-two-steps içindeki resme bakın.

1. Önce 2 içindeki üçte birleri sayın. Her bütünde 3 tane üçte bir vardır, yani 2 içinde $2 \times 3 = 6$ tane üçte bir vardır.
2. Sonra üçte birleri ikişerli gruplara ayırın. $6 \div 2 = 3$ grup olur.

::: figure fig:fdiv-two-steps {fig=s5-div-two-steps width=0.9}
İki bütün 6 tane üçte birdir. İkişer üçte birlik gruplara ayrılınca 3 grup olur.
:::

Demek ki $2 \div \frac{2}{3} = 3$. İki adıma bakın. Önce 3 ile çarptık, sonra 2'ye böldük. Bu, $\frac{2}{3}$'nin çarpmaya göre tersi olan $\frac{3}{2}$ ile çarpmakla aynıdır:

$$2 \div \frac{2}{3} = 2 \times \frac{3}{2} = 3.$$

::: proposition prop:fdiv-invert-multiply (Çarpmaya göre tersiyle çarparak bölmek)
$p$ bir sayı, $a$ ve $b$ sıfırdan farklı olmak üzere $\frac{a}{b}$ bir kesir ise
$$p \div \frac{a}{b} = p \times \frac{b}{a}.$$
:::

::: proof (Neden işe yarar)
$p \div \frac{a}{b}$ işlemi, $p$ içinde büyüklüğü $\frac{1}{b}$ olan $a$ parçalık kaç grup olduğunu sorar. 1. adım: Her bütün $b$ parça olduğu için $p$, büyüklüğü $\frac{1}{b}$ olan $p \times b$ parçadır. 2. adım: $a$ parçalık gruplar $(p \times b) \div a$ grup yapar. $b$ ile çarpıp sonra $a$'ya bölmek, $\frac{b}{a}$ ile çarpmaktır; bunu Bölüm 8'de gördük. Demek ki cevap $p \times \frac{b}{a}$'dir. @fig:fdiv-two-steps içindeki resim, $p = 2$ ve $\frac{a}{b} = \frac{2}{3}$ için iki adımı gösterir.
:::

Kısacası, bir kesre bölmek için onun çarpmaya göre tersiyle çarpın. İlk sayı olduğu gibi kalır. Yalnızca ikinci sayı, yani bölen, ters çevrilir.

::: example ex:fdiv-fraction-by-fraction (Bir kesrin bir kesre bölünmesi)
$\frac{3}{5} \div \frac{3}{10}$ bölümünü bulun. Çarpmaya göre tersiyle çarpın: $\frac{3}{5} \times \frac{10}{3} = \frac{30}{15} = 2$. Aynı paydayla kontrol edin: $\frac{3}{5} = \frac{6}{10}$ ve $\frac{6}{10} \div \frac{3}{10} = 6 \div 3 = 2$.
:::

## Bir bölme için hikâye

Liping Ma, öğretmenler üzerine yaptığı bir çalışmada onlardan $1\frac{3}{4} \div \frac{1}{2}$ işlemini bulmalarını ve bunun için bir hikâye uydurmalarını istedi [@ma1999, Chapter 3]. Birçoğu cevabı kuralla buldu. Ama hikâyelerinin birçoğu başka bir bölme içindi; örneğin “$1\frac{3}{4}$ pizzayı 2 kişi arasında paylaştırın”. Bu, $1\frac{3}{4} \div 2$ işleminin hikâyesidir.

İyi bir hikâye, $1\frac{3}{4}$ içinde kaç tane yarım olduğunu sorar. Örneğin: “Kim'in $1\frac{3}{4}$ kg pirinci var. Her torbaya $\frac{1}{2}$ kg koyuyor. Kaç torba doldurabilir?” @fig:fdiv-ma içindeki resme bakın. Her yarım 2 tane dörtte birdir. 3 tam yarım var ve 1 tane dörtte bir artıyor. Bu dörtte bir, bir yarımın yarısıdır.

::: figure fig:fdiv-ma {fig=s5-div-ma width=0.9}
$1\frac{3}{4}$ sayısı yarımlara bölününce: 3 yarım ve bir yarımın $\frac{1}{2}$ kadarı.
:::

Böylece Kim 3 torba doldurur ve dördüncü torba yarıya kadar dolar. Cevap $3\frac{1}{2}$'dir. Kuralla:

$$1\tfrac{3}{4} \div \frac{1}{2} = \frac{7}{4} \times \frac{2}{1} = \frac{14}{4} = 3\tfrac{1}{2}.$$

::: example ex:fdiv-mixed-by-mixed (Bir tam sayılı kesrin bir tam sayılı kesre bölünmesi)
Kim'in $2\frac{1}{2}$ L suyu var. Bir şişe $1\frac{2}{3}$ L alıyor. Kaç şişe doldurabilir? Önce tam sayılı kesirleri bileşik kesir olarak yazın: $2\frac{1}{2} = \frac{5}{2}$ ve $1\frac{2}{3} = \frac{5}{3}$. Sonra çarpmaya göre tersiyle çarpın:
$$\frac{5}{2} \div \frac{5}{3} = \frac{5}{2} \times \frac{3}{5} = \frac{15}{10} = 1\tfrac{1}{2}.$$
1 şişe doldurur ve ikinci şişe yarıya kadar dolar. Kontrol edin: $1\frac{1}{2} \times 1\frac{2}{3} = \frac{3}{2} \times \frac{5}{3} = \frac{5}{2} = 2\frac{1}{2}$.
:::

## Cevap makul mü?

Bölmeden önce cevabın büyüklüğünü düşünün.

- 1'den küçük bir sayıya bölerseniz her bütüne birden fazla parça sığar. Cevap ilk sayıdan büyük olur: $6 \div \frac{2}{3} = 9$.
- 1'e bölerseniz cevap ilk sayıdır: $6 \div 1 = 6$.
- 1'den büyük bir sayıya bölerseniz cevap ilk sayıdan küçük olur: $6 \div \frac{3}{2} = 4$.

Bu, Bölüm 9'daki ile aynıdır, çünkü $\frac{2}{3}$'ye bölmek, 1'den büyük olan $\frac{3}{2}$ ile çarpmaktır. Bunu işlemlerinizi kontrol etmek için kullanın. $6 \div \frac{2}{3} = 4$ bulursanız cevap çok küçüktür: çarpmaya göre tersiyle değil, $\frac{2}{3}$ ile çarpmışsınızdır.

::: pitfall pit:fdiv-flip-wrong (Yalnızca böleni ters çevirin)
Bazı okurlar ilk kesri ya da iki kesri birden ters çevirir. $\frac{2}{3} \div \frac{4}{5}$ işleminde $\frac{2}{3}$'yi olduğu gibi bırakın, $\frac{4}{5}$'ü ters çevirin: $\frac{2}{3} \times \frac{5}{4} = \frac{10}{12} = \frac{5}{6}$. Cevabın makul olup olmadığını kontrol edin: $\frac{4}{5}$, $\frac{2}{3}$'den biraz büyüktür, bu yüzden $\frac{2}{3}$ içine bir defadan az sığar.
:::

::: check chk:fdiv-invert
1. $3 \div \frac{3}{5}$ bölümünü bulun.
2. $\frac{5}{6} \div \frac{1}{3}$ bölümünü bulun.
3. $2 \div \frac{1}{4}$ için bir hikâye uydurun. Sonra cevabı bulun.
:::
