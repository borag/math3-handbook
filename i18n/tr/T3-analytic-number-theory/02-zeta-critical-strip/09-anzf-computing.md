---
title: "Zetayı hesaplamak"
source: content/T3-analytic-number-theory/02-zeta-critical-strip/09-anzf-computing.md
source_hash: "b978a7b6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım $\zeta$'nın ispatlanmış bir hatayla ve az işle nasıl hesaplanacağını söyler ve ilk on sıfırı bulur.

## N ve K'nın seçimi

::: algorithm alg:anzf-euler-maclaurin (Hatası için bir sınırla zeta)
**Girdi:** karmaşık bir $s \neq 1$ ve $\sigma > -2K - 1$ olan $N \ge 1$, $K \ge 0$ tam sayıları.

1. $n = 1, \dots, N - 1$ için $n^{-s}$ ekleyin.
2. $\frac{N^{1 - s}}{s - 1}$ ve $\frac12 N^{-s}$ ekleyin.
3. $c_1 = \frac{s}{2} N^{-s - 1}$ olsun. $k = 1, \dots, K$ için $B_{2k} c_k$ ekleyin ve $c_{k + 1} = \frac{(s + 2k - 1)(s + 2k)}{(2k + 1)(2k + 2) N^2} \, c_k$ olsun.
4. $E = \frac{|s + 2K + 1|}{\sigma + 2K + 1} \, |B_{2K + 2} \, c_{K + 1}|$ olsun.

**Çıktı:** toplam ve, @thm:anzf-zeta-em gereğince, hatası için $E$ sınırı.
:::

Programda `Power(n, s)`, $n^{-s}$'dir.

```go file=examples/T3/zeta/zeta.go region=em
x := float64(N)
for n := 1; n < N; n++ {
    value += Power(float64(n), s)
}
p := Power(x, s)
value += p*complex(x, 0)/(s-1) + p/2
c := p * s / complex(2*x, 0) // the term of index k without its Bernoulli number, here for k = 1
for k := 1; k <= K; k++ {
    value += complex(Bernoulli(2*k), 0) * c
    a := s + complex(float64(2*k-1), 0)
    c *= a * (a + 1) / complex(x*x*float64((2*k+1)*(2*k+2)), 0)
}
m := float64(2*K + 1)
next := math.Abs(Bernoulli(2*K+2)) * cmplx.Abs(c)
bound = next * cmplx.Abs(s+complex(m, 0)) / (real(s) + m)
return value, bound
```

Maliyet yaklaşık $N + K$ adımdır. Tablo, $\frac12 + 100i$'deki sınırın en çok $10^{-10}$ olduğu en küçük $N$'yi gösterir.

| $K$ | $1$ | $2$ | $3$ | $5$ | $10$ | $15$ | $20$ | $30$ |
|---|---|---|---|---|---|---|---|---|
| en küçük $N$ | $14831$ | $1125$ | $347$ | $115$ | $45$ | $33$ | $28$ | $24$ |

Birkaç $T_k$ teriminden sonra kazanç küçüktür, çünkü $N$, yaklaşık $\frac{|t|}{2\pi} = 16$'nın altına inemez. İyi bir kural, $K$'yı $10$ ile $20$ arasında, $N$'yi de $\frac{|t|}{2}$'den biraz büyük almaktır. $N$ terimin her birinde ayrıca, olağan aritmetikte yaklaşık $10^{-16}$ olan ve sınırın hesaba katmadığı bir yuvarlama hatası vardır. $\sigma < 0$ için terimler büyüktür ve $1 - s$'deki bir değerle @eq:anzf-factor daha iyidir.

## İlk sıfırlar

$Z$ fonksiyonu gerçek ve süreklidir ve $|Z(t)| = |\zeta(\frac12 + it)|$'dir. Demek ki $Z$'nin her işaret değişimi, $\zeta$'nın kritik doğru üzerindeki bir sıfırıdır (@fig:anzf-hardy-z).

::: figure fig:anzf-hardy-z {fig=t3-anzf-hardy-z width=0.95}
$0 \le t \le 50$ için $Z(t)$ Hardy fonksiyonu; $Z(0) = \zeta(\frac12) = -1.46$'dır. On nokta onun sıfırlarıdır ve bunların her biri bir işaret değişimidir.
:::

