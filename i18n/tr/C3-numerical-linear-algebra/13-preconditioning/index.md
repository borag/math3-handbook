---
title: Ön koşullandırma
source: content/C3-numerical-linear-algebra/13-preconditioning/index.md
source_hash: "24fce119"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:pcd-opening, Bölüm 9'daki model problemi $63 \times 63$ ızgarası üzerinde beş kez çözüyor. Eşlenik gradyan yöntemi 118 adım atar. $A$'nın eksik Cholesky çarpanı ön koşullandırıcı olarak kullanılırsa 51 adım, başka iki ucuz ön koşullandırıcıyla yaklaşık 35 adım yeter. Krylov yönteminde yapılacak hiçbir değişiklik böyle bir kazanç sağlamaz.

::: figure fig:pcd-opening {fig=c3-pcd-opening width=0.85}
$63 \times 63$ ızgarasının 5 noktalı sisteminde, $b = (1, \dots, 1)^{\mathsf T}$ için ön koşullandırılmış CG'nin $\lVert r_k \rVert / \lVert b \rVert$ artığı. Sade CG ve Jacobi aynı eğriyi verir ve $10^{-8}$ değerine 118. adımda ulaşır. IC(0) bu değere 51. adımda, MIC 36. adımda, en iyi $\omega$ ile SSOR ise 34. adımda ulaşır.
:::

C1 ön koşullandırıcı kavramını tanıttı ve ön koşullandırılmış CG'nin, dönüştürülmüş bir matris üzerinde CG olduğunu ispatladı. Bu bölüm, iyi bir ön koşullandırıcıyı neyin belirlediğini ve nasıl kurulacağını soruyor. $M$'yi uygulamanın üç yolunu ve GMRES'in bu durumda hangi normları en küçük yaptığını karşılaştırıyoruz. Spektral denklik, kuadratik formlar üzerindeki bir sınırı $\kappa$ üzerindeki bir sınıra çevirir. Sonra ana aileler gelir: köşegen ölçekleme, eksik ayrışımlar, matris parçalanışları, polinomlar ve seyrek yaklaşık tersler. Eyer noktası sistemlerinde bir blok ön koşullandırıcı yalnızca üç özdeğer bırakır. Programlar `examples/C3/precond/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir ön koşullandırıcıyı soldan, sağdan ya da parçalanmış biçimde uygulamak ve GMRES'in her biçimde hangi artığı en küçük yaptığını söylemek;
- $\kappa(M^{-1} A)$ değerini kuadratik formlardan sınırlamak ve Jacobi ölçeklemesinin en iyi köşegen ölçeklemeye çok yakın olduğunu ispatlamak;
- IC(0), ILU(0), ILU($k$) ve ILUT ayrışımlarını hesaplamak ve bir M-matris için IC(0)'ın var olduğunu ispatlamak;
- SSOR, polinom ve seyrek yaklaşık ters ön koşullandırıcılarını kurmak ve maliyetlerini karşılaştırmak;
- bir eyer noktası sistemini, MINRES üç adımda bitecek biçimde ön koşullandırmak.

## Ön koşullar

C1'den: [[preconditioner|ön koşullandırıcı]] ve ön koşullandırılmış CG (@def:itm-preconditioner, @prop:itm-pcg), model problemde eksik Cholesky (@fig:itm-preconditioning) ve GMRES (@def:itm-gmres). Bölüm 8'den: [[matrix-graph|matrisin çizgesi]] ve dolgu yolu teoremi (@thm:spm-fill-path). Bölüm 9'dan: [[m-matrix|M-matrisler]] (@def:cit-m-matrix, @thm:cit-m-matrix), düzenli parçalanışlar (@thm:cit-regular-splitting) ve SSOR (@prop:cit-ssor-split). Bölüm 11'den: GMRES ve MINRES (@alg:gmr-gmres, @alg:gmr-minres). Bölüm 12'den: CG ve yakınsama hızı (@thm:cgm-lanczos-cg, @cor:cgm-kappa-bound).
