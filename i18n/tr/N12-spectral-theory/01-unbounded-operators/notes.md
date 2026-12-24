---
title: "Notlar"
source: content/N12-spectral-theory/01-unbounded-operators/notes.md
source_hash: "0d3d7d07"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hellinger ve Toeplitz 1910'da sonsuz matrisleri inceledi ve $\ell^2$'nin tamamında bir çift doğrusal form tanımlayan simetrik bir matrisin sınırlı olduğunu ispatladı [@hellingertoeplitz1910]. 1925'ten başlayarak kuantum mekaniği, konum ve momentum gibi sınırlı olmayan operatörlere ihtiyaç duydu ve teorem bunların her yerde tanımlanamayacağını gösterdi. Von Neumann 1930'da soyut Hilbert uzayına aksiyomlarını verdi ve sınırsız operatörler teorisini onun üzerine kurdu [@vonneumann1930]. Kapalı operatörleri, yoğun tanımlı bir operatörün kapanışını ve eşleniğini, ayrıca Bölüm 2'nin ele aldığı, simetrik operatörler ile öz-eşlenik operatörler arasındaki ayrımı getirdi. Sınırsız sonsuz matrisler üzerine bir makalede, tanım kümelerinin ne kadar kötü davranabileceğini de gösterdi: sınırsız her öz-eşlenik operatörün, tanım kümesi operatörün kendi tanım kümesiyle yalnızca $0$'da kesişen üniter bir görüntüsü vardır [@vonneumann1929b, Satz 18]. @exr:ubd-von-neumann alıştırmasının arkasındaki sonuç budur. Stone'un 1932 tarihli kitabı aynı teoriyi bağımsız olarak ve diferansiyel ve integral operatörlere birçok uygulamayla geliştirdi [@stone1932].

$P Q - Q P = -i I$ komütasyon bağıntısının sınırlı çözümü olmadığını 1947'de Wintner ispatladı [@wintner1947] ve Wielandt 1949'da @thm:ubd-wielandt teoreminin bir sayfalık ispatını verdi [@wielandt1949]. Onun ispatı, birimi olan her normlu cebirde işler (@exr:ubd-wielandt-banach).

## Buradan nereye

Bölüm 2, yoğun tanımlı bir operatörün eşleniğini tanımlar. Yoğun tanımlı bir $A$'nın, ancak ve ancak eşleniği yoğun tanımlıysa kapatılabilir olduğunu ve $-i A_c$'nin her $u(1) = e^{i\theta} u(0)$ koşulu için bir öz-eşlenik genişlemesi olduğunu gösterir; bu, @exr:ubd-boundary-spectrum alıştırmasının $\alpha = e^{-i\theta}$ durumudur. @prop:ubd-laplacian-core önermesindeki öz tanım kümesi, $-\Delta$'nın $C_c^\infty(\mathbb{R}^n)$ üzerinde esasen öz-eşlenikliğini verir. Bölüm 4, her öz-eşlenik operatörün gerçek bir fonksiyonla çarpma olduğunu, dolayısıyla spektrumunun bir esas görüntü olduğunu gösterir. @exr:ubd-sum-not-closable alıştırmasının sınırı, yani $\lVert u' \rVert$'nün küçük bir katıyla denetlenen bir pertürbasyon, Bölüm 7'deki Kato-Rellich teoreminin başlangıcıdır.

N7, Banach uzaylarında kapalı operatörleri ve kapalı grafik teoremini (Bölüm 5) ve sınırlı bir operatörün spektrumunu (Bölüm 8) ele alır. N8, buradaki diferansiyel operatörlerin tanım kümeleri olan, kendi Bölüm 8'inin Sobolev uzaylarını sağlar.

## Başka kitaplar

[@reedsimon1972, Kısım VIII.1 ve VIII.2] sınırsız operatörleri, kapanışları, öz tanım kümelerini ve spektrumu bu bölümün diliyle ele alır, sonra Bölüm 2'nin temel öz-eşleniklik ölçütüne geçer. [@schmudgen2012, Bölüm 1 ve 2] birçok diferansiyel operatörle daha kapsamlı bir anlatım verir. [@kato1966, Kısım III.5] Banach uzaylarında kapalı ve kapatılabilir operatörleri, Kısım III.6 ise bunların rezolventlerini ve spektrumlarını ele alır. [@teschl2014, Bölüm 2] kuantum mekaniğine yönelik kısa bir anlatımdır ve yazar, web sayfasında ücretsiz bir sürümünü verir.

Mathlib'de tanım kümesi olan operatörler, `E →ₗ.[R] F` diye yazılan `LinearPMap` olarak, `LinearPMap.graph` grafiğiyle birlikte vardır. Kapalı ve kapatılabilir operatörler `LinearPMap.IsClosed` ve `LinearPMap.IsClosable`, kapanış `LinearPMap.closure`, öz tanım kümesi ise `LinearPMap.HasCore`'dur; `LinearPMap.closureHasCore`, $D(A)$'nın $\overline{A}$'nın bir öz tanım kümesi olduğunu söyler [@mathlib2026].
