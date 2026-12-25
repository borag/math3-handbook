---
title: "Projektif aileler"
source: content/P4-stochastic-processes/01-kolmogorov-extension/03-kext-projective.md
source_hash: "338f69fe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X$, sonlu boyutlu dağılımları $\mu_J$ olan bir süreç olsun. Sonlu $I \subseteq J$ kümeleri için @eq:kext-proj-compose, $\mu_X \circ \pi_I^{-1} = (\mu_X \circ \pi_J^{-1}) \circ \pi_{JI}^{-1}$ eşitliğini verir. Demek ki $E^I$ üzerindeki dağılım, $J \setminus I$'nın anlarını unuttuğumuzda $E^J$ üzerindeki dağılımın görüntüsüdür. @fig:kext-projection içindeki resim bunu üç an için gösterir.

::: figure fig:kext-projection {fig=p4-kext-projection width=1.0 panels=2}
$J = \{t_1, t_2, t_3\}$ ve $I = \{t_1, t_3\}$ için $\pi_{JI}$ dönüşümü. (a) Bir $\omega$ yolu, onun üç andaki değerleri ve $\pi_{JI}$'nın koruduğu iki değer. (b) $\pi_I = \pi_{JI} \circ \pi_J$ olmak üzere $\pi_J$, $\pi_I$ ve $\pi_{JI}$ dönüşümleri.
:::

