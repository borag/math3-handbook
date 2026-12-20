---
title: Özet
source: content/N2-multivariable-calculus/10-multiple-integrals/summary.md
source_hash: "d5cd9656"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\mathbb{R}^n$ içindeki bir kutu, $n$ kapalı aralığın çarpımıdır. Hacmi $v(Q)$, kenar uzunluklarının çarpımıdır (@def:box). Bir kutunun bölüntüsü her kenarı keser ve alt kutuların hacimlerinin toplamı $v(Q)$ eder (@def:box-partition, @lem:mult-volume-sum).
- Alt ve üst toplamlar, alt ve üst integral ve Riemann ölçütü N1'den kelimesi kelimesine geçer (@def:riemann-integral-box, @prop:mult-riemann-criterion). Bir kutu üzerinde sürekli olan her fonksiyon integrallenebilirdir ve alt kutular küçüldükçe Riemann toplamları integrale yakınsar (@thm:continuous-integrable-box).
- Toplam hacmi istediğimiz kadar küçük olan sonlu sayıda kutu bir kümeyi örtüyorsa, bu kümenin içeriği sıfırdır (@def:content-zero). Sürekli fonksiyonların grafiklerinin içeriği sıfırdır (@prop:content-zero-graph). Süreksizlikleri içeriği sıfır olan bir kümede yer alan sınırlı bir fonksiyon integrallenebilirdir (@thm:mult-integrable-content-zero).
- Sınırının içeriği sıfır olan sınırlı bir küme Jordan ölçülebilirdir (@def:jordan-measurable). Böyle bir $D$ bölgesi üzerindeki integral, $D$'nin dışında 0 olan fonksiyonun bir kutu üzerindeki integralidir (@def:integral-over-region). $D$'nin hacmi ise 1'in integralidir.
- Fubini teoremi, bir katlı integrali her seferinde bir değişkenle hesaplanan bir ardışık integral olarak verir. $f$ sürekliyse iki sıra da kullanılabilir (@thm:fubini-box). İki grafik arasındaki bir bölgede iç integralin sınırları bu iki grafiktir (@thm:fubini-region). İntegrasyon sırasını değiştirmek, imkânsız bir integrali kolay bir integrale dönüştürebilir ve bölgenin yeni bir tarifini gerektirir (@pit:mult-order-bounds).
- Sınırlı olmayan fonksiyonlarda ardışık integraller birbirinden farklı olabilir (@pit:mult-fubini-unbounded).
- Bir cismin kütle merkezi ve eylemsizlik momenti, koordinatların ve bir eksene olan uzaklığın karesinin yoğunlukla ağırlıklandırılmış integralleridir (@def:centre-of-mass, @def:moment-of-inertia).
- Bir kutu üzerindeki çarpım kuralı $k^n$ nokta kullanır ve orta nokta kuralının hatası, $N$ nokta için $k^{-2} = N^{-2/n}$ mertebesindedir (@alg:cubature, @prop:mult-midpoint-error). Monte Carlo yönteminin hatası her boyutta $\sigma \, v(Q)/\sqrt N$'dir (@alg:monte-carlo-integral), bu yüzden yüksek boyutta üstün gelir.
- Negatif olmayan fonksiyonların has olmayan integralleri, büyüyen bölgeler üzerindeki limitlerdir ve düzlemi dolduran her bölge ailesi aynı limiti verir. $e^{-x^2 - y^2}$ fonksiyonunun düzlem integrali $\pi$'dir (@ex:mult-gaussian). İşareti değişen fonksiyonlarda limit ve integrasyon sırası önem taşıyabilir (@pit:mult-improper-sign). Lebesgue integrali bu limitlerin çoğunu ortadan kaldırır (@rem:mult-lebesgue).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $v(Q)$ | bir $Q$ kutusunun hacmi, yani kenar uzunluklarının çarpımı; Jordan ölçülebilir bir $D$ kümesi için onun hacmi | @sec:mult-boxes |
| $\int_Q f$ | $f$'nin, $\mathbb{R}^n$ içindeki bir kutu ya da Jordan ölçülebilir bir $Q$ kümesi üzerindeki integrali | @sec:mult-boxes |
| $\iint_D f \, dA$ | $f$'nin, düzlemdeki bir $D$ kümesi üzerindeki çift katlı integrali | @sec:mult-boxes |
| $\iiint_D f \, dV$ | $f$'nin, uzaydaki bir $D$ kümesi üzerindeki üç katlı integrali | @sec:mult-boxes |
| $\bar{\mathbf{x}}$ | bir cismin kütle merkezi | @sec:mult-mass |
| $I$ | bir cismin bir eksene göre eylemsizlik momenti | @sec:mult-mass |
