---
title: "Operatör normu"
source: content/N7-functional-analysis/03-bounded-operators/02-bop-norm.md
source_hash: "ef37c423"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$T \in B(X, Y)$ operatörünün normu $\lVert T \rVert = \sup \{ \lVert T x \rVert : \lVert x \rVert \le 1 \}$'dir (@def:nsp-operator-norm). Bu, her $x$ için $\lVert T x \rVert \le C \lVert x \rVert$ olan en küçük $C$'dir ve $\lVert T_1 T_2 \rVert \le \lVert T_1 \rVert \, \lVert T_2 \rVert$ olur (@thm:nsp-bounded-continuous). Bir normu bulmak için iki sınır gerekir. Bir eşitsizlik her $x$ için $\lVert T x \rVert \le C \lVert x \rVert$ verir; bir test vektörü ya da böyle vektörlerin bir dizisi ise daha küçük hiçbir $C$'nin işe yaramadığını gösterir.

## Matrisler

$\mathbb{R}^n$'den $\mathbb{R}^m$'ye bir $A$ matrisinin Öklid normlarına göre normu, A1 gereğince en büyük tekil değer $\sigma_1$'dir (@thm:norm-sigma). Demek ki $\lVert A \rVert^2$, $A^{\mathsf{T}} A$'nın en büyük özdeğeridir. Geometrik olarak $A$, birim küreyi bir elipsoit üzerine gönderir ve $\lVert A \rVert$ onun en uzun yarı eksenidir.

::: example ex:bop-matrix-norm (Bir kaymanın normu)
$A$'nın satırları $(1, 1)$ ve $(0, 1)$ olsun. O zaman $A^{\mathsf{T}} A$'nın satırları $(1, 1)$ ve $(1, 2)$, özdeğerleri $(3 \pm \sqrt5)/2$ olur. Bunların karekökleri $(1 + \sqrt5)/2 \approx 1.618$ ve $(\sqrt5 - 1)/2 \approx 0.618$'dir. Demek ki $\lVert A \rVert = (1 + \sqrt5)/2$ olur, oysa $A$'nın elemanları ve özdeğerleri en çok $1$'dir. @fig:bop-matrix-norm içindeki resim birim çemberi ve görüntüsünü gösteriyor.
:::

::: figure fig:bop-matrix-norm {fig=n7-bop-matrix-norm width=0.6}
Birim çember ve satırları $(1, 1)$ ve $(0, 1)$ olan kayma altındaki görüntüsü. Görüntü, yarı eksenleri $(1 + \sqrt5)/2 \approx 1.618$ ve $(\sqrt5 - 1)/2 \approx 0.618$ olan bir elipstir. Ok olarak çizilen uzun yarı eksen, kaymanın normudur.
:::

## $B(X, Y)$ uzayının tamlığı

N3, $Y$ bir Banach uzayı iken $B(X, Y)$'nin de bir Banach uzayı olduğunu ispatladı. $X$ üzerinde $0$ olmayan sınırlı bir doğrusal fonksiyonel varsa karşıtı da doğrudur.

::: theorem thm:bop-complete ($B(X, Y)$ ne zaman tamdır)
$X$ ve $Y$ normlu uzaylar olsun.

1. $Y$ bir Banach uzayı ise $B(X, Y)$ bir Banach uzayıdır.
2. $X$ üzerinde, $X$'in skalerlerine göre gerçek ya da karmaşık değerli, $\varphi \ne 0$ olan sınırlı bir doğrusal $\varphi$ fonksiyoneli bulunduğunu varsayalım. $B(X, Y)$ bir Banach uzayı ise $Y$ bir Banach uzayıdır.
:::

::: proof
Madde 1, @thm:nsp-bounded-continuous teoreminin 3. maddesidir. Madde 2 için $\varphi(x_0) = 1$ olan bir $x_0 \in X$ seçin. $y \in Y$ için $T_y x = \varphi(x) \, y$ olsun. O zaman $T_y \in B(X, Y)$ ve $\lVert T_y \rVert = \lVert \varphi \rVert \, \lVert y \rVert$ olur. $(y_n)$, $Y$ içinde bir Cauchy dizisi olsun. O zaman $\lVert T_{y_n} - T_{y_m} \rVert = \lVert \varphi \rVert \, \lVert y_n - y_m \rVert$ olur, dolayısıyla $(T_{y_n})$, $B(X, Y)$ içinde bir Cauchy dizisidir. Bu dizi bir $T$'ye yakınsar. O zaman $\lVert T_{y_n} x_0 - T x_0 \rVert \le \lVert T_{y_n} - T \rVert \, \lVert x_0 \rVert$ olduğundan $y_n = T_{y_n} x_0 \to T x_0$ olur.
:::

