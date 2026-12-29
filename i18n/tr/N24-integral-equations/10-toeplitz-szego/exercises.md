---
title: Alıştırmalar
source: content/N24-integral-equations/10-toeplitz-szego/exercises.md
source_hash: "613a9c52"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:tplz-matrices {level=1}
1. $T(z^2)$ ve $T(z^{-1})$'in matrislerinin ilk dört satırını ve sütununu yazın. İki operatör, bir fonksiyonun $f_0, f_1, f_2, \dots$ katsayılarına ne yapar?
2. $T(z^{-1}) T(z^2)$ ve $T(z^2) T(z^{-1})$'i hesaplayın. İki çarpımdan hangisi bir Toeplitz operatörüdür?
:::

::: exercise exr:tplz-triangular {level=1}
1. $a(z) = 3 + z$ için $D_n(a)$'yı hesaplayın ve güçlü limit teoremiyle karşılaştırın.
2. $a(z) = 1 + 3z$ için $D_n(a)$'yı hesaplayın. $\log |a|$'nın ortalaması burada da $\log 3$'tür. Bu neden teoremle çelişmez?
:::

::: exercise exr:tplz-self-adjoint {level=1}
$a \in L^\infty(\mathbb{T})$ olsun.

1. $T(a)$ ne zaman öz-eşleniktir?
2. Bütün $f \in H^2$ için $\langle f, T(a) f \rangle \ge 0$ olmasının, ancak ve ancak hemen hemen her yerde $a \ge 0$ ise geçerli olduğunu gösterin.
:::

::: exercise exr:tplz-hankel-polynomial {level=1}
1. $a$, $z^{-1}$'in bir polinomu olsun. $H(a) = 0$ olduğunu gösterin.
2. Hangi $a \in L^\infty(\mathbb{T})$ için $H(a) = 0$'dır?
3. $a_d \ne 0$ ile $a = a_1 z + \dots + a_d z^d$ olsun. $H(a)$'nın rankı nedir?
:::

::: exercise exr:tplz-zero {level=2}
$a \in L^\infty(\mathbb{T})$ olsun.

1. @thm:tplz-brown-halmos teoremini kullanmadan, $T(a) = 0$'ın yalnızca $a = 0$ için geçerli olduğunu gösterin.
2. $T(a) S = S \, T(a)$'nın ancak ve ancak $a \in H^\infty$ ise geçerli olduğunu gösterin. @prop:tplz-product önermesini kullanın.
:::

::: exercise exr:tplz-geometric {level=2}
$0 < |c| < 1$ ve çember üzerinde $a(z) = \frac{1}{|1 - cz|^2}$ olsun.

1. $a_k$ Fourier katsayılarını hesaplayın.
2. $T_n(a)$'da $j$ satırından $j - 1$ satırının $c$ katını çıkarın ve $D_n(a)$'yı bulun.
3. Büyük $n$ için aynı sayıyı iki limit teoreminden elde edin.
:::

::: exercise exr:tplz-mean-polynomial {level=2}
$c_d \ne 0$ ile $p(z) = c_d (z - w_1)(z - w_2) \cdots (z - w_d)$ ve çember üzerinde $a = |p|^2$ olsun.

1. $G(a) = |c_d|^2 \prod_{j=1}^{d} \max(1, |w_j|)^2$ olduğunu gösterin.
2. $a = |2z^2 - 5z + 2|^2$ için $D_{n+1}/D_n$'nin limitini hesaplayın.
3. $p$ ne zaman bir dış fonksiyondur?
4. $p$'nin katsayıları tam sayı olsun. $G(a) \ge 1$ olduğunu gösterin.
:::

::: exercise exr:tplz-weight-one {level=2}
$a = 1$ ağırlığını alın.

1. Baş katsayısı 1 olan $n$. dereceden polinomlar üzerinden $\int |p|^2 \, dm$'nin en küçük değerini ve bu değere ulaşan bütün $p$'leri bulun.
2. $w \in \mathbb{C}$ olsun. Derecesi en çok $n$ olan ve $q(w) = 1$'i sağlayan $q$ polinomları üzerinden $\int |q|^2 \, dm$'nin en küçük değerini bulun. $n \to \infty$ için limiti, $|w|$'ye bağlı olarak, nedir?
:::

::: exercise exr:tplz-shifted-norm {level=2}
$a \in L^\infty(\mathbb{T})$ ve $f \in H^2$ olsun. $n \to \infty$ için $\lVert T(a) z^n f \rVert_2 \to \lVert a f \rVert_2$ olduğunu gösterin. $\lVert T(a) z^n \rVert_2$'nin limiti nedir?
:::

::: exercise exr:tplz-two-factors {level=2}
$a(z) = (1 - \frac z2)(1 - \frac{1}{3z})$ olsun. $T_n(a)$ matrisi simetrik değildir.

