---
title: "Düşey asimptotlar ve boşluklar"
source: content/S17-functions-and-graphs/11-rational-functions/02-rfn-vertical.md
source_hash: "8d804e5b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir rasyonel fonksiyon, paydasının köklerinde tanımsızdır. Böyle bir sayının yakınında iki şey olabilir. Değerler her sınırın ötesine büyüyebilir; $\frac1x$ fonksiyonunun 0 yakınında olduğu gibi. Ya da değerler bir sayıya yaklaşabilir; $\frac{x^2 - 1}{x - 1} = x + 1$ fonksiyonunun 1 yakınında olduğu gibi. Bu kısımda iki durumu formülden ayırt edeceğiz.

## Düşey asimptotlar

::: definition def:rfn-vertical (Düşey asimptot)
$f$, bir $r > 0$ sayısı için $0 < |x - a| < r$ koşulunu sağlayan her $x$ değerinde tanımlı bir fonksiyon olsun. Her $M > 0$ sayısı için şu koşulu sağlayan bir $\delta > 0$ sayısı varsa $x = a$ doğrusu $f$ fonksiyonunun grafiğinin bir düşey asimptotudur:
$$ |f(x)| > M \quad \text{şu koşulu sağlayan her } x \text{ için: } 0 < |x - a| < \delta. $$
:::

Sözle: $x$'i $a$'ya yeterince yaklaştırarak, ama $a$'ya eşit almayarak, $|f(x)|$ değerini istediğimiz kadar büyük yapabiliriz. Bu durumda grafik $x = a$ doğrusu boyunca yukarı ya da aşağı gider. $x = a$ doğrusuna **düşey asimptot** denir. Burada rasyonel fonksiyonlar için iki yanlı tanım yeterlidir. Genel olarak grafiğin doğruya tek bir yandan böyle yaklaşması da yeterlidir. @prop:rfn-reciprocal[part 4] ile, $y$ ekseni olan $x = 0$ doğrusu $\frac1x$ fonksiyonunun bir düşey asimptotudur: verilen bir $M$ için $\delta = \frac1M$ sayısı işe yarar.

::: lemma lem:rfn-near-value (Bir polinom değerinin yakınında kalır)
$g$, $g(a) \ne 0$ olan bir polinom olsun. O zaman şunu sağlayan bir $\delta > 0$ sayısı vardır:
$$ \tfrac12 |g(a)| < |g(x)| < 2\,|g(a)| \quad \text{şu koşulu sağlayan her } x \text{ için: } |x - a| < \delta. $$
:::

::: proof
$g(a) > 0$ olsun. $g(x) - \frac12 g(a)$ polinomunun $a$'daki değeri $\frac12 g(a) > 0$'dır. @lem:pgr-near ile, bir $\delta_1 > 0$ için $|x - a| < \delta_1$ iken bu polinom pozitif kalır. Yani orada $g(x) > \frac12 g(a) > 0$ olur. Aynı biçimde $2g(a) - g(x)$ polinomunun $a$'daki değeri $g(a) > 0$'dır, bu yüzden $|x - a| < \delta_2$ iken pozitiftir. $\delta_1$ ile $\delta_2$'nin küçüğüne $\delta$ diyelim. $|x - a| < \delta$ için $\frac12 g(a) < g(x) < 2g(a)$ buluruz ve bu sayıların hepsi pozitiftir. $g(a) < 0$ ise aynı işlemi $-g$ için uygulayın.
:::

::: theorem thm:rfn-vertical (Paydanın kökleri)
$f(x) = \frac{p(x)}{q(x)}$ olsun; burada $p$ ve $q$ polinomdur. $a$, $q$ polinomunun katlılığı $k$ olan bir kökü olsun; yani $q(x) = (x - a)^k s(x)$ ve $s(a) \ne 0$ olsun. $p(a) \ne 0$ olduğunu varsayalım. O zaman:

1. $x = a$ doğrusu $f$ fonksiyonunun grafiğinin bir düşey asimptotudur;
2. $a$'nın yakınında $f(x)$'in işareti, $\frac{p(a)}{s(a)}$'nın işareti ile $(x - a)^k$'nin işaretinin çarpımıdır. Yani $k$ tekse $f$, $a$'nın iki yanında zıt işaretlidir; $k$ çiftse $f$, iki yanında da aynı işaretlidir.
:::

