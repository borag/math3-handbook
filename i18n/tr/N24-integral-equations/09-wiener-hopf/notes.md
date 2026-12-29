---
title: Notlar
source: content/N24-integral-equations/09-wiener-hopf/notes.md
source_hash: "f265ffab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Milne denklemi genel teoriden eskidir. 1921'de Edward Milne, bir yıldızın dış katmanlarındaki sıcaklığı inceledi [@milne1921]. On yıl sonra Norbert Wiener ve Eberhard Hopf, tekil integral denklemlerinin bir sınıfı üzerine on bir sayfalık bir makale yayımladı [@wienerhopf1931]. Wiener stokastik süreçler, Hopf ise yıldızlardaki ışınım dengesi üzerine çalışıyordu [@kisil2021]. Yarı doğru üzerindeki denklemin, çarpanlara ayırma fikrini de içeren ilk incelemeleri onlarındır [@eomwienerhopfequation2026]. Hopf'un 1934 tarihli kitabı ışınım üzerinedir [@hopf1934]. Bu Hopf, Hopf liflenmesinin Heinz Hopf'u değildir.

Vladimir Fock, 1944 tarihli bir makalede, üstel olarak azalan çift çekirdekleri inceledi [@eomwienerhopfequation2026]. @sec:whop-krein kısmındaki teorem, Mark Krein'in 1958'de Rusça ve 1962'de İngilizce çıkan uzun makalesindendir [@krein1962]. Makale, denklemi aynı anda birçok fonksiyon uzayında ele alır [@eomwienerhopfequation2026]. Dolanım sayısı kolayca unutulur. Encyclopedia of Mathematics'in yöntem üzerine maddesi çarpanlara ayırmayı önce onsuz ifade eder ve alttaki bir yorum bunu düzeltir [@eomwienerhopf2026].

Teknik, sınır değer problemlerine de geçti. Ben Noble'ın bu konudaki kitabı 1958 tarihlidir [@noble1958]. Bu türden bir problemi, bir yarı düzlemin neden olduğu kırınımı, Arnold Sommerfeld çok daha önce, 1896'da, başka bir yöntemle çözdü [@sommerfeld1896; @merzon2021]. Frank Spitzer rastgele yürüyüşler için özdeşliğini 1956'da buldu [@spitzer1956]. Bir yıl sonra, çekirdeği bir olasılık yoğunluğu olan Wiener-Hopf denklemi üzerine bir makale yayımladı [@spitzer1957]. @sec:whop-finite-section kısmındaki kesilmiş denklemler, Israel Gohberg ve Israel Feldman'ın kitabının ana konularındandır [@gohbergfeldman1974].

## Buradan nereye

Bölüm 10 ayrık biçimi içerir. $k(x - y)$ fonksiyonu sonsuz satırlı bir $(a_{j-k})$ matrisine, yarı doğru 0, 1, 2, ... sayılarına, çarpanlar ise $z$'nin ve $\frac1z$'nin kuvvet serilerine dönüşür. @sec:tplz-strong-szego kesilmiş matrislerin determinantlarını inceler.

Bölüm 11, $-\kappa$ indeksini, yalnızca sürekli olan semboller için yeniden bulur. Orada @lem:whop-approximation yaklaşımı gerekmez, çünkü $L^2$ üzerinde sembolü küçük olan bir operatörün normu küçüktür. O bölümün son kısımlarında indeks, indeks teoremleri arasındaki yerini alır.

Sembol bir matrisse çarpanlara ayırmanın, @sec:rhpr-matrix kısmındaki gibi, kısmi indeksleri vardır ve genel olarak çarpanları veren, logaritmalı bir formül bilinmez. [@kisil2021] derleme makalesi bu durum için yaklaşık yöntemleri ve birçok uygulamayı betimler.

## Başka kitaplar

[@gohbergfeldman1974] bu bölüm ve onun ayrık biçimi üzerine bir monografidir. [@bottchersilbermann2006], Wiener-Hopf integral operatörleri üzerine bir bölüm içerir ve Bölüm 7'si sonlu kesitler üzerinedir. [@noble1958], kısmi diferansiyel denklemler için teknik üzerine bir kitaptır. [@paleywiener1934] ve [@muskhelishvili1977], bu bölümün iki aracı, yani bir yarı düzlemdeki Fourier dönüşümü ve sıçrama problemi için klasik kaynaklardır. Milne denklemi ve fiziği için [@hopf1934] kitabına ve [@rutten2003] ders notlarına bakın. Rastgele yürüyüşler için [@feller1971] kitabına bakın.

Mathlib'de [@mathlib2026] `MeasureTheory.convolution` evrişimdir ve `Real.fourier_mul_convolution_eq`, Fourier dönüşümünün onu bir çarpıma dönüştürdüğünü söyler. @thm:whop-wiener içindeki, karakterlerden ters elemanlara geçiş adımı `WeakDual.CharacterSpace.exists_apply_eq_zero`'dır. Liouville teoremi `Differentiable.apply_eq_apply_of_bounded`'dır ve `ContinuousLinearMap.IsFredholm` Fredholm operatörlerini tanımlar. Mathlib'de Wiener-Hopf çarpanlara ayırması ve yarı doğru üzerinde Krein teoremi yoktur.
