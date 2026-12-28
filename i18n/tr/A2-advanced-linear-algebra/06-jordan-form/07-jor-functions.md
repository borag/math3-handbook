---
title: Kuvvetler, üstel fonksiyonlar ve kararlılık
source: content/A2-advanced-linear-algebra/06-jordan-form/07-jor-functions.md
source_hash: "c467862d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1'de köşegenleştirilebilir bir $A$ için $x' = Ax$ ve $u_{k+1} = Au_k$ sistemleri çözüldü ve kusurlu bir matrisin $t e^{\lambda t}$ gibi terimler verdiği duyuruldu (@rem:eig-jordan). Jordan biçimi bu terimleri genel olarak verir. $A = S J S^{-1}$ ise $A^m = S J^m S^{-1}$ ve $e^{tA} = S e^{tJ} S^{-1}$ olur. Bunun gerekçesi @thm:exp-diagonal ile aynıdır. Bir blok köşegen matrisin kuvveti ya da üsteli, blokların kuvvetlerinden ya da üstellerinden oluşan blok köşegen matristir. Bu yüzden bunları tek bir $J_k(\lambda) = \lambda I + N$ bloğu için bilmek yeterlidir. Burada $N = N_k$'dir.

$\lambda I$ ve $N$ matrisleri değişmelidir. $N^j$ matrisinin $(i, i + j)$ elemanları bir, diğer elemanları sıfırdır ve $N^k = 0$'dır. Bu yüzden binom teoremi uygulanır ve toplam $k$ terimden sonra durur.

::: proposition prop:jor-power (Bir Jordan bloğunun kuvvetleri) {lean="none: this library has not stated it yet: the proof is the binomial theorem for the commuting matrices lambda I and N"}
$m \geq 0$ için şu eşitlik vardır:
$$ J_k(\lambda)^m = \sum_{j=0}^{k-1} \binom{m}{j} \lambda^{m-j} N^j . $$
Yani $J_k(\lambda)^m$ matrisinin $(i, i + j)$ elemanı $\binom{m}{j} \lambda^{m-j}$'dir. Burada $j > m$ için $\binom{m}{j} = 0$'dır ve köşegenin altındaki elemanlar $0$'dır.
:::

Örneğin şu eşitlik vardır:
$$ J_3(\lambda)^m = \begin{bmatrix} \lambda^m & m \lambda^{m-1} & \binom{m}{2} \lambda^{m-2} \\ 0 & \lambda^m & m \lambda^{m-1} \\ 0 & 0 & \lambda^m \end{bmatrix}. $$

::: theorem thm:jor-exp-block (Bir Jordan bloğunun üsteli) {lean="none: Mathlib has the matrix exponential, but not its value on a Jordan block"}
Her gerçek $t$ için şu eşitlik vardır:
$$ e^{t J_k(\lambda)} = e^{\lambda t} \sum_{j=0}^{k-1} \frac{t^j}{j!} N^j = e^{\lambda t} \begin{bmatrix} 1 & t & \frac{t^2}{2!} & \cdots & \frac{t^{k-1}}{(k-1)!} \\ & 1 & t & \ddots & \vdots \\ & & \ddots & \ddots & \frac{t^2}{2!} \\ & & & 1 & t \\ & & & & 1 \end{bmatrix}. $$
:::

::: proof
$t\lambda I$ ve $tN$ matrisleri değişmelidir, bu yüzden $e^{t\lambda I + tN} = e^{t\lambda I} e^{tN}$ olur (@pit:dyn-exp-sum). İlk çarpan $e^{\lambda t} I$'dir. $e^{tN}$ serisinde $j \geq k$ olan her terim $0$'dır, çünkü $N^k = 0$'dır. Geriye kalan, sonlu toplamdır.
:::

$e^{tJ}$ matrisinin ana köşegenin $j$ basamak üstündeki köşegende bulunan her elemanı $t^j e^{\lambda t} / j!$'dir. Bu yüzden $e^{tJ_k(\lambda)}$ için yazılan program bu $k$ sayıyı, her birini bir öncekinden bularak hesaplar ve köşegenler boyunca kopyalar.

