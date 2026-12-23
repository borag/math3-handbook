---
title: "Uzaktan görülen bir yürüyüş"
source: content/P4-stochastic-processes/13-donsker/01-dnsk-opening.md
source_hash: "5591727f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki oyun, bir turun ortalama kazancının $0$ olması anlamında adildir. Birinci oyunda bir tur, her biri $\frac12$ olasılıkla, $+1$ ya da $-1$ öder. İkinci oyunda bir tur, $E$ ortalaması $1$ olan üstel bir değişken olmak üzere, $E - 1$ öder. Demek ki ikinci oyunun bir oyuncusu turların çoğunda az kaybeder, birkaçında çok kazanır. İki kazancın da varyansı $1$'dir.

On turdan sonra, toplam kazancın grafiğinden hangi oyunun oynandığını söyleyebilirsiniz. $10^4$ turdan sonra, aynı kâğıda çizildiğinde, söyleyemezsiniz (@fig:dnsk-opening). Bu, kazancın her dağılımı için böyle midir?

::: definition def:dnsk-rescaled-walk (Ölçeklenmiş yürüyüş)
$\xi_1, \xi_2, \ldots$, ortalaması $0$ ve varyansı $\sigma^2 \in (0, \infty)$ olan bağımsız ve aynı dağılımlı değişkenler olsun ve $S_k = \xi_1 + \cdots + \xi_k$, $S_0 = 0$ olsun. $\widetilde{W}_n$ ölçeklenmiş yürüyüşü, $[0, 1]$ üzerinde
$$ \widetilde{W}_n\big(\tfrac kn\big) = \frac{S_k}{\sigma \sqrt n} , \qquad k = 0, 1, \ldots, n , $$ {#eq:dnsk-rescaled}
eşitliğini sağlayan ve her $[\frac{k-1}{n}, \frac kn]$ aralığında doğrusal olan sürekli fonksiyondur. $\xi_k$'lere adımlar, $S$'ye yürüyüş deriz.
:::

::: lean def:dnsk-rescaled-walk
:::

Zaman $n$ çarpanıyla, yükseklik $\sigma \sqrt n$ çarpanıyla küçülür. Demek ki $\widetilde{W}_n(1)$'in varyansı her $n$ için $1$'dir ve merkezî limit teoremi dağılımının $N(0, 1)$'e yakınsadığını söyler.

::: algorithm alg:dnsk-rescale (Bir yürüyüşü ölçeklemek)
```go file=examples/P4/donsker/donsker.go region=rescale
// Rescale returns the values at the times k/n, k = 0, ..., n, of the rescaled
// walk with the given n steps. Between these times the path is linear.
func Rescale(steps []float64, sigma float64) []float64 {
    w := make([]float64, len(steps)+1)
    scale := sigma * math.Sqrt(float64(len(steps)))
    sum := 0.0
    for k, x := range steps {
        sum += x
        w[k+1] = sum / scale
    }
    return w
}
```
:::

::: lean alg:dnsk-rescale
:::

## Yol hakkında iki soru

Toplam kazancın $n$'ye kadar bir anda $\sigma \sqrt n$'ye ulaşması ne kadar olasıdır? $\widetilde{W}_n$'nin zamanın en çok onda birinde $0$'ın üstünde olması ne kadar olasıdır? İki soru da yolun bütünüyle ilgilidir. Tek bir andaki merkezî limit teoremi bunları cevaplamaz. Tablo, simüle edilmiş $20000$ oyundaki oranları verir; $\pm 1$ adımları için $1$ tohumu, $E - 1$ adımları için $2$ tohumu kullanılmıştır.

| | $\sigma \sqrt n$'ye ulaşır: $\pm 1$ | $\sigma \sqrt n$'ye ulaşır: $E - 1$ | zamanın en çok $\frac1{10}$'unda $0$'ın üstünde: $\pm 1$ | zamanın en çok $\frac1{10}$'unda $0$'ın üstünde: $E - 1$ |
| --- | --- | --- | --- | --- |
| $n = 10$ | 0.2313 | 0.2341 | 0.2480 | 0.3000 |
| $n = 100$ | 0.3220 | 0.2874 | 0.2199 | 0.2306 |
| $n = 1000$ | 0.3134 | 0.3148 | 0.2070 | 0.2142 |
| Brown hareketi | 0.3173 | 0.3173 | 0.2048 | 0.2048 |

Son satır $[0, 1]$ üzerindeki bir $B$ [[brownian-motion|Brown hareketine]] aittir. Birinci sayısı, @cor:ctm-maximum sonucundan $\mathbb{P}(\max_{t \le 1} B_t \ge 1)$'dir. İkinci sayısı, aşağıdaki @prop:dnsk-arcsine gereğince, [[arcsine-law|arksinüs yasasının]] $\frac1{10}$'daki değerinden gelir. Satırlar iki oyun için de ona yaklaşır.

P3, $\pm 1$ adımları için sonlu sayıda andaki değerlerin yakınsadığını ispatladı (@prop:brown-walk-fdd). Varyansı sonlu olan bütün adımlar için yolun bütününün yakınsadığını ispatsız olarak belirtti (@prop:brown-donsker). Bu bölüm bu önermeyi ispatlar ve kullanır. Limit, adımların dağılımına bağlı değildir, dolayısıyla onu en kolay olan adımlarla hesaplayabiliriz.

Teoreme giden iki yol vardır. Birincisi dağılımlarla çalışır. Yolların bir uzayına (@sec:dnsk-space), orada kompaktlık için bir koşula (@sec:dnsk-tightness) ve merkezî limit teoremine (@sec:dnsk-donsker) ihtiyaç duyar. Sonra @sec:dnsk-uses maksimumun, $0$'ın üstünde geçen zamanın ve son sıfırın limit dağılımlarını bulur. İkinci yol, yürüyüşü Brown yolunun içinde bulur (@sec:dnsk-skorokhod). Yinelenmiş logaritma yasası gibi, hemen hemen kesin olarak geçerli olan önermeleri de aktarır (@sec:dnsk-lil).

::: check chk:dnsk-opening
1. $\widetilde{W}_n$'nin $[\frac{k-1}{n}, \frac kn]$ üzerindeki eğimi nedir? $n \to \infty$ iken tipik bir eğime ne olur?
2. Birinci oyunun $n = 4$ anına kadar $\sqrt n$'ye ulaşmasının kesin olasılığını bulun. $0.3173$ ile karşılaştırınca nasıldır?
3. Adımların ortalamasının $m \ne 0$ olduğunu varsayın. $t > 0$ için $S_{\lfloor nt \rfloor} / \sqrt n$, $n \to \infty$ iken ne yapar?
:::
