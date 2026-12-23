---
title: "Spektral yarıçap"
source: content/N7-functional-analysis/08-spectrum/05-sptr-radius.md
source_hash: "6af0268f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A2'de karmaşık bir matrisin $\rho(A)$ [[spectral-radius|spektral yarıçapı]], özdeğerlerinin en büyük modülüdür ve Gelfand formülü onu $\lVert A^k \rVert^{1/k}$'nin limiti olarak hesaplar (@thm:man-gelfand). Bu kısım formülü, karmaşık bir $X \ne \{0\}$ Banach uzayı üzerindeki sınırlı bir $T$ operatörüne genişletir. @thm:sptr-closed-bounded ve @thm:sptr-nonempty gereğince $\sigma(T)$ kompakttır ve boş değildir. Demek ki $T$'nin spektral yarıçapı, yani
$$ r(T) = \max \{ |z| : z \in \sigma(T) \} , $$
sayısı vardır ve $r(T) \le \lVert T \rVert$ olur. $r(T)$ yazıyoruz, çünkü aşağıdaki ispat $\rho$ harfini bir yarıçap için kullanır.

## Bir operatörün polinomları

Karmaşık katsayılı bir $p(z) = c_0 + c_1 z + \dots + c_d z^d$ polinomu için $p(T) = c_0 I + c_1 T + \dots + c_d T^d$ olsun. $p(T)$'nin spektrumu $T$'ninkinden bulunur.

::: proposition prop:sptr-polynomial-mapping (Polinomlar ve spektrum)
Karmaşık katsayılı her $p$ polinomu için şu geçerlidir:
$$ \sigma(p(T)) = p(\sigma(T)) = \{ p(z) : z \in \sigma(T) \} . $$
:::

::: proof
$p$ bir $c$ sabiti ise $p(T) = c I$'dır ve $\sigma(T)$ boş olmadığından iki yan da $\{c\}$'dir. $p$'nin derecesi $d \ge 1$ olsun ve $w \in \mathbb{C}$'yi sabitleyin. $c \ne 0$ ile $p(z) - w = c (z - z_1) \cdots (z - z_d)$ biçiminde çarpanlara ayırın. O zaman şu geçerlidir:
$$ p(T) - w = c \, (T - z_1) \cdots (T - z_d) , $$
ve çarpanlar birbiriyle değişmelidir. Hiçbir $z_j$, $\sigma(T)$ içinde değilse her çarpanın, dolayısıyla çarpımın da sınırlı bir tersi vardır. O zaman $w \notin \sigma(p(T))$ olur.

Şimdi bir $j$ için $z_j \in \sigma(T)$ olsun ve $p(T) - w$'nin sınırlı bir $B$ tersi olduğunu varsayın. $C$, öteki çarpanların çarpımının $c$ katı olmak üzere $p(T) - w = (T - z_j) C = C (T - z_j)$ yazın. O zaman $(T - z_j)(C B) = I$ ve $(B C)(T - z_j) = I$ olur. Demek ki $T - z_j$'nin bir sol tersi ve bir sağ tersi vardır. Bunlar eşittir ve $T - z_j$'nin sınırlı tersi $C B$'dir; bu, $z_j \in \sigma(T)$ ile çelişir. Demek ki, ancak ve ancak bir $z_j \in \sigma(T)$ için $p(z_j) = w$ ise $w \in \sigma(p(T))$ olur.
:::

::: lean prop:sptr-polynomial-mapping
:::

Buna polinomlar için **spektral dönüşüm teoremi** (spectral mapping theorem) denir. Örneğin $\sigma(T^n) = \{ z^n : z \in \sigma(T) \}$'dir. $\sigma(T^n)$, $\lVert T^n \rVert$ yarıçaplı diskin içinde olduğundan, her $z \in \sigma(T)$ için $|z|^n \le \lVert T^n \rVert$ olur.

## Gelfand formülü

