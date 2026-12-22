---
title: "Notlar"
source: content/N7-functional-analysis/12-schwartz-distributions/notes.md
source_hash: "391b0e05"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Fréchet'nin 1906 tarihli tezi, soyut bir küme üzerinde bir uzaklığı özellikleriyle tanımladı; ilk örnekleri arasında fonksiyon uzayları vardı [@frechet1906]. Banach'ın 1932 tarihli kitabı, normlu uzayların yanında, tam metrik vektör uzaylarını (F) türünden uzaylar adıyla inceledi [@banach1932].

Schwartz distribüsyonlar teorisini 1950 ve 1951 tarihli iki cildinde kurdu [@schwartz1950]. Test fonksiyonları uzayına topolojisini verdi, türevi @eq:lcvx-derivative ile tanımladı ve @exr:lcvx-schwartz1950 alıştırmasının yerel yapı teoremini ispatladı. Malgrange ve Ehrenpreis, sabit katsayılı her operatörün bir temel çözümü olduğunu birbirinden bağımsız olarak ispatladı [@malgrange1956; @ehrenpreis1954].

## Buradan nereye

N8, Bölüm 7, @eq:lcvx-comb limitinin arkasındaki Poisson toplama formülünü ispatlar. N8, Bölüm 8, test fonksiyonlarının yerine hızlı azalan fonksiyonların Schwartz uzayını koyar; bu uzayın duali ılımlı distribüsyonlar uzayıdır ve bölüm Fourier dönüşümünü ona genişletir. N9 Kısmi Diferansiyel Denklemler ve N11 Eliptik Denklemler, temel çözümlerin ve N8'in Sobolev uzaylarının üzerine kurulur.

## Başka kitaplar

Mathlib'de yarı normlar, `map_add_le_add` ile birlikte `Seminorm`, yarı norm aileleri `SeminormFamily`, bir ailenin topolojisi `WithSeminorms` olarak vardır [@mathlib2026]. Yerel dışbükey uzaylar `LocallyConvexSpace`'tir. Mathlib'de Fréchet uzayları için bir sınıf yoktur. Kısım 12.4'ün tümsek fonksiyonları `ContDiffBump`'tır. Test fonksiyonları, `TestFunction.fderivCLM` türeviyle birlikte `TestFunction`'dır. Distribüsyonlar `Distribution`'dır; bir fonksiyon için `Distribution.ofFun`, delta için `Distribution.delta`, türev için `Distribution.lineDerivCLM` vardır. N8'in Schwartz uzayı ve ılımlı distribüsyonları `SchwartzMap` ve `TemperedDistribution`'dır. Montel uzayları `MontelSpace`'tir. Fıçılı uzaylar, yani Banach-Steinhaus teoreminin bir biçiminin geçerli olduğu yerel dışbükey uzaylar, `BarrelledSpace`'tir ve her Fréchet uzayı bunlardan biridir.
