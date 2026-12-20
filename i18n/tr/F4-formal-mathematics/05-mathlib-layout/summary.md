---
title: Özet
source: content/F4-formal-mathematics/05-mathlib-layout/summary.md
source_hash: "0f3d062e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Mathlib, Lean 4'ün tek matematik kütüphanesidir. Sabitlemede 8712 dosyası, 2.4 milyon satırı ve yaklaşık 273 000 teoremi vardır. 2017'de Lean 3 için başladı, Temmuz 2023'e kadar Lean 4'e taşındı ve CI'ın kontrol ettiği, bakımcıların onayladığı ve bir botun birleştirdiği pull request'lerle büyür.
- Dosyalar, konuya göre 33 üst klasörde bulunur. `Data` temel tipleri, `Basic` bütün alanların kullandığı nesneleri, `Tactic` programları tutar. Bir modülün adı, dosyasının yoludur.
- İçe aktarma çizgesinde her dosyadan, içe aktardığı her dosyaya bir ayrıt vardır ve hiç döngü yoktur (@def:mlib-import-graph). Bir dosyanın derinliği, o dosyadan başlayan en uzun yolun uzunluğudur (@prop:mlib-depth). Derinlik, her dosyayı bir kez ziyaret eden bir aramayla hesaplanır (@alg:mlib-count). Sabitlemede ortalama derinlik 77.7'dir.
- Dar bir içe aktarma `import Mathlib` ifadesinden daha hızlı başlar ama kullandığınız adlara ulaşmalıdır. Alt düzeydeki bir dosyada yapılan değişiklik binlerce dosyanın yeniden derlenmesine yol açar.
- Ad alanı, adların bir önekidir (@def:mlib-namespace). `open` komutunun çeşitli biçimleri adları kısaltır, bir `section` ise `open` ve `variable` komutlarının etkisini sınırlar. `e.f` nokta gösterimi `C.f e` anlamına gelir. Burada `C`, `e` teriminin tipinin başıdır (@def:mlib-dot-notation). Bu yüzden `h.le`, `le_of_lt h` demektir (@prop:mlib-dot-notation).
- Adlandırma kuralları bir önermeden bir ad üretir (@def:mlib-naming-convention): önce sonuç, sonra `_of_` ve hipotezler gelir. Teoremler `snake_case`, tipler ve önermeler `UpperCamelCase`, veriler `lowerCamelCase` ile yazılır.
- Linter'lar dokümantasyon dizgilerini, satır uzunluğunu, kullanılmayan argümanları ve simp normal biçimini kontrol eder. Eski bir ad, bir süre kullanımdan kaldırılmış bir takma ad olarak kalır. Her olgu bir kez, en genel biçimiyle ve anlamlı olduğu en alttaki dosyada ifade edilir.
