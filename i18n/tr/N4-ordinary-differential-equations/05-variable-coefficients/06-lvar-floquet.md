---
title: Periyodik katsayılar
source: content/N4-ordinary-differential-equations/05-variable-coefficients/06-lvar-floquet.md
source_hash: "76dc1c1b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok sistem periyodik bir kuvvetle sürülür: çömelip kalkarak hızlandırılan bir salıncak, sallanan bir desteğe bağlı bir sarkaç, güneşin periyodik çekimi altındaki ay. Doğrusal yaklaşımda bunlar, periyodik bir matrisle $\mathbf{x}' = A(t)\mathbf{x}$ denklemine götürür. Floquet teoremi, böyle bir sistemin, periyodik bir koordinat değişimi aracılığıyla görülen sabit katsayılı bir sistem olduğunu söyler.

Bu kısımda $A \colon \mathbb{R} \to \mathbb{R}^{n \times n}$ sürekli ve $T > 0$ periyotludur: her $t$ için $A(t + T) = A(t)$. $\Phi(0) = I$ olan esas matris çözümü $\Phi(t) = \Phi(t, 0)$ ile yazarız.

## Monodromi matrisi

$X(t)$ bir temel matris ise $Y(t) = X(t + T)$ de bir temel matristir, çünkü $Y'(t) = A(t + T) X(t + T) = A(t) Y(t)$. $X = \Phi$ için bu, bir periyotluk kaymanın kuralını verir. $\Phi(t + T)$ ve $\Phi(t)\Phi(T)$ temel matrisleri aynı matris denklemini çözer ve $t = 0$ noktasında birbirine eşittir, dolayısıyla
$$ \Phi(t + T) = \Phi(t) M , \qquad M = \Phi(T) . $$ {#eq:lvar-shift}

::: definition def:lvar-monodromy (Monodromi matrisi)
$M = \Phi(T, 0)$ matrisine, $T$-periyotlu @eq:lvar-homogeneous sisteminin **monodromi matrisi** (monodromy matrix) denir.
:::

::: lean def:lvar-monodromy
:::

$\mathbf{x}(0) = \boldsymbol{\xi}$ olan çözüm için $\mathbf{x}(T) = M\boldsymbol{\xi}$ olur ve @eq:lvar-shift gereğince her $k$ tam sayısı için $\mathbf{x}(kT) = M^k \boldsymbol{\xi}$ bulunur. Yani durumu her periyotta bir kez, $0, T, 2T, \dots$ anlarında kaydeden dönüşüm, $M$ doğrusal dönüşümüdür. $0 \le \tau < T$ olmak üzere $t = kT + \tau$ için $\mathbf{x}(t) = \Phi(\tau) M^k \boldsymbol{\xi}$ olur ve $\Phi(\tau)$ ile $\Phi(\tau)^{-1}$ matrisleri $[0, T]$ üzerinde sınırlıdır. Bu yüzden büyük $t$ için bütün çözümlerin davranışı, $M^k$ kuvvetlerinin davranışıdır.

$M$ matrisi başlangıç anına bağlıdır. $\Phi(t, 0)$ yerine $\Phi(t + s, s)$ alınırsa $M_s = \Phi(s, 0) M \Phi(s, 0)^{-1}$ bulunur; bu, $M$'ye benzer bir matristir. Dolayısıyla özdeğerleri, izi ve determinantı $s$'ye bağlı değildir. Abel formülü gereğince
$$ \det M = \exp \int_0^T \operatorname{tr} A(t) \, dt . $$ {#eq:lvar-det-m}

@fig:lvar-monodromy, @sec:lvar-hill kısmında incelenen bir Mathieu denklemi için $M$'yi gösteriyor. $\operatorname{tr} A = 0$ olduğundan $\det M = 1$ olur ve $M$, başlangıç değerlerinin çemberini aynı alana sahip bir elipse taşır.

::: figure fig:lvar-monodromy {fig=n4-lvar-monodromy width=0.6}
Periyodu $\pi$ olan $y'' + (1 - 0.6 \cos 2t) y = 0$ denkleminin, $(y, y')$ düzleminde etki eden monodromi matrisi. Başlangıç değerlerinin birim çemberi (kesikli çizgi) elipse (sürekli çizgi) taşınır. İki doğru $M$'nin özvektörleridir ve köşegenlere yakındır. Çarpanları $-1.594$ ve $-0.627$'dir: bir yön uzar ve ters döner, öbür yön kısalır ve ters döner. Çarpanların çarpımı $1$'dir.
:::

## Bir matrisin logaritması

Sabit bir matris için $M = e^{TA}$ olur. Genel bir $M$'yi bu biçimde yazmak için bir logaritmaya ihtiyacımız var. Bir matrisin logaritması A2'de yoktur, ama Jordan biçimi bir logaritma verir.

::: lemma lem:lvar-log (Tersinir bir matrisin logaritması)
Her tersinir karmaşık $n \times n$ $M$ matrisi için $e^C = M$ olan bir karmaşık $C$ matrisi vardır.
:::

::: proof
@cor:jor-complex gereğince, bir $J$ Jordan matrisi için $M = S J S^{-1}$ olur. $e^{L} = J$ ise $e^{S L S^{-1}} = S e^{L} S^{-1} = M$ olur. Blok köşegen bir matrisin üsteli, blokların üstellerinden oluşan blok köşegen matristir. Bu yüzden tek bir $J_k(\lambda) = \lambda I + N$ Jordan bloğunun logaritmasını bulmak yeter; burada $N^k = 0$. $M$ tersinir olduğundan $\lambda \ne 0$.

$K = N/\lambda$ olmak üzere $J_k(\lambda) = \lambda (I + K)$ yazın; böylece $K^k = 0$. $\ln \lambda$, $e^{\ln \lambda} = \lambda$ olan herhangi bir karmaşık sayı olsun ve
$$ L = (\ln \lambda) I + \sum_{j=1}^{k-1} \frac{(-1)^{j+1}}{j} K^j , $$
olsun. Bu, $\ln(1 + x)$ serisinde $x$ yerine $K$ konulmuş hâlidir ve $K^k = 0$ olduğundan sonlu biter. $L$'nin iki parçası değişmelidir, bu yüzden $e^L = \lambda \, e^{P(K)}$ olur; burada $P(x) = \sum_{j=1}^{k-1} (-1)^{j+1} x^j / j$. $\exp(\ln(1 + x)) = 1 + x$ kuvvet serisi $|x| < 1$ için geçerlidir, dolayısıyla $e^{P(x)}$ kuvvet serisi $x^{k-1}$ terimine kadar $1 + x$ ile örtüşür. $P(K)$'nın sabit terimi olmadığından $e^{P(K)} = \sum_{m < k} P(K)^m / m!$ sonlu bir toplamdır ve $e^{P(x)}$'in $k - 1$ dereceye kadar olan polinomunda $x$ yerine $K$ konulmuş hâlidir. $K$'nın daha yüksek kuvvetlerinin hepsi sıfırdır. Böylece $e^{P(K)} = I + K$ ve $e^L = \lambda(I + K) = J_k(\lambda)$ olur.
:::

Gerçek bir matrisin gerçek bir logaritması olmak zorunda değildir. $M = \operatorname{diag}(-1, 2)$ için $e^C = M$ denkleminin gerçek bir $C$ çözümü yoktur, çünkü $\det e^C = e^{\operatorname{tr} C} > 0$. Bu yüzden karmaşık matrislere izin veririz. $M$ gerçek ve tersinir olduğunda $M^2$'nin her zaman gerçek bir logaritması olduğu gösterilebilir [@teschl2012, Kısım 3.6]. Dolayısıyla $T$ yerine $2T$ periyodu alınırsa aşağıdaki her şey $\mathbb{R}$ üzerinde yapılabilir.

## Floquet teoremi

::: theorem thm:lvar-floquet (Floquet teoremi)
Şu eşitliği sağlayan, $e^{TB} = M$ olan bir $B \in \mathbb{C}^{n \times n}$ matrisi ile her $t$ için tersinir, $T$ periyotlu ve $C^1$ sınıfından bir $P \colon \mathbb{R} \to \mathbb{C}^{n \times n}$ fonksiyonu vardır:
$$ \Phi(t) = P(t) \, e^{tB} \qquad \text{şu değerlerin her biri için: } t \in \mathbb{R} . $$ {#eq:lvar-floquet}
:::

::: proof
@lem:lvar-log gereğince $e^C = M$ olan bir $C$ matrisi vardır. $B = C/T$ ve $P(t) = \Phi(t) e^{-tB}$ olsun. Bu durumda $P$, $C^1$ sınıfındandır ve tersinirdir; @eq:lvar-floquet de sağlanır. $e^{-(t + T)B} = e^{-TB} e^{-tB} = M^{-1} e^{-tB}$ olduğundan @eq:lvar-shift şunu verir:
$$ P(t + T) = \Phi(t) M M^{-1} e^{-tB} = P(t) . $$
:::

$P(t)$ çarpanı sınırlıdır ve tersi de sınırlıdır; dolayısıyla çözümlerin büyümesi $e^{tB}$'nin büyümesidir. $\mathbf{y} = P(t)^{-1}\mathbf{x}$ yeni koordinatlarında sistem $\mathbf{y}' = B\mathbf{y}$ olur (@exr:lvar-lyapunov-change). İspat $B$'yi ya da $P$'yi kapalı biçimde vermez: $M$'ye ihtiyacımız vardır ve $M$, sistemi bir periyot boyunca çözerek bulunur.

## Çarpanlar ve üsler

::: definition def:lvar-floquet-multiplier (Floquet çarpanları ve üsleri)
Monodromi matrisinin her $\rho$ özdeğerine periyodik sistemin bir **Floquet çarpanı** (Floquet multiplier) denir. $e^{\mu T} = \rho$ olan bir $\mu$ karmaşık sayısına $\rho$'ya ait bir **Floquet üssü** (Floquet exponent) denir.
:::

::: lean def:lvar-floquet-multiplier
:::

Üsler yalnızca $2\pi i/T$'nin katları farkıyla belirlidir, ama gerçek kısımları $\frac1T \ln |\rho|$ belirlidir. $e^{TB} = M$ olduğundan @thm:lvar-floquet teoremindeki $B$ matrisinin özdeğerleri üslerdir. @eq:lvar-det-m gereğince çarpanların çarpımı $\exp \int_0^T \operatorname{tr} A$ olur; üslerin toplamı ise $2\pi i/T$'nin bir katı farkıyla $\frac1T \int_0^T \operatorname{tr} A$ olur.

::: proposition prop:lvar-floquet-solution (Floquet çözümleri)
$\rho = e^{\mu T}$, özvektörü $\mathbf{v}$ olan bir çarpan olsun. $\mathbf{x}(t) = \Phi(t)\mathbf{v}$ çözümü $\mathbf{x}(t + T) = \rho \, \mathbf{x}(t)$ eşitliğini sağlar ve
$$ \mathbf{x}(t) = e^{\mu t} \mathbf{p}(t) $$
yazılabilir; burada $\mathbf{p}$ periyodu $T$ olan bir fonksiyondur. Özellikle, $1$ çarpanı periyodu $T$ olan bir çözüm, $-1$ çarpanı ise periyodu $2T$ olan bir çözüm verir.
:::

::: proof
@eq:lvar-shift gereğince $\mathbf{x}(t + T) = \Phi(t) M \mathbf{v} = \rho \Phi(t)\mathbf{v} = \rho \, \mathbf{x}(t)$. $\mathbf{p}(t) = e^{-\mu t}\mathbf{x}(t)$ olsun. Bu durumda $\mathbf{p}(t + T) = e^{-\mu t} e^{-\mu T} \rho \, \mathbf{x}(t) = \mathbf{p}(t)$. $\rho = -1$ için $\mathbf{x}(t + 2T) = \mathbf{x}(t)$ olur.
:::

::: lean prop:lvar-floquet-solution
:::

@fig:lvar-floquet, gerçek bir $\rho > 1$ çarpanına sahip bir Floquet çözümünü gösteriyor: periyodik bir fonksiyon çarpı büyüyen bir üstel.

::: figure fig:lvar-floquet {fig=n4-lvar-floquet width=0.75}
$y(0) = 1$ ve $y'(0) = 0.447$ olan $y'' + (-0.2 - \cos 2t) y = 0$ denkleminin Floquet çözümü; bu başlangıç değeri, monodromi matrisinin $\rho = 2.531$ çarpanına ait bir özvektördür. Sürekli eğri $[0, 3\pi]$ üzerinde $y(t)$'dir. Kesikli eğri, $\mu = \frac1\pi \ln 2.531 = 0.296$ için $p(t) = e^{-\mu t} y(t)$ eğrisidir ve periyodu $\pi$'dir. Noktalı çizgiler periyotları işaretler.
:::

## Çarpanlardan kararlılık

::: proposition prop:lvar-multiplier-stability (Çarpanlardan kararlılık) {lean="none: the proof needs the Jordan normal form of the monodromy matrix, which this library has not stated yet"}
$T$-periyotlu @eq:lvar-homogeneous sistemi için:

1. Bütün çözümler, ancak ve ancak bütün çarpanlar $|\rho| < 1$ koşulunu sağlıyorsa $t \to \infty$ iken $\mathbf{0}$'a yakınsar.
2. Bütün çözümler, ancak ve ancak bütün çarpanlar $|\rho| \le 1$ koşulunu sağlıyorsa ve $|\rho| = 1$ olan her çarpanın yalnızca boyutu $1$ olan Jordan blokları varsa $[0, \infty)$ üzerinde sınırlıdır.
3. Bir çarpan $|\rho| > 1$ koşulunu sağlıyorsa, $\lVert \mathbf{x}(kT) \rVert = |\rho|^k \lVert \mathbf{x}(0) \rVert \to \infty$ olan bir çözüm vardır.
:::

::: proof
@def:lvar-monodromy tanımından sonraki açıklama gereğince bir çözüm, ancak ve ancak $M^k \boldsymbol{\xi}$ dizisi sınırlıysa (sırasıyla $\mathbf{0}$'a yakınsıyorsa) $[0, \infty)$ üzerinde sınırlıdır (sırasıyla $\mathbf{0}$'a yakınsar). Yani bütün çözümler, ancak ve ancak $M^k$ kuvvetleri sınırlıysa (sırasıyla $0$'a yakınsıyorsa) sınırlıdır (sırasıyla hepsi $\mathbf{0}$'a yakınsar). $M = S J S^{-1}$ yazın (@cor:jor-complex). @prop:jor-power gereğince $J_m(\rho)^k$ matrisinin elemanları, $0 \le j < m$ için $\binom{k}{j} \rho^{k-j}$'dir. $|\rho| < 1$ iken bunlar her $j$ için $0$'a yakınsar; bu, @cor:jor-stability sonucunun 2. maddesiyle birlikte madde 1'i verir. $|\rho| = 1$ iken $m = 1$ için sınırlı kalırlar, $m \ge 2$ için $k \rho^{k-1}$ elemanı sınırsızdır. $|\rho| > 1$ iken $\rho^k$ köşegen elemanları sınırsızdır. Bu, madde 2'yi verir. Madde 3 için, @prop:lvar-floquet-solution önermesindeki, $\mathbf{x}(kT) = \rho^k \mathbf{x}(0)$ olan çözümü alın.
:::

Sabit bir $A$ matrisi için çarpanlar, $A$'nın $\lambda$ özdeğerleri için $e^{T\lambda}$'dır ve ancak ve ancak $\operatorname{Re} \lambda < 0$ ise $|e^{T\lambda}| < 1$ olur. Dondurulmuş her $A(t)$ matrisinin özdeğerlerinin gerçek kısımları negatifse periyodik sistemin kararlı olduğu sonucuna varmak cazip gelir. Sonraki örnek bunun yanlış olduğunu gösterir.

::: example ex:lvar-frozen (Kararlı dondurulmuş matrisler, kararsız sistem)
$c = \cos t$, $s = \sin t$ olsun ve şu matrisi ele alalım:
$$ A(t) = \begin{bmatrix} -1 + \frac32 c^2 & 1 - \frac32 cs \\ -1 - \frac32 cs & -1 + \frac32 s^2 \end{bmatrix} , $$
Bu matrisin periyodu $\pi$'dir. Her $t$ için $\operatorname{tr} A(t) = -\frac12$ ve $\det A(t) = \frac12$ olur, dolayısıyla $A(t)$'nin özdeğerleri $\frac14(-1 \pm i\sqrt7)$'dir ve gerçek kısımları $-\frac14$'tür. Ama doğrudan bir hesap şunların çözüm olduğunu gösterir:
$$ \mathbf{x}_1(t) = e^{t/2} \begin{bmatrix} -\cos t \\ \sin t \end{bmatrix} , \qquad \mathbf{x}_2(t) = e^{-t} \begin{bmatrix} \sin t \\ \cos t \end{bmatrix} $$
Birincisi büyür. $\mathbf{x}_1(\pi) = -e^{\pi/2}\mathbf{x}_1(0)$ ve $\mathbf{x}_2(\pi) = -e^{-\pi}\mathbf{x}_2(0)$ olduğundan çarpanlar $-e^{\pi/2} = -4.810$ ve $-e^{-\pi} = -0.043$'tür. Çarpımları $e^{-\pi/2} = \exp \int_0^\pi \operatorname{tr} A$'dır; @eq:lvar-det-m de bunu söyler.
:::

Demek ki çarpanlar bütün periyottan hesaplanmalıdır. Genel olarak bu, sayısal bir çözüm gerektirir.

::: algorithm alg:lvar-monodromy (Monodromi matrisi)
1. girdi: periyodu $T$ olan $A$ matris fonksiyonu, $n$ boyutu, $N$ adım sayısı
2. $X = I$ ve $h = T/N$ olsun
3. $k = 0, 1, \dots, N - 1$ için: $X' = A(t)X$ denklemi için $t = kh$ anından klasik Runge-Kutta yönteminin bir adımını yapın
4. $M = \Phi(T, 0)$ matrisinin bir yaklaşığı olan $X$'i döndürün
:::

`examples/N4/floquet/floquet.go` dosyasındaki `floquet` paketinin `Monodromy` fonksiyonu, @alg:foe-rk4 adımını $X$ matrisine uygular:

```go file=examples/N4/floquet/floquet.go region=monodromy
x := make([][]float64, n)
for i := range x {
    x[i] = make([]float64, n)
    x[i][i] = 1
}
h := period / float64(steps)
for k := 0; k < steps; k++ {
    t := float64(k) * h
    k1 := mul(a(t), x)
    k2 := mul(a(t+h/2), add(x, h/2, k1))
    k3 := mul(a(t+h/2), add(x, h/2, k2))
    k4 := mul(a(t+h), add(x, h, k3))
    for i := range x {
        for j := range x[i] {
            x[i][j] += h / 6 * (k1[i][j] + 2*k2[i][j] + 2*k3[i][j] + k4[i][j])
        }
    }
}
return x
```

Sonucun hatası, @thm:dep-global-error gereğince $h^4$ mertebesindedir. Paketin testleri yukarıdaki örneği kontrol eder: $2000$ adımla hesaplanan $M$'nin izi $-e^{\pi/2} - e^{-\pi}$ değeriyle $10^{-8}$ hassasiyetinde, determinantı da $e^{-\pi/2}$ değeriyle $10^{-10}$ hassasiyetinde örtüşür.

::: check chk:lvar-floquet
1. Periyodu $2\pi$ olan $x' = (1 + \cos t) x$ denkleminin monodromi matrisi ve çarpanları nelerdir?
2. $\mathbb{R}^2$ içinde periyodu $T$ olan bir sistemin çarpanları $\frac12$ ve $3$'tür. Sıfır çözümü kararlı mıdır? $\mathbf{0}$'a yakınsayan bir çözüm var mıdır?
3. Monodromi matrisinin izi neden başlangıç anına bağlı değildir?
:::
