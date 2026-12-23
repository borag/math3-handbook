---
title: "Maksimum ve arksinüs yasaları"
source: content/P4-stochastic-processes/13-donsker/05-dnsk-uses.md
source_hash: "28ef3ac2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@cor:dnsk-functionals iki yönde okunabilir. $h(B)$'nin dağılımını biliyorsak bütün yürüyüşler için limiti elde ederiz. Limiti bir yürüyüş için hesaplayabiliyorsak $h(B)$'nin dağılımını, sonra da öteki bütün yürüyüşler için limiti elde ederiz. Maksimum birinci yönün, $0$'ın üstünde geçen zaman ikincinin bir örneğidir.

## Maksimum

::: proposition prop:dnsk-maximum (Bir yürüyüşün maksimumu) {lean="none: the proof rests on limits of functionals of the walk and on the law of the maximum of Brownian motion, which are not in Lean yet"}
Adımlar, ortalaması $0$ ve varyansı $\sigma^2 \in (0, \infty)$ olan bağımsız ve aynı dağılımlı değişkenler olsun. O zaman $\max_{0 \le k \le n} S_k / (\sigma \sqrt n)$ dağılımda $\lvert B_1 \rvert$'e yakınsar. Demek ki her bir $a \ge 0$ için
$$ \mathbb{P}\big(\max_{0 \le k \le n} S_k \le a \sigma \sqrt n\big) \to 2 \Phi(a) - 1 , $$
olur; burada $\Phi$, $N(0, 1)$'in dağılım fonksiyonudur.
:::

::: proof
$x \mapsto \max_t x(t)$ fonksiyoneli $C[0, 1]$ üzerinde süreklidir. $\frac kn$ anları arasında doğrusal olan bir yol maksimumunu bunlardan birinde alır. Demek ki $\max_{k \le n} S_k / (\sigma \sqrt n) = \max_t \widetilde{W}_n(t) \Rightarrow \max_{t \le 1} B_t$ olur. Limitin dağılımı @cor:ctm-maximum gereğince $\lvert B_1 \rvert$'in dağılımıdır. $a \ge 0$ için $2 \Phi(a) - 1$ olan dağılım fonksiyonu süreklidir, dolayısıyla son iddiayı @prop:wconv-cdf verir.
:::

$\pm 1$ adımları için bu, yürüyüşün kesin bir yansıtmasından gelen @eq:brown-walk-max-limit limitidir. Genel adımlı bir yürüyüş düzeyin üstünden atlar ve kesin bir yansıtma mümkün değildir. Teorem, atlamanın limitte önemli olmadığını gösterir (@fig:dnsk-maximum).

Ortalama da yakınsar. Doob $L^2$ eşitsizliği (@thm:mart-doob-lp) gereğince $\mathbb{E}[\max_k S_k^2] \le 4 n \sigma^2$ olur, dolayısıyla ölçeklenmiş maksimumlar düzgün integrallenebilirdir ve $\mathbb{E}[\max_{k \le n} S_k] / (\sigma \sqrt n) \to \sqrt{2/\pi} = 0.7979$ olur (@prop:wconv-ui-means).

::: example ex:dnsk-passage (Yürüyüş bir düzeye ne kadar sürede ulaşır)
Adımların varyansı $1$ olsun ve $T$, $S_k \ge 10$ olan ilk $k$ olsun. $\{T \le m\}$ ve $\{\max_{k \le m} S_k \ge 10\}$ olayları aynıdır. $a = 10 / \sqrt m$ ile önerme şunu düşündürür:
$$ \mathbb{P}(T \le m) \approx 2 \big(1 - \Phi(10 / \sqrt m)\big) . $$
$m = 100$ için bu $0.317$'dir. $10 / \sqrt m = 0.6745$ için, yani $m \approx 220$ için $\frac12$'dir. Demek ki yürüyüşlerin yaklaşık yarısı $220$'den çok adıma ihtiyaç duyar. Dağılımın öteki ucu uzundur: $\mathbb{P}(T > 10000) \approx 2 \Phi(0.1) - 1 = 0.080$.

