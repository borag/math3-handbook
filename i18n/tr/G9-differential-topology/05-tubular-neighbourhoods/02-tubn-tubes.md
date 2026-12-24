---
title: Tüpler
source: content/G9-differential-topology/05-tubular-neighbourhoods/02-tubn-tubes.md
source_hash: "e73dbc72"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $M$ sınırı olmayan bir manifold, $S \subseteq M$ ise koboyutu $k$ olan, sınırı olmayan ve kapalı alt küme olan bir altmanifolddur. İkisinin de kompakt olması gerekmez. @thm:msrd-whitney gereğince $M$'yi bir $\mathbb{R}^K$ uzayının kapalı alt kümesi olarak alırız. O zaman $\nu_S$, liflerinde $\mathbb{R}^K$'nin $|v|$ uzunluğu bulunan @eq:trnv-normal normal demetidir ve $z \in S$ noktasını $(z, \mathbf{0})$ ile özdeşleştiririz.

$S$'nin $M$ içindeki bir *tüpü*, bütün $\nu_S$ demetinden $M$'nin bir açık alt kümesi üzerine giden ve her $z \in S$ için $e(z, \mathbf{0}) = z$ olan bir $e$ difeomorfizmasıdır. Bunun görüntüsü, $S$ için bir [[tubular-neighbourhood|tüp komşuluk]]tur. $c > 0$ için $c$ yarıçaplı *kapalı tüp*, $\overline{D}_c\nu_S = \{ (z, v) \in \nu_S : |v| \leq c \}$ kümesinin görüntüsüdür. @fig:tubn-tube bir yüzeydeki bir eğrinin bir tüpünü gösteriyor.

::: figure fig:tubn-tube {fig=g9-tubn-tube width=0.95}
Bir yüzeydeki bir eğrinin bir tüpü. (a) Bir $S$ eğrisi üzerindeki $\nu_S$ demeti ve lifleri. (b) $M$ yüzeyi ve liflerin görüntüleri, yani $1$ boyutlu normal diskler. Bunlar ayrıktır ve her biri $S$ ile bir noktada kesişir.
:::

## Teorem

@lem:trnv-compact-tube, kompakt bir $S$ için böyle bir komşuluğu, bir $c$ sabitinden daha kısa vektörlerin görüntüsü olarak verir. Sıradaki teoremde kompaktlık yoktur ve teorem bütün demeti kullanır. Sabit bir yarıçap genel olarak mümkün değildir: @fig:trnv-retraction içindeki eğrinin sonsuzda birbirine yaklaşan iki parçası vardır.

::: theorem thm:tubn-tubular (Tüp komşuluklar) {lean="none: Mathlib has no tubular neighbourhoods"}
$S$, $M$'nin kapalı alt küme olan bir altmanifoldu olsun, ikisinin de sınırı olmasın ve $W \subseteq M$, $S \subseteq W$ olan bir açık küme olsun. $S$'nin $e(\nu_S) \subseteq W$ koşulunu ve şu özellikleri sağlayan bir $e \colon \nu_S \to M$ tüpü vardır.

1. $(z, v) \in \nu_S$ için $t \mapsto e(z, tv)$ eğrisinin $t = 0$'daki türevi $v$'dir.
2. Her $c > 0$ için $e(\overline{D}_c\nu_S)$ kapalı tüpü $M$'nin kapalı bir alt kümesidir.
:::

::: proof
*Adım 1: sıfır kesitinin yakınında bir dönüşüm.* $\rho \colon U \to M$, $M \subseteq \mathbb{R}^K$ için @lem:trnv-retraction ile verilen retraksiyon olsun. $P = \{ (z, v) \in \nu_S : z + v \in U \}$ kümesi açıktır ve sıfır kesitini içerir. $P$ üzerinde $E(z, v) = \rho(z + v)$ olsun. @lem:trnv-compact-tube ispatındaki gibi, $(z, \mathbf{0})$ noktasında $dE$, $T_zS$ üzerinde ve normal vektörler üzerinde özdeşliktir, bu yüzden bir izomorfizmadır.

