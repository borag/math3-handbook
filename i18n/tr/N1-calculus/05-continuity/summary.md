---
title: Özet
source: content/N1-calculus/05-continuity/summary.md
source_hash: "8658657b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\lim_{x \to a} f(x) = L$ şu demektir: her $\varepsilon > 0$ için, tanım kümesindeki ve $0 < |x - a| < \delta$ koşulunu sağlayan her $x$ için $|f(x) - L| < \varepsilon$ olacak biçimde bir $\delta > 0$ vardır (@def:function-limit). $a$ noktasındaki değerin bir rolü yoktur.
- Tek yönlü limitler yalnızca $x > a$ ya da yalnızca $x < a$ değerlerini kullanır (@def:one-sided-limit). Bir limit, ancak ve ancak iki tek yönlü limit de varsa ve eşitse vardır (@prop:cont-two-sides). Sonsuzda limitlerde $\delta$ yerine bir $M$ sınırı kullanılır (@def:limit-at-infinity).
- Dizisel ölçüt: $\lim_{x \to a} f(x) = L$ eşitliği ancak ve ancak $x_n \ne a$ olan ve $a$'ya yakınsayan her $(x_n)$ dizisi için $f(x_n) \to L$ ise sağlanır (@thm:sequential-criterion). $f(x_n)$ için farklı limitleri olan iki dizi, limitin var olmadığını gösterir.
- Toplamların, çarpımların ve oranların limitleri, bu limitler varsa ve paydadaki limit 0 değilse, limitlerin toplamı, çarpımı ve oranıdır (@prop:cont-limit-algebra). Sıkıştırma teoremi fonksiyonlar için de geçerlidir (@prop:cont-squeeze).
- $|x - a| < \delta$ için $|f(x) - f(a)| < \varepsilon$ oluyorsa $f$, $a$ noktasında süreklidir (@def:continuous-at); tanım kümesinin başka noktalarının yakında bulunduğu bir noktada bu, $\lim_{x \to a} f(x) = f(a)$ demektir. Denk olarak, $x_n \to a$ ise $f(x_n) \to f(a)$ olur (@cor:cont-sequential).
- Sürekli fonksiyonların toplamları, çarpımları, oranları (@thm:continuity-algebra) ve bileşkeleri (@thm:composition-continuous) süreklidir. Polinomlar ve rasyonel fonksiyonlar tanım kümelerinde süreklidir (@prop:polynomials-continuous), $|x|$ ve $\sqrt x$ de öyledir.
- $f(a) > 0$ olan sürekli bir fonksiyon, $a$ çevresindeki bir aralıkta pozitiftir (@prop:cont-sign).
- İki tek yönlü limit de varsa ve farklıysa süreksizlik bir sıçramadır (@def:jump-discontinuity), limit varsa ama değerden farklıysa kaldırılabilir süreksizliktir. Diğer durumlarda süreksizlik esaslıdır.
- Monoton bir fonksiyonun her noktada tek yönlü limitleri vardır, bu yüzden süreksizlikleri sıçramadır ve en çok sayılabilir çokluktadır (@prop:monotone-discontinuities-countable).
- Dirichlet fonksiyonu hiçbir yerde sürekli değildir, Thomae fonksiyonu ancak ve ancak irrasyonel noktalarda süreklidir (@prop:cont-thomae), 0'daki değeri 0 alınan $x \sin(1/x)$ ise her yerde süreklidir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\lim_{x \to a} f(x)$ | $f$ fonksiyonunun $a$ noktasındaki limiti | @sec:cont-function-limits |
| $\lim_{x \to a^+} f(x)$ | $f$'nin $a$ noktasındaki sağdan limiti; soldan limit için $a^-$ | @sec:cont-function-limits |
| $\lim_{x \to \infty} f(x)$ | $x$ sınırsız büyürken $f$'nin limiti | @sec:cont-function-limits |
