---
title: Yerine koyma
source: content/N4-ordinary-differential-equations/01-first-order/04-foe-substitutions.md
source_hash: "7688c12f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---
Bilinmeyeni değiştirmek, bir denklemi çözebileceğimiz bir denkleme dönüştürebilir. Örneğin $y' = (t + y)^2$ için yeni bilinmeyen $v = t + y$, değişkenlerine ayrılabilir olan $v' = 1 + v^2$ denklemini sağlar. Dolayısıyla $v = \tan(t + C)$ ve $y = \tan(t + C) - t$ olur. Bu kısım, her biri kendi standart yerine koymasıyla birlikte üç denklem sınıfı verir.

## Homojen denklemler

::: definition def:foe-homogeneous (Homojen denklem)
$F$ bir aralıkta sürekli olmak üzere, şu biçimdeki bir denkleme birinci mertebeden bir **homojen denklem** (homogeneous equation) denir:
$$ y' = F\Big( \frac{y}{t} \Big) , $$ {#eq:foe-homogeneous}
Denklem, $t \ne 0$ olan bir kümede ele alınır.
:::

::: lean def:foe-homogeneous
:::

$t$ ve $y$ aynı $\lambda \ne 0$ sayısıyla çarpıldığında sağ taraf değişmez. Bu yüzden eğim alanı orijinden çıkan her ışın boyunca aynıdır ve bir $(t, y) \mapsto (\lambda t, \lambda y)$ ölçeklemesi çözümleri çözümlere götürür. $M$ ve $N$'nin aynı $d$ dereceli homojen polinomlar olduğu bir $M + N y' = 0$ denklemi bu türdendir. Bunu görmek için $t^d$'ye bölün.

::: proposition prop:foe-homogeneous (v = y/t yerine koyması)
$t \ne 0$ olan bir aralıkta türevlenebilir bir $y$ fonksiyonu, ancak ve ancak $v = y/t$ değişkenlerine ayrılabilir şu denklemi çözüyorsa @eq:foe-homogeneous denklemini çözer:
$$ t \, v' = F(v) - v . $$ {#eq:foe-homogeneous-v}
:::

::: proof
$y = tv$ eşitliğinden $y' = v + t v'$ elde ederiz. Dolayısıyla $y' = F(y/t)$ ancak ve ancak $v + t v' = F(v)$ ise geçerlidir.
:::

::: lean prop:foe-homogeneous
:::

::: example ex:foe-homogeneous (Bir homojen denklem)
$t > 0$ ve $y > 0$ için $y' = (t^2 + y^2)/(ty)$ denklemini ele alalım. Sağ taraf $F(v) = (1 + v^2)/v = 1/v + v$ olur, bu yüzden @eq:foe-homogeneous-v denklemi $t v' = 1/v$ olur. Değişkenlerine ayırma $v \, dv = dt/t$ verir, dolayısıyla $\tfrac12 v^2 = \ln t + C$ olur ve şu bulunur:
$$ y = t \sqrt{2 \ln t + 2C} . $$
Çözüm $t > e^{-C}$ için vardır. $t$ azalarak $e^{-C}$'ye yaklaşırken çözüm $0$'a yakınsar, eğimi ise sonsuza ıraksar.
:::

$F(v) = v$ denkleminin kökleri, @eq:foe-homogeneous-v denkleminin $v = c$ sabit çözümlerini, yani @eq:foe-homogeneous denkleminin $y = ct$ çözümlerini verir. Bunlar, alanın ışının kendi yönünü gösterdiği ışınlardır.

## Bernoulli denklemleri

::: definition def:foe-bernoulli (Bernoulli denklemi)
$n$, $n \ne 0$ ve $n \ne 1$ olan bir gerçek sayı olsun, $p$ ve $q$ da bir aralıkta sürekli olsun. Şu denkleme bir **Bernoulli denklemi** (Bernoulli equation) denir:
$$ y' + p(t) \, y = q(t) \, y^n $$ {#eq:foe-bernoulli}
:::

