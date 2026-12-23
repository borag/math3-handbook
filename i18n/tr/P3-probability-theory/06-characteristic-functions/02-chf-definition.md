---
title: Karakteristik fonksiyonlar
source: content/P3-probability-theory/06-characteristic-functions/02-chf-definition.md
source_hash: "74a3b80c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$1$ değerini $0.3$ olasılıkla, $0$ değerini ise aksi hâlde alan bir madenî para için $\mathbb{E}[e^{itX}] = 0.7 + 0.3 e^{it}$ olur. $t$, $[0, 2\pi]$ aralığında değiştikçe bu nokta, merkezi $0.7$ ve yarıçapı $0.3$ olan çemberin üzerinde bir kez dolanır. Birim çembere $t = 0$ ve $t = 2\pi$ değerlerinde değer, modülü ise $t = \pi$ değerinde en küçük olur ve $0.4$ eder. Bir örneklem de aynı resmi gösterir: tohum $10$ ve $10^5$ atış için $e^{itx_j}$ değerlerinin ortalaması, $t \in [-5, 5]$ aralığında $0.7 + 0.3 e^{it}$ değerinden en çok $0.0006$ kadar farklıdır.

## Tanım ve ilk özellikler

::: definition def:chf-characteristic (Karakteristik fonksiyon)
Dağılımı $\mu$ olan bir $X$ rastgele değişkeninin **karakteristik fonksiyon**u (characteristic function), şu $\varphi_X : \mathbb{R} \to \mathbb{C}$ fonksiyonudur:
$$ \varphi_X(t) = \mathbb{E}\big[e^{itX}\big] = \mathbb{E}[\cos tX] + i \, \mathbb{E}[\sin tX] = \int_{\mathbb{R}} e^{itx} \, d\mu(x) . $$
Fonksiyon yalnızca dağılıma bağlı olduğu için ona $\varphi_\mu$ da yazarız.
:::

::: proposition prop:chf-basic (Temel özellikler)
$\varphi$, $X$'in karakteristik fonksiyonu olsun. O zaman:

1. $\varphi(0) = 1$ ve her $t$ için $\lvert \varphi(t) \rvert \le 1$;
2. $\varphi(-t) = \overline{\varphi(t)}$ ve bu, $-X$'in $t$ noktasındaki karakteristik fonksiyonudur;
3. $\varphi$, $\mathbb{R}$ üzerinde düzgün süreklidir;
4. gerçek $a$ ve $b$ için $\varphi_{aX + b}(t) = e^{itb} \varphi_X(at)$.
:::

::: proof
1. $e^{i0X} = 1$ ve @lem:chf-modulus gereğince $\lvert \varphi(t) \rvert \le \mathbb{E}\lvert e^{itX} \rvert = 1$.
2. @lem:chf-complex-exp gereğince $\overline{e^{itX}} = e^{-itX} = e^{it(-X)}$ ve beklenen değer, eşlenik alma ile değişmelidir.
3. Gerçek $t$ ve $h$ için
$$ \lvert \varphi(t + h) - \varphi(t) \rvert = \big\lvert \mathbb{E}\big[e^{itX} (e^{ihX} - 1)\big] \big\rvert \le \mathbb{E}\lvert e^{ihX} - 1 \rvert . $$
Sağ taraf $t$'ye bağlı değildir. $h \to 0$ iken her noktada $e^{ihX} - 1 \to 0$ olur ve $\lvert e^{ihX} - 1 \rvert \le 2$ sağlanır. Herhangi bir $h_n \to 0$ dizisi boyunca $\lvert e^{ihX} - 1 \rvert$ için uygulanan sınırlı yakınsaklık teoremi (@cor:mct-bounded) gereğince sağ taraf $0$'a yakınsar.
4. $e^{it(aX + b)} = e^{itb} e^{i(at)X}$ ve $e^{itb}$ bir sabittir.
:::

