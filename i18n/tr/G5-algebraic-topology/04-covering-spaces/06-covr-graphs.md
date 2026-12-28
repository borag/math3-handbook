---
title: "Çizgelerin örtüleri"
source: content/G5-algebraic-topology/04-covering-spaces/06-covr-graphs.md
source_hash: "2afb9e12"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A3, serbest bir grubun her alt grubu için bir Schreier çizgesi çizdi ve bunun bir çember buketinin örtü uzayı olduğunu söyledi. Bu kısım o iddiayı ispatlar. Sonra sınıflandırma; Nielsen-Schreier teoremini, bir üyelik testini, alt grupların bir sayımını ve örgü gruplarını verir.

## Schreier çizgeleri örtü uzaylarıdır

$S = \{ a_1, \dots, a_k \}$ olsun ve $X_k = \bigvee_S S^1$, @def:svk-bouquet içindeki, köşesi $x_0$ olan $k$ çemberlik buket olsun. $\pi_1(X_k, x_0)$'ı $F_k = F(S)$ serbest grubuyla özdeşleştiriyoruz. $a_i$ harfi, $a_i$ çemberinin çevresinde bir kez dolanan ilmeğin sınıfıdır ve bir $w$ kelimesi, @sec:svk-cells kısmındaki $\varphi_w$ ilmeğinin sınıfıdır. $k = 2$ için harfleri $a$ ve $b$ ile yazarız ve $X_2$ sekiz şeklidir.

$H$, $F_k$'nin bir alt grubu olsun. $\Sigma_H$ Schreier çizgesinin, @sec:pres-nielsen-schreier kısmındaki gibi, her $H g$ sağ yan kümesi için bir köşesi ve $H g$'den $H g a_i$'ye giden $a_i$ etiketli bir oku vardır. Onu bir topolojik çizge olarak görüyoruz (@def:svk-graph) ve $p \colon \Sigma_H \to X_k$ dönüşümü her köşeyi $x_0$'a göndersin, $a_i$ etiketli her oku da kendi yönünde $a_i$ çemberinin çevresinde bir kez dolandırsın.

