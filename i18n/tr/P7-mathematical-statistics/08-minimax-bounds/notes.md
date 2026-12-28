---
title: Notlar
source: content/P7-mathematical-statistics/08-minimax-bounds/notes.md
source_hash: "76574045"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Murray Rosenblatt 1956'da bir yoğunluğun kestirimlerini inceledi [@rosenblatt1956], Emanuel Parzen 1962'de çekirdek kestirimlerini ele aldı [@parzen1962]. Lucien Le Cam 1973'te kestirimlerin hızlarını testlere ve Hellinger uzaklığına bağladı [@lecam1973]. M. Stone'un çapraz doğrulama üzerine makalesi 1974 tarihlidir [@stone1974]. Charles Stone 1980'de pürüzsüz fonksiyon sınıfları için bir noktadaki en iyi hızı buldu [@stone1980]. Ibragimov ile Has'minskii'nin kitabı fonksiyon sınıfları için hızları ele alır [@ibragimovhasminskii1981]. Patrice Assouad'ın notu 1983 tarihlidir [@assouad1983]. David Donoho ile Iain Johnstone, eşikler için kâhin eşitsizliğini 1994'te ispatladı [@donohojohnstone1994].

## Buradan nereye

Kısım 9.8'de çok sayıda etki arasındaki az sayıda etki için eşikler vardır. Kısım 11.3 bir sonsal dağılımın hızını bulmak için testler kullanır. P5, Fano eşitsizliğini genel bir biçimde ispatlar ve çok sayıda hipotezli yöntemi bilgi teorisinin diliyle verir. P15, parametrelerinin çoğu $0$ olan çok parametreli modelleri, P17 fonksiyonlar üzerindeki önselleri ele alır.

## Başka bir kitap

Tsybakov'un kitabı bu bölümün konusuna ayrılmıştır [@tsybakov2009]. Bin Yu, alt sınırlar için üç yöntemi karşılaştırır [@yu1997]. Van der Vaart'ın kitabında yoğunlukların kestirimi üzerine bir bölüm vardır [@vandervaart1998].

## Lean

Mathlib'de `ProbabilityTheory.minimaxRisk` minimaks riski ve önsellerden alt sınırlara giden yol olan `ProbabilityTheory.bayesRisk_le_minimaxRisk` eşitsizliği vardır. Göreli entropi için veri işleme eşitsizliği `InformationTheory.klDiv_map_le` ve kelimelerin uzaklığı `hammingDist` de vardır [@mathlib2026]. Bu bölümün üç yöntemi orada yoktur.