::: lean def:foe-bernoulli
:::

$n = 0$ ya da $n = 1$ için denklem doğrusaldır. Diğer $n$ değerleri için doğrusal değildir, ama $y^{1 - n}$ kuvveti doğrusal bir denklemi sağlar.

::: proposition prop:foe-bernoulli (w = y^{1-n} yerine koyması)
$y$, bir $J$ aralığında pozitif ve türevlenebilir bir fonksiyon olsun ve $w = y^{1 - n}$ olsun. O zaman $y$, ancak ve ancak $w$ şu doğrusal denklemi çözüyorsa $J$ üzerinde @eq:foe-bernoulli denklemini çözer:
$$ w' + (1 - n) \, p(t) \, w = (1 - n) \, q(t) . $$ {#eq:foe-bernoulli-linear}
:::

::: proof
Zincir kuralı $w' = (1 - n) y^{-n} y'$ verir. $y$, @eq:foe-bernoulli denklemini çözüyorsa şu olur:
$$ w' = (1 - n) y^{-n} \big( q y^n - p y \big) = (1 - n) \big( q - p \, y^{1 - n} \big) = (1 - n) (q - p w) , $$
Bu, @eq:foe-bernoulli-linear denklemidir. Tersine, $w$ @eq:foe-bernoulli-linear denklemini çözüyorsa $y = w^{1/(1 - n)}$ olur ve $y^{-n} \ne 0$ olduğundan, aynı hesap geriye doğru okunduğunda @eq:foe-bernoulli denklemini verir.
:::

::: lean prop:foe-bernoulli
:::

$n$ tam sayı ise aynı ispat negatif çözümler için ve $y \ne 0$ olan bir aralıktaki her çözüm için de geçerlidir. $n > 0$ ise $y = 0$ fonksiyonu da bir çözümdür ve yerine koyma onu görmez.

::: example ex:foe-logistic-bernoulli (Yine lojistik denklem)
@eq:foe-logistic lojistik denklemi $y' - r y = -(r/K) y^2$ biçimindedir, yani $n = 2$ olan bir Bernoulli denklemidir. $w = 1/y$ ile @eq:foe-bernoulli-linear denklemi $w' + r w = r/K$ olur ve çözümleri $w = 1/K + C e^{-rt}$ fonksiyonlarıdır. Dolayısıyla şu bulunur:
$$ y(t) = \frac{1}{1/K + C e^{-rt}} = \frac{K}{1 + KC e^{-rt}} , $$
$y(0) = y_0$ koşulu $KC = K/y_0 - 1$ verir. Bu, N1'deki formüldür ve şimdi basit kesirler kullanmadan bulundu.
:::

::: example ex:foe-bernoulli-linear (Patlayan bir Bernoulli denklemi)
$y' = y - t y^2$ denklemini ele alalım. Burada $p = -1$, $q = -t$ ve $n = 2$ olduğundan $w = 1/y$, $w' + w = t$ denklemini çözer. @eq:foe-linear-solution gereğince $w = t - 1 + C e^{-t}$ olur ve $y(0) = y_0$ koşulu $C = 1 + 1/y_0$ verir. @fig:foe-bernoulli içindeki resim iki aileyi de gösterir. $y_0 > 0$ için $C > 1$ olur ve $w$ pozitif kalır: $t = \ln C$ noktasındaki minimumu $\ln C > 0$ olur. Bu yüzden $y = 1/w$ her $t \ge 0$ için vardır ve $1/t$ gibi azalır. $y_0 = -1$ için $C = 0$ ve $y = 1/(t - 1)$ olur. Bu çözüm $t \to 1$ iken $-\infty$'a ıraksar. Doğrusal $w$ çözümünün sıfırı, Bernoulli çözümünün patlamasıdır.
:::

