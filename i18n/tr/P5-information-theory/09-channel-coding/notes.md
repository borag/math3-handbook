---
title: Notlar
source: content/P5-information-theory/09-channel-coding/notes.md
source_hash: "c63f6d8f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Claude Shannon teoremi 1948'de gürültülü kanallar için ifade etti [@shannon1948]. Hatanın, kod kelimelerinin rastgele bir seçimi üzerindeki ortalamasını alır. Sonra, $\varepsilon$'un altındaki bir ortalamanın, kümenin en az bir sayısını $\varepsilon$'un altında olmaya zorladığını belirtir. İspatının iyi kodların varlığını gösterdiğini ve onları kurmadığını da açıkça söyler. Konuya 1957 tarihli bir makalede geri döndü [@shannon1957].

A. Feinstein 1954'te başka bir ispat yayımladı [@feinstein1954]. Yury Polyanskiy ve Yihong Wu, en büyük hatayı denetleyen @exr:ccth-feinstein alıştırmasındaki açgözlü seçim için onun adını verir [@polyanskiywu2025]. Rastgele $uG$ kodları için Peter Elias'ın adını verirler. Elias'ın 1957 tarihli bir raporu, kısa bir listeyle cevap veren çözücüler hakkındadır [@elias1957].

Robert Gallager'ın kısa ispatı 1965'te yayımlandı [@gallager1965]. Shannon, Gallager ve Elwyn Berlekamp 1967 tarihli iki makalede hatanın alt sınırlarını inceledi [@shannongallagerberlekamp1967].

$\sqrt n$ içeren terimi Volker Strassen, Almanca bir makalede buldu. Masahito Hayashi 2009'da daha basit bir ispat ve daha çok durum verdi [@hayashi2009]. Polyanskiy, H. Vincent Poor ve Sergio Verdú 2010'da @thm:ccth-one-shot sınırını ispatladı ve onu kısa kelimeler için kesin hesaplarla karşılaştırdı [@polyanskiy2010].

Erdal Arıkan kanal kutuplaşmasını buldu [@arikan2009] ve Emre Telatar ile birlikte hatanın ne kadar hızlı düştüğünü gösterdi [@arikantelatar2009]. Emmanuel Abbe ve Colin Sandon 2023'te, 1954'ten beri bilinen Reed-Muller kodlarının iki girdili simetrik kanalların kapasitesine ulaştığının bir ispatını yayımladı [@abbesandon2023].

## Buradan nereye

Bölüm 10'da gerçek girdileri, gücü için bir sınırı ve Gauss gürültüsü olan kanallar vardır. Oradaki kodlama teoremi @cor:ccth-real-output sonucunu kullanır. Bölüm 11, bazı hatalara izin verilirse oranın ne olduğunu sorar. Bölüm 12'de birkaç gönderici ya da alıcı ve @rem:ccth-many içindeki gibi tipik kelime üçlüleri vardır. P19 (Modern Kodlama Teorisi) başka kanallar için kutupsal kodları ve başka hızlı kodları ele alır.

## Başka kitaplar

Cover ve Thomas kodlama teoremini ve ayrımı Bölüm 7'de ele alır [@coverthomas2006]. Polyanskiy ve Wu'da tek kullanım için sınırlar Bölüm 18'de, kapasite Bölüm 19'da, hata üsleri ve saçılım Bölüm 22'de, kayıplı kaynaklar Bölüm 26'dadır [@polyanskiywu2025].

## Lean

Mathlib'de `StrictConcaveOn` ve `Real.sqrt` gibi, kısa hesapların araçları vardır [@mathlib2026]. Kodlama teoremi, bilgi yoğunluğu ve kutupsal kodlar orada bulunamadı. @exr:ccth-lean-step, @eq:ccth-polar-mean eşitsizliğinin arkasındaki eşitsizliği ispatlar.
