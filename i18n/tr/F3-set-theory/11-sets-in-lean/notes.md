---
title: Notlar
source: content/F3-set-theory/11-sets-in-lean/notes.md
source_hash: "921fd09f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Lean, bir teorem ispatlayıcısı ve programlama dilidir. Dördüncü sürümünü Leonardo de Moura ve Sebastian Ullrich 2021'de anlattı [@demoura2021]. Lean'in matematik kütüphanesi olan Mathlib'i 2020'de topluluğu tanıttı [@mathlib2020]. Kısım 11.5'teki ön kümeler ve `ZFSet` modeli, Mathlib'in Mario Carneiro'nun yazdığı iki dosyasında yer alır. Telif hakkı satırında 2018 yılı yazılıdır ve bu dosyalar kütüphanenin Lean 3 sürümünden gelir.

Lean'in çekirdek kütüphanesi, üçüncü hâlin olmazlığı ilkesini seçimden ispatlar. Kaynağı bu ispattaki argümana Diaconescu teoremi adını verir. İspat, Kısım 11.4'ün de söylediği gibi, önerme genişlemesi ve fonksiyon genişlemesi aksiyomlarını da kullanır.

Jesse Michael Han ile Floris van Doorn'un Flypitch projesi, süreklilik hipotezinin bağımsızlığının Lean'de biçimsel bir ispatını verdi [@han2020]. Han projeyi Ağustos 2018'de Pittsburgh Üniversitesi'nde başlattı. ZFC'nin süreklilik hipotezini ispatlamadığını gösteren ispat Nisan 2019'da, iki yönün ispatı ise Eylül 2019'da tamamlandı. Proje Boole değerli modeller kullanır. Süreklilik hipotezinin sağlanmaması için Cohen zorlamasını, hipotezin kendisi için ise sayılabilir diziler altında kapalı olan bir zorlamayı kullanır.

## Buradan nereye

F4, Lean'in altındaki tip teorisini inceler: terimler, tipler, evrenler ve çekirdeğin kuralları. Bu bölüm, o teorinin evrenlerini ve bölümlerini kurallarını vermeden kullandı. F9, Flypitch'in Lean'de yaptığını kâğıt üzerinde, zorlama ile, süreklilik hipotezinin bağımsızlığını ispatlayarak yapar.

## Başka kitaplar

Mathlib hakkındaki makale [@mathlib2020], kütüphanenin tasarımını, tip sınıflarını ve adlandırma kurallarını açıklar. Lean 4 hakkındaki makale [@demoura2021] sistemi anlatır. `Mathlib/SetTheory/ZFC/PSet.lean` ve `Mathlib/SetTheory/ZFC/Basic.lean` dosyaları Kısım 11.5'in kaynağıdır ve yorumları yapıyı açıklar.
