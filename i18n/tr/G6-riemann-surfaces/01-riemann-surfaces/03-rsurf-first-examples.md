---
title: "İlk örnekler"
source: content/G6-riemann-surfaces/01-riemann-surfaces/03-rsurf-first-examples.md
source_hash: "09ed561c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım ilk Riemann yüzeylerini N5'in nesnelerinden kurar: düzlemin açık kümeleri, küre, simitler ve fonksiyonların grafikleri. Her durumda bir atlasın adını verir ve geçiş dönüşümlerinin holomorf olduğunu kontrol ederiz.

## Açık kümeler ve grafikler

$X$ bir Riemann yüzeyi ve $W \subseteq X$ bağlantılı bir açık küme olsun. $X$'in haritaları, $W$ ile kesişimlerine kısıtlanınca, $W$ üzerinde holomorf bir atlas oluşturur. Bu atlasla $W$ bir Riemann yüzeyidir, çünkü $W$ alt uzayı, sayılabilir bir tabanı olan bir Hausdorff uzayıdır. Özel olarak $\mathbb{C}$'nin her bölgesi, tek haritası içerme olan bir Riemann yüzeyidir. İki örnek, $\mathbb{D} = \{ |z| < 1 \}$ birim diski ve $H = \{ \operatorname{Im} z > 0 \}$ üst yarı düzlemidir.

$f$, bir $D \subseteq \mathbb{C}$ bölgesi üzerinde holomorf olsun. $G = \{ (z, f(z)) : z \in D \} \subseteq \mathbb{C}^2$ grafiğinin tek bir haritası vardır: $D$ üzerine, tersi $z \mapsto (z, f(z))$ olan bir homeomorfizma olan $(z, w) \mapsto z$ izdüşümü. Kısım 1.1'deki $X = \{ w^2 = z \}$ yüzeyi, $z$ ile $w$'nin rolleri değiştirilmiş olarak bu türdendir: $w$-düzlemi üzerinde $z = w^2$'nin grafiğidir. Kısım 1.6, pürüzsüz bir düzlem eğrisinin noktalarının her birinin yakınında böyle bir grafik olduğunu gösterir.

## Riemann küresi

N5, $\mathbb{C} \cup \{ \infty \}$ genişletilmiş düzlemini kompakt bir metrik uzaya, yani [[riemann-sphere|Riemann küresine]] çevirdi (@def:hol-riemann-sphere, @prop:hol-sphere-compact). $\infty$'un bir komşuluğu, bir diskin dışı ile birlikte $\infty$'dur ve $w = 1/z$ onu $0$'ın çevresindeki bir diske taşır.

