---
title: Negatif sayıların kuvvetleri
source: content/S10-integers-and-rational-numbers/10-powers-order/02-powers-of-negative-numbers.md
source_hash: "5cc2c65e"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Bir kuvvetin [[base-of-power|taban]]ı negatif olabilir. O zaman $(-2)^{2} = (-2) \times (-2) = 4$ ve $(-2)^{3} = (-2) \times (-2) \times (-2) = -8$ olur. Bir kez daha $-2$ ile çarpınca $16$, sonra $-32$ elde edersiniz. @fig:pwr-negative bu kuvvetleri sayı doğrusunda gösterir. Her yeni $-2$ çarpanı, 0'a olan uzaklığı iki katına çıkarır ve sayıyı 0'ın öteki yanına geçirir. Böylece işaretler sırayla değişir: negatif, pozitif, negatif, pozitif.

::: figure fig:pwr-negative {fig=s10-pwr-negative width=0.95}
$(-2)^{1} = -2$, $(-2)^{2} = 4$, $(-2)^{3} = -8$ ve $(-2)^{4} = 16$ kuvvetleri. Her yay $-2$ ile çarpar ve 0'ın üzerinden geçer.
:::

::: proposition prop:pwr-sign (Negatif bir sayının kuvvetinin işareti)
$a$ negatif bir sayı ve $n \ge 1$ bir doğal sayı olsun. $n$ çiftse $a^{n}$ pozitiftir. $n$ tekse $a^{n}$ negatiftir. Her iki durumda da $\lvert a^{n} \rvert = \lvert a \rvert^{n}$ olur.
:::

::: proof
$a^{n}$ kuvveti $n$ çarpanın çarpımıdır ve bunların hepsi negatiftir. Bölüm 5'te, negatif çarpan sayısı çift olduğunda çarpımın pozitif, bu sayı tek olduğunda ise çarpımın negatif olduğunu gördük. Burada bu sayı $n$'dir. Bir çarpımın mutlak değeri, mutlak değerlerin çarpımıdır. Bu yüzden $\lvert a^{n} \rvert$, $n$ tane $\lvert a \rvert$ çarpanının çarpımıdır, yani $\lvert a \rvert^{n}$'dir.
:::

$-1$'in kuvvetleri en basit durumdur. Bunlar $-1, 1, -1, 1, \ldots$ şeklindedir. Yani $n$ çiftken $(-1)^{n} = 1$, $n$ tekken $(-1)^{n} = -1$ olur. Örneğin $(-1)^{100} = 1$ ve $(-1)^{101} = -1$'dir.

::: example ex:pwr-negative (Negatif sayıların ve kesirlerin kuvvetleri)
1. $(-3)^{2} = 9$: üs olan 2 çifttir.
2. $(-3)^{3} = -27$: üs olan 3 tek sayıdır.
3. $(-10)^{4} = 10\,000$ ve $(-10)^{5} = -100\,000$.
4. $(-\tfrac{1}{2})^{3} = -\tfrac{1}{8}$ ve $(-\tfrac{2}{3})^{2} = \tfrac{4}{9}$.
5. $(-0.1)^{2} = 0.01$ ve $(-0.1)^{3} = -0.001$.
:::

Kesirler için kısa bir kural vardır. Bölüm 9'daki kesirlerde çarpma kuralına göre, $n$ çarpandan oluşan $\tfrac{a}{b} \times \tfrac{a}{b} \times \cdots$ çarpımı $\tfrac{a \times a \times \cdots}{b \times b \times \cdots}$ olur. Böylece $(\tfrac{a}{b})^{n} = \tfrac{a^{n}}{b^{n}}$ elde edilir. Örneğin $(\tfrac{2}{3})^{3} = \tfrac{8}{27}$.

::: example ex:pwr-negative-non (Örnek olmayan bir durum)
Leo, “taban negatif, o hâlde kuvvet negatiftir” gerekçesiyle $(-2)^{4} = -16$ olduğunu söylüyor. Ama üs olan 4 çifttir. $(-2) \times (-2) \times (-2) \times (-2)$ çarpımında dört negatif çarpan vardır, bu yüzden çarpım pozitiftir: $(-2)^{4} = 16$. Negatif bir taban, yalnızca üs tek sayı olduğunda negatif bir kuvvet verir.
:::

## Negatif bir kesrin kuvveti için bir yöntem

::: example ex:pwr-method-negative (Negatif bir kesrin kuvveti)
$(-\tfrac{3}{2})^{5}$ değerini bulun.

Adım 1. İşareti belirleyin. Taban negatif ve üs olan 5 tek sayı olduğu için kuvvet negatiftir.

Adım 2. Mutlak değerin kuvvetini bulun: $(\tfrac{3}{2})^{5} = \tfrac{3^{5}}{2^{5}}$.

Adım 3. Hesaplayın: $3^{5} = 243$ ve $2^{5} = 32$.

Adım 4. Buna göre $(-\tfrac{3}{2})^{5} = -\tfrac{243}{32} = -7\tfrac{19}{32}$.
:::

::: pitfall pit:pwr-square-sign (Bir kare hiçbir zaman negatif değildir)
Pozitif bir sayının karesi pozitiftir, negatif bir sayının karesi de pozitiftir. 0'ın karesi 0'dır. Bu yüzden hiçbir rasyonel sayının karesi negatif olamaz. Çalışmanızda $a^{2} = -9$ bulursanız işaretlerde bir hata arayın.
:::

::: check chk:pwr-powers-of-negative-numbers
1. $(-5)^{2}$, $(-5)^{3}$ ve $(-1)^{7}$ değerlerini bulun.
2. Hesap yapmadan $(-7)^{12}$ ve $(-\tfrac{1}{3})^{9}$ ifadelerinin işaretlerini belirleyin.
3. $(-\tfrac{3}{4})^{2}$ ve $(-0.2)^{3}$ değerlerini bulun.
4. Karesi 49 olan sayılar hangileridir?
:::
