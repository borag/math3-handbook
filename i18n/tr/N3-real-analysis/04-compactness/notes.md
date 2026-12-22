---
title: Notlar
source: content/N3-real-analysis/04-compactness/notes.md
source_hash: "222cf2d2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Kompaktlık, fonksiyonlarla ilgili tek bir teoremden doğdu. Kapalı ve sınırlı bir aralıkta sürekli olan bir fonksiyon, orada düzgün süreklidir. Peter Gustav Lejeune Dirichlet bunu 1862 tarihli derslerinde ispatladı. Bu dersler çok daha sonra basıldı [@oconnor2006h]. Eduard Heine 1872'de, gerçek sayıları Cantor'un temel dizilerinden kuran bir makalede bir ispat yayımladı [@heine1872]. İspatı, her noktanın çevresinde küçük bir aralık seçer ve bu aralıklardan sonlu sayıda tanesinin yettiğini gösterir. Sonraki yazarlar bu akıl yürütmede örtü teoremini gördü ve teorem bu yüzden Heine'nin adını taşır.

Émile Borel örtü teoreminin kendisini 1895 tarihli tezinde ifade etti [@borel1895]. Teorem orada, serilerle verilen fonksiyonlar üzerindeki çalışması için bir araç olarak görünür. Borel, kapalı ve sınırlı bir aralığı örten sayılabilir bir açık aralıklar ailesi için teoremi @exr:cpt-borel-countable alıştırmasındaki yöntemle ispatladı. Henri Lebesgue 1904'te, integral üzerine derslerinde teoremi açık aralıkların herhangi bir ailesi için ispatladı [@lebesgue1904]. Bu biçimin kısa bir ispatı, $[a, x]$ aralığının sonlu bir alt örtüsü olan $x$ noktalarının en küçük üst sınırını alır ve bu sınırın $b$ olduğunu gösterir.

Kompakt sözcüğü Maurice Fréchet'ye aittir. Metrik uzaylar teorisini başlatan 1906 tarihli tezinde [@frechet1906], sonsuz alt kümelerinin her birinin bir yığılma noktası olan kümeye kompakt dedi. Bu, @def:cpt-sequentially-compact tanımındaki biçim olan dizisel kompaktlığa yakındır. Felix Hausdorff 1914 tarihli kitabında [@hausdorff1914] tümüyle sınırlı kümeleri ortaya koydu ve bir metrik uzayın ancak ve ancak tam ve tümüyle sınırlı ise kompakt olduğunu orada ispatladı. Açık örtülerle kompaktlık tanımı 1920'lerde standart tanım oldu. O yıllarda topoloji metrik uzayların ötesine geçti ve dizilerle verilen biçim ile örtülerle verilen biçim artık birbiriyle örtüşmüyordu.

Georg Cantor, üçlü tabanda yalnızca 0 ve 2 basamaklarıyla yazılan sayıların kümesini 1883'te [@cantor1883], hiçbir aralık içermeyen mükemmel bir küme örneği olarak tanımladı. Ertesi yıl, kaldırılan her orta üçte birlik parçada sabit olan fonksiyonu kurdu [@cantor1884]. Bölüm 12 bu fonksiyonu Cantor fonksiyonu olarak inceler. Her kompakt metrik uzayın Cantor kümesinin sürekli bir görüntüsü olduğunu söyleyen teorem, 1920'lerde Pavel Alexandroff ve Felix Hausdorff'a aittir. [@kechris1995] bunun modern bir ispatını verir.

## Buradan nereye

Bölüm 5, sürekli bir dönüşümün kompakt kümeleri kompakt kümelere gönderdiğini ispatlar. Böylece kompakt bir uzayda sürekli bir gerçek fonksiyonun bir en büyük ve bir en küçük değeri vardır. Fonksiyon orada, @thm:cpt-lebesgue-number teoremindeki Lebesgue sayısı sayesinde düzgün süreklidir. Bölüm 6, Cantor kümesinin tümüyle bağlantısız olduğunu gösterir. Bölüm 7, bir normlu uzayın kapalı birim yuvarının ancak ve ancak uzay sonlu boyutlu ise kompakt olduğunu ispatlar ve bu, @prop:cpt-l2-ball önermesini açıklar. Bölüm 10, $C[a, b]$ uzayının kompakt kümelerini, @exr:cpt-l2-tails alıştırmasının $\ell^2$ uzayının kompakt kümelerini bulduğu yolla bulan Arzelà ve Ascoli teoremini ispatlar. Ayrıca $\ell^p$ uzayının kompakt kümelerine geri döner. Bölüm 12, Cantor fonksiyonunu @sec:cpt-cantor-set kısmındaki Cantor kümesinden kurar ve Bölüm 13, Cantor kümesinin ölçüsünün sıfır olduğunu gösterir. G rafında, topoloji cildi Tychonoff teoremini kompakt uzayların herhangi bir çarpımı için ispatlar.

## Başka kitaplar

[@rudin1976, Bölüm 2] kompakt kümeleri açık örtülerle tanımlar, $\mathbb{R}^k$ içinde Heine ve Borel teoremini ispatlar ve bölümün sonunda Cantor kümesine yer verir. [@pugh2015, Bölüm 2] metrik uzaylarda kompaktlığın üç biçimini çok sayıda resimle ele alır ve Cantor kümesine uzun bir kısım ayırır. [@tao2016b, Bölüm 1] kompaktlık biçimlerinin denkliğini özenle ispatlar. [@searcoid2006] tümüyle sınırlılık ve kompaktlık için ayrı bölümlere sahiptir ve dizi uzaylarında çok sayıda örnek verir. [@munkres2000, Bölüm 3] genel topolojinin bakış açısını, sonlu kesişim özelliğiyle birlikte verir ve Tychonoff teoremini daha sonraki bir bölümde ispatlar. [@kechris1995, Bölüm 1] son kısımdaki Cantor kümesi sonuçlarını ve Cantor kümesinin kompakt metrik uzaylar arasındaki rolü hakkında çok daha fazlasını ispatlar. Mathlib kompaktlığı `IsCompact` olarak ifade eder; diğer biçimler için `IsSeqCompact` ve `TotallyBounded` vardır. Ana sonuçlar için `isCompact_iff_totallyBounded_isComplete` ve `lebesgue_number_lemma_of_metric`, “proper” uzaylarda Heine ve Borel teoremi için `Metric.isCompact_iff_isClosed_bounded`, çarpımlar için `isCompact_univ_pi`, Cantor kümesi için `cantorSet` bulunur [@mathlib2026].
