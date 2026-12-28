---
title: Kuvvetler
source: content/S15-polynomials-and-quadratic-equations/01-exponents/01-exp-powers.md
source_hash: "0599ac27"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kenarları 5 cm olan bir karenin alanı $5 \times 5 = 25$ cm²'dir. Ayrıtları 5 cm olan bir küpün hacmi $5 \times 5 \times 5 = 125$ cm³'tür. Her iki durumda da bir sayıyı kendisiyle tekrar tekrar çarparız. Böyle çarpımlar çok sık karşımıza çıkar, bu yüzden kısa bir adları ve kısa bir gösterimleri vardır.

::: definition def:exp-power (Kuvvet)
$a$ bir sayı, $n$ de $n \ge 1$ olan bir doğal sayı olsun. $a$'nın $n$. **kuvvet**i, her biri $a$'ya eşit olan $n$ çarpanın çarpımıdır:
$$ a^n = \underbrace{a \cdot a \cdot \ldots \cdot a}_{n \text{ çarpan}}. $$
$a$ sayısına kuvvetin **taban**ı, $n$ sayısına da **üs**sü denir. $a^n$ biçimindeki ifadelere üslü ifade denir.
:::

Yani $5^3 = 5 \cdot 5 \cdot 5 = 125$ olur; taban 5, üs 3'tür. Birinci kuvvet sayının kendisidir: $a^1 = a$, tek çarpanlı bir çarpımdır. $a^n$ ifadesini “$a$ üssü $n$” ya da “$a$'nın $n$. kuvveti” diye okuruz. İkinci kuvvet $a^2$, $a$'nın karesidir; üçüncü kuvvet $a^3$ ise $a$'nın küpüdür. Bu adlar bir karenin alanından ve bir küpün hacminden gelir (@fig:exp-square-cube).

::: figure fig:exp-square-cube {fig=s15-exp-square-cube width=0.9}
(a) Kenarı 3 olan bir kare $3^2 = 9$ birim kare içerir. (b) Ayrıtı 3 olan bir küp $3^3 = 27$ birim küp içerir: 9'ar birimlik 3 katman.
:::

Üs, terimleri değil çarpanları sayar. $a + a + a$ toplamı $3a$'dır, ama $a \cdot a \cdot a$ çarpımı $a^3$'tür.

::: example ex:exp-compute
Kuvvetleri hesaplayın.

(a) $2^6 = 2 \cdot 2 \cdot 2 \cdot 2 \cdot 2 \cdot 2 = 64$.

(b) $10^4 = 10 \cdot 10 \cdot 10 \cdot 10 = 10\,000$. 10'un üssü $n$ olan kuvveti, 1 ve ardından gelen $n$ tane sıfırdır.

(c) $\left(\frac{2}{3}\right)^3 = \frac{2}{3} \cdot \frac{2}{3} \cdot \frac{2}{3} = \frac{8}{27}$.

(d) $(0.1)^3 = 0.1 \cdot 0.1 \cdot 0.1 = 0.001$.

(e) $1^{50} = 1$ ve $0^{7} = 0$, çünkü her çarpan 1'dir ya da her çarpan 0'dır.
:::

::: example ex:exp-not-power
$2 \cdot 3 \cdot 3$ ifadesi, @def:exp-power anlamında tek bir sayının kuvveti değildir, çünkü çarpanlarının hepsi eşit değildir. Bunu $2 \cdot 3^2 = 18$ diye yazabiliriz. Ayrıca $3^4$ ve $4^3$ farklı sayılardır: $3^4 = 81$ ve $4^3 = 64$. Taban ile üs yer değiştiremez.
:::

## Negatif sayıların kuvvetleri

Taban negatif olabilir. O zaman kuvvetin işareti üse bağlıdır.

::: example ex:exp-negative-base
(a) $(-2)^2 = (-2)(-2) = 4$.

(b) $(-2)^3 = (-2)(-2)(-2) = 4 \cdot (-2) = -8$.

(c) $(-2)^4 = (-8)(-2) = 16$ ve $(-2)^5 = 16 \cdot (-2) = -32$.
:::

@ex:exp-negative-base içindeki işaretler sırayla değişir: artı, eksi, artı, eksi (@fig:exp-signs). Bir sonraki önerme bunun her zaman böyle olduğunu söyler.

::: figure fig:exp-signs {fig=s15-exp-signs width=0.85}
$n = 1$ ile $5$ arasında $(n, (-2)^n)$ noktaları. Çift üsler eksenin yukarısında, tek üsler eksenin aşağısında noktalar verir. Mutlak değer her adımda iki katına çıkar.
:::

::: proposition prop:exp-sign (Bir kuvvetin işareti)
$a > 0$ olsun ve $n \ge 1$ bir doğal sayı olsun. O zaman $n$ çiftse $(-a)^n = a^n$, $n$ tekse $(-a)^n = -a^n$ olur. Özel olarak, negatif bir sayının kuvveti çift üs için pozitif, tek üs için negatiftir.
:::

