---
title: "Hardy uzayları ve atomik ayrışım"
source: content/N13-harmonic-analysis/08-hardy-spaces/index.md
source_hash: "286b3a9c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hilbert dönüşümü $L^1(\mathbb{R})$'yi $L^1(\mathbb{R})$'nin içine götürmez. Hangi integrallenebilir $f$ fonksiyonları için $Hf$ integrallenebilirdir?

$1_{[0, 1]}$ bloğu bunlardan biri değildir, çünkü dönüşümü yalnızca $\frac{1}{\pi x}$ gibi azalır. $1_{[0, 1]} - 1_{[3, 4]}$ farkı ise bunlardan biridir. İki kuyruk birbirini götürür ve dönüşüm $\frac{1}{x^2}$ gibi azalır (@fig:hhs-opening).

::: figure fig:hhs-opening {fig=n13-hhs-opening width=0.95}
Solda: $f = 1_{[0, 1]}$ ve $f_3 = 1_{[0, 1]} - 1_{[3, 4]}$'ün dönüşümleri. Sağda: $x > 10$ için bunların logaritmik ölçeklerde mutlak değerleri ve $\frac{1}{\pi x}$ ile $\frac{3}{\pi x^2}$ doğruları. $f$'nin integrali $1$, $f_3$'ün integrali $0$'dır.
:::

İntegralin $0$ olması gereklidir, ama yeterli değildir. Doğru uzay $H^1$ Hardy uzayıdır. Bu uzay basit parçaların toplamlarından oluşur: her parça bir küp üzerinde yaşar, integrali $0$'dır ve küpünün izin verdiğinden daha büyük değildir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- atomları tanımak ve basit fonksiyonları atomların toplamları olarak yazmak;
- bir Calderón-Zygmund operatörünün $H^1$'i $L^1$'e götürdüğünü ispatlamak;
- integrallenebilir bir fonksiyonu grand maksimal fonksiyonuyla atomlara kesmek;
- doğru üzerinde, ancak ve ancak $f$ ve $Hf$ integrallenebilirse $f \in H^1$ olduğunu ispatlamak;
- $H^1$ üzerindeki sınırlı doğrusal fonksiyonelleri BMO fonksiyonlarıyla betimlemek;
- $\operatorname{div} E = 0$ ve $\operatorname{curl} B = 0$ ise $E \cdot B$ çarpımının $H^1$'de olduğunu göstermek;
- $H^1$ ile $L^2$ arasında interpolasyon yapmak;
- bir basamak fonksiyonu için $\lVert Hf \rVert_1$'i ve bir tablo için dyadik atomları hesaplamak.

## Ön koşullar

$L^1$ üzerinde Calderón-Zygmund operatörleri (@lem:hcz-extension, @thm:hcz-weak), maksimal fonksiyonların sınırları (@prop:ldiff-maximal-lp, @thm:hmx-dyadic, @thm:hmx-majorant) ve Poisson çekirdeği (@prop:hmx-poisson) gerekir. Kısım 8.6 BMO'yu (@def:hbm-bmo), Kısım 8.7 Hardy-Littlewood-Sobolev eşitsizliğini (@thm:hip-hls) kullanır.

Metin gerçek demedikçe fonksiyonlar karmaşık değerlidir. Bölüm 7'deki gibi $\ell(Q)$ bir $Q$ küpünün kenarı, $f_Q$, $f$'nin $Q$ üzerindeki ortalamasıdır, $rQ$ küpünün merkezi aynıdır ve kenarı $r$ katıdır ve $Q^* = 2 \sqrt n \, Q$'dur. $g_t(x) = t^{-n} g(x / t)$ yazarız. $C$ sabiti satırdan satıra değişebilir.