1. $D_n(a)$'yı bir indirgeme bağıntısıyla hesaplayın ve limitini bulun.
2. Aynı limiti güçlü limit teoremiyle bulun.
3. $cd \ne 1$ ile $(1 - cz)(1 - \frac dz)$ sembolü için $D_n = \frac{1 - (cd)^{n+1}}{1 - cd}$ olduğunu gösterin. $c = 2$ ve $d = \frac13$ için $D_n$'nin limiti 3'tür. Güçlü limit teoremi burada neden hiçbir şey söylemez?
:::

::: exercise exr:tplz-second-difference {level=2}
$a = 2 - z - \frac1z$ olsun.

1. $0 < \varphi < \pi$ ile $\lambda = 2 - 2\cos\varphi$ olsun. $D_n(a - \lambda) = \frac{\sin (n+1)\varphi}{\sin \varphi}$ olduğunu gösterin ve bu formülden $T_n(a)$'nın özdeğerlerini bulun.
2. Buradan $\prod_{j=1}^{n} 4 \sin^2 \frac{j\pi}{2(n+1)} = n + 1$ olduğunu çıkarın.
3. $c(z) = 2 - 4z - \frac{1}{4z}$ için $T_n(c)$'nin özdeğerlerinin aynı olduğunu gösterin. Bunlar $c(\mathbb{T})$ eğrisine yakın mıdır?
:::

::: exercise exr:tplz-no-compact {level=2}
1. $a \in L^\infty(\mathbb{T})$ olsun ve $T(a)$ kompakt olsun. $a = 0$ olduğunu gösterin.
2. Daha fazlasını gösterin: $H^2$ üzerindeki her kompakt $K$ operatörü için $\lVert T(a) + K \rVert \ge \lVert a \rVert_\infty$'dur.
:::

::: exercise exr:tplz-analytic-inverse {level=3}
$a \in H^\infty$ olsun.

1. $T(a)$'nın ancak ve ancak $\frac1a \in H^\infty$ ise tersinir olduğunu gösterin.
2. $\mathbb{D}$ açık disk olmak üzere, $T(a)$'nın spektrumunun $a(\mathbb{D})$'nin kapanışı olduğunu gösterin.
3. @fig:tplz-hull içindeki gibi $a(z) = z + \frac14 z^4$ olsun. $-1$'in $a(\mathbb{T})$'nin dışbükey örtüsünde olduğunu, ama $T(a)$'nın spektrumunda olmadığını gösterin.
:::

::: exercise exr:tplz-hilbert-norm {level=3}
$H$, $j, k \ge 0$ için elemanları $\frac{1}{j + k + 1}$ olan Hilbert matrisi olsun; $f_n$, elemanları $0 \le j < n$ için $(j + 1)^{-1/2}$, $j \ge n$ için 0 olan vektör olsun. $h_n = 1 + \frac12 + \dots + \frac1n$ olsun.

1. $j \ge 1$ için şunu gösterin:
$$ \sum_{k=1}^{n} \frac{1}{\sqrt k \, (j + k)} \ge \frac{1}{\sqrt j} \Big( \pi - 2 \sqrt{\frac{j}{n+1}} - \frac{2}{\sqrt j} \Big) . $$
2. $\langle f_n, H f_n \rangle \ge \pi h_n - 10$ olduğunu gösterin. Buradan $\lVert H \rVert = \pi$ sonucunu çıkarın.
3. Her $k \ge 1$ için $b_k = \frac1k$ olan her $b \in L^\infty(\mathbb{T})$ için $\lVert b \rVert_\infty \ge \pi$ olduğunu gösterin. Nehari teoremini kullanmayın.
:::

::: exercise exr:tplz-winding-one {level=3}
$c \in L^1(\mathbb{T})$ ve $a = zc$ olsun.

1. $D_n(a)$'nın, $T_{n+1}(c)$'den birinci sütunu ve son satırı silinerek elde edilen matrisin determinantı olduğunu gösterin. $T_{n+1}(c)$ tersinirse $D_n(a) = (-1)^n \, D_{n+1}(c) \, \big( T_{n+1}(c)^{-1} \big)_{0, n}$ sonucunu çıkarın.
2. $a = z \big( \frac52 - z - \frac1z \big)$ için $D_n(a)$'yı hesaplayın.
3. $b$ @thm:tplz-strong-szego teoremindeki gibi olmak üzere $c = e^b$ ve $G = e^{b_0}$ olsun. $D_n(a) / G^n \to 0$ olduğunu gösterin. @eq:tplz-four içindeki $A$ operatörünü ve köşelerini kullanın.
:::

::: exercise exr:tplz-arc {level=3}
$a \ge 0$, $L^1(\mathbb{T})$'de olsun ve ölçüsü pozitif olan bir küme üzerinde $a > 0$ olsun; $0 < \delta < \pi$ ile $|\theta| < \delta$ yayı üzerinde $a = 0$ olsun. Birinci limit teoremi gereğince $D_{n+1}/D_n \to 0$'dır. Bu alıştırmada daha fazlasını ispatlayacaksınız.

