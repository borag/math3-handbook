---
title: Bölümler ve kuvvetler
source: content/S18-exponentials-and-logarithms/08-laws-of-logarithms/02-logl-quotient-power.md
source_hash: "5aba8922"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çarpım toplama dönüşür. Aynı şekilde bir bölüm farka, bir kuvvet de çarpıma dönüşür. Bu iki kuralın her biri, yine bir üs kuralının tersten okunmasıdır.

## Bölüm kuralı

::: theorem thm:logl-quotient (Bölüm kuralı)
$b > 0$ ve $b \ne 1$ olsun, ayrıca $x > 0$ ve $y > 0$ olsun. O zaman şu eşitlik geçerlidir:
$$ \log_b \frac{x}{y} = \log_b x - \log_b y. $$
:::

::: proof
$x = \frac{x}{y} \cdot y$ yazın. İki çarpan da pozitiftir, bu yüzden çarpım kuralı (@thm:logl-product) $\log_b x = \log_b \frac{x}{y} + \log_b y$ verir. İki taraftan da $\log_b y$ çıkarın.
:::

Kuralı, @sec:logl-product kısmındaki gibi, doğrudan da ispatlayabiliriz. $m = \log_b x$ ve $n = \log_b y$ olsun. O zaman @thm:rexp-laws teoremine göre $\frac{x}{y} = \frac{b^m}{b^n} = b^{m - n}$ olur, bu yüzden $\log_b \frac{x}{y} = m - n$ bulunur.

::: example ex:logl-quotient (Bir bölüm)
$\log_2 96 - \log_2 3$ değerini hesap makinesi kullanmadan hesaplayın.

Bölüm kuralına göre $\log_2 96 - \log_2 3 = \log_2 \frac{96}{3} = \log_2 32 = 5$. $\log_2 96$ da $\log_2 3$ de doğal sayı değildir, ama farkları doğal sayıdır.
:::

## Kuvvet kuralı

Üçüncü kural, bir üssü logaritmanın önüne indirir.

::: theorem thm:logl-power (Kuvvet kuralı)
$b > 0$ ve $b \ne 1$ olsun, $x > 0$ olsun ve $r$ bir gerçek sayı olsun. O zaman şu eşitlik geçerlidir:
$$ \log_b \left(x^r\right) = r \log_b x. $$
:::

::: proof
$m = \log_b x$ olsun, yani $b^m = x$. Gerçek sayı üsler için kuvvetin kuvveti kuralına (@thm:rexp-laws) göre şu eşitlik geçerlidir:
$$ x^r = \left(b^m\right)^r = b^{rm}. $$
Demek ki $rm$, $b$ tabanından $x^r$ sayısını veren üstür ve $\log_b \left(x^r\right) = rm = r \log_b x$ olur.
:::

$r = k$ bir doğal sayı olduğunda kuvvet kuralı, $k$ tane eşit çarpanlı çarpım kuralıdır: $\log_b x^k = \log_b x + \dots + \log_b x = k \log_b x$. Ama teorem her gerçek $r$ için geçerlidir. $r = \frac12$ için bir karekökün logaritmasını verir, $r = -1$ için de @prop:logl-reciprocal önermesini yeniden verir.

::: example ex:logl-root (Kökler ve kuvvetler)
$\log_3 \sqrt{27}$ ve $\log 0.001^5$ değerlerini hesaplayın.

$\sqrt{27} = 27^{1/2}$ olduğundan $\log_3 \sqrt{27} = \frac12 \log_3 27 = \frac{3}{2}$ bulunur. Sonra $\log 0.001^5 = 5 \log 0.001 = 5 \cdot (-3) = -15$.
:::

@fig:logl-power, $r = 2$ için kuvvet kuralını gösteriyor. $x > 0$ için $y = \log_2 (x^2)$ grafiği, $y = \log_2 x$ grafiğinin düşey olarak 2 katına uzatılmış hâlidir.

::: figure fig:logl-power {fig=s18-logl-power width=0.75}
Kuvvet kuralı bir grafikte. $y = \log_2 (x^2)$ eğrisi ile $y = 2 \log_2 x$ eğrisi, $x > 0$ için tek bir eğridir: her $x$ değerinde $\log_2 x$ yüksekliği ikiye katlanır. Kesikli eğri $y = \log_2 x$ eğrisidir. $x = 4$ için yükseklikler 2 ve 4'tür.
:::

## Üç kural birlikte

Bu bölümün üç kuralına **logaritmanın özellikleri** denir. Tabloda bu kurallar, onları ispatlayan üs kurallarının yanında duruyor. Tabloda $b > 0$ ve $b \ne 1$'dir, $x$ ile $y$ pozitiftir ve $r$ bir gerçek sayıdır.

