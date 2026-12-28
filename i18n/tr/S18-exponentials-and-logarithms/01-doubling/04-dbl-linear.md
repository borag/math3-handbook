---
title: "Toplamak mı, çarpmak mı"
source: content/S18-exponentials-and-logarithms/01-doubling/04-dbl-linear.md
source_hash: "f3576e73"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir teyze, yeğenine harçlık için iki plan sunuyor. A planı 1. ayın sonunda 100 lira, 2. ayın sonunda 200 lira öder ve her ay 100 lira daha ekler. B planı 1. ayın sonunda 1 lira, 2. ayın sonunda 2 lira öder ve her ay bir öncekinin iki katını öder. A planı çok daha iyi görünüyor. Gerçekten öyle mi?

## İki kural arasında bir yarış

$n$. ayda A planı $100n$, B planı $2^{n-1}$ lira öder. Tablo ikisini karşılaştırır.

| ay $n$ | 1 | 4 | 7 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|
| A planı: $100n$ | 100 | 400 | 700 | 1000 | 1100 | 1200 |
| B planı: $2^{n-1}$ | 1 | 8 | 64 | 512 | 1024 | 2048 |

On bir ay boyunca A planı daha fazla öder. 12. ayda B planı onu geçer ve ondan sonra B planı hızla uzaklaşır (@fig:dbl-race). 20. ayda B planı $2^{19} = 524\,288$ lira öder, A planı ise 2000 lira öder. Toplam ödemede ise B planı daha geç öne geçer: ilk yılın sonunda A planı toplam 7800, B planı 4095 lira ödemiştir. B'nin toplamı A'nınkini ilk kez 14. ayda geçer.

::: figure fig:dbl-race {fig=s18-dbl-race width=0.85}
İki plan ay ay. A planı, $100n$, bir doğru üzerindedir. B planı, $2^{n-1}$, 0'a yakın başlar ve yukarı doğru kıvrılır. A planını 11. ay ile 12. ay arasında geçer.
:::

A planı her adımda sabit bir miktar ekler, bu yüzden değerleri bir doğru üzerinde bulunur. Bu doğru, bir [[linear-function|doğrusal fonksiyonun]] grafiğidir. B planı sabit bir çarpanla çarpar. Başlangıçta 1'e uygulanan 2 çarpanı yalnızca 1 ekler, bu da 100'den çok azdır. Ama B planının eklediği miktar planın kendisiyle birlikte büyür, A planının eklediği miktar ise 100 olarak kalır.

## Bernoulli eşitsizliği

Çarpanı 1'den büyük ve başlangıç değeri pozitif olan bir büyüme, böyle bir yarışı eninde sonunda kazanır. Bunu ispatlamak için $1 + r$ çarpanıyla büyümeyi, sabit $r$ miktarıyla büyümeyle karşılaştırırız.

::: proposition prop:dbl-bernoulli (Bernoulli eşitsizliği)
$r \ge -1$ olsun. Her $n \ge 1$ doğal sayısı için şu eşitsizlik geçerlidir:
$$ (1 + r)^n \ge 1 + nr. $$
:::

::: proof
$n = 1$ için iki taraf da $1 + r$'dir. ($r \ne -1$ ise eşitsizlik $n = 0$ için de doğrudur: iki taraf da 1'dir.) Şimdi eşitsizliğin bir $n$ için doğru olduğunu varsayalım, yani $(1 + r)^n \ge 1 + nr$. İki tarafı $1 + r$ ile çarpalım. Bu sayı negatif olmadığı için eşitsizliğin yönü değişmez:
$$ (1 + r)^{n+1} \ge (1 + nr)(1 + r) = 1 + (n + 1)r + nr^2 \ge 1 + (n + 1)r. $$
Son adım doğrudur, çünkü $nr^2 \ge 0$. Demek ki $n$ için eşitsizlik, $n + 1$ için eşitsizliği verir. Eşitsizlik $n = 1$ için doğrudur, o hâlde $n = 2$ için, sonra $n = 3$ için ve böylece her $n \ge 1$ doğal sayısı için doğrudur.
:::

İspat bir merdiven gibi her $n$'den sonrakine çıkar. S20 Diziler ve Seriler kitabı bu türden ispatı, yani tümevarımla ispatı inceler. @fig:dbl-bernoulli eşitsizliği $r = 0.2$ için gösterir: $(n, 1.2^n)$ noktaları $n = 0$ ve $n = 1$ için $y = 1 + 0.2n$ doğrusunun üzerindedir, $n \ge 2$ için doğrunun yukarısındadır.

