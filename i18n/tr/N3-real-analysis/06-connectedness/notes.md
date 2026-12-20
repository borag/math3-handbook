---
title: Notlar
source: content/N3-real-analysis/06-connectedness/notes.md
source_hash: "240d1ed2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Ara değer teoremi, bağlantılı küme kavramından daha eskidir. Bernard Bolzano bu teoremi 1817'de geometriye başvurmadan ispatladı [@russ1980; @oconnor2005b] ve N1 bu hikâyeyi anlatır. Onun ispatının dayandığı aralık özelliği, bugünkü biçimine kavuşmak için bir yüzyıl daha bekledi.

Georg Cantor ilk tanımı 1883'te, nokta kümeleri üzerine yazdığı dizinin beşinci kısmında verdi [@cantor1883]. Bir nokta kümesinin herhangi iki noktası, her $\varepsilon > 0$ için kümenin sonlu sayıda noktasıyla, adımları $\varepsilon$'dan küçük olacak biçimde birleştiriliyorsa, ona bağlantılı dedi. Bunlar @sec:mcon-components kısmındaki ε-zincirleridir. Cantor sonra, bu anlamda bağlantılı olan mükemmel bir kümeye kontinuum dedi. Onun tanımına göre $\mathbb{Q}$ bağlantılıdır ve @exr:mcon-epsilon-chains alıştırmasında, onun tanımının bugünkü tanımla yalnızca kompakt kümeler için örtüştüğü gösterilir.

Camille Jordan ve Arthur Schoenflies, zincir tanımının iyi çalıştığı, düzlemin kapalı ve sınırlı kümeleriyle uğraştılar [@wilder1978]. Kapalı olmayan kümeler için bu tanım bozulur ve bugünkü tanım 1905 ile 1914 arasında ortaya çıktı. N. J. Lennes onu 1905'te duyurdu ve 1911'de yayımladı [@lennes1911]: bir küme, hiçbiri öbürünün yığılma noktasını içermeyen iki boş olmayan kümenin birleşimi değilse bağlantılıdır. Frigyes Riesz benzer bir tanım verdi ve Felix Hausdorff tanımı 1914 tarihli kitabına koydu [@hausdorff1914]. Hausdorff ayrıca bir kümenin bileşenlerini, onun en büyük bağlantılı alt kümeleri olarak tanımladı. Raymond Wilder bu tarihi kısa bir makalede izledi [@wilder1978].

Bağlantılı kümeler, Bronisław Knaster ile Kazimierz Kuratowski'nin 1921 tarihli uzun makalesiyle başlı başına bir konu oldu [@knasterkuratowski1921]. Makale bileşenleri ve kesim noktalarını inceler ve bir noktası çıkarılınca tümüyle bağlantısız olan, düzlemde bağlantılı bir küme verir. Wacław Sierpiński 1918'de, bir kontinuumun, en az iki tane olmaları koşuluyla, sayılabilir çoklukta ayrık ve boş olmayan kapalı kümenin birleşimi olmadığını ispatladı [@sierpinski1918]. @exr:mcon-sierpinski alıştırmasında bu, $[0, 1]$ için ispatlanır.

## Buradan nereye

Bölüm 8 sabit nokta teoremlerini büzülme dönüşümüyle ispatlar ve onları, büzülme gerektirmeyen @ex:mcon-fixed-point örneğindeki sabit nokta ile karşılaştırır. Bölüm 11'de normlu uzaylar arasındaki dönüşümler için ortalama değer eşitsizliği, kendi iki noktası arasındaki doğru parçasını içeren kümeler üzerinde çalışır. Açık bağlantılı kümelerde, @exr:mcon-discrete-values alıştırmasındaki gibi, türevi sıfır olan bir dönüşümün sabit olduğunu gösterir. N5'in konusu olan karmaşık analizde bir bölge, düzlemin açık ve bağlantılı bir kümesidir. Orada @thm:mcon-open-path-connected teoremindeki yollar integralleri taşır ve bağlantılılık, küçük bir dairede sıfır olan holomorf bir fonksiyonun her yerde sıfır olmasını sağlar. G rafındaki topoloji cildi, topolojik uzaylar için bağlantılılığı ve yol bileşenlerini tanımlar ve kesim noktalarının ayırt edemediği uzayları, örneğin $\mathbb{R}^2$ ile $\mathbb{R}^3$'ü, birbirinden ayırt etmek için temel grubu kullanır.

## Başka kitaplar

[@rudin1976, Bölüm 2], Lennes'in yaptığı gibi bağlantılı kümeleri ayrılmış kümelerle tanımlar ve $\mathbb{R}$'nin bağlantılı alt kümelerinin aralıklar olduğunu ispatlar. [@pugh2015, Bölüm 2] bağlantılılığı ve yol bağlantılılığı çok sayıda resimle ele alır. [@tao2016b, Bölüm 2] bağlantılı metrik uzayları ele alır ve ara değer teoremini bir sonuç olarak verir. [@searcoid2006] metrik uzaylarda bağlantılılığı çok sayıda örnekle ele alır. [@munkres2000, Bölüm 3] genel topolojide bağlantılı ve yol bağlantılı uzayları; bileşenleri, yol bileşenlerini ve yerel bağlantılılığı ile birlikte ele alır. Mathlib, ayrışımı olmayan bir kümeye önbağlantılı (preconnected) der (`IsPreconnected`), ayrıca boş da değilse bağlantılı der (`IsConnected`). Aralıklar, `isPreconnected_iff_ordConnected` gereğince $\mathbb{R}$'nin önbağlantılı alt kümeleridir ve ara değer teoremi `IsPreconnected.intermediate_value` olarak geçer. Görüntüler ve kapanışlar `IsPreconnected.image` ve `IsConnected.closure` adlarını taşır. Bir noktanın bileşeni `connectedComponent`, tümüyle bağlantısız bir uzay `TotallyDisconnectedSpace` olarak geçer. Yollar `Path`, yol bağlantılı kümeler `IsPathConnected` olarak geçer ve `IsPathConnected.isConnected` ile `IsOpen.isConnected_iff_isPathConnected`, @thm:mcon-path-connected ve @thm:mcon-open-path-connected teoremleridir [@mathlib2026].
