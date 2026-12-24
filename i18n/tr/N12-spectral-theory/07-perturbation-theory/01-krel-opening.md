---
title: "Hidrojen atomu öz-eşlenik midir?"
source: content/N12-spectral-theory/07-perturbation-theory/01-krel-opening.md
source_hash: "91d9ba12"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Schrödinger 1926'da hidrojenin enerji düzeylerini bir diferansiyel operatörün özdeğerleri olarak buldu. $\hbar^2/2m$'nin ve yükün karesinin $1$ olduğu birimlerde bu operatör şudur:
$$ H u = -\Delta u - \frac{1}{|x|} u , \qquad u \in C_c^\infty(\mathbb{R}^3) . $$ {#eq:krel-hydrogen}
İyi tanımlıdır, çünkü kutupsal koordinatlarla $\int_{|x| < 1} |x|^{-2} \, dx = 4\pi$'dir (@thm:cvar-polar), dolayısıyla $u/|x| \in L^2(\mathbb{R}^3)$'tür. Simetriktir, çünkü $V(x) = -1/|x|$ potansiyeli gerçek değerlidir. $\psi(x) = e^{-|x|/2}$ ve $r = |x| > 0$ için $\Delta \psi = (\frac14 - \frac1r) \psi$'dir, dolayısıyla orijinin dışında $H \psi = -\frac14 \psi$ olur. Bu, enerjisi $-\frac14$ olan, hidrojenin temel durumudur (@fig:krel-opening).

$e^{-itH}$ zaman evrimi ve spektral ölçüler yalnızca öz-eşlenik bir operatör için vardır (@thm:spub-spectral). Birkaç öz-eşlenik genişleme, farklı spektrumlu birkaç fizik yasası verirdi. Demek ki soru, $H$'nin öz-eşlenik genişlemesinin tek bir tane olup olmadığıdır; yani kapanışının öz-eşlenik olup olmadığıdır.

Sınırlı bir gerçek potansiyel için cevap evettir: @prop:sadj-sum-product önermesinin 3. maddesi gereğince $-\Delta + V$, $H^2(\mathbb{R}^3)$ üzerinde öz-eşleniktir ve $C_c^\infty(\mathbb{R}^3)$'e kısıtlaması esasen öz-eşleniktir. Ama $1/|x|$ sınırlı değildir. Bölüm 2'deki Weyl yöntemi her seferinde tek bir açısal momentumla çalışır ve birkaç elektron için işe yaramaz. Kato soruyu 1951'de bütün atomlar için cevapladı [@kato1951]. Fikri, $V$'nin tekil parçasının $-\Delta$ ile karşılaştırıldığında küçük olduğudur. $L^2$'de normalleştirilmiş $u = e^{-r^2/2s^2}$ Gauss fonksiyonu için $\lVert \nabla u \rVert^2 = \frac{3}{2s^2}$, buna karşılık $\langle u, V u \rangle = -\frac{2}{\sqrt\pi \, s}$'dir. @sec:krel-relative bunu bir tanım hâline getirir ve @sec:krel-kato-rellich Kato teoremini ispatlar.

::: check chk:krel-opening
1. $\psi$'nin zayıf Laplasyeninin $(\frac14 - \frac1r) \psi$ fonksiyonu olduğu kabul edilirse $\psi(x) = e^{-|x|/2}$'nin $H^2(\mathbb{R}^3)$'te olduğunu gösterin. $\psi / |x|$, $L^2$'de midir?
2. Normalleştirilmiş Gauss fonksiyonu için $|\langle u, V u \rangle| = \lVert \nabla u \rVert^2$ olan $s$ genişliğini bulun ve $s \to 0$ iken $|\langle u, V u \rangle| / \lVert \nabla u \rVert^2 \to 0$ olduğunu gösterin.
:::
