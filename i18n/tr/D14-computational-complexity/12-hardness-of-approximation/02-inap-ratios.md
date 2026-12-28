---
title: Oranlar ve şemalar
source: content/D14-computational-complexity/12-hardness-of-approximation/02-inap-ratios.md
source_hash: "c2872232"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Değeri olan problemler

::: definition def:inap-ratio (NP optimizasyon problemi, yaklaşım oranı, şema) {lean="none: this library has no optimization problems with a time bound"}
Bir **NP optimizasyon problemi** (NP optimization problem) şunlardan oluşur:

- polinom zamanda tanınabilen bir örnekler kümesi,
- her $x$ örneği için, boş olmayan bir *uygun çözümler* kümesi. Bunların uzunluğu en çok $|x|$'in sabit bir polinomu kadardır ve polinom zamanlı bir algoritma, bir dizginin $x$'in uygun bir çözümü olup olmadığına karar verir,
- her uygun $y$ çözümü için, polinom zamanda hesaplanan bir $c(x, y) \geq 0$ tam sayı değeri,
- “en büyükle” ya da “en küçükle” sözü.

$\mathrm{opt}(x)$ en iyi değeri, uygun bir çözümün en büyük ya da en küçük değeridir. Her $x$ örneği için uygun bir $y$ çözümü bulan polinom zamanlı bir algoritmaya **yaklaşım algoritması** (approximation algorithm) denir. Bütün $x$'ler için şu geçerliyse $\rho$ sayısı onun **yaklaşım oranı**dır (approximation ratio):
$$
c(x, y) \leq \rho \cdot \mathrm{opt}(x) \ \text{(en küçükleme, } \rho \geq 1\text{)}, \qquad c(x, y) \geq \rho \cdot \mathrm{opt}(x) \ \text{(en büyükleme, } 0 < \rho \leq 1\text{)}.
$$
Oran örneğin bir fonksiyonu da olabilir, sözgelimi şehirlerin $n$ sayısının. Girdisi $x$ ve bir $\varepsilon \in (0, 1)$ rasyonel sayısı olan, oranı bir en küçükleme problemi için $1 + \varepsilon$, bir en büyükleme problemi için $1 - \varepsilon$ olan bir algoritmaya **polinom zamanlı yaklaşım şeması** (polynomial-time approximation scheme) denir. Her sabit $\varepsilon$ için çalışma süresi en çok $|x|$'in bir polinomudur.
:::

Sonlu sayıda çözüm vardır, dolayısıyla en iyi değer vardır. Bir en küçükleme probleminin en iyi değeri $0$ ise, herhangi bir oranı olan bir algoritma en iyi bir çözüm bulmak zorundadır.

Bir şemanın polinomu $\varepsilon$ ile değişebilir. $n^{1/\varepsilon}$'luk bir süreye izin vardır, oysa o zaman $\%1$ hata $n^{100}$'e mal olur. Sonraki şema çok daha iyidir: süresi $|x|$ ve $1/\varepsilon$'un bir polinomudur. C7 böyle bir şemaya tam polinom zamanlı der.

## Sırt çantası: değerleri yuvarlayın

@thm:dyp-knapsack gereğince bir tablo, $W$ kapasitesi için en iyi yerleştirmeyi $O(nW)$ zamanda bulur. Bu polinom değildir, çünkü $W$'nin yalnızca yaklaşık $\log_2 W$ basamağı vardır. Biz *değerler* üzerinden bir tablo kullanır ve önce değerleri küçültürüz. Bütün değerlerin az değişmesi en iyi değeri yalnızca az değiştirir.

::: proposition prop:inap-knapsack (Sırt çantası problemi için bir şema) {lean="none: this library has no optimization problems with a time bound"}
Sırt çantası probleminin, en çok $(n+1)(n^2/\varepsilon + 1)$ tablo elemanı gerektiren bir şeması vardır. Çalışma süresi en çok, girdinin uzunluğunun ve $1/\varepsilon$'un bir polinomudur.
:::

