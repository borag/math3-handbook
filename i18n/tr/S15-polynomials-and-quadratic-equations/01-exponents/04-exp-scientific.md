---
title: 10'un kuvvetleri ve bilimsel gösterim
source: content/S15-polynomials-and-quadratic-equations/01-exponents/04-exp-scientific.md
source_hash: "cf47d7aa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dünya'dan Güneş'e uzaklık yaklaşık 150 000 000 000 m'dir. Bir alyuvar yaklaşık 0.000 007 m genişliğindedir. Bunun gibi sayıları okumak zordur ve bir sıfırı atlamak kolaydır. 10'un kuvvetleriyle bunları $1.5 \times 10^{11}$ m ve $7 \times 10^{-6}$ m diye yazarız. Üs, büyüklüğü hemen söyler.

## 10'un kuvvetleri

@def:exp-power uyarınca, $n \ge 1$ için $10^n$ sayısı 1 ve onu izleyen $n$ tane sıfırdır. @def:exp-zero ve @def:exp-negative uyarınca $10^0 = 1$ ve $10^{-n} = \frac{1}{10^n}$ olur. Bu, $n$ basamaklı bir ondalık gösterimdir: $10^{-1} = 0.1$, $10^{-2} = 0.01$ ve $10^{-3} = 0.001$. Yani $10^{-n}$ sayısındaki 1 rakamı, ondalık noktadan sonraki $n$. basamaktadır.

Bir ondalık gösterimi $10^n$ ile çarpmak için ondalık noktayı $n$ basamak sağa kaydırın. $10^{-n}$ ile çarpmak, yani $10^n$'ye bölmek için noktayı $n$ basamak sola kaydırın. Örneğin $3.7 \times 10^4 = 37\,000$ ve $3.7 \times 10^{-4} = 0.000\,37$.

@fig:exp-scale, bir molekülün boyutundan Güneş'e olan uzaklığa kadar uzunlukları tek bir doğru üzerinde gösteriyor. Doğru üzerindeki her adım uzunluğu 100 ile çarpar.

::: figure fig:exp-scale {fig=s15-exp-scale width=1}
Her adımın $10^2 = 100$ ile çarpıldığı bir ölçekte metre cinsinden uzunluklar. Bir su molekülü yaklaşık $3 \times 10^{-10}$ m genişliğindedir. Bir alyuvar yaklaşık $7 \times 10^{-6}$ m'dir. Bir kum tanesi yaklaşık $10^{-3}$ m, bir insan $1.7$ m, uzun bir köprü $10^{3}$ m, Dünya $1.3 \times 10^{7}$ m'dir ve Güneş'e uzaklık $1.5 \times 10^{11}$ m'dir.
:::

## Bilimsel gösterim

::: definition def:exp-scientific (Bilimsel gösterim)
Pozitif bir sayı şu biçimdeyse **bilimsel gösterim** ile yazılmıştır:
$$ a \times 10^n, $$
burada $1 \le a < 10$ ve $n$ bir tam sayıdır.
:::

Her pozitif sayının bu biçimde tek bir yazılışı vardır. Bunu bulmak için ondalık noktayı, önünde 0'dan farklı tek bir rakam kalana dek kaydırın. Bu size $a$'yı verir. Noktanın kaç basamak kaydığı $n$'yi verir: sola kaydırma pozitif $n$, sağa kaydırma negatif $n$ verir. @fig:exp-sci-line, $a \times 10^n$ sayısının nerede durduğunu gösterir: $10^n$ ile $10^{n+1}$ arasında.

::: figure fig:exp-sci-line {fig=s15-exp-sci-line width=0.95}
$10^4$ ile $10^5$ arasındaki sayılar bir sayı doğrusu üzerinde. $3.2 \times 10^4 = 32\,000$ sayısı $10^4$ ile $10^5$ arasında, $10^4$'lük on eşit adımın $3.2$'sinde durur. $1 \le a < 10$ olmak üzere her $a \times 10^4$ sayısı doğrunun bu kesimindedir.
:::

::: example ex:exp-write-sci
(a) $150\,000\,000\,000 = 1.5 \times 10^{11}$: nokta 11 basamak sola kayar.

(b) $0.000\,007 = 7 \times 10^{-6}$: nokta 6 basamak sağa kayar.

(c) $40.3 = 4.03 \times 10^1$ ve $8 = 8 \times 10^0$.

(d) $0.052 = 5.2 \times 10^{-2}$.
:::

::: example ex:exp-not-sci
$15 \times 10^{10}$ ifadesi $1.5 \times 10^{11}$ ile aynı değerdedir ama bilimsel gösterimde değildir, çünkü $15 \ge 10$. $0.7 \times 10^{-5}$ de değildir, çünkü $0.7 < 1$. Bilimsel gösterimde bu sayı $7 \times 10^{-6}$'dır.
:::

::: proposition prop:exp-sci-unique (Bilimsel gösterim tektir)
Her pozitif $x$ sayısının, $1 \le a < 10$ ve $n$ tam sayı olmak üzere, $x = a \times 10^n$ biçiminde tek bir yazılışı vardır.
:::