::: lean thm:bop-complete
:::

Bu kitabın bütün uzaylarında bir $\varphi \ne 0$ fonksiyoneli yazabiliriz; örneğin $\ell^p$ üzerinde $x \mapsto x_1$ ya da $L^2[0, 1]$ üzerinde $f \mapsto \int_0^1 f$. Bölüm 4, Hahn-Banach teoremiyle, her $X \ne \{0\}$ normlu uzayının böyle bir fonksiyoneli olduğunu ispatlar. Demek ki $B(X, Y)$, ancak ve ancak $Y$ tam ise tamdır.

## Kaydırmalar ve çarpmalar

Sağa kaydırma her normu korur, dolayısıyla her $\ell^p$ üzerinde $\lVert S \rVert = 1$ olur. Sola kaydırma için $\lVert S^* x \rVert_p \le \lVert x \rVert_p$ ve $S^* e_2 = e_1$ olur; burada $e_k$, $k$-inci yerinde $1$, başka yerlerde $0$ olan dizidir. Demek ki $\lVert S^* \rVert = 1$ de doğrudur. Bir çarpma operatörünün normu, fonksiyonunun normudur.

::: proposition prop:bop-mult-norm (Çarpma operatörünün normu)
$g \in L^\infty[0, 1]$ için $\lVert M_g \rVert = \lVert g \rVert_\infty$ olur.
:::

::: proof
Kısım 3.1 $\lVert M_g \rVert \le \lVert g \rVert_\infty$ verdi. $0 < c < \lVert g \rVert_\infty$ olsun. @def:lsp-ess-sup gereğince $A = \{ x : |g(x)| > c \}$ kümesinin ölçüsü $m(A) > 0$'dır. $f = \mathbb{1}_A$ olsun. O zaman $\lVert M_g f \rVert^2 = \int_A g^2 \ge c^2 m(A) = c^2 \lVert f \rVert^2$ olur. Demek ki böyle her $c$ için $\lVert M_g \rVert \ge c$ olur.
:::

::: lean prop:bop-mult-norm
:::

$M$ için norm $1$'dir, ama hiçbir $f \ne 0$ için $\lVert M f \rVert = \lVert f \rVert$ olmaz. Gerçekten, $0 < x < 1$ ve $f(x) \ne 0$ olan her yerde $x^2 f(x)^2 < f(x)^2$ olur, dolayısıyla $\lVert M f \rVert < \lVert f \rVert$'dir. $f_n = \sqrt{n} \, \mathbb{1}_{[1 - 1/n, 1]}$ fonksiyonları için $\lVert f_n \rVert = 1$ ve $\lVert M f_n \rVert \ge 1 - 1/n$ olur. Bunlar kütlelerini, $x$'in en büyük olduğu $x = 1$ yakınına koyar.

## Volterra operatörü

Kısım 3.1 $|V f(x)| \le \sqrt{x} \, \lVert f \rVert$ verdi. Kare alıp integral almak $\lVert V f \rVert^2 \le \frac12 \lVert f \rVert^2$, dolayısıyla $\lVert V \rVert \le 1/\sqrt2 \approx 0.707$ verir. Bir alt sınır için $f(x) = \cos(\pi x/2)$ deneyin. O zaman $V f(x) = (2/\pi) \sin(\pi x/2)$ olur. $\int_0^1 \cos^2(\pi x/2) \, dx = \int_0^1 \sin^2(\pi x/2) \, dx = \frac12$ olduğundan $\lVert V f \rVert = (2/\pi) \lVert f \rVert$ olur. Demek ki $0.637 \approx 2/\pi \le \lVert V \rVert \le 0.707$'dir. Aşağıdaki Schur testi aradaki boşluğu kapatır.

Cauchy-Schwarz ile bulunan sınır, karede karesi integrallenebilir her çekirdek için işe yarar. Bu, $C[a, b]$ üzerindeki $\max_x \int_a^b |k(x, y)| \, dy$ sınırının $L^2$'deki benzeridir; orada o sınır normun tam kendisidir (@exr:nsp-integral-operator-norm).

