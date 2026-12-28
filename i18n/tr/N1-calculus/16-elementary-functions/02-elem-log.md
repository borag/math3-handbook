---
title: Logaritma
source: content/N1-calculus/16-elementary-functions/02-elem-log.md
source_hash: "89053bf7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$e^x = 2$ denkleminin bir çözümü vardır: $\exp$ süreklidir, $\exp 0 = 1 < 2 < e = \exp 1$ olur ve @thm:intermediate-value bir $x \in (0, 1)$ verir. $\exp$ kesin artan olduğu için çözüm tektir. Değeri $x = 0.693147\dots$ sayısıdır ve ona $\ln 2$ deriz. Bu kısımda $e^x = y$ denkleminin çözümünü $y$'nin bir fonksiyonu yapacağız.

::: definition def:log (Doğal logaritma)
$\exp$ fonksiyonunun tersi olan $\ln : (0, \infty) \to \mathbb{R}$ fonksiyonuna **doğal logaritma** (natural logarithm) denir: $y > 0$ için $\ln y$, $\exp x = y$ koşulunu sağlayan tek gerçek $x$ sayısıdır. Yani
$$ \exp(\ln y) = y \quad\text{şu değerler için: } y > 0, \qquad \ln(\exp x) = x \quad\text{şu gerçek sayıların her biri için: } x . $$ {#eq:elem-log-inverse}
:::

::: lean def:log
:::

Tanım sağlamdır. $\exp$ kesin artandır (@prop:elem-exp-positive), bu yüzden birebirdir ve görüntüsü $(0, \infty)$ aralığıdır (@prop:elem-exp-image). Böylece her $y > 0$, tek bir $x$ için $\exp x$ olur. @thm:continuous-inverse gereğince $\ln$, $(0, \infty)$ üzerinde sürekli ve kesin artandır. @fig:elem-exp-log içinde görüldüğü gibi grafiği, $\exp$ grafiğinin $y = x$ doğrusuna göre yansımasıdır. $\exp 0 = 1$ ve $\exp 1 = e$ olduğundan $\ln 1 = 0$ ve $\ln e = 1$ bulunur.

Birçok kitap $\ln$ yerine $\log$ yazar. Bu kitapta $\ln$ doğal logaritmadır. Başka bir tabanın logaritması tabanı da taşır, örneğin $\log_{10}$.

## Kurallar

Logaritmanın kuralları, $\exp$ kurallarının tersten okunmuş hâlidir.

::: proposition prop:log-rules (Logaritmanın kuralları)
$x, y > 0$ ve her tam sayı $n$ için:

1. $\ln(xy) = \ln x + \ln y$;
2. $\ln(1/x) = -\ln x$ ve $\ln(x/y) = \ln x - \ln y$;
3. $\ln(x^n) = n \ln x$;
4. $\ln x \le x - 1$ olur ve eşitlik yalnızca $x = 1$ için geçerlidir.
:::

::: proof
1. $a = \ln x$ ve $b = \ln y$ olsun. @thm:exp-add gereğince $\exp(a + b) = \exp a \exp b = xy$ olur. Yani $a + b$, $\exp$ fonksiyonunun $xy$ değerini aldığı sayıdır, bu da $\ln(xy)$ demektir.
2. Madde 1 gereğince $\ln x + \ln(1/x) = \ln 1 = 0$ olur. Sonra $\ln(x/y) = \ln x + \ln(1/y) = \ln x - \ln y$ bulunur.
3. @prop:elem-exp-positive içindeki madde 4 gereğince $\exp(n \ln x) = (\exp \ln x)^n = x^n$ olur.
4. $\exp t \ge 1 + t$ eşitsizliğinde $t = \ln x$ alın: $x \ge 1 + \ln x$ olur. $\exp t = 1 + t$ eşitliği yalnızca $t = 0$ için geçerlidir: $t > 0$ için $t^2/2$ terimi $\exp t$ değerini büyütür, $t < 0$ için ise @prop:elem-exp-positive ispatı pozitif bir kalan verir.
:::

::: lean prop:log-rules
:::

Madde 1, logaritmaların icat edilme nedenidir: logaritma tablosu bir çarpımı bir toplama çevirir. Örneğin $\ln 6 = \ln 2 + \ln 3 = 0.693147 + 1.098612 = 1.791759$.

## Türev

::: theorem thm:elem-log-derivative (ln fonksiyonunun türevi)
$\ln$, $(0, \infty)$ üzerinde türevlenebilirdir ve
$$ \ln' x = \frac{1}{x} . $$ {#eq:elem-log-derivative}
:::

::: proof
$\exp$ türevlenebilir ve kesin artandır, ayrıca her yerde $\exp' = \exp > 0$ olur. @thm:inverse-derivative gereğince ters fonksiyon $\ln$, her $y = \exp x$ noktasında türevlenebilirdir ve
$$ \ln' y = \frac{1}{\exp'(x)} = \frac{1}{\exp x} = \frac{1}{y} . $$
:::

