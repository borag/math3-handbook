---
title: Bir cisimde birim kökler
source: content/A5-galois-theory/07-cyclotomic/01-cycl-roots.md
source_hash: "e39fed32"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S23, $\mathbb{C}$ içindeki $n$. dereceden birim kökleri düzgün bir $n$-genin köşeleri olarak çizdi. Bu kısım onlara herhangi bir cisimde bakar. Sayıları karakteristiğe bağlıdır ve oluşturdukları grup her zaman devirlidir.

## Birim köklerin grubu

$F$ bir cisim ve $n \geq 1$ olsun. $F$ içinde bir $n$. dereceden [[root-of-unity|birim kök]], $a^n = 1$ olan bir $a$ elemanıdır. Böyle iki elemanın çarpımı ve tersi yine $n$. dereceden birim köklerdir, bu yüzden $F^\times$ içinde bir alt grup oluştururlar.

::: proposition prop:cycl-roots-cyclic (Birim kökler devirli bir grup oluşturur)
$F$ bir cisim ve $n \geq 1$ olsun. $F$ içindeki $n$. dereceden birim kökler devirli bir grup oluşturur ve bu grubun mertebesi $n$'yi böler.

1. $F$'nin karakteristiği $n$'yi bölmüyorsa ve $x^n - 1$ polinomu $F$ üzerinde parçalanıyorsa, grubun tam olarak $n$ elemanı vardır.
2. $F$'nin karakteristiği $p$ ise ve $n = p^k m$, $p \nmid m$ ise, $n$. dereceden birim kökler $m$. dereceden birim köklerdir.
:::

::: proof
$x^n - 1$ polinomunun $F$ içindeki kökleri en çok $n$ tanedir, bu yüzden $F^\times$ içinde sonlu bir alt grup oluştururlar. Bu grup @prop:fab-field-cyclic gereğince devirlidir. Mertebesine $m$, bir üretecine $g$ deyin. O zaman $g$'nin mertebesi $m$'dir ve $g^n = 1$ olur, yani $m \mid n$.

1. $x^n - 1$ polinomunun türevi $nx^{n-1}$'dir ve $F$ içinde $n \neq 0$'dır. Türevin olası tek kökü 0'dır ve 0, $x^n - 1$ polinomunun kökü değildir. @thm:sepn-multiple-root gereğince $x^n - 1$ katlı kök içermez. Polinom $F$ üzerinde parçalandığı için $F$ içinde $n$ farklı kökü vardır.
2. Frobenius dönüşümü sayesinde $F[x]$ içinde $x^n - 1 = (x^m - 1)^{p^k}$ olur. Bu yüzden $a^n = 1$ eşitliği, ancak ve ancak $a^m = 1$ ise sağlanır.
:::

::: lean prop:cycl-roots-cyclic
:::

$\mathbb{C}$ içinde grup $\zeta_n = e^{2\pi i/n}$ ile üretilir ve elemanları $0 \leq k < n$ için $\zeta_n^k$ kuvvetleridir. $\mathbb{F}_{13}$ içinde on ikinci dereceden birim kökler sıfırdan farklı on iki elemanın hepsidir ve 2 bunları üretir. $\mathbb{F}_{13}$ içinde dördüncü dereceden birim kökler $1, 5, 12, 8$'dir, yani 5'in kuvvetleridir. $\mathbb{R}$ içinde yalnızca $1$ ve $-1$ birim köktür, çünkü $n \geq 3$ için $x^n - 1$ polinomu $\mathbb{R}$ üzerinde parçalanmaz.

## İlkel birim kökler

Bir $n$. dereceden birim kök $\zeta$, $F^\times$ içindeki mertebesi tam olarak $n$ ise [[primitive-root-of-unity|ilkel]] $n$. dereceden birim köktür. O zaman $1, \zeta, \dots, \zeta^{n-1}$ farklıdır ve bunlar $F$ içindeki bütün $n$. dereceden birim köklerdir.

Karakteristiğin $n$'yi bölmediğini ve $x^n - 1$ polinomunun $F$ üzerinde parçalandığını varsayın. $n$. dereceden köklerin grubu $n$ mertebeli devirli bir gruptur. @cor:cos-generators gereğince bu grubun $\varphi(n)$ üreteci vardır, yani $F$ içinde tam olarak $\varphi(n)$ tane ilkel $n$. dereceden birim kök bulunur. $\zeta$ bunlardan biriyse diğerleri $\gcd(a, n) = 1$ olan $\zeta^a$ elemanlarıdır.

