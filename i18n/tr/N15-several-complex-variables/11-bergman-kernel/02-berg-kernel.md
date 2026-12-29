---
title: "Bergman uzayı ve çekirdeği"
source: content/N15-several-complex-variables/11-bergman-kernel/02-berg-kernel.md
source_hash: "6fe7e7a3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Omega \subseteq \mathbb{C}^n$ boş olmayan bir açık küme olsun. $\Omega$'nın sınırlı ya da bağlantılı olmasını şart koşmuyoruz.

::: definition def:berg-space (Bergman uzayı) {lean="none: not in Mathlib"}
$A^2(\Omega)$ **Bergman uzayı** (Bergman space), $\lVert f \rVert^2 = \int_\Omega \lvert f \rvert^2 \, d\lambda < \infty$ olan bütün $f \in \mathcal{O}(\Omega)$'ların kümesidir. Şu iç çarpımla $L^2(\Omega)$'nın doğrusal bir alt uzayıdır:
$$ (g, f) = \int_\Omega \overline{g} \, f \, d\lambda . $$ {#eq:berg-inner}
:::

Sürekli bir fonksiyonu $L^2(\Omega)$'daki sınıfı belirler, dolayısıyla elemanları fonksiyon olarak ele alabiliriz. $\Omega$ sınırlıysa bütün polinomlar $A^2(\Omega)$'dadır. Büyük $\Omega$ için uzay küçük olabilir: $A^2(\mathbb{C}^n) = \{0\}$'dır (@exr:berg-entire).

::: proposition prop:berg-space (Kapalı bir alt uzay) {lean="none: not in Mathlib"}
1. Her $Q \subset \Omega$ kompakt kümesi için şunu sağlayan bir $C_Q$ sayısı vardır:
$$ \sup_Q \lvert f \rvert \le C_Q \lVert f \rVert \qquad \text{şu fonksiyonların hepsi için: } f \in A^2(\Omega) . $$ {#eq:berg-compact}
2. $A^2(\Omega)$, $L^2(\Omega)$'nın kapalı bir alt uzayıdır, dolayısıyla bir Hilbert uzayıdır. $A^2(\Omega)$'da $f_k \to f$ ise $\Omega$ üzerinde yerel düzgün olarak $f_k \to f$'dir.
3. $A^2(\Omega)$'nın her tam ortonormal sistemi sayılabilirdir.
:::

::: proof
*Madde 1.* $Q$ kompakt kümesinin $\Omega$'nın tümleyenine uzaklığı pozitiftir. Demek ki öyle bir $\delta > 0$ vardır ki her $z \in Q$ için, $z$ çevresindeki, bütün yarıçapları $\delta$ olan polidisk $\Omega$'nın içindedir. @eq:hsev-l2-bound gereğince $C_Q = (\pi \delta^2)^{-n/2}$ alabiliriz.

*Madde 2.* $f_k \in A^2(\Omega)$ ve $L^2(\Omega)$'da $f_k \to f$ olsun. 1. madde gereğince $(f_k)$ dizisi, her kompakt küme üzerindeki düzgün yakınsaklık için bir Cauchy dizisidir. @thm:hsev-weierstrass gereğince bir $h \in \mathcal{O}(\Omega)$'ya yerel düzgün yakınsar. Kompakt $Q$ için şu geçerlidir:
$$ \int_Q \lvert f - h \rvert^2 \, d\lambda \le 2 \int_Q \lvert f - f_k \rvert^2 \, d\lambda + 2 \int_Q \lvert f_k - h \rvert^2 \, d\lambda \to 0 . $$
Demek ki hemen her yerde $f = h$'dir ve $f$, $A^2(\Omega)$'dadır. $L^2(\Omega)$ uzayı @thm:lsp-riesz-fischer gereğince tamdır ve kapalı bir alt uzay da tamdır.

*Madde 3.* $(e_i)_{i \in I}$ ortonormal bir aile, $z \in \Omega$ ve $F \subseteq I$ sonlu olsun. $f = \sum_{i \in F} \overline{e_i(z)} \, e_i$ için $f(z) = \lVert f \rVert^2 = \sum_{i \in F} \lvert e_i(z) \rvert^2$'dir. $Q = \{z\}$ için 1. madde gereğince bu toplam en çok $C_Q^2$'dir. Demek ki en çok sayılabilir sayıda $i$ için $e_i(z) \ne 0$'dır. Şimdi $z$, $\Omega$'nın sayılabilir yoğun bir alt kümesini tarasın. Her $e_i$, 0 olmayan sürekli bir fonksiyondur, dolayısıyla bu alt kümenin en az bir noktasında 0 değildir. O hâlde $I$, sayılabilir kümelerin sayılabilir bir birleşimidir.
:::

## Çekirdek

Bu önermenin 1. maddesi gereğince $f \mapsto f(w)$ dönüşümü, her $w \in \Omega$ için $A^2(\Omega)$ üzerinde sınırlı bir doğrusal fonksiyoneldir. Riesz-Fréchet teoremi, @thm:hilb-riesz-frechet, şunu sağlayan tam olarak bir $K_w \in A^2(\Omega)$ fonksiyonu verir:
$$ f(w) = (K_w, f) = \int_\Omega \overline{K_w} \, f \, d\lambda \qquad \text{şu fonksiyonların hepsi için: } f \in A^2(\Omega) . $$ {#eq:berg-riesz}

::: definition def:berg-kernel (Bergman çekirdeği) {lean="none: Mathlib has the general notion as RKHS.kernel, not the space of holomorphic functions"}
$\Omega$'nın **Bergman çekirdeği** (Bergman kernel), $\Omega \times \Omega$ üzerindeki $K_\Omega(z, w) = K_w(z)$ fonksiyonudur.
:::

Her noktadaki değerlendirmenin sınırlı olduğu bir fonksiyonlar Hilbert uzayına, yeniden üreten çekirdekli uzay denir. Aşağıdaki teorem, bir şeyin holomorf olduğunu söylediği yerler dışında, yalnızca bu özelliği kullanır.

::: theorem thm:berg-kernel (Bergman çekirdeğinin özellikleri) {lean="none: Mathlib has parts for general spaces with a reproducing kernel, such as RKHS.kerFun_inner"}
$\Omega \subseteq \mathbb{C}^n$ açık olsun ve boş olmasın.

1. Bütün $z, w \in \Omega$ ve $f \in A^2(\Omega)$ için şu geçerlidir:
$$ K_\Omega(w, z) = \overline{K_\Omega(z, w)} , \qquad f(z) = \int_\Omega K_\Omega(z, w) \, f(w) \, d\lambda(w) . $$ {#eq:berg-reproduce}
Ayrıca $K_\Omega(z, z) = \lVert K_z \rVert^2 \ge 0$'dır.
2. $(z, w) \mapsto K_\Omega(z, \bar w)$ fonksiyonu, $\mathbb{C}^{2n}$'nin $\{ (z, w) : z \in \Omega, \ \bar w \in \Omega \}$ açık kümesi üzerinde holomorftur. Özel olarak $K_\Omega$, $C^\infty$ sınıfındandır.
3. $A^2(\Omega)$'nın her $(e_j)$ tam ortonormal sistemi için şu geçerlidir:
$$ K_\Omega(z, w) = \sum_j e_j(z) \, \overline{e_j(w)} , $$ {#eq:berg-series}
ve seri mutlak yakınsar; $\Omega \times \Omega$'nın her kompakt alt kümesi üzerinde de düzgün yakınsar.
4. Her $z \in \Omega$ için $K_\Omega(z, z)$ sayısı, $\lVert f \rVert \le 1$ olan $f \in A^2(\Omega)$'lar için $\lvert f(z) \rvert^2$'nin en büyük değeridir. $K_\Omega(z, z) > 0$ ise bu değeri veren fonksiyonlar, $\lvert c \rvert = 1$ olmak üzere $c \, K_z / \sqrt{K_\Omega(z, z)}$'dir.
5. $\Omega_0 \subseteq \Omega$ açık ise ve boş değilse bütün $z \in \Omega_0$ için $K_\Omega(z, z) \le K_{\Omega_0}(z, z)$'dir.
:::

::: proof
*Madde 1.* @eq:berg-riesz içinde $f = K_z$ alırsak $K_\Omega(w, z) = K_z(w) = (K_w, K_z)$ elde ederiz. Öteki sıra $K_\Omega(z, w) = (K_z, K_w)$'dir, yani karmaşık eşlenik sayıdır. $w = z$ için bu, $\lVert K_z \rVert^2$'dir. $f(z) = \int \overline{K_z(w)} f(w) \, d\lambda(w)$ içindeki $\overline{K_z(w)} = \overline{K_\Omega(w, z)}$ çarpanı $K_\Omega(z, w)$'dir.

*Madde 2.* Sabit $w$ için $z \mapsto K_\Omega(z, \bar w)$ fonksiyonu holomorftur. Sabit $z$ için 1. madde gereğince $K_\Omega(z, \bar w) = \overline{K_z(\bar w)}$'dir ve bu, $w$'ye göre holomorftur. $z$ ve $\bar w$ kompakt bir $Q$ kümesindeyse şu geçerlidir:
$$ \lvert K_\Omega(z, \bar w) \rvert = \lvert (K_z, K_{\bar w}) \rvert \le \lVert K_z \rVert \, \lVert K_{\bar w} \rVert \le C_Q^2 , $$
çünkü $\lVert K_z \rVert^2 = K_z(z) \le C_Q \lVert K_z \rVert$'dir. Demek ki fonksiyon yerel sınırlıdır ve her değişkene göre holomorftur; @prop:hsev-osgood önermesinin 2. maddesi uygulanır.

*Madde 3.* @prop:berg-space gereğince sistem sayılabilirdir. $K_w$'nin katsayıları $(e_j, K_w) = \overline{(K_w, e_j)} = \overline{e_j(w)}$'dir. Demek ki @thm:hilb-parseval teoreminin $(K_z, K_w)$ için kullanılan 4. maddesi @eq:berg-series eşitliğidir ve $w = z$ için $\sum_j \lvert e_j(z) \rvert^2 = K_\Omega(z, z)$ elde ederiz. Cauchy-Schwarz eşitsizliği gereğince şu geçerlidir:
$$ \sum_j \lvert e_j(z) \, e_j(w) \rvert \le \sqrt{K_\Omega(z, z)} \, \sqrt{K_\Omega(w, w)} . $$ {#eq:berg-absolute}
O hâlde kısmi toplamlar $(z, \bar w)$'ye göre holomorftur, ortak bir üst sınırla yerel sınırlıdır ve her noktada yakınsar. @thm:hsev-montel gereğince kısmi toplamların her alt dizisinin yerel düzgün yakınsayan bir alt dizisi vardır ve bunun limiti $K_\Omega$ olmak zorundadır. Demek ki bütün dizi kompakt kümeler üzerinde düzgün yakınsar.

*Madde 4.* $\lVert f \rVert \le 1$ için $\lvert f(z) \rvert = \lvert (K_z, f) \rvert \le \lVert K_z \rVert = \sqrt{K_\Omega(z, z)}$'dir. $K_z \ne 0$ ise eşitlik yalnızca $\lvert c \rvert = 1$ olmak üzere $f = c K_z / \lVert K_z \rVert$ için sağlanabilir ve bu $f$'ler için sağlanır.

*Madde 5.* $f \in A^2(\Omega)$ ve $\lVert f \rVert \le 1$ olsun. $f$'nin $\Omega_0$'a kısıtlamasının normu en çok 1'dir. Demek ki 4. maddede $\Omega_0$ için olan en büyük değer, en azından aynı değerler üzerinden alınan bir maksimumdur.
:::

Demek ki Kısım 11.1'in $m_\Omega(a)$ sayısı $K_\Omega(a, a)$'dır. Ancak ve ancak bütün $f \in A^2(\Omega)$'lar $a$'da 0 ise 0'dır. Sınırlı $\Omega$ için sabit fonksiyonlar $K_\Omega(z, z) \ge 1 / \lambda(\Omega) > 0$ verir. Disk için $e_k = \sqrt{(k+1)/\pi} \, z^k$ fonksiyonları, @eq:berg-disc-norm gereğince bir tam ortonormal sistemdir ve şu geçerlidir:
$$ K_\Delta(z, w) = \frac1\pi \sum_{k=0}^\infty (k+1) (z \bar w)^k = \frac{1}{\pi (1 - z \bar w)^2} . $$ {#eq:berg-disc-kernel}

## Biholomorf dönüşümler için kural

::: theorem thm:berg-transform (Dönüşüm kuralı) {lean="none: not in Mathlib"}
$F \colon \Omega \to \Omega'$, $\mathbb{C}^n$'nin boş olmayan açık kümeleri arasında biholomorf bir dönüşüm olsun. O zaman $T g = (g \circ F) \cdot \det F'$, $A^2(\Omega')$'nden $A^2(\Omega)$ üzerine üniter bir dönüşümdür ve bütün $z, w \in \Omega$ için şu geçerlidir:
$$ K_\Omega(z, w) = \det F'(z) \; K_{\Omega'}\bigl( F(z), F(w) \bigr) \; \overline{\det F'(w)} . $$ {#eq:berg-transform}
:::

::: proof
@prop:hsev-jacobian gereğince $F$'nin gerçek Jacobi determinantı $\lvert \det F' \rvert^2$'dir. @thm:cvar-change-of-variables değişken değiştirmesi şunu verir:
$$ \int_\Omega \lvert g(F(z)) \rvert^2 \, \lvert \det F'(z) \rvert^2 \, d\lambda(z) = \int_{\Omega'} \lvert g \rvert^2 \, d\lambda . $$ {#eq:berg-unitary}
Demek ki $T$ normları, dolayısıyla iç çarpımları da korur. $F^{-1}$ için aynı kuruluş $T$'nin tersini verir, çünkü $\det (F^{-1})'(F(z)) \cdot \det F'(z) = 1$'dir. O hâlde $T$ üniterdir ve $A^2(\Omega')$'nün bir $(e_j)$ tam ortonormal sistemini $A^2(\Omega)$'nın bir tam ortonormal sistemine götürür. $T e_j = (e_j \circ F) \det F'$'yü @eq:berg-series içinde yerine koyun.
:::

## İzdüşüm

::: definition def:berg-projection (Bergman izdüşümü) {lean="none: Mathlib has the projection to a closed subspace as Submodule.starProjection"}
$P_\Omega \colon L^2(\Omega) \to A^2(\Omega)$ **Bergman izdüşümü** (Bergman projection), $L^2(\Omega)$'nın, kapalı $A^2(\Omega)$ alt uzayı üzerine ortogonal izdüşümüdür (@thm:hilb-decomposition).
:::

Uzayın çekirdeği aynı zamanda bu operatörün integral çekirdeğidir. $f \in L^2(\Omega)$ için $f - P_\Omega f$ fonksiyonu $K_z$'ye ortogonaldir, dolayısıyla $P_\Omega f(z) = (K_z, P_\Omega f) = (K_z, f)$'dir, yani şu geçerlidir:
$$ P_\Omega f(z) = \int_\Omega K_\Omega(z, w) \, f(w) \, d\lambda(w) . $$ {#eq:berg-projection}

::: example ex:berg-projection (Disk üzerinde iki izdüşüm)
$\Omega = \Delta$ olsun. Kutupsal koordinatlarda bütün $k \ge 0$ için $\int_\Delta \bar z^k \cdot \bar z \, d\lambda = 0$'dır, dolayısıyla $\bar z$, $A^2(\Delta)$'ya ortogonaldir ve $P_\Delta \bar z = 0$'dır. $\lvert z \rvert^2$ fonksiyonu $k \ge 1$ için $z^k$'ye ortogonaldir. İzdüşümü $\frac1\pi \int_\Delta \lvert z \rvert^2 \, d\lambda = \frac12$ sabitidir.
:::

$f$ ayrıca $C^1$ sınıfındansa $u = f - P_\Omega f$, $\bar\partial u = \bar\partial f$'yi sağlar ve $u$, $L^2(\Omega)$'daki bütün holomorf fonksiyonlara ortogonaldir. Demek ki $u$, @def:dbar-minimal anlamında bu denklemin minimal çözümüdür. Minimal çözümü biliyorsak $P_\Omega f = f - u$'yu da biliriz.

## Ağırlıklar

Bölüm 12, bazı noktalarda $-\infty$ değerini alabilen bir ağırlığı olan uzaylar için çekirdeği gerektirir. Orada $e^{-\varphi} = \infty$ ve $0 \cdot \infty = 0$ alıyoruz.

::: proposition prop:berg-weight (Ağırlıklı çekirdek) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık olsun ve boş olmasın. $\varphi \colon \Omega \to [-\infty, \infty)$ ölçülebilir ve $\Omega$'nın her kompakt alt kümesi üzerinde üstten sınırlı olsun. $A^2(\Omega, \varphi)$, $\lVert f \rVert_\varphi^2 = \int_\Omega \lvert f \rvert^2 e^{-\varphi} \, d\lambda < \infty$ olan bütün $f \in \mathcal{O}(\Omega)$'ların uzayı ve $(g, f)_\varphi = \int_\Omega \bar g f e^{-\varphi} \, d\lambda$ olsun.

1. $A^2(\Omega, \varphi)$ bir Hilbert uzayıdır. Her kompakt $Q \subset \Omega$ için, bütün $f \in A^2(\Omega, \varphi)$'ler için $\sup_Q \lvert f \rvert \le C \lVert f \rVert_\varphi$ olan bir $C$ vardır.
2. Her $w \in \Omega$ için, bütün $f \in A^2(\Omega, \varphi)$'ler için $f(w) = (K_{\varphi, w}, f)_\varphi$ olan tam olarak bir $K_{\varphi, w} \in A^2(\Omega, \varphi)$ vardır. $K_\varphi(z, w) = K_{\varphi, w}(z)$ ve $\lVert \cdot \rVert_\varphi$ normu ile @thm:berg-kernel teoreminin 1-4. maddeleri geçerlidir; bunlardaki formül şu biçimi alır:
$$ f(z) = \int_\Omega K_\varphi(z, w) \, f(w) \, e^{-\varphi(w)} \, d\lambda(w) . $$ {#eq:berg-weight}
3. $\Omega_0 \subseteq \Omega$ açık olsun ve boş olmasın, $\varphi_0$ da $\Omega_0$ üzerinde böyle bir ağırlık olsun ve $\Omega_0$ üzerinde $\varphi \le \varphi_0$ olsun. O zaman bütün $z \in \Omega_0$ için $K_\varphi(z, z) \le K_{\varphi_0}(z, z)$'dir.
4. $\log 0 = -\infty$ olmak üzere $z \mapsto \log K_\varphi(z, z)$ fonksiyonu $\Omega$ üzerinde çoklu alt harmoniktir. Bütün bir bileşen üzerinde $-\infty$ olabilir.
:::

::: proof
*Madde 1.* $\delta > 0$'ı, $Q$'nun noktaları çevresindeki, yarıçapları $\delta$ olan kapalı polidisklerin bütün noktalarının oluşturduğu $Q_\delta$ kümesi $\Omega$'nın kompakt bir alt kümesi olacak biçimde seçin ve $Q_\delta$ üzerinde $\varphi \le M$ olsun. O zaman $Q_\delta$ üzerinde $\lvert f \rvert^2 \le e^M \lvert f \rvert^2 e^{-\varphi}$'dir. Demek ki bu polidiskler üzerinde @eq:hsev-l2-mean, üst sınırı $C^2 = e^M (\pi \delta^2)^{-n}$ ile verir. Özel olarak $\lVert f \rVert_\varphi = 0$ yalnızca $f = 0$ için geçerlidir. Bir $(f_k)$ Cauchy dizisi bir $f \in \mathcal{O}(\Omega)$'ya yerel düzgün yakınsar. @thm:mct-fatou gereğince $\lVert f - f_k \rVert_\varphi^2 \le \liminf_{l} \lVert f_l - f_k \rVert_\varphi^2$'dir ve bu, $k \to \infty$ için 0'a yaklaşır. Demek ki $f \in A^2(\Omega, \varphi)$'dir ve bu uzayda $f_k \to f$'dir.

*Madde 2 ve 3.* @prop:berg-space önermesinin 3. maddesinin ve @thm:berg-kernel teoreminin ispatları yalnızca kompakt kümeler üzerindeki üst sınırı ve tamlığı kullanır. 3. maddede $f$'nin $\Omega_0$'a kısıtlamasının normu daha büyük değildir, çünkü $e^{-\varphi_0} \le e^{-\varphi}$'dir.

*Madde 4.* $\log K_\varphi(z, z) = \sup \{ \log \lvert f(z) \rvert^2 : \lVert f \rVert_\varphi \le 1 \}$'dir. Her $\log \lvert f \rvert^2$ fonksiyonu çoklu alt harmoniktir. $K_\varphi(z, z)$ fonksiyonu sürekli ve sonludur, dolayısıyla logaritması üstten yarı süreklidir ve $\infty$'dan küçüktür. Şimdi @prop:plsh-calculus önermesinin 2. maddesini kullanın.
:::

::: example ex:berg-weight (Kutbu olan bir ağırlık)
$\Omega = \Delta$ ve $\varphi = \log \lvert z \rvert^2$ olsun. @lem:dbar-vanish gereğince her $f \in A^2(\Delta, \varphi)$ için $f(0) = 0$'dır. Demek ki $f = z g$ ve $g \in A^2(\Delta)$ olmak üzere $\lVert f \rVert_\varphi = \lVert g \rVert$'dir. O hâlde $k \ge 1$ olan $z^k$ kuvvetleri, $\lVert z^k \rVert_\varphi^2 = \int_\Delta \lvert z \rvert^{2k-2} \, d\lambda = \frac{\pi}{k}$ olan bir tam ortogonal sistemdir. Buradan şu çıkar:
$$ K_\varphi(z, w) = \frac1\pi \sum_{k=1}^\infty k \, (z \bar w)^k = \frac{z \bar w}{\pi (1 - z \bar w)^2} . $$
Burada $K_\varphi(0, 0) = 0$'dır ve $\log K_\varphi(z, z)$, 0'da $-\infty$'dur. $\Delta$ üzerinde $\varphi \le 0$'dır ve gerçekten $K_\varphi(z, z) \le K_\Delta(z, z)$'dir.
:::

::: check chk:berg-kernel
1. $\Delta$ üzerinde $f(z) = 1 + 2 i z$ olsun. $(f, z)$ ve $(z, f)$'yi hesaplayın ve $w = \frac{i}{2}$ için $K_w$ fonksiyonunu bulun.
2. $\Omega$, ayrık $\Omega_1$ ve $\Omega_2$ açık kümelerinin birleşimi olsun. $z \in \Omega_1$ ve $w \in \Omega_2$ için, ayrıca $z, w \in \Omega_1$ için $K_\Omega(z, w)$ nedir?
3. $\varphi$ bir noktanın yakınında üstten sınırlı değilse @prop:berg-weight önermesinin ispatının hangi parçası geçersiz olur?
:::
