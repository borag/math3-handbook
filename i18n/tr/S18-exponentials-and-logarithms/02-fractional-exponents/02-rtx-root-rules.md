---
title: "Köklerle ilgili kurallar"
source: content/S18-exponentials-and-logarithms/02-fractional-exponents/02-rtx-root-rules.md
source_hash: "80165b0f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ayrıtı $s$ ve hacmi $V = s^3$ olan bir küp alın. Her ayrıtın uzunluğunu 2 katına çıkarın. Yeni küp, @fig:rtx-scale ile gösterildiği gibi eskisinin 8 kopyasından oluşur, bu yüzden hacmi $8V$ olur. Ayrıtı $2s$'dir. Demek ki $\sqrt[3]{8V} = 2\sqrt[3]{V} = \sqrt[3]{8} \cdot \sqrt[3]{V}$ olur. Bir çarpımın küpkökü, küpköklerin çarpımıdır. Bu kısımda bu kuralı ve üç kuralı daha ispatlayacağız.

::: figure fig:rtx-scale {fig=s18-rtx-scale width=0.85}
(a) Ayrıtı $s$ ve hacmi $V$ olan bir küp. (b) Ayrıtı $2s$ olan küp 8 kopyadan oluşur, bu yüzden hacmi $8V$ ve $\sqrt[3]{8V} = 2\sqrt[3]{V}$ olur.
:::

Bütün ispatlar tek bir fikre dayanır. Bir $x$ sayısının $\sqrt[n]{a}$ olduğunu göstermek için $x^n = a$ olduğunu, $n$ çift ise ayrıca $x \ge 0$ olduğunu kontrol edin. @prop:rtx-power-order gereğince başka hiçbir sayı bu koşulları sağlamaz. Bu kısımda, çift dereceli bir kök işaretinin altındaki sayılar 0 ya da pozitiftir.

## Çarpımlar ve bölümler

::: proposition prop:rtx-product (Çarpımın kökü)
$n \ge 2$ olsun. $a \ge 0$ ve $b \ge 0$ için, $n$ tek sayı ise bütün $a$ ve $b$ gerçek sayıları için şu eşitlik geçerlidir:

$$\sqrt[n]{ab} = \sqrt[n]{a} \cdot \sqrt[n]{b}.$$
:::

::: proof
$x = \sqrt[n]{a} \cdot \sqrt[n]{b}$ olsun. S15'teki $(uv)^n = u^n v^n$ kuralına göre $x^n = \left(\sqrt[n]{a}\right)^n \left(\sqrt[n]{b}\right)^n = ab$ olur. $n$ çift ise iki kök de 0 ya da pozitiftir, bu yüzden $x \ge 0$ olur. Demek ki $x$, $ab$ sayısının $n$. dereceden köküdür.
:::

::: proposition prop:rtx-quotient (Bölümün kökü)
Aynı koşullar altında ve $b \ne 0$ için $\sqrt[n]{\dfrac{a}{b}} = \dfrac{\sqrt[n]{a}}{\sqrt[n]{b}}$ olur.
:::

::: proof
$x = \frac{\sqrt[n]{a}}{\sqrt[n]{b}}$ olsun. O zaman $\left(\frac{u}{v}\right)^n = \frac{u^n}{v^n}$ kuralına göre $x^n = \frac{a}{b}$ olur ve $n$ çift ise $x \ge 0$ olur.
:::

Bunlar, S15'teki @prop:surd-product ve @prop:surd-quotient önermelerinin her derece için geçerli hâlidir. Onları orada olduğu gibi, kökün içinden tam bir kuvveti dışarı almak için kullanırız.

::: example ex:rtx-simplify
\(a) $\sqrt[3]{54}$, (b) $\sqrt[4]{48}$, (c) $\sqrt[3]{-250}$ ve (d) $\sqrt[3]{16} + \sqrt[3]{54}$ ifadelerini sadeleştirin.

(a) $54 = 27 \cdot 2$ olduğundan $\sqrt[3]{54} = \sqrt[3]{27} \cdot \sqrt[3]{2} = 3\sqrt[3]{2}$ olur.

(b) $48 = 16 \cdot 3$ olduğundan $\sqrt[4]{48} = 2\sqrt[4]{3}$ olur.

(c) $-250 = (-125) \cdot 2$ olduğundan $\sqrt[3]{-250} = -5\sqrt[3]{2}$ olur.

(d) $\sqrt[3]{16} = 2\sqrt[3]{2}$ ve $\sqrt[3]{54} = 3\sqrt[3]{2}$. Bunlar benzer köklü ifadelerdir: dereceleri ve kökün altındaki sayılar aynıdır. Bu yüzden toplam $5\sqrt[3]{2}$ olur.
:::

S15'teki gibi, bir köklü ifade şu üç koşulu sağlıyorsa en sade biçimdedir: kök içindeki sayının, 1'den büyük bir doğal sayının $n$. kuvveti olan bir çarpanı yoktur; paydada kök yoktur; kökün derecesi küçültülemez.

