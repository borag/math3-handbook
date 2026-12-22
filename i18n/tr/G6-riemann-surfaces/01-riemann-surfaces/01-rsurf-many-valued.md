---
title: "Çok değerli fonksiyonlar"
source: content/G6-riemann-surfaces/01-riemann-surfaces/01-rsurf-many-valued.md
source_hash: "c5e6ccc9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N5, holomorf fonksiyonları yollar boyunca devam ettirdi ve sonucun yola bağlı olabildiğini buldu. Bu kısım bu kusuru bir yüzeye çevirir. Bunu $\sqrt{z}$ ve $\log z$ için yapar, sonra cilt boyunca geri gelen yüzeyleri adlandırırız.

## Karekökün iki yaprağı

$r > 0$ olmak üzere $z = r e^{i \theta}$ yazın. $z = 1$ yakınında $|\theta| < \pi/2$ ile $f_0(z) = \sqrt{r} \, e^{i \theta / 2}$ esas dalı, $D_0 = D(1, 1)$ diski üzerinde holomorftur. Demek ki $(f_0, D_0)$ bir [[function-element|fonksiyon elemanıdır]] (@def:gz-function-element).

::: example ex:rsurf-sqrt-loop (Çember boyunca karekök)
$0 \le t \le 1$ için $\gamma(t) = e^{2 \pi i t}$ olsun. Çemberi $j = 0, \dots, 8$ için $D_j = D(e^{2 \pi i j/8}, 1)$ diskleriyle örtün ve $D_j$ üzerinde $f_j(z) = \sqrt{r} \, e^{i \theta / 2}$ olsun; burada $\theta$, $2 \pi j / 8$'e uzaklığı $\pi/2$'den küçük olacak biçimde seçilir. Her $f_{j+1}$, $D_j \cap D_{j+1}$ üzerinde $f_j$ ile uyuşur, bu yüzden bu, $\gamma$ [[continuation-along-path|yolu boyunca bir devamdır]] (@def:gz-continuation-path). $D_8 = D_0$ üzerinde açı $2\pi$'nin yakınındadır, bu yüzden $f_8 = e^{i \pi} f_0 = -f_0$ olur.
:::

