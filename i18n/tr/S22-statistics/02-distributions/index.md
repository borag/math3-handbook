---
title: "Bir dağılımı betimlemek"
source: content/S22-statistics/02-distributions/index.md
source_hash: "1efa035d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Old Faithful, Amerika Birleşik Devletleri'ndeki Yellowstone Millî Parkı'nda bulunan bir gayzerdir. Sıcak suyu tekrar tekrar yükseğe fışkırtır ve birçok ziyaretçi onu görmek için bekler. 1 ile 15 Ağustos 1985 arasında bilim insanları her püskürmeden bir sonrakine kadar geçen süreyi kaydetti; toplam 299 püskürme [@azzalini1990]. 299 bekleme süresinin ortalaması 72.3 dakikadır. Öyleyse bir ziyaretçi yaklaşık 72 dakika beklemeye mi hazırlanmalıdır?

::: figure fig:dst-opening {fig=s22-dst-opening width=1}
Old Faithful'ın Ağustos 1985'teki 299 püskürmesinden önceki bekleme süreleri, dakika cinsinden [@azzalini1990]. Her sütunun alanı, kendi grubundaki bekleme sürelerinin yüzdesidir. Kesikli çizgi ortalamadır.
:::

@fig:dst-opening bunun böyle olmadığını gösteriyor. Bekleme süreleri iki küme oluşturuyor: 50-55 dakika civarında kısa beklemeler ve 75-90 dakika civarında uzun beklemeler. Ortalama, beklemelerin daha seyrek olduğu iki kümenin arasında kalıyor. Tek bir sayı bu verileri betimleyemez. Önce dağılımın tamamına bakmalıyız: hangi değerler ortaya çıkıyor ve ne sıklıkta. Bu bölümde bir dağılımı alanlar yüzdeleri gösterecek biçimde çizmeyi, biçimini betimlemeyi ve merkezi için bu biçime uyan bir sayı seçmeyi öğreneceğiz.

::: note {for=teachers}
Bu bölümün büyük kısmı, sözcükler ve resimlerle, S13'ten tanıdıktır. Yeni olanlar yoğunluk ölçeği, ortalama için toplam gösterimi ve ispatlardır. Ortalama denge noktasıdır, çünkü sapmaların toplamı 0'dır. Ortanca ise verilere olan uzaklıkların toplamını en küçük yapar. @fig:dst-shapes dışında resimlerdeki bütün veriler gerçektir ve resimleri çizen programlar her sayıyı hesaplar. Yararlı bir alışkanlık: herhangi bir hesaptan önce öğrencilerden histogramı çizmelerini ve gördüklerini sözcüklerle söylemelerini isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir değişkenin dağılımını bir sıklık tablosundan okumak ve her grubun göreli sıklığını vermek;
2. bir histogramı yoğunluk ölçeğinde, genişlikleri eşit olmayan gruplarla da çizmek ve yüzdeleri alan olarak okumak;
3. bir dağılımın biçimini betimlemek: tepelerini, simetrisini ya da çarpıklığını ve aykırı değerlerini;
4. ortalamayı $\Sigma$ işaretiyle yazmak, ortalamadan olan sapmaların toplamının 0 olduğunu ispatlamak ve ağırlıklı ortalama hesaplamak;
5. ortalama ile ortanca arasında seçim yapmak ve ortancanın verilere olan uzaklıkların toplamını en küçük yaptığını ispatlamak.

## Başlamadan önce

S13'ten [[categorical-data|kategorik]] ve [[numerical-data|nicel]] verilere, [[relative-frequency|göreli sıklıklara]], [[histogram|histograma]] (@def:dph-histogram), [[symmetric-data|simetrik]] ve [[skewed-data|çarpık]] verilere (@def:dph-symmetric), [[data-median|ortancaya]] (@def:mid-median) ve [[outlier|aykırı değere]] ihtiyacınız var. S20'den [[sigma-notation|toplam sembolüne]] (@def:sig-sigma) ve kurallarına ihtiyacınız var. İyi verilerin nereden geldiğini Bölüm 1 açıklar.
