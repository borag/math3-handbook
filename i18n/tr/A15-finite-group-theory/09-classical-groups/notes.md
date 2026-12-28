---
title: Notlar
source: content/A15-finite-group-theory/09-classical-groups/notes.md
source_hash: "0cf7c1d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Jordan 1870'te $\mathbb{F}_p$ üzerindeki doğrusal yerine koymaların gruplarını inceledi [@jordan1870]. Dickson'ın 1901 tarihli kitabı, bütün sonlu cisimler üzerindeki klasik grupları, mertebeleri ve basit bölüm gruplarıyla birlikte ele alır [@dickson1901]. Witt, Kısım 9.3'teki teoremi 1937'de, karakteristik 2 olmadığında, kuadratik formlar için ispatladı [@witt1937]. Arf 1941'de karakteristiği 2 olan kuadratik formları inceledi [@arf1941] ve onun değişmezi iki tipi birbirinden ayırır. Dieudonné klasik grupları keyfî cisimler üzerinde inceledi [@dieudonne1948], Artin'in 1957 tarihli kitabı ise simplektik ve ortogonal geometriyi ele alır [@artin1957].

Chevalley'nin 1955 tarihli makalesi bütün tipler için ortak bir kuruluş verdi [@chevalley1955c]. Steinberg burulmuş tiplerini 1959'da yayımladı [@steinberg1959a]. Tits, ${}^3D_4$ ve ${}^2E_6$'yı bağımsız olarak buldu. Suzuki ve Ree'nin grupları 1960 ve 1961'de geldi. Tits 1964'te basitlik üzerine genel bir teorem ispatladı [@tits1964]. Onun binalar teorisi [@tits1974] içindedir.

Bu çalışmaların hepsini okumadık. Bu bölüm için yalnızca notların Yale'de daktiloyla yazılmış sürümünü [@steinberg2016] ve [@konig2009] içindeki mertebeler tablosunu açtık. Öbür çalışmalar hakkında söylediklerimiz kütüphane kayıtlarına ve başka yazarların onlar hakkında yazdıklarına dayanır.

## Buradan nereye

Bölüm 11'de @thm:liet-table teoreminin tablosu, bütün sonlu basit grupların listesinin büyük bir kısmıdır. T5'te başka cisimler üzerindeki formların teorisi vardır, A9 ise $A_m$'den $G_2$'ye kadarki tiplerin nereden geldiğini açıklar. A26 bu grupların karakterlerini, G25 de binalarını inceler.

## Başka kitaplar

[@grove2002] klasik grupları bizim düzeyimizde, [@aschbacher2000, Bölüm 7] ise formlu uzayları ele alır. [@wilson2009, Bölüm 3 ve 4] bütün aileleri betimler. [@malletesterman2011, Kısım III] sonlu grupları cebirsel gruplardan elde eder, [@kleidman1990] ise maksimal alt grupları inceler.

Mathlib, `Matrix.symplecticGroup` ve `Matrix.unitaryGroup`'u genel halkalar üzerinde tanımlar [@mathlib2026]. Orada ne sonlu cisimler için mertebeleri ne de basitlik üzerine teoremleri bulduk.