::: algorithm alg:jor-exp-block (Bir Jordan bloğunun üsteli)
1. $c_0 = e^{\lambda t}$ olsun
2. $j = 1, \dots, k - 1$ için $c_j = c_{j-1} \cdot t / j$ olsun
3. her $i \leq j'$ için $(i, j')$ elemanını $c_{j' - i}$ yapın, diğer elemanları $0$ yapın
:::

```go file=examples/A2/jordan/jordan.go region=expblock
c := make([]float64, n) // c[k] = t^k e^(λt) / k!
c[0] = math.Exp(lambda * t)
for k := 1; k < n; k++ {
    c[k] = c[k-1] * t / float64(k)
}
e := make([][]float64, n)
for i := range n {
    e[i] = make([]float64, n)
    for j := i; j < n; j++ {
        e[i][j] = c[j-i]
    }
}
```

`examples/A2/jordan` içindeki test, sonucu @eq:dyn-exp serisinin kısmi toplamlarıyla karşılaştırır. @fig:jor-exp-entries içindeki resim, $\lambda = -1$ için bu elemanları çizer. Her biri önce yükselir, çünkü $t^j$ çarpanı büyür, sonra $0$'a düşer, çünkü $e^{-t}$ baskın çıkar.

::: figure fig:jor-exp-entries {fig=a2-jor-exp-entries width=0.8}
$e^{t J_4(-1)}$ matrisinin $t^j e^{-t} / j!$ elemanları, $j = 0, 1, 2, 3$ için. $j$ için eleman en büyük değerini $t = j$ noktasında alır. Dördü de $0$'a yakınsar.
:::

::: example ex:jor-degenerate-node (Dejenere düğüm)
$x' = J_2(\lambda) x$ sistemi için, yani $x_1' = \lambda x_1 + x_2$ ve $x_2' = \lambda x_2$ için, teorem şunu verir:
$$ x(t) = e^{\lambda t} \begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix} x(0), \qquad x_1(t) = e^{\lambda t} (x_1(0) + t\, x_2(0)), \quad x_2(t) = e^{\lambda t} x_2(0). $$
$\lambda < 0$ için her çözüm $0$'a yakınsar ve $x_1$ ekseninin dışından başlayan her çözüm bu eksene teğet olarak gelir. Bu eksen, özvektörlerin tek doğrusudur. Bu, @fig:jor-degenerate-node içindeki dejenere düğümdür. İki katlı bir $\lambda < 0$ özdeğeri olan köşegenleştirilebilir bir matriste $e^{tA} = e^{\lambda t} I$ olur ve çözümler $0$'a doğrudan gider.
:::

::: figure fig:jor-degenerate-node {fig=a2-jor-degenerate-node width=0.6}
$x' = J_2(-1)x$ sisteminin çözümleri. Özvektörlerin tek bir doğrusu vardır: $x_1$ ekseni. Bu eksenin dışındaki her çözüm döner ve $0$'a eksene teğet olarak gelir.
:::

$J^m$ ve $e^{tJ}$ matrislerinin elemanları her matris için kararlılık testini verir. A1 bunu yalnızca köşegenleştirilebilir matrisler için ispatlamıştı (@prop:stability).

::: corollary cor:jor-stability (Her matris için kararlılık) {lean="none: the proof needs the exponential of a Jordan block and the Jordan form of A, and it is long"}
$A$, gerçek ya da karmaşık bir $n \times n$ matris olsun.

1. $x' = Ax$ sistemi ancak ve ancak $A$'nın her özdeğerinin gerçek kısmı negatif ise kararlıdır.
2. $u_{k+1} = Au_k$ yinelemesi ancak ve ancak $A$'nın her özdeğeri için $|\lambda| < 1$ ise kararlıdır. Bu durumda $A^m \to 0$'dır.
:::

::: proof
$\mathbb{C}$ üzerinde $A = S J S^{-1}$ yazalım (@cor:jor-complex). O zaman ancak ve ancak $e^{tJ} \to 0$ ise $e^{tA} \to 0$ olur, ancak ve ancak $J^m \to 0$ ise $A^m \to 0$ olur.

