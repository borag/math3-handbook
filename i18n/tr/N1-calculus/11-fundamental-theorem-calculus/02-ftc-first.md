---
title: Temel teoremin birinci biçimi
source: content/N1-calculus/11-fundamental-theorem-calculus/02-ftc-first.md
source_hash: "6eaa2f83"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:ftc-strip, $F' = f$ eşitliğinin nedenini gösterir. $x$, $x + h$'ye kaydığında integral fonksiyonu şu şeridi kazanır:
$$ F(x + h) - F(x) = \int_x^{x + h} f(t) \, dt . $$
$f$ fonksiyonu $x$ noktasında sürekliyse ve $h$ küçükse, şerit üzerinde $f(t)$ değeri $f(x)$ değerine yakındır. O zaman şerit, genişliği $h$ ve yüksekliği $f(x)$ olan bir dikdörtgene yakındır ve $\big( F(x + h) - F(x) \big)/h$ fark bölümü $f(x)$ değerine yakındır.

::: figure fig:ftc-strip {fig=n1-ftc-strip width=0.8}
$f(t) = 0.6 + 0.8t - 0.15t^2$ eğrisinin altında $x = 1.4$ ile $x + h = 2.1$ arasındaki şerit. Parçaların görünmesi için $h = 0.7$ yeterince büyük seçilmiştir. Şeridin alanı $F(x + h) - F(x) = 1.07415$ olur. Yüksekliği $f(x) = 1.426$ olan kesikli çizgili dikdörtgenin alanı $f(x) h = 0.9982$ olur. Fark, dikdörtgenin üstündeki ince bölgedir ve $h \to 0$ iken $h$ ile karşılaştırıldığında küçülür.
:::

::: theorem thm:ftc-first (Analizin temel teoremi, birinci biçim)
$f$, $[a, b]$ üzerinde integrallenebilir olsun ve $F(x) = \int_a^x f$ onun integral fonksiyonu olsun. $f$ fonksiyonu bir $c \in [a, b]$ noktasında sürekliyse, $F$ fonksiyonu $c$ noktasında türevlenebilirdir ve
$$ F'(c) = f(c) . $$
$c = a$ ve $c = b$ noktalarında türev, @def:differentiable-on içindeki tek yönlü türevdir.
:::

