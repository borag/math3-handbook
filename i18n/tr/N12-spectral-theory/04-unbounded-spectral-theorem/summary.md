---
title: "Özet"
source: content/N12-spectral-theory/04-unbounded-spectral-theorem/summary.md
source_hash: "c2767909"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $H^2(\mathbb{R})$ üzerindeki $-\frac{d^2}{dx^2}$, dönüşümün $4\pi^2 \xi^2$ çarpanıdır. Sınırsızdır, spektrumu $[0, \infty)$'dur, özdeğeri yoktur ve spektral izdüşümleri $\chi_\Omega(4\pi^2 \xi^2)$ çarpanlarıdır (@eq:spub-laplacian-projections).
- Sınırsız bir $f$ Borel fonksiyonunun izdüşüm değerli bir ölçüye göre integrali, $\int |f|^2 \, d\mu_x < \infty$ olan vektörlerin yoğun $D_f$ tanım kümesi üzerinde vardır. İntegral kapalı ve normaldir, eşleniği $\int \bar f \, dE$'dir ve gerçek $f$ için öz-eşleniktir (@prop:spub-integral). Toplamlar ve çarpımlar genel olarak yalnızca genişlemeler verir.
- Spektral teorem: her öz-eşlenik $A$, $\mathbb{R}$ üzerinde tek bir $E$ izdüşüm değerli ölçüsü için $\int \lambda \, dE(\lambda)$'dır (@thm:spub-spectral). İspat, üniter Cayley dönüşümünün ölçüsünü çemberden doğruya taşır ve $1$ noktası kütle taşımaz (@lem:spub-image).
- $f(A) = \int f \, dE$ fonksiyonel hesabı her $f$ Borel fonksiyonu için tanımlıdır (@def:spub-functional-calculus). Ayrılabilir bir uzayda $A$, gerçek bir fonksiyonla çarpmaya üniter olarak denktir (@thm:spub-multiplication-form). Spektrum, $E$'nin desteği ve fonksiyonun esas görüntüsüdür; özdeğerler $E$'nin atomlarıdır (@prop:spub-spectrum-support).
- Öz-eşlenik operatörler, spektral izdüşümleri değişmeli olduğunda, buna denk olarak rezolventleri değişmeli olduğunda, güçlü değişmelidir (@def:spub-strongly-commuting, @prop:spub-commuting-resolvents). Bunların sonlu bir ailesinin $\mathbb{R}^n$ üzerinde ortak bir izdüşüm değerli ölçüsü ve ortak bir çarpma biçimi vardır (@thm:spub-joint). Ortak değişmez bir öz tanım kümesi üzerinde değişmeli olmak yetmez (@exr:spub-nelson).
- $\mathbb{R}^n$ üzerindeki $-\Delta$'nın saf mutlak sürekli spektrumu $[0, \infty)$'dur ve $f(-\Delta)$, $f(4\pi^2 |\xi|^2)$ çarpanıdır (@prop:spub-laplacian). $e^{-\pi x^2}$'nin spektral ölçüsünün yoğunluğu $e^{-\lambda/2\pi}/(2\pi\sqrt\lambda)$, kütlesi $\frac{1}{\sqrt 2}$'dir (@ex:spub-gaussian). Sinüs dönüşümü yarı doğru üzerindeki Dirichlet operatörünü köşegenleştirir; salınıcının Hermite tabanı ve $2\pi(2n + 1)$ özdeğerleri vardır (@prop:spub-oscillator).
- Öz-eşlenik bir operatörün, ancak ve ancak, katlılıkları sonlu ve sonsuza ıraksayan özdeğerlerle, özvektörlerden oluşan ortonormal bir tabanı varsa kompakt rezolventi vardır (@def:spub-compact-resolvent, @thm:spub-compact-resolvent). Bir aralıktaki Dirichlet operatörü ve periyodik operatör örneklerdir (@ex:spub-dirichlet-interval, @ex:spub-periodic); $[0, \pi]$ üzerindeki Dirichlet operatörünün ısı çekirdeği bir sinüs serisidir (@ex:spub-heat-interval).
- Periyodik bir kutuda hızlı Fourier dönüşümü $f(-\frac{d^2}{dx^2})$'yi hesaplar (@alg:spub-fft-calculus) ve kutu, doğru üzerindeki yanıtın periyodikleştirmesini hesaplar (@eq:spub-periodization). Tek genişleme, bir aralıktaki Dirichlet operatörünü kutuya indirger (@alg:spub-sine-calculus).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $D_f$ | bir $f$ Borel fonksiyonunun izdüşüm değerli bir ölçüye göre integralinin tanım kümesi | @sec:spub-integrals |
| $E(\Omega)$ | öz-eşlenik bir operatörün $\Omega$ Borel kümesi için spektral izdüşümü | @sec:spub-theorem |
| $f(A)$ | öz-eşlenik bir $A$ operatörünün, bir $f$ Borel fonksiyonuna uygulanan fonksiyonel hesabı | @sec:spub-multiplication |
| $A_D^{+}$ | $u(0) = 0$ ile, yarı doğru üzerinde $-\frac{d^2}{dx^2}$ Dirichlet operatörü | @sec:spub-examples |
| $\Delta_{\mathrm{per}}$ | $[0, 1]$ üzerinde periyodik $\frac{d^2}{dx^2}$ Laplasyeni | @sec:spub-compact-resolvent |
| $A_L$ | $L$ uzunluklu periyodik bir kutuda $-\frac{d^2}{dx^2}$ operatörü | @sec:spub-computing |
