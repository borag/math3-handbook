---
title: "Ilımlı distribüsyonlar ve Fourier dönüşümleri"
source: content/N8-fourier-analysis/08-tempered-distributions/index.md
source_hash: "58c7ed0a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G_\delta(x) = \delta^{-1/2} e^{-\pi x^2/\delta}$ Gauss fonksiyonunun alanı her $\delta > 0$ için $1$'dir. $\delta \to 0$ iken bütün alanını $0$ noktasında toplar. $e^{-\pi \delta \xi^2}$ dönüşümü ise aynı anda yayılır ve her $\xi$'de $1$'e yakınsar (@fig:tdis-opening). Demek ki $0$'daki birim kütlenin dönüşümü $1$ sabiti olmalıdır. Birim kütle bir fonksiyon değildir, $1$ sabiti de ne integrallenebilirdir ne de karesi integrallenebilirdir. Bölüm 5 ve 6'nın dönüşümlerinin hiçbiri onlara uygulanamaz.

::: figure fig:tdis-opening {fig=n8-tdis-opening width=0.95}
Solda: $\delta = 1, \frac14, \frac1{16}$ için, yükseklikleri $1, 2, 4$ ve alanı $1$ olan $G_\delta$ Gauss fonksiyonları. Sağda: bunların genişleyen ve $1$ sabitine yakınsayan $e^{-\pi \delta \xi^2}$ dönüşümleri.
:::

Bu bölüm ikisine de bir dönüşüm verir. Buradaki nesneler ılımlı distribüsyonlar, yani Schwartz uzayı üzerindeki sürekli doğrusal fonksiyonellerdir. Bunların arasında her $p$ için $L^p$, sonlu ölçüler, polinom hızıyla büyüyen fonksiyonlar ve bütün bunların her türevi vardır. Cildin dönüm noktası olan @thm:tdis-isomorphism, Fourier dönüşümünün bu uzaydan kendi üzerine, iki yönde de sürekli, birebir örten bir dönüşüm olduğunu söyler. $L^2$ üzerinde bu, Plancherel teoreminin üniter operatörüdür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun, bir ölçünün ya da bir distribüsyonun ılımlı olup olmadığına, sonlu sayıda Schwartz yarı normuyla verilen bir sınırla karar vermek;
- her işlemi test fonksiyonuna taşıyarak ılımlı distribüsyonların türevini almak, onları çarpmak, ötelemek ve evrişimlerini almak;
- deltaların, polinomların, dalgaların, işaret fonksiyonunun ve $\frac1x$'in esas değerinin dönüşümlerini hesaplamak;
- dönüşümün, ılımlı distribüsyonlar uzayının zayıf-yıldız topolojisinde bir homeomorfizması olduğunu ispatlamak ve her adımı hangi teoremin verdiğini söylemek;
- periyodik bir distribüsyonu Fourier serisine açmak ve Dirac tarağının kendi dönüşümü olduğunu ispatlamak;
- pürüzsüzlüğü $H^s(\mathbb{R}^n)$ Sobolev uzaylarıyla ölçmek ve $u - \Delta u = f$ denklemini bir bölmeyle çözmek.

## Ön koşullar

Bölüm 5'ten yarı normlarıyla birlikte Schwartz uzayı (@def:ftr-schwartz), dönüşümün bu uzayı koruduğunu söyleyen teorem (@thm:ftr-schwartz-invariant), çarpma formülü (@thm:ftr-multiplication) ve ters çevirme (@thm:ftr-inversion) gerekir. Bölüm 6'dan Plancherel teoremi (@thm:plch-plancherel) ve Hilbert dönüşümü (@def:plch-hilbert) gerekir. Kısım 8.6, Poisson toplama formülünü (@thm:psum-poisson, @thm:psum-lattice) kullanır, Kısım 8.7 ise çember üzerindeki Sobolev uzaylarıyla (@def:ltwo-sobolev) karşılaştırma yapar. N6'dan baskın yakınsaklık (@thm:mct-dominated), Fubini teoremi (@thm:fub-fubini), Hölder eşitsizliği (@thm:lsp-holder), yumuşatma (@prop:lsp-mollify) ve kutupsal koordinatlar (@thm:cvar-polar) gerekir. N7'den zayıf-yıldız topoloji (@def:wtop-weak-star) ve distribüsyonlar (@def:lcvx-distribution) gerekir.

Bazı alıştırmalar ayrıca Riesz-Fréchet (@thm:hilb-riesz-frechet) ve Hahn-Banach (@thm:hahn-complex) teoremlerini, $L^1$'in dualini (@thm:refl-l1-dual), özdeşlik teoremini (@thm:cif-identity) ve Dirichlet integralini (@prop:res-dirichlet-integral) kullanır.

N7, Bölüm 12 distribüsyonları açık bir küme üzerinde tanımlar. Kullandıklarımızı oradan, $a$'daki delta için $\delta_a$ ve esas değer için $\operatorname{pv} \frac1x$ gösterimleriyle (@prop:lcvx-principal-value) hatırlatırız. $\langle \cdot , \cdot \rangle$ bu ciltte bir iç çarpım olduğundan, N7'nin $\langle T, \varphi \rangle$ diye yazdığı eşleşme için $T(\varphi)$ yazarız. Önceki gibi $\hat \varphi(\xi) = \int \varphi(x) e^{-2\pi i x \cdot \xi} \, dx$ ve $\check \varphi(x) = \hat \varphi(-x)$'tir.
