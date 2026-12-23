---
title: "Bir diziden bir fonksiyona"
source: content/T3-analytic-number-theory/01-dirichlet-series/01-ands-opening.md
source_hash: "6c915a33"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

On değerle başlayın. $\tau(1), \dots, \tau(10)$ sayıları 1, 2, 2, 3, 2, 4, 2, 4, 3, 4'tür ve toplamları 27'dir, dolayısıyla ortalama $2.7$'dir. $D(x) = \sum_{n \le x} \tau(n)$ yazarız ve $D(x)/x$'i $\log x$ ile karşılaştırırız.

| $x$ | $D(x)$ | $D(x)/x$ | $\log x$ | fark |
| --- | --- | --- | --- | --- |
| $10$ | 27 | 2.7000 | 2.3026 | 0.3974 |
| $10^2$ | 482 | 4.8200 | 4.6052 | 0.2148 |
| $10^3$ | 7069 | 7.0690 | 6.9078 | 0.1612 |
| $10^4$ | 93 668 | 9.3668 | 9.2103 | 0.1565 |
| $10^5$ | 1 166 750 | 11.6675 | 11.5129 | 0.1546 |
| $10^6$ | 13 970 034 | 13.9700 | 13.8155 | 0.1545 |

@thm:arf-divisor-sum gereğince fark $-1$ ile $1$ arasındadır. Tablo çok daha fazlasını söyler: farkın $0.1544$ yakınında bir limiti var gibi görünür. @sec:ands-mean-values kısmında limitin, büyüklüğü $\frac{1}{\sqrt x}$ olan bir hatayla, $2\gamma - 1$ olduğunu ispatlıyoruz. $x$ yakınındaki ortalama, 1'den $x$'e kadar olan ortalamadan biraz büyüktür. Bu ortalama $x \log x + (2\gamma - 1)x$'in türevidir, yani $\log x + 2\gamma$'dır; @fig:ands-opening içindeki kesikli eğri budur.

## Dizinin serisi

Dirichlet'nin yöntemi dizinin yerine tek bir fonksiyon koyar. Gerçek $s > 1$ için $\zeta(s) = \sum_{n \ge 1} n^{-s}$ serisi mutlak yakınsar. Onu kendisiyle çarpın. $a^{-s}$ ve $b^{-s}$ terimleri $(ab)^{-s}$ verir. Demek ki $(1, 6)$, $(2, 3)$, $(3, 2)$ ve $(6, 1)$ ikililerinin hepsi $6^{-s}$ verir ve $6^{-s}$ terimi $\tau(6) = 4$ kez ortaya çıkar. Genel olarak
$$ \zeta(s)^2 = \sum_{a = 1}^{\infty} \sum_{b = 1}^{\infty} \frac{1}{(ab)^s} = \sum_{n = 1}^{\infty} \frac{\tau(n)}{n^s} . $$ {#eq:ands-tau-series}
$\tau$'nun değerleri sıçrar, ama soldaki fonksiyon pürüzsüzdür. @prop:res-basel gereğince $s = 2$'de değeri $\frac{\pi^4}{36} = 2.7058$'dir.

Böyle bir fonksiyon bir ortalamayı nasıl bilebilir? 1'e yakın $s$'ye bakın. @thm:gz-zeta-continuation gereğince $\zeta(s)$ orada $\frac{1}{s - 1}$'e yakındır, dolayısıyla $\zeta(s)^2$, $\frac{1}{(s - 1)^2}$'ye yakındır. $\log n$ dizisinin serisi $\sum n^{-s} \log n = -\zeta'(s)$'dir ve bu da $\frac{1}{(s - 1)^2}$'ye yakındır. İki dizinin ortalaması birinci mertebede aynıdır ve fonksiyonlarının büyüklüğü $s = 1$ yakınında aynıdır. Sonraki terimin de bir anlamı vardır. @eq:gz-zeta-minus-pole gereğince $\zeta(s) = \frac{1}{s - 1} + \gamma + \cdots$, dolayısıyla $\zeta(s)^2 = \frac{1}{(s - 1)^2} + \frac{2\gamma}{s - 1} + \cdots$. $2\gamma$ sayısı, kesikli eğrideki sayıdır.

Bu bir ispat değildir. $n$, 2'nin bir kuvveti olduğunda $a_n = n \log 2$, aksi hâlde $a_n = 0$ olsun. Serisi geometriktir ve toplamı $\frac{\log 2}{1 - 2^{1 - s}}$'dir. $s = 1$ yakınında bu, $\zeta(s)$ gibi, $\frac{1}{s - 1}$'e yakındır. Ama $a_1, \dots, a_n$'nin ortalamasının limiti yoktur: $n = 2^k$'de neredeyse $2 \log 2$'dir, $n = 2^{k + 1}$'den bir adım önce ise yalnızca $\log 2$'dir. Demek ki tek bir nokta yakınındaki büyüklük yetmez ve üç soru soruyoruz.

1. $\sum a_n n^{-s}$ hangi karmaşık $s$ için yakınsar ve toplam holomorf bir fonksiyon mudur?
2. Diziler üzerindeki hangi işlemler fonksiyonların çarpımına, oranına ve türevine karşılık gelir?
3. Fonksiyon $\sum_{n \le x} a_n$ toplamları hakkında ne bilir?

Kısım 1.3-1.5 ilk ikisini yanıtlar, @sec:ands-landau kısmında ise üçüncüye ilk bir cevap vardır. Tam cevap bir kontur integrali gerektirir ve Bölüm 3'te gelir. Ama Kısım 1.7 ve 1.8 yalnızca gerçek sayılarla çok şey bulur. Bunların hepsi tek bir araca, kısmi toplamaya dayanır.

$\sigma$ ve $t$ gerçek olmak üzere $s = \sigma + it$ yazarız. O zaman $n^{-s} = e^{-s \log n}$ ve $\lvert n^{-s} \rvert = n^{-\sigma}$ olur. Demek ki bir terimin büyüklüğü yalnızca $\sigma$'ya bağlıdır ve bu bölümün bölgeleri $\sigma > \sigma_0$ yarı düzlemleridir.

::: check chk:ands-opening
1. $\zeta(s)^2$ ve $\zeta(s)^3$ içinde $12^{-s}$'nin katsayısını bulun.
2. $D(200)$ toplamı 1098'dir. $D(210)$ için hangi değeri beklersiniz? Gerçek değer 1166'dır.
3. $s > 2$ için $\zeta(s)\, \zeta(s - 1)$ fonksiyonu hangi dizinindir?
:::
