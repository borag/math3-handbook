---
title: Özet
source: content/A6-modules/11-artin-wedderburn/summary.md
source_hash: "f9a6fc0b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $M_n(D)$ halkasının sol idealleri, $D^{1 \times n}$ satır uzayının sol alt uzaylarına karşılık gelir (@prop:artw-left-ideals). $M_n(D)$ halkası basit, Artin ve yarı basittir. Tek basit modülü $D^n$'nin endomorfizma halkası $D^{\mathrm{op}}$'dir (@thm:artw-matrix-simple, @def:artw-simple-ring).
- $M_n(R)$ halkasının iki yanlı idealleri $M_n(I)$ biçimindedir (@prop:artw-matrix-ideals). Karakteristik $0$'da $A_1(k)$ Weyl cebiri basittir ve Artin değildir (@prop:artw-weyl-simple). Minimal sol ideali olan basit bir halka yarı basittir (@lem:artw-minimal-semisimple, @def:artw-minimal-left-ideal).
- Sol Artin olan basit bir halka $M_n(D)$ biçimindedir ve $n$ ile $D$ tek türlü belirlidir (@thm:artw-wedderburn). $R$ basit bir halka ve $L \neq 0$ bir sol ideal ise Rieffel teoremi, $E = \operatorname{End}_R(L)$ olmak üzere $R \cong \operatorname{End}_E(L)$ olduğunu verir (@prop:artw-rieffel).
- Yarı basit bir halka $\prod_{i=1}^{r} M_{n_i}(D_i)$ biçimindedir, sıralama farkıyla tektir ve $r$ basit modül sayısıdır (@thm:artw-artin-wedderburn). Cebirsel kapalı bir cisim üzerinde her $D_i$ cismin kendisidir ve $\dim R = \sum n_i^2$ olur (@cor:artw-closed).
- $L^2 \neq 0$ olan bir minimal sol ideal $L$, bir idempotent $e$ için $Re$ biçimindedir (@lem:artw-brauer). Sol Artin bir halka, ancak ve ancak $0$ dışında nilpotent sol ideali yoksa yarı basittir (@thm:artw-no-nilpotent). $T_2(k)$ bu koşulu sağlamaz.
- $\mathbb{Q}[C_n] \cong \prod_{d \mid n} \mathbb{Q}(\zeta_d)$ iken $\mathbb{C}[S_3] \cong \mathbb{C}^2 \times M_2(\mathbb{C})$ (@prop:artw-cs3) ve $\mathbb{R}[Q_8] \cong \mathbb{R}^4 \times \mathbb{H}$ (@prop:artw-rq8) olur. $\mathbb{C}$ üzerinde her eşlenik sınıfı için bir terim olmak üzere $|G| = \sum n_i^2$ eşitliği geçerlidir (@thm:artw-sum-of-squares). @alg:artw-center ile @alg:artw-blocks merkezi ve blokları hesaplar.
- Değişmeli bir yarı basit halka, cisimlerin sonlu bir çarpımıdır. $k[x]/(f)$ halkası, ancak ve ancak $f$ polinomunun kare çarpanı yoksa yarı basittir (@thm:artw-commutative).
