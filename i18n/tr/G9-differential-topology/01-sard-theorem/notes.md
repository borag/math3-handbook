---
title: Notlar
source: content/G9-differential-topology/01-sard-theorem/notes.md
source_hash: "b1c718a0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

A. P. Morse teoremi 1939'da fonksiyonlar için [@morse1939], Sard ise 1942'de $\mathbb{R}^n$ uzayına giden dönüşümler için ispatladı [@sard1942]. @lem:msrd-flat için verdiğimiz ispat Norton'ı izler. Norton bu ispatı, bir kritik kümenin Hausdorff boyutunu fonksiyonun pürüzsüzlüğüyle karşılaştırmak için kullandı [@norton1986]. Bates ve Moreira, son türevleri bir Lipschitz ya da bir Hölder koşulunu sağlayan dönüşümler için sürümler verdi [@bates1993; @moreira2001].

Whitney soyut manifoldları 1936'da $\mathbb{R}^{2n+1}$ içine kapalı kümeler olarak [@whitney1936], 1944'te de $\mathbb{R}^{2n}$ içine gömdü [@whitney1944].

## Buradan nereye

Bölüm 2, regüler değerleri dönüşüm aileleri için kullanır. Bölüm 3 ve 4, @thm:msrd-preimage-boundary teoremini homotopiler ve derece için kullanır. Morse teorisi @prop:msrd-sublevel ile başlar. Sonsuz boyutta Lebesgue ölçüsü yoktur. Smale, Sard teoreminin Banach manifoldları arasındaki Fredholm dönüşümleri için bir biçimini ispatladı; bu biçimde kritik değerler birinci kategoriden bir küme oluşturur [@smale1965b].

Mathlib [@mathlib2026], teoremin $m = n$ durumunu `MeasureTheory.addHaar_image_eq_zero_of_det_fderivWithin_eq_zero` adıyla, kompakt bir manifoldun bir $\mathbb{R}^N$ içine gömülmesini de `exists_embedding_euclidean_of_compact` adıyla içerir. `ContDiffPointwiseHolderAt` sınıfı, @exr:msrd-hoelder alıştırmasındaki gibi fonksiyonlar için yapılmıştır. Orada ne @lem:msrd-flat ne de @thm:msrd-morse-sard ifadesini bulduk.

## Başka kitaplar

Milnor'ın kısa kitabı, Kısım 2 ve 3'te pürüzsüz dönüşümler için Sard teoremini ve ters görüntü olarak sınırı olan manifoldları ispatlarıyla ele alır [@milnor1965]. Hirsch'in kitabında, bu bölümün teoremini de içeren, transversallik üzerine bir bölüm vardır [@hirsch1976, Bölüm 3]. Guillemin ve Pollack Öklid uzayındaki manifoldlarla çalışır ve gömme teoremi kitaplarında Bölüm 1'de yer alır [@guillemin1974, Bölüm 1].
