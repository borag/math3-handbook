---
title: Karekökler için kurallar
source: content/S12-geometry-and-transformations/07-squares-and-roots/04-sqr-rules.md
source_hash: "a3ba8810"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\sqrt{36 \cdot 49}$ değerini nasıl bulursunuz? $36 \cdot 49 = 1764$ hesaplayıp bu sayının karekökünü arayabilirsiniz. Ama daha kısa bir yol var: $\sqrt{36} \cdot \sqrt{49} = 6 \cdot 7 = 42$ ve $42^2 = 1764$. Bu, genel bir kuralın bir örneğidir.

## Çarpımın karekökü

::: theorem thm:sqr-product (Çarpımın karekökü)
$a \ge 0$ ve $b \ge 0$ olsun. O zaman $\sqrt{ab} = \sqrt{a} \cdot \sqrt{b}$ olur.
:::

::: proof
@thm:sqr-one-root sonucunu kullanırız: $\sqrt{a} \cdot \sqrt{b}$ sayısının 0 ya da pozitif olduğunu ve karesinin $ab$ olduğunu göstereceğiz. İki karekök de 0 ya da pozitiftir, bu yüzden çarpımları da 0 ya da pozitiftir. Karesi şudur:
$$
\left(\sqrt{a} \cdot \sqrt{b}\right)^2 = \sqrt{a} \cdot \sqrt{b} \cdot \sqrt{a} \cdot \sqrt{b} = \left(\sqrt{a}\right)^2 \cdot \left(\sqrt{b}\right)^2 = a \cdot b.
$$
Karesi $ab$ olan, 0 ya da pozitif yalnızca bir sayı vardır ve bu sayı $\sqrt{ab}$ sayısıdır. Demek ki $\sqrt{ab} = \sqrt{a} \cdot \sqrt{b}$ olur.
:::

@fig:sqr-product kuralı karolarla gösteriyor. Kenarı 6 olan bir kare, 3 satırdır ve her satırda 3 karo vardır. Her karo, kenarı 2 olan bir karedir. Alan $4 \cdot 9 = 36$, kenar ise $2 \cdot 3 = 6$ olur. Böylece $\sqrt{4 \cdot 9} = \sqrt{4} \cdot \sqrt{9}$ bulunur.

::: figure fig:sqr-product {fig=s12-sqr-product width=0.5}
Alanı 4 olan dokuz karo, alanı $4 \cdot 9 = 36$ olan bir kare oluşturur. Kenarı $2 \cdot 3 = 6$ olur.
:::

Kural iki yönde de işler. Soldan sağa okununca büyük bir kökü küçük köklere böler. Sağdan sola okununca iki kökü tek köke birleştirir.

::: example ex:sqr-product (Çarpım kuralını kullanın)
1. $\sqrt{1600} = \sqrt{16 \cdot 100} = \sqrt{16} \cdot \sqrt{100} = 4 \cdot 10 = 40$.
2. $\sqrt{2} \cdot \sqrt{8} = \sqrt{16} = 4$. Oysa ne $\sqrt{2}$ ne de $\sqrt{8}$ bir doğal sayıdır.
3. $\sqrt{50} = \sqrt{25 \cdot 2} = 5\sqrt{2}$. $\sqrt{2} \approx 1.414$ ile bu, $\sqrt{50} \approx 7.07$ verir.
4. $\sqrt{3^4 \cdot 7^2} = \sqrt{3^4} \cdot \sqrt{7^2} = 3^2 \cdot 7 = 63$, çünkü $\left(3^2\right)^2 = 3^4$.
:::

Son örnek, bir sayının kare sayı olup olmadığını anlamanın bir yolunu gösterir. Bir doğal sayıyı asal çarpanlarının çarpımı olarak yazın. Her asal çarpan çift sayıda geçiyorsa sayı bir karedir ve her üssü yarıya bölerek kökünü bulursunuz. Örneğin $576 = 2^6 \cdot 3^2$ olduğundan $\sqrt{576} = 2^3 \cdot 3 = 24$ olur.

## Bölümün karekökü

::: proposition prop:sqr-quotient (Bölümün karekökü)
$a \ge 0$ ve $b > 0$ olsun. O zaman $\sqrt{\dfrac{a}{b}} = \dfrac{\sqrt{a}}{\sqrt{b}}$ olur.
:::

::: proof
$\sqrt{a} \ge 0$ ve $\sqrt{b} > 0$ olduğundan $\frac{\sqrt{a}}{\sqrt{b}}$ sayısı 0 ya da pozitiftir. Karesi $\frac{\left(\sqrt{a}\right)^2}{\left(\sqrt{b}\right)^2} = \frac{a}{b}$ olur. @thm:sqr-one-root sonucuna göre bu sayı $\sqrt{\frac{a}{b}}$ sayısıdır.
:::

