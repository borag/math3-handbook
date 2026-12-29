---
title: "Çözümler"
source: content/N15-several-complex-variables/11-bergman-kernel/solutions.md
source_hash: "1fbdb545"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:berg-opening
1. $F'(z) = \frac{2i}{(z+i)^2}$ ve $\lvert F'(i) \rvert = \frac12$'dir. $F(i) = 0$ olduğundan $m_H(i) = \frac14 \cdot \frac1\pi = \frac{1}{4\pi}$ elde ederiz.
2. $m_\Omega(a) \ge m_{\Omega'}(a)$. $\Omega'$ üzerindeki bir fonksiyonun $\Omega$'ya kısıtlamasının $a$'daki değeri aynıdır ve integrali daha büyük değildir.
3. $\lvert c \rvert = 1$ olan $f = c / \sqrt\pi$ sabitleri. @eq:berg-disc-norm gereğince öteki her katsayı integrali artırır, ama $f(0)$'ı artırmaz.
:::

::: answer chk:berg-kernel
1. $\int_\Delta z \, d\lambda = 0$ ve $\int_\Delta \lvert z \rvert^2 \, d\lambda = \frac\pi2$'yi kullanıyoruz. Demek ki $(f, z) = \int (1 - 2i \bar z) z \, d\lambda = - i \pi$'dir ve $(z, f) = i\pi$ bunun karmaşık eşleniğidir. $w = \frac i2$ için $\bar w = - \frac i2$ ve $K_w(z) = \frac{1}{\pi (1 + \frac i2 z)^2}$'dir.
2. Farklı kümelerdeki noktalar için 0'dır. $A^2(\Omega)$ uzayı, fonksiyonlar 0 ile devam ettirilerek, $A^2(\Omega_1)$ ve $A^2(\Omega_2)$'nin ortogonal toplamıdır. $z, w \in \Omega_1$ için $K_{\Omega_1}(z, w)$'dir.
3. Kompakt kümeler üzerindeki, 1. maddede verilen üst sınır. $e^{-\varphi}$ 0'a yakınsa bir fonksiyon büyük olup küçük bir norma sahip olabilir.
:::

::: answer chk:berg-examples
1. Birinci çift için $\langle z, w \rangle = 0$'dır, dolayısıyla $K = \frac{2}{\pi^2} = 0.2026$'dır. İkinci çift için $\langle z, w \rangle = \frac12 \cdot \overline{\frac i2} = - \frac i4$'tür, dolayısıyla $K = \frac{2}{\pi^2} (1 + \frac i4)^{-3} = 0.1373 - 0.1241 \, i$'dir.
2. $\Delta \setminus \{0\}$ üzerinde $\int \lvert z \rvert^{-2} \, d\lambda = 2\pi \int_0^1 \frac{d\varrho}{\varrho} = \infty$'dur. $T$ üzerinde $z$ değişkeni, alanı $\pi \lvert w \rvert^2$ olan bir diski tarar. Bu çarpan $\lvert w \rvert^{-2}$'yi götürür ve integral $\pi^2$'dir.
3. Hiçbirinde. $B_2$, $\Delta^2$ ve $E$ için sınırda $K_\Omega(z, z) \to \infty$ olduğu formüllerden görülür. $T$ üzerinde $q = \lvert z \rvert^2 / \lvert w \rvert^2 < 1$ olsun. O zaman $K_T = \bigl( \pi^2 \lvert w \rvert^2 (1 - q)^2 (1 - \lvert w \rvert^2)^2 \bigr)^{-1}$'dir. Bir sınır noktasında $w \to 0$ ya da $\lvert w \rvert \to 1$ ya da $q \to 1$'dir ve öteki çarpanlar en çok 1'dir.
:::

::: answer chk:berg-metric
1. $\sqrt2 \int_0^{1/2} \frac{dt}{1 - t^2} = \sqrt2 \operatorname{artanh} \frac12 = \frac{\log 3}{\sqrt2} = 0.777$.
2. Burada $1 - \lvert z \rvert^2 = \frac34$'tür. $v = (1, 0)$ için değer $3 \bigl( \frac43 + \frac14 \cdot \frac{16}{9} \bigr) = \frac{16}{3}$'tür. $v = (0, 1)$ için $3 \cdot \frac43 = 4$'tür.
3. $f = 1$. 0 sınır noktasında oran $1 / \frac1\pi = \pi$'ye yaklaşır.
:::

::: answer chk:berg-boundary
1. $\rho = \frac{1}{2R} (\lvert z \rvert^2 - R^2)$ ile gradyanın uzunluğu sınırda 1'dir ve $\lambda = \frac{1}{2R}$'dir. Demek ki limit $\frac{1}{4 \pi^2 R}$'dir. Çekirdek $\frac{2 R^2}{\pi^2 (R^2 - \lvert z \rvert^2)^3}$ ve $R^2 - \lvert z \rvert^2 = d (2R - d)$'dir. Bu, aynı sayı olan $\frac{2 R^2}{\pi^2 (2R)^3}$'ü verir.
2. $E_-$ kümesi $\Phi(\Omega \cap U)$'nun tamamını içerir ve monotonluk yeterlidir. $E_+$ kümesinin $V$'nin içinde olması gerekmez. Demek ki yalnızca $K_{\Phi(\Omega \cap U)} \le K_{E_+ \cap V}$ olduğunu biliriz ve lemma $E_+ \cap V$'yi $E_+$ ile karşılaştırır.
3. İki çemberde de $\frac{1}{4\pi}$'dir. $n = 1$ için her açık küme sözde dışbükeydir, her pürüzsüz sınır noktası güçlü sözde dışbükeydir ve çarpım boştur.
:::

::: answer chk:berg-hypersurface
1. $\rho = \operatorname{Im} w$ ile $\rho_{\bar z} = 0$ ve $\rho_{\bar w} = \frac i2$'dir. Demek ki bir çarpan farkıyla $L = \partial / \partial \bar z$'dir ve $[L, \bar L] = 0$'dır.
2. Yalnızca $w^2$; holomorf bir fonksiyonun kısıtlamasıdır. @eq:berg-heisenberg ile $L \bar z = 1$ ve $L \lvert z \rvert^2 = z$ elde ederiz.
:::

::: answer chk:berg-bochner
1. @prop:berg-cr içinde. $\partial\Omega$'nın bütün noktalarında $\bar\partial f_1 = 0$ olan bir $f_1$ genişlemesi yalnızca bir CR fonksiyonu olan $f$ için vardır.
2. Hayır. @eq:berg-sphere-field ile $L(\bar z w) = w^2 \ne 0$ elde ederiz. Demek ki bir CR fonksiyonu değildir. Türevsiz bir neden de vardır. $\bar z w \cdot z \bar w$'nin küre üzerindeki integrali pozitiftir. Kapalı yuvar üzerinde sürekli ve içeride holomorf olan bir $F$ için $\int F \cdot z \bar w \, d\sigma = 0$'dır: $z$ yerine $e^{i\theta} z$ koyun ve $\theta$ üzerinden ortalama alın.
3. O zaman içeride $\alpha = \rho \beta_1$, dışarıda 0'dır. Bu form süreklidir, ama genel olarak $C^1$ sınıfından değildir ve @thm:hart-compact uygulanamaz.
:::

::: answer chk:berg-lewy-extension
1. $\rho = \lvert z \rvert^2 + \lvert w \rvert^2 - 1 < 0$ olan iç yana. $(1, 0)$ yakınında @ex:berg-sphere içindeki $\sum_k e^{-\sqrt k} z^k$ fonksiyonu dış yana genişlemez. Genişlediğini varsayın ve $w = 0$ alın. O zaman genişleme ile serinin değerleri $\lvert z \rvert = 1$ çemberinin bir yayı üzerinde aynıdır. Morera teoremi gereğince seri $z = 1$'in ötesine holomorf olarak genişler. Merkezi $\frac12$ ve yarıçapı $\frac12$ olan kapalı disk birim çemberle yalnızca $1$'de kesişir. Demek ki $\frac12$'deki Taylor serisi bir $x > 1$'de yakınsar. Katsayıları, $\ge 0$ olan sayıların toplamlarıdır. Demek ki çift toplamın sırasını değiştirebiliriz ve toplam $\sum_k e^{-\sqrt k} x^k$'dir. Ama bu seri ıraksar.
2. Bu $w$'ler için $\alpha(\cdot, w)$ formu 0'dır, dolayısıyla $u_0(\cdot, w) = 0$'dır. Özdeşlik teoremi bunu, $\lvert z \rvert > r$ olmak üzere bütün $w \in V$'lere taşır.
:::

::: answer chk:berg-lewy
1. $u = \bar z$.
2. Yansıtmada. $V$ fonksiyonunun sınır değerleri $2\pi\psi$'dir ve @thm:harm-schwarz-reflection bunların gerçek olmasını gerektirir.
3. $(0, 1)$ yakınında evet: orada $\psi(t) = t^3$'tür ve $\psi' = 3t^2$ gerçek analitiktir, dolayısıyla Cauchy-Kovalevskaya teoremi bir çözüm verir. $(0, 0)$ yakınında hayır, çünkü $\lvert t \rvert^3$, $C^1$ sınıfındandır, ama gerçek analitik değildir.
:::

## Alıştırmalar

::: solution exr:berg-radius
@eq:berg-transform içinde $F(z) = \frac{z - a}{R}$ kullanın:
$$ K(z, w) = \frac{1}{R^2} \cdot \frac{1}{\pi \bigl( 1 - \frac{(z - a) \overline{(w - a)}}{R^2} \bigr)^2} = \frac{R^2}{\pi \bigl( R^2 - (z - a) \overline{(w - a)} \bigr)^2} . $$
:::

::: solution exr:berg-center
$F(z) = (z_1 / a_1, \ldots, z_n / a_n)$ doğrusal dönüşümü $\Omega$'yı $B_n$ üzerine götürür ve $\det F' = (a_1 \cdots a_n)^{-1}$'dir. @eq:berg-transform ve @eq:berg-ball gereğince şu geçerlidir:
$$ K_\Omega(0, 0) = \frac{n!}{\pi^n \, a_1^2 \cdots a_n^2} . $$
$\Omega$'nın hacmi $a_1^2 \cdots a_n^2 \cdot \frac{\pi^n}{n!}$'dir, dolayısıyla iki sayının çarpımı 1'dir.
:::

::: solution exr:berg-product
$(w, w') \in \Omega_1 \times \Omega_2$'yi sabit tutun ve $k(z, z') = K_{\Omega_1}(z, w) \, K_{\Omega_2}(z', w')$ alın. Bu fonksiyon holomorftur ve Fubini teoremi gereğince $\lVert k \rVert^2 = K_{\Omega_1}(w, w) K_{\Omega_2}(w', w') < \infty$'dur.

$f \in A^2(\Omega_1 \times \Omega_2)$ olsun. Fubini teoremi gereğince hemen her $z'$ için $f(\cdot, z') \in A^2(\Omega_1)$'dir. Bu $z'$'ler için şu geçerlidir:
$$ \int_{\Omega_1} \overline{K_{\Omega_1}(z, w)} \, f(z, z') \, d\lambda(z) = f(w, z') , \qquad \lvert f(w, z') \rvert^2 \le K_{\Omega_1}(w, w) \int_{\Omega_1} \lvert f(z, z') \rvert^2 \, d\lambda(z) . $$
İkinci formül $f(w, \cdot) \in A^2(\Omega_2)$ olduğunu gösterir. $\bar k f$ fonksiyonu integrallenebilirdir, dolayısıyla şu geçerlidir:
$$ (k, f) = \int_{\Omega_2} \overline{K_{\Omega_2}(z', w')} \, f(w, z') \, d\lambda(z') = f(w, w') . $$
$A^2(\Omega_1 \times \Omega_2)$'de yalnızca bir fonksiyon bütün $f$'ler için bu özelliği taşır ve o da çekirdektir.
:::

::: solution exr:berg-entire
1. $f \in A^2(\mathbb{C}^n)$ ve $a \in \mathbb{C}^n$ olsun. Yarıçapları $\delta$ olan polidisk için @eq:hsev-l2-bound gereğince her $\delta > 0$ için $\lvert f(a) \rvert^2 \le (\pi \delta^2)^{-n} \lVert f \rVert^2$'dir. $\delta \to \infty$ alın.
2. Ağırlık yalnızca $\lvert z_j \rvert$ sayılarına bağlıdır. Demek ki @prop:berg-reinhardt önermesinin ispatı $d\lambda$ yerine $e^{-\lvert z \rvert^2} d\lambda$ ile de yürür ve tek terimliler bir tam ortogonal sistemdir. Kutupsal koordinatlarda şu geçerlidir:
$$ \lVert z^\alpha \rVert_\varphi^2 = \prod_{j=1}^n 2\pi \int_0^\infty \varrho^{2\alpha_j + 1} e^{-\varrho^2} \, d\varrho = \pi^n \alpha! , \qquad K_\varphi(z, w) = \frac{1}{\pi^n} \sum_\alpha \frac{z^\alpha \bar w^\alpha}{\alpha!} = \frac{1}{\pi^n} \, e^{\langle z, w \rangle} . $$
:::

::: solution exr:berg-punctured
$\Delta \setminus \{0\}$ kümesi bir Reinhardt bölgesidir. $k \in \mathbb{Z}$ için $\int \lvert z \rvert^{2k} \, d\lambda = 2\pi \int_0^1 \varrho^{2k+1} \, d\varrho$'dur ve bu yalnızca $k \ge 0$ için sonludur. @prop:berg-reinhardt önermesinin ispatı gereğince $f \in A^2(\Delta \setminus \{0\})$'ın Laurent serisi yalnızca $\Lambda = \mathbb{N}_0$'daki kuvvetleri içerir. Demek ki bu bir kuvvet serisidir ve $f$'nin $\Delta$'ya genişlemesini tanımlar. Bir noktanın ölçüsü 0'dır, dolayısıyla norm aynıdır.

O hâlde $A^2(\Delta \setminus \{0\})$, aynı iç çarpımla, $A^2(\Delta)$'nın bütün elemanlarının kısıtlamalarının uzayıdır. Çekirdek $\frac{1}{\pi (1 - z \bar w)^2}$'dir.
:::

::: solution exr:berg-triangle
$T$ üzerinde $w \ne 0$'dır ve $z = 0$ olabilir. Demek ki $z^a w^b$, $a \ge 0$ ve $b \in \mathbb{Z}$ için holomorftur. Önce $\lvert z \rvert < \lvert w \rvert$ üzerinde integral alın:
$$ \lVert z^a w^b \rVert^2 = \int_\Delta \lvert w \rvert^{2b} \, \frac{\pi \lvert w \rvert^{2a+2}}{a + 1} \, d\lambda(w) = \frac{2\pi^2}{a+1} \int_0^1 \varrho^{2(a + b) + 3} \, d\varrho . $$
Bu, ancak ve ancak $a + b \ge -1$ ise sonludur ve o zaman $\frac{\pi^2}{(a+1)(a+b+2)}$'dir.

$m = a + b + 1 \ge 0$, $x = z \overline{z'}$ ve $y = w \overline{w'}$ alın. O zaman $x^a y^b = \frac1y \bigl( \frac xy \bigr)^a y^m$'dir ve şu geçerlidir:
$$ K_T = \frac{1}{\pi^2 y} \sum_{a=0}^\infty (a+1) \Bigl( \frac xy \Bigr)^a \sum_{m=0}^\infty (m+1) \, y^m = \frac{1}{\pi^2 \, y \, \bigl( 1 - \frac xy \bigr)^2 (1 - y)^2} . $$
Bu, @eq:berg-triangle eşitliğidir.
:::

::: solution exr:berg-increasing
$k_\nu = K_{\Omega_\nu}(\cdot, w)$ ve $c_\nu = K_{\Omega_\nu}(w, w)$ olsun. @thm:berg-kernel teoreminin 5. maddesi gereğince $c_\nu$ sayıları azalır ve en az $K_\Omega(w, w)$'dir. $c$ bunların limiti olsun.

Her $Q \subset \Omega$ kompakt kümesi bir $\Omega_\mu$'nün içindedir. $\nu \ge \mu$ için $k_\nu$'nün $\Omega_\mu$ üzerindeki normu en çok $\sqrt{c_\nu} \le \sqrt{c_1}$'dir. Demek ki $\Omega_\mu$ için @eq:berg-compact gereğince $\nu \ge \mu$ olan $k_\nu$ fonksiyonlarının $Q$ üzerinde ortak bir üst sınırı vardır. $\Omega_1, \Omega_2, \ldots$ için @thm:hsev-montel ve bir köşegen dizisi gereğince, $(k_\nu)$'nün her alt dizisinin, $\Omega$ üzerinde bir $k \in \mathcal{O}(\Omega)$'ya yerel düzgün yakınsayan bir alt dizisi vardır.

$k(w) = c$'dir. $k_\nu$'ler 0 ile devam ettirilerek, @thm:mct-fatou gereğince $\lVert k \rVert^2 \le \lim c_\nu = c$'dir. $c > 0$ ise @thm:berg-kernel teoreminin 4. maddesi $K_\Omega(w, w) \ge \lvert k(w) \rvert^2 / \lVert k \rVert^2 \ge c$ verir. $c = 0$ için de bu doğrudur. Demek ki $c = K_\Omega(w, w)$'dir ve $K_w = K_\Omega(\cdot, w)$ ile şu geçerlidir:
$$ \lVert k - K_w \rVert^2 = \lVert k \rVert^2 - 2 \operatorname{Re} (K_w, k) + \lVert K_w \rVert^2 \le c - 2c + c = 0 . $$
Demek ki böyle her alt dizi için $k = K_w$'dir. O hâlde bütün $(k_\nu)$ dizisi $K_w$'ye yerel düzgün yakınsar.
:::

::: solution exr:berg-bidisc
@ex:berg-metric-ball gereğince $[0, 1]$ üzerindeki bir $\gamma = (\gamma_1, \gamma_2)$ eğrisinin uzunluğu, $h_j = \lvert \gamma_j' \rvert / (1 - \lvert \gamma_j \rvert^2)$ ile $\sqrt2 \int_0^1 \sqrt{h_1^2 + h_2^2} \, dt$'dir. $\gamma$, $(0, 0)$'dan $(r, s)$'ye gitsin.

*Alt sınır.* $\int_0^1 h_1 \, dt \ge R = \operatorname{artanh} r$ olduğunu gösteriyoruz. $r > 0$ için $t_0$, $\gamma_1$'in son sıfırı olsun. $t > t_0$ için $\bigl\lvert \frac{d}{dt} \lvert \gamma_1 \rvert \bigr\rvert \le \lvert \gamma_1' \rvert$'dir, dolayısıyla $h_1$ en az $\operatorname{artanh} \lvert \gamma_1 \rvert$'in türevi kadardır. $t_0$'dan 1'e integral alın. Aynı biçimde $\int h_2 \, dt \ge S = \operatorname{artanh} s$'dir. $\int (h_1, h_2) \, dt$ vektörünün uzunluğu en çok uzunluğun integralidir. Demek ki $\gamma$'nın uzunluğu en az $\sqrt2 \sqrt{R^2 + S^2}$'dir.

*Bu uzunlukta bir eğri.* $\gamma(t) = (\tanh(Rt), \tanh(St))$ alın. O zaman $h_1 = R$ ve $h_2 = S$'dir. Uzaklık şudur:
$$ \sqrt{2} \, \sqrt{(\operatorname{artanh} r)^2 + (\operatorname{artanh} s)^2} . $$
$0 < s < r$ için $h_1 / h_2$ oranı, $(0, 0)$'dan $(r, s)$'ye giden doğru parçası üzerinde sabit değildir. Demek ki doğru parçası $\gamma$'dan daha uzundur.
:::

::: solution exr:berg-isometry
@eq:berg-metric-ball gereğince $\lvert v \rvert_0^2 = (n+1) \lvert v \rvert^2$'dir. Demek ki $A = F'(0)$ doğrusal dönüşümü bütün $v$'ler için $\lvert A v \rvert = \lvert v \rvert$'yi sağlar ve üniterdir. $A^{-1} \circ F$ dönüşümü $B_n$'yi $B_n$'nin içine götürür, 0'ı sabit bırakır ve orada türevi $I$'dır. @thm:hsev-cartan gereğince birim dönüşümdür. Demek ki $F = A$'dır.

$\varphi_a$ otomorfizmalarıyla daha fazlası çıkar. Bergman metriğini yalnızca tek bir noktada koruyan holomorf bir $B_n \to B_n$ dönüşümü bir otomorfizmadır.
:::

::: solution exr:berg-annulus-projection
Kutupsal koordinatlarda $k \ne -1$ için $\int_A \overline{z^k} \, \bar z \, d\lambda = 0$'dır. $k = -1$ için $\overline{z^{-1}} \, \bar z = 1$ fonksiyonunun integrali $\pi (1 - r^2)$'dir. @ex:berg-annulus gereğince $\lVert z^{-1} \rVert^2 = 2\pi \log \frac1r$'dir. Demek ki şu geçerlidir:
$$ P_A \bar z = \frac{1 - r^2}{2 \log(1/r)} \cdot \frac1z , \qquad u = \bar z - \frac{1 - r^2}{2 \log(1/r)} \cdot \frac1z . $$
Burada $u = \bar z - P_A \bar z$, $\bar\partial u = d\bar z$'yi çözer ve $A^2(A)$'ya ortogonaldir. Demek ki en küçük normlu çözümdür. Disk üzerinde bu çözüm $\bar z$'dir (@ex:berg-projection).
:::

::: solution exr:berg-one-variable
@eq:berg-heisenberg içindeki $L = \frac{\partial}{\partial\bar z} - i z \frac{\partial}{\partial u}$'yu kullanın. $f$ yalnızca $z$'ye bağlıysa $L f = \partial f / \partial \bar z = 0$'dır, dolayısıyla $f$, $z$'nin holomorf bir fonksiyonudur. $f$ yalnızca $u$'ya bağlıysa $z \ne 0$ olan noktalarda da $- i z f'(u) = 0$'dır. Demek ki $f' = 0$'dır ve $f$ sabittir.

$\operatorname{Im} w = 0$ düz hiperyüzeyi üzerinde ikinci cevap farklıdır: orada $u$'nun her $C^1$ fonksiyonu bir CR fonksiyonudur.
:::

::: solution exr:berg-flat-piece
$M$ üzerinde, bir çarpan farkıyla, yalnızca $\partial / \partial\bar z$ alanı vardır. $f$ fonksiyonu $z$'ye bağlı değildir, dolayısıyla bir CR fonksiyonudur.

$F$ genişleme olsun. $w \mapsto F(0, w)$ fonksiyonu 0 yakınında $\{ \operatorname{Im} w \ge 0 \}$ üzerinde sürekli ve $\operatorname{Im} w > 0$ için holomorftur. Gerçek eksen üzerinde $h(w)$ gerçek değerlerini alır. @thm:harm-schwarz-reflection teoreminin 2. maddesi gereğince 0 yakınında holomorf bir fonksiyona genişler. Demek ki $h$, 0 yakınında gerçek analitiktir.

Örneğin $h(0) = 0$ olan $h(u) = e^{-1/u^2}$ pürüzsüzdür ve 0'da gerçek analitik değildir. Öteki yan için $w \mapsto F(0, -w)$'yi kullanın. Demek ki $M$ ve $f$ pürüzsüz olduğu hâlde bu $f$, $M$'nin hiçbir yanına genişlemez.
:::

::: solution exr:berg-moments
1. @thm:berg-bochner gereğince kapalı yuvar üzerinde sürekli, içeride holomorf ve $S$ üzerinde $F = f$ olan bir $F$ fonksiyonu vardır. $\zeta = (z, w) \in S$ için $q(\zeta) = z^a w^b$ ve $m = a + b \ge 1$ olsun. $\lambda \mapsto \lambda^m F(\lambda \zeta)$ fonksiyonu $\lvert \lambda \rvert \le 1$ için sürekli, $\lvert \lambda \rvert < 1$ için holomorftur ve $\lambda = 0$'da 0'dır. Demek ki birim çember üzerindeki ortalaması 0'dır. $\sigma$ ölçüsü $\zeta \mapsto e^{i\theta} \zeta$ altında değişmez. Buradan şu çıkar:
$$ \int_S f q \, d\sigma = \int_S \Bigl( \frac{1}{2\pi} \int_0^{2\pi} F(e^{i\theta} \zeta) \, e^{i m \theta} \, d\theta \Bigr) q(\zeta) \, d\sigma(\zeta) = 0 . $$
2. $f = \lvert z \rvert^2$ alın. Aynı dönme bütün $\theta$'lar için $\int_S f q \, d\sigma = e^{i m \theta} \int_S f q \, d\sigma$ verir, dolayısıyla integral 0'dır. Ama $L f = z w \ne 0$'dır (@ex:berg-boundary-sphere).

Tek değişkende, bütün $k \ge 0$ için $\oint f z^{k} \, dz = 0$ koşulu yeterlidir de. Burada yeterli değildir.
:::

::: solution exr:berg-compute
1. $r_0 = \lvert z \rvert^2 + \lvert w \rvert^4 - 1$ olsun. Gerçek koordinatlı bir noktada gerçek gradyanı $(2z, 4 w^3)$'tür. $p$'de bu $(\sqrt3, \sqrt2)$'dir ve uzunluğu $\sqrt5$'tir. Demek ki $\nu = \frac{1}{\sqrt5} (\sqrt3, \sqrt2)$ ve $\rho = r_0 / \sqrt5$'tir. $p$'deki karmaşık teğet vektörler $\frac{1}{\sqrt5} (\sqrt2, -\sqrt3)$ birim vektörünün katlarıdır. $r_0$'ın Levi formu, $4 \lvert w \rvert^2 = 2$ olmak üzere $\lvert v_1 \rvert^2 + 4 \lvert w \rvert^2 \lvert v_2 \rvert^2$'dir. Buradan şu çıkar:
$$ \lambda = \frac{1}{\sqrt5} \cdot \frac{2 + 2 \cdot 3}{5} = \frac{8}{5\sqrt5} = 0.71554 , \qquad \lim_{d \to 0} d^3 K_E = \frac{\lambda}{2 \pi^2} = 0.03625 . $$
2. Normlar @ex:berg-ellipsoid içindedir. Program bunların logaritmalarını kullanır, çünkü büyük $a$ için $a!$ sayıları fazla büyüktür.

```go file=examples/N15/bergman/bergman.go region=kernel
// LogNorm gives the logarithm of ‖z^a w^b‖² on a domain.
type LogNorm func(a, b int) float64

func lgamma(x float64) float64 {
    v, _ := math.Lgamma(x)
    return v
}

// Ball is for |z|² + |w|² < 1, Bidisc for |z|, |w| < 1.
func Ball(a, b int) float64 {
    return 2*math.Log(math.Pi) + lgamma(float64(a+1)) + lgamma(float64(b+1)) - lgamma(float64(a+b+3))
}

func Bidisc(a, b int) float64 {
    return 2*math.Log(math.Pi) - math.Log(float64(a+1)*float64(b+1))
}

// Ellipsoid is for |z|² + |w|⁴ < 1.
func Ellipsoid(a, b int) float64 {
    c := float64(b+3) / 2
    return 2*math.Log(math.Pi) + lgamma(float64(a+1)) + lgamma(c) -
        math.Log(float64(b+1)) - lgamma(float64(a+1)+c)
}

// Diagonal sums |z^a w^b|² / ‖z^a w^b‖² for a, b < n, with x = |z|² > 0
// and y = |w|² > 0.
func Diagonal(norm LogNorm, x, y float64, n int) float64 {
    lx, ly := math.Log(x), math.Log(y)
    s := 0.0
    for a := range n {
        for b := range n {
            s += math.Exp(float64(a)*lx + float64(b)*ly - norm(a, b))
        }
    }
    return s
}

// Limit multiplies the kernel at p - dν by d³. The point p and the normal ν
// have real coordinates.
func Limit(norm LogNorm, p, nu [2]float64, d float64, n int) float64 {
    z, w := p[0]-d*nu[0], p[1]-d*nu[1]
    return d * d * d * Diagonal(norm, z*z, w*w, n)
}
```

$n = 200$ ile toplam, $d = 0.1$ için $0.03872$ verir. $d = 0.01$ için daha çok terim gerekir: $n = 2000$, $0.03648$ verir. @eq:berg-ellipsoid kapalı biçimi aynı sayıları ve $d = 0.0001$ için $0.03625$'i verir. Sınırın yakınında seri yavaştır, çünkü gereken terim sayısı her değişkende $\frac1d$ gibi büyür.
:::

::: solution exr:berg-annulus-zeros
$\ell = \log \frac1r$ olsun.

1. $t = -r$ için @eq:berg-annulus içindeki iki kuvvet de $(-r)^k$'dir, dolayısıyla şu geçerlidir:
$$ g(-r) = \frac{1}{2 \ell} + 2 \sum_{k=1}^\infty (-1)^k b_k , \qquad b_k = \frac{k \, r^k}{1 - r^{2k}} . $$
$b_{k+1} / b_k \le \frac{k+1}{k} \, r \le 2r < 1$'dir. Demek ki $b_k$'ler 0'a azalır ve dönüşümlü toplam en az $-b_1$'dir. Bu, $g(-r) \ge \frac{1}{2\ell} - \frac{2r}{1 - r^2}$ verir ve bu alt sınır ancak ve ancak $r \ell < \frac14 (1 - r^2)$ ise pozitiftir. $r \log \frac1r$ fonksiyonu $r < \frac1e$ için artar. Demek ki $r \le \frac1{10}$ için en çok $\frac{\log 10}{10} < 0.231$'dir ve $\frac14 (1 - r^2) \ge 0.247$'dir.
2. $q = r^2$ ve $q < x < 1$ olsun. $t = -x$'in kuvvetleri için $\frac{1}{1 - q^k} = 1 + \frac{q^k}{1 - q^k}$'yi ve $\sum_{k \ge 1} k (-x)^k = - \frac{x}{(1+x)^2}$'yi kullanıyoruz:
$$ g(-x) = \frac{1}{2\ell} - \frac{x}{(1 + x)^2} + \sum_{k=1}^\infty (-1)^k \, \frac{k \, q^k}{1 - q^k} \bigl( x^k + x^{-k} \bigr) . $$
Seri, 1'e yakın $x$ için düzgün yakınsar. Demek ki $x \to 1$ için limit şudur:
$$ \frac{1}{2\ell} - \frac14 + 2 \sum_{k=1}^\infty (-1)^k \, \frac{k \, q^k}{1 - q^k} . $$
Son toplam negatiftir, çünkü terimlerinin işaretleri dönüşümlüdür, mutlak değerleri azalır ve birinci terim negatiftir. Ayrıca $\frac{1}{2\ell} \le \frac{1}{2 \log 10} < 0.218$'dir. Demek ki limit negatiftir.
3. $x \mapsto g(-x)$ fonksiyonu $(r^2, 1)$ üzerinde süreklidir. $x = r$'de pozitif, 1 yakınında negatiftir. Demek ki bir $x_0 \in (r, 1)$ sıfırı vardır. $\lvert z \rvert^2 = x_0$ ve $w = -z$ için $t = -x_0 \ne 0$ ve $\pi t \, K_A(z, -z) = g(-x_0) = 0$'dır. $F \colon A \to D$ biholomorf ise @eq:berg-transform $K_D(F(z), F(-z)) = 0$ verir, çünkü determinantlar 0 değildir.

Böyle sıfırları, $r < e^{-2}$ olan dairesel halkalar için, ilk bulan Skwarczyński'dir [@skwarczynski1969]. Rosenthal bunu $0 < r < 1$ olan bütün $r$'lere genişletti [@dinew2010].
:::

::: solution exr:berg-proper
1. $\Omega_1 = \{ z \in \Omega : \det F'(z) \ne 0 \}$ olsun. @thm:hsev-inverse gereğince bu açık küme, üzerlerinde $F$'nin birebir olduğu açık kümelerin sayılabilir bir birleşimidir. Demek ki üzerlerinde $F$'nin birebir olduğu $B_i$ Borel kümelerinin sayılabilir bir ayrık birleşimidir. $f \in A^2(\Omega')$ için her $B_i$ üzerindeki değişken değiştirmesi şunu verir:
$$ \int_\Omega \lvert f \circ F \rvert^2 \, \lvert \det F' \rvert^2 \, d\lambda = \sum_i \int_{F(B_i)} \lvert f \rvert^2 \, d\lambda = \int_{\Omega'} N \, \lvert f \rvert^2 \, d\lambda \le m \, \lVert f \rVert^2 , $$
burada $N(w) \le m$, $w$'nin $\Omega_1$'deki ters görüntülerinin sayısıdır. Demek ki $T f = (f \circ F) \det F'$, $A^2(\Omega)$'dadır ve $\lVert T f \rVert^2 \le m \lVert f \rVert^2$'dir. $\lVert f \rVert \le 1$ ve $\lvert f(F(z)) \rvert^2 = K_{\Omega'}(F(z), F(z))$ olan bir $f$ seçin. O zaman @thm:berg-kernel teoreminin 4. maddesi gereğince $\lvert T f(z) \rvert^2 \le m \, K_\Omega(z, z)$'dir.
2. Burada $E = F^{-1}(B_2)$ ve $\det F' = 2w$'dir. $B_2$'nin ikinci koordinatı $\ne 0$ olan her noktasının tam olarak iki ters görüntüsü vardır. Demek ki hemen her yerde $N = 2$'dir ve $T / \sqrt2$ normları ve iç çarpımları korur. $z^a w^b$'yi, $w$'nin kuvveti tek sayı olan bir tek terimlinin katı olan $\sqrt2 \, z^a w^{2b+1}$'e götürür ve böyle her tek terimli ortaya çıkar. Demek ki $B_2$ üzerinde tek terimlilerden oluşan bir $(e_j)$ tam ortonormal sistemi, $E$ üzerinde böyle bir sistemin tek kısmını verir. @eq:berg-monomials içinde $K_E$'nin tek kısmı şudur:
$$ \sum_j \tfrac{1}{\sqrt2} \, T e_j(z, w) \, \overline{\tfrac{1}{\sqrt2} \, T e_j(z', w')} = \tfrac12 \cdot 2w \cdot 2 \overline{w'} \, K_{B_2}\bigl( F(z, w), F(z', w') \bigr) . $$
*Kontrol.* @eq:berg-ellipsoid gösterimiyle $y$'ye göre tek kısım şudur:
$$ \frac{1}{4 \pi^2 s^3} \Bigl( \frac{3s - y}{(s - y)^3} - \frac{3s + y}{(s + y)^3} \Bigr) = \frac{1}{4 \pi^2 s^3} \cdot \frac{16 \, s^3 y}{(s^2 - y^2)^3} = \frac{4 y}{\pi^2 (1 - x - y^2)^3} . $$
@eq:berg-ball gereğince bu, $2 y \, K_{B_2}(F(z, w), F(z', w'))$'dür.
:::

::: solution exr:berg-wong
$e = (0, \ldots, 0, 1)$ ve $\eta B_n = \{ \eta \zeta : \zeta \in B_n \}$ yazıyoruz.

*Adım 1.* $A = \Psi'(0)$ ve $v, v'$ birim vektörler olsun. $\lambda \mapsto \langle \Psi(\lambda v), v' \rangle$ fonksiyonu $\Delta$'yı $\Delta$'nın içine ve 0'ı 0'a götürür. Schwarz lemması gereğince $\lvert \langle A v, v' \rangle \rvert \le 1$'dir. Demek ki $A$'nın bütün tekil değerleri en çok 1'dir ve $\lvert \det A \rvert$ bunların çarpımıdır. Çarpım 1 ise hepsi 1'dir ve $A$ üniterdir. O zaman $A^{-1} \circ \Psi$, $B_n$'yi $B_n$'nin içine götürür, 0'ı sabit bırakır ve orada türevi $I$'dır. @thm:hsev-cartan gereğince birim dönüşümdür, dolayısıyla $\Psi = A$'dır.

*Adım 2.* Bir $x \in D$ için $G(x) \in \partial\Omega$ olduğunu varsayalım. @lem:plsh-strong lemmasının 2. maddesi gereğince $G(x)$ yakınında kesin çoklu alt harmonik bir $\rho$ tanımlayıcı fonksiyonu vardır. $\rho \circ G$ fonksiyonu $x$ yakınında çoklu alt harmoniktir, en çok 0'dır ve $x$'te 0'dır. Maksimum ilkesi gereğince $x$ yakınında 0'dır. @eq:plsh-levi-map gereğince Levi formu $L_\rho(G; G' v) = 0$'dır, dolayısıyla $x$ yakınında $G' = 0$'dır. @thm:hsev-identity gereğince $G$ sabittir.

$F_\nu$ dönüşümleri düzgün sınırlıdır. @thm:hsev-montel gereğince her alt dizinin, değerleri $\overline\Omega$'da olan ve $G(a) = p$'yi sağlayan bir $G \colon \Omega \to \mathbb{C}^n$'ye yerel düzgün yakınsayan bir alt dizisi vardır. Demek ki $G$ sabittir ve $p$'ye eşittir. O hâlde yerel düzgün olarak $F_\nu \to p$'dir.

*Adım 3, sabitler.* $p$ yakınında $C^2$ sınıfından bir $\rho$ tanımlayıcı fonksiyonu alın; $p$ yakınındaki $q \in \partial\Omega$ için de $\rho / \lvert d\rho(q) \rvert$ fonksiyonunu alın. $\lambda_j(q)$ özdeğerleri, sıraları dışında, $q$'nun sürekli fonksiyonlarıdır. Demek ki iki pozitif sabitin arasındadırlar. $\rho$'nun ikinci türevleri $p$ yakınında düzgün süreklidir. Demek ki $q$'daki Taylor formülünün $o(\lvert z - q \rvert^2)$ hatası $q$'ya göre düzgün olarak küçüktür ve $Q$ polinomlarının katsayıları sınırlıdır.

Bütün $\lambda_j(q)$'lardan küçük bir $\varepsilon > 0$'ı sabit tutun. O zaman $C$ ve $M$, $p$ yakınındaki bütün $q$'lar için birlikte seçilebilir. $\Phi_q$ dönüşümü, üniter bir dönüşüm ve bir ötelemenin ardından gelen, birim dönüşüm artı katsayıları sınırlı ve derecesi 2 olan bir polinomdur. Demek ki öyle $r, r' > 0$ vardır ki her $\Phi_q$, $q$ çevresindeki $r$ yarıçaplı $U_q$ yuvarı üzerinde biholomorftur ve görüntüsü $V = \{ \lvert w \rvert < r' \}$'yü içerir. Küçük $r$ ve $r'$ için @thm:berg-boundary teoreminin ispatı şunu verir:
$$ E_{+,q} \cap V \subseteq \Phi_q(\Omega \cap U_q) \subseteq E_{-,q} . $$

*Adım 3, dönüşümler.* $a_\nu = F_\nu(a)$, $q_\nu$ $a_\nu$'ye en yakın bir sınır noktası ve $d_\nu$ aralarındaki uzaklık olsun. O zaman $q_\nu \to p$'dir ve $a_\nu$, $q_\nu$'deki iç normalin üzerindedir. $q = q_\nu$ için $\Phi_\nu$ ve $E_{\pm,\nu}$ yazalım. Teoremin ispatındaki gibi, $w_\nu = \Phi_\nu(a_\nu)$ için $w_\nu' = 0$ ve $-q_\pm(w_\nu) = d_\nu + O(d_\nu^2)$'dir; burada $q_\pm$, $E_{\pm,\nu}$'nün fonksiyonlarıdır.

$A_\pm$, @lem:berg-model lemmasının ispatındaki, $E_{\pm,\nu}$'den $B_n$ üzerine afin dönüşümler ve $b_\pm = A_\pm(w_\nu)$ olsun. $\varphi_b$ dönüşümleri @prop:hsev-automorphisms içindekilerdir. O zaman şu dönüşümler
$$ h_\pm = A_\pm^{-1} \circ \varphi_{b_\pm} \colon B_n \to E_{\pm,\nu} , \qquad h_\pm(0) = w_\nu $$
biholomorftur. $w_\nu \to 0$ olduğundan $b_\pm \to e$'dir.

$\eta \in (0, 1)$'i sabit tutun. $\varphi_b$ için olan formülden $1 - \langle \varphi_b(\zeta), b \rangle = (1 - \lvert b \rvert^2) / (1 - \langle \zeta, b \rangle)$ hesaplanır. $\zeta \in \eta B_n$ için bunun mutlak değeri en çok $(1 - \lvert b \rvert^2) / (1 - \eta)$'dır. Ayrıca $\lvert \varphi_b(\zeta) - b \rvert^2 \le 2 \operatorname{Re} (1 - \langle \varphi_b(\zeta), b \rangle)$'dir. Demek ki $\eta B_n$ üzerinde düzgün olarak $\varphi_{b_+} \to e$'dir. $A_+^{-1}$ dönüşümleri $e$'yi 0'a götürür ve doğrusal kısımları sınırlıdır. O hâlde büyük $\nu$ için $h_+(\eta B_n) \subseteq E_{+,\nu} \cap V$'dir ve şunu alabiliriz:
$$ g_\nu(\zeta) = F_\nu^{-1} \bigl( \Phi_\nu^{-1} ( h_+(\eta \zeta) ) \bigr) , \qquad g_\nu \colon B_n \to \Omega , \quad g_\nu(0) = a . $$

$Q \subset \Omega$ kompakt olsun ve $a$, $Q$'nun iç noktası olsun. 2. adım gereğince büyük $\nu$ için $F_\nu(Q) \subseteq U_{q_\nu}$'dür. Demek ki $H_\nu = h_-^{-1} \circ \Phi_\nu \circ F_\nu$, $Q$ yakınında tanımlıdır, değerleri $B_n$'dedir ve $H_\nu(a) = 0$'dır. 0 yakınında $H_\nu(g_\nu(\zeta)) = h_-^{-1}(h_+(\eta \zeta))$'dır.

*Adım 3, determinant.* @thm:berg-transform gereğince $\lvert \det h_\pm'(0) \rvert^2 \, K_{E_{\pm,\nu}}(w_\nu, w_\nu) = K_{B_n}(0, 0)$'dır. Demek ki @eq:berg-model gereğince şu geçerlidir:
$$ \lvert \det (H_\nu \circ g_\nu)'(0) \rvert^2 = \eta^{2n} \, \frac{K_{E_{-,\nu}}(w_\nu, w_\nu)}{K_{E_{+,\nu}}(w_\nu, w_\nu)} = \eta^{2n} \prod_{j<n} \frac{\lambda_j(q_\nu) - \varepsilon}{\lambda_j(q_\nu) + \varepsilon} \cdot \Bigl( \frac{d_\nu + O(d_\nu^2)}{d_\nu + O(d_\nu^2)} \Bigr)^{n+1} . $$
Son çarpan $\nu \to \infty$ için 1'e yaklaşır. Şimdi $Q_1 \subset Q_2 \subset \cdots$, iç noktaları kümelerinin birleşimi $\Omega$ olan kompakt kümeler olsun ve $a$, $Q_1$'in iç noktası olsun. Her büyük $k$ için $\varepsilon = \frac1k$ ve $\eta = 1 - \frac1k$ alın. Sonra $\nu = \nu_k$'yi, $g_\nu$ tanımlı, $H_\nu$ $Q_k$ yakınında tanımlı ve son çarpan en az $1 - \frac1k$ olacak kadar büyük seçin. Bu dönüşümler için $g_k$ ve $H_k$ yazıyoruz. O zaman $\liminf \lvert \det (H_k \circ g_k)'(0) \rvert \ge 1$'dir.

*Adım 4.* @thm:hsev-montel ve bir köşegen dizisi gereğince $B_n$ üzerinde yerel düzgün olarak $g_k \to g$ ve $\Omega$ üzerinde yerel düzgün olarak $H_k \to H$ olduğunu varsayabiliriz. $g$'nin değerleri $\overline\Omega$'dadır ve $g(0) = a \in \Omega$'dır. 2. adım gereğince $g(B_n) \subseteq \Omega$'dır. $H$'nin değerleri kapalı yuvardadır ve $H(a) = 0$'dır. Bir $x$ için $\lvert H(x) \rvert = 1$ ise $\langle H, H(x) \rangle$ fonksiyonunun mutlak değeri en büyük değerini $x$'te alır. O zaman bağlantılı $\Omega$ kümesi üzerinde sabittir ve bu, $H(a) = 0$ ile çelişir. Demek ki $H(\Omega) \subseteq B_n$'dir.

$\Psi = H \circ g \colon B_n \to B_n$ olsun. 0 yakınında $H_k \circ g_k$ dönüşümleri $\Psi$'ye düzgün yakınsar, dolayısıyla 0'daki türevleri de yakınsar. O hâlde $\Psi(0) = 0$ ve $\lvert \det \Psi'(0) \rvert \ge 1$'dir. 1. adım gereğince $\Psi$ üniterdir.

$g_0 = g \circ \Psi^{-1}$ alın. O zaman $B_n$ üzerinde $H \circ g_0 = \mathrm{id}$'dir. Demek ki $\det g_0' \ne 0$'dır ve @thm:hsev-inverse gereğince $g_0(B_n)$ kümesi açıktır. Bu küme üzerinde $g_0 \circ H = \mathrm{id}$'dir. @thm:hsev-identity gereğince bu, bağlantılı $\Omega$ kümesi üzerinde geçerlidir. Demek ki $H \colon \Omega \to B_n$ biholomorftur ve tersi $g_0$'dır.

Bu türden ilk teorem, Chern ve Moser'in yöntemleriyle, Burns ve Shnider'indir. Wong [@wong1977] ve Rosay, sınırı $p$ yakınında bilmenin yeterli olduğunu buldu. Pinchuk ispatı bir ölçek değişikliğiyle basitleştirdi ve bizim ispatımız bu türdendir. Bu açıklamalar [@sukhov2019] kaynağını izler.
:::

::: solution exr:berg-lean
`kerVec b ev w` vektörü $k_w$'dir. Mathlib'de iç çarpım, bu bölümdeki gibi, ikinci yere göre doğrusaldır.

```lean
import Mathlib.Analysis.InnerProductSpace.PiL2
import Mathlib.Analysis.InnerProductSpace.Reproducing

open ComplexConjugate

variable {X ι H : Type*} [Fintype ι] [NormedAddCommGroup H] [InnerProductSpace ℂ H]

/-- The vector that represents the evaluation at `w`. -/
noncomputable def kerVec (b : OrthonormalBasis ι ℂ H) (ev : H →ₗ[ℂ] X → ℂ) (w : X) : H :=
  ∑ i, conj (ev (b i) w) • b i

theorem kerVec_inner (b : OrthonormalBasis ι ℂ H) (ev : H →ₗ[ℂ] X → ℂ) (w : X) (f : H) :
    inner ℂ (kerVec b ev w) f = ev f w := by
  conv_rhs => rw [← b.sum_repr f]
  simp only [kerVec, sum_inner, inner_smul_left, Complex.conj_conj, map_sum, map_smul,
    Finset.sum_apply, Pi.smul_apply, smul_eq_mul, b.repr_apply_apply]
  exact Finset.sum_congr rfl fun i _ => mul_comm _ _

theorem ev_kerVec (b : OrthonormalBasis ι ℂ H) (ev : H →ₗ[ℂ] X → ℂ) (z w : X) :
    ev (kerVec b ev w) z = ∑ i, ev (b i) z * conj (ev (b i) w) := by
  simp only [kerVec, map_sum, map_smul, Finset.sum_apply, Pi.smul_apply, smul_eq_mul]
  exact Finset.sum_congr rfl fun i _ => mul_comm _ _

theorem kerVec_unique (b : OrthonormalBasis ι ℂ H) (ev : H →ₗ[ℂ] X → ℂ) (w : X) (k : H)
    (hk : ∀ f, inner ℂ k f = ev f w) : k = kerVec b ev w :=
  ext_inner_right ℂ fun f => by rw [hk f, kerVec_inner]
```

Birinci ispat $f = \sum_i \langle b_i, f \rangle \, b_i$ yazar ve $\mathrm{ev}$'nin doğrusal olduğunu kullanır. Sonuncusunda, iç çarpımları aynı olan iki vektör eşittir. Sonsuz boyut için Mathlib'de `RKHS.kernel` vardır; orada değerlendirmeler sınırlı olmalıdır.
:::
