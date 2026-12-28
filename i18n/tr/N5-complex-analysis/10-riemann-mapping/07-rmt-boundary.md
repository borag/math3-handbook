---
title: Sınır davranışı ve Koebe fonksiyonu
source: content/N5-complex-analysis/10-riemann-mapping/07-rmt-boundary.md
source_hash: "d53087ed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dönüşüm teoremi sınır hakkında hiçbir şey söylemez. Bu kısım, sınır bir eğri olduğunda sınırda ne olduğunu belirtir, sonra yalınkat bir dönüşümün görüntüsünün büyüklüğü için bir sınır verir.

## Jordan bölgeleri

$J$ bir Jordan eğrisi olsun. Jordan eğri teoremi (@thm:jordan-curve) gereğince tümleyeni iki bileşenden oluşur: sınırlı bir iç $U$ ve sınırsız bir dış. $J$ bunların her birinin sınırıdır. $U$'nun tümleyeni, $J$ ile dışın birleşimidir. Bu küme kapalı, bağlantılı ve sınırsızdır, bu yüzden @ex:rmt-complement örneğinde gösterildiği gibi $U$ basit bağlantılıdır. Demek ki bir Jordan eğrisinin içinin bir Riemann dönüşümü vardır.

::: theorem thm:rmt-caratheodory (Carathéodory) {lean="none: the theorem of Caratheodory on the boundary is not in Mathlib; the proof is long"}
$U$, bir $J$ Jordan eğrisinin içi olsun ve $f \colon U \to \mathbb{D}$ konform olsun. O zaman $f$, $\bar U = U \cup J$ kümesinden kapalı disk $\bar{\mathbb{D}}$ üzerine bir homeomorfizmaya genişletilebilir.
:::

Teoremi burada ispatlamıyoruz. Ana adım, küçük dairesel yayların görüntülerinin uzunlukları üzerine bir kestirimle $f^{-1}$'in $\mathbb{D}$ üzerinde düzgün sürekli olduğunu gösterir; @exr:rmt-caratheodory alıştırmasında bu adım basamak basamak yapılıyor.

Bu genişletme, $J$'yi birim çember üzerine gönderir ve çember boyunca noktaların sırasını korur. Bu yüzden bir Jordan bölgesinin Riemann dönüşümü üç sınır değeriyle belirlenir. $J$ üzerinde pozitif sırada üç nokta ve birim çember üzerinde pozitif sırada üç nokta seçin. O zaman $U$'dan $\mathbb{D}$ üzerine, birinci üçlüyü ikinciye gönderen tek bir konform dönüşüm vardır, çünkü diskin otomorfizmaları sınır noktalarının üçlüleri üzerinde @thm:conf-disc-automorphisms içindeki Möbius dönüşümleri gibi etki eder.

Bir $P$ çokgeni için teorem, Schwarz-Christoffel formülünün (@thm:conf-schwarz-christoffel) varsayımını verir. $P$'nin bir Riemann dönüşümünü Cayley dönüşümüyle bileştirin. Sonuç, $P$'nin içinden $\mathbb{H}$ üzerine, sınıra genişletilebilen bir konform dönüşümdür ve tersi, gerçek sayı doğrusunun bazı $x_1 < \dots < x_n$ noktalarını köşelere gönderir. Demek ki her çokgen, $\mathbb{H}$'nin bir Schwarz-Christoffel integrali altındaki görüntüsüdür. Teorem, uygun $x_k$ ön köşelerinin var olduğunu ispatlar ama onları hesaplamaz.

## Koebe fonksiyonu

Basit bağlantılı bir bölgenin bir noktadan görülen büyüklüğü, konform yarıçapla ölçülür. Sınırlı dışbükey bölgeler için bu sayı, sınıra olan uzaklığa yakındır. Sıradaki fonksiyon, ikisinin ne kadar farklı olabileceğini gösterir.

