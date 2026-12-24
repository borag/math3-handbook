---
title: Özet
source: content/T4-elliptic-curves/08-complex-tori/summary.md
source_hash: "808b7a77"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir $\Lambda$ kafesi, $z \mapsto (\wp(z), \wp'(z))$ dönüşümü aracılığıyla $Y^2 = 4X^3 - g_2X - g_3$ eğrisini verir ve $\mathbb{C}/\Lambda$ üzerindeki toplama kiriş kuralıdır (@eq:ctor-collinear).
- Bir Weierstrass denkleminin, $g_2 = c_4/12$, $g_3 = c_6/216$ olan ve aynı $j$ değerine sahip bir kafesi vardır. $\mathbb{C}$ üzerindeki eğriler, ancak ve ancak kafesleri homotetik ise izomorfturlar (@thm:ctor-j-agree, @def:ctor-homothetic, @prop:ctor-homothetic-iso).
- $\mathbb{C}$ üzerinde $E[n] = \tfrac1n\Lambda/\Lambda \cong (\mathbb{Z}/n\mathbb{Z})^2$ olur, yarım periyotlar $e_i$ köklerini verir ve $\mathbb{Q}$ üzerindeki bir eğri için Galois grubu $E[n]$ üzerine $\mathrm{GL}_2(\mathbb{Z}/n\mathbb{Z})$ aracılığıyla etki eder (@thm:ctor-torsion, @prop:ctor-half-periods, @prop:ctor-galois-torsion).
- Değişmez diferansiyelin kapalı ilmekler üzerindeki integralleri olan periyotlar $\Lambda$ kafesini oluşturur. AGM, gerçek periyot $\Omega_E$ değerini hesaplar. Bu değer $y^2 + y = x^3 - x$ için $5.98691729\ldots$ olur (@def:ctor-periods, @def:ctor-real-period, @prop:ctor-agm-period, @alg:ctor-periods).
- Gerçek bir eğrinin kafesi eşlenik alma ile sabit kalır: $\Delta > 0$ iken dikdörtgenseldir ve iki gerçek çemberi vardır, $\Delta < 0$ iken eşkenar dörtgenseldir ve bir gerçek çemberi vardır (@lem:ctor-real-lattice, @thm:ctor-real-components). Eliptik logaritma $\psi$ dönüşümünün tersini verir (@alg:ctor-wp-map).
- Simitlerin 0'ı sabit bırakan holomorf dönüşümleri, $\alpha\Lambda \subseteq \Lambda'$ olmak üzere $z \mapsto \alpha z$ biçimindedir. $\alpha \notin \mathbb{Z}$ olan ek dönüşümler sanal kuadratik tam sayılardır (@thm:ctor-maps, @prop:ctor-multiplication-n).
- $\mathbb{C}/\Lambda$'nın cinsi birdir ve bir $K$-noktası bulunan cinsi bir olan bir eğri $K$ üzerinde eliptiktir (@def:ctor-genus-one).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\omega$ | bir Weierstrass denkleminin $dx/(2y + a_1 x + a_3)$ değişmez diferansiyeli | @sec:ctor-periods |
| $\Lambda_E$ | $\mathbb{C}$ üzerindeki bir $E$ eliptik eğrisinin periyot kafesi, değişmez diferansiyelin kapalı ilmekler üzerindeki integralleri | @sec:ctor-periods |
| $\Omega_E$ | $\mathbb{R}$ üzerindeki bir $E$ eliptik eğrisinin gerçek periyodu, $E(\mathbb{R})$ üzerinde $\lvert \omega \rvert$ integrali | @sec:ctor-periods |