::: proposition prop:covr-schreier (Örtü uzayları olarak Schreier çizgeleri) {lean="none: Mathlib has no Schreier graph"}
$p \colon \Sigma_H \to X_k$ dönüşümü bir örtü dönüşümüdür, $\Sigma_H$ bağlantılıdır ve
$$ p_* \pi_1(\Sigma_H, H) = H . $$ {#eq:covr-schreier-subgroup}
$X_k$'nin yol bağlantılı her örtü uzayı bir $\Sigma_H$ Schreier çizgesine izomorftur ve yaprak sayısı $H$'nin indeksidir.
:::

::: proof
$p$ dönüşümü süreklidir, çünkü her kapalı ayrıt üzerinde süreklidir. $U$, $x_0$'ın açık yıldızı, yani çemberler boyunca $x_0$'a uzaklığı $\frac12$'den küçük olan noktaların kümesi olsun. A3'ün belirttiği gibi, $\Sigma_H$'nin her köşesinde her etiketten tek bir ok başlar ve tek bir ok biter, çünkü $a_i$ ile sağdan çarpma yan kümelerin birebir örten bir dönüşümüdür. Demek ki $p$, her köşenin açık yıldızını homeomorfizmayla $U$ üzerine gönderir. $p^{-1}(U)$ ters görüntüsü bu açık yıldızların ayrık birleşimidir. $a_i$ çemberinin içindeki bir nokta için, çemberin $x_0$'ı içermeyen bir açık yayı düzgün örtülür; yapraklar, $a_i$ etiketli her okun içindeki birer açık yaydır. Demek ki $p$ bir örtü dönüşümüdür.

$\varphi_w$ ilmeğinin $H$ köşesinden başlayan yükseltmesi, $w$'nin harflerinin adlandırdığı oklardan geçer: $a_i$ için ileri, $a_i^{-1}$ için geri. Bu, $w$'nin A3'teki $H$'den başlayan yürüyüşüdür ve $H w$ köşesinde biter. Demek ki çizge bağlantılıdır ve yükseltme ancak ve ancak $H w = H$ ise, yani $w \in H$ ise bir ilmektir. @prop:covr-injective gereğince bu, @eq:covr-schreier-subgroup eşitliğini ispatlar. Buket bir çizge olduğundan yol bağlantılı, yerel yol bağlantılı ve yarı yerel basit bağlantılıdır. Demek ki @prop:covr-isomorphic gereğince, alt grubu $H$ olan yol bağlantılı bir örtü uzayı $\Sigma_H$'ye izomorftur ve @prop:covr-sheets gereğince yaprak sayısı $H$'nin indeksidir.
:::

$n$ yapraklı bir örtü çizgesinin köşelerini, $1$ taban noktası olmak üzere $1, \dots, n$ ile numaralayın. Her $a_i$ etiketi için $a_i$ etiketli oklar, her okun başlangıcını bitişine gönderen bir $\sigma_i$ permütasyonu tanımlar. Tersine, yukarıdaki ispat gereğince $k$ permütasyon bir örtü çizgesi tanımlar. Çizge ancak ve ancak $\sigma_1, \dots, \sigma_k$ geçişli bir grup üretiyorsa bağlantılıdır ve yeni bir numaralama bütün $\sigma_i$'leri tek bir permütasyonla eşler.

::: corollary cor:covr-permutations (Bir buketin sonlu örtüleri) {lean="none: the proof needs the classification of covering spaces, which Mathlib does not have"}
$\{ 1, \dots, n \}$ kümesinin, geçişli bir grup üreten permütasyonlarından oluşan $(\sigma_1, \dots, \sigma_k)$ $k$-lilerini ele alın. Bütün $\sigma_i$'lerin tek bir permütasyonla eşlenmesi farkıyla bunlar, $X_k$'nin izomorfizma farkıyla bağlantılı $n$ yapraklı örtü uzaylarına karşılık gelir. $F_k$ içindeki $n$ indeksli alt gruplar ise, $1$'i sabit bırakan permütasyonlarla eşleme farkıyla aynı $k$-lilere karşılık gelir. Bir örtü uzayı, ancak ve ancak bütün $\sigma_i$'lerle değişmeli olan permütasyonlar geçişli etki ediyorsa normaldir.
:::

Son cümle doğrudur, çünkü bir örtü çizgesinin güverte dönüşümleri, köşelerin her $\sigma_i$ ile değişmeli olan ve ok ok genişletilen permütasyonlarıdır.

::: example ex:covr-figure-eight-covers (Sekiz şeklinin örtüleri)
Sekiz şeklinin $2$ yapraklı bağlantılı bir örtü uzayı, $\{ 1, 2 \}$ kümesinin, ikisi birden birim olmayan permütasyonlarından oluşan bir $(\sigma, \tau)$ çiftidir. Bunlardan üç tane vardır: $\sigma = (1\ 2)$ ve $\tau = 1$, ya da $\sigma = 1$ ve $\tau = (1\ 2)$, ya da $\sigma = \tau = (1\ 2)$. Bunlar $2$ indeksli $\langle a^2, b, a b a^{-1} \rangle$, $\langle a, b^2, b a b^{-1} \rangle$ ve $\langle a^2, a b, b^2 \rangle$ alt gruplarını verir. Bu alt gruplar, sırasıyla $a$ harflerini, $b$ harflerini ya da bütün harfleri $2$ modülünde sayan $F_2 \to \mathbb{Z}/2$ dönüşümlerinin çekirdekleridir. Üç örtü uzayının üçü de normaldir.

A3'teki $\sigma = (1\ 2)$, $\tau = (2\ 3)$ çifti, @fig:pres-schreier-graph içindeki $3$ yapraklı örtü uzayını verir. Alt grubu $1$'in sabitleyenidir ve $a^2$, $b$, $a b^2 a^{-1}$ ve $a b a b^{-1} a^{-1}$ üzerinde serbesttir. Hem $(1\ 2)$ hem $(2\ 3)$ ile değişmeli olan tek permütasyon birimdir, çünkü bunlar merkezi aşikâr olan $S_3$'ü üretir. Demek ki güverte grubu aşikârdır ve bu örtü uzayı normal değildir. İzomorfizma farkıyla bağlantılı ve $3$ yapraklı yedi örtü uzayı vardır (@exr:covr-seven-covers). @fig:covr-figure-eight-covers, bu örnekteki on örtü uzayından altısını çizer.
:::

::: figure fig:covr-figure-eight-covers {fig=g5-covr-figure-eight-covers width=1.0}
Sekiz şeklinin bağlantılı örtü uzayları; $a$ etiketli oklar düz, $b$ etiketli oklar kesikli çizilmiştir. Üst sıra: $((1\ 2), 1)$, $(1, (1\ 2))$ ve $((1\ 2), (1\ 2))$ çiftleri için üç tane $2$ yapraklı örtü uzayı. Alt sıra: $3$ yapraklı yedi örtü uzayından, $((1\ 2), (2\ 3))$, $((1\ 2\ 3), 1)$ ve $((1\ 2\ 3), (1\ 2))$ çiftleri için olan üçü. $1$ köşesinin içi doludur.
:::

## Nielsen-Schreier teoremi

::: corollary cor:covr-nielsen-schreier (Serbest grupların alt grupları)
Bir $F(S)$ serbest grubunun her $H$ alt grubu serbesttir. $S$'nin $k$ elemanı varsa ve $H$'nin indeksi $n$ ise $H$, $n (k - 1) + 1$ rankında serbesttir.
:::

::: proof
$X = \bigvee_S S^1$ olsun, böylece $\pi_1(X, x_0) = F(S)$ olur. Buket bir çizgedir, bu yüzden yol bağlantılı, yerel yol bağlantılı ve yarı yerel basit bağlantılıdır. @thm:covr-classification gereğince $p_* \pi_1(X_H, \tilde{x}_H) = H$ olan yol bağlantılı bir $p \colon (X_H, \tilde{x}_H) \to (X, x_0)$ örtü uzayı vardır. @prop:covr-schreier önermesinin ispatı her $S$ kümesi için geçerlidir, bu yüzden $X_H$, $H$'nin Schreier çizgesi, yani bağlantılı bir çizgedir. @thm:svk-graph-free gereğince grubu serbesttir ve $p_*$ bu grubu izomorfizmayla $H$ üzerine gönderir (@prop:covr-injective). $|S| = k$ ve indeks $n$ ise $X_H$'nin $n$ köşesi ve $n k$ ayrıtı vardır, çünkü her köşede her etiketten bir ok başlar. @cor:svk-graph-rank gereğince grubu $n k - n + 1 = n (k - 1) + 1$ rankında serbesttir.
:::

::: lean cor:covr-nielsen-schreier
:::

Bu, A3'teki @thm:pres-nielsen-schreier teoremidir ve artık sonsuz indeksli alt gruplar için de geçerlidir. Örneğin $F_2$'nin komütatör alt grubunun örtü uzayı, düzlemdeki tam sayı ızgarasıdır. Ayrıtlarından sonsuz tanesi bir maksimal ağacın dışındadır, bu yüzden bu alt grup sonsuz rankta serbesttir.

## Katlama

$H = \langle w_1, \dots, w_m \rangle$, $F_k$'nin sonlu sayıda indirgenmiş kelimeyle verilen bir alt grubu olsun. Bir $w$ kelimesi $H$'de midir ve $H$'nin indeksi sonlu mudur? Stallings iki soruyu da sonlu bir çizgeyle cevapladı [@stallings1983]. Etiketli çizge, okları $S$'nin harflerini taşıyan bir çizgedir. Aynı etiketli iki ok aynı köşede başlamıyorsa ve aynı etiketli iki ok aynı köşede bitmiyorsa çizge katlanmıştır. Katlanmış bir çizgede bir kelime ve bir köşe en çok bir yürüyüş belirler ve gereken ok eksik olduğunda yürüyüş durabilir.

::: algorithm alg:covr-fold (Stallings katlaması)
Girdi: $S^{\pm 1}$ ile yazılmış $w_1, \dots, w_m$ indirgenmiş kelimeleri. Çıktı: taban köşesi $v_0$ olan katlanmış bir $\Gamma_H$ etiketli çizgesi.

1. Taç yaprağı çizgesiyle başlayın: bir $v_0$ taban köşesi ve her $w_j$ için, $v_0$'dan başlayan, $w_j$'yi okuyan, uzunluğu $|w_j|$ olan ve iç köşeleri yeni olan kapalı bir yürüyüş.
2. Aynı etiketli iki ok aynı köşede başladığı ya da aynı köşede bittiği sürece, bu okları tek bir ok olacak biçimde yapıştırın ve öteki uçlarını tek bir köşe olacak biçimde yapıştırın.
3. Çizgeyi ve $v_0$'ı döndürün.
:::

Her adım okların sayısını bir azaltır, bu yüzden algoritma $|w_1| + \dots + |w_m|$'den az katlamadan sonra durur. `examples/G5/covers/covers.go` içindeki `Fold` fonksiyonu köşeleri bir birleştir-bul yapısında tutar ve aynı çizgeyi verir.

::: proposition prop:covr-folding (Katlanmış çizgenin karar verdiği sorular) {lean="none: Mathlib has no folded graph"}
$\Gamma_H$, @alg:covr-fold algoritmasının çıktısı olsun ve $V$ köşesi olsun.

1. İndirgenmiş bir $w$ kelimesi, ancak ve ancak $\Gamma_H$ içinde $v_0$'dan başlayan kapalı bir yürüyüş okuyorsa $H$'dedir.
2. $H$'nin indeksi, ancak ve ancak $\Gamma_H$'nin her köşesinde her etiketten bir ok başlıyor ve bir ok bitiyorsa sonludur. O zaman $\Gamma_H$, $H$'nin Schreier çizgesidir ve indeks $V$'dir.
:::

::: proof
Taban köşesi $v_0$ olan bir $\Gamma$ etiketli çizgesi için $L(\Gamma)$, $F_k$'nin, $v_0$'dan başlayan kapalı yürüyüşlerle okunan elemanlarının kümesi olsun. Taç yaprağı çizgesinde $L$, $H$'dir, çünkü $v_0$'dan başlayan kapalı bir yürüyüş taç yapraklarını birbiri ardına, ileri ya da geri dolaşır. Bir katlama $L$'yi değiştirmez. $\Gamma$ içindeki kapalı bir yürüyüş, katlanmış çizgede aynı kelimeyi okuyan kapalı bir yürüyüş verir. Tersine, katlamanın $x$ etiketli ve aynı köşede başlayan $e_1$ ve $e_2$ oklarını ve bunların $u_1$ ve $u_2$ bitişlerini de yapıştırdığını varsayın. Katlanmış çizgedeki kapalı bir yürüyüş, $\Gamma$ içinde $u_1$'den $u_2$'ye ya da geriye atlayabilen bir yürüyüşten gelir. Böyle her atlamanın yerine $e_1$ boyunca geri ve $e_2$ boyunca ileri giden yürüyüşü koyun. Bu $x^{-1} x$ okur, dolayısıyla yeni kapalı yürüyüş aynı elemana indirgenen bir kelime okur. Aynı köşede biten iki ok durumu da aynıdır.

1. Demek ki $L(\Gamma_H) = H$ olur. $w$ kapalı bir yürüyüş okuyorsa $w \in H$ olur. $w \in H$ olsun. O zaman $w$'ye indirgenen bir $u$ kelimesi $v_0$'dan başlayan kapalı bir yürüyüş okur. $u$ içinde bir $x$ harfinden sonra $x^{-1}$ geliyorsa yürüyüş bir ok boyunca gider, sonra aynı etiketli ve aynı köşeye giren bir ok boyunca geri döner. $\Gamma_H$ katlanmış olduğundan bu aynı oktur, bu yüzden iki adımı silebiliriz. Aynısı $x^{-1} x$ için de geçerlidir. Böylece $u$'nun her serbest indirgemesi kapalı yürüyüşü kısaltır ve sonunda indirgenmiş $w$ kelimesi kapalı bir yürüyüş okur.
2. Her köşede her etiketten bir ok başlıyor ve bir ok bitiyorsa @prop:covr-schreier önermesinin ispatı gereğince $\Gamma_H$ bir örtü çizgesidir. $v_0$'daki alt grubu $L(\Gamma_H) = H$ kümesidir, bu yüzden @prop:covr-schreier gereğince $\Gamma_H$, $V$ yapraklı $\Sigma_H$'dir. Bir $v$ köşesinde bir okun eksik olduğunu, diyelim ki $v$'de $x$ etiketli hiçbir okun başlamadığını varsayın. $v$'de biten bir okun eksik olduğu durum, $x^{-1}$ ile aynıdır. $v_0$'dan $v$'ye bir yürüyüş alın, geri dönüşlerini silin ve $u$ onun kelimesi olsun. Bu kelime indirgenmiştir, çünkü katlanmış bir çizgede bir harfin ardından tersinin gelmesi bir geri dönüşü zorunlu kılar. $e \ge 0$ olabildiğince büyük olmak üzere $u = u' x^e$ yazın ve $v'$, $u'$'nün yürüyüşünün bitişi olsun. $u'$ kelimesi $x$ ile bitmez. $x^{-1}$ ile de bitmez. $e \ge 1$ için bu, $u$ indirgenmiş olduğundan geçerlidir. $e = 0$ için, $x$ etiketli bir ok boyunca $v$'ye geri giden bir adım, $v$'de başlayan $x$ etiketli bir ok gerektirirdi. Demek ki $d \ge 1$ için $u' x^d u'^{-1}$ kelimesi indirgenmiştir. $v'$'den başlayarak $x$ etiketli oklar, $v$'de duran bir $v' = y_0, y_1, \dots, y_e = v$ yürüyüşü verir. $1 \le d \le e$ olan bir $d$ için $y_d = v'$ olsaydı bu yürüyüş $d$ periyoduyla tekrarlanır ve hiç durmazdı, bu yüzden $y_d \ne v'$ olur. Şimdi $d \ge 1$ olsun. $d > e$ ise $u' x^d$'nin $v_0$'dan başlayan yürüyüşü $v$'de durur. $d \le e$ ise $y_d$'de biter. O zaman $u'^{-1}$'in $y_d$'den başlayan yürüyüşü $v_0$'da bitemez, çünkü $u'$'nün $v_0$'dan başlayan yürüyüşü $y_d$'de değil, $v'$'de biter. Demek ki $u' x^d u'^{-1}$ kapalı bir yürüyüş okumaz ve madde 1 gereğince $H$'de değildir. Böylece $j \ge 0$ için $H u' x^j$ yan kümeleri farklıdır ve indeks sonsuzdur.
:::

::: example ex:covr-folding (İndeksi iki olan bir alt grup)
$F_2$ içinde $H = \langle a^2, b, a b a^{-1} \rangle$ olsun. Taç yaprağı çizgesinde $0$ taban köşesi, $a^2$ için iki oku da $a$ etiketli bir $0 \to 1 \to 0$ taç yaprağı ve $0$'da $b$ etiketli bir ilmek vardır. $a b a^{-1}$ için bir $0 \to 2 \to 3 \to 0$ taç yaprağı da vardır, bu yüzden $0$'da $a$ etiketli üç ok başlar (@fig:covr-folding). İlk katlama, $0$'dan $1$'e ve $0$'dan $2$'ye giden $a$ etiketli okları yapıştırır, dolayısıyla $2 = 1$ olur. İkinci katlama, $0$'dan $3$'e giden $a$ etiketli oku $0$'dan $1$'e giden okla yapıştırır, dolayısıyla $3 = 1$ olur. Şimdi $2$'den $3$'e giden $b$ etiketli ok $1$'de bir ilmektir ve yapılacak katlama kalmamıştır.

Her köşede her etiketten bir ok başlar ve bir ok biter, bu yüzden $H$'nin indeksi $2$'dir. Bu, @ex:covr-figure-eight-covers içindeki ilk alt gruptur: $a$ harfi sayısı çift olan kelimeler. $a^2$ kelimesi $0 \to 1 \to 0$ kapalı yürüyüşünü okur, bu yüzden $a^2 \in H$ olur. $a b$ kelimesi, kapalı olmayan $0 \to 1 \to 1$ yürüyüşünü okur, bu yüzden $a b \notin H$ olur. @cor:covr-nielsen-schreier gereğince $H$, $2 (2 - 1) + 1 = 3$ rankında serbesttir.
:::

::: figure fig:covr-folding {fig=g5-covr-folding width=1.0}
$H = \langle a^2, b, a b a^{-1} \rangle$ için Stallings katlaması; $a$ etiketli oklar düz, $b$ etiketli oklar kesiklidir. (a) İçi dolu $0$ taban köşesi ve $0$'da başlayan $a$ etiketli üç okla taç yaprağı çizgesi. (b) İlk katlamadan sonra $2 = 1$. (c) İkinci katlamadan sonra $3 = 1$: sekiz şeklinin, alt grubu $H$ olan $2$ yapraklı örtü uzayı.
:::

## Alt grupları saymak

$s_n$, $F_2$ içindeki $n$ indeksli alt grupların sayısı olsun ve $t_n$, $\{ 1, \dots, n \}$ kümesinin geçişli bir grup üreten permütasyonlarından oluşan $(\sigma, \tau)$ çiftlerinin sayısı olsun. Hall 1949'da $s_n$'yi bir özyinelemeyle hesapladı [@hall1949].

::: proposition prop:covr-hall-count (Hall'un sayımı) {lean="none: the proof needs the classification of covering spaces, which Mathlib does not have"}
$n \ge 1$ için $t_n = (n - 1)! \, s_n$ ve
$$ s_n = n \cdot n! - \sum_{j = 1}^{n - 1} (n - j)! \, s_j . $$ {#eq:covr-hall}
Dolayısıyla $s_1, \dots, s_5$ sırasıyla $1$, $3$, $13$, $71$ ve $461$'dir.
:::

::: proof
@cor:covr-permutations gereğince $n$ indeksli alt gruplar, $1$'i sabit bırakan permütasyonlarla eşleme farkıyla geçişli çiftlere karşılık gelir. $1$'i sabit bırakan ve geçişli bir çiftle değişmeli olan bir $\rho$ permütasyonu birimdir. Gerçekten de her nokta, $\sigma$ ve $\tau$ ile yazılmış bir $g$ kelimesi için $1 \cdot g$'dir ve o zaman $\rho$ onu sabit bırakır. Demek ki $1$'i sabit bırakan $(n - 1)!$ permütasyon, geçişli çiftler üzerinde serbest etki eder, her yörüngenin $(n - 1)!$ elemanı vardır ve $t_n = (n - 1)! \, s_n$ olur.

Şimdi $(n!)^2$ tane $(\sigma, \tau)$ çiftinin hepsini, ürettikleri grup altında $1$'in yörüngesine göre sayın. Yörüngenin $j$ noktası olsun. Yörüngenin öteki noktaları için $\binom{n - 1}{j - 1}$ seçim, yörünge üzerinde $t_j$ geçişli çift ve geri kalan noktalar üzerinde $((n - j)!)^2$ çift vardır. Demek ki
$$ (n!)^2 = \sum_{j = 1}^{n} \binom{n - 1}{j - 1} t_j \, ((n - j)!)^2 . $$
$(n - 1)!$'e bölün ve $t_j = (j - 1)! \, s_j$ koyun. $j$ için olan terim $(n - j)! \, s_j$, sol taraf ise $n \cdot n!$ olur. $j = n$ için olan terim $s_n$'dir ve bu, @eq:covr-hall eşitliğini verir. Örneğin $s_3 = 18 - 2! \cdot 1 - 1! \cdot 3 = 13$ olur.
:::

Sekiz şeklinin izomorfizma farkıyla bağlantılı $n$ yapraklı örtü uzaylarının $c_n$ sayısı, $n$ indeksli alt grupların eşlenik sınıflarının sayısıdır. $n = 1, \dots, 5$ için bu sayı $1$, $3$, $7$, $26$ ve $97$'dir. `examples/G5/covers/covers.go` içindeki `HallCounts` ve `CoverClasses` fonksiyonları $s_n$'yi @eq:covr-hall ile, $c_n$'yi ise geçişli çiftler üzerinde bir aramayla hesaplar.

::: algorithm alg:covr-hall (Hall özyinelemesi)
Girdi: $N \ge 1$. Çıktı: $s_1, \dots, s_N$.

1. $n = 1, \dots, N$ için: $s_n = n \cdot n! - \sum_{j = 1}^{n - 1} (n - j)! \, s_j$ alın.
2. $s_1, \dots, s_N$'yi döndürün.
:::

::: algorithm alg:covr-transitive (İzomorfizma farkıyla örtü uzayları)
Girdi: $n \ge 1$. Çıktı: $t_n$ ve $c_n$.

1. $\{ 1, \dots, n \}$ kümesinin permütasyonlarından oluşan her $(\sigma, \tau)$ çifti için, $\sigma$ ve $\tau$ altında $1$'in yörüngesinin $n$ noktalı olup olmadığını test edin. $t_n$'yi elde etmek için testi geçen çiftleri sayın.
2. Her geçişli çift için, bütün $\rho$'larla $(\rho^{-1} \sigma \rho, \rho^{-1} \tau \rho)$ eşleniklerini hesaplayın ve çifti yalnızca, sabit bir sıralamada eşleniklerinin en küçüğü ise tutun. $c_n$'yi elde etmek için tutulan çiftleri sayın.
:::

`TestHall` testi, $n \le 5$ için @alg:covr-hall ile @alg:covr-transitive algoritmasının ilk adımının, $t_n = (n - 1)! \, s_n$ aracılığıyla uyuştuğunu kontrol eder.

## Örgü grupları

$n \ge 2$ olsun ve $\mathrm{Conf}_n$, farklı karmaşık sayılardan oluşan $(z_1, \dots, z_n)$ $n$-lilerinin kümesi olsun; bu, $\mathbb{C}^n$'nin açık bir alt kümesidir. $S_n$ simetrik grubu bunun üzerinde bileşenlerin yerlerini değiştirerek etki eder. Bileşenler farklı olduğundan etki serbesttir ve $\mathrm{Conf}_n$ Hausdorff'tur, bu yüzden @lem:covr-finite-free gereğince bu bir örtü uzayı etkisidir. $\mathrm{UConf}_n = \mathrm{Conf}_n / S_n$ yörünge uzayı, düzlemdeki $n$ noktalı kümelerin uzayıdır. Örgü grubu
$$ B_n = \pi_1(\mathrm{UConf}_n) , $$ {#eq:covr-braid-group}
saf örgü grubu ise $P_n = \pi_1(\mathrm{Conf}_n)$'dir. $\mathrm{UConf}_n$ içindeki bir ilmek, düzlemde $n$ noktayı hareket ettirir ve kümeyi kendisine geri getirir. Hareketin grafiğini $\mathbb{C} \times I$ içinde çizin: $n$ nokta, A3'teki örgülerde olduğu gibi, hiç kesişmeyen $n$ ip çizer.

::: proposition prop:covr-braids (Örgüler ve permütasyonlar) {lean="none: Mathlib has no braid group"}
$q \colon \mathrm{Conf}_n \to \mathrm{UConf}_n$ örtü dönüşümü $n!$ yapraklı ve normaldir ve çekirdeği $q_* P_n \cong P_n$ olan örten bir $B_n \to S_n$ homomorfizması vardır.
:::

::: proof
$\mathrm{Conf}_n$ uzayı yol bağlantılıdır: iki noktası, bileşenleri ötekilerin çevresinden birer birer hareket ettiren bir yolla birleştirilir. $\mathbb{C}^n$'nin açık bir alt kümesi olarak yerel yol bağlantılıdır. @thm:covr-orbit gereğince $q$ normaldir, güverte grubu $S_n$'dir ve $S_n \cong B_n / q_* P_n$ olur. $q_*$ dönüşümü @prop:covr-injective gereğince birebirdir.
:::

Homomorfizma, bir örgüyü iplerinin permütasyonuna gönderir. $n = 2$ için $(z_1, z_2) \mapsto (z_1 + z_2, (z_1 - z_2)^2)$ dönüşümü $\mathrm{UConf}_2 \cong \mathbb{C} \times (\mathbb{C} \setminus \{ 0 \})$ verir, dolayısıyla $B_2 \cong \mathbb{Z}$ ve $q_* P_2 = 2 \mathbb{Z}$ olur. $n = 3$ için A3'teki @eq:pres-braid-group Artin sunumu geçerlidir, ama ispatı daha fazla araç gerektirir [@artin1925].

::: check chk:covr-graphs
1. $\sigma = (1\ 2\ 3)$ ve $\tau = (1\ 2)$ için sekiz şeklinin örtü çizgesini çizin ve $a b a$ kelimesinin $1$ köşesinden başlayan yürüyüşünü bulun. $a b a$, $1$'deki alt grupta mıdır?
2. $H = \langle a b, b a \rangle$'nın taç yaprağı çizgesini katlayın. $a^2$, $H$'de midir? $H$'nin indeksi sonlu mudur?
3. Dört noktanın permütasyonlarından oluşan geçişli çiftlerin sayısı olan $t_4$'ü hesaplamak için @eq:covr-hall eşitliğini kullanın.
:::
