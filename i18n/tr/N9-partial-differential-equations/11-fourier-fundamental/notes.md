---
title: "Notlar"
source: content/N9-partial-differential-equations/11-fourier-fundamental/notes.md
source_hash: "cb3594ea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Poisson ve Kirchhoff'un formülleri, temel çözümlerin her teorisinden eskidir. Schwartz'ın distribüsyonlar teorisi bu kavrama kesin biçimini verdi [@schwartz1950]. Ehrenpreis [@ehrenpreis1954] ve Malgrange [@malgrange1956], sabit katsayılı her operatörün bir temel çözümünün olduğunu ispatladı (@exr:pfs-malgrange1956). Wagner, @thm:pfs-malgrange teoremindeki kısa formülü 2009'da yayımladı [@wagner2009].

Teoremden kısa bir süre sonra Lewy uzmanları şaşırttı. Onun $1$. mertebeden denkleminin katsayılarının derecesi $1$'dir ve sağ tarafı pürüzsüzdür, ama hiçbir açık küme üzerinde çözümü yoktur [@lewy1957] (@exr:pfs-lewy1957).

Sommerfeld 1912'de Helmholtz denkleminin Green fonksiyonlarını inceledi ve sonsuzdaki koşulu buldu [@sommerfeld1912]. Klein [@klein1926] ve Gordon [@gordon1926], @prop:pfs-klein-gordon önermesinin denklemini 1926'da, göreliliğe uyan bir elektron dalga denklemi olarak yazdı.

## Buradan nereye

Değişken katsayılar için katsayılar bir noktada dondurulur, oradaki temel çözüm alınır ve hata düzeltilir. @eq:pfs-parametrix içindeki parametriks bu yöntemin ilk adımıdır. Dağılma, doğrusal olmayan dalgalar teorisinin başlangıcıdır; orada bir paketin yayılması onun dikleşmesini dengeleyebilir.

## Başka kitaplar

[@evans2010, Kısım 4.3], bu bölümün denklemleriyle, dönüşüm yöntemlerini içerir. [@folland1995, Bölüm 4 ve 5] ısı ve dalga çekirdeklerini distribüsyonlarla çıkarır. Genel teori [@hormander1983, Bölüm VII] içindedir.

Mathlib'de ılımlı distribüsyonların dönüşümü vardır; $\hat\delta = 1$ için `TemperedDistribution.fourier_delta_zero`, Laplace operatörünün sembolü için `TemperedDistribution.laplacian_eq_fourierMultiplierCLM` bulunur [@mathlib2026]. Malgrange-Ehrenpreis teoremi Mathlib'de yoktur.
