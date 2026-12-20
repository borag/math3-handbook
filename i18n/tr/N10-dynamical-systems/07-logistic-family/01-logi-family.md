---
title: Lojistik dönüşüm
source: content/N10-dynamical-systems/07-logistic-family/01-logi-family.md
source_hash: "68b729a9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lojistik dönüşüm, bir aralığın en basit doğrusal olmayan dönüşümüdür, yani bir paraboldür ve dinamiği bu cildin olgularının çoğunu daha şimdiden içerir. Bu kısım onu tanıtır, nereden geldiğini bulur ve $\mu \le 3$ olduğu sürece yörüngelerinin uysal olduğunu ispatlar.

## Lojistik denklemden lojistik dönüşüme

N1'deki @eq:ode-logistic lojistik denklemi $y' = r y (1 - y/K)$, $K$ taşıma kapasitesine doğru sürekli büyüyen bir nüfusu betimler. Çözümleri monotondur ve $K$'ya yakınsar. $h > 0$ adımlı Euler yöntemi denklemin yerine şu özyinelemeyi koyar:
$$ y_{n+1} = y_n + h r y_n \left( 1 - \frac{y_n}{K} \right) . $$
$\mu = 1 + hr$ ve $x_n = \dfrac{hr}{\mu K} \, y_n$ alın. Kısa bir hesap şunu verir:
$$ x_{n+1} = \mu x_n (1 - x_n) . $$ {#eq:logi-euler}
Yani Euler şeması, yeniden ölçeklenmiş bir değişkenle $\mu = 1 + hr$ olan lojistik dönüşümdür. $y = K$ kapasitesi, $x = hr/\mu = 1 - 1/\mu$ sabit noktasına dönüşür. $h$ adımı küçükken $\mu$, $1$'e yakındır ve şema çözümleri izler. $hr > 2$ olduğunda şema, kapasitenin çevresinde kalıcı bir salınıma yerleşir. Bunu sonraki kısım gösterir, oysa şemanın geldiği denklem bunu hiçbir zaman yapmaz. Yılda bir kez üreyen böceklerin nüfusunu özyineleme denklemden daha iyi betimler ve May, @eq:logi-euler ifadesini böyle bir model olarak önermiştir [@may1976].

::: definition def:logi-logistic-map (Lojistik dönüşüm)
$0 < \mu \le 4$ için **lojistik dönüşüm** (logistic map), $f_\mu \colon [0, 1] \to [0, 1]$, $f_\mu(x) = \mu x (1 - x)$ dönüşümüdür. $f_\mu$ dönüşümleri *lojistik aileyi* oluşturur.
:::

$f_\mu$ grafiği aşağı doğru açılan bir paraboldür. $f_\mu(0) = f_\mu(1) = 0$ olur ve maksimum $f_\mu(\frac12) = \mu/4$ değerindedir. Bu yüzden $f_\mu$, $[0, 1]$ aralığını ancak ve ancak $\mu \le 4$ ise kendi içine dönüştürür. $[0, \frac12]$ üzerinde artar, $[\frac12, 1]$ üzerinde azalır, tek kritik noktası $\frac12$'dir ve simetriktir: $f_\mu(1 - x) = f_\mu(x)$. Türevi $f_\mu'(x) = \mu (1 - 2x)$'tir.

@ex:orb-logistic-fixed gereğince $f_\mu$'nün sabit noktaları $0$ ve $p_\mu = 1 - 1/\mu$'dür. $p_\mu$, $\mu > 1$ için $(0, 1)$ içinde yer alır. Çarpanlar $f_\mu'(0) = \mu$ ve $f_\mu'(p_\mu) = 2 - \mu$'dür. Dolayısıyla @thm:orb-attracting ve @prop:orb-repelling gereğince $0$, $\mu < 1$ için çeker, $\mu > 1$ için iter. $p_\mu$ ise $1 < \mu < 3$ için çeker, $\mu > 3$ için iter. $\mu = 1$ iken iki sabit nokta $0$'da buluşur ve kararlılıklarını değiş tokuş eder.

## Küçük büyüme hızlarında global davranış

Türev, bir sabit noktanın yakınında ne olduğunu söyler. $\mu \le 3$ için her yörüngeye ne olduğunu söyleyebiliriz. İspat, monoton dönüşümler hakkında bir olgu kullanır.

::: lemma lem:logi-monotone (Artan bir dönüşümün yörüngeleri)
$g$, bir $[a, b]$ aralığını kendi içine dönüştüren sürekli ve azalmayan bir dönüşüm olsun. O zaman $g$'nin her yörüngesi monotondur ve $g$'nin bir sabit noktasına yakınsar.
:::

::: proof
$g(x) \ge x$ olacak biçimde $x \in [a, b]$ alın. $g$ azalmayan olduğundan $g^2(x) \ge g(x)$ olur ve tümevarımla her $n$ için $g^{n+1}(x) \ge g^n(x)$ elde edilir. Yörünge artar, $b$ ile sınırlıdır ve bir $L$ limiti vardır. Süreklilikten $g(L) = L$ olur. $g(x) \le x$ durumu, eşitsizlikler ters çevrilerek aynı biçimde ispatlanır.
:::

::: theorem thm:logi-global (Küçük büyüme hızlarında lojistik dönüşüm)
$0 < \mu \le 3$ olsun.

1. $\mu \le 1$ ise her $x \in [0, 1]$ için $f_\mu^n(x) \to 0$ olur.
2. $1 < \mu \le 3$ ise her $x \in (0, 1)$ için $f_\mu^n(x) \to p_\mu$ olur. Öte yandan $0$ sabittir ve $f_\mu(1) = 0$'dır.
:::

::: proof
$f = f_\mu$ ve $p = p_\mu$ yazalım. $x > 0$ için şu eşitlik geçerlidir:
$$ f(x) - x = \mu x (p - x) , $$ {#eq:logi-above-diagonal}
yani grafik $(0, p)$ üzerinde köşegenin üstünde, $p$'nin sağında ise altındadır.

1. $\mu \le 1$ ise $p \le 0$ olur ve @eq:logi-above-diagonal, $x \in (0, 1]$ için $f(x) < x$ verir. $x$'in yörüngesi azalır ve $0$ ile alttan sınırlıdır, dolayısıyla yakınsar ve limiti bir sabit noktadır. $[0, 1]$ içindeki tek sabit nokta $0$'dır.

2. $1 < \mu \le 2$ olsun. O zaman $0 < p \le \frac12$ olur ve $f$, $[0, p]$ ve $[p, \frac12]$ üzerinde artar. $0 < x < p$ ise $x < f(x) < f(p) = p$ olur. Yani yörünge $(0, p)$ içinde artar ve limiti $(0, p]$ içindeki bir sabit noktadır, bu da $p$'dir. $p \le x \le \frac12$ ise $p = f(p) \le f(x) \le x$ olur. Yörünge $[p, \frac12]$ içindeki bir sabit noktaya azalarak yakınsar, bu yine $p$'dir. $\frac12 < x < 1$ ise $f(x) = f(1 - x)$, $(0, \mu/4] \subseteq (0, \frac12]$ içinde yer alır ve yörünge ilk iki durumdaki gibi devam eder.

   $2 < \mu \le 3$ olsun. O zaman $\frac12 < p \le \frac23$ olur. $f$'nin azaldığı $I = [\frac12, \mu/4]$ aralığını ele alın. Görüntüsü $[f(\mu/4), \mu/4]$ aralığıdır ve şu eşitsizlik geçerlidir:
   $$ f\left( \frac{\mu}{4} \right) = \frac{\mu^2 (4 - \mu)}{16} \ge \frac12 , $$
   çünkü $\varphi(\mu) = \mu^2 (4 - \mu)$ için $\varphi(2) = 8$, $\varphi(3) = 9$ ve $[2, 3]$ içinde tek kritik nokta vardır, o da $\frac83$'teki maksimumdur. Böylece $f(I) \subseteq I$ olur ve $g = f^2$, $I$'yı kendi içine dönüştüren azalmayan bir dönüşümdür. @lem:logi-monotone gereğince her $x \in I$ için $g^n(x)$, $g$'nin $I$ içindeki bir sabit noktasına yakınsar. $f^2$'nin sabit noktaları $0$, $p$ ve @ex:orb-logistic-two-cycle örneğindeki $2$-çevriminin noktalarıdır. Bu çevrim yalnızca $\mu > 3$ için vardır. $\mu = 3$ iken ikinci dereceden çarpanı $9x^2 - 12x + 4 = (3x - 2)^2$ olur ve kökü $p = \frac23$'tür. Böylece $x \in I$ için $g^n(x) \to p$ olur ve sonra $f^{2n+1}(x) = g^n(f(x)) \to p$ olur.

   Geriye, $(0, 1)$ içinden başlayan her yörüngenin $I$'ya girdiğini göstermek kalır. $\frac{\mu}{4} < x < 1$ ise, $f$ $[\frac12, 1]$ üzerinde azaldığından $0 < f(x) < f(\mu/4) \le \frac{\mu}{4}$ olur. Yani $f(x)$, $(0, \frac12)$ içinde ya da $I$ içindedir. $0 < x < \frac12$ ise, yörünge $(0, \frac12)$ içinde kaldığı sürece artar, bunu @eq:logi-above-diagonal verir. Orada sonsuza kadar kalamaz, çünkü limiti $(0, \frac12]$ içinde bir sabit nokta olurdu. Yörüngenin $f(y) \ge \frac12$ olan ilk noktası $f(y)$ için $f(y) \le f(\frac12) = \mu/4$ olur, dolayısıyla $I$ içindedir.
:::

@fig:logi-cobwebs dört $\mu$ değeri için örümcek ağlarını gösteriyor. $\mu = 2.5$ iken yörünge, teoremin söylediği gibi $p_\mu = 0.6$ noktasına spiral çizerek yaklaşır. $\mu = 3.2$ ve $3.5$ iken sabit nokta iter ve yörünge $2$ ya da $4$ periyotlu bir çevrime yerleşir. $\mu = 3.9$ iken hiçbir şeye yerleşmez.

::: figure fig:logi-cobwebs {fig=n10-logi-cobwebs panels=4 width=1.0}
$f_\mu$ dönüşümünün $x_0 = 0.2$ noktasından örümcek ağları ve köşegen (kesikli çizgi). İlk $30$ adım ince ve gridir, yörüngenin yerleştiği çevrim vurgu renginde çizilmiştir. (a) $\mu = 2.5$: sabit nokta $0.6$. (b) $\mu = 3.2$: $2$ periyotlu bir çevrim. (c) $\mu = 3.5$: $4$ periyotlu bir çevrim. (d) $\mu = 3.9$: hiçbir çevrim görünmez ve ilk $40$ adım çizilmiştir.
:::

$\mu = 3$ iken $p_\mu$'nün çarpanı $-1$'dir ve @thm:orb-attracting uygulanmaz, ama teorem yine de yakınsamayı verir. Yakınsama yavaştır: $p_\mu$'ye olan uzaklık yaklaşık $1/\sqrt{n}$ gibi azalır, tıpkı @ex:orb-neutral örneğindeki nötr sabit noktada olduğu gibi.

::: check chk:logi-family
1. Lojistik denklemin Euler şeması, taşıma kapasitesinde çeken bir sabit noktası olan bir lojistik dönüşümü hangi $h$ adımları için verir?
2. $\mu = 2.5$ ve $\mu = 4$ için $p_\mu$'yü ve çarpanını bulun.
3. @thm:logi-global ispatı, $2 < \mu \le 3$ için neden $f$ ile değil de $I$ üzerinde $f^2$ ile işliyor?
:::
