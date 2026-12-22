---
title: Özet
source: content/A2-advanced-linear-algebra/09-spectral/summary.md
source_hash: "1d9678eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Schur: her karmaşık kare matris, $Q$ üniter ve $T$ üst üçgen olmak üzere $A = QTQ^*$ biçimindedir ve $\lVert A \rVert_F^2 = \sum |\lambda_j|^2 + \sum_{j < k} |t_{jk}|^2$ olur.
- $T^*T = TT^*$ ise bir operatör normaldir. Bu, ancak ve ancak her $v$ için $\lVert Tv \rVert = \lVert T^*v \rVert$ ise sağlanır; ayrıca ancak ve ancak $T = A + iB$ ifadesindeki $A$ ve $B$ parçaları değişmeli ise sağlanır.
- Karmaşık spektral teorem: bir operatörün özvektörlerden oluşan bir ortonormal tabanı ancak ve ancak operatör normal ise vardır. O zaman $T = \lambda_1P_1 + \dots + \lambda_mP_m$ olur ve $P_j$ ortogonal izdüşümlerdir.
- Normal bir operatörün sayısal değer kümesi, köşeleri özdeğerler olan dışbükey çokgendir.
- Gerçek bir normal operatörün öyle bir ortonormal tabanı vardır ki bu tabandaki matrisinin köşegeninde gerçek sayılar ve $\begin{pmatrix} a & -b \\ b & a \end{pmatrix}$ blokları, başka yerlerinde sıfırlar bulunur.
- Değişmeli normal operatörlerden oluşan bir ailenin özvektörlerden oluşan ortak bir ortonormal tabanı vardır. Normal bir matris, $A + cB$ Hermitsel matrisi ve Jacobi yöntemi aracılığıyla köşegenleştirilebilir.
- Bir operatör, öz-eşlenik ve $\langle v, Tv \rangle \ge 0$ ise pozitiftir. Bu, ancak ve ancak özdeğerleri en az 0 ise sağlanır; ayrıca ancak ve ancak $T = R^*R$ ise sağlanır. Pozitif bir operatörün tek bir pozitif karekökü vardır: $\sqrt T$.
- Kutupsal ayrışım: $U$ üniter olmak üzere $T = U\sqrt{T^*T}$. Pozitif çarpan tektir ve $T$ tersinir olduğunda $U$ da tektir.
- Bir operatörün tekil değer ayrışımı: $e_k$ ve $f_k$ ortonormal tabanlar, $\sigma_k$ tekil değerler olmak üzere $Tv = \sum_k \sigma_k\langle e_k, v \rangle f_k$.
- Newton yöntemi $X \leftarrow \frac12(X + X^{-*})$ üniter kutupsal çarpana yakınsar ve sona yakın her adımda doğru basamak sayısı yaklaşık iki katına çıkar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\sqrt{T}$ | pozitif bir operatörün pozitif karekökü | @sec:spec-positive |
| $\lVert A \rVert_F$ | bir matrisin Frobenius normu | @sec:spec-schur |