::: proposition prop:bop-kernel-bound (Çekirdeğin normuyla sınır)
$k \in L^2([0, 1]^2)$ olsun. O zaman $k$, $L^2[0, 1]$ üzerindeki bir $T_k$ integral operatörünün çekirdeğidir ve şu olur:
$$ \lVert T_k \rVert \le \lVert k \rVert_{L^2} = \Big( \int_0^1 \!\! \int_0^1 k(x, y)^2 \, dy \, dx \Big)^{1/2} . $$
:::

::: proof
$f \in L^2[0, 1]$ olsun. Karedeki Cauchy-Schwarz eşitsizliği gereğince $\iint |k(x, y) f(y)| \, dy \, dx \le \lVert k \rVert_{L^2} \lVert f \rVert$ olur. Demek ki $k(x, y) f(y)$ karede integrallenebilirdir ve Fubini teoremi gereğince $T_k f(x)$ hemen her $x$ için tanımlı ve $x$'e göre ölçülebilirdir. Tonelli teoremi gereğince $\int_0^1 k(x, y)^2 \, dy$ hemen her $x$ için sonludur. Böyle $x$'ler için Cauchy-Schwarz eşitsizliği $|T_k f(x)|^2 \le \int_0^1 k(x, y)^2 \, dy \, \lVert f \rVert^2$ verir. $x$ üzerinden integral alın.
:::

::: lean prop:bop-kernel-bound
:::

$V$ için sınır yine $1/\sqrt2$'dir. $K$ için daha iyidir: $\lVert k \rVert_{L^2}^2 = \frac1{90}$, dolayısıyla $\lVert K \rVert \le 1/\sqrt{90} \approx 0.1054$ olur. Bu, $1/\pi^2 \approx 0.1013$ gerçek değerine yakındır.

## Schur testi

Daha keskin bir sınır, her değişken için bir tane olmak üzere iki pozitif ağırlık fonksiyonu kullanır.

::: proposition prop:bop-schur (Schur testi)
$(A, \mu)$ ve $(B, \nu)$ $\sigma$-sonlu ölçü uzayları ve $k \ge 0$, $A \times B$ üzerinde ölçülebilir olsun. $A$ üzerinde $p$ ve $B$ üzerinde $q$ olmak üzere hemen her yerde pozitif ölçülebilir fonksiyonlar ve $\alpha, \beta > 0$ sayıları bulunduğunu ve hemen her $x \in A$ ile hemen her $y \in B$ için
$$ \int_B k(x, y) \, q(y) \, d\nu(y) \le \alpha \, p(x) , \qquad \int_A k(x, y) \, p(x) \, d\mu(x) \le \beta \, q(y) $$
olduğunu varsayalım. O zaman $(T f)(x) = \int_B k(x, y) f(y) \, d\nu(y)$, $\lVert T \rVert \le \sqrt{\alpha \beta}$ olan sınırlı bir $T \colon L^2(\nu) \to L^2(\mu)$ operatörü tanımlar.
:::

::: proof
$f \in L^2(\nu)$ olsun. $k |f| = (k q)^{1/2} \cdot (k/q)^{1/2} |f|$ yazın ve $y$'ye göre Cauchy-Schwarz eşitsizliğini uygulayın:
$$ \Big( \int_B k(x, y) |f(y)| \, d\nu(y) \Big)^2 \le \alpha \, p(x) \int_B k(x, y) \frac{f(y)^2}{q(y)} \, d\nu(y) . $$
$x$ üzerinden integral alın. Tonelli teoremi gereğince sağda önce $x$ üzerinden integral alabiliriz:
$$ \int_A \Big( \int_B k |f| \, d\nu \Big)^2 d\mu \le \alpha \int_B \frac{f(y)^2}{q(y)} \Big( \int_A k(x, y) \, p(x) \, d\mu(x) \Big) d\nu(y) \le \alpha \beta \lVert f \rVert^2 . $$
Demek ki $T f(x)$'i tanımlayan integral hemen her $x$ için mutlak yakınsar ve $\lVert T f \rVert^2 \le \alpha \beta \lVert f \rVert^2$ olur.
:::

::: lean prop:bop-schur
:::

Ağırlıklar, $T$'nin en çok uzattığı fonksiyonlara yakın olmalıdır. $V$ için yukarıdaki hesap $p(x) = \sin(\pi x/2)$ ve $q(y) = \cos(\pi y/2)$ fonksiyonlarını akla getirir. İkisi de $(0, 1)$ üzerinde pozitiftir.

