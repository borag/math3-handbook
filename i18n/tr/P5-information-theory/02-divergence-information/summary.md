---
title: Özet
source: content/P5-information-theory/02-divergence-information/summary.md
source_hash: "74de6ffc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $D(p \,\Vert\, q)$ ıraksaması, $p$ doğruyken $q$ inancının maliyetidir (@def:mutu-divergence). Hiçbir zaman negatif değildir ve yalnızca $p = q$ için $0$'dır (@thm:mutu-nonnegative).
- Log-toplam eşitsizliği (@lem:mutu-log-sum) dışbükeyliği (@thm:mutu-jointly-convex) ve veri işlemeyi (@thm:mutu-divergence-processing) verir.
- $I(X; Y)$, ortak dağılımın marjinallerin çarpımından ıraksamasıdır ve $I(X; Y) = H(X) - H(X \mid Y)$ olur (@prop:mutu-forms). Bir zincir kuralı vardır (@thm:mutu-chain-rule) ve bir koşul onu artırabilir ya da azaltabilir (@pit:mutu-condition).
- $X \to Y \to Z$ ise $I(X; Z) \le I(X; Y)$ olur (@thm:mutu-data-processing).
- İkili simetrik gürültüden sonra bilginin en çok $(1 - 2p)^2$ kadarlık kısmı kalır; bu, bir bit için (@thm:mutu-contraction) ve bağımsız bitler için (@thm:mutu-contraction-many) geçerlidir.
- Pinsker eşitsizliği şudur: $D(p \,\Vert\, q) \ge \frac2{\ln 2} d_{TV}(p, q)^2$ (@thm:mutu-pinsker).
- $n$ örneklem ve $p$ altında sabit bir hata ile, $q$ altındaki en küçük hatanın üssü $D(p \,\Vert\, q)$ olur (@thm:mutu-stein).
- Verilen beklenen değerler için en büyük entropili dağılım $2^{\sum \lambda_j f_j}/Z$ biçimindedir (@thm:mutu-max-entropy). Kapalı dışbükey bir kümedeki en yakın dağılım vardır, biriciktir ve @eq:mutu-pythagoras bağıntısını sağlar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $D(p \,\Vert\, q)$ | $p$'nin $q$'dan ıraksaması, $[0, \infty]$ içinde | @sec:mutu-divergence |
| $d(a \,\Vert\, b)$ | olasılıkları $a$ ve $b$ olan iki madenî paranın ıraksaması | @sec:mutu-divergence |
| $I(X; Y)$, $I(X; Y \mid Z)$ | karşılıklı bilgi ve $Z$ koşulu altındaki ortalaması | @sec:mutu-information |
| $I(p, W)$ | $W$ kanalının girdisi ile çıktısı arasındaki bilgi | @sec:mutu-convexity |
| $X \to Y \to Z$ | bir Markov üçlüsü | @sec:mutu-data-processing |
| $\eta$ | $p$ gürültüsü için $(1 - 2p)^2$ sayısı | @sec:mutu-contraction |
| $\beta_n(\varepsilon)$ | $p$ altındaki hata en çok $\varepsilon$ ise $q$ altındaki en küçük hata | @sec:mutu-testing |
| $\ell(x^n)$ | $p^n(x^n)/q^n(x^n)$ oranının logaritması | @sec:mutu-testing |
| $p^*$ | en büyük entropili dağılım ya da $q$'ya en yakın dağılım | @sec:mutu-max-entropy |