Böylece $\sqrt{\frac{9}{25}} = \frac{3}{5}$ ve $\sqrt{0.49} = \sqrt{\frac{49}{100}} = \frac{7}{10} = 0.7$ olur.

## Toplamın karekökü

Toplam için böyle bir kural yoktur. @fig:sqr-sum-not, $\sqrt{9} + \sqrt{16}$ ile $\sqrt{9 + 16}$ değerlerini karşılaştırıyor. Alanları 9 ve 16 olan karelerin kenarları yan yana $3 + 4 = 7$ eder. Alanı $9 + 16 = 25$ olan tek bir karenin kenarı 5'tir. Yani $\sqrt{9 + 16} = 5$ ama $\sqrt{9} + \sqrt{16} = 7$ olur.

::: figure fig:sqr-sum-not {fig=s12-sqr-sum-not width=0.75}
(a) Alanları 9 ve 16 olan karelerin kenarları 3 ve 4'tür, toplam 7. (b) Alanı 25 olan karenin kenarı 5'tir ve bu, 7'den azdır.
:::

::: pitfall pit:sqr-sum (Toplamın karekökü)
Bir toplamın karekökü, köklerin toplamı değildir: $\sqrt{a + b}$ ifadesi $\sqrt{a} + \sqrt{b}$ ifadesine eşit değildir. Bir kuralın yanlış olduğunu göstermek için tek bir örnek yeter ve $\sqrt{9 + 16} = 5 \ne 7$ böyle bir örnektir. Bu hatayla Bölüm 9'da, bir dik üçgenin kenarlarında yeniden karşılaşacaksınız (@pit:pyth-sum).
:::

## x kare eşittir c denklemi

Hangi $x$ sayıları için $x^2 = 4$ olur? 2 ve $-2$ sayıları olur. @fig:sqr-equation, $y = x^2$ grafiğini ve $c$ yüksekliğindeki bir doğruyu gösteriyor. $x^2 = c$ denkleminin çözümleri, doğrunun eğriyi kestiği yerlerdir.

::: figure fig:sqr-equation {fig=s12-sqr-equation width=0.9}
(a) $y = 4$ doğrusu eğriyi $x = -2$ ve $x = 2$ noktalarında iki kez keser. (b) $y = 0$ doğrusu eğriye $x = 0$ noktasında bir kez değer. (c) $y = -1$ doğrusu eğriyi kesmez.
:::

::: theorem thm:sqr-equation (x kare eşittir c denklemi)
1. $c > 0$ ise $x^2 = c$ denkleminin tam olarak iki çözümü vardır: $x = \sqrt{c}$ ve $x = -\sqrt{c}$.
2. $c = 0$ ise tam olarak bir çözümü vardır: $x = 0$.
3. $c < 0$ ise çözümü yoktur.
:::

::: proof
$c \ge 0$ olsun. $x^2 = c$ ise @prop:sqr-root-abs sonucuna göre $|x| = \sqrt{x^2} = \sqrt{c}$ olur. Yani $x = \sqrt{c}$ ya da $x = -\sqrt{c}$ olur. İki sayı da birer çözümdür, çünkü $\left(\sqrt{c}\right)^2 = c$ ve $\left(-\sqrt{c}\right)^2 = c$ olur. $c > 0$ için bu sayılar farklıdır, çünkü $\sqrt{c} > 0$ olur. $c = 0$ için ikisi de 0'dır. $c < 0$ ise @prop:sqr-square-nonneg sonucuna göre karesi $c$ olan hiçbir sayı yoktur.
:::

::: example ex:sqr-equation (Kareli denklemleri çözün)
1. $x^2 = 81$ denkleminden $x = 9$ ya da $x = -9$ bulunur.
2. $2x^2 = 50$ denkleminden $x^2 = 25$ olur, yani $x = 5$ ya da $x = -5$ bulunur.
3. $x^2 + 7 = 3$ denkleminden $x^2 = -4$ olur. Çözüm yoktur.
4. Kare biçimindeki bir karonun alanı $0.09\ \text{m}^2$ olsun. Kenarı $s$, $s^2 = 0.09$ denklemini sağlar, yani $s = 0.3$ ya da $s = -0.3$ olur. Bir kenar negatif olmaz, bu yüzden kenar $0.3$ m, yani 30 cm olur.
:::

::: check chk:sqr-rules
1. $\sqrt{25 \cdot 64}$ ve $\sqrt{3} \cdot \sqrt{12}$ değerlerini hesaplayın.
2. $\sqrt{\frac{16}{81}}$ ve $\sqrt{0.0025}$ değerlerini hesaplayın.
3. $\sqrt{36 + 64} = 6 + 8$ doğru mu? İki tarafı da hesaplayın.
4. $x^2 = 121$, $x^2 = 0$ ve $3x^2 = -12$ denklemlerini çözün.
:::
