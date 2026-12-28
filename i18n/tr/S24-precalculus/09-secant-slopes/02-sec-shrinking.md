---
title: "Adımı küçültmek"
source: content/S24-precalculus/09-secant-slopes/02-sec-shrinking.md
source_hash: "21d14164"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ortalama hız bir zaman aralığına aittir. Hız göstergesi ise tek bir andaki hızı gösterir. Birincisinden ikincisine geçmek için aralığı gitgide kısaltır ve ortalama hızları izleriz. Resimde kesenin ikinci noktası eğri boyunca birinci noktaya doğru kayar.

## İki yandan tablolar

Yine $f(x) = x^2$ fonksiyonunu ve $(1, 1)$ noktasını alın. @ex:sec-square örneğine göre $1 + h$ noktasına çizilen kesenin eğimi $2 + h$ olur. İşte sağa ve sola doğru atılan adımlar için eğimler.

| $h$ | 1 | 0.1 | 0.01 | 0.001 |
|---|---|---|---|---|
| $h$ adımı için eğim | 3 | 2.1 | 2.01 | 2.001 |
| $-h$ adımı için eğim | 1 | 1.9 | 1.99 | 1.999 |

Sağdan gelen eğimler 2'ye doğru azalır, soldan gelenler ise 2'ye doğru artar. @fig:sec-shrinking içinde kesenler $(1, 1)$ noktası etrafında döner ve bu noktadan geçen, eğimi 2 olan tek bir doğruya yaklaşır. Bu doğru parabole $(1, 1)$ noktasında değer.

::: figure fig:sec-shrinking {fig=s24-sec-shrinking width=0.8}
$y = x^2$ eğrisinin $(1, 1)$ noktasından geçen kesenleri: sağda $x = 2$, $1.5$ ve $1.25$ noktalarına, solda $x = 0$ ve $0.5$ noktalarına çizilenler. İkinci nokta $(1, 1)$ noktasına doğru kaydıkça kesenler, eğimi 2 olan kesikli doğruya, yani $(1, 1)$ noktasındaki teğete doğru döner.
:::

$h = 0$ alamayız. O zaman kesenin iki noktası aynı olur ve bu iki nokta bir doğru belirlemez. Ayrıca $\frac{f(1) - f(1)}{0}$ bölümü $\frac{0}{0}$ olur ve bunun bir değeri yoktur. $2 + h$ formülü, $h \ne 0$ ile böldükten sonra bölümden çıkar. Bu formülün $h = 0$ için değeri eğimlerin yaklaştığı sayıdır, ama “yaklaşmak”ın ne demek olduğunu söylememiz gerekir.

## Bir noktadaki eğim

Bölüm 8, diziler için “yaklaşmak”a bir anlam verdi. Biz de adımı bir dizinin terimlerinden seçiyoruz. $h = \frac1n$ için kesen eğimleri $2 + \frac1n$, $h = -\frac1n$ için $2 - \frac1n$ olur. $\frac1n \to 0$ olduğundan @thm:sql-rules gereğince iki dizi de 2'ye yakınsar. Aynısı 0'a yakınsayan her adım dizisi için geçerlidir. @fig:sec-table-picture eğimleri adımlara göre çiziyor.

::: figure fig:sec-table-picture {fig=s24-sec-table-picture width=0.8}
$y = x^2$ eğrisinin $(1, 1)$ noktasındaki kesen eğimleri $m(h) = 2 + h$, $n = 1, 2, \dots, 10$ için $h = \pm\frac1n$ adımlarına göre çizilmiştir. Noktalar $m = 2 + h$ doğrusu üzerindedir ve iki yandan 2 yüksekliğine yaklaşır. $h = 0$ için kesen yoktur, bu yüzden oradaki daire boştur.
:::

::: definition def:sec-slope (Bir eğrinin bir noktadaki eğimi)
$f$, $a$ sayısını içeren açık bir aralıkta tanımlı olsun. Şu özelliğe sahip bir $m$ sayısı olduğunu varsayın: $h_n \to 0$ olan ve $a + h_n$ değerleri aralıkta kalan, sıfırdan farklı sayılardan oluşan her $h_n$ dizisi için
$$ \frac{f(a + h_n) - f(a)}{h_n} \to m. $$
O zaman $f$ fonksiyonunun grafiğinin $(a, f(a))$ noktasında eğimi $m$'dir. Bu noktadan geçen ve eğimi $m$ olan doğru, grafiğin orada teğet doğrusudur.
:::

Bu sayıya bir noktadaki **eğrinin eğimi** denir. Sözle söylersek: $h$ adımı iki yandan da 0'a yaklaştıkça kesen eğimleri $m$'ye yaklaşır. @prop:sql-unique gereğince bir dizinin en fazla bir limiti vardır, bu yüzden bir eğrinin bir noktada en fazla bir eğimi vardır. N1 Analiz, bir fonksiyonun limitini doğrudan tanımlar ve bunun bu tanımla uyuştuğunu ispatlar.

