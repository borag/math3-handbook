---
title: "Hom kompleksi ve tensör çarpımı"
source: content/A10-homological-algebra/01-chain-complexes/07-chcx-hom-tensor.md
source_hash: "db5967c9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hom kompleksi

Morfizmaların ve homotopilerin ortak bir yuvası vardır. $A^i \to B^{i+n}$ morfizmalarından oluşan bir aile, derecesi $n$ olan bir dönüşümdür: $n = 0$ için komplekslerin bir morfizması, $n = -1$ için bir homotopi olabilir.

::: definition def:chcx-hom-complex (Hom kompleksi)
$A$ ve $B$ bir toplamsal kategoride kompleksler olsun. $\operatorname{Hom}^\bullet(A, B)$ **Hom kompleksi** (Hom complex), değişmeli grupların şu kompleksidir:
$$ \operatorname{Hom}^n(A, B) = \prod_{i \in \mathbb{Z}} \operatorname{Hom}(A^i, B^{i+n}), \qquad d(f) = d_B f - (-1)^n f d_A \ \text{ şunun için: } f \in \operatorname{Hom}^n(A, B) . $$ {#eq:chcx-hom-complex}
:::

::: lean def:chcx-hom-complex
:::

İşaret $d^2 = 0$ olmasını sağlar: $d(d(f))$'de iki $d_B f d_A$ teriminin işaretleri terstir (@exr:chcx-signs). Bu işaret *işaret kuralına* uyar: derecesi $p$ olan bir sembol, derecesi $q$ olan bir sembolün öbür yanına geçtiğinde $(-1)^{pq}$ işareti ortaya çıkar. Diferansiyelin derecesi $1$'dir. Elemanlarla yazıldığında @eq:chcx-hom-complex şunu söyler:
$$ d(f(a)) = (df)(a) + (-1)^n f(da) . $$ {#eq:chcx-leibniz-hom}

::: theorem thm:chcx-hom-cohomology (Hom kompleksinin kohomolojisi) {lean="none: Mathlib has the Hom complex, but not the identification of its cohomology with morphisms in the homotopy category in this form"}
Bir toplamsal kategorideki bütün $A$ ve $B$ kompleksleri ve her $n$ için şunlar geçerlidir:
$$ Z^n \operatorname{Hom}^\bullet(A, B) = \operatorname{Hom}_{\mathsf{Ch}(\mathcal{A})}(A, B[n]), \qquad H^n \operatorname{Hom}^\bullet(A, B) = \operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(A, B[n]) . $$
:::

::: proof
Derecesi $n$ olan bir $f$ elemanı, $A^i \to B^{i+n} = B[n]^i$ morfizmalarından oluşan bir ailedir. $d_B f = (-1)^n f d_A$ ise, yani $(-1)^n d_B f = f d_A$ ise bir koçevrimdir. $d_{B[n]} = (-1)^n d_B$ olduğundan bu, $f\colon A \to B[n]$'nin komplekslerin bir morfizması olduğunu söyler.

$g$'nin derecesi $n - 1$ olsun; o zaman $g$, $A^i \to B[n]^{i-1}$ morfizmalarından oluşan bir ailedir. $s = (-1)^n g$ alın. O zaman
$$ d(g) = d_B g + (-1)^n g d_A = d_{B[n]} s + s d_A . $$
olur. Demek ki $n$ derecesindeki kosınırlar, $0$'a homotop olan $A \to B[n]$ morfizmalarıdır.
:::

::: example ex:chcx-hom-small (Mertebesi iki olan homotopi sınıfları)
$C$, $0$ ve $1$ derecelerinde $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ olsun. O zaman $\operatorname{Hom}^\bullet(C, C)$, $-1, 0, 1$ derecelerinde $\mathbb{Z} \to \mathbb{Z}^2 \to \mathbb{Z}$'dir ve $d(s) = (2s, 2s)$, $d(a, b) = 2a - 2b$'dir. Demek ki $H^{-1} = 0$, $H^0 = \mathbb{Z}/2$ ve $H^1 = \mathbb{Z}/2$'dir. $H^0$'ın değeri @ex:chcx-contractions örneğindeki gruptur.
:::

$0$ derecesindeki bir $M$ nesnesi için $\operatorname{Hom}^\bullet(M, B)$ kompleksi, $d_B f$ diferansiyeliyle $\operatorname{Hom}(M, B^\bullet)$'dir. $\operatorname{Hom}^\bullet(A, M)$ kompleksinin $n$ derecesindeki grubu $\operatorname{Hom}(A^{-n}, M)$, diferansiyeli $f \mapsto (-1)^{n+1} f d_A$'dır. G5 ve başka birçok kitap bu işareti yazmaz. Bu ne koçevrimleri ne de kosınırları değiştirir.

## Tensör çarpımı

::: definition def:chcx-tensor-complex (Komplekslerin tensör çarpımı) {lean="none: Mathlib has no the tensor product of complexes"}
$R$ bir halka, $A$ sağ $R$-modüllerin bir kompleksi ve $B$ sol $R$-modüllerin bir kompleksi olsun. $A \otimes_R B$ **komplekslerin tensör çarpımı** (tensor product of complexes), değişmeli grupların şu kompleksidir:
$$ (A \otimes_R B)^n = \bigoplus_{i + j = n} A^i \otimes_R B^j, \qquad d(a \otimes b) = da \otimes b + (-1)^i a \otimes db \ \text{ şunun için: } a \in A^i . $$ {#eq:chcx-tensor}
:::

Diferansiyel $b$'ye ulaşmak için $a$'nın öbür yanına geçer, dolayısıyla işaret $(-1)^i$'dir. $A$, $(S, R)$-çift modüllerin bir kompleksi ise $A \otimes_R B$ sol $S$-modüllerin bir kompleksidir. Sağ tarafta aynısı $B$ için geçerlidir. Değişmeli $R$ için iki sıra bir işaret farkıyla aynıdır: $a \otimes b \mapsto (-1)^{ij} b \otimes a$, bir $A \otimes_R B \cong B \otimes_R A$ izomorfizmasıdır (@exr:chcx-swap).

::: theorem thm:chcx-adjunction (Kompleksler için tensör-Hom eşlenikliği) {lean="none: the statement uses the tensor product of complexes, which Mathlib does not have"}
$R$ ve $S$ halkalar olsun.

1. $A$, sağ $R$-modüllerin bir kompleksi, $B$, $(R, S)$-çift modüllerin bir kompleksi ve $C$, sağ $S$-modüllerin bir kompleksi olsun. O zaman
$$ \Psi\colon \operatorname{Hom}^\bullet_S(A \otimes_R B, C) \to \operatorname{Hom}^\bullet_R(A, \operatorname{Hom}^\bullet_S(B, C)), \qquad \Psi(f)(a)(b) = f(a \otimes b), $$
komplekslerin bir izomorfizmasıdır.
2. $M$, $(S, R)$-çift modüllerin bir kompleksi, $N$, sol $R$-modüllerin bir kompleksi ve $P$, sol $S$-modüllerin bir kompleksi olsun. O zaman
$$ \Phi\colon \operatorname{Hom}^\bullet_S(M \otimes_R N, P) \to \operatorname{Hom}^\bullet_R(N, \operatorname{Hom}^\bullet_S(M, P)), \qquad \Phi(f)(y)(m) = (-1)^{|m||y|} f(m \otimes y), $$
komplekslerin bir izomorfizmasıdır. Burada $|m|$ ve $|y|$, $m$'nin $M$'deki ve $y$'nin $N$'deki dereceleridir.
:::

::: proof
Madde 1 için $f$'nin $n$ derecesini sabit tutun. Soldaki grup, $\operatorname{Hom}_S(A^i \otimes_R B^j, C^{i+j+n})$ gruplarının bütün $i$ ve $j$ üzerinden çarpımıdır. Sağdaki grup, $\operatorname{Hom}_R(A^i, \operatorname{Hom}_S(B^j, C^{i+j+n}))$ gruplarının çarpımıdır. Her çarpanda $\Psi$, modüllerin eşlenikliğidir, dolayısıyla grupların bir izomorfizmasıdır. Diferansiyeller için $a \in A^i$ olsun. O zaman $\Psi(f)(a)$'nın derecesi $n + i$'dir ve şu geçerlidir:
$$ \begin{aligned} (d\Psi(f))(a)(b) &= \bigl(d(\Psi(f)(a))\bigr)(b) - (-1)^n \Psi(f)(da)(b) \\ &= d f(a \otimes b) - (-1)^{n+i} f(a \otimes db) - (-1)^n f(da \otimes b) \\ &= d f(a \otimes b) - (-1)^n f(d(a \otimes b)) = \Psi(df)(a)(b) . \end{aligned} $$

Madde 2 için sol modülleri, karşıt halkalar üzerindeki sağ modüller olarak okuyun. @exr:chcx-swap alıştırmasının hesabı gereğince $y \otimes m \mapsto (-1)^{|m||y|} m \otimes y$ dönüşümü, $N \otimes_{R^{\mathrm{op}}} M$'den $M \otimes_R N$'ye komplekslerin bir izomorfizmasıdır. $f$'nin onunla bileşkesini alın ve madde 1'i $N$, $M$ ve $P$'ye uygulayın.
:::

Madde 1'de işaret yoktur, çünkü $f$, $a$ ve $b$'nin sırası iki tarafta da aynıdır. A6'daki biçim (@thm:hadj-adjunction) olan madde 2'de $m$ ile $y$ yer değiştirir. $0$ derecesinde @thm:chcx-hom-cohomology gereğince iki madde de homotopi kategorileri üzerindeki funktörlerin eşlenikliklerini verir.

## İki kuruluşta kaydırmalar

::: proposition prop:chcx-shift-signs (Hom kompleksinin ve tensör çarpımının kaydırılması) {lean="none: the statement uses the tensor product of complexes, which Mathlib does not have"}
Komplekslerin şu doğal izomorfizmaları vardır:

1. $\operatorname{Hom}^\bullet(A, B[1]) = \operatorname{Hom}^\bullet(A, B)[1]$, işaretsiz;
2. $A[1] \otimes_R B = (A \otimes_R B)[1]$, işaretsiz;
3. $\operatorname{Hom}^\bullet(A[1], B) \cong \operatorname{Hom}^\bullet(A, B)[-1]$, $n$ derecesinde $(-1)^n$ ile;
4. $A \otimes_R B[1] \cong (A \otimes_R B)[1]$, $A^i \otimes_R B[1]^j$ üzerinde $(-1)^i$ ile.
:::

::: proof
Gruplar her derecede aynıdır, dolayısıyla diferansiyelleri karşılaştırırız. Madde 1'de, solda derecesi $n$ olan $f$ için $d_{B[1]}f - (-1)^n f d_A = -(d_B f - (-1)^{n+1} f d_A)$'dır ve bu, $\operatorname{Hom}^\bullet(A, B)[1]$'in diferansiyelidir. Madde 2'de $a \in A^{i+1}$'in $A[1]$'deki derecesi $i$'dir ve $-da \otimes b + (-1)^i a \otimes db = -\bigl(da \otimes b + (-1)^{i+1} a \otimes db\bigr)$ olur.

Madde 3'te soldaki diferansiyel $d_B f + (-1)^n f d_A$, sağdaki $-(d_B f + (-1)^n f d_A)$'dır. Demek ki iki diferansiyel ters işaretlidir ve $(-1)^n$ onları birbirine dönüştürür. Madde 4'te soldaki diferansiyel $da \otimes b - (-1)^i a \otimes db$, sağdaki $-da \otimes b - (-1)^i a \otimes db$'dir. Birinci terim $i$'yi $1$ değiştirir, ikincisi değiştirmez. Demek ki $(-1)^i$ bir diferansiyeli ötekine dönüştürür.
:::

3 ve 4'teki işaretler kurala uyar: kaydırma $f$'nin ya da $a$'nın öbür yanına geçer.

::: check chk:chcx-hom-tensor
1. $A$ ve $B$ kompleksler ve $f \in \operatorname{Hom}^0(A, B)$ olsun. $f$ ne zaman komplekslerin bir morfizmasıdır ve ne zaman $0$'a homotoptur?
2. $C$, @ex:chcx-hom-small örneğindeki kompleks olsun. $C \otimes_{\mathbb{Z}} C$'nin $C^1 \otimes C^0$ üzerindeki ve $C^0 \otimes C^1$ üzerindeki diferansiyelini yazın.
3. $\mathbb{Z}[1]$, $-1$ derecesindeki $\mathbb{Z}$ grubu olsun. Neden, kaydırmanın işaretiyle, $\mathbb{Z}[1] \otimes_{\mathbb{Z}} C = C[1]$'dir?
:::
