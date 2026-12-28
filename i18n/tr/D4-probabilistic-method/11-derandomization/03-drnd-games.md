---
title: "Erdős-Selfridge teoremi"
source: content/D4-probabilistic-method/11-derandomization/03-drnd-games.md
source_hash: "c82b06af"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir oyunda rakibin hamleleri rastgele değildir. Yine de P. Erdős ve J. Selfridge'in 1973'te gösterdiği gibi, bir koşullu beklenen değer bir oyuncuya yol gösterebilir [@erdosselfridge1973].

## Yapan-Bozan oyunları

::: definition def:drnd-maker-breaker (Yapan-Bozan oyunu) {lean="none: games and strategies are not modeled"}
$V$ sonlu bir nokta kümesi ve $\mathcal{F}$, $V$'nin alt kümelerinden oluşan bir aile, yani kazanma kümeleri olsun. $(V, \mathcal{F})$ üzerindeki **Yapan-Bozan oyunu**nda (Maker-Breaker game) iki oyuncu, Yapan ve Bozan, sırayla oynar ve ilk hamleyi Yapan yapar. Her hamlede bir oyuncu, henüz hiçbir oyuncunun almadığı bir noktayı alır. Yapan, bir kazanma kümesinin bütün noktalarını alırsa kazanır. Bütün noktalar alındığında Yapan'ın bir kazanma kümesi yoksa Bozan kazanır.
:::

XOX oyunundan farklı olarak Bozan'ın kendisine ait bir kazanma kümesine ihtiyacı yoktur. Bir *strateji*, her konumda bir sonraki hamleyi verir; oyuncu öteki oyuncunun bütün hamlelerine karşı kazanıyorsa strateji kazandırır.

## Potansiyel