::: example ex:rtx-denominator
$\dfrac{6}{\sqrt[3]{2}}$ ifadesini paydasında kök kalmayacak biçimde yazın (paydayı rasyonel yapın).

Paydada kökün altında bir küp elde etmemiz gerekir. Payı ve paydayı $\sqrt[3]{4}$ ile çarpın: o zaman $\sqrt[3]{2} \cdot \sqrt[3]{4} = \sqrt[3]{8} = 2$ olur. Demek ki $\dfrac{6}{\sqrt[3]{2}} = \dfrac{6\sqrt[3]{4}}{2} = 3\sqrt[3]{4}$ olur. $\sqrt[3]{2}$ ile çarpmak yetmez, çünkü $\sqrt[3]{2} \cdot \sqrt[3]{2} = \sqrt[3]{4}$ bir doğal sayı değildir.
:::

## Bir kökün kökü (iç içe kökler) ve bir kökün kuvveti

81'in karekökünün karekökü kaçtır? $\sqrt{9} = 3$ olur, bu da $\sqrt[4]{81}$'e eşittir. @fig:rtx-root-root bunu arka arkaya iki makine olarak gösterir.

::: figure fig:rtx-root-root {fig=s18-rtx-root-root width=0.85}
Arka arkaya iki karekök makinesi, bir dördüncü dereceden kök makinesinin işini yapar: $81 \to 9 \to 3$ ve $81 \to 3$. Aynı biçimde, bir küpkökten sonra gelen karekök bir altıncı dereceden köktür: $64 \to 4 \to 2$.
:::

::: proposition prop:rtx-root-root (Bir kökün kökü)
$m, n \ge 2$ doğal sayılar ve $a \ge 0$ olsun. O zaman $\sqrt[m]{\sqrt[n]{a}} = \sqrt[mn]{a}$ olur.
:::

::: proof
$x = \sqrt[m]{\sqrt[n]{a}}$ olsun. O zaman $x \ge 0$ ve $x^{mn} = \left(x^m\right)^n = \left(\sqrt[n]{a}\right)^n = a$ olur. Demek ki $x$, $a$ sayısının $mn$. dereceden köküdür.
:::

::: proposition prop:rtx-power-root (Bir kökün kuvveti)
$n \ge 2$ bir doğal sayı ve $m$ bir tam sayı olsun. $a \ge 0$ olsun, $m \le 0$ ise $a > 0$ olsun. O zaman $\left(\sqrt[n]{a}\right)^m = \sqrt[n]{a^m}$ olur.
:::

::: proof
$x = \left(\sqrt[n]{a}\right)^m$ olsun. O zaman $x \ge 0$ olur ve tam sayı üsler için $\left(u^m\right)^n = u^{mn} = \left(u^n\right)^m$ kuralına göre $x^n = \left(\left(\sqrt[n]{a}\right)^n\right)^m = a^m$ olur. Demek ki $x$, $a^m$ sayısının $n$. dereceden köküdür.
:::

Böylece $\left(\sqrt[3]{8}\right)^2 = 2^2 = 4$ ve $\sqrt[3]{8^2} = \sqrt[3]{64} = 4$ olur. Elle hesaplarken ilk yol daha kolaydır: önce kökü alın, böylece küçük sayılarla çalışırsınız.

## Toplamlar farklıdır

::: pitfall pit:rtx-sum ($\sqrt[3]{8 + 27} = \sqrt[3]{8} + \sqrt[3]{27}$ midir?)
Hayır. Kurallar çarpımlar ve bölümler içindir. Burada $\sqrt[3]{8} + \sqrt[3]{27} = 2 + 3 = 5$ olur, ama $5^3 = 125$'tir, 35 değil. Gerçekte $\sqrt[3]{35} \approx 3.27$'dir. @fig:rtx-sum-pitfall bunu gösterir: iki küpün toplamı kadar hacmi olan bir küp, ayrıtları toplanarak elde edilen küpten çok daha küçüktür.
:::

::: figure fig:rtx-sum-pitfall {fig=s18-rtx-sum-pitfall width=0.9}
(a) Ayrıtları 2 ve 3, hacimleri 8 ve 27 olan iki küp. (b) Hacmi $8 + 27 = 35$ olan tek bir küpün ayrıtı $\sqrt[3]{35} \approx 3.27$'dir, $2 + 3 = 5$ değil. Kesikli kare, 5 uzunluğundaki ayrıtı gösterir.
:::

::: check chk:rtx-root-rules
1. $\sqrt[3]{40}$, $\sqrt[4]{162}$ ve $\sqrt[5]{-64}$ ifadelerini sadeleştirin.
2. $\sqrt[3]{4} \cdot \sqrt[3]{16}$ ve $\dfrac{\sqrt[4]{48}}{\sqrt[4]{3}}$ değerlerini hesaplayın.
3. $\sqrt{\sqrt[3]{5}}$ ifadesini tek bir kök olarak yazın ve $\left(\sqrt[5]{32}\right)^3$ değerini hesaplayın.
4. $\dfrac{10}{\sqrt[3]{5}}$ ifadesini paydasında kök kalmayacak biçimde yazın.
:::
