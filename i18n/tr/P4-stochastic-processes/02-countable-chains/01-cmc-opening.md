---
title: "Los Angeles'ta kış yağmuru"
source: content/P4-stochastic-processes/02-countable-chains/01-cmc-opening.md
source_hash: "ed2f7006"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Los Angeles yağmurunun çoğunu kışın alır. Bu kitabın kaydı, Los Angeles Downtown/USC istasyonunda Aralık 1991'den Şubat 2021'e kadar 30 kışın günlük yağmurunu içerir; bunlar toplam 2708 gündür [@noaaghcnd2026; @menne2012]. Yağmurölçer yağmur ölçtüğünde, yani en az 0.3 mm yağmur olduğunda, gün yağışlıdır, öteki durumda kurudur. 2708 günün 536'sı yağışlıdır, bu da $0.1979$ oranıdır, ve @fig:cmc-opening içindeki resim onları gösterir. Bu kısma iki soru yön verir. Uzun vadede günlerin ne kadarı yağışlıdır? Bir kuru dönem ne kadar sürer?

::: figure fig:cmc-opening {fig=p4-cmc-opening width=1.0 panels=2}
(a) 1991/92'den (üstte) 2020/21'e (altta) kadar 30 kış; her biri 90 ya da 91 günlük bir satırdır ve solda 1 Aralık'tan başlar. Koyu bir hücre yağışlı bir gündür. (b) Bu günlere uydurulmuş iki durumlu zincir; kurudan yağışlıya bir adımın olasılığı $a = 269/2148$, yağışlıdan kuruya bir adımın olasılığı $b = 265/530$'dur.
:::

Yağışlı günler kümeler hâlinde gelir (@fig:cmc-opening). Her günün, öteki günlerden bağımsız olarak, $0.1979$ olasılıkla yağışlı olduğu bir model bu kümeleri kaçırır. Gabriel ve Neumann, Tel Aviv'deki yağmur için iki durumlu bir Markov zinciri önerdi [@gabrielneumann1962]: bugünün durumu geçmişe yalnızca dünün durumu yoluyla bağlıdır. Onların modelini Los Angeles kaydına uyduruyoruz. Aynı kıştaki ardışık günlerin $2708 - 30 = 2678$ ikilisi vardır ve Go fonksiyonu `data.Transitions` onları sayar.

| | kuru güne | yağışlı güne | toplam |
| --- | --- | --- | --- |
| kuru günden | 1879 | 269 | 2148 |
| yağışlı günden | 265 | 265 | 530 |

