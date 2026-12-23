---
title: "Littlewood-Paley teorisi"
source: content/N13-harmonic-analysis/05-littlewood-paley/index.md
source_hash: "beb95986"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Plancherel teoremi $\lVert f \rVert_2$ normunu $f$'nin frekanslarının büyüklüğünden okur. $p \ne 2$ için büyüklük $\lVert f \rVert_p$'yi vermez: Fourier katsayılarını modülü $1$ olan sayılarla çarparsak $L^p$'deki norm herhangi bir çarpanla değişebilir. @fig:hlp-opening, katsayıları $1$ olan $16$ üstel fonksiyonun iki toplamını gösteriyor. İkisinin de $L^2$'deki normu $4$'tür. Sağdaki toplam yalnızca çemberin bir noktasının yakınında büyüktür, ama soldaki toplamın büyüklüğü çemberin her parçasında yaklaşık olarak aynıdır.

::: figure fig:hlp-opening {fig=n13-hlp-opening width=0.95}
$[0, 1]$ üzerinde $16$ terimli iki toplamın mutlak değerleri. Solda: $2, 4, 8, \dots, 2^{16}$ frekansları. $128$ kısa aralığın her birinde bant en küçük değerden en büyük değere uzanır ve eğri karelerin ortalamasının köküdür. Sağda: $1, 2, \dots, 16$ frekansları. Kesikli doğru $L^2$'deki $4$ normudur. $L^4$ ve $L^2$'deki normların dördüncü kuvvetlerinin oranı solda $1.9375$, sağda $10.6875$'tir.
:::

Solda her $2^j \le |\xi| < 2^{j+1}$ oktavında yalnızca bir frekans vardır. Sağda $8$'den $16$'ya olan oktavda sekiz frekans vardır. Littlewood ve Paley, Plancherel teoreminden geriye ne kaldığını buldu. $2^{j-1} < |\xi| < 2^{j+1}$ olan bütün frekansları tek bir $\Delta_j f$ parçasında toplayın. O zaman $1 < p < \infty$ için $\big( \sum_j |\Delta_j f|^2 \big)^{1/2}$ fonksiyonunun $L^p$'deki normu, sabit çarpanlar farkıyla, $f$'ninkiyle aynıdır.

$2^{-j}$ ölçeğinde bir türev $2^j$ çarpanı gibi etki eder. Demek ki parçaların büyüklüğü $f$'nin ne kadar pürüzsüz olduğunu gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- üstel fonksiyonların bir toplamının dördüncü kuvvetini sayarak hesaplamak ve farklı oktavlardaki frekansların neden hemen hemen bağımsız rastgele işaretler gibi davrandığını açıklamak;
- Khinchin eşitsizliğini bütün $0 < p < \infty$ üsleri için ispatlamak ve onu tek bir fonksiyondan fonksiyon dizilerine geçmek için kullanmak;
- Littlewood ve Paley'in teoremini pürüzsüz parçalar ve keskin kesimler için ispatlamak;
- birçok maksimal fonksiyonu aynı anda sınırlamak ve parçaların yerine Poisson genişlemesinin türevini koymak;
- $H^s$ ve $C^{0,\gamma}$ normlarını parçalardan okumak ve onlardan gömmeler ispatlamak;
- bir Fourier serisinin mertebesi $2^j$ olan kısmi toplamlarının hemen her yerde yakınsadığını ispatlamak;
- örneklenmiş bir fonksiyonun parçalarını hesaplamak ve Hölder üssünü ölçmek.

## Ön koşullar

Bir Hilbert uzayındaki değerlerle tekil integraller (@thm:hcz-vector) ve $L^p$ üzerindeki Hilbert dönüşümü (@thm:hht-riesz) gerekir. Maksimal bir sınır @prop:hht-maximal-principle gereğince yakınsaklık verir. Bölüm 2'den Marcinkiewicz teoremi (@thm:hip-marcinkiewicz) ve Hölder eşitsizliğinin karşıtı (@lem:hip-converse) gerekir. Bölüm 1'den ağırlıklı maksimal fonksiyon (@thm:hmx-weighted), @thm:hmx-majorant ve Poisson çekirdeği (@def:hmx-poisson) gerekir. N8'den Schwartz fonksiyonları (@thm:ftr-inversion) ve $H^s$ uzayları (@def:tdis-sobolev), N6'dan ikili basamakların bağımsızlığı (@thm:fub-binary-digits) gerekir.

Metin gerçek demedikçe fonksiyonlar karmaşık değerlidir. $t > 0$ ve $\mathbb{R}^n$ üzerindeki bir $g$ fonksiyonu için $g_t(x) = t^{-n} g(x/t)$, $\mathbb{T} = \mathbb{R} / \mathbb{Z}$ üzerinde $e_k(x) = e^{2 \pi i k x}$ yazarız. Bir operatörün sembolü, Fourier dönüşümünü çarptığı fonksiyondur.
