---
title: Notlar
source: content/N23-special-functions-asymptotics-approximation/12-best-uniform-approximation/notes.md
source_hash: "98e6dd26"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Chebyshev'in buhar makinelerinin mafsal mekanizmaları üzerine 1854 tarihli incelemesinin [@chebyshev1854] hikâyesi N3'ün notlarındadır. De la Vallée Poussin, polinomlarla ve trigonometrik polinomlarla yaklaşım üzerine dersler verdi; bunlar 1919'da kitap olarak yayımlandı [@delavalleepoussin1919]. @prop:chba-lower-bound içindeki alt sınır birçok kitapta onun adını taşır.

Haar koşulunu 1918'de buldu [@haar1918]. Mairhuber 1956'da, tanım kümesi $\mathbb{R}^m$ içinde kompakt bir küme ise, boyutu en az 2 olan böyle uzayların yalnızca bir çemberin alt kümeleri üzerinde yaşadığını gösterdi [@mairhuber1956]. Üç yıl sonra Curtis tanım kümesi üzerindeki bu koşulu kaldırdı [@curtis1959].

Remez algoritmasını 1934'te yayımladı [@remez1934]. Kolmogorov ölçütü 1948 tarihli bir makaledendir [@kolmogorov1948].

Bernstein ve başkaları 1910'larda $|x|$ için en iyi polinomları inceledi ve hatanın büyüklüğünün $\frac1n$ olduğunu buldu [@filip2018, Kısım 7]. Newman'ın 1964 tarihli makalesi dört sayfadır [@newman1964]. Varga, Ruttan ve Carpenter en iyi rasyonel yaklaşımları 200 ondalık basamakla hesapladı ve @eq:chba-stahl limiti sanısını bu sayılardan çıkardı. $[0, 1]$ üzerinde karekökle çalıştılar ve @exr:chba-root içindeki gibi $E_{2n,2n}(|x|) = E_{n,n}(\sqrt x)$'i kullandılar [@filip2018, Kısım 7]. Stahl'ın ispatı 1992'de Rusça, 1993'te İngilizce yayımlandı [@stahl1993a].

## Buradan nereye

Sonraki bölüm $E_n(f)$'nin ne kadar hızlı azaldığını sorar. Cevap $f$'nin pürüzsüzlüğüne bağlıdır. Ortalama anlamında en iyi yaklaşım orada bir araç olarak geri gelir: türevi sınırlı olan fonksiyonlar için en iyi sabiti verir. Kareköklü $e^{-\pi \sqrt n}$ hızı ve genel olarak rasyonel yaklaşım, rasyonel yaklaşım üzerine olan N39 cildinin konusudur.

Bir Hilbert uzayında en iyi yaklaşım ortogonal izdüşümdür. Doğrusaldır ve orada $f \notin V$ için güçlü teklik geçerli değildir. $p$, $f$'ye en iyi yaklaşım ise $\lVert f - q \rVert^2 = \lVert f - p \rVert^2 + \lVert p - q \rVert^2$'dir, dolayısıyla $p$'nin yakınında uzaklık yalnızca $\lVert p - q \rVert^2$ gibi büyür. Maksimum normunun özellikleri bunların tersidir.

@thm:chba-duality içindeki dualite, genel bir ilkenin sonlu biçimidir. Sonlu bir küme üzerindeki bir fonksiyon için uzaklık ve ağırlıklar, bir doğrusal program çiftinin iki yanıdır.

## Başka kitaplar

Cheney'in kitabı [@cheney1966], doğrusal ailelere ve rasyonel fonksiyonlara, algoritmalarla birlikte, klasik bir giriştir. Trefethen'in kitabı [@trefethen2019] aynı hikâyeyi hesap yönünden anlatır. Bu kitabın Bölüm 10'u en iyi yaklaşım, Bölüm 23 ile 25 arası ise rasyonel fonksiyonlar hakkındadır. Doğrudan ve ters teoremleri ve spline'ları içeren sistematik bir teori için bkz. [@devorelorentz1993].

Mathlib'de [@mathlib2026] sıfırları ve ekstrem noktalarıyla Chebyshev polinomları, baş katsayı için sınır (`Polynomial.Chebyshev.leadingCoeff_le_of_forall_abs_le_one`) ve bütün aralıkta sınırlı olan gerçek polinomlar için @thm:chba-growth sınırı (`Polynomial.Chebyshev.eval_iterate_derivative_le_of_forall_abs_le_one`) vardır. Haar uzayı, alternasyon üzerine bir teorem ve rasyonel yaklaşım üzerine bir teorem bulamadık.
