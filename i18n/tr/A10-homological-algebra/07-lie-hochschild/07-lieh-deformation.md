---
title: "Deformasyonlar"
source: content/A10-homological-algebra/07-lie-hochschild/07-lieh-deformation.md
source_hash: "fd72d04c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Karesi sıfır olan genişlemeler

$A$, $k$ üzerinde bir cebir ve $M$ bir $A$-çift modülü olsun. Bir $E$ cebiri, çekirdeği $M \cdot M = 0$ koşulunu sağlayan $M$ olan örten bir $p\colon E \to A$ homomorfizmasıyla birlikte verilsin ve $e \in E$ ile $m \in M$ için $p(e)m = em$ ve $mp(e) = me$ olsun. Buna $A$'nın $M$ ile bir **karesi sıfır olan genişleme**si (square zero extension) denir. Denklik, $M$ üzerinde ve $A$ üzerinde birim dönüşüm olan bir izomorfizmadır. Bir $s\colon A \to E$ cebir homomorfizması için $ps = 1$ ise genişleme *parçalanır*.

::: theorem thm:lieh-square-zero (Karesi sıfır olan genişlemeler ve $HH^2$) {lean="none: the statement uses Hochschild cohomology, which Mathlib does not have"}
$p$'nin doğrusal bir $s$ kesitini seçin ve $f(a, b) = s(a)s(b) - s(ab) \in M$ koyun. $E \mapsto [f]$ dönüşümü, $A$'nın $M$ ile karesi sıfır olan genişlemelerinin denklik sınıflarından $HH^2(A, M)$'ye birebir örten bir dönüşümdür. Bir genişleme ancak ve ancak sınıfı $0$ ise parçalanır.
:::

