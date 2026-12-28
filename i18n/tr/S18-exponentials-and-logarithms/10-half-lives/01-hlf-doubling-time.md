---
title: İkiye katlanma süresi
source: content/S18-exponentials-and-logarithms/10-half-lives/01-hlf-doubling-time.md
source_hash: "5e258218"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'de bir nicelik her adımda iki katına çıkıyordu: satranç tahtasındaki pirinç taneleri ya da her 20 dakikada bir bölünen bir bakteri kültürü. Üstel büyüyen niceliklerin çoğunda ise bir zaman birimindeki çarpan 2 değildir; örneğin bir saatte 1.15 ya da bir yılda 1.05 olabilir. Bu nicelikler yine iki katına çıkar ama bunun için geçen süreyi hesaplamamız gerekir. Bu sürenin başlangıca bağlı olmadığını ispatlayacağız.

## Hangi andan başlarsak başlayalım aynı süre

$a > 0$ [[initial-value|başlangıç değeri]] ve $b > 1$ [[growth-factor|büyüme çarpanı]] ile bir [[exponential-model|üstel model]] $Q(t) = a \cdot b^t$ alın. Böylece $Q$ [[exponential-growth|üstel büyüme]] gösterir. Bir $t$ anında, $Q(t)$ miktarıyla başlayın. Ne kadar süre sonra miktar iki katına çıkar?

::: theorem thm:hlf-doubling (İkiye katlanma süresi)
$a > 0$ ve $b > 1$ olmak üzere $Q(t) = a \cdot b^t$ olsun. Öyle tek bir $T > 0$ sayısı vardır ki her $t$ gerçek sayısı için $Q(t + T) = 2\,Q(t)$ olur. Bu sayı şudur:
$$ T = \log_b 2 = \frac{\log 2}{\log b} = \frac{\ln 2}{\ln b}. $$
:::

::: proof
Bir $t$ anını sabitleyin ve $s$ bir gerçek sayı olsun. Üslerin toplamı kuralına (@thm:rexp-laws) göre $Q(t + s) = a \, b^{t + s} = a \, b^t \, b^s = Q(t) \, b^s$ olur. $Q(t) = a \, b^t$ sayısı pozitiftir, bu yüzden ona bölebiliriz:
$$ Q(t + s) = 2\,Q(t) \quad \text{ancak ve ancak} \quad b^s = 2. $$
$b^s = 2$ [[exponential-equation|üstel denklemi]] $t$ içermez. @thm:xeq-solve gereğince bu denklemin tek bir çözümü vardır: $s = \log_b 2$, yani 2'nin $b$ tabanına göre [[logarithm|logaritması]]. $2 > 1 = b^0$ olduğundan ve $x \mapsto b^x$ artan olduğundan (@thm:expf-shape) $s > 0$ olur. Taban değiştirme (@thm:logl-change) öbür iki biçimi, yani $\frac{\log 2}{\log b}$ ve $\frac{\ln 2}{\ln b}$ kesirlerini verir.
:::

::: definition def:hlf-doubling-time (İkiye katlanma süresi)
Büyüyen bir $Q(t) = a \cdot b^t$ üstel modelinin **ikiye katlanma süresi** $T = \log_b 2$ sayısıdır. Uzunluğu $T$ olan her zaman aralığında, başlangıç ne olursa olsun, nicelik iki katına çıkar.
:::

@fig:hlf-same-time teoremi gösteriyor. Zaman ekseninde uzunluğu $T$ olan her adım, grafiğin yüksekliğini iki katına çıkarır.

::: figure fig:hlf-same-time {fig=s18-hlf-same-time width=0.7}
$Q(t) = 3 \cdot 1.5^t$ modelinin ikiye katlanma süresi $T = \frac{\log 2}{\log 1.5} \approx 1.71$ olur. $t = 0.5$ başlangıcından itibaren $3.67$, $7.35$, $14.7$ ve $29.4$ yüksekliklerinin her biri, kendinden öncekinin iki katıdır. Zaman eksenindeki aralıklar eşittir.
:::

