---
title: Çözümler
source: content/G4-manifolds/01-smooth-manifolds/solutions.md
source_hash: "4e9ed8bf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:smf-four-examples
1. $(x, y, z) = (2, -4, 2)$ için $(x/z, y/z) = (1, -2)$ ve $(y/x, z/x) = (-2, 1)$ buluruz. Doğrunun $(-1, 2, -1)$ gibi ikinci bir noktası da aynı sayıları verir.
2. $u = \pi$ değeri alınmaz, bu yüzden dönüşüm $u = \pi$ çemberini, yani $\big( -(a + b\cos v), 0, b\sin v \big)$ noktalarını kaçırır. $v = 0$ değeri de alınmaz, bu yüzden dış çember $v = 0$'ı, yani $\big( (a + b)\cos u, (a + b)\sin u, 0 \big)$ noktalarını da kaçırır. Bu iki çember tek bir noktada, $(-(a + b), 0, 0)$ noktasında kesişir.
3. Simit kompakttır, bu yüzden bir homeomorfizmanın görüntüsü $\mathbb{R}^2$'nin kompakt ve açık bir kümesi olurdu ve bu küme boş değildir. $\mathbb{R}^2$'nin kompakt bir kümesi kapalı ve sınırlıdır. Bağlantılı $\mathbb{R}^2$ uzayında hem açık hem kapalı olan boş olmayan bir küme $\mathbb{R}^2$'nin tamamıdır ve o sınırlı değildir.
:::

::: answer chk:smf-charts
1. Burada $1 - z = 0.2$ ve $1 + z = 1.8$. Böylece $\varphi_N(0, 0.6, 0.8) = (0, 3)$ ve $\varphi_S(0, 0.6, 0.8) = (0, 1/3)$ olur. İlk noktanın uzunluğunun karesi $9$'dur ve $(0, 3)/9 = (0, 1/3)$.
2. $\lVert \mathbf{u} \rVert^2 = 1$ için @eq:smf-stereo-inverse eşitliğinden $\varphi_N^{-1}(1, 0) = (2, 0, 0)/2 = (1, 0, 0)$ olur, bu ekvatorun bir noktasıdır. $\mathbf{u} = \mathbf{0}$ için $\varphi_N^{-1}(0, 0) = (0, 0, -1)$ olur, bu güney kutbudur.
3. Hayır. Orijinin bir komşuluğunun $\mathbb{R}$'nin bir açık kümesine homeomorf olduğunu varsayalım. Orijinin görüntüsü etrafındaki aralığın ters görüntüsü, bir açık aralığa homeomorf olan bir $U$ komşuluğudur. Dolayısıyla orijin çıkarılınca $U$'nun tam olarak iki bileşeni olur. Ama $U$, dört yarı eksenin her birinden kısa bir parça içerir, bu yüzden orijin çıkarılınca $U$ en az dört ayrık açık parçaya ayrılır.
:::

::: answer chk:smf-atlases
1. @eq:smf-inversion eşitliğinden $\varphi_S \circ \varphi_N^{-1}(3, 4) = (3, 4)/25 = (0.12, 0.16)$. Jacobi determinantı $-1/\lVert \mathbf{u} \rVert^4 = -1/625$'tir.
2. Evet. $\psi$ pürüzsüzdür ve $\psi'(t) = 3t^2 + 1 > 0$. Dolayısıyla $\psi$, $\mathbb{R}$'den $\mathbb{R}$'ye birebir örtendir ve tek değişkenli ters fonksiyon teoremiyle tersi pürüzsüzdür. $\psi \circ \mathrm{id}^{-1} = \psi$ ve $\mathrm{id} \circ \psi^{-1} = \psi^{-1}$ geçiş dönüşümlerinin ikisi de pürüzsüzdür.
3. Evet. Birim haritayla geçiş dönüşümleri $(0, \infty)$ üzerinde $\log$ ve $\mathbb{R}$ üzerinde $\exp$'tur ve ikisi de pürüzsüzdür. $\mathcal{A}$'nın her haritasıyla uyumlu bir harita maksimal atlastadır.
:::

::: answer chk:smf-examples
1. Hayır. $\mathrm{diag}(1, 0)$ matrisinin rankı $1$'dir, $\mathrm{diag}(1, \varepsilon)$ matrisinin rankı ise her $\varepsilon \ne 0$ için $2$'dir. Dolayısıyla $\mathrm{diag}(1, 0)$ etrafındaki hiçbir yuvar kümenin içinde kalmaz.
2. Her biri iki açı haritasından biri olan $\alpha$, $\beta$ ve $\gamma$ için $\alpha \times \beta \times \gamma$ çarpımları $2^3 = 8$ harita verir. Boyut $1 + 1 + 1 = 3$'tür.
3. @eq:smf-stereographic eşitliğinde $z$ yerine $-z$ konularak $\varphi_S^{-1}(\mathbf{u}) = \big( 2\mathbf{u}, 1 - \lVert \mathbf{u} \rVert^2 \big)/(1 + \lVert \mathbf{u} \rVert^2)$ olur. Üçüncü koordinatı ancak ve ancak $\lVert \mathbf{u} \rVert < 1$ ise pozitiftir. Bu küme üzerinde $\gamma_3^+ \circ \varphi_S^{-1}(\mathbf{u}) = 2\mathbf{u}/(1 + \lVert \mathbf{u} \rVert^2)$.
:::