::: proof
*Tablo.* Ağırlıklar $w_i \geq 1$, değerler $v_i \geq 0$ ve $V = \sum_i v_i$ olsun. $0 \leq i \leq n$ ve $0 \leq p \leq V$ için $L(i, p)$, ilk $i$ öğenin değeri tam olarak $p$ olan bir alt kümesinin en küçük ağırlığı, böyle bir alt küme yoksa $\infty$ olsun. O zaman $L(0, 0) = 0$, $p > 0$ için $L(0, p) = \infty$ ve $i \geq 1$ için
$$
L(i, p) = \min\bigl(L(i - 1, p),\ w_i + L(i - 1, p - v_i)\bigr),
$$
olur; $p < v_i$ ise ikinci terim atılır. $L(n, p) \leq W$ olan en büyük $p$ en iyi değerdir ve tabloda geriye doğru yürüyüş bir küme bulur. Bu, yaklaşık $n(V + 1)$ elemanla en iyi bir yerleştirme verir.

*Yuvarlama.* $w_i > W$ olan bütün öğeleri çıkarın, çünkü bunlar hiçbir uygun kümede değildir. $n$, kalan öğelerin sayısı olsun. Hiç öğe kalmadıysa ya da bütün değerler $0$ ise boş küme en iyi bir yerleştirmedir. Aksi hâlde $v_{\max} > 0$ en büyük değer ve
$$
K = \frac{\varepsilon v_{\max}}{n}, \qquad v_i' = \lfloor v_i / K \rfloor .
$$
olsun. $v_i'$ değerleri için tabloyla en iyi bir $S$ kümesi bulun ve $S$'yi çıktı olarak verin. Ağırlıklar değişmediği için bu küme uygundur.

*Hata.* $K v_i' \leq v_i < K v_i' + K$ olur. $O$, $v_i$ değerleri için en iyi bir küme olsun. O zaman
$$
\sum_{i \in S} v_i \geq K \sum_{i \in S} v_i' \geq K \sum_{i \in O} v_i' \geq \sum_{i \in O} v_i - nK = \mathrm{opt} - \varepsilon v_{\max} \geq (1 - \varepsilon)\, \mathrm{opt} .
$$
olur. İkinci adım, $S$ kümesi $v_i'$ değerleri için en iyi olduğundan geçerlidir. Sonuncusu, değeri $v_{\max}$ olan öğe tek başına sığdığından, dolayısıyla $\mathrm{opt} \geq v_{\max}$ olduğundan geçerlidir.

*Süre.* Her $v_i'$ en çok $n/\varepsilon$'dur, dolayısıyla $v_i'$'lerin toplamı en çok $n^2/\varepsilon$'dur. Tablonun en çok $(n+1)(n^2/\varepsilon + 1)$ elemanı vardır. Her eleman, uzunluğu en çok $\sum_i w_i$'ninki kadar olan bir sayıdır.
:::

::: example ex:inap-knapsack (Dört öğe)
Ağırlık ve değer ikilileri olarak $(3, 297)$, $(4, 401)$, $(5, 498)$, $(6, 612)$, kapasite olarak $W = 10$ ve $\varepsilon = \frac12$ alın. En iyi küme, ağırlığı $10$ ve değeri $1013$ olan, $2$ ve $4$ numaralı öğelerden oluşan kümedir. Burada $K = \frac12 \cdot 612/4 = 76.5$'tir ve yuvarlanmış değerler $3, 5, 6, 8$'dir. Onlar için en iyi küme yine $\{2, 4\}$'tür, yuvarlanmış değeri $13$'tür. Tablonun $1809$ yerine $23$ sütunu vardır. Verilen söz en iyi değerin yalnızca yarısı, yani $506.5$ idi. Cevap ise en iyi değerin kendisidir (@fig:inap-rounding).
:::

::: figure fig:inap-rounding {fig=d14-inap-rounding width=0.95}
@ex:inap-knapsack içindeki dört değer, $K = 76.5$ ölçeğinde. Her değer $K$'nin bir alttaki katına iner, dolayısıyla kaybı $K$'den azdır.
:::

`Scheme` fonksiyonu yuvarlamayı tam sayılarla yapar. Hata `a/b`'dir, dolayısıyla yuvarlanmış değer $\lfloor v \cdot bn/(a \cdot v_{\max}) \rfloor$'dir. `Best` fonksiyonu ispattaki tabloyu doldurur ve en iyi bir kümenin indislerini döndürür.

