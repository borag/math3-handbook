---
title: Notlar
source: content/N24-integral-equations/07-singular-equations/notes.md
source_hash: "d1a330d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

David Hilbert ve Henri Poincaré esas değerli denklemleri neredeyse aynı zamanda inceledi. Yulian Sokhotski'nin 1873 tarihli tezindeki daha eski bir örnek fark edilmeden kaldı [@eomsingular2026]. Poincaré ve Hilbert, bizim bir düzenlileştiriciyle yaptığımız, denklemden bir Fredholm denklemine geçiş adımını da özel durumlarda betimlediler. Fritz Noether bu adıma genel biçimini verdi ve indeksi ortaya koydu [@noether1920f]. Çözülebilirlik üzerine üç teorem onun adını taşır; literatürün bir bölümünde indeksi sonlu olan operatörler de öyledir.

Emmy Noether'in kardeşi olan Noether, Breslau'da profesördü ve bu görevini 1933'te yitirdi. Sovyetler Birliği'ndeki Tomsk'a gitti ve 1937'de tutuklandı. 1941'de kurşuna dizildi. 1988'de Sovyetler Birliği Yüksek Mahkemesi suçlamaların dayanaksız olduğunu açıkladı [@oconnor2016no].

1920'lerin başında Torsten Carleman, bu türden bazı denklemleri holomorf fonksiyonlar için sınır değer problemlerine indirgedi. 1922'de, bir aralık üzerinde $\log|x - t|$ çekirdekli denklemi bir formülle çözdü [@carleman1922]. 1940'larda Sovyetler Birliği'ndeki matematikçiler teoriyi genişletti ve Nikoloz Muskhelishvili'nin monografisi onu Hölder fonksiyonları için bir araya getirdi [@eomsingular2026; @muskhelishvili1977]. F. G. Tricomi 1951'de, bir aralık üzerindeki $T$ operatörü üzerine yazdı [@tricomi1951].

H. Glauert'in ince kanat teorisi üzerine ders kitabı 1926'da çıktı [@glauert1983]. Sonlu kısımlar, Jacques Hadamard'ın kısmi diferansiyel denklemler üzerine derslerinden gelir [@hadamard1923]. Çatlaklar için I. N. Sneddon 1946'da, sabit bir basıncın açtığı bir çatlağın yakınındaki gerilmeyi hesapladı [@sneddon1946]. G. T. Symm 1963'te potansiyel problemlerini, logaritmik bir çekirdekle, sayısal bir bilgisayarda çözdü [@symm1963].

## Buradan nereye

Bölüm 8, $a$ ve $b$ fonksiyonken $a\varphi + bS\varphi = f$'nin çözümlerini bir formülle bulur (@thm:rhpr-dominant). O zaman $\dim \ker A - \dim \ker A^{\mathsf T}$ sayısı $\frac{a - b}{a + b}$'nin dolanım sayısıdır. @thm:siec-fredholm içinde yalnızca sonlu olduğunu biliyoruz. Bölüm 11 onu yeni bir yolla, Toeplitz operatörlerinin indeksinden yeniden bulur ve denklem sistemlerine genişletir.

Bölüm 9, bir ucu olan yarı doğru üzerindeki denklemleri ele alır. Orada da kaç çözüm olduğunu uçtaki davranış belirler.

Bölüm 12, Symm denklemini kapalı eğriler üzerinde, @thm:siec-symm-curve teoreminin ispatının kullandığı, logaritmanın ayrışımıyla, bir programla çözer.

Mekanikte aynı operatörler iki esnek cismin değmesi için ortaya çıkar [@johnson1985]. Logaritmik ve hipertekil denklem, ince bir perdeyle karşılaşan dalgaları da betimler [@stephanwendland1984]. Sonlu Hilbert dönüşümü, tarayıcı vücudun yalnızca bir parçasını gördüğünde X ışını tomografisinde ortaya çıkar [@noo2004].

## Başka kitaplar

[@muskhelishvili1977] içinde, kapalı eğriler ve yaylar üzerinde Hölder fonksiyonları için teori vardır. [@kress2014], kapalı eğriler üzerindeki denklemlerin, kompakt operatörler ve indeksle, kısa bir anlatımını verir. [@glauert1983] kanat teorisini az matematikle açıklar. Komütatörler ve BMO ile VMO uzayları için N13'e bakın.

Mathlib'de [@mathlib2026] `ContinuousLinearMap.IsFredholm`, @thm:siec-fredholm içindeki özelliktir. Chebyshev polinomları `Polynomial.Chebyshev.T` ve `Polynomial.Chebyshev.U`'dur ve `Polynomial.Chebyshev.T_real_cos`, $T_n(\cos\theta) = \cos n\theta$ formülüdür. Mathlib'de bir aralık üzerinde esas değerler, sonlu kısım integralleri ve $S$ operatörü yoktur.
