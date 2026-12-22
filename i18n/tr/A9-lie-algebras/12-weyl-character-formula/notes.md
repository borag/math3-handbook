---
title: "Notlar"
source: content/A9-lie-algebras/12-weyl-character-formula/notes.md
source_hash: "285ada5a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hermann Weyl karakter formülünü, yarı basit grupların temsilleri üzerine 1925 ve 1926 tarihli makalelerinde ispatladı [@weyl1925]. İspatı kompakt gruplar üzerinde analiz kullandı: @sec:wchf-link-a8 kısmındaki integral formülünü ve karakterlerin ortogonalliğini. Harish-Chandra 1951'de zarf cebirinin merkezini belirledi [@harishchandra1951]. Freudenthal, katlılıklar için formülünü 1954'te yayımladı [@freudenthal1954]. Bu kitaptaki ispat, @sec:wchf-freudenthal kısmındaki iz hesabıdır. Kostant 1959'da katlılıkları bölüntü fonksiyonuyla ifade etti [@kostant1959].

@sec:wchf-character-formula kısmındaki cebirsel ispat yalnızca Casimir elemanını gerektirir. Aynı adımlarla, ama modülleri başka bir yoldan kuran bir ispat [@etingof2022, Kısım 26.4] içindedir.

## Buradan nereye

Bu bölüm cildi kapatır. Yol, parantez altında kapalı matrislerden kök sistemlerine, sonra basit cebirlerin listesine gitti. Onların sonlu boyutlu modülleriyle ve bu modüllerin karakterleriyle bitti.

Karakter formülü, uygun bir biçimde ve en yüksek ağırlık modüllerinin uygun bir sınıfı için, Kac-Moody cebirleri için de doğrudur [@kac1990]. Orada payda özdeşliği, sonsuz bir çarpım ile sonsuz bir toplam arasında bir özdeşlik olur. En basit sonsuz durumda bu, Jacobi'nin üçlü çarpım özdeşliğidir. A20 cildi bu cebirleri ele alır. G12 cildi, Weyl formülünün başladığı yer olan kompakt Lie gruplarını ele alır.

Mathlib'de [@mathlib2026] `LieModule.Weight.instFinite` örneği (instance), burulmasız bir Noether modülünün sonlu sayıda ağırlığı olduğunu söyler. `LieCharacter` adı, bir Lie cebirinden skalerlerinin halkasına bir homomorfizma demektir. Bu, formal karakterden farklı bir kavramdır. Bu el kitabının kontrol ettiği sürümde formal karakteri, Weyl vektörünü ve Freudenthal, Weyl ve Harish-Chandra formüllerinden hiçbirini bulamadık.

## Başka kitaplar

Humphreys [@humphreys1972] Freudenthal, Weyl ve Kostant formüllerini ispatlar. Carter [@carter2005] karakter formülünü basit cebirler için, daha sonra da afin cebirler için ele alır. Kac [@kac1990] genel durumu baştan ele alır.