::: figure fig:foe-bernoulli {fig=n4-foe-bernoulli width=1.0}
(a) $w' + w = t$ denkleminin $C = \tfrac32, 2, 3$ (siyah) ve $C = 0, \tfrac12$ (vurgulu) için $w = t - 1 + Ce^{-t}$ çözümleri. Hepsi $w = t - 1$ doğrusuna yaklaşır. (b) $y' = y - ty^2$ denkleminin $y(0) = 2, 1, \tfrac12, -1, -2$ olan $y = 1/w$ çözümleri. $w$'nin $0$'ı kestiği $t = 0.768$ ve $t = 1$ noktalarında (kesikli) $y$ çözümü $-\infty$'a ıraksar.
:::

## Riccati denklemleri

::: definition def:foe-riccati (Riccati denklemi)
$q_0$, $q_1$ ve $q_2$ bir $J$ aralığında sürekli olsun. Şu denkleme bir **Riccati denklemi** (Riccati equation) denir:
$$ y' = q_0(t) + q_1(t) \, y + q_2(t) \, y^2 $$ {#eq:foe-riccati}
:::

::: lean def:foe-riccati
:::

$q_2 = 0$ için denklem doğrusaldır, $q_0 = 0$ için ise $n = 2$ olan bir Bernoulli denklemidir. Genel olarak çözümler için bir formül yoktur ve @fig:foe-opening içindeki $y' = y^2 - t$ denklemi buna bir örnektir. Ama iki yerine koyma denklemi doğrusal yapar.

::: theorem thm:foe-riccati-linear (Riccati denklemleri doğrusal olur)
@eq:foe-riccati denklemini bir $J$ aralığında ele alalım.