Madde 1. Her özdeğerin $\operatorname{Re} \lambda < 0$ olduğunu varsayalım. $e^{tJ}$ matrisinin elemanları $0$ ya da $t^j e^{\lambda t} / j!$'dir ve $t \to \infty$ iken $|t^j e^{\lambda t}| = t^j e^{t \operatorname{Re} \lambda} \to 0$'dır. Yani $e^{tA} \to 0$ olur ve her $e^{tA} x_0$ çözümü $0$'a yakınsar (@thm:linear-ode). Tersine, $v \neq 0$ ve $\operatorname{Re} \lambda \geq 0$ için $A v = \lambda v$ olsun. O zaman $e^{\lambda t} v$ bir çözümdür ve $|e^{\lambda t}| \geq 1$ olduğundan $0$'a yakınsamaz. $A$ gerçek, $v$ gerçek değilse $e^{\lambda t} v$ çözümünün gerçek ve sanal kısımları gerçek çözümlerdir ve bunların en az biri $0$'a yakınsamaz.

Madde 2. Her $|\lambda| < 1$ olsun. $J^m$ matrisinin bir elemanı $0$ ya da $j < n$ için $\binom{m}{j} \lambda^{m-j}$'dir ve $\binom{m}{j} |\lambda|^{m-j} \leq m^j |\lambda|^{m-j} \to 0$ olur, çünkü oranı $1$'den küçük bir geometrik dizi $m$'nin her kuvvetine baskın çıkar. Yani $A^m \to 0$'dır. Tersine, $|\lambda| \geq 1$ iken $Av = \lambda v$ ise $u_m = \lambda^m v$ dizisi $0$'a yakınsamaz.
:::

Jordan biçimi limiti değil, hızı değiştirir. Çözümler $t^{k-1} e^{t \operatorname{Re} \lambda}$ gibi azalır. Burada $k$, en büyük bloğun boyutudur ve büyük bir blok, çözümün azalmadan önce uzun süre büyümesine yol açabilir (@fig:jor-exp-entries). $\operatorname{Re} \lambda = 0$ olan bir özdeğer için $1$ boyutlu bir blok sınırlı çözümler verir, $2$ ya da daha büyük boyutlu bir blok ise $t^{k-1}$ gibi büyüyen çözümler verir.

::: proposition prop:jor-det-exp (Bir üstelin determinantı) {lean="none: Mathlib has the matrix exponential, but not the formula that its determinant is the exponential of the trace"}
Her $A$ karmaşık $n \times n$ matrisi için $\det e^A = e^{\operatorname{tr} A}$'dır. Özel olarak $e^A$ tersinirdir.
:::

::: proof
$A = S J S^{-1}$ yazalım. O zaman $e^A = S e^J S^{-1}$ olur, yani $\det e^A = \det e^J$'dir. @thm:jor-exp-block gereğince ($t = 1$ için) $e^J$ üst üçgen bir matristir ve köşegen elemanları $e^{\lambda_1}, \dots, e^{\lambda_n}$'dir. Burada $\lambda_i$'ler, $A$'nın katlılıklarıyla sayılan özdeğerleridir. Yani $\det e^J = e^{\lambda_1 + \dots + \lambda_n} = e^{\operatorname{tr} J} = e^{\operatorname{tr} A}$ olur, çünkü benzer matrislerin izi aynıdır.
:::

## Gerçek Jordan biçimi

Gerçek olmayan bir özdeğere sahip gerçek bir matrisin, @def:jor-form anlamında gerçek bir Jordan biçimi yoktur, çünkü biçiminde gerçek olmayan elemanlar vardır. A1 bunu $2 \times 2$ matrisler için, $C = \begin{bmatrix} a & -b \\ b & a \end{bmatrix}$ dönme ve ölçekleme bloğuyla çözmüştü (@prop:eig-real-form). Aynı fikir her blok için işler.

