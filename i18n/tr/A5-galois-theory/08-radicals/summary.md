---
title: Özet
source: content/A5-galois-theory/08-radicals/summary.md
source_hash: "03d92aed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Cardano formülü, $x^3 + px + q$ polinomunun bir kökünü $u + v$ olarak yazar. Burada $u^3 = -q/2 + d$, $d^2 = q^2/4 + p^3/27$ ve $v = -p/(3u)$ olur (@prop:kumm-cardano, @alg:kumm-cardano). $x^3 - 15x - 4$ için 4 kökü $(2 + i) + (2 - i)$ olur ve bu, $2 \pm 11i$ sayılarının küpköklerinin toplamıdır (@ex:kumm-bombelli).
- Kök kulesinin her adımı, önceki adımın bir elemanının $n$. dereceden bir kökünü ekler. Bir $f$ polinomunun parçalanma cismi böyle bir kulenin tepesinde yer alıyorsa, $f$ polinomu $K$ üzerinde köklerle çözülebilirdir (@def:kumm-radical-extension, @def:kumm-solvable-radicals). Bir kök genişlemesinin normal kapanışı da bir kök genişlemesidir (@prop:kumm-radical-galois-closure).
- $K$ cismi ilkel bir $n$. dereceden birim kök içeriyorsa, $x^n - a$ polinomunun bir kökünü eklemek bir Galois genişlemesi verir. Bu genişlemenin grubu $\mathbb{Z}/n$ içine gömülür, bu yüzden devirlidir ve mertebesi $n$'yi böler (@thm:kumm-pure). Böyle bir genişlemeye Kummer genişlemesi denir (@def:kumm-kummer). $\mathbb{Q}$ üzerinde $x^5 - 2$ polinomunun grubu $F_{20}$'dir. Bu grup, $\mathbb{Z}/5$ üzerindeki $k \mapsto ak + b$ dönüşümlerinin grubudur (@prop:kumm-x5-minus-2).
- Lagrange rezolventi $(\zeta, \theta) = \sum_k \zeta^k\sigma^k(\theta)$, $\sigma$ altında $\zeta^{-1}$ ile çarpılır, bu yüzden $n$. kuvveti $K$ içinde kalır (@def:kumm-resolvent). Karakterlerin bağımsızlığıyla birlikte bu, karşıtını ispatlar: $n$. dereceden birim kökleri içeren bir cismin $n$ dereceli devirli bir genişlemesi, $\beta^n \in K$ olacak biçimde $K(\beta)$ olur (@thm:kumm-cyclic).
- Bir Galois genişlemesinde norm, eşleniklerin çarpımıdır (@prop:kumm-norm-product). Hilbert 90 teoremi: $\sigma$ üreteçli devirli bir genişlemede bir elemanın normu, ancak ve ancak eleman $\gamma/\sigma(\gamma)$ biçimindeyse 1'dir (@thm:kumm-hilbert90). $\mathbb{Q}(i)$ için bu teorem, birim çemberin bütün rasyonel noktalarını ve bütün Pisagor üçlülerini verir (@prop:kumm-pythagorean).
- Karakteristik $p$ olduğunda, $p$ dereceli devirli genişlemeler $x^p - x - a$ polinomunun kökleriyle üretilir. Bunlar Artin-Schreier genişlemeleridir (@prop:kumm-artin-schreier).
- Galois ölçütü: karakteristik 0 olduğunda $f$ polinomu, ancak ve ancak parçalanma cisminin Galois grubu çözülebilir ise köklerle çözülebilirdir (@thm:kumm-criterion). Derecesi en çok 4 olan her polinom köklerle çözülebilirdir.
- Kübik için $r_1, r_2$ rezolventleri $r_1r_2 = -3p$ ve $r_1^3 + r_2^3 = -27q$ eşitliklerini sağlar. Cardano formülünün adımları $S_3 \supset A_3 \supset 1$ zincirini izler (@thm:kumm-cubic). Dördüncü dereceden polinom için $s_i$ ikili toplamlarının kareleri $-\theta_i$ olur. Bunlar $R$ kübiğinin kökleridir ve adımlar $S_4 \supset A_4 \supset V_4 \supset \mathbb{Z}/2 \supset 1$ zincirini izler (@thm:kumm-quartic, @alg:kumm-ferrari).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $N_{L/K}(\beta)$ | $\beta$'nın cisim normu, $\beta$ ile çarpmanın determinantı | @sec:kumm-hilbert90 |
