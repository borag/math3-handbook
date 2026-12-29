---
title: "Notlar"
source: content/F8-model-theory/10-morley-rank/notes.md
source_hash: "59e0a7bb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Morley, rankı kategoriklik üzerine çalışmasında, 1962 tarihli tezinde ve 1965 tarihli makalesinde tanıttı [@morley1965]. Kruckman'ın ders notları bu hikâyeyi anlatır [@kruckman2022]. Morley ranka “aşkın rank” (transcendental rank) dedi; her formülün bir rankı olan bir teoriye verdiği “tümüyle aşkın” adı hâlâ kullanılmaktadır. Güçlü minimal kümeler ve boyutları Marsh'ın 1966 tarihli tezinden gelir. Baldwin ve Lachlan 1971'de bundan yola çıktı ve sayılamaz bir büyüklükte kategorik olan bir teorinin her modeline bir boyut verdi [@baldwinlachlan1971].

Macintyre cisimler hakkındaki teoremini 1971'de ispatladı [@macintyre1971]. Cherlin ve Shelah 1980'de onu daha büyük bir sınıf olan süper kararlı cisimlere genişletti [@cherlinshelah1980]. Reineke 1975'te rankı $1$ olan bir grubun, indeksi sonlu olan değişmeli bir alt grubu olduğunu ispatladı [@reineke1975]. Cherlin rankı $2$ olan bir grubun, indeksi sonlu olan çözülebilir bir alt grubu olduğunu gösterdi [@cherlin1979]. Tent'in bir derleme makalesi bu sonuçları ve rank $3$ hakkındaki sonuçları listeler [@tent2026].

Sonlu bir ön geometri, kombinatoriğin bir nesnesi olan *matroid*dir. Mathlib kütüphanesinde bir matroidin kapanışı `Matroid.closure`, sonsuz matroidler için sonlu karakterli olma özelliği `Matroid.Finitary`, cebirsel bağımsızlığın matroidi de `AlgebraicIndependent.matroid` adıyla vardır [@mathlib2026].

## Açık sorular

Cherlin-Zilber sanısı açıktır. Altınel, Borovik ve Cherlin'in kitabının ana teoremi, sonsuz bir elemanter değişmeli $2$-alt grubun olduğu durumdur [@altinelborovikcherlin2008]. Tent'in derleme makalesi genel durum için “hâlâ tümüyle açık” (still wide open) der [@tent2026].

*Kararlı cisimler sanısı* her sonsuz kararlı cismin ayrılabilir kapalı olduğunu söyler. Conant, Freitag ve Terry, 23 Kasım 2026 tarihli bir ön baskıda pozitif karakteristik için bir ispat öne sürüyor. Ye, 3 Aralık tarihli ikinci sürümün yazarlarından biridir [@conantfreitagterry2026]. Yazarlar ispatı ChatGPT ile bulduklarını ve kendilerinin yeniden yazdığını söylüyor. Ön baskı hakem incelemesinden geçmemiştir. Giriş kısmını 27 Aralık 2026'da okuduk.

## Buradan nereye

Bölüm 11 Morley'in kategoriklik hakkındaki teoremini güçlü minimal kümeler ve boyutlarıyla ispatlar. Bölüm 12, bir tipin hâlâ tanımlanabilir olduğu, ama değerleri ordinal olan bir rankın bulunmayabildiği kararlı teorileri inceler.

## Başka kitaplar

- “ω-Stable Theories” ve “ω-Stable Groups” bölümleri [@marker2002, Bölüm 6 ve 7].
- “Morley rank” bölümü [@tentziegler2012, Bölüm 6].
- Chernikov'un ders notları geometrik kararlılık teorisine devam eder [@chernikov2017].
- Poizat'nın kitabı rankı olan grupları ve kararlı grupları ele alır [@poizat2001].
- Marker'ın ders notları cebirsel örneklerle kısa bir giriştir [@marker2000].
