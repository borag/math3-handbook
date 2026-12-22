---
title: Rastgele değişkenler ve beklenen değer
source: content/D1-discrete-mathematics/15-probability/04-expectation-finite.md
source_hash: "b5a48e30"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir deneyle ilgili birçok soru bir sayı ister: iki zarın toplamı, on atışta gelen tura sayısı, bir sıralama programının yaptığı karşılaştırma sayısı. Rastgele değişken böyle bir sayıdır; beklenen değeri ise olasılıklarla ağırlıklandırılmış ortalama değeridir.

## Rastgele değişkenler

::: definition def:random-variable-finite (Rastgele değişken)
Sonlu bir $\Omega$ olasılık uzayı üzerinde tanımlı bir $X \colon \Omega \to \mathbb{R}$ fonksiyonuna **rastgele değişken** (random variable) denir.
:::

::: lean def:random-variable-finite
:::

Bir rastgele değişkenin kendine ait bir rastgeleliği yoktur; rastgelelik sonucun seçilmesindedir. Bir $x$ değeri için $\{X = x\}$ ile $\{\omega \in \Omega : X(\omega) = x\}$ olayını, $\mathbb{P}(X = x)$ ile de bu olayın olasılığını gösteririz. $X$'in değerlerinin bu olasılıklarla birlikte listesi $X$'in dağılımıdır. İki zarın toplamı $S$, 36 sonuç üzerinde bir rastgele değişkendir ve $\mathbb{P}(S = 7) = 6/36$, $\mathbb{P}(S = 12) = 1/36$ olur.

::: definition def:indicator-variable (Gösterge değişkeni)
Bir $A$ olayının **gösterge değişkeni** (indicator variable), $\omega \in A$ için $\chi_A(\omega) = 1$ ve $\omega \notin A$ için $\chi_A(\omega) = 0$ olan $\chi_A$ rastgele değişkenidir.
:::

::: lean def:indicator-variable
:::

Bu, Bölüm 1'deki gösterge fonksiyonunun $\Omega$'nın $A$ alt kümesi için hâlidir. Göstergeler sayımları toplamlara çevirir. $X$, $A_1, \dots, A_n$ olaylarından kaç tanesinin gerçekleştiğini sayıyorsa $X = \chi_{A_1} + \dots + \chi_{A_n}$ olur, çünkü her sonuçta sağ taraf, o sonucu içeren her olay için 1 ekler; @fig:indicator-sum içindeki resim bunu gösteriyor.

::: figure fig:indicator-sum {fig=d1-indicator-sum width=0.9}
Bir paranın on kez atılmasının bir sonucu ve “$i$ numaralı atış tura gelir” biçimindeki $A_i$ olaylarının $\chi_{A_i}$ göstergeleri. Tura sayısı, burada 6, on göstergenin toplamıdır. Aynı özdeşlik her sonuçta geçerlidir, bu yüzden rastgele değişkenler için de geçerlidir.
:::

## Beklenen değer

::: definition def:expectation-finite (Beklenen değer)
Sonlu bir olasılık uzayında bir $X$ rastgele değişkeninin **beklenen değer**i (expectation) ya da ortalaması şudur:
$$ \mathbb{E}[X] = \sum_{\omega \in \Omega} p(\omega) \, X(\omega) . $$
:::

::: lean def:expectation-finite
:::

Toplamda her sonuç için bir terim vardır. Sonuçları $X$'in değerine göre gruplarsak değerler üzerinden bir toplam elde ederiz.