::: answer chk:smf-projective
1. $(2, -4, 2)$ noktasından geçen doğru için: $\varphi_1 = (-4/2, 2/2) = (-2, 1)$, $\varphi_2 = (2/(-4), 2/(-4)) = (-1/2, -1/2)$ ve $\varphi_3 = (2/2, -4/2) = (1, -2)$.
2. $[x : y : z]$ noktası, $x = 0$ ve $y = 0$ olduğunda iki haritanın da dışında kalır. Yani bu tek bir noktadır: $[0 : 0 : 1]$.
3. $X$ matrisinin satırları $(1, 0)$, $(1, 1)$, $(0, 1)$ ve $(1, 0)$'dır. Burada $X_I$ matrisinin satırları $(1, 0)$ ve $(1, 1)$'dir ve tersinin satırları $(1, 0)$ ve $(-1, 1)$'dir. $X X_I^{-1}$ matrisinin 3. ve 4. satırları $(-1, 1)$ ve $(1, 0)$'dır. Dolayısıyla harita değeri $\begin{pmatrix} -1 & 1 \\ 1 & 0 \end{pmatrix}$ olur.
:::

::: answer chk:smf-rotations
1. Matris vektörleri $\mathbf{e}_1 \mapsto \mathbf{e}_2 \mapsto \mathbf{e}_3 \mapsto \mathbf{e}_1$ biçiminde gönderir, yani $(1, 1, 1)$'i sabit bırakır. İzi $0 = 1 + 2\cos\theta$ olduğundan $\theta = 2\pi/3$ olur. Çarpık simetrik kısım $(A - A^{\mathsf T})/2$, $\mathbf{n} = (1, 1, 1)/\sqrt{3}$ vektörünün şapka matrisi $K$ ile $\sin\theta \, K$ olur. Dolayısıyla $A$, $(1, 1, 1)/\sqrt{3}$ ekseni etrafında $2\pi/3$ kadar dönmedir.
2. Bu, $\mathbf{e}_3$ etrafında $\pi$ kadar dönmedir. Yuvarda bu, sınır küresinin $\pm \pi \mathbf{e}_3$ karşıt nokta çiftidir ve bölüm bu noktaları yapıştırır. @alg:smf-axis-angle $\pi \mathbf{e}_3$ döndürür.
3. $\theta = \pi/2$ ve $\mathbf{n} = \mathbf{e}_1$ için @eq:smf-cayley eşitliğinden Cayley vektörü $-\tan(\pi/4) \, \mathbf{e}_1 = (-1, 0, 0)$ olur.
:::

::: answer chk:smf-boundary
1. Evet. $[0, 1)$'in birim dönüşümü, $\mathbb{H}^1 = [0, \infty)$'in açık kümesi $[0, 1)$ üzerine bir haritadır. $0$'ı $\partial \mathbb{H}^1$'e, diğer noktaları $x > 0$ bölgesine gönderir. Yani sınır $\{ 0 \}$'dır.
2. $\lVert \mathbf{x} \rVert = 1$ ve $\lVert \mathbf{x} \rVert = 2$ çemberlerinin ikisi de. Dış çemberin yakınında son koordinat olarak $2 - \lVert \mathbf{x} \rVert$ ile @ex:smf-closed-ball haritasını, iç çemberin yakınında ise son koordinat olarak $\lVert \mathbf{x} \rVert - 1$ kullanın.
3. Açık yuvar $\lVert \mathbf{x} \rVert < 1$'in noktaları, birim harita sayesinde iç noktalardır. $S^2$ küresinin noktaları @ex:smf-closed-ball örneğinden ötürü sınır noktalarıdır.
:::

::: answer chk:smf-link-g3
1. Parametrizasyon, açık üst yarım küre $z > 0$ üzerindeki $\gamma_3^+(x, y, z) = (x, y)$ grafik haritasının tersidir.
2. Evet. Tepe noktası olmadan koni, $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$ üzerinde $z = \sqrt{x^2 + y^2}$ ve $z = -\sqrt{x^2 + y^2}$ ayrık kümelerinin birleşimidir. $\sqrt{x^2 + y^2}$ fonksiyonu orada pürüzsüzdür. Dolayısıyla iki grafik haritası, @prop:smf-graph-charts gereğince pürüzsüz bir atlas oluşturur ve tepe noktası olmayan koni, iki bileşenli pürüzsüz bir $2$-manifolddur.
:::

## Alıştırmalar

::: solution exr:smf-circle-graph
$\gamma_2^+$'nın tersi $(-1, 1)$ üzerinde $x \mapsto (x, \sqrt{1 - x^2})$'dir. Tanım kümelerinin kesişimi $x > 0$ ve $y > 0$ olan yaydır ve $\gamma_2^+$ onu $(0, 1)$ üzerine gönderir. Dolayısıyla
$$ \gamma_1^+ \circ (\gamma_2^+)^{-1}(x) = \sqrt{1 - x^2} , \qquad 0 < x < 1 . $$
Türevi $-x/\sqrt{1 - x^2}$'dir ve $(0, 1)$ üzerinde negatiftir. Dönüşüm $(0, 1)$'den $(0, 1)$'e birebir örtendir ve tersi $y \mapsto \sqrt{1 - y^2}$ aynı biçimdedir. Dolayısıyla bir difeomorfizmadır. Diğer geçiş dönüşümleri, bazı işaretleri değişik olmak üzere aynı biçimdedir.
:::

::: solution exr:smf-circle-one-chart
$\varphi$'nin, $S^1$'den $\mathbb{R}$'nin bir $W$ açık kümesi üzerine bir homeomorfizma olduğunu varsayalım.

Kompaktlıkla: $W$ kompakttır, yani kapalı ve sınırlıdır. Boş değildir ve bağlantılı $\mathbb{R}$ uzayında hem açık hem kapalıdır. Dolayısıyla $W = \mathbb{R}$ olur ve bu sınırlı değildir.

