---
title: Özet
source: content/F5-computability/05-lambda-calculus/summary.md
source_hash: "a84f4560"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- λ-terimleri α-denklik farkıyla ele alınır ve yerine koyma, değişken yakalanmasından kaçınır (@def:lcalc-term, @prop:lcalc-substitution).
- Bir adım, $(\lambda x.\, M) N$ redeksini $M[N/x]$ terimine indirger. β-normal biçimin redeksi yoktur ve $\Omega$'nın normal biçimi yoktur (@def:lcalc-beta, @def:lcalc-normal-form, @alg:lcalc-reduce).
- β-indirgeme konfluenttir (@thm:lcalc-church-rosser), bu yüzden normal biçimler tektir ve normal sıra onları bulur (@thm:lcalc-unique-normal-form, @thm:lcalc-standardization).
- Church sayıları aritmetiği taşır ve öncül, ikililer üzerinde yineleme yapar (@prop:lcalc-arithmetic, @prop:lcalc-predecessor).
- Özyineleme bir sabit noktadır: $\mathsf{Y} F$ ya da $\Theta F$ (@thm:lcalc-fixed-point, @prop:lcalc-y-combinator).
- λ-tanımlanabilir fonksiyonlar ile kısmi özyinelemeli fonksiyonlar aynıdır (@thm:lcalc-equivalence).
- Parantez soyutlaması her λ-terimini $\mathsf{S}$ ve $\mathsf{K}$ terimlerine çevirir (@thm:lcalc-bracket).

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $M \mathrel{=_\alpha} N$ | α-denklik, bağlı değişkenlerin adları farkıyla eşitlik | @sec:lcalc-terms |
| $M \to_\beta N$ | β-indirgemenin bir adımı | @sec:lcalc-beta |
| $M \twoheadrightarrow_\beta N$ | sıfır ya da daha çok adımda β-indirgeme | @sec:lcalc-beta |
| $M \mathrel{=_\beta} N$ | β-çevrim, β-indirgemeyi içeren en küçük denklik bağıntısı | @sec:lcalc-beta |
| $\Omega$ | yalnızca kendisine indirgenen $(\lambda x.\, x x)(\lambda x.\, x x)$ terimi | @sec:lcalc-beta |
| $M \Rightarrow N$ | λ-terimlerinin paralel indirgemesi, herhangi bir redeks kümesi aynı anda indirgenir | @sec:lcalc-church-rosser |
| $c_n$ | $n$'nin Church sayısı, $\lambda f x.\, f^n x$ terimi | @sec:lcalc-numerals |
| $\mathsf{Y}$ | Curry'nin sabit nokta kombinatörü $\lambda f.\, (\lambda x.\, f (x x))(\lambda x.\, f (x x))$ | @sec:lcalc-fixed-points |
| $\Theta$ | Turing'in sabit nokta kombinatörü $A A$, burada $A = \lambda x f.\, f (x x f)$ | @sec:lcalc-fixed-points |
| $\mathsf{S}$ | $\lambda x y z.\, x z (y z)$ kombinatörü | @sec:lcalc-combinators |
| $\mathsf{K}$ | $\lambda x y.\, x$ kombinatörü | @sec:lcalc-combinators |