$\pm 1$ adımları için kesin değerler $\mathbb{P}(T \le 100) = 0.320$, $\mathbb{P}(T \le 220) = 0.501$ ve $\mathbb{P}(T > 10000) = 0.080$'dir. Yaklaşım, adımların yalnızca varyansını kullanır. Düzey adımlara göre büyükse iyidir, çünkü yürüyüş düzeyin üstünden en çok yaklaşık bir adım atlar.
:::

::: example ex:dnsk-looks (Çok bakışlı bir test)
“Ortalama $0$'dır” hipotezinin bir testi, varyansı bilinen ve $\sigma^2$ olan $n$ gözlem alır ve $\lvert S_n \rvert \ge 1.96 \, \sigma \sqrt n$ ise reddeder. Büyük $n$ için yanlış ret olasılığı $0.05$'tir. Şimdi gözlemcinin her gözlemden sonra $S_k$'ye baktığını ve bir $k \le n$ için $\lvert S_k \rvert \ge 1.96 \, \sigma \sqrt n$ olur olmaz reddettiğini varsayın. $\max_t \lvert x(t) \rvert$ fonksiyoneli süreklidir, dolayısıyla olasılık, $a = 1.96$ ile, $\mathbb{P}(\max_{t \le 1} \lvert B_t \rvert \ge a)$'ya yakınsar.

Yol $a$'ya $2 \, \mathbb{P}(B_1 \ge a)$ olasılıkla, $-a$'ya da aynı olasılıkla ulaşır. İki düzeye de ulaşırsa, iki geçişin ilkinde yansıtılan yol $3a$'ya ya da $-3a$'ya ulaşır. Bunun olasılığı en çok $4 \, \mathbb{P}(B_1 \ge 3a) < 10^{-7}$'dir. Demek ki limit, üç basamağa kadar, $4 \, \mathbb{P}(B_1 \ge 1.96) = 0.100$'dür. Gözlemlerin dağılımı ne olursa olsun, bakışlar yanlış retlerin sayısını iki katına çıkarır.
:::

::: figure fig:dnsk-maximum {fig=p4-dnsk-maximum width=1.0 panels=2}
Adımları $E - 1$ olan, $6$ numpy tohumuyla simüle edilmiş $20000$ yürüyüşte, $n = 10$ ve $n = 1000$ için $\widetilde{W}_n$'nin maksimumu, $\lvert B_1 \rvert$'in yoğunluğuna karşı. (a)'da birinci sütunun yüksekliği eğrininkinin iki katından fazladır, çünkü birçok yürüyüşün pozitif değeri yoktur. Bu sütun üst kenarda kesilmiştir.
:::

## Sıfırın üstünde geçen zaman

Yürüyüş ne kadar süre $0$'ın üstündedir? @ex:dnsk-functionals örneğindeki gibi $A(x) = \lambda\{t \in [0, 1] : x(t) > 0\}$ olsun. Basit yürüyüş için sayabiliriz. $u_{2k} = \binom{2k}{k} 2^{-2k}$, basit yürüyüşün $2k$ anında $0$'da olma olasılığı olsun.

