---
title: "Silmeyle kodlar"
source: content/D4-probabilistic-method/02-alterations/06-altr-codes.md
source_hash: "998503bc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzunluğu $n$ olan bir ikili kod, $\{0, 1\}^n$'deki kelimelerden oluşan bir $C$ kümesidir. En küçük uzaklığı, $C$'nin birbirinden farklı iki kelimesi arasındaki en küçük [[hamming-distance|Hamming uzaklığı]] $d_H(u, v)$'dir. En küçük uzaklığı $d$ olan bir kod $\lfloor (d - 1)/2 \rfloor$ hatayı düzeltir: en çok bu kadar hatası olan alınmış bir kelime, gönderilen kelimeye $C$'nin başka her kelimesinden daha yakındır. Çok kelimeli ve en küçük uzaklığı büyük olan kodlar istiyoruz. D5 Kodlama Teorisi kodları tam olarak ele alır. Burada yalnızca iyi kodların var olduğunu silme yöntemiyle gösteriyoruz.

$0 \le r \le n$ için
$$ V(n, r) = \sum_{i = 0}^{r} \binom{n}{i} $$
sayısı, sabit bir kelimeye uzaklığı en çok $r$ olan kelimelerin sayısı olsun. Bu, yarıçapı $r$ olan Hamming yuvarının hacmidir ve merkeze bağlı değildir.

::: theorem thm:altr-codes (Silmeyle kodlar)
$1 \le d \le n$ olsun. Uzunluğu $n$, en küçük uzaklığı en az $d$ olan ve en az
$$ \frac{2^{n - 1}}{V(n, d - 1)} $$
kelimesi olan bir ikili kod vardır.
:::

::: proof
$V = V(n, d - 1)$ ve $q = 1/V$ olsun. $\{0, 1\}^n$'nin her kelimesini, öteki kelimelerden bağımsız olarak $q$ olasılıkla bir $S$ kümesine koyun. Birbirinden farklı kelimelerden oluşan bir $\{u, v\}$ ikilisine, $d_H(u, v) \le d - 1$ ise yakın deyin. Her kelime başka $V - 1$ kelimeye yakındır, dolayısıyla $2^n (V - 1)/2$ yakın ikili vardır. Bir yakın ikili $q^2$ olasılıkla $S$'dedir. $Y$, $S$'deki yakın ikililerin sayısı olsun. Beklenen değerin doğrusallığı gereğince
$$ \mathbb{E} \bigl[ \lvert S \rvert - Y \bigr] = 2^n q - \frac{2^n (V - 1)}{2} q^2 \ge \frac{2^n}{V} - \frac{2^n}{2V} = \frac{2^{n - 1}}{V} . $$
$\lvert S \rvert - Y$'nin en az bu beklenen değer kadar olduğu bir sonuç sabitleyin. $S$'deki her yakın ikilinin bir kelimesini çıkarın. En çok $Y$ kelime gider ve hiçbir yakın ikili kalmaz. Demek ki kalan kelimeler, en küçük uzaklığı en az $d$ olan ve en az $2^{n - 1}/V$ kelimesi olan bir kod oluşturur.
:::

::: lean thm:altr-codes
:::

İspat, @thm:altr-independent teoreminin başka bir çizgedeki ispatıdır. Kelimeler köşelerdir, yakın ikililer ayrıtlardır ve her köşenin derecesi $V - 1$'dir. Açgözlü bir seçim bunun 2 katını verir. Herhangi bir kelime alın, ona yakın bütün kelimeleri çıkarın ve bunu tekrarlayın. Her adım en çok $V$ kelime çıkarır, bu yüzden en az $2^n / V$ adım yapılır. Bu, Gilbert-Varshamov sınırıdır [@gilbert1952].

Bir üst sınır yuvarlardan gelir. $t = \lfloor (d - 1)/2 \rfloor$ olsun. En küçük uzaklığı $d$ olan bir kodun kelimeleri etrafındaki $t$ yarıçaplı yuvarlar, $d_H$ için üçgen eşitsizliği gereğince ayrıktır. Demek ki kodun en çok $2^n / V(n, t)$ kelimesi vardır. Bu, Hamming sınırıdır.

::: example ex:altr-codes-small (Uzunluk 7)
$n = 7$ ve $d = 3$ olsun; bunlar bir hatayı düzelten kodlardır. Burada $V(7, 2) = 1 + 7 + 21 = 29$'dur. @thm:altr-codes en az $64/29 \approx 2.2$, dolayısıyla 3 kelimeli bir kod verir; açgözlü sınır $128/29 \approx 4.4$, dolayısıyla 5 kelime verir. Hamming sınırı $2^7 / V(7, 1) = 128/8 = 16$'dır ve uzunluğu 7 olan Hamming kodu bu sınıra ulaşır. Kısa kodlar için rastgele sınırlar zayıftır.
:::

Uzun kodlar için tablo değişir. @fig:altr-codes, $n = 20$ için sınırları logaritmik ölçekte gösteriyor. En küçük uzaklığı, $\lambda < 1/2$ olmak üzere, uzunluğun sabit bir kesri $d = \lambda n$ olan kodlar için, silme sınırının $\log_2$'si de Hamming sınırının $\log_2$'si de $n$ ile doğrusal olarak büyür. Demek ki rastgele kodların pozitif bir oranı vardır; oran, $\log_2 \lvert C \rvert$'nin $n$'ye bölümüdür. Her $\lambda$ için bu orana ulaşan bilinen bir açık ikili kod inşası yoktur.

::: figure fig:altr-codes {fig=d4-altr-codes width=1}
Uzunluğu $n = 20$ olan ikili kodlar için sınırlar, kelime sayısının $\log_2$'si olarak, en küçük uzaklık $d$'ye göre. Alttaki eğri @thm:altr-codes teoreminin silme sınırı $2^{19} / V(20, d - 1)$, üstteki eğri ise Hamming sınırı $2^{20} / V(20, \lfloor (d - 1)/2 \rfloor)$'dir. En iyi kodlar bunların arasındadır.
:::

::: check chk:altr-codes
1. $V(10, 2)$'yi ve $n = 10$, $d = 3$ için @thm:altr-codes teoreminin sınırını hesaplayın.
2. Bir yakın kelime ikilisi neden @thm:altr-independent teoreminin ispatındaki bir ayrıt gibidir?
3. İspat $d = 1$ için ne verir ve bu durumda en iyi kod nedir?
:::
