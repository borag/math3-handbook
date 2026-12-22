---
title: İntegrali olmayan bir fonksiyon
source: content/N1-calculus/10-riemann-integral/08-ri-not-integrable.md
source_hash: "f0347414"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Monoton fonksiyonlar ve sürekli fonksiyonlar integrallenebilirdir. @sec:ri-properties kurallarıyla bunlardan kurulan fonksiyonlar da öyledir. Bu kısım, integrallenebilir olmayan sınırlı fonksiyonların da bulunduğunu gösterir ve tam koşulu ispatsız olarak verir. Bu koşulu ölçü ve integrasyon cildi ispatlar.

Bölüm 5'teki Dirichlet fonksiyonu $D$'yi hatırlayın (@prop:cont-dirichlet): $x$ rasyonel olduğunda $D(x) = 1$, $x$ irrasyonel olduğunda $D(x) = 0$'dır. Fonksiyon sınırlıdır ve her noktada süreksizdir.

::: proposition prop:ri-dirichlet (Dirichlet fonksiyonu integrallenebilir değildir)
$a < b$ olmak üzere her $[a, b]$ aralığında, her $P$ bölüntüsü için Dirichlet fonksiyonunda $L(D, P) = 0$ ve $U(D, P) = b - a$ olur. Böylece $L(D) = 0 < b - a = U(D)$ olur ve $D$, $[a, b]$ üzerinde integrallenebilir değildir.
:::

::: proof
$P$'nin her $[x_{k-1}, x_k]$ parçasının genişliği pozitiftir. @thm:reals-rationals-dense gereğince parça bir rasyonel sayı içerir, dolayısıyla $M_k = 1$ olur. Parça bir irrasyonel sayı da içerir: yoğunluk gereğince yeterince büyük bir $n$ için $x_{k-1} < r < x_k - \tfrac{\sqrt2}{n}$ olacak biçimde bir $r$ rasyoneli vardır. O zaman $r + \sqrt2/n$ irrasyoneldir ve parçanın içinde yer alır. Dolayısıyla $m_k = 0$ olur. Bu yüzden her $P$ için $L(D, P) = 0$ ve $U(D, P) = \sum \Delta x_k = b - a$ olur. Bütün $P$'ler üzerindeki supremum ile infimum da aynı sayılardır.
:::

::: lean prop:ri-dirichlet
:::

@fig:ri-dirichlet-not-integrable durumu gösteriyor. Hiçbir inceltme işe yaramaz, çünkü her parça ne kadar kısa olursa olsun iki türden de nokta içerir. Riemann toplamları da aynı şeyi gösterir: rasyonel etiketler $b - a$ toplamını, irrasyonel etiketler 0 toplamını verir ve her bölüntü için iki tür etiket de vardır.

::: figure fig:ri-dirichlet-not-integrable {fig=n1-dirichlet-not-integrable width=1}
(a) $[0, 1]$ üzerinde Dirichlet fonksiyonu, noktalardan oluşan iki doğru olarak çizilmiştir: rasyonel noktalarda değer 1, irrasyonel noktalarda değer 0'dır. (b) Her bölüntü için, burada beş parçalı bir bölüntü için, her parça iki türden de nokta içerir. Üst dikdörtgenler birim kareyi doldurur, alt dikdörtgenler ise düzdür. Dolayısıyla $U(f, P) = 1$ ve $L(f, P) = 0$ olur.
:::

İkinci bir başarısızlık türü, sınırsız bir fonksiyondur. $0 < x \le 1$ için $f(x) = 1/x$ ve $f(0) = 0$ olsun. Fonksiyonun üst toplamları yoktur, çünkü $f$ her bölüntünün ilk parçasında sınırsızdır. Bu yüzden $[0, 1]$ üzerinde Riemann integrallenebilir değildir. Riemann toplamları da başarısızlığı gösterir: ilk $[0, x_1]$ parçasında $t_1 = x_1/K$ etiketi $f(t_1) x_1 = K$ terimini verir ve bu terim istediğimiz kadar büyük olabilir. Ama 0 yakınında aynı biçimde sınırsız olan $1/\sqrt x$ fonksiyonu, Bölüm 12'nin gösterdiği gibi, sonlu alanlı bir bölgeyi çevreler. Bölüm 12 bu tür fonksiyonları has olmayan integrallerle, yani $c \to 0^+$ iken $[c, 1]$ üzerindeki integrallerin limitleri olarak ele alır.

