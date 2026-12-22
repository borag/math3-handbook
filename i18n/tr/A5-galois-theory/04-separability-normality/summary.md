---
title: Özet
source: content/A5-galois-theory/04-separability-normality/summary.md
source_hash: "cd00b0de"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $f = \sum a_ix^i$ polinomunun formal türevi $f' = \sum ia_ix^{i-1}$ ifadesidir (@def:sepn-formal-derivative). Formal türev doğrusaldır ve çarpım kuralına uyar (@prop:sepn-derivative-rules). Karakteristik $p$'de sabit olmayan bir $f$ için 0 olabilir, $x^p$ örneğindeki gibi.
- $f$ polinomunun bir $\alpha$ kökü, ancak ve ancak $f'(\alpha) = 0$ olduğunda katlı köktür. $f$ ile $f'$ polinomlarının en büyük ortak böleni her genişlemede aynıdır ve kökleri $f$ polinomunun katlı kökleridir (@thm:sepn-multiple-root). Örneğin $f = (x - 1)^3(x + 1)^2$ için $\gcd(f, f') = (x - 1)^2(x + 1)$ olur.
- Katlı kökü olmayan polinoma, yani $\gcd(f, f') = 1$ olan polinoma ayrılabilir denir. Minimal polinomu ayrılabilir olan bir eleman ve bütün elemanları ayrılabilir olan bir cebirsel genişleme de ayrılabilir diye adlandırılır (@def:sepn-separable).
- İndirgenemez bir $f$ polinomu, ancak ve ancak $f' \neq 0$ olduğunda ayrılabilirdir. Karakteristik 0'da her indirgenemez polinom ayrılabilirdir (@thm:sepn-char-zero). Karakteristik $p$'de ancak ve ancak $f = g(x^p)$ ise $f' = 0$ olur (@prop:sepn-inseparable-form). $\mathbb{F}_p(t)$ üzerinde $x^p - t = (x - \beta)^p$ polinomu indirgenemezdir ve ayrılamazdır (@ex:sepn-xp-t).
- Yun algoritması, türevle en büyük ortak böleni tekrar tekrar alarak $f = c\,a_1a_2^2\cdots a_k^k$ yazılımını verir. Burada $a_i$ polinomları kareden arınmıştır (@alg:sepn-squarefree). $\mathbb{F}_p$ üzerinde algoritmaya bir $p$. kök alma adımı eklenir.
- Üzerindeki her indirgenemez polinom ayrılabilir olan cisme mükemmel denir (@def:sepn-perfect). Karakteristiği 0 olan cisimler ve sonlu cisimler mükemmeldir. Karakteristiği $p$ olan bir cisim, ancak ve ancak Frobenius dönüşümü örten olduğunda mükemmeldir (@thm:sepn-perfect-fields). $\mathbb{F}_p(t)$ mükemmel değildir.
- Ayrılabilirlik bir kule boyunca aşağı iner (@prop:sepn-tower), yukarı da çıkar: $L/K$ ancak ve ancak $L/E$ ve $E/K$ ayrılabilir olduğunda ayrılabilirdir (@cor:sepn-separable-tower).
- İçinde kökü olan her indirgenemez polinomun kendi üzerinde parçalandığı cebirsel genişlemeye normal denir (@def:sepn-normal). Sonlu bir genişleme, ancak ve ancak bir parçalanma cismi olduğunda normaldir (@thm:sepn-normal-splitting). $\mathbb{Q}(\sqrt[3]{2})$ cismi $\mathbb{Q}$ üzerinde normal değildir. $\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt[4]{2})$ kulesinde her adım normaldir, bütün ise normal değildir (@ex:sepn-not-transitive).
- $L = K(\alpha_1, \dots, \alpha_n)$ cisminin normal kapanışı, $m_{\alpha_1}\cdots m_{\alpha_n}$ polinomunun parçalanma cismidir. Bu cisim, $L$ cismini içeren en küçük normal $K$ genişlemesidir (@def:sepn-normal-closure).
- Sonlu bir $L/K$ genişlemesinin büyük bir cisme K-gömmelerinin sayısı $[L : K]_s \leq [L : K]$ eşitsizliğini sağlar. Eşitlik, ancak ve ancak $L/K$ ayrılabilir olduğunda geçerlidir (@thm:sepn-embeddings). O zaman $\lvert\operatorname{Aut}(L/K)\rvert \leq [L : K]_s$ olur ve $\lvert\operatorname{Aut}(L/K)\rvert = [L : K]$ eşitliği, ancak ve ancak $L/K$ normal ve ayrılabilir olduğunda geçerlidir (@prop:sepn-aut-equality).
- Sonlu her ayrılabilir genişleme basittir (@thm:sepn-primitive-element). Sonsuz bir cisim üzerinde, sonlu sayıda $c$ dışında her $c$ için $\alpha + c\beta$ elemanı genişlemeyi üretir. $\sqrt 2 + \sqrt 3$ elemanı $\mathbb{Q}(\sqrt 2, \sqrt 3)$ cismini üretir. Minimal polinomu $x^6 + 3x^5 + 6x^4 + 3x^3 + 9x + 9$ olan $\sqrt[3]{2} + \omega$ elemanı da $\mathbb{Q}(\sqrt[3]{2}, \omega)$ cismini üretir.
- $\mathbb{F}_p(s, t)/\mathbb{F}_p(s^p, t^p)$ genişlemesinin derecesi $p^2$'dir ve ilkel elemanı yoktur, çünkü her elemanın derecesi en çok $p$'dir (@prop:sepn-no-primitive).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $f'$ | bir cisim üzerindeki $f$ polinomunun formal türevi | @sec:sepn-derivative |
| $[L : K]_s$ | sonlu bir $L/K$ genişlemesinin ayrılabilir derecesi, yani onun büyük bir cisme K-gömmelerinin sayısı | @sec:sepn-embeddings |
