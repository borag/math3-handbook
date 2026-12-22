---
title: Özet
source: content/C3-numerical-linear-algebra/13-preconditioning/summary.md
source_hash: "6545bcbb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir ön koşullandırıcı $M$, her adımda $M$ ile bir çözüm yapma maliyetiyle $M^{-1} A$ matrisini birim matrise yaklaştırır. $63 \times 63$ model problemde IC(0), MIC ve SSOR, 118 olan CG adımını 51, 36 ve 34'e indirir.
- PCG, $\mathcal{K}_k(M^{-1} A, M^{-1} b)$ üzerinde hatanın enerji normunu en küçük yapar. Artıkları $M^{-1}$ iç çarpımında ortogonaldir ve katsayıları $\hat{A}$ matrisinin Lanczos matrisini verir (@prop:pcd-pcg).
- Soldan, sağdan ve parçalanmış ön koşullandırılmış GMRES aynı uzayda arama yapar ve sırasıyla $\lVert M^{-1} r \rVert$, $\lVert r \rVert$ ve $\lVert M_1^{-1} r \rVert$ değerlerini en küçük yapar (@prop:pcd-left-right-norms). Esnek GMRES, $M$'nin her adımda değişmesine izin verir (@def:pcd-flexible-gmres).
- $c_1$ ve $c_2$ sabitleriyle spektral denklik, $\kappa(M^{-1} A) \le c_2 / c_1$ verir (@thm:pcd-equivalence). Jacobi ölçeklemesinin verdiği koşul sayısı, en iyi köşegen ölçeklemeninkinin en çok $q$ katıdır (@thm:pcd-van-der-sluis).
- Eksik ayrışımlar, bir desenin dışında kalan dolguyu atar. M-matrisler için vardır ve düzenli parçalanış verir (@thm:pcd-meijerink), ama diğer pozitif tanımlı matrisler için çökebilir. ILU($p$), deseni dolgu düzeyleriyle büyütür; ILUT ise büyüklüğe göre büyütür.
- IC(0), $\kappa$ değerini $h^{-2}$ mertebesinde tutar. İyi bir $\omega$ ile MIC ve SSOR, $h^{-1}$ mertebesine ulaşır (@thm:pcd-mic, @prop:pcd-ssor-symmetric).
- Polinom ön koşullandırıcılar yalnızca $A$ ile çarpımlara ihtiyaç duyar (@prop:pcd-neumann). Seyrek yaklaşık ters, her sütun için küçük bir en küçük kareler problemidir (@prop:pcd-spai-columns).
- $\operatorname{diag}(A, S)$ blok ön koşullandırıcısı, bir eyer noktası matrisine üç özdeğer bırakır, bu yüzden MINRES üç adımda biter (@thm:pcd-saddle-three).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $M$ | ön koşullandırıcı | @sec:pcd-opening |
| $\hat{A}$ | $M = C C^{\mathsf T}$ için ön koşullandırılmış $C^{-1} A C^{-\mathsf T}$ matrisi | @sec:pcd-forms |
| $M_1, M_2$ | parçalanmış bir ön koşullandırıcının sol ve sağ çarpanları | @sec:pcd-forms |
| $Z_k$ | esnek GMRES'in ön koşullandırılmış $z_1, \dots, z_k$ vektörleri | @sec:pcd-forms |
| $c_1, c_2$ | spektral denkliğin sabitleri | @sec:pcd-equivalence |
| $\mathcal{S}$ | eksik bir ayrışımın deseni | @sec:pcd-incomplete |
| $R$ | eksik bir ayrışımın $L U - A$ kalanı | @sec:pcd-incomplete |
| $\operatorname{lev}_{ij}$ | $(i, j)$ konumunun dolgu düzeyi | @sec:pcd-incomplete |
| $\check{L}$ | SSOR ön koşullandırıcısının çarpanı | @sec:pcd-splitting |
| $K$ | eyer noktası matrisi | @sec:pcd-saddle |
| $S$ | $B A^{-1} B^{\mathsf T}$ Schur tümleyeni | @sec:pcd-saddle |
| $P$ | $\operatorname{diag}(A, S)$ blok köşegen ön koşullandırıcısı | @sec:pcd-saddle |
