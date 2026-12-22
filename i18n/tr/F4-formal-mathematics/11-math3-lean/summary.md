---
title: Özet
source: content/F4-formal-mathematics/11-math3-lean/summary.md
source_hash: "83cad12c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- math3-lean, her cilt için bir kütüphane, bir `Math3Core` kütüphanesi ve `Exercises` ile `Solutions` kütüphanelerini içeren tek bir Lake paketidir. `volumes.json` dosyası cilt çizgesini verir ve bir dosya yalnızca kendi cildinin doğrudan ya da başka ciltler aracılığıyla gerektirdiği ciltleri içe aktarabilir.
- Bir kitap bağı (@def:m3l-tie), el kitabının bir etiketini `Math3` ad alanındaki bir bildirime `@[book "label"]` özniteliğiyle bağlar. Öznitelik `kind:slug` biçimini denetler. Metin yalnızca etiketi anar, bu yüzden Lean'de bir yeniden adlandırma metinde hiçbir şeyi değiştirmez.
- `bookexport`, her bağı ad, dosya, satırlar, önerme, aksiyomlar, tür ve durum ile birlikte `book.json` dosyasına yazar. Durum `sorry`, `axiom`, `proved`, `stated` ya da `defined` değerlerinden biridir.
- `checkaxioms`, bir ana kütüphane bildirimini ancak ve ancak `#print axioms` yalnızca üç standart aksiyomu listeliyorsa kabul eder (@prop:m3l-axioms-check, checkaxioms neyi kabul eder). `sorry` yalnızca `Exercises` içindeki etiketsiz taslaklarda kullanılabilir. `checkimports` içe aktarmaları `volumes.json` ile karşılaştırır ve bir altın test `bookexport` çıktısını denetler.
- `scripts/ci.sh`, her pull request'te bütün denetimleri sırayla çalıştırır. Ana kütüphaneler `--wfail` ile derlenir, bu yüzden bir uyarı, bir kullanımdan kaldırma uyarısı da dahil, derlemeyi durdurur.
- Bir araç zinciri sabitlemesi (@def:m3l-toolchain-pin) Lean'i ve her paketi sabitler. math3-lean içinde bu, `lean-toolchain` dosyası, `lakefile.toml` içindeki etiket ve `lake-manifest.json` dosyasıdır. `EDITION`, el kitabı için math3-lean'in commit'ini sabitler.
- Lean ve Mathlib her ay yeni sürüm çıkarır. Bir sürüm yükseltmesi kendi başına bir pull request'tir ve bozulmaların çoğu yeniden adlandırılan lemmalardan gelir: önce kullanımdan kaldırılmış bir takma ad, altı ay sonra bilinmeyen bir ad. Çözüm yeni adı kullanmaktır.
- `lean=true` olan bir alıştırma, `Exercises` içinde bir taslağı olan `Prop` tipinde bir önermedir ve `Solutions` içinde bir ispatı vardır. Hepsi tek bir etiketle bağlanır.
