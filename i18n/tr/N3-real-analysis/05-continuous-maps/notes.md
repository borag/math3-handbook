---
title: Notlar
source: content/N3-real-analysis/05-continuous-maps/notes.md
source_hash: "e861d28d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

$\varepsilon$ ve $\delta$ ile süreklilik önce gerçek fonksiyonlar için, Cauchy, Bolzano ve Weierstrass'ın çalışmalarında ortaya çıktı ve N1 bu hikâyeyi anlatır. Metrik uzaylar arasındaki dönüşümlere geçiş, uzayların kendisiyle birlikte geldi. Maurice Fréchet, 1906 tarihli tezinde [@frechet1906] soyut uzayları üzerindeki sürekli fonksiyonları @prop:mcont-sequential önermesindeki biçimde, dizilerle tanımladı. Orada, kompakt bir küme üzerindeki sürekli bir gerçek fonksiyonun sınırlı olduğunu ve sınırlarına ulaştığını ispatladı. Bu, @thm:mcont-extreme-value teoremindeki sonuçtur. Felix Hausdorff, 1914 tarihli kitabında [@hausdorff1914] topolojik uzaylar arasındaki sürekli dönüşümleri, iki yönde de sürekli olan dönüşümlerle, yani homeomorfizmalarla birlikte ele aldı. @thm:mcont-open-preimage teoremindeki açık kümelerle verilen biçim, topoloji metrik uzayların ötesine geçince tanım oldu.

Düzgün süreklilik, kompaktlıkla aynı kökenden gelir. Peter Gustav Lejeune Dirichlet, 1862 tarihli derslerinde kapalı ve sınırlı bir aralık üzerindeki sürekli bir fonksiyonun düzgün sürekli olduğunu ispatladı [@oconnor2006h], Eduard Heine ise 1872'de bir ispat yayımladı [@heine1872]. Georg Cantor'un adı da @thm:mcont-heine-cantor ile birlikte anılır.

Rudolf Lipschitz, 1864'te Fourier serilerinin yakınsaklığı üzerine Latince yazdığı bir makalede $|f(x + h) - f(x)| \le B h^\alpha$ sınırını kullandı [@lipschitz1864]. Bu sınır altında $f$'nin Fourier serisi $f$'ye yakınsar. $\alpha = 1$ durumu bugün onun adını taşır. Otto Hölder, yoğunluklu bir kütlenin potansiyeli üzerine 1882 tarihli tezinde [@holder1882] sınırı $0 < \alpha < 1$ için kullandı. Yoğunluk böyle bir sınırı sağladığında potansiyelin sürekli ikinci türevlere sahip olduğunu gösterdi. Yalnızca sürekli olan yoğunluklar için bu sonuç geçersizdir.

Georg Cantor, 1878'de bir doğru parçasının ve bir karenin eşit sayıda noktaya sahip olduğunu gösterdi [@cantor1878]. Onun birebir örten dönüşümü sürekli değildir ve @thm:mcont-compact-bijection, @exr:mcont-hilbert-curve alıştırmasındaki akıl yürütmeyle, sürekli bir birebir örten dönüşümün var olmadığını gösterir. Yine de Giuseppe Peano, 1890'da aralıktan kare üzerine sürekli bir dönüşüm buldu [@peano1890b]. Bu dönüşüm parametrenin üçlü tabandaki basamaklarıyla tanımlanır. David Hilbert, @exr:mcont-hilbert-curve alıştırmasındaki yapıyı bir yıl sonra, iç içe karelerin bir resmiyle verdi [@hilbert1891].

Heinrich Tietze, 1915'te bir metrik uzayın kapalı bir kümesi üzerindeki sürekli bir gerçek fonksiyonun bütün uzaya genişletilebildiğini ispatladı [@tietze1915]. Brouwer ve Lebesgue, Öklid uzayında özel durumları ispatlamıştı. Pavel Urysohn sonradan hem @prop:mcont-urysohn önermesindeki ayıran fonksiyonu hem de Tietze teoremini, ayrık kapalı kümelerin ayrık açık komşuluklara sahip olduğu topolojik uzaylara genişletti. G. H. Hardy, 1916'da @exr:mcont-modulus-compute alıştırmasındaki $W$ fonksiyonu biçimindeki, sonsuz terimli toplamların hiçbir noktada türevi olmadığını ispatladı [@hardy1916].

## Buradan nereye

Bölüm 6, sürekli bir dönüşümün bağlantılı kümeleri bağlantılı kümelere gönderdiğini ispatlar. Bu, metrik uzaylarda ara değer teoremini verir. Bölüm 7, normlu uzaylar arasındaki bir doğrusal dönüşümün ancak ve ancak bir Lipschitz dönüşümü ise sürekli olduğunu gösterir. Bölüm 8, sabiti $1$'den küçük olan Lipschitz dönüşümlerini, yani büzülme dönüşümlerini inceler ve tam bir uzay üzerindeki her birinin tek bir sabit noktası olduğunu ispatlar. Bölüm 9, $[0, 1]$ üzerindeki sürekli fonksiyonların çoğunun hiçbir noktada türevi olmadığını göstermek için Baire teoremini kullanır. Bölüm 10, bir fonksiyon ailesinin tamamı için tek bir süreklilik modülü arar. Bu eş süreklilik, Arzelà ve Ascoli teoreminin koşuludur. Bölüm 14, kompakt bir uzay üzerindeki sürekli fonksiyonlara polinomlarla yaklaşır. G rafındaki topoloji cildi, açık kümelerle verilen biçimi tanım olarak alır ve normal uzaylar için Urysohn lemmasını ve Tietze teoremini ispatlar.

## Başka kitaplar

[@rudin1976, Bölüm 4], metrik uzaylarda sürekliliği ele alır. Kompaktlığı, düzgün sürekliliği ve bağlantılılığı tek bir bölümde işler. [@pugh2015, Bölüm 2] aynı konuları çok sayıda resimle verir. [@tao2016b, Bölüm 2], metrik uzaylar arasındaki sürekli dönüşümler üzerine sonuçları bu kitabın düzeyinde, özenle ispatlar. [@searcoid2006], sürekliliğe ve düzgün sürekliliğe ayrı bölümler ayırır ve çok sayıda örnek verir. [@munkres2000, Bölüm 2], topolojik uzaylarda sürekliliği açık kümelerle tanımlar ve Bölüm 4'te normal uzaylar için Urysohn lemmasını ve Tietze teoremini ispatlar. Mathlib sürekliliği `Continuous` ile ifade eder. $\varepsilon$ ve $\delta$ ile verilen biçim için `Metric.continuous_iff`, dizilerle verilen biçim için `continuous_iff_seqContinuous` vardır. Homeomorfizmalar için `Homeomorph`, kompakt görüntüler ve maksimumlar için `IsCompact.image` ve `IsCompact.exists_isMaxOn`, @thm:mcont-compact-bijection için `Continuous.homeoOfEquivCompactToT2` vardır. Düzgün süreklilik `UniformContinuous` ile ifade edilir ve @thm:mcont-heine-cantor için `CompactSpace.uniformContinuous_of_continuous` vardır. Lipschitz ve Hölder dönüşümleri `LipschitzWith` ve `HolderWith` ile ifade edilir [@mathlib2026].
