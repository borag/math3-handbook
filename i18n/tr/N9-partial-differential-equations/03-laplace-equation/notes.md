---
title: "Notlar"
source: content/N9-partial-differential-equations/03-laplace-equation/notes.md
source_hash: "d23e1b58"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Laplace, sferoitlerin çekimini 1785'te yayımlanan bir incelemede ele aldı [@laplace1785]. Orada potansiyel için küresel koordinatlarda bir denklem kullandı, daha sonra da onu $V_{xx} + V_{yy} + V_{zz} = 0$ olarak yazdı. Newton, kabukların çekimini bir yüzyıl önce bulmuştu [@newton1687].

Gauss 1840'ta, içinde kütle bulunmayan bir küre üzerinde bir potansiyelin ortalamasının merkezdeki değer olduğunu ispatladı. Bir potansiyelin, içinde kütle bulunmayan bir uzayda maksimumu ya da minimumu olamayacağı sonucuna vardı [@gauss1840]. Harnack'ın logaritmik potansiyel üzerine 1887 tarihli kitabı, düzlemde, pozitif fonksiyonlar için eşitsizliği ve monoton diziler için ilkeyi içerir [@harnack1887].

Eberhard Hopf, değişken katsayılı denklemler için güçlü maksimum ilkesini 1927'de buldu. 1952'de sınır noktası üzerine lemmayı üç sayfalık bir makalede yayımladı [@hopf1952]. Olga Oleinik onu aynı yıl bağımsız olarak ispatladı. Weyl'in 1940 tarihli makalesi @sec:plp-weyl kısmının lemmasını içerir [@weyl1940].

## Buradan nereye

Bölüm 4 Dirichlet problemini yuvarlar için Poisson formülüyle, sonra genel kümeler için Perron yöntemiyle çözer. Bölüm 5 ısı denklemi için ortalama değerleri ve bir maksimum ilkesini ispatlar. Bölüm 7 Laplace operatörünün özfonksiyonlarını integrallenebilir fonksiyonların bir uzayında bulur ve @thm:plp-weyl bunların pürüzsüz olduğunu gösterir. Bölüm 8 enerjisi en küçük olan çözümleri bulur.

## Başka kitaplar

[@evans2010, Kısım 2.2] ortalama değer özelliğini, kestirimleri ve Harnack eşitsizliğini aynı sırayla verir; Kısım 6.4.2 ise genel eliptik denklemler için Hopf lemmasını verir. [@john1982, Bölüm 4] kısadır ve temel çözümü erken kullanır. [@gilbargtrudinger2001, Bölüm 2 ve 3] maksimum ilkesi, Perron yöntemi ve Hopf lemması için standart başvuru kaynağıdır.

Mathlib, `InnerProductSpace.HarmonicOnNhd`'yi tanımlar. Düzlemdeki ortalama değer özelliği `HarmonicOnNhd.circleAverage_eq` olarak, düzlemdeki Liouville teoremi `InnerProductSpace.bounded_harmonic_on_complex_plane_is_constant` olarak vardır [@mathlib2026]. $\mathbb{R}^n$'deki ortalama değer özelliği, $\mathbb{R}^n$'deki harmonik fonksiyonlar için güçlü maksimum ilkesi ve Weyl lemması Mathlib'de yoktur.