::: definition def:jor-real-form (Gerçek Jordan bloğu, gerçek Jordan biçimi) {lean="none: this library has only the real Jordan block, not the real Jordan form"}
$a, b$ gerçek sayılar, $b \neq 0$, $C = \begin{bmatrix} a & -b \\ b & a \end{bmatrix}$ ve $k \geq 1$ olsun. Blok köşegeninde $C$'nin $k$ kopyası, her $(i, i+1)$ blok konumunda $I_2$ ve başka yerlerde $0$ bulunan $2k \times 2k$ $C_k(a, b)$ matrisine **gerçek Jordan bloğu** (real Jordan block) denir. Blokları, $\lambda$ gerçek olmak üzere $J_k(\lambda)$ Jordan blokları ve $C_k(a, b)$ gerçek Jordan blokları olan blok köşegen matrise **gerçek Jordan biçimi** (real Jordan form) denir.
:::

::: theorem thm:jor-real (Gerçek Jordan biçimi) {lean="none: Mathlib has no real Jordan form"}
Her $A$ gerçek kare matrisi, gerçek bir tersinir matrisle, gerçek bir Jordan biçimine benzerdir. $A$'nın karmaşık Jordan biçimindeki her $J_k(a - bi)$ ve $J_k(a + bi)$ blok çifti tek bir $C_k(a, b)$ bloğu olur.
:::

::: proof
$A$ gerçek olduğundan, eşlenik alma $A - \lambda I$'nın bir $v_1, \dots, v_k$ zincirini $A - \bar\lambda I$'nın bir $\bar{v}_1, \dots, \bar{v}_k$ zincirine gönderir ve $G_\lambda$'yı $G_{\bar\lambda}$ üzerine gönderir. Bu yüzden, $\bar \lambda$ için zincirlerin $\lambda$ için zincirlerin eşlenikleri olduğu ve gerçek özdeğerler için zincirlerin gerçek olduğu bir Jordan tabanı seçebiliriz. $\lambda = a - bi$ olan bir çift için $v_j = x_j + i y_j$ yazalım. $A v_j = \lambda v_j + v_{j-1}$ denklemi gerçek ve sanal kısımlarına ayrılır ve şunu verir:
$$ A x_j = a x_j + b y_j + x_{j-1}, \qquad A y_j = -b x_j + a y_j + y_{j-1}. $$
Yani $x_1, y_1, \dots, x_k, y_k$ vektörlerinde $A$'nın matrisi $C_k(a, b)$'dir. Bu $2k$ vektör, iki zincirin gerdiği karmaşık uzayı gerer, çünkü $x_j = (v_j + \bar{v}_j)/2$ ve $y_j = (v_j - \bar{v}_j)/(2i)$'dir. Yani yeni liste hâlâ $\mathbb{C}^n$'nin bir tabanıdır ve vektörleri gerçektir. $\mathbb{C}$ üzerinde bağımsız olan gerçek bir liste $\mathbb{R}$ üzerinde de bağımsızdır, bu yüzden $\mathbb{R}^n$'nin bir tabanıdır.
:::

$C_k(a, b)$ bloğu için $x' = Ax$ sisteminin çözümleri, @prop:dyn-rotation önermesindeki sarmalı $t^j$ çarpanlarıyla birleştirir. @fig:jor-real-blocks içindeki resim $k = 2$ durumunu gösterir.

::: figure fig:jor-real-blocks {fig=a2-jor-real-blocks panels=2 width=1.0}
Solda: $C_2(a, b)$ gerçek Jordan bloğunun deseni. Köşegende iki dönme ve ölçekleme bloğu $C$ ve onların üstünde $I_2$ vardır. Sağda: $x(0) = e_3$ olmak üzere $x' = C_2(-0.3, 2)\,x$ çözümünün ilk iki koordinatı. $t e^{-0.3 t}$ çarpanı sarmalı önce büyütür, sonra $0$'a küçültür.
:::

::: check chk:jor-functions
$J_2(\lambda)^{10}$ ve $e^{t J_2(0)}$ matrislerini hesaplayın. $x' = J_2(0) x$ kararlı mıdır? Çözümleri sınırlı mıdır?
:::