Bağlantılılıkla: $W$ bağlantılıdır, dolayısıyla bir $(a, b)$ açık aralığıdır. $p \in S^1$ noktasını alın. O zaman $S^1 \setminus \{ p \}$ bağlantılıdır, çünkü bir açık açı aralığının görüntüsüdür. Ama onun görüntüsü $(a, b) \setminus \{ \varphi(p) \}$'nin iki bileşeni vardır.
:::

::: solution exr:smf-gr-small
$\mathrm{Gr}(k, \mathbb{R}^n)$'nin boyutu $k(n - k)$'dır ve her $k$ indisli $I$ kümesi için bir koordinat haritası vardır, yani $\binom{n}{k}$ harita. $\mathrm{Gr}(2, \mathbb{R}^4)$ için: boyut $4$ ve $6$ harita. $\mathrm{Gr}(3, \mathbb{R}^5)$ için: boyut $6$ ve $10$ harita. $k = n - 1$ için: boyut $n - 1$ ve $n$ harita. Her hiperdüzlem normal doğrusuyla belirlenir, bu yüzden $\mathrm{Gr}(n - 1, \mathbb{R}^n)$ yine $\mathbb{R}P^{n-1}$'dir. @exr:smf-gr-dual bunu $n = 3$ için gösterir.
:::

::: solution exr:smf-odd-powers
$\psi_k$'nın tersi, $t$'nin işaretiyle gerçek $k$'ıncı köktür: $t \mapsto t^{1/k}$. Dolayısıyla $\psi_m \circ \psi_k^{-1}(t) = t^{m/k}$ olur ve $t$'nin işaretiyle okunur. $m/k$ bir tam sayı değilse bu dönüşüm $0$'da pürüzsüz değildir: mertebesi en çok $\lceil m/k \rceil$ olan bir türev $0$ yakınında sınırlı değildir. $m/k$, $1$'den büyük bir tam sayıysa dönüşüm pürüzsüzdür ama tersi $t^{k/m}$ pürüzsüz değildir. Dolayısıyla $\psi_k$ ve $\psi_m$ ancak ve ancak $k = m$ ise uyumludur.

Yani haritalar sonsuz sayıda pürüzsüz yapı verir, her $k$ tek sayısı için bir maksimal atlas, ve hepsi birbirinden farklıdır. Bölüm 2, bunların her birinin $\psi_k$ dönüşümüyle $\mathbb{R}$'nin standart yapısına difeomorf olduğunu gösterir.
:::

::: solution exr:smf-stereo-sn
$s = \lVert \mathbf{u} \rVert^2$ yazın. @eq:smf-stereo-inverse eşitliğindeki gibi $\varphi_N^{-1}(\mathbf{u}) = (2\mathbf{u}, s - 1)/(s + 1)$ olur. Sonra $1 + x^{n+1} = 2s/(s + 1)$ ve
$$ \varphi_S \circ \varphi_N^{-1}(\mathbf{u}) = \frac{2\mathbf{u}}{s + 1} \cdot \frac{s + 1}{2s} = \frac{\mathbf{u}}{s} . $$
$u^i/s$'nin kısmi türevleri $\delta^i_j/s - 2u^i u^j/s^2$'dir. Dolayısıyla Jacobi matrisi, $\mathbf{v} = \mathbf{u}/\lVert \mathbf{u} \rVert$ birim vektörüyle $s^{-1}(I - 2\mathbf{v}\mathbf{v}^{\mathsf T})$ olur. $I - 2\mathbf{v}\mathbf{v}^{\mathsf T}$ matrisi, $\mathbf{v}$'ye ortogonal hiperdüzleme göre yansımadır ve determinantı $-1$'dir. Dolayısıyla Jacobi determinantı $-s^{-n} = -\lVert \mathbf{u} \rVert^{-2n}$ olur.
:::

::: solution exr:smf-circle-charts
Önce özdeşlik. $h = \theta/2$ ile
$$ \tan\Big( \frac{\pi}{4} + h \Big) = \frac{\cos h + \sin h}{\cos h - \sin h} = \frac{(\cos h + \sin h)^2}{\cos^2 h - \sin^2 h} = \frac{1 + \sin\theta}{\cos\theta} = \frac{\cos\theta}{1 - \sin\theta} , $$
burada son adım $(1 + \sin\theta)(1 - \sin\theta) = \cos^2\theta$ eşitliğini kullanır.

$\alpha_\pi$'nin tanım kümesi $S^1 \setminus \{ (-1, 0) \}$, $\varphi_N$'inki ise $S^1 \setminus \{ (0, 1) \}$'dir. Dolayısıyla kesişim, $\theta \in (-\pi, \pi/2) \cup (\pi/2, \pi)$ açılarını içerir ve geçiş dönüşümü orada $\theta \mapsto \tan(\pi/4 + \theta/2)$'dir. $(-\pi, \pi/2)$ üzerinde $\pi/4 + \theta/2$ açısı $(-\pi/4, \pi/2)$ aralığını, $(\pi/2, \pi)$ üzerinde ise $(\pi/2, 3\pi/4)$ aralığını tarar. Her parçada $\tan$ pürüzsüzdür ve türevi pozitif $\frac12 \sec^2$'dir, tersi ise $s \mapsto 2\arctan s - \pi/2$ artı $0$ ya da $2\pi$'dir ve pürüzsüzdür. Görüntüler $(-1, \infty)$ ve $(-\infty, -1)$'dir, dolayısıyla geçiş dönüşümü, $\mathbb{R} \setminus \{ -1 \} = \varphi_N(\text{kesişim})$ üzerine bir difeomorfizmadır.
:::

