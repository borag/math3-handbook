---
title: "İkili simetrik kanal"
source: content/D5-coding-theory/01-codes-channel/04-chan-channel.md
source_hash: "cfde24f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdiye kadar bir hasım en çok $t$ biti çevirdi. Gerçek gürültü rastgeledir: her bit, ötekilerden bağımsız olarak, küçük bir olasılıkla çevrilir ve bir kodun ne sıklıkta başarısız olduğunu sorarız.

::: definition def:chan-bsc (İkili simetrik kanal ve ikili silinti kanalı)
$0 \le p \le 1$ olsun. Çapraz geçiş olasılığı $p$ olan **ikili simetrik kanal** (binary symmetric channel), bir $x \in \{0, 1\}^n$ kelimesini alır ve $y = x + z$'yi döndürür. $z \in \mathbb{F}_2^n$ gürültüsü, 1'in ağırlığının $p$, 0'ın ağırlığının $1 - p$ olduğu $\{0, 1\}$ uzayının $n$ kopyasının çarpımından (@def:dp-product-space) çekilir. Silinti olasılığı $p$ olan **ikili silinti kanalı** (binary erasure channel), $x$'in her bitini, ötekilerden bağımsız olarak, $p$ olasılıkla $?$ ile değiştirir.
:::

::: lean def:chan-bsc
:::