::: definition def:kext-projective-family (Projektif aile)
$(E, \mathcal{E})$ bir ölçülebilir uzay ve $T$ boş olmayan bir küme olsun. Sonlu ve boş olmayan her $J \subseteq T$ için $\mu_J$, $(E^J, \mathcal{E}^{\otimes J})$ üzerinde bir olasılık olsun. Şu koşul sağlanıyorsa $(\mu_J)$ ailesine bir **projektif ölçü ailesi** (projective family of measures) denir:
$$ \mu_J \circ \pi_{JI}^{-1} = \mu_I \qquad \text{sonlu, boş olmayan bütün kümeler için: } I \subseteq J \subseteq T . $$ {#eq:kext-projective}
:::

::: lean def:kext-projective-family
:::

Her sürecin sonlu boyutlu dağılımları bir projektif aile oluşturur. @sec:kext-extension kısmındaki genişleme teoremi bunun karşıtıdır.

Uygulamada dağılımlar sıralı zaman listeleriyle gelir. Farklı anlardan oluşan her $t_1, \ldots, t_k$ listesi için $\nu_{t_1 \ldots t_k}$, $E^k$ üzerinde bir dağılım olsun. Böyle bir aile, ancak ve ancak bütün $B_i \in \mathcal{E}$ kümeleri ve $\{1, \ldots, k\}$'nin her $\sigma$ permütasyonu için şu iki eşitlik sağlanıyorsa bir projektif aile tanımlar:
$$ \nu_{t_{\sigma(1)} \ldots t_{\sigma(k)}}(B_{\sigma(1)} \times \cdots \times B_{\sigma(k)}) = \nu_{t_1 \ldots t_k}(B_1 \times \cdots \times B_k) , $$ {#eq:kext-permute}
$$ \nu_{t_1 \ldots t_k}(B_1 \times \cdots \times B_{k-1} \times E) = \nu_{t_1 \ldots t_{k-1}}(B_1 \times \cdots \times B_{k-1}) . $$ {#eq:kext-remove}
Gerçekten de @eq:kext-permute, dağılımın sıraya değil $J = \{t_1, \ldots, t_k\}$ kümesine bağlı olduğunu söyler. Onunla birlikte @eq:kext-remove herhangi bir anı siler ve silmeyi yinelemek her $\pi_{JI}$'yı verir. Kutular $\mathcal{E}^{\otimes J}$'yi üreten bir π-sistemi oluşturur, bu yüzden @thm:pspace-law-unique gereğince kutular üzerindeki eşitlik yeter. Tersine, iki koşul da @eq:kext-projective eşitliğinin özel durumlarıdır.

## Tutarlı ailelerin üç kaynağı

::: example ex:kext-products (Çarpımlar)
Her $t \in T$ için $\nu_t$, $E$ üzerinde bir dağılım ve $\mu_J = \bigotimes_{t \in J} \nu_t$ çarpım dağılımı olsun. $I \subseteq J$ üzerindeki bir kutu için
$$ \mu_J\Big(\pi_{JI}^{-1}\Big(\prod_{t \in I} B_t\Big)\Big) = \prod_{t \in I} \nu_t(B_t) \prod_{t \in J \setminus I} \nu_t(E) = \mu_I\Big(\prod_{t \in I} B_t\Big) , $$
çünkü $\nu_t(E) = 1$'dir. Demek ki aile projektiftir. Bu dağılımlara sahip bir sürecin $X_t$ değerleri bağımsızdır ve dağılımları $\nu_t$'dir.
:::

$T \times T$ üzerindeki gerçek bir $K$ fonksiyonu simetrikse ve $t_i$ anlarının ve $a_i$ gerçek sayılarının bütün sonlu listeleri için $\sum_{i, j} a_i a_j K(t_i, t_j) \ge 0$ ise pozitif yarı tanımlıdır. O zaman her $K_J = (K(s, t))_{s, t \in J}$ matrisi simetrik ve pozitif yarı tanımlıdır.

::: proposition prop:kext-gaussian-consistent (Gauss aileleri tutarlıdır)
$m \colon T \to \mathbb{R}$ olsun ve $K$, $T \times T$ üzerinde pozitif yarı tanımlı olsun. Sonlu bir $J \subseteq T$ için $m_J = (m(t))_{t \in J}$ ve $\mu_J = \mathcal{N}(m_J, K_J)$ olsun. O zaman $(\mu_J)$ bir projektif ailedir.
:::

::: proof
$\mu_J$ dağılımı @prop:lind-gaussian-linear önermesinin 1. maddesi gereğince vardır. $I \subseteq J$ için $\pi_{JI}$ dönüşümü doğrusaldır, $y \mapsto Ay$ biçimindedir; burada $A$, $t \in I$ için $A_{tt} = 1$ ve öteki elemanları $0$ olan $I \times J$ matrisidir. $Y \sim \mathcal{N}(m_J, K_J)$ olsun. @prop:lind-gaussian-linear önermesinin 2. maddesi gereğince $AY \sim \mathcal{N}(A m_J, A K_J A^{\mathsf T})$'dir. $A m_J$ vektörü $m_I$'dır, $A K_J A^{\mathsf T}$ matrisi ise $K_J$'nin $I$ ile indislenen satır ve sütunlarını korur, dolayısıyla $K_I$'dır. Buradan $\mu_J \circ \pi_{JI}^{-1} = \mu_I$ çıkar.
:::

::: lean prop:kext-gaussian-consistent
:::

@eq:kext-min-cov ile verilen $\min(s, t)$ kovaryansı $[0, \infty)$ üzerinde pozitif yarı tanımlıdır. Gerçekten de $\min(s, t) = \int_0^\infty \mathbf{1}_{[0, s]}(u) \mathbf{1}_{[0, t]}(u) \, du$ olduğundan
$$ \sum_{i, j} a_i a_j \min(t_i, t_j) = \int_0^\infty \Big( \sum_i a_i \mathbf{1}_{[0, t_i]}(u) \Big)^2 du \ge 0 . $$
@fig:kext-consistency içindeki resim, tutarlılığı $1, 2, 3$ ve $1, 3$ anları için kontrol eder. Go testi, $\mu_{\{1, 2, 3\}}$'ün yoğunluğunun ortadaki değer üzerinden integralini üç $(y_1, y_3)$ noktasında alır ve bu integral, $\mu_{\{1, 3\}}$'ün yoğunluğuyla en çok $10^{-9}$ hatayla uyuşur. $(0.5, 1)$ noktasında ikisi de $0.093299$'dur.

::: figure fig:kext-consistency {fig=p4-kext-consistency width=1.0 panels=2}
Kovaryansı $\min(s, t)$ olan Gauss ailesinin iki marjinali uyuşur. (a) $\mu_{\{1, 2, 3\}}$'ten simüle edilen $500$ vektörün $(y_1, y_3)$ ikilileri, numpy tohumu $3$ ile, ve $\mu_{\{1, 3\}}$'ün yoğunluğunun düzey eğrileri. (b) $y_1 = 0.5$ doğrusu üzerinde, $\mu_{\{1, 2, 3\}}$'ün $y_2$ üzerinden integrali alınmış yoğunluğu (noktalar) ve $\mu_{\{1, 3\}}$'ün yoğunluğu (eğri).
:::

$\mathcal{N}(0, K_J)$'den örneklemek için $L$ alt üçgensel olmak üzere $K_J = L L^{\mathsf T}$ çarpanlara ayrılışını bulun ve bağımsız standart normal $Z_i$'ler için $LZ$'yi alın. Bu, @prop:lind-gaussian-linear önermesinin 1. maddesidir.

::: algorithm alg:kext-gaussian-sample (Bir Gauss ailesini sonlu sayıda anda örnekleme) {lean="none: this library has not stated the Cholesky factor and its correctness yet"}
```go file=examples/P4/projective/projective.go region=gaussian
// CovMatrix returns the matrix K with K[i][j] = k(t[i], t[j]).
func CovMatrix(t []float64, k func(s, u float64) float64) [][]float64 {
    K := make([][]float64, len(t))
    for i := range t {
        K[i] = make([]float64, len(t))
        for j := range t {
            K[i][j] = k(t[i], t[j])
        }
    }
    return K
}

// Cholesky returns the lower triangular matrix L with L L^T = K, for a
// symmetric positive definite matrix K.
func Cholesky(K [][]float64) ([][]float64, error) {
    n := len(K)
    L := make([][]float64, n)
    for i := range L {
        L[i] = make([]float64, i+1)
        for j := 0; j <= i; j++ {
            s := K[i][j]
            for k := 0; k < j; k++ {
                s -= L[i][k] * L[j][k]
            }
            if i == j {
                if s <= 0 {
                    return nil, errors.New("projective: matrix not positive definite")
                }
                L[i][i] = math.Sqrt(s)
            } else {
                L[i][j] = s / L[j][j]
            }
        }
    }
    return L, nil
}

// GaussianSample returns L Z for a vector Z of independent standard normal
// variables. If L L^T = K, the result has the law N(0, K).
func GaussianSample(rng *rand.Rand, L [][]float64) []float64 {
    z := make([]float64, len(L))
    for i := range z {
        z[i] = rng.NormFloat64()
    }
    x := make([]float64, len(L))
    for i, row := range L {
        for j, l := range row {
            x[i] += l * z[j]
        }
    }
    return x
}

```
:::

$1, 2, 3$ anlarında $\min(s, t)$ için $L$ çarpanının satırları $(1)$, $(1, 1)$ ve $(1, 1, 1)$'dir. Dolayısıyla $LZ = (Z_1, Z_1 + Z_2, Z_1 + Z_2 + Z_3)$, açılıştaki Gauss yürüyüşüdür.

::: example ex:kext-markov-family (Markov aileleri)
$P$, $E$ üzerinde bir Markov çekirdeği (@def:mkv-kernel) ve $\mu$, $E$ üzerinde bir dağılım olsun. $\mathbb{N}$'deki $0 \le t_1 < \cdots < t_k$ anları için
$$ \nu_{t_1 \ldots t_k}(B_1 \times \cdots \times B_k) = \int_{B_1} \mu P^{t_1}(dx_1) \int_{B_2} P^{t_2 - t_1}(x_1, dx_2) \cdots \int_{B_k} P^{t_k - t_{k-1}}(x_{k-1}, dx_k) , $$ {#eq:kext-markov-fdd}
alalım ve öteki sıraları @eq:kext-permute ile tanımlayalım. Formül kutular üzerindeki değerleri verir. @sec:kext-ionescu kısmındaki ispatın 1. adımı, $\mu P^{t_1}$ dağılımı ve $P^{t_{i+1} - t_i}$ çekirdekleriyle, bu değerlere sahip tek bir dağılım verir ve kutular bu dağılımı belirler. Son anı silmek $P^{t_k - t_{k-1}}(x, E) = 1$ eşitliğini kullanır. Aradaki bir $t_i$ anını silmek, @prop:mkv-kernel-compose önermesindeki $P^{t_i - t_{i-1}} P^{t_{i+1} - t_i} = P^{t_{i+1} - t_{i-1}}$ bileşkesini kullanır. İlk anı silmek $(\mu P^{t_1}) P^{t_2 - t_1} = \mu P^{t_2}$ eşitliğini kullanır. Demek ki aile projektiftir. P3, $1, \ldots, n$ anları durumunu kontrol etti (@ex:indep-markov-consistent).
:::

Go fonksiyonu `MarkovFamily` bu dağılımları sonlu bir küme üzerinde hesaplar, `Inconsistency` ise iki koşulu test eder.

::: algorithm alg:kext-consistency (Sonlu bir küme üzerindeki bir ailenin tutarlılığını test etme)
```go file=examples/P4/projective/projective.go region=consistency
// Drop returns the image of the law under the map that deletes the
// coordinate i: the masses are summed over the value at the time Times[i].
func (l Law) Drop(i int) Law {
    k := len(l.Times)
    times := slices.Delete(slices.Clone(l.Times), i, i+1)
    p := make([]float64, len(l.P)/l.M)
    for c, mass := range l.P {
        d := digits(c, l.M, k)
        p[index(slices.Delete(d, i, i+1), l.M)] += mass
    }
    return Law{times, l.M, p}
}

// Permute returns the image of the law under the map that puts the
// coordinates in the order perm: the new coordinate j is the old perm[j].
func (l Law) Permute(perm []int) Law {
    k := len(l.Times)
    times := make([]int, k)
    for j, q := range perm {
        times[j] = l.Times[q]
    }
    p := make([]float64, len(l.P))
    e := make([]int, k)
    for c, mass := range l.P {
        d := digits(c, l.M, k)
        for j, q := range perm {
            e[j] = d[q]
        }
        p[index(e, l.M)] += mass
    }
    return Law{times, l.M, p}
}

// Family gives a law on {0, ..., M-1}^J for each list J of distinct times.
type Family func(times []int) Law

// Inconsistency tests a family on the list of times J. It compares the law
// of J with deletions and swaps of the laws of shorter or reordered lists,
// for each coordinate and each pair of neighbours. It returns the largest
// difference of two masses, which is 0 for a consistent family.
func Inconsistency(f Family, times []int) float64 {
    l := f(times)
    worst := 0.0
    cmp := func(a, b Law) {
        for c := range a.P {
            worst = math.Max(worst, math.Abs(a.P[c]-b.P[c]))
        }
    }
    for i := range times {
        if len(times) > 1 {
            cmp(l.Drop(i), f(slices.Delete(slices.Clone(times), i, i+1)))
        }
        if i+1 < len(times) {
            perm := make([]int, len(times))
            for j := range perm {
                perm[j] = j
            }
            perm[i], perm[i+1] = i+1, i
            cmp(l.Permute(perm), f(l.Permute(perm).Times))
        }
    }
    return worst
}

```
:::

::: lean alg:kext-consistency
:::

$\{0, 1, 2\}$ üzerinde, satırları $(0.9, 0.1, 0)$, $(0.2, 0.5, 0.3)$ ve $(0, 0.4, 0.6)$ olan ve $0$'dan başlatılan zinciri alın. $(0, 2, 5)$, $(7, 1, 3, 4)$ ve $(2, 0)$ zaman listelerinde test en çok $10^{-12}$ döndürür. $(1, 2)$ anlarındaki dağılım $(0, 0)$'a $0.81$, $(0, 1)$'e $0.09$ ve $(1, 1)$'e $0.05$ kütlesini verir. Testten geçemeyen bir aile, $\mathbb{P}(1) = 1 / (\lvert J \rvert + 1)$ olan $\lvert J \rvert$ tane bağımsız madenî paranın dağılımıdır. $(4, 0, 9)$ anlarında test $0.1181$ döndürür.

::: check chk:kext-projective
1. $K(s, t) = st$ fonksiyonunun $\mathbb{R}$ üzerinde pozitif yarı tanımlı olduğunu gösterin ve kovaryansı bu olan bir süreç bulun.
2. @eq:kext-remove eşitliğini, her anda $\mathbb{P}(1) = p$ olan iki bağımsız madenî para için kontrol edin.
3. Yukarıdaki zincir için $(1, 2)$'deki dağılımın ikinci değeri $0$ olan kütlelerini toplayın ve $(\mu P^2)(0)$ ile karşılaştırın.
:::
