---
title: "Diferansiyel denklemlere ilk uygulamalar"
source: content/N8-fourier-analysis/12-applications-to-differential-equations/index.md
source_hash: "adbf21f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$u - u'' = f$ denklemini doğru üzerinde çözmek için iki kez integral almadık. Bölüm 5 dönüşümleri aldı, $1 + 4\pi^2 \xi^2$'ye böldü ve geri döndü. @fig:fpde-opening içindeki resim bu yolu gösteriyor. Bu bölüm bu yolu fiziğin dört denklemi için izler: ısı, dalgalar, bir yarı düzlemde kararlı bir sıcaklık ve serbest bir kuantum parçacığının hareketi.

::: figure fig:fpde-opening {fig=n8-fpde-opening width=0.9}
$\Delta$'yı uygulamanın iki yolu. Doğrudan yol türev alır. Öbür yol dönüşümü alır, $-4\pi^2 |\xi|^2$ ile çarpar ve ters dönüşümü alır.
:::

Dönüşümden sonra her denklem, her $\xi$ frekansı için bir denklem olmak üzere, $t$ zamanına göre bir adi diferansiyel denklemdir. Isının $e^{-4\pi^2 t |\xi|^2}$ çarpanı yüksek frekansları küçültür. Dalgaların çarpanları enerjiyi korur, Schrödinger denkleminin çarpanının ise mutlak değeri $1$'dir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{R}^n$ üzerinde ısı denklemini $\mathcal{S}$, $L^p$, $L^\infty$ ve $\mathcal{S}'$'deki veriler için çözmek ve çözümün verilere hangi anlamda yakınsadığını söylemek;
- polinom hızıyla büyüyen çözümler için tekliği ispatlamak;
- dalga denklemini çözmek, d'Alembert formülünü çıkarmak ve enerjinin sabit olduğunu ispatlamak;
- bir yarı düzlemde, sınır değerleri verilmiş sınırlı harmonik fonksiyonu ve eşleniğini bulmak;
- $\mathcal{S}'$ ve $L^2$ üzerinde Fourier çarpanlarını tanımlamak ve $u - \Delta u = f$'nin $H^s$ ölçeğinde iki türev kazandırdığını göstermek;
- serbest Schrödinger denklemini çözmek ve $L^2$ normları sabitken çözümlerinin azaldığını ispatlamak.

## Ön koşullar

Bölüm 5'ten ters çevirme (@thm:ftr-inversion), evrişim teoremi (@thm:ftr-convolution) ve Gauss çekirdeği (@eq:ftr-gauss-kernel) gerekir. Bölüm 6'dan Plancherel teoremi (@thm:plch-plancherel) ve Hilbert dönüşümü (@def:plch-hilbert) gerekir. Bölüm 8'den ılımlı distribüsyonlar (@def:tdis-tempered), yavaş artan fonksiyonlar (@def:tdis-temperate-growth), dönüşümün kuralları (@prop:tdis-rules, @thm:tdis-isomorphism) ve gömmeleriyle (@thm:tdis-sobolev-embedding) birlikte Sobolev uzayları (@def:tdis-sobolev) gerekir. Kısım 4.5, çember üzerinde ısı denklemini çözer.

N2'den [[heat-equation|ısı denklemi]] ve [[laplacian|Laplace operatörü]] gerekir. N5'ten yansıma ilkesiyle (@thm:harm-schwarz-reflection) birlikte harmonik fonksiyonlar, Liouville teoremi (@cor:harm-liouville) ve özdeşlik teoremi (@thm:cif-identity) gerekir. N6'dan baskın yakınsaklık (@thm:mct-dominated), integral işareti altında türev alma (@thm:mct-parameter-derivative), Young eşitsizliği (@prop:lsp-young-convolution) ve $L^p$'de ötelemenin sürekliliği (@prop:lsp-translation) gerekir.
