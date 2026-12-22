---
title: Bilgisayarda sayılar
source: content/C1-numerical-analysis/01-floating-point/01-flp-numbers.md
source_hash: "02ad87de"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Go'da `a, b := 0.1, 0.2` satırından sonra `fmt.Println(a+b == 0.3, a+b)` satırı `false 0.30000000000000004` yazdırır. $0.1$ sayısının ikili açılımı $0.000110011001100\ldots$ sona ermez, bu yüzden bilgisayar ona yakın bir sayı saklar. Saklanan değerler şunlardır:
$$ \begin{aligned} \operatorname{fl}(0.1) &= 0.1000000000000000055511151231257827021181583404541015625 , \\ \operatorname{fl}(0.2) &= 0.200000000000000011102230246251565404236316680908203125 , \end{aligned} $$
ikisi de gerçek değerden biraz büyüktür. Toplamları saklanan iki sayının arasında kalır ve bilgisayar üsttekini, yani $0.3000000000000000444\ldots$ sayısını tutar. Saklanan $0.3$ ise alttaki sayıdır: $0.2999999999999999888\ldots$. Bu kısım saklanan sayıları anlatır. Bir sonraki kısım, onların yerine geçtikleri gerçek sayılardan ne kadar uzak olabileceğini ispatlar.

## Kayan noktalı sayı sistemleri

N1, `float64` sayılarını anlattı (@def:num-float). Diğer biçimler yalnızca dört parametreyle ayrılır, bu yüzden hepsini birden tanımlıyoruz.

