---
title: "Temel bileşenler ve Eckart-Young-Mirsky teoremi"
source: content/C5-data-analysis/03-pca/index.md
source_hash: "1a1e219d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:eym-opening, her biri 64 gri düzeyinden oluşan bir vektör olan 1797 el yazısı rakam görüntüsünü düzlemde noktalar olarak çizer. Her görüntü için iki sayı, sıfırları aşağıya, dörtleri sağa, birleri ve yedileri yukarıya yerleştirir.

::: figure fig:eym-opening {fig=c5-eym-opening width=0.9}
@sec:eym-opening kısmındaki 1797 rakam, ilk iki temel skorları $z_1$ ve $z_2$ üzerinde; her rakam için bir renk ve bir işaret, skorlarının ortalamasında da rakamın kendisi vardır. İki bileşen varyansın $\%14.89$'unu ve $\%13.62$'sini, birlikte $\%28.51$'ini tutar. Sıfırların ortalama skorları $(2.0, -21.1)$, dörtlerinki $(22.3, 0.6)$'dır. Bu iki skor üzerinde görüntülerin $\%61.77$'sinin en yakın olduğu ortalama kendi sınıfınınkidir. 13 skor üzerinde bu pay $\%89.26$, 64'ünün hepsi üzerinde $\%90.48$'dir.
:::

Bu iki sayı, A1 Bölüm 14'ün ilk iki temel skorudur. Bu bölüm temel bileşenleri doğrusal cebirin bir aracından bir veri analizi yöntemine dönüştürür. Onları merkezlenmiş verinin tekil değer ayrışımıyla hesaplar, kaçının tutulacağını sorar ve her üniter değişmez normda düşük ranklı en iyi yaklaşımı verdiklerini ispatlar. Bu son sonuç, bölümün dönüm noktası olan Eckart-Young-Mirsky teoremidir.

İspat üç adım kullanır. İlk olarak, üniter değişmez bir norm, tekil değerlerin simetrik bir ayar fonksiyonudur. Sonra, bir ayar fonksiyonu elemanlarının mutlak değerleriyle birlikte büyür. Son olarak, Weyl eşitsizliği $A - B$'nin tekil değerlerini $A$'nınkilerle karşılaştırır. Bölüm bundan sonra örneklem doğrultularının gerçek doğrultulardan ne kadar uzak olabileceğini sorar. Ayrıca yalnızca uzaklıklarının tablosu bilinen noktaları yerleştirir ve biplot, olasılıksal bir model ve temel bileşenlerin tek bir aykırı değer karşısındaki başarısızlığıyla biter.

Programlar `examples/C5/pca/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir veri matrisinin skorlarını ve yüklerini merkezlenmiş verinin indirgenmiş tekil değer ayrışımıyla hesaplamak ve bir programın örneklem kovaryansını neden oluşturmadığını söylemek;
- bileşenlerin sayısını varyansın payıyla, yamaç birikinti grafiğiyle, Kaiser kuralıyla ve paralel analizle seçmek;
- Eckart-Young-Mirsky teoremini her üniter değişmez normda, en iyi yaklaşımın tekliğini de Frobenius normunda ifade edip ispatlamak;
- örneklemin temel alt uzayları ile gerçek temel alt uzaylar arasındaki açıyı özdeğer boşluğuyla sınırlamak;
- bir uzaklık matrisinin noktalardan gelip gelmediğine karar vermek ve noktaları klasik ölçeklemeyle yerleştirmek;
- bir biplot çizip okumak, temel bileşenlerin olasılıksal modelini ifade etmek ve tek bir aykırı değerin etkisini göstermek.

## Ön koşullar

A1'den [[data-matrix|veri matrisini]], [[centred-data|merkezlenmiş veriyi]] ve [[sample-covariance|örneklem kovaryansını]], [[principal-direction|temel doğrultuları]] ve [[principal-score|skorları]] (@def:principal-direction, @def:principal-score), [[explained-variance|açıklanan varyansı]] (@def:explained-variance) ve Bölüm 14'ün üç teoremini (@thm:pca-variance, @thm:pca-svd, @thm:best-subspace) bilmeniz gerekir. Ayrıca [[svd|tekil değer ayrışımını]], tekil değerlerden gelen normları (@thm:norm-sigma), Eckart ve Young teoremini (@thm:eckart-young) ve Weyl eşitsizliğini (@lem:weyl-singular) bilmeniz gerekir. A2'den Courant ve Fischer teoremini (@thm:man-courant-fischer) ve simetrik matrisler için Weyl teoremini (@cor:man-weyl) bilmeniz gerekir. C3'ten [[unitarily-invariant-norm|üniter değişmez normları]] (@def:cond-unitarily-invariant), [[schatten-norm|Schatten]] ve [[ky-fan-norm|Ky Fan normlarını]] (@def:cond-schatten), [[truncated-svd|kesik tekil değer ayrışımını]] (@eq:svdc-ak), Mirsky teoremini (@thm:svdc-mirsky) ve Davis ve Kahan teoremini (@thm:ept-davis-kahan) bilmeniz gerekir. P2'den [[multivariate-normal-distribution|çok değişkenli normal dağılımı]], [[maximum-likelihood-estimator|en çok olabilirlik kestiricisini]] ve [[bootstrap|bootstrap'ı]] bilmeniz gerekir. Bu ciltteki Bölüm 1, veri kümelerini, standartlaştırılmış veriyi ve $J$ merkezleme matrisini verir.
