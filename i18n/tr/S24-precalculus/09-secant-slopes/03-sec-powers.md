---
title: "Kuvvetlerin ve köklerin eğimleri"
source: content/S24-precalculus/09-secant-slopes/03-sec-powers.md
source_hash: "810d9bd0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y = x^3$ grafiği $(2, 8)$ noktasında ne kadar diktir? $h \ne 0$ adımı için kesenin eğimi şöyledir:
$$ \frac{(2 + h)^3 - 8}{h} = \frac{12h + 6h^2 + h^3}{h} = 12 + 6h + h^2. $$
$h = 0.1$ için bu değer $12.61$, $h = -0.1$ için $11.41$, $h = \pm 0.01$ için de $12.0601$ ve $11.9401$'dir. $h_n \to 0$ ise @thm:sql-rules gereğince $6h_n \to 0$ ve $h_n^2 \to 0$ olur, bu yüzden eğimler 12'ye yakınsar. Eğim 12'dir. Aynı adımlar her kuvvet için işe yarar. Yalnızca $(2 + h)^3$ açılımının yerine S21'deki binom teoremi kullanılır.

## Doğal sayı kuvvetler

::: theorem thm:sec-power (Bir kuvvetin eğimi)
$n \ge 1$ bir doğal sayı olsun. $y = x^n$ grafiğinin $(a, a^n)$ noktasındaki eğimi $n a^{n-1}$'dir.
:::

::: proof
$n = 1$ için $y = x$ doğrusunun her kesen doğrusu doğrunun kendisidir ve eğimi $1 = 1 \cdot a^0$'dır. $n \ge 2$ olsun. [[binomial-theorem-school|Binom teoremi]] gereği
$$ (a + h)^n = a^n + n a^{n-1} h + \binom{n}{2} a^{n-2} h^2 + \dots + h^n. $$
$a^n$'yi çıkarın ve $h \ne 0$ sayısına bölün:
$$ \frac{(a + h)^n - a^n}{h} = n a^{n-1} + h \left( \binom{n}{2} a^{n-2} + \binom{n}{3} a^{n-3} h + \dots + h^{n-2} \right). $$
$h_k \ne 0$ olsun ve $k \to \infty$ iken $h_k \to 0$ olsun. $j \ge 1$ için her $h_k^j$ kuvveti çarpma kuralı gereğince 0'a yakınsar. Bu yüzden toplam kuralları gereğince parantezin içi $\binom{n}{2} a^{n-2}$'ye yakınsar. O zaman $h_k$ çarpı parantez, $0 \cdot \binom{n}{2} a^{n-2} = 0$'a yakınsar ve kesen eğimleri $n a^{n-1}$'e yakınsar.
:::

İspat, limitten daha fazlasını gösterir. Kesenin eğimi, $n a^{n-1}$ sayısı artı $h$ çarpanı olan bir terimdir. Küçülen adımın ortadan kaldırdığı terim de budur. @fig:sec-powers, $x^n$ fonksiyonunun eğiminin $n$ olduğu $(1, 1)$ noktasındaki teğetleri gösteriyor.

::: figure fig:sec-powers {fig=s24-sec-powers width=0.95}
(a) $y = x^2$, $y = x^3$ ve $y = x^4$ grafiklerinin hepsi $(1, 1)$ noktasından geçer. Oradaki kesik çizgili teğetlerinin eğimleri 2, 3 ve 4'tür. (b) $y = \sqrt x$ ve $y = \frac1x$ grafikleri de $(1, 1)$ noktasından geçer ve teğetlerinin eğimleri $\frac12$ ve $-1$'dir.
:::

::: pitfall pit:sec-binomial (Bir toplamın kuvveti)
$(a + h)^n$ ifadesi $a^n + h^n$ değildir. Bu hatayla $x^n$ fonksiyonunun kesen eğimi $\frac{h^n}{h} = h^{n-1}$ olurdu. Bu da $n \ge 2$ için 0'a yakınsar ve her kuvvet her yerde yatay olurdu. Eğimi taşıyan, binom teoremindeki ortadaki terimlerdir.
:::

## Toplamlar ve katlar

Bir polinom, kuvvetlerin katlarının toplamıdır, bu yüzden bir kurala daha ihtiyacımız var.

::: proposition prop:sec-sum-rule (Toplamların ve katların eğimleri)
$f$ ve $g$ grafiklerinin $x = a$ noktasındaki eğimleri $p$ ve $q$ olsun ve $c$ bir sayı olsun. O zaman $f + g$ grafiğinin $a$ noktasındaki eğimi $p + q$'dur ve $cf$ grafiğinin eğimi $cp$'dir. Sabit bir fonksiyonun eğimi her yerde 0'dır.
:::

