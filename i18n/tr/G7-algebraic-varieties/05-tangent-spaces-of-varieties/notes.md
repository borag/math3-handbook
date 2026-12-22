---
title: "Notlar"
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/notes.md
source_hash: "c559439b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Julius Plücker, kübik eğrileri ayrıntılı olarak ele alan 1835 tarihli kitabında düzlem eğrileri için homojen denklemler kullandı [@plucker1835]. Bir düzlem eğrisini dual eğrisine bağlayan sayılara bugün Plücker formülleri denir.

Eugenio Bertini, hiperyüzeylerin doğrusal sistemleri üzerine iki teoremi, Aralık 1880 tarihini taşıyan ve 1882'de çıkan bir makalede ifade etti [@bertini1882]. Bunlardan biri, genel bir üyenin, sistemin ortak sıfırlarının ve çevreleyen varyetenin tekil noktalarının dışında tekil noktası olmadığını söyler. Bertini'nin kendisi $\mathbb{C}$ üzerindeki projektif uzayın tamamında çalıştı. Steven Kleiman iki teoremin tarihini anlatır ve ispatlarını karşılaştırır [@kleiman1997]. 1974'te, @exr:tspc-kleiman alıştırmasındaki, genel ötelemeler hakkındaki teoremi ispatladı [@kleiman1974].

Oscar Zariski 1947'de, keyfî bir cisim üzerindeki bir varyetenin basit noktasının ne olduğunu açıklığa kavuşturdu [@zariski1947]. Mükemmel olmayan bir cisim üzerinde yerel halkaya ilişkin koşul ile türevlere ilişkin koşul farklıdır. Bizim $k$ cismimiz üzerinde ikisi @thm:tspc-cotangent gereğince çakışır.

## Buradan nereye

Bölüm 6 düzlem eğrilerini inceler. Bir eğrinin pürüzsüz bir noktasında tek bir $t$ yerel parametresi yeter ve yerel halka bir ayrık değerlendirme halkasıdır. Bölüm 7 iki eğrinin ortak noktalarını sayar ve transversal bir nokta bir kez sayılır. Bölüm 8, @sec:tspc-parameters kısmındaki kuvvet serilerini bir eğri üzerindeki diferansiyeller için kullanır ve Bölüm 9 bu diferansiyellerle çalışır. Bölüm 11 pürüzsüz kübik yüzeyleri gerektirir.

Şemalar için bir lifin teğet uzayı diferansiyelin çekirdeğinin tamamıdır. $\operatorname{Sing} X$ kümesi tekilliklerin çözülmesinin başlangıcıdır. Hironaka 1964'te bunun karakteristik $0$'da olanaklı olduğunu ispatladı [@hironaka1964].

Mathlib'de [@mathlib2026] bir yerel halkanın kotanjant uzayı `IsLocalRing.CotangentSpace`'tir. Düzenli yerel halka `IsRegularLocalRing`'dir ve `IsRegularLocalRing.iff_finrank_cotangentSpace` halkanın boyutunu kotanjant uzayınkiyle karşılaştırır. Euler özdeşliği `MvPolynomial.IsHomogeneous.sum_X_mul_pderiv`'dir.

## Başka kitaplar

Shafarevich bu bölümü Bölüm II, Kısım 1-3 ve 6'da ele alır [@shafarevich2013]. Reid Kısım 6'da teğet uzayları kısaca anlatır [@reid1988]. Harris'in Ders 14-17'sinde birçok örnek vardır; dual varyeteler, determinant varyeteleri ve Bertini teoremi bunların arasındadır [@harris1992]. Hartshorne, Bertini teoremini Bölüm II, Kısım 8'de aynı ikili sayımıyla, jenerik pürüzsüzlüğü ise Bölüm III, Kısım 10'da ispatlar [@hartshorne1977].