::: proof
$c + h \in [a, b]$ olacak biçimde $h \ne 0$ alın. @eq:ri-additivity-any-order biçimindeki toplamsallıkla, $h < 0$ için de $F(c + h) - F(c) = \int_c^{c + h} f$ olur. $f(c)$ sabitinin integrali $\int_c^{c + h} f(c) \, dt = f(c) h$ olduğundan
$$ \frac{F(c + h) - F(c)}{h} - f(c) = \frac1h \int_c^{c + h} \big( f(t) - f(c) \big) \, dt . $$ {#eq:ftc-quotient}
$\varepsilon > 0$ olsun. $f$ fonksiyonu $c$ noktasında sürekli olduğundan, $|t - c| < \delta$ koşulunu sağlayan her $t \in [a, b]$ için $|f(t) - f(c)| < \varepsilon$ olacak biçimde bir $\delta > 0$ vardır. $0 < |h| < \delta$ olsun. $c$ ile $c + h$ arasındaki her $t$ için $|t - c| \le |h| < \delta$ olur, dolayısıyla bu aralıkta $-\varepsilon < f(t) - f(c) < \varepsilon$ geçerlidir. Aralığın uzunluğu $|h|$ olur ve @eq:ri-integral-bounds şunu verir:
$$ \Big| \int_c^{c + h} \big( f(t) - f(c) \big) \, dt \Big| \le \varepsilon |h| . $$
@eq:ftc-quotient ile birlikte, fark bölümü $f(c)$ değerinden en çok $\varepsilon$ kadar farklıdır. Bu, $0 < |h| < \delta$ olan her $h$ için geçerlidir. Bu yüzden fark bölümünün $h \to 0$ iken limiti $f(c)$ olur. $c = a$ noktasında yalnızca $h > 0$, $c = b$ noktasında yalnızca $h < 0$ söz konusudur. Bu da tek yönlü türevleri verir.
:::

::: lean thm:ftc-first
:::

::: corollary cor:ftc-continuous (Sürekli integrandlar)
$f$, $[a, b]$ üzerinde sürekliyse, integral fonksiyonu $F$, $[a, b]$ üzerinde türevlenebilirdir ve $F' = f$ olur.
:::

::: lean cor:ftc-continuous
:::

Demek ki integral almak bir fonksiyonu bir adım daha pürüzsüz yapar. İntegrallenebilir bir fonksiyon sürekli bir $F$ verir (@prop:integral-function-continuous). Sürekli bir fonksiyon ise türevi sürekli olan, türevlenebilir bir $F$ verir. Açık bir aralıkta $C^k$ sınıfından bir fonksiyonun integral fonksiyonları $C^{k+1}$ sınıfındandır (@def:class-ck).

## Süreksizlik noktaları

Teorem, $f$ fonksiyonunun sürekli olmadığı bir noktada hiçbir şey söylemez. @fig:ftc-chain bir sıçramada neler olabileceğini gösterir.

::: figure fig:ftc-chain {fig=n1-ftc-chain width=1}
(a) $[0, 4]$ üzerinde $t < 2$ için $f(t) = 0.5 + 0.5t$ ve $t \ge 2$ için $f(t) = 0.5$ ile tanımlı fonksiyon. 2 noktasında bir sıçrama vardır. (b) İntegral fonksiyonu $F$: $x \le 2$ için $F(x) = 0.5x + 0.25x^2$ ve $x \ge 2$ için $F(x) = 2 + 0.5(x - 2)$ olur. (c) $F$ fonksiyonunun türevi, 2 dışında $f$ ile aynıdır. 2 noktasında sol türev $1.5$, sağ türev $0.5$ olur. Bu yüzden $F'(2)$ yoktur.
:::

Sıçramada @fig:ftc-strip içindeki şeridin yüksekliği, 2'nin solunda $1.5$'e, sağında $0.5$'e yakındır. Bu yüzden iki tek yönlü fark bölümünün limitleri farklıdır. @exr:ftc-jumps bunu genel olarak ispatlar. Öte yandan $f$ fonksiyonunun tek bir noktada değiştirilmesi hiçbir integrali değiştirmez (@exr:ri-change-one-point), dolayısıyla $F$ fonksiyonunu hiç değiştirmez.

::: example ex:ftc-one-point (İntegrand olmayan bir türev)
$[-1, 1]$ üzerinde $f(0) = 1$ ve $t \ne 0$ için $f(t) = 0$ olsun. O zaman her $x$ için $F(x) = \int_{-1}^x f = 0$ olur. Dolayısıyla $F'(0) = 0 \ne f(0)$ bulunur. $F$ fonksiyonu 0 noktasında türevlenebilirdir ama oradaki türevi $f(0)$ değildir. Birinci biçim, o noktada süreklilik ister.
:::

## $x$'e bağlı sınırlar

Zincir kuralıyla (@thm:chain-rule), birinci biçim, sınırları $x$'in fonksiyonları olan integrallerin türevini de verir.

::: example ex:ftc-variable-limit (Üst sınır $x^2$)
$x \in \mathbb{R}$ için $G(x) = \int_0^{x^2} \sqrt{1 + t^4} \, dt$ olsun. İntegrand $\mathbb{R}$ üzerinde süreklidir. Bu yüzden $F(u) = \int_0^u \sqrt{1 + t^4} \, dt$ her gerçek $u$ için tanımlıdır. Her $[-r, r]$ aralığında @cor:ftc-continuous, $F'(u) = \sqrt{1 + u^4}$ eşitliğini verir. $G(x) = F(x^2)$ olduğundan zincir kuralı şunu verir:
$$ G'(x) = F'(x^2) \cdot 2x = 2x \sqrt{1 + x^8} . $$
Alt sınırı $x$'e bağlı olan bir integralde önce $\int_{u(x)}^{c} f = -\int_c^{u(x)} f$ eşitliğini kullanın. Örneğin $H(x) = \int_x^1 \sqrt{1 + t^4} \, dt = -F(x) + F(1)$ için $H'(x) = -\sqrt{1 + x^4}$ olur.
:::

Bu örnekte $F$ fonksiyonunu hiç hesaplamadık ve okul fonksiyonlarıyla yazılmış hiçbir formül onu vermez. Birinci biçim yine de $F$ fonksiyonunun türevini verir.

::: pitfall pit:ftc-not-a-formula
Birinci biçim, sürekli bir $f$ fonksiyonu için türevi $f$ olan bir fonksiyonun, yani $F$'nin, bulunduğunu ispatlar. $F$ için polinomlar, kökler, $\exp$, $\ln$, $\sin$ ve $\cos$ cinsinden bir formül sözü vermez. $\sqrt{1 + t^4}$ için ya da $\exp(-t^2)$ için böyle bir formül yoktur ve bu, Liouville'in 1830'lardan kalma bir teoremidir. Yine de $F$ fonksiyonu vardır ve toplamlarla hesaplayabileceğiniz değerleri vardır.
:::

::: check chk:ftc-first
1. $F(x) = \int_0^x (1 + t^2)^5 \, dt$ için kuvveti açmadan $F'(x)$'i bulun.
2. $G(x) = \int_x^3 \frac{dt}{1 + t^4}$ için $G'(x)$'i bulun.
3. $[-1, 1]$ üzerinde $t < 0$ için $f(t) = -1$ ve $t \ge 0$ için $f(t) = 1$ olsun. İntegral fonksiyonu $F$ hangi noktalarda türevlenebilirdir ve oradaki $F'$ nedir? @ex:ftc-integral-functions örneğini kullanın.
:::
