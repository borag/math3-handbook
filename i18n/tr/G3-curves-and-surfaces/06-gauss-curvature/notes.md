---
title: Notlar
source: content/G3-curves-and-surfaces/06-gauss-curvature/notes.md
source_hash: "92a23335"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Gauss, *Disquisitiones generales circa superficies curvas* adlı eserini Ekim 1827'de Göttingen Derneği'ne sundu [@gauss1827]. 6. maddede bir bölgenin integral eğriliğini, birim yarıçaplı küre üzerindeki karşılık gelen şeklin alanı olarak tanımlar. Bir noktadaki eğrilik ölçüsü, karşılık gelen küçük elemanların alanlarının oranıdır. Küre üzerindeki şekil benzer konumdaysa bu orana $+$ işaretini, ters konumdaysa $-$ işaretini verir. Her iki türden noktaları da içeren bir bölgeyi parçalara ayırır ve parçaları toplar. Bu, @lem:gcv-normal-cross içindeki işaret kuralıyla birlikte @thm:gcv-area-ratio teoremidir. 7. maddede $z = z(x, y)$ yüzeyinin eğrilik ölçüsünü $(TV - U^2)/(1 + t^2 + u^2)^2$ olarak hesaplar ve bu @prop:gcv-graph önermesidir. 8. maddede eksenleri döndürür ve bu ölçünün iki asli eğriliğin çarpımı olduğunu gösterir (@exr:gcv-gauss1827). 9. madde, @exr:gcv-level-set içindeki $W(x, y, z) = 0$ yüzeyi için simetrik formülü verir. Gauss'un bu orana verdiği ad olan eğrilik ölçüsü, bugün Gauss eğriliğidir.

Jakob Steiner, “Über parallele Flächen” başlıklı çalışmasını 14 Mayıs 1840'ta Berlin Akademisi'nde okudu [@steiner1840]. Bir topu dışbükey bir çokyüzlünün üzerinde yuvarlar. Topun merkezinin çizdiği yüzeyin alanı; çokyüzlünün alanı, ayrıtlarından gelen bir terim ve köşelerinden gelen bir terimin toplamıdır. Ayrıt toplamına ayrıt eğriliği, köşe toplamına köşe eğriliği adını verir. Pürüzsüz dışbükey bir yüzey için aynı akıl yürütme, $1/r + 1/r_1$ ve $1/(rr_1)$ integralleriyle @eq:gcv-steiner-area denklemini verir. Steiner, Gauss'un toplam eğrilik adını yalnızca ikinci integrale verdiğini belirtir. Ayrıca bir minimal yüzeyin, paralel yüzeyleri arasında en büyük alana sahip olduğunu bulur (@exr:gcv-steiner1840). @exr:gcv-steiner-polyhedron içindeki hacim formülü, dışbükey cisimlerin karma hacimleri teorisinin başlangıcıdır.

Açı eksikliği Gauss'tan eskidir: Descartes, dışbükey bir çokyüzlünün eksikliklerinin toplamının $4\pi$ ettiğini, yani kendi sözleriyle sekiz dik açı olduğunu biliyordu. Meyer, Desbrun, Schröder ve Barr [@meyer2003], @sec:gcv-discrete içindeki ayrık operatörleri bilgisayar grafikleri için tek bir çerçeveye yerleştirdi. Kotanjant formülünü, bir köşedeki üçgenlerin alanının gradyanı olarak türetirler. Pinkall ve Polthier bu formülü 1993'te minimal yüzeyleri hesaplamak için kullanmıştı. $K$ için açı eksikliğini kullanırlar ve formüllerin geniş açılı üçgenlerde de doğru kalması için karma Voronoi alanını getirirler (@exr:gcv-meyer2003).

## Buradan nereye

Bölüm 7, @prop:gcv-revolution önermesinin de düşündürdüğü gibi, $K$ eğriliğinin $E$, $F$, $G$ ve bunların türevlerinden hesaplanabildiğini söyleyen Gauss teoremini ispatlar ve $H$ için bunun olamayacağını gösterir. Bölüm 10, Gauss-Bonnet teoremini ispatlar: kompakt bir yüzeyin toplam eğriliği, Euler karakteristiğinin $2\pi$ katıdır. Bu, @prop:gcv-torus-total içindeki ve ağlardaki $4\pi$ ve $0$ toplamlarını açıklar. Bölüm 11, @eq:gcv-steiner-area içindeki $-2\iint H\,dA$ türevinden yola çıkar ve $H = 0$ olan yüzeyleri inceler. Bölüm 12, $K$ sabit olan ya da $K > 0$ ve $H$ sabit olan kompakt bir yüzeyin küre olduğunu ispatlar ve bunun için @thm:gcv-compact-elliptic ile @prop:gcv-principal-from-kh sonuçlarını kullanır. Geometri işlemede @alg:gcv-discrete içindeki operatörler, ağları yumuşatmak, eğrilik çizgilerini bulmak ve minimal yüzeyleri hesaplamak için kullanılır.

## Başka kitaplar

[@docarmo2016, Kısım 3-3], Gauss eğriliğini ve ortalama eğriliği $d\mathbf{N}$'nin determinantı ve izinin eksi yarısı olarak tanımlar ve bunları yerel koordinatlarda hesaplar. Alan oranını ve eliptik ile hiperbolik noktalar yakınındaki yerel biçimi ispatlar. Alıştırmaları arasında paralel yüzeyler de vardır. [@pressley2010, Bölüm 8] Gauss eğriliğini ve ortalama eğriliği, sabit Gauss eğrilikli yüzeyleri, düz yüzeyleri ve pozitif eğrilikli bir noktası olan kompakt yüzeyi ele alır. Mathlib, kare matrislerin determinantını, izini ve ek matrisini `Matrix.det`, `Matrix.trace` ve `Matrix.adjugate` olarak içerir [@mathlib2026]. $\mathbb{R}^3$ içindeki bir yüzeyin Gauss eğriliğini ya da ortalama eğriliğini içermez.
