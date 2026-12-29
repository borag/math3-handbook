---
title: Notlar
source: content/F8-model-theory/03-ultraproducts/notes.md
source_hash: "0d662d96"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Derleme makalesi [@keisler2010] tarihi anlatır. İlk fikri Thoralf Skolem'in standart olmayan aritmetik modellerinde bulur [@skolem1934] ve Edwin Hewitt'in 1948'de cisimlerin ultraçarpımları üzerine bir incelemesini anar. Jerzy Łoś kuruluşu 1955'te birinci mertebeden bütün yapılar için tanımladı [@los1955]. Thomas Frayne, Anne Morel, Dana Scott ve Alfred Tarski'nin 1958'den başlayan çalışmaları [@fraynemorelscott1962] makalesine götürdü ve düzenli bir ultrafiltre üzerindeki büyüklük oradandır. Simon Kochen'in makalesi aynı yıllardandır [@kochen1961]. H. Jerome Keisler, sayılabilir sayıda koşul hakkındaki teoremi ve genelleştirilmiş süreklilik hipotezi altında izomorf ultrakuvvetler hakkındaki teoremi ispatladı [@keisler1961]. Aynı hipotez altında, sayılabilirden çok koşulu çözen ultrafiltreler kurdu [@keisler1964]. Saharon Shelah on yıl sonra hipotezi izomorf ultrakuvvetler teoreminden kaldırdı [@shelah1971].

James Ax ve Simon Kochen yerel cisimler hakkındaki teoremlerini 1965'te yayımladı [@axkochen1965] ve Ax 1968'de sözde sonlu cisimleri betimledi [@ax1968]. Abraham Robinson 1961'de *Non-standard analysis* başlıklı bir makale [@robinson1961], 1966'da bir kitap yayımladı [@robinson1966].

## Buradan nereye

Bölüm 5, $\mathbb{C}$'yi $\overline{\mathbb{F}_p}$ cisimleriyle karşılaştırır, Bölüm 7, Kısım 3.4'teki özelliği inceler ve Bölüm 9'da sözde sonlu çizgeler vardır. F9 kümeler evreninin bir ultrakuvvetini alır. Ultraçarpımlar, Ehud Hrushovski'nin [@hrushovski2012] ve Emmanuel Breuillard, Ben Green ve Terence Tao'nun [@breuillardgreentao2012] çalışmalarında, gruplarda çarpım altında neredeyse kapalı olan sonlu kümeler için de bir araçtır.

## Başka kitaplar

[@changkeisler1990], [@hodges1993], [@marker2002] ve [@tentziegler2012] model teorisi ders kitaplarıdır. [@keisler2010] derleme makalesi bu bölümden daha ileri gider ve kısadır.

Mathlib'de cümleler için Łoś teoremi `FirstOrder.Language.Ultraproduct.sentence_realize`, bir filtre modülünde fonksiyonlar `Filter.Germ`, ${}^*\mathbb{R}$ cismi `Hyperreal` ve standart kısım `ArchimedeanClass.stdPart` adıyla bulunur [@mathlib2026].