::: figure fig:dbl-bernoulli {fig=s18-dbl-bernoulli width=0.8}
$r = 0.2$ için Bernoulli eşitsizliği. $n = 0, \dots, 10$ için $(n, 1.2^n)$ noktaları ve $y = 1 + 0.2n$ doğrusu. Noktalar $n = 0$ ve $n = 1$ için doğru üzerindedir, ondan sonra doğrunun yukarısındadır. Aradaki fark $n$ ile birlikte büyür.
:::

Eşitsizliğin hemen bir kullanımı vardır. Yalnızca yarılanmanın değil, her üstel azalmanın her pozitif düzeyin altına düştüğünü ispatlar.

::: proposition prop:dbl-decay-small (Üstel azalan her nicelik her pozitif düzeyin altına düşer)
$0 < b < 1$ ve $\varepsilon > 0$ olsun. $b^n < \varepsilon$ olan bir $n$ doğal sayısı vardır.
:::

::: proof
$\frac{1}{b} = 1 + r$ yazalım. O zaman $r > 0$ olur, çünkü $\frac1b > 1$. @prop:dbl-bernoulli önermesine göre $\left(\frac1b\right)^n \ge 1 + nr > nr$. $nr > \frac{1}{\varepsilon}$ olacak biçimde, yani $n > \frac{1}{r\varepsilon}$ olacak biçimde bir $n$ seçin. O zaman $\frac{1}{b^n} > \frac{1}{\varepsilon}$ olur, yani $b^n < \varepsilon$.
:::

## Çarpmak toplamayı yener

Bernoulli eşitsizliği, $(1 + r)^n$ ifadesinin en az $1 + nr$ olduğunu söyler. Bu doğrusal bir kuraldır. Her doğrusal kuralı yenmek için biraz daha fazlasına ihtiyacımız var. Aynı yöntemle daha güçlü bir sınır ispatlanır (@exr:dbl-bernoulli-two): $r \ge 0$ ve her $n \ge 0$ doğal sayısı için şu eşitsizlik geçerlidir:
$$ (1 + r)^n \ge 1 + nr + \frac{n(n - 1)}{2} r^2. $$

::: proposition prop:dbl-wins (Bir çarpanla büyüme, bir miktarla büyümeyi yener)
$b > 1$ olsun, $c \ge 0$ ve $d \ge 0$ olsun. $n \ge 1 + \frac{2(c + d)}{(b - 1)^2}$ olan her $n$ doğal sayısı için $b^n > c + dn$ olur.
:::

::: proof
$r = b - 1 > 0$ alalım. $n$, önermedeki gibi olsun; yani $n \ge 1$ ve $\frac{(n - 1)r^2}{2} \ge c + d$. Daha güçlü sınıra göre şu eşitsizlik geçerlidir:
$$ b^n \ge 1 + nr + n \cdot \frac{(n - 1) r^2}{2} \ge 1 + nr + n(c + d). $$
Şimdi $n(c + d) = nc + nd \ge c + dn$ olur, çünkü $n \ge 1$ ve $c \ge 0$. Ayrıca $1 + nr > 0$. Demek ki $b^n > c + dn$.
:::

$a > 0$ için $a \cdot b^n > c + dn$ eşitsizliği $b^n > \frac{c}{a} + \frac{d}{a} n$ demektir; önermeyi $\frac{c}{a}$ ve $\frac{d}{a}$ ile kullanırız. İspattaki sınır gerekenden çok büyüktür. A planı ve B planı için $2^n > 200n$ gerekir. İspat bunu $n = 401$'den itibaren verir. Tablo ise B planının A planını ilk kez $n = 12$'de geçtiğini gösterir. Sonra da önde kalır, çünkü $2^n$ her adımda 2 katına çıkar, $200n$ ise $n \ge 2$ için bir adımda 2 katından az artar: $200(n + 1) < 2 \cdot 200n$. Bir sınırın var olduğunu ispatlamak yine de yararlıdır: sayılar ne olursa olsun yarışın hep aynı biçimde bittiğini söyler.

::: check chk:dbl-linear
1. Bir dizi 1000'den başlar ve her adımda 50 ekler. İkinci bir dizi 1'den başlar ve her adımda 3 ile çarpar. İkinci dizi birinciyi hangi adımda geçer?
2. Bernoulli eşitsizliğini $r = 0.5$ ve $n = 4$ için kontrol edin. Aradaki fark ne kadardır?
3. Bernoulli eşitsizliği $r \ge -1$ ister. $r = -4$ ve $n = 3$ için iki tarafı da hesaplayın.
4. Bir $n$ için $0.9^n$ sayısı $0.001$'den küçük müdür? Böyle bir $n$ vermek için @prop:dbl-decay-small önermesini kullanın.
:::
