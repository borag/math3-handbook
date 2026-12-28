---
title: Özet
source: content/S23-vectors-and-complex-numbers/11-every-polynomial/summary.md
source_hash: "a2b95994"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. $n$. dereceden bir polinom $a_n z^n + \dots + a_1 z + a_0$ biçimindedir ve $a_n \ne 0$ olur. Katsayıları ve kökleri karmaşık sayılar olabilir.
2. Çarpan teoremi: ancak ve ancak derecesi $n - 1$ olan bir $q$ polinomu için $p(z) = (z - c)\,q(z)$ ise $p(c) = 0$ olur. $c$ kökü, $z - c$ çarpanını verir.
3. Derecesi $n \ge 1$ olan bir polinomun en fazla $n$ farklı kökü vardır.
4. Cebirin temel teoremi: karmaşık katsayılı ve derecesi $n \ge 1$ olan her polinomun karmaşık bir kökü vardır.
5. Böylece $p(z) = a_n(z - z_1) \cdots (z - z_n)$ olur ve $p$ polinomunun katlılıkla sayılan tam $n$ kökü vardır. $|p(z)|$ modülü, $z$'nin köklere uzaklıklarının çarpımının $|a_n|$ katıdır.
6. Katsayılar gerçek ise bir kökün eşleniği de köktür. Gerçek katsayılı bir polinom, derecesi $1$ ve $2$ olan gerçek çarpanların çarpımıdır ve derecesi tek sayı olan gerçek katsayılı bir polinomun gerçek bir kökü vardır.
7. $|z| = r$ çemberinin $p$ altındaki görüntüsü, $a_0 \ne 0$ ise küçük $r$ için $0$ noktasının çevresini $0$ kez, büyük $r$ için $n$ kez dolaşır. Dolanım sayısı yalnızca görüntünün $0$'dan geçtiği yerde, yani bir kökte değişebilir.
8. Dolanım sayılarıyla yapılan ispat, sürekli bir argüman ve pozitif bir en küçük uzaklık gerektirir. Bunları sonraki ciltler ispatlar.
9. Vieta formülleri: köklerin toplamı $-\frac{a_{n - 1}}{a_n}$, çarpımı $(-1)^n\frac{a_0}{a_n}$ ve $k$ kökün çarpımlarının toplamı $(-1)^k\frac{a_{n - k}}{a_n}$ olur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\overline{c}$ | $c$ kökünün eşleniği; katsayılar gerçek ise o da bir köktür | @sec:fundamental-theorem |