::: algorithm alg:anzf-sign-changes (Kritik doğru üzerindeki sıfırlar)
**Girdi:** $0 \le a < b$ sayıları ve bir $h > 0$ adımı.

1. $Z(t) = e^{i\vartheta(t)} \zeta(\frac12 + it)$'yi $a, a + h, a + 2h, \dots, b$ noktalarında hesaplayın. $\zeta$'yı @alg:anzf-euler-maclaurin algoritmasından, $\vartheta$'yı @thm:anzf-stirling teoreminden alın.
2. $Z$'nin işaretinin değiştiği her adım için aralığı ikiye bölün. Aralık yeterince kısalıncaya kadar, işaretin değiştiği yarıyı tutun.

**Çıktı:** işaret değişimi olan her aralıkta bir sıfır. Aynı aralıktaki iki sıfır kaçırılır.
:::

$[0, 50]$ üzerinde $h = 0.05$ ile algoritma on sıfır bulur:
$$ \begin{array}{ccccc} 14.134725 & 21.022040 & 25.010858 & 30.424876 & 32.935062 \\ 37.586178 & 40.918719 & 43.327073 & 48.005151 & 49.773832 \end{array} $$
Bu basamakların bir ispatı kısadır. Her sayının $5 \cdot 10^{-7}$ solundaki ve sağındaki iki noktada $Z$'nin değerleri ters işaretlidir. $N = 40$ ve $K = 10$ ile hataların sınırları bu değerlerden küçüktür ve program bunu denetler. Demek ki her sayı altı basamağa kadar doğrudur. @prop:anzf-no-low-zero gereğince $14$'ün altında başka sıfır yoktur. $50$'ye kadar olanların hepsinin bu on sıfır olduğu bir sayım gerektirir; bu, Kısım 7.3'te gelir.

## Riemann ve Siegel'in formülü

Euler-Maclaurin formülü bir değer için yaklaşık $|t|$ adıma mal olur ve bu, $t = 10^{12}$'de çok fazladır. Yaklaşık $\sqrt{t}$ adımlı bir formül vardır. $t > 0$, $m = \lfloor \sqrt{t/2\pi} \rfloor$ ve $p = \sqrt{t/2\pi} - m$ olsun. O zaman
$$ Z(t) = 2 \sum_{n \le m} \frac{\cos(\vartheta(t) - t \log n)}{\sqrt n} + (-1)^{m - 1} \Big( \frac{t}{2\pi} \Big)^{-1/4} \, \frac{\cos\big( 2\pi (p^2 - p - \frac1{16}) \big)}{\cos 2\pi p} + O(t^{-3/4}) . $$ {#eq:anzf-riemann-siegel}
Bunu ispatsız ifade ediyoruz [@titchmarsh1986, Bölüm 4], [@edwards1974, Bölüm 7]. Siegel onu Riemann'ın kâğıtlarında buldu ve 1932'de yayımladı [@siegel1932]. Tablo, toplamı ve düzeltmeli toplamı gerçek değerle karşılaştırır.

| $t$ | terimler | toplam | düzeltmeyle | $Z(t)$ |
|---|---|---|---|---|
| $100$ | $3$ | $2.23945$ | $2.68941$ | $2.69270$ |
| $3000$ | $21$ | $3.42545$ | $3.55975$ | $3.55969$ |

$t = 100$'de üç kosinüs $Z$'yi $0.004$'ten küçük bir hatayla verir; ilk yöntem aynı hata için yaklaşık $20$ terim gerektirir. $t = 10^{12}$'de toplamın $398942$ terimi vardır. Sıfırların büyük hesapları bu formülü kullanır. Sabiti verilmemiş bir $O(t^{-3/4})$ hatası hiçbir basamağı ispatlamaz, dolayısıyla küçük yükseklikte ilk yöntem daha iyidir.

::: check chk:anzf-computing
1. $\zeta(\frac12 + 2000i)$'yi on basamakla istiyorsunuz. Önce hangi $N$ ve $K$'yı denersiniz?
2. Program bir aralıkta $Z$'nin hiçbir işaret değişimini bulmuyor. Bu, $\zeta$'nın orada sıfırı olmadığını ispatlar mı?
3. $t = 1000$'de @eq:anzf-riemann-siegel formülündeki toplamın kaç terimi vardır?
:::