Oyunun bir konumunda bir kazanma kümesine, noktalarından biri Bozan'ınsa *ölü*, değilse *canlı* deyin. Canlı bir $A$ kümesi için $f(A)$, noktalarından hâlâ serbest olanların sayısı olsun. Konumun potansiyeli şudur:
$$ \Phi = \sum_{A \text{ canlı}} 2^{-f(A)} . $$ {#eq:drnd-potential}
Bu bir koşullu beklenen değerdir: her serbest nokta, birbirinden bağımsız olarak, $1/2$ olasılıkla Yapan'a giderse canlı bir küme $2^{-f(A)}$ olasılıkla Yapan'ın bir kazanma kümesi olur. Demek ki $\Phi$, oyunun rastgele bir bitişinden sonra Yapan'ın kazanma kümelerinin beklenen sayısıdır.

Serbest bir $y$ noktası için $w(y)$ ağırlığı, $y$'yi içeren canlı $A$ kümeleri üzerinden $2^{-f(A)}$'ların toplamı olsun. Bozan $y$'yi aldığında bu kümeler ölür ve $\Phi$, $w(y)$ azalır. Yapan $x$'i aldığında $x$'i içeren canlı kümelerin terimleri iki katına çıkar ve $\Phi$, $w(x)$ artar.

::: algorithm alg:drnd-breaker (Erdős ve Selfridge'in stratejisi)
1. Bozan'ın her hamlesinde, her serbest $y$ noktasının $w(y)$ ağırlığını hesaplayın
2. ağırlığı en büyük olan bir serbest noktayı alın
:::

::: theorem thm:drnd-erdos-selfridge (Erdős ve Selfridge) {lean="none: rests on def:drnd-maker-breaker"}
$\mathcal{F}$, sonlu bir $V$ kümesi üzerinde, kazanma kümelerinden oluşan ve şu eşitsizliği sağlayan bir aile olsun:
$$ \sum_{A \in \mathcal{F}} 2^{-\lvert A \rvert} < \frac12 . $$ {#eq:drnd-es-condition}
O zaman @alg:drnd-breaker algoritmasının stratejisi, $(V, \mathcal{F})$ üzerindeki Yapan-Bozan oyununu Bozan'a kazandırır.
:::

::: proof
Başlangıçta bütün kümeler canlıdır ve $f(A) = \lvert A \rvert$'dır, dolayısıyla @eq:drnd-es-condition gereğince $\Phi_0 < 1/2$'dir. Yapan'ın ilk hamlesi bir $x$ alır ve $\Phi$, $w(x) \le \Phi_0$ artar, çünkü $w(x)$, $\Phi_0$ toplamının bir parçasıdır. Demek ki ilk hamleden sonra $\Phi \le 2 \Phi_0 < 1$'dir.

Şimdi Bozan'ın bir $y$ hamlesini ve Yapan'ın $x$ yanıtını, bu turdan önceki $w$ ağırlıklarıyla alın. Bozan'ın hamlesi $\Phi$'yi $w(y)$ azaltır. Ondan sonra $x$'i içeren canlı kümeler, önceki canlı kümelerden $x$'i içeren ve $y$'yi içermeyenlerdir; dolayısıyla $y$'nin seçimi gereğince yeni ağırlık için $w'(x) \le w(x) \le w(y)$ olur. Yapan'ın hamlesi $\Phi$'yi $w'(x)$ artırır, dolayısıyla tur $\Phi$'yi artırmaz.

Demek ki her hamleden sonra $\Phi < 1$'dir. Yapan bir anda bir $A$ kazanma kümesine sahip olsaydı $A$ canlı ve $f(A) = 0$ olurdu, dolayısıyla $\Phi \ge 2^0 = 1$ olurdu. Demek ki Yapan hiçbir zaman bir kazanma kümesine sahip olmaz ve Bozan kazanır.
:::

İspat, koşullu beklenen değerler yönteminin en küçük yapan biçimidir. `BreakerMove` fonksiyonu ağırlıkları, en büyük kazanma kümesinin $L$ büyüklüğü için $2^L$ ile çarpılmış tam sayılar olarak tutar. Ana adımı şöyledir:

```go file=examples/D4/derandom/derandom.go region=breaker
weight := make([]*big.Int, len(owner))
for y := range weight {
    weight[y] = new(big.Int)
}
for _, a := range sets {
    free, alive := 0, true
    for _, x := range a {
        alive = alive && owner[x] != Breaker
        if owner[x] == Free {
            free++
        }
    }
    if !alive || free == 0 {
        continue
    }
    w := new(big.Int).Lsh(big.NewInt(1), uint(maxLen-free))
    for _, x := range a {
        if owner[x] == Free {
            weight[x].Add(weight[x], w)
        }
    }
}
best := -1
for y, o := range owner {
    if o == Free && (best < 0 || weight[y].Cmp(weight[best]) > 0) {
        best = y
    }
}
```

Test, @eq:drnd-es-condition içindeki toplamı $1/2$'den küçük olan 300 rastgele tahtada, rastgele bir Yapan'a ve açgözlü bir Yapan'a karşı oynar; Bozan hiç kaybetmez. Sınırın kesin eşitsizlik olması gerekir: $\{0, 1, 2\}$ noktaları üzerinde $\{0, 1\}$ ve $\{0, 2\}$ kazanma kümeleriyle toplam $1/2$'dir ve Yapan önce 0'ı alarak kazanır. Bozan ilk hamleyi yaparsa $\Phi_0 < 1$ yeterlidir (@exr:drnd-breaker-first). @fig:drnd-game ve @fig:drnd-potential iki oyunu gösteriyor.

::: figure fig:drnd-game {fig=d4-drnd-game width=1}
$K_6$'nın 15 ayrıtı üzerinde, kazanma kümeleri 15 $K_4$ kopyasının ayrıt kümeleri olan Yapan-Bozan oyunu; dolayısıyla $\Phi_0 = 15/64$'tür. Yapan, ağırlığı en büyük olan bir noktayı alır, Bozan da @alg:drnd-breaker algoritmasını oynar; eşitlikte sözlük sırasındaki ilk ayrıt seçilir. (a) Oyun sonu: Yapan'ın 8 ayrıtı düz, Bozan'ın 7 ayrıtı kesikli. (b) Her hamleden sonra potansiyel. Yapan'ın ilk hamlesinden sonra $21/64$'e çıkar ve her $K_4$'ün Bozan'ın bir ayrıtını içerdiği 8. hamleden itibaren 0'dır.
:::

::: figure fig:drnd-potential {fig=d4-drnd-potential width=1}
40 nokta üzerinde, her birinde 8 nokta olan 120 rastgele kazanma kümesiyle (tohum 2026) oynanan 40 hamlelik bir oyun boyunca potansiyel; dolayısıyla $\Phi_0 = 15/32$'dir. Bozan @alg:drnd-breaker algoritmasını oynar. Ağırlığı en büyük olan bir noktayı alan bir Yapan'a karşı $\Phi$, ilk hamleden sonra $77/128 \approx 0.60$ ile en büyük değerine çıkar ve 22. hamlede 0'a ulaşır. Rastgele bir serbest nokta alan bir Yapan'a karşı (tohum 7) en büyük değeri $147/256 \approx 0.57$'dir ve 18. hamlede 0'a ulaşır. Bir tur, Bozan'ın bir hamlesi ile Yapan'ın bir sonraki hamlesidir ve hiçbir tur potansiyeli artırmaz.
:::

## Ramsey oyunu

Noktalar $K_n$'nin ayrıtları, kazanma kümeleri de $K_k$ kopyalarının ayrıt kümeleri olsun. Yapan oyunu ayrıtların yaklaşık yarısıyla bitirir. Rastgele bir yarı, büyüklüğü $2 \log_2 n$'ye yakın bir klik içerirdi (@thm:smm-clique-two-point). Bozan bunu önleyebilir.

::: proposition prop:drnd-ramsey-game (Ramsey oyunu) {lean="none: rests on thm:drnd-erdos-selfridge"}
$n \ge 1$ ve $k \ge 3$, $k \ge 2 \log_2 n$ olan tam sayılar olsun. $K_n$'nin ayrıtları üzerinde, kazanma kümeleri $K_k$ kopyaları olan Yapan-Bozan oyununda Bozan'ın kazandıran bir stratejisi vardır.
:::

::: proof
Büyüklüğü $\binom{k}{2}$ olan $\binom{n}{k}$ kazanma kümesi vardır. $\binom{n}{k} \le n^k / k!$ ve $n \le 2^{k/2}$ gereğince
$$ \sum_{A} 2^{-\lvert A \rvert} = \binom{n}{k} 2^{-\binom{k}{2}} \le \frac{1}{k!} \big( n \, 2^{-(k-1)/2} \big)^k \le \frac{1}{k!} \big( 2^{1/2} \big)^k = \frac{2^{k/2}}{k!} . $$
$g(k) = 2^{k/2}/k!$ olsun. O zaman $g(3) = 2^{3/2}/6 \approx 0.471 < 1/2$ ve $g(k+1)/g(k) = 2^{1/2}/(k + 1) < 1$ olur. Dolayısıyla bütün $k \ge 3$ için $g(k) < 1/2$'dir ve @thm:drnd-erdos-selfridge uygulanır.
:::

Demek ki Bozan, Yapan'ı büyüklüğü $2 \log_2 n$ olan kliklerin altında tutar; bu büyüklük, ayrıtların rastgele bir yarısının vereceği büyüklüktür.

::: check chk:drnd-games
1. $K_5$'in ayrıtları üzerinde, kazanma kümeleri $K_4$ kopyaları olan oyun için $\Phi_0$'ı hesaplayın. @thm:drnd-erdos-selfridge uygulanır mı?
2. Bir konumda, serbest bir $y$ noktasını içeren canlı kümeler, $z$ serbest olmak üzere $\{y, z\}$ ile, $u$ Yapan'ın ve $v$ serbest olmak üzere $\{y, u, v\}$'dir. $w(y)$ kaçtır?
3. İspatta Yapan'ın ilk hamlesinin turlardan ayrı ele alınması neden gerekir?
:::
