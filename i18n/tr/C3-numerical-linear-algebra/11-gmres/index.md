---
title: GMRES ve akrabaları
source: content/C3-numerical-linear-algebra/11-gmres/index.md
source_hash: "e01f8e0e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:gmr-opening, aynı özdeğerlere sahip üç matris üzerinde GMRES'i gösteriyor. GMRES 14 adımda yakınsıyor, 33 adımda yakınsıyor ya da 60 adımda hiç yakınsamıyor. Bu bölüm bunun nedenini açıklar.

::: figure fig:gmr-opening {fig=c3-gmr-opening width=0.85}
$\beta = 0$, $1$ ve $2$ için $A_\beta x = b$ üzerinde GMRES'in bağıl artığı $\lVert r_k \rVert / \lVert r_0 \rVert$. Üç matrisin özdeğerleri aynıdır.
:::

C1, GMRES'i en küçük artığa sahip Krylov yöntemi olarak tanımlamıştı. Burada onu Arnoldi bağıntısından ve Givens dönmelerinden kurarız. Böylece her adım bir çarpıma mal olur ve artığını bilir. GMRES'i bir polinom yaklaşımı problemi olarak okur ve onu özdeğerlerle, değerler alanıyla ve sözde spektrumlarla sınırlarız. Greenbaum, Pták ve Strakoš'un bir teoremi, normal olmayan bir matris için özdeğerlerin tek başına hiçbir şey söylemediğini gösterir. Yeniden başlatmalar maliyeti sınırlar. Faber-Manteuffel teoremi ise kısa indirgeme bağıntılarının neden özel matrisler gerektirdiğini gösterir. MINRES simetrik durumdur. BiCG, QMR ve BiCGSTAB ise minimumu kısa bir indirgeme bağıntısı ile değiş tokuş eder. Programlar `examples/C3/gmres/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- GMRES'i Givens dönmeleriyle çalıştırmak ve her adımda artığı sinüslerden okumak;
- GMRES artığını özdeğerlerle ve $\kappa(X)$ ile, değerler alanıyla ve sözde spektrumlarla sınırlamak;
- yalnızca özdeğerlere dayanan hiçbir sınırın neden bütün matrisler için geçerli olmadığını açıklamak;
- yeniden başlatma uzunluğunu seçmek ve kısa bir indirgeme bağıntısına sahip optimal bir yöntemin ne zaman var olduğunu belirtmek;
- MINRES'i türetmek ve iki aralık üzerinde sınırlamak;
- BiCG, QMR, BiCGSTAB ve GMRES'i karşılaştırmak ve aralarından seçim yapmak.

## Ön koşullar

C1'den: [[gmres-method|GMRES]] (@def:itm-gmres), eşlenik gradyan yöntemi ve polinom biçimi (@prop:itm-cg-polynomial, @thm:itm-cg-chebyshev), Chebyshev polinomları (@def:bap-chebyshev-t, @eq:bap-chebyshev-outside) ve [[preconditioner|ön koşullandırıcılar]]. A2'den: [[krylov-subspace|Krylov alt uzayı]] (@def:nla-krylov-subspace). Bölüm 10'dan: Arnoldi süreci ve bağıntısı (@alg:arn-arnoldi, @thm:arn-arnoldi-relation) ve Lanczos süreci (@def:arn-lanczos). A1'den: yansımalarla QR ve Givens dönmeleri (@alg:householder-qr).
