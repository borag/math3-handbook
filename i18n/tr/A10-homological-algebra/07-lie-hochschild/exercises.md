---
title: "Alıştırmalar"
source: content/A10-homological-algebra/07-lie-hochschild/exercises.md
source_hash: "b5d1a423"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lieh-abelian {level=1}
$\mathfrak{g}$, $n$ boyutlu ve değişmeli olsun. Her $q$ için $\dim H^q(\mathfrak{g}, k)$'yi bulun.
:::

::: exercise exr:lieh-d-squared {level=1}
$m \in M = C^0(\mathfrak{g}, M)$ için $d^2m = 0$ olduğunu @eq:lieh-low ile ispatlayın. Parantez nerede işe karışır?
:::

::: exercise exr:lieh-center {level=1}
$HH^0(M_n(k))$'yi tanımdan hesaplayın.
:::

::: exercise exr:lieh-kxk {level=1}
$A = k \times k$ olsun; tabanı $1$ ve $e = (1, 0)$'dır. Birinci mertebeden bir deformasyonun birimi $1$ olsun. O zaman deformasyon $e \ast e = e + t(\alpha + \beta e)$ ile verilir. $e' \ast e' = e'$ olan bir $e' = e + t(\gamma + \delta e)$ bulun. Deformasyonun aşikâr olduğu sonucuna varın.
:::

::: exercise exr:lieh-commutator {level=2}
$n \geq 2$ olmak üzere, bütün $n \times n$ matrislerin Lie cebiri için ve kesin üst üçgen matrislerin Lie cebiri için $\dim H^1(\mathfrak{g}, k)$'yi hesaplayın.
:::

::: exercise exr:lieh-inner {level=2}
$D$, $M_n(k)$'nin bir türetmesi olsun. $b = \sum_i D(E_{i1})E_{1i}$ için $D(a) = ba - ab$ olduğunu gösterin. Türetmeler uzayının boyutu nedir?
:::

::: exercise exr:lieh-euler {level=2}
$\dim \mathfrak{g} \geq 1$ ve $\dim M$ sonlu olsun. $\sum_q (-1)^q\dim H^q(\mathfrak{g}, M) = 0$ olduğunu gösterin.
:::

::: exercise exr:lieh-affine {level=2}
$\mathfrak{b}$'nin, @ex:lieh-affine örneğindeki $k_1$ modülüyle, parçalanmayan bir genişlemesinin parantezlerini yazın. Parçalanmadığını doğrudan ispatlayın.
:::

::: exercise exr:lieh-trace {level=2}
İzin bir $HH_0(M_n(k)) \cong k$ izomorfizması verdiğini gösterin. Sonlu bir $G$ grubu için $\dim HH_0(k[G])$'yi bulun.
:::

::: exercise exr:lieh-product {level=2}
Her $n$ için $HH^n(A \times B) \cong HH^n(A) \oplus HH^n(B)$ olduğunu gösterin.
:::

::: exercise exr:lieh-truncated {level=3}
$m \geq 2$ olmak üzere $A = k[x]/(x^m)$ olsun. Her $n$ için $\dim HH^n(A)$'yı bulmak üzere @prop:lieh-dual-numbers önermesinin ispatını genişletin. Bu boyutların hepsi hangi cisimler için birbirine eşittir?
:::

::: exercise exr:lieh-obstructed {level=3}
$S = k[x, y, z]$ ve $m_1(a, b) = y\,\frac{\partial a}{\partial y}\frac{\partial b}{\partial z} + \frac{\partial a}{\partial x}\frac{\partial b}{\partial y}$ olsun. $m_1$'in bir koçevrim olduğunu gösterin. $ab + tm_1(a, b)$ deformasyonunun $S[t]/(t^3)$'e genişlemediğini gösterin.
:::

::: exercise exr:lieh-char-p {level=3}
$k$'nin karakteristiği $p > 2$ olsun, $V = V(p)$ olsun ve $W$, $u^p$ ve $v^p$'nin gerdiği uzay olsun. $W$'nin, $V$ $\mathfrak{sl}_2$-modülünün aşikâr bir alt modülü olduğunu ve tümleyeni olmadığını gösterin. Demek ki hangi $H^1(\mathfrak{sl}_2, M)$ grubu $0$ değildir?
:::

::: exercise exr:lieh-morita {level=3}
Her $n$ ve $r \geq 1$ için $HH^n(M_r(A)) \cong HH^n(A)$ olduğunu gösterin.
:::

::: exercise exr:lieh-poisson {level=4 source=kontsevich2003}
$S = \mathbb{R}[x_1, \dots, x_n]$ üzerinde bir *Poisson parantezi*, her değişkene göre bir türetme olan bir Lie parantezidir. $m_1 = \tfrac12\{\ ,\ \}$'nin bir koçevrim olduğunu ve bütün $\{x_i, x_j\}$'ler sabitse bu $m_1$'li bir deformasyonun var olduğunu gösterin. Kontsevich, sonlu boyutlu her Poisson manifoldunun kanonik bir deformasyon kuantizasyonu olduğunu ispatladı. Onun teoremi $m_1$'in engelleri hakkında ne söyler?
:::

::: exercise exr:lieh-happel {level=4 source=buchweitzgreenmadsensolberg2005}
$q \in k$, $0$'dan farklı olsun ve birim kök olmasın. $A$'nın üreteçleri $x, y$, bağıntıları $x^2 = y^2 = 0$ ve $xy = -qyx$ olsun. $\dim A = 4$ olduğunu, $A$'nın global boyutunun sonsuz olduğunu ve $\dim HH^0(A) = 2$ olduğunu gösterin. Happel, yeterince büyük her $n$ için $HH^n(A) = 0$ olan sonlu boyutlu bir cebirin global boyutunun sonlu olup olmadığını sordu. Atıf yapılan makalenin cevabı hayırdır. Oradaki örneği $A$ ile karşılaştırın.
:::

::: exercise exr:lieh-nilpotent {level=2 compute=true}
$4$ boyutlu nilpotent Lie cebirleri şunlardır: değişmeli olan, $\mathfrak{h} \oplus k$ ve tabanı $x, y, z, w$, parantezleri $[x, y] = z$, $[x, z] = w$ olan. Üçü için de $\dim H^q(\mathfrak{g}, k)$'yi @alg:lieh-ce ile, $\mathbb{Q}$ üzerinde ve $p = 2, 3, 5$ için $\mathbb{F}_p$ üzerinde hesaplayın. Hangi simetriyi görüyorsunuz?
:::

::: exercise exr:lieh-lean {level=2 lean=true}
Mathlib'de bir Lie modülünün değişmezleri `LieModule.maxTrivSubmodule` olarak vardır. Lie modüllerinin bir homomorfizmasının değişmezleri değişmezlere gönderdiğini Lean'de ispatlayın.
:::

::: lean exr:lieh-lean
:::
