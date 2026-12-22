---
title: "Notlar"
source: content/C5-data-analysis/05-classification/notes.md
source_hash: "e05c5203"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

R. A. Fisher doğrusal diskriminantı 1936'da, iris çiçeklerinin dört ölçümü üzerinde, iki türü içlerindeki yayılıma göre en iyi ayıran yön olarak tanıttı [@fisher1936]. D. R. Cox ikili bir yanıt için lojistik modeli 1958'de önerdi ve en çok olabilirlikle uydurdu [@cox1958]. J. A. Nelder ve R. W. M. Wedderburn onu 1972'de, hepsi yinelemeli yeniden ağırlıklandırılmış en küçük karelerin tek bir algoritmasıyla uydurulan genelleştirilmiş doğrusal modeller arasına koydu [@nelder1972]. A. Albert ve J. A. Anderson 1984'te tam ve yarı tam ayrılmayı betimledi ve @thm:clf-logistic-existence teoremini ispatladı [@albert1984].

E. Fix ve J. L. Hodges en yakın komşu kurallarını 1951'de ABD Hava Kuvvetleri için bir raporda önerdi. $k$, $n$ ile büyüdüğünde ve $k / n$ 0'a yakınsadığında k-NN kuralının tutarlı olduğunu ispatladılar [@fix1951]. T. Cover ve P. Hart, @prop:clf-cover-hart önermesindeki sınırı 1967'de ispatladı [@cover1967]. ROC eğrileri 1950'lerde radardan ve sinyal algılamadan geldi. J. A. Hanley ve B. J. McNeil 1982'de tıp okurlarına, eğrinin altındaki alanın bir ikilinin doğru sıralanma olasılığı olduğunu, bir standart hatayla birlikte gösterdi [@hanley1982]. W. N. Street, W. H. Wolberg ve O. L. Mangasarian tümörlerin hücre çekirdeklerini dijital görüntülerden ölçtü [@street1993].

## Buradan nereye

Sonraki bölüm $\lambda$ cezasını ve $k$ sayısını çapraz doğrulamayla seçer. Bu ciltteki Bölüm 11, çekirdeklerle ve destek vektör makinesiyle eğri sınırlar kurar. C12 Makine Öğreniminin Matematiği cildi, bir sınıflandırıcının test hatasını eğitim hatası ve kural sınıfının büyüklüğüyle sınırlar. Oradaki sinir ağları @def:clf-softmax tanımındaki softmax fonksiyonuyla biter.

## Başka kitaplar

T. Hastie, R. Tibshirani ve J. Friedman [@hastie2009] diskriminant analizini, lojistik regresyonu ve en yakın komşuları yan yana, birçok veri kümesiyle ele alır. C. M. Bishop [@bishop2006] sınıflandırmaya, üretici ve ayırt edici modellerle, olasılıksal bakışı verir. L. Devroye, L. Györfi ve G. Lugosi [@devroye1996] teoriyi ispatlar: Bayes hatası, en yakın komşu kurallarının tutarlılığı ve her kuralın hatası üzerinde sınırlar.