::: example ex:hlf-culture (Bir bakteri kültürü)
Bir bakteri kültürü her saat $\%15$ büyüyor. İkiye katlanma süresini bulun.

Büyüme çarpanı $b = 1.15$ olur. Buna göre $T = \frac{\log 2}{\log 1.15} \approx \frac{0.30103}{0.06070} \approx 4.96$ saattir. Kontrol edin: $1.15^{4.96} \approx 2.00$.
:::

Aynı adımlar paranın ikiye katlanma süresini de verir. Yılda $\%5$ kazanan ve faizi her yıl eklenen bir paranın çarpanı $b = 1.05$ ve süresi $T = \frac{\log 2}{\log 1.05} \approx 14.21$ yıldır. Bu, Bölüm 8'deki sorunun cevabıdır (@ex:logl-calculator).

## İkiye katlanma süresi ve 2 tabanı

::: proposition prop:hlf-base-two (2 tabanlı model)
$a > 0$, $b > 1$ ve ikiye katlanma süresi $T$ olmak üzere $Q(t) = a \cdot b^t$ olsun. O zaman şu eşitlik geçerlidir:
$$ Q(t) = a \cdot 2^{t/T} \qquad \text{her gerçek sayı için: } t. $$
:::

::: proof
@thm:hlf-doubling gereğince $b^T = 2$ olur. Her iki tarafın $\frac1T$ kuvvetini alın ve kuvvetin kuvveti kuralını (@thm:rexp-laws) kullanın: $b = \left(b^T\right)^{1/T} = 2^{1/T}$. Böylece $b^t = \left(2^{1/T}\right)^t = 2^{t/T}$ ve $Q(t) = a \cdot 2^{t/T}$ olur.
:::

$\frac{t}{T}$ üssü, $t$ süresindeki ikiye katlanmaların sayısını verir. @ex:hlf-culture örneğindeki kültür 10 saatte $\frac{10}{4.96} \approx 2.02$ kez iki katına çıkar ve $1.15^{10} \approx 4.05$ çarpanıyla büyür.

## İki ölçümden ikiye katlanma süresi

Çoğu zaman $b$'yi bilmeyiz. Niceliği iki kez ölçeriz ve ikiye katlanma süresini oranından buluruz.

::: example ex:hlf-two-counts (İki hücre sayımı)
Bir biyolog 2. saatte 500 hücre, 8. saatte 4500 hücre sayıyor. Büyümenin üstel olduğunu varsayın. İkiye katlanma süresini bulun.

6 saatte sayı $\frac{4500}{500} = 9$ çarpanıyla büyür. 6 saatteki ikiye katlanma sayısı $\log_2 9 = \frac{\log 9}{\log 2} \approx 3.17$ olur. Buna göre $T \approx \frac{6}{3.17} \approx 1.89$ saattir.
:::

Örnekteki yöntem her ölçüm çifti için işe yarar. $Q$, $D$ süresinde $F > 1$ çarpanıyla büyüyorsa $F = 2^{D/T}$ olur, yani $\frac{D}{T} = \log_2 F$ olur. Buradan şu bulunur:
$$ T = \frac{D}{\log_2 F} = \frac{D \log 2}{\log F}. $$
Aynı fikir üç katına çıkma süresini de verir: bu süre $T \log_2 3 \approx 1.585\,T$ olur.

::: check chk:hlf-doubling-time
1. $t$ yıl cinsinden olmak üzere $Q(t) = 7 \cdot 1.08^t$ modelinin ikiye katlanma süresini bulun.
2. Bir kasabanın nüfusu 6 yılda 20 000'den 26 000'e çıkıyor. Büyümenin üstel olduğunu varsayın. İkiye katlanma süresini bulun.
3. Bir modelin ikiye katlanma süresi 3 gündür. Nicelik 12 günde hangi çarpanla büyür? 1 günde?
4. 8 çarpanıyla büyümek için geçen sürenin üç ikiye katlanma süresi olduğunu gösterin.
:::