Madde 4, bir kaydırmanın $\varphi$'yi modülü $1$ olan bir çarpanla çarptığını, bir ölçeklemenin ise $t$ değişkenini uzattığını söyler. Madde 2, $X$ ile $-X$'in dağılımları aynıysa $\varphi$'nin gerçek olduğunu gösterir.

## Bir tablo

::: proposition prop:chf-table (Bilinen dağılımların karakteristik fonksiyonları)
Yedi dağılımın karakteristik fonksiyonları şunlardır:

| dağılım | $\varphi(t)$ |
| --- | --- |
| Bernoulli($p$): $\mathbb{P}(X = 1) = p = 1 - \mathbb{P}(X = 0)$ | $1 - p + p e^{it}$ |
| binom($n$, $p$) | $(1 - p + p e^{it})^n$ |
| Poisson($\lambda$) | $\exp\big(\lambda (e^{it} - 1)\big)$ |
| $[-1, 1]$ üzerinde düzgün | $\sin t / t$, $t = 0$ noktasında değeri $1$ |
| hızı $\lambda$ olan üstel | $\lambda / (\lambda - it)$ |
| standart normal | $e^{-t^2/2}$ |
| standart Cauchy | $e^{-\lvert t \rvert}$ |
:::

::: proof
Bernoulli dağılımı $(1 - p) e^{0} + p e^{it}$ verir. Binom dağılımı, $n$ bağımsız Bernoulli değişkeninin toplamının dağılımıdır, bu yüzden aşağıdaki @prop:chf-sum, $n$'inci kuvveti verir. Poisson dağılımı için @eq:chf-exp-series ve @lem:chf-complex-exp gereğince
$$ \varphi(t) = \sum_{k=0}^{\infty} e^{-\lambda} \frac{\lambda^k}{k!} e^{itk} = e^{-\lambda} \sum_{k=0}^{\infty} \frac{(\lambda e^{it})^k}{k!} = e^{-\lambda} e^{\lambda e^{it}} = e^{\lambda(e^{it} - 1)} . $$
Düzgün dağılım ve $t \ne 0$ için @lem:chf-complex-exp içindeki türev kuralı şunu verir:
$$ \varphi(t) = \frac12 \int_{-1}^{1} e^{itx} \, dx = \frac{e^{it} - e^{-it}}{2it} = \frac{\sin t}{t} . $$
Üstel dağılım için $z = it - \lambda$ alın. O zaman $x \to \infty$ iken $\lvert e^{zx} \rvert = e^{-\lambda x} \to 0$ olur ve
$$ \varphi(t) = \int_0^\infty \lambda e^{-\lambda x} e^{itx} \, dx = \lambda \Big[ \frac{e^{zx}}{z} \Big]_0^\infty = \frac{-\lambda}{z} = \frac{\lambda}{\lambda - it} . $$

Yoğunluğu $\phi(x) = e^{-x^2/2}/\sqrt{2\pi}$ olan standart normal dağılım için, integrand tek fonksiyon olduğundan sanal kısım $\int \sin(tx) \phi(x) \, dx$ sıfırdır. Böylece $\varphi(t) = \int \cos(tx) \phi(x) \, dx$ olur. $\cos(tx) \phi(x)$ ifadesinin $t$'ye göre türevi $-x \sin(tx) \phi(x)$'tir ve büyüklüğü en çok $\lvert x \rvert \phi(x)$'tir, bu da integrallenebilir bir fonksiyondur. @thm:mct-parameter-derivative gereğince
$$ \varphi'(t) = -\int x \sin(tx) \, \phi(x) \, dx = \int \sin(tx) \, \phi'(x) \, dx = -t \int \cos(tx) \, \phi(x) \, dx = -t \varphi(t) . $$
İkinci adım $\phi'(x) = -x \phi(x)$ eşitliğini kullanır. Üçüncü adım $[-R, R]$ üzerinde kısmi integral alır ve $R \to \infty$ yapar: $\pm \sin(tR) \phi(R)$ sınır terimleri $0$'a yakınsar. Böylece $\big(\varphi(t) e^{t^2/2}\big)' = (\varphi'(t) + t \varphi(t)) e^{t^2/2} = 0$ olur ve $\varphi(t) e^{t^2/2} = \varphi(0) = 1$ bulunur.

