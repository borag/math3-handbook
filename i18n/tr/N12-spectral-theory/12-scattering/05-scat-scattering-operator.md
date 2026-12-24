---
title: "Saçılma operatörü"
source: content/N12-spectral-theory/12-scattering/05-scat-scattering-operator.md
source_hash: "6a5fcf62"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Omega_\pm$ var olsun. Bir $\psi = \Omega_- \varphi_-$ durumu uzak geçmişte $e^{-itH_0} \varphi_-$ gibi hareket eder. Ayrıca $\psi \in \operatorname{ran} \Omega_+$ ise, $\Omega_+^* \Omega_+ = I$ olduğundan $\varphi_+ = \Omega_+^* \psi$ ile $\psi = \Omega_+ \varphi_+$'dır ve $\psi$ uzak gelecekte $e^{-itH_0} \varphi_+$ gibi hareket eder. Bir deneyin ölçtüğü şey $\varphi_- \mapsto \varphi_+$ dönüşümüdür: serbest durumlar girer, serbest durumlar çıkar.

::: definition def:scat-scattering-operator (Saçılma operatörü)
$(H, H_0)$ çiftinin **saçılma operatörü** (scattering operator) $S = \Omega_+^* \Omega_-$'dir.
:::

$\Omega_+^*$ ve $\Omega_-$ birer büzülme olduğundan $S$ de bir büzülmedir. $H$'den kurulur, ama serbest durumlar üzerinde etki eder ve serbest hareketle değişmelidir.

::: proposition prop:scat-commutes (Saçılma operatörü $H_0$ ile değişmelidir)
Her $s \in \mathbb{R}$ için $e^{isH_0} S = S e^{isH_0}$'dır. $\operatorname{ran} \Omega_+ = \operatorname{ran} \Omega_-$ ise, özel olarak $\Omega_\pm$ tam ise, $S$ üniterdir.
:::

::: proof
$-s$ ile @thm:scat-intertwining teoreminin 2. maddesi gereğince $e^{-isH} \Omega_+ = \Omega_+ e^{-isH_0}$'dır ve eşlenikler $\Omega_+^* e^{isH} = e^{isH_0} \Omega_+^*$ verir. Demek ki şu geçerlidir:
$$ e^{isH_0} S = \Omega_+^* e^{isH} \Omega_- = \Omega_+^* \Omega_- e^{isH_0} = S e^{isH_0} . $$
Bir $\Omega$ izometrisi için $\Omega \Omega^*$, $\operatorname{ran} \Omega$ üzerine $P$ ortogonal izdüşümüdür: öz-eşleniktir, $(\Omega \Omega^*)^2 = \Omega \Omega^*$'dır ve $\Omega \varphi$'yi sabit bırakır. $P_\pm$, $\operatorname{ran} \Omega_\pm$ üzerine izdüşümler olsun. O zaman şu geçerlidir:
$$ S^* S = \Omega_-^* P_+ \Omega_- , \qquad S S^* = \Omega_+^* P_- \Omega_+ . $$
Görüntüler eşitse $P_+ \Omega_- = \Omega_-$ ve $P_- \Omega_+ = \Omega_+$'dır, dolayısıyla $S^* S = \Omega_-^* \Omega_- = I$ ve $S S^* = I$'dır.
:::

Demek ki $S$, $D(H_0)$'ı kendi içine götürür ve $H_0$'ın her spektral izdüşümüyle değişmelidir (@exr:scat-commutes). $H_0$'ın bir çarpma biçiminde (@thm:spub-multiplication-form) her enerji üzerinde ayrı ayrı etki eder. $\mathbb{R}^3$ üzerinde $H_0 = -\Delta$ için Fourier dönüşümü $L^2(\mathbb{R}^3)$'ü, $\lambda = 4\pi^2 |\xi|^2$ enerjisinin, değerleri yönler küresinin $L^2$'sinde olan fonksiyonları olarak yazar. O zaman $S$ her $\lambda$'da, $L^2(S^2)$ üzerindeki bir $S(\lambda)$ operatörüyle, yani **saçılma matrisi** (scattering matrix) ile etki eder [@yafaev1992]. Bir boyutta $k^2$ enerjisindeki uzay $e^{ikx}$ ve $e^{-ikx}$ ile gerilir ve $S(k)$, elemanları sonraki kısmın iletim ve yansıma katsayıları olan bir $2 \times 2$ matristir [@teschl2014]. Üniterliği, doğrudan ispatladığımız $|r|^2 + |t|^2 = 1$ eşitliğini içerir.

::: check chk:scat-scattering-operator
1. $\lVert S \rVert \le 1$ ve $S^* = \Omega_-^* \Omega_+$ olduğunu gösterin.
2. $\Omega_+ = \Omega_-$ ise $S$ nedir?
:::
