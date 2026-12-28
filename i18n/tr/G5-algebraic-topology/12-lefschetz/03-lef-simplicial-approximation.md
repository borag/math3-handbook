---
title: "Simpleksel yaklaşım"
source: content/G5-algebraic-topology/12-lefschetz/03-lef-simplicial-approximation.md
source_hash: "97273462"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hopf iz formülü hücresel bir dönüşüm gerektirir ve @thm:cell-approximation, homotopi farkıyla böyle bir dönüşüm verir, ama ispatsız olarak. Sabit nokta teoremi için daha çok denetime ihtiyacımız var: yeni dönüşüm eskisine yakın kalmalıdır. Bu kısım, simpleksel komplekslerin bir dönüşümünün, tanım kümesinin bir altbölüntüsünden sonra, bir simpleksel dönüşüme yakın olduğunu ispatlar.

## Simpleksel dönüşümler ve yıldızlar

$\mathcal{K}$, $V = \{ 0, \ldots, m \}$ köşe kümesi üzerinde, uzayı $|\mathcal{K}| \subseteq \mathbb{R}^{m+1}$ olan sonlu bir simpleksel kompleks olsun (@def:shom-simplicial-complex). Bir $x \in |\mathcal{K}|$ noktasının, $\sum_v x_v = 1$ olan $x_v \ge 0$ koordinatları vardır. $\{ v : x_v > 0 \}$ kümesine $x$ noktasının **taşıyıcı**sı (carrier of a point) denir; bu, $\mathcal{K}$'nin bir simpleksidir. $|s|$ kapalı simpleks, yani $v \in s$ için $e_v$ noktalarının dışbükey örtüsü olsun. O zaman $x$, ancak ve ancak taşıyıcısı $s$'nin bir yüzü ise $|s|$'dedir.

::: definition def:lef-simplicial-map (Simpleksel dönüşüm)
$\mathcal{K}$ ve $\mathcal{L}$ sonlu simpleksel kompleksler olsun. Bir $g \colon \mathcal{K} \to \mathcal{L}$ **simpleksel dönüşüm**ü (simplicial map), $\mathcal{K}$'nin her $s$ simpleksi için $g(s) = \{ g(v) : v \in s \}$, $\mathcal{L}$'nin bir simpleksi olacak biçimde, köşelerin bir dönüşümüdür. $|g| \colon |\mathcal{K}| \to |\mathcal{L}|$, $x \mapsto \sum_v x_v \, e_{g(v)}$ dönüşümünü indükler.
:::

::: lean def:lef-simplicial-map
:::

$|g|$ dönüşümü, $e_v$'yi $e_{g(v)}$'ye gönderen doğrusal dönüşümün kısıtlamasıdır, dolayısıyla süreklidir. Her kapalı simpleks üzerinde afindir ve $|s|$'yi $|g(s)|$ üzerine gönderir; $|g(s)|$, boyutu daha küçük olabilen bir simplekstir. $|g|$ yerine $g$ yazıyoruz. Bir simpleksel dönüşüm, hücreleri açık simpleksler olan yapılar için hücreseldir, çünkü $k$-simpleksleri, boyutu en çok $k$ olan simplekslerin birleşiminin içine gönderir.

::: definition def:lef-star (Açık yıldız) {lean="none: the definition uses the space of a simplicial complex, which Mathlib does not have"}
$\mathcal{K}$'nin bir $v$ köşesinin **açık yıldız**ı (open star) $\operatorname{St} v = \{ x \in |\mathcal{K}| : x_v > 0 \}$ kümesidir.
:::

$x_v$ koordinatı süreklidir, dolayısıyla $\operatorname{St} v$, $|\mathcal{K}|$'de açıktır. Taşıyıcısı $v$'yi içeren noktaların kümesi, yani bir köşesi $v$ olan simplekslerin içlerinin birleşimidir (@fig:lef-star). Bir noktanın koordinatlarının toplamı $1$ olduğundan, bütün köşelerin açık yıldızları $|\mathcal{K}|$'yi örter.

