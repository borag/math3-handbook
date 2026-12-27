---
title: "Borsuk-Ulam teoremi"
source: content/G5-algebraic-topology/10-cup-products/06-cup-borsuk-ulam.md
source_hash: "b4b057be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her anda, yeryüzünde sıcaklığın ve basıncın aynı olduğu karşıt iki nokta vardır. Bu, Borsuk'un $S^n$'den $\mathbb{R}^n$'ye dönüşümler hakkındaki bir teoreminin $n = 2$ durumudur. İspatı, Kısım 10.5'in $H^n(\mathbb{R}P^n; \mathbb{Z}/2)$'de $\alpha^n \ne 0$ olduğu olgusunu kullanır.

Bütün $x$'ler için $g(-x) = -g(x)$ ise, yani antipodal dönüşümlerle değişmeli ise bir $g \colon S^n \to S^m$ dönüşümüne tek dönüşüm denir.

::: theorem thm:cup-borsuk-ulam (Borsuk-Ulam teoremi) {lean="none: Mathlib has no Borsuk-Ulam theorem"}
$n \ge 1$ olsun.

1. Hiçbir $S^n \to S^{n-1}$ dönüşümü tek dönüşüm değildir.
2. Her $f \colon S^n \to \mathbb{R}^n$ dönüşümü için $f(x) = f(-x)$ olan bir $x$ noktası vardır.
:::

**Borsuk-Ulam teoremi** (Borsuk-Ulam theorem) adı, madde 1'den çıkan madde 2 için kullanılır. @fig:cup-borsuk-ulam içinde dönüşüm, küre üzerindeki sıcaklık ve basınç ikilisidir.

::: figure fig:cup-borsuk-ulam {fig=g5-cup-borsuk-ulam width=0.9}
Bir $f \colon S^2 \to \mathbb{R}^2$ dönüşümü ve $f(x) = f(-x)$ olan bir $x$ ve $-x$ antipodal nokta ikilisi. Küre üzerindeki iki eğri, $f(x) - f(-x)$'in birinci ve ikinci koordinatının $0$ olduğu kümelerdir. İkisi de $x \mapsto -x$ altında simetriktir ve böyle bir ikilide kesişirler.
:::

## Projektif uzayların indüklenmiş dönüşümü

