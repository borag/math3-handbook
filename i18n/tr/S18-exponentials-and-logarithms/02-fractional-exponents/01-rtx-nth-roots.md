---
title: "Her dereceden kökler"
source: content/S18-exponentials-and-logarithms/02-fractional-exponents/01-rtx-nth-roots.md
source_hash: "05afabd1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S12, Bölüm 7'de [[cube-root|küpkök]] ile tanıştınız. Her $a$ gerçek sayısının tek bir küpkökü $\sqrt[3]{a}$ vardır (@thm:sqr-one-cube-root). Bu, $a$ negatif olduğunda da geçerlidir: $\sqrt[3]{-8} = -2$. Küpkök alma, küp almanın ters işlemidir. Karekök alma ise yalnızca $x \ge 0$ için kare almanın ters işlemidir: $\sqrt{(-3)^2} = 3$ olur. Dördüncü kuvvetin, beşinci kuvvetin ve bütün yüksek kuvvetlerin de kökleri vardır. Dördüncü kuvveti 81 olan sayı hangisidir? Hem 3 hem $-3$. Beşinci kuvveti $-32$ olan sayı hangisidir? Yalnızca $-2$. Çift kuvvetler kareler gibi, tek kuvvetler küpler gibi davranır. @fig:rtx-even-odd bunun nedenini gösterir.

::: figure fig:rtx-even-odd {fig=s18-rtx-even-odd width=1}
(a) $y = x^2$ ve $y = x^4$ çift kuvvetleri. Bunlar $y$ eksenine göre simetriktir ve $c > 0$ olmak üzere $y = c$ doğrusu her biriyle iki noktada kesişir. (b) $y = x^3$ ve $y = x^5$ tek kuvvetleri. Bunlar soldan sağa yükselir ve her yatay doğru her biriyle bir noktada kesişir.
:::

## Pozitif sayılarda kuvvet almak sıralamayı korur

::: proposition prop:rtx-power-order (Pozitif sayılarda kuvvet almak sıralamayı korur)
$n \ge 1$ bir doğal sayı olsun.

1. $0 \le a < b$ ise $a^n < b^n$ olur.
2. $n$ tek sayı ve $a < b$ ise bütün $a$ ve $b$ gerçek sayıları için $a^n < b^n$ olur.
3. $n$ çift ise her $a$ gerçek sayısı için $(-a)^n = a^n$ olur.
:::

::: proof
1. $n = 1$ için ispatlanacak bir şey yoktur. Bir $k$ için $a^k < b^k$ olsun. Bu eşitsizliği $a \ge 0$ ile, $a < b$ eşitsizliğini de $b^k > 0$ ile çarpın. $a^{k+1} \le a b^k < b^{k+1}$ elde ederiz. Böylece önerme $k$'den $k + 1$'e geçer ve her $n$ için geçerli olur.
2. $0 \le a < b$ ise 1. maddeyi kullanın. $a < b \le 0$ ise $0 \le -b < -a$ olur, bu yüzden 1. maddeden $(-b)^n < (-a)^n$ bulunur. $n$ tek sayı olduğunda bu, $-b^n < -a^n$ demektir, yani $a^n < b^n$. $a < 0 < b$ ise $a^n < 0 < b^n$ olur, çünkü üssü tek sayı olan kuvvet, tabanının işaretini taşır.
3. $(-a)^n = (-1)^n a^n$ ve çift $n$ için $(-1)^n = 1$ olur.
:::

Önermenin 1. maddesi, $x \mapsto x^n$ fonksiyonunun $x \ge 0$ sayıları üzerinde [[increasing-function|artan fonksiyon]] olduğunu söyler. Yani sıfır ya da pozitif olan, birbirinden farklı iki sayının $n$. kuvvetleri hiçbir zaman eşit olmaz. Bir sonraki kısmın bütün kuralları bu tek sonuçtan çıkar.

## $n$. dereceden kök

::: definition def:rtx-nth-root ($n$. dereceden kök)
$n \ge 2$ bir doğal sayı olsun.

1. $a \ge 0$ için $a$'nın **n. dereceden kök**ü, sıfır ya da pozitif olan ve $n$. kuvveti $a$ olan sayıdır.
2. $n$ tek sayı ve $a$ herhangi bir gerçek sayı ise $a$'nın $n$. dereceden kökü, $n$. kuvveti $a$ olan gerçek sayıdır.

Bunu $\sqrt[n]{a}$ diye yazarız. $n$ sayısına **kökün derecesi** denir. $\sqrt[4]{5}$ ya da $2\sqrt[3]{x}$ gibi kök işareti içeren bir ifadeye **köklü ifade** denir.
:::

$n = 2$ için $\sqrt[2]{a}$ yerine $\sqrt{a}$ yazarız: bu, S15'teki kareköktür. $n = 3$ için S12'deki küpkökü elde ederiz. @prop:rtx-power-order gereğince böyle bir sayıdan yalnızca bir tane vardır. Karekökte olduğu gibi, varlığı gerçek sayı doğrusundan gelir. $n$ çift ve $a < 0$ ise $\sqrt[n]{a}$ gerçek sayı belirtmez, çünkü çift kuvvet hiçbir zaman negatif olmaz.

