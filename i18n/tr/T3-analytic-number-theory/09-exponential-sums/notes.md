---
title: "Notlar"
source: content/T3-analytic-number-theory/09-exponential-sums/notes.md
source_hash: "bdded543"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

H. Weyl ölçütünü ve polinomlar için eşitsizliğini 1916'da ispatladı [@weyl1916], 1921'de de yöntemi $\zeta(s)$ için kullandı [@weyl1921]. J. E. Littlewood sıfırsız bölgesini 1922'de duyurdu [@littlewood1922]. J. G. van der Corput iki sürecini aynı yıllarda buldu [@vandercorput1921; @vandercorput1922]. R. Kusmin yavaş bir faz için eşitsizliği ispatladı [@kusmin1927], E. Landau da ona en iyi biçimini verdi [@landau1928]. $\frac13$ üssü daha eskidir: G. Voronoi bunu 1903'te bölenler için [@voronoi1903], W. Sierpiński de 1906'da çember için ispatladı [@sierpinski1906].

I. M. Vinogradov asallar üzerinden toplamı 1937'de sınırladı [@vinogradov1937]. R. C. Vaughan kısa ispatı kırk yıl sonra buldu [@vaughan1977]. H. D. Kloosterman toplamlarını dört değişkenli kuadratik formlar üzerine bir problem için ortaya attı [@kloosterman1927], A. Weil de en iyi sınırı cebirsel geometriyle ispatladı [@weil1948].

## Buradan nereye

Bölüm 10 birçok $\alpha$ üzerinden ortalama alır. Bölüm 11, Vaughan özdeşliği ile büyük eleği bir araya getirir. Bölüm 12, orta doğrunun yakınında nelerin bilindiğini ele alır. T19; Kısım 9.3, 9.6 ve 9.7 ile başlar.

## Başka kitaplar

[@titchmarsh1986, Bölüm 4-6] türev testlerini ve bunların $\zeta(s)$ için kullanımını içerir. [@davenport2000, Bölüm 24 ve 25] ile [@vaughan1980], asallar üzerinden toplamlar için örnek aldığımız kaynaklardır. [@iwanieckowalski2004, Bölüm 8, 11 ve 13] çok daha ileri gider.

Mathlib'de [@mathlib2026] ne Vaughan özdeşliğini ne de van der Corput eşitsizliğini bulduk. Bu bölüm için bir Lean modülü `Math3/T3/Ch09ExponentialSums.lean` olurdu. @lem:anex-geometric, @lem:anex-van-der-corput ve @thm:anex-vaughan ile başlayabilirdi.
