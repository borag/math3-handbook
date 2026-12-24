---
title: Özet
source: content/G9-differential-topology/01-sard-theorem/summary.md
source_hash: "bf4ea346"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $kn \geq m$ ise ve $f$, bir $A \subseteq \mathbb{R}^m$ kümesi üzerinde, sınırlı parçalarda düzgün olarak, $o(|x - y|^k)$ kadar değişiyorsa $f(A) \subseteq \mathbb{R}^n$ sıfır ölçülüdür (@lem:msrd-cubes).
- Her $A$ kümesi, sayılabilir bir küme ile $C^1$ yuvarlar içindeki sayılabilir sayıda parçadan oluşur. Bu parçalar boyunca, $A$ üzerinde sıfır olan $C^k$ fonksiyonlar $o(|x - y|^k)$ olur (@lem:msrd-flat).
- $C^k$ sınıfından bir dönüşümün kritik değerleri, $k \geq \max(m - n + 1, 1)$ ise sıfır ölçülüdür (@thm:msrd-morse-sard).
- Bir türev eksiği yetmez: düzlem üzerinde $C^1$ sınıfından bir fonksiyonun kritik değerleri $[0, 2]$ olabilir (@thm:msrd-whitney-example).
- Sayılabilir sayıda pürüzsüz dönüşümün ortak regüler değerleri yoğundur. Has bir dönüşüm için bunlar açık bir küme oluşturur (@cor:msrd-dense).
- $c$ hem $f$ için hem de $\partial f$ için regüler ise $f^{-1}(c)$, sınırı $f^{-1}(c) \cap \partial X$ olan bir manifolddur (@thm:msrd-preimage-boundary). Bir fonksiyonun regüler bir $c$ değeri için $f \leq c$ de böyledir (@prop:msrd-sublevel).
- Her $n$-manifold, $\mathbb{R}^{2n+1}$ uzayının kapalı bir altmanifoldudur (@thm:msrd-whitney).
- Bir ızgara, bütün kritik değerleri içeren bir küme verir ve bu kümenin uzunluğu $0$'a gider (@sec:msrd-computing).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $K$ | ortadaki üçte birlerin atılmasıyla elde edilen Cantor kümesi | @sec:msrd-opening |
| $C$, $\ell_n$, $s_n$ | yavaş boşluklu Cantor kümesi, uzunlukları ve eğimleri | @sec:msrd-sharp |
| $g$ | $g(C) = K$ ve $C$ üzerinde $g' = 0$ koşullarını sağlayan $C^1$ sınıfından fonksiyon | @sec:msrd-sharp |
| $\partial f$ | $f$'nin $\partial X$'e kısıtlaması | @sec:msrd-boundary |
| $M_c$ | $f \leq c$ alt düzey kümesi | @sec:msrd-boundary |
| $\pi_a$ | $\mathbb{R}^N$ uzayının $a$ boyunca izdüşümü | @sec:msrd-whitney |