Cauchy durumu ters çevirme formülünü gerektirir ve @ex:chf-laplace-cauchy bunu ispatlar.
:::

@prop:chf-basic ile birlikte tablo daha fazla dağılım verir. Normal dağılım $N(m, s^2)$, $m + sZ$ değişkeninin dağılımıdır, bu yüzden karakteristik fonksiyonu $e^{itm - s^2 t^2/2}$ olur. $[a, b]$ üzerinde düzgün dağılım için $(e^{itb} - e^{ita}) / (it(b - a))$ bulunur.

@fig:chf-table genel olarak geçerli iki olguyu gösterir. Birincisi, yoğunluk ne kadar pürüzsüzse $\varphi$ o kadar hızlı azalır: düzgün yoğunluğun sıçramaları vardır ve $\sin t / t$ ifadesi $1/t$ gibi azalır, normal yoğunluk ise pürüzsüzdür ve $e^{-t^2/2}$ hızla azalır. İkincisi, tam sayılar üzerinde yaşayan bir dağılım için her $k$ tam sayısı için $e^{2\pi i k} = 1$ olduğundan $\varphi(t + 2\pi) = \varphi(t)$ olur. Karakteristik fonksiyonu hiçbir zaman $0$'a yakınsamaz ve Bernoulli ile Poisson eğrileri $t = 2\pi$ noktasında modül $1$'e geri döner.

::: figure fig:chf-table {fig=p3-chf-table width=1.0 panels=2}
Altı dağılımın karakteristik fonksiyonları. (a) Karakteristik fonksiyonları gerçek olan üç simetrik dağılım: $[-1, 1]$ üzerinde düzgün dağılım, standart normal dağılım ve standart Cauchy dağılımı. (b) $p = 0.3$ olan Bernoulli dağılımı, $\lambda = 2$ olan Poisson dağılımı ve ortalaması $1$ olan üstel dağılım için $\lvert \varphi(t) \rvert$ modülü.
:::

## Bağımsız değişkenlerin toplamları

Karakteristik fonksiyonların başlıca kullanımı, @thm:mgf-sum-independent içindeki moment üreten fonksiyonlarda olduğu gibi, şu olgudan gelir.

::: proposition prop:chf-sum (Toplamlar karakteristik fonksiyonları çarpar)
$X$ ve $Y$ bağımsızsa $\varphi_{X+Y} = \varphi_X \varphi_Y$ olur. Bağımsız $X_1, \ldots, X_n$ için $X_1 + \cdots + X_n$ toplamının karakteristik fonksiyonu, $\varphi_{X_k}$ fonksiyonlarının çarpımıdır.
:::

::: proof
Önce $g$ ve $h$ Borel fonksiyonları olmak üzere $Z = g(X)$ ve $W = h(Y)$ sınırlı karmaşık rastgele değişkenler olsun. $Z = U + iV$ ve $W = U' + iV'$ yazın. O zaman $ZW = UU' - VV' + i(UV' + VU')$ olur. Her çarpım, $X$'in sınırlı bir fonksiyonunu $Y$'nin sınırlı bir fonksiyonuyla eşler, bu yüzden @prop:indep-mean-product gereğince beklenen değeri beklenen değerlerin çarpımıdır. Terimleri toplamak $\mathbb{E}[ZW] = \mathbb{E}[Z] \, \mathbb{E}[W]$ verir. Bunu $Z = e^{itX}$ ve $W = e^{itY}$ için uygulayın, çünkü @lem:chf-complex-exp gereğince $e^{it(X+Y)} = e^{itX} e^{itY}$ olur. $n$ değişken için tümevarım kullanın: @thm:indep-grouping gereğince $X_1 + \cdots + X_{n-1}$, $X_n$'den bağımsızdır.
:::

