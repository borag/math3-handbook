---
title: "Açılımlar"
source: content/N24-integral-equations/03-hilbert-schmidt-kernels/02-hske-expansion.md
source_hash: "2f843307"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım N7'nin açılımlarını çekirdekler için yazar. Bütün bölümde $I$ ve $J$ sınırlı kapalı aralıklardır, $y$, $I$'nın içinde ve $x$, $J$'nin içindedir. $K \colon L^2(I) \to L^2(J)$ operatörünün çekirdeği $k \in L^2(J \times I)$'dır. $\langle f, g \rangle = \int \overline{f} g$ iç çarpımı, N7'de olduğu gibi, ikinci yerde doğrusaldır. Demek ki $K^* \colon L^2(J) \to L^2(I)$ eşleniği $(K^* g)(y) = \int_J \overline{k(x, y)} \, g(x) \, dx$'tir.

@thm:cst-hilbert-schmidt-kernel gereğince böyle operatörler Hilbert-Schmidt operatörlerinin ta kendisidir ve $\lVert K \rVert_{\mathrm{HS}} = \lVert k \rVert$'dir. N7 bunu $I = J = [0, 1]$ için ifade eder. Genel durum buradan çıkar, çünkü $I = [a, a + |I|]$ için $f \mapsto \sqrt{|I|} \, f(a + |I| t)$, $L^2(I)$'dan $L^2[0, 1]$'e üniter bir dönüşümdür. Demek ki $K$ kompakttır ve $s_1 \ge s_2 \ge \cdots > 0$ tekil değerleri vardır. Bunlar sonlu sayıda olabilir; sonsuz sayıdaysa $s_n \to 0$ olur. $e_n \in L^2(I)$, $K^* K e_n = s_n^2 e_n$ koşulunu sağlayan ortonormal fonksiyonlar olsun ve $\tilde e_n = K e_n / s_n \in L^2(J)$ olsun. Schmidt açılımı (@thm:cst-schmidt) şunu söyler:
$$ K f = \sum_n s_n \, \langle e_n, f \rangle \, \tilde e_n , \qquad K e_n = s_n \tilde e_n , \qquad K^* \tilde e_n = s_n e_n . $$ {#eq:hske-schmidt-operator}

::: proposition prop:hske-kernel-expansion (Tekil değer açılımı) {lean="none: the library has no integral operators with a kernel in L2 and no Schmidt expansion"}
$k \in L^2(J \times I)$ olsun ve $s_n$, $e_n$ ve $\tilde e_n$ yukarıdaki gibi olsun.

1. $L^2(J \times I)$ içinde şu geçerlidir:
$$ k(x, y) = \sum_n s_n \, \tilde e_n(x) \, \overline{e_n(y)} , \qquad \lVert k \rVert^2 = \sum_n s_n^2 , \qquad \Big\lVert k - \sum_{n \le N} s_n \tilde e_n \overline{e_n} \Big\rVert^2 = \sum_{n > N} s_n^2 . $$ {#eq:hske-expansion}
2. $L^2(J \times I)$ içinde, ortonormal $a_n \in L^2(J)$ fonksiyonları, ortonormal $b_n \in L^2(I)$ fonksiyonları ve $t_1 \ge t_2 \ge \cdots > 0$ sayılarıyla $k = \sum_n t_n \, a_n(x) \, \overline{b_n(y)}$ olsun. O zaman bütün $n$'ler için $t_n = s_n$'dir.
3. $k$ sürekli ise bütün $e_n$ ve $\tilde e_n$'ler sürekli alınabilir. O zaman her $f \in L^2(I)$ için $K f = \sum_n s_n \langle e_n, f \rangle \tilde e_n$ serisi $J$ üzerinde mutlak ve düzgün yakınsar.
:::

::: proof
*Madde 1.* Fubini teoremi gereğince $w_n(x, y) = \tilde e_n(x) \overline{e_n(y)}$ çarpımları $L^2(J \times I)$ içinde ortonormaldir. @prop:cst-hs-compact gereğince $\sum s_n^2 = \lVert K \rVert_{\mathrm{HS}}^2 = \lVert k \rVert^2 < \infty$'dur. Demek ki $h = \sum s_n w_n$, $L^2(J \times I)$ içinde yakınsar. $H$, çekirdeği $h$ olan operatör olsun. Çekirdeği $w_n$ olan operatör $f \mapsto \langle e_n, f \rangle \tilde e_n$'dir ve $\lVert H - \sum_{n \le N} s_n \langle e_n, \cdot \rangle \tilde e_n \rVert \le \lVert h - \sum_{n \le N} s_n w_n \rVert \to 0$ olur. Demek ki her $f$ için $H f = \sum s_n \langle e_n, f \rangle \tilde e_n = K f$'dir. Aynı operatörün iki çekirdeği hemen her yerde eşittir (@thm:cst-hilbert-schmidt-kernel), dolayısıyla $k = h$'dir. Öteki iki formül, ortonormal $w_n$'ler için Parseval özdeşliğidir.

*Madde 2.* Madde 1'deki gibi $K f = \sum t_n \langle b_n, f \rangle a_n$ ve $K^* g = \sum t_n \langle a_n, g \rangle b_n$'dir. Demek ki $K^* K f = \sum t_n^2 \langle b_n, f \rangle b_n$'dir. Böylece $K^* K b_n = t_n^2 b_n$ olur ve bütün $b_n$'lere ortogonal olan her $f$ için $K^* K f = 0$ olur. Böyle bir öz-eşlenik operatörün sıfırdan farklı özdeğerleri, katlılıklarıyla sayılmak üzere, $t_n^2$'lerdir ve başka yoktur.

*Madde 3.* $k$ fonksiyonu düzgün süreklidir. Cauchy-Schwarz eşitsizliği gereğince
$$ |(K f)(x) - (K f)(x')| \le \Big( \int_I |k(x, y) - k(x', y)|^2 \, dy \Big)^{1/2} \lVert f \rVert , $$
olur, dolayısıyla her $f \in L^2(I)$ için $K f$ süreklidir. Aynısı $K^*$ için de geçerlidir. Demek ki $\tilde e_n = K e_n / s_n$ ve $e_n = K^* \tilde e_n / s_n$, sürekli fonksiyonlara hemen her yerde eşittir ve biz bunları alırız. Sabit bir $x$ için $s_n \overline{\tilde e_n(x)} = \int_I \overline{k(x, y) e_n(y)} \, dy$ sayıları, $e_n$'nin $y \mapsto \overline{k(x, y)}$ fonksiyonuyla iç çarpımlarıdır. Bessel eşitsizliği, bütün $x$'ler için aynı olan bir $C$ sabitiyle, $\sum_n s_n^2 |\tilde e_n(x)|^2 \le \int_I |k(x, y)|^2 \, dy \le C^2$ verir. Demek ki
$$ \sum_{n > N} |s_n \langle e_n, f \rangle \tilde e_n(x)| \le C \Big( \sum_{n > N} |\langle e_n, f \rangle|^2 \Big)^{1/2} , $$
olur ve bu, $x$'e göre düzgün olarak 0'a yakınsar. Serinin toplamı sürekli bir fonksiyondur. $L^2(J)$ içinde $K f$'ye eşittir, dolayısıyla her noktada da eşittir.
:::

@eq:hske-expansion serisine **çekirdeğin tekil değer açılımı** (singular value expansion of a kernel) denir. Madde 2 yararlıdır, çünkü tekil değerleri zaten bildiğimiz bir seriden okumamızı sağlar.

$I = J$ ise ve $k$ Hermitsel ise, yani $k(x, y) = \overline{k(y, x)}$ ise $K$ öz-eşleniktir. Spektral teorem (@thm:cst-spectral), gerçek $\mu_n \ne 0$ özdeğerleriyle ortonormal $e_n$ özfonksiyonlarını verir. O zaman $s_n = |\mu_n|$'dir ve $\tilde e_n$, $\mu_n$'nin işaretine göre, $e_n$ ya da $-e_n$'dir; açılım da şudur:
$$ k(x, y) = \sum_n \mu_n \, e_n(x) \, \overline{e_n(y)} . $$ {#eq:hske-hermitian}
Seri, karenin $L^2$'sinde yakınsar. Negatif özdeğeri olmayan sürekli bir çekirdek için düzgün de yakınsar. Bu, Mercer teoremidir (@thm:cst-mercer).

::: example ex:hske-one-product ($k(x, y) = x$ çekirdeği)
$[0, 1]^2$ üzerinde $k(x, y) = x$ olsun. Bu tek bir çarpımdır. $e_1(y) = 1$ ve $\tilde e_1(x) = \sqrt3 \, x$ fonksiyonlarının normu 1'dir ve şu geçerlidir:
$$ x = \frac{1}{\sqrt3} \cdot \sqrt3 \, x \cdot 1 . $$
Demek ki madde 2 gereğince yalnızca bir tekil değer vardır: $s_1 = \frac{1}{\sqrt3} = 0.577$. Operatör $(K f)(x) = x \int_0^1 f(y) \, dy$'dir ve bir $\mu \ne 0$ özdeğerine ait her özfonksiyon $x$'in bir katıdır. $K$, $x$ fonksiyonunu $\frac12 x$'e gönderdiğinden sıfırdan farklı tek özdeğer $\frac12$'dir. Hermitsel olmayan bir çekirdek için iki liste farklı olabilir.
:::

::: example ex:hske-min-expansion (Sinüs ve kosinüslü iki çekirdek)
$\min(x, y)$ çekirdeğinin, $\omega_n = (n - \frac12) \pi$ olmak üzere, @prop:cst-min-kernel önermesindeki açılımı vardır:
$$ \min(x, y) = \sum_{n=1}^\infty \frac{1}{\omega_n^2} \cdot \sqrt2 \sin(\omega_n x) \cdot \sqrt2 \sin(\omega_n y) . $$
İlk dört özfonksiyonu @fig:hske-modes gösterir. $x = y = 1$'de bütün sinüsler $\pm 1$'dir ve $\sum_{n \ge 1} \frac{1}{(2n - 1)^2} = \frac{\pi^2}{8}$ buluruz.

$L^2[0, 1]$ üzerindeki $(V f)(x) = \int_0^x f(y) \, dy$ integral alma operatörünün çekirdeği $v$, $y < x$ için $v(x, y) = 1$ ve $y > x$ için $v(x, y) = 0$'dır. @prop:cst-volterra-norm gereğince $e_n = \sqrt2 \cos(\omega_n y)$ ve $s_n = \frac{1}{\omega_n}$'dir. O zaman $\tilde e_n = V e_n / s_n = \sqrt2 \sin(\omega_n x)$ olur ve şu geçerlidir:
$$ v(x, y) = \sum_{n=1}^\infty \frac{2}{\omega_n} \sin(\omega_n x) \cos(\omega_n y) \quad \text{şu uzayda: } L^2([0, 1]^2) . $$
Tekil değerler $0.6366$, $0.2122$, $0.1273$, $0.0909$ diye sürer. Ama $V$'nin hiçbir özdeğeri yoktur (@ex:sptr-volterra-no-eigenvalue).
:::

::: figure fig:hske-modes {fig=n24-hske-modes width=0.72}
$\min(x, y)$ çekirdeğinin ilk dört özfonksiyonu $\sqrt2 \sin((n - \frac12) \pi x)$. $n$ numaralı özfonksiyonun 0 ile 1 arasında $n - 1$ sıfırı vardır.
:::

## Nasıl hesaplanırlar

::: algorithm alg:hske-singular (Bir çekirdeğin tekil değerleri)
**Girdi:** sürekli bir $k$ çekirdeği, $J$ için düğümleri $x_i$ ve ağırlıkları $w_i > 0$ olan bir kuadratür kuralı ve $I$ için düğümleri $y_j$ ve ağırlıkları $w'_j > 0$ olan bir kural. $x_i$ düğümlerinin sayısı en az $y_j$'lerinki kadardır.

**Çıktı:** yaklaşık $s_n$ tekil değerleri ve $\tilde e_n(x_i)$ ile $e_n(y_j)$ değerleri.

1. Elemanları $a_{ij} = \sqrt{w_i} \, k(x_i, y_j) \sqrt{w'_j}$ olan $A$ matrisini kurun.
2. $A$'nın $s_n$ tekil değerlerini, $A \mathbf{v}_n = s_n \mathbf{u}_n$ olacak biçimde ortonormal $\mathbf{u}_n$ ve $\mathbf{v}_n$ vektörleriyle birlikte bulun.
3. $\tilde e_n(x_i) = (\mathbf{u}_n)_i / \sqrt{w_i}$ ve $e_n(y_j) = (\mathbf{v}_n)_j / \sqrt{w'_j}$ alın.
:::

Karekökler toplamları doğru yapar: $\sum_j w'_j |e_n(y_j)|^2 = \sum_j |(\mathbf{v}_n)_j|^2 = 1$, $\int_I |e_n|^2 = 1$ için kuralın kendisidir. `examples/N24/schmidt` paketinde 2. adım, sütun çiftlerinin dönmeleriyle yapılır.

```go file=examples/N24/schmidt/schmidt.go region=singular
a := make([][]float64, len(in.X)) // a[j] is column j
for j, y := range in.X {
    a[j] = make([]float64, len(out.X))
    for i, x := range out.X {
        a[j][i] = math.Sqrt(out.W[i]) * k(x, y) * math.Sqrt(in.W[j])
    }
}
left, s, right := SVD(a)
for n := range s {
    for i := range left[n] {
        left[n][i] /= math.Sqrt(out.W[i])
    }
    for j := range right[n] {
        right[n][j] /= math.Sqrt(in.W[j])
    }
}
```

Her yönde $n$ eşit hücreli orta nokta kuralı için $A$ bir yaklaşımdan fazlasıdır. $k_\square$, karenin her hücresinde $k$'nin o hücrenin merkezindeki değerini alan çekirdek olsun. O zaman, basamak fonksiyonu olan $a_n$ ve $b_n$'lerle @prop:hske-kernel-expansion önermesinin 2. maddesi gereğince, $A$'nın tekil değerleri, çekirdeği $k_\square$ olan operatörünkilerin ta kendisidir. @sec:hske-schmidt kısmında, her tekil değerin hatasının en çok $\lVert k - k_\square \rVert$ olduğunu göreceğiz; bu da sürekli bir $k$ için 0'a yakınsar. $\min(x, y)$ için 10, 20, 40 ve 80 hücreyle $s_1$'in hatası $8.3 \cdot 10^{-4}$, $2.1 \cdot 10^{-4}$, $5.2 \cdot 10^{-5}$ ve $1.3 \cdot 10^{-5}$'tir. Gauss çekirdeği için 30 düğümlü bir Gauss kuralı kullandık. $10^{-15} s_1$'in altındaki tekil değerler yalnızca yuvarlama hatalarıdır.

## İkinci tür denklem

Hermitsel bir çekirdek için özfonksiyonlar $u - \lambda K u = g$ denklemini çözer. N7'de bu, sürekli çekirdekler için vardır (@thm:cst-hilbert-schmidt-solution); $k \in L^2(I \times I)$ için ispat kısadır. $u$ bir çözüm ise $e_n$ ile iç çarpım $(1 - \lambda \mu_n) \langle e_n, u \rangle = \langle e_n, g \rangle$ verir. Bütün $n$'ler için $\lambda \mu_n \ne 1$ ise $\langle e_n, u \rangle$'yu biliriz ve $u = g + \lambda K u$ şu hâle gelir:
$$ u = g + \lambda \sum_n \frac{\mu_n}{1 - \lambda \mu_n} \, \langle e_n, g \rangle \, e_n . $$ {#eq:hske-second-kind}
$\mu_n \to 0$ olduğundan $\frac{1}{1 - \lambda \mu_n}$ sayıları sınırlıdır. Demek ki seri $L^2(I)$ içinde yakınsar ve katsayılarının hesabı $u$'nun bir çözüm olduğunu gösterir. $g \mapsto u - g$ operatörü, çekirdeği $\sum_n \frac{\mu_n}{1 - \lambda \mu_n} e_n(x) \overline{e_n(y)}$ olan integral operatörünün $\lambda$ katıdır. En az bir $m$ için $\lambda \mu_m = 1$ ise $g$, $\lambda \mu_m = 1$ olan bütün $e_m$'lere ortogonal olmak zorundadır ve o zaman çözüm tek değildir.

::: example ex:hske-resonance (Rezonansa yakın bir yük)
$k = \min(x, y)$ ve $g = 1$ olsun. $u - \lambda K u = 1$'in bir çözümü, $u(0) = 1$ ve $u'(1) = 0$ ile $-u'' = \lambda u$ denklemini sağlar. Demek ki $\lambda > 0$ için şu geçerlidir:
$$ u(x) = \frac{\cos(\sqrt\lambda \, (1 - x))}{\cos \sqrt\lambda} , \qquad u(1) = \frac{1}{\cos \sqrt\lambda} . $$
Bu, $\lambda = 1$ için $u(1) = 1.8508$, sonra $\lambda = 2$ için $6.4126$ ve $\lambda = 2.4$ için $46.293$ verir. $\lambda \to \frac{1}{\mu_1} = \frac{\pi^2}{4} = 2.4674$ iken çözüm sınırsız büyür. Orada $\langle e_1, 1 \rangle = \int_0^1 \sqrt2 \sin(\frac\pi2 y) \, dy = \frac{2 \sqrt2}{\pi} \ne 0$'dır ve denklemin çözümü yoktur.
:::

## Yaylar üzerinde bir tel

Bir diferansiyel denklemin özdeğerleri aynı zamanda bir integral operatörünün özdeğerleridir. Bu, çözümler için bir formül olmadan özdeğerlere sınırlar verir.

::: proposition prop:hske-potential (Potansiyelli özdeğerler) {lean="none: the library has no eigenvalues of boundary value problems"}
$q \colon [0, 1] \to \mathbb{R}$ sürekli olsun.
$$ -u'' + q u = \lambda u , \qquad u(0) = u(1) = 0 , $$ {#eq:hske-potential}
denkleminin $u \ne 0$ olan bir $u \in C^2[0, 1]$ çözümünün bulunduğu $\lambda$ sayıları, $\lambda_n \to \infty$ olan bir $\lambda_1 < \lambda_2 < \cdots$ dizisi oluşturur. Her $n$ için çözümler 1 boyutlu bir uzay oluşturur ve şu geçerlidir:
$$ n^2 \pi^2 + \min q \le \lambda_n \le n^2 \pi^2 + \max q . $$ {#eq:hske-potential-bounds}
Özel olarak $|\lambda_n - n^2 \pi^2| \le \max |q|$'dur.
:::

::: proof
$-u'' + qu$ operatörünü $q$'yu kaydırarak pozitif yapar, tersini alır, tersi iki sabit potansiyelin tersleriyle karşılaştırır ve min-max ilkesini kullanırız.

*Adım 1: bir kaydırma.* $p = q - \min q$ ve $c = \max q - \min q$ olsun, dolayısıyla $0 \le p \le c$'dir. O zaman $\lambda$, ancak ve ancak $\lambda - \min q$ sayısı $p$'ye ait ise $q$'ya aittir. Demek ki $p$'nin özdeğerlerinin $n^2 \pi^2 \le \lambda_n \le n^2 \pi^2 + c$ olan bir dizi oluşturduğunu ispatlamalıyız.

*Adım 2: ters.* $G$, $L^2[0, 1]$ üzerinde çekirdeği $\min(x, y) - xy$ olan operatör olsun. $D$ de $u(0) = u(1) = 0$ olan ve $u'$ türevi, $u'' \in L^2[0, 1]$ olmak üzere, mutlak sürekli olan bütün $u \in C^1[0, 1]$ fonksiyonlarının kümesi olsun. $f \in L^2[0, 1]$ ve $u = G f$ için
$$ u(x) = (1 - x) \int_0^x y f(y) \, dy + x \int_x^1 (1 - y) f(y) \, dy , \qquad u'(x) = - \int_0^x y f(y) \, dy + \int_x^1 (1 - y) f(y) \, dy , $$
olur, dolayısıyla $u \in D$ ve $-u'' = f$'dir. $u, \tilde u \in D$'nin ikinci türevleri aynıysa $u - \tilde u$, iki uçta da değeri 0 olan afin bir fonksiyondur, dolayısıyla 0'dır. Böylece $G$, $L^2[0, 1]$'den $D$'ye birebir örtendir ve tersi $u \mapsto -u''$'dür.

$u \in L^2[0, 1]$ ve $f \in L^2[0, 1]$ için $u + G(pu) = G f$ denklemi $u = G(f - pu)$ demektir. Demek ki denklem ancak ve ancak $u \in D$ ve $-u'' + pu = f$ ise sağlanır. $u \mapsto G(pu)$ operatörü kompakttır. $u + G(pu) = 0$ ise $-u'' + pu = 0$'dır ve $\bar u (-u'' + p u)$'nun kısmi integrasyonu $\int_0^1 (|u'|^2 + p |u|^2) = 0$ verir. Demek ki $u' = 0$ ve $u = 0$'dır. Fredholm alternatifi (@thm:fred-alternative) gereğince $I + Gp$'nin sınırlı bir tersi vardır ve $A_p = (I + G p)^{-1} G$ kompakttır. $A_p$, $L^2[0, 1]$'den $D$'ye birebir örtendir ve $u = A_p f$, $-u'' + pu = f$ olan tek $u \in D$'dir.

*Adım 3: özdeğerler.* $u, v \in D$ için şöyle olsun:
$$ Q_p(u, v) = \int_0^1 (\bar u' v' + p \bar u v) \, dx = \int_0^1 \overline{(-u'' + pu)} \, v \, dx = \int_0^1 \bar u \, (-v'' + pv) \, dx . $$
$u = A_p f$ ve $v = A_p g$ ile bu, $\langle f, A_p g \rangle = Q_p(u, v) = \langle A_p f, g \rangle$ der. Demek ki $A_p$ öz-eşleniktir ve $f \ne 0$ için $\langle f, A_p f \rangle = Q_p(u, u) > 0$'dır. @thm:cst-spectral gereğince $A_p$'nin $\nu_1 \ge \nu_2 \ge \cdots > 0$ özdeğerleri vardır; $A_p$ birebir olduğundan bunlar sonsuz sayıdadır ve $\nu_n \to 0$'dır. $A_p u = \nu u$ denklemi, $u \in D$ ve $-u'' + pu = \frac1\nu u$ demektir ve o zaman $u'' = (p - \frac1\nu) u$ süreklidir. Adım 2 gereğince $\lambda = 0$ ortaya çıkmaz. Demek ki $p$'nin $\lambda$ sayıları $\frac{1}{\nu_n}$ sayılarıdır.

$u$ ve $\tilde u$, aynı $\lambda$ için sıfırdan farklı iki çözüm olsun. İkisi birden 0 olmayan $\alpha$ ve $\beta$ ile $w(0) = w'(0) = 0$ olan bir $w = \alpha u + \beta \tilde u$ bileşimi vardır. O zaman $w(x) = \int_0^x (x - t) (p(t) - \lambda) w(t) \, dt$'dir ve Volterra denklemlerinin çözümünün tekliği gereğince $w = 0$'dır (@thm:cmap-volterra, gerçek ve sanal kısım için). Demek ki her özuzay 1 boyutludur ve bütün $\nu_n$'ler birbirinden farklıdır.

*Adım 4: karşılaştırma.* $f \in L^2[0, 1]$, $u = A_p f$ ve $v \in D$ olsun. $Q_p(u, v) = \langle f, v \rangle$ ve $Q_p(u, u) = \langle f, A_p f \rangle$ olduğundan şu geçerlidir:
$$ 0 \le Q_p(v - u, v - u) = Q_p(v, v) - 2 \operatorname{Re} \langle f, v \rangle + \langle f, A_p f \rangle . $$
Demek ki $\langle f, A_p f \rangle$, $v \in D$ için $2 \operatorname{Re} \langle f, v \rangle - Q_p(v, v)$'nin en büyük değeridir ve bu değere $v = u$'da ulaşılır. $D$ kümesi $p$'ye bağlı değildir. $p$'nin yerine 0 sabitini koyarsak $Q_p(v, v)$ küçülür ya da aynı kalır, $c$ koyarsak büyür ya da aynı kalır. Buradan şu çıkar:
$$ \langle f, A_c f \rangle \le \langle f, A_p f \rangle \le \langle f, A_0 f \rangle \qquad \text{şunların hepsi için: } f \in L^2[0, 1] . $$
Min-max ilkesi (@thm:cst-min-max) gereğince $\nu_n(A_c) \le \nu_n(A_p) \le \nu_n(A_0)$'dır. Sabit $c$ potansiyeli için, $u(0) = u(1) = 0$ olan $-u'' + cu = \lambda u$'nun çözümleri, $\lambda = n^2 \pi^2 + c$ ile, $\sin n\pi x$'in katlarıdır. Demek ki $\frac{1}{n^2 \pi^2 + c} \le \nu_n(A_p) \le \frac{1}{n^2 \pi^2}$'dir ve bu, $\lambda_n = \frac{1}{\nu_n}$ için önermenin ifadesidir.
:::

::: example ex:hske-potential ($q(x) = 10x$ potansiyeli)
Sınırlar, $\lambda_n - n^2 \pi^2$'nin 0 ile 10 arasında olduğunu söyler. Hesaplanan değerler şöyledir.

| $n$ | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| $\lambda_n$ | 14.7601 | 44.5109 | 93.8459 | 162.9256 | 251.7480 |
| $\lambda_n - n^2 \pi^2$ | 4.8905 | 5.0325 | 5.0195 | 5.0119 | 5.0079 |

Program $u = \sum_{m \le 60} c_m \sqrt2 \sin m \pi x$ yazar ve $-u'' + 10 x u$'nun bu tabandaki matrisinin özdeğerlerini bulur. Kaymalar $q$'nun ortalaması olan 5'e yakındır. Önerme yalnızca büyüklüklerini verir.
:::

::: check chk:hske-expansion
1. $[0, 1]^2$ üzerinde $k(x, y) = 1$ olsun. Tekil değer açılımı nedir?
2. Hermitsel bir çekirdeğin, normlanmış özfonksiyonu $e$ olan $-2$ özdeğeri var. Buna karşılık gelen $s$, $e_n$ ve $\tilde e_n$ nedir?
3. $q = c$ sabit olsun. @eq:hske-potential-bounds sınırlarının hangileri eşitliktir?
:::
