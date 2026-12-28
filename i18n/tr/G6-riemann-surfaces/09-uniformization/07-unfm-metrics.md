---
title: "Konform metrikler ve eğrilik"
source: content/G6-riemann-surfaces/09-uniformization/07-unfm-metrics.md
source_hash: "80b7ed4b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her modelin uzunlukları ölçmek için doğal bir yolu vardır ve bölüm uzayları bunu miras alır. Demek ki her Riemann yüzeyinin sabit eğrilikli bir geometrisi vardır. Sonunda geometri, Picard'ın tam fonksiyonlar üzerine teoremini verir.

## Konform metrikler

::: definition def:unfm-conformal-metric (Konform metrik)
Bir $X$ Riemann yüzeyi üzerinde bir $m$ **konform metrik**i (conformal metric), her $z$ haritası için, $z$'nin tanım kümesi üzerinde pürüzsüz bir $\lambda_z > 0$ fonksiyonu verir, öyle ki iki haritanın kesişimi üzerinde şu sağlanır:
$$ \lambda_z = \lambda_{w} \left| \frac{dw}{dz} \right| . $$ {#eq:unfm-metric-change}
$m = \lambda_z \, |dz|$ yazarız. Parçalı pürüzsüz bir $\gamma$ yolunun *uzunluğu* $\int_\gamma \lambda_z \, |dz|$, bir $A$ kümesinin *alanı* $\int_A \lambda_z^2 \, dx \, dy$'dir.
:::

::: lean def:unfm-conformal-metric
:::

@eq:unfm-metric-change ve Jacobi determinantı $|dw/dz|^2$ olan değişken değiştirme formülü gereğince uzunluk ve alan haritalara bağlı değildir. Bir konform metrik, her haritanın açıları koruduğu bir $\lambda_z^2 (dx^2 + dy^2)$ Riemann metriğiyle aynı şeydir.

Yerel olarak biholomorf bir $F \colon Y \to X$ dönüşümü $m = \lambda_w |dw|$'yi $Y$ üzerindeki $F^* m = (\lambda_w \circ F) \left| \frac{dF}{dz} \right| |dz|$ metriğine geri çeker. Biholomorf bir $F \colon X \to X$ dönüşümü, $F^* m = m$ ise $m$'nin bir *izometrisidir*.

::: definition def:unfm-curvature (Eğrilik)
$m = \lambda |dz|$ konform metriğinin *eğriliği* şu fonksiyondur:
$$ K = - \frac{\Delta \log \lambda}{\lambda^2} , \qquad \Delta = \frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} . $$ {#eq:unfm-curvature}
:::

::: lean def:unfm-curvature
:::

Eğrilik her haritada aynıdır ve $F^* m$'nin eğriliği $K \circ F$'dir. Gerçekten de yerel olarak biholomorf bir $F$ için $\mu = (\lambda \circ F) |F'|$ olsun. $\log |F'|$ fonksiyonu harmoniktir ve her pürüzsüz $u$ için $\Delta (u \circ F) = |F'|^2 (\Delta u) \circ F$'dir. Demek ki $\Delta \log \mu = |F'|^2 (\Delta \log \lambda) \circ F$'dir ve $\mu^2 = |F'|^2 \, \lambda^2 \circ F$'ye böleriz. Bir harita değişimi için bu, birinci iddiadır.

## Modellerin metrikleri

::: proposition prop:unfm-hyperbolic-metric (Hiperbolik metrik) {lean="none: Mathlib has the hyperbolic distance on the upper half-plane but no curvature of a conformal metric"}
$\mathbb{D}$ üzerinde $m_{\mathbb{D}} = \frac{2 |dz|}{1 - |z|^2}$ ve $H$ üzerinde $m_H = \frac{|dz|}{\operatorname{Im} z}$ olsun.

1. $H$'den $\mathbb{D}$'ye giden $C(z) = \frac{z - i}{z + i}$ dönüşümü $C^* m_{\mathbb{D}} = m_H$'yi sağlar. İki metriğin de eğriliği $-1$'dir.
2. $\mathbb{D}$'nin ve $H$'nin otomorfizmaları bu metriklerin izometrileridir. Her holomorf $f \colon \mathbb{D} \to \mathbb{D}$ ve her $\gamma$ yolu için $f \circ \gamma$'nın uzunluğu en çok $\gamma$'nınki kadardır.
3. $\mathbb{D}$'de $z$'den $w$'ye giden bir yolun en küçük uzunluğu, @def:conf-hyperbolic-distance içindeki $d(z, w)$ hiperbolik uzaklığıdır. $H$ üzerinde karşılık gelen uzaklık şöyledir:
$$ \cosh d(z, w) = 1 + \frac{|z - w|^2}{2 \operatorname{Im} z \operatorname{Im} w} . $$ {#eq:unfm-cosh}
:::

::: proof
1. $C'(z) = \frac{2i}{(z + i)^2}$ ve $|z + i|^2 - |z - i|^2 = 4 \operatorname{Im} z$'dir. Demek ki
$$ \frac{2 |C'(z)|}{1 - |C(z)|^2} = \frac{4}{|z + i|^2 - |z - i|^2} = \frac{1}{\operatorname{Im} z} . $$
$m_H$ için $\Delta \log \lambda = - \frac{\partial^2}{\partial y^2} \log y = \frac{1}{y^2} = \lambda^2$ elde ederiz, dolayısıyla $K = -1$'dir. Bir geri çekme bunu değiştirmez.
2. Schwarz-Pick lemması (@thm:conf-schwarz-pick) gereğince $\frac{2 |f'|}{1 - |f|^2} \leq \frac{2}{1 - |z|^2}$'dir. $\gamma$ boyunca integral alın. Bir otomorfizma için eşitlik vardır. Madde 1 gereğince aynısı $H$ için de geçerlidir.
3. Madde 2 ve @cor:conf-hyperbolic-contraction gereğince bir otomorfizma iki tarafı da değiştirmez. Demek ki $z = 0$ ve $w = r \geq 0$ alabiliriz. $0$'dan $r$'ye giden bir yol boyunca $|dz| \geq |d|z||$'dir, dolayısıyla uzunluğu en az $\int_0^r \frac{2 \, dt}{1 - t^2} = \log \frac{1 + r}{1 - r} = d(0, r)$'dir. Doğru parçasının uzunluğu budur. $z, w \in H$ için bir hesap $\rho = \left| \frac{C(z) - C(w)}{1 - \overline{C(w)} C(z)} \right| = \left| \frac{z - w}{z - \bar{w}} \right|$ verir ve $d = 2 \operatorname{artanh} \rho$, $\cosh d = \frac{1 + \rho^2}{1 - \rho^2}$ demektir. Şimdi $|z - \bar{w}|^2 - |z - w|^2 = 4 \operatorname{Im} z \operatorname{Im} w$'yi kullanın.
:::

İspat, hangi yolların en kısa olduğunu da gösterir: $\mathbb{D}$'nin çaplarının parçaları ve bunların otomorfizmalar altındaki görüntüleri. Çapların tamamı ile bunların, çap ya da birim çembere dik yay olan görüntüleri $\mathbb{D}$'nin *jeodezikleridir* (@fig:unfm-geodesics).

::: figure fig:unfm-geodesics {fig=g6-unfm-geodesics width=0.9}
Jeodezikler. (a) $\mathbb{D}$'de bunlar çaplar ve birim çemberle dik açıyla kesişen yaylardır. Düz çizgili eğriler ortak bir $a$ noktasından geçer; kesikli olan, $a$'dan geçen çapla kesişmez. (b) $H$'de bunlar, merkezi gerçek sayı doğrusu üzerinde olan yarım çemberler ve düşey yarı doğrulardır.
:::

::: algorithm alg:unfm-hyperbolic-distance (Hiperbolik uzaklık)
Girdi: $H$'nin $z$ ve $w$ noktaları. Çıktı: $d(z, w)$.
1. $\rho = |z - w| / |z - \bar{w}|$'yi hesaplayın.
2. $2 \operatorname{artanh} \rho$'yu döndürün.
:::

::: lean alg:unfm-hyperbolic-distance
:::

```go file=examples/G6/uniformize/uniformize.go region=distance
// Distance returns the hyperbolic distance of two points of the upper
// half-plane.
func Distance(z, w complex128) float64 {
    rho := cmplx.Abs(z-w) / cmplx.Abs(z-cmplx.Conj(w))
    return 2 * math.Atanh(rho)
}
```

Örneğin $d(i, 2i) = \log 2$'dir. $i$ ve $3 + i$ için @eq:unfm-cosh formülü $\cosh d = 1 + \frac{9}{2} = \frac{11}{2}$ ve $d = 2.3895$ verir. Testler iki değeri de ve algoritmanın @eq:unfm-cosh ile uyuştuğunu kontrol eder. Ayrıca @fig:unfm-pick içindeki gibi, $\mathbb{D}$'nin iki noktasını $f(z) = z^2$ altındaki görüntüleriyle karşılaştırır.

::: figure fig:unfm-pick {fig=g6-unfm-pick width=0.95}
$f(z) = z^2$ için Schwarz-Pick lemması. (a) $z = 0.2 + 0.3i$ ve $w = -0.5 + 0.4i$ noktaları ile aralarındaki jeodezik; $d(z, w) = 1.744$'tür. (b) Görüntüler; $d(f(z), f(w)) = 1.130$'dur. Düz çizgili eğri görüntüler arasındaki jeodeziktir. Kesikli eğri (a)'daki jeodeziğin görüntüsüdür. Onun uzunluğu da en çok $1.744$'tür.
:::

::: proposition prop:unfm-area (Hiperbolik alan) {lean="none: Mathlib has the hyperbolic distance on the upper half-plane but no hyperbolic area measure"}
$m_{\mathbb{D}}$'nin ve $m_H$'nin alan elemanları şunlardır:
$$ \frac{4 \, dx \, dy}{(1 - x^2 - y^2)^2} \quad \text{ve} \quad \frac{dx \, dy}{y^2} . $$ {#eq:unfm-area}
$\mathbb{D}$'nin ve $H$'nin otomorfizmaları her kümenin alanını korur. Hiperbolik yarıçapı $R$ olan bir diskin alanı $2 \pi (\cosh R - 1)$'dir.
:::

::: proof
İlk formüller $\lambda^2 \, dx \, dy$ tanımıdır. İzometriler alanı korur. Demek ki diskin merkezini $\mathbb{D}$'deki $0$ alabiliriz. Disk, $R = \log \frac{1 + r}{1 - r}$ olmak üzere $\{ |z| < r \}$'dir ve alanı şudur:
$$ \int_0^r \frac{4 \cdot 2 \pi t \, dt}{(1 - t^2)^2} = 4 \pi \Big( \frac{1}{1 - r^2} - 1 \Big) = \frac{4 \pi r^2}{1 - r^2} = 2 \pi \Big( \frac{1 + r^2}{1 - r^2} - 1 \Big) = 2 \pi (\cosh R - 1) . $$
:::

Düzlemde alan $\pi R^2$'dir. Hiperbolik alan daha büyüktür ve $\pi e^R$ gibi büyür.

## Her yüzey üzerinde bir metrik

::: theorem thm:unfm-curvature-metric (Sabit eğrilikli metrikler) {lean="none: the proof uses the uniformization theorem and the curvature of the hyperbolic metric, which Mathlib does not have"}
$X$ bir Riemann yüzeyi ve $\pi \colon M \to X$ onun bir modelle örtülmesi olsun.

1. $X$'in, sabit $K$ eğrilikli bir konform metriği vardır; $M = \mathbb{P}^1$ ise $K = 1$, $M = \mathbb{C}$ ise $K = 0$ ve $M = \mathbb{D}$ ise $K = -1$'dir.
2. $X$ hiperbolikse $X$ üzerinde $\pi^* m = m_{\mathbb{D}}$ olan yalnız bir $m$ konform metriği vardır. Bu metrik $\pi$'nin seçimine bağlı değildir ve $X$'in her otomorfizması onun bir izometrisidir.
:::

::: proof
1. $M$ üzerinde şu $m_M$ metriğini alın: $\mathbb{P}^1$ üzerinde $\frac{2 |dz|}{1 + |z|^2}$, $\mathbb{C}$ üzerinde $|dz|$ ve $\mathbb{D}$ üzerinde $m_{\mathbb{D}}$. Birincisi $\infty$'da da bir metriktir: $w = 1/z$ ile $|dz| = |dw|/|w|^2$'dir ve formül $\frac{2 |dw|}{1 + |w|^2}$ olur. $\Delta \log(1 + x^2 + y^2) = \frac{4}{(1 + x^2 + y^2)^2}$'den $K = 1$ elde ederiz. İkinci durumda $K = 0$'dır. Üçüncüsü @prop:unfm-hyperbolic-metric önermesidir. $\Gamma$ grubu $m_M$'nin izometrilerinden oluşur: $\mathbb{P}^1$ üzerinde aşikârdır, $\mathbb{C}$ üzerinde ötelemelerden oluşur, $\mathbb{D}$ üzerinde ise bütün otomorfizmalar izometridir.

   Düzgün örtülen bağlantılı bir $U$ kümesinin üzerindeki bir $V$ yaprağında $m = ((\pi|_V)^{-1})^* m_M$ olsun. $U$'nun üzerindeki başka bir yaprak, $g \in \Gamma$ olmak üzere $gV$'dir ve $g^* m_M = m_M$ olduğundan aynı metriği verir. Demek ki $m$, $X$ üzerinde iyi tanımlıdır, $\pi^* m = m_M$'dir ve eğriliği $m_M$'ninkidir.
2. $\pi^* m = m_{\mathbb{D}}$ koşulu $m$'yi her $U$ üzerinde belirler. Başka bir örtü dönüşümü, $g \in \operatorname{Aut}(\mathbb{D})$ olmak üzere $\pi \circ g$'dir ve $(\pi \circ g)^* m = g^* m_{\mathbb{D}} = m_{\mathbb{D}}$'dir. $F$, $X$'in bir otomorfizması ise $F \circ \pi$ başka bir örtü dönüşümüdür, dolayısıyla $\pi^* (F^* m) = (F \circ \pi)^* m = m_{\mathbb{D}}$ ve $F^* m = m$'dir.
:::

Madde 2'nin metriğine $X$'in *hiperbolik metriği* denir. Demek ki cinsi $g \geq 2$ olan kompakt bir yüzeyin $K = -1$ olan bir konform metriği vardır. Kısım 10.5 onun alanını bir çokgenden hesaplar ve yalnızca $g$'ye bağlı olan $2 \pi (2g - 2)$'yi bulur.

## Picard teoremi

::: theorem thm:unfm-picard (Picard'ın küçük teoremi) {lean="none: Mathlib has no little theorem of Picard, and the proof in the book uses the uniformization theorem"}
$f \colon \mathbb{C} \to \mathbb{C}$ bir tam fonksiyon ve $a \neq b$, $f$'nin almadığı iki sayı olsun. O zaman $f$ sabittir.
:::

::: proof
$z \mapsto \frac{z - a}{b - a}$ dönüşümü $a$'yı $0$'a, $b$'yi $1$'e götürür. Demek ki $a = 0$ ve $b = 1$ olduğunu varsayabiliriz. O zaman $f$, $\mathbb{C}$'den $X = \mathbb{C} \setminus \{ 0, 1 \}$'e giden holomorf bir dönüşümdür. @prop:unfm-list gereğince bir $\pi \colon \mathbb{D} \to X$ holomorf örtü dönüşümü vardır. $\mathbb{C}$ basit bağlantılı olduğundan $f$'nin, $\pi \circ \tilde{f} = f$ olan sürekli bir $\tilde{f} \colon \mathbb{C} \to \mathbb{D}$ yükseltmesi vardır (@cor:covr-simply-connected-lift). @lem:unfm-cover gereğince yükseltme holomorftur. Sınırlı bir tam fonksiyondur, dolayısıyla sabittir (@thm:cif-liouville); $f = \pi \circ \tilde{f}$ de öyledir.
:::

$e^z$ fonksiyonu yalnız bir değeri, $0$'ı, almaz; demek ki iki değer gereklidir. İspat yalnızca $X$'in hiperbolik olduğunu kullanır: $\mathbb{C}$'den hiperbolik bir Riemann yüzeyine giden her holomorf dönüşüm sabittir. Örneğin $y^2 = x^5 - 1$'i sağlayan, sabit olmayan $x(t)$, $y(t)$ tam fonksiyonları yoktur. @fig:unfm-picard, $\mathbb{C} \setminus \{ 0, 1 \}$'in örtüsünü gösterir.

::: figure fig:unfm-picard {fig=g6-unfm-picard width=0.95}
$\mathbb{C} \setminus \{ 0, 1 \}$'in disk tarafından örtülmesi. (a) Köşeleri birim çember üzerinde olan jeodezik üçgenler. Boyalı her üçgen üst yarı düzlem üzerine, beyaz her üçgen alt yarı düzlem üzerine gönderilir. Yalnızca daha büyük üçgenler çizilmiştir. (b) $0$ ile $1$'i çıkarılmış düzlem. Bir üçgenin üç kenarı gerçek sayı doğrusunun üç aralığına gider. Ortadaki üçgenin köşelerindeki etiketler, dönüşümün oradaki limitleridir.
:::

::: check chk:unfm-metrics
1. $\mathbb{D}$ üzerindeki $\frac{4 |dz|}{1 - |z|^2}$ metriğinin eğriliğini bulun.
2. $H$'de $d(i, 1 + 2i)$'yi hesaplayın.
3. $f$ ve $g$, $e^f + e^g = 1$ olan tam fonksiyonlar olsun. İkisinin de sabit olduğunu gösterin.
:::