::: example ex:bop-volterra-norm ($V$ operatörünün normu)
$V$'nin $\mathbb{1}_{y < x}$ çekirdeği ile şunlar bulunur:
$$ \int_0^x \cos \frac{\pi y}{2} \, dy = \frac2\pi \sin \frac{\pi x}{2} , \qquad \int_y^1 \sin \frac{\pi x}{2} \, dx = \frac2\pi \cos \frac{\pi y}{2} . $$
Demek ki Schur testi $\alpha = \beta = 2/\pi$ ile uygulanır ve $\lVert V \rVert \le 2/\pi$ olur. Yukarıdaki $\cos(\pi x/2)$ test fonksiyonuyla birlikte $\lVert V \rVert = 2/\pi$ elde edilir.
:::

Aynı biçimde $\sin(\pi x)$ ağırlığı $\lVert K \rVert = 1/\pi^2$ verir (@exr:bop-k-norm). Bölüm 10 bu ağırlıkların neden işe yaradığını açıklar. $\sin(\pi x)$ fonksiyonu $K$'nin bir özfonksiyonudur; $\cos(\pi x/2)$ ise Bölüm 8'deki $V^* V$ operatörünün bir özfonksiyonudur; burada $(V^* g)(x)$, $g$'nin $x$'ten $1$'e integralidir.

## Hilbert eşitsizliği

Schur testi, $\mathbb{N} = \{1, 2, \ldots\}$ üzerindeki sayma ölçüsüyle toplamlar için de çalışır. Sıradaki eşitsizlik Hilbert'in adını taşır. En iyi sabit olan $\pi$'yi 1911'de Schur buldu [@schur1911] ve aşağıdaki ispat onun testini kullanır.

::: theorem thm:bop-hilbert-inequality (Hilbert eşitsizliği)
$i, j \ge 1$ için elemanları $h_{ij} = 1/(i + j - 1)$ olan $H$ Hilbert matrisi, $\ell^2$ üzerinde $\lVert H \rVert \le \pi$ olan sınırlı bir operatör tanımlar. Demek ki her $a, b \in \ell^2$ için şu olur:
$$ \Big| \sum_{i, j \ge 1} \frac{a_i b_j}{i + j - 1} \Big| \le \pi \, \lVert a \rVert_2 \lVert b \rVert_2 . $$
:::

::: proof
Schur testini $p_i = q_i = (i - \frac12)^{-1/2}$ ile kullanıyoruz. Matris simetriktir, dolayısıyla iki sınırdan yalnızca biri gerekir. $i$'yi sabitleyin ve $c = i - \frac12$ olsun. O zaman $i + j - 1 = c + (j - \frac12)$ ve şu olur:
$$ \sum_{j \ge 1} h_{ij} \, q_j = \sum_{j \ge 1} u\big(j - \tfrac12\big) , \qquad u(y) = \frac{y^{-1/2}}{y + c} . $$
$y^{-1/2}$ ve $1/(y + c)$ fonksiyonları $(0, \infty)$ üzerinde pozitif, azalan ve dışbükeydir. $(v w)'' = v'' w + 2 v' w' + v w'' \ge 0$ olduğundan çarpımları $u$ da dışbükeydir. Dışbükey bir $u$ için $[j - 1, j]$ aralığının orta noktasındaki teğet, grafiğin altında kalır. Teğetin aralık üzerinden integralini almak $u(j - \frac12) \le \int_{j-1}^j u$ verir. $j$ üzerinden toplayın ve $y = c t^2$ koyun:
$$ \sum_{j \ge 1} u\big(j - \tfrac12\big) \le \int_0^\infty \frac{y^{-1/2}}{y + c} \, dy = \frac{2}{\sqrt{c}} \int_0^\infty \frac{dt}{1 + t^2} = \frac{\pi}{\sqrt{c}} = \pi \, p_i . $$
Demek ki $\alpha = \beta = \pi$ ve $\lVert H \rVert \le \pi$ olur. Çift toplamın sınırı $|\langle H a, b \rangle| \le \lVert H a \rVert_2 \lVert b \rVert_2$ eşitsizliğinden çıkar.
:::

::: lean thm:bop-hilbert-inequality
:::

$\pi$ sabiti en iyisidir (@exr:bop-schur-1911). $H$'nin $n \times n$ kesitlerinin normları $\pi$'ye doğru yavaşça yükselir ve $n = 1000$'de norm hâlâ $2.45$'in altındadır (@exr:bop-compute).

