---
title: Top ne kadar yükselir?
source: content/S15-polynomials-and-quadratic-equations/10-max-min/03-mm-throws.md
source_hash: "30896693"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dümdüz yukarı atılan bir top yavaşlar, tepede bir an durur ve geri düşer. Dünya'nın yüzeyine yakın bir yerde, $t$ saniye sonraki yüksekliği şuna yakındır:
$$ h(t) = h_0 + vt - 5t^2 \ \text{metre}. $$
Burada $h_0$ topun elden çıktığı yüksekliktir, metre cinsindendir. $v$ ise topun o anda yukarı doğru hızıdır, metre bölü saniye cinsindendir. $5$ sayısı, düşen bir cismin ivmesinin yarısıdır. Bu ivme yaklaşık $10\ \text{m}/\text{s}^2$'dir. Model havayı hesaba katmaz. Bölüm 9'da fıskiye için aynı modeli kullanmıştık.

## En yüksek nokta

::: proposition prop:mm-throw (Bir atışın en yüksek noktası)
$v > 0$ olsun ve $h(t) = h_0 + vt - 5t^2$ olsun.

1. En büyük yükseklik $h_0 + \frac{v^2}{20}$'dir ve $t = \frac{v}{10}$ anında ulaşılır.
2. Her $s$ için $\frac{v}{10} - s$ ve $\frac{v}{10} + s$ anlarındaki yükseklikler eşittir.
:::

::: proof
Burada $a = -5 < 0$ ve tepe noktası $t = -\frac{v}{2 \cdot (-5)} = \frac{v}{10}$ anındadır. @thm:mm-quadratic-extreme gereği en büyük yükseklik şudur:
$$ h\left(\frac{v}{10}\right) = h_0 + \frac{v^2}{10} - \frac{5v^2}{100} = h_0 + \frac{v^2}{20}. $$
2. madde için $h$'yi tepe noktası biçiminde yazalım: $h(t) = -5\left(t - \frac{v}{10}\right)^2 + h_0 + \frac{v^2}{20}$. $t = \frac{v}{10} \pm s$ anlarında kare, iki işaret için de $s^2$ olur. Bu yüzden iki yükseklik eşittir.
:::

2\. madde şunu söyler: top, bir yükseklikten tepeye çıkarken geçen süre kadar, tepeden o yüksekliğe düşerken de zaman harcar.

::: example ex:mm-throw
Bir top elden 1.5 m yükseklikte, yukarı doğru 20 m/s hızla çıkıyor. O zaman $h(t) = 1.5 + 20t - 5t^2$ olur (@fig:mm-ball).

Tepe: $t = \frac{20}{10} = 2$ s ve $h = 1.5 + \frac{400}{20} = 21.5$ m.

Elin yüksekliğine geri dönüş: 2. maddeye göre $t = 4$ s anındadır, çünkü $0$ anı tepeden 2 saniye öncedir.

Yere düşüş: $1.5 + 20t - 5t^2 = 0$, yani $5t^2 - 20t - 1.5 = 0$. Tepe noktası biçimi $5(t - 2)^2 = 21.5$ verir, buradan $(t - 2)^2 = 4.3$ olur. Zaman atıştan sonradır, bu yüzden $t = 2 + \sqrt{4.3} \approx 4.07$ s.
:::

::: figure fig:mm-ball {fig=s15-mm-ball width=0.8}
Topun $h = 1.5 + 20t - 5t^2$ yüksekliğinin zamana göre grafiği. Tepe noktası $(2, 21.5)$'tir. Top, elin yüksekliği olan 1.5 m'de $t = 0$ ve $t = 4$ anlarındadır ve yere $t = 4.07$ s civarında düşer.
:::

::: pitfall pit:mm-graph-not-path
@fig:mm-ball topun yolunun resmi değildir. Top tek bir düşey doğru üzerinde dümdüz yukarı ve aşağı hareket eder. Parabol, yüksekliğin zamana göre grafiğidir.
:::

## Hız ve yükseklik

Elin üstündeki en büyük yükseklik $\frac{v^2}{20}$'dir. Bu yükseklik, hızın karesiyle büyür.

::: example ex:mm-speed
(a) Bir top, elin 5 m üstüne çıkmak için elden ne kadar hızlı çıkmalıdır? $\frac{v^2}{20} = 5$ olmalıdır, buradan $v^2 = 100$ ve $v = 10$ m/s bulunur.

(b) Bu hızın iki katıyla, yani 20 m/s ile top elin $\frac{400}{20} = 20$ m üstüne çıkar. Hız iki katına çıkınca yükseklik dört katına çıkar.
:::

::: example ex:mm-time-above
@ex:mm-throw içindeki top ne kadar süre 16.5 m'den daha yüksekte kalır?

$1.5 + 20t - 5t^2 = 16.5$ denklemini çözelim: $5t^2 - 20t + 15 = 0$, yani $t^2 - 4t + 3 = 0$ ve kökler $1$ ile $3$'tür. Parabol aşağı doğru açıldığı için bu anlar arasında top 16.5 m'den yüksektedir. Yani $3 - 1 = 2$ saniye boyunca daha yüksektedir. İki an, @prop:mm-throw önermesinin 2. maddesinin dediği gibi $t = 2$ tepe anına göre simetriktir.
:::

::: pitfall pit:mm-negative-time
@ex:mm-throw içindeki $h(t) = 0$ denkleminin $2 - \sqrt{4.3} \approx -0.07$ diye bir kökü de vardır. Bu, uçuşun bir anı değildir, çünkü uçuş $t = 0$ anında başlar. İzin verilen değerleri her zaman kontrol edin.
:::

::: check chk:mm-throws
1. Bir taş yerden yukarı doğru 15 m/s hızla atılıyor. En büyük yüksekliğini ve yere düştüğü anı bulun.
2. Bir topun en büyük yüksekliği elin 45 m üstündedir. Top elden hangi hızla çıkmıştır?
3. @ex:mm-throw içindeki top $t = 1$ anında 16.5 m yüksekliktedir. Hesap yapmadan, bu yüksekliğe tekrar ne zaman gelir?
:::
