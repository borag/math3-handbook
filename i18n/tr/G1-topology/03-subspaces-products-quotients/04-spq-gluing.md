---
title: Uzayları yapıştırmak
source: content/G1-topology/03-subspaces-products-quotients/04-spq-gluing.md
source_hash: "d65dcf32"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki uzayı yapıştırmak için önce onları yan yana koyarız. $X \sqcup Y$ ayrık birleşimi, $X$'in bir kopyasıyla $Y$'nin, birbiriyle kesişmeyen bir kopyasının birleşimidir. Bu birleşim, iki içerme dönüşümünün varış topolojisine sahiptir; yani bir $W$ kümesi, ancak ve ancak $W \cap X$ kümesi $X$ içinde ve $W \cap Y$ kümesi $Y$ içinde açık ise açıktır. İki kopya da $X \sqcup Y$ içinde açıktır ve $X \sqcup Y$'den çıkan bir dönüşüm, ancak ve ancak $X$'e ve $Y$'ye kısıtlamaları sürekli ise süreklidir. Sonra bir bölüm uzayıyla yapıştırırız.

::: definition def:spq-wedge (Kama toplamı)
$X$ ve $Y$, seçilmiş $x_0 \in X$ ve $y_0 \in Y$ noktalarıyla birer uzay olsun. $X \sqcup Y$'nin, $x_0$'ı $y_0$'a yapıştıran ve başka hiçbir şeyi yapıştırmayan bölüm uzayına $X$ ile $Y$'nin **kama toplamı** (wedge sum) denir ve $X \vee Y$ ile gösterilir.
:::

::: lean def:spq-wedge
:::

$S^1 \vee S^1$ kama toplamı, @fig:spq-wedge içindeki (a) resmindeki sekiz rakamıdır. Düzlemde merkezi $(-1, 0)$ ve $(1, 0)$ olan $1$ yarıçaplı çemberler yalnızca orijinde kesişir ve birleşimleri $S^1 \vee S^1$'in bir kopyasıdır. $S^1 \sqcup S^1$'den bu birleşim üzerine giden dönüşüm sürekli ve kapalıdır, çünkü iki kompakt kümenin ayrık birleşimi kompakttır. $n$ çemberin kama toplamı, tek bir noktada birleşen $n$ ilmekten oluşan bir demettir. Genel yapıştırma, bir uzayı bir dönüşüm boyunca başka bir uzaya ekler.

::: definition def:spq-adjunction (Yapıştırma uzayı)
$X$ ve $Y$ birer uzay, $A \subseteq X$ kapalı ve $f \colon A \to Y$ sürekli olsun. $X \sqcup Y$'nin, her $a \in A$ için $a \sim f(a)$ olan en küçük denklik bağıntısına göre bölüm uzayına **yapıştırma uzayı** (adjunction space) denir ve $X \cup_f Y$ ile gösterilir.
:::

::: lean def:spq-adjunction
:::

Sınıflar, $y \in Y$ için $\{ y \} \cup f^{-1}(y)$ kümeleri ve $X \setminus A$'nın tek tek noktalarıdır. İki durumu zaten biliyoruz. $A = \{ x_0 \}$ ve $f(x_0) = y_0$ ise yapıştırma uzayı $X \vee Y$ kama toplamıdır. $Y$ tek bir nokta ise yapıştırma uzayı, büzülmüş $X/A$ uzayıdır. $A$ kapalı olduğundan, $Y$'den $X \cup_f Y$ içine giden dönüşüm bir gömmedir; bunu burada ispatlamıyoruz. Yani $Y$ yeni uzayın içinde durur ve $X \setminus A$ ona kenarı boyunca yapıştırılır. Örneğin $D^2$ dairesini, karmaşık gösterimle sınırının $z \mapsto z^2$ dönüşümü boyunca çembere eklemek, @sec:spq-quotients kısmındaki projektif düzlemi verir.

İki yapıştırma daha, tek bir $X$ uzayından yeni uzaylar verir. $X$ üzerindeki koni şudur:
$$ C X = (X \times [0, 1]) / (X \times \{ 1 \}) , $$
bu uzay $X$'in her noktasını tek bir yeni noktaya, tepe noktasına bağlar. $S X$ süspansiyonu, $X \times \{ 1 \}$'in bir noktaya ve $X \times \{ -1 \}$'in başka bir noktaya büzüldüğü $X \times [-1, 1]$ uzayıdır. Çember üzerindeki koni bir dairedir ve çemberin süspansiyonu bir küredir (@exr:spq-cone-suspension).

