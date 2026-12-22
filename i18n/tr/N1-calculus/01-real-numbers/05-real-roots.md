---
title: Karekökler ve n. dereceden kökler
source: content/N1-calculus/01-real-numbers/05-real-roots.md
source_hash: "06012406"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okulda $\sqrt{2}$, karesi 2 olan sayıdır ve bir hesap makinesi $1.4142135\dots$ gösterir. Bunların hiçbiri böyle bir sayının var olduğunu söylemez. $\mathbb{Q}$ içinde böyle bir sayı yoktur. Şimdi $\mathbb{R}$ içinde var olduğunu ve her pozitif sayının tek bir pozitif $n$. dereceden kökü olduğunu ispatlıyoruz. İspat, @sec:rationals-not-enough içindeki kümeyi bu kez gerçek sayılardan oluşan bir küme olarak alır ve onun supremumunun kök olduğunu gösterir.

## Supremum ile ispat

Cebirsel bir olguya ihtiyacımız var. $0 \le a < b$ sayıları ve $n \ge 1$ tam sayısı için
$$ b^n - a^n = (b - a)\bigl(b^{n-1} + b^{n-2}a + \dots + a^{n-1}\bigr) , $$
ve ikinci çarpandaki $n$ terimin her biri en fazla $b^{n-1}$'dir. Böylece
$$ 0 < b^n - a^n \le n\, b^{n-1} (b - a) . $$ {#eq:reals-power-difference}
Sözle söylersek: $[0, b]$ üzerinde $t^n$ kuvveti, $t$'nin artışının en fazla $n b^{n-1}$ katı kadar artar. Soldaki eşitsizlik, $t \mapsto t^n$ fonksiyonunun $t \ge 0$ sayıları üzerinde kesin artan olduğunu söyler.

::: theorem thm:reals-nth-root (n. dereceden köklerin varlığı)
$x > 0$ bir gerçek sayı ve $n \ge 1$ bir tam sayı olsun. $y^n = x$ olan tek bir $y > 0$ gerçek sayısı vardır.
:::

::: proof
Teklik, @eq:reals-power-difference eşitsizliğinden çıkar: $0 < y_1 < y_2$ ise $y_1^n < y_2^n$ olur, bu yüzden $y^n = x$ eşitliğini sağlayan en fazla bir pozitif $y$ vardır.

Varlık için $A = \{ t > 0 : t^n < x \}$ olsun. $A$ kümesi boş değildir: $t = x / (1 + x)$ sayısı $0 < t < 1$ ve $t < x$ koşullarını sağlar, bu yüzden $t^n \le t < x$ olur. $A$ kümesi $1 + x$ ile üstten sınırlıdır: $t \ge 1 + x$ ise $t > 1$ olur, bu yüzden $t^n \ge t > x$ ve $t \notin A$ olur. Tamlık gereğince $A$'nın bir supremumu $y$ vardır ve $y \ge x/(1+x) > 0$ olur. $y^n < x$ ve $y^n > x$ durumlarının ikisinin de yanlış olduğunu gösteriyoruz.

$y^n < x$ olsun. $0 < h < 1$ olan ve şu koşulu sağlayan bir $h$ seçin:
$$ h < \frac{x - y^n}{n (y + 1)^{n-1}} . $$
@eq:reals-power-difference eşitsizliğini $a = y$ ve $b = y + h$ ile uygularsak şunu buluruz:
$$ (y + h)^n - y^n \le n (y + h)^{n-1} h \le n (y + 1)^{n-1} h < x - y^n . $$
Böylece $(y + h)^n < x$ olur ve $y + h \in A$ olur. Bu, $y$'nin $A$ için bir üst sınır olmasıyla çelişir.

$y^n > x$ olsun ve şu sayıyı alalım:
$$ k = \frac{y^n - x}{n y^{n-1}} . $$
$y^n - x < y^n \le n y^n$ olduğundan $0 < k < y$ olur. $t \ge y - k$ ve $t < y$ olan her $t$ için, @eq:reals-power-difference eşitsizliğini $a = t$ ve $b = y$ ile uygularsak şunu buluruz:
$$ y^n - t^n \le n y^{n-1} (y - t) \le n y^{n-1} k = y^n - x , $$
dolayısıyla $t^n \ge x$ olur ve $t \notin A$ olur. $t \ge y$ olan her $t$ için de $t^n \ge y^n > x$ olur. Yani $A$'nın hiçbir elemanı $y - k$ değerinden büyük ya da ona eşit değildir ve $y - k$, $A$ için $y$'den küçük bir üst sınırdır. Bu, $y$'nin en küçük üst sınır olmasıyla çelişir.

Böylece $y^n = x$ olur.
:::

::: lean thm:reals-nth-root
:::

Kökü $\sqrt[n]{x}$ ya da $x^{1/n}$ olarak yazarız, $n = 2$ için $\sqrt{x}$ yazarız. Ayrıca $\sqrt[n]{0} = 0$ alırız. $x = 2$ ve $n = 2$ için teorem bir $\sqrt{2}$ gerçek sayısı verir ve F1, Bölüm 3, bu sayının rasyonel olmadığını gösterir. Böylece $\mathbb{R}$, $\mathbb{Q}$'dan kesin olarak daha büyüktür ve $\mathbb{R} \setminus \mathbb{Q}$ içindeki sayılar irrasyonel sayılardır.

İspat, bir noktada @prop:reals-rationals-gap içindeki akıl yürütmeyi tekrarlar. Orada boşluğun yakınındaki sayılar, hiçbir rasyonel sayının en küçük üst sınır olmadığını göstermek için kullanılmıştı. Burada aynı tahminler, artık var olan supremumun kökün ne bir yanında ne de öbür yanında olabileceğini gösterir. Yani supremum köktür. @fig:reals-root-bisection (a) ispattaki $A$ kümesini çizer.

::: figure fig:reals-root-bisection {fig=n1-root-bisection width=1}
2'nin karekökine giden iki yol. (a) $A = \{t > 0 : t^2 < 2\}$ kümesi, $y = t^2$ parabolünün $y = 2$ doğrusunun altında kaldığı eksen parçasıdır. Supremumu $\sqrt{2}$'dir. (b) $[1, 2]$ üzerinde ikiye bölme: her adım aralığı yarıya böler ve $\sqrt{2}$'yi tutan yarıyı saklar. İlk yedi aralık yukarıdan aşağıya çizilmiştir.
:::

## İkiye bölme

İspat hiçbir basamak vermez. İkiye bölme, kesin rasyonel aritmetikle istediğiniz kadar basamak verir. $a^2 < 2 \le b^2$ olan bir $[a, b]$ aralığıyla başlayın, örneğin $[1, 2]$. Orta nokta $m$'ye bakın. $m^2 < 2$ ise kök $[m, b]$ içindedir, değilse $[a, m]$ içindedir. Kökü tutan yarıyı saklayın ve tekrarlayın.

::: algorithm alg:reals-bisection-sqrt (Karekök için ikiye bölme)
1. girdi: $x > 0$ ve $a^2 < x \le b^2$ olan $a < b$
2. $n$ kez tekrarlayın
3. | $m = (a + b)/2$ olsun
4. | $m^2 < x$ ise $a = m$ olsun, değilse $b = m$ olsun
5. $[a, b]$ aralığını döndürün
:::

Adımlar $a^2 < x \le b^2$ kuralını korur, bu yüzden @thm:reals-nth-root içindeki teklik iddiası gereğince $\sqrt{x}$ kökü $[a, b]$ içinde kalır. $k$ adım sonra aralığın uzunluğu $(b - a)/2^k$ olur. $[1, 2]$ aralığından başlayan $\sqrt{2}$ için ilk adımlar şunlardır:

| $k$ | $a_k$ | $b_k$ | $b_k - a_k$ |
| --- | --- | --- | --- |
| 0 | $1$ | $2$ | $1$ |
| 1 | $1$ | $3/2 = 1.5$ | $1/2$ |
| 2 | $5/4 = 1.25$ | $3/2$ | $1/4$ |
| 3 | $11/8 = 1.375$ | $3/2$ | $1/8$ |
| 4 | $11/8$ | $23/16 = 1.4375$ | $1/16$ |
| 5 | $45/32 = 1.40625$ | $23/16$ | $1/32$ |
| 6 | $45/32$ | $91/64 = 1.421875$ | $1/64$ |
| 7 | $181/128 = 1.4140625$ | $91/64$ | $1/128$ |

Yedi adımdan sonra $1.4140 < \sqrt{2} < 1.4219$ olduğunu biliriz. Her adım bir ikili basamak daha verir, bu yüzden bir ondalık basamak yaklaşık $\log_2 10 \approx 3.3$ adıma mal olur. $2^{-107} < 10^{-32}$ olduğundan 107 adım $\sqrt{2}$'yi rahatlıkla 30 ondalık basamağa kadar verir. Örneklerdeki Go fonksiyonu `SqrtBisect`, @alg:reals-bisection-sqrt içindeki yöntemi `math/big` paketinin kesin rasyonel sayılarıyla çalıştırır, bu yüzden hiçbir yuvarlama hatası girmez. Bu fonksiyonun testi yukarıdaki tabloyu kontrol eder ve 110. aralığın $\sqrt{2} = 1.414213562373095048801688724210$ değerini 30 basamağa kadar verdiğini kontrol eder.

```go file=examples/N1/bisection/sqrt.go region=bisect
lo, hi := new(big.Rat).Set(a), new(big.Rat).Set(b)
out := [][2]*big.Rat{{lo, hi}}
for k := 0; k < n; k++ {
    m := new(big.Rat).Add(lo, hi)
    m.Quo(m, two) // the midpoint
    sq := new(big.Rat).Mul(m, m)
    if sq.Cmp(x) < 0 {
        lo = m // m*m < x: the root lies to the right of m
    } else {
        hi = m // m*m >= x: the root is m or lies to its left
    }
    out = append(out, [2]*big.Rat{lo, hi})
}
return out
```

Kesirler büyür: 110. uç noktanın paydası yaklaşık 34 basamaklıdır. Kesin aritmetik dürüstlüğünün bedelini büyüklükle öder. Bölüm 6, ikiye bölmeyi herhangi bir sürekli fonksiyon için kayan noktalı sayılarla çalıştırır ve Bölüm 13 onu daha hızlı yöntemlerle karşılaştırır.

Uzunlukları 0'a küçülen iç içe aralıkların tek bir noktada buluştuğunu bildiğimizde, ikiye bölme teoremin ikinci bir ispatını da verir. Bu, bir sonraki kısmın konusudur.

::: check chk:real-roots
1. İspattaki $A$ kümesi neden $x/(1+x)$ sayısını içerir?
2. $x = 3$ için $[1, 2]$ aralığından başlayarak @alg:reals-bisection-sqrt ile iki adım atın.
3. $[1, 2]$ aralığından başlayan kaç ikiye bölme adımı $\sqrt{2}$'yi $10^{-6}$'dan küçük bir hatayla verir?
:::