| logaritma kuralı | arkasındaki üs kuralı |
|---|---|
| $\log_b (xy) = \log_b x + \log_b y$ | $b^m b^n = b^{m+n}$ |
| $\log_b \frac{x}{y} = \log_b x - \log_b y$ | $\frac{b^m}{b^n} = b^{m-n}$ |
| $\log_b \left(x^r\right) = r \log_b x$ | $\left(b^m\right)^r = b^{mr}$ |

Bu üç kuralla uzun bir ifadenin logaritmasını basit terimlerin toplamına açabiliriz. Buna logaritmayı “açmak” denir.

::: example ex:logl-expand (Bir logaritmayı açmak)
$x > 0$ ve $y > 0$ için $\log_2 \dfrac{8x^3}{\sqrt{y}}$ ifadesini açın.

Önce bölüm, sonra çarpım, sonra kuvvet kuralını uygularız:
$$ \log_2 \frac{8x^3}{\sqrt{y}} = \log_2 \left(8x^3\right) - \log_2 y^{1/2} = \log_2 8 + \log_2 x^3 - \frac12 \log_2 y = 3 + 3\log_2 x - \frac12 \log_2 y. $$
:::

Ters yönde, logaritmaların bir toplamını tek bir logaritmada birleştiririz. Kurallar birer denklem olduğu için onları sağdan sola okuyabiliriz. Önce kuvvet kuralıyla bir logaritmanın önündeki her sayıyı üsse çıkarın. Sonra çarpım ve bölüm kurallarıyla birleştirin.

::: example ex:logl-combine (Logaritmaları birleştirmek)
$2\log 5 + \log 12 - \log 3$ ifadesini tek bir logaritma olarak yazın ve değerini hesaplayın.

Kuvvet kuralına göre $2 \log 5 = \log 25$ olur. Sonra şunu buluruz:
$$ \log 25 + \log 12 - \log 3 = \log \frac{25 \cdot 12}{3} = \log 100 = 2. $$
:::

## Büyük kuvvetler

Kuvvet kuralı, hesap makinesi için fazla büyük olan sayılarla ilgili soruları cevaplar.

::: example ex:logl-digits (Kaç basamaklı?)
$2^{100}$ sayısı kaç basamaklıdır? Hangi rakamla başlar?

Kuvvet kuralına göre $\log 2^{100} = 100 \log 2 \approx 30.103$. Yani $2^{100} \approx 10^{30.103} = 10^{0.103} \cdot 10^{30}$. $10^{0.103} \approx 1.27$ olduğundan sayı yaklaşık $1.27 \cdot 10^{30}$ eder. 31 basamaklıdır ve ilk rakamı 1'dir.
:::

Bölüm 1'de satranç tahtasında $2^{64} - 1$ pirinç tanesi vardı. Aynı yöntem $\log 2^{64} = 64 \log 2 \approx 19.27$ verir, yani $2^{64} \approx 1.8 \cdot 10^{19}$ olur ve bu sayı 20 basamaklıdır.

Genel olarak $N \ge 1$ bir doğal sayı olsun. $10^{k-1} \le N < 10^k$ olduğunda, yani $k - 1 \le \log N < k$ olduğunda $N$ sayısı $k$ basamaklıdır. Basamak sayısı, $\log N$ değerinin tam kısmının 1 fazlasıdır. $N = 2^n$ kuvvetleri için bu tam kısım, @fig:logl-digits içindeki resimde görüldüğü gibi $y = n \log 2$ doğrusunu izler.

::: figure fig:logl-digits {fig=s18-logl-digits width=0.75}
$n = 1, \dots, 40$ için $2^n$ sayısının basamak sayısı (noktalar). Noktalar bir merdiven çıkar, her 3 ya da 4 $n$ değerinde bir adım yükselir ve $y = n \log 2$ ile $y = n \log 2 + 1$ doğruları arasında kalır.
:::

::: check chk:logl-quotient-power
1. $\log_6 72 - \log_6 2$ değerini hesaplayın.
2. $\log_2 \sqrt[3]{16}$ ve $\log 10^{-4.5}$ değerlerini hesaplayın.
3. $x > 0$ ve $y > 0$ için $\ln \dfrac{x^2 y}{e^3}$ ifadesini açın.
4. $3 \log_2 6 - \log_2 27$ ifadesini tek bir logaritma olarak yazın ve değerini hesaplayın.
5. $3^{50}$ sayısı kaç basamaklıdır? $\log 3 \approx 0.4771$ değerini kullanın.
:::