1. $y_1$, $J$ üzerinde bir çözüm olsun. $v \ne 0$ türevlenebilir olmak üzere bir $y = y_1 + 1/v$ fonksiyonu, ancak ve ancak $v$ şu doğrusal denklemi çözüyorsa bir çözümdür:
$$ v' = -\big( q_1 + 2 q_2 y_1 \big) v - q_2 . $$ {#eq:foe-riccati-known}
2. $q_2$, $J$ üzerinde $C^1$ sınıfından ve hiç sıfırı olmayan bir fonksiyon olsun. $u$ iki kez türevlenebilir ve hiç sıfırı olmayan bir fonksiyon olmak üzere bir $y = -u'/(q_2 u)$ fonksiyonu, ancak ve ancak $u$ şu ikinci mertebeden doğrusal denklemi çözüyorsa bir çözümdür:
$$ u'' - \Big( q_1 + \frac{q_2'}{q_2} \Big) u' + q_0 q_2 \, u = 0 . $$ {#eq:foe-riccati-second}
:::

::: proof
1. $y' = y_1' - v'/v^2$ olur ve $y_1' = q_0 + q_1 y_1 + q_2 y_1^2$ eşitliğiyle şunu buluruz:
$$ q_0 + q_1 y + q_2 y^2 = y_1' + \frac{q_1}{v} + \frac{2 q_2 y_1}{v} + \frac{q_2}{v^2} . $$
Dolayısıyla $y$ ancak ve ancak $-v'/v^2 = (q_1 + 2 q_2 y_1)/v + q_2/v^2$ ise bir çözümdür. @eq:foe-riccati-known denklemini elde etmek için $-v^2$ ile çarpalım.

2. $z = q_2 y = -u'/u$ olsun. O zaman $z' = -u''/u + (u'/u)^2 = -u''/u + z^2$ olur. Öte yandan $y$ ancak ve ancak şu eşitlik sağlanıyorsa bir çözümdür:
$$ z' = q_2' y + q_2 y' = \frac{q_2'}{q_2} z + q_0 q_2 + q_1 z + z^2 . $$
$z'$ için bulunan iki ifadeyi karşılaştıralım. $y$ fonksiyonu ancak ve ancak $-u''/u = (q_1 + q_2'/q_2) z + q_0 q_2$ ise bir çözümdür ve $z = -u'/u$ ile bu, @eq:foe-riccati-second denkleminin $-u$ ile bölünmüş hâlidir.
:::

::: lean thm:foe-riccati-linear
:::

Birinci madde, @eq:foe-riccati-known birinci mertebeden doğrusal bir denklem olduğu için bir çözümün diğer bütün çözümleri iki integral alarak verdiğini söyler. İkinci madde Riccati denklemlerini, Bölüm 5 ve 6'nın konusu olan ikinci mertebeden doğrusal denklemlere bağlar. $u$'nun sıfırları, $y$'nin sonsuza ıraksadığı noktalardır.

::: example ex:foe-riccati-known (Bilinen bir çözüm)
$y' = (y - t)^2 + 1$ için $y_1 = t$ fonksiyonu bir çözümdür: iki taraf da $1$'e eşittir. Burada $q_2 = 1$ ve $q_1 = -2t$ olduğundan $q_1 + 2 q_2 y_1 = 0$ olur ve @eq:foe-riccati-known denklemi $v' = -1$ olur. Dolayısıyla $v = C - t$ olur ve diğer çözümler şunlardır:
$$ y = t + \frac{1}{C - t} , $$
Her biri $t = C$ noktasında biten ya da başlayan bir aralıkta tanımlıdır.
:::

::: example ex:foe-airy (Süregelen örnek ve Airy fonksiyonu)
$y' = y^2 - t$ için $q_0 = -t$, $q_1 = 0$ ve $q_2 = 1$ olur. $y = -u'/u$ yerine koyması şu [Airy denklemi]{.idx}ni verir:
$$ u'' = t \, u . $$
Bu denklemin çözümleri, Bölüm 6'nın kuvvet serileriyle kurduğu $\mathrm{Ai}$ ve $\mathrm{Bi}$ Airy fonksiyonlarının gerdiği bir fonksiyonlar düzlemi oluşturur. $t \to \infty$ iken $\mathrm{Ai}(t)$ azalır, $\mathrm{Bi}(t)$ büyür; ikisi de $t$'nin bir kuvvetiyle çarpılmış $e^{\pm \frac23 t^{3/2}}$ gibi davranır. Büyüyen bir $u$ çözümü için $u'/u \approx \sqrt{t}$ olur ve bu çözüm, @ex:foe-funnel örneğindeki hunide bulunan bir $y \approx -\sqrt{t}$ çözümünü verir. Azalan $u = \mathrm{Ai}$ çözümü için $u'/u \approx -\sqrt{t}$ olur ve bu çözüm, @ex:foe-antifunnel örneğindeki ters hunide bulunan tek çözüm olan $y = -\mathrm{Ai}'/\mathrm{Ai}$ çözümünü verir. $\mathrm{Ai}(0) = 3^{-2/3}/\Gamma(\tfrac23)$ ve $\mathrm{Ai}'(0) = -3^{-1/3}/\Gamma(\tfrac13)$ olduğundan bu çözümün başlangıç değeri şudur:
$$ y(0) = -\frac{\mathrm{Ai}'(0)}{\mathrm{Ai}(0)} = \frac{3^{1/3} \, \Gamma(\tfrac23)}{\Gamma(\tfrac13)} = 0.72901 \ldots , $$
Bu, ikiye bölme yönteminin bulduğu sayıdır. Burada $\Gamma$, [[gamma-function]]dur.
:::

::: check chk:foe-substitutions
1. $y' = y/t + 1$ denklemini homojen bir denklem olarak çözün ve cevabı doğrusal bir denklem olarak kontrol edin.
2. Hangi yerine koyma $y' + y = t y^3$ denklemini doğrusal bir denkleme dönüştürür ve bu denklem nedir?
3. $y = 1$ fonksiyonunun $y' = y^2 - 2y + 1$ denklemini çözdüğünü gösterin ve diğer çözümleri @thm:foe-riccati-linear ile bulun.
:::
