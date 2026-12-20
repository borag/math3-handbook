---
title: Küpler ve küpkökler
source: content/S12-geometry-and-transformations/07-squares-and-roots/05-sqr-cubes.md
source_hash: "da1497a8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ayrıtı $s$ olan bir küpün hacmi $s \cdot s \cdot s = s^3$ olur. Bu, $s$'nin küpüdür, yani $s$'nin üssü 3 olan kuvvetidir. @fig:sqr-cubes, birim küplerden oluşan ve ayrıtları 1'den 4'e kadar olan küpleri gösteriyor. Ayrıtı 3 olan bir küp 3 katmandır. Her katman 3 satırdır ve her satırda 3 birim küp vardır. Bu yüzden hacmi $3^3 = 27$ olur.

::: figure fig:sqr-cubes {fig=s12-sqr-cubes width=0.85}
Ayrıtları 1, 2, 3 ve 4 olan küpler sırasıyla 1, 8, 27 ve 64 birim küp içerir.
:::

Doğal sayıların küpleri $0, 1, 8, 27, 64, 125, 216, 343, 512, 729$ ve $1000$'dir. Küpler karelerden daha hızlı büyür. Ayrıt iki katına çıkınca bir yüzün alanı 4 ile çarpılır ama hacim $2^3 = 8$ ile çarpılır.

## Negatif sayıların küpleri

Negatif bir sayının küpü negatiftir. Örneğin $(-2)^3 = (-2) \cdot (-2) \cdot (-2) = 4 \cdot (-2) = -8$ olur. İlk iki çarpan pozitif bir sayı verir, üçüncü çarpan onu yeniden negatif yapar. Yani kareler ve küpler farklı davranır. 2 ve $-2$ sayılarının karesi aynıdır ama küpleri farklıdır: 8 ve $-8$.

::: proposition prop:sqr-cube-order (Küpler sıralamayı korur)
$x < y$ olan herhangi iki sayı için $x^3 < y^3$ olur.
:::

::: proof
Üç durum vardır.

$0 \le x < y$ ise @prop:sqr-order gereği $x^2 < y^2$ olur. $x \le y$ eşitsizliğini $x^2 \ge 0$ ile, $x^2 < y^2$ eşitsizliğini de $y > 0$ ile çarpın. Bu, $x^3 = x^2 \cdot x \le x^2 \cdot y < y^2 \cdot y = y^3$ sonucunu verir.

$x < 0 \le y$ ise $x^3$ negatiftir, $y^3$ ise 0 ya da pozitiftir, bu yüzden $x^3 < y^3$ olur.

$x < y < 0$ ise $0 < -y < -x$ olur. İlk durum gereği $(-y)^3 < (-x)^3$ yani $-y^3 < -x^3$ olur. İki tarafın ters işaretlisini alın, bu eşitsizliğin yönünü çevirir: $x^3 < y^3$.
:::

## Küpkök

::: definition def:sqr-cube-root (Küpkök)
Bir $a$ sayısının **küpkök**ü, küpü $a$ olan sayıdır. Bunu $\sqrt[3]{a}$ ile yazarız. Yani $\left(\sqrt[3]{a}\right)^3 = a$ olur.
:::

Küpkökte $a$ negatif olabilir ve kökün işaretine bir koşul konmaz. Böylece $\sqrt[3]{64} = 4$, $\sqrt[3]{-27} = -3$, $\sqrt[3]{0.001} = 0.1$ ve $\sqrt[3]{\frac{8}{125}} = \frac{2}{5}$ olur. Tanım yine “o sayı” der ve bu yine bir iddiadır.

::: theorem thm:sqr-one-cube-root (Tek küpkök)
Her $a$ sayısı için $x^3 = a$ olan tam olarak bir $x$ sayısı vardır.
:::

::: proof
Böyle en çok bir sayı vardır: @prop:sqr-cube-order gereği farklı iki sayının küpleri farklıdır. En az bir sayı da vardır. $a \ge 0$ için hacmi $a$ olan bir küpün ayrıtını alın. $a < 0$ için hacmi $-a$ olan bir küpün $e$ ayrıtını alın. O zaman $(-e)^3 = -e^3 = -(-a) = a$ olur.
:::

@fig:sqr-cube-graph, $y = x^3$ grafiğini gösteriyor. Grafik soldan sağa boşluksuz yükselir ve solda 0'ın altına iner. Bu yüzden her yatay doğru grafiği tam olarak bir kez keser. $y = 8$ doğrusu grafiği $x = 2$ noktasında, $y = -8$ doğrusu ise $x = -2$ noktasında keser. 0'ın altındaki bir doğrunun $y = x^2$ grafiğini kesmediği @fig:sqr-equation ile karşılaştırın.

::: figure fig:sqr-cube-graph {fig=s12-sqr-cube-graph width=0.55}
$y = x^3$ eğrisi $y = 8$ doğrusunu bir kez, $x = 2$ noktasında, $y = -8$ doğrusunu da bir kez, $x = -2$ noktasında keser. Yani $\sqrt[3]{8} = 2$ ve $\sqrt[3]{-8} = -2$ olur.
:::

Doğal sayı olmayan bir küpkök, karekökte olduğu gibi iki doğal sayı arasında yer alır. $4^3 = 64 < 100 < 125 = 5^3$ olduğundan $\sqrt[3]{100}$ kökü 4 ile 5 arasındadır. Sıkıştırma daha fazla basamak verir: $4.6^3 = 97.336$ ve $4.7^3 = 103.823$ olduğundan $4.6 < \sqrt[3]{100} < 4.7$ olur.

::: example ex:sqr-tank (Küp biçimindeki bir deponun ayrıtı)
Küp biçimindeki bir su deposu $27\,000$ litre alıyor. Bir metreküp 1000 litredir, bu yüzden depo $27\ \text{m}^3$ alır. Ayrıtı $\sqrt[3]{27} = 3$ m olur.
:::

::: example ex:sqr-double-cube (Hacmi iki katına çıkarmak)
Bir küpün ayrıtı 1 m ve hacmi $1\ \text{m}^3$'tür. İkinci bir küpün hacmi bunun iki katı, yani $2\ \text{m}^3$ olmalıdır. Ayrıtı 2 m değil, $\sqrt[3]{2}$ m olur. Ayrıtı 2 m olan bir küpün hacmi 8 katıdır. $1.25^3 \approx 1.95$ ve $1.26^3 \approx 2.0004$ olduğundan ayrıt yaklaşık $1.26$ m olur.
:::

::: pitfall pit:sqr-cube-third (Küpkök sayının üçte biri değildir)
27'nin küpkökü 3'tür ve $27 \div 3 = 9$ olur. Yani küpkök, sayının 3'e bölünmüş hâli değildir. Aynısı karekök için de geçerlidir: $\sqrt{16} = 4$ sayısı $16 \div 2 = 8$ değildir. Her kökü kontrol edin: kökün küpü sayıyı geri vermelidir.
:::

::: check chk:sqr-cubes
1. $5^3$, $(-4)^3$ ve $0.2^3$ değerlerini hesaplayın.
2. $\sqrt[3]{125}$, $\sqrt[3]{-1}$ ve $\sqrt[3]{\frac{1}{8}}$ değerlerini bulun.
3. $\sqrt[3]{50}$ hangi iki doğal sayı arasındadır?
4. Bir küpün hacmi $216\ \text{cm}^3$'tür. Bir ayrıtının uzunluğu nedir?
:::