::: lemma lem:dnsk-simple-walk (Basit yürüyüşün sıfırın üstünde geçirdiği zaman) {lean="none: the discrete arcsine law needs a long combinatorial proof that is not in Lean yet"}
Adımlar, her biri $\frac12$ olasılıkla, $\pm 1$ olsun. $0 \le k \le n$ için şu geçerlidir:
$$ \mathbb{P}\big(A(\widetilde{W}_{2n}) = \tfrac kn\big) = u_{2k} \, u_{2n - 2k} . $$ {#eq:dnsk-discrete-arcsine}
:::

::: proof
$S$'nin grafiğinin her kenarı eksenin üstünde ya da altındadır. Demek ki $2n A(\widetilde{W}_{2n})$, eksenin üstündeki kenarların sayısıdır. $b_{k,n}$, $2n$ kenarın $2k$'sinin üstte olma olasılığı olsun.

$k = 0$ için hiçbir kenar üstte değildir, dolayısıyla $\max_{j \le 2n} S_j = 0$'dır. @thm:brown-walk-reflection gereğince olasılık $\mathbb{P}(S_{2n} = 0) + \mathbb{P}(S_{2n} = 1) = u_{2n}$'dir. $k = n$ için simetriyi kullanın.

$1 \le k \le n - 1$ olsun ve iddiayı daha küçük bütün $n$'ler için varsayın. İki tarafta da kenarlar vardır, dolayısıyla yürüyüş $0$'a geri döner. $f_{2r}$, ilk dönüşün $2r$ anında olma olasılığı olsun. Bundan önce bütün kenarlar bir taraftadır, her bir tarafta $\frac12$ olasılıkla, bundan sonra ise yürüyüş yeniden başlar. Demek ki
$$ b_{k,n} = \frac12 \sum_{r=1}^k f_{2r} \, b_{k-r, n-r} + \frac12 \sum_{r=1}^{n-k} f_{2r} \, b_{k, n-r} = \frac12 u_{2n-2k} \sum_{r=1}^k f_{2r} u_{2k-2r} + \frac12 u_{2k} \sum_{r=1}^{n-k} f_{2r} u_{2n-2k-2r} . $$
$2k \ge 2$ anında $0$'da olan bir yürüyüşün bir ilk dönüşü olmuştur, dolayısıyla $\sum_{r=1}^k f_{2r} u_{2k-2r} = u_{2k}$ olur. Aynısı $n - k$ için de geçerlidir. Demek ki iki terim de $\frac12 u_{2k} u_{2n-2k}$'dir.
:::

::: proposition prop:dnsk-arcsine (Arksinüs yasaları) {lean="none: the proof rests on limits of functionals of the walk, which are not in Lean yet"}
1. Bir Brown hareketinin $1$ anına kadar $0$'ın üstünde geçirdiği $A(B)$ zamanının dağılımı arksinüs yasasıdır.
2. Adımlar, ortalaması $0$ ve varyansı $(0, \infty)$'da olan bağımsız ve aynı dağılımlı değişkenler olsun. $N_n$, $S_k > 0$ olan $k \in \{1, \ldots, n\}$'lerin sayısı, $L_n$ ise $S_{k-1} S_k \le 0$ olan en büyük $k \in \{1, \ldots, n\}$ olsun. O zaman $A(\widetilde{W}_n)$, $N_n / n$ ve $L_n / n$ dağılımda arksinüs yasasına yakınsar.
:::

::: proof
*$A$ fonksiyoneli $B$'de hemen hemen kesin olarak süreklidir.* $x$, sıfırlarının ölçüsü $0$ olan bir yol olsun ve $\lVert x_n - x \rVert_\infty \to 0$ olsun. $x(t) \ne 0$ ise bütün büyük $n$'ler için $x_n(t)$'nin işareti $x(t)$'ninkidir. Baskın yakınsaklık gereğince $A(x_n) \to A(x)$ olur. Hemen hemen kesin olarak $B$'nin sıfırlarının ölçüsü $0$'dır (@prop:bpth-zero-set). Ayrıca $A(x)$, sürekli $\int_0^1 \min(1, j \max(x(t), 0)) \, dt$ fonksiyonellerinin $j \to \infty$ iken limitidir, dolayısıyla $A$ Borel'dir. @cor:dnsk-functionals gereğince 2. maddedeki bütün adımlar için $A(\widetilde{W}_n) \Rightarrow A(B)$ olur.

*$A(B)$'nin dağılımı.* $2n$ adımlı basit yürüyüşü kullanın. $0 < a < b < 1$ olsun. Stirling formülü (@thm:stirling) gereğince $k \to \infty$ iken $u_{2k} \sqrt{\pi k} \to 1$ olur. $an < k \le bn$ için hem $k$ hem $n - k$ en az $\min(a, 1 - b) \, n$'dir. Demek ki @eq:dnsk-discrete-arcsine içindeki çarpım, bu $k$'lere göre düzgün olarak, $\frac{1 + o(1)}{\pi \sqrt{k (n - k)}}$'dir ve
$$ \mathbb{P}\big(a < A(\widetilde{W}_{2n}) \le b\big) = (1 + o(1)) \sum_{an < k \le bn} \frac1n \cdot \frac{1}{\pi \sqrt{\frac kn (1 - \frac kn)}} \longrightarrow \int_a^b \frac{ds}{\pi \sqrt{s (1 - s)}} , $$
çünkü toplamlar, $[a, b]$ üzerinde sürekli bir fonksiyonun Riemann toplamlarıdır. $a$ ve $b$, $A(B)$'nin dağılımının atomları değilse sol taraf $\mathbb{P}(a < A(B) \le b)$'ye yakınsar. Sayılabilir çoklukta olanlar dışında bütün $a, b$'ler böyledir. Demek ki $(0, 1)$ üzerinde $A(B)$'nin dağılımının yoğunluğu arksinüs yoğunluğudur. Bu yoğunluğun integrali $1$'dir, dolayısıyla $0$ ve $1$ noktalarına hiçbir şey kalmaz.

*$N_n$ sayısı.* $\eta_n = \max_{k \le n} \lvert \xi_k \rvert / (\sigma \sqrt n)$ olsun. $\widetilde{W}_n$'nin $\frac{k-1}{n}$'den $\frac kn$'ye giden kenarı, $S_{k-1}, S_k$ sayılarından biri pozitif, öteki pozitif değil olmadıkça, $N_n / n$'ye ve $A(\widetilde{W}_n)$'ye aynı miktarı ekler. O durumda ise bütün kenar üzerinde $\lvert \widetilde{W}_n \rvert \le \eta_n$ olur. Demek ki
$$ \Big\lvert \frac{N_n}{n} - A(\widetilde{W}_n) \Big\rvert \le \lambda\{t \le 1 : \lvert \widetilde{W}_n(t) \rvert \le \eta_n\} , $$
ve her $\varepsilon > 0$ için sol tarafın ortalaması en çok $\mathbb{P}(\eta_n > \varepsilon) + \int_0^1 \mathbb{P}(\lvert \widetilde{W}_n(t) \rvert \le \varepsilon) \, dt$'dir. Birinci terim @lem:dnsk-fdd gereğince $0$'a yakınsar. Sabit tutulan $t > 0$ için $\mathbb{P}(\lvert \widetilde{W}_n(t) \rvert \le \varepsilon) \to \mathbb{P}(\lvert B_t \rvert \le \varepsilon) \le 2 \varepsilon / \sqrt{2 \pi t}$ olur. Sınırlı yakınsaklık gereğince integralin üst limiti en çok $4 \varepsilon / \sqrt{2 \pi}$'dir. $\varepsilon \to 0$ alın. Demek ki fark olasılıkta $0$'a yakınsar ve @lem:dnsk-close, $N_n / n$'nin limitini verir.

*$L_n$ sayısı.* $g$, @ex:dnsk-functionals örneğindeki gibi, son sıfır olsun. $L_n$ numaralı kenar, $\widetilde{W}_n$'nin bir sıfırını içeren son kenardır. Demek ki $\lvert g(\widetilde{W}_n) - L_n / n \rvert \le \frac1n$ olur. @prop:ctm-arcsine-last-zero gereğince $g(B)$'nin dağılımı [[arcsine-law|arksinüs yasasıdır]]. Demek ki $g$'nin Borel ve $B$'de hemen hemen kesin olarak sürekli olduğunu göstermek yeter. $c > 0$ için, $[c, 1]$'de bir sıfırı olan yolların $\{g \ge c\}$ kümesi kapalıdır, dolayısıyla $g$ Borel'dir. $x(0) = 0$ ve $x(1) \ne 0$ ise ve bütün rasyonel $0 < p < q < 1$ için $x$'in $[p, q]$ üzerindeki ne minimumu ne de maksimumu $0$ ise $x$'e iyi diyelim. $B$ yolu hemen hemen kesin olarak iyidir: $[p, q]$ üzerindeki minimum, $B_p$ artı $B_{p+s} - B_p$'nin $s \le q - p$ üzerindeki minimumudur; bu ikinci minimum $B_p$'den bağımsızdır ve $B_p$'nin bir yoğunluğu vardır.

$x$ iyi ve $\lVert x_n - x \rVert_\infty \to 0$ olsun, $g = g(x) < 1$ ve $0 < \eta < 1 - g$ olsun. $[g + \eta, 1]$ üzerinde $\lvert x \rvert$ fonksiyonunun pozitif bir minimumu vardır. Demek ki büyük $n$ için $x_n$ yolunun orada sıfırı yoktur ve $g(x_n) \le g + \eta$ olur. $g > 0$ ise $g - \eta < p < g < q < g + \eta$ olan rasyonel $p, q \in (0, 1)$ seçin. $x(g) = 0$ ve $x$ iyi olduğundan $x$, $[p, q]$'da bir negatif ve bir pozitif değer alır. Büyük $n$ için $x_n$ de öyle yapar. Demek ki $x_n$'nin orada bir sıfırı vardır ve $g(x_n) \ge p > g - \eta$ olur. Buradan $g(x_n) \to g(x)$ çıkar.
:::

1\. maddenin ispatı, Brown hareketi için bir dağılım bulmak üzere basit yürüyüşü kullanır, sonra 2. madde bunu öteki bütün adımlara taşır. $A(B)$'nin dağılımını Paul Lévy buldu [@levy1948].

Arksinüs yoğunluğu $\frac12$'de en küçüktür ve $0$'da ve $1$'de sonsuza ıraksar (@fig:dnsk-arcsine). Demek ki uzun, adil bir oyunda bir oyuncunun zamanın çoğunda önde ya da zamanın çoğunda geride olması olasıdır. Zamanın eşit bölünmesi olası değildir. Uzun süre önde olmak, oyunun adil olmadığının kanıtı değildir.

::: figure fig:dnsk-arcsine {fig=p4-dnsk-arcsine width=1.0 panels=2}
$n = 500$ olan, $9$ numpy tohumuyla simüle edilmiş $20000$ yürüyüşte $N_n / n$ sayısı, $20$ sınıfta, arksinüs yoğunluğuna karşı. (a) $\pm 1$ adımları. (b) $E - 1$ adımları.
:::

::: algorithm alg:dnsk-functionals (Bir çokgenin üç fonksiyoneli)
```go file=examples/P4/donsker/donsker.go region=functionals
// Functionals returns the maximum, the time spent above 0 and the last zero
// of the path that joins the values w[k] at the times k/n by lines.
func Functionals(w []float64) (top, positive, last float64) {
    for k := 1; k < len(w); k++ {
        x, y := w[k-1], w[k]
        top = max(top, y)
        if x != y { // the share of the edge above 0
            positive += (max(y, 0) - max(x, 0)) / (y - x)
        } else if x > 0 {
            positive++
        }
        if y == 0 {
            last = float64(k)
        } else if x*y < 0 {
            last = float64(k-1) + x/(x-y)
        }
    }
    n := float64(len(w) - 1)
    return top, positive / n, last / n
}
```
:::

::: lean alg:dnsk-functionals
:::

Adımları $E - 1$ olan yürüyüşler için, her $n$ için $2$ tohumuyla $20000$ çalıştırma aşağıdaki oranları ve ortalamaları verir.

| | $\max_k S_k / \sqrt n$'nin ortalaması | $N_n / n \le \frac1{10}$ | $g(\widetilde{W}_n) \le \frac1{10}$ |
| --- | --- | --- | --- |
| $n = 10$ | 0.6093 | 0.3432 | 0.3733 |
| $n = 100$ | 0.7347 | 0.2356 | 0.2615 |
| $n = 1000$ | 0.7838 | 0.2147 | 0.2250 |
| limit | 0.7979 | 0.2048 | 0.2048 |

Bu tabloda hatalar kabaca $1 / \sqrt n$ gibi azalır. Teorem bir hız vermez.

::: check chk:dnsk-uses
1. $\mathbb{P}(\max_{k \le n} \lvert S_k \rvert \ge \sigma \sqrt n)$'nin limitini Brown hareketi için bir olasılık olarak bulun. Fonksiyonel sürekli midir?
2. @eq:dnsk-discrete-arcsine içindeki olasılıkları $n = 2$ için hesaplayın ve toplamlarının $1$ olduğunu kontrol edin.
3. Çok turlu, adil bir oyunda bir oyuncunun zamanın $\%90$'ından fazlasında önde olma olasılığı nedir?
:::
