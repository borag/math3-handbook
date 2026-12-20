---
title: Notlar
source: content/N3-real-analysis/02-open-closed/notes.md
source_hash: "5fcf6d91"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Yığılma noktaları açık kümelerden önce geldi. 1872'de Georg Cantor, bir trigonometrik serinin tekliğini yitirmeden yakınsamayabileceği noktaları inceledi [@cantor1872]. Bunun için, bir sayı kümesinin bir noktasını, çevresindeki her aralık kümenin sonsuz çoklukta noktasını içerdiğinde kümenin yığılma noktası diye adlandırdı; bu, @prop:mtop-limit-point-sequence içindeki gibidir. Ayrıca yığılma noktalarının $A'$ türev kümesini, sonra da $A''$, $A'''$ diye devam eden türev kümelerini oluşturdu; bu, @exr:mtop-derived-sets içindeki gibidir. Teklik teoremi, bir türev kümesi boş olan istisna kümelerine izin veriyordu.

Cantor bu kümelere, nokta kümeleri üzerine yazdığı bir makale dizisinde yeniden döndü. Dizinin 1883'te yayımlanan kısmında türev kümesine eşit olan kümelere mükemmel küme adını verdi [@cantor1883]. Ayrıca bir türev kümesinin bir mükemmel küme ile bir sayılabilir kümeye ayrıldığını ileri sürdü. Ivar Bendixson, aynı yıl basılan bir mektubunda, sayılamaz her kapalı kümenin bir mükemmel küme ile bir sayılabilir kümenin birleşimi olduğunu ispatladı [@bendixson1883]. Bu, @exr:mtop-cantor-bendixson içindeki teoremdir. 1884'te Cantor, tüm yığılma noktalarını içeren bir kümeyi kapalı küme olarak tanımladı [@cantor1884b] ve boş olmayan bir mükemmel kümenin doğru kadar çok noktası olduğunu ispatladı [@cantor1884]; bu, @exr:mtop-perfect-uncountable ile verilen sonuçtur.

Açık kümeler daha sonra geldi. Henri Lebesgue, 1902 tarihli tezinde bunları doğru ve uzay üzerindeki kümelerin ölçüsü için kullandı [@lebesgue1902]. Maurice Fréchet, uzaklıklı soyut uzaylar üzerine 1906 tarihli tezinde yığılma noktalarını ve kapalı kümeleri orada tanımladı [@frechet1906]. Ayrıca, yığılma noktaları uzayı dolduran sayılabilir bir kümesi olan bir uzaya ayrılabilir uzay dedi; bu, @def:mtop-separable tanımına yakındır. 1914'te Felix Hausdorff uzaylarını komşuluklardan kurdu [@hausdorff1914]. Bu uzaylarda açık kümeleri tanımladı ve açık kümelerin bir birleşiminin ve sonlu bir kesişiminin açık olduğunu ispatladı; bu, @thm:mtop-open-set-algebra içindeki gibidir. Sonraki yazarlar bu kuralları bir topolojinin aksiyomları olarak aldı. Gregory Moore, açık kümelerin topolojinin temeline nasıl dönüştüğünün izini sürer [@moore2008].

## Buradan nereye

Bölüm 3, terimleri birbirine yaklaşan bir dizinin ne zaman limiti olduğunu sorar ve bir metrik uzayın tamlamasını kurar. Bölüm 4, her dizisinin yakınsak bir alt dizisi olan kümeleri inceler ve $\ell^\infty$ ile $C[0, 1]$ içindeki kapalı sınırlı kümelerin bu özelliği taşımayabileceğini gösterir. Bölüm 5, sürekli dönüşümleri açık kümelerle ve dizilerle tanımlar. Bölüm 6, bağlantılılığı tanımlamak için bir alt uzayda hem açık hem kapalı olan kümeleri kullanır. Yoğun kümeler Bölüm 9'da geri döner; orada Baire teoremi, tam bir metrik uzayın içi boş olan kapalı kümelerin sayılabilir bir birleşimi olmadığını söyler. Bölüm 13, doğrunun açık kümelerini aralıkların sayılabilir birleşimleri olarak ölçer; bu, @exr:mtop-open-sets-of-r içindeki gibidir. G1, @thm:mtop-open-set-algebra içindeki kuralları bir topolojinin aksiyomları olarak alır. Ayrılabilir tam metrik uzaylar, yani Polonya uzayları, betimleyici kümeler teorisinin zeminidir [@kechris1995].

## Başka kitaplar

[@rudin1976, Bölüm 2], yığılma noktalarını, kapalı kümeleri ve yoğun kümeleri birkaç sayfada tanımlar; ana araç türev kümesidir. [@pugh2015, Bölüm 2], açık ve kapalı kümelerin birçok resmini verir ve bu bölümün sonuçlarını dizilerle ispatlar. [@tao2016b, Bölüm 1], her adımı özenle ispatlar ve göreli açık kümeleri eksiksiz ele alır. [@searcoid2006], açık kümelere, kapanışlara ve ayrılabilir uzaylara bütün bölümler ayırır. [@kechris1995, Bölüm 1], Cantor-Bendixson teoremini ispatlar ve Polonya uzaylarını inceler. Mathlib bu sonuçları `MetricSpace` sınıfına sahip bir tip için `IsOpen`, `IsClosed`, `closure`, `interior`, `frontier`, `Dense` ve `TopologicalSpace.SeparableSpace` ile ifade eder [@mathlib2026].
