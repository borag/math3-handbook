---
title: Kürede ve Gauss uzayında ölçü yoğunlaşması
source: content/P8-high-dimensional-probability/03-concentration/index.md
source_hash: "ec6390e9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yeryüzünde, ekvatorun çevresinde yarıçapın $-\frac1{10}$ ve $\frac1{10}$ katı yükseklikleri arasında kalan kuşak, alanın $\%10$'unu kaplar. $\mathbb{R}^{1000}$ uzayının birim küresinde aynı $\lvert x_1 \rvert \le \frac1{10}$ kuşağı, ölçünün $\%99.8$'ini taşır. Hiçbir yön özel değildir, bu yüzden aynısı başka her ekvatorun çevresindeki kuşak için de doğrudur. @fig:cms-opening, $n$'nin dört değeri için kürenin rastgele noktalarını gösteriyor.

::: figure fig:cms-opening {fig=p8-cms-opening width=1.0 panels=4}
$\mathbb{R}^n$ içindeki kürenin $\lvert x_1 \rvert \le \frac1{10}$ kuşağı, $n = 3$, $30$, $100$ ve $1000$ için. Düşey eksen $x_1$'dir, yatay eksen diğer koordinatların rastgele bir işaretle alınan uzunluğudur ve her panel $200$ rastgele nokta gösterir. Kuşağın ölçüleri $0.100$, $0.408$, $0.680$ ve $0.998$'dir.
:::

$x_1$ koordinatı küre üzerinde bir fonksiyondur. Bu bölüm aynısını hızlı değişmeyen her fonksiyon için ispatlar. $x$ ve $y$ noktaları arasında $f$ en çok $\lvert x - y \rvert$ kadar değişiyorsa $f$, uzayın büyük kısmında bir sayıya yakındır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kürenin bir takkesinin ölçüsünü sınırlamak ve onu her boyut için hesaplamak;
- iki önerme arasında geçiş yapmak: büyük kümelerin büyük komşulukları vardır ve Lipschitz fonksiyonları neredeyse sabittir;
- bir Gauss vektörünün Lipschitz fonksiyonunun yoğunlaşmasını, iki bağımsız kopyanın döndürülmesiyle ispatlamak;
- yoğunlaşmayı Lipschitz dönüşümleriyle küreye, küpe ve yuvara taşımak;
- $N$ noktayı, boyutu $\log N$ mertebesinde olan bir uzaya, bütün uzaklıklarda küçük değişimlerle izdüşürmek;
- bir Gauss vektörünün bir normunun dalgalanmalarının ölçeğini bulmak ve yoğunlaşmanın nerede başarısız olduğunu görmek.

## Ön koşullar

$\psi_2$ normuna (@def:sgv-psi2, @thm:sgv-equivalence) ve bir Gauss vektörünün yönüne (@lem:rvd-direction) ihtiyacınız var. P1 ve P3'ten ortancaya (@sec:rv-quantiles), Chernoff sınırına (@thm:chernoff-bound) ve Gauss vektörlerinin doğrusal dönüşümlerine (@prop:lind-gaussian-linear) ihtiyacınız var. N6'dan yüzey ölçüsüne (@def:cvar-surface-measure), Jensen eşitsizliğine (@prop:lsp-jensen) ve Tonelli teoremine (@thm:fub-tonelli) ihtiyacınız var. N3'ten metrik uzayların [[lipschitz-map|Lipschitz dönüşümleri]] konusuna ihtiyacınız var.

Bütün $x$ ve $y$ için $\lvert f(x) - f(y) \rvert \le L \, d(x, y)$ ise $f$ fonksiyonu $L$-Lipschitz'dir. $\mathbb{R}^n$ üzerinde ve onun alt kümelerinde $d$, metin başka bir uzaklık belirtmedikçe $\lvert x - y \rvert$ Öklid uzaklığıdır. Önceki gibi $g$ bir standart Gauss vektörüdür, $\theta$, $S^{n-1}$ üzerinde $\sigma_{n-1}$ dağılımıyla düzgün dağılmıştır ve $C$ ile $c$ pozitif evrensel sabitlerdir. $g$'nin dağılımı için $\gamma^n$, $N(0, 1)$'in dağılım fonksiyonu için $\Phi$ yazarız.

Programlar `examples/P8/concentration/` klasöründedir.
