---
title: Düzgün integrallenebilirlik
source: content/P3-probability-theory/02-expectation-integral/04-pexp-ui.md
source_hash: "48228f7d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Son kısım, bir $K$ düzeyinin üstündeki kütleyi ölçtü. Tek bir integrallenebilir değişken için bu kütle, $K$ büyüdükçe $0$'a yakınsar. Bir aile için ise bu kütlenin bütün üyelerde aynı hızla $0$'a yakınsamasını isteriz. Bir simülasyon kuyruk ortalamalarını hesaplar ve üç olası sonucu gösterir.

::: example ex:pexp-ui-three-families (Üç ailenin kuyruk ortalamaları)
$n \ge 1$ ile indekslenen üç aile alın: $n \, \mathbf{1}\{U < 1/n\}$ sivri uçları, $\sqrt{n} \, \mathbf{1}\{U < 1/n\}$ daha küçük sivri uçları ve $x \ge 1$ için $\mathbb{P}(X_n > x) = x^{-a}$ olan, $a = 1 + 1/n$ ile verilen Pareto değişkenleri. $n = 1, 2, 4, \ldots, 1024$ için program $10$, $11$ ve $12$ tohumlarıyla $X_n$'nin $200\,000$ değerini çeker ve $n$ üzerinden en büyük kuyruk ortalamasını $\mathbb{E}[|X_n| \mathbf{1}\{|X_n| > K\}]$ alır. Kesin değerler parantez içindedir.

| $K$ | sivri uçlar | daha küçük sivri uçlar | Pareto |
| --- | --- | --- | --- |
| $1$ | $1.019$ ($1$) | $0.706$ ($0.707$) | $16.210$ ($1025.0$) |
| $4$ | $1.019$ ($1$) | $0.176$ ($0.177$) | $14.819$ ($1023.6$) |
| $16$ | $1.019$ ($1$) | $0.045$ ($0.044$) | $13.443$ ($1022.2$) |
| $64$ | $1.019$ ($1$) | $0.000$ ($0$) | $12.072$ ($1020.8$) |

Sivri uçlarda $n > K$ olur olmaz $X_n$'nin kuyruk ortalaması $1$ olur, bu yüzden en büyük değer $1$'de kalır. Daha küçük sivri uçlarda $\sqrt{n} > K$ olur olmaz kuyruk ortalaması $1/\sqrt{n}$ olur ve en büyük değer $1/K$ gibi düşer. Pareto değişkeninin ortalaması $a/(a - 1) = n + 1$'dir ve $K \ge 1$ için kuyruk ortalaması $(n + 1) K^{-1/n}$'dir. Bu, $n = 1024$ için $1025$'e yakındır. Simülasyon bunun yalnızca küçük bir kısmını görür, bunu @pit:pexp-ui-simulation açıklar.
:::

## Tanım ve bir test

