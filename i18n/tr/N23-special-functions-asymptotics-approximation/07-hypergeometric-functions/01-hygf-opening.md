---
title: Sarkaç ve genel bir seri
source: content/N23-special-functions-asymptotics-approximation/07-hypergeometric-functions/01-hygf-opening.md
source_hash: "dcb4ddb2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Seri olarak bir periyot

Bir sarkaç $-\theta_0$ ile $\theta_0$ açıları arasında salınır. Açısı $\theta'' = -\frac gL \sin \theta$ denklemini sağlar ve küçük salınımların periyodu $T_0 = 2\pi \sqrt{L/g}$'dir. Daha büyük salınımlar için N5, kesin periyodu enerjiden buldu (@eq:ell-pendulum):
$$ \frac{T}{T_0} = \frac2\pi \, K \Big( \sin \frac{\theta_0}{2} \Big) , \qquad K(k) = \int_0^{\pi/2} \frac{d\varphi}{\sqrt{1 - k^2 \sin^2 \varphi}} \quad (0 \le k < 1) . $$ {#eq:hygf-pendulum}
Bu bölümde $K$'nin argümanı her zaman $k$ *modülüdür*. Birçok tablo ve program onun yerine $m = k^2$ parametresini kullanır.

$K$'yi bir seriyle hesaplıyoruz. Binom serisi (@prop:cps-binomial) şunu verir:
$$ \frac{1}{\sqrt{1 - k^2 \sin^2 \varphi}} = \sum_{n=0}^{\infty} \frac{(\frac12)_n}{n!} \, k^{2n} \sin^{2n} \varphi , $$
Burada $(a)_n = a(a + 1) \cdots (a + n - 1)$, @eq:gmfn-pochhammer içindeki Pochhammer sembolüdür. $k < 1$ için seri $\varphi$'ye göre düzgün yakınsar, dolayısıyla her terimin integralini alabiliriz. $t = \sin^2 \varphi$ ve @prop:gz-beta-gamma ile
$$ \int_0^{\pi/2} \sin^{2n} \varphi \, d\varphi = \frac12 \int_0^1 t^{n - 1/2} (1 - t)^{-1/2} \, dt = \frac{\Gamma(n + \frac12) \, \Gamma(\frac12)}{2 \, \Gamma(n + 1)} = \frac\pi2 \cdot \frac{(\frac12)_n}{n!} . $$
Sonuç şudur:
$$ \frac2\pi \, K(k) = \sum_{n=0}^{\infty} \bigg( \frac{(\frac12)_n}{n!} \bigg)^2 k^{2n} = 1 + \frac{k^2}{4} + \frac{9 k^4}{64} + \frac{25 k^6}{256} + \cdots , \qquad 0 \le k < 1 . $$ {#eq:hygf-k-series}
Bütün terimler pozitiftir, dolayısıyla her kısmi toplam gerçek değerden küçüktür. @fig:hygf-pendulum bunlardan ikisini gösteriyor.

::: figure fig:hygf-pendulum {fig=n23-hygf-pendulum width=0.8}
$0^\circ$'den $175^\circ$'ye kadar $\theta_0$ genliğinin bir fonksiyonu olarak $T/T_0$ oranı (kalın). Onun altında, $k = \sin \frac{\theta_0}{2}$ ile @eq:hygf-k-series serisinin $1 + \frac{k^2}{4}$ ve $1 + \frac{k^2}{4} + \frac{9k^4}{64}$ kısmi toplamları vardır. Nokta, $90^\circ$'deki $1.1803$ değeridir.
:::

::: example ex:hygf-period (90 derecedeki periyot)
$\theta_0 = 90^\circ$ için $k^2 = \sin^2 45^\circ = \frac12$'dir. Kesin değer $T/T_0 = 1.1803405990$'dır. Serinin iki terimi $1 + \frac18 = 1.125$, üç terimi $1.160156$ verir. Küçük salınımlar için $\sin^2 \frac{\theta_0}{2} \approx \frac{\theta_0^2}{4}$'tür ve seri, iyi bilinen $T/T_0 \approx 1 + \frac{\theta_0^2}{16}$ kuralına dönüşür. $\theta_0 = \frac\pi2$'de kural $1.154213$ verir ve hatası (kural eksi değer) $-0.0261$'dir.

Burada $k^{2n}$'li terim $\frac{2^{-n}}{\pi n}$'ye yakındır ve 31 terim $10^{-11}$'in altında bir hata verir. $\theta_0 = 175^\circ$ için $k^2 = 0.998097$'dir ve serinin binlerce terimi gerekir. @sec:hygf-connection bu durum için daha iyi bir formül bulur.
:::

## İki terimin oranı

@eq:hygf-k-series ne tür bir seridir? Komşu iki terimin oranı şudur:
$$ \frac{\text{terim } n + 1}{\text{terim } n} = \frac{(n + \frac12)(n + \frac12)}{(n + 1)(n + 1)} \, k^2 . $$
Bu, $n$'nin rasyonel bir fonksiyonu çarpı sabit bir sayıdır. Bildiğimiz başka seriler de aynı özelliği taşır.

| Fonksiyon | Seri | $n + 1$ ve $n$ numaralı terimlerin oranı |
| --- | --- | --- |
| $\frac1z \operatorname{Log}(1 + z)$ | $\sum \frac{(-1)^n z^n}{n + 1}$ | $\frac{(n + 1)(n + 1)}{(n + 2)(n + 1)} \cdot (-z)$ |
| $\frac1z \arcsin z$ | $\sum \frac{(1/2)_n}{n!} \cdot \frac{z^{2n}}{2n + 1}$ | $\frac{(n + 1/2)(n + 1/2)}{(n + 3/2)(n + 1)} \cdot z^2$ |
| $(1 - z)^{-a}$ | $\sum \frac{(a)_n}{n!} \, z^n$ | $\frac{(n + a)(n + b)}{(n + b)(n + 1)} \cdot z$ |

Son satırda $b$, $\{0, -1, -2, \dots\}$ içinde olmayan herhangi bir sayıdır. Tek bir örüntü sarkacı ve bu üç satırı içerir: $a$, $b$, $c$ parametreleriyle oran şudur:
$$ \frac{(n + a)(n + b)}{(n + c)(n + 1)} \cdot z . $$ {#eq:hygf-quotient}
$z$ değişkeni $k^2$, $-z$, $z^2$ ya da $z$'nin yerini tutar. İlk terim 1 ise, oranlar bütün seriyi belirler. Bu, üç parametreli ve bir değişkenli bir fonksiyon verir. Bu fonksiyon hakkındaki bir teorem, aynı anda logaritmalar, arksinüsler, kuvvetler, eliptik integraller ve birçok polinom hakkında bir teoremdir.

Üstel seride oran $\frac{z}{n + 1}$'dir. Payda çarpanı yoktur, dolayısıyla o bir limit durumdur; Bessel fonksiyonları da öyledir. @sec:hygf-confluent ikisinin arasındaki bir aileyi ele alır.

::: check chk:hygf-opening
1. @eq:hygf-k-series serisinin üç terimiyle $\theta_0 = 60^\circ$ için $T/T_0$'ı hesaplayın.
2. $\sum_{n \ge 0} \frac{z^n}{2n + 1}$ serisine hangi $a$, $b$, $c$ aittir?
3. $\sum_{n \ge 0} \frac{z^n}{n^2 + 1}$, oranı @eq:hygf-quotient biçiminde olan bir seri midir? Karmaşık parametrelere ve bir çarpana daha izin verin.
:::