::: proposition prop:dp-expectation-values (Değerlere göre beklenen değer)
$$ \mathbb{E}[X] = \sum_{x} x \, \mathbb{P}(X = x) , $$ {#eq:dp-mean-values}
burada $x$, $X$'in değerleri üzerinde değişir.
:::

::: proof
Farklı $x$ değerleri için $\{X = x\}$ olayları ikişer ikişer ayrıktır ve birleşimleri $\Omega$'dır. Bu yüzden $\Omega$ üzerindeki toplam, bu olaylar üzerindeki toplamlara ayrılır. $\{X = x\}$ üzerinde $p(\omega) X(\omega)$ terimi $p(\omega) \, x$ olur ve $p(\omega)$'nın olay üzerindeki toplamı $\mathbb{P}(X = x)$'tir.
:::

::: lean prop:dp-expectation-values
:::

Tek bir hilesiz zar için @eq:dp-mean-values bize $\mathbb{E}[X] = (1 + 2 + \dots + 6)/6 = 7/2$ verir. Beklenen değerin $X$'in bir değeri olması gerekmez; o, dağılımın kütle merkezidir ve $x$ noktasındaki ağırlık $\mathbb{P}(X = x)$'tir. Bir gösterge için $\mathbb{E}[\chi_A] = 1 \cdot \mathbb{P}(A) + 0 \cdot \mathbb{P}(A^c) = \mathbb{P}(A)$ olur.

## Doğrusallık

Beklenen değerle ilgili en yararlı olgu, rastgele değişkenler üzerinde hiçbir koşul gerektirmez.

::: theorem thm:linearity-expectation-finite (Beklenen değerin doğrusallığı)
Aynı sonlu uzay üzerindeki $X$ ve $Y$ rastgele değişkenleri ile $a$ ve $b$ gerçek sayıları için şu eşitlik geçerlidir:
$$ \mathbb{E}[aX + bY] = a \, \mathbb{E}[X] + b \, \mathbb{E}[Y] . $$
Özel olarak $\mathbb{E}[X_1 + \dots + X_n] = \mathbb{E}[X_1] + \dots + \mathbb{E}[X_n]$.
:::

::: proof
@def:expectation-finite gereğince $\mathbb{E}[aX + bY] = \sum_\omega p(\omega) \bigl(a X(\omega) + b Y(\omega)\bigr)$. Toplamı iki toplama ayırın ve $a$ ile $b$'yi dışarı alın. İkinci iddia $n$ üzerinde tümevarımla çıkar.
:::

::: lean thm:linearity-expectation-finite
:::

İspat iki satırdır ama teorem güçlüdür, çünkü $X$ ile $Y$ birbirine istenen her biçimde bağlı olabilir. Göstergelerle birlikte teorem, beklenen değerleri dağılımı kullanmadan hesaplar: $X$, $A_1, \dots, A_n$ olaylarından kaçının gerçekleştiğini sayıyorsa şu eşitlik geçerlidir:
$$ \mathbb{E}[X] = \mathbb{P}(A_1) + \dots + \mathbb{P}(A_n) . $$ {#eq:dp-count-mean}

::: example ex:dp-empty-boxes (Boş kutular)
$n$ topu $n$ kutuya atın; her top, birbirinden bağımsız olarak düzgün rastgele seçilen bir kutuya gitsin. Ortalama kaç kutu boş kalır? $i$ numaralı kutu, $n$ topun hepsi onu ıskaladığında boş kalır ve bunun olasılığı $(1 - 1/n)^n$'dir. @eq:dp-count-mean gereğince boş kutuların beklenen sayısı $n (1 - 1/n)^n$'dir. $n = 100$ için bu yaklaşık $36.6$ eder ve $n/e$'ye yakındır. Boş kutu sayısının dağılımı karmaşıktır ama ona hiç ihtiyaç duymadık.
:::

İki zarın toplamının ortalaması $7/2 + 7/2 = 7$'dir. Başarı olasılığı $q$ olan $n$ denemede ise ortalama $nq$ başarı elde edilir; çünkü bu sayı, her birinin ortalaması $q$ olan $n$ göstergenin toplamıdır.

## Bağımsız rastgele değişkenler

::: definition def:dp-independent-variables (Bağımsız rastgele değişkenler)
Aynı uzaydaki $X$ ve $Y$ rastgele değişkenleri, $X$'in her $x$ değeri ve $Y$'nin her $y$ değeri için $\mathbb{P}(X = x, Y = y) = \mathbb{P}(X = x) \, \mathbb{P}(Y = y)$ ise bağımsızdır.
:::

::: lean def:dp-independent-variables
:::

Burada $\mathbb{P}(X = x, Y = y)$, $\{X = x\} \cap \{Y = y\}$ olayının olasılığıdır. @prop:dp-product-independent gereğince iki zar bağımsız rastgele değişkenlerdir. Doğrusallık bütün rastgele değişkenler için geçerlidir; aşağıdaki çarpım kuralı ise bağımsızlık ister.

::: proposition prop:dp-product-mean (Çarpımın ortalaması)
$X$ ve $Y$ bağımsızsa $\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$.
:::

::: proof
@prop:dp-expectation-values önermesinin ispatındaki gibi sonuçları $(X, Y)$ değer çiftine göre gruplayın: $\mathbb{E}[XY] = \sum_{x, y} x y \, \mathbb{P}(X = x, Y = y)$. Bağımsızlıktan dolayı bu çift toplam, $\sum_x x \, \mathbb{P}(X = x) \cdot \sum_y y \, \mathbb{P}(Y = y)$ olur.
:::

::: lean prop:dp-product-mean
:::

$0 < \mathbb{P}(A) < 1$ olmak üzere $X = Y = \chi_A$ için kural bozulur: $\mathbb{E}[\chi_A \chi_A] = \mathbb{P}(A)$ ama $\mathbb{E}[\chi_A]^2 = \mathbb{P}(A)^2$.

## Simülasyonla tahminler

Bir bilgisayar, bir rastgele sayı üreteciyle bir deneyi çok kez çalıştırabilir. Bir olayın gerçekleştiği çalıştırmaların oranı onun olasılığını, bir rastgele değişkenin değerlerinin ortalaması da beklenen değerini tahmin eder.

::: algorithm alg:simulate-finite (Bir olasılığın simülasyonla tahmini)
Girdi: bir $A$ olayının gerçekleşip gerçekleşmediğini bildiren bir deney ve $T$ çalıştırma sayısı.

1. $h \gets 0$
2. 1'den $T$'ye kadar her $t$ için:
3. $\quad$ deneyi yeni rastgele sayılarla bir kez çalıştırın
4. $\quad$ $A$ gerçekleşirse $h \gets h + 1$
5. $h / T$ değerini döndürün
:::

::: lean alg:simulate-finite
:::

Döndürülen değer, $A$'nın çalıştırmalardaki $T$ göstergesinin ortalamasıdır; bu yüzden doğrusallıktan dolayı beklenen değeri $\mathbb{P}(A)$'dır. Kısım 5, hatasının $1/\sqrt{T}$ mertebesinde olduğunu gösterir. Go sürümü, deneyi bir fonksiyon olarak, tohumlu bir üreteci de ayrıca argüman olarak alır; böylece aynı tohumla yapılan bir çalıştırma aynı tahmini verir.

```go file=examples/D1/simulate/simulate.go region=estimate
hits := 0
for t := 0; t < trials; t++ {
    if event(r) { // one run of the experiment
        hits++
    }
}
return float64(hits) / float64(trials)
```

::: check chk:dp-expectation
1. Bir rastgele değişken $0, 1, 2$ değerlerini $1/4, 1/2, 1/4$ olasılıklarıyla alıyor. Beklenen değerini bulun.
2. On kişi hilesiz birer zar atıyor. 6 atan kişi sayısının beklenen değeri nedir?
3. $X$ hilesiz bir zarın sonucu olsun. $\mathbb{E}[X^2]$ değerini hesaplayın ve $\mathbb{E}[X]^2$ ile karşılaştırın.
:::
