---
title: "$b^x$ fonksiyonu"
source: content/S18-exponentials-and-logarithms/04-exponential-functions/01-expf-definition.md
source_hash: "02cb2994"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'de bir bakteri kolonisi her saat ikiye katlanıyordu ve büyüklüğünü yalnızca tam saatlerde biliyorduk. Bölüm 3, her $x$ gerçek sayısı için $2^x$ ifadesine bir anlam verdi. Şimdi herhangi bir andaki büyüklüğü sorabilir, ayrı noktalar yerine tek bir eğri çizebiliriz.

## Tanım

::: definition def:expf-function (Üstel fonksiyon)
$b > 0$ ve $b \ne 1$ olsun. Her $x$ gerçek sayısı için $f(x) = b^x$ olan $f$ fonksiyonuna, tabanı $b$ olan **üstel fonksiyon** denir.
:::

Bölüm 3'e göre, $b > 0$ iken $b^x$ kuvveti her gerçek $x$ için tanımlıdır. Bu yüzden bir üstel fonksiyonun [[function-domain|tanım kümesi]] bütün gerçek sayıların kümesidir. 1 tabanı dışarıda bırakılır, çünkü her $x$ için $1^x = 1$ olur ve fonksiyon sabit 1 fonksiyonu olurdu. Negatif tabanlar da dışarıda bırakılır, çünkü $x$ tam sayı değilse bunlar için $b^x$ tanımlı değildir (Bölüm 3; bir örnek için @prop:rexp-no-negative).

Değişken üs konumundadır. $2^x$ üstel fonksiyonu ile değişkenin taban olduğu $x^2$ karesi arasındaki fark budur.

::: pitfall pit:expf-power ($x$'in bir kuvveti üstel değildir)
Eren, “üssü var” diyerek $y = x^3$ fonksiyonuna üstel fonksiyon diyor. Üstel değildir. $x^3$ ifadesinde üs sabittir ve taban değişir. $3^x$ ifadesinde taban sabittir ve üs değişir. İkisini de $x = 2$ ve $x = 4$ için deneyin: $x^3$, 8'den 64'e gider, $3^x$ ise 9'dan 81'e gider.
:::

## Tablodan eğriye

::: example ex:expf-table
Tablo, bazı $x$ değerleri için $2^x$ ve $\left(\frac{1}{2}\right)^x = 2^{-x}$ değerlerini verir. Yarımlardaki değerler $2^{1/2} = \sqrt{2} \approx 1.414$ eşitliğinden gelir.

| $x$ | $-3$ | $-2$ | $-1$ | $-\frac{1}{2}$ | $0$ | $\frac{1}{2}$ | $1$ | $\frac{3}{2}$ | $2$ | $3$ |
|---|---|---|---|---|---|---|---|---|---|---|
| $2^x$ | $\frac{1}{8}$ | $\frac{1}{4}$ | $\frac{1}{2}$ | $0.707$ | $1$ | $1.414$ | $2$ | $2.828$ | $4$ | $8$ |
| $2^{-x}$ | $8$ | $4$ | $2$ | $1.414$ | $1$ | $0.707$ | $\frac{1}{2}$ | $0.354$ | $\frac{1}{4}$ | $\frac{1}{8}$ |

@fig:expf-table önce ilk satırın noktalarını, sonra bütün [[function-graph|grafiği]] çizer.
:::

::: figure fig:expf-table {fig=s18-expf-table width=0.9}
(a) $-3$ ile $3$ arasındaki tam sayılar ve yarımlar için $(x, 2^x)$ noktaları. (b) Bölüm 3 boşlukları doldurur ve noktalar tek bir düzgün eğride birleşir: bu eğri $y = 2^x$ grafiğidir.
:::

Sağa doğru atılan her 1 birimlik adım yüksekliği ikiye katlar, sola doğru atılan her 1 birimlik adım yüksekliği yarıya indirir. $\frac{1}{2}$ birimlik bir adım yüksekliği $\sqrt{2}$ ile çarpar. Genel olarak, sağa doğru $h$ birimlik bir adım yüksekliği $2^h$ ile çarpar, çünkü çarpım kuralına göre $2^{x + h} = 2^x \cdot 2^h$ olur. Bu yüzden eğrinin biçimi her yerde aynıdır: değişen tek şey yüksekliklerin ölçeğidir.

## Her anda büyüme

::: example ex:expf-bacteria
Bir kolonide öğlen 500 bakteri var ve her saat ikiye katlanıyor. $t$ saat sonra kolonide $Q(t) = 500 \cdot 2^t$ bakteri olur. Bölüm 1'de böyle bir kuralı yalnızca tam sayı $t$ değerleri için kullandık. Şimdi $t$ herhangi bir gerçek sayı olabilir. Bir buçuk saat sonra $Q(1.5) = 500 \cdot 2^{1.5} = 500 \cdot 2\sqrt{2} \approx 1414$ olur. Öğleden yarım saat önce $Q(-0.5) = \frac{500}{\sqrt{2}} \approx 354$ olur. @fig:expf-bacteria eğriyi gösterir.

Yarım saatlik çarpan $\sqrt{2} \approx 1.414$ olduğundan koloni her yarım saatte yaklaşık $\%41$ büyür. İki yarım saat $\sqrt{2} \cdot \sqrt{2} = 2$ verir. Bu, bir saatin çarpanıdır.
:::

::: figure fig:expf-bacteria {fig=s18-expf-bacteria width=0.75}
@ex:expf-bacteria örneğindeki koloni. Noktalar, tam saatlerdeki bakteri sayılarını gösterir. $Q(t) = 500 \cdot 2^t$ eğrisi her andaki sayıyı verir. Burada $Q(1.5) \approx 1414$ olur.
:::

## Birçok taban

@fig:expf-family tabanları $1.5$, $2$, $3$ ve $5$ olan üstel fonksiyonları gösterir. Hepsi $(0, 1)$ noktasından geçer, çünkü $b^0 = 1$ olur. $y$ ekseninin sağında daha büyük bir taban daha yüksek bir eğri, solunda ise daha alçak bir eğri verir. Bu, @prop:rexp-base-order önermesindeki kuraldır: $x > 0$ için büyük taban büyük kuvveti, $x < 0$ için küçük kuvveti verir. 1'e yakın bir taban daha yatık bir eğri verir: $1.5^x$ yaklaşık 1.7 adımda ikiye katlanır, $5^x$ ise her adımda 5 ile çarpılır.

::: figure fig:expf-family {fig=s18-expf-family width=0.7}
Tabanları $1.5$, $2$, $3$ ve $5$ olan üstel fonksiyonlar. Hepsi $(0, 1)$ noktasından geçer. $x > 0$ için daha büyük taban daha yüksektedir, $x < 0$ için daha alçaktadır.
:::

::: check chk:expf-definition
1. Bu fonksiyonlardan hangileri üstel fonksiyondur? $y = 4^x$, $y = x^4$, $y = 1^x$, $y = 0.3^x$, $y = (-2)^x$.
2. $x = -1$, $-\frac{1}{2}$, $0$, $\frac{1}{2}$ ve $\frac{3}{2}$ için $9^x$ değerini hesaplayın.
3. @ex:expf-bacteria örneğinde, saat 1'i çeyrek geçe kolonide kaç bakteri vardır? Tam değeri ve ondalık bir yaklaşık değeri verin.
4. $1.5^{-2}$ ve $5^{-2}$ değerlerinden hangisi daha büyüktür? @fig:expf-family içindeki resmi kullanın, sonra sayılarla kontrol edin.
:::
