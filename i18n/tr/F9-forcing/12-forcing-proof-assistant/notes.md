---
title: Notlar
source: content/F9-forcing/12-forcing-proof-assistant/notes.md
source_hash: "a8b90d4e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

*Boole değerleri.* Eylül 1965'te Robert Solovay, zorlama dilinin cümlelerine Boole değerleri verme fikrini Dana Scott'a anlattı. Scott, bu cebirin düzenli açık kümelerin cebiri olduğunu gördü. Sonra her ikisi de değerlerle zorlamayı birbirinden bağımsız olarak geliştirdi ve Scott 1967'de Los Angeles'ta bu konuda dersler verdi [@kanamori2008]. Aynı yıl, CH'nin bağımsızlığının böyle değerlerle yapılan ve daha geniş bir okur çevresi için yazılmış bir ispatını yayımladı [@scott1967]. Petr Vopěnka ve Prag'daki seminerinin benzer bir yöntemi vardı: ∇-modelleri teorisi [@vopenka1967]. Bu yöntemin etkisi daha az oldu; bunun bir nedeni karmaşık biçimselliğiydi [@kanamori2008]. John Bell'in kitabı 1977'den beri bu modeller üzerine standart metindir [@bell2005].

*Ağaç olarak kümeler.* Peter Aczel 1978'de yapıcı bir kümeler teorisini, kümeleri ağaç olarak alıp Per Martin-Löf'ün tip teorisinde yorumladı [@aczel1978]. Benjamin Werner bunu 1997'de ZFC ve Coq'un tip teorisi için yaptı ve evrenleri erişilemez kardinallerle karşılaştırdı [@werner1997]. Mario Carneiro bu karşılaştırmayı Lean'in tip teorisi için yaptı [@carneiro2019].

*Makineler.* Lawrence Paulson inşa edilebilir evreni Isabelle/ZF'de kurdu [@paulson2003]. Jesse Han ve Floris van Doorn, Lean 3'te önce CH'nin ispatlanamazlığını [@han2019], sonra da bağımsızlığını [@han2020] yayımladı. Isabelle/ZF'de zorlama teoremleri 2020'de [@gunther2020], CH'nin doğru olduğu ve olmadığı modeller ise daha sonra geldi [@gunther2022; @gunther2024]. Lean'in kendisini Leonardo de Moura başlattı [@demoura2015]. Lean 4 yeni bir tasarımdır [@demoura2021] ve Mathlib onun için yazılmıştır [@mathlib2026].

## Buradan nereye

Bu cildin sonraki hiçbir bölümü bu bölümü kullanmaz. Cilt F4'te ispat asistanları ve onların tip teorileri hakkında daha fazlası vardır. Cilt F10, bir uzay ya da bir kategori üzerinde değişen kümeler hakkındadır. Cildin kilometre taşı olan CH'nin bağımsızlığı Kısım 6.4'tedir.

## Başka kitaplar

[@bell2005] kitabı, ZFC'nin bütün aksiyomlarını Boole değerleriyle ve bu biçimde birçok bağımsızlık ispatını içerir. [@jech2003, Bölüm 14] kitabı, zorlamayı jenerik filtrelerin yanında Boole değerleriyle de tanıtır. [@chow2009] rehberi, değerler fikrini kümeler teorisi bilmeyen okurlar için açıklar. İki proje için [@han2020] ve [@gunther2024] makalelerini okuyun.
