---
title: "Plancherel teoremi"
source: content/N8-fourier-analysis/06-plancherel/index.md
source_hash: "44bd4be7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\chi = \mathbf{1}_{[-1/2, 1/2]}$ kutusunun dönüşümü $\hat \chi(\xi) = \frac{\sin \pi \xi}{\pi \xi}$'dir. Bölüm 5, bu dönüşümün karesinin doğru üzerindeki integralinin $1$ olduğunu buldu (@eq:ftr-sinc-square). Kutunun karesinin integrali de $1$'dir (@fig:plch-opening). Bu bölüm, bir fonksiyonun karesinin integrali ile dönüşümünün karesinin integralinin her zaman aynı olduğunu ispatlar ve bunu, karesi integrallenebilir her fonksiyona bir dönüşüm vermek için kullanır.

::: figure fig:plch-opening {fig=n8-plch-opening width=0.95}
Solda: kutunun karesi $\chi^2$; alanı $1$'dir. Sağda: $[-4, 4]$ üzerinde $\big(\frac{\sin \pi \xi}{\pi \xi}\big)^2$. $[-4, 4]$ üzerindeki gölgeli alan $0.9747$, bütün doğru üzerindeki alan $1$'dir.
:::

$\frac{\sin \pi x}{\pi x}$ fonksiyonunun karesi integrallenebilirdir, ama kendisi integrallenebilir değildir, dolayısıyla @def:ftr-fourier-transform tanımındaki integral onun dönüşümünü tanımlamaz. Dönüşümünün kutu olması beklenir. Plancherel teoremi bunu kesinleştirir: dönüşüm, $L^2(\mathbb{R}^n)$'nin kendi üzerine, uzunlukları ve açıları koruyan bir dönüşümüne genişler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- çarpma formülüyle Schwartz fonksiyonları için $\lVert \hat f \rVert_2 = \lVert f \rVert_2$ olduğunu ispatlamak;
- dönüşümü $L^2(\mathbb{R}^n)$'nin bir üniter operatörüne genişletmek ve onu yuvarlar üzerindeki integrallerin limiti olarak hesaplamak;
- $\int (\sin x / x)^4 \, dx$ gibi integralleri bir fonksiyonun ya da otokorelasyonunun normundan hesaplamak;
- Hermite fonksiyonlarıyla dönüşümün özdeğerlerini bulmak ve bu fonksiyonların tam ortonormal sistem oluşturduğunu ispatlamak;
- Hilbert dönüşümünü çarpanıyla tanımlamak ve bir esas değer olarak yazmak;
- Hausdorff-Young eşitsizliğini ifade etmek ve $p > 2$ üslerinin neden Bölüm 8'i gerektirdiğini söylemek.

## Ön koşullar

Bölüm 5'ten kurallarıyla (@prop:ftr-rules) birlikte $L^1$ üzerindeki dönüşüm (@def:ftr-fourier-transform), Gauss fonksiyonu (@thm:ftr-gaussian), $\mathcal{S}(\mathbb{R}^n)$ Schwartz uzayı (@def:ftr-schwartz) ve yoğunluğu (@prop:ftr-schwartz-dense), çarpma formülü (@thm:ftr-multiplication) ve Fourier ters çevirme teoremi (@thm:ftr-inversion) gerekir. N6'dan Hölder eşitsizliği (@thm:lsp-holder) ve $L^p$'nin tamlığı (@thm:lsp-riesz-fischer) gerekir. Ayrıca baskın yakınsaklık (@thm:mct-dominated), Fubini teoremi (@thm:fub-fubini) ve Riesz'in alt dizi teoremi (@prop:lsp-riesz-subsequence) gerekir. N7'den tam ortonormal sistemler (@def:hilb-complete-system) ve Parseval özdeşliği (@thm:hilb-parseval) gerekir. Kısım 6.3, N3'teki düzgün sürekli dönüşümlerin genişletilmesini (@thm:cmpl-extension), Kısım 6.6 ise N5'teki Dirichlet integralini (@prop:res-dirichlet-integral) ve esas değerleri (@def:res-principal-value) kullanır.

@def:ftr-fourier-transform tanımındaki gibi, $f \in L^1(\mathbb{R}^n)$ için $\hat f(\xi) = \int f(x) e^{-2\pi i x \cdot \xi} \, dx$'tir. $L^2(\mathbb{R}^n)$ üzerinde iç çarpım $\langle f, g \rangle = \int \overline{f} g$'dir; N7'deki gibi $f$'ye göre eşlenik doğrusaldır ve $\lVert f \rVert_2^2 = \langle f, f \rangle$'dir.
