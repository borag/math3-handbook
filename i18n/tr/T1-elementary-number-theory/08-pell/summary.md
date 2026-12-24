---
title: Özet
source: content/T1-elementary-number-theory/08-pell/summary.md
source_hash: "7d0ea268"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Pell denklemi, tam kare olmayan pozitif bir $d$ için $x^2 - d y^2 = 1$ denklemidir (@def:pell-equation). Çözümleri, $\mathbb{Z}[\sqrt d]$ içinde normu 1 olan $x + y\sqrt d$ sayılarıdır ve Brahmagupta'nın bileşimi bunları çarpar (@prop:pell-composition).
- $x^2 - d y^2 = \pm 1$ denkleminin her pozitif çözümü $\sqrt d$ sayısının bir yakınsayanıdır ve $p_n^2 - d q_n^2 = (-1)^{n+1} Q_{n+1}$ olur (@lem:pell-norm-q). Çözümler, periyotların sonundaki $p_{jk-1}/q_{jk-1}$ yakınsayanlarıdır (@thm:pell-from-cf), bu yüzden bir çözüm her zaman vardır (@thm:pell-existence).
- Esas çözüm $\varepsilon = x_1 + y_1\sqrt d$ en küçük çözümdür (@def:pell-fundamental). Bütün çözümler $\pm\varepsilon^n$ biçimindedir (@thm:pell-all-solutions) ve $u_{n+1} = 2x_1 u_n - u_{n-1}$ olur (@prop:pell-recurrence).
- Chakravala yöntemi, eldeki $a^2 - d b^2 = k$ üçlüsünü $m^2 - d$ ile bileştirir ve $k^2$'ye böler (@prop:pell-chakravala, @alg:pell-chakravala). Esas çözüme sürekli kesirden daha az adımda ulaşır.
- $x^2 - d y^2 = -1$ negatif denklemi, ancak ve ancak $\sqrt d$ sayısının periyodunun uzunluğu tek sayı ise çözülebilirdir. O zaman en küçük çözümünün karesi $\varepsilon$ olur (@thm:pell-negative). $x^2 - d y^2 = N$ denkleminin çözümleri, her biri sınırlı bir pencerede bir temsilciye sahip sonlu sayıda sınıfa ayrılır (@prop:pell-general-classes).
- Sığır problemi, en küçük çözümü 206 545 basamaklı bir cevap veren $h^2 - 410\,286\,423\,278\,424\, t^2 = 1$ denklemine götürür.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{Z}[\sqrt d]$ | $x$ ve $y$ tam sayı olmak üzere $x + y \sqrt{d}$ sayılarının halkası | @sec:pell-composition |
| $N(x + y\sqrt d)$ | $x + y\sqrt{d}$ sayısının $x^2 - d y^2$ normu | @sec:pell-composition |
| $x_1 + y_1\sqrt d$ | $x^2 - d y^2 = 1$ denkleminin esas çözümü, $\varepsilon$ diye de yazılır | @sec:pell-all |
