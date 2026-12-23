---
title: "BMO ve John-Nirenberg eşitsizliği"
source: content/N13-harmonic-analysis/07-bmo/index.md
source_hash: "aeb0c0ba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hilbert dönüşümü $1 < p < \infty$ için $L^p(\mathbb{R})$ üzerinde sınırlıdır, ama $p = \infty$ için değildir. $1_{[0, 1]}$ bloğunun sınırı $1$'dir, dönüşümü olan $\frac1\pi \log \big| \frac{x}{x - 1} \big|$'in ise bir sınırı yoktur. $|f| \le 1$ ise $Hf$ ne kadar büyük olabilir?

Logaritma sınırlı değildir, ama başka bir anlamda neredeyse sabittir. $\log x$'in $(0, 1)$ üzerindeki ortalaması $-1$'dir ve bu değerden ortalama uzaklığı $\frac2e = 0.7358$'dir. $(0, \frac18)$ üzerinde ortalama $-3.0794$'e iner. Yeni ortalamadan ortalama uzaklık yine $0.7358$'dir (@fig:hbm-opening).

::: figure fig:hbm-opening {fig=n13-hbm-opening width=0.95}
$\log x$ fonksiyonu, $(0, 1)$ üzerinde (solda) ve $(0, \frac18)$ üzerinde (sağda); aralık üzerindeki ortalaması kesikli çizgiyle gösterilmiştir. Grafik ile ortalama arasındaki gri alanın aralığın uzunluğuna bölümü iki resimde de $0.7358$'dir.
:::

Ortalamadan ortalama uzaklığı bütün küpler için ortak bir sınırın altında kalan fonksiyonlar, John ve Nirenberg'in BMO uzayını oluşturur. Bu bölüm, tekil integrallerin sınırlı fonksiyonları BMO'nun içine götürdüğünü, interpolasyonda BMO'nun $L^\infty$'un yerini alabildiğini ve bir BMO fonksiyonunun hiçbir zaman bir logaritmadan çok daha kötü olmadığını gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun ortalama salınımını hesaplamak ve fonksiyonun BMO'da olup olmadığına karar vermek;
- John ve Nirenberg eşitsizliğini ispatlamak ve onu $p < \infty$ olan $L^p$ normları için kullanmak;
- sınırlı bir $f$ fonksiyonu ve bir $T$ tekil integral operatörü için $Tf$'yi tanımlamak ve onu BMO'da sınırlamak;
- $L^p$'de bir fonksiyonu keskin maksimal fonksiyonuyla sınırlamak ve $L^2$ ile BMO arasında interpolasyon yapmak;
- yarı uzay üzerindeki bir ölçünün bir Carleson ölçüsü olup olmadığına karar vermek ve gömme teoremini kullanmak;
- bir çarpımı frekansa göre üç parçaya ayırmak ve paraçarpımı $L^2$ üzerinde sınırlamak;
- bir tekil integral operatörünün bir BMO fonksiyonuyla komütatörünü sınırlamak ve örneklerde kompakt olup olmadığına karar vermek;
- bir tablonun dyadik yarı normunu ve düzey kümelerinin büyüklüğünü hesaplamak.

## Ön koşullar

Dyadik küpler ve dyadik maksimal fonksiyon (@prop:hmx-dyadic-cubes, @thm:hmx-dyadic) ve maksimal sınırıyla birlikte Poisson çekirdeği (@def:hmx-poisson, @thm:hmx-fatou) gerekir. Bölüm 4'ten Calderón-Zygmund operatörleri (@def:hcz-operator), onların sınırları (@thm:hcz-weak) ve çekirdekli formül (@prop:hcz-kernel-formula) gerekir. Bölüm 5'ten $\Delta_j f$ parçaları (@def:hlp-pieces) gerekir. Kısım 7.8 ayrıca kompakt operatörlerin kapalı bir ideal oluşturduğunu (@prop:fred-ideal) kullanır.

Metin gerçek demedikçe fonksiyonlar karmaşık değerlidir. Bir $Q$ küpünün kenarları eksenlere paralel, kenar uzunluğu $\ell(Q)$'dur ve $f_Q = \frac{1}{|Q|} \int_Q f \, dx$'tir. $rQ$ küpünün merkezi aynıdır ve kenarı $r$ katıdır. Bir küp açık ya da kapalı olabilir, çünkü sınırı sıfır ölçülü bir kümedir. $C$ harfi satırdan satıra değişebilen bir sabittir; neye bağlı olduğunu metin söyler.