::: proof
Çift doğrusal bir $f\colon A \times A \to M$ için $M \oplus A$ üzerinde şu çarpımı alın:
$$ (m, a)(n, b) = (mb + an + f(a, b), \, ab) . $$ {#eq:lieh-product}
$\big((m, a)(n, b)\big)(l, c) - (m, a)\big((n, b)(l, c)\big)$'de $m, n, l$'li terimler birbirini götürür ve $M$'de geriye kalan şudur:
$$ f(a, b)c + f(ab, c) - a f(b, c) - f(a, bc) = -(bf)(a, b, c) . $$ {#eq:lieh-associator}
Demek ki çarpım ancak ve ancak $bf = 0$ ise birleşmelidir. Bu durumda $(1, 1, a)$ ve $(a, 1, 1)$'deki $bf = 0$ eşitliği $f(1, a) = f(1, 1)a$ ve $f(a, 1) = af(1, 1)$ verir, dolayısıyla $(-f(1, 1), 1)$ bir birim elemandır. Böylece karesi sıfır olan bir $E_f$ genişlemesi elde ederiz.

Gerisi @thm:lieh-extensions teoremindeki gibidir. Bir $s$ kesiti, $E$'nin $E_f$ ile bir izomorfizmasını verir. Başka bir $s + h$ kesiti
$$ f'(a, b) = f(a, b) + a h(b) - h(ab) + h(a) b , $$
verir, çünkü $h(a)h(b) = 0$'dır. Bu, $f + bh$'dir. $f' = f + bh$ olan iki genişleme denktir. Genişleme ancak ve ancak bir kesit için $f = 0$ ise parçalanır, çünkü o zaman $s(1)$, $E_0$'ın $(0, 1)$ birim elemanıdır.
:::

## Bir parametreye bağlı çarpımlar

::: definition def:lieh-deformation (Deformasyon) {lean="none: Mathlib has no first order deformations of an algebra"}
$A[t]/(t^2) = A \oplus At$ üzerinde, $k[t]/(t^2)$ üzerinde çift doğrusal olan ve $t$ modülünde $A$'nın çarpımı olan birleşmeli bir çarpıma $A$'nın bir **birinci mertebeden deformasyon**u (first order deformation) denir. $t$ modülünde birim dönüşüm olan, $k[t]/(t^2)$-doğrusal ve birebir örten bir $A[t]/(t^2) \to A[t]/(t^2)$ dönüşümü bir çarpımı ötekine taşıyorsa bu ikisi *denk*tir. Aynı biçimde bir *formel deformasyon*, $A[[t]]$ kuvvet serileri üzerinde, $k[[t]]$ üzerinde bir çarpımdır.
:::

$k[t]/(t^2)$ üzerinde çift doğrusal bir çarpım, $A$ üzerindeki değerleriyle bilinir. Bunlar @eq:lieh-opening içindeki gibi $a \ast b = ab + t\,m_1(a, b)$'dir.

::: theorem thm:lieh-deformation (Birinci mertebeden deformasyonlar ve $HH^2$) {lean="none: the statement uses Hochschild cohomology, which Mathlib does not have"}
$\ast$'ı $m_1$'in sınıfına götüren dönüşüm, $A$'nın birinci mertebeden deformasyonlarının denklik sınıflarından $HH^2(A)$'ya birebir örten bir dönüşümdür.
:::

::: proof
@eq:lieh-opening-cocycle gereğince çarpım ancak ve ancak $bm_1 = 0$ ise birleşmelidir. Bir denklik, $\varphi_1\colon A \to A$ doğrusal bir dönüşüm olmak üzere $\varphi(a) = a + t\varphi_1(a)$ biçimindedir. $\varphi$, $m_1'$'lü çarpımı $m_1$'li çarpıma taşısın. $\varphi(a \ast' b) = \varphi(a) \ast \varphi(b)$'deki $t$ katsayısı şunu verir:
$$ m_1'(a, b) + \varphi_1(ab) = m_1(a, b) + a\varphi_1(b) + \varphi_1(a)b , $$ {#eq:lieh-equivalence}
yani $b$ diferansiyeliyle $m_1' = m_1 + b\varphi_1$'dir.
:::

::: example ex:lieh-opening-answer (Açılıştaki soru)
$A = k[x]/(x^2)$ için $\ast$, $x \ast x = t$ olan çarpım olsun. Açılış, bunun $m_1$'inin bir kosınır olmadığını gösterdi. Demek ki $HH^2(A)$'daki sınıfı $0$ değildir. @fig:lieh-table cebirlerin tablolarını gösterir. $A = M_2(k)$ için @thm:lieh-separable ve @ex:lieh-separable gereğince $HH^2(A) = 0$'dır. Demek ki $M_2(k)$'nin birinci mertebeden her deformasyonu, $m_1 = 0$ olan deformasyona denktir.
:::

::: figure fig:lieh-table {fig=a10-lieh-table width=0.95}
$k[x]/(x^2)$'nin, onun $x^2 = t$ olan deformasyonunun ve, $k$'de $2 \neq 0$ iken, $1$ ve $x = (1, -1)$ tabanında $k \times k$'nin çarpım tabloları.
:::

## Engeller

$A[t]/(t^{n+1})$ üzerindeki bir $\ast$ çarpımının $m_1, \dots, m_n$ dönüşümleriyle birleşmeli olduğunu varsayın. Aynı formülü $t^{n+2}$ modülünde okuyun. O zaman $(a \ast b) \ast c - a \ast (b \ast c)$ *birleştiricisi* $t^{n+1}o(a, b, c)$'dir; burada
$$ o(a, b, c) = \sum_{i=1}^{n} \big( m_i(m_{n+1-i}(a, b), c) - m_i(a, m_{n+1-i}(b, c)) \big) . $$ {#eq:lieh-obstruction}

::: theorem thm:lieh-obstruction (Engel sınıfı) {lean="none: the statement uses Hochschild cohomology, which Mathlib does not have"}
$o$ dönüşümü $C^3(A, A)$'da bir koçevrimdir. Çift doğrusal bir $m_{n+1}$ dönüşümü, ancak ve ancak $bm_{n+1} = o$ ise $\ast + t^{n+1}m_{n+1}$'i $t^{n+2}$ modülünde birleşmeli yapar. Demek ki deformasyon ancak ve ancak $[o] \in HH^3(A)$ sınıfı $0$ ise $A[t]/(t^{n+2})$'ye genişler; bu sınıfa **engel sınıfı** (obstruction class) denir.
:::

::: proof
$\operatorname{as}(a, b, c) = (a \ast b) \ast c - a \ast (b \ast c)$ yazın. Her çift doğrusal çarpım için
$$ \begin{aligned} & a \ast \operatorname{as}(b, c, d) - \operatorname{as}(a \ast b, c, d) + \operatorname{as}(a, b \ast c, d) \\ & \quad - \operatorname{as}(a, b, c \ast d) + \operatorname{as}(a, b, c) \ast d = 0 , \end{aligned} $$ {#eq:lieh-pentagon}
olur, çünkü $a, b, c, d$'nin beş çarpımından her biri, zıt işaretlerle iki kez gelir (@fig:lieh-associativity). Burada $\operatorname{as} = t^{n+1}o$ ve $t^{n+2} = 0$'dır. Demek ki @eq:lieh-pentagon içinde yalnızca $A$'nın çarpımı önemlidir ve sol taraf $t^{n+1}(bo)(a, b, c, d)$'dir. Buradan $bo = 0$ çıkar. $f = m_{n+1}$ ile @eq:lieh-associator gereğince yeni terim, birleştiriciyi $-t^{n+1}bm_{n+1}$ kadar değiştirir.
:::

::: figure fig:lieh-associativity {fig=a10-lieh-associativity width=0.85}
Dört elemanın beş çarpımı. Beşgenin her kenarı birleşme yasasının tek bir kullanımıdır ve etiketi, yasadan sapmayı ölçen birleştiricidir. Beşgenin çevresindeki, işaretlerle alınan toplam @eq:lieh-pentagon eşitliğidir.
:::

::: corollary cor:lieh-rigid (Katı cebirler) {lean="none: the statement uses Hochschild cohomology, which Mathlib does not have"}
$HH^2(A) = 0$ ise $A$'nın her formel deformasyonu, bütün $m_i = 0$ olan $A[[t]]$ çarpımına denktir. $HH^3(A) = 0$ ise birinci mertebeden her deformasyon bir formel deformasyona genişler.
:::

::: proof
İkinci iddia, $t$'nin kuvvetleri birbiri ardına alınarak @thm:lieh-obstruction teoreminden çıkar. Birincisi için $m_1 = \dots = m_{n-1} = 0$ olsun. Birleşme yasasındaki $t^n$ katsayısı $bm_n = 0$ verir, dolayısıyla doğrusal bir $\psi$ dönüşümü için $m_n = b\psi$'dir. @eq:lieh-equivalence içindeki gibi, birebir örten $a \mapsto a + t^n\psi(a)$ dönüşümü çarpımı, $m_1 = \dots = m_n = 0$ olan bir çarpıma taşır. Bu birebir örten dönüşümlerin $n = 1, 2, \dots$ için bileşkesinde her katsayı için yalnızca sonlu sayıda dönüşüm önemlidir, dolayısıyla bileşke vardır.
:::

Demek ki $M_2(k)$ yerinden oynamaz ve hiçbir ayrılabilir cebir oynamaz.

## Wedderburn esas teoremi

$A$, $k$ üzerinde sonlu boyutlu olsun ve Jacobson radikali $J = \operatorname{rad} A$ olsun. O zaman $J$ nilpotenttir (@thm:jrad-artinian-nilpotent) ve $A/J$ yarı basittir.

::: theorem thm:lieh-wedderburn (Wedderburn esas teoremi) {lean="none: the proof needs Wedderburn's principal theorem, which Mathlib does not have"}
$A$, $A/J$'si ayrılabilir olan sonlu boyutlu bir cebir olsun. O zaman $A$'nın, vektör uzayları olarak $A = S \oplus J$ olan bir $S$ alt cebiri vardır. Demek ki $S \cong A/J$'dir.
:::

::: proof
$S_0 = A/J$ koyun. $J$ modülünde birim dönüşüm olan $\sigma_n\colon S_0 \to A/J^n$ cebir homomorfizmaları bulacağız. $\sigma_1 = 1$ alın. $n \geq 1$ olmak üzere $\sigma_n$ verilmiş olsun ve şunu koyun:
$$ E = \{(e, x) \in A/J^{n+1} \times S_0 : e \text{ ve } \sigma_n(x) \text{ şurada uyuşur: } A/J^n\} . $$
$E \to S_0$ izdüşümü örtendir. Çekirdeği $M = J^n/J^{n+1}$'dir ve $2n \geq n + 1$ olduğundan $M \cdot M = 0$'dır. Demek ki $E$, $S_0$'ın karesi sıfır olan bir genişlemesidir. $S_0$ ayrılabilir olduğundan $HH^2(S_0, M) = 0$'dır ve @thm:lieh-square-zero gereğince $E$ parçalanır. $S_0 \to E$ parçalanması ile ardından gelen $E \to A/J^{n+1}$, $\sigma_{n+1}$'dir (@fig:lieh-wedderburn).

$J^n = 0$ iken, $\pi\colon A \to A/J$ olmak üzere $\pi\sigma_n = 1$ olan $\sigma_n\colon S_0 \to A$ elimizdedir. $S = \sigma_n(S_0)$ alın.
:::

::: figure fig:lieh-wedderburn {fig=a10-lieh-wedderburn width=0.9}
$A/J$'nin, radikalin kuvvetleri boyunca kaldırılması. Sağa doğru her adımın çekirdeği, karesi $0$ olan $J^n/J^{n+1}$'dir. Sıradaki kesikli okun engeli, $HH^2(A/J, J^n/J^{n+1})$'de bir sınıftır ve bu grup $0$'dır.
:::

::: example ex:lieh-wedderburn (Bir seçim ve bir başarısızlık)
1. Üst üçgen $2 \times 2$ matrislerin cebirinde $J = kE_{12}$'dir. Her $c \in k$ için $1$ ve $E_{11} + cE_{12}$ elemanları, $A = S_c \oplus J$ olan bir $S_c \cong k \times k$ alt cebirini gerer. Demek ki $S$ biricik değildir.
2. $k$'nin karakteristiği $p$ olsun, $t \in k$'nin $k$'de $p$. dereceden kökü olmasın ve $A = k[x]/((x^p - t)^2)$ alın. Burada $J = (x^p - t)$'dir ve $A/J$, @ex:lieh-separable içindeki $K$ cismidir. $A = S \oplus J$ olan bir $S \cong K$ alt cebirinin, $y^p = t$ olan bir $y = x + (x^p - t)g$ elemanı vardır. Ama $p \geq 2$ olduğundan $y^p = x^p + (x^p - t)^pg^p = x^p$'dir. $A$'da $x^p \neq t$ olduğundan böyle bir $S$ yoktur.
:::

::: check chk:lieh-deformation
1. $f = 0$ ile $A \oplus M$'nin birim elemanı olan bir cebir olduğunu gösterin.
2. $m_1$, her $a, b, c$ için $m_1(m_1(a, b), c) = m_1(a, m_1(b, c))$ olan bir koçevrim olsun. $A$'nın hangi deformasyonunu verir?
3. $k$'nin birinci mertebeden bütün deformasyonlarını denklik farkıyla bulun.
:::