::: theorem thm:sptr-gelfand (Gelfand formülü)
$X \ne \{0\}$ karmaşık bir Banach uzayı ve $T \in B(X)$ olsun. O zaman şu geçerlidir:
$$ r(T) = \lim_{n \to \infty} \lVert T^n \rVert^{1/n} = \inf_{n \ge 1} \lVert T^n \rVert^{1/n} . $$
:::

::: proof
Yukarıdaki açıklama gereğince her $n \ge 1$ için $r(T) \le \lVert T^n \rVert^{1/n}$ olur. Demek ki $r(T) \le \inf_n \lVert T^n \rVert^{1/n} \le \liminf_n \lVert T^n \rVert^{1/n}$ olur. Her $\rho > r(T)$ için $\limsup_n \lVert T^n \rVert^{1/n} \le \rho$ olduğunu göstermek kalır.

$x \in X$, $f \in X^*$ ve $n \ge 0$ sabit olsun. Rezolvent kümesi açık $\Omega = \{ z : |z| > r(T) \}$ kümesini içerir. $\Omega$ üzerinde $h(z) = z^{n+1} f(R(z) x)$ olsun. @lem:sptr-cauchy-riemann ve çarpım kuralı gereğince $h$, $\Omega$ üzerinde Cauchy-Riemann denklemlerini sağlar. $r > \lVert T \rVert$ ve $r > \rho$ olsun. $|z| = r$ için @eq:sptr-neumann şu seriyi verir:
$$ h(z) = \sum_{k=0}^{\infty} f(T^k x) \, z^{n-k} , $$
bu seri, $|f(T^k x)| \le \lVert f \rVert \lVert T \rVert^k \lVert x \rVert$ olduğundan çember üzerinde düzgün yakınsar. $z^{n-k}$'nin çember üzerindeki ortalaması $k = n$ için $1$, $k \ne n$ için $0$'dır. Demek ki $h$'nin $r$ yarıçaplı çember üzerindeki ortalaması $f(T^n x)$'tir.

@lem:sptr-cauchy-riemann lemmasının 2. maddesi gereğince $h$'nin $\rho$ yarıçaplı çember üzerindeki ortalaması da $f(T^n x)$'tir. Rezolvent bu çember üzerinde süreklidir, dolayısıyla $C_\rho = \max_{|z| = \rho} \lVert R(z) \rVert$ sonludur. Böylece şu geçerlidir:
$$ |f(T^n x)| \le \rho^{n+1} \max_{|z| = \rho} |f(R(z) x)| \le C_\rho \, \rho^{n+1} \lVert f \rVert \lVert x \rVert . $$
$\lVert f \rVert \le 1$ olan $f$'ler üzerinden en büyük değeri alın. @cor:hahn-separates-points sonucunun karmaşık biçimi (@exr:hahn-complex-real) gereğince bu değer $\lVert T^n x \rVert$'tir, dolayısıyla $\lVert T^n \rVert \le C_\rho \rho^{n+1}$ olur. O zaman $\lVert T^n \rVert^{1/n} \le (C_\rho \rho)^{1/n} \rho \to \rho$ olur.
:::

::: lean thm:sptr-gelfand
:::

Buna Gelfand'ın **spektral yarıçap formülü** (spectral radius formula) denir. Bir matris için bu, @thm:man-gelfand teoremidir ve A2, Kısım 14.6'da verilen söz böylece yerine gelir.

## Kaydırma ve Volterra operatörü

Sağa kaydırma normu korur, dolayısıyla her $n$ için $\lVert S^n \rVert = 1$ ve $r(S) = 1$ olur. Bu, $\sigma(S) = \overline{\mathbb{D}}$ ile uyuşur (@prop:sptr-shift).

::: proposition prop:sptr-volterra ($V$ operatörünün spektrumu)
$L^2[0, 1]$ üzerindeki $V$ Volterra operatörünün özdeğeri yoktur ve $\sigma(V) = \sigma_c(V) = \{0\}$'dır. Demek ki $r(V) = 0$'dır.
:::

