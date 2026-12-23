---
title: "Notlar"
source: content/G13-schemes/03-schemes-and-gluing/notes.md
source_hash: "8e29e7d2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Weil'in, sabit tutulan hiçbir projektif uzayın içinde olmayan varyetelere ihtiyacı vardı. 1946'da soyut varyeteleri, koordinat değişimi kurallarıyla, afin parçalardan bir araya getirdi [@weil1946]. Serre 1955'te parçalara bir fonksiyon demeti verdi ve kohomoloji, her karakteristikteki cebirsel kapalı cisimler üzerindeki varyeteler için bir araç oldu [@serre1955]. Aynı yıl Chevalley, *schéma* sözcüğünü bir fonksiyon cismindeki yerel halkaların bir topluluğu için kullandı [@chevalley1955b].

Grothendieck parça olarak bütün değişmeli halkaları aldı [@grothendieck1960]. Onun ilk baskısında bir *préschéma*, bizim şema dediğimiz şeydir, bir *schéma* ise ayrılmış olandır. Sonra daha kısa olan sözcük kazandı. Boş olmayan kuazi kompakt bir şemanın her zaman bir kapalı noktası vardır. Schwede, kapalı noktası olmayan bir şemayı yapıştırmayla kurar [@schwede2005], @exr:schm-no-closed-point ise bir değerleme halkasının spektrumunda böyle bir şema bulur.

## Buradan nereye

Bölüm 4 bir taban üzerindeki şemalarla çalışır ve çarpımlar kurar. Bölüm 6 iki orijinli doğruyu dışlar. Bölüm 7, $\mathbb{P}^n_A$'yı bir dereceli halkadan kurar ve has olduğunu gösterir. Bölüm 9, $\mathbb{P}^n$'ye giden morfizmaları doğru demetleriyle betimler; bu, @thm:schm-local-points teoreminin genel halkalar üzerinde geçersiz olmasını giderir. Bölüm 12, bir şemayı bütün halkalardaki noktalarıyla betimler. @thm:schm-varieties teoreminin varyeteleri G7'nin Bölüm 12'sinde, topolojileri A7'nin Bölüm 1'indedir.

Mathlib'de [@mathlib2026] yapıştırma verisi `AlgebraicGeometry.Scheme.GlueData`'dır. @sec:schm-local-properties kısmının özellikleri `AlgebraicGeometry.IsReduced`, `AlgebraicGeometry.IsIntegral` ve `AlgebraicGeometry.IsLocallyNoetherian` sınıflarıdır, fonksiyon cismi ise `AlgebraicGeometry.Scheme.functionField`'dır. @lem:schm-qcqs lemmasının son iddiası `AlgebraicGeometry.isLocalization_basicOpen_of_qcqs`'dir.

## Başka kitaplar

Hartshorne şemaları ve ilk özelliklerini Bölüm II, Kısım 2 ve 3'te ele alır [@hartshorne1977]. Vakil'de afin iletişim lemması bu adla, birçok alıştırmayla vardır [@vakil2025]. Görtz ve Wedhorn noktalar funktörünü erken inceler ve varyeteleri kitaplarının Bölüm 3'ünde şema olarak ele alır [@gortzwedhorn2010]. Eisenbud ve Harris, $\mathbb{Z}$ üzerindeki şemaları çizer [@eisenbudharris2000].