*Adım 2: her nokta için bir yarıçap.* $z \in S$ ve $c > 0$ için $V_c(z)$, $|z' - z| < c$ ve $|v'| < c$ olan $(z', v') \in \nu_S$ ikililerinin kümesi olsun. Küçük $c$ için bu küme $P$'nin içindedir ve $E$ onu bir açık küme üzerine difeomorfik olarak götürür. $R(z)$, böyle bütün $c \leq 1$ sayılarının supremumu olsun. @lem:trnv-retraction ispatındaki gibi, $E$, $V_{R(z)}(z)$ üzerinde de bir difeomorfizmadır ve $|R(z) - R(z')| \leq |z - z'|$ olur. Demek ki $R$ süreklidir.

*Adım 3: sıfır kesitinin yakınında birebirlik.* $D$, $|v| < R(z)$, $E(z, v) \in W$ ve $|E(z, v) - z| < R(z)/2$ olan $(z, v) \in \nu_S$ ikililerinin kümesi olsun. $D$ kümesi açıktır ve sıfır kesitini içerir. Her iki ikili de $D$'de olmak üzere $E(z, v) = E(z', v')$ ve $R(z') \leq R(z)$ olsun. O zaman $|z - z'| \leq |z - E(z, v)| + |E(z', v') - z'| < R(z)$ ve $|v'| < R(z') \leq R(z)$ olur. Demek ki her iki ikili de $E$'nin birebir olduğu $V_{R(z)}(z)$ kümesindedir ve bu ikililer eşittir. Dolayısıyla $E$, $D$'yi $W$'nin bir açık alt kümesi üzerine difeomorfik olarak götürür.