::: definition def:flp-system (Kayan noktalı sayı sistemi)
$\beta \ge 2$ ve $p \ge 1$ tam sayı olsun, $e_{\min} < e_{\max}$ de tam sayılar olsun. $F(\beta, p, e_{\min}, e_{\max})$ kayan noktalı sayı sistemi, şu gerçek sayıların kümesidir:
$$ x = \pm (d_0 . d_1 d_2 \ldots d_{p - 1})_\beta \cdot \beta^{e} = \pm \Bigl( d_0 + \frac{d_1}{\beta} + \dots + \frac{d_{p - 1}}{\beta^{p - 1}} \Bigr) \beta^{e} , $$ {#eq:flp-system}
Burada basamaklar $d_i \in \{0, 1, \dots, \beta - 1\}$ ve üs $e_{\min} \le e \le e_{\max}$ koşulunu sağlar. $d_0 \ne 0$ ise sayı normaldir. $d_0 = 0$ ve $e = e_{\min}$ ise sayı alt normaldir. $0$ sayısı sistemin içindedir. $\beta$ tam sayısı tabandır, $p$ ise duyarlıktır.
:::

::: lean def:flp-system
:::

Normal bir $x$ sayısı için $\beta^{e} \le \lvert x \rvert < \beta^{e + 1}$ olur. $x = \pm M \beta^{e - p + 1}$ yazın; burada $M = (d_0 d_1 \ldots d_{p - 1})_\beta$ bir tam sayıdır. $x$ normalse $\beta^{p - 1} \le M < \beta^{p}$, alt normalse $0 < M < \beta^{p - 1}$ olur. 2 tabanında normal bir sayının baştaki basamağı 1'dir ve saklanmaz.

::: example ex:flp-toy (Oyuncak bir sistem)
@fig:flp-opening ile gösterilen $F(2, 3, -1, 2)$ sistemini alın. $(1.d_1 d_2)_2 \cdot 2^{e}$ biçimindeki pozitif normal sayılar $e = -1$ için $1/2, 5/8, 3/4, 7/8$, sonra $1, 5/4, 3/2, 7/4$, sonra $2, 5/2, 3, 7/2$ ve $e = 2$ için $4, 5, 6, 7$'dir. $(0.d_1 d_2)_2 \cdot 2^{-1}$ biçimindeki alt normal sayılar $1/8, 1/4, 3/8$'dir.
:::

::: example ex:flp-ieee (IEEE tek ve çift duyarlık)
IEEE 754 standardı [@ieee2019], hemen her bilgisayarın kullandığı biçimleri belirler. İkisinin de tabanı 2'dir.

| Biçim | $p$ | $e_{\min}$ | $e_{\max}$ | en büyük sayı | en küçük normal | en küçük alt normal |
| --- | --- | --- | --- | --- | --- | --- |
| tek, `float32` | 24 | $-126$ | $127$ | $3.40 \cdot 10^{38}$ | $1.18 \cdot 10^{-38}$ | $1.40 \cdot 10^{-45}$ |
| çift, `float64` | 53 | $-1022$ | $1023$ | $1.80 \cdot 10^{308}$ | $2.23 \cdot 10^{-308}$ | $4.94 \cdot 10^{-324}$ |

İkinci biçim, binary64 olarak da bilinen IEEE **çift duyarlık**tır (double precision) ve 64 bitte saklanır: biri işaret, 11'i üs, 52'si $d_1, \dots, d_{52}$ için. Go'nun ve N1'in `float64` tipi budur. Bir kısım aksini söylemedikçe bu kitabın biçimi de budur. En küçük normal sayısı $2^{-1022}$, en küçük alt normal sayısı $2^{-1074}$'tür.
:::

Bir karşı örnek: $0.1$, 2 tabanındaki hiçbir sistemde yoktur. Böyle bir sistemin her elemanı, $M$ ve $k$ tam sayıları için $M \cdot 2^{k}$ biçimindedir. $1/10$'un paydasında ise $5$ çarpanı vardır. Bazı hesap makinelerindeki gibi 10 tabanında $0.1$ kayan noktalı bir sayıdır ama $1/3$ değildir.

## Sayılar arasındaki boşluklar

Her $[\beta^{e}, \beta^{e + 1})$ aralığında sistemin sayıları $\beta^{e - p + 1}$ boşluğuyla eşit aralıklıdır. Bir aralıktan sonrakine geçerken boşluk $\beta$ ile çarpılır.

::: definition def:flp-ulp (Son basamak birimi)
$x$, $\lvert x \rvert \ge \beta^{e_{\min}}$ olan bir gerçek sayı olsun ve $e$, $\beta^{e} \le \lvert x \rvert < \beta^{e + 1}$ koşulunu sağlayan tam sayı olsun. $x$'in **son basamak birimi** (unit in the last place) $\operatorname{ulp}(x) = \beta^{e - p + 1}$'dir. $\lvert x \rvert < \beta^{e_{\min}}$ için $\operatorname{ulp}(x) = \beta^{e_{\min} - p + 1}$'dir.
:::

::: lean def:flp-ulp
:::

Yani $\operatorname{ulp}(x)$, sistemin $x$'e komşu iki sayısı arasındaki boşluktur. Çift duyarlıkta $\operatorname{ulp}(1) = 2^{-52}$ ve $\operatorname{ulp}(10^{16}) = 2$'dir. $2^{53}$'ün üstünde boşluk 1'i aşar ve $2^{53} + 1$ saklanmaz. Normal bir $x$ için $\beta^{-p} \lvert x \rvert < \operatorname{ulp}(x) \le \beta^{1 - p} \lvert x \rvert$ olur: bağıl boşluk $10^{-300}$ civarında da $10^{300}$ civarında da aynıdır ve kayan nokta adı buradan gelir. @fig:flp-spacing içindeki resim boşlukların merdivenini gösterir.

::: figure fig:flp-spacing {fig=c1-flp-spacing width=0.95}
Çift duyarlıkta $\operatorname{ulp}(x)$ boşluğu. (a) $x$ için $1/4$'ten $16$'ya, 2'nin kuvvetleriyle: boşluk her $[2^{e}, 2^{e + 1})$ aralığında sabittir ve 2'nin her kuvvetinde iki katına çıkar. (b) Bütün aralık, 10'un kuvvetleriyle: $2^{-1022}$'nin üstünde boşluk yaklaşık $2.2 \cdot 10^{-16} x$'tir. Altında boşluk $2^{-1074}$'tür (vurgulu).
:::

::: definition def:flp-unit-roundoff (Birim yuvarlama)
$F(\beta, p, e_{\min}, e_{\max})$ sisteminin makine epsilonu $\varepsilon_{\mathrm{mach}} = \operatorname{ulp}(1) = \beta^{1 - p}$'dir. Şu sayıya **birim yuvarlama** (unit roundoff) denir:
$$ u = \frac{1}{2} \beta^{1 - p} = \frac{\varepsilon_{\mathrm{mach}}}{2} . $$ {#eq:flp-u}
:::

::: lean def:flp-unit-roundoff
:::

Bu, A2'deki [[machine-epsilon|makine epsilonu]] ile uyumludur (@def:nla-machine-epsilon). Çift duyarlıkta $u = 2^{-53} \approx 1.11 \cdot 10^{-16}$, tek duyarlıkta $u = 2^{-24} \approx 5.96 \cdot 10^{-8}$'dir. Bir biçim yaklaşık $-\log_{10} u$ ondalık basamak tutar: çift duyarlıkta 16, tek duyarlıkta 7. Go'da `math.Nextafter(x, y)`, `x`'ten sonra `y` yönündeki sonraki sayıdır ve boşluğu verir:

```go file=examples/C1/floating/floating.go region=ulp
x = math.Abs(x)
if math.IsInf(x, 0) || math.IsNaN(x) {
    return math.NaN()
}
if x == math.MaxFloat64 { // no larger number: use the gap below
    return x - math.Nextafter(x, 0)
}
return math.Nextafter(x, math.Inf(1)) - x
```

`Ulp(1)`, `Ulp(1e16)` ve `Ulp(0)` çağrıları şunu yazdırır:

```text
2.220446049250313e-16 2 5e-324
```

Son değer $2^{-1074}$, yani en küçük alt normal sayıdır.

## Alt normal sayılar, taşma ve özel değerler

@eq:flp-system içinde $d_0 = 0$ ve $e = e_{\min}$ olan sıfırdan farklı bir elemana **alt normal sayı** (subnormal number) denir. Alt normal sayılar $0$ ile $\beta^{e_{\min}}$ arasındaki boşluğu $\beta^{e_{\min} - p + 1}$ adımıyla doldurur. Çift duyarlıkta bunlar $k = 1, \dots, 2^{52} - 1$ için $k \cdot 2^{-1074}$ sayılarıdır. Onlar sayesinde $x - y = 0$ yalnızca $x = y$ için geçerlidir (@exr:flp-exact). Anlamlı basamakları daha azdır, bu yüzden bu bölgede yalnızca $2^{-1075}$ mutlak hata sınırı geçerlidir.

Standardın özel değerleri de vardır [@overton2001, Bölüm 4 ve 7]. En büyük sayının üstündeki bir sonuç $\pm\infty$'a taşar ve $1/0 = +\infty$'dur. $0/0$ ya da $\sqrt{-1}$ gibi tanımsız bir sonuç, “sayı değil” anlamına gelen NaN verir. $0$ sayısının bir işareti vardır, bu yüzden $1/(-0) = -\infty$'dur. NaN, kendisi dahil hiçbir şeye eşit değildir, bu yüzden `x != x` ancak ve ancak `x` NaN ise doğrudur. Uzun bir hesap bir istisnadan sonra sürebilir ve sonucunu en sonda test edebilir.

::: pitfall pit:flp-go-constants
Go'da bir sabit ifade kesin olarak hesaplanır ve yalnızca saklanırken yuvarlanır. Bu yüzden `fmt.Println(0.1+0.2 == 0.3)` satırı `true` yazdırır, oysa değişkenlerle yapılan test `false` verir. Kayan noktalı kodu değişkenlerle test edin.
:::

::: pitfall pit:flp-decimal-print
Yazdırılan bir sayı saklanan sayı değil, bir ondalık dizgidir. Go, aynı sayı olarak geri okunan en kısa dizgiyi yazdırır, bu yüzden `0.1` sayısı `0.1` olarak yazdırılır. Yazdırılan basamaklardan bir sayının kesin olduğu sonucunu çıkarmayın.
:::

::: check chk:flp-numbers
1. $F(2, 2, -1, 1)$ sisteminin normal ve alt normal bütün pozitif sayılarını listeleyin.
2. Çift duyarlıkta $x = 3$, $x = 1000$ ve $x = 2^{-1030}$ için $\operatorname{ulp}(x)$ değerini bulun.
3. Tek duyarlığın saklayamadığı en küçük pozitif tam sayı nedir?
:::