## Bir normun hesaplanması

Bir matrisin normu, $A^{\mathsf{T}} A$'nın en büyük özdeğerinin kareköküdür ve kuvvet yöntemi onu bulur. Her adım $A$'yı, sonra $A^{\mathsf{T}}$'yi uygular, dolayısıyla $A^{\mathsf{T}} A$ hiçbir zaman oluşturulmaz.

::: algorithm alg:bop-power (Kuvvet yöntemiyle bir matrisin normu)
1. girdi: $m \times n$ bir $A$ matrisi ve bir $\tau$ toleransı
2. $v = (1, \dots, 1)/\sqrt{n}$ ve $s = 0$ olsun
3. tekrarlayın: $w = A v$, $s' = \lVert w \rVert$ ve $u = A^{\mathsf{T}} w$ olsun
4. $v = u/\lVert u \rVert$ olsun; $|s' - s| \le \tau s'$ ise $s'$ değerini döndürün; değilse $s = s'$ olsun
:::

$v$'nin en büyük tekil vektör yönünde bir bileşeni varsa $s'$ tahminleri artarak $\sigma_1$'e yakınsar. Hata her adımda yaklaşık $(\sigma_2/\sigma_1)^4$ çarpanıyla azalır; burada $\sigma_2$ ikinci tekil değerdir.

```go file=examples/N7/opnorm/opnorm.go region=power
v := make([]float64, n)
for j := range v {
    v[j] = 1 / math.Sqrt(float64(n))
}
sigma := 0.0
for it := 0; it < maxIter; it++ {
    w := MatVec(a, v)
    next := norm2(w)
    u := MatTVec(a, w)
    nu := norm2(u)
    if nu == 0 {
        return next
    }
    for j := range v {
        v[j] = u[j] / nu
    }
    if math.Abs(next-sigma) <= tol*next {
        return next
    }
    sigma = next
}
return sigma
```

Bir integral operatörünün normunu hesaplamak için onun yerine bir matris koyun. $[0, 1]$ aralığını, genişliği $h = 1/n$ ve orta noktaları $x_i = (i - \frac12) h$ olan $n$ hücreye bölün.

::: algorithm alg:bop-discretize (Bir integral operatörünün matrisi)
1. girdi: $[0, 1]^2$ üzerinde bir $k$ çekirdeği ve $n \ge 1$
2. $h = 1/n$ ve $i = 1, \dots, n$ için $x_i = (i - \frac12) h$ olsun
3. $a_{ij} = h \, k(x_i, x_j)$ olan $n \times n$ $A$ matrisini döndürün
:::

```go file=examples/N7/opnorm/opnorm.go region=discretize
h := 1 / float64(n)
a := make([][]float64, n)
for i := range a {
    a[i] = make([]float64, n)
    x := (float64(i) + 0.5) * h
    for j := range a[i] {
        y := (float64(j) + 0.5) * h
        a[i][j] = h * k(x, y)
    }
}
return a
```

$V$ için çekirdeğe köşegende $\frac12$ değerini verin. O zaman $A$'nın köşegeninin altında $h$, köşegeninde $\frac{h}{2}$ bulunur. Bu, $P V P$'nin $\sqrt{n} \, \mathbb{1}_{\text{hücre}}$ ortonormal tabanındaki kesin matrisidir; burada $P$, $f$'yi her hücredeki ortalamasına gönderir. Demek ki $\lVert A \rVert \le \lVert V \rVert$ olur. Hesaplanan normlar $n = 10$ için $0.6353102$, $n = 100$ için $0.6366067$ ve $n = 1000$ için $0.6366196$'dır; karşılaştırılacak değer $2/\pi = 0.6366198$'dir. Bunlar $\frac{1}{2n} \cot \frac{\pi}{4n}$ ile on iki basamağa kadar uyuşur.

::: check chk:bop-norm
1. Elemanları $3$ ve $-4$ olan köşegen matrisin normunu ve $\mathbb{R}^3$'ten $\mathbb{R}$'ye bir dönüşüm olarak $(1, 2, 2)$ satırının normunu bulun.
2. $g(x) = 2 - x$ için $\lVert M_g \rVert = 2$ olduğunu ve norma ulaşılmadığını gösterin.
3. @thm:bop-complete teoreminin ispatında neden $\lVert T_y \rVert = \lVert \varphi \rVert \, \lVert y \rVert$ olur?
:::
