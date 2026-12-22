---
title: "Notlar"
source: content/N8-fourier-analysis/08-tempered-distributions/notes.md
source_hash: "6f2ae33b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Bochner'in 1932 tarihli kitabı, polinom hızıyla büyüyen fonksiyonlara, sıradan fonksiyonların biçimsel türevleri olarak genelleştirilmiş dönüşümler verir [@bochner1932]. @exr:tdis-bochner onu izler. Sobolev gömme teoremini 1938'de, bir bölge üzerinde genelleştirilmiş türevleri $L^p$'de olan fonksiyonlar için ispatladı [@sobolev1938]. Bu bölümün $H^s$ uzayları, $\mathbb{R}^n$ üzerinde $p = 2$ durumunun bütün gerçek mertebelere genişletilmiş hâlidir. Schwartz distribüsyonlar teorisini 1940'larda kurdu. Kitabının 1951 tarihli ikinci cildi ılımlı distribüsyonları ve onların Fourier dönüşümlerini tanımlar ve yapı teoremini ispatlar [@schwartz1950, Bölüm VII]. Dirac'ın $\delta$'sı teoriden eskidir ve fizikçiler onu, daha bir tanımı yokken başarıyla kullandı.

## Buradan nereye

Bölüm 9 ve 10 dönüşümü gruplara genişletir; orada frekansların yerini dual grup alır. N13 cildi, çarpanlar ve ilk örneği $\operatorname{pv} \frac1x$ olan tekil integraller için $L^p$ sınırlarını ispatlar. Sobolev uzayları ve temel çözümler kısmi diferansiyel denklemlerin başlıca araçlarıdır; tarak ise sayılar teorisinde teta fonksiyonlarıyla geri döner.

## Başka kitaplar

[@folland1999, Bölüm 9] distribüsyonları, ılımlı distribüsyonları ve Sobolev uzaylarını tek bir bölümde işler. [@hormander1983, Bölüm VII] bu bölümün sonuçlarını, Poisson toplama formülü ve temel çözümlerle birlikte, tam genellikte ispatlar ve analitik sorulara geçer.

Mathlib, `TemperedDistribution` uzayını zayıf-yıldız topolojisiyle, üzerindeki dönüşümü ise @eq:tdis-fourier eşitliği olan `TemperedDistribution.fourier_apply` ile tanımlar [@mathlib2026]. Delta `TemperedDistribution.delta`'dır; $\hat \delta = 1$ için `TemperedDistribution.fourier_delta_zero` vardır. `MeasureTheory.Lp.fourier_toTemperedDistribution_eq` teoremi, @prop:tdis-agreement önermesinin 2. maddesidir. Sobolev uzaylarını `TemperedDistribution.MemSobolev` yüklemi verir.