Demek ki $0$'ın çevresinde bir tur $\sqrt{z}$'nin işaretini değiştirir ve $\mathbb{C} \setminus \{ 0 \}$ üzerinde $\sqrt{z}$'nin sürekli bir dalı yoktur. Kesilmiş $\mathbb{C} \setminus [0, \infty)$ düzleminde iki dal vardır:
$$ f_{\pm}(r e^{i \theta}) = \pm \sqrt{r} \, e^{i \theta / 2} , \qquad 0 < \theta < 2 \pi . $$ {#eq:rsurf-two-branches}
$\theta \to 0$ iken $f_+$ dalı $\sqrt{r}$'ye, $\theta \to 2 \pi$ iken ise $-\sqrt{r}$'ye yakınsar; bu ikincisi, $f_-$'nin kesime yukarıdan yaklaşırken limitidir. Kesilmiş düzlemin iki kopyasını, yani yaprakları, her dal için yalnız bir tane olmak üzere alın. $f_+$'nın yaprağında kesimin alt kenarını $f_-$'nin yaprağındaki üst kenara, öteki iki kenarı da birbirine yapıştırın. $0$'ın üzerine tek bir nokta ekleyin. Kesimi geçen bir nokta öteki yaprağa geçer ve dalın değeri sürekli biçimde değişir. @fig:rsurf-opening içindeki yüzey budur.

Yapıştırılmış yaprakların daha kısa bir betimlemesi vardır. Şunlar olsun:
$$ X = \{ (z, w) \in \mathbb{C}^2 : w^2 = z \} , \qquad p(z, w) = z , \qquad q(z, w) = w . $$
$q \colon X \to \mathbb{C}$ dönüşümü, tersi $w \mapsto (w^2, w)$ olan bir homeomorfizmadır. $X$ üzerinde $q$ fonksiyonu tek değerlidir ve $q^2 = p$'dir, demek ki $q$, $X$ üzerine yayılmış kareköktür. Her $z \neq 0$'ın üzerinde $p$ dönüşümünün iki noktası, $(z, \pm w)$ vardır. $0$'ın üzerindeki nokta dışında $p$, $\mathbb{C} \setminus \{ 0 \}$'dan kendisine giden $w \mapsto w^2$ dönüşümüdür; bu, iki yapraklı bir [[covering-map|örtü dönüşümüdür]] (@def:covr-covering). $\operatorname{Im} w > 0$ ve $\operatorname{Im} w < 0$ yarı düzlemleri, kesilmiş düzlemin üzerindeki iki yapraktır. Demek ki $\sqrt{z}$'nin yüzeyi, $w$-düzleminin $z = w^2$ ile $z$-düzleminin üzerine çizilmiş bir kopyasıdır.

## Logaritmanın helikoidi

Aynı inşa $\log z$ için de işler. $\gamma$ boyunca devam her dala $2 \pi i$ ekler, bu yüzden kesilmiş düzlemdeki dallar, $0 < \theta < 2\pi$ ile $\operatorname{Log}_0(r e^{i\theta}) = \ln r + i \theta$ olmak üzere, $k \in \mathbb{Z}$ için $\operatorname{Log}_0 z + 2 \pi i k$'dir. Sonsuz sayıda yaprak alın ve $k$ numaralı yaprağın alt kenarını $k + 1$ numaralı yaprağın üst kenarına yapıştırın. Sonuç şu yüzeydir:
$$ Y = \{ (z, w) \in \mathbb{C}^2 : e^w = z \} , $$
ve $(z, w) \mapsto w$ dönüşümü bu yüzeyi homeomorfizmayla $\mathbb{C}$ üzerine taşır. $(z, w) \mapsto z$ izdüşümü $\exp \colon \mathbb{C} \to \mathbb{C} \setminus \{ 0 \}$ olur; bu, $z$'nin üzerindeki lifi $w + 2 \pi i \mathbb{Z}$ yan kümesi olan bir örtüdür. @fig:rsurf-log-helix, $Y$'yi uzayda $\operatorname{Im} w$ yüksekliğiyle, yani $z$'nin indirgenmeden sayılan açısıyla çizer. Yapraklar bir otoparkın katları gibi üst üste dizilir.

::: figure fig:rsurf-log-helix {fig=g6-rsurf-log-helix width=0.6}
$\log z$'nin $\frac{1}{4} \le |z| \le 1$ dairesel halkası üzerindeki yüzeyi, $e^w = z$ ve $-2\pi \le \operatorname{Im} w \le 4\pi$ olan $(\operatorname{Re} z, \operatorname{Im} z, \operatorname{Im} w)$ noktaları olarak çizilmiştir. Bu bir helikoittir. $0$'ın çevresinde bir tur $2 \pi$ kadar yükselir ve hiçbir tur başlangıç yaprağına geri dönmez. Vurgu rengindeki eğri, $0$'ın çevresinde bir kez dönen ve bir kat yükselen bir yoldur.
:::

## Devam neyi görebilir, neyi göremez

$\sqrt{z}$ ve $\log z$ için bir ilmeğin yalnızca $0$'ın çevresindeki turları önemlidir. [[monodromy-theorem|Monodromi teoremi]] (@thm:gz-monodromy), uçları sabit homotopik olan yollar boyunca devamların sonda aynı elemanı verdiğini söyler. $\mathbb{C} \setminus \{ 0 \}$ bölgesi basit bağlantılı değildir ve $1$'de başlayıp biten bir ilmek, $n$ onun $0$ çevresindeki dolanım sayısı olmak üzere, $\gamma^n$'ye homotoptur. Demek ki bir ilmek boyunca devam $\sqrt{z}$'yi $(-1)^n$ ile çarpar ve $\log z$'ye $2 \pi i n$ ekler. Bu bölümün her çok değerli fonksiyonunun, çevresinde değerlerin yer değiştirdiği sonlu bir nokta kümesi, yani dal noktaları vardır. Kısım 1.6, bir $F(x, y) = 0$ polinom denklemiyle tanımlanan $y(x)$ fonksiyonlarıyla karşılaşır ve Bölüm 2 böyle fonksiyonların dal noktalarını sayar.

Riemann bu yüzeyleri 1851 tarihli tezinde kurdu [@riemann1851]. Çok değerli bir fonksiyonu, düzlemin üzerindeki, dal noktalarında biten kesimler boyunca birleştirilmiş yapraklara yaydı ve fonksiyonu bu yüzey üzerinde inceledi. 1857'de cebirsel fonksiyonların yüzeylerini bunların integrallerini incelemek için kullandı [@riemann1857]. Weyl, haritalarla yapılan tanımı 1913 tarihli kitabında verdi [@weyl1913]. Bu tanımda önce yüzey gelir, ortada hiçbir fonksiyon yoktur ve düzlemin üzerindeki yapraklar yüzeyi betimlemenin yollarından biridir. Kısım 1.2 Weyl'in tanımını verir.

## Ana örnek yüzeyler ve plan

Bu cilt boyunca beş Riemann yüzeyi geri gelir. Birincisi, Kısım 1.3'teki, cinsi $0$ olan $\mathbb{P}^1$ Riemann küresidir. İkincisi, cinsi $1$ olan bir $\mathbb{C}/\Lambda$ simididir. Üçüncüsü $y^2 = x^5 - 1$'in yüzeyidir; bu, $\sqrt{x^5 - 1}$ fonksiyonunun sonsuzda kapatılmış yüzeyidir ve cinsi $2$'dir. Dördüncüsü, projektif düzlemdeki, cinsi $3$ olan $x^3 y + y^3 z + z^3 x = 0$ Klein kuartiğidir. Beşincisi, cinsi $(d - 1)(d - 2)/2$ olan $x^d + y^d = z^d$ Fermat eğrileri ailesidir. Kısım 1.8 cinsi tanımlar ve ilk ikisi için bulur. Bölüm 2 onu ötekiler için Riemann-Hurwitz formülüyle bulur.

Cildin Kesim I'i, yani Bölüm 1 ve 2, yüzeyleri ve aralarındaki dönüşümleri kurar. Kesim II, yani Bölüm 3-6, bir yüzey üzerindeki diferansiyel formları inceler, kompakt bir yüzeyin birçok meromorf fonksiyonu olduğunu ispatlar ve Riemann-Roch teoremini ispatlar. Kesim III, yani Bölüm 7 ve 8, kompakt bir yüzeyin Jacobi varyetesini kurar ve yüzeyin cebirsel bir eğri olduğunu gösterir. Kesim IV, yani Bölüm 9 ve 10, uniformizasyon teoremini ispatlar ve diskin bölüm uzayları olan yüzeyleri inceler.

::: check chk:rsurf-many-valued
1. $z^{1/3}$'ün $0$'ın çevresinde bir tur boyunca devamının onu $e^{2 \pi i/3}$ ile çarptığını ve üç turun onu geri getirdiğini gösterin.
2. $\{ (z, w) : w^3 = z \}$ yüzeyini betimleyin ve $(z, w) \mapsto w$'nin $\mathbb{C}$ üzerine bir homeomorfizma olduğunu gösterin.
3. $1$'de başlayıp biten bir ilmek $0$'ın çevresinde iki kez dolanıyor. Bu ilmek boyunca devam $\sqrt{z}$'ye ve $\log z$'ye ne yapar?
:::
