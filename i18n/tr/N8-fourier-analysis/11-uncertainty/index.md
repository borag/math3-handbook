---
title: "Belirsizlik ilkeleri"
source: content/N8-fourier-analysis/11-uncertainty/index.md
source_hash: "259b88ca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$e^{-\pi a x^2}$ Gauss fonksiyonunun dönüşümü $a^{-1/2} e^{-\pi \xi^2 / a}$'dır. $a = 4$ için fonksiyon dar, dönüşümü geniştir. $a = \frac14$ için fonksiyon geniş, dönüşümü dardır (@fig:uncp-opening). Fonksiyonun, yüksekliğinin yarısındaki genişliği $2 \sqrt{\ln 2 / (\pi a)}$, dönüşümünki ise $2 \sqrt{a \ln 2 / \pi}$'dir. Çarpım her $a$ için $\frac{4 \ln 2}{\pi} = 0.8825$'tir.

::: figure fig:uncp-opening {fig=n8-uncp-opening width=0.95}
Solda: $a = \frac14, 1, 4$ için $e^{-\pi a x^2}$ Gauss fonksiyonları. Sağda: yükseklikleri $2, 1, \frac12$ olan dönüşümleri. Noktalar her yüksekliğin yarısını işaretler.
:::

Bu bölüm hiçbir fonksiyonun bu alışverişten kaçamayacağını gösterir. Sonuçlar belirsizlik ilkeleridir ve her birinin kendi genişlik ölçüsü vardır. Heisenberg eşitsizliği varyansları kullanır. Hardy teoremi Gauss sınırlarını, Paley-Wiener teoremi ise desteği kullanır. Sonlu devirli bir grup üzerinde, bir fonksiyonun $0$ olmadığı noktaları sayarız. Son kısım bir fonksiyonu, kayan bir pencereyle, zamanda ve frekansta birlikte betimler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun ve dönüşümünün yayılımlarını hesaplamak ve çarpımlarını $\frac{1}{4\pi}$ ile karşılaştırmak;
- Heisenberg eşitsizliğini $L^2(\mathbb{R})$ üzerinde ispatlamak ve eşitliği sağlayan bütün fonksiyonları bulmak;
- eşitsizliği harmonik osilatörün en küçük özdeğeri olarak açıklamak;
- Hardy teoremini sektörler için bir maksimum ilkesiyle ispatlamak;
- bant sınırlı bir fonksiyonu, $\mathbb{C}$'ye genişlemesinin büyümesinden tanımak;
- $\mathbb{Z}/N\mathbb{Z}$ üzerindeki bir fonksiyonun ve dönüşümünün desteklerini sınırlamak;
- bir kısa zamanlı Fourier dönüşümü hesaplamak ve bir spektrogramı okumak.

## Ön koşullar

Bölüm 5'ten Gauss fonksiyonunun dönüşümü (@thm:ftr-gaussian), öteleme ve ölçekleme kuralları (@prop:ftr-rules) ve ters çevirme (@thm:ftr-inversion) gerekir. Bölüm 6'dan Plancherel teoremi (@thm:plch-plancherel) ve Hermite fonksiyonları (@def:plch-hermite) gerekir. Kısım 11.5, Kısım 7.6'nın bant sınırlı fonksiyonlarının (@def:psum-band-limited) incelenmesini sürdürür. N5'ten tam fonksiyonlar (@def:hol-entire), özdeşlik teoremi (@thm:cif-identity), Liouville teoremi (@thm:cif-liouville) ve maksimum modül ilkesi (@cor:cif-maximum-boundary) gerekir. N6'dan baskın yakınsaklık (@thm:mct-dominated), Fubini teoremi (@thm:fub-fubini) ve mutlak sürekli fonksiyonlar (@def:ldiff-absolutely-continuous) gerekir. Kısım 11.6, $\mathbb{Z}/N\mathbb{Z}$ üzerindeki dönüşümü (@def:fagr-fourier) kullanır ve onu hatırlatır.

Önceki gibi $\hat f(\xi) = \int f(x) e^{-2\pi i x \xi} \, dx$ ve $\langle f, g \rangle = \int \overline{f} g$'dir. $f \in L^2(\mathbb{R})$ için, $f$'nin $\mathcal{F} f$ Fourier-Plancherel dönüşümünü (@def:plch-transform-l2) de $\hat f$ ile gösteririz. $L^2(\mathbb{R})$'nin normu, alt indissiz olarak $\lVert \cdot \rVert$'dir. $L^2(\mathbb{R})$'de olmayan bir $g$ fonksiyonu için $\lVert g \rVert = \infty$ alırız. $x \mapsto x f(x)$ ve $\xi \mapsto \xi \hat f(\xi)$ fonksiyonları için $xf$ ve $\xi \hat f$ yazarız.
