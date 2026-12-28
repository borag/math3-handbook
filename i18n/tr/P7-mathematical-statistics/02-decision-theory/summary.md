---
title: Özet
source: content/P7-mathematical-statistics/02-decision-theory/summary.md
source_hash: "3d891ba4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir karar probleminin bir modeli, bir eylemler kümesi ve bir kaybı vardır. Risk fonksiyonu, bir kuralın her $\theta$ noktasındaki ortalama kaybıdır (@def:dcsn-problem, @def:dcsn-risk). Kabul edilebilir bir kuraldan daha iyi bir kural yoktur (@def:dcsn-admissible).
- Dışbükey bir kayıp için, yeterli bir istatistik verildiğindeki koşullu ortalama en az eski kural kadar iyidir (@thm:dcsn-rao-blackwell). Her kayıp için, yalnızca $T$'yi kullanan rastgeleleştirilmiş bir kuralın riski aynıdır (@prop:dcsn-sufficient-rules).
- Bir Bayes kuralı sonsal kaybı en küçük yapar (@thm:dcsn-bayes). Bütün modelin sıfır kümeleri farkıyla tekse kabul edilebilirdir (@prop:dcsn-bayes-admissible).
- Riski hiçbir yerde Bayes riskinin üstünde olmayan bir Bayes kuralı minimakstır (@thm:dcsn-minimax). Bir örnek, bir oran için $(X + \frac12 \sqrt n)/(n + \sqrt n)$'dir. Normal verilerin ortalaması her boyutta minimakstır (@prop:dcsn-mean-minimax).
- Blyth yöntemi kabul edilebilirliği bir ölçüler dizisiyle ispatlar (@thm:dcsn-blyth). Ortalama $d = 1$ için kabul edilebilirdir (@thm:dcsn-mean-admissible).
- $d \ge 3$ için James-Stein kuralının toplam kare hatası her $\theta$ için $X$'inkinden küçüktür (@thm:dcsn-james-stein). Tek bir koordinatın hatası büyüyebilir.
- Sonlu bir $\Theta$ için en büyük risklerin en küçüğü, en büyük $r(\pi)$'dir (@thm:dcsn-minimax-finite) ve riskleri sonlu olan her kabul edilebilir kural bir Bayes kuralıdır (@thm:dcsn-complete-class).
- Bir konum ailesinde Pitman kestiricisi en iyi eşdeğişken kestiricidir (@thm:dcsn-pitman). Tekrarlı oyun, en elverişsiz bir önseli $\sqrt{\ln k/(2N)}$ farkıyla bulur (@prop:dcsn-play).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $R(\theta, \delta)$ | $\delta$ kuralının $\theta$ noktasındaki riski | @sec:dcsn-risk |
| $r(\pi, \delta)$, $r(\pi)$ | $\delta$'nın Bayes riski ve bunun bütün kurallar üzerinden infimumu | @sec:dcsn-bayes |
| $\rho(a \mid x)$ | $a$ eyleminin sonsal kaybı | @sec:dcsn-bayes |
| $\delta_{JS}$, $\delta_+$ | James-Stein kuralı ve pozitif kısmı | @sec:dcsn-stein |
| $S$, $V$ | sonlu bir $\Theta$ için risk kümesi ve minimaks değer | @sec:dcsn-finite |
| $\delta_P$ | Pitman kestiricisi | @sec:dcsn-equivariance |
