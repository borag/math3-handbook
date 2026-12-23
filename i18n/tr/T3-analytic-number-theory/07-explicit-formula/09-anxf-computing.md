---
title: "Sıfırlarla hesaplama"
source: content/T3-analytic-number-theory/07-explicit-formula/09-anxf-computing.md
source_hash: "cd132ebe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@alg:anzf-sign-changes algoritmasındaki $Z(t)$ işaret değişimleri, kritik doğru üzerindeki sıfırların bir listesini verir. Liste eksiksiz midir? Birbirine yakın bir sıfır çifti ya da doğrunun dışındaki bir sıfır gözden kaçardı. Soruyu $N(T)$ sayımı yanıtlar.

::: algorithm alg:anxf-zero-count (Bir yüksekliğe kadar sıfırları saymak)
**Girdi:** bir sıfırın yüksekliği olmayan bir $T \ge 14$ sayısı.

1. $M = 5 \sqrt T \log T$, $\sigma = 2$, $v = \zeta(2 + iT)$ olsun ve $\alpha \in (-\frac\pi2, \frac\pi2)$, $v$'nin argümanı olsun.
2. $\sigma > \frac12$ olduğu sürece:
   | $\sigma$ yerine $\sigma - \frac{|v|}{2M}$ koyun; bu $\frac12$'den küçükse $\frac12$ koyun.
   | $w = \zeta(\sigma + iT)$ olsun. $\alpha$'ya $\frac wv$'nin argümanını ekleyin ve $v = w$ olsun.
3. $n = 1 + \frac{\vartheta(T) + \alpha}{\pi}$'yi hesaplayın.

**Çıktı:** $N(T)$, yani $n$'ye en yakın tam sayı.
:::

$\frac12 \le \sigma \le 2$ ve $t \ge 14$ için şu geçerlidir:
$$ |\zeta'(\sigma + it)| \le 5 \sqrt t \log t . $$ {#eq:anxf-slope}
@thm:anzf-zeta-em formülünün, $K = 0$ ve $N = \lceil t \rceil$ ile, türevini alın. Toplam en çok $2 \sqrt N \log N$ verir. Kalan en çok $(t + 2)(\log N + 2) N^{-1/2}$ verir ve öteki terimler küçüktür. Demek ki $\zeta$ bir adımda en çok $\frac{|v|}{2}$ kadar değişir, $\frac wv$'nin gerçek kısmı pozitiftir ve argümanı değişimin tam kendisidir. Örnek noktalarının arasında hiçbir şey gizlenemez.

```go file=examples/T3/explicit/zeros.go region=argument
sigma, v := 2.0, zeta.Zeta(complex(2, T))
angle := cmplx.Phase(v) // on the line σ = 2 the real part of ζ is positive
for M := SlopeBound(T); sigma > 0.5; steps++ {
    if steps == 1e6 {
        return 0, steps, ErrSmall
    }
    sigma = math.Max(sigma-cmplx.Abs(v)/(2*M), 0.5)
    w := zeta.Zeta(complex(sigma, T))
    angle += cmplx.Phase(w / v) // |w - v| <= |v|/2, so this is the change of the argument
    v = w
}
return angle / math.Pi, steps, nil
```

$T = 1000$ için program $3493$ adıma gerek duyar ve $N(1000) = 649$ bulur. $n$ sayısı en çok $10^{-9}$ hatayla bir tam sayıdır. İşaret değişimi araması $649$ sıfır bulur. Demek ki $0 < \gamma_\rho \le 1000$ olan bütün sıfırlar basittir ve kritik doğru üzerindedir. Aynı yolla, Bölüm 2'deki, $50$'ye kadar olan on sıfır da hepsidir. Bu, yuvarlama dışında bir ispattır: program kayan noktalı sayılarının hatalarını sınırlamaz.

## Bir sıfır listesinden asallar

::: algorithm alg:anxf-psi-from-zeros (Bir sıfır listesinden ψ)
**Girdi:** bir $x > 1$ sayısı ve ilk $\frac12 + i\gamma_j$ sıfırlarının $\gamma_1, \dots, \gamma_n$ yükseklikleri.

