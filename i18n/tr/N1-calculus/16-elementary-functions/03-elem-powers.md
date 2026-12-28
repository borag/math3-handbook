---
title: Gerçek üslü kuvvetler
source: content/N1-calculus/16-elementary-functions/03-elem-powers.md
source_hash: "68b292f7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$2^{\sqrt 2}$ nedir? Okul; $2^n$, $2^{-n} = 1/2^n$ ve $2^{p/q} = \sqrt[q]{2^p}$ ifadelerine anlam verir, ama irrasyonel bir üsse anlam vermez. $r_n \to \sqrt 2$ olacak şekilde rasyonel sayılar alıp $2^{r_n}$ dizisinin yakınsamasını umabiliriz. $\exp$ ve $\ln$ ile daha kısa bir yol vardır. Bir $n$ tam sayısı için $2^n = (\exp \ln 2)^n = \exp(n \ln 2)$ olur ve sağ taraf her gerçek üs için anlamlıdır.

::: definition def:real-power (Gerçek üslü kuvvetler)
$a > 0$ ve $x \in \mathbb{R}$ olsun. $a^x$ **gerçek üslü kuvvet**i (real power) şöyle tanımlanır:
$$ a^x = \exp(x \ln a) . $$ {#eq:elem-real-power}
:::

::: lean def:real-power
:::

Böylece $2^{\sqrt 2} = \exp(\sqrt 2 \cdot 0.693147\dots) = 2.665144\dots$ olur. Tanım, eski tanımın geçerli olduğu yerlerde eskisiyle uyuşur. Bir $n$ tam sayısı için @prop:elem-exp-positive önermesinin 4. maddesi $\exp(n \ln a) = (\exp \ln a)^n = a^n$ eşitliğini verir. $q \ge 1$ olan bir $p/q$ rasyonel sayısı için $(\exp(\tfrac pq \ln a))^q = \exp(p \ln a) = a^p$ olur, yani $\exp(\tfrac pq \ln a)$, $a^p$ sayısının pozitif $q$. dereceden köküdür. $a = e$ için $\ln e = 1$ olduğundan Kısım 1'deki gibi $e^x = \exp x$ bulunur.

::: proposition prop:power-rules (Üs kuralları)
$a, b > 0$ ve $x, y \in \mathbb{R}$ olsun. O zaman

1. $a^{x+y} = a^x a^y$ ve $a^{-x} = 1/a^x$;
2. $\ln(a^x) = x \ln a$;
3. $(a^x)^y = a^{xy}$;
4. $(ab)^x = a^x b^x$.
:::

::: proof
1. @thm:exp-add gereğince $a^{x+y} = \exp(x \ln a + y \ln a) = \exp(x \ln a) \exp(y \ln a)$. Sonra $a^x a^{-x} = a^0 = 1$.
2. @eq:elem-log-inverse gereğince $\ln(a^x) = \ln \exp(x \ln a) = x \ln a$.
3. Madde 2 gereğince $(a^x)^y = \exp(y \ln(a^x)) = \exp(y x \ln a) = a^{xy}$.
4. @prop:log-rules ve @thm:exp-add gereğince $(ab)^x = \exp(x \ln a + x \ln b) = a^x b^x$.
:::

::: lean prop:power-rules
:::

@fig:elem-power-family beş taban için $a^x$ grafiklerini gösteriyor. Hepsi $(0, 1)$ noktasından geçer. $a > 1$ için $\ln a > 0$ olur ve $a^x$ kesin artandır. $0 < a < 1$ için $\ln a < 0$ olur ve $a^x$ kesin azalandır. $a = 1$ için fonksiyon sabit 1'dir. $(1/a)^x = a^{-x}$ olduğundan $2^x$ ve $(\tfrac12)^x$ grafikleri $y$ eksenine göre birbirinin yansımasıdır.

::: figure fig:elem-power-family {fig=n1-power-family width=0.8}
$a = \tfrac12, 1, 2, e, 10$ için $a^x = \exp(x \ln a)$ fonksiyonları; $e^x$ renkli çizilmiştir. Hepsi $(0, 1)$ noktasından geçer. $y$ ekseninin sağında daha büyük taban daha dik bir eğri, solunda daha alçak bir eğri verir.
:::

Türevler zincir kuralından çıkar. Sabit bir $a > 0$ için
$$ (a^x)' = (\exp(x \ln a))' = \ln a \cdot a^x . $$ {#eq:elem-power-derivative}
Demek ki $a^x$ fonksiyonunun türevinin $a^x$'in kendisi olduğu tek taban $e$'dir. $a = 2$ için çarpan $\ln 2 = 0.693$, $a = 10$ için $\ln 10 = 2.303$'tür. Sabit bir $r$ üssü ve $x > 0$ için
$$ (x^r)' = (\exp(r \ln x))' = \exp(r \ln x) \cdot \frac{r}{x} = r x^{r-1} . $$ {#eq:elem-xr-derivative}
Bu, @prop:power-rule sonucunu tam sayı üslerden bütün gerçek $r$ değerlerine genişletir. Örneğin $(\sqrt x)' = (x^{1/2})' = \tfrac12 x^{-1/2}$ ve $(x^{\sqrt 2})' = \sqrt 2 \, x^{\sqrt 2 - 1}$ olur.

$a > 0$ ve $a \ne 1$ için $a^x$ fonksiyonu kesin monotondur, görüntüsü $(0, \infty)$'dur ve tersi $a$ tabanına göre logaritmadır. $a^x = y$ eşitliği $x \ln a = \ln y$ demek olduğundan
$$ \log_a y = \frac{\ln y}{\ln a} . $$
Örneğin $\log_2 10 = 2.302585/0.693147 = 3.321928$ olur, yani $2^{3.321928} = 10$.

::: pitfall pit:elem-negative-base
$a^x$ burada yalnızca $a > 0$ için tanımlıdır. Negatif tabanda kurallar bozulur. $-8$ sayısının gerçek küpkökü $-2$'dir, ama @prop:power-rules önermesinin 3. maddesi $(-8)^{1/3} = (-8)^{2/6} = ((-8)^2)^{1/6} = 64^{1/6} = 2$ sonucunu verirdi. Negatif tabanda kastettiğiniz kökü $\sqrt[3]{-8}$ gibi yazın ve üs kurallarını kullanmayın.
:::

## Üstel fonksiyonu hesaplamak

Bir bilgisayar $\exp x$ değerini nasıl bulur? Seri her $x$ için yakınsar, ama büyük $|x|$ için çok terim gerekir ve negatif $x$ için terimler birbirini götürür. `float64` ile doğrudan toplanınca $x = -20$ için seri $6.14756 \times 10^{-9}$ verir. Aşağıdaki örneğin testleri bunu kontrol eder. Gerçek değer $\exp(-20) = 2.06115 \times 10^{-9}$'dur. Serinin en büyük terimi $20^{20}/20! \approx 4.3 \times 10^7$'dir ve bir `float64` yaklaşık 16 basamak tutar. Bu yüzden her büyük terim $4.3 \times 10^7 \times 10^{-16} \approx 5 \times 10^{-9}$ civarında bir hata taşır. Bu hata cevaptan büyüktür.

Çare, aralık indirgemesidir. $x = k \ln 2 + r$ yazın; burada $k$ bir tam sayı ve $|r| \le \tfrac12 \ln 2 = 0.3466$'dır. O zaman
$$ \exp x = \exp(k \ln 2) \exp r = 2^k \exp r . $$
İkili kayan noktada $2^k$ ile çarpmak kesindir ve $\exp r$ serisinin terimleri küçüktür; $r > 0$ iken hepsi aynı işaretlidir ve hızla küçülür.

::: algorithm alg:exp-series (Aralık indirgemesi ve seriyle exp)
1. girdi: bir $x$ gerçek sayısı
2. $k$ = $x / \ln 2$ sayısına en yakın tam sayı ve $r = x - k \ln 2$ olsun; böylece $|r| \le \tfrac12 \ln 2$ olur
3. $t_0 = 1$, $t_n = t_{n-1} \cdot r/n$ terimlerini $|t_n| < 2^{-60}$ olana kadar hesaplayın
4. terimleri sondan başa doğru toplayın ve toplama $s$ deyin
5. $2^k s$ değerini döndürün
:::

::: lean alg:exp-series
:::

Atılan terimlerin toplamı $|t_n| < 2^{-60}$'tan küçüktür, çünkü her biri kendinden öncekinin en çok $\tfrac12$ katıdır: çarpan $|r|/(j + 1) < \tfrac12$'dir. Bu, $s$ sayısının son basamak biriminden küçüktür; $s$ en az $0.7$'dir. $|r| \le 0.3466$ ile 3. adım en çok 16 terimde durur. $r = x - k \ln 2$ adımı dikkat ister: $\ln 2$, iki `float64` sayısının toplamı olarak, `ln2Hi + ln2Lo` biçiminde saklanır. `ln2Hi` yalnızca 32 anlamlı bit taşır, böylece `k*ln2Hi` kesin olur. Terimler en küçükten en büyüğe doğru toplanır; bu sıra, öbür sıradan daha az yuvarlama kaybı verir.

```go file=examples/N1/elementary/elementary.go region=exp
k := math.Round(x / math.Ln2) // x = k ln 2 + r with |r| <= (ln 2)/2
r := (x - k*ln2Hi) - k*ln2Lo
s, _ := ExpSeries(r)
return math.Ldexp(s, int(k)) // s * 2^k
```

Örneğin testleri `Exp` fonksiyonunu, $[-700, 700]$ aralığındaki 140 001 noktada Go kütüphanesinin `math.Exp` fonksiyonuyla karşılaştırır. En büyük fark 2 son basamak birimidir. Go 1.26 ile bir Linux sunucusunda yapılan bir çalıştırmadan bazı değerler:

| $x$ | $k$ | $r$ | terim | `Exp(x)` | `math.Exp`'ten fark (birim) |
| ------ | ------ | ---------- | ------ | -------------------------------- | -------------- |
| $-20$ | $-29$ | $0.101268$ | 12 | $2.0611536224385579 \times 10^{-9}$ | 0 |
| $-1$ | $-1$ | $-0.306853$ | 15 | $0.36787944117144233$ | 0 |
| $1$ | $1$ | $0.306853$ | 15 | $2.7182818284590455$ | 1 |
| $10$ | $14$ | $0.295939$ | 15 | $22026.465794806718$ | 0 |
| $100$ | $144$ | $0.186806$ | 14 | $2.6881171418161356 \times 10^{43}$ | 0 |

Aynı örnekteki `Log` fonksiyonu $\ln x$ değerini aynı anlayışla hesaplar. $x = 2^k m$ yazar; burada $m$ sayısı $[1/\sqrt 2, \sqrt 2)$ aralığındadır, böylece $\ln x = k \ln 2 + \ln m$ olur. $\ln m$ değerini @exr:elem-ln2-series alıştırmasındaki bir serinin yardımıyla hesaplar. $[e^{-600}, e^{600}]$ üzerindeki en büyük hatası 2 son basamak birimidir.

::: check chk:elem-powers
1. $\log_2 1024$, $\log_{10} 0.001$ ve $\log_3 2$ değerlerini dört ondalık basamakla hesaplayın.
2. $x > 0$ için $x^x = \exp(x \ln x)$ fonksiyonunun türevini bulun.
3. $x = 5$ için @alg:exp-series algoritmasındaki $k$ ve $r$ değerlerini bulun.
:::
