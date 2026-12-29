---
title: "Bir hiperdüzlemden, bir üst sınırla"
source: content/N15-several-complex-variables/12-ohsawa-takegoshi/01-otex-opening.md
source_hash: "01715996"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 6.6'da holomorf bir fonksiyonu, sözde dışbükey bir bölgenin $\Omega' = \Omega \cap \{ z_n = 0 \}$ diliminden $\Omega$'nın tamamına genişlettik. İspat, genişlemenin büyüklüğü hakkında hiçbir şey söylemez. Bu bölümde bir üst sınır arıyoruz.

*Soru.* $f \in A^2(\Omega')$ olsun. Şunu sağlayan bir $F \in \mathcal{O}(\Omega)$ genişlemesi var mıdır:
$$ \int_\Omega \lvert F \rvert^2 \, d\lambda \le C \int_{\Omega'} \lvert f \rvert^2 \, d\lambda , $$ {#eq:otex-question}
ve $C$ sayısı hangi verilere bağlıdır? Solda $\lambda$, $\mathbb{C}^n$'nin Lebesgue ölçüsüdür. Sağda ise $z' = (z_1, \ldots, z_{n-1})$ koordinatları için $\mathbb{C}^{n-1}$'in Lebesgue ölçüsüdür.

::: example ex:otex-product (Bir çarpım)
$\Omega = \Omega' \times D$ olsun; burada $\Omega' \subset \mathbb{C}^{n-1}$ ve $D \subset \mathbb{C}$ sınırlı bölgelerdir ve $0 \in D$'dir. $F(z', z_n) = f(z')$ sabit genişlemesi @eq:otex-question eşitsizliğini $C = \lambda(D)$ ile sağlar. Bu, en iyi genişleme olmayabilir: merkezi $\frac12$ ve yarıçapı 1 olan $D$ diski için @exr:otex-capacity-disc içinde $C = \frac{9}{16} \pi$ buluyoruz.

Şimdi $D = D(0, R)$ olsun. O zaman $f \ne 0$ için hiçbir $C < \pi R^2$ sayısı yeterli değildir. $F$, integrali sonlu olan bir genişleme olsun. Hemen her $z'$ için $F(z', \cdot)$ fonksiyonu $A^2(D)$'dedir ve @prop:hsev-mean ile Cauchy-Schwarz eşitsizliği şunu verir:
$$ \lvert f(z') \rvert^2 = \lvert F(z', 0) \rvert^2 \le \frac{1}{\pi R^2} \int_D \lvert F(z', z_n) \rvert^2 \, d\lambda(z_n) . $$
$z'$ üzerinden integral alıyoruz ve bu, $\int_\Omega \lvert F \rvert^2 \ge \pi R^2 \int_{\Omega'} \lvert f \rvert^2$ verir.
:::

Demek ki $\Omega \subseteq \mathbb{C}^{n-1} \times D(0, R)$ kümeleri için umabileceğimiz en iyi sayı $C = \pi R^2$'dir. Ohsawa ve Takegoshi 1987'de, sınırlı $\Omega$ için, sonlu bir $C$'nin yeterli olduğunu ve bunun yalnızca $n$'ye ve $\Omega$'nın çapına bağlı olduğunu ispatladı [@ohsawatakegoshi1987]. Üstelik teoremleri iki yanda da, herhangi bir çoklu alt harmonik $\varphi$ ile, bir $e^{-\varphi}$ ağırlığına izin verir ve $C$, $\varphi$'ye bağlı değildir. Błocki 2013'te $C = \pi R^2$'nin doğru olduğunu ispatladı [@blocki2013].

Bunu Kısım 12.2-12.5'te ispatlıyoruz. Araç, ikinci bir ağırlıkla kullanılan Hörmander teoremidir. Bölümün geri kalanında uygulamalar vardır. Kısım 12.6'da Bergman çekirdeği için bir alt sınır, Kısım 12.7'de Siu teoremi vardır. Kısım 12.8 çarpan idealleri, Kısım 12.9 bir parametreyle değişen bölgeler üzerinedir. Bunları mümkün kılan, $\varphi$'deki özgürlüktür.

::: check chk:otex-opening
1. $D = \{ 0 < \lvert z_n - 1 \rvert < 2 \}$ olmak üzere $\Omega = \Omega' \times D$ olsun. Sabit genişlemeyi, $g(0) = 1$ olan bir $g \in A^2(D)$ için $f(z') \, g(z_n)$ genişlemesiyle karşılaştırın. Mümkün olan en küçük $C$ sayısı nedir?
2. $\Omega = \Omega' \times \mathbb{C}$ için @eq:otex-question biçiminde bir üst sınır neden geçerli olamaz?
:::
