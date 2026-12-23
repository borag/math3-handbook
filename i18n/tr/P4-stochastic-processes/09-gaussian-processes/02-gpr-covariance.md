---
title: "Kovaryans fonksiyonları"
source: content/P4-stochastic-processes/09-gaussian-processes/02-gpr-covariance.md
source_hash: "9e5f4152"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

P3'ten anımsayın: her $(X_{t_1}, \ldots, X_{t_n})$ vektörü bir Gauss vektörü olduğunda $(X_t)_{t \in T}$ bir [[gaussian-process]] olur (@def:brown-gaussian-process). $T$ indis kümesi boş olmayan herhangi bir küme olabilir. Böyle bir sürecin bütün ortalamaları $0$ olduğunda sürece merkezlenmiş denir.

::: definition def:gpr-covariance-function (Kovaryans fonksiyonu)
$T$ boş olmayan bir küme olsun. Bir $K \colon T \times T \to \mathbb{R}$ fonksiyonuna, bütün $s, t \in T$ için $K(s, t) = K(t, s)$ ise ve bütün $n \ge 1$, bütün $t_1, \ldots, t_n \in T$ ve bütün gerçek $a_1, \ldots, a_n$ için
$$ \sum_{i=1}^{n} \sum_{j=1}^{n} a_i a_j K(t_i, t_j) \ge 0 $$ {#eq:gpr-psd}
ise $T$ üzerinde bir **kovaryans fonksiyonu** (covariance function) denir.
:::

::: lean def:gpr-covariance-function
:::

Başka bir deyişle, her $(K(t_i, t_j))$ matrisi simetrik ve pozitif yarı tanımlıdır.

::: theorem thm:gpr-existence (Kovaryans fonksiyonları ve Gauss süreçleri)
$T$ boş olmayan bir küme olsun.

1. $(X_t)_{t \in T}$, bütün $t$'ler için $\mathbb{E}[X_t^2] < \infty$ olan gerçek bir süreçse $K(s, t) = \operatorname{Cov}(X_s, X_t)$ bir kovaryans fonksiyonudur.
2. $T$ üzerindeki her $K$ kovaryans fonksiyonu ve her $m \colon T \to \mathbb{R}$ için ortalaması $m$ ve kovaryansı $K$ olan bir Gauss süreci vardır. Böyle süreçlerin hepsinin sonlu boyutlu dağılımları aynıdır.
:::

::: proof
1. Kovaryans simetriktir ve @eq:gpr-psd içindeki çift toplam $\operatorname{Var}\big( \sum_i a_i X_{t_i} \big) \ge 0$'dır.

2. Bu, ispatıyla birlikte, @cor:kext-existence sonucunun 2. maddesidir. Sonlu bir $J \subseteq T$ için $K_J = (K(s, t))_{s, t \in J}$ matrisi simetrik ve pozitif yarı tanımlıdır, dolayısıyla $m_J = (m(t))_{t \in J}$ olmak üzere dağılımı $\mu_J = \mathcal{N}(m_J, K_J)$ olan bir Gauss vektörü vardır (@prop:lind-gaussian-linear). Bazı koordinatları atmak doğrusal bir dönüşümdür. Dolayısıyla $I \subseteq J$ için $\mu_J$'nin $\mathbb{R}^I$ üzerindeki görüntüsü $\mathcal{N}(m_I, K_I) = \mu_I$'dır ve $(\mu_J)$ ailesi projektiftir. @cor:kext-existence gereğince sonlu boyutlu dağılımları bunlar olan bir süreç vardır. Bu bir Gauss sürecidir, ortalaması $m$ ve kovaryansı $K$'dir. Bir Gauss vektörünü ortalaması ve kovaryans matrisi belirler (@def:lind-gaussian-vector), dolayısıyla $\mu_J$'ler için başka seçenek yoktur.
:::

::: lean thm:gpr-existence
:::

$K_J$ matrisleri tersinir olmayabilir. $n$ farklı an için $K_J$ ancak ve ancak $a \ne 0$ olan bir $\sum a_i X_{t_i}$ bileşimi hemen hemen kesin olarak sabitse tekildir. Brown hareketinde bu, $B_0 = 0$ olan $0$ anında olur. Bu yüzden $K_J^{-1}$ içeren bir formül daha güçlü bir varsayım gerektirir: farklı anlar ve $a \ne 0$ için @eq:gpr-psd eşitsizliğinin $> 0$ ile sağlanması.

## Eskilerden yeni kovaryanslar

::: proposition prop:gpr-closure (Kovaryans fonksiyonları üzerinde işlemler)
$K_1$ ve $K_2$, $T$ üzerinde kovaryans fonksiyonları olsun.

1. Bütün $a, b \ge 0$ için $a K_1 + b K_2$ bir kovaryans fonksiyonudur.
2. $K_1(s, t) K_2(s, t)$ çarpımı bir kovaryans fonksiyonudur.
3. $K_n$ kovaryans fonksiyonları her $(s, t)$ noktasında sonlu bir $K(s, t)$ limitine yakınsıyorsa $K$ bir kovaryans fonksiyonudur.
4. Her $f \colon T \to \mathbb{R}$ için $f(s) K_1(s, t) f(t)$ fonksiyonu $T$ üzerinde bir kovaryans fonksiyonudur. Her $g \colon S \to T$ dönüşümü için $K_1(g(s), g(t))$ fonksiyonu $S$ üzerinde bir kovaryans fonksiyonudur.
:::

::: proof
@thm:gpr-existence gereğince kovaryansları $K_1$ ve $K_2$ olan merkezlenmiş $X$ ve $Y$ Gauss süreçleri vardır. Bunları bir çarpım uzayı üzerinde bağımsız alırız.

1. $\sqrt{a} X_t + \sqrt{b} Y_t$ sürecinin kovaryansı $a K_1 + b K_2$'dir.
2. $X_t Y_t$ sürecinin ortalaması $0$'dır. Bağımsızlık gereğince $\mathbb{E}[X_s Y_s X_t Y_t] = K_1(s, t) K_2(s, t)$'dir ve bu sonludur.
3. Simetri ve @eq:gpr-psd eşitsizliği $K_n$'nin sonlu sayıda değerini içerir, dolayısıyla limite geçer.
4. Bunlar $f(t) X_t$'nin ve $X_{g(s)}$'nin kovaryanslarıdır.
:::

::: lean prop:gpr-closure
:::

::: example ex:gpr-four-covariances (Dört kovaryans fonksiyonu)
@fig:gpr-kernels içindeki resim her biri için yollar gösterir.

1. Brown hareketinin kovaryansı $[0, \infty)$ üzerinde $\min(s, t)$'dir.
2. $\lambda > 0$ olsun. $\mathbb{R}$ üzerinde $e^{-\lambda |s - t|} = e^{-\lambda s} \min(e^{2 \lambda s}, e^{2 \lambda t}) \, e^{-\lambda t}$'dir. Bu, $g(t) = e^{2 \lambda t}$ ve $f(t) = e^{-\lambda t}$ ile 4. maddedir.
3. $Z$ standart normal olsun. $1$ fonksiyonu sabit $Z$ sürecinin, $st$ ise $tZ$ sürecinin kovaryansıdır. 1-3. maddeler gereğince $e^{st} = \sum_k (st)^k / k!$, $\mathbb{R}$ üzerinde bir kovaryans fonksiyonudur. $\ell > 0$ olsun. O zaman 4. madde gereğince
$$ e^{-(s - t)^2 / (2 \ell^2)} = e^{-s^2/(2\ell^2)} \, e^{st / \ell^2} \, e^{-t^2/(2\ell^2)} $$
de bir kovaryans fonksiyonudur. Buna uzunluğu $\ell$ olan kareli üstel kovaryans denir.
4. $\cos(2\pi(s - t)) = \cos 2\pi s \cos 2\pi t + \sin 2\pi s \sin 2\pi t$ fonksiyonu, $f(s) f(t)$ biçimindeki iki fonksiyonun toplamıdır. 3'teki gibi, $\exp(\cos(2\pi(s - t))/\ell^2)$ bir kovaryans fonksiyonudur. $\cos 2x = 1 - 2 \sin^2 x$ olduğundan şu da öyledir:
$$ \exp\Big( -\frac{2 \sin^2(\pi (s - t))}{\ell^2} \Big) = e^{-1/\ell^2} \exp\Big( \frac{\cos(2\pi(s - t))}{\ell^2} \Big) . $$ {#eq:gpr-periodic}
Bu kovaryansa sahip merkezlenmiş bir Gauss süreci için $\operatorname{Var}(X_{t+1} - X_t) = 0$'dır. Dolayısıyla süreç, her bir anda hemen hemen kesin olarak, $1$ periyotludur.
:::

::: figure fig:gpr-kernels {fig=p4-gpr-kernels width=1.0 panels=4}
Dört kovaryans fonksiyonunun her biri için $[0, 3]$ üzerinde simüle edilmiş üç yol: (a) $\min(s, t)$, (b) $e^{-|s - t|}$, (c) $\ell = \frac12$ olan kareli üstel, (d) $\ell = 1$ olan periyodik. Her panel, numpy tohumu $9$ ile üretilen aynı normal sayıları kullanır.
:::

Mauna Loa için, uzunluğu büyük olan bir kareli üstel, eğilim için işe yarar. Periyodik bir fonksiyonun yavaşça düşen bir fonksiyonla çarpımı ise biçimi değişen bir mevsim için işe yarar.

## Bir ızgara üzerinde örnekleme

$t_1, \ldots, t_n$ anları için, alt üçgensel bir $L$ ile, $K_J = L L^{\mathsf T}$ yazın. $Z$'nin koordinatları bağımsız standart normalse $m_J + LZ$'nin dağılımı $\mathcal{N}(m_J, K_J)$'dir (@prop:lind-gaussian-linear). Pozitif tanımlı bir matris için bu, Cholesky ayrışımıdır (@thm:cholesky). Tekil bir $K_J$'nin de böyle bir çarpanı vardır. Bir pivot, $X_{t_1}, \ldots, X_{t_{j-1}}$ bilindiğinde $X_{t_j}$'nin geriye kalan varyansıdır. Pivot $0$ olduğunda altındaki bütün sütun $0$'dır.

::: algorithm alg:gpr-sample (Bir Gauss sürecini bir ızgara üzerinde örnekleme)
`Factor` fonksiyonu yarı tanımlı matrisleri kabul eder. Kayan noktalı hesapta sıfır olan bir pivot küçük, çoğu zaman negatif bir sayı olarak çıkar; bu yüzden bir toleransa kadarki pivotlar $0$ sayılır. Maliyet yaklaşık $n^3/6$ çarpmadır.

```go file=examples/P4/gaussproc/gaussproc.go region=sample
// Factor returns a lower triangular L with L L^T = K for a symmetric positive
// semidefinite K. A pivot of size at most tol counts as 0 and gives a zero column.
func Factor(K [][]float64, tol float64) ([][]float64, error) {
    L := make([][]float64, len(K))
    for i := range L {
        L[i] = make([]float64, i+1)
        for j := 0; j <= i; j++ {
            s := K[i][j]
            for k := 0; k < j; k++ {
                s -= L[i][k] * L[j][k]
            }
            if i > j && L[j][j] > 0 {
                L[i][j] = s / L[j][j]
            } else if i == j && s > tol {
                L[i][i] = math.Sqrt(s)
            } else if i == j && s < -tol {
                return nil, errors.New("gaussproc: matrix not positive semidefinite")
            }
        }
    }
    return L, nil
}
```
:::

::: lean alg:gpr-sample
:::

Kareli üstel kovaryans nedenini gösterir. Bu kovaryans pozitif tanımlıdır, ama ince bir ızgarada sonraki pivotları yuvarlama hatalarının altındadır.

## Kareler ortalamasında süreklilik

Bir kovaryans fonksiyonu, sürecin iki değerinin ortalamada ne zaman yakın olduğunu söyler.

::: lemma lem:gpr-mean-square (Kareler ortalamasında süreklilik)
$(X_t)$, bir $T$ aralığı üzerinde $\mathbb{E}[X_t^2] < \infty$ olan ve kovaryansı $K$ olan merkezlenmiş bir süreç olsun. O zaman
$$ \mathbb{E}[(X_s - X_t)^2] = K(s, s) - 2 K(s, t) + K(t, t) . $$ {#eq:gpr-variogram}
$K$ her $(t, t)$ noktasında sürekliyse, her bir $t$ için, $s \to t$ iken $\mathbb{E}[(X_s - X_t)^2] \to 0$'dır. Tersine, bu her $t$ için geçerliyse $K$, $T \times T$ üzerinde süreklidir.
:::

::: proof
Formül karenin açılımıdır ve ilk iddia ondan çıkar. Karşıtı için $(s, t) \to (s_0, t_0)$ olsun. Cauchy-Schwarz eşitsizliği gereğince
$$ |K(s, t) - K(s_0, t_0)| \le |\mathbb{E}[X_s (X_t - X_{t_0})]| + |\mathbb{E}[(X_s - X_{s_0}) X_{t_0}]| \to 0 , $$
çünkü $\mathbb{E}[X_s^2]$, $s_0$ yakınında sınırlı kalır.
:::

::: lean lem:gpr-mean-square
:::

Bu, yollar hakkında değil, an ikilileri hakkında bir ifadedir. @prop:kext-continuous-not-measurable gereğince, $[0, 1]$ üzerinde kovaryansı $\min(s, t)$ olan öyle iki süreç vardır ki birincinin bütün yolları süreklidir, ikincinin hiçbir yolu sürekli değildir. Aynısı her $K$ için olur. $U$, $[0, 1]$ üzerinde düzgün ve $X$'ten bağımsız olsun. $X_t$'nin yerine $X_t + \mathbf{1}\{t = U\}$ konursa sabit tutulan bir andaki hiçbir değer hemen hemen kesin olarak değişmez, ama sürekli yollar süreksiz olur. Dolayısıyla $K$ üzerindeki hiçbir koşul, her süreci sürekli yollara sahip olmaya zorlayamaz. Doğru soru, bu kovaryansa sahip en az bir sürecin böyle yolları olup olmadığıdır. Bölüm 10 bir ölçüt verir; bu bölümde ise sürekli yolları Brown hareketinden alırız.

::: check chk:gpr-covariance
1. $K(s, t) = |s - t|$, $\mathbb{R}$ üzerinde bir kovaryans fonksiyonu mudur?
2. $\min(s, t)$ matrisi, farklı anlardan oluşan hangi kümeler için tersinirdir?
3. Bütün $s, t$ için $K(s, t) = 1$ kovaryans fonksiyonuna sahip olan süreç hangisidir?
:::
