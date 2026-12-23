---
title: "Bölgeleri hesaplama"
source: content/T3-analytic-number-theory/06-zero-free-regions/09-anzr-computing.md
source_hash: "dfbdd61d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İspatlar bütün yükseklikler için ince bir şerit verir. Bir bilgisayar, yüksekliği sınırlı olan çok daha büyük bir kümeyi sıfırlardan arındırabilir.

## Bir dikdörtgende sıfır yok

@thm:argp-argument-principle gereğince, $1$'i içermeyen bir dikdörtgende $\zeta$'nın sıfırlarının sayısı, $s$ sınırı bir kez dolaşırken $\zeta(s)$'nin $0$ çevresindeki dönüş sayısıdır. Aralarında $\zeta'$ için bir sınır olmadan örnek noktalar, dönüşler hakkında hiçbir şey ispatlamaz. $K = 0$ ile @eq:anzf-zeta-em eşitliğinin türevini alın. Kalan $\sigma > -1$ için holomorftur ve $s$ merkezli, $\frac12$ yarıçaplı çember üzerinde @eq:cif-estimates onun türevini sınırlar. $\sigma \ge 0$ ve $N \ge 2$ için bu şunu verir:
$$ |\zeta'(s)| \le \sum_{n < N} \frac{\log n}{n^\sigma} + N^{1 - \sigma} \Big( \frac{\log N}{|s - 1|} + \frac{1}{|s - 1|^2} \Big) + \frac{\log N}{2N^\sigma} + \frac{(|s| + \frac12)(|s| + \frac32)}{6 (\sigma + \frac12) N^{\sigma + 1/2}} . $$ {#eq:anzr-derivative-bound}

::: algorithm alg:anzr-certificate (Bir dikdörtgende sıfır yok)
**Girdi:** $\sigma \ge 0$ ve $t \ge 1$ olan bir dikdörtgen ve $\zeta$'nın bir değerinin hatası için bir $\varepsilon$ sınırı.

1. Sınırın parçaları olarak dört kenarla başlayın.
2. Orta noktası $m$ ve yarı uzunluğu $r$ olan bir parça için $\zeta(m)$'yi ve parça üzerinde $|\zeta'|$ için @eq:anzr-derivative-bound ile bir $D$ sınırını hesaplayın.
3. $|\zeta(m)| > Dr + 3\varepsilon$ ise parçanın görüntüsü $0$'ı içermeyen bir disktedir. Açının parça boyunca değişimini ekleyin. Aksi hâlde parçayı iki yarıya bölün ve 2\. adıma gidin.

**Çıktı:** açıların toplamının $2\pi$'ye oranı. Bu, dikdörtgendeki sıfırların sayısıdır.
:::

```go file=examples/T3/regions/certificate.go region=certificate
m, r := (a+b)/2, cmplx.Abs(b-a)/2
v, eps := value(m)
size := cmplx.Abs(m) + r
D := DerivativeBound(math.Min(real(a), real(b)), size, math.Min(imag(a), imag(b)), int(size)+10)
if cmplx.Abs(v) > D*r+3*eps {
    va, _ := value(a)
    vb, _ := value(b)
    angle += cmplx.Phase(v/va) + cmplx.Phase(vb/v)
    pieces++
    return true
}
return r > 1e-9 && walk(a, m) && walk(m, b)
```

Verilen kod, $a$'dan $b$'ye giden parça için `walk(a, b)` fonksiyonudur. Sınır üzerinde sıfır yoksa algoritma durur. $0.51 \le \sigma \le 1$, $1 \le t \le 50$ dikdörtgeni için $2323$ parça kullanır ve $0$ dönüş bulur (@fig:anzr-argument). $0.4 \le \sigma \le 1$ için $2005$ parça kullanır ve $10$ dönüş bulur. Bunlar Kısım 2.9'daki on sıfırdır. $\sigma = \frac12$'ye göre simetri gereğince $0 \le \sigma \le 0.49$ dikdörtgeninde de sıfır yoktur.

$\zeta'$ ve kesme hatası için sınırlar ispatlanmıştır. Yuvarlama hataları için olan ispatlanmamıştır: program bir değer için, ispatsız olarak, $10^{-10}$'a izin verir. Aralıklarla yapılan bir hesap bu boşluğu kapatırdı.

::: figure fig:anzr-argument {fig=t3-anzr-argument width=0.7}
$0.51 \le \sigma \le 1$, $1 \le t \le 20$ dikdörtgeninin sınırının $\zeta$ altındaki görüntüsü. Dikdörtgenin sol kenarı düz çizgiyle, sağ kenarı kesikli, iki kısa kenarı noktalı çizilmiştir. Eğri $0$'daki çarpının yakınından geçer, ama onun çevresinde dönmez.
:::

## Gerçek sıfır yok