1. $S = x - \log 2\pi - \frac12 \log(1 - x^{-2})$ olsun.
2. $j = 1, \dots, n$ için $\rho = \frac12 + i\gamma_j$ olsun ve $S$'den $2 \operatorname{Re} \frac{x^\rho}{\rho}$'yu çıkarın.

**Çıktı:** $S$, @thm:anxf-explicit gereğince $\psi_0(x)$'e bir yaklaşım.
:::

```go file=examples/T3/explicit/psi.go region=psi
sum := x - math.Log(2*math.Pi) - math.Log(1-1/(x*x))/2
for _, g := range gammas {
    sum -= Wave(x, g)
}
return sum
```

@ex:anxf-table örneğindeki tablo bu programdan gelir. Hata teriminin açıkça verilmiş bir sabiti yoktur, dolayısıyla program $\psi$ üzerine hiçbir şey ispatlamaz. Pürüzsüz bir ağırlıkla bir ispat elde ederiz. $\psi(x e^u)$'nun, her $u_j$ $[-\delta, \delta]$'yı dolaşmak üzere, $u = u_1 + \dots + u_m$ üzerinden ortalamasını alın. @eq:anxf-truncated içindeki hatalar burada sınırlıdır, dolayısıyla @eq:anxf-explicit formülünün ortalamasını terim terim alabiliriz. Bu, $\rho$'nun terimini $\big( \frac{\sinh \delta\rho}{\delta\rho} \big)^m$ ile çarpar. Bunun modülü en çok $\big( \frac{\cosh \delta}{\delta |\gamma_\rho|} \big)^m$'dir, dolayısıyla $T$ yüksekliğinin yukarısındaki sıfırlar en çok şunu ekler:
$$ x \, \Big( \frac{\cosh \delta}{\delta T} \Big)^m \, T \sum_{|\gamma_\rho| > T} \frac{1}{\gamma_\rho^2} . $$ {#eq:anxf-smooth-tail}
Son toplam, $T$'nin yukarısındaki sıfırlar olmadan bilinir (@exr:anxf-square-sum). $1000$'e kadar olan bütün sıfırlarla $0.0020$'den küçüktür.

$x e^{-m\delta}$ ile $x e^{m\delta}$ arasında asal kuvveti yoksa ortalama $\psi(x)$'in kendisidir. Örneğin $19$ ile $23$ arasında yoktur. $m = 6$, $x = \sqrt{19 \cdot 23} = 20.905$ ve $649$ çiftle program $\psi(x) = 19.26566$ bulur ve sınır $2.5 \cdot 10^{-6}$'dır. $199$ ile $211$ arasında en iyi seçim olan $m = 11$, $0.0084$ verir. Ama $997$ ile $1009$ arasında en iyi seçim olan $m = 2$ yalnızca $217$ verir: boşluk, $1000$'e kadar olan sıfırlar için fazla kısadır. $x$ yakınında tek tek asalları görmek için, $x$'in biraz üstündeki bir yüksekliğe kadar sıfırlar gerekir.

Aynı fikir $\pi(x)$'i hesaplar. Lagarias ve Odlyzko; pürüzsüz bir ağırlığın, $\zeta$'nın $\sqrt x$'e yakın bir yüksekliğe kadar olan sıfırlarının ya da değerlerinin ve $x$ çevresindeki kısa bir aralıkta bir eleğin yettiğini gösterdi [@lagariasodlyzko1987]. Süre yaklaşık $x^{1/2}$'dir, oysa eleklere ve kombinatoriğe dayanan en iyi yöntemler yaklaşık $x^{2/3}$ ister. Platt $\pi(10^{24})$'ü bu yolla, hiçbir hipotez olmadan hesapladı [@platt2015].

::: check chk:anxf-computing
1. @alg:anxf-zero-count içindeki adım neden $|\zeta(\sigma + iT)|$'ye bağlı olmalıdır?
2. İşaret değişimi araması $T = 100$'e kadar $27$ sıfır buluyor. Bundan ne sonuç çıkarırsınız?
3. @alg:anxf-psi-from-zeros neden $\psi(x)$'in bir değerini ispatlamaz?
:::
