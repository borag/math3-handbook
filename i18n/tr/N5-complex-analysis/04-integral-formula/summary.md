---
title: Özet
source: content/N5-complex-analysis/04-integral-formula/summary.md
source_hash: "c456b08a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\bar D(a, r)$, $f$'nin holomorf olduğu açık kümenin içinde yer alıyorsa, $|z - a| < r$ için $f(z) = \frac{1}{2\pi i} \oint_{C(a, r)} \frac{f(\zeta)}{\zeta - z} \, d\zeta$ olur (@thm:cif-integral-formula). Merkezde bu, $f(a)$ değerinin $f$'nin çember üzerindeki ortalaması olduğunu söyler (@prop:cif-mean-value).
- Holomorf bir fonksiyon analitiktir: $a$ noktasındaki Taylor serisi, tanım kümesinde $a$ etrafındaki en geniş diskte fonksiyona yakınsar ve katsayıları integrallerle verilir (@thm:cif-analytic). Fonksiyonun her mertebeden türevi vardır ve bu türevler @eq:cif-derivatives ile verilir (@cor:cif-smooth, @thm:cif-derivative-formula).
- Cauchy kestirimleri $|f^{(n)}(a)|$ değerini $n! M_r/r^n$ ile sınırlar (@thm:cif-estimates). Bunlardan şu sonuçlar çıkar: sınırlı tam fonksiyonların sabit olduğunu söyleyen Liouville teoremi (@thm:cif-liouville), onun polinom biçimi (@prop:cif-polynomial-growth) ve cebirin temel teoremi (@thm:cif-fta).
- Her üçgen üzerindeki integrali $0$ olan sürekli bir fonksiyon holomorftur (@thm:cif-morera). Holomorf fonksiyonların yerel düzgün limiti holomorftur ve türevler de yakınsar (@def:cif-locally-uniform, @thm:cif-weierstrass, @cor:cif-series). Holomorf bir parametreye bağlı integraller holomorftur (@prop:cif-integral-holomorphic).
- Holomorf bir fonksiyon bir sıfırının yakınında özdeş olarak $0$ değilse bu sıfırın sonlu bir mertebesi vardır ve $g(a) \ne 0$ olmak üzere $f(z) = (z - a)^m g(z)$ yazılır (@def:cif-order-of-zero, @prop:cif-factor). Sıfırlar yalıtılmıştır ve bir bölgede tanımlı iki holomorf fonksiyon, bölge içinde bir yığılma noktası olan bir kümede çakışıyorsa eşittir (@prop:cif-zeros-isolated, @thm:cif-identity).
- Bir bölgede $f$ sabit değilse $|f|$ için yerel maksimum yoktur. Bu yüzden kapanışı kompakt olan bir bölgede maksimum sınırda bulunur (@thm:cif-maximum-modulus, @cor:cif-maximum-boundary). Sıfırı olmayan fonksiyonlar için aynısı minimum için de geçerlidir (@cor:cif-minimum-modulus).
- $\Gamma$ çevrimi $U$'nun dışındaki hiçbir noktanın etrafında dolanmıyorsa $n(\Gamma, z) f(z) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{\zeta - z} \, d\zeta$ ve $\oint_\Gamma f = 0$ olur. Dixon'ın ispatı fark bölümünün sürekliliğini ve Liouville teoremini kullanır (@lem:cif-difference-quotient, @thm:cif-general-formula).
- Çember üzerinde $N$ noktalı yamuk kuralı, Taylor katsayılarını ayrık bir Fourier toplamı olarak verir (@alg:cif-coefficients). Hatası, $(r/\rho)^N$ gibi azalan ve @eq:cif-aliasing ile verilen örtüşme toplamı ile yaklaşık $\varepsilon \max |f|/r^n$ büyüklüğünde bir yuvarlama hatasının toplamıdır (@prop:cif-trapezoid-error, @eq:cif-rounding).
