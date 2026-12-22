---
title: "Min-max ve karşılaştırma"
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/07-psv-minmax.md
source_hash: "ecc4a69f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Courant formülü

$\frac{D(u, u)}{\lVert u \rVert^2}$ sayısı, $u \in V(U)$, $u \ne 0$'ın [[rayleigh-quotient|Rayleigh bölümüdür]]. Minimumu $\lambda_1$'dir (@sec:psv-general). Öteki özdeğerlerin de, hiçbir özfonksiyonun adını anmayan benzer bir formülü vardır. $U$ sınırlı, açık ve boş olmayan bir küme olsun.

::: theorem thm:psv-minmax (Courant'ın min-max formülü) {lean="none: needs the Dirichlet eigenfunctions of a bounded open set, which Mathlib does not have"}
Her $k \ge 1$ için şu geçerlidir:
$$ \lambda_k = \min_{\dim E = k} \ \max_{u \in E, \, u \ne 0} \frac{D(u, u)}{\lVert u \rVert^2} , $$ {#eq:psv-minmax}
burada $E$, $V(U)$'nun $k$ boyutlu alt uzayları üzerinden geçer. Minimuma $\varphi_1, \dots, \varphi_k$'nin germesi için ulaşılır.
:::

::: proof
$T$, @eq:psv-green-operator içindeki $G$ operatörünün $V(U)$ Hilbert uzayına kısıtlaması olsun; o zaman $D(Tu, v) = \langle u, v \rangle$'dir. $T$, $D$ için öz-eşleniktir. Kompakttır: $V(U)$'daki sınırlı bir dizinin, @thm:psv-eigenfunctions teoreminin ispatındaki Adım 2 gereğince, $L^2(U)$'da yakınsayan bir alt dizisi vardır ve $G$, $L^2(U)$'dan $V(U)$'ya sınırlıdır. Özvektörleri, $\frac{1}{\lambda_k}$ özdeğerleriyle, $\lambda_k^{-1/2} \varphi_k$ fonksiyonlarıdır ve oradaki Adım 4 gereğince $V(U)$'da tamdırlar. Demek ki $T$'nin $k$-ıncı pozitif özdeğeri, yinelenerek sayıldığında, $\frac{1}{\lambda_k}$'dir. $T$'nin $V(U)$ üzerindeki Rayleigh bölümü şudur:
$$ R_T(u) = \frac{D(Tu, u)}{D(u, u)} = \frac{\lVert u \rVert^2}{D(u, u)} . $$
@thm:cst-min-max gereğince $\frac{1}{\lambda_k}$, $\min_E R_T$'nin $k$ boyutlu bütün $E$'ler üzerinden maksimumudur ve bu maksimuma ilk $k$ özvektörün germesi için ulaşılır. Bu pozitif sayıların çarpmaya göre terslerini alın. O zaman maksimum ve minimum yer değiştirir.
:::

$N(\lambda)$ ya da $N_U(\lambda)$, en çok $\lambda$ olan $\lambda_k$'lerin, yinelenerek sayılan sayısı olsun. Teorem şunu söyler: $N(\lambda)$, $V(U)$'nun, elemanları $D(u, u) \le \lambda \lVert u \rVert^2$ eşitsizliğini sağlayan alt uzaylarının en büyük boyutudur.

## Daha büyük kümelerin tonları daha düşüktür

::: corollary cor:psv-monotone (Bölgeye göre monotonluk) {lean="none: needs the min-max formula for the Dirichlet eigenvalues, which Mathlib does not have"}
$U$ ve $U'$ sınırlı, açık ve boş olmayan kümeler olsun.

1. $U \subseteq U'$ ise bütün $k$'ler için $\lambda_k(U') \le \lambda_k(U)$'dur.
2. $U_1, \dots, U_p$, $U$'nun ayrık açık alt kümeleriyse bütün $\lambda$'lar için $N_U(\lambda) \ge N_{U_1}(\lambda) + \dots + N_{U_p}(\lambda)$'dır.
:::

Buna **bölgeye göre monotonluk** (domain monotonicity) denir. Nedeni şudur: $V(U)$'daki bir fonksiyon, $0$ ile genişletildiğinde, $V(U')$'de aynı integralleri olan bir fonksiyondur. Demek ki daha büyük bir kümenin daha çok deneme uzayı vardır. @exr:psv-monotone ayrıntıları ister. Bu ifadenin yalıtılmış sınırlar için yanlış olduğunu da gösterir.

@fig:psv-monotone iki disk arasındaki bir kare için sırayı gösteriyor. İlk özdeğerler küçük disk için $4 j_{0,1}^2 = 23.13$, kare için $2\pi^2 = 19.74$ ve büyük disk için $2 j_{0,1}^2 = 11.57$'dir.

::: figure fig:psv-monotone {fig=n9-psv-monotone width=0.9}
(a) Yarıçapı $\frac12$ olan içteğet diski ile yarıçapı $\frac{1}{\sqrt2}$ olan çevrel diski arasında birim kare. (b) Üç kümenin ilk dört özdeğeri; yukarıdan aşağıya içteğet disk, kare ve çevrel disk için. Her $k$ yerinde en büyük kümenin değeri en düşüktür.
:::

## Deneme fonksiyonlarından üst sınırlar

Her $u \in V(U)$, $\lambda_1 \le \frac{D(u, u)}{\lVert u \rVert^2}$ verir. İyi bir tahmin iyi bir sınır verir.

::: example ex:psv-trial (Bessel fonksiyonları olmadan davul)
Birim disk üzerinde $u = 1 - r^2$ olsun. @prop:psv-classical gereğince $V(B)$'dedir. O zaman $|\nabla u|^2 = 4r^2$'dir, dolayısıyla şunlar geçerlidir:
$$ D(u, u) = 2\pi \int_0^1 4 r^3 \, dr = 2\pi , \qquad \lVert u \rVert^2 = 2\pi \int_0^1 (1 - r^2)^2 \, r \, dr = \frac\pi3 . $$
Demek ki $\lambda_1 \le 6$'dır. Gerçek değer $j_{0,1}^2 = 5.7832$'dir; $\%4$'ten daha az bir farkla daha düşüktür. Fonksiyondaki hata özdeğerdeki hatadan büyüktür. Küçük $\delta$ ile $u = \varphi_1 + \delta \varphi_k$ için oran $\lambda_1 + \frac{\delta^2}{1 + \delta^2} (\lambda_k - \lambda_1)$'dir, dolayısıyla hata $\delta^2$ mertebesindedir.
:::

::: check chk:psv-minmax
1. @fig:psv-general içindeki L biçimli bölge, kenarı $2$ olan bir kare ile bir $(0, 2) \times (0, 1)$ dikdörtgeni arasındadır. $\lambda_1$ için hangi sınırlar çıkar?
2. “min” ve “max” yer değiştirirse @eq:psv-minmax neden yanlış olur?
3. Bir deneme fonksiyonu $\lambda_1$ için bir alt sınır verebilir mi?
:::
