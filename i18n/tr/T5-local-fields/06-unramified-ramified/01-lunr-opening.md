---
title: "Yedi kuadratik genişleme"
source: content/T5-local-fields/06-unramified-ramified/01-lunr-opening.md
source_hash: "925864fa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$d = 5, 3, 7, 2, 10, 6, 14$ için $\mathbb{Q}_2(\sqrt d)$ cisimlerine bakıyoruz. Bunların her biri için cismin nasıl büyüdüğünü gösteren bir eleman gerekir.

**$d = 5$ olan cisim.** $\omega = \frac{1 + \sqrt5}2$ elemanı $x^2 - x - 1$'in bir köküdür. $2$ modülünde bu, $\mathbb{F}_2$'de kökü olmayan $x^2 + x + 1$'dir. Demek ki $\omega$'nın sınıfı $\mathbb{F}_2$'de değildir ve kalan sınıfı cisminin dört elemanı vardır. Dolayısıyla $f = 2$'dir ve $ef = 2$ olduğundan $e = 1$'dir. Tam sayılar halkası $\mathbb{Z}_2[\sqrt5]$ değil, $\mathbb{Z}_2[\omega]$'dır.

Bu cismin başka bir adı vardır. $\mathbb{F}_4$'ün sıfırdan farklı üç elemanı $1$'in küpkökleridir ve Hensel lemması gereğince, küpleri $1$ olan birim köklere yükselir. Demek ki cisim $x^2 + x + 1$'in bir kökünü içerir. Bu polinomun diskriminantı $-3$'tür ve gerçekten de $-3 = 5 \cdot (-\frac35)$'tir; burada $-\frac35 \equiv 1 \pmod 8$, $\mathbb{Z}_2$'de bir karedir.

**Çift sayı olan $d$'ler.** Burada $v(\sqrt d) = \frac12$'dir, dolayısıyla $e = 2$'dir.

**$d = 3$ ve $d = 7$ olan cisimler.** $\sqrt d$ sayısı bir birimdir ve sınıfı $1$'dir. Demek ki $\Pi = \sqrt d - 1$'e bakıyoruz. Bu, $(x + 1)^2 - d$'nin bir köküdür. $d = 3$ için bu $x^2 + 2x - 2$, $d = 7$ için ise $x^2 + 2x - 6$'dır. İki kökün çarpımının değerlemesi $1$'dir, dolayısıyla $v(\Pi) = \frac12$ ve $e = 2$'dir.

Aşağıdaki tablo sonuçları toplar. Son sütunda polinomun diskriminantının değerlemesi vardır.

| $d$ | $\mathcal{O}_L$'nin üreteci | polinom | $e$ | $f$ | $v(\text{disc})$ |
| --- | --- | --- | --- | --- | --- |
| $5$ | $\frac{1 + \sqrt5}2$ | $x^2 - x - 1$ | $1$ | $2$ | $0$ |
| $3$ | $\sqrt3 - 1$ | $x^2 + 2x - 2$ | $2$ | $1$ | $2$ |
| $7$ | $\sqrt7 - 1$ | $x^2 + 2x - 6$ | $2$ | $1$ | $2$ |
| $2$ | $\sqrt2$ | $x^2 - 2$ | $2$ | $1$ | $3$ |
| $10$ | $\sqrt{10}$ | $x^2 - 10$ | $2$ | $1$ | $3$ |
| $6$ | $\sqrt6$ | $x^2 - 6$ | $2$ | $1$ | $3$ |
| $14$ | $\sqrt{14}$ | $x^2 - 14$ | $2$ | $1$ | $3$ |

Son altı cisimde $2$'nin ürettiği ideal bir karedir: $\Pi^2\mathcal{O}_L$'dir. Birinci cisimde $2$ sayısı hâlâ bir yerel üreteçtir.

Tablo üç soru akla getirir ve bu bölüm onları cevaplar.

1. $f = 2$ olan yalnız bir cisim vardır. Kalan sınıfı cisminin her ayrılabilir genişlemesi için her zaman tam olarak bir dallanmamış genişleme mi vardır (@sec:lunr-unramified)?
2. $e = 2$ olan cisimlerin altı polinomunun ortak bir biçimi vardır: birincisi dışında bütün katsayılar çift sayıdır ve sonuncusu $4$'e bölünmez. Bu bir kural mıdır (@sec:lunr-eisenstein)?
3. Sonlu sayıda cisim vardır. Bu, her derece için böyle midir ve sayıları için bir formül var mıdır (@sec:lunr-finite)?

::: check chk:lunr-opening
1. Yedi cisimden hangisi $\sqrt{-1}$'i, hangisi $\sqrt{-2}$'yi içerir?
2. $\sqrt3 + \sqrt7$, $\mathbb{Q}_2(\sqrt3, \sqrt7)$'de bir birim midir? $(\sqrt7 + \sqrt3)(\sqrt7 - \sqrt3) = 4$ eşitliğini kullanın.
3. $p$ tek sayı olsun. $\varepsilon$, $p$ modülünde bir kare olmayan bir birim ise $\mathbb{Q}_p(\sqrt\varepsilon)$, $\mathbb{Q}_p(\sqrt p)$, $\mathbb{Q}_p(\sqrt{\varepsilon p})$ cisimlerinden hangisinin kalan sınıfı cismi daha büyüktür?
:::