*Adım 4: bütün demet.* Her $z_0 \in S$ noktasının $S$ içinde bir komşuluğu ve bir $c > 0$ sayısı vardır öyle ki bu komşuluktaki $z$ ve $|v| \leq c$ için $(z, v) \in D$ olur. Bu yüzden @lem:trnv-small-function, $|v| < \varepsilon(z)$ olduğunda $(z, v) \in D$ olacak şekilde pürüzsüz bir $\varepsilon \colon S \to (0, \infty)$ verir. Şu dönüşüm,
$$ \lambda(z, v) = \Bigl( z, \ \frac{v}{\sqrt{1 + |v|^2 / \varepsilon(z)^2}} \Bigr) $$ {#eq:tubn-shrink}
$\nu_S$'yi $|v| < \varepsilon(z)$ olan vektörlerin kümesi üzerine difeomorfik olarak götürür. Tersi $(z, w) \mapsto (z, w / \sqrt{1 - |w|^2/\varepsilon(z)^2})$ dönüşümüdür. $t \mapsto \lambda(z, tv)$ eğrisinin $0$'daki türevi $v$'dir. Demek ki $e = E \circ \lambda$, özellik 1'i sağlayan bir tüptür, çünkü $dE$, $(z, \mathbf{0})$ noktasındaki normal vektörler üzerinde özdeşliktir.

*Özellik 2.* $|v_j| \leq c$ olmak üzere $e(z_j, v_j) \to p \in M$ olsun. $D$'nin tanımı gereğince $|e(z_j, v_j) - z_j| < 1$ olur, bu yüzden $z_j$ noktaları $S$'nin sınırlı bir parçasında kalır. $S$, $\mathbb{R}^K$ içinde kapalı olduğundan $(z_j, v_j)$ dizisinin bir alt dizisi bir $(z, v) \in \overline{D}_c\nu_S$ noktasına yakınsar ve $p = e(z, v)$ olur.
:::

Adım 1-4, $S$'nin kapalı olduğunu kullanmaz. Demek ki her gömülü altmanifoldun bir tüpü vardır. Özellik 2 için bu varsayım gerekir.

$k = 0$ ise $S$, $M$'nin bileşenlerinin bir birleşimidir ve $\nu_S = S$ olur. $\dim S = 0$ ise $S$, yalıtılmış noktalardan oluşan kapalı bir kümedir ve tüp, bu noktaların çevresinde $\mathbb{R}^n$'nin ayrık kopyalarından oluşur.

## Seviye kümeleri

$S$ ne zaman bir seviye kümesidir? Buna normal demet karar verir.

::: proposition prop:tubn-framed (Seviye kümelerinin normal demeti aşikârdır) {lean="none: Mathlib has no normal bundle of a submanifold"}
$M$ sınırı olmayan bir manifold, $S \subseteq M$ de koboyutu $k \geq 1$ olan, sınırı olmayan kompakt bir altmanifold olsun. Aşağıdaki önermeler denktir.

1. $\nu_S$ normal demeti aşikârdır.
2. Bir $W \supseteq S$ açık kümesi ve $W$ üzerinde $k$ tane pürüzsüz $g_1, \dots, g_k$ fonksiyonu vardır öyle ki bunların ortak sıfırları $S$'nin noktalarıdır ve diferansiyelleri $S$'nin her noktasında doğrusal bağımsızdır.
3. Pürüzsüz bir $f \colon M \to S^k$ dönüşümü ve onun bir $c$ regüler değeri vardır öyle ki $S = f^{-1}(c)$ olur.
:::

::: proof
*3, 2'yi verir.* $S^k$'nin $c$ çevresinde, $c$'yi $\mathbf{0}$'a gönderen bir haritasını alın ve onu $f$ ile bileştirin.

*2, 1'i verir.* $g = (g_1, \dots, g_k)$ olsun. $z \in S$ için $dg_z \colon T_zM \to \mathbb{R}^k$ dönüşümü örtendir ve @thm:sie-regular-level-set gereğince çekirdeği $T_zS$'dir. Demek ki $dg_z$, normal uzayı $\mathbb{R}^k$ üzerine izomorf olarak götürür. @lem:vbd-fibrewise-iso gereğince $(z, v) \mapsto (z, dg_z(v))$, $\nu_S$'den $S \times \mathbb{R}^k$'ye bir izomorfizmadır.

*1, 3'ü verir.* $e$, $S$'nin bir tüpü ve $\tau \colon \nu_S \to S \times \mathbb{R}^k$ bir demet izomorfizması olsun. $W = e(\nu_S)$ olsun ve $g \colon W \to \mathbb{R}^k$, önce $e^{-1}$, ardından $\tau$ ve $\mathbb{R}^k$'ye izdüşüm uygulanarak elde edilen dönüşüm olsun. Bu, $g^{-1}(\mathbf{0}) = S$ olan bir batırmadır. $C = \{ p \in W : |g(p)| \leq 1 \}$ kümesi, $S \times \{ |\mathbf{x}| \leq 1 \}$ kümesinin sürekli bir dönüşüm altındaki görüntüsüdür, bu yüzden kompakttır ve $M$ içinde kapalıdır.

Şimdi $\mathbb{R}^k$'yi küreye öyle saralım ki $|\mathbf{x}| \geq 1$ olan bütün noktalar $N$ kuzey kutbuna gitsin. $\sigma \colon S^k \setminus \{N\} \to \mathbb{R}^k$ stereografik harita olsun ve $h$, @lem:pou-step ile verilen, $t \leq 0$ için $0$ ve $t \geq 1$ için $1$ olan basamak fonksiyonu olsun. Şöyle tanımlayalım:
$$ q(\mathbf{x}) = \sigma^{-1}\Bigl( \frac{\mathbf{x}}{h(2 - 2|\mathbf{x}|^2)} \Bigr) \text{ eğer } |\mathbf{x}| < 1 , \qquad q(\mathbf{x}) = N \text{ eğer } |\mathbf{x}| \geq 1 . $$ {#eq:tubn-collapse}
$N$ çevresindeki $\mathbf{y} \mapsto \mathbf{y}/|\mathbf{y}|^2$ haritasında bu dönüşüm, bütün $\mathbf{x} \neq \mathbf{0}$ için $\mathbf{x} \mapsto h(2 - 2|\mathbf{x}|^2) \, \mathbf{x} / |\mathbf{x}|^2$ olur. Demek ki $q$, $|\mathbf{x}| = 1$ olan noktalarda da pürüzsüzdür. $|\mathbf{x}|^2 \leq \tfrac12$ için $q$, $\sigma^{-1}$'dir ve $c = \sigma^{-1}(\mathbf{0})$ noktasına giden biricik nokta $\mathbf{0}$'dır. $W$ üzerinde $f = q \circ g$, $M \setminus C$ üzerinde $f = N$ olsun. İki kural $W \setminus C$ üzerinde aynı değeri verir, her iki küme de açıktır ve bu kümeler $M$'yi örter. Demek ki $f$ pürüzsüzdür. $S$ yakınında $f$, $\sigma^{-1} \circ g$ batırmasıdır, bu yüzden $c$ bir regüler değerdir ve $f^{-1}(c) = S$ olur.
:::

Boş küme bu üç özelliğin hepsini taşır: sabit bir $f$ dönüşümünün, ters görüntüsü boş olan regüler değerleri vardır.

Madde 2'deki fonksiyonlar yalnızca $S$ yakınında tanımlıdır ve bu gereklidir. Bir $p \in S^2$ noktası, $S^2 \to S^2$ özdeşlik dönüşümünün bir seviye kümesidir. Bu nokta, hiçbir pürüzsüz $f \colon S^2 \to \mathbb{R}^2$ dönüşümünün regüler seviye kümesi değildir. $f^{-1}(c)$ kümesinin noktalarının sayısı, mod $2$, bütün $c$ regüler değerleri için aynıdır (@thm:pou-mod2-degree). Bu sayı, $f(S^2)$ kompakt kümesinin dışındaki bir değer için $0$, bir noktalı bir seviye kümesi için $1$'dir.

::: example ex:tubn-cp2-line (Karmaşık projektif düzlemde bir doğru)
$L \cong S^2$, $\mathbb{C}P^2$ içinde bir karmaşık doğru olsun. @ex:oint-projective-plane gereğince $L \cdot L = 1$ olur. $\nu_L$ demetinin küçük bir kopyası $L$'nin bir komşuluğudur, bu yüzden $\nu_L$'nin Euler sayısı, yönlendirmelere bağlı bir işaret farkıyla $1$'dir. Aşikâr bir demetin sıfırı olmayan bir kesiti vardır ve Euler sayısı $0$'dır. Demek ki $\nu_L$ aşikâr değildir. @prop:tubn-framed gereğince bu doğru, hiçbir $\mathbb{C}P^2 \to S^2$ dönüşümünün regüler seviye kümesi değildir ve $L$ yakınında tanımlı ve türevleri bağımsız olan herhangi iki pürüzsüz fonksiyonun ortak sıfırlarının kümesi $L$ olamaz.

$S^2 \times S^2$ içinde $S^2 \times \{b\}$ küresi, $b$'nin ikinci izdüşüm altındaki ters görüntüsüdür. Demek ki normal demeti aşikârdır. $L$ ve $S^2 \times \{b\}$ küreleri difeomorftur ama komşulukları birbirine benzemez: $L$'nin $L$ yakınındaki iki kopyası kesişir, $S^2 \times \{b\}$ küresinin iki kopyası ise kesişmek zorunda değildir.
:::

::: check chk:tubn-tubes
1. @thm:tubn-tubular ispatı $|E(z, v) - z| < R(z)/2$ koşulunu nerede kullanır? $|v|$ için bir sınır neden yetmez?
2. $S = \{ (x, 0) : 0 < x < 1 \} \subset \mathbb{R}^2$ olsun. Bu küme kapalı değildir. $S$'nin, kapalı tüpleri $\mathbb{R}^2$ içinde kapalı olmayan bir tüpünü bulun.
3. Hangi $f \colon S^1 \times S^1 \to S^1$ dönüşümü için $S^1 \times \{1\}$ çemberi bir regüler seviye kümesidir?
4. Bir Möbius şeridinin ortasındaki çember, şerit üzerinde tanımlı ve türevi çember boyunca sıfır olmayan pürüzsüz bir fonksiyonun sıfır kümesi midir?
:::
