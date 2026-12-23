---
title: "Notlar"
source: content/N11-elliptic-equations/01-sobolev-spaces/notes.md
source_hash: "8e76e0ec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Dirichlet ilkesi, enerjisi en küçük olan bir fonksiyona ihtiyaç duyar ve pürüzsüz fonksiyonlar arasında her zaman böyle bir fonksiyon bulunmaz. Yirminci yüzyılın ilk yıllarında Beppo Levi, sonra Tonelli daha geniş sınıflarla çalıştı: hemen her doğru üzerinde mutlak sürekli olan ve gradyanının karesi integrallenebilir olan fonksiyonlar. @exr:esb-lines bunun, başka sözlerle, $W^{1,2}$ uzayı olduğunu gösterir.

Sobolev türevleri kısmi integrasyonla tanımladı ve 1938'de böyle türevleri $L^p$'de olan fonksiyonlar için bir gömme teoremi ispatladı [@sobolev1938]. Friedrichs fonksiyonları küçük bir çekirdekle alınan bir ortalamayla yumuşattı ve 1944'te bunu, diferansiyel operatörlerin zayıf ve güçlü genişletmelerinin aynı olduğunu göstermek için kullandı [@friedrichs1944]. Onun ortalamaları N6'nın yumuşatıcılarıdır.

Deny ve Lions 1954'te, gradyanı $L^2$'de olan fonksiyonları Beppo Levi adı altında inceledi. Makaleleri, keyfî bir açık küme üzerindeki pürüzsüz fonksiyonlar için, birimin bir ayrışımıyla, bir yoğunluk teoremi içerir [@denylions1954]. On yıl sonra Meyers ve Serrin teoremi bütün $W^{k,p}$'ler için iki sayfada ispatladı [@meyersserrin1964]. Ondan önce kitaplarda iki harfle, $H$ ve $W$ ile, iki uzay ailesi vardı. $H$ harfi $p = 2$ için yaşadı.

Gagliardo $W^{1,p}$ uzaylarının tam olarak hangi izleri olduğunu 1957'de buldu [@gagliardo1957]. $p = 2$ için bunlar @prop:esb-half-trace önermesindeki, yarım türevi olan fonksiyonlardır.

## Buradan nereye

Bölüm 2 Sobolev normlarını başka normlarla karşılaştırır: gradyanı $L^p$'de olan bir fonksiyon daha iyi bir $L^q$'dadır ya da süreklidir ve $W^{1,p}(U)$'daki sınırlı kümeler $L^p(U)$'da göreli kompakttır. Bölüm 3'ten itibaren $H_0^1(U)$ uzayı, çözümleri aradığımız yerdir. @lem:esb-truncation lemmasının kesmesi, zayıf çözümler için Bölüm 5'in ve Bölüm 9'un ana aracıdır.

## Başka kitaplar

[@evans2010, Kısım 5.1-5.5] $C^1$ sınıfından sınırlar için yaklaşım teoremlerini, genişletmeleri ve izleri içerir. [@brezis2011, Bölüm 8 ve 9] tek değişkenle başlar ve fonksiyonel analize yakındır. [@gilbargtrudinger2001, Kısım 7.1-7.6] kısadır ve zincir kuralını bütün ayrıntılarıyla içerir.

Mathlib'de $H^s(\mathbb{R}^n)$ uzayları Fourier dönüşümü üzerinden `TemperedDistribution.MemSobolev` olarak, Rademacher teoremi ise `LipschitzWith.ae_differentiableAt` olarak vardır [@mathlib2026]. Diverjans teoremi kutular içindir. Bu satırlar yazılırken orada açık kümeler üzerinde Sobolev uzayları ve iz teoremi bulamadık.
