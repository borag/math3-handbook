---
title: "Notlar"
source: content/N8-fourier-analysis/10-pontryagin-duality/notes.md
source_hash: "1743470a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Haar, sayılabilir bir tabanı olan bir grup üzerindeki değişmez ölçüyü 1933'te kurdu [@haar1933]. Ertesi yıl Pontryagin, sayılabilir bir tabanı olan kompakt ve ayrık gruplar arasındaki dualiteyi ispatladı [@pontryagin1934]. Van Kampen onu yerel kompakt değişmeli gruplara genişletti [@vankampen1935]. Weil'in 1940 tarihli kitabında her yerel kompakt grup üzerindeki Haar ölçüsü vardır. Kitap, Fourier dönüşümünü ve dualiteyi bunun üzerine kurar [@weil1940]. Doğru üzerindeki Bochner teoremi, onun Fourier integralleri üzerine kitabındadır [@bochner1932]. Gelfand ve Raikov, her yerel kompakt grubun yeterli sayıda indirgenemez üniter temsili olduğunu pozitif tanımlı fonksiyonlarla ispatladı [@gelfandraikov1943]. Değişmeli bir grup için bunlar karakterlerdir.

## Buradan nereye

N26 cildi, grup değişmeli olmadığında karakterlerin yerine üniter temsilleri koyar. Sayı teorisinde, LCA grupları üzerindeki Poisson formülü zeta fonksiyonlarının fonksiyonel denklemlerini verir. Pozitif tanımlı fonksiyonlar olasılıkta, durağan süreçlerin kovaryansları olarak geri döner.

## Başka kitaplar

[@folland1999, Bölüm 8] $\mathbb{R}^n$ ve tor üzerindeki dönüşümü yan yana işler. Genel teori Weil'in kitabındadır [@weil1940].

Mathlib'de, `Circle` içine sürekli homomorfizmaların kompakt-açık topolojili `PontryaginDual G` grubu ve bir homomorfizmanın `PontryaginDual.map` dönüşümü vardır [@mathlib2026]. İki çemberin özdeşleştirilmesi `AddCircle.toCircle`, Haar ölçüsü ise `MeasureTheory.Measure.haar`'dır. @thm:pont-duality teoreminin sonlu durumu `AddChar.doubleDualEquiv`'dir.