$k \ge 1$ için $\pi \colon S^k \to \mathbb{R}P^k$ bölüm dönüşümü, yani derecesi $2$ olan bir örtü olsun. $\alpha_k$, $H^1(\mathbb{R}P^k; \mathbb{Z}/2) \cong \mathbb{Z}/2$'yi üretsin. @prop:coh-h1-hom gereğince bu, sıfırdan farklı bir $\pi_1(\mathbb{R}P^k) \to \mathbb{Z}/2$ homomorfizmasıdır. @prop:covr-injective ve @prop:covr-sheets gereğince, $S^k$'ye yükseltmeleri kapalı olan ilmekler, indeksi $2$ olan bir alt grup oluşturur. Bu alt grup üzerinde $0$, dışında $1$ olan fonksiyon sıfırdan farklı bir homomorfizmadır ve böyle tek homomorfizmadır. Demek ki
$$ \alpha_k (\ell) = \begin{cases} 0 & \text{eğer } \ell \text{'nin } S^k \text{'ye yükseltmesi kapalı bir ilmekse,} \\ 1 & \text{eğer bir noktadan antipoduna gidiyorsa.} \end{cases} $$ {#eq:cup-alpha-loop}

::: lemma lem:cup-odd-map (Tek dönüşümler bir dereceli sınıfı korur) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$n, m \ge 1$ olmak üzere $g \colon S^n \to S^m$ tek dönüşüm olsun. O zaman $g$, $\bar{g} \pi = \pi g$ olan bir $\bar{g} \colon \mathbb{R}P^n \to \mathbb{R}P^m$ dönüşümü indükler ve $\bar{g}^* \alpha_m = \alpha_n$'dir.
:::

::: proof
$\pi g$ dönüşümü $x$ ve $-x$'te aynı değeri alır, dolayısıyla $\mathbb{R}P^n$ bölüm uzayı üzerinden çarpanlara ayrılır. $\omega$, $S^n$'de $x$'ten $-x$'e bir yol olsun. $\pi \omega$ görüntüsü, $\alpha_n(\pi \omega) = 1$ olan bir ilmektir. $\bar{g} \pi \omega = \pi g \omega$ ilmeğinin, $g(x)$'ten $g(-x) = -g(x)$'e giden $g \omega$ yükseltmesi vardır. Demek ki $\bar{g}^* \alpha_m$, $\pi \omega$ üzerinde $1$'dir ve @eq:cup-alpha-loop gereğince $\alpha_n$'dir.
:::

::: proof (@thm:cup-borsuk-ulam ispatı)
*Madde 1.* $n = 1$ için bir $S^1 \to S^0 = \{ \pm 1 \}$ tek dönüşümü iki değeri de alır, oysa $S^1$ bağlantılıdır. $n \ge 2$ olsun ve $g \colon S^n \to S^{n-1}$ tek dönüşüm olsun. @lem:cup-odd-map gereğince $\bar{g}^* \alpha_{n-1} = \alpha_n$'dir. O zaman
$$ \alpha_n^{\, n} = \bar{g}^* (\alpha_{n-1}^{\, n}) = 0 , $$
çünkü $\alpha_{n-1}^{\, n}$, $H^n(\mathbb{R}P^{n-1}; \mathbb{Z}/2) = 0$'dadır. Bu, @thm:cup-projective ile çelişir.

*Madde 2.* Bütün $x$'ler için $f(x) \ne f(-x)$ olduğunu varsayın. O zaman
$$ g(x) = \frac{f(x) - f(-x)}{| f(x) - f(-x) |} $$
bir $S^n \to S^{n-1}$ dönüşümüdür ve $g(-x) = -g(x)$'tir. Bu, madde 1 ile çelişir.
:::

$n = 1$ için madde 2, $f(x) - f(-x)$'e uygulanan ara değer teoreminden çıkar, $n = 2$ için ise @thm:fgrp-borsuk-ulam-two teoremidir. Madde 2 gereğince $\mathbb{R}^n$'nin hiçbir alt kümesi $S^n$'ye homeomorf değildir.

## Jambonlu sandviç teoremi

$A \subseteq \mathbb{R}^n$ sınırlı ve Lebesgue ölçülebilir bir küme olsun. Sınırı $L$ olan iki kapalı yarı uzayın $A$ ile kesişimlerinin hacmi aynı ise, bir $L$ afin hiperdüzlemi $A$'yı ikiye böler.

::: corollary cor:cup-ham-sandwich (Jambonlu sandviç teoremi) {lean="none: the proof needs the Borsuk-Ulam theorem, which Mathlib does not have"}
$A_1, \ldots, A_n$, $\mathbb{R}^n$'de sınırlı ölçülebilir kümeler olsun. O zaman bir afin hiperdüzlem $A_i$'lerin her birini ikiye böler.
:::

::: proof
$u = (u_0, u') \in S^n \subseteq \mathbb{R} \times \mathbb{R}^n$ için $S_u = \{ x \in \mathbb{R}^n : u' \cdot x \le u_0 \}$ olsun ve $f$'yi şöyle tanımlayın:
$$ f(u) = \big( \operatorname{vol}(A_1 \cap S_u), \ldots, \operatorname{vol}(A_n \cap S_u) \big) \in \mathbb{R}^n . $$
$f$ dönüşümü süreklidir (@exr:cup-ham-sandwich). @thm:cup-borsuk-ulam gereğince $f(u) = f(-u)$ olan bir $u$ vardır. $u' \ne 0$ ise $S_u$ ve $S_{-u} = \{ u' \cdot x \ge u_0 \}$, $u' \cdot x = u_0$ hiperdüzleminin iki kapalı yarı uzayıdır. Bir hiperdüzlemin hacmi $0$'dır, dolayısıyla her $A_i$'nin her yarı uzayla kesişiminin hacmi $A_i$'nin hacminin yarısıdır. $u' = 0$ ise $u = (\pm 1, 0)$'dır ve $S_u$, $S_{-u}$'dan biri $\mathbb{R}^n$, öteki boştur. O zaman $f(u) = f(-u)$, her $\operatorname{vol}(A_i) = 0$ olmasını zorunlu kılar ve her hiperdüzlem bütün $A_i$'leri ikiye böler.
:::

$n = 3$ için kümeler iki dilim ekmek ve bir dilim jambondur ve bir bıçağın tek kesişi üçünü de ikiye böler (@fig:cup-ham-sandwich). $n = 2$ için düzlemin iki bölgesini bir doğru ikiye böler.

::: figure fig:cup-ham-sandwich {fig=g5-cup-ham-sandwich width=0.85}
Uzayda üç cisim ve bunların her birini hacimleri aynı olan iki parçaya kesen bir düzlem. Düzlem, $f(u) = f(-u)$ olan bir $u \in S^3$ noktasından gelir.
:::

::: check chk:cup-borsuk-ulam
1. $f(x, y) = x^2 + y$ için $f(x) = f(-x)$ olan bütün $x \in S^1$ noktalarını bulun.
2. Bir $S^{n-1} \to S^n$ tek dönüşümü verin. Bu neden @thm:cup-borsuk-ulam ile çelişmez?
3. Bütün $x$'ler için $f(x) \ne f(-x)$ olan bir $f \colon S^2 \to \mathbb{R}^3$ dönüşümü var mıdır?
:::
