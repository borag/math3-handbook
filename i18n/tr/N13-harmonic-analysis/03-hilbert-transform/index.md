---
title: "Hilbert dönüşümü"
source: content/N13-harmonic-analysis/03-hilbert-transform/index.md
source_hash: "e195435a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$L^2(\mathbb{R})$ üzerinde Hilbert dönüşümü, Fourier dönüşümünü $-i \operatorname{sgn} \xi$ ile çarpar. Demek ki her $\lVert f \rVert_2$ normunu korur. Öteki $\lVert f \rVert_p$ normlarına ne yapar? @exr:plch-hilbert-interval alıştırmasındaki gibi, $1_{[0, 1]}$ bloğunun dönüşümü şudur:
$$ H 1_{[0,1]}(x) = \frac1\pi \log \Big| \frac{x}{x - 1} \Big| . $$ {#eq:hht-block}
@fig:hht-opening onu gösteriyor. Blok her $L^p$'dedir. Dönüşümü, $0$ ve $1$'deki logaritmalar yüzünden, sınırlı değildir. İntegrallenebilir de değildir, çünkü büyük $|x|$ için $\frac{1}{\pi x}$'e yakındır. Demek ki $H$ ne $L^\infty$ üzerinde ne de $L^1$ üzerinde sınırlıdır. Ama $1 < p < \infty$ olan her $p$ için $|H 1_{[0,1]}|^p$'nin integrali sonludur.

::: figure fig:hht-opening {fig=n13-hht-opening width=0.8}
$1_{[0,1]}$ bloğu (kesikli) ve Hilbert dönüşümü. Dönüşüm $0$'da $-\infty$'a, $1$'de $\infty$'a gider ve $x = 2$'de değeri $\frac{1}{\pi} \log 2 = 0.2206$'dır. $\frac{1}{\pi x}$ eğrisi (ince) azalmayı gösterir.
:::

Bu bölüm, $1 < p < \infty$ için $H$'nin $L^p(\mathbb{R})$ üzerinde sınırlı olduğunu ispatlar ve $p = 1$'de geriye ne kaldığını bulur. $\frac{1}{\pi x}$ çekirdeği integrallenebilir değildir, dolayısıyla çekirdeğin büyüklüğünden hiçbir sınır çıkmaz. Her ispat, çekirdeğin $0$'ın iki yanındaki parçalarının birbirini götürdüğünü kullanmak zorundadır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $H$'nin $L^p$ üzerindeki sınırını cebirsel bir özdeşlikle ispatlamak ve $p = 2, 4, 8, \dots$ için sabitleri vermek;
- $p = 1$'deki zayıf sınırı, $f$'yi iyi bir parçaya ve kötü bir parçaya ayırarak ispatlamak;
- ölçüsü sonlu her $E$ kümesi için, $|H 1_E| > \alpha$ olan kümenin ölçüsünü bulmak;
- çekirdeğin bütün kesilmelerini aynı anda denetlemek ve hemen her $x$ için $Hf(x)$'i bir limit olarak bulmak;
- Fourier serilerinin ve Fourier integrallerinin $1 < p < \infty$ için $L^p$'de yakınsadığı sonucunu çıkarmak;
- Rademacher ve Menshov teoremini ispatlamak ve Carleson teoreminin buna ne eklediğini söylemek;
- sınırları dizilere aktarmak;
- Hilbert dönüşümlerini ve düzey kümelerini hesaplamak.

## Ön koşullar

N8'den $L^2(\mathbb{R})$ üzerindeki Hilbert dönüşümü (@def:plch-hilbert, @thm:plch-hilbert-unitary, @prop:plch-principal-value) ve Fourier serileri (@def:fser-partial-sum, @thm:fejr-fejer) gerekir. Bölüm 1'den zayıf $L^p$ (@def:hmx-weak-lp), doğan güneş lemması (@lem:hmx-rising-sun) ve @thm:hmx-majorant gerekir. Bölüm 2'den Riesz ve Thorin teoremi (@thm:hip-riesz-thorin) ve kısıtlı zayıf tip (@thm:hip-restricted) gerekir. N6'dan maksimal fonksiyon (@thm:ldiff-maximal-inequality, @prop:ldiff-maximal-lp) ve ölçüde yakınsama (@prop:lsp-modes) gerekir.

Metin gerçek demedikçe bütün fonksiyonlar karmaşık değerlidir ve $\log$ doğal logaritmadır. $f \in L^2(\mathbb{R})$ için N8'deki $\mathcal{F} f$ dönüşümünü $\hat f$ ile gösteririz. $S(\mathbb{R})$, ölçüsü sonlu bir kümenin dışında sıfır olan basit fonksiyonların uzayıdır.
