---
title: Sınırı olan manifoldlar
source: content/G4-manifolds/01-smooth-manifolds/07-smf-boundary.md
source_hash: "2256890a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kapalı disk bir manifold değildir: kenar çemberinin bir noktasının, $\mathbb{R}^2$'nin bir açık kümesine homeomorf olan bir komşuluğu yoktur. Bir kenar noktasının yakınında yarı düzlemin bir parçası gibi görünür. Bölüm 9'daki Stokes teoremi bu tür uzaylara ihtiyaç duyar, çünkü bir bölge üzerindeki integrali bölgenin kenarı üzerindeki bir integralle ilişkilendirir.

## Yarı uzay

::: definition def:smf-half-space (Kapalı üst yarı uzay)
$n \ge 1$ boyutlu **kapalı üst yarı uzay** (closed upper half-space), alt uzay topolojisiyle donatılmış şu kümedir:
$$ \mathbb{H}^n = \{ (x^1, \dots, x^n) \in \mathbb{R}^n : x^n \ge 0 \} , $$
Bu kümenin $\mathbb{R}^n$ içindeki içi $x^n > 0$ kümesidir. Sınırı ise $x^n = 0$ hiperdüzlemidir. Bu hiperdüzlemi $\partial \mathbb{H}^n$ ile yazar ve $\mathbb{R}^{n-1}$ ile özdeşleştiririz.
:::

::: lean def:smf-half-space
:::

$\mathbb{H}^n$'nin açık kümeleri, $O$ kümesi $\mathbb{R}^n$'de açık olmak üzere $O \cap \mathbb{H}^n$ biçimindeki kümelerdir. Böyle bir küme, $\{ \lVert \mathbf{x} \rVert < 1, x^n \ge 0 \}$ yarım diski gibi, $\partial \mathbb{H}^n$'nin noktalarını içerebilir. Bu küme üzerindeki bir dönüşüm için, tanım kümesine küçük bir yuvarın sığmadığı bu noktalarda pürüzsüzlüğün bir anlamı gerekir.

$A \subseteq \mathbb{R}^n$ kümesinden $\mathbb{R}^k$'ya giden bir $F$ dönüşümü, $A$'nın her noktasının $\mathbb{R}^n$'de bir açık komşuluğu $O$ ve $O \cap A$ üzerinde $F$ ile çakışan pürüzsüz bir $\tilde F \colon O \to \mathbb{R}^k$ dönüşümü varsa pürüzsüzdür. $\mathbb{R}^n$'nin bir açık kümesi $A$ için bu, olağan anlamdır. $\mathbb{H}^n$'nin bir açık kümesi üzerindeki bir dönüşüm için, $\tilde F$'nin $\partial \mathbb{H}^n$'nin bir noktasındaki kısmi türevleri, $F$'nin $\mathbb{H}^n$ içinden alınan fark bölümlerinin limitleridir. Dolayısıyla genişletmeye bağlı değildirler.

## Kenarlı haritalar

::: definition def:smf-manifold-with-boundary (Sınırı olan manifold)
Hausdorff, ikinci sayılabilir ve yerel olarak $\mathbb{H}^n$'ye benzeyen bir $M$ uzayına $n$ boyutlu topolojik **sınırı olan manifold** (manifold with boundary) denir. Yani $M$'nin her noktasının bir açık komşuluğu $U$ ve $U$'dan $\mathbb{H}^n$'nin bir açık kümesi üzerine bir homeomorfizma $\varphi$ vardır. Böyle bir $(U, \varphi)$ ikilisi $M$'nin bir haritasıdır. $M$'nin pürüzsüz atlası, $M$'yi örten ve geçiş dönüşümleri yukarıdaki anlamda pürüzsüz olan haritalardan oluşan bir ailedir. Sınırı olan pürüzsüz manifold, maksimal bir pürüzsüz atlası olan böyle bir uzaydır.
:::

::: lean def:smf-manifold-with-boundary
:::

Bir $n$-manifoldun her noktasının $\mathbb{R}^n$'nin bir açık yuvarı üzerine bir haritası vardır ve bir öteleme yuvarı $\mathbb{H}^n$'nin $x^n > 0$ açık kümesine taşır. Böylece her manifold, sınırı olan bir manifolddur. @sec:smf-atlases içindeki sonuçlar aynı ispatlarla geçerlidir: her pürüzsüz atlas tek bir maksimal atlasın içinde yer alır.

::: definition def:smf-boundary (Sınır ve iç)
$M$ sınırı olan bir manifold olsun. Bir $p \in M$ noktası, $p$'deki bir harita onu $\mathbb{H}^n$'nin içine, yani $x^n > 0$ kümesine gönderiyorsa bir iç noktadır; bir harita onu $\partial \mathbb{H}^n$'ye gönderiyorsa bir sınır noktasıdır. $M$'nin sınır noktalarının $\partial M$ kümesine **manifoldun sınırı** (boundary of a manifold), iç noktalarının $\operatorname{Int} M$ kümesine **manifoldun içi** (interior of a manifold) denir.
:::

