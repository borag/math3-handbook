---
title: "Notlar"
source: content/N13-harmonic-analysis/02-interpolation-of-operators/notes.md
source_hash: "aebdbc19"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

W. H. Young, Fourier katsayılarını $p' = 4, 6, \dots$ üsleri için [@young1912], bir evrişimle sınırladı: $\lVert \hat f \rVert_4^2 = \lVert f * f \rVert_2 \le \lVert f \rVert_{4/3}^2$. Hausdorff bütün $p' \ge 2$'leri ele aldı [@hausdorff1923]. M. Riesz 1926'da, bilineer formlar ve $p_j \le q_j$ olan üsler için, normun logaritmasının dışbükeyliğini ispatladı [@rieszm1926]. Öğrencisi Thorin teoremi 1939'da karmaşık skalerlere ve karenin tümüne genişletti [@thorin1939]. 1948 tarihli tezinde bir şeritteki analitik fonksiyonlarla ispat ve daha genel teoremler vardır [@thorin1948].

Marcinkiewicz teoremini 1939'da iki sayfalık bir notta duyurdu [@marcinkiewicz1939]. Savaşta öldü ve ispatları 1956'da Zygmund yayımladı [@zygmund1956]. Stein'ın analitik aileler üzerine teoremi aynı yıldandır [@stein1956]. Stein ve Weiss gösterge fonksiyonları üzerine teoremi 1959'da ispatladı [@steinweiss1959], Hunt ise $L^{p,q}$ uzaylarını inceledi [@hunt1966]. Lorentz bu türden uzayları 1950'de tanıtmıştı [@lorentz1950].

Hardy ve Littlewood 1928'de doğru üzerindeki kesirli integralleri [@hardylittlewood1928], Sobolev 1938'de $\mathbb{R}^n$'yi ele aldı [@sobolev1938]. Buradaki ispat Hedberg'indir [@hedberg1972]. Babenko, Hausdorff-Young eşitsizliğinin en iyi sabitini 1961'de $p' = 4, 6, \dots$ için [@babenko1961], Beckner ise bütün $p$'ler için buldu [@beckner1975].

## Buradan nereye

Bölüm 3, @thm:hip-restricted teoremini Hilbert dönüşümü için, Bölüm 4 ise @thm:hip-marcinkiewicz teoremini tekil integraller için kullanır. Bölüm 10 onu küreler üzerindeki ortalamalar için kullanır ve Bölüm 11, Stein ve Tomas teoremi için @thm:hip-hls teoremini gerektirir.

## Başka kitaplar

[@grafakos2014, Bölüm 1] iki teoremi de ve Lorentz uzaylarını içerir. [@steinweiss1971, Bölüm V] bu bölümün teoremlerini yeniden düzenlemeyle birlikte, [@stein1970, Bölüm V] kesirli integrasyonu ve Sobolev uzaylarını içerir.

Mathlib'de üç doğru teoremi `Complex.HadamardThreeLines.norm_le_interpStrip_of_mem_verticalClosedStrip` olarak vardır [@mathlib2026]. İki interpolasyon teoreminin hiçbiri yoktur. Lean'deki ayrı Carleson projesinde Marcinkiewicz teoreminin bir biçimi vardır.
