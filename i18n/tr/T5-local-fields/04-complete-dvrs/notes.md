---
title: "Notlar"
source: content/T5-local-fields/04-complete-dvrs/notes.md
source_hash: "42946991"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hensel, $\mathbb{Q}_p$'yi içeren cisimlerin aritmetiğini bir yerel üretece göre seriler üzerine kurdu [@hensel1908]. 1916'da böyle bir cismin sayılarını, sabit tutulan üreteçlerin kuvvetlerinin çarpımları olarak yazdı ve bu, @thm:lcdv-units-zero teoremindeki $K^\times$'in yapısıdır [@hensel1916].

Kalan sınıfı cismi verilen tam bir cismin yapısı sonraki soruydu. Hasse ve Schmidt 1934'te ilk genel incelemeyi verdi [@hasseschmidt1934]. Teichmüller 1936'da mükemmel bir kalan sınıfı cismi için, adını taşıyan çarpımsal temsilcilerle, kısa bir yol buldu [@teichmuller1936]. Sonra Witt eldeleri evrensel polinomlarla betimledi ve Bölüm 9 onu izler. Cohen 1946'da teoriyi her boyuttan tam Noether yerel halkalarına genişletti [@cohen1946].

## Buradan nereye

Bölüm 5, @prop:lcdv-larger-ring önermesini bir genişlemenin tam sayılar halkasına uygular. Bölüm 6, dallanmamış genişlemeler için $[a]$ temsilcilerini, kuadratik olanlar için kare sınıflarını kullanır. Bölüm 7'de dallanma gruplarının, birimlerinkine benzeyen, bölüm grupları $k^\times$'in ve $k$'nin içinde olan bir filtrasyonu vardır. Bölüm 9, $e_K = 1$ olan ve kalan sınıfı cismi mükemmel olan bütün tam halkaları kurar. Bölüm 11, Hilbert sembolü için @thm:lcdv-power-index teoremini kullanır.

Bir $L/K$ genişlemesinin normu birimleri birimlere götürür ve düzeyler üzerindeki etkisi yerel sınıf cismi teorisine ilk adımdır. T6 bunu ele alır.

## Başka kitaplar

[@serre1979, Bölüm II ve XIV] tam cisimler ve birimler grubu için yapı teoremlerini içerir. [@neukirch1999, Bölüm II, Kısım 5] bizim @sec:lcdv-logarithm ve @sec:lcdv-units kısımlarımıza yakındır. [@gouvea1997, Bölüm 4] $\mathbb{Q}_p$ üzerinde logaritmayı ve üstel fonksiyonu birçok hesapla ele alır. [@robert2000] daha büyük cisimler üzerinde analizle devam eder.

Mathlib'de Witt vektörleri için Teichmüller temsilcileri ve birkaç denk tanımıyla `IsDiscreteValuationRing` sınıfı vardır [@mathlib2026]. Bölüm gruplarıyla birlikte yüksek birim grupları ve @thm:lcdv-log-exp teoreminin 2. maddesindeki, bir izomorfizma olarak logaritma, bu el kitabının Lean metni için açık görevlerdir.
