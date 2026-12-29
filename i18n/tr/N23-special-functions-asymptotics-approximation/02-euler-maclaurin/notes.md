---
title: Notlar
source: content/N23-special-functions-asymptotics-approximation/02-euler-maclaurin/notes.md
source_hash: "94569244"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

James Stirling 1730'da faktöriyellerin logaritmalarını bir seriyle hesapladı ve $\frac12 \ln 2\pi$ sabitini buldu [@stirling1730]. Onun serisi bu bölümün serisi değildir. $\frac1z$'nin kuvvetlerini içeren seri Abraham de Moivre'a aittir; de Moivre sabiti önce yalnızca bir sayı olarak biliyordu. İkisi için de yaygın ad Stirling'in adıdır.

Leonhard Euler toplama formülünü 1732'de yazılan bir makalede ifade etti [@euler1738b] ve kısa süre sonra onu bütün $1/k^2$'lerin toplamı ve $\gamma$ sabiti için kullandı [@euler1741b]. Colin Maclaurin formülü bağımsız olarak buldu ve 1742 tarihli *Treatise of Fluxions* kitabında yayımladı. İkisi de kalan olmadan, @sec:eums-opening kısmındaki sembollerle hesaba benzer bir hesapla çalıştı. Siméon Denis Poisson 1820'lerde formüle bir kalan verdi. @prop:eums-fourier önermesindeki gibi trigonometrik seriler kullandı.

Jacques Binet, $\mu(z)$ için iki integralini 1839 tarihli uzun bir incelemede buldu. Bunlar $\operatorname{Re} z > 0$ gerektirir. Thomas Stieltjes, Stirling formülünü $\operatorname{Re} z < 0$ için de istiyordu. 1889'da onu negatif eksen dışındaki düzlemde, $|x + z| \ge (x + |z|) \cos \frac\theta2$ eşitsizliğinden gelen bir hata sınırıyla türetti [@stieltjes1889]. Bu, @thm:eums-stirling ispatındaki 3. adımdır.

Giovanni Plana @sec:eums-abel-plana kısmındaki formülü 1820'de yayımladı, Niels Henrik Abel ise onu 1823'te ispatladı. Gradimir Milovanović iki toplama formülünün de tarihini anlatır [@milovanovic2017]. Periyodik fonksiyonlar için yamuk kuralını 1827'de Poisson kullandı ve kuralın ne kadar hızlı yakınsadığını gördü. Trefethen ve Weideman'ın derlemesi bu fikri oradan bugünün programlarına kadar izler [@trefethenweideman2014].

## Buradan nereye

Bu cildin 5. bölümü asimptotik seri kavramını kesinleştirir. @sec:eums-divergence kısmındaki en küçük terimden önce durma kuralı, oradaki üstel olarak küçük hatalar teorisinin başlangıcıdır. Bölüm 7 ve 11 düşey doğrular boyunca integral alır ve yakınsaklık için @cor:eums-vertical sonucunu gerektirir. Bir kontur üzerinde yamuk kuralı, Bölüm 10'da sayısal ters Laplace dönüşümleri verir.

Sayılar teorisinde, $\zeta$'nın fonksiyonel denklemini kullanan her ispatta $\Gamma$'nın düşey doğrular üzerindeki büyüklüğü vardır. Orada @thm:eums-zeta, $\zeta$'yı ve küçük bir yükseklikteki sıfırları hesaplamanın olağan yoludur.

## Başka kitaplar

[@olver1974, Bölüm 8] formülü, kalan için kontur integralini ve karmaşık argümanlar için daha keskin sınırlarla Stirling serisini içerir. [@andrewsaskeyroy1999, Ek D] kısa bir anlatımdır ve oradaki Bölüm 1 Stirling formülünü türetir. [@olver2026, Bölüm 2, 5 ve 24] formüller ve Bernoulli sayılarının tabloları için başvuru kaynağıdır. [@edwards1974, Bölüm 6] $\zeta$'nın bu bölümün formülüyle elle nasıl hesaplanacağını açıklar. @exr:eums-exponential-sum alıştırmasındakine benzer toplamlar için bkz. [@berndt1989, Bölüm 14].

Mathlib'de [@mathlib2026] Bernoulli polinomları `Polynomial.bernoulli`'dir; türevleri `Polynomial.derivative_bernoulli`, kuvvet toplamları `Polynomial.sum_range_pow_eq_bernoulli_sub`, üreteç fonksiyonu `Polynomial.bernoulli_generating_function` olarak vardır. Fourier serisi Mathlib'de $n \ge 2$ için `hasSum_one_div_nat_pow_mul_fourier` olarak vardır. Stirling formülü orada faktöriyeller için `Stirling.factorial_isEquivalent_stirling` olarak bulunur. Yamuk kuralının ikinci türevli sınırı `trapezoidal_error_le_of_c2`'dir. Mathlib'de $m$ mertebeli kalanı olan bir Euler-Maclaurin formülü, karmaşık argümanlar için bir Stirling formülü ve Abel ile Plana'nın formülü yoktur.
