---
title: İleri hata ve geri hata
source: content/C1-numerical-analysis/01-floating-point/06-flp-stability.md
source_hash: "f9bdce40"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İntegraller
$$ I_n = \int_0^1 x^{n} e^{x - 1} \, dx , \qquad n = 0, 1, 2, \ldots $$ {#eq:flp-integrals}
$I_0 = 1 - 1/e$ ve $I_n = 1 - n I_{n - 1}$ eşitliklerini sağlar. Bu kesin indirgeme bağıntısını çift duyarlıkta çalıştırırsanız $I_{20} = -30.19$ bulursunuz. Oysa her $I_n$ pozitiftir ve $I_{20} < 1/21$ olur. Her adımın bağıl hatası $u$ civarındadır. Nedeni bulmak için bir hatayı ölçmenin iki yoluna ihtiyacımız var.

## Hatayı ölçmenin iki yolu

Bir algoritma, $y = f(x)$ değerinin yaklaşığı olarak $\hat{y}$ değerini hesaplasın. Burada $x \ne 0$ ve $y \ne 0$ olsun.

::: definition def:flp-forward-backward (İleri ve geri hata)
$\hat{y}$ değerinin bağıl **ileri hata**sı (forward error) $\lvert \hat{y} - y \rvert / \lvert y \rvert$ sayısıdır. $\hat{y}$ değerinin bağıl **geri hata**sı (backward error) şudur:
$$ \eta(\hat{y}) = \inf \Bigl\{ \frac{\lvert \Delta x \rvert}{\lvert x \rvert} : f(x + \Delta x) = \hat{y} \Bigr\} , $$ {#eq:flp-backward-error}
Yani $\hat{y}$ değerini kesin sonuç yapan veri değişimlerinin en küçük bağıl büyüklüğüdür. Böyle bir değişim yoksa değeri $+\infty$ olur. Veriler ve sonuçlar $\mathbb{R}^n$ ve $\mathbb{R}^m$ içinde ise mutlak değerlerin yerini normlar alır.
:::

::: lean def:flp-forward-backward
:::

İleri hata, cevabın ne kadar yanlış olduğunu sorar. Geri hata ise cevabın hangi problem için doğru olduğunu sorar. Bütün veriler için geri hatası $u$'nun makul bir katını aşmayan bir algoritma, A2'deki [[backward-stability|geriye doğru kararlılık]] özelliğine sahiptir (@def:nla-backward-stable).

::: example ex:flp-backward-sum (Bir toplamın geri hatası)
@thm:flp-recursive-sum gereğince hesaplanan toplam, $\lvert \theta_i \rvert \le \gamma_{n - 1}$ olmak üzere $x_i (1 + \theta_i)$ verilerinin kesin toplamıdır. $\max_i \lvert \Delta x_i \rvert / \lvert x_i \rvert$ normunda geri hata en çok $\gamma_{n - 1}$ olur. Bu yüzden özyinelemeli toplama geriye doğru kararlıdır. Tek başına bir işlemin geri hatası en çok $u$ olur (@exr:flp-backward-subtraction).
:::

Bir karşı örnek: @sec:flp-cancellation içinde $(1 - \cos x)/x^2$ için bulunan $0.77$ değerinin geri hatası sonsuzdur, çünkü her gerçek $t$ için $1 - \cos t \le t^2/2$ olur. Bu formül geriye doğru kararlı değildir. @fig:flp-error-model içindeki resim iki hatayı bir arada gösterir.

::: figure fig:flp-error-model {fig=c1-flp-error-model width=0.9}
Veri uzayında $x$ verisi (solda) ve sonuç uzayında $f(x)$ sonucu (sağda). Algoritma $f(x)$ yerine $\hat{y}$ değerini verir (kesikli ok $\hat{f}$). İleri hata, $f(x)$ ile $\hat{y}$ arasındaki uzaklıktır. Geri hata, $x$ ile $f(\hat{x}) = \hat{y}$ olan $\hat{x}$ verisi arasındaki uzaklıktır. $f$ fonksiyonunun koşul sayısı, sol taraf kaydığında sağ tarafın ne kadar kayacağını sınırlar.
:::

## Pratik kural

Resim, ileri hatanın en çok koşul sayısı çarpı geri hata olduğunu düşündürüyor. Bu, birinci mertebeye kadar doğrudur.

::: theorem thm:flp-forward-backward (Geri hatadan ileri hata)
$f$, $x \ne 0$ noktası çevresindeki bir aralıkta iki kez sürekli türevlenebilir olsun ve $f(x) \ne 0$ olsun. $\hat{y} = f(x + \Delta x)$ ve $\lvert \Delta x \rvert \le \eta \lvert x \rvert$ olsun. O zaman $f$ ve $x$'e bağlı bir $C$ sabiti vardır ve yeterince küçük her $\eta$ için şu eşitsizlik sağlanır:
$$ \frac{\lvert \hat{y} - y \rvert}{\lvert y \rvert} \le \kappa_f(x) \, \eta + C \eta^2 . $$ {#eq:flp-rule}
:::

::: proof
Aralığın içinde $[x - \eta_0 \lvert x \rvert, x + \eta_0 \lvert x \rvert]$ üzerinde $\lvert f'' \rvert \le M$ olsun ve $\eta \le \eta_0$ olsun. Lagrange kalanlı Taylor teoremi gereğince, $x$ ile $x + \Delta x$ arasındaki bir $\xi$ için
$$ f(x + \Delta x) - f(x) = f'(x) \Delta x + \tfrac{1}{2} f''(\xi) \Delta x^2 $$
olur. $\lvert f(x) \rvert$ ile bölün ve $\lvert \Delta x \rvert \le \eta \lvert x \rvert$ eşitsizliğini kullanın:
$$ \frac{\lvert \hat{y} - y \rvert}{\lvert y \rvert} \le \Bigl\lvert \frac{x f'(x)}{f(x)} \Bigr\rvert \eta + \frac{M x^2}{2 \lvert f(x) \rvert} \eta^2 . $$
İlk çarpan @prop:flp-kappa-derivative gereğince $\kappa_f(x)$'tir ve $C = M x^2 / (2 \lvert f(x) \rvert)$ olur.
:::

::: lean thm:flp-forward-backward
:::

Demek ki geriye doğru kararlı bir algoritma yaklaşık $\kappa_f(x) \, u$ kadar bir ileri hata verir. Hiçbir algoritma bundan daha azını vaat edemez, çünkü veriler zaten yuvarlanmıştır. Büyük bir ileri hata, kötü koşullu bir problemden ya da büyük bir geri hatadan gelir ve teorem bu ikisini birbirinden ayırır. Bir toplam için teorem @eq:flp-sum-forward eşitsizliğini geri verir (@exr:flp-condition-examples). Bu, A2'nin @eq:nla-rule kuralının tek değişkenli hâlidir.

## Kararsız bir indirgeme bağıntısı

@eq:flp-integrals integrallerine dönelim. Go fonksiyonu indirgeme bağıntısını ileriye doğru çalıştırır.

```go file=examples/C1/floating/cancel.go region=recurrence
in := make([]float64, n+1)
in[0] = 1 - math.Exp(-1)
for k := 1; k <= n; k++ {
    in[k] = 1 - float64(float64(k)*in[k-1]) // multiplies the error by k
}
return in
```

::: proposition prop:flp-recurrence-unstable (İndirgeme bağıntısı ileri ve geri)
@eq:flp-integrals integralleri $I_n = 1 - n I_{n - 1}$ eşitliğini ve $n \ge 1$ için $1/(n + 2) < I_n < 1/(n + 1)$ eşitsizliğini sağlar. İndirgeme bağıntısı kesin aritmetikte $I_0 + \varepsilon$ değerinden başlatılırsa $I_n + (-1)^{n} n! \, \varepsilon$ değerini verir. $I_{k - 1} = (1 - I_k)/k$ bağıntısı $I_m + \varepsilon$ değerinden $n < m$ değerine kadar aşağı doğru çalıştırılırsa $I_n + (-1)^{m - n} \varepsilon \, n!/m!$ değerini verir.
:::

::: proof
Kısmi integrasyon şunu verir:
$$ I_n = \Bigl[ x^{n} e^{x - 1} \Bigr]_0^1 - n \int_0^1 x^{n - 1} e^{x - 1} \, dx = 1 - n I_{n - 1} , $$
ve $I_0 = 1 - e^{-1}$ olur. $0 < x < 1$ için $x < e^{x - 1} < 1$ olur. Bunu $x^{n}$ ile çarpıp integral alınca sınır elde edilir. İleri indirgemenin $\varepsilon_n$ hataları $\varepsilon_n = -n \varepsilon_{n - 1}$ eşitliğini sağlar, bu yüzden $\varepsilon_n = (-1)^{n} n! \, \varepsilon_0$ olur. Geriye doğru ise $\varepsilon_{k - 1} = -\varepsilon_k / k$ eşitliğini sağlarlar, bu yüzden $\varepsilon_n = (-1)^{m - n} \varepsilon_m \, n!/m!$ olur.
:::

::: lean prop:flp-recurrence-unstable
:::

Saklanan $I_0$ değeri olması gerekenden $1.24 \cdot 10^{-17}$ kadar küçüktür ve $20!$ çarpı bu sayı $30.24$ eder. Bu, hesaplanan $I_{20}$ değerinin hatasıyla dört basamağa kadar aynıdır. İleri indirgeme kararsızdır: $I_0 \mapsto I_{20}$ dönüşümünün koşul sayısı $10^{19}$'un üzerindedir. Geriye doğru çarpan $n!/m!$ olduğu için $I_m = 0$ tahmini bile işe yarar:

```go file=examples/C1/floating/cancel.go region=backward
in := make([]float64, m+1)
in[m] = 0 // wrong by less than 1/(m+1)
for k := m; k >= 1; k-- {
    in[k-1] = (1 - in[k]) / float64(k)
}
return in[:n+1]
```

$m = 60$ için $n = 25$ noktasındaki hata en çok $25!/(61 \cdot 60!) \approx 2 \cdot 10^{-59}$ olur. Go örneği ileri ve geri değerleri yazdırır ve @fig:flp-recurrence içindeki resim bunları gösterir:

```text
 0    6.321206e-01  0.6321205588285577
 5    1.455329e-01  0.1455329405730786
10    8.387707e-02  0.0838770701033942
15    5.903379e-02  0.0590175408792978
17    5.719187e-02  0.0527711191689948
18   -2.945367e-02  0.0501198549580943
19    1.559620e+00  0.0477227557962091
20   -3.019239e+01  0.0455448840758181
25    1.927850e+08  0.0370862144237392
```

::: figure fig:flp-recurrence {fig=c1-flp-recurrence width=0.9}
$n = 0, \dots, 25$ için $\lvert I_n \rvert$ değerleri. $I_0$ değerinden ileriye doğru (noktalar) ve $I_{60} = 0$ tahmininden geriye doğru (vurgulu) hesaplanmıştır, ikisi de çift duyarlıktadır. Geriye doğru değerlerin bağıl hatası en çok $2u$'dur. İleriye doğru değerler yaklaşık $n = 10$'a kadar onları izler, sonra kesikli çizgiyi izler. Bu çizgi $1.24 \cdot 10^{-17} \, n!$ değeridir, yani saklanan $I_0$ değerinin hatası çarpı $n!$.
:::

Bu örüntü bütün ciltte geri döner: bir indirgeme bağıntısı, bir yineleme ya da bir diferansiyel denklem yöntemi, önceki hataları sönümlediğinde kararlıdır. Bölüm 11 bunu çok adımlı yöntemler için bir teorem hâline getirir.

::: pitfall pit:flp-small-residual
Küçük bir geri hatayı küçük bir ileri hata sanmayın. Kötü koşullu bir problemde, yakın verilere göre doğru olan bir cevap gerçek cevaptan uzak olabilir (@thm:flp-forward-backward).
:::

::: check chk:flp-stability
1. Hesaplanan $\operatorname{fl}(xy)$ çarpımının, yalnızca $x$ değiştirilerek, en çok $u$ kadar geri hatası olduğunu gösterin.
2. Çift duyarlıkta $1$ ile $-1 + 2^{-52}$ sayılarının hesaplanan toplamı kesindir. Bu toplamın ileri ve geri hataları nedir?
3. $m = 30$ için geriye doğru indirgemenin $n = 10$ noktasındaki hatası ne kadar küçüktür?
:::
