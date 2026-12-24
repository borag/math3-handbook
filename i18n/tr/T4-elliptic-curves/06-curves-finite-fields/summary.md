---
title: Özet
source: content/T4-elliptic-curves/06-curves-finite-fields/summary.md
source_hash: "445c39cd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Tek sayı olan $p$ için $\#E(\mathbb{F}_p) = p + 1 + \sum_x \left(\frac{f(x)}{p}\right)$ olur. Bu eşitlik noktaları yaklaşık $p$ adımda sayar (@prop:ecff-legendre-count, @alg:ecff-count).
- $\varphi(x, y) = (x^q, y^q)$ Frobenius endomorfizması bir homomorfizmadır ve $E(\mathbb{F}_{q^n})$, $\varphi^n - 1$'in çekirdeğidir (@def:ecff-frobenius, @prop:ecff-frobenius-hom). Frobenius izi $a = q + 1 - \#E(\mathbb{F}_q)$ olur (@def:ecff-trace).
- Derece, endomorfizmalar üzerinde pozitif tanımlı bir kuadratik formdur ve $\#E(\mathbb{F}_q) = \deg(\varphi - 1)$ olur. Bu, Hasse sınırı $|a| \le 2\sqrt{q}$ ile $\varphi^2 - a\varphi + q = 0$ eşitliğini verir (@thm:ecff-hasse, @lem:ecff-char-poly).
- $n_1 \mid n_2$ ve $n_1 \mid q - 1$ olmak üzere $E(\mathbb{F}_q) \cong \mathbb{Z}/n_1 \times \mathbb{Z}/n_2$ olur (@thm:ecff-structure). Hasse aralığında bebek adımları ve dev adımlar, bir noktanın mertebesini yaklaşık $4q^{1/4}$ adımda bulur (@prop:ecff-bsgs-order).
- $p \mid a$ olduğunda $E$ süpertekil bir eğridir. $q = p \ge 5$ için bu, $\#E(\mathbb{F}_p) = p + 1$ demektir. Örnekler, $p \equiv 3 \pmod 4$ için $y^2 = x^3 - x$ ve $p \equiv 2 \pmod 3$ için $y^2 = x^3 + 1$ eğrileridir. $|a| \le 2\sqrt{p}$ olan her $a$ değeri ortaya çıkar (@def:ecff-supersingular, @prop:ecff-x3-minus-x, @prop:ecff-x3-plus-1, @thm:ecff-deuring).
- $\#E(\mathbb{F}_{q^n}) = q^n + 1 - \alpha^n - \bar{\alpha}^n$ olur ve zeta fonksiyonu $(1 - aT + qT^2)/((1 - T)(1 - qT))$ ifadesidir. Sıfırları $\operatorname{Re} s = \tfrac12$ doğrusu üzerindedir. Bu da yine Hasse sınırıdır (@thm:ecff-extension-count, @def:ecff-zeta, @thm:ecff-zeta-rational).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $E(\mathbb{F}_q)$ | $E$'nin koordinatları $\mathbb{F}_q$ içinde olan noktalarının $O$ ile birlikte oluşturduğu grup | @sec:ecff-counting |
| $a_p$ | $\mathbb{F}_p$ üzerinde bir eliptik eğrinin Frobenius izi $p + 1 - \#E(\mathbb{F}_p)$ | @sec:ecff-counting |
| $\varphi$ | $\mathbb{F}_q$ üzerinde bir eliptik eğrinin $(x, y) \mapsto (x^q, y^q)$ Frobenius endomorfizması | @sec:ecff-frobenius |
| $\deg(\psi)$ | bir $\psi$ endomorfizmasının derecesi; $\psi$ ayrılabilir olduğunda $\#\ker(\psi) = \deg(\psi)$ olur | @sec:ecff-hasse |
| $\alpha$ | $\mathbb{F}_q$ üzerinde bir eğrinin Frobenius endomorfizmasının polinomu olan $T^2 - aT + q$ polinomunun bir kökü | @sec:ecff-zeta |
| $Z(E/\mathbb{F}_q, T)$ | $E$'nin $\mathbb{F}_q$ üzerindeki $\exp\bigl(\sum_{n \ge 1} N_n T^n/n\bigr)$ zeta fonksiyonu; $N_n = \#E(\mathbb{F}_{q^n})$ | @sec:ecff-zeta |