::: figure fig:lef-star {fig=g5-lef-star width=0.9}
(a) Üçgenlenmiş bir disk ve $v$ köşesinin, boyalı olarak gösterilen açık yıldızı. $v$'deki açık üçgenleri ve ayrıtları ve $v$ noktasını içerir, ama bu üçgenlerin dış ayrıtlarını içermez. (b) Yıldız koşulu: bir $f$ dönüşümü $v$'nin açık yıldızını $g(v)$ köşesinin açık yıldızının içine gönderir.
:::

::: lemma lem:lef-stars (Kesişen yıldızlar) {lean="none: the statement uses open stars, which this library has not defined yet"}
$w_0, \ldots, w_k$, $\mathcal{L}$'nin köşeleri olsun. Bir $y$ noktası, ancak ve ancak $w_0, \ldots, w_k$, $y$'nin taşıyıcısının köşeleri ise $\operatorname{St} w_0 \cap \cdots \cap \operatorname{St} w_k$'dedir. Demek ki kesişim, ancak ve ancak $\{ w_0, \ldots, w_k \}$, $\mathcal{L}$'nin bir simpleksi ise boş değildir.
:::

::: proof
Birinci ifade tanımdır: her $i$ için $y_{w_i} > 0$'dır. $y$ kesişimde ise $\{ w_0, \ldots, w_k \}$, $y$'nin taşıyıcısının bir alt kümesidir, dolayısıyla bir simplekstir. Tersine, bir $t$ simpleksi ise $|t|$'nin ağırlık merkezinin her $w_i$'deki koordinatı $1/(k+1)$'dir.
:::

## Simpleksel yaklaşımlar