Böylece ortalamaları $\lambda$ ve $\kappa$ olan bağımsız Poisson değişkenlerinin toplamının karakteristik fonksiyonu $e^{(\lambda + \kappa)(e^{it} - 1)}$ olur. $\varphi$'nin dağılımı belirlediğini (@thm:chf-uniqueness) bildiğimizde bu, toplamın ortalaması $\lambda + \kappa$ olan Poisson dağılımlı olduğunu ispatlar.

## Tablonun simülasyonla kontrolü

::: algorithm alg:chf-empirical (Ampirik karakteristik fonksiyon)
Girdi: bir $x_1, \ldots, x_n$ örneklemi ve gerçek bir $t$. $e^{itx_j}$ noktalarının ortalamasını döndürün. Bu ortalamayı, $\cos tx_j$ değerlerinin ortalaması artı $i$ çarpı $\sin tx_j$ değerlerinin ortalaması olarak hesaplayın.

```go file=examples/P3/charfn/charfn.go region=empirical
var c, s float64
for _, x := range xs {
    c += math.Cos(t * x)
    s += math.Sin(t * x)
}
n := float64(len(xs))
return complex(c/n, s/n)
```
:::

Büyük sayıların güçlü yasası gerçek ve sanal kısımlara uygulandığında, ampirik karakteristik fonksiyon her $t$ için hemen hemen kesin olarak $\varphi(t)$'ye yakınsar. Hatasının standart sapması en çok $1/\sqrt{n}$'dir, çünkü $\operatorname{Var}(\cos tX) + \operatorname{Var}(\sin tX) \le \mathbb{E}\lvert e^{itX} \rvert^2 = 1$.

::: example ex:chf-table-check (Tablonun örneklemlerle karşılaştırılması)
@prop:chf-table içindeki her dağılım için Go programı, $10$'dan $16$'ya kadar olan tohumlarla $10^5$ değer çeker ve $[-5, 5]$ aralığındaki $501$ noktada ampirik ve kesin karakteristik fonksiyon arasındaki en büyük farkı bulur. Tablo ayrıca $\varphi(1)$ değerini de verir.

| dağılım | en büyük fark | $\varphi(1)$ |
| --- | --- | --- |
| Bernoulli($0.3$) | $0.0006$ | $0.8621 + 0.2524i$ |
| binom($10$, $0.3$) | $0.0044$ | $-0.3275 + 0.0988i$ |
| Poisson($2$) | $0.0035$ | $-0.0446 + 0.3963i$ |
| $[-1, 1]$ üzerinde düzgün | $0.0041$ | $0.8415$ |
| üstel, ortalama $1$ | $0.0043$ | $0.5 + 0.5i$ |
| standart normal | $0.0034$ | $0.6065$ |
| standart Cauchy | $0.0063$ | $0.3679$ |

Diğer farklar, $1/\sqrt{10^5} = 0.0032$ değerinin bir ila iki katıdır. Bernoulli farkı en küçüğüdür, çünkü ampirik karakteristik fonksiyonu $1 - \hat p + \hat p e^{it}$ biçimindedir ve yalnızca tek bir rastgele sayı, yani birlerin oranı $\hat p$ içerir.
:::

::: check chk:chf-definition
1. $X$, ortalaması $2$ olan bir Poisson değişkeni olsun. $X + 1$ ve $3X$ değişkenlerinin karakteristik fonksiyonunu bulun.
2. $\cos t$ bir karakteristik fonksiyon mudur? $\cos^2 t$ bir karakteristik fonksiyon mudur? Dağılımları bulun.
3. $X$ standart normal olsun. $2X - 1$ değişkeninin karakteristik fonksiyonunu ve $t = \pi$ noktasındaki değerini bulun.
:::