::: definition def:rmt-koebe-function (Koebe fonksiyonu)
Şu fonksiyona **Koebe fonksiyonu** (Koebe function) denir:
$$ k(z) = \frac{z}{(1 - z)^2} = \sum_{n=1}^{\infty} n z^n, \qquad z \in \mathbb{D}. $$ {#eq:rmt-koebe}
:::

::: lean def:rmt-koebe-function
:::

::: proposition prop:rmt-koebe-image (Koebe fonksiyonunun görüntüsü) {lean="none: this library has only the value and the derivative at 0, not the image of the function"}
Koebe fonksiyonu $\mathbb{D}$ üzerinde yalınkattır, $k(0) = 0$ ve $k'(0) = 1$'dir ve $k(\mathbb{D}) = \mathbb{C} \setminus (-\infty, -\frac14]$ olur.
:::

::: proof
$z \in \mathbb{D}$ için şu eşitlik geçerlidir:
$$ k(z) = \frac14 \left( \left( \frac{1 + z}{1 - z} \right)^2 - 1 \right). $$
$z \mapsto \frac{1 + z}{1 - z}$ Möbius dönüşümü, $\mathbb{D}$'yi sağ yarı düzlem $\{ \operatorname{Re} w > 0 \}$ üzerine birebir örten biçimde gönderir. $w \mapsto w^2$ dönüşümü sağ yarı düzlemi $\mathbb{C} \setminus (-\infty, 0]$ üzerine birebir örten biçimde gönderir. Son adım olan $v \mapsto \frac14 (v - 1)$, $\mathbb{C} \setminus (-\infty, 0]$ kümesini $\mathbb{C} \setminus (-\infty, -\frac14]$ üzerine gönderir. Birebir dönüşümlerin bileşkesi birebirdir. Kuvvet serisi $k(0) = 0$ ve $k'(0) = 1$ verir.
:::

@fig:rmt-koebe-function içindeki resim, çemberlerin ve yarıçapların görüntüsünü gösteriyor. Sınıra yakın çemberler yarığın etrafında katlanır ve $0$'dan $-1$'e giden yarıçap, yarığın $-\frac14$ ucunda biter.

::: figure fig:rmt-koebe-function {fig=n5-rmt-koebe-function width=1}
Koebe fonksiyonu, birim diskin $|z| = 0.2, 0.4, 0.6, 0.8$ çemberlerini ve on iki yarıçapını, düzlemin $(-\infty, -\frac14]$ ışını çıkarılmış hâli üzerine gönderir. Kesikli çemberin yarıçapı $\frac14$'tür. $0$'dan $-1$'e giden yarıçapın görüntüsü, bu çemberin $-\frac14$ noktasında biter.
:::

Demek ki Koebe fonksiyonu, görüntüsü $D(0, \frac14)$ diskini içeren ve $0$ merkezli daha büyük hiçbir diski içermeyen, normalleştirilmiş yalınkat bir dönüşümdür. Sıradaki teorem, bunun en kötü durum olduğunu söyler.

::: theorem thm:rmt-koebe-quarter (Koebe çeyrek teoremi) {lean="none: the area theorem and the bound of Bieberbach are not in Mathlib; the proof is long"}
$f$, $\mathbb{D}$ üzerinde yalınkat olsun ve $f(0) = 0$, $f'(0) = 1$ olsun. O zaman $f(\mathbb{D}) \supseteq D(0, \frac14)$ olur. Koebe fonksiyonu, $\frac14$ sabitinin daha büyük yapılamayacağını gösterir.
:::

@thm:rmt-koebe-quarter ile verilen teoreme **Koebe çeyrek teoremi** (Koebe quarter theorem) denir. Koebe, bir sabitin işe yaradığını ispatladı; $\frac14$ değerini Bieberbach buldu. İspat, yalınkat dönüşümlerin katsayıları için bir alan kestirimi kullanır; @exr:rmt-quarter alıştırmasında ispat adım adım yapılıyor. Teoremi yalnızca sıradaki sonuçta kullanıyoruz.

::: corollary cor:rmt-conformal-radius (Konform yarıçap ve uzaklık) {lean="none: rests on thm:rmt-koebe-quarter"}
$U \ne \mathbb{C}$ basit bağlantılı olsun, $a \in U$ olsun, $d$ de $a$'dan $\mathbb{C} \setminus U$ kümesine olan uzaklık olsun ve $f$, $U$'nun taban noktası $a$ olan Riemann dönüşümü olsun. O zaman şu eşitsizlikler geçerlidir:
$$ \frac{1}{4d} \le f'(a) \le \frac{1}{d}. $$ {#eq:rmt-conformal-radius}
Böylece $R = 1/f'(a)$ konform yarıçapı $d \le R \le 4d$ eşitsizliğini sağlar.
:::

::: proof
$D(a, d)$ diski $U$ içinde yer alır. $z \mapsto f(a + dz)$ dönüşümü $\mathbb{D}$'yi $\mathbb{D}$ içine ve $0$'ı $0$'a gönderir. Bu yüzden $0$'daki türevi $d f'(a)$, Schwarz lemması (@thm:conf-schwarz-lemma) gereğince en çok $1$'dir. Bu, $f'(a) \le 1/d$ verir.

$g = f^{-1}$ tersi $\mathbb{D}$'yi $U$ üzerine gönderir ve $g(0) = a$, $g'(0) = R$'dir. $(g - a)/R$ dönüşümü yalınkat ve normalleştirilmiştir, bu yüzden görüntüsü @thm:rmt-koebe-quarter gereğince $D(0, \frac14)$ diskini içerir. Demek ki $U$, $D(a, \frac{R}{4})$ diskini içerir ve $d \ge \frac{R}{4}$ olur.
:::

İki sınıra da ulaşılır. $a$ merkezli bir disk için $R = d$ olur. Yarıklı düzlem $\mathbb{C} \setminus (-\infty, 0]$ ve $a = 1$ için $d = 1$'dir ve $\frac{\sqrt{z} - 1}{\sqrt{z} + 1}$ Riemann dönüşümünün $1$'deki türevi $\frac14$'tür, yani $R = 4 = 4d$ olur.

::: check chk:rmt-boundary
$\mathbb{D}$ üzerinde yalınkat bir $f$ dönüşümü için $f(0) = 0$ ve $f'(0) = 2$'dir. $f(\mathbb{D})$, $0$ merkezli hangi diski içermek zorundadır?
:::