::: proof
@prop:bop-volterra-powers gereğince $\lVert V^n \rVert \le 1/n!$'dir ve $(1/n!)^{1/n} \to 0$ olur. @thm:sptr-gelfand gereğince $r(V) = 0$, dolayısıyla $\sigma(V) \subseteq \{0\}$ olur. @thm:sptr-nonempty gereğince $\sigma(V) = \{0\}$'dır. @ex:sptr-volterra-no-eigenvalue, $V$'nin özdeğeri olmadığını gösterir. @prop:bop-volterra-range gereğince görüntü kümesi yoğundur ve $L^2[0, 1]$'in tamamı değildir. Demek ki $0 \in \sigma_c(V)$ olur.
:::

::: lean prop:sptr-volterra
:::

Böylece Bölüm 3'te verilen söz yerine gelir: $\lVert V^n \rVert^{1/n}$'nin limiti $V$'nin spektral yarıçapıdır ve $V$'nin spektrumu $\{0\}$'dır. @fig:sptr-gelfand içindeki resim $\lVert V^n \rVert^{1/n}$ kestirimlerini $\lVert S^n \rVert^{1/n} = 1$ ile karşılaştırıyor. Her $z \ne 0$, $V$'nin rezolvent kümesindedir. Demek ki, @thm:bop-volterra-inverse teoreminin $z = 1/\lambda$ ile bulduğu gibi, $(z - V) f = g$ denkleminin her $g$ için tek bir $f \in L^2[0, 1]$ çözümü vardır.

::: figure fig:sptr-gelfand {fig=n7-sptr-gelfand width=0.75}
$n = 1, \dots, 20$ için, ayrıklaştırılmış bir $V$'den hesaplanan $\lVert V^n \rVert^{1/n}$ kestirimleri (noktalar), @prop:bop-volterra-powers önermesinin $(1/n!)^{1/n}$ sınırı (çizgi) ve sağa kaydırmanın $\lVert S^n \rVert^{1/n} = 1$ sabit kestirimleri (küçük çemberler). $V$ için kestirimler $r(V) = 0$'a doğru azalır ve ilki $\lVert V \rVert = 2/\pi$'dir.
:::

## Kuvvetlerden kestirimler

Formül, bir matrisin spektral yarıçapını kuvvetlerinin normlarından kestirmek için bir yöntem verir.

::: algorithm alg:sptr-radius (Spektral yarıçap için kestirimler)
1. girdi: karmaşık bir $m \times m$ $A$ matrisi ve kuvvetlerin $N$ sayısı
2. $P = A$ olsun
3. $n = 1, \dots, N$ için: normu @alg:sptr-resolvent ile alarak $e_n = \lVert P \rVert^{1/n}$ değerini döndürün ve $P$'nin yerine $P A$ koyun
:::

```go file=examples/N7/spectrum/spectrum.go region=radius
e := make([]float64, nmax)
p := a
for n := 1; n <= nmax; n++ {
    e[n-1] = math.Pow(Norm(p), 1/float64(n))
    p = Mul(p, a)
}
```

$A = \begin{pmatrix} 1/2 & 1 \\ 0 & 1/2 \end{pmatrix}$ için spektral yarıçap $\frac12$'dir. Kestirimler $e_{10} \approx 0.675$, $e_{100} \approx 0.527$ ve $e_{400} \approx 0.508$'dir. Yavaş azalırlar, çünkü $A^n$'nin köşegenin üstündeki elemanı $n \, 2^{1-n}$'dir ve $n^{1/n} \to 1$ yakınsaması yavaştır.

::: check chk:sptr-radius
1. $T = S$ sağa kaydırması için ve $T = M$ için $\sigma(T^2 + T)$'yi bulun.
2. $T$ nilpotent olsun, yani bir $m$ için $T^m = 0$ olsun. $\sigma(T)$'yi bulun.
3. $r(2 S^*)$ ve $r(M)$'yi formülden bulun ve Kısım 8.3'ün spektrumlarıyla karşılaştırın.
:::