::: definition def:lef-simplicial-approximation (Simpleksel yaklaşım) {lean="none: the definition uses open stars, which Mathlib does not have"}
$f \colon |\mathcal{K}| \to |\mathcal{L}|$ bir dönüşüm olsun. $\mathcal{K}$'nin köşelerinden $\mathcal{L}$'nin köşelerine giden ve aşağıdaki koşulu sağlayan bir $g$ dönüşümüne $f$ için bir **simpleksel yaklaşım** (simplicial approximation) denir:
$$ f(\operatorname{St} v) \subseteq \operatorname{St} g(v) \qquad \text{her } v \text{ köşesi için, kompleks: } \mathcal{K} . $$ {#eq:lef-star-condition}
:::

::: lemma lem:lef-approximation-close (Bir simpleksel yaklaşım yakındır) {lean="none: the statement uses simplicial approximation, which this library has not defined yet"}
$g$, $f \colon |\mathcal{K}| \to |\mathcal{L}|$ için bir simpleksel yaklaşım olsun. O zaman $g$ bir simpleksel dönüşümdür. Her $x \in |\mathcal{K}|$ için $f(x)$ ve $g(x)$ noktaları, $f(x)$'in $t$ taşıyıcısının $|t|$ kapalı simpleksindedir. $f$ ve $g$ dönüşümleri $h_s(x) = (1 - s) f(x) + s \, g(x)$ ile homotoptur.
:::

::: proof
$x \in |\mathcal{K}|$'nin taşıyıcısı $s = \{ v_0, \ldots, v_k \}$ olsun. O zaman her $i$ için $x \in \operatorname{St} v_i$'dir, dolayısıyla @eq:lef-star-condition gereğince $f(x) \in \operatorname{St} g(v_i)$'dir. @lem:lef-stars gereğince her $g(v_i)$, $f(x)$'in $t$ taşıyıcısının bir köşesidir. Demek ki $g(s) \subseteq t$ bir simplekstir ve $g(x) = \sum_i x_{v_i} e_{g(v_i)}$, $|t|$'dedir. $\mathcal{K}$'nin her simpleksi kendi ağırlık merkezinin taşıyıcısıdır, dolayısıyla $g$ simplekseldir. $f(x)$'ten $g(x)$'e giden doğru parçası dışbükey $|t| \subseteq |\mathcal{L}|$ kümesindedir. $h_s$'nin formülü, değerleri $|\mathcal{L}|$'de olan, $\mathbb{R}^{m'+1}$'e giden bir dönüşüm olarak $(x, s)$'ye göre süreklidir.
:::

Bir simpleksel yaklaşım var olmayabilir. $\mathcal{S}$, köşeleri $0$, $1$, $2$ olan bir üçgenin sınırı olsun. $|\mathcal{S}|$'yi, her ayrıtı sabit hızla üçte bir turluk bir yay üzerine gönderen homeomorfizmayla $S^1$ ile özdeşleştirin. Köşeler, tur olarak ölçülen $0$, $\frac{1}{3}$ ve $\frac{2}{3}$ açılarında bulunur. $f(z) = z^2$ olsun. $0$ köşesinin yıldızı, $-\frac{1}{3}$ ile $\frac{1}{3}$ arasındaki açıların açık yayıdır. Yayın uzunluğu $\frac{2}{3}$ turdur ve $f$ uzunlukları iki katına çıkarır, dolayısıyla görüntüsü $\frac{4}{3}$ tur dolanır ve $S^1$'in tamamıdır. Her açık yıldız bir köşeyi dışarıda bırakır, dolayısıyla hiçbiri bu görüntüyü içermez. Çare, tanım kümesinin simplekslerini küçültmektir; altbölüntü almamızın nedeni budur.

## Altbölüntü

$\operatorname{Sd} \mathcal{K}$ barisentrik altbölüntüsü, köşeleri $\mathcal{K}$'nin simpleksleri, simpleksleri ise $s_0 \subsetneq s_1 \subsetneq \cdots \subsetneq s_k$ zincirleri olan simpleksel komplekstir. Bir $s$ köşesini $|s|$'nin $b(s)$ ağırlık merkezine gönderin ve her simpleks üzerinde afin olarak genişletin. Bu $|\operatorname{Sd} \mathcal{K}| \to |\mathcal{K}|$ dönüşümü süreklidir. Birebir örtendir, çünkü @def:exc-subdivision tanımından sonra belirtildiği gibi, her simpleksin altbölüntüsünün simpleksleri onu örter ve bunların herhangi ikisi ortak bir yüzde kesişir. Tanım kümesi kompakt, varış kümesi Hausdorff'tur, dolayısıyla bir homeomorfizmadır. Onu kullanarak $\operatorname{Sd} \mathcal{K}$'yi aynı uzayın daha ince bir üçgenlemesi olarak görüyoruz. Yinelemek $\operatorname{Sd}^r \mathcal{K}$'yi verir. $\mathcal{K}$'nin inceliği, kapalı simplekslerinin en büyük çapıdır. $\mathcal{K}$'nin boyutu $n$ ise @lem:exc-diameter şunu verir:
$$ \operatorname{mesh} \operatorname{Sd}^r \mathcal{K} \le \Big( \frac{n}{n+1} \Big)^r \operatorname{mesh} \mathcal{K} , $$
ve bu, $r \to \infty$ iken $0$'a yakınsar.

::: theorem thm:lef-simplicial-approximation (Simpleksel yaklaşım) {lean="none: the statement uses simplicial approximation, which this library has not defined yet"}
$\mathcal{K}$ ve $\mathcal{L}$ sonlu simpleksel kompleksler ve $f \colon |\mathcal{K}| \to |\mathcal{L}|$ bir dönüşüm olsun. O zaman bir $r \ge 0$ ve $f$ için bir $g \colon \operatorname{Sd}^r \mathcal{K} \to \mathcal{L}$ simpleksel yaklaşımı vardır ve $g \simeq f$'dir. Ayrıca $r$, $\operatorname{mesh} \operatorname{Sd}^r \mathcal{K}$'nin, $|\mathcal{K}|$'nin $f^{-1}(\operatorname{St} w)$ kümeleriyle örtüsünün bir Lebesgue sayısından küçük olduğu herhangi bir tam sayı olabilir.
:::

Buna **simpleksel yaklaşım teoremi** (simplicial approximation theorem) deriz. İspatın dört adımı vardır.

1. $f^{-1}(\operatorname{St} w)$ kümeleri, bir $\delta$ Lebesgue sayısı olan bir açık örtü oluşturur.
2. İncelik $\delta$'dan küçük olana kadar altbölüntü alın.
3. O zaman altbölüntünün her açık yıldızı $\delta$ yarıçaplı bir yuvarın, dolayısıyla örtünün bir kümesinin içindedir; bu, $g$'yi seçer.
4. Gerisini @lem:lef-approximation-close yapar.

::: proof
Adım 1. $\mathcal{L}$'nin açık yıldızları $|\mathcal{L}|$'yi örter ve $f$ süreklidir, dolayısıyla $f^{-1}(\operatorname{St} w)$ kümeleri $|\mathcal{K}|$'nin bir açık örtüsünü oluşturur. $|\mathcal{K}|$ uzayı kapalı simplekslerin sonlu bir birleşimidir, dolayısıyla kompakttır. Kompakt bir metrik uzay dizisel kompakttır ve @thm:cpt-lebesgue-number bir $\delta > 0$ Lebesgue sayısı verir: her $B(x, \delta)$ yuvarı bir $f^{-1}(\operatorname{St} w)$'nin içindedir (@def:cpt-lebesgue-number).

Adım 2. $\operatorname{mesh} \operatorname{Sd}^r \mathcal{K} < \delta$ olan bir $r$ seçin ve $\mathcal{K}' = \operatorname{Sd}^r \mathcal{K}$ yazın.

Adım 3. $v$, $\mathcal{K}'$'nin bir köşesi ve $\operatorname{St} v$, $\mathcal{K}'$'deki açık yıldız olmak üzere $x \in \operatorname{St} v$ olsun. $x$'in taşıyıcısı $v$'yi içerir, dolayısıyla $x$ ve $v$, $\mathcal{K}'$'nin, çapı $\delta$'dan küçük olan ortak bir kapalı simpleksindedir. Buradan $\operatorname{St} v \subseteq B(v, \delta)$'dır ve bu yuvar bir $f^{-1}(\operatorname{St} w)$'nin içindedir. Böyle bir $w$ seçin ve $g(v) = w$ alın. O zaman $f(\operatorname{St} v) \subseteq \operatorname{St} g(v)$'dir.

Adım 4. Demek ki $g$, $f$ için bir simpleksel yaklaşımdır ve @lem:lef-approximation-close, $g$'nin simpleksel ve $f$'ye homotop olduğunu gösterir.
:::

İspat daha fazlasını verir. Her $g(x)$ noktası, $\mathcal{L}$'nin $f(x)$'i içeren aynı kapalı simpleksindedir. Demek ki $\operatorname{mesh} \mathcal{L} < \varepsilon$ ise bütün $x$'ler için $|f(x) - g(x)| < \varepsilon$'dur.

## Simpleksel dönüşümlerden dereceler

$\mathcal{S}$, $\{ 0, \ldots, n+1 \}$ üzerindeki simpleksin sınırı, yani bu kümenin boş olmayan bütün öz alt kümeleri olsun; dolayısıyla $|\mathcal{S}| \cong S^n$'dir. $f \colon |\mathcal{S}| \to |\mathcal{S}|$'nin bir $g \colon \operatorname{Sd}^r \mathcal{S} \to \mathcal{S}$ simpleksel yaklaşımı olsun. $\mathcal{S}$'nin bir $\sigma$ $n$-simpleksini ve onun $y$ ağırlık merkezini sabitleyin. $\operatorname{Sd}^r \mathcal{S}$'nin bir $\tau$ $n$-simpleksi, $g^{-1}(y)$'nin bir noktasını yalnızca, $g$ onun köşelerini $\sigma$'nın köşeleri üzerine birebir örten olarak gönderiyorsa içerir. O zaman $g$ bir $|\tau| \to |\sigma|$ afin homeomorfizmasıdır ve böyle tek bir nokta vardır, o da $\tau$'nun içindedir. Daha düşük boyutlu simpleksler, $y$'yi içermeyen yüzlerin içine gider. @lem:cell-local-sum gereğince
$$ \deg f = \deg g = p - q , $$ {#eq:lef-degree-count}
burada $p$ ve $q$, $g$'nin $\sigma$ üzerine, sırasıyla yönlendirmelere uygun ve ters olarak gönderdiği $\tau$ $n$-simplekslerinin sayılarıdır. Burada her yerel derece, bir homeomorfizmada olduğu gibi, $\pm 1$'dir (@def:cell-local-degree).

Yukarıdaki $\mathcal{S}$ üçgeni üzerinde $f(z) = z^2$ için bir altbölüntü yeter (@fig:lef-simplicial-approximation). $\operatorname{Sd} \mathcal{S}$'nin altı köşesi $\frac{k}{6}$ açılarında bulunur ve $k$-ıncısının yıldızı, $\frac{k-1}{6}$ ile $\frac{k+1}{6}$ arasındaki açıların yayıdır. $f$ dönüşümü onu $\frac{k-1}{3}$ ile $\frac{k+1}{3}$ arasındaki yay üzerine, yani $\frac{k}{3}$ açısındaki köşenin açık yıldızı üzerine gönderir. Demek ki $g$, $\operatorname{Sd} \mathcal{S}$'nin $k$ köşesini $\mathcal{S}$'nin, $3$ modülünde $k$ olan köşesine gönderir. $\mathcal{S}$'nin her ayrıtı $\operatorname{Sd} \mathcal{S}$'nin iki ayrıtıyla, ikisi de yönlendirmeye uygun olarak, örtülür, dolayısıyla $\deg f = 2$'dir.

::: figure fig:lef-simplicial-approximation {fig=g5-lef-simplicial-approximation width=0.9}
(a) Bir üçgenin sınırının, $0, \ldots, 5$ köşeleri $\frac{k}{6}$ açılarında olan $\operatorname{Sd} \mathcal{S}$ altbölüntüsü. Her ayrıt, $g$ altındaki görüntüsüne göre renklendirilmiştir. (b) Köşeleri $0$, $1$, $2$ olan $\mathcal{S}$ üçgeni. $g$ dönüşümü $k$ köşesini $3$ modülünde $k$'ye gönderir ve $\mathcal{S}$'nin her ayrıtını aynı yönde iki kez örter, dolayısıyla $\deg g = 2$'dir.
:::

## Daha büyük kürelere dönüşümler

Kısım 8.6, $k < n$ olan her $S^k \to S^n$ dönüşümünün sabit bir dönüşüme homotop olduğunu ifade etmiş (@cor:cell-spheres-homotopy) ve bunu, orada ispatlanmayan @thm:cell-approximation teoreminden çıkarmıştı. İşte tam bir ispat. $\mathcal{S}^k$ ve $\mathcal{S}^n$, boyutları $k+1$ ve $n+1$ olan simplekslerin sınırları ve $f \colon |\mathcal{S}^k| \to |\mathcal{S}^n|$ bir dönüşüm olsun. @thm:lef-simplicial-approximation gereğince $f$, simpleksel bir $g \colon \operatorname{Sd}^r \mathcal{S}^k \to \mathcal{S}^n$ dönüşümüne homotoptur. Görüntüsü, boyutu en çok $k < n$ olan simplekslerin birleşiminin içindedir, dolayısıyla bir $n$-simpleksin $y$ ağırlık merkezini içermez. $|\mathcal{S}^n| \setminus \{ y \}$ uzayı, büyük simpleksin merkezinden radyal izdüşümle, bir noktası çıkarılmış $S^n$'ye homeomorftur. Demek ki $\mathbb{R}^n$'ye homeomorftur ve büzülebilirdir. Buradan $g$, onun içinde sabit bir dönüşüme homotoptur, $f$ de öyledir.

::: check chk:lef-simplicial-approximation
1. Bir dörtyüzlünün sınırının ve bu sınırın barisentrik altbölüntüsünün bir köşesinin açık yıldızını betimleyin.
2. $\mathcal{K}$, bir $\{ 0, 1 \}$ ayrıtının ve köşelerinin kompleksi olsun. Değeri $\frac{1}{2}(e_0 + e_1)$ olan sabit $|\mathcal{K}| \to |\mathcal{K}|$ dönüşümü bir simpleksel dönüşüm müdür? Onun için bir simpleksel yaklaşım bulun.
3. $k < n$ iken bir $g \colon \operatorname{Sd}^r \mathcal{S}^k \to \mathcal{S}^n$ simpleksel dönüşümünün görüntüsü neden $|\mathcal{S}^n|$'nin tamamı değildir?
:::