::: proof
$(-a)^n$ kuvveti, $-a$ olan $n$ çarpanın çarpımıdır. Her çarpan $(-1) \cdot a$'dır. Çarpanların sırasını değiştiririz. Değişme ve birleşme özellikleri buna izin verir:
$$ (-a)^n = \underbrace{(-1) \cdot \ldots \cdot (-1)}_{n \text{ çarpan}} \cdot \underbrace{a \cdot \ldots \cdot a}_{n \text{ çarpan}} = (-1)^n a^n. $$
Şimdi $(-1)^n$'yi bulalım. $-1$ çarpanlarını ikişerli gruplayın. Her çift $(-1)(-1) = 1$ verir. $n$ çiftse bütün çarpanlar çiftler hâlindedir, bu yüzden $(-1)^n = 1$ olur. $n$ tekse bir $-1$ çarpanı artar, bu yüzden $(-1)^n = 1 \cdot (-1) = -1$ olur. Dolayısıyla çift $n$ için $(-a)^n = a^n$, tek $n$ için $(-a)^n = -a^n$ olur. Pozitif sayıların çarpımı olarak $a^n > 0$ olduğundan son cümle de çıkar.
:::

İspat ayrıca, hiçbir sayının karesinin negatif olmadığını gösterir. $a > 0$ ise $a^2 > 0$; $a < 0$ ise $a^2 = (-a)^2 > 0$; ve $0^2 = 0$. Yani her $x$ sayısı için $x^2 \ge 0$ olur ve $x^2 = 0$ yalnızca $x = 0$ için geçerlidir. Bu bilgiyi kitapta birçok kez kullanırız.

## Kuvvetler ve işlem önceliği

Bir ifadede kuvvetleri çarpımlardan ve toplamlardan önce hesaplarız. Parantez başka bir şey söylemedikçe üs yalnızca hemen önündeki simgeye aittir. Yani $2 \cdot 3^2 = 2 \cdot 9 = 18$ olur, ama $(2 \cdot 3)^2 = 6^2 = 36$ olur.

::: pitfall pit:exp-minus-square ($-3^2$ ifadesi 9'a eşit midir?)
Hayır. $-3^2$ ifadesinde üs yalnızca 3'e aittir. Önce kare alın, sonra ters işaretlisini alın: $-3^2 = -(3^2) = -9$. Parantezle $(-3)^2 = (-3)(-3) = 9$ olur. Aynı biçimde $-x^2$, $-(x^2)$ demektir. $x = -3$ için değeri $-(-3)^2 = -9$'dur, 9 değil. Bir harfin yerine negatif bir sayı koyarken onu parantez içinde yazın.
:::

::: example ex:exp-order
$x = -2$ için her ifadenin değerini bulun.

(a) $x^2 + 3x = (-2)^2 + 3(-2) = 4 - 6 = -2$.

(b) $-x^3 = -\left((-2)^3\right) = -(-8) = 8$.

(c) $(3x)^2 = (-6)^2 = 36$, ama $3x^2 = 3 \cdot 4 = 12$.

(d) $2x^4 - x = 2 \cdot 16 - (-2) = 34$.
:::

## Kuvvetleri karşılaştırmak

Tabanı 1'den büyük olan kuvvetler, üs büyüdükçe büyür: $2 < 4 < 8 < 16$. Tabanı 0 ile 1 arasında olanlar küçülür: $\frac{1}{2} > \frac{1}{4} > \frac{1}{8}$. Nedeni $a^{n+1} = a^n \cdot a$ olmasıdır. $a > 1$ ise pozitif $a^n$ sayısı 1'den büyük bir sayıyla çarpılır, bu yüzden büyür. $0 < a < 1$ ise 1'den küçük bir sayıyla çarpılır, bu yüzden küçülür.

Üsleri aynı olan kuvvetler tabanlarının sırasını izler: $0 \le x < y$ ise her $n \ge 1$ doğal sayısı için $x^n < y^n$ olur. Bunu burada $n = 2$ için ispatlarız, genel durumu @exr:exp-compare-powers ile siz ispatlarsınız. $0 \le x < y$ ise $x \cdot x \le x \cdot y < y \cdot y$ olur. İlk adım $x \le y$ ve $x \ge 0$ olduğu için, ikinci adım $x < y$ ve $y > 0$ olduğu için doğrudur. Böylece $x^2 < y^2$ olur.

::: example ex:exp-compare
$2^{10}$ ile $10^3$ sayılarından hangisi daha büyüktür? $2^{10} = 1024$ ve $10^3 = 1000$ olduğundan $2^{10}$ biraz daha büyüktür. Bilgisayar belleğinde bir kilobaytın bir zamanlar 1000 değil 1024 bayt olmasının nedeni budur: 1024, 1000'e yakın olan bir 2 kuvvetidir.
:::

::: check chk:exp-powers
1. $3^5$, $(-1)^{9}$, $\left(-\frac{1}{2}\right)^4$ ve $(0.2)^3$ değerlerini hesaplayın.
2. $-x^2 + x^3$ ifadesinin $x = -1$ ve $x = 2$ için değerini bulun.
3. $(-5)^{6}$ pozitif midir, negatif midir? Ya $-5^{6}$? Nedenini söyleyin.
4. $3^4$ ile $4^3$ sayılarından hangisi daha büyüktür?
:::