::: proof
$q$ polinomunun sonlu sayıda kökü vardır, bu yüzden $0 < |x - a| < r$ için $q(x) \ne 0$ olacak bir $r > 0$ vardır. Yani tanımın istediği gibi $f$ orada tanımlıdır.

@lem:rfn-near-value lemmasını $p$ ve $s$ için uygulayın ve verdiği iki $\delta$ sayısının küçüğüne $\delta_0$ deyin. $|x - a| < \delta_0$ için $|p(x)| > \frac12 |p(a)|$ ve $|s(x)| < 2|s(a)|$ olur; ayrıca $p(x)$ ve $s(x)$, sırasıyla $p(a)$ ve $s(a)$ ile aynı işaretlidir. $K = \frac{|p(a)|}{4|s(a)|}$ koyun. $0 < |x - a| < \delta_0$ için,
$$ |f(x)| = \frac{|p(x)|}{|x - a|^k \, |s(x)|} > \frac{\frac12 |p(a)|}{|x - a|^k \cdot 2|s(a)|} = \frac{K}{|x - a|^k}. $$

1. $M > 0$ olsun. $\delta_0$, 1 ve $\frac{K}{M}$ sayılarının en küçüğüne $\delta$ diyelim. $0 < |x - a| < \delta$ ise $|x - a| < 1$ olur, bu yüzden $|x - a|^k \le |x - a|$ ve
$$ |f(x)| > \frac{K}{|x - a|^k} \ge \frac{K}{|x - a|} > \frac{K}{K/M} = M. $$

2. $0 < |x - a| < \delta_0$ için $f(x) = \frac{p(x)}{s(x)} \cdot \frac{1}{(x - a)^k}$ olur. Birinci çarpan $\frac{p(a)}{s(a)}$'nın işaretini, ikinci çarpan $(x - a)^k$'nin işaretini taşır. Bu kuvvet $x > a$ için pozitiftir. $x < a$ için $k$ tekse negatif, $k$ çiftse pozitiftir.
:::

İkinci madde bize her yandaki yönü söyler. $f$'nin pozitif olduğu yanda grafik asimptot boyunca yukarı çıkar; $f$'nin negatif olduğu yanda aşağı iner. @fig:rfn-vertical üç durumu gösteriyor.

::: figure fig:rfn-vertical {fig=s17-rfn-vertical width=1}
$x = 1$ düşey asimptotu, noktalı çizgiyle. (a) $y = \frac{x + 1}{x - 1}$: paydanın basit kökü var, bu yüzden grafik solda aşağı, sağda yukarı gider. (b) $y = \frac{x + 1}{(x - 1)^2}$: iki katlı kök var ve grafik iki yanda da yukarı gider. (c) $y = -\frac{x + 1}{(x - 1)^2}$: iki katlı kök var ve grafik iki yanda da aşağı gider.
:::

::: example ex:rfn-vertical-find (İki asimptot ve yanları)
$f(x) = \frac{x + 1}{x^2 - 4} = \frac{x + 1}{(x - 2)(x + 2)}$ olsun. Pay 2'de ve $-2$'de 0 değildir, bu yüzden $x = 2$ ve $x = -2$ doğruları düşey asimptottur.

$a = 2$ için: $k = 1$, $s(x) = x + 2$ ve $\frac{p(2)}{s(2)} = \frac34 > 0$. Yani 2'nin yakınında sağda $f(x) > 0$, solda $f(x) < 0$ olur. Grafik $x = 2$ doğrusunun sağında yukarı, solunda aşağı gider.

$a = -2$ için: $k = 1$, $s(x) = x - 2$ ve $\frac{p(-2)}{s(-2)} = \frac{-1}{-4} = \frac14 > 0$. Yine grafik $x = -2$ doğrusunun sağında yukarı, solunda aşağı gider. Kontrol: $f(-1.9) = \frac{-0.9}{(-3.9)(0.1)} \approx 2.3 > 0$.
:::