$q$ modülündeki gerçek bir $\chi$ karakteri için $S(x) = \sum_{n \le x} \chi(n)$ olsun. Kısmi toplamayla, $\sigma > 0$ ve $\chi \neq \chi_0$ için
$$ L(\sigma, \chi) = \sigma \int_1^\infty S(x) \, x^{-\sigma - 1} \, dx . $$ {#eq:anzr-l-integral}
Hiçbir $S(x)$ negatif değilse bütün $\sigma > 0$ için $L(\sigma, \chi) > 0$'dır. $\chi_{-7}$'nin toplamları $1, 2, 1, 2, 1, 0$'dır. $\chi_5$ için bunlar $1, 0, -1, 0$'dır ve test başarısız olur.

Test başarısız olursa $\frac12$'den $1$'e adım adım gideriz. @eq:anzr-l-integral eşitliğinin türevini alın ve $|1 - \sigma \log x| \le 1 + \sigma \log x$ eşitsizliğini kullanın. Bu şunu verir:
$$ |L'(\sigma, \chi)| \le \int_1^\infty |S(x)| \, (1 + \sigma \log x) \, x^{-\sigma - 1} \, dx . $$ {#eq:anzr-slope}
$\sigma$ büyüdükçe integrand azalır. Demek ki $\sigma$'daki bir sınır, daha büyük bütün değerler için geçerlidir.

::: algorithm alg:anzr-real-zeros (L'nin gerçek sıfırı yok)
**Girdi:** $q = |D|$ ile bir $D$ temel diskriminantı.

1. $S(1), \dots, S(q - 1)$'i hesaplayın. Hiçbiri negatif değilse durun: $\sigma > 0$ için $L(\sigma, \chi_D) > 0$'dır.
2. $\sigma = \frac12$ koyun.
3. @alg:anch-l-value ile $L(\sigma, \chi_D)$ için bir $v$ alt sınırını ve @eq:anzr-slope eşitsizliğinin sağ tarafı için bir $B$ üst sınırını hesaplayın. $v$ pozitif değilse sonuç vermeden durun.
4. $\sigma$ yerine $\sigma + 0.99 \frac vB$ koyun. $\sigma \le 1$ ise 3\. adıma gidin.

**Çıktı:** yuvarlama dışında, $\frac12 \le \sigma \le 1$ için $L(\sigma, \chi_D) > 0$ olduğunun bir ispatı.
:::

```go file=examples/T3/regions/realzeros.go region=realzeros
S, low, _ := PartialSums(D)
if low >= 0 {
    return 0, math.Inf(1), true
}
chi := characters.Quadratic(D)
least = math.Inf(1)
for sigma := 0.5; sigma <= 1; values++ {
    v, bound := characters.LValue(complex(sigma, 0), chi, 3, 6)
    least = math.Min(least, real(v))
    step := (real(v) - bound - Round) / SlopeBound(S, sigma)
    if step < 1e-7 {
        return values, least, false
    }
    sigma += 0.99 * step
}
return values, least, true
```

| $\lvert D \rvert \le$ | diskriminantlar | 1. adım yeter | $L$'nin değerleri | bir $D$ için en çok | en küçük değer |
|---|---|---|---|---|---|
| $200$ | $122$ | $42$ | $346$ | $30$ | $0.0671$ |
| $1000$ | $607$ | $158$ | $2074$ | $30$ | $0.0671$ |
| $10000$ | $6086$ | $1157$ | $27299$ | $80$ | $0.0223$ |

İlk iki satırda en çok değeri $D = -163$ gerektirir ve en küçük değer de onundur. Son satırda bunlar $D = 7213$ ve $D = -2787$'dir. Hiçbir durum başarısız olmaz (@fig:anzr-real-zeros). Demek ki $|D| \le 10^4$ için $[\frac12, 1]$ üzerinde $L(s, \chi_D)$'nin gerçek sıfırı yoktur, dolayısıyla @prop:anch-zeros gereğince $(0, 1)$ üzerinde de yoktur. Yuvarlama hakkındaki uyarı burada da geçerlidir.

::: figure fig:anzr-real-zeros {fig=t3-anzr-real-zeros width=0.85}
$1 < |D| \le 200$ olan $122$ temel diskriminant için $[\frac12, 1]$ üzerinde $L(\sigma, \chi_D)$. Kalın eğri $D = -163$'tür. Hiçbir eğri $0$'a ulaşmaz. Resim $3$ yüksekliğinde kesilmiştir.
:::

::: check chk:anzr-computing
1. Dikdörtgenin bir kenarı üzerinde bir sıfır varsa @alg:anzr-certificate ne yapar?
2. $\chi_{-8}$'in kısmi toplamlarını bulun ve $\sigma > 0$ için $L(\sigma, \chi_{-8}) > 0$ olduğunu ispatlayın.
3. Tablo, $q \le 10^4$ için istisnai sıfır olmadığını ispatlar mı?
:::
