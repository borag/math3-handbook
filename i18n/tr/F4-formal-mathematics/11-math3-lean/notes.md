---
title: Notlar
source: content/F4-formal-mathematics/11-math3-lean/notes.md
source_hash: "c7d1662e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bu bölümün araçları gençtir. Lean 4'ün derleme sistemi ve paket yöneticisi olan Lake, Lean 4 dağıtımının bir parçasıdır. Sürüm yöneticisi `elan`, kendi tanımına göre, Rust için aynı işi yapan `rustup` aracının bir çatalıdır [@elan2026]. Rust'ta da Lean'deki gibi bir dosya çifti vardır: derleyiciyi sabitleyen bir dosya ve her paketi sabitleyen bir kilit dosyası. Lean, 2024'te `deprecated` özniteliğine bir tarih ekledi. Mathlib artık her kullanımdan kaldırma için tarih ister ve eski takma adları altı ay sonra siler [@mathlibstyle2026]. Lean'in aylık sürümleri ve Mathlib'in aynı adı taşıyan etiketleri, bir projenin sabitlemesini iki dosyanın her birinde tek bir satıra indirir [@leanreleases2026].

Bir metinle Lean bildirimleri arasındaki bağlar math3-lean'den önce de vardı. `leanblueprint` aracının `\lean` komutu, bir blueprint düğümü için onu ispatlayan Lean bildirimlerini adlandırır ve bu bildirimler ispatlandığında araç düğümü renklendirir [@massot2021]. Bölüm 10 bu tür blueprint'leri kullandı. math3-lean yönü tersine çevirir: etiket Lean'de yaşar, öznitelik onu denetler ve metin yalnızca etiketi adlandırır [@math3lean2026].

## Buradan nereye

Bir kütüphane alan serinin her cildi, Kısım 11.5'teki biçimde bağlanır. Bu yüzden @fig:m3l-coverage içindeki sayılar math3-lean'in her sürümüyle büyür. Bu cilt de kendi kütüphanesine kavuşacak. Mathlib'in kendisi her pull request'te aynı türden denetimleri çok daha büyük ölçekte çalıştırır [@mathlib2026].

## Başka kitaplar

math3-lean'in README dosyası düzeni, derlemeyi, alıştırmaları ve denetimleri kısaca açıklar. CONTRIBUTING dosyası yeni bir bölüm ve yeni bir cilt için kuralları verir [@math3lean2026]. Mathlib'in stil kılavuzu, math3-lean'in izlediği adlandırma, kullanımdan kaldırma ve pull request kurallarını verir [@mathlibstyle2026].
