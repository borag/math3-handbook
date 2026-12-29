---
title: "Notlar"
source: content/N15-several-complex-variables/05-l2-estimates/notes.md
source_hash: "dbef60ea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

McNeal ve Varolin'in giriş yazısını [@mcnealvarolin2015] izliyoruz. 1940'larda Bochner, bir kısmi integrasyondaki eğrilik teriminden sonuçlar elde eden bir teknik buldu ve Kodaira onu daha da geliştirdi. 1960 dolaylarında bu çalışma çizgisi ile Oka'nın çalışmaları, kısmi diferansiyel denklemlerden gelen bir yöntemde birleşti.

Spencer, $\bar\partial$-Neumann problemini tanımlamıştı. Bu problem, en küçük normlu çözümü ve onun sınıra kadar olan türevlerini sorar. Kohn bunu, Morrey'in çalışmalarının ardından, güçlü sözde dışbükey bölgeler üzerinde çözdü [@kohn1963; @kohn1964]. Kısa bir süre sonra Hörmander [@hormander1965] ve ondan bağımsız olarak Andreotti ile Vesentini ağırlıklı kestirimler buldu. Yöntemin her sözde dışbükey bölge üzerinde işlemesini ağırlıklar sağlar.

Kısım 5.5'teki lemma, Friedrichs'in diferansiyel operatörlerin zayıf ve güçlü genişlemeleri üzerine bir makalesine dayanır [@friedrichs1944]. @exr:dbar-donnelly-fefferman alıştırmasındaki teorem 1980'lerdendir [@donnellyfefferman1983]. Ohsawa ve Takegoshi, bu teoremin tekniğini bir genişletme teoremine uyarladı [@mcnealvarolin2015]; Bölüm 12'nin konusu budur.

## Buradan nereye

Bölüm 6, Levi problemini @thm:dbar-smooth ve @lem:dbar-vanish ile çözer. Bölüm 10, @cor:dbar-local sonucunu Stein manifoldları üzerindeki demetler için kullanır. Bölüm 11'de minimal çözüm, Bergman çekirdeği için kestirimler verir. Bölüm 12 temel özdeşliği bir fonksiyon daha ekleyerek değiştirir ve o zaman holomorf fonksiyonlar bir hiperdüzlemden bir sınırla genişler.

## Bağlantı: sınırsız operatörler

N12'nin diliyle $T T^* + S^* S$, $(0, 1)$-formların uzayında öz-eşlenik bir operatör, sınır koşulu olan bir Laplace operatörüdür. Bir $c \lVert f \rVert^2 \le \lVert T^* f \rVert^2 + \lVert S f \rVert^2$ kestirimi, spektrumunun $[c, \infty)$'un içinde olduğunu söyler. Demek ki sınırlı bir $N$ tersi vardır ve kapalı bir $f$ formu için $u = T^* N f$ minimal çözümdür.

## Bağlantı: enerji yöntemleri

N9'da $- \Delta u = f$'nin bir çözümü, $\int \lvert \nabla u \rvert^2 = \int f u$ özdeşliğinden ve bir Poincaré eşitsizliğinden gelir. Burada pozitif terim, bizim seçtiğimiz bir ağırlığın Levi formudur.

## Başka kitaplar

Hörmander'in kitabı [@hormander1990], üç ağırlıklı ispatı Bölüm IV'te içerir ve bizim ispatımız ona yakındır. Demailly [@demailly2012] teoremi karmaşık manifoldlar üzerinde, üç ağırlık yerine tam metriklerle ispatlar. Başka bir ders kitabı ispatı Krantz'ın kitabındadır [@krantz2001], Bölüm 4.

## Lean

Mathlib'de kapalı operatörler ve tanım kümesi olan operatörler için eşlenikler, `LinearPMap.IsClosed` ve `LinearPMap.adjoint`, ve `LinearPMap.adjoint_isClosed` teoremi vardır [@mathlib2026]. Riesz teoremi `InnerProductSpace.toDual`'dır. Orada formlar üzerinde $\bar\partial$ operatörünü, temel özdeşliği ya da bu bölümün bir kestirimini bulamadık.