::: solution exr:smf-rp1
1. $(x, y)$'yi $\lambda \ne 0$ ile çarpmak $Q$'nun payını ve paydasını $\lambda^2$ ile çarpar. Dolayısıyla $Q$ iyi tanımlıdır. $x + iy = re^{i\theta}$ ile pay, $(x + iy)^2 = r^2 e^{2i\theta}$'nin gerçek ve sanal kısımlarının çiftidir. Yani $Q[x : y]$, $S^1$'in $e^{2i\theta}$ noktasıdır. $\mathbb{R}^2$'nin bir doğrusu $\theta$'yı $\pi$'nin katı kadar farkla belirler, dolayısıyla $2\theta$ da $2\pi$'nin katı kadar farkla belirlenir. $S^1$'in her $e^{i\beta}$ noktası, $\theta = \beta/2$ ile tek bir doğrudan gelir. Dolayısıyla $Q$ birebir örtendir.
2. Burada $\varphi_1^{-1}(s) = [1 : s]$ ve $Q[1 : s] = (1 - s^2, 2s)/(1 + s^2)$ olur. İlk koordinatı $-1$'den büyüktür, yani $\sigma_-$'nin tanım kümesindedir. Sonra $1 + x = 2/(1 + s^2)$ ve $\sigma_-(Q[1 : s]) = 2s/2 = s$. Aynı biçimde $Q[s : 1] = (s^2 - 1, 2s)/(s^2 + 1)$ ve $1 - x = 2/(s^2 + 1)$, dolayısıyla $\sigma_+(Q[s : 1]) = s$.
3. Madde 2, $U_1$ üzerinde $\sigma_- \circ Q = \varphi_1$ ve $U_2$ üzerinde $\sigma_+ \circ Q = \varphi_2$ olduğunu söyler. Ayrıca $Q[0 : 1] = (-1, 0)$ ve $Q[1 : 0] = (1, 0)$ olduğundan $Q(U_1)$ ve $Q(U_2)$, $\sigma_-$ ve $\sigma_+$'nın tanım kümeleridir. Dolayısıyla $Q$ bir homeomorfizmadır ve $\{ \varphi_1, \varphi_2 \}$ atlasını $S^1$'in $\{ \sigma_-, \sigma_+ \}$ atlasına taşır. $\sigma_\pm$ haritaları $(\pm 1, 0)$ noktalarından alınan stereografik haritalardır ve $\varphi_N$ ile $\varphi_S$ haritalarıyla uyumludur. Örneğin $\sigma_+ \circ \varphi_N^{-1}(t) = (t + 1)/(t - 1)$, $t \ne 1$ için, pürüzsüz bir dönüşümdür ve tersi aynı biçimdedir. Bölüm 2, böyle bir $Q$ dönüşümüne difeomorfizma der.
:::

::: solution exr:smf-torus-quotient
1. Kenarı $1$ olan bir açık karenin iki noktası, iki koordinatı da $(-1, 1)$ içinde olan bir vektör kadar farklıdır. Dolayısıyla $\mathbb{Z}^2$'nin sıfırdan farklı bir vektörü kadar asla farklı olmazlar ve $q$, $W_{\mathbf{a}}$ üzerinde birebirdir. $q$ dönüşümü açıktır, çünkü $q^{-1}(q(O))$, $\mathbf{n} \in \mathbb{Z}^2$ için $O + \mathbf{n}$ ötelemelerinin birleşimidir. Dolayısıyla $q|_{W_{\mathbf{a}}}$, açık $q(W_{\mathbf{a}})$ kümesi üzerine bir homeomorfizmadır ve $\chi_{\mathbf{a}}$, $W_{\mathbf{a}}$ üzerine bir homeomorfizmadır. Merkezleri $(0, 0)$, $(\frac12, 0)$, $(0, \frac12)$ ve $(\frac12, \frac12)$ olan dört kare $T$'yi zaten örter. İki harita için $\chi_{\mathbf{b}} \circ \chi_{\mathbf{a}}^{-1}(\mathbf{x})$, $W_{\mathbf{b}}$'nin $\mathbf{x}$'ten $\mathbb{Z}^2$'nin bir vektörü kadar farklı olan noktasıdır. Dolayısıyla ayrık açık $W_{\mathbf{a}} \cap (W_{\mathbf{b}} - \mathbf{n})$ kümelerinin her birinde $\mathbf{x} \mapsto \mathbf{x} + \mathbf{n}$ olur ve bu pürüzsüzdür.
2. $E$ iyi tanımlıdır, çünkü $e^{2\pi i(s + n)} = e^{2\pi i s}$, ve birebir örtendir, çünkü $e^{2\pi i s}$, $s$'yi bir tam sayı farkıyla belirler. $E \circ q$ sürekli olduğundan $E$ süreklidir. $S^1 \times S^1$'in her noktasının yakınında açı haritalarının bir $\alpha \times \beta$ çarpımı vardır. Böyle bir haritada, her noktanın yakınında $(\alpha \times \beta) \circ E \circ \chi_{\mathbf{a}}^{-1}(s, t) = (2\pi s + c_1, 2\pi t + c_2)$ olur, burada $c_1, c_2$ sabitleri $2\pi$'nin katlarıdır. Bu dönüşüm pürüzsüzdür ve tersi de pürüzsüzdür. Dolayısıyla $E$ haritalarda bir homeomorfizma olduğundan homeomorfizmadır ve $S^1 \times S^1$ Hausdorff olduğu için $T$ de Hausdorff'tur. $\chi_{\mathbf{a}} \circ E^{-1}$ haritaları açı haritalarının çarpımlarıyla uyumludur.
:::

