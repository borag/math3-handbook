---
title: "Notlar"
source: content/C6-signal-processing/01-lti-systems/notes.md
source_hash: "1a77bdcd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

N. Wiener, durağan zaman serilerinin ekstrapolasyonu, interpolasyonu ve yumuşatılması üzerine kitabını İkinci Dünya Savaşı sırasında yazdı. Kitap 1942'de gizli bir memorandum olarak dolaştı ve 1949'da basıldı [@wiener1949]. Gürültüyü gidermek için en iyi filtre onun adını taşır ve Bölüm 4 onu türetir.

Uyumlu filtre de o yılların radar çalışmalarından gelir. G. Turin'in 1960 tarihli öğretici makalesi [@turin1960] filtreyi tanımlar, nerede ortaya çıktığını gösterir ve D. O. North'un radarda sinyalin gürültüye oranı üzerine 1943 tarihli bir raporuna gönderme yapar.

R. H. Barker kodlarını 1952'de Londra'da iletişim teorisi üzerine bir sempozyumda anlattı ve makale 1953'te çıktı [@barker1953]. 1961'de R. Turyn ve J. Storer, uzunluğu tek sayı olan bir Barker kodunun en çok 13 işareti olduğunu ispatladı [@turyn1961]. Uzunluğu 1 olan dışında, yalnızca 2, 3, 4, 5, 7, 11 ve 13 uzunlukları için kodlar bilinmektedir. P. Borwein ve M. Mossinghoff [@borwein2014] 2014'te, daha uzun bir kodun $3.9 \cdot 10^{33}$'ten çok işaret gerektireceğini gösterdi. Daha uzun bir kodun var olmadığı bir sanıdır. OpenAI'ın 23 Eylül 2026 tarihli bir ön baskısı bir ispat iddia eder [@openai2026w]. Yazım sırasında hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz.

## Buradan nereye

Bölüm 2 örneklerin arasında neyin kaybolduğunu sorar. Bölüm 3 sonlu bir kaydın dönüşümünü hesaplar. Bölüm 4, ilk engel olarak @fig:ltis-hilbert içindeki aşmayla, frekans yanıtı verilmiş filtreler tasarlar ve beyaz olmayan gürültüyü inceler. Bölüm 5, $e^{i\omega}$'nın yerine bir $z$ karmaşık sayısı koyar ve kararlılığı bir filtrenin kutuplarından okur. Bölüm 6 ve 7 tonların yerine kısa dalga paketleri ve dalgacıklar koyar; bunlar bir şeyin ne zaman olduğunu da bilir.

@thm:ltis-multiplier teoreminin, başka $p$'ler için $\ell^p$ üzerinde sürümleri vardır. Orada $p \ne 2$ olan $1 < p < \infty$ için $m$ üzerinde basit bir koşul bilinmemektedir.

## Başka kitaplar

A. V. Oppenheim ve R. W. Schafer [@oppenheimschafer2010, Bölüm 2 ve 5] bu bölümü, mühendislikten birçok alıştırmayla kapsar. S. Mallat [@mallat2009, Bölüm 2 ve 3] Fourier analizinden başlar ve bizimkilere yakın ispatlar verir.

Mathlib'de [@mathlib2026] bu bölümün analize ait parçaları vardır. $\ell^p$ uzayları `lp`, birim darbe `lp.single`'dır; kendi indisindeki değeri `lp.single_apply_self`'tedir. Geometrik yanıtın toplamı `hasSum_geometric_of_norm_lt_one`'dır ve `summable_geometric_iff_norm_lt_one` bunun ne zaman var olduğunu söyler. Cauchy-Schwarz eşitsizliği `norm_inner_le_norm`'dur.
