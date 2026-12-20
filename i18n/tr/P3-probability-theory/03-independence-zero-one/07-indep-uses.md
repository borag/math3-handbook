---
title: Kullanım alanları
source: content/P3-probability-theory/03-independence-zero-one/07-indep-uses.md
source_hash: "b5da1291"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir 0-1 yasası, “olasılık nedir?” biçimindeki soruyu “$0$ mı, $1$ mi?” sorusuna çevirir. O zaman kaba bir sınır ya da bir yöne işaret eden bir simülasyon cevabı belirleyebilir. Bu kısım üç kullanım gösterir: rastgele bir seri, perkolasyon ve normal sayılar.

## Rastgele bir seri

::: example ex:indep-sign-series (Rastgele işaretli harmonik seri)
$\varepsilon_1, \varepsilon_2, \ldots$ bağımsız adil işaretler olsun, yani her biri $\frac12$ olasılıkla $\pm 1$ olsun ve $\sum_n \varepsilon_n / n^a$ serisini ele alalım. $11$ ile $14$ arasındaki tohumlarla üretilen dört işaret dizisi için program, $N = 10^2, 10^3, 10^4, 10^5, 10^6$ değerlerinde kısmi toplamları yazdırır.

| tohum | $a = 1$ | $a = \frac12$ |
| --- | --- | --- |
| $11$ | $1.0591$, $1.0519$, $1.0500$, $1.0468$, $1.0466$ | $1.28$, $0.56$, $0.42$, $0.88$, $0.82$ |
| $12$ | $0.4544$, $0.3579$, $0.3692$, $0.3578$, $0.3630$ | $2.65$, $0.91$, $2.23$, $0.57$, $3.52$ |
| $13$ | $0.3970$, $0.5267$, $0.5274$, $0.5110$, $0.5095$ | $2.52$, $4.05$, $4.48$, $2.34$, $2.05$ |
| $14$ | $-1.0918$, $-1.1432$, $-1.1438$, $-1.1509$, $-1.1509$ | $0.62$, $-0.67$, $-0.94$, $-1.91$, $-2.34$ |

$a = 1$ için her kısmi toplam dizisi, her tohumda farklı bir değerde oturuyor gibi görünür. $a = \frac12$ için kısmi toplamlar yaklaşık $1$ ya da daha fazla oynamaya devam eder.
:::

$\{\sum_n \varepsilon_n / n^a \text{ yakınsar}\}$ olayı işaretlerin bir kuyruk olayıdır, bu yüzden olasılığı @thm:indep-kolmogorov-01 gereğince $0$ ya da $1$'dir. Tablo, $a = 1$ için $1$'i, $a = \frac12$ için $0$'ı düşündürür. Bölüm 4 bunu ispatlar: ortalanmış bağımsız terimler için $\sum_n \operatorname{Var}(X_n) < \infty$ ise seri hemen hemen kesin yakınsar. Dolayısıyla $\sum_n \varepsilon_n / n^a$ serisi $a > \frac12$ için hemen hemen kesin yakınsar. $a \le \frac12$ için Bölüm 4'teki üç seri teoremi gereğince hemen hemen kesin ıraksar. Toplam bir kuyruk değişkeni değildir ve tablo onun örnekleme bağlı olduğunu gösterir. Dağılımı Bölüm 4'ün konusudur.

## Perkolasyon

$\mathbb{Z}^2$ kare kafesi üzerindeki ayrıt perkolasyonunda, komşu iki nokta arasındaki her ayrıt $p$ olasılıkla açık, aksi hâlde kapalıdır ve bu durumlar bağımsızdır. Açık bir küme, açık ayrıtlarla birbirine bağlı noktalar kümesidir. Broadbent ve Hammersley modeli 1957'de bir akışkanın gözenekli bir malzemeden geçişi için ortaya attı [@broadbent1957].

::: example ex:indep-percolation (Bir kutuyu geçmek)
Program, $L \times L$ noktalık bir ızgaranın her ayrıtını $p$ olasılıkla açar ve açık bir yolun sol kenarı sağ kenara bağlayıp bağlamadığını sorar. Noktalar üzerinde bir ayrık küme yapısı (birleştir-bul) kullanır. Tohum $8$ ve her $(p, L)$ ikilisi için $400$ örnekle şu geçiş oranlarını bulur:

| $p$ | $L = 10$ | $L = 40$ | $L = 160$ |
| --- | --- | --- | --- |
| $0.4$ | $0.110$ | $0.000$ | $0.000$ |
| $0.5$ | $0.527$ | $0.532$ | $0.482$ |
| $0.6$ | $0.932$ | $1.000$ | $1.000$ |

Kutu büyüdükçe geçiş olasılığı $p = 0.4$ için $0$'a, $p = 0.6$ için $1$'e yakınsar. $p = \frac12$ için $\frac12$ civarında kalır.
:::