::: solution exr:smf-hemisphere
Ekvatorun $x > 0$ olan bir noktası yakınında, $H \cap \{ x > 0 \}$ üzerinde $\varphi(x, y, z) = (y, z)$ olsun. Bu, bu kümeyi $\mathbb{H}^2$'nin açık kümesi olan $\{ y^2 + z^2 < 1, z \ge 0 \}$ yarım diski üzerine gönderir ve tersi $(y, z) \mapsto (\sqrt{1 - y^2 - z^2}, y, z)$'dir. Ters, açık disk üzerinde pürüzsüz bir dönüşüme genişler, dolayısıyla @sec:smf-boundary anlamında pürüzsüzdür. Aynı biçimde $x < 0$ üzerinde $(x, y, z) \mapsto (y, z)$ ile $y > 0$ ve $y < 0$ üzerinde $(x, y, z) \mapsto (x, z)$ birer haritadır. $z > 0$ üzerindeki $\gamma_3^+$ ile birlikte $H$'yi örterler.

Geçiş dönüşümleri pürüzsüzdür. $x > 0$ üzerindeki haritadan $\gamma_3^+$'ya geçiş $z > 0$ üzerinde $(y, z) \mapsto (\sqrt{1 - y^2 - z^2}, y)$'dir. $x > 0$ üzerindeki haritadan $y > 0$ üzerindeki haritaya geçiş $y > 0$ üzerinde $(y, z) \mapsto (\sqrt{1 - y^2 - z^2}, z)$'dir. Diğerleri aynı biçimdedir. Haritalar $z = 0$ olan noktaları $\partial \mathbb{H}^2$'ye, $z > 0$ olan noktaları açık yarı düzleme gönderir. Dolayısıyla $\partial H$ ekvatordur.
:::

::: solution exr:smf-two-subspaces
$\mathbf{a} \notin A$ alın. $\mathbf{a} \notin B$ ise $\mathbf{a} \notin A \cup B$ olur. Değilse $\mathbf{a} \in B$'dir. $\mathbf{b} \notin B$ alın. $\mathbf{b} \notin A$ ise yine işimiz biter. Değilse $\mathbf{b} \in A$'dır. Şimdi $\mathbf{a} + \mathbf{b}$'ye bakın. $A$'da olsaydı $\mathbf{a} = (\mathbf{a} + \mathbf{b}) - \mathbf{b} \in A$ olurdu. $B$'de olsaydı $\mathbf{b} = (\mathbf{a} + \mathbf{b}) - \mathbf{a} \in B$ olurdu. İkisi de yanlıştır, dolayısıyla $\mathbf{a} + \mathbf{b} \notin A \cup B$.
:::

::: solution exr:smf-gr-dual
$\mathbb{R}^3$'te $0$'dan geçen bir düzlemin ortogonal tümleyeni $0$'dan geçen bir doğrudur, bir doğrunun tümleyeni ise bir düzlemdir. $(S^\perp)^\perp = S$ olduğundan $D$ birebir örtendir ve tersi $L \mapsto L^\perp$'dir.

$z = ax + by$ düzlemi, $(a, b, -1)$'e ortogonal noktaların kümesidir. Dolayısıyla $D$ onu $[a : b : -1]$'e gönderir ve $\varphi_3[a : b : -1] = (-a, -b)$ olur. Harita tanım kümesi, $z$ eksenini içermeyen düzlemlerin kümesidir ve $D$ onu, üçüncü koordinatı sıfırdan farklı doğruların $U_3$ kümesi üzerine gönderir. İki haritada $D$, $(a, b) \mapsto (-a, -b)$'dir, yani tersi de doğrusal olan doğrusal bir dönüşümdür. Diğer haritalar, koordinatların bir permütasyonundan sonra aynı sonucu verir, dolayısıyla $D$ pürüzsüzdür ve tersi de pürüzsüzdür.
:::

