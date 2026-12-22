---
title: Özet
source: content/P1-probability/10-laws-of-large-numbers/summary.md
source_hash: "ccb328ed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $X_n$ dizisi, her $\varepsilon > 0$ için $\mathbb{P}(|X_n - X| > \varepsilon) \to 0$ olduğunda $X$'e olasılıkta yakınsar. Olasılığı 0 olan bir olayın dışında $X_n(\omega) \to X(\omega)$ olduğunda hemen hemen kesin yakınsar. $F_X$'in her süreklilik noktasında $F_{X_n}(x) \to F_X(x)$ olduğunda dağılımda yakınsar (@def:convergence-in-probability, @def:almost-sure-convergence, @def:convergence-in-distribution).
- Hemen hemen kesin yakınsama olasılıkta yakınsamayı, olasılıkta yakınsama da dağılımda yakınsamayı gerektirir (@prop:as-implies-probability, @prop:lln-probability-implies-distribution). Daktilo ve ters çevirme örnekleri karşıt gerektirmelerin geçerli olmadığını gösterir. Her $\varepsilon$ için $\sum_n \mathbb{P}(|X_n - X| > \varepsilon) < \infty$ ise yakınsama hemen hemen kesindir (@lem:lln-fast-convergence).
- Zayıf yasa: ortalaması $\mu$ ve varyansı $\sigma^2$ olan bağımsız ve aynı dağılımlı değişkenler için $\mathbb{P}(|\overline{X}_n - \mu| \ge \varepsilon) \le \frac{\sigma^2}{n\varepsilon^2}$ olur. Bu yüzden örneklem ortalaması olasılıkta $\mu$'ye yakınsar (@thm:weak-law).
- $t \ge 0$ için Chernoff sınırı $\mathbb{P}(X \ge a) \le e^{-ta} \, \mathbb{E}[e^{tX}]$, $n$ ile üstel olarak azalan kuyruklar verir (@thm:chernoff-bound). Değerleri $[a, b]$ aralığında olan bağımsız değişkenler için Hoeffding eşitsizliği $\mathbb{P}(|\overline{X}_n - \mu| \ge \varepsilon) \le 2e^{-2n\varepsilon^2/(b - a)^2}$ sonucunu verir (@thm:hoeffding). Ayrıca yarı genişliği $(b - a)\sqrt{\ln(2/\delta)/(2n)}$ olan hata çubukları elde edilir.
- Güçlü yasa: ortalaması sonlu olan bağımsız ve aynı dağılımlı değişkenler için $\overline{X}_n$ hemen hemen kesin olarak $\mu$'ye yakınsar (@thm:strong-law). Dördüncü moment sonlu ise ispat, $(S_n - n\mu)^4$ için Markov eşitsizliğine ve Borel ve Cantelli lemmasına dayanır (@thm:strong-law-fourth-moment). Sıklıklar olasılıklara yakınsar (@cor:lln-frequency).
- Monte Carlo integrali, $\int_a^b g$ değerini, $g$'nin $n$ düzgün noktadaki ortalamasının $(b - a)$ katıyla kestirir. Hata her boyutta $\frac{1}{\sqrt n}$ mertebesindedir (@alg:monte-carlo).
- Bernstein polinomu bir ortalamadır: $S_n$ binom dağılımlı olmak üzere $B_n f(x) = \mathbb{E}[f(\frac{S_n}{n})]$ olur. $x$'e göre düzgün olan zayıf yasa, $B_n f \to f$ düzgün yakınsamasını ispatlar (@prop:bernstein-polynomials).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\xrightarrow{\mathbb{P}}$ | $X_n \xrightarrow{\mathbb{P}} X$: $X_n$ dizisi olasılıkta $X$'e yakınsar | @sec:lln-modes |
| $\xrightarrow{\text{h.h.k.}}$ | $X_n \xrightarrow{\text{h.h.k.}} X$: $X_n$ dizisi hemen hemen kesin olarak $X$'e yakınsar | @sec:lln-modes |
| $\xrightarrow{d}$ | $X_n \xrightarrow{d} X$: $X_n$ dizisi dağılımda $X$'e yakınsar | @sec:lln-modes |
| $\overline{X}_n$ | ilk $n$ değişkenin örneklem ortalaması $\frac1n (X_1 + \cdots + X_n)$ | @sec:lln-weak-law |
