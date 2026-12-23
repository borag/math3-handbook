---
title: "Riemann varlık teoremi"
source: content/G6-riemann-surfaces/02-branched-coverings/06-brc-existence.md
source_hash: "52fe828d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 2.3, $\mathbb{P}^1$'in dallanmış bir örtüsünden bir permütasyon listesi okudu. Bu kısım ters yönde gider. @prop:brc-monodromy-product önermesinin koşullarını sağlayan her liste kompakt bir Riemann yüzeyinden gelir ve bu yüzey biriciktir. Demek ki $\mathbb{P}^1$'in dallanmış örtüleri grup teorisiyle kurulabilir ve sayılabilir.

## Permütasyonlardan yüzeyler

$B = \{ b_1, \dots, b_m \}$, $\mathbb{P}^1$'in sonlu bir alt kümesi olsun; Kısım 2.3'teki gibi $y_0 \notin B$'yi ve $\gamma_1, \dots, \gamma_m$ standart ilmeklerini sabitleyin. $\pi_1(\mathbb{P}^1 \setminus B, y_0)$, $\gamma_1, \dots, \gamma_{m-1}$ üzerinde serbest olduğundan, ondan $S_n$'ye giden bir $\rho$ homomorfizması, $\sigma_i = \rho[\gamma_i]$ olmak üzere, $\sigma_1 \cdots \sigma_m = 1$ olan bir $\sigma_1, \dots, \sigma_m$ permütasyon listesiyle aynı şeydir.

::: theorem thm:brc-existence (Riemann varlık teoremi) {lean="none: Mathlib has no Riemann existence theorem, which builds a compact surface from permutations"}
$\rho \colon \pi_1(\mathbb{P}^1 \setminus B, y_0) \to S_n$, görüntüsü $\{ 1, \dots, n \}$ üzerinde geçişli olan bir homomorfizma olsun. Derecesi $n$ olan ve dal kümesi $B$ içinde olan dallanmış bir $f \colon X \to \mathbb{P}^1$ örtüsüyle birlikte kompakt bir $X$ Riemann yüzeyi ve $f^{-1}(y_0)$'ın, $f$'nin monodromisini $\rho$ yapan bir numaralanması vardır. $f' \colon X' \to \mathbb{P}^1$ başka biriyse, $f' \circ \varphi = f$ olan biholomorf bir $\varphi \colon X \to X'$ dönüşümü vardır.
:::

::: proof
*Örtü.* $Y_0 = \mathbb{P}^1 \setminus B$ uzayı bağlantılı bir açık yüzeydir, bu yüzden yol bağlantılı, yerel yol bağlantılı ve yarı yerel basit bağlantılıdır. $\pi = \pi_1(Y_0, y_0)$, $\{ 1, \dots, n \}$ üzerinde $\rho$ aracılığıyla sağdan etki etsin ve $H$, $1$'in sabitleyeni olsun. Etki geçişlidir, bu yüzden $H$'nin indeksi $n$'dir. @thm:covr-classification teoreminin 1. maddesi gereğince $p_* \pi_1(X_0, x_0) = H$ olan yol bağlantılı bir $p \colon (X_0, x_0) \to (Y_0, y_0)$ örtüsü vardır ve $n$ yapraklıdır. @prop:covr-sheets gereğince $H [\gamma] \mapsto x_0 \cdot [\gamma]$ dönüşümü, $H$'nin sağ yan kümelerinden $p^{-1}(y_0)$'a birebir örten bir dönüşümdür ve sağdan çarpmayı lif üzerindeki etkiye taşır. $H [\gamma] \mapsto 1^{\rho [\gamma]}$ dönüşümü, sağ yan kümelerden $\{ 1, \dots, n \}$'ye giden, aynı özelliği olan birebir örten bir dönüşümdür. $p$'nin monodromisi $\rho$ olacak biçimde $p^{-1}(y_0)$'ı bileşkeyle numaralayın.

*Haritalar.* $V \subset Y_0$, $\mathbb{P}^1$'in bir $w$ haritasında düzgün örtülen bir disk olsun. $V$'nin üzerindeki her yaprakta harita olarak $w \circ p$'yi kullanın. Böyle iki harita $\mathbb{P}^1$'in bir geçiş dönüşümü kadar farklıdır, bu yüzden $X_0$ üzerinde holomorf bir atlas oluştururlar ve $p$ holomorftur. $X_0$ uzayı Hausdorff'tur, çünkü farklı liflerdeki noktalar ayrık disklerin ayrık ters görüntülerindedir, aynı lifteki noktalar ise ayrık yapraklardadır. Sayılabilir bir tabanı vardır, çünkü sayılabilir sayıda diskin her birinin üzerindeki $n$ yaprakla örtülür.

