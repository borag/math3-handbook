---
title: "Alıştırmalar"
source: content/N8-fourier-analysis/10-pontryagin-duality/exercises.md
source_hash: "86039f38"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:pont-z6 {level=1}
$\mathbb{Z}/6\mathbb{Z}$'nin karakterlerini $1$'deki değerleriyle listeleyin. Bunların hangileri dual grubu üretir ve hangileri $\{0, 3\}$ alt grubu üzerinde $1$'dir?
:::

::: exercise exr:pont-torus {level=1}
$A$, $m \times m$ türünde bir tam sayı matrisi olsun ve $\mathbb{T}^m$ üzerinde $\theta \mapsto A\theta$ ile etki etsin. $n \in \mathbb{Z}^m$ için $\chi_n(\theta) = e^{i n \cdot \theta}$ olsun. $\chi_n(A\theta) = \chi_{A^{\mathsf T} n}(\theta)$ olduğunu gösterin.
:::

::: exercise exr:pont-circle-haar {level=1}
$\mu$, $\{|z| = 1\}$ çemberi üzerinde toplam kütlesi $1$ olan Haar ölçüsü olsun. $n \in \mathbb{Z}$ için $\int z^n \, d\mu(z)$'yi hesaplayın. $\mu$'nün $z \mapsto z^2$ altındaki görüntüsü nedir?
:::

::: exercise exr:pont-dual-z {level=2}
$\mathbb{T}$'nin bütün kapalı alt gruplarını bulmak için $\hat{\mathbb{T}} \cong \mathbb{Z}$'yi ve @prop:pont-subgroups önermesini kullanın.
:::

::: exercise exr:pont-dual-r {level=2}
$G$, $\frac{dx}{x}$ Haar ölçüsüyle, çarpma altında $(0, \infty)$ grubu olsun. $\hat G$'yi ve dual ölçüyü bulun. $f(x) = x e^{-x}$'in dönüşümünü gama fonksiyonuyla yazın.
:::

::: exercise exr:pont-total-mass {level=2}
1. $G$ kompakt ve $\mu(G) = M$ olsun. $1$ sabitinin dönüşümünü hesaplayın ve $\hat G$'nin her noktasının dual kütlesinin $\frac1M$ olduğunu gösterin.
2. $G$ ayrık ve her noktanın kütlesi $m$ olsun. $\hat G$'nin toplam dual kütlesinin $\frac1m$ olduğunu gösterin.
:::

::: exercise exr:pont-exp-positive {level=2}
$e^{-|x|}$'in $\mathbb{R}$ üzerinde pozitif tanımlı olduğunu ters çevirme kullanmadan ispatlayın. @eq:pont-square eşitliğini, $x > 0$ için $f(x) = e^{-x}$ ve $x \le 0$ için $f(x) = 0$ ile kullanın.
:::

::: exercise exr:pont-schur {level=2}
$\varphi$ ve $\psi$, $G$ üzerinde pozitif tanımlı olsun. $\varphi \psi$ ve $e^{\varphi}$'nin pozitif tanımlı olduğunu gösterin. Bochner teoremini kullanmayın.
:::

::: exercise exr:pont-which {level=2}
$\mathbb{R}$ üzerindeki şu fonksiyonların hangileri pozitif tanımlıdır? Böyle olan her durumda ölçüyü bulun.
$$ \cos^2 2\pi x , \qquad \frac{1}{1 + x^2} , \qquad e^{-x^4} , \qquad \cos 2\pi x - \tfrac12 . $$
:::

::: exercise exr:pont-dual-examples {level=3}
Bu, @thm:pont-dual-examples teoreminin 1. maddesini keskinleştirir.

1. $\chi \colon \mathbb{R} \to \mathbb{C}$, @eq:pont-wave denklemini sağlayan Lebesgue ölçülebilir bir fonksiyon olsun. $\chi$'nin sürekli olduğunu gösterin.
2. $\mathbb{R}$'den çembere, sürekli olmayan bir homomorfizma kurun.
:::

::: exercise exr:pont-compact-discrete {level=3}
Bu, @thm:pont-compact-discrete teoremine bir ektir.

1. $G$, sayılabilir bir tabanı olan kompakt bir grup olsun. $\hat G$'nin sayılabilir olduğunu gösterin.
2. $G$ ayrık ve sayılabilir olsun. $\hat G$'nin metriklenebilir olduğunu gösterin.
:::