```go file=examples/D14/approx/approx.go region=scheme
// Scheme returns a set of items of weight at most capacity. Its value is at least 1 - a/b times the
// largest value. The value v of an item becomes the integer part of v/scale for scale = (a/b)*top/n.
func Scheme(weights, values []int, capacity, a, b int) []int {
    var items, light, small []int // the items that fit, with weights and rounded values
    top := 0
    for i, w := range weights {
        if w <= capacity {
            items, light = append(items, i), append(light, w)
            top = max(top, values[i])
        }
    }
    if top == 0 {
        return nil
    }
    for _, i := range items {
        small = append(small, values[i]*b*len(items)/(a*top))
    }
    chosen := Best(light, small, capacity)
    for j, k := range chosen {
        chosen[j] = items[k]
    }
    return chosen
}
```

## Turlar: hiçbir şey

::: proposition prop:inap-tsp (Keyfî uzaklıklar için hiçbir oran yok) {lean="none: this library has no optimization problems with a time bound"}
$\rho(n) \geq 1$, $n$'den $n$'ye göre polinom zamanda hesaplanan bir tam sayı olsun. $\mathrm{P} \neq \mathrm{NP}$ ise, keyfî uzaklıklı gezgin satıcı problemi için hiçbir yaklaşım algoritmasının $n$ şehir için oranı $\rho(n)$ değildir.
:::

::: proof
$A$ böyle bir algoritma olsun. $n$ köşeli bir $G$ çizgesinin bir Hamilton döngüsü olup olmadığına polinom zamanda karar veriyoruz. Bu, $\mathrm{NP}$-tam bir problemdir (@prop:ckl-undirected). $n \leq 2$ için cevap hayırdır. $n \geq 3$ için şehirler köşelerdir ve uzaklıklar şunlardır:
$$
d(u, v) = 1 \ \text{ eğer } uv \text{ bir ayrıtsa}, \qquad d(u, v) = n\rho(n) + 1 \ \text{ değilse.}
$$
Sayıların uzunluğu polinomdur. $G$'nin bir Hamilton döngüsü varsa en iyi değer $n$'dir ve $A$, uzunluğu en çok $n\rho(n)$ olan bir tur bulur. $G$'nin Hamilton döngüsü yoksa her tur ayrıt olmayan bir ikili kullanır, dolayısıyla uzunluğu en az $n\rho(n) + 1$'dir. Demek ki $A$'nın turunun uzunluğu cevabı verir.
:::

$\rho(n) = 2^n$ çarpanına izin vardır: $n + 1$ ikili basamağı vardır. $n = 5$ ve $100$ çarpanı için uzaklıklar $1$ ve $501$'dir. Hamilton döngüsü olan bir çizgenin uzunluğu $5$ olan bir turu vardır. Böyle bir döngü yoksa her turun uzunluğu en az $505$'tir.

İspat, üçgen eşitsizliğini bozan uzaklıklar kurar: üçüncü bir şehirden geçen bir yol doğrudan yoldan kısa olabilir. Üçgen eşitsizliği geçerliyse $\frac32$ oranı olanaklıdır (@exr:inap-metric-tsp).

İspatın, tekrar tekrar kullandığımız bir biçimi vardır. İndirgeme “evet”i küçük bir en iyi değere, “hayır”ı büyük bir en iyi değere gönderir ve *arada hiçbir örnek yoktur*. Aralık ne kadar genişse o kadar çok algoritmayı dışlar.

::: check chk:inap-ratios
1. @ex:inap-knapsack içinde, @prop:inap-knapsack önermesinin değeri $1013$ olan bir küme için söz vermesi için $\varepsilon$ ne kadar küçük olmalıdır? Bütün değerler tam sayıdır.
2. Şema neden önce $W$'den ağır olan öğeleri çıkarır? Bu yapılmazsa ispatın hangi adımı geçersiz olur?
3. “Ayrıt uzunlukları olan bir çizgede en kısa Hamilton döngüsünü bulun”, @def:inap-ratio anlamında bir NP optimizasyon problemi midir?
:::