::: proposition prop:sec-square-slope (Karenin eğimi)
$y = x^2$ grafiğinin $(a, a^2)$ noktasındaki eğimi $2a$'dır. Oradaki teğet doğrusu $y = 2ax - a^2$'dir.
:::

::: proof
$h \ne 0$ için kesen eğimi şudur:
$$ \frac{(a + h)^2 - a^2}{h} = \frac{2ah + h^2}{h} = 2a + h. $$
$h_n \ne 0$ ve $h_n \to 0$ olsun. @thm:sql-rules gereğince $2a + h_n \to 2a + 0 = 2a$ olur. Teğet $y = a^2 + 2a(x - a) = 2ax - a^2$'dir.
:::

Bu, S15'teki @prop:sys-tangent-slope içindeki teğettir. Orada teğet, o eğimdeki doğrulardan parabolle tek bir noktada kesişen tek doğruydu. Yeni tanım parabolün özel şeklini gerektirmez, bu yüzden her eğri için işler.

Fikir, zaman adımının küçüldüğü @sec:pmc-speed içindeki hız fikriyle aynıdır. @sec:sec-average-rate içindeki düşen taş için $1$ ile $1 + h$ saniye arasındaki ortalama hız $10 + 5h$'dir ve bu, $h_n \to 0$ olan her adım dizisi için 10'a yakınsar. Yani $t = 1$ anında taş saniyede 10 metre hızla düşer. Bir taşın hız göstergesi olsaydı gösterecek değer budur.

::: pitfall pit:sec-zero (Bölüme h = 0 koymayın)
$\frac{(1 + h)^2 - 1}{h}$ bölümü $h = 0$ için $\frac00$ olur ve bunun bir değeri yoktur. Bu 0, 1 ya da “herhangi bir şey” demek değildir. Önce sadeleştirin, $h \ne 0$ ile bölün ve ancak sonra $h$'nin 0'a yaklaşmasına izin verin.
:::

## Köşenin eğimi yoktur

Bir eğrinin her noktada eğimi olmayabilir. $|x|$ grafiğinin orijinde bir köşesi vardır (@fig:sec-corner).

::: proposition prop:sec-corner (Köşede eğim yoktur)
$y = |x|$ grafiğinin $(0, 0)$ noktasında eğimi yoktur.
:::

::: proof
$h \ne 0$ adımı için kesen eğimi $\frac{|h| - 0}{h}$'dir. Bu, $h > 0$ için 1, $h < 0$ için $-1$'dir. 0'a yakınsayan $h_n = \frac{(-1)^n}{n}$ dizisini alın. Kesen eğimleri $-1, 1, -1, 1, \dots$, yani $(-1)^n$ olur ve bu dizinin limiti yoktur. Bu yüzden hiçbir $m$ sayısı @def:sec-slope içindeki özelliği taşımaz.
:::

::: figure fig:sec-corner {fig=s24-sec-corner width=0.7}
(a) $y = |x|$ grafiği. Orijinden sağdaki bir noktaya çizilen her kesenin eğimi 1, soldaki bir noktaya çizilen her kesenin eğimi $-1$'dir. (b) Kesen eğimlerinin $h$ adımına göre grafiği. Adım ne kadar küçük olursa olsun iki yan birbiriyle uyuşmaz ve grafiğin köşede eğimi yoktur.
:::

Diğer her noktada $|x|$ fonksiyonunun bir eğimi vardır. $a > 0$ ve $|h| < a$ için $a + h$ pozitiftir, bu yüzden $|a + h| - |a| = h$ olur ve her kesen eğimi 1'dir. $a < 0$ için her eğim $-1$'dir.

::: pitfall pit:sec-one-side (Tek yandan yapılan tablo yetmez)
$|x|$ fonksiyonunun 0'daki durumu için $h = 1, 0.1, 0.01, 0.001$ adımları $1, 1, 1, 1$ eğimlerini verir. Yalnızca bu adımlarla yapılan bir tablo eğimin 1 olduğunu düşündürür. Soldaki adımlar her seferinde $-1$ verir. Tabloyu her zaman iki yandan yapın.
:::

::: check chk:sec-shrinking
1. $y = x^2$ eğrisinin $(3, 9)$ noktasındaki kesen eğimlerinin tablosunu $h = \pm 0.1$ ve $\pm 0.01$ için yapın. Tablo hangi eğimi düşündürüyor? Bunu $2a + h$ formülüyle ispatlayın.
2. Bir taş $t$ saniyede $d(t) = 5t^2$ metre düşüyor. $t = 2$ anında ne kadar hızlı düşer?
3. $y = x^2$ eğrisinin $(-2, 4)$ noktasındaki teğet doğrusunu bulun.
4. $y = |x - 2|$ grafiğinin $(2, 0)$ noktasında eğimi var mı? $(5, 3)$ noktasında?
:::