::: figure fig:spq-wedge {fig=g1-spq-wedge width=0.95}
(a) $S^1 \vee S^1$ kama toplamı: $x_0$ noktasında yapıştırılmış iki çember. (b) Çember üzerindeki koni: $t$ büyüdükçe her $S^1 \times \{ t \}$ çemberi küçülür ve en üstteki çember tepe noktasına büzülür.
:::

Yapıştırma, birbirinden ayıramadığımız noktalar oluşturabilir. Doğrunun iki kopyasını, $X = \mathbb{R} \times \{ 1, 2 \}$'yi alın ve her $x \ne 0$ için $(x, 1)$'i $(x, 2)$'ye yapıştırın. $L$ bölüm uzayı, @fig:spq-two-origins içindeki resimde görülen iki orijinli doğrudur. Bölüm dönüşümüne $q$, $(0, 1)$ ve $(0, 2)$'nin sınıflarına da $0_1$ ve $0_2$ deyin.

::: proposition prop:spq-two-origins (İki orijinli doğru)
İki orijinli $L$ doğrusunda her noktanın $\mathbb{R}$'ye homeomorf bir açık komşuluğu vardır. $0_1$'in her komşuluğu $0_2$'nin her komşuluğuyla kesişir ve $q(1/n, 1)$ dizisi hem $0_1$'e hem $0_2$'ye yakınsar.
:::

::: proof
Bir $U \subseteq X$ kümesi için, $U$ ile kesişen sınıfların birleşimi $U \cup s(U')$ kümesidir; burada $s$, $(x, 1)$ ile $(x, 2)$'nin yerini değiştirir ve $U'$, $U$'dan $x = 0$ olan noktaları çıkarılarak elde edilen kümedir. $U$ açıksa $U'$ ve $s(U')$ açıktır, dolayısıyla $q(U)$ açıktır ve $q$ bir açık dönüşümdür. $q$ dönüşümü $\mathbb{R} \times \{ 1 \}$ açık kümesi üzerinde birebirdir, bu yüzden bu kümeyi, $0_2$ dışındaki her noktayı içeren $q(\mathbb{R} \times \{ 1 \})$ açık kümesi üzerine homeomorf olarak gönderir. İkinci kopya ve $0_2$ için de aynısı geçerlidir.

$0_1$'in bir komşuluğu bir $q((-\varepsilon, \varepsilon) \times \{ 1 \})$ kümesi, $0_2$'nin bir komşuluğu da bir $q((-\delta, \delta) \times \{ 2 \})$ kümesi içerir. İkisi de küçük $x \ne 0$ için $q(x, 1) = q(x, 2)$ noktalarını içerir. Aynı nedenle $q(1/n, 1)$, bir $n$'den itibaren böyle her kümenin içindedir.
:::

::: figure fig:spq-two-origins {fig=g1-spq-two-origins width=0.95}
(a) $0$ dışındaki her noktada yapıştırılmış iki doğru; noktalı çizgiler yapıştırılan noktaları birleştirir. (b) Bölüm uzayı, orijini ikilenmiş bir doğrudur. $1/n$ noktaları hem $0_1$'e hem $0_2$'ye yaklaşır.
:::

Demek ki $L$ her noktanın yakınında doğruya benzer, ama iki orijininin ayrık komşulukları yoktur ve içindeki bir dizinin iki limiti vardır. Bu, bir metrik uzayda olamaz. Bölüm 5, iki noktanın her zaman ayrık komşuluklarının olduğu uzaylara bir ad verir; iki orijinli doğru da böyle bir uzayın bir bölüm uzayının böyle olmak zorunda olmadığını gösterir.

::: check chk:spq-gluing
1. Taban noktaları $0$ ve $0$ olan $[0, 1] \vee [0, 1]$ kama toplamı $[-1, 1]$'e homeomorf mudur? Taban noktaları $1$ ve $0$ ise?
2. Ayrık topolojisiyle iki noktalı bir küme üzerindeki koniyi betimleyin.
3. İki orijinli doğruda $\{ 0_1 \}$'in kapalı olduğunu gösterin.
:::