## Boşluklar

$p(a) = 0$ ve $q(a) = 0$ olduğunda teorem bir şey söylemez. O zaman $x - a$, $p$ ve $q$ için ortak bir çarpandır (@thm:rft-factor) ve onu sadeleştirebiliriz. Ortak kök kalmayana kadar sadeleştiririz.

::: theorem thm:rfn-lowest (En sade biçim)
$f(x) = \frac{p(x)}{q(x)}$ olsun; burada $p$ ve $q$ polinomdur ve hiçbiri sıfır polinomu değildir. O zaman ortak kökü olmayan $p_1$ ve $q_1$ polinomları vardır ve:

1. $f$'nin tanım kümesindeki her $x$ için $f(x) = \frac{p_1(x)}{q_1(x)}$ olur;
2. $q_1$'in her kökü $q$'nun da köküdür.
:::

::: proof
$p$ ve $q$'nun ortak kökü yoksa $p_1 = p$ ve $q_1 = q$ alın. Aksi hâlde $a$ bir ortak kök olsun. Çarpan teoremi ile $p(x) = (x - a)u(x)$ ve $q(x) = (x - a)v(x)$ yazılır. Tanım kümesindeki $x$ için $q(x) \ne 0$ olduğundan $x \ne a$ ve $v(x) \ne 0$ olur ve
$$ \frac{p(x)}{q(x)} = \frac{(x - a)u(x)}{(x - a)v(x)} = \frac{u(x)}{v(x)}. $$
$v$'nin her kökü $q$'nun da köküdür. $v$'nin derecesi $q$'nun derecesinden bir eksiktir. Adımı $u$ ve $v$ ile tekrarlayın. Her adım paydanın derecesini düşürür, bu yüzden sonlu sayıda adımdan sonra ortak kök kalmaz.
:::

Bu kitapta, payı ile paydasının ortak gerçek kökü olmayan böyle bir $\frac{p_1}{q_1}$ kesrinin en sade biçimde olduğunu söyleriz. ($\frac{x^2 + 1}{x(x^2 + 1)}$ gibi bir kesirde $x^2 + 1$ de sadeleşebilir, ama bu, boşlukları ve asimptotları değiştirmez.) $f$'nin tanım kümesi $\frac{p_1}{q_1}$'in tanım kümesinden küçük olabilir: $q$'nun bir $a$ kökü paydadan kaybolmuş olabilir. O zaman $\frac{p_1}{q_1}$, $a$'da tanımlıdır ama $f$ tanımlı değildir.

::: definition def:rfn-hole (Boşluk)
$f$ bir rasyonel fonksiyon olsun ve $\frac{p_1}{q_1}$, $f$'nin tanım kümesindeki her $x$ için $f(x) = \frac{p_1(x)}{q_1(x)}$ olacak biçimde en sade biçimde olsun. $a$, $f$'nin tanım kümesinde olmayan ve $q_1(a) \ne 0$ olan bir sayı olsun. O zaman $f$'nin grafiğinin $\left(a, \frac{p_1(a)}{q_1(a)}\right)$ noktasında bir boşluğu vardır.
:::

**Boşluk**, bir eğriden eksik olan tek bir noktadır. $a$'nın yakınında $f$'nin grafiği $\frac{p_1}{q_1}$'in grafiğidir; bu, kopukluğu olmayan ve $a$'nın üstündeki tek noktası çıkarılmış bir eğridir. Boşluğun noktası $\frac{p_1}{q_1}$ seçimine bağlı değildir. $\frac{p_2}{q_2}$ böyle başka bir kesir ise $p_1 q_2 - p_2 q_1$ polinomunun, tanım kümesindeki bütün sayılar olmak üzere sonsuz çoklukta kökü vardır, bu yüzden sıfır polinomudur (@cor:rft-zero) ve $\frac{p_1(a)}{q_1(a)} = \frac{p_2(a)}{q_2(a)}$ olur.

