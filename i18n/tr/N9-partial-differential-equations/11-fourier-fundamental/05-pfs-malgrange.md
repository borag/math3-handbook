---
title: "Sabit katsayılı her denklem"
source: content/N9-partial-differential-equations/11-fourier-fundamental/05-pfs-malgrange.md
source_hash: "157b3842"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sıfırlardan uzaklaşmak

Sembolün sıfırları gerçek $\xi$ noktalarındadır. Bir üstel fonksiyonla çarpmak operatörü onlardan uzaklaştırır (@fig:pfs-shift). $\lambda \in \mathbb{R}$, $\eta \in \mathbb{R}^n$ ve bir $T$ distribüsyonu için çarpım kuralı $\partial_l (e^{\lambda\eta \cdot x} T) = e^{\lambda\eta \cdot x} (\partial_l + \lambda\eta_l) T$ verir. Bunu yineler ve şunu elde ederiz:
$$ P(\partial) \big( e^{\lambda\eta \cdot x} T \big) = e^{\lambda\eta \cdot x} \, P(\partial + \lambda\eta) T . $$ {#eq:pfs-shift}
$P(\partial + \lambda\eta)$'nın sembolü $P(2\pi i\xi + \lambda\eta)$'dır. Genel olarak her $\lambda$ için yine sıfırları vardır, ama bunlar ölçüsü $0$ olan bir küme oluşturur. Wagner çarpmaya göre tersi almaz [@wagner2009]. Mutlak değeri $1$ olan $\overline{P}/P$ oranını alır; bu bir hata bırakır. Sonra $\lambda$'nın birkaç değerini, hatalar birbirini götürecek biçimde birleştirir.

::: lemma lem:pfs-weights (Ağırlıklar)
$\lambda_0, \dots, \lambda_m$ birbirinden farklı gerçek sayılar ve, $0 \le l \le m$ ile, $a_j = \prod_{l \ne j} \frac{1}{\lambda_j - \lambda_l}$ olsun. O zaman $q = 0, \dots, m - 1$ için $\sum_{j=0}^m a_j \lambda_j^q = 0$ ve $\sum_{j=0}^m a_j \lambda_j^m = 1$'dir.
:::

::: proof
$Q$, derecesi en çok $m$ olan bir polinom olsun. O zaman $Q(\lambda) = \sum_j Q(\lambda_j) \prod_{l \ne j} \frac{\lambda - \lambda_l}{\lambda_j - \lambda_l}$'dir, çünkü iki tarafın da derecesi en çok $m$'dir ve $m + 1$ noktada uyuşurlar. Sağda $\lambda^m$'nin katsayısı $\sum_j a_j Q(\lambda_j)$'dir. $Q(\lambda) = \lambda^q$ alın.
:::

::: lean lem:pfs-weights
:::

## Teorem

::: theorem thm:pfs-malgrange (Malgrange-Ehrenpreis teoremi) {lean="none: Mathlib has no Malgrange-Ehrenpreis theorem and no operator P(D) on distributions"}
$P$, $n$ değişkenli, karmaşık katsayılı ve sıfır polinomu olmayan bir polinom olsun. O zaman $P(\partial)$'nin bir $E \in \mathcal{D}'(\mathbb{R}^n)$ temel çözümü vardır.

$m$, $P$'nin derecesi ve $P_m = \sum_{|\alpha| = m} a_\alpha z^\alpha$ olsun. $P_m(\eta) \ne 0$ olan bir $\eta \in \mathbb{R}^n$, birbirinden farklı $\lambda_0, \dots, \lambda_m$ gerçek sayılarını ve @lem:pfs-weights lemmasının $a_j$ ağırlıklarını seçin. O zaman
$$ E = \frac{1}{\overline{P_m(2\eta)}} \sum_{j=0}^m a_j \, e^{\lambda_j \eta \cdot x} \, T_j , \qquad \hat T_j(\xi) = \frac{\overline{P(2\pi i\xi + \lambda_j\eta)}}{P(2\pi i\xi + \lambda_j\eta)} , $$ {#eq:pfs-wagner}
bir temel çözümdür.
:::

Birinci ifade, N7'nin ispatsız olarak ifade ettiği (@thm:lcvx-malgrange-ehrenpreis) **Malgrange-Ehrenpreis teoremi**dir (Malgrange-Ehrenpreis theorem). Sıfır polinomu için geçerli değildir, çünkü $0 \ne \delta$'dır.

::: proof
Plan: $P(\partial)$'nin $j$ terimine etkisi $\lambda_j$'nin bir polinomudur ve ağırlıklar onun alt kuvvetlerini yok eder.

*Adım 1: sıfırdan farklı bir polinomun $\mathbb{R}^n$ üzerindeki sıfırlarının ölçüsü $0$'dır.* $n = 1$ için bunlar sonlu sayıdadır. $n > 1$ için polinomu $\xi_n$'nin kuvvetlerine göre sıralayın. Bir katsayı, $\xi_1, \dots, \xi_{n-1}$'in sıfırdan farklı bir polinomudur. Tümevarım gereğince yalnızca $\mathbb{R}^{n-1}$'in sıfır ölçülü bir kümesi üzerinde $0$'dır. Öteki bütün $(\xi_1, \dots, \xi_{n-1})$'ler için sonlu sayıda $\xi_n$ sıfırı vardır ve Fubini teoremi $0$ ölçüsünü verir. Özel olarak $P_m(\eta) \ne 0$ olan bir $\eta$ vardır.

*Adım 2: payda.* $\lambda \in \mathbb{R}$'yi sabit tutun. $p(\xi) = P(2\pi i\xi + \lambda\eta)$ fonksiyonu $\xi$'nin bir polinomudur. $m$. dereceden parçası $(2\pi i)^m P_m(\xi)$'dir, dolayısıyla $p$ sıfır polinomu değildir ve sıfırlarının ölçüsü $0$'dır.

*Adım 3: formül anlamlıdır.* Adım 2 gereğince $\bar p/p$ oranı hemen her yerde tanımlıdır. Ölçülebilirdir ve mutlak değeri $1$'dir. Demek ki bir ılımlı distribüsyondur (@prop:tdis-examples) ve tek bir $T_j \in \mathcal{S}'(\mathbb{R}^n)$'nin dönüşümüdür (@thm:tdis-isomorphism). $e^{\lambda_j\eta \cdot x}$ pürüzsüz olduğundan $e^{\lambda_j\eta \cdot x} T_j$ bir distribüsyondur. Genel olarak ılımlı değildir.

*Adım 4: bir terim.* $j$'yi sabit tutun ve $\lambda = \lambda_j$, $T = T_j$ yazın. @eq:pfs-symbol gereğince $P(\partial + \lambda\eta)T$'nin dönüşümü hemen her yerde $p \cdot \frac{\bar p}{p} = \bar p$'dir. $\overline P$, katsayıları $P$'nin katsayılarının eşlenikleri olan polinom olsun. $\xi$, $\lambda$ ve $\eta$ gerçek olduğundan $\bar p(\xi) = \overline P(-2\pi i\xi + \lambda\eta)$'dır. Bu, $\overline P(-\partial + \lambda\eta)$'nın sembolüdür ve $\hat\delta = 1$'dir. Demek ki $P(\partial + \lambda\eta)T = \overline P(\lambda\eta - \partial)\delta$ olur.

@eq:pfs-shift gereğince $P(\partial)(e^{\lambda\eta \cdot x}T) = e^{\lambda\eta \cdot x} \, \overline P(\lambda\eta - \partial)\delta$'dır. Üstel fonksiyonu sağa taşırız. Çarpım kuralı gereğince her $S$ distribüsyonu için $e^{\lambda\eta \cdot x} (\lambda\eta_l - \partial_l) S = (2\lambda\eta_l - \partial_l)(e^{\lambda\eta \cdot x} S)$'dir. Ayrıca $e^{\lambda\eta \cdot x} \delta = \delta$'dır. Buradan şu elde edilir:
$$ P(\partial) \big( e^{\lambda\eta \cdot x} T \big) = \overline P(2\lambda\eta - \partial) \delta . $$ {#eq:pfs-one-term}

*Adım 5: toplam.* Sağ taraf, $\lambda$'nın, derecesi en çok $m$ olan ve katsayıları distribüsyonlar olan bir polinomudur. $\lambda^m$ kuvveti yalnızca $|\alpha| = m$ olan $\overline{a_\alpha} (2\lambda\eta)^\alpha$ terimlerinden gelir. Demek ki katsayısı, $P_m(2\eta) = 2^m P_m(\eta) \ne 0$ ile, $\overline{P_m(2\eta)} \, \delta$'dır. $a_j$ ile çarpar ve $j$ üzerinden toplarız. @lem:pfs-weights gereğince yalnızca $\lambda^m$'nin katsayısı kalır. Demek ki $P(\partial)E = \delta$'dır.
:::

::: figure fig:pfs-shift {fig=n9-pfs-shift width=0.75}
$\eta = 1$ ile $\frac{d^2}{dx^2} + 1$ operatörü. $\xi$, $\mathbb{R}$'yi dolaşırken $s = 2\pi i\xi + \lambda$ noktası düşey $\operatorname{Re} s = \lambda$ doğrusunu dolaşır. $\lambda = 0$ doğrusu $s^2 + 1$'in iki $\pm i$ sıfırını içerir. $\lambda = 1, 2, 3$ gibi üç doğru onlardan geçmez ve ağırlıkları $\frac12$, $-1$ ve $\frac12$'dir.
:::

::: example ex:pfs-wagner (Doğru üzerinde iki operatör için Wagner formülü)
$\eta = 1$ olsun ve bütün $\lambda_j$'ler pozitif olsun. $\lambda > 0$ ve $s = 2\pi i\xi + \lambda$ için $\frac1s$ fonksiyonu $H(x)e^{-\lambda x}$'in dönüşümüdür.

$m = 1$ ve $\overline{P_1(2)} = 2$ ile $P(\partial) = \frac{d}{dx}$ alın. O zaman $\bar s = 2\lambda - s$ ve $\bar s/s = -1 + \frac{2\lambda}{s}$'dir. Demek ki $e^{\lambda x} T = -\delta + 2\lambda H(x)$ olur. Ağırlıklar $-\delta$'yı yok eder ve @eq:pfs-wagner, $E = \frac12 \cdot 2H = H$ verir.

$m = 2$ ve $\overline{P_2(2)} = 4$ ile $P(\partial) = \frac{d^2}{dx^2} + 1$ alın. $s^2 + 1$'in eşleniği $(2\lambda - s)^2 + 1$'dir, dolayısıyla oran $1 + \frac{4\lambda^2 - 4\lambda s}{s^2 + 1}$'dir. $\frac{1}{s^2 + 1}$ ve $\frac{s}{s^2 + 1}$ fonksiyonları $e^{-\lambda x} H(x) \sin x$ ve $e^{-\lambda x} H(x) \cos x$'in dönüşümleridir. Demek ki $e^{\lambda x} T = \delta + 4\lambda^2 H(x) \sin x - 4\lambda H(x) \cos x$ olur. Yalnızca $\lambda^2$ hayatta kalır ve $E = H(x) \sin x$'tir. Bu, @ex:pfs-oscillator örneğinin çözümüdür.

Bütün $\lambda_j$'ler negatifse $-H(-x) \sin x$ elde ederiz. Demek ki sonuç $\lambda_j$'lerin seçimine bağlıdır.
:::

@prop:lcvx-solve gereğince, $P \ne 0$ ve $f \in C_c^\infty(\mathbb{R}^n)$ ile her $P(\partial)u = f$ denkleminin $\mathbb{R}^n$ üzerinde pürüzsüz bir çözümü vardır. Çözüm ılımlı olmak zorunda değildir. Her zaman ılımlı bir temel çözümün var olduğu bilinmektedir; bu, Hörmander'in [@hormander1958] ve Łojasiewicz'in [@lojasiewicz1959] kullanmadığımız, daha zor bir teoremidir. Değişken katsayılar için teorem, daha $1$. mertebede bile, geçerli değildir (@exr:pfs-lewy1957).

::: algorithm alg:pfs-wagner (Wagner formülündeki ağırlıklar)
Girdi: birbirinden farklı $\lambda_0, \dots, \lambda_m$ gerçek sayıları. Çıktı: $a_0, \dots, a_m$ ağırlıkları.

1. Her $j$ için $a_j = 1$ ile başlayın ve her $l \ne j$ için $\lambda_j - \lambda_l$'ye bölün.
2. $\sum_j a_j\lambda_j^q$'nun, yuvarlama dışında, $q < m$ için $0$ ve $q = m$ için $1$ olduğunu kontrol edin.
:::

```go file=examples/N9/fourier/fourier.go region=wagner
// Weights returns the numbers a_j, the product of 1/(x_j - x_l) over l != j.
func Weights(x []float64) []float64 {
    a := make([]float64, len(x))
    for j := range x {
        a[j] = 1
        for l := range x {
            if l != j {
                a[j] /= x[j] - x[l]
            }
        }
    }
    return a
}
```

Ağırlıkların işaretleri farklıdır ve ağırlıklar büyük olabilir, dolayısıyla $\lambda_j$ sayıları birbirine yakın olmamalıdır.

::: check chk:pfs-malgrange
1. @eq:pfs-wagner, $m = 0$ için, yani $P = c \ne 0$ için ne verir?
2. $\mathbb{R}^n \times \mathbb{R}$ üzerinde $P(\partial) = \partial_t^2 - \Delta$ için $\eta = (e_1, 1)$ alabilir miyiz? İzin verilen bir $\eta$ verin.
3. İspat, katsayıların sabit olduğunu nerede kullanır?
:::
