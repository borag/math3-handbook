---
title: "Notlar"
source: content/C5-data-analysis/11-kernel-methods/notes.md
source_hash: "b68344dc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

J. Mercer 1909'da integral denklemlerin çekirdeklerini inceledi ve @thm:krn-mercer teoremindeki açılımı ispatladı [@mercer1909]. I. Schur çarpım teoremini 1911'de ispatladı [@schur1911]; S. Bochner 1932'de kaydırma altında değişmez çekirdekleri ölçülerin Fourier dönüşümleri olarak betimledi [@bochner1932]. Aronszajn'ın aktardığına göre E. H. Moore, 1910'larda genel kümeler üzerinde pozitif tanımlı çekirdekleri geliştirdi [@aronszajn1950]. N. Aronszajn 1950'de yeniden üreten çekirdeklerin teorisini, @thm:krn-moore-aronszajn teoremindeki kuruluşla ve @exr:krn-aronszajn alıştırmasındaki gibi kurallarla bir araya getirdi [@aronszajn1950].

G. Kimeldorf ve G. Wahba 1971'de, düzleştirme spline'larının ve bir RKHS'deki başka cezalı uyumların çekirdek fonksiyonlarının sonlu toplamları olduğunu ispatladı [@kimeldorf1971]. B. Schölkopf, R. Herbrich ve A. Smola 2001'de @thm:krn-representer teoremindeki genel temsilci teoremini ispatladı [@scholkopf2001].

B. Boser, I. Guyon ve V. Vapnik 1992'de maksimal marjinli sınıflandırıcıyı çekirdeklerle birleştirdi [@boser1992]; C. Cortes ve V. Vapnik 1995'te yumuşak marjini ekledi [@cortes1995]. J. Platt 1998'de ardışık minimal optimizasyonu tanıttı [@platt1998]. Aynı yıl B. Schölkopf, A. Smola ve K.-R. Müller çekirdek temel bileşenlerini önerdi [@scholkopf1998]. A. Rahimi ve B. Recht 2007'de rastgele Fourier özniteliklerini tanıttı [@rahimi2007].

## Buradan nereye

C12 Makine Öğreniminin Matematiği cildi, çekirdek makinelerinin test hatasını RKHS'deki normla sınırlar. Bir çekirdeği bir Gauss sürecinin kovaryansı olarak da okur. O zaman çekirdek ridge regresyonu sonsal ortalamayı, $\lambda$ cezası da gürültü varyansını verir.

## Başka kitaplar

B. Schölkopf ve A. Smola [@scholkopf2002] çekirdekleri, destek vektör makinelerini ve çekirdek temel bileşenlerini, karakter dizileri ve çizgeler için birçok çekirdekle birlikte derinlemesine ele alır. A. Berlinet ve C. Thomas-Agnan [@berlinet2004] yeniden üreten çekirdekli Hilbert uzaylarının teorisini ve bunların olasılık ve istatistikteki kullanımını verir. T. Hastie, R. Tibshirani ve J. Friedman [@hastie2009], başlıca örnek olarak düzleştirme spline'larıyla, çekirdek yöntemlerini istatistiksel öğrenmenin öteki yöntemleri arasına yerleştirir.
