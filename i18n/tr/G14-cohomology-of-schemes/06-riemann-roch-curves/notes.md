---
title: "Notlar"
source: content/G14-cohomology-of-schemes/06-riemann-roch-curves/notes.md
source_hash: "f6c2c400"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Riemann, bir yüzey üzerindeki fonksiyonlar için $h^0(D) \geq \deg D + 1 - g$ eşitsizliğini 1857'de ispatladı [@riemann1857]. Öğrencisi Roch eksik terimi 1865'te, kutuplarda sıfır olan bağımsız integrandların sayısı olarak buldu [@roch1865]. Brill ve Noether 1874'te teoreme iki matematikçinin adını verdi [@brillnoether1874]. Gray bu öyküyü anlatır; onun anlattığına göre kanonik dönüşümü bir projektif uzaya giden bir dönüşüm olarak ilk gören, 1880'de, Kraus'tu [@gray1998].

@thm:rrcv-petri teoreminin iki maddesi adlarını Noether'den [@noether1880] ve Max Noether'in son öğrencisi olan Petri'den [@petri1923] alır [@berkeschschreyer2015].

Rosenlicht, tekil eğriler için @eq:rrcv-rosenlicht koşulunun demetini 1952'de tanıttı [@rosenlicht1952]. Makalesinde böyle eğriler için Clifford teoremi de vardır [@kleimanmartins2009]. Demetin bir $P$ noktasında ne zaman serbest olduğunu buldu. Koşul $\dim_k\widetilde{\mathcal{O}}_P/\mathcal{O}_{C, P} = \dim_k\mathcal{O}_{C, P}/\mathfrak{c}$'dir; burada $\mathfrak{c}$, $\widetilde{\mathcal{O}}_P$'nin $\mathcal{O}_{C, P}$ içinde bulunan en büyük idealidir [@huneke1999, s. 3-4].

Atiyah, cinsi $1$ olan bir eğri üzerindeki vektör demetlerini 1957'de inceledi [@atiyah1957]. $\mathcal{F}_2$ vektör demeti bir dizinin ikincisidir; bu dizide her rank için, derecesi $0$ olan ve sıfırdan farklı kesitleri bulunan bir ayrışmaz vektör demeti vardır [@biswasschaffhauser2016, Kısım 3.1]. @exr:rrcv-atiyah, rankı $2$ ve derecesi $0$ olan bütün vektör demetlerini verir.

## Buradan nereye

Bölüm 7, bir yüzey üzerindeki kesişim sayılarını Euler karakteristikleriyle tanımlar ve Kısım 6.2'deki derece kuralları onları hesaplanabilir kılar. G23, noktaları bir eğri üzerindeki doğru demetleri ya da yarı kararlı vektör demetleri olan uzaylar kurar.

Mathlib'de [@mathlib2026] bir halkanın Picard grubu `CommRing.Pic` olarak vardır. `WeierstrassCurve.Affine.Point.toClass` homomorfizması, bir Weierstrass eğrisinin noktalarından koordinat halkasının sınıf grubuna gider. Kasım 2026 sürümünde orada bir eğrinin cinsini, dualleyici demetleri ya da bir Riemann-Roch teoremini bulamadık.

## Başka kitaplar

Hartshorne [@hartshorne1977] dördüncü bölümünde, cebirsel kapalı bir cisim üzerindeki pürüzsüz eğrileri ele alır. Stacks Project'te [@stacksproject2026] cebirsel eğriler üzerine bir bölüm vardır.