::: proof
$h \ne 0$ için $f + g$ fonksiyonunun kesen eğimi şudur:
$$ \frac{f(a + h) + g(a + h) - f(a) - g(a)}{h} = \frac{f(a + h) - f(a)}{h} + \frac{g(a + h) - g(a)}{h}, $$
bu da $f$ ve $g$ fonksiyonlarının kesen eğimlerinin toplamıdır. Sıfırdan farklı adımların $h_n \to 0$ dizisi için iki parça $p$ ve $q$'ya yakınsar ve @thm:sql-rules içindeki toplam kuralı $p + q$ sonucunu verir. $cf$ için kesen eğimi, $f$ fonksiyonunun kesen eğiminin $c$ katıdır ve katlar kuralı $cp$ sonucunu verir. Sabit bir fonksiyonda her kesen yataydır ve eğimi 0'dır.
:::

::: example ex:sec-cubic (Bir kübiğin teğeti)
$f(x) = x^3 - 3x$ olsun. @thm:sec-power ve @prop:sec-sum-rule gereğince grafiğinin $x = a$ noktasındaki eğimi $3a^2 - 3$'tür. $(2, 2)$ noktasında eğim $3 \cdot 4 - 3 = 9$'dur ve teğet $y = 2 + 9(x - 2)$, yani $y = 9x - 16$ doğrusudur. $x = 1$ ve $x = -1$ noktalarında eğim 0'dır ve oradaki teğetler yataydır.
:::

## Çarpmaya göre ters ve karekök

$\frac1x$ ve $\sqrt x$ için S21'de bir binom teoremi yoktur ama kesen eğimi başka bir yolla sadeleşir.

::: proposition prop:sec-reciprocal (1 bölü x'in eğimi)
$a \ne 0$ olsun. $y = \frac1x$ grafiğinin $\left(a, \frac1a\right)$ noktasındaki eğimi $-\frac{1}{a^2}$'dir.
:::

::: proof
$a$ çevresinde 0'ı içermeyen açık bir aralık alın. Bu aralıkta $a + h$ olacak şekilde bir $h \ne 0$ adımı için kesirleri ortak paydaya getirin:
$$ \frac{1}{h}\left(\frac{1}{a + h} - \frac{1}{a}\right) = \frac{1}{h} \cdot \frac{a - (a + h)}{a(a + h)} = -\frac{1}{a(a + h)}. $$
$h_n \to 0$ ise $a(a + h_n) \to a^2 \ne 0$ olur ve @thm:sql-rules içindeki bölüm kuralı $-\frac{1}{a(a + h_n)} \to -\frac{1}{a^2}$ sonucunu verir.
:::

::: proposition prop:sec-root (Karekökün eğimi)
$a > 0$ olsun. $y = \sqrt x$ grafiğinin $(a, \sqrt a)$ noktasındaki eğimi $\frac{1}{2\sqrt a}$'dır.
:::

::: proof
$a + h > 0$ olacak şekilde bir $h \ne 0$ adımı için kesen eğiminin payını ve paydasını $\sqrt{a + h} + \sqrt a$ eşleniğiyle çarpın. [[difference-of-squares|İki kare farkı]] şunu verir:
$$ \frac{\sqrt{a + h} - \sqrt a}{h} = \frac{(a + h) - a}{h\left(\sqrt{a + h} + \sqrt a\right)} = \frac{1}{\sqrt{a + h} + \sqrt a}. $$
$h_n \to 0$ ise $a + h_n \to a$ olur ve @prop:sql-inside gereğince $\sqrt{a + h_n} \to \sqrt a$ olur. Payda $2\sqrt a > 0$ değerine yakınsar ve bölüm kuralı $\frac{1}{2\sqrt a}$ eğimini verir.
:::

Bu iki sonuç @thm:sec-power içindeki kurala uyar. $n = -1$ ile $n a^{n-1}$ kuralı $-a^{-2} = -\frac{1}{a^2}$ verir, $n = \frac12$ ile de $\frac12 a^{-1/2} = \frac{1}{2\sqrt a}$ verir. N1, kuralı her gerçek üs için ispatlar.

$a = 0$ noktasında karekökün eğimi yoktur. Kesen eğimleri $h > 0$ için $\frac{\sqrt h}{h} = \frac{1}{\sqrt h}$'dir ve $h$ küçüldükçe sınırsız büyür: grafik orijinden dik biçimde, $y$ ekseni boyunca yukarı çıkar. Oradaki teğet düşeydir ve düşey bir doğrunun eğimi yoktur.

::: check chk:sec-powers
1. $y = x^5$ fonksiyonunun $(-1, -1)$ ve $(2, 32)$ noktalarındaki eğimini bulun.
2. $y = x^3 - 2x^2 + 4$ fonksiyonunun $x = 2$ olan noktadaki teğet doğrusunu bulun.
3. $y = \frac1x$ fonksiyonunun $\left(2, \frac12\right)$ noktasındaki ve $y = \sqrt x$ fonksiyonunun $(9, 3)$ noktasındaki eğimini bulun.
4. $y = x^3 - 12x$ grafiğinin yatay teğeti nerede vardır?
:::