Demek ki gürültü bir [[finite-probability-space|sonlu olasılık uzayında]] yaşar ve $z_i = 1$ olan bir konum bir hatadır. Sabit bir $x$ kelimesi için kanal $y$'yi şu olasılıkla döndürür:
$$ \mathbb{P}(y \mid x) = p^{d(x, y)} (1 - p)^{n - d(x, y)} , $$ {#eq:chan-bsc-law}
çünkü ancak ve ancak $z = x + y$ ise $y = x + z$ olur ve bu $z$, ağırlığı $d(x, y)$ olan bir vektördür. @fig:chan-channels iki kanalı da bir bit için çizer.

::: figure fig:chan-channels {fig=d5-chan-channels width=1}
Bir bit üzerinde iki kanal. Solda: ikili simetrik kanal biti $p$ olasılıkla çevirir. Sağda: ikili silinti kanalı biti $p$ olasılıkla $?$ ile değiştirir.
:::

::: algorithm alg:chan-bsc (İkili simetrik kanal)
1. $i = 1, 2, \dots, n$ için
2. | $[0, 1)$ içinde düzgün dağılımlı bir $u$ çekin
3. | $u < p$ ise $y_i \leftarrow 1 - x_i$, değilse $y_i \leftarrow x_i$ olsun
4. $y$'yi döndürün
:::

```go file=examples/D5/channel/channel.go region=bsc
y := make([]int, len(x))
for i, b := range x {
    y[i] = b
    if rng.Float64() < p {
        y[i] = 1 - b
    }
}
return y
```

## En olası kod kelimesi

En çok olabilirlikle çözme, $\mathbb{P}(y \mid c)$'nin olabildiğince büyük olduğu bir $c$ kod kelimesi seçer. Bütün iletiler eşit olasılıklı olduğunda bu, $y$ verildiğinde en olası olan kod kelimesidir.

::: proposition prop:chan-ml-nearest (En çok olabilirlik en yakın kod kelimesidir)
$0 < p < 1/2$ olan ikili simetrik kanalda bir kod kelimesi, ancak ve ancak $d(y, c)$'yi en küçük yapıyorsa $\mathbb{P}(y \mid c)$'yi en büyük yapar. Demek ki en çok olabilirlikle çözme, en yakın kod kelimesine çözmedir.
:::

::: proof
@eq:chan-bsc-law gereğince, $\lambda = p/(1 - p)$ olmak üzere $\mathbb{P}(y \mid c) = (1 - p)^n \lambda^{d(y, c)}$ olur. $0 < p < 1/2$ olduğu için $0 < \lambda < 1$'dir, dolayısıyla $d(y, c)$ büyüdükçe olasılık kesin olarak azalır.
:::

::: lean prop:chan-ml-nearest
:::

$p = 0$ için kanal gönderilen kod kelimesini döndürür ve bu, $y$'ye uzaklığı 0 olan tek kod kelimesidir. $p > 1/2$ için alıcı önce her biti çevirmelidir; $p = 1/2$ için çıktı hiçbir şey söylemez. Bu yüzden $p < 1/2$ olduğunu varsayarız.

## Bir kod ne sıklıkta başarısız olur?

$\operatorname{wt}(z)$ hata sayısının dağılımı binomdur (@prop:dp-binomial): $\mathbb{P}(\operatorname{wt}(z) = i) = \binom{n}{i} p^i (1 - p)^{n - i}$; beklenen değeri $pn$, varyansı $p(1 - p) n$'dir. $t$ hatayı düzelten bir kod yalnızca $t$'den çok hata olduğunda başarısız olur.

::: example ex:chan-fail-small (Tekrar kodu ve Hamming kodu)
Uzunluğu 3 olan tekrar kodu, ancak ve ancak 2 ya da 3 bit çevrilirse başarısız olur; bunun olasılığı $3p^2(1 - p) + p^3$'tür ve bu $p = 0.1$ için $0.028$'dir. Hamming kodu, ancak ve ancak 2 ya da daha çok bit çevrilirse başarısız olur. O zaman çözücü, $y$'ye uzaklığı en çok 1 olan kod kelimesini döndürür; yuvarlar bütün kelimeleri doldurduğu için (@ex:chan-no-six) böyle bir kod kelimesi vardır ve o, $c$ değildir. Demek ki Hamming kodu $1 - (1 - p)^7 - 7p(1 - p)^6$ olasılıkla başarısız olur ve bu $p = 0.01$ için $0.00203$'tür. Kod kullanılmazsa 4 bit $1 - 0.99^4 = 0.0394$ olasılıkla başarısız olur.
:::

`Simulate` fonksiyonu, 4 bitlik $10^5$ rastgele veri kelimesini $p = 0.05$ olan kanaldan gönderir (tohum 1). Tekrar düzeni (12 bit) 2799 kez başarısız oldu; öngörü $10^5 (1 - (1 - 3p^2 + 2p^3)^4) = 2868.6 \pm 52.8$ idi. Hamming düzeni (7 bit) 4399 kez başarısız oldu; öngörü $4438.1 \pm 65.1$ idi.

Daha uzun tekrar kodları daha seyrek başarısız olur (@fig:chan-repetition).

::: proposition prop:chan-repetition (Tekrar, başarısızlığı 0'a götürür) {lean="none: the bound for the binomial tail and its limit are not in the module; the proof is long"}
$0 < p < 1/2$ ve $n = 2m + 1$ olsun. Uzunluğu $n$ olan tekrar kodu, çoğunluk oyuyla şu olasılıkla başarısız olur:
$$ P_n = \sum_{i=m+1}^{n} \binom{n}{i} p^i (1 - p)^{n - i} \le p \, \bigl(4p(1 - p)\bigr)^m , $$
ve $m \to \infty$ iken $P_n \to 0$ olur.
:::

::: proof
Oylama, ancak ve ancak en az $m + 1$ kopya çevrilirse yanlıştır. $i \ge m + 1$ için, $\lambda = p/(1 - p) < 1$ olmak üzere $p^i (1 - p)^{n - i} = p^{m+1} (1 - p)^m \lambda^{i - m - 1} \le p^{m+1} (1 - p)^m$ olur. $\binom{n}{i} = \binom{n}{n - i}$ olduğu için, $i \ge m + 1$ olan $\binom{n}{i}$'lerin toplamı $2^n$'nin yarısıdır. Demek ki
$$ P_n \le 2^{2m} p^{m+1} (1 - p)^m = p \, \bigl(4p(1 - p)\bigr)^m . $$
Şimdi $4p(1 - p) = 1 - (1 - 2p)^2 < 1$'dir, dolayısıyla sınır 0'a yakınsar.
:::

::: figure fig:chan-repetition {fig=d5-chan-repetition width=1}
Uzunluğu $n = 1, 3, 5, 7$ olan tekrar kodlarının $P_n$ başarısızlık olasılığı, $p$'ye göre, logaritmik ölçekte. $p = 0.1$'de değerler $0.1$, $0.028$, $0.0086$ ve $0.0027$'dir.
:::

Bunun bedeli, 0'a yakınsayan $1/n$ oranıdır. Sonraki iki kısım, sabit bir $R > 0$ oranına sahip kodların da başarısızlığı 0'a götürebileceğini gösterir.

::: check chk:chan-channel
1. $p = 0.2$ olan ikili simetrik kanalda, $x = 00000$ ve $y = 01001$ için $\mathbb{P}(y \mid x)$'i hesaplayın.
2. Uzunluğu 5 olan tekrar kodu $10110$ alıyor. En çok olabilirlikle çözme $p = 0.1$ olduğunda hangi biti, $p = 0.9$ olduğunda hangi biti döndürür?
3. Hamming kodu neden bitlerinin tam olarak ikisi her çevrildiğinde başarısız olur?
:::