::: theorem thm:rfn-hole-or-asymptote (Boşluk ya da asimptot)
$f$, @thm:rfn-lowest içindeki gibi tanım kümesinde en sade biçimde $f = \frac{p_1}{q_1}$ olarak yazılan bir rasyonel fonksiyon olsun ve $a$, $f$'nin tanım kümesinde olmayan bir sayı olsun. $q_1(a) \ne 0$ ise $f$'nin grafiğinin $a$'da bir boşluğu vardır. $q_1(a) = 0$ ise $x = a$ doğrusu $f$'nin grafiğinin bir düşey asimptotudur.
:::

::: proof
Birinci durum @def:rfn-hole tanımıdır. İkinci durumda $p_1$ ve $q_1$'in ortak kökü olmadığı için $p_1(a) \ne 0$ olur. @thm:rfn-vertical ile $x = a$ doğrusu $\frac{p_1}{q_1}$'in bir düşey asimptotudur. $f$'nin tanım kümesinde yalnızca sonlu sayıda sayı eksiktir, bu yüzden $a$'ya yeterince yakın ve $x \ne a$ olan $x$ için $f(x) = \frac{p_1(x)}{q_1(x)}$ olur. Yani $x = a$ doğrusu $f$ için de bir düşey asimptottur.
:::

::: example ex:rfn-hole (Bir boşluk ve bir asimptot)
$f(x) = \frac{x^2 - 1}{x^2 - x - 2}$ olsun. Çarpanlarına ayırın: $f(x) = \frac{(x - 1)(x + 1)}{(x - 2)(x + 1)}$. Tanım kümesi 2 ve $-1$ dışındaki bütün $x$ değerleridir. Ortak çarpan $x + 1$ sadeleşir ve tanım kümesinde $f(x) = \frac{x - 1}{x - 2}$ olur; bu en sade biçimdir.

$-1$'de yeni payda $-3 \ne 0$ olduğundan grafiğin $\left(-1, \frac{-2}{-3}\right) = \left(-1, \frac23\right)$ noktasında bir boşluğu vardır. 2'de yeni payda 0'dır, bu yüzden $x = 2$ bir düşey asimptottur. $\frac{x - 1}{x - 2} = 1 + \frac{1}{x - 2}$ olduğundan grafik, merkezi $(2, 1)$ olan ve bir noktası eksik, ötelenmiş bir hiperboldür (@fig:rfn-hole).
:::

::: figure fig:rfn-hole {fig=s17-rfn-hole width=0.6}
$y = \frac{x^2 - 1}{x^2 - x - 2}$ fonksiyonunun grafiği. Bu, $x = 2$ düşey asimptotu (noktalı) olan $y = 1 + \frac{1}{x - 2}$ hiperbolüdür ve $\left(-1, \frac23\right)$ noktasında, içi boş bir nokta ile gösterilen bir boşluğu vardır.
:::

::: pitfall pit:rfn-every-root (Her kök bir asimptot vermez)
“Düşey asimptotlar paydanın köklerindedir” ifadesi yalnızca en sade biçimdeki bir kesir için doğrudur. $\frac{x^2 - 4}{x - 2}$ için payda 2'de 0'dır ama grafik, $(2, 4)$ noktasında bir boşluğu olan $y = x + 2$ doğrusudur. Ortak bir kök de her zaman boşluk vermez: $\frac{x - 1}{(x - 1)^2} = \frac{1}{x - 1}$ ifadesi $x = 1$ asimptotunu korur. Önce her zaman ortak çarpanları sadeleştirin ve tanım kümesinden çıkardığınız sayıların bir listesini tutun.
:::

::: check chk:rfn-vertical
1. $\frac{x - 3}{x^2 - 9}$, $\frac{x^2 + 1}{x^2 - 1}$ ve $\frac{x}{x^3 - x}$ fonksiyonlarının düşey asimptotlarını ve boşluklarını bulun.
2. $f(x) = \frac{2 - x}{(x + 1)^2}$ için grafik, $x = -1$'in her yanında yukarı mı gider, aşağı mı?
3. Grafiğinin $x = 3$ düşey asimptotu ve $(1, 2)$ noktasında bir boşluğu olan, başka düşey asimptotu ya da boşluğu olmayan bir rasyonel fonksiyon bulun.
:::
