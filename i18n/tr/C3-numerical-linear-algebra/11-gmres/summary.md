---
title: Özet
source: content/C3-numerical-linear-algebra/11-gmres/summary.md
source_hash: "7262cedf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- GMRES, $x_0 + \mathcal{K}_k(A, r_0)$ kümesindeki vektörlerden en küçük artığa sahip olanı seçer. Arnoldi bağıntısı bunu $\tilde{H}_k$ ile bir $(k + 1) \times k$ en küçük kareler problemine dönüştürür (@eq:gmr-residual). Givens dönmeleri bu problemi adım adım çözer ve $x_k$'yi oluşturmadan $\lVert r_k \rVert = \beta \lvert s_1 \cdots s_k \rvert$ sonucunu verir (@prop:gmr-givens-residual).
- Artık, en iyi $p_k \in \mathcal{P}_k^0$ ile $p_k(A) r_0$ biçimindedir (@eq:gmr-minpoly). Artmaz ve en geç minimal polinomun derecesi kadar adımda 0'a ulaşır (@prop:gmr-finite).
- Köşegenleştirilebilir $A$ için artık, $\kappa(X)$ ile özdeğerler üzerindeki bir polinom probleminin çarpımıyla sınırlanır (@thm:gmr-diagonalizable). Elman sınırı değerler alanını kullanır (@thm:gmr-elman). Sözde spektrum sınırı ise $\Lambda_\varepsilon(A)$ çevresindeki bir kontur kullanır (@thm:gmr-pseudospectral).
- Artıkların artmayan her eğrisi, sıfırdan farklı gerçek özdeğerlerin her kümesiyle birlikte gerçekleşebilir (@thm:gmr-any-curve). Bu yüzden yalnızca özdeğerlere dayanan hiçbir sınır, normal olmayan bütün matrisler için geçerli değildir.
- GMRES($m$), saklama miktarını $m + 1$ vektörde tutar ama devirli kaydırmada olduğu gibi durağanlaşabilir (@prop:gmr-stagnation). FOM, GMRES'in Galerkin akrabasıdır (@eq:gmr-fom). Faber-Manteuffel teoremine göre kısa indirgeme bağıntılı optimal yöntemler yalnızca özel matrisler için vardır (@thm:gmr-faber-manteuffel).
- MINRES, simetrik matrisler için Lanczos süreci ve üç terimli bir güncellemeyle yapılan GMRES'tir (@alg:gmr-minres). 0 çevresindeki iki aralıkta hızı $\kappa$ ile değil $\kappa^2$ ile belirlenir (@prop:gmr-minres-intervals).
- BiCG, QMR, CGS ve BiCGSTAB, kısa indirgeme bağıntılarını korumak için ikinci bir Krylov uzayı ya da polinom çarpımları kullanır. Minimum özelliğinden vazgeçerler ve çökebilirler. MGS-GMRES geriye doğru kararlıdır (@thm:gmr-mgs-stable).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $r_k$ | $k$. adımın $b - A x_k$ artığı | @sec:gmr-algorithm |
| $c_k$ | $G_k$ Givens dönmesinin kosinüsü | @sec:gmr-algorithm |
| $s_k$ | $G_k$ Givens dönmesinin sinüsü | @sec:gmr-algorithm |
| $\gamma_k$ | döndürülmüş $\beta e_1$'in son elemanı; $\lVert r_k \rVert = \lvert \gamma_{k + 1} \rvert$ | @sec:gmr-algorithm |
| $R_k$ | döndürülmüş $\tilde{H}_k$'nin üst üçgen matrisi | @sec:gmr-algorithm |
| $\mathcal{P}_k^0$ | derecesi en çok $k$ olan ve $p(0) = 1$ koşulunu sağlayan polinomlar | @sec:gmr-polynomial |
| $\kappa(X)$ | özvektör matrisinin koşul sayısı | @sec:gmr-polynomial |
| $W(A)$ | $A$'nın değerler alanı | @sec:gmr-polynomial |
| $\Lambda_\varepsilon(A)$ | $A$'nın $\varepsilon$-sözde spektrumu | @sec:gmr-polynomial |
| $C_l$ | $l$. dereceden Chebyshev polinomu; C1'de $T_l$ diye yazılır | @sec:gmr-minres |
| $\tilde{T}_k$ | Lanczos'un ya da biortogonalleştirmenin $(k + 1) \times k$ üç köşegenli matrisi | @sec:gmr-minres |
| $\tilde{r}_0$ | ikinci Krylov uzayını başlatan gölge artık | @sec:gmr-bicg |
