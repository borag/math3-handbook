---
title: Toplamlar ve çarpımlar
source: content/C1-numerical-analysis/01-floating-point/03-flp-sums.md
source_hash: "70906d1a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çift duyarlıkta soldan sağa doğru önce $1$'i, sonra $u = 2^{-53}$ sayısının bin kopyasını toplayın. Her $1 + u$ kısmi toplamı iki komşusuna eşit uzaklıktadır ve $1$'e gider, bu yüzden her terim kaybolur ve hesaplanan toplam $1$ olur. Öbür sırada küçük terimlerin $1000u$ toplamı kesindir ve son toplama $1.000000000000111$ verir. Bu, $1 + 1000u$ sayısına en yakın çift duyarlıklı sayıdır. Sıra önemlidir ve bu kısım ne kadar önemli olduğunu bulur.

## Özyinelemeli toplama

Sıradan döngü, terimleri tek tek bir ara toplama ekler. Buna özyinelemeli toplama denir.

```go file=examples/C1/floating/floating.go region=sum-recursive
s := 0.0
for _, xi := range x {
    s += xi // one rounding error at each step
}
return s
```

$s_k = x_1 + \dots + x_k$ kesin kısmi toplamlar, $\hat{s}_k$ hesaplanan kısmi toplamlar olsun ve $\hat{s}_1 = x_1$ alalım. @eq:flp-model gereğince her adım şöyledir:
$$ \hat{s}_k = (\hat{s}_{k - 1} + x_k)(1 + \delta_k) , \qquad \lvert \delta_k \rvert \le u , \quad k = 2, \dots, n . $$ {#eq:flp-sum-step}

::: theorem thm:flp-recursive-sum (Özyinelemeli toplamanın hatası)
$x_1, \dots, x_n$, $F$ kümesinin sayıları olsun, $nu < 1$ olsun ve $\hat{s}$, bu sayıların standart model altında soldan sağa hesaplanan toplamı olsun. O zaman
$$ \hat{s} = \sum_{i = 1}^{n} x_i (1 + \theta_i) , \qquad \lvert \theta_1 \rvert \le \gamma_{n - 1} , \quad \lvert \theta_i \rvert \le \gamma_{n - i + 1} \ (i \ge 2) , $$ {#eq:flp-sum-backward}
ve dolayısıyla
$$ \lvert \hat{s} - s \rvert \le \gamma_{n - 1} \sum_{i = 1}^{n} \lvert x_i \rvert . $$ {#eq:flp-sum-forward}
:::

::: proof
@eq:flp-sum-step bağıntısını açın. $x_1$ terimi $\hat{s}_1$ aşamasında girer ve $k = 2, \dots, n$ adımlarının her birinde $1 + \delta_k$ ile çarpılır, yani $n - 1$ çarpanla. $i \ge 2$ olan $x_i$ terimi $i$. adımda girer ve $k = i, \dots, n$ için $1 + \delta_k$ ile çarpılır, yani $n - i + 1$ çarpanla. Böylece
$$ \hat{s} = x_1 \prod_{k = 2}^{n} (1 + \delta_k) + \sum_{i = 2}^{n} x_i \prod_{k = i}^{n} (1 + \delta_k) . $$
@lem:nla-gamma gereğince bu türden $m$ çarpanın çarpımı, $\lvert \theta \rvert \le \gamma_m$ olmak üzere $1 + \theta$ biçimindedir. Bu da @eq:flp-sum-backward bağıntısını verir. Sonra $\hat{s} - s = \sum_i x_i \theta_i$ olur ve $\gamma_m$, $m$ ile arttığı için her $\lvert \theta_i \rvert \le \gamma_{n - 1}$ sağlanır. Üçgen eşitsizliği @eq:flp-sum-forward bağıntısını verir.
:::

::: lean thm:flp-recursive-sum
:::

Demek ki hesaplanan toplam, terimlerin en çok $\gamma_{n - 1} \approx (n - 1) u$ kadar bağıl miktarlarla değiştirilmesiyle elde edilen kesin toplamdır. Bu, @sec:flp-stability kısmının diliyle küçük bir geri hatadır. @eq:flp-sum-forward sınırı $\lvert s \rvert$'ye değil, $\sum \lvert x_i \rvert$'ye göre bağıldır. Terimler tek işaretliyse ikisi eşittir. Terimler birbirini götürürse bağıl hata büyük olabilir.

Modelin ikinci biçimi olan $\hat{s}_k (1 + \eta_k) = \hat{s}_{k - 1} + x_k$, sıranın etkisini gösterir. $\hat{s}_k = \hat{s}_{k - 1} + x_k - \eta_k \hat{s}_k$ bağıntısını $k = 2, \dots, n$ üzerinden toplayın:
$$ \lvert \hat{s} - s \rvert = \Bigl\lvert \sum_{k = 2}^{n} \eta_k \hat{s}_k \Bigr\rvert \le u \sum_{k = 2}^{n} \lvert \hat{s}_k \rvert . $$ {#eq:flp-sum-partial}
Küçük kısmi toplamlar küçük hata verir, bu yüzden tek işaretli terimleri büyüklüğe göre artan sırayla toplamak en iyisidir.

## İkişerli toplama

Özyinelemeli toplamada ilk terimler yaklaşık $n$ yuvarlamadan geçer. İkişerli toplama, terimleri çiftler hâlinde, sonra çiftlerin toplamlarını yine çiftler hâlinde toplar, tıpkı bir turnuvanın turları gibi.

::: proposition prop:flp-pairwise (İkişerli toplamanın hatası) {lean="none: the proof is long: an induction on the two halves of the sum in the standard model of this library"}
$n \le 2^{r}$ olsun ve $\hat{s}$, terimleri iki yarıya bölerek, her yarıyı aynı biçimde toplayarak ve iki sonucu toplayarak hesaplanan $x_1, \dots, x_n$ toplamı olsun. $ru < 1$ ise
$$ \hat{s} = \sum_{i = 1}^{n} x_i (1 + \theta_i) , \quad \lvert \theta_i \rvert \le \gamma_r , \qquad \lvert \hat{s} - s \rvert \le \gamma_{r} \sum_{i = 1}^{n} \lvert x_i \rvert . $$ {#eq:flp-pairwise}
:::

::: proof
$r$ üzerinden tümevarımla, her $x_i$ en çok $r$ tane $1 + \delta$ çarpanıyla çarpılmış olarak $\hat{s}$'ye ulaşır. $r = 0$ için yuvarlama yoktur. $r \ge 1$ için her yarıda en çok $2^{r - 1}$ terim vardır, bu yüzden terimleri en çok $r - 1$ çarpan taşır ve son toplama bir çarpan daha ekler. Sonra @lem:nla-gamma ve üçgen eşitsizliği @eq:flp-pairwise bağıntısını verir.
:::

Böylece ikişerli toplama, aynı $n - 1$ toplama için $\gamma_{n - 1}$ yerine $\gamma_{\lceil \log_2 n \rceil}$ koyar. Go fonksiyonu, çağrıları azaltmak için en çok 8 terimli blokları soldan sağa toplar. O zaman her terim, bloğunda en çok 7 yuvarlamadan ve bloğun üstünde $\lceil \log_2 n \rceil - 3$ yuvarlamadan geçer, bu yüzden sınır $\gamma_{\lceil \log_2 n \rceil + 4}$ olur.

```go file=examples/C1/floating/floating.go region=sum-pairwise
if len(x) <= 8 { // a short block: add from left to right
    s := 0.0
    for _, xi := range x {
        s += xi
    }
    return s
}
m := len(x) / 2
return SumPairwise(x[:m]) + SumPairwise(x[m:])
```

## Telafili toplama

Bir toplamanın yuvarlama hatası kesin olarak hesaplanabilir. W. Kahan'ın bir algoritması bunu kullanır [@kahan1965].

::: lemma lem:flp-two-sum (Bir toplamın hatası sistemin içindedir) {lean="none: this library has no rounding to nearest in a binary system yet, and the standard model alone does not give the statement"}
$a$ ve $b$, $\beta = 2$ olan bir $F$ sisteminin sayıları olsun ve $\operatorname{fl}(a + b)$ taşmasın. O zaman $e = a + b - \operatorname{fl}(a + b)$ hatası $F$ içindedir ve $\lvert e \rvert \le \min(\lvert a \rvert, \lvert b \rvert)$ olur.
:::

::: proof
$s = \operatorname{fl}(a + b)$ olsun. $a$, $F$ içinde olduğu için $\lvert e \rvert \le \lvert a + b - a \rvert = \lvert b \rvert$ ve aynı şekilde $\lvert e \rvert \le \lvert a \rvert$ olur. $0 < \lvert b \rvert \le \lvert a \rvert$ olsun ve $k$, $b$'nin üssü olsun. O zaman $a$, $b$ ve $s$, $2^{k - p + 1}$'in tam sayı katlarıdır, çünkü boşluk üsle yalnızca büyür. $e$ de böyledir. $\lvert e \rvert \le \lvert b \rvert < 2^{k + 1}$ ile birlikte bu, $\lvert m \rvert < 2^{p}$ olmak üzere $e = m 2^{k - p + 1}$ verir, yani $e$, $F$ içindedir.
:::

Kahan yöntemi, toplamın son yuvarlamada kaybolan kısmı olan bir $c$ düzeltmesi tutar ve onu bir sonraki terimden çıkarır. Buna **telafili toplama** (compensated summation) denir, Kahan toplaması da denir.

::: algorithm alg:flp-kahan (Telafili toplama)
1. $s \leftarrow 0$, $c \leftarrow 0$
2. $i = 1, \dots, n$ için
3. | $y \leftarrow x_i - c$
4. | $t \leftarrow s + y$
5. | $c \leftarrow (t - s) - y$
6. | $s \leftarrow t$
7. $s$ değerini döndürün
:::

Kesin aritmetikte $c = 0$ olur. Kayan nokta aritmetiğinde $t - s$, $y$'nin toplama giren kısmıdır ve $(t - s) - y$, kaybolan kısmın eksilisidir.

```go file=examples/C1/floating/floating.go region=sum-kahan
s, c := 0.0, 0.0 // the sum and the correction
for _, xi := range x {
    y := xi - c     // the term with the lost part of the last step
    t := s + y      // the new sum, rounded
    c = (t - s) - y // what the rounding added; minus the lost part
    s = t
}
return s
```

T. Dekker'in bir sonucuna göre [@knuth1997, Kısım 4.2.2; @muller2018, Bölüm 4], $\lvert s \rvert \ge \lvert y \rvert$ ise 4. ve 5. satırlar kesin olarak $c = t - (s + y)$ verir. Bu, 4. satırın hatasıdır ve @lem:flp-two-sum gereğince $F$ içindedir.

::: theorem thm:flp-kahan (Telafili toplamanın hatası) {lean="none: this library has no rounding to nearest in a binary system yet, and the proof of the bound is long"}
$\hat{s}$, en yakına yuvarlamalı ikili aritmetikte @alg:flp-kahan ile hesaplanan $x_1, \dots, x_n$ toplamı olsun. O zaman
$$ \lvert \hat{s} - s \rvert \le \bigl( 2u + O(nu^2) \bigr) \sum_{i = 1}^{n} \lvert x_i \rvert . $$ {#eq:flp-kahan}
:::

Tam ispat uzun bir durum incelemesidir [@goldberg1991, Teorem 8; @higham2002, Kısım 4.3]. Biz, 5. satırın kesin olduğu ana durumda birinci mertebeden terimi ispatlıyoruz.

::: proof
$s_i$, $c_i$, $y_i$ ve $t_i = s_i$, $i$. adımdan sonraki değerler olsun, $s_0 = c_0 = 0$ alalım ve 5. satırın kesin olduğunu varsayalım, yani $c_i = t_i - s_{i - 1} - y_i$. 3. satır, $\lvert \eta_i \rvert \le u$ olmak üzere $y_i = (x_i - c_{i - 1})(1 + \eta_i)$ verir. $S_i = s_i - c_i$ koyun. O zaman
$$ S_i = s_{i - 1} + y_i = S_{i - 1} + c_{i - 1} + (x_i - c_{i - 1})(1 + \eta_i) = S_{i - 1} + x_i + \eta_i (x_i - c_{i - 1}) . $$
$S_0 = 0$ ile $i$ üzerinden toplayın: $S_n = s + \sum_i \eta_i (x_i - c_{i - 1})$. Cevap $\hat{s} = s_n = S_n + c_n$ olduğundan
$$ \lvert \hat{s} - s \rvert \le \lvert c_n \rvert + u \sum_{i = 1}^{n} \lvert x_i \rvert + u \sum_{i = 1}^{n} \lvert c_{i - 1} \rvert . $$
Her $c_i$, 4. satırın bir yuvarlama hatasıdır, bu yüzden $\lvert c_i \rvert \le u \lvert s_i \rvert \le u (1 + O(nu)) \sum_k \lvert x_k \rvert$ olur. Bu da @eq:flp-kahan bağıntısını verir.
:::

$2u$ sabiti, $nu$ küçük olduğu sürece $n$'ye bağlı değildir. Bedeli, her terim için bir işlem yerine dört işlemdir. Başlangıçtaki terimler üzerinde Go örneği özyinelemeli, ikişerli ve telafili toplamları yazdırır:

```text
1 1.0000000000001106 1.000000000000111
```

@fig:flp-summation üç yöntemi tek duyarlıkta rastgele terimler üzerinde karşılaştırır.

::: figure fig:flp-summation {fig=c1-flp-summation width=0.9}
Tek duyarlıkta, $u = 2^{-24}$ ile, $[0, 1]$ aralığından alınan $n$ rastgele terimin toplamının bağıl hatası, eksenler 10'un kuvvetleriyle ölçeklenmiş. Özyinelemeli toplama (noktalar) yaklaşık $\sqrt{n} \, u$ gibi büyür ve $(n - 1) u$ sınırının (üstteki kesikli çizgi) çok altında kalır. İkişerli toplama $u$ civarında kalır. Telafili toplama her $n$ için $u$ değerinde ya da altındadır (alttaki kesikli çizgi).
:::

Sınır, her yuvarlama hatasının en büyük büyüklükte ve aynı işaretli olduğunu varsayar. Rastgele hatalar kısmen birbirini götürür, bu yüzden toplamları $\sqrt{n} \, u$ gibi büyür [@higham2002, Kısım 2.8]. Bu bir teorem değil, pratik bir kuraldır.

## Çarpımlar ve bölmeler

Herhangi bir sırayla $n$ sayının çarpımı, $\lvert \theta \rvert \le \gamma_{n - 1}$ olmak üzere $x_1 \cdots x_n (1 + \theta)$ biçimindedir, çünkü her çarpma ya da bölme bir $1 + \delta$ çarpanı ekler (@exr:flp-product). Böylece çarpma ve bölme zincirleri küçük bir bağıl hata korur. Yalnızca farklı işaretli sayıların toplamları bunu kaybedebilir. Bu, sonraki kısmın konusudur.

::: pitfall pit:flp-reassociate
Bir derleyicinin kayan noktalı toplamın sırasını değiştirmesine izin vermeyin. Kesin aritmetikte @alg:flp-kahan içinde $(t - s) - y = 0$ olur ve bunu kullanan bir derleyici düzeltmeyi kaldırır. Go toplamaların sırasını hiç değiştirmez ama bazı C derleyicileri hızlı aritmetik seçenekleriyle değiştirir.
:::

::: check chk:flp-sums
1. Çift duyarlıkta $n = 10^{6}$ için @eq:flp-sum-forward sınırını bulun.
2. $1, 2^{-60}, 2^{-60}, \ldots$ terimleri hangi sırayla toplanmalıdır ve neden?
3. @alg:flp-kahan algoritmasını çift duyarlıkta $1, u, u$ üzerinde elle çalıştırın. Her adımdan sonra $c$ ve $s$ nedir?
:::
