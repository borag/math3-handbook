---
title: "Devreler"
source: content/C6-signal-processing/01-lti-systems/08-ltis-continuous.md
source_hash: "0d5b0f3f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 1.1'deki yumuşatıcılar programlardır. Bir direnç ve bir kondansatör aynı işi bir gerilim üzerinde yapar.

## Bir direnç ve bir kondansatör

Sığası $C$ ve gerilimi $v$ olan bir kondansatör $Cv$ yükünü tutar, dolayısıyla içine $Cv'$ akımı akar. Uçlarındaki gerilimler $u$ ve $v$ olduğunda bir $R$ direnci $(u - v)/R$ akımını taşır. @fig:ltis-rc içindeki devrede iki akım aynıdır, dolayısıyla kondansatörün üzerindeki $v(t)$ gerilimi şunu sağlar:
$$ RC\, v'(t) + v(t) = u(t) . $$ {#eq:ltis-rc}
$RC$ çarpımı bir zamandır.

Sürekli zamanda bir sinyal bir $f(t)$ fonksiyonudur ve evrişim, burada $h$ integrallenebilir ve $u$ sınırlı olmak üzere, @def:fub-convolution tanımındaki $\int h(s)\, u(t - s)\, ds$ integralidir.

::: figure fig:ltis-rc {fig=c6-ltis-rc width=1}
(a) Bir direnci ve bir kondansatörü olan devre. (b) $RC = 1$ ms ile, girdinin $0$ zamanında $0$'dan $1$'e çıkan bir basamağına yanıtı ve @eq:ltis-rc-recursion özyinelemesinin saniyede $8000$ örnekteki değerleri. Noktalar eğrinin üzerindedir.
:::

::: proposition prop:ltis-rc (Bir filtre olarak devre) {lean="none: Mathlib has no existence and uniqueness of bounded solutions of a linear differential equation with a piecewise continuous input, given by an integral against an exponential kernel"}
$u$, $\mathbb{R}$ üzerinde sınırlı ve parçalı sürekli olsun. Sınırlı sürekli $v$ fonksiyonları arasında, $u$'nun sürekli olduğu her noktada @eq:ltis-rc denklemini sağlayan yalnız bir fonksiyon vardır, o da şudur:
$$ v(t) = \int_0^\infty h(s)\, u(t-s)\, ds, \qquad h(t) = \frac{1}{RC}\, e^{-t/RC} \ \text{ şunlar için: } t > 0, \quad h(t) = 0 \ \text{ şunlar için: } t < 0 . $$ {#eq:ltis-rc-response}
$u(t) = e^{2\pi i \xi t}$ tonu $v = \hat h(\xi)\, u$ verir; burada şu geçerlidir:
$$ \hat h(\xi) = \frac{1}{1 + 2\pi i RC\, \xi} . $$ {#eq:ltis-rc-frequency}
:::

::: proof
@eq:ltis-rc denklemini $\frac{1}{RC} e^{t/RC}$ ile çarpın. Sol taraf $e^{t/RC} v(t)$'nin türevi olur, dolayısıyla $t_0 < t$ için şu geçerlidir:
$$ e^{t/RC}\, v(t) - e^{t_0/RC}\, v(t_0) = \frac{1}{RC} \int_{t_0}^t e^{r/RC}\, u(r)\, dr . $$ {#eq:ltis-rc-integrated}
$v$ sürekli olduğundan bu, $u$'nun sıçramalarının üzerinden de geçerlidir. $v$ sınırlıysa ikinci terim $t_0 \to -\infty$ iken $0$'a yakınsar. $e^{t/RC}$ ile bölün ve $r = t - s$ koyun; @eq:ltis-rc-response elde edilir. Tersine, $h \ge 0$ ve $\int h = 1$ olduğundan @eq:ltis-rc-response içindeki $v$, $\sup \lvert u \rvert$ ile sınırlıdır. @eq:ltis-rc-integrated eşitliğini sağlar ve türev almak @eq:ltis-rc denklemini verir.

Ton için $v(t) = e^{2\pi i \xi t} \int_0^\infty h(s)\, e^{-2\pi i \xi s}\, ds$'dir ve integral $\frac{1}{RC} \cdot \frac{1}{1/RC + 2\pi i \xi}$'dir.
:::

Demek ki frekans yanıtı, $h$'nin doğru üzerindeki Fourier dönüşümüdür (@def:ftr-fourier-transform); $t$ saniye cinsindense $\xi$ hertz cinsindendir. Kazanç $(1 + (2\pi RC\, \xi)^2)^{-1/2}$'dir. Güç, $2\pi RC\, \xi = 1$ olduğunda yarıya, yani $-3.01$ dB'ye iner. $RC = 1$ ms için bu, $\xi = \frac{1}{2\pi RC} = 159.155$ hertzdedir.

## Örnekleme anlarında devre

Şimdi girdi, sayıları gerilimlere çeviren bir dönüştürücünün yaptığı gibi, örneklerin arasında sabit olsun. Kondansatöre yalnızca $nT$ anlarında bakıyoruz.

::: proposition prop:ltis-rc-sampled (Devre özyinelemeli bir filtredir) {lean="none: the recursion needs the solution formula of the circuit equation from prop:ltis-rc, which the Lean files do not state"}
$T > 0$ ve $a = e^{-T/RC}$ olsun. $v$, $[nT, (n+1)T)$ üzerinde $u(t) = x[n]$ olan bir girdi için @eq:ltis-rc denkleminin sürekli bir çözümü olsun. O zaman her $n$ için, kesin olarak, şu geçerlidir:
$$ v((n+1)T) = a\, v(nT) + (1 - a)\, x[n] . $$ {#eq:ltis-rc-recursion}
:::

::: proof
@eq:ltis-rc-integrated eşitliğini $t_0 = nT$ ve $t = (n+1)T$ ile kullanın. Sağ taraf $x[n]\, (e^{(n+1)T/RC} - e^{nT/RC})$'dir. $e^{(n+1)T/RC}$ ile bölün.
:::

Bu, $x[n]$'nin bir sonraki örneğe etki etmesi dışında, Kısım 1.1'deki özyinelemenin $0.9$ yerine $a$ çarpanı konmuş hâlidir.

::: example ex:ltis-circuit (Devre ve özyinelemesi)
$RC = 1$ ms ve saniyede $8000$ örnek alın; o zaman $T = \frac{1}{8000}$ s ve $a = e^{-1/8} = 0.8825$'tir. $0$'dan $1$'e basamak için özyineleme $1 - a^n$, devre ise $1 - e^{-t/RC}$ verir. Bunlar, @fig:ltis-rc içindeki resmin gösterdiği gibi, her $t = nT$'de çakışır. 200 basamaklı rastgele bir girdi için `examples/C6/lti/` içindeki test, en çok $10^{-12}$ hatayla bir uyuşma bulur.
:::

Uyuşma yalnızca örneklerin arasında sabit olan girdiler için kesindir. Bir ton böyle bir girdi değildir. $\xi$ hertzlik tonda $\omega = 2\pi \xi T$, örnek başına radyan cinsindendir. $\omega = \pi$ olan $4000$ hertzde özyinelemenin kazancı $-24.09$ dB, devreninki $-28.01$ dB'dir.

::: check chk:ltis-continuous
1. Devrenin girdisi her zaman $5$ volttur. @eq:ltis-rc-frequency gereğince kondansatörün üzerindeki gerilim nedir?
2. Bir devrede $R = 1000$ ohm ve $C = 10^{-6}$ faraddır. Gücü hangi frekansta yarıya iner?
:::