1. $h(z) = 2 \sum_{k=1}^{N} \big( 1 - \frac{k}{N+1} \big) z^k$ olsun. $F_N$ Fejér çekirdeği olmak üzere, çember üzerinde $\operatorname{Re} h = F_N - 1$ olduğunu ve $N$ yeterince büyükse yayın dışında $\operatorname{Re} h \le - \frac12$ olduğunu gösterin.
2. $q(0) = 1$ olan bir $q$ polinomu ve bir $\rho < 1$ sayısı bulun; öyle ki yayın dışında $|q| \le \rho$ olsun.
3. Bütün $n$'ler için $D_{n+1}/D_n \le C \kappa^n$ olacak biçimde $C$ ve $\kappa < 1$ sayılarının var olduğunu gösterin. $D_n$ 0'a ne kadar hızlı yakınsar?
:::

::: exercise exr:tplz-largest-eigenvalue {level=4 source=kacmurdockszego1953}
$a$, $\mathbb{T}$ üzerinde, $\theta$'ya göre ikinci türevi sürekli olan gerçek değerli bir fonksiyon olsun. $M$ maksimumuna tam olarak bir $\theta_0$ noktasında ulaşsın ve $a''(\theta_0) < 0$ olsun. $\lambda_n$, $T_n(a)$'nın en büyük özdeğeri olsun.

1. $s(\theta) = 2 - 2\cos(\theta - \theta_0)$ olsun. $c_1 s \le M - a \le c_2 s$ olan $c_1, c_2 > 0$ sabitlerinin var olduğunu gösterin.
2. $4 c_1 \sin^2 \frac{\pi}{2(n+1)} \le M - \lambda_n \le 4 c_2 \sin^2 \frac{\pi}{2(n+1)}$ olduğunu gösterin. Demek ki uzaklık $\frac{1}{n^2}$ mertebesindedir.
3. $\limsup_{n \to \infty} n^2 (M - \lambda_n) \le \frac{\pi^2}{2} |a''(\theta_0)|$ olduğunu gösterin. @ex:tplz-second-difference içindeki özvektörü kullanın.
4. $\lim_{n \to \infty} n^2 (M - \lambda_n) = \frac{\pi^2}{2} |a''(\theta_0)|$ olduğunu gösterin.
:::

::: exercise exr:tplz-jump-power {level=3 compute=true}
$\beta \in \mathbb{C}$ tam sayı olmasın ve $0 < \theta < 2\pi$ için $a(e^{i\theta}) = e^{i\beta(\theta - \pi)}$ olsun.

1. $a_k = \frac{\sin \pi\beta}{\pi(\beta - k)}$ olduğunu gösterin.
2. $x_j + y_k \ne 0$ olan $x_j$ ve $y_k$ sayıları için $C_n$, $\big( \frac{1}{x_j + y_k} \big)_{0 \le j, k \le n-1}$ matrisinin determinantı olsun. Şunu gösterin:
$$ \frac{C_{n+1}}{C_n} = \frac{1}{x_n + y_n} \prod_{j=0}^{n-1} \frac{(x_n - x_j)(y_n - y_j)}{(x_n + y_j)(x_j + y_n)} . $$
3. $\frac{D_{n+1}(a)}{D_n(a)} = \prod_{m=n+1}^{\infty} \big( 1 - \frac{\beta^2}{m^2} \big)$ olduğunu gösterin. Buradan $D_n(a) \, n^{\beta^2}$'nin 0 olmayan bir limiti olduğu sonucunu çıkarın.
4. $\beta = \frac14$, $\frac12$, $\frac34$ ve $\frac i2$ için ve $n = 4, 16, 64, 256$ için $D_n(a)$'yı hesaplayın ve $n$'nin kuvvetlerini kontrol edin. $\beta = \frac i2$ için $a$ nasıl bir fonksiyondur?
:::

::: exercise exr:tplz-lean-tridiagonal {level=2 lean=true}
$A_n$, köşegeninde 2, komşu iki köşegeninde $-1$ ve başka yerlerde 0 olan $n$ boyutlu matris olsun. Her $n \ge 0$ için $\det A_n = n + 1$ olduğunu Lean'de ispatlayın.
:::

## Konuşalım

1. Birinci limit teoremi $D_n$'nin üstel büyümesini, güçlü limit teoremi de sabit çarpanı bulur. $D_{1000}$'i üç basamağa kadar hesaplamak için ikisinden hangisini kullanırdınız ve önce neyi kontrol etmeniz gerekir?
2. $T_n(z)$ köşelerinin tek özdeğeri 0'dır, ama $T(z)$'nin spektrumu kapalı disktir. Bu, bir operatörün spektrumunu sonlu kesitlerinden hesaplama planı hakkında ne söyler?
3. Bir meslektaşınız şöyle diyor: “$T(ab) = T(a) T(b)$'nin hatası sürekli semboller için küçüktür, dolayısıyla onu göz ardı edebilirim.” Bu bölümün hangi hesaplarında hata, cevabın tamamıdır?