::: example ex:rsurf-sphere (Riemann küresi)
$\mathbb{P}^1 = \mathbb{C} \cup \{ \infty \}$ olsun ve haritaları şunlar olsun:
$$ \varphi_0 \colon \mathbb{C} \to \mathbb{C}, \ \varphi_0(z) = z , \qquad \varphi_1 \colon \mathbb{P}^1 \setminus \{ 0 \} \to \mathbb{C}, \ \varphi_1(z) = 1/z , \ \varphi_1(\infty) = 0 . $$ {#eq:rsurf-sphere-charts}
İkisi de $\mathbb{C}$ üzerine homeomorfizmadır ve $\mathbb{C} \setminus \{ 0 \}$ üzerindeki $\varphi_1 \circ \varphi_0^{-1}(z) = 1/z$ geçiş dönüşümü holomorftur. Uzay kompakt bir metrik uzaydır, bu yüzden sayılabilir bir tabanı olan bir Hausdorff uzayıdır; ayrıca bağlantılıdır. Demek ki $\mathbb{P}^1$ kompakt bir Riemann yüzeyidir.
:::

Kürenin, iki stereografik izdüşümün verdiği, G4'teki pürüzsüz yapısı da vardır. @prop:smf-stereographic-transition gereğince bunların geçiş dönüşümü $\mathbf{u} \mapsto \mathbf{u}/\lVert \mathbf{u} \rVert^2$'dir ve karmaşık gösterimde $z \mapsto 1/\bar{z}$ olarak okunur. Bu dönüşüm pürüzsüzdür ama holomorf değildir. N5'in formülü (@def:hol-stereographic) gereğince kuzey kutbundan yapılan $\varphi_N$ izdüşümü $\varphi_0$ haritasıdır, güney kutbundan yapılan izdüşüm ise $\overline{\varphi_1}$'dir. Demek ki karmaşık haritalar $\varphi_N$ ile $\varphi_S$'nin eşleniğidir ve pürüzsüz yapı aynıdır. @fig:rsurf-sphere-charts iki haritayı gösterir.

::: figure fig:rsurf-sphere-charts {fig=g6-rsurf-sphere-charts width=0.9}
İki haritasıyla Riemann küresi. (a) $z$ haritası, $\infty$ kuzey kutbu çıkarılmış küreyi; $w$ haritası, $0$ güney kutbu çıkarılmış küreyi örter. (b) $w = 1/z$ geçişi, $|z| = 2$ çemberini yönünü ters çevirerek $|w| = \frac{1}{2}$ çemberine gönderir ve birim çemberi küme olarak sabit bırakır.
:::

## Simitler

$\Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$ bir kafes (@def:ell-lattice) ve $\pi \colon \mathbb{C} \to \mathbb{C}/\Lambda$, @def:ell-torus içindeki [[complex-torus|karmaşık tor]] üzerine giden bölüm dönüşümü olsun. $2 \varepsilon$, $\Lambda$'nın sıfırdan farklı en kısa bir vektörünün uzunluğu olsun.

::: example ex:rsurf-torus (Karmaşık torlar)
$a \in \mathbb{C}$ için $D(a, \varepsilon)$ diskinin hiçbir iki noktası birbirinden $\Lambda$'nın bir vektörü kadar farklı değildir, çünkü aralarındaki uzaklık $2 \varepsilon$'dan küçüktür. Demek ki $\pi$, $D(a, \varepsilon)$ üzerinde birebirdir. Dönüşüm süreklidir ve açıktır: $D(z, r) \subseteq V$ ve $d([w], [z]) < r$ ise bir $\omega \in \Lambda$ için $w - \omega \in D(z, r)$ olur, dolayısıyla $[w] \in \pi(V)$'dir. Demek ki $\pi$, $D(a, \varepsilon)$'yu homeomorfizmayla bir $U_a$ açık kümesi üzerine gönderir ve $\varphi_a \colon U_a \to D(a, \varepsilon)$ tersi bir karmaşık haritadır.

$z \in \varphi_a(U_a \cap U_b)$ olsun. O zaman $z + \omega(z) \in D(b, \varepsilon)$ olan yalnız bir $\omega(z) \in \Lambda$ vardır ve onunla $\varphi_b \circ \varphi_a^{-1}(z) = z + \omega(z)$ olur. $\omega(z) = \varphi_b(\varphi_a^{-1}(z)) - z$ fonksiyonu süreklidir ve değerleri ayrık $\Lambda$ kümesindedir, bu yüzden yerel sabittir. Demek ki her geçiş dönüşümü, tanım kümesinin her bileşeni üzerinde bir ötelemedir ve holomorftur. Simit, kapalı bir paralelkenarın görüntüsü olan kompakt bir metrik uzaydır ve bağlantılıdır. Demek ki $\mathbb{C}/\Lambda$ kompakt bir Riemann yüzeyidir.
:::

Aynı disk, $\pi$'nin bir örtü dönüşümü olduğunu gösterir (@def:covr-covering). $\pi^{-1}(U_a)$ kümesi, $\omega \in \Lambda$ için $D(a + \omega, \varepsilon)$ disklerinin birleşimidir. Merkezleri arasındaki uzaklık en az $2 \varepsilon$ olduğundan bunlar ayrıktır ve $\pi$ her birini homeomorfizmayla $U_a$ üzerine gönderir. $\varphi_a$ haritalarında $\pi$ dönüşümü $D(a, \varepsilon)$'nun birim dönüşümüdür. @fig:rsurf-torus paralelkenarı ve simidi gösterir.

::: figure fig:rsurf-torus {fig=g6-rsurf-torus width=0.9}
(a) $\omega_1 = 1$ ve $\omega_2 = 0.3 + 0.9 i$'nin kafesi, bir temel paralelkenar ve yarıçapı en kısa kafes vektörünün yarısı olan bir $D(a, \varepsilon)$ harita diskiyle birlikte. (b) Paralelkenarın kenarlarının ikişer ikişer yapıştırıldığı simit: tek işaretli iki kenar bir çember, çift işaretli iki kenar başka bir çember olur.
:::

$z \mapsto z + n$ ötelemelerinin $\mathbb{Z}$ grubuyla yapılan aynı inşa, haritaları yarıçapı $\frac{1}{2}$ olan disklerle verilen $\mathbb{C}/\mathbb{Z}$ silindirini verir.

::: example ex:rsurf-cylinder (Silindir delinmiş düzlemdir)
$e^{2 \pi i (z + n)} = e^{2 \pi i z}$ olduğundan $E([z]) = e^{2 \pi i z}$ dönüşümü $\mathbb{C}/\mathbb{Z}$ üzerinde iyi tanımlıdır. $\mathbb{C} \setminus \{ 0 \}$ üzerine birebir örten bir dönüşümdür, çünkü $e^{2 \pi i z} = e^{2 \pi i w}$ ancak ve ancak $z - w \in \mathbb{Z}$ ise sağlanır ve $\exp$, $\mathbb{C} \setminus \{ 0 \}$ üzerine örtendir. Silindirin her haritasında $E$, $z \mapsto e^{2 \pi i z}$ fonksiyonudur; bu holomorftur ve türevi $2 \pi i e^{2 \pi i z} \neq 0$'dır. $E$'nin tersi yerel olarak, $\log$'un bir dalının $\frac{1}{2 \pi i}$ katıyla verilir ve bu da holomorftur.
:::

Demek ki silindir ile delinmiş düzlem, Kısım 1.5'in biholomorf dönüşümleri anlamında, aynı Riemann yüzeyidir. Silindir kompakt değildir, delinmiş düzlem de kompakt değildir.

::: check chk:rsurf-first-examples
1. $\mathbb{P}^1$'in $\varphi_1$ haritası ile $\mathbb{P}^1 \setminus \{ 1 \}$ üzerinde $\psi(\infty) = 0$ olan $\psi(z) = 1/(z - 1)$ haritası arasındaki geçiş dönüşümünü yazın.
2. $\Lambda = \mathbb{Z} + \mathbb{Z} i$ için $\varepsilon$'u bulun. $a = 0$ ve $b = 0.9$ için $\varphi_b \circ \varphi_a^{-1}$ geçiş dönüşümünü $z = 0.45$ yakınında ve $z = -0.45 + 0.2 i$ yakınında, orada tanımlıysa, bulun.
3. $\mathbb{C}/\mathbb{Z}$'nin kompakt olmadığını gösterin.
:::