```go file=examples/P3/zeroone/zeroone.go region=percolation
n := l * l
parent := make([]int, n+2) // the sites, then a left and a right node
for i := range parent {
    parent[i] = i
}
union := func(a, b int) { parent[find(parent, a)] = find(parent, b) }
for y := range l {
    union(y*l, n)       // the left column joins the left node
    union(y*l+l-1, n+1) // the right column joins the right node
    for x := range l {
        if x+1 < l && rng.Float64() < p {
            union(y*l+x, y*l+x+1) // an open horizontal bond
        }
        if y+1 < l && rng.Float64() < p {
            union(y*l+x, (y+1)*l+x) // an open vertical bond
        }
    }
}
return find(parent, n) == find(parent, n+1)
```

@fig:indep-percolation içindeki resim, $p$'nin üç değerinin her biri için bir örnek gösterir.

::: figure fig:indep-percolation {fig=p3-indep-percolation width=1.0 panels=3}
$60 \times 60$ ızgara üzerinde $p = 0.4$, $p = 0.5$ ve $p = 0.6$ için ayrıt perkolasyonu, her biri tohum $7$ ile. Açık ayrıtlar çizilmiştir ve en büyük açık kümenin ayrıtları vurgu renginde gösterilmiştir. $p = 0.4$ için kümeler küçüktür. $p = 0.6$ için tek bir küme kutuyu geçer ve noktaların çoğunu içerir.
:::

$\mathbb{Z}^2$'nin ayrıtları $e_1, e_2, \ldots$ dizisi olarak sıralanabilir ve durumları bağımsız bitlerdir. “Sonsuz bir açık küme vardır” olayı, sonlu sayıda ayrıt değiştiğinde değişmez. Gerçekten de sonlu sayıda ayrıtı kapatmak sonsuz bir kümeyi sonlu sayıda parçaya böler ve bunlardan biri sonsuzdur. Sonlu sayıda ayrıtı açmak ise sonlu sayıda kümeyi birleştirir. Demek ki olay bitlerin bir kuyruk olayıdır ve olasılığı $0$ ya da $1$'dir. Sabit bir noktanın sonsuz bir kümede bulunma olasılığı $\theta(p)$, kesin olarak $0$ ile $1$ arasında olabilir, çünkü bu olay noktanın yakınındaki ayrıtlara bağlıdır.

Sonsuz bir kümenin olasılığı $p$'nin azalmayan bir fonksiyonudur, bu yüzden altında olasılığın $0$, üstünde $1$ olduğu bir kritik değer $p_c$ vardır. Theodore Harris 1960'ta $p = \frac12$ için sonsuz küme olmadığını gösterdi, dolayısıyla $p_c \ge \frac12$ [@harris1960]. Harry Kesten 1980'de $\mathbb{Z}^2$ üzerindeki ayrıtlar için $p_c = \frac12$ olduğunu ispatladı [@kesten1980]. @ex:indep-percolation örneğindeki gibi sabit bir kutunun geçilmesi bir kuyruk olayı değildir ve olasılığı kesin olarak $0$ ile $1$ arasındadır.

## Normal sayılar

$U$, $[0, 1)$ üzerinde düzgün olsun ve ikili basamakları $D_1, D_2, \ldots$ olsun. Bunlar @prop:pspace-three-models gereğince bağımsız adil bitlerdir. $U$ sayısına, her $k$ için $k$ basamaklı her blok $U$'nun basamaklarında $2^{-k}$ sıklığıyla göründüğünde $2$ tabanında normal denir. $U$'nun $2$ tabanında normal olması olayı basamakların bir kuyruk olayıdır. Sonlu sayıda basamağı değiştirmek her blok sayısını sınırlı bir miktarda değiştirir ve bu sıklıkları değiştirmez. Dolayısıyla normallik olasılığı $0$ ya da $1$'dir.

0-1 yasası hangisi olduğunu belirlemez. Güçlü yasa belirler: Borel 1909'da hemen hemen her sayının normal olduğunu gösterdi [@borel1909]. Argüman P1'deki @cor:lln-frequency sonucunda ve @exr:lln-borel-normal alıştırmasındadır. Yani olasılık $1$'dir, yine de $\sqrt 2$ ya da $\pi$ sayısının $2$ tabanında normal olup olmadığını kimse bilmiyor. 0-1 yasası hemen hemen her dizi hakkında konuşur, verilmiş tek bir sayı hakkında bir şey söylemez.

::: check chk:indep-uses
1. $\{\sum_n \varepsilon_n / n \le 1\}$ olayı işaretlerin bir kuyruk olayı mıdır? Olasılığı neden kesin olarak $0$ ile $1$ arasındadır?
2. “$0$ noktası sonsuz bir açık kümededir” olayı neden ayrıtların bir kuyruk olayı değildir?
3. “$U$, $2$ tabanında normaldir” olayını hangi σ-cebir bir kuyruk olayı yapar: basamakların kuyruk σ-cebiri mi, yoksa tek bir rastgele değişken olarak $U$'nun kuyruk σ-cebiri mi?
:::
