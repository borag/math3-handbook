---
title: Alıştırmalar
source: content/N20-geometric-measure-theory/05-densities-marstrand/exercises.md
source_hash: "daea455b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Burada $C$, ortadaki üçte birlerin atılmasıyla elde edilen Cantor kümesidir. $C$ ile ilgili alıştırmalarda $\nu$ onun doğal ölçüsüdür ve $s = \log 2/\log 3$ olur.

::: exercise exr:mdns-three-radii {level=1}
$q(0, r) = \nu(\overline{B}(0, r))/(2r)^s$ değerini $r = \frac19$, $\frac29$ ve $\frac13$ için hesaplayın. Kesin değerleri ve dört ondalık basamağı verin.
:::

::: exercise exr:mdns-three-segments {level=1}
Düzlemdeki üç doğru parçasının bir ortak ucu vardır ve bu parçalar başka hiçbir yerde kesişmez. $E$ bunların birleşimi olsun. $\Theta^1(\mathcal{H}^1 \llcorner E, x)$ değerini $E$'nin her $x$ noktasında bulun. $E$ düzenli midir?
:::

::: exercise exr:mdns-point-mass {level=1}
Bir $\mu$ nokta kütlesi ve $s > 0$ için $I_s(\mu)$ değerini hesaplayın. Bir nokta kütlesi ile başka bir sonlu ölçünün toplamının enerjisi sonlu olabilir mi?
:::

::: exercise exr:mdns-segment-projection {level=1}
$A$, $\alpha$ yönünde, uzunluğu $1$ olan bir doğru parçası olsun. $p_\theta(A)$ kümesinin uzunluğunu ve boyutunu her $\theta \in [0, \pi)$ için bulun.
:::

::: exercise exr:mdns-square-corner {level=2}
$Q = [0, 1]^2$ olsun. $\operatorname{Tan}(\mu, 0)$ kümesini $Q$ üzerindeki Lebesgue ölçüsü için ve $Q$'nun sınırı üzerindeki uzunluk için bulun. Bu iki durumun birinde bir teğet ölçü düzgün müdür?
:::

::: exercise exr:mdns-line-uniform {level=2}
$\mathbb{R}$ üzerindeki her $1$-düzgün ölçünün Lebesgue ölçüsünün bir katı olduğunu gösterin. $\mathbb{Z}$'nin sayma ölçüsünün düzgün dağılımlı olduğunu, ama hiçbir $s > 0$ için $s$-düzgün olmadığını gösterin.
:::

::: exercise exr:mdns-uniform-support {level=2}
$\nu$, $s > 0$ olmak üzere $\mathbb{R}^n$ üzerinde $s$-düzgün olsun ve $S$ onun desteği olsun. Bütün $x \in S$ ve $r > 0$ için $0 < \mathcal{H}^s(S \cap \overline{B}(x, r)) < \infty$ olduğunu ve $\dim_H S = s$ olduğunu gösterin.
:::

::: exercise exr:mdns-lower-upper {level=2}
$\nu$-hemen her $x$ için $\Theta_*^s(\mathcal{H}^s \llcorner C, x) \le 4^{-s}$ olduğunu gösterin. Orada üst ve alt yoğunluk en az hangi çarpanla farklıdır? $m$ basamağından sonra art arda birçok $0$ basamağı olan noktaları kullanın.
:::

::: exercise exr:mdns-sum-uniform {level=2}
$\nu_1$ ve $\nu_2$, $\mathbb{R}^n$ üzerinde $s$-düzgün olsun.

1. İki destek eşitse $\nu_1 + \nu_2$ ölçüsünün $s$-düzgün olduğunu gösterin.
2. $n = 2$, $s = 1$ olsun ve $\nu_i$ ölçüleri, aralarındaki uzaklık $1$ olan iki paralel doğru üzerindeki uzunluk olsun. Toplam düzgün dağılımlı mıdır? $1$-düzgün müdür?
3. Aynı soruları kesişen iki doğru için cevaplayın.
:::

