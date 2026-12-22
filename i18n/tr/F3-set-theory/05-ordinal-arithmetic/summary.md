---
title: Özet
source: content/F3-set-theory/05-ordinal-arithmetic/summary.md
source_hash: "ebf9b594"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Ordinallerin toplamı, çarpımı ve kuvveti, sağ argüman üzerinde sonlu ötesi özyinelemeyle gelir ve limit adımlarında bir supremum alınır (@def:oar-addition, @def:oar-multiplication, @def:oar-exponentiation).
- Sıra tipleri olarak, $\alpha + \beta$ önce $\alpha$, sonra $\beta$ gelen sıradır (@prop:oar-add-type). $\alpha \cdot \beta$, $\alpha$'nın arka arkaya dizilmiş $\beta$ kopyasıdır (@prop:oar-mul-type). $\alpha^\beta$ ise destek kümesi sonlu olan $\beta \to \alpha$ fonksiyonlarının kümesidir (@prop:oar-finite-support).
- Toplama ve çarpma birleşmelidir, sağ argümanda kesin artan ve süreklidir; soldan sadeleştirme geçerlidir. Değişmeli değildirler: $1 + \omega = \omega \ne \omega + 1$ ve $2 \cdot \omega = \omega \ne \omega \cdot 2$. Çarpma toplama üzerine solda dağılır, sağda dağılmaz (@prop:oar-add-laws, @prop:oar-mul-laws). Kuvvetler $\alpha^{\beta + \gamma} = \alpha^\beta \cdot \alpha^\gamma$ ve $(\alpha^\beta)^\gamma = \alpha^{\beta \cdot \gamma}$ eşitliklerini sağlar (@prop:oar-exp-laws) ve $2^\omega = \omega$ olur.
- Bir ordinal soldan çıkarılabilir ve kalanlı bölünebilir: $\alpha = \beta \cdot q + r$ ve $r < \beta$; bu yazılış tektir (@thm:oar-division).
- Her $\alpha > 0$ ordinali, $\beta_1 > \dots > \beta_k$ ve $c_i > 0$ doğal sayıları için $\omega^{\beta_1} \cdot c_1 + \dots + \omega^{\beta_k} \cdot c_k$ biçiminde yazılır ve bu yazılış tektir (@thm:oar-cantor-normal-form). Aynısı her $b \ge 2$ tabanında da geçerlidir.
- Normal biçimleri terim terim karşılaştırırsınız (@prop:oar-normal-compare, @alg:oar-compare). Bir toplamda soldaki küçük terimler soğurulur (@lem:oar-absorb, @alg:oar-add). Bir çarpım, sol çarpanın baş teriminden gelir (@lem:oar-normal-arith, @alg:oar-mul).
- $\omega^\varepsilon = \varepsilon$ eşitliğini sağlayan en küçük $\varepsilon$ olan en küçük epsilon sayısı, $\varepsilon_0 = \sup \{\omega, \omega^\omega, \omega^{\omega^\omega}, \dots\}$ ordinalidir (@def:oar-epsilon-number, @prop:oar-epsilon-zero). $\varepsilon_0$'ın altındaki ordinaller, normal biçimlerden oluşan sonlu ağaçlardır.
- Her Goodstein dizisi $0$'a ulaşır, çünkü terimlerinin kalıtsal yazımdan okunan ordinalleri, $\varepsilon_0$'ın altında kesin olarak azalır (@thm:oar-goodstein). Peano aritmetiği bunu ispatlayamaz.
- Mathlib'de `Ordinal.one_add_omega0`, `Ordinal.mul_omega0`, `Ordinal.opow_add_one`, `Ordinal.opow_limit`, `Ordinal.div_add_mod` ve `Ordinal.CNF` bu bölümün olgularını ifade eder. Goodstein teoremi Mathlib'de yoktur.
