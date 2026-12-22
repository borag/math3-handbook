---
title: Özet
source: content/N5-complex-analysis/05-laurent/summary.md
source_hash: "8669df4c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\sum_{n \in \mathbb{Z}} c_n (z - a)^n$ Laurent serisi $A(a; r, R)$ dairesel halkasında yakınsar ve toplamı orada holomorftur (@def:laur-laurent-series).
- Bir dairesel halka üzerindeki her holomorf fonksiyon, $c_n = \frac{1}{2\pi i} \oint f(\zeta) (\zeta - a)^{-n-1} d\zeta$ olmak üzere tek bir Laurent serisinin toplamıdır (@thm:laur-laurent, @prop:laur-uniqueness). Katsayılar $|c_n| \le M(\rho) \rho^{-n}$ eşitsizliğini sağlar (@prop:laur-coefficients).
- Laurent serileri bilinen serilerden elde edilir (@ex:laur-three-annuli). Bernoulli sayıları, $z/(e^z - 1)$ fonksiyonunun katsayılarıdır ve $\cot z$ serisini verir (@prop:laur-bernoulli). @alg:laur-coefficients, katsayıları bir çember üzerindeki değerlerden hesaplar.
- Bir yalıtılmış tekil nokta, esas kısmın $0$, sonlu ya da sonsuz olmasına göre kaldırılabilir tekil nokta, kutup ya da esaslı tekil noktadır (@def:laur-removable, @def:laur-pole, @def:laur-essential). $f$ bu noktanın yakınında sınırlıysa tekil nokta kaldırılabilirdir (@thm:laur-riemann-removable).
- Mertebesi $m$ olan bir kutupta $f = g/(z - a)^m$ ve $g(a) \ne 0$ olur, ayrıca $|f| \to \infty$ olur (@thm:laur-pole-order). $f$ fonksiyonunun kutupları, $1/f$ fonksiyonunun aynı mertebeden sıfırlarıdır (@prop:laur-reciprocal).
- Esaslı tekil noktanın yakınında değerler $\mathbb{C}$ içinde yoğundur (@thm:laur-casorati-weierstrass) ve Picard teoremi gereğince alınmayan değer en çok bir tanedir (@thm:laur-picard).
- $\infty$ noktasında pozitif ve negatif kuvvetlerin rolleri yer değiştirir (@def:laur-infinity). $\infty$ noktasında kutbu olan bir tam fonksiyon polinomdur (@thm:laur-entire-polynomial) ve küre üzerindeki bir meromorf fonksiyon rasyoneldir (@thm:laur-rational).
- Rasyonel bir fonksiyon, bir polinom ile esas kısımlarının toplamıdır (@cor:laur-partial-fractions).
