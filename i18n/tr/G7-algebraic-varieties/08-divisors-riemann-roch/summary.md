---
title: "Özet"
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/summary.md
source_hash: "33a6204d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Pürüzsüz bir projektif eğriden bir projektif varyeteye giden her rasyonel dönüşüm bir morfizmadır (@prop:cdiv-extend). $k$ üzerinde aşkınlık derecesi $1$ olan sonlu üreteçli her cisim, izomorfizma farkıyla yalnız bir pürüzsüz projektif eğrinin fonksiyon cismidir (@thm:cdiv-model).
- Derecesi $n$ olan sabit olmayan bir morfizmanın her lifinde, dallanma indeksleriyle sayıldığında, $n$ nokta vardır (@thm:cdiv-degree). Demek ki bir fonksiyonun böleninin derecesi $0$'dır (@cor:cdiv-degree-zero).
- $\deg D + 1 - l(D)$ eksikliği üstten sınırlıdır ve en büyük değeri $g$ cinsidir. $\deg D$ büyükse eksiklik $g$'ye eşittir (@thm:cdiv-riemann).
- $i(D) = l(D) - \deg D - 1 + g$ özel olma indeksi, esas kısımlar üzerindeki bağımsız koşulların sayısıdır (@prop:cdiv-index). $\Omega$'daki, repartisyonlar üzerindeki doğrusal formlar $k(C)$ üzerinde, boyutu $1$ olan bir uzay oluşturur (@prop:cdiv-dual) ve bölenleri kanonik sınıftır.
- Riemann-Roch teoremi: $l(D) - l(K - D) = \deg D + 1 - g$ (@thm:cdiv-riemann-roch). Demek ki $l(K) = g$ ve $\deg K = 2g - 2$'dir ve $\deg D \ge 2g - 1$ ise $l(D) = \deg D + 1 - g$'dir (@cor:cdiv-canonical-degree).
- $\deg D \ge 2g + 1$ ise $\varphi_D$ eğriyi bir projektif uzaya gömer (@prop:cdiv-large-degree). Cinsi $0$ olan eğriler $\mathbb{P}^1$'e, cinsi $1$ olan eğriler pürüzsüz düzlem kübiklerine izomorftur (@prop:cdiv-low-genus).
- Karakteristik $0$'da bir diferansiyelin rezidülerinin toplamı $0$'dır (@prop:cdiv-residues) ve sıfırdan farklı diferansiyellerin bölenleri kanonik bölenlerdir (@prop:cdiv-canonical).
- Derecesi $d$ olan pürüzsüz bir düzlem eğrisinin cinsi $(d - 1)(d - 2)/2$'dir (@thm:cdiv-plane-genus).
- Karakteristik $0$'da, derecesi $n \ge 1$ olan bir $C \to C'$ morfizması $2g(C) - 2 = n(2g(C') - 2) + \sum_p(e_p - 1)$ verir (@thm:cdiv-hurwitz).
- $\mathbb{C}$ üzerinde cins, Riemann yüzeyinin kulplarının sayısıdır (@prop:cdiv-link).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{ord}_p f$ | $f$'nin $p$ noktasındaki mertebesi | @sec:cdiv-curves |
| $\operatorname{div} f$ | $f$ fonksiyonunun böleni | @sec:cdiv-degree |
| $n_p(D)$ | $p$'nin $D$ bölenindeki katsayısı | @sec:cdiv-degree |
| $e_p$ | $p$'deki dallanma indeksi | @sec:cdiv-degree |
| $D \sim E$ | $D - E$ bir fonksiyonun bölenidir | @sec:cdiv-degree |
| $\operatorname{Cl}(C)$ | derecesi $0$ olan $\operatorname{Cl}^0(C)$ parçasıyla birlikte, bölen sınıflarının grubu | @sec:cdiv-degree |
| $L(D)$ | Riemann-Roch uzayı: $\operatorname{div} f + D \ge 0$ olan $f$ fonksiyonları ve $0$ | @sec:cdiv-spaces |
| $l(D)$ | $L(D)$'nin boyutu | @sec:cdiv-spaces |
| $\lvert D\rvert$ | $E \sim D$ efektif bölenlerinin doğrusal sistemi | @sec:cdiv-spaces |
| $\varphi_D$ | $L(D)$'nin bir tabanının verdiği, bir projektif uzaya giden dönüşüm | @sec:cdiv-spaces |
| $s(D)$ | $\deg D + 1 - l(D)$ eksikliği | @sec:cdiv-riemann |
| $g$ | cins | @sec:cdiv-riemann |
| $\mathcal{R}$ | repartisyonlar | @sec:cdiv-repartitions |
| $\mathcal{R}(D)$ | kutuplarına $D$'nin izin verdiği repartisyonlar | @sec:cdiv-repartitions |
| $i(D)$ | özel olma indeksi | @sec:cdiv-repartitions |
| $\Omega(D)$ | repartisyonlar üzerinde, $\mathcal{R}(D)$'de ve $k(C)$'de $0$ olan doğrusal formlar | @sec:cdiv-repartitions |
| $\Omega$ | $\Omega(D)$ uzaylarının birleşimi | @sec:cdiv-repartitions |
| $K$ | bir kanonik bölen | @sec:cdiv-repartitions |
| $\operatorname{Res}_p\omega$ | $\omega$'nın $p$'deki rezidüsü | @sec:cdiv-differentials |