Kurudan yağışlıya bir adımın olasılığının kestirimi, kuru günler arasında ardından yağışlı bir gün gelenlerin oranıdır. Dolayısıyla $a = 269/2148 \approx 0.1252$ ve $b = 265/530 = 0.5$'tir ve geçiş matrisi şudur:
$$ P = \begin{pmatrix} 1 - a & a \\ b & 1 - b \end{pmatrix} , \qquad \text{durumlar: } 0 = \text{kuru}, \ 1 = \text{yağışlı} . $$ {#eq:cmc-rain-chain}
Zincir, sonlu bir küme üzerinde indirgenemez ve aperiyodiktir. @thm:stationary-exists-unique gereğince tek bir durağan dağılımı vardır, $\pi = (b, a) / (a + b)$, ve @thm:markov-ergodic gereğince yağışlı günlerin oranı şu değere yakınsar:
$$ \pi(1) = \frac{a}{a + b} = \frac{269}{1343} \approx 0.2003 . $$ {#eq:cmc-rain-wet}
Kayıttaki oran $0.1979$'dur. Bu uyuşma modelin bir testi değildir, çünkü $a$ ve $b$ aynı günlerden gelir. İkinci sorunun doğrudan bir cevabı vardır. Kuru bir günden sonra, her sonraki gün, önceki adımlardan bağımsız olarak, $1 - a$ olasılıkla kuru kalır. Dolayısıyla bir kuru dönemin uzunluğu geometriktir ve ortalaması $1/a = 2148/269 \approx 7.985$ gündür; bir yağışlı dönemin ortalaması ise $1/b = 2$ gündür.

::: example ex:cmc-rain-spells (Kayıttaki dönemler)
Her kışı kuru gün serilerine ve yağışlı gün serilerine bölün. Bir kışın başındaki ya da sonundaki bir seri kışın ucunda kesilir, bu yüzden yalnızca iki yanında da öteki türden bir gün olan serileri tutuyoruz. 30 kışta böyle 263 yağışlı dönem vardır ve ortalama uzunlukları $1.97$ gündür; zincir için bu $2$'dir. Böyle 241 kuru dönem vardır; ortalamaları $7.17$ gündür ve en uzunu 44 gündür; zincir için ortalama $7.985$'tir. Uzun bir dönemin bir kışın ucuna değmesi daha olasıdır, dolayısıyla tutulan dönemler kısa olanların lehine yanlıdır. Zincirin $10^6$ günlük bir simülasyonu, $1$ tohumuyla, yağışlı günlerin oranını $0.1998$ ve ortalama kuru dönemi $7.996$ olarak verir; bunlar iki öngörüye yakındır.
:::

Bu cevaplar P1'in sonlu bir küme üzerindeki teorisinden gelir. Bölümün geri kalanı sayılabilir bir durum kümesine ihtiyaç duyar. Sonsuz bir küme üzerindeki ilk zincir, $\mathbb{N} = \{0, 1, 2, \ldots\}$ üzerindeki yansıtılmış yürüyüştür:
$$ P(k, k + 1) = p , \qquad P(k, k - 1) = 1 - p \ (k \ge 1) , \qquad P(0, 0) = 1 - p , $$ {#eq:cmc-reflected-walk}
burada $p$, $(0, 1)$'dedir. Bu, her adımda bir büyüyen ya da bir küçülen bir kuyruğun uzunluğudur. Zincir indirgenemezdir ve $P(0, 0) > 0$ olduğundan aperiyodiktir. Sıradaki program, tam sayılar üzerindeki herhangi bir zinciri, sonraki durumu çeken bir kuraldan simüle eder.

::: algorithm alg:cmc-simulate (Sayılabilir bir küme üzerindeki bir zinciri simüle etme)
```go file=examples/P4/chains/chains.go region=simulate
// Simulate runs the chain with the step rule step from x0 for n steps. The result holds X_0, ..., X_n.
func Simulate(rng *rand.Rand, step Step, x0, n int) []int {
    x := make([]int, n+1)
    x[0] = x0
    for k := 0; k < n; k++ {
        x[k+1] = step(rng, x[k])
    }
    return x
}
```
:::

::: lean alg:cmc-simulate
:::

@fig:cmc-reflected-walk içindeki resim $p$'nin üç değeri için yollar gösterir. $p = 0.6$ ile sürüklenme yukarıdır ve yol $0$'dan temelli ayrılır. $p = 0.4$ ile sürüklenme aşağıdır ve yol $0$'ın yakınında kalır. $p = \frac12$ ile yol $0$'a geri döner, ama ziyaretler seyrekleşir. Sonlu bir kümede her indirgenemez zincir, her durumu zamanın pozitif bir oranında ziyaret eder. $\mathbb{N}$ üzerinde üç hâl ortaya çıkar ve bölüm, başka hâl olmadığını ispatlar. $p = 0.4$ için durağan dağılım $\pi(k) = \frac13 (\frac23)^k$'dir ve $10^6$ adımlık simüle edilmiş bir yolun zaman ortalaması $1.980$'dir; bu, bu dağılımın ortalaması olan $2$'ye yakındır.

::: figure fig:cmc-reflected-walk {fig=p4-cmc-reflected-walk width=1.0}
$\mathbb{N}$ üzerindeki yansıtılmış yürüyüşün, yukarı adım olasılıkları $p = 0.6$, $0.5$ ve $0.4$ ile, $0$'dan başlayan $1000$ adımlık yolları, numpy tohumu $7$ ile. $p = 0.6$ olan yol $2p - 1 = 0.2$ hızıyla yukarı sürüklenir. $p = 0.4$ olan yol $0$'ın yakınında kalır.
:::

::: check chk:cmc-opening
1. Tablodan, yağışlı günler arasında ardından yağışlı bir gün gelenlerin oranını bulun ve bunu, bütün günler arasında yağışlı olanların $0.1979$ oranıyla karşılaştırın.
2. @eq:cmc-rain-chain zinciri için $\mathbb{P}(\text{bir kuru dönem } 14 \text{ günden uzun sürer})$ değerini bulun.
3. $p = 0.4$ olan yansıtılmış yürüyüş için $\pi(k) = \frac13 (\frac23)^k$'nin $k = 0$'da ve $k = 1$'de $\pi P = \pi$ eşitliğini sağladığını kontrol edin.
:::
