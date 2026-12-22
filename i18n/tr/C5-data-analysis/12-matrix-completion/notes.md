---
title: "Notlar"
source: content/C5-data-analysis/12-matrix-completion/notes.md
source_hash: "d130ab54"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

J. von Neumann iz eşitsizliğini 1937'de, matrislerin nükleer normu da içeren üniter değişmez normları üzerine bir makalede ispatladı [@vonneumann1937]. M. Fazel 2002 tarihli tezinde, nükleer normun spektral birim yuvar üzerinde rankın dışbükey zarfı olduğunu ispatladı ve onu en küçük rank problemleri için sezgisel bir yöntem olarak kullandı [@fazel2002]. N. Srebro, J. Rennie ve T. Jaakkola 2004'te, @thm:mcp-variational teoreminin varyasyonel biçiminde, bir puan matrisinin çarpanlarını iz normuyla cezalandırdı [@srebro2005].

E. Candès ve B. Recht 2009'da, nükleer norm minimizasyonunun eşevresiz bir matrisi az sayıda rastgele elemandan tamamladığını ispatladı [@candes2009]. E. Candès ve T. Tao örnek sayısını iyileştirdi ve onun olabilecek en küçüğe yakın olduğunu gösterdi [@candes2010]. B. Recht 2011'de @thm:mcp-recovery teoreminin arkasındaki kısa ispatı verdi [@recht2011]. J.-F. Cai, E. Candès ve Z. Shen tekil değer eşiklemeyi bir tamamlama algoritması olarak [@caicandesshen2010], R. Mazumder, T. Hastie ve R. Tibshirani ise soft-impute'u, cezalardan oluşan yoluyla birlikte tanıttı [@mazumder2010].

2006'dan 2009'a süren Netflix ödülü, yaklaşık 100 milyon puanlık bir matrisin daha iyi bir tamamlanmasını istedi. Kazananlar, Y. Koren, R. Bell ve C. Volinsky'nin anlattığı, alterne en küçük karelerle ve gradyan adımlarıyla uydurulan faktör modelleri kullandı [@koren2009]. E. Candès, X. Li, Y. Ma ve J. Wright 2011'de düşük ranklı bir parça ile seyrek bir parçanın geri kazanılmasını ispatladı [@candes2011]. R. Ge, J. Lee ve T. Ma 2016'da, çarpanlara ayrılmış bir tamamlama probleminin sahte yerel minimumu olmadığını gösterdi [@ge2016].

## Buradan nereye

C12 Makine Öğreniminin Matematiği cildi, puanların faktör modellerini inceler ve çarpanlar üzerindeki gradyan inişinin neden, hiç ceza olmadan, nükleer normu küçük olan çözümler bulduğunu sorar. C26 Rastgele Sayısal Doğrusal Cebir cildi, soft-impute'un büyük tekil değer ayrışımlarını taslaklarla hesaplar. C4 Optimizasyon cildi, bu bölümün kullandığı proksimal operatörleri ve çarpanların alternatif yön yöntemini sağlar.

## Başka kitaplar

M. Wainwright [@wainwright2019], düşük ranklı matrislerin nükleer normla kestirimini, gürültü altında ve rastgele örneklerle hata sınırlarıyla birlikte ele alır. R. Vershynin [@vershynin2018], matris tamamlama için bir sınırı rastgele matrislerin yoğunlaşmasından ispatlar. T. Hastie, R. Tibshirani ve J. Friedman [@hastie2009], tekil değer ayrışımını ve kullanımlarını istatistiksel öğrenmenin öteki yöntemleri arasına yerleştirir.