::: solution exr:smf-chart-lemma-conditions
1. $M$, iki kopyadan $\mathbb{R}$ üzerine $\varphi_1, \varphi_2$ haritalarıyla verilen iki orijinli doğru olsun. Her harita $\mathbb{R}$ üzerine birebir örtendir ve $\varphi_1(U_1 \cap U_2) = \mathbb{R} \setminus \{ 0 \}$ açıktır. Geçiş dönüşümleri $\mathbb{R} \setminus \{ 0 \}$'ın birim dönüşümüdür ve iki harita örter. Dolayısıyla koşul 1'den 4'e kadarı sağlanır. İki orijin $0_1$ ve $0_2$ için, hiçbir harita ikisini birden içermez ve onları içeren tek harita tanım kümeleri $U_1$ ve $U_2$'dir, bunlar da kesişir. Dolayısıyla koşul 5 bozulur. Topoloji, @prop:smf-two-origins gereğince Hausdorff değildir.
2. Şimdi birinci kopyanın $t \ne 0$ noktası, ikinci kopyanın $1/t$ noktasıdır. Koşul 1'den 4'e kadarı önceki gibi sağlanır ve $\mathbb{R} \setminus \{ 0 \}$ üzerindeki $t \mapsto 1/t$ geçiş dönüşümü pürüzsüzdür. $0_1$ ve $0_2$ noktaları yine ortak bir haritada yer almaz ve $U_1, U_2$ kesişir. Dolayısıyla iki harita için koşul 5 bozulur. $\varphi_1$ ve $\varphi_2$'nin $U'_1 = \varphi_1^{-1}(-1, 1)$ ve $U'_2 = \varphi_2^{-1}(-1, 1)$ kümelerine kısıtlamalarını ekleyin. $U'_1$'in $0_1$ dışındaki bir noktası, ikinci kopyanın $\lvert 1/t \rvert > 1$ olan $1/t$ noktasıdır. Dolayısıyla $U'_1$ ve $U'_2$ ayrıktır ve $0_1$ ile $0_2$'yi ayırır. $0_2$'den farklı iki nokta birlikte $U_1$'dedir ve $0_1$'den farklı iki nokta birlikte $U_2$'dedir. $\varphi_1(U_1 \cap U'_2) = \{ \lvert t \rvert > 1 \}$ ve benzerleri olduğundan yeni haritalar için koşul 2 ve 3 sağlanır. Birinci kopyadan $S^1$'in $\varphi_N^{-1}$'i ile, ikinci kopyadan $\varphi_S^{-1}$ ile verilen dönüşüm $S^1$ üzerine birebir örtendir, çünkü $\varphi_S \circ \varphi_N^{-1}(t) = 1/t$. Haritaları stereografik haritalara taşır.
3. Küme olarak $M = \mathbb{R} \times \mathbb{R}$ alın ve her $a \in \mathbb{R}$ için $U_a = \mathbb{R} \times \{ a \}$, $\varphi_a(t, a) = t$ haritasını alın. Haritalar $\mathbb{R}$ üzerine birebir örtendir, farklı haritaların tanım kümeleri ayrıktır ve bir haritanın kendisiyle geçiş dönüşümü birim dönüşümdür. Dolayısıyla koşul 1, 2, 3 ve 5 sağlanır. $U_a$'ların hiçbir sayılabilir ailesi $M$'yi örtmez, dolayısıyla koşul 4 bozulur. Lemmanın topolojisiyle $M$, ayrık açık doğruların sayılamaz bir birleşimidir. İkinci sayılabilir değildir.
:::

::: solution exr:smf-gr-atlas
$X$'in $J = \{ 1, 3 \}$ indisli satırları $X_J = \begin{pmatrix} 1 & 0 \\ a & b \end{pmatrix}$ matrisini oluşturur ve $\det X_J = b$'dir. Dolayısıyla tanım kümesi $b \ne 0$ kümesidir. Orada $X_J^{-1} = \begin{pmatrix} 1 & 0 \\ -a/b & 1/b \end{pmatrix}$ olur. $X X_J^{-1}$'in 2. ve 4. satırları $(0, 1) X_J^{-1} = (-a/b, 1/b)$ ve $(c, d) X_J^{-1} = (c - ad/b, d/b)$'dir. Dolayısıyla geçiş dönüşümü şudur:
$$ \begin{pmatrix} a & b \\ c & d \end{pmatrix} \mapsto \begin{pmatrix} -a/b & 1/b \\ c - ad/b & d/b \end{pmatrix} , \qquad b \ne 0 . $$
Bu, paydası $b$ olan bir rasyonel dönüşümdür, dolayısıyla @prop:smf-grassmannian-dimension önermesinin söylediği gibi tanım kümesinde pürüzsüzdür.
:::

::: solution exr:smf-gr-compact
$\mathcal{V}$ kümesi, $X \mapsto X^{\mathsf T} X$ sürekli dönüşümünün $I$ değerini aldığı küme olarak $\mathbb{R}^{nk}$'da kapalıdır. $X$'in her sütunu birim vektör olduğundan sınırlıdır. Dolayısıyla $\mathcal{V}$ kompakttır. Her $k$ boyutlu alt uzayın, Gram-Schmidt yöntemiyle, bir ortonormal tabanı vardır ve sütunlarının matrisi $\mathcal{V}$'dedir. Dolayısıyla $\pi$ örtendir.

$I$ indis kümeli bir koordinat haritası için $\mathcal{V}_I = \{ X \in \mathcal{V} : \det X_I \ne 0 \}$ kümesi $\mathcal{V}$'de açıktır ve ancak ve ancak $X \in \mathcal{V}_I$ ise $\pi(X) \in U_I$ olur. $\mathcal{V}_I$ üzerinde harita değeri $\varphi_I(\pi(X))$, $X X_I^{-1}$'in $I$ dışındaki satırlarının matrisidir. Elemanları $X$'in elemanlarının rasyonel fonksiyonlarıdır, dolayısıyla süreklidir. $\varphi_I$ açık $U_I$ kümesinin bir homeomorfizması olduğundan $\pi$ her $\mathcal{V}_I$ üzerinde süreklidir ve bu kümeler $\mathcal{V}$'yi örter. Dolayısıyla $\pi$ süreklidir ve $\mathrm{Gr}(k, \mathbb{R}^n) = \pi(\mathcal{V})$ kompakttır.
:::

::: solution exr:smf-log-chart
@prop:smf-so3-ball gereğince $F$, $B$ üzerinde sürekli ve birebirdir. $\mathbf{n}$ etrafında $\theta < \pi$ açılı bir dönme $F(\theta\mathbf{n})$'dir, dolayısıyla $F(B) = V$. $\theta = \lVert \mathbf{v} \rVert$ ve $\mathbf{n} = \mathbf{v}/\lVert \mathbf{v} \rVert$ ile @eq:smf-cayley gereğince şu bulunur:
$$ h(\mathbf{v}) = c \circ F(\mathbf{v}) = -\tan(\lVert \mathbf{v} \rVert/2) \, \frac{\mathbf{v}}{\lVert \mathbf{v} \rVert} , \qquad h(\mathbf{0}) = \mathbf{0} . $$
$r \mapsto \tan(r/2)$ fonksiyonu $[0, \pi)$ üzerinde $0$'dan $\infty$'a artar. Dolayısıyla $h$, $B$'den $\mathbb{R}^3$ üzerine birebir örtendir ve tersi $\mathbf{w} \mapsto -2\arctan(\lVert \mathbf{w} \rVert) \, \mathbf{w}/\lVert \mathbf{w} \rVert$'dir. $\mathbf{0}$ dışında iki dönüşüm de pürüzsüzdür. $\mathbf{0}$'da $h(\mathbf{v}) = -g(\lVert \mathbf{v} \rVert^2) \, \mathbf{v}$ yazın, burada $g(r^2) = \tan(r/2)/r$. $\tan(r/2)/r$'nin kuvvet serisinde yalnızca $r$'nin çift kuvvetleri vardır, dolayısıyla $g$, $0$ yakınında pürüzsüzdür ve $h$ pürüzsüzdür. Ters de $\mathbf{0}$'da aynı biçimde pürüzsüzdür, çünkü $\arctan(r)/r$ de yalnızca çift kuvvetler içerir.

Dolayısıyla $h$, $B$'den $\mathbb{R}^3$ üzerine bir difeomorfizmadır. $c$, @prop:smf-cayley gereğince $V$'den $\mathbb{R}^3$ üzerine bir homeomorfizma olduğundan $F = c^{-1} \circ h$, $B$'den $V$ üzerine bir homeomorfizmadır. $(V, F^{-1})$'in Cayley haritası $(V, c)$ ile geçiş dönüşümleri $h$ ve $h^{-1}$'dir ve pürüzsüzdür. İkinci bir Cayley haritası $c_B$ için geçiş dönüşümü, @thm:smf-so3 gereğince pürüzsüz olan $(c_B \circ c^{-1}) \circ h$'dir ve tersi de pürüzsüzdür. Dolayısıyla $(V, F^{-1})$, @thm:smf-so3 teoremindeki atlasla uyumludur ve maksimal atlastadır.
:::

::: solution exr:smf-product-boundary
$M$'nin bir $(U, \varphi)$ haritası için şunlar olsun:
$$ \Phi_0(p, t) = (\varphi(p), t) \text{, tanım kümesi: } U \times [0, 1) , \qquad \Phi_1(p, t) = (\varphi(p), 1 - t) \text{, tanım kümesi: } U \times (0, 1] . $$
İkisi de $\mathbb{R}^n \times [0, \infty) = \mathbb{H}^{n+1}$'in açık kümeleri üzerine gönderir ve homeomorfizmadır. $M \times [0, 1]$'i örterler ve $M \times [0, 1]$ bir çarpım olarak Hausdorff ve ikinci sayılabilirdir. Bir geçiş dönüşümü $(\mathbf{x}, t) \mapsto (\psi \circ \varphi^{-1}(\mathbf{x}), t)$ ya da $(\psi \circ \varphi^{-1}(\mathbf{x}), 1 - t)$'dir ve pürüzsüzdür, $\mathbb{R}^{n+1}$'in bir açık kümesine pürüzsüz bir genişlemesi vardır. Dolayısıyla bu haritalar pürüzsüz bir atlas oluşturur. $t = 0$ ya da $t = 1$ olan noktaları $\partial \mathbb{H}^{n+1}$'e, diğerlerini açık yarı uzaya gönderirler. Dolayısıyla $\partial(M \times [0, 1]) = M \times \{ 0, 1 \}$.

Kare için, birinci çarpan $[0, 1]$'in de sınırı vardır. $(0, 0)$ köşesindeki çarpım haritası bir komşuluğu, $\mathbb{H}^2$'nin açık kümesi olmayan, çeyrek düzlemin $\{ x \ge 0, y \ge 0 \}$ parçası üzerine gönderir. Dolayısıyla çarpım haritaları @def:smf-manifold-with-boundary anlamında harita değildir. Köşenin bir komşuluğundan $\mathbb{H}^2$'nin bir açık kümesi üzerine homeomorfizmalar vardır, ama @sec:smf-boundary kısmındaki “Dikkat” kutusu gereğince hiçbiri çarpım koordinatlarında pürüzsüz ve tersi pürüzsüz değildir.
:::

::: solution exr:smf-riemann
Riemann birinci kısmın §1'inde ayrık manifoldları sürekli olanlardan ayırır ve sürekli bir manifoldun özel durumlarına onun noktaları der. §2'de yayılmış manifoldları adım adım kurar. Sürekli bir manifoldda belirli bir biçimde hareket eden bir nokta, tek katlı yayılmış bir manifold verir. Belirli bir biçimde başka birine geçen tek katlı yayılmış bir manifold, iki katlı yayılmış bir manifold verir. Genel olarak $n$ katlı yayılmış bir manifold, bu biçimde $(n - 1)$ katlı birinden gelir.

§3'te öbür yönden gider. Seviye kümeleri bir boyut eksik manifoldlar olan, konumun sürekli bir fonksiyonu, manifoldu bu seviye kümelerine böler. Bu adımı yinelemek, bir konumun belirlenmesini $n$ nicelik belirlemesine, yani $n$ koordinata indirger.

Eksik olanlar şunlardır: Hausdorff özelliği ve ikinci sayılabilirlikle birlikte topoloji, açık kümeler üzerine homeomorfizmalar olarak haritalar ve koordinat değişimleri üzerine, pürüzsüzlükleri gibi, herhangi bir koşul. Riemann bir seferde tek bir koordinat sistemiyle çalışır ve sistemler arası geçiş birinci kısımda onun konusu değildir.

§3'ün sonunda, bir konumun sonlu sayıda nicelik belirlemesine değil, sonsuz bir seriye ya da bunların sürekli bir manifolduna ihtiyaç duyduğu manifoldları adlandırır. Örnekleri, verilen bir bölge üzerinde bir fonksiyonun olası belirlemeleri ve bir uzaysal şeklin olası biçimleridir. Almanca olarak: “Solche Mannigfaltigkeiten bilden z. B. die möglichen Bestimmungen einer Function für ein gegebenes Gebiet, die möglichen Gestalten einer räumlichen Figur u. s. w.”
:::

::: solution exr:smf-whitney
Whitney'nin $\phi_i \colon Q \to M$ dönüşümleri birebirdir ve görüntüleri $U_i$'dir. Tersleri $\phi_i^{-1} \colon U_i \to Q$, koşul 1'deki gibi açık $Q$ yuvarı üzerine haritalardır. $U_i$'lerin sonlu ya da sayılabilir sayıda dönüşümle $M$'yi örttüğünü söyleyen $(\alpha)$ varsayımı, koşul 4'tür. Her $Q_{ij} = \phi_i^{-1}(U_j)$'nin açık olduğunu söyleyen $(\beta)$ varsayımı, koşul 2'dir. $h_{ij} = \phi_j^{-1}\phi_i$'nin $C^r$ sınıfından olduğunu ve Jacobi determinantının hiçbir yerde $0$ olmadığını söyleyen $(\delta)$ varsayımı, pürüzsüz yerine $C^r$ ile, koşul 3'tür. Tersi $h_{ji}$ pürüzsüz olan pürüzsüz bir $h_{ij}$ için Jacobi koşulu zincir kuralından gelir.

$(\gamma)$ varsayımı, $Q_{ij}$ içinde $x_k \to x \in Q - Q_{ij}$ ve $h_{ij}(x_k) \to x' \in Q - Q_{ji}$ olan bir $x_k$ dizisini yasaklar. Böyle bir durumda $\phi_i(x)$ ve $\phi_j(x')$, aynı $\phi_i(x_k)$ dizisinin limitleri olan iki farklı nokta olurdu. Dolayısıyla $(\gamma)$, koşul 5'in yaptığı gibi $M$'yi Hausdorff yapar. İki orijinli doğruda, $x_k = 1/k$ ile $h_{12}(x_k) = 1/k$ dizisi $0 \notin Q_{21}$ noktasına yakınsar ve $(\gamma)$ bunu dışlar. Whitney sonra, lemmanın topolojiyi tanımladığı gibi, $M$'deki yığılma noktalarını dönüşümlerden tanımlar.