*Deliklerin doldurulması.* $b \in B$ olsun; $w(b) = 0$ olan bir $w$ haritası ve $B$'nin hiçbir noktasını içermeyen bir $D^\ast = \{ 0 < |w| < \delta \}$ delinmiş diski alın. $D^\ast$'ın ters görüntüsü $n$ yapraklı bir örtüdür. Kısım 2.5'in delinmiş bir diskin örtüleri hakkındaki olgusu gereğince, bileşenlerinin her birinin, bir $k$ için $w = t^k$ olan holomorf bir $t$ koordinatı vardır. Her bileşene $t = 0$'da, $t$ haritasıyla bir nokta ekleyin ve bunu her $b \in B$ için yapın. @thm:brc-algebraic-function ispatındaki gibi, elde edilen $X$ kompakt ve bağlantılı bir Riemann yüzeyidir ve $p$, yeni noktalarda $t \mapsto t^k$ olan bir $f \colon X \to \mathbb{P}^1$ holomorf dönüşümüne genişler. $Y_0$'ın üzerindeki liflerinin katlılığı $1$ olan $n$ noktası vardır, bu yüzden $\deg f = n$'dir ve $B$'nin dışında dal noktası yoktur.

*Biriciklik.* $f'$ böyle başka bir dönüşüm ve $X'_0 = X' \setminus f'^{-1}(B)$ olsun. $X_0$ ve $X'_0$'ın $y_0$ üzerindeki lif etkilerinin ikisi de $\rho$'dur, bu yüzden $1$ numaralı noktaların sabitleyenlerinin ikisi de $H$'dir. @thm:covr-classification teoreminin 2. maddesi gereğince $p' \circ \varphi = p$ olan bir $\varphi \colon X_0 \to X'_0$ homeomorfizması vardır. $\varphi$ yerel olarak, $p'$'nün bir yaprağının tersi ile $p$'nin bileşkesidir, bu yüzden holomorftur. $X$'in, $t$ haritalı yeni bir noktasında $\varphi$ dönüşümü, bir $0 < |t| < r$ delinmiş diskini, $D^\ast$'ın $X'_0$ içindeki ters görüntüsünün, $t'$ haritalı bir bileşeni üzerine gönderir. $t^k$ ve $t'^{k'}$'nün ikisi de $w$'ye eşittir ve ikisi de bu bileşenin yapraklarını saydığından $k = k'$'dür. Demek ki $t' \circ \varphi / t$, bağlantılı bir küme üzerinde sürekli bir $k$'inci birim köktür, dolayısıyla bir sabittir ve $\varphi$, $t \mapsto \zeta t$ ile genişler. Genişletilmiş dönüşümün, $\varphi^{-1}$'den aynı biçimde kurulan bir tersi vardır.
:::

Permütasyonlar diliyle teorem şunu söyler: $\sigma_1 \cdots \sigma_m = 1$ olan ve geçişli bir grup üreten, $S_n$ içindeki her $\sigma_1, \dots, \sigma_m$ listesi için, yerel monodromileri bunlar olan, $\mathbb{P}^1$'in yalnız bir dallanmış örtüsü vardır. @prop:brc-monodromy-product önermesinin 1. maddesi gereğince $b_i$'nin üzerindeki katlılıkları $\sigma_i$'nin devir uzunluklarıdır, bu yüzden cinsi, yüzey kurulmadan önce @eq:brc-riemann-hurwitz eşitliğinden çıkar. Lifi yeniden numaralamak bütün $\sigma_i$'leri tek bir $\tau$ permütasyonuyla eşler. Demek ki derecesi $n$ olan ve dal kümesi $B$ içinde olan dallanmış örtüler, $\mathbb{P}^1$ üzerinde izomorfizma farkıyla, çarpımı $1$ olan geçişli listelere, eşzamanlı eşleme farkıyla, karşılık gelir. Bu, teoremin Hurwitz'e ait biçimidir [@hurwitz1891a].

::: example ex:brc-existence-torus (Üç yapraklı bir simit)
$n = 3$, dört nokta $b_1, \dots, b_4$ ve $\sigma_1 = \sigma_2 = (1 \, 2)$, $\sigma_3 = (1 \, 2 \, 3)$, $\sigma_4 = (1 \, 3 \, 2)$ alın. Çarpım $1$'dir; $(1 \, 2)$ ve $(1 \, 2 \, 3)$, geçişli olan $S_3$'ü üretir. Devir tipleri $b_1$ ve $b_2$'nin üzerinde $e = 2, 1$, $b_3$ ve $b_4$'ün üzerinde $e = 3$ verir. Demek ki $2g - 2 = 3(-2) + 1 + 1 + 2 + 2 = 0$'dır ve teorem, $\mathbb{P}^1$'e giden, derecesi $3$ olan ve dört noktanın üzerinde dallanan bir dönüşümü olan bir simit verir.
:::

## Monodromi olarak gruplar

$G$ sonlu bir grup, $g_1, \dots, g_m$ onu üreten ve $g_1 \cdots g_m = 1$ eşitliğini sağlayan elemanlar olsun. $\pi$, $G$ üzerinde $x \cdot [\gamma_i] = x g_i$ ile sağdan etki etsin. $g_i$'ler $G$'yi ürettiğinden bu geçişlidir. Teorem, $y_0$ üzerindeki lifi $G$ olan, derecesi $|G|$ olan dallanmış bir $f \colon X \to \mathbb{P}^1$ örtüsü verir. $g_i$ ile sağdan çarpmanın bütün devirlerinin uzunluğu $g_i$'nin $m_i$ mertebesidir, bu yüzden $b_i$'nin üzerindeki $|G| / m_i$ noktanın her birinde $e = m_i$'dir ve
$$ 2g - 2 = |G| \Big( -2 + \sum_{i=1}^{m} \Big( 1 - \frac{1}{m_i} \Big) \Big) . $$ {#eq:brc-regular-genus}

$G$'nin her noktasının $\pi$ içindeki sabitleyeni aynıdır: etkinin çekirdeği. Demek ki $h \in G$ için, $1$ ve $h$ taban noktalarıyla @thm:covr-classification teoreminin 2. maddesi, $X_0$'ın $\mathbb{P}^1 \setminus B$ üzerinde $1$'i $h$'ye gönderen bir güverte dönüşümünü verir. @eq:covr-deck-commutes gereğince bu, lif üzerinde $h$ ile soldan çarpmadır. İspatın biriciklik kısmındaki gibi, bu, $X$'in $f \circ h = f$ olan bir otomorfizmasına genişler. Demek ki $G$, $X$ üzerinde otomorfizmalarla etki eder ve $f$'nin her lifini geçişli olarak permüte eder.

Mertebeleri $2$, $3$ ve $7$ olan ve çarpımları $1$ olan üreteçleri bulunan $168$ mertebeli grup için @eq:brc-regular-genus, $2g - 2 = 168 (-2 + \frac{1}{2} + \frac{2}{3} + \frac{6}{7}) = 4$, dolayısıyla $g = 3$ verir. Böyle bir grup vardır ve Kısım 2.7 onun yüzeyiyle, Klein kuartiğiyle karşılaşır. Go paketinin testleri, $168$ noktalı permütasyonları $7$ modülündeki $2 \times 2$ matrislerden kurar ve bu sayımı @alg:brc-genus ile kontrol eder.

Teorem $X$'i topolojiyle kurar. Her kompakt Riemann yüzeyinin, Kısım 2.5'teki gibi, cebirsel bir fonksiyonun yüzeyi olduğu, teoremin Bölüm 8'de ispatlanan cebirsel biçimidir.

::: check chk:brc-existence
1. $\mathbb{P}^1$'in, yerel monodromileri $(1 \, 2)$, $(1 \, 2)$, $(3 \, 4)$, $(3 \, 4)$ olan dallanmış bir örtüsü var mıdır? Neden vardır ya da neden yoktur?
2. Yerel monodromileri $(1 \, 2 \, 3 \, 4)$, $(1 \, 2 \, 3 \, 4)$, $(1 \, 2 \, 3 \, 4)$, $(1 \, 2 \, 3 \, 4)$ olan örtünün cinsini bulun.
3. @eq:brc-regular-genus eşitliğini, üreteci $c$ olan $n$ mertebeli bir devirli gruba ve $g_1 = c$, $g_2 = c^{-1}$'e uygulayın. Hangi yüzeyi ve dönüşümü elde edersiniz?
:::
