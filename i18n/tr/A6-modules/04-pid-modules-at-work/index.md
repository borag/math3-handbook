---
title: Yapı teoremi iş başında
source: content/A6-modules/04-pid-modules-at-work/index.md
source_hash: "2dd5da2e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A4, bir esas ideal bölgesi üzerindeki her sonlu üreteçli modülün devirli modüllerin direkt toplamı olduğunu ve Smith normal biçiminin bu toplam terimlerini bulduğunu ispatladı. Bu bölüm teoremi kullanır. Tam sayı ve polinom matrisleriyle elle çalışır. Bağıntılarla verilen değişmeli gruplarla, $\mathbb{Z}^n$'nin alt grupları ve tam sayı sistemleriyle, bir çizgenin kritik grubuyla, rasyonel ve Jordan biçimleriyle ve doğrusal indirgeme bağıntılarıyla da çalışır. Son kısım teoremin nerede durduğunu gösterir. @fig:pidm-opening ilk hesabı gösteriyor: altı elemanter işlem $\operatorname{diag}(2, 4, 6)$ matrisini Smith normal biçimine götürür.

::: figure fig:pidm-opening {fig=a6-pidm-opening width=0.95}
$\operatorname{diag}(2, 4, 6)$ matrisini Smith normal biçimi $\operatorname{diag}(2, 2, 12)$'ye götüren altı işlem. Her ok kendi işlemiyle etiketlenmiştir: satırlar üzerindeki işlem soldan, sütunlar üzerindeki işlem sağdan çarpar. $2 \times 2$ minörlerin en büyük ortak böleni önce ve sonra $4$'tür ve determinant yalnızca işaret değiştirir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir tam sayı ya da polinom matrisini elle Smith normal biçimine getirmek, $P$ ve $Q$'yu kaydetmek ve sonucu minörlerle kontrol etmek;
- üreteçler ve bağıntılarla verilen değişmeli grubu bulmak, verilen mertebedeki değişmeli grupları ve her mertebedeki elemanlarını saymak;
- bir tam sayı matrisinin Hermite normal biçimini hesaplamak, iki matrisin $\mathbb{Z}^n$'nin aynı alt grubunu üretip üretmediğine karar vermek ve $Ax = b$ denkleminin bütün tam sayı çözümlerini bulmak;
- bir çizgenin kritik grubunu hesaplamak, çip ateşleme oynamak ve bir konfigürasyonun kalıcı olup olmadığını test etmek;
- bir matrisin rasyonel ve Jordan biçimini $xI - A$ matrisinin Smith normal biçiminden okumak ve iki matrisin benzer olup olmadığına karar vermek;
- katlı köklü doğrusal indirgeme bağıntılarını ve doğrusal diferansiyel denklemleri çözmek;
- devirli modüllerin direkt toplamı olmayan modüller vermek.

## Ön koşullar

A4, Bölüm 9'dan [[smith-normal-form|Smith normal biçimi]] (@thm:snf-smith, @alg:snf-smith), bunun minörlerle kontrolü (@prop:snf-minors), yapı teoremi (@thm:snf-structure) ve $\mathbb{Z}^2$'nin alt grupları (@prop:snf-sublattice-count) gerekir. A4, Bölüm 10'dan [[module-of-operator|operatörün modülü]], [[invariant-factors|değişmez çarpanlar]] ve rasyonel ile Jordan biçimleri (@thm:canf-rational, @thm:canf-jordan, @thm:canf-similarity) gerekir. A3, Bölüm 8'den sonlu üreteçli değişmeli gruplar ve bir alt grubun indeksinin determinant olarak ifadesi (@prop:fab-index-det) gerekir. A1'den [[graph-laplacian|çizgenin Laplace matrisi]] (@def:graph-laplacian), doğrusal indirgeme bağıntıları (@prop:eig-recurrence) ve [[matrix-exponential|matris üsteli]] (@thm:linear-ode) gerekir. A2'den primer ayrışım (@thm:minp-primary-decomposition) ve bir Jordan bloğunun fonksiyonları (@prop:jor-power) gerekir. Bölüm 3'ten projektif modüller ve $(2, 1 + \sqrt{-5})$ ideali (@thm:proj-ideal-not-free) gerekir.