::: exercise exr:mdns-energy-levels {level=2}
$\mu$, $\mathbb{R}^n$ üzerinde sonlu bir Radon ölçüsü ve $s > 0$ olsun. Şunu gösterin:
$$ I_s(\mu) = s \int \int_0^\infty \frac{\mu(\overline{B}(x, r))}{r^{s+1}} \, dr \, d\mu(x) . $$
Bundan, $I_s(\mu) < \infty$ ise $\mu$-hemen her $x$ için $\Theta^s(\mu, x) = 0$ olduğu sonucunu çıkarın.
:::

::: exercise exr:mdns-product-energy {level=2}
$\mu$ ve $\nu$, sırasıyla $\mathbb{R}^n$ ve $\mathbb{R}^k$ üzerinde sonlu Radon ölçüleri ve $s, t > 0$ olsun. $I_{s+t}(\mu \times \nu) \le I_s(\mu) \, I_t(\nu)$ olduğunu gösterin. Bundan, boş olmayan kompakt kümeler için $\dim_H(A \times B) \ge \dim_H A + \dim_H B$ sonucunu çıkarın.
:::

::: exercise exr:mdns-infinite-measure {level=2}
$A$ bir Borel kümesi olsun. $\mu$ de $\mu \ne 0$, $\mu(\mathbb{R}^n \setminus A) = 0$ ve en az bir $s > 0$ için $I_s(\mu) < \infty$ koşullarını sağlayan sonlu bir Radon ölçüsü olsun. $\mathcal{H}^s(A) = \infty$ olduğunu gösterin.
:::

::: exercise exr:mdns-four-corner {level=2 compute=true}
$\lambda$, dört köşeli Cantor kümesi $F$'nin, $k$ düzeyindeki her kareye $4^{-k}$ kütlesini veren doğal ölçüsü olsun ve $Q(r) = \lambda(\overline{B}(0, r))/(2r)$ olsun.

1. $r < 3$ için $Q(r/4) = Q(r)$ olduğunu gösterin.
2. $Q(\frac34) = \frac16$ ve $Q(\frac{\sqrt{17}}{4}) \ge \frac{3}{2\sqrt{17}}$ olduğunu gösterin. Bundan, $F$'nin $0$ noktasında yoğunluğu olmadığı sonucunu çıkarın.
3. Yuvarın içindeki kareleri ve çemberin kestiği kareleri sayan bir programla $Q$'nun en küçük ve en büyük değerini üç ondalık basamağa kadar bulun.
:::

::: exercise exr:mdns-cantor-energy {level=2}
Bütün $x \in \mathbb{R}$ ve $r > 0$ için $\nu(\overline{B}(x, r)) \le 4 r^s$ olduğunu gösterin. Bundan, $0 < t < s$ için $I_t(\nu) < \infty$ olduğu ve $I_s(\nu) = \infty$ olduğu sonucunu çıkarın.
:::

::: exercise exr:mdns-plane-lines {level=3}
$\nu$, $\mathbb{R}^2$ üzerinde sabiti $c$ ve desteği $S$ olan $1$-düzgün bir ölçü olsun. $S$'nin bir doğru olduğunu ve $\nu = \frac c2 \mathcal{H}^1 \llcorner S$ olduğunu gösterin. $0 \in S$ olsun.

