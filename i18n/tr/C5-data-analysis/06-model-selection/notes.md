---
title: "Notlar"
source: content/C5-data-analysis/06-model-selection/notes.md
source_hash: "1e201795"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

M. Stone 1974'te çapraz doğrulamayı, hem bir öngörücü seçmek hem de onu değerlendirmek için bir yöntem hâline getirdi [@stone1974]. C. Mallows, $C_p$ istatistiğini 1960'lardan beri açıklayıcı değişkenlerin alt kümelerini karşılaştırmak için kullanıyordu ve onu anlatan yazısını 1973'te yayımladı [@mallows1973].

H. Akaike ölçütünü 1974'te Kullback-Leibler ıraksamasından, uydurulmuş bir modelin yeni veri üzerindeki beklenen log-olabilirliğinin bir kestirimi olarak türetti [@akaike1974]. G. Schwarz BIC'yi 1978'de, büyük örneklemler için bir Bayes çözümünün baş terimleri olarak, $\log n$ ile büyüyen bir cezayla türetti [@schwarz1978].

P. Craven ve G. Wahba genelleştirilmiş çapraz doğrulamayı 1979'da bir düzleştirme spline'ının ağırlığını seçmek için tanıttı ve büyük örneklemler için en iyi ağırlığa yakın olduğunu ispatladı [@craven1979]. Aynı yıl G. Golub, M. Heath ve G. Wahba onu ridge regresyonu için kullandı ve verinin bir dönmesinden sonraki birini dışarıda bırakan hata olduğunu gösterdi [@golub1979].

B. Efron bootstrap'i 1979'da tanıttı [@efron1979]. 1983'te onu bir öngörü kuralının hata oranına uyguladı ve .632 kestiricisini önerdi [@efron1983]. 1986'da iyimserliği bir kovaryanslar toplamı olarak yazdı [@efron1986], 2004'te ise bu kovaryans cezalarını çapraz doğrulamayla karşılaştırdı [@efron2004b]. 1997'de R. Tibshirani ile birlikte .632+ kestiricisini önerdi [@efron1997].

C. Ambroise ve G. McLachlan 2002'de, gen ifadesi verileri üzerindeki sınıflandırıcıların yayımlanmış hata oranlarının fazla küçük olduğunu gösterdi, çünkü genler çapraz doğrulamadan önce bütün dokular üzerinde seçilmişti [@ambroise2002].

## Buradan nereye

Karışım modelleri üzerine olan Bölüm 8, bileşenlerin sayısını BIC ile seçer. Fazla sayıda bileşeni olan bir karışım, @thm:msel-bic-consistent teoreminin düzenlilik koşullarının bozulduğu yerde, büyük modelin sınırında bulunur; dolayısıyla teorem bu kullanımı kapsamaz. Bölüm 11'deki çekirdek ridge regresyonu doğrusal bir düzleştiricidir, bu yüzden @thm:msel-smoother-loocv ve GCV ona uygulanır. Bölüm 12, nükleer normun ağırlığını seçmek için bir matrisin gözlenmiş elemanlarını dışarıda tutar.

Bölüm 5'in sınıflandırması için aynı fikirler, kayıp olarak hata oranıyla geçerlidir.

## Başka kitaplar

T. Hastie, R. Tibshirani ve J. Friedman bu bölümün bütün yöntemlerini, model değerlendirme ve seçme üzerine olan bölümlerinde ele alır [@hastie2009]. Ayrıca @sec:msel-pitfalls kısmındakine benzer, gürültü üzerinde bir seçim örneği verirler.