Rastgele değişkenlerin bir $(X_i)_{i \in I}$ ailesi, şu koşul sağlandığında düzgün integrallenebilirdir:
$$ \lim_{K \to \infty} \, \sup_{i \in I} \, \mathbb{E}\big[|X_i| \mathbf{1}\{|X_i| > K\}\big] = 0 . $$ {#eq:pexp-ui}
Bu, N6'daki tanımdır (@def:mct-uniformly-integrable) ve bir olasılık uzayı üzerinde verilir. @ex:pexp-ui-three-families örneğindeki birinci aile düzgün integrallenebilir değildir, ikinci aile düzgün integrallenebilirdir, üçüncü aile ise değildir. @fig:pexp-ui içindeki resim, en büyük kuyruk ortalamasını $K$'ye karşı gösterir.

::: figure fig:pexp-ui {fig=p3-pexp-ui width=0.8}
$K$ düzeyine karşı en büyük kuyruk ortalaması $\sup_n \mathbb{E}[|X_n| \mathbf{1}\{|X_n| > K\}]$. $n \, \mathbf{1}\{U < 1/n\}$ sivri uçlarında $1$'de kalır. $\sqrt{n} \, \mathbf{1}\{U < 1/n\}$ daha küçük sivri uçlarında $1/K$ gibi düşer. Tek bir üstel değişken için $(K + 1) e^{-K}$'dir. Noktalar, @ex:pexp-ui-three-families örneğindeki simülasyon değerleridir.
:::

::: algorithm alg:pexp-ui-tail (Ampirik kuyruk ortalaması)
Girdi: bir $X$ rastgele değişkeninin $x_1, \ldots, x_m$ örneklemi ve bir $K \ge 0$ düzeyi.

1. $s = 0$ alın.
2. $1$'den $m$'ye kadar her $j$ için: $|x_j| > K$ ise $|x_j|$'yi $s$'ye ekleyin.
3. $s / m$ değerini döndürün. Bu, $\mathbb{E}[|X| \mathbf{1}\{|X| > K\}]$ için kestirimdir.

Bir aileyi test etmek için algoritmayı her üye ve her düzey için çalıştırın ve üyeler üzerinden en büyük değeri alın.
:::

```go file=examples/P3/integrability/integrability.go region=uitail
s := 0.0
for _, x := range xs {
    if a := math.Abs(x); a > k {
        s += a
    }
}
return s / float64(len(xs))
```

Paket, bütün düzeyleri sıralanmış mutlak değerler üzerinde tek geçişte, en büyük değerlerin toplamlarıyla hesaplar. Bu, algoritmayla aynı sayıları verir.

::: pitfall pit:pexp-ui-simulation (Bir simülasyon ağır bir kuyruğu göremez)
$n = 1024$ olan Pareto değişkeninin ortalaması $1025$'tir, ama bu ortalamanın yarısı $2^{1024}$'ün, yani yaklaşık $10^{308}$'in üstündeki değerlerden gelir ve bu değerlerin olasılığı $2^{-1025}$'tir. Pratik büyüklükteki hiçbir örneklem böyle bir değer içermez, bu yüzden örneklem ortalaması gereğinden çok küçüktür. Ampirik kuyruk ortalaması, teorinin zaten akla yatkın kıldığı bir aile için iyi bir testtir ve bir ispat değildir. Düzgün integrallenebilirlik sonucu, aşağıdaki önermelerde olduğu gibi bir sınırdan gelir.
:::

## İki denk biçim

@eq:pexp-ui tanımı her $X_i$'nin büyük değerlerini kullanır. Denk bir biçim bunun yerine küçük olayları kullanır ve çoğu zaman kontrol etmesi daha kolaydır.

::: proposition prop:pexp-ui-forms (Düzgün integrallenebilirliğin iki biçimi)
Bir $(X_i)_{i \in I}$ ailesi, ancak ve ancak şunların ikisi de sağlanıyorsa düzgün integrallenebilirdir:

1. aile $L^1$'de sınırlıdır: $\sup_i \mathbb{E}|X_i| < \infty$;
2. aile düzgün mutlak süreklidir: her $\varepsilon > 0$ için öyle bir $\delta > 0$ vardır ki $\mathbb{P}(A) < \delta$ olması her $i$ için $\mathbb{E}\big[|X_i| \mathbf{1}_A\big] < \varepsilon$ olmasını gerektirir.
:::

::: proof
Ailenin düzgün integrallenebilir olduğunu varsayın. Her $A$ olayı, her $i$ ve her $K$ için
$$ \mathbb{E}\big[|X_i| \mathbf{1}_A\big] \le K \, \mathbb{P}(A) + \mathbb{E}\big[|X_i| \mathbf{1}\{|X_i| > K\}\big] . $$
$A = \Omega$ alıp, kuyruk ortalamalarının supremumunun en çok $1$ olduğu bir $K$ seçerseniz bu, madde 1'i verir. Madde 2 için bütün kuyruk ortalamaları $\varepsilon / 2$'nin altında kalacak şekilde $K$ seçin ve $\delta = \varepsilon / (2K)$ alın.

Tersine, 1 ve 2 sağlansın ve $C = \sup_i \mathbb{E}|X_i|$ olsun. $\varepsilon > 0$ sabitleyin ve $\delta$'yı madde 2'den alın. Markov eşitsizliğine göre $K > C / \delta$ olduğunda her $i$ için $\mathbb{P}(|X_i| > K) \le C / K < \delta$ olur. O zaman madde 2, $A = \{|X_i| > K\}$ ile her $i$ için $\varepsilon$'dan küçük bir kuyruk ortalaması verir.
:::

Madde 2 olmadan madde 1 yetmez: sivri uçlarda her $n$ için $\mathbb{E}|X_n| = 1$'dir. Bunlarda madde 2 sağlanmaz, çünkü $A = \{U < 1/n\}$ olayının olasılığı $1/n$'dir ve $\mathbb{E}[X_n \mathbf{1}_A] = 1$'dir.

## Yeter koşullar

Üç basit koşul düzgün integrallenebilirlik verir. İlk ikisi, daha küçük sivri uçların testi neden geçtiğini, sivri uçların neden geçemediğini açıklar.

::: proposition prop:pexp-bounded-lp-ui (Düzgün integrallenebilirlik için yeter koşullar)
1. İntegrallenebilir rastgele değişkenlerden oluşan sonlu bir aile düzgün integrallenebilirdir.
2. Her $i$ için $|X_i| \le Y$ ve $\mathbb{E}[Y] < \infty$ ise $(X_i)$ düzgün integrallenebilirdir.
3. Bir $p > 1$ için $\sup_i \mathbb{E}|X_i|^p < \infty$ ise $(X_i)$ düzgün integrallenebilirdir.
:::

::: proof
Tek bir integrallenebilir $Y$ için $K \to \infty$ iken $Y \mathbf{1}\{Y > K\} \to 0$ hemen hemen kesin olarak sağlanır ve bu ifade $Y$ ile baskındır, bu yüzden baskın yakınsaklıkla $\mathbb{E}[Y \mathbf{1}\{Y > K\}] \to 0$ olur. Sonlu aile üzerinden bir maksimum alarak madde 1 elde edilir. Madde 2 için $|X_i| \mathbf{1}\{|X_i| > K\} \le Y \mathbf{1}\{Y > K\}$ olduğundan her kuyruk ortalaması en çok $Y$'nin kuyruk ortalaması kadardır. Madde 3 için $\{|X_i| > K\}$ olayında $|X_i| \le |X_i|^p / K^{p - 1}$ olur, bu yüzden
$$ \mathbb{E}\big[|X_i| \mathbf{1}\{|X_i| > K\}\big] \le \frac{\sup_j \mathbb{E}|X_j|^p}{K^{p - 1}} \to 0 . $$
:::

Daha küçük sivri uçlarda $\mathbb{E}[X_n^2] = n \cdot \frac1n = 1$ olur, bu yüzden madde 3, $p = 2$ ile uygulanır ve sınır, @fig:pexp-ui içindeki hız olan $1/K$'dir. Sivri uçlar yalnızca $L^1$'de sınırlıdır ve $p = 1$ yetmez.

## de la Vallée Poussin ölçütü

Madde 3, $|x|^p$ yerine $|x|$'ten daha hızlı büyüyen bir fonksiyon koyar. Böyle her fonksiyon işe yarar ve düzgün integrallenebilir bir aile için böyle bir fonksiyon her zaman vardır. Bu, **de la Vallée Poussin ölçütü**dür (de la Vallée Poussin criterion).

::: theorem thm:pexp-vallee-poussin (de la Vallée Poussin ölçütü)
Bir $(X_i)_{i \in I}$ ailesi, ancak ve ancak $x \to \infty$ iken $G(x)/x \to \infty$ olan ve şu koşulu sağlayan bir $G : [0, \infty) \to [0, \infty)$ fonksiyonu varsa düzgün integrallenebilirdir:
$$ \sup_{i \in I} \mathbb{E}\big[G(|X_i|)\big] < \infty . $$
$G$ dışbükey ve azalmayan seçilebilir.
:::

::: proof
Koşulun yeterli olduğunu ispatlıyoruz. Dışbükey bir $G$ ile gerekliliği @exr:pexp-vallee-poussin-converse alıştırmasında istenir. $C = \sup_i \mathbb{E}[G(|X_i|)]$ olsun ve $M > 0$ sabitleyin. Her $x > K$ için $G(x) \ge M x$ olacak şekilde $K$ seçin. $\{|X_i| > K\}$ olayında $|X_i| \le G(|X_i|)/M$ olur, bu yüzden her $i$ için şu eşitsizlik geçerlidir:
$$ \mathbb{E}\big[|X_i| \mathbf{1}\{|X_i| > K\}\big] \le \frac{\mathbb{E}[G(|X_i|)]}{M} \le \frac{C}{M} $$
$M$ keyfî olduğundan kuyruk ortalamaları düzgün olarak $0$'a yakınsar.
:::

@fig:pexp-vallee-poussin içindeki resim, testi iki sivri uç ailesi için gösterir. $G(x) = x \log(1 + x)$ için $n \, \mathbf{1}\{U < 1/n\}$ sivri uçları $\mathbb{E}[G(X_n)] = \log(1 + n)$ verir ve bu sınırlı değildir. Ölçüt daha fazlasını söyler: $G(x)/x \to \infty$ olan hiçbir $G$ fonksiyonunun bu ailede sınırlı ortalamaları yoktur. Daha küçük sivri uçlar $G(x) = x^2$ ile testi geçer.

::: figure fig:pexp-vallee-poussin {fig=p3-pexp-vallee-poussin width=1.0 panels=2}
de la Vallée Poussin ölçütü. (a) $y = x$ doğrusunun üstünde, $G(x)/x \to \infty$ olan iki test fonksiyonu: $G(x) = x \log(1 + x)$ ve $G(x) = x^2$. (b) $n$'ye karşı $\mathbb{E}[G(X_n)]$ ortalamaları: $G(x) = x \log(1 + x)$ ile $n \, \mathbf{1}\{U < 1/n\}$ sivri uçları için büyüyen $\log(1 + n)$ ve $G(x) = x^2$ ile $\sqrt{n} \, \mathbf{1}\{U < 1/n\}$ daha küçük sivri uçları için $1$.
:::

Ölçüt, düzgün integrallenebilirliğin ortalama üzerindeki bir sınırdan biraz fazla, daha yüksek bir moment üzerindeki bir sınırdan biraz az olduğunu gösterir. $\sup_n \mathbb{E}[|X_n| \log(1 + |X_n|)] < \infty$ olan bir aile düzgün integrallenebilirdir ve yine de her $p > 1$ için $\sup_n \mathbb{E}|X_n|^p = \infty$ olabilir.

::: check chk:pexp-ui
1. $n \ge 2$ için $X_n = \log(n) \, \mathbf{1}\{U < 1/n\}$ ailesi düzgün integrallenebilir mi? Hangi önermeyi kullanırsınız?
2. $X_n$, ortalaması $0$ ve varyansı $\sigma_n^2 \le 4$ olan normal değişkenler olsun. $(X_n)$'nin düzgün integrallenebilir olduğunu gösterin.
3. $|X| \le 3$ olan tek bir $X$ değişkeni için @prop:pexp-ui-forms önermesinin madde 2'sindeki $\delta$'yı bulun.
:::