::: lean def:smf-boundary
:::

Bu sözcükler, topolojide bir alt kümenin sınırından ve içinden farklıdır; onlar alt kümenin çevresindeki bir uzaya bağlıdır. Açık disk, $\mathbb{R}^2$'nin bir alt kümesi olarak, topolojik sınırı çember olan bir kümedir. Bir manifold olarak sınırı boştur, çünkü birim dönüşüm $\mathbb{R}^2$'ye giden bir haritadır. Kapalı disk $\bar D$ için iki anlam aynı çemberi verir ama bunun nedeni ispat gerektirir: @ex:smf-closed-ball.

Bir nokta hem iç nokta hem sınır noktası olabilir mi? O zaman bir harita onu $x^n > 0$ içine, ikinci bir harita $\partial \mathbb{H}^n$ içine gönderirdi. Geçiş dönüşümü, $\mathbb{R}^n$'nin bir açık kümesinden, $\partial \mathbb{H}^n$'nin bir noktasının $\mathbb{H}^n$ içindeki bir komşuluğu üzerine bir homeomorfizma olurdu. Bu mümkün değildir. Pürüzsüz manifoldlar için Bölüm 2 bunu ters fonksiyon teoremiyle, topolojik manifoldlar için G5 boyutun değişmezliğinin araçlarıyla ispatlar. Şimdi bunu kullanıyoruz.

::: theorem thm:smf-boundary-manifold (Sınır bir manifolddur) {lean="none: Mathlib has the interior and the boundary of a manifold, but not the smooth structure of the boundary"}
$n \ge 2$ olmak üzere $M$, $n$ boyutlu, sınırı olan pürüzsüz bir manifold olsun. O zaman $M = \operatorname{Int} M \cup \partial M$ ve bu birleşim ayrıktır. $\operatorname{Int} M$, $M$'de açıktır ve pürüzsüz bir $n$-manifolddur. $\partial M$, $M$'de kapalıdır ve $M$'nin $(U, \varphi)$ haritaları için
$$ \big( U \cap \partial M, \ \varphi|_{U \cap \partial M} \big) $$
haritalarıyla, $\varphi(U \cap \partial M) \subseteq \partial \mathbb{H}^n = \mathbb{R}^{n-1}$ okunarak, sınırı olmayan ve $n - 1$ boyutlu pürüzsüz bir manifolddur.
:::

::: proof
Her nokta bir haritada yer alır ve bu harita onu $x^n > 0$ ya da $x^n = 0$ içine gönderir. Yani her nokta iç ya da sınır noktasıdır ve teoremden önceki not gereğince ikisi birden olamaz. Aynı nedenle bir $(U, \varphi)$ haritası, $U$'nun sınır noktalarını $\partial \mathbb{H}^n$'ye, iç noktalarını $x^n > 0$ içine gönderir: yani $U \cap \partial M = \varphi^{-1}(\partial \mathbb{H}^n)$. $\operatorname{Int} M \cap U = \varphi^{-1}(\{ x^n > 0 \})$ kümesi $U$'da açıktır. Böylece $\operatorname{Int} M$, $M$'de açık, $\partial M$ kapalıdır. $\operatorname{Int} M$'ye kısıtlanan haritalar $\mathbb{R}^n$'nin açık kümeleri üzerine gider, dolayısıyla $\operatorname{Int} M$ pürüzsüz bir manifolddur.

$\varphi$'nin $U \cap \partial M$'ye kısıtlaması, $\mathbb{R}^{n-1}$'de açık olan $\varphi(U) \cap \partial \mathbb{H}^n$ üzerine bir homeomorfizmadır. Bu haritalar $\partial M$'yi örter ve $\partial M$, $M$'nin bir alt uzayı olarak Hausdorff ve ikinci sayılabilirdir. İki kısıtlanmış haritanın geçiş dönüşümü, $M$'nin bir geçiş dönüşümünün $\mathbb{R}^{n-1}$'nin bir açık kümesine kısıtlamasıdır. Bu dönüşüm pürüzsüzdür, dolayısıyla pürüzsüz yerel genişletmeleri vardır ve bunların $\mathbb{R}^{n-1}$'ye kısıtlamaları pürüzsüzdür.
:::

$n = 1$ için aynı ispat, $\partial M$'nin ayrık bir noktalar kümesi, yani $0$ boyutlu bir manifold olduğunu gösterir. $[0, 1]$ kapalı aralığının sınırı $\{ 0, 1 \}$'dir.

## Örnekler