$n$ tek sayı ise $-\sqrt[n]{a}$ sayısının $n$. kuvveti $-a$ olur, bu yüzden $\sqrt[n]{-a} = -\sqrt[n]{a}$ olur. Böylece $\sqrt[4]{81} = 3$, $\sqrt[5]{-32} = -2$, $\sqrt[6]{1\,000\,000} = 10$ ve $\sqrt[4]{\frac{1}{16}} = \frac{1}{2}$ olur. $\sqrt[4]{-16}$ gerçek sayı belirtmez.

## $x^n = c$ denklemi

::: proposition prop:rtx-equation ($x^n = c$ denkleminin çözümleri)
$n \ge 2$ bir doğal sayı ve $c$ bir gerçek sayı olsun.

1. $n$ tek sayı ise $x^n = c$ denkleminin yalnızca bir çözümü vardır: $x = \sqrt[n]{c}$.
2. $n$ çift ve $c > 0$ ise iki çözümü vardır: $x = \sqrt[n]{c}$ ve $x = -\sqrt[n]{c}$.
3. $n$ çift ve $c = 0$ ise tek çözümü $x = 0$'dır. $n$ çift ve $c < 0$ ise çözümü yoktur.
:::

::: proof
1. $\sqrt[n]{c}$ sayısı tanımı gereği bir çözümdür. @prop:rtx-power-order önermesinin 2. maddesine göre birbirinden farklı iki sayının üssü tek sayı olan kuvvetleri farklıdır. Yani başka çözüm yoktur.
2. $r = \sqrt[n]{c} > 0$ olsun. O zaman $r^n = c$ ve @prop:rtx-power-order önermesinin 3. maddesine göre $(-r)^n = r^n = c$ olur. $x$ herhangi bir çözümse $|x|^n = x^n = c$ ve $|x| \ge 0$ olur. Önerme 2.1'in 1. maddesine göre $|x| = r$ olur. Yani $x = r$ ya da $x = -r$.
3. $x \ne 0$ ise çift $n$ için $x^n = |x|^n > 0$ olur. Yani $x^n = 0$ yalnızca $x = 0$ için, $x^n = c < 0$ ise hiçbir zaman sağlanmaz.
:::

Bu, S15'teki @prop:surd-square-equation önermesinin bütün çift $n$ için biçimidir. @fig:rtx-count, çift $n$ için üç durumu gösterir.

::: figure fig:rtx-count {fig=s18-rtx-count width=0.75}
$y = x^4$ grafiği ile $y = 2$, $y = 0$ ve $y = -1$ doğruları. Bu doğrular grafikle sırasıyla iki noktada ve bir noktada kesişir, sonuncusu hiç kesişmez. Yani $x^4 = 2$ denkleminin $\pm\sqrt[4]{2}$ olmak üzere iki çözümü, $x^4 = 0$ denkleminin bir çözümü vardır, $x^4 = -1$ denkleminin ise çözümü yoktur.
:::

::: example ex:rtx-nth-equations
\(a) $x^4 = 81$, (b) $x^5 + 32 = 0$, (c) $x^6 = -64$ ve (d) $3x^4 = 48$ denklemlerini çözün.

(a) 4 çifttir ve $81 > 0$ olur, bu yüzden $x = 3$ ya da $x = -3$.

(b) $x^5 = -32$ ve 5 tek sayıdır, bu yüzden $x = \sqrt[5]{-32} = -2$.

(c) 6 çifttir ve $-64 < 0$ olur. Çözüm yoktur.

(d) $x^4 = 16$, bu yüzden $x = 2$ ya da $x = -2$.
:::

## Bir kuvvetin kökü

S15'te $\sqrt{a^2} = |a|$ olduğunu ispatlamıştınız. Aynısı her çift derece için geçerlidir. Tek derece için mutlak değer gerekmez.

::: proposition prop:rtx-root-of-power (Bir kuvvetin kökü)
$n \ge 2$ bir doğal sayı ve $a$ bir gerçek sayı olsun. $n$ çift ise $\sqrt[n]{a^n} = |a|$ olur. $n$ tek ise $\sqrt[n]{a^n} = a$ olur.
:::

::: proof
$n$ çift sayı ise $|a|$ sayısı sıfır ya da pozitiftir ve @prop:rtx-power-order önermesinin 3. maddesine göre $|a|^n = a^n$ olur. Yani $|a|$, $a^n$'nin $n$. dereceden köküdür. $n$ tek sayı ise $a$ sayısının $n$. kuvveti $a^n$'dir ve $n$. dereceden kök yalnızca bir tanedir.
:::

Böylece $\sqrt[4]{(-3)^4} = 3$ olur, $-3$ değil. Buna karşılık $\sqrt[3]{(-3)^3} = -3$.

::: check chk:rtx-nth-roots
1. $\sqrt[4]{625}$, $\sqrt[5]{-1}$, $\sqrt[3]{-\frac{64}{27}}$ ve $\sqrt[6]{0.000001}$ değerlerini hesaplayın.
2. Bunlardan hangileri gerçek sayı belirtir: $\sqrt[4]{-1}$, $\sqrt[7]{-1}$, $\sqrt[8]{0}$?
3. $x^4 = 625$, $x^3 = -0.008$ ve $x^8 + 1 = 0$ denklemlerini çözün.
4. Her $x$ gerçek sayısı için $\sqrt[6]{x^6}$ ve $\sqrt[5]{x^5}$ ifadelerini sadeleştirin.
:::
