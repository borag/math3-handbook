---
title: Özet
source: content/G4-manifolds/01-smooth-manifolds/summary.md
source_hash: "98b01baf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Küre, simit, projektif düzlem ve dönme grubunun her biri birden fazla harita gerektirir. İki haritanın örtüştüğü yerde $\varphi_\beta \circ \varphi_\alpha^{-1}$ geçiş dönüşümü onları karşılaştırır. $S^2$'nin iki stereografik haritası için bu dönüşüm, $\mathbf{u} \mapsto \mathbf{u}/\lVert \mathbf{u} \rVert^2$ ters çevirmesidir ve Jacobi determinantı $-1/\lVert \mathbf{u} \rVert^4$'tür (@prop:smf-stereographic-transition).
- İki harita, iki geçiş dönüşümü de pürüzsüz olduğunda pürüzsüz uyumludur. Pürüzsüz atlas, bir topolojik manifoldu örten uyumlu haritalar ailesidir. Her pürüzsüz atlas tek bir maksimal atlasın içinde yer alır (@thm:smf-maximal-atlas). Pürüzsüz manifold, maksimal bir atlasa, yani pürüzsüz yapısına sahip bir topolojik manifolddur (@def:smf-smooth-manifold).
- $\mathbb{R}$'nin $t \mapsto t^3$ haritası birim dönüşümle uyumlu değildir, bu yüzden ikinci bir pürüzsüz yapı verir (@prop:smf-cube-root). İki orijinli doğru, Hausdorff özelliği dışındaki her koşulu sağlar (@prop:smf-two-origins).
- Pürüzsüz manifold harita lemması, bir kümeden ve görüntüleri açık olan, geçiş dönüşümleri pürüzsüz olan dönüşümlerden, sayılabilir bir örtüden ve bir ayırma koşulundan bir manifold kurar (@thm:smf-chart-lemma).
- $\mathrm{GL}_n(\mathbb{R})$ gibi açık alt kümeler, pürüzsüz dönüşümlerin grafikleri ve manifoldların çarpımları manifolddur. $S^n$ küresinin iki stereografik haritası ve $2n + 2$ grafik haritası vardır ve bunlar tek bir pürüzsüz yapı verir (@thm:smf-sphere).
- Gerçek projektif uzay $\mathbb{R}P^n$'nin, geçiş dönüşümleri rasyonel olan $n + 1$ afin haritası vardır (@thm:smf-projective). $k$ boyutlu alt uzayların Grassmann manifoldu $\mathrm{Gr}(k, \mathbb{R}^n)$'nin doğrusal dönüşümlerin grafikleriyle verilen haritaları vardır ve $k(n - k)$ boyutlu bir manifolddur (@prop:smf-grassmannian-dimension).
- $SO(3)$ dönme grubu, yarıçapı $\pi$ olan kapalı yuvarın karşıt sınır noktalarının yapıştırılmasıyla elde edilir ve bu $\mathbb{R}P^3$'tür (@prop:smf-so3-ball). Cayley haritaları onu $3$ boyutlu kompakt bir pürüzsüz manifold yapar ve dördü onu örter (@thm:smf-so3).
- Sınırı olan bir manifoldun, kapalı üst yarı uzay $\mathbb{H}^n$ içine giden haritaları vardır. $\partial M$ sınırı, sınırı olmayan $n - 1$ boyutlu bir manifolddur ve içi $n$ boyutlu bir manifolddur (@thm:smf-boundary-manifold). Kapalı yuvarın sınırı $S^{n-1}$'dir ve karenin, bu haritaların izin vermediği köşeleri vardır.
- G3'teki her regüler yüzey, parametrizasyonları haritaların tersi olan pürüzsüz bir $2$-manifolddur (@prop:smf-regular-surface).
- Bilgisayarla, bir geçiş dönüşümü ve Jacobi matrisi birçok noktada test edilebilir. Bir dönmenin ekseni ve açısı, yuvardaki noktası ve Cayley vektörü hesaplanabilir (@alg:smf-transition, @alg:smf-axis-angle).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{R}P^n$ | $n$ boyutlu gerçek projektif uzay | @sec:smf-projective |
| $\mathrm{Gr}(k, \mathbb{R}^n)$ | Grassmann manifoldu, bir vektör uzayının $k$ boyutlu alt uzaylarının kümesi, $\mathrm{Gr}(k, V)$ olarak da yazılır | @sec:smf-projective |
| $\mathbb{H}^n$ | $\mathbb{R}^n$'nin kapalı üst yarı uzayı, $x^n \geq 0$ olan noktalar | @sec:smf-boundary |
| $\partial M$ | sınırı olan bir $M$ manifoldunun sınırı | @sec:smf-boundary |
| $\operatorname{Int} M$ | sınırı olan bir $M$ manifoldunun içi | @sec:smf-boundary |