::: exercise exr:pont-plancherel {level=3}
$G$ kompakt ve $\mu(G) = 1$ olsun ve karakterlerin $G$'nin noktalarını ayırdığını varsayın. $\hat G$ üzerinde sayma ölçüsüyle, @thm:pont-plancherel ve @thm:pont-inversion teoremlerini $G$ için ispatlayın. Bochner teoremini kullanmayın.
:::

::: exercise exr:pont-duality {level=3}
$G$ kompakt olsun ve karakterlerin $G$'nin noktalarını ayırdığını varsayın. @thm:pont-duality teoremini $G$ için ispatlayın.
:::

::: exercise exr:pont-krein {level=3}
$\varphi$, bir LCA grubu üzerinde pozitif tanımlı olsun. Şunu gösterin:
$$ |\varphi(x) - \varphi(y)|^2 \le 2 \varphi(0) \operatorname{Re} \big( \varphi(0) - \varphi(x - y) \big) . $$
$\varphi$, $0$'da sürekli ise $G$ üzerinde düzgün sürekli olduğunu çıkarın.
:::

::: exercise exr:pont-pontryagin {level=4 source=pontryagin1934}
Pontryagin'in dualitesini kompakt gruplar ve ayrık gruplar için ispatlayın.

1. $G$ ayrık olsun. Bir alt grubun her karakterini $G$'ye genişletin ve karakterlerin noktaları ayırdığını çıkarın. @thm:pont-duality teoremini $G$ için ispatlayın.
2. $G$ kompakt ve $f \in C(G)$, $f = f^*$ olsun. $T g = f * g$'nin $L^2(G)$ üzerinde kompakt öz-eşlenik bir operatör olduğunu ve özuzaylarının öteleme altında değişmez olduğunu gösterin. Bu uzaylarda karakterler bulun ve karakterlerin noktaları ayırdığını çıkarın. @exr:pont-duality alıştırmasını kullanın.
:::

::: exercise exr:pont-weil {level=4 source=weil1940}
$H$, bir $G$ LCA grubunun kapalı bir alt grubu olsun.

1. $f \in C_c(G)$ için $f^\flat(x + H) = \int_H f(x + h) \, dh$ olsun. $f \mapsto f^\flat$'nin $C_c(G)$'yi $C_c(G/H)$ üzerine gönderdiğini ve $G/H$ üzerinde uygun bir Haar ölçüsünün $\int_G f = \int_{G/H} f^\flat$ verdiğini gösterin.
2. $G/H$ üzerinde ters çevirmeyi varsayın. $\int_H f$ ve $\int_{H^\perp} \hat f$ ile bir Poisson toplama formülü ifade edin ve onu uygun bir fonksiyon sınıfı için ispatlayın.
:::

::: exercise exr:pont-scaling-compute {level=2 compute=true}
@alg:pont-scaling algoritmasını $N = 16, 64, 256, 1024$ için $e^{-\pi x^2}$'ye ve $e^{-|x|}$'e uygulayın. $\xi_k$ noktalarındaki en büyük hataları karşılaştırın. Birinci hatanın neden daha $N = 64$'te yuvarlamanın altına düştüğünü, ikincinin ise büyük $N$ için neden $\frac{0.297}{N}$ gibi davrandığını açıklayın.
:::

::: exercise exr:pont-lean {level=2 lean=true}
Sonlu değişmeli bir gruptan onun dualinin dualine giden $x \mapsto e_x$ dönüşümünün birebir örten olduğunu ve $e_x(\chi) = \chi(x)$ olduğunu Lean'de ifade edin. İkisini de Mathlib'den ispatlayın.
:::

## Konuşalım

- Bir arkadaşınıza, çember üzerindeki bir fonksiyonun katsayılarının indislerinin neden gerçek sayılar değil de tam sayılar olduğunu açıklayın.
- Grubunuzla tartışın: sonlu bir grup, üreteçlerin bir seçimiyle dualine izomorftur. İkinci duale giden dönüşüm neden hiçbir seçim gerektirmez?
- Ana fikri kendi sözlerinizle anlatın: bir grup üzerindeki ölçü, ters çevirme formülündeki çarpanı nasıl belirler?
- Proje: doğrunun rastgele noktalarında, çadır ve kutu için $(\varphi(x_j - x_k))$ matrisinin en küçük özdeğerini hesaplayın.