::: proof
Böyle en çok bir yazılış olduğunu gösterelim. $x = a \times 10^n = b \times 10^m$ olsun, $1 \le a, b < 10$ olsun ve $n < m$ varsayalım. O zaman $m - n \ge 1$ olur ve @thm:exp-laws-integers uyarınca $a = b \times 10^{m-n} \ge 1 \times 10 = 10$ çıkar. Bu yanlıştır, çünkü $a < 10$. Aynı biçimde $m < n$ de yanlıştır. Demek ki $m = n$ ve sonra $a = b$ olur. En az bir yazılış olduğunu yukarıda gördük: $x$'in ondalık noktasını, önünde 0'dan farklı bir rakam kalana dek kaydırırız.
:::

## Bilimsel gösterimle hesap

Bilimsel gösterimdeki sayıları çarpmak ya da bölmek için, değişme özelliği ve [[laws-of-exponents|üs kuralları]] ile $a$ sayılarını ve 10'un kuvvetlerini ayrı ele alırız. Sonunda sonucu yeniden bilimsel gösterime koyarız.

::: example ex:exp-sci-product
Işık yaklaşık $3 \times 10^8$ m/s hızla yol alır. Işığın $1.5 \times 10^{11}$ m uzaktaki Güneş'ten Dünya'ya gelmesi ne kadar sürer?
$$ \frac{1.5 \times 10^{11}}{3 \times 10^8} = \frac{1.5}{3} \times 10^{11 - 8} = 0.5 \times 10^3 = 500. $$
Demek ki ışığın yolculuğu yaklaşık 500 saniye sürer, bu da 8 dakikadan biraz fazladır. Bilimsel gösterimde $500 = 5 \times 10^2$.
:::

::: example ex:exp-sci-cells
Bir yetişkinin kanında yaklaşık $2.5 \times 10^{13}$ alyuvar vardır. Her biri yaklaşık $7 \times 10^{-6}$ m genişliğinde olan bu hücreler yan yana dizilirse ne kadar uzun bir sıra oluşturur?
$$ \left(2.5 \times 10^{13}\right) \times \left(7 \times 10^{-6}\right) = (2.5 \times 7) \times 10^{13 - 6} = 17.5 \times 10^7 = 1.75 \times 10^8 \text{ m}. $$
Bu $175\,000$ km eder, yani Dünya'nın çevresinin dört katından fazla.
:::

::: example ex:exp-sci-sum
Bilimsel gösterimdeki sayıları toplamak için önce onları 10'un aynı kuvvetiyle yazın:
$$ 3.2 \times 10^5 + 4 \times 10^4 = 3.2 \times 10^5 + 0.4 \times 10^5 = 3.6 \times 10^5. $$
Üs kuralları toplamlarda işe yaramaz. Dağılma özelliği işe yarar.
:::

::: pitfall pit:exp-sci-add-exponents (Bilimsel gösterimdeki sayıları toplamak)
$2 \times 10^3 + 3 \times 10^3$ işleminin sonucu $5 \times 10^3$'tür, $5 \times 10^6$ değil. Üsler yalnızca çarpımda toplanır: $\left(2 \times 10^3\right) \times \left(3 \times 10^3\right) = 6 \times 10^6$.
:::

Bir hesap makinesi de büyük sayıları ve 0'a yakın küçük sayıları bilimsel gösterimle, çoğunlukla 1.5E11 gibi gösterir. E harfi “çarpı on üzeri” demektir. 1.5E11 ifadesini, yaklaşık 86.5 eden $1.5^{11}$ diye okumayın.

## Yuvarlama

Ölçülen sayılar yaklaşık değerlerdir. Güneş'e uzaklığı $1.5 \times 10^{11}$ m diye yazdığımızda, uzaklığın $140\,000\,000\,000$ m ya da $160\,000\,000\,000$ m değerinden çok $150\,000\,000\,000$ m değerine yakın olduğunu söyleriz. $a$'nın rakamları güvendiğimiz rakamlardır. Ölçülen sayıların çarpımında, en az rakamla verilen çarpan kadar rakam bırakın ve sonda yuvarlayın. @ex:exp-sci-cells içinde çarpanlardan biri iki, öbürü bir rakamla verilmiştir, bu yüzden $1.75 \times 10^8$ m cevabını yaklaşık $2 \times 10^8$ m diye vermek daha iyidir.

::: check chk:exp-scientific
1. Bilimsel gösterimle yazın: $93\,000\,000$, $0.000\,48$ ve $602$.
2. Ondalık gösterimle yazın: $4.1 \times 10^{-3}$ ve $7.25 \times 10^{5}$.
3. Hesaplayın ve bilimsel gösterimle yazın: $\left(4 \times 10^{6}\right) \times \left(5 \times 10^{-9}\right)$ ve $\frac{9 \times 10^{4}}{3 \times 10^{7}}$.
4. Hangisi daha büyüktür, $3 \times 10^{-4}$ mü, $9 \times 10^{-5}$ mi?
:::
