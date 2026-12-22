---
title: Notlar
source: content/F7-type-theory/11-identity-types/notes.md
source_hash: "15e20f76"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Martin-Löf, özdeşlik tipini eleyicisiyle birlikte 1973 tarihli predikatif tip teorisinde verdi [@martinlof1975]. 1980 tarihli dersler genişlemeli biçimi kullandı. Bu biçimde bir denklemin ispatını tanımsal eşitliğe çeviren bir kural vardır [@martinlof1984]. Streicher, K aksiyomunu 1993 tarihli habilitasyon tezinde ortaya koydu. Hofmann ve Streicher grupoit modelini kurdu ve böylece UIP'nin içlemsel kurallardan çıkmadığını gösterdi [@hofmann1998]. Hofmann'ın tezi, içlemsel teorinin genişlemeli tip teorisinin ne kadarına ulaşabildiğini inceledi [@hofmann1997]. Hedberg, UIP'yi eşitliği karar verilebilir olan tipler için ispatladı [@hedberg1998].

Awodey ve Warren, özdeşlik tiplerini model kategorilerin homotopi teorisinde okudu [@awodey2009]. Lumsdaine ve ondan bağımsız olarak van den Berg ile Garner, her tipin zayıf bir ∞-grupoit olduğunu ispatladı [@lumsdaine2010; @vandenberg2011]. Voevodsky, univalence aksiyomunu önerdi ve simpleksel kümelerde, Kapulkin ile Lumsdaine'in yazıya döktüğü modeli kurdu [@kapulkin2021]. Institute for Advanced Study'de 2012 ve 2013 yıllarındaki univalent temeller özel yılı, HoTT kitabını ortaya çıkardı [@hottbook2013]. Cohen, Coquand, Huber ve Mörtberg, univalence'ın bir teorem olduğu kübik tip teorisini verdi [@cohen2018]. Ahrens, Kapulkin ve Shulman, univalent kategoriler teorisini kurdu [@ahrens2015].

## Buradan nereye

Bölüm 12, Lean'in üç aksiyomunu okur: `propext`, `Quot.sound` ve `Classical.choice`. Kısım 11.7'deki teoremin ispatındaki argüman bu üçünün hiçbirini kullanmadığı hâlde, `#print axioms` üçünü de listeler. F11 Homotopi Tip Teorisi, bu bölümdeki özdeşlik tipinden, h-düzeylerinden ve univalence aksiyomundan başlar ve üstüne yüksek tümevarımsal tipleri ekler. Bu bölümün Lean tarafı, Bölüm 10'daki iki kurala dayanır: `Eq`'in `Prop`'tan her sıraya eleme yapmasını sağlayan kural ve UIP'yi veren ispat ilgisizliği.

## Başka kitaplar

[@hottbook2013] standart metindir: Bölüm 1'i kuralları ve yol tümevarımını, Bölüm 2'si grupoit yapısını ve taşımayı, Bölüm 4'ü ise denkliğin tanımlarını verir. [@martinlof1984] kuralları genişlemeli biçimde verir, [@hofmann1997] ise içlemsel ve genişlemeli teorileri karşılaştırır.
