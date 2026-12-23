---
title: "Özet"
source: content/A10-homological-algebra/07-lie-hochschild/summary.md
source_hash: "4e2c1d32"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $H^q(\mathfrak{g}, M) = \operatorname{Ext}^q_{U(\mathfrak{g})}(k, M)$, alterne dönüşümlerin Chevalley-Eilenberg kompleksinin kohomolojisidir ve $q > \dim \mathfrak{g}$ için $0$'dır (@thm:lieh-resolution, @cor:lieh-vanishing).
- $H^0$ değişmezlerin uzayıdır, $H^1$ türetmelerin iç türetmelere göre bölüm uzayıdır ve $H^2$ değişmeli genişlemeleri sınıflandırır (@prop:lieh-h1, @thm:lieh-extensions).
- $k$ üzerinde $0$ ve $M$ üzerinde tersinir olan merkezî bir eleman kohomolojiyi sıfırlar (@lem:lieh-central). Demek ki karakteristik $0$'da $\mathfrak{sl}_2$ için $H^1 = H^2 = 0$'dır ve sonlu boyutlu bütün modüller tam indirgenebilirdir (@thm:lieh-whitehead, @cor:lieh-reducible).
- $HH^n(A, M) = \operatorname{Ext}^n_{A^e}(A, M)$'dir (@thm:lieh-ext). $A$ ancak ve ancak bu gruplar her $M$ ve $n \geq 1$ için $0$ ise ayrılabilirdir (@thm:lieh-separable).
- $HH^2$, karesi sıfır olan genişlemeleri ve birinci mertebeden deformasyonları sınıflandırır; engeller $HH^3$'tedir (@thm:lieh-square-zero, @thm:lieh-deformation, @thm:lieh-obstruction).
- $A/\operatorname{rad} A$ ayrılabilir ise $A$'nın bir alt cebiridir (@thm:lieh-wedderburn). $\mathbb{C}$ üzerinde aynısı bir Lie cebirinin radikali için geçerlidir (@thm:lieh-levi).
- Bir polinom halkasının Hochschild homolojisi diferansiyel formlardan oluşur (@thm:lieh-polynomial). $k[x]/(x^2)$ için sona ermez (@prop:lieh-dual-numbers).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $U(\mathfrak{g})$, $\varepsilon$ | zarf cebiri ve genişletme dönüşümü | @sec:lieh-lie |
| $M^{\mathfrak{g}}$ | bir modülün değişmezleri | @sec:lieh-complex |
| $H^q(\mathfrak{g}, M)$, $C^q(\mathfrak{g}, M)$ | Lie cebiri kohomolojisi ve kozincirleri | @sec:lieh-complex |
| $\mathfrak{b}$, $\mathfrak{h}$, $\mathfrak{sl}_2$, $V(m)$ | örnekler | @sec:lieh-lie |
| $c$ | Casimir elemanı | @sec:lieh-lie |
| $A^e$ | $A \otimes_k A^{\mathrm{op}}$ zarf cebiri | @sec:lieh-hochschild |
| $HH^n(A, M)$, $b$ | Hochschild kohomolojisi ve diferansiyeli | @sec:lieh-hochschild |
| $HH_n(A, M)$ | Hochschild homolojisi | @sec:lieh-forms |
| $A[t]/(t^2)$, $m_1$ | birinci mertebeden bir deformasyon ve koçevrimi | @sec:lieh-deformation |