::: lean thm:elem-log-derivative
:::

Zincir kuralıyla (@thm:chain-rule), $f > 0$ olan türevlenebilir bir $f$ için şu bulunur:
$$ (\ln f)' = \frac{f'}{f} . $$ {#eq:elem-log-diff}
Örneğin $(\ln(1 + x^2))' = 2x/(1 + x^2)$. $f'/f$ oranı, $f$ fonksiyonunun *göreli* değişim hızıdır. $f = \exp$ için bu hız her yerde 1'dir: üstel fonksiyon, $x$'in her birim artışında kendisinin aynı kesri kadar büyür.

## Alan olarak logaritma

Bölüm 11'de $x > 0$ için $L(x) = \int_1^x dt/t$ fonksiyonuyla karşılaştık ve onun logaritma kurallarını sağladığını gördük. Şimdi bu fonksiyonun bizim $\ln$ fonksiyonumuz olduğunu göstereceğiz.

::: proposition prop:elem-log-integral (İntegral olarak logaritma)
Her $x > 0$ için
$$ \ln x = \int_1^x \frac{dt}{t} . $$ {#eq:elem-log-integral}
:::

::: proof
$1/t$ fonksiyonu $(0, \infty)$ üzerinde süreklidir. @thm:ftc-first gereğince $L(x) = \int_1^x dt/t$ türevlenebilirdir ve $L'(x) = 1/x$ olur. @thm:elem-log-derivative gereğince $\ln' x = 1/x$ de geçerlidir. Böylece $(0, \infty)$ aralığında $(L - \ln)' = 0$ olur ve @prop:zero-derivative-constant gereğince $L - \ln$ bir sabittir. $x = 1$ için ikisi de 0 olduğundan sabit 0'dır.
:::

::: lean prop:elem-log-integral
:::

Demek ki $\ln 2$, @fig:elem-log-area içindeki gibi, $y = 1/t$ hiperbolünün altında $t = 1$ ile $t = 2$ arasında kalan alandır. $\ln 3 = \ln 2 + \ln \tfrac32$ kuralı, 1'den 3'e kadar olan alanın, 1'den 2'ye olan alan ile 2'den 3'e olan alanın toplamı olduğunu söyler. 2'den 3'e olan alanın, 1'den $\tfrac32$'e olan alana eşit olması hiperbolün bir özelliğidir: $t = 2s$ değişken değiştirmesi (@thm:substitution) birini ötekine çevirir.

::: figure fig:elem-log-area {fig=n1-log-area width=0.8}
$y = 1/t$ altında $t = 1$ ile $t = 2$ arasındaki alan $\ln 2 = 0.693147$'dir (koyu). $t = 2$ ile $t = 3$ arasındaki alan $\ln \tfrac32 = 0.405465$'tir (açık). Birlikte $\ln 3 = 1.098612$ eder.
:::

::: remark rem:elem-two-routes (Aynı fonksiyonlara iki yol)
Birçok kitap ters yoldan gider. $\ln x$ fonksiyonunu @eq:elem-log-integral ile tanımlar, kurallarını integralden ispatlar ve $\exp$ fonksiyonunu $\ln$ fonksiyonunun tersi olarak tanımlar. @prop:elem-log-integral gereğince iki yol da aynı iki fonksiyonu verir. @exr:elem-log-integral-route ikinci yolu izlemenizi ister. Seri yolu integrale ihtiyaç duymaz ve aynı yöntem Kısım 5'te $\sin$ ile $\cos$ fonksiyonlarını verir. İntegral yolu seriye ihtiyaç duymaz ama sinüse bu kadar doğrudan götürmez.
:::

Logaritma sınırsız büyür ama yavaş büyür. $\ln(2^n) = n \ln 2$ olduğundan 100 değerine ancak $x = e^{100} \approx 2.7 \times 10^{43}$ noktasında ulaşır. @fig:elem-log-area ayrıca neden sınırsız olduğunu da gösterir: $1/t$ altında $2^{k}$ ile $2^{k+1}$ arasındaki alan, $t = 2^k s$ değişken değiştirmesiyle her $k$ için $\ln 2$'dir ve bu parçalar sınırsız toplanır.

::: check chk:elem-log
1. $\ln(e^3 \sqrt e)$ ve $\exp(2 \ln 3)$ ifadelerini sadeleştirin.
2. $x > 1$ için $\ln(\ln x)$ fonksiyonunun türevini bulun.
3. $e^{2x} - 3 e^x + 2 = 0$ denklemini çözün. ($u = e^x$ alın.)
:::
