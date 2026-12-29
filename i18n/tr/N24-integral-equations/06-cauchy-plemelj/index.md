---
title: Cauchy integrali ve Sokhotski-Plemelj formülleri
source: content/N24-integral-equations/06-cauchy-plemelj/index.md
source_hash: "13fc6431"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f$, bir kapalı eğriyi ve onun iç bölgesini içeren bir açık küme üzerinde holomorf olsun. Cauchy formülü, içerideki $f$'yi eğri üzerindeki değerlerden hesaplar. Eğri üzerinde başka herhangi bir $\varphi$ fonksiyonunu formüle koyarsak ne olur? Şu integral
$$ \Phi(z) = \frac{1}{2\pi i} \int_\Gamma \frac{\varphi(\tau)}{\tau - z} \, d\tau $$
yine holomorf bir fonksiyon verir, içeride bir tane ve dışarıda bir tane. Ama $z$ eğriyi geçerken $\Phi(z)$ sıçrar.

::: figure fig:plem-approach {fig=n24-plem-approach width=0.72}
$\varphi = \operatorname{Re} \tau$'nun bir elips üzerindeki Cauchy integrali, eğrinin bir $t$ noktasındaki normali üzerinde. Normal üzerindeki nokta, $\gamma(s) = 2 \cos s + i \sin s$ ile $\gamma(1) + i\rho\gamma'(1)$'dir, dolayısıyla $t$'de $\rho = 0$'dır. $t$'ye uzaklık $|\rho|$ değil, $|\rho| \, |\gamma'(1)|$'dir. Gerçek kısım eğride $\varphi(t)$ kadar sıçrar, sanal kısım ise süreklidir. Eğrinin üzerinde esas değer, iki limitin ortalamasını verir (yuvarlak).
:::

Yulian Sokhotski iki limiti 1873'te buldu, Josip Plemelj ise formülleri 1908'de iyi koşullar altında ispatladı. Limitlerin farkı $\varphi$'dir. Toplamları, eğri üzerinde yalnızca bir esas değer olarak yakınsayan bir tekil integraldir. Bu integral bir $S$ operatörü tanımlar ve bu bölüm onu inceler.

Önce bir eğri üzerinde Hölder fonksiyonunun ne olduğunu ve tekil integralin nasıl kesilmesi gerektiğini söylüyoruz. Sonra limitler için formülleri ispatlıyoruz. Bunlar doğal bir soruyu cevaplar: eğri üzerindeki hangi fonksiyonlar bir holomorf fonksiyonun sınır değerleridir? Ayrıca $S^2 = I$ eşitliğini ve bundan, iki esas değerin sırasının değiştirilmesi için bir formül verirler. Çember üzerinde $S$, Fourier serilerinin bir çarpanına dönüşür ve bu, karesi integrallenebilir yoğunluklara götürür. Son iki kısım, $S$'nin Hilbert dönüşümü olduğu doğruyu ve uçları özen gerektiren yayları ele alır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir eğri üzerinde bir esas değer hesaplamak ve boşluk simetrik değilse neyin değiştiğini söylemek;
- bir Cauchy integralinin, eğrinin iki tarafındaki limitlerini bulmak;
- bir eğri üzerindeki bir fonksiyonun bir holomorf fonksiyonun sınır değeri olup olmadığına karar vermek ve herhangi bir Hölder fonksiyonunu böyle iki fonksiyona ayırmak;
- iki esas değerin sırasını, doğru ek terimle değiştirmek;
- çember üzerindeki $S$, kotanjantlı çekirdek ve Fourier serileri arasında geçiş yapmak;
- $\frac{1}{x \mp i0}$ içeren formülleri kullanmak ve bir sınır değerinin sanal kısmını gerçek kısmından bulmak;
- bir Cauchy integralini bir yayın ucunun yakınında betimlemek;
- eğriye yakın bir noktada bir Cauchy integralini bir programla hesaplamak.

## Ön koşullar

N5'ten çevrimler için Cauchy formülü (@thm:cif-general-formula), Morera teoremi (@thm:cif-morera), Liouville teoremi (@thm:cif-liouville), holomorf parametreli integraller (@prop:cif-integral-holomorphic) ve kaldırılabilir tekil noktalar (@thm:laur-riemann-removable) gerekir. Ayrıca bir eğrinin indisi (@def:cint-index, @thm:cint-index-integer) ve bir aralık üzerinde esas değerler (@def:res-principal-value) gerekir. N2'den Jordan eğri teoremi (@thm:jordan-curve) gerekir.

N6'dan Fubini teoremi (@thm:fub-fubini) ve baskın yakınsaklık (@thm:mct-dominated) gerekir. N7'den Schur testi (@prop:bop-schur) gerekir. N8'den $L^2$'de Fourier serileri (@thm:ltwo-riesz-fischer) ve Hilbert dönüşümü (@def:plch-hilbert, @thm:plch-hilbert-unitary, @prop:plch-principal-value) gerekir.

Bu bölüm Bölüm 1-5'e dayanmaz. Zayıf tekilliği olan çekirdekler (@def:fdet-weak) karşılaştırma için yer alır. Bölüm 5'te sıçrama formüllerinin, çift tabaka potansiyeli için gerçek bir biçimi vardır (@thm:layr-double-jump) ve @exr:plem-double-layer ikisini birbirine bağlar.

Fonksiyonların değerleri karmaşıktır. N6'nın gerçek fonksiyonlar için olan teoremleri gerçek kısım ve sanal kısım için kullanılır.
