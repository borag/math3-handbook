---
title: Özet
source: content/G2-classical-geometry/08-projective-plane/summary.md
source_hash: "bff96705"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Afin bir düzlem, paralel doğruların her sınıfına sonsuzdaki bir nokta verildiğinde daha büyük bir düzlem olur ve bu noktalar sonsuzdaki doğruyu oluşturur (@def:rpp-point-at-infinity). $\mathbb{R}^2$ için bu düzlem, $\mathbb{R}^3$ içinde $0$'dan geçen doğruların kümesidir.
- $\mathbf{P}(V)$ projektif uzayının noktaları, $V$'nin $1$ boyutlu alt uzaylarıdır (@def:rpp-projective-space). $\mathbf{P}^2(F)$ içinde iki noktanın birleştirdiği doğru ve iki doğrunun kesiştiği nokta vektörel çarpımlarla bulunur (@thm:rpp-join-meet). Bir determinant $0$ olduğunda üç nokta doğrusaldır (@thm:rpp-collinear-det). Afin haritalar düzlemi örter (@def:rpp-affine-chart).
- Bir projektif düzlem P1'den P3'e kadar aksiyomları sağlar (@def:rpp-projective-plane). Sonlu bir projektif düzlemin bir $n$ mertebesi vardır: her doğru üzerinde $n + 1$ nokta, toplamda $n^2 + n + 1$ nokta bulunur (@thm:rpp-counts, @def:rpp-order). Fano düzlemi $\mathbf{P}^2(\mathbb{F}_2)$'dir (@prop:rpp-fano).
- Sonsuzdaki noktalarıyla birlikte bir afin düzlem bir projektif düzlemdir. Bir doğrusu çıkarılmış bir projektif düzlem ise bir afin düzlemdir (@thm:rpp-affine-completion).
- Bir projektif düzlemin duali bir projektif düzlemdir, bu yüzden her teoremin duali de bir teoremdir (@thm:rpp-duality).
- Desargues teoremi $\mathbf{P}^2(F)$ içinde geçerlidir (@thm:rpp-desargues). Uzayda yalnızca geliş ilişkileriyle geçerlidir (@prop:rpp-desargues-space). Karşıtı da geçerlidir (@cor:rpp-dual-desargues). Moulton düzlemi Desargues düzlemi değildir (@thm:rpp-moulton).
- Pappus teoremi $\mathbf{P}^2(F)$ içinde geçerlidir (@thm:rpp-pappus) ve Desargues teoremini gerektirir (@thm:rpp-hessenberg). Bir bölme halkası üzerinde bu teorem ancak ve ancak halka değişmeli ise geçerlidir (@thm:rpp-pappus-commutative), bu yüzden kuaterniyonlar üzerinde bozulur.
- $\mathbb{RP}^2$, karşılıklı sınır noktaları yapıştırılmış bir disktir. Bir doğru onu ikiye ayırmaz (@prop:rpp-line-not-separating) ve her doğrunun çevresinde bir Möbius şeridi vardır.
- @alg:rpp-join-meet ve @alg:rpp-enumerate, $\mathbf{P}^2(\mathbb{F}_p)$ içinde hesap yapar. Testler, küçük düzlemlerin her konfigürasyonunda iki teoremi kontrol eder.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbf{P}(V)$ | $V$ vektör uzayının projektif uzayı | @sec:rpp-homogeneous |
| $\mathbf{P}^2(F)$ | $F$ cismi üzerindeki projektif düzlem | @sec:rpp-homogeneous |
| $[x : y : z]$ | $(x, y, z)$ ile gerilen $\mathbf{P}^2(F)$ noktası | @sec:rpp-homogeneous |
| $\mathbb{RP}^2$ | gerçek projektif düzlem $\mathbf{P}^2(\mathbb{R})$ | @sec:rpp-homogeneous |
| $AB \cap A'B'$ | $AB$ ve $A'B'$ doğrularının ortak noktası | @sec:rpp-desargues-pappus |