Girişte “birinci temel teorem”, komşuluklarla ve türevlenebilir koordinat değişimleriyle verilen birinci tanımın, bir Öklid uzayının alt kümeleriyle verilen ikinci tanımdan daha genel olmadığıdır. Her türevlenebilir manifold bir Öklid uzayına gömülebilir ve hatta bir $E_n$'de analitik manifold yapılabilir. Bölüm 4 gömme kısmını ispatlar. Bir dipnotta “$n$-uzayında bir noktadan geçen $k$-düzlemlerin manifoldu”nu, yani @def:smf-grassmannian tanımındaki Grassmann manifoldunu adlandırır.
:::

::: solution exr:smf-compute
1. $s = \lVert \mathbf{u} \rVert^2$ olmak üzere @eq:smf-stereo-inverse gereğince $\varphi_N^{-1}(\mathbf{u}) = (2\mathbf{u}, s - 1)/(s + 1)$ olur. Üçüncü koordinatı ancak ve ancak $s > 1$ ise pozitiftir ve orada $\gamma_3^+ \circ \varphi_N^{-1}(\mathbf{u}) = 2\mathbf{u}/(s + 1)$ olur. Jacobi matrisi $\frac{2}{s + 1} \big( I - \frac{2\mathbf{u}\mathbf{u}^{\mathsf T}}{s + 1} \big)$'dir. $2$ boyutta determinantı $\frac{4}{(s + 1)^2} \big( 1 - \frac{2s}{s + 1} \big) = \frac{4(1 - s)}{(1 + s)^3}$'tür.
2. `TestNorthToUpperGraph` testi, kapalı formülleri `Transition` ve `Jacobian` ile $[-3, 3]^2$'nin $1000$ rastgele noktasında karşılaştırır ve `Transition`'ın kesişimi ancak ve ancak $s > 1$ ise bildirdiğini kontrol eder. $\mathbf{u} = (2, 0)$ noktasında determinant $4(1 - 4)/125 = -12/125 = -0.096$'dır.
3. `TestGraphAtlas` testi, farklı haritaların $56$ sıralı çiftinde `Check` çalıştırır. Tanım kümeleri karşıt açık yarım küreler olan, karşıt grafik haritalarının, yani $i = 1, 2, 3$ için $\gamma_i^+$ ve $\gamma_i^-$ çiftlerinin $6$ sıralı çifti dışında bütün çiftler örtüşür. Dolayısıyla $50$ çift örtüşür ve her biri testi geçer.
:::

::: solution exr:smf-lean
Mathlib'de, bir Öklid uzayındaki her küreyi stereografik haritalarla pürüzsüz bir manifold yapan `EuclideanSpace.instIsManifoldSphere` örneği vardır. Dolayısıyla `inferInstance` onu bulur. İkinci ispat, her haritalı uzayda geçerli olan `mem_chart_source` lemmasıdır:

```lean
open Manifold in
example : IsManifold (𝓡 2) ⊤ (Metric.sphere (0 : EuclideanSpace ℝ (Fin 3)) 1) := by
  exact inferInstance

example (p : Metric.sphere (0 : EuclideanSpace ℝ (Fin 3)) 1) :
    p ∈ (chartAt (EuclideanSpace ℝ (Fin 2)) p).source := by
  exact mem_chart_source _ p
```
:::