## Lebesgue ölçütü

Dirichlet fonksiyonu her yerde süreksiz olduğu için integrallenemez. Bir monoton fonksiyonun sonsuz çoklukta süreksizliği olabilir ve yine de integrallenebilirdir. Bölüm 5'teki Thomae fonksiyonu her rasyonel noktada süreksizdir ve integrallenebilirdir (@exr:ri-thomae). Demek ki soru, süreksizlik kümesinin ne kadar büyük olabileceğidir. Cevap için bir kavrama daha ihtiyaç var.

Her $\varepsilon > 0$ için $A$'yı örten ve uzunlukları toplamı $\varepsilon$'dan küçük olan sayılabilir çoklukta açık aralık varsa, $A \subseteq \mathbb{R}$ kümesine sıfır ölçülü denir. Tek bir nokta sıfır ölçülüdür, sonlu bir küme de öyledir. Sayılabilir bir $\{a_1, a_2, a_3, \dots\}$ kümesi sıfır ölçülüdür: $a_n$'yi $\varepsilon/2^{n+1}$ uzunluğunda bir aralıkla örtün, uzunluklar toplamı en çok $\varepsilon/2$ olur. Sayılabilir kümeler F1, Bölüm 10'daki kümelerdir. Dolayısıyla rasyonel sayılar yoğun olmalarına rağmen sıfır ölçülüdür. $a < b$ olmak üzere $[a, b]$ aralığı sıfır ölçülü değildir. Bu olgunun ispatı daha çok araç ister ve ölçü ve integrasyon cildi onu verir.

::: remark rem:ri-lebesgue (Lebesgue ölçütü)
Henri Lebesgue 1902'de şunu ispatladı: $[a, b]$ üzerinde sınırlı bir $f$ fonksiyonu, ancak ve ancak $f$'nin süreksiz olduğu noktaların kümesi sıfır ölçülü ise Riemann integrallenebilirdir. İspat, kendi yeri olan ölçü ve integrasyon cildine aittir. @exr:ri-lebesgue-criterion onun ana hatlarını verir. Ölçüt, bu bölümdeki örnekleri bir anda açıklar. Sürekli bir fonksiyonun süreksizliği yoktur. Bir monoton fonksiyonun sayılabilir çoklukta süreksizliği vardır (@prop:monotone-discontinuities-countable). Thomae fonksiyonunun süreksiz olduğu noktalar tam olarak rasyonel noktalardır, yani sayılabilir bir kümedir. Dirichlet fonksiyonu $[a, b]$ aralığının bütün noktalarında süreksizdir ve bu küme sıfır ölçülü değildir.
:::

Riemann integralinin ikinci bir zayıflığı vardır ve bu zayıflık Lebesgue'ü yeni bir integrale götürdü. $q_1, q_2, q_3, \dots$ sayıları $[0, 1]$ içindeki rasyonel sayılar olsun ve $f_n$, $q_1, \dots, q_n$ noktalarında 1, başka yerlerde 0 olsun. Her $f_n$ sonlu sayıda noktada 0'dan farklıdır, dolayısıyla integrallenebilirdir ve $\int_0^1 f_n = 0$ olur (@exr:ri-change-one-point). Her $x$ için $f_n(x)$ değerleri artar ve $D(x)$'e yakınsar. Demek ki her birinin integrali 0 olan, artan ve 1 ile sınırlı bir integrallenebilir fonksiyonlar dizisinin limitinin Riemann integrali yoktur. Bölüm 14, integrallenebilir fonksiyonların düzgün limitlerinin integrallenebilir olduğunu gösterir. Lebesgue integrali de bunun gibi limitler için sorunu ortadan kaldırır.

::: check chk:ri-not-integrable
1. $[0, 1]$ üzerinde, rasyonel $x$ için $f(x) = x$ ve irrasyonel $x$ için $f(x) = 0$ olsun. $n$ eşit parça için $U(f, P_n)$ ve $L(f, P_n)$ değerlerini hesaplayın. $f$ integrallenebilir mi?
2. $\{1, \tfrac12, \tfrac13, \dots\}$ kümesinin sıfır ölçülü olduğunu doğrudan bir örtüyle gösterin.
3. $[0, 1]$ üzerinde $\{1, \tfrac12, \tfrac13, \dots\}$ kümesinde 1, başka yerlerde 0 olan fonksiyonun integrallenebilir olup olmadığına karar vermek için @rem:ri-lebesgue kullanın.
:::