1. $S$ hiçbir doğrunun içinde kalmasın. $I(t) = \int e^{-t|z|^2} d\nu(z)$ olsun. $\int e^{-t|z|^2} e^{2t z \cdot y} \, d\nu(z) = e^{t|y|^2} I(t)$ eşitliğinin $y \in S$ için sağlandığını gösterin. $t \to 0$ için açılım yapın ve bir $b$ vektörü ile izi $1$ olan simetrik bir $M \ge 0$ matrisi bulun; bunlar $2 b \cdot y + y \cdot My = |y|^2$ eşitliğini bütün $y \in S$ için sağlasın.
2. Bundan, $S$'nin bir parabolün içinde ya da iki paralel doğrunun içinde kaldığı sonucunu çıkarın.
3. $\nu = \frac c2 \mathcal{H}^1 \llcorner S$ olduğunu, dolayısıyla $\mathcal{H}^1(S \cap \overline{B}(y, r)) = 2r$ eşitliğinin bütün $y \in S$ ve $r > 0$ için sağlandığını gösterin. Her iki durumu da eleyin.
:::

::: exercise exr:mdns-frostman-line {level=3}
$A \subset \mathbb{R}$ kompakt ve $0 < s \le 1$ olsun, $\mathcal{H}^s_\infty(A) > 0$ sağlansın. $\varphi(t) = \mathcal{H}^s_\infty(A \cap (-\infty, t])$ olsun. $\varphi$'nin, $A$ üzerinde bir $\mu$ ölçüsünün dağılım fonksiyonu olduğunu ve bu ölçünün $\mu(\overline{B}(x, r)) \le \omega_s r^s$ eşitsizliğini bütün $x$ ve $r > 0$ için sağladığını gösterin. Kütlesini @thm:mdns-frostman ile karşılaştırın.
:::

::: exercise exr:mdns-lean {level=3 lean=true}
Lean'de Mathlib ile çalışın. `μ`, bir `X` metrik uzayı üzerinde bir ölçü olsun. `μ U ≤ b * Metric.ediam U ^ d` eşitsizliği, çapı en çok `ε` olan bütün `U` kümeleri için sağlansın; burada `ε > 0` olur ve `b` ne `0` ne de `⊤` değerine eşittir. `μ E ≤ b * μH[d] E` eşitsizliğini her `E` kümesi için ispatlayın, `d ≤ dimH E` eşitsizliğini de `μ E ≠ 0` ise ispatlayın.
:::

::: exercise exr:mdns-lines-in-space {level=4 source=mattila1995}
$A \subset \mathbb{R}^3$ kompakt olsun ve bir $e \in S^2$ birim vektörü için $p_e(x) = x \cdot e$ olsun. $\sigma$, $S^2$'nin yüzey ölçüsü olsun.

1. $\int_{S^2} |z \cdot e|^{-t} d\sigma(e) = \frac{4\pi}{1 - t} |z|^{-t}$ eşitliğini $z \ne 0$ ve $0 < t < 1$ için gösterin.
2. $\dim_H p_e(A) = \min(\dim_H A, 1)$ eşitliğinin $\sigma$-hemen her $e$ için sağlandığını gösterin.
3. $p_e(A)$ kümesinin uzunluğunun, $\sigma$-hemen her $e$ için, $\dim_H A > 1$ ise pozitif olduğunu gösterin.
4. Boyutu $1$ olan öyle bir kompakt $A$ kümesi bulun ki 2. maddedeki istisnai $e$ vektörlerinin kümesinin boyutu $1$ olsun.
:::

## Konuşalım

1. Bir arkadaşınız şöyle diyor: “Bir fraktal için bir yuvarın kütlesi, bir sabit çarpan farkıyla $r^s$ olur.” Bu hangi kümeler için doğrudur ve Marstrand teoremi buna ne ekler?
2. Dört köşeli Cantor kümesinin de bir doğru parçasının da boyutu $1$'dir. Bu bölümdeki hangi ölçümler onları birbirinden ayırır?
3. Frostman lemmasını yollardaki trafikle karşılaştırın. Kapasiteler nelerdir ve örtü nedir?

Proje: bir görüntüden bir nokta kümesi alın. Her noktaya aynı kütleyi verin, yuvarların kütlesinin yarıçapa göre grafiğini logaritmalarla çizin ve bir eğim arayın. Eğim hangi ölçeklerde anlamlıdır?