::: example ex:smf-closed-ball (Kapalı yuvar)
$\bar B^n$, $\mathbb{R}^n$'nin kapalı birim yuvarı olsun. Açık yuvarda birim haritayı kullanırız. Kürenin yakınında yarıçapı son koordinat olarak kullanırız. $(W, \psi)$, $S^{n-1}$ küresinin bir haritası, örneğin bir stereografik harita olsun. $\bar B^n$'nin $\mathbf{x} \ne \mathbf{0}$ ve $\mathbf{x}/\lVert \mathbf{x} \rVert \in W$ olan noktalarının kümesinde şu dönüşümü tanımlayın:
$$ \varphi(\mathbf{x}) = \big( \psi(\mathbf{x}/\lVert \mathbf{x} \rVert), \ 1 - \lVert \mathbf{x} \rVert \big) \in \mathbb{R}^{n-1} \times [0, 1) \subseteq \mathbb{H}^n . $$
Tersi $(\mathbf{u}, t) \mapsto (1 - t)\psi^{-1}(\mathbf{u})$ dönüşümüdür. İki dönüşüm de $\mathbb{R}^n \setminus \{ \mathbf{0} \}$ ve $\mathbb{R}^n$'nin açık kümeleri üzerindeki pürüzsüz dönüşümlerin bileşkeleri olarak pürüzsüzdür. Dolayısıyla bu haritalar ve birim harita pürüzsüz bir atlas oluşturur ve haritalar birim küreyi $t = 0$'a gönderdiği için $\partial \bar B^n = S^{n-1}$'dir.
:::

@fig:smf-boundary, kapalı disk $\bar B^2$'nin bir kenar noktasındaki bir haritasını ve dolu simidin bir haritasını gösteriyor.

::: figure fig:smf-boundary {fig=g4-smf-boundary width=1.0}
Sınırı olan manifoldların haritaları. Kapalı diskin kenarındaki gölgeli bir parça, $\mathbb{H}^2$ yarı düzleminin bir yarım diskine gider ve kenar $x^2 = 0$ doğrusu üzerine düşer. Dolu simidin yüzeyindeki bir yama, yarı uzayın $\partial \mathbb{H}^3$ tabanı üzerinde duran bir kutuya gider.
:::

İşte ayrıntıları alıştırmalara bırakılan başka örnekler.

1. Kapalı üst yarım küre $\{ \mathbf{x} \in S^2 : z \ge 0 \}$. Ekvatorun $x > 0$ olan bir noktasının yakınında $(x, y, z) \mapsto (y, z)$ dönüşümü $\mathbb{H}^2$'ye giden bir haritadır. Sınırı ekvatordur.
2. Sınırı olmayan bir $M$ manifoldu ile bir aralığın çarpımı $M \times [0, 1]$. Haritaları, $M$'nin haritalarının $[0, 1]$'in haritalarıyla çarpımlarıdır. Sınırı $M \times \{ 0 \} \cup M \times \{ 1 \}$'dir.
3. Dolu simit $S^1 \times \bar B^2$. Sınırı $S^1 \times S^1$ simididir.

::: pitfall
$[0, 1]^2$ kapalı karesi, kapalı diske homeomorf olduğu için sınırı olan topolojik bir manifolddur. Ama $\mathbb{R}^2$ içinde doğal biçimde sınırı olan pürüzsüz bir manifold değildir. Bir köşede çeyrek düzlem $\{ x \ge 0, y \ge 0 \}$ gibi görünür ve $\mathbb{R}^2$'de $0$'ın bir komşuluğunun hiçbir difeomorfizması bir çeyrek düzlemi bir yarı düzlem üzerine göndermez. Böyle bir difeomorfizmanın $0$'daki diferansiyeli çeyrek düzlemi bir yarı düzlem üzerine gönderirdi. Oysa tersinir bir doğrusal dönüşüm çeyrek düzlemi açısı $\pi$'den küçük bir açısal bölge üzerine götürür. $[0, 1] \times [0, 1]$ gibi sınırı olan iki manifoldun çarpımı da aynı biçimde köşelere sahiptir. Bazı kitaplar ve Mathlib, haritaları $\{ x^1 \ge 0, \dots, x^k \ge 0 \}$ kümelerine giden köşeli manifoldları kullanır. G4 bunları geliştirmez. Bölüm 9, Stokes teoreminin köşelere izin veren biçimini verir ve böylece teorem bir küp için de geçerli olur.
:::

::: check chk:smf-boundary
1. $[0, 1)$ yarı açık aralığı sınırı olan bir manifold mudur? Sınırı nedir?
2. $\mathbb{R}^2$ içindeki $\{ 1 \le \lVert \mathbf{x} \rVert \le 2 \}$ kapalı dairesel halkasının sınırı nedir?
3. $\bar B^3$ kapalı yuvarının hangi noktaları manifoldun iç noktalarıdır, hangileri sınır noktalarıdır?
:::