::: pitfall pit:cycl-char-p (Karakteristik p iken ilkel p. dereceden birim kök yoktur)
Karakteristik $p$ iken $x^p - 1$ polinomu $(x - 1)^p$'ye eşittir, bu yüzden tek kökü 1'dir. Karakteristiği $p$ olan bir cisimde ilkel $p$. dereceden birim kök yoktur. $\varphi(n)$ sayımı için $p \nmid n$ gerekir.
:::

Her $n$. dereceden birim kök $a$'nın bir mertebesi $d$ vardır ve $d$, $n$'yi böler. O zaman $a$ ilkel bir $d$. dereceden birim köktür. Böylece $n$. dereceden birim kökler, $n$'nin her böleni $d$ için bir tane olmak üzere sınıflara ayrılır. $\mathbb{C}$ içinde $n = 12$ için sınıfların eleman sayıları $\varphi(1), \varphi(2), \varphi(3), \varphi(4), \varphi(6), \varphi(12) = 1, 1, 2, 2, 2, 4$'tür. Toplamları 12'dir, tıpkı @prop:cos-phi-sum önermesinin dediği gibi.

## Siklotomik cisimler

::: definition def:cycl-cyclotomic-field (Siklotomik cisim)
$n \geq 1$ ve $\zeta_n = e^{2\pi i/n}$ olsun. $n$ düzeyindeki **siklotomik cisim** (cyclotomic field), $\mathbb{Q}(\zeta_n) \subset \mathbb{C}$ cismidir.
:::

::: lean def:cycl-cyclotomic-field
:::

Ad “çemberi bölen” anlamına gelir, çünkü $\zeta_n^k$ kökleri birim çemberi $n$ eşit yaya böler. $x^n - 1$ polinomunun her kökü $\zeta_n$'nin bir kuvvetidir, bu yüzden $\mathbb{Q}(\zeta_n)$, $x^n - 1$ polinomunun $\mathbb{Q}$ üzerindeki parçalanma cismidir. $x^n - 1$ ayrılabilir bir polinomdur, bu yüzden @thm:ftgt-galois-equiv gereğince $\mathbb{Q}(\zeta_n)$, $\mathbb{Q}$ üzerinde Galois'dır. Herhangi bir ilkel $n$. dereceden kök $\zeta$ aynı cismi üretir, çünkü $\zeta_n$, $\zeta$'nın bir kuvvetidir.

::: example ex:cycl-small-fields (İlk siklotomik cisimler)
1. $\zeta_1 = 1$ ve $\zeta_2 = -1$ olduğundan $\mathbb{Q}(\zeta_1) = \mathbb{Q}(\zeta_2) = \mathbb{Q}$.
2. $\zeta_3 = (-1 + \sqrt{-3})/2$ olduğundan $\mathbb{Q}(\zeta_3) = \mathbb{Q}(\sqrt{-3})$.
3. $\zeta_4 = i$ olduğundan $\mathbb{Q}(\zeta_4) = \mathbb{Q}(i)$.
4. $\zeta_6 = -\zeta_3^2$ ve $\zeta_3 = \zeta_6^2$ olduğundan $\mathbb{Q}(\zeta_6) = \mathbb{Q}(\zeta_3)$. Genel olarak tek sayı olan $n$ için $-\zeta_n$ ilkel bir $2n$. dereceden birim köktür, bu yüzden $\mathbb{Q}(\zeta_{2n}) = \mathbb{Q}(\zeta_n)$.
5. $\zeta_8 = (1 + i)/\sqrt 2$. Böylece $\zeta_8 + \zeta_8^{-1} = \sqrt 2$ ve $\zeta_8^2 = i$ olur, yani $\mathbb{Q}(\zeta_8) = \mathbb{Q}(i, \sqrt 2)$.
:::

Örnekteki dereceler 1, 2, 2, 2 ve 4'tür ve her durumda derece $\varphi(n)$'dir. @sec:cycl-irreducible, her $n$ için $[\mathbb{Q}(\zeta_n) : \mathbb{Q}] = \varphi(n)$ olduğunu ispatlar.

::: check chk:cycl-roots
1. $\mathbb{C}$ içindeki ilkel sekizinci dereceden birim kökleri ve $\mathbb{F}_{13}$ içindeki ilkel dördüncü dereceden birim kökleri listeleyin.
2. $\mathbb{F}_{17}$ cismi $n = 8$, $n = 12$ ve $n = 17$ için kaç tane $n$. dereceden birim kök içerir?
3. $\mathbb{Q}(\zeta_{10}) = \mathbb{Q}(\zeta_5)$ olduğunu gösterin.
:::
