---
title: "Kompakt öz-eşlenik bir operatörün fonksiyonları"
source: content/N7-functional-analysis/10-compact-spectral-theorem/04-cst-functions.md
source_hash: "21f96a6f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $f$ fonksiyonu köşegen bir matris üzerinde eleman eleman etki eder. @eq:cst-expansion açılımı onun kompakt öz-eşlenik bir operatör üzerinde de aynı biçimde etki etmesini sağlar.

## Açılımla fonksiyonlar

$T \in B(H)$ kompakt ve öz-eşlenik olsun; $\mu_n$ ve $e_n$, @thm:cst-spectral teoremindeki gibi olsun ve $P_0$, $\ker T$ üzerine ortogonal izdüşüm olsun. $f$, $\mu_n$'lerin ve $0$'ın kümesi üzerinde sınırlı bir fonksiyon olsun. Şöyle tanımlayın:
$$ f(T) x = \sum_n f(\mu_n) \langle e_n, x \rangle \, e_n + f(0) P_0 x . $$ {#eq:cst-function}
@thm:cst-spectral teoreminin 3. maddesi ve @thm:hilb-parseval gereğince $\lVert f(T) x \rVert^2 = \sum_n |f(\mu_n)|^2 |\langle e_n, x \rangle|^2 + |f(0)|^2 \lVert P_0 x \rVert^2$ olur. Demek ki $f(T)$ sınırlıdır ve $\lVert f(T) \rVert \le \sup |f|$'dir. $k \ge 1$ ile $f(\mu) = \mu^k$ için $T^k$'yi verir, çünkü $T^k e_n = \mu_n^k e_n$ ve $T^k P_0 = 0$'dır; $f(\mu) = 1$ ise $I$'yı verir. $f$ gerçek ise $f(T)$ öz-eşleniktir.

$f(0) = 0$ ve $f(\mu_n) \to 0$ olduğunu varsayın. $f_N(T)$, @eq:cst-function eşitliğinin ilk $N$ terimini tutsun. Sonlu ranklıdır ve $\lVert f(T) - f_N(T) \rVert \le \sup_{n > N} |f(\mu_n)| \to 0$ olur. Kompakt operatörler $B(H)$'nin kapalı bir alt uzayını oluşturur (@prop:fred-ideal), dolayısıyla $f(T)$ kompakttır.

## Karekökler

Her $x$ için $\langle x, T x \rangle \ge 0$ ise öz-eşlenik bir $T$ [[positive-operator|pozitiftir]]. O zaman her $\mu_n = \langle e_n, T e_n \rangle$ pozitiftir.

::: proposition prop:cst-square-root (Pozitif kompakt bir operatörün karekökü)
$T \in B(H)$ kompakt, öz-eşlenik ve pozitif olsun. O zaman
$$ R x = \sum_n \sqrt{\mu_n} \, \langle e_n, x \rangle \, e_n $$
operatörü kompakt, öz-eşlenik ve pozitiftir ve $R^2 = T$'dir. $B(H)$ içinde karesi $T$ olan tek pozitif operatör budur.
:::

::: proof
$R$, $f(0) = 0$ ve $\sqrt{\mu_n} \to 0$ olmak üzere, $f(\mu) = \sqrt{\mu}$ için @eq:cst-function operatörüdür. Demek ki $R$ kompakt ve öz-eşleniktir, $\langle x, R x \rangle = \sum_n \sqrt{\mu_n} |\langle e_n, x \rangle|^2 \ge 0$ olur ve $R^2 e_n = \mu_n e_n$ ile $R^2 P_0 = 0$ olduğundan $R^2 = T$'dir.

$S \in B(H)$, $S^2 = T$ olan pozitif bir operatör olsun. O zaman $S T = S^3 = T S$ olur. Demek ki $S$ her $\ker(\mu - T)$ özuzayını kendi içine gönderir: $T x = \mu x$ ise $T S x = S T x = \mu S x$ olur. $\mu \ne 0$ için bu özuzay sonlu boyutludur ve $S$'nin ona kısıtlaması, karesi $\mu I$ olan pozitif bir operatördür. @thm:spec-square-root gereğince $\sqrt{\mu} \, I$'ya eşittir. $x \in \ker T$ için $\lVert S x \rVert^2 = \langle x, S^2 x \rangle = \langle x, T x \rangle = 0$ olur. Demek ki $S$ ile $R$ her $e_n$ üzerinde ve $\ker T$ üzerinde aynıdır. İkisi de süreklidir, dolayısıyla @thm:cst-spectral teoreminin 3. maddesi gereğince $S = R$'dir.
:::

::: lean prop:cst-square-root
:::

$R$ operatörü, A2'deki gibi, $\sqrt{T}$ [[operator-square-root|kareköküdür]]. @exr:cst-sqrt-k, $\sqrt{K}$'yi bulur.

## Tekil değerler

Şimdi $H_1$ ve $H_2$ Hilbert uzayları ve $T \colon H_1 \to H_2$ kompakt olsun. O zaman $T^* T$ kompakttır (@prop:fred-ideal), öz-eşleniktir ve $\langle x, T^* T x \rangle = \lVert T x \rVert^2$ olduğundan pozitiftir. Aynı özdeşlik gereğince $\ker T^* T = \ker T$ de olur.

::: definition def:cst-singular-values (Kompakt bir operatörün tekil değerleri)
$T \colon H_1 \to H_2$, Hilbert uzayları arasında kompakt bir operatör olsun. $T$'nin [[singular-value|tekil değerleri]], kareleri $T^* T$'nin sıfırdan farklı özdeğerleri olan ve her biri, özuzayının boyutu kadar sayıda listelenen $s_1(T) \ge s_2(T) \ge \cdots > 0$ sayılarıdır.
:::

::: lean def:cst-singular-values
:::

Demek ki $T \ne 0$ için @prop:cst-norm-eigenvalue ve @thm:sptr-adjoint gereğince $s_1(T)^2 = \lVert T^* T \rVert = \lVert T \rVert^2$, dolayısıyla $s_1(T) = \lVert T \rVert$ olur. Bir matris için bunlar A1'in tekil değerleridir. $T$ öz-eşlenik ise $T^* T = T^2$'nin özdeğerleri $\mu_n^2$'dir ve $\mu_n$'ler modüllerine göre sıralandıktan sonra $s_n(T) = |\mu_n|$ olur.

::: theorem thm:cst-schmidt (Schmidt açılımı)
$T \colon H_1 \to H_2$, Hilbert uzayları arasında, tekil değerleri $s_n = s_n(T)$ olan kompakt bir operatör olsun. $(e_n)$, @thm:cst-spectral teoremindeki gibi, $T^* T$'nin, $T^* T e_n = s_n^2 e_n$ olan ortonormal özvektörleri ve $\tilde e_n = T e_n / s_n$ olsun. O zaman $(\tilde e_n)$, $H_2$ içinde ortonormaldir ve her $x \in H_1$ için şu geçerlidir:
$$ T x = \sum_n s_n \langle e_n, x \rangle \, \tilde e_n . $$ {#eq:cst-schmidt}
Sonsuz çoklukta $s_n$ varsa ilk $N$ terimin toplamı $T$'den, normu $s_{N+1}$ olan bir operatör kadar farklıdır.
:::

::: proof
İlk olarak $\langle \tilde e_m, \tilde e_n \rangle = \langle T e_m, T e_n \rangle / (s_m s_n) = \langle e_m, T^* T e_n \rangle / (s_m s_n) = (s_n / s_m) \langle e_m, e_n \rangle$ olur; bu, $m = n$ için $1$, aksi hâlde $0$'dır. $T^* T$ için @thm:cst-spectral teoreminin 3. maddesi gereğince her $x \in H_1$, $x_0 \in \ker T^* T = \ker T$ ile $x = \sum_n \langle e_n, x \rangle e_n + x_0$ biçimindedir. Sürekli $T$'yi uygulayın. $T e_n = s_n \tilde e_n$ olduğundan bu, @eq:cst-schmidt eşitliğini verir. Serinin geri kalanı $\sum_{n > N} s_n \langle e_n, x \rangle \tilde e_n$'dir. Bunun normu Bessel eşitsizliği gereğince en çok $s_{N+1} \lVert x \rVert$'tir ve $x = e_{N+1}$ için eşitlik geçerlidir.
:::

::: lean thm:cst-schmidt
:::

Demek ki Schmidt açılımı @prop:fred-finite-rank-limit önermesinin ikinci bir ispatını verir. @exr:cst-schmidt-best, rankı $N$ olan hiçbir operatörün $T$'ye $s_{N+1}$'den daha yakın olmadığını gösterir.

## $V$ operatörünün tekil değerleri

$V f(x) = \int_0^x f$ Volterra operatörünün özdeğeri yoktur (@ex:sptr-volterra-no-eigenvalue), ama tekil değerleri açık olarak bulunur. @ex:sptr-volterra-adjoint gereğince $V^* g(x) = \int_x^1 g$'dir.

::: proposition prop:cst-volterra-norm ($V$ operatörünün tekil değerleri) {lean="none: Mathlib does not have the complete system of cosines with half-integer frequencies on an interval"}
$V^* V$ operatörü, $L^2[0, 1]$ üzerinde çekirdeği $1 - \max(x, y)$ olan integral operatörüdür. Özdeğerleri $n \ge 1$ için $1/((n - \frac12)^2 \pi^2)$, özfonksiyonları $\sqrt2 \cos((n - \frac12) \pi x)$'tir ve bunlar $L^2[0, 1]$'in bir tam ortonormal sistemini oluşturur. Demek ki şunlar geçerlidir:
$$ s_n(V) = \frac{1}{(n - \frac12) \pi} , \qquad \lVert V \rVert = s_1(V) = \frac{2}{\pi} . $$
:::

::: proof
$g \in L^2[0, 1]$ için Fubini teoremi (@thm:fub-fubini) gereğince
$$ V^* V g(x) = \int_x^1 \! \int_0^t g(y) \, dy \, dt = \int_0^1 g(y) \big( 1 - \max(x, y) \big) \, dy , $$
olur, çünkü sabit $y$ için $t$ değişkeni $[\max(x, y), 1]$ üzerinden geçer. Sürekli bir $u$ için $w = V^* V u$ olsun. O zaman $w'(0) = 0$ ve $w(1) = 0$ ile $w'(x) = -\int_0^x u$ ve $w'' = -u$ olur.

Şimdi $u \ne 0$ ile $V^* V u = \mu u$ olsun. O zaman $\mu > 0$'dır, çünkü $\mu \lVert u \rVert^2 = \lVert V u \rVert^2$'dir ve $V$ birebirdir (@prop:bop-volterra-range). Demek ki $u = V^* V u / \mu$ süreklidir, sonra iki kez sürekli türevlenebilirdir ve $u'(0) = 0$ ile $u(1) = 0$ olmak üzere $-u'' = u/\mu$ olur. $\omega = 1/\sqrt{\mu}$ ile bu, $\cos \omega = 0$ olmak üzere $u = c \cos(\omega x)$ verir, dolayısıyla $\omega = (n - \frac12) \pi$'dir. Tersine, $u = \cos(\omega x)$ için $d = u - \omega^2 V^* V u$, $d'(0) = d(1) = 0$ olan doğrusal bir fonksiyondur, dolayısıyla $d = 0$'dır. $V^* V$'nin çekirdeği $\ker V = \{0\}$'dır ve @cor:cst-eigenbasis tam sistemi verir.
:::

Bu, $\lVert V \rVert = 2/\pi$'nin ikinci bir ispatıdır (@ex:bop-volterra-norm). Bölüm 3'teki Schur testinin ağırlıklarını da açıklar. $\cos(\pi x/2)$, $\sin(\pi x/2)$ çifti, $V e_1 = s_1 \tilde e_1$ ve $V^* \tilde e_1 = s_1 e_1$ ile, $V$'nin ilk Schmidt çiftidir, dolayısıyla bu ağırlıklarla Schur testi kesindir. Aynı biçimde $\sin(\pi x)$, $K$'nin $\lVert K \rVert$'ye ait bir özvektörüdür. @fig:cst-volterra içindeki resim ilk dört özfonksiyonu gösteriyor.

::: figure fig:cst-volterra {fig=n7-cst-volterra width=0.6}
$V^* V$'nin $[0, 1]$ üzerindeki $\cos((n - \frac12) \pi x)$ özfonksiyonları, $n = 1, 2, 3, 4$ için.
:::

Bir ayrıklaştırma aynı sayıları verir. Düğümleri $x_i = i/n$ ve ağırlıkları $w_i$ olan yamuk kuralı, özdeğer problemini $\sum_j w_j k(x_i, x_j) u_j = \mu u_i$'ye dönüştürür; bu, $\sqrt{w_i} u_i$ bilinmeyenleri için simetriktir.

::: algorithm alg:cst-kernel (Ayrıklaştırılmış bir çekirdeğin özdeğerleri)
$k$, $[0, 1]^2$ üzerinde sürekli simetrik bir çekirdek olsun. $a_{ij} = \sqrt{w_i} \, k(x_i, x_j) \sqrt{w_j}$ matrisini kurun, özdeğerlerini ve birim özvektörlerini @alg:cst-jacobi ile bulun ve her özvektörün elemanlarını $\sqrt{w_i}$'ye bölün. Bu, integral operatörünün yaklaşık özdeğerlerini ve düğümlerdeki özfonksiyonlarını verir.

```go file=examples/N7/compactspec/compactspec.go region=kernel
a := make([][]float64, n+1)
for i := range n + 1 {
    a[i] = make([]float64, n+1)
    for j := range n + 1 {
        a[i][j] = math.Sqrt(w[i]) * k(x[i], x[j]) * math.Sqrt(w[j])
    }
}
vals, vecs := Jacobi(a)
for _, u := range vecs {
    for i := range u {
        u[i] /= math.Sqrt(w[i])
    }
}
```
:::

$n = 200$ ile $1 - \max(x, y)$ çekirdeği için en büyük iki özdeğer $0.405287$ ve $0.045034$'tür; kesin değerler $4/\pi^2 = 0.405285$ ve $4/(9 \pi^2) = 0.045032$'dir.

::: check chk:cst-functions
1. $K$ için $K^2$'yi @eq:cst-function biçiminde yazın ve özdeğerlerini verin.
2. $T$ kompakt ve öz-eşlenik olsun; özdeğerleri tek $n$ için $1/n$, çift $n$ için $-1/n$ ve her biri basit olsun. $s_1(T)$, $s_2(T)$ ve $s_3(T)$'yi bulun.
3. $V V^*$ kompakt mıdır ve normu nedir?
:::
