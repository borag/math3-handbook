---
title: "Matris gruplarından Lie cebirleri"
source: content/A9-lie-algebras/01-lie-algebras/08-lalg-matrix-groups.md
source_hash: "789c8c57"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, Kısım 1.1'deki resmi kesinleştirir. Birim elemandan geçen $e^{tX}$ eğrilerinin teğet vektörleri $X$'tir ve bu teğet vektörler Kısım 1.3'ün klasik Lie cebirlerini oluşturur.

## Matris gruplarındaki eğriler

$GL_n(\mathbb{R})$ tersinir matrislerini, determinantı $1$ olan $SL_n(\mathbb{R})$ matrislerini, $g^{\mathsf T} g = I$ olan $O_n$ ortogonal matrislerini ve $O_3$ içindeki $SO(3)$ dönmelerini kullanırız. Ayrıca A2'nin, $g^{\mathsf T} J_n g = J_n$ olan $Sp_{2n}(\mathbb{R})$ simplektik grubunu kullanırız.

@def:matrix-exponential tanımındaki matris üsteli bu gruplarda eğriler verir. $e^{tX}$'in elemanları, $t$'nin, bütün $t$ için yakınsayan kuvvet serileridir. $e^{tX}$'in türevi $X e^{tX}$'tir ve $e^{tX} e^{-tX} = I$'dır (@thm:linear-ode). Demek ki $t \mapsto e^{tX}$, $GL_n(\mathbb{R})$ içinde, $t = 0$'daki değeri $I$, teğet vektörü $X$ olan bir eğridir. Ayrıca $(e^{X})^{\mathsf T} = e^{X^{\mathsf T}}$'dir.

$X \in \mathfrak{so}_n$ ise $X^{\mathsf T} = -X$ ve $(e^{tX})^{\mathsf T} = e^{-tX} = (e^{tX})^{-1}$'dir. Demek ki $e^{tX} \in O_n$'dir. $X \in \mathfrak{sp}_{2n}$ ise $X^{\mathsf T} J_n = J_n(-X)$'tir. Tümevarım $(X^{\mathsf T})^k J_n = J_n (-X)^k$ verir ve seriyi toplamak $e^{tX^{\mathsf T}} J_n = J_n e^{-tX}$ verir. Demek ki $(e^{tX})^{\mathsf T} J_n e^{tX} = J_n e^{-tX} e^{tX} = J_n$ ve $e^{tX} \in Sp_{2n}(\mathbb{R})$ olur.

::: proposition prop:lalg-det-exp (Bir üstelin determinantı) {lean="none: the proof triangularizes the matrix over ℂ and takes the exponential of a triangular matrix; the proof is long"}
Her gerçek ya da karmaşık $n \times n$ matris $X$ için $\det e^{X} = e^{\operatorname{tr} X}$'tir.
:::

::: proof
$\mathbb{C}$ üzerinde @thm:inv-triangularization gereğince $X = PTP^{-1}$'dir; burada $T$ üst üçgendir ve köşegeninde $\lambda_1, \dots, \lambda_n$ özdeğerleri vardır. @thm:exp-diagonal teoreminin argümanı, köşegen matrisin yerinde $T$ olmak üzere, $e^{X} = Pe^{T}P^{-1}$ verir. $T^k$ üst üçgen ve köşegen elemanları $\lambda_i^k$ olduğundan, $e^{T}$ de üst üçgendir ve köşegen elemanları $e^{\lambda_i}$'dir. @prop:triangular-det gereğince $\det e^{X} = \det e^{T} = e^{\lambda_1 + \dots + \lambda_n} = e^{\operatorname{tr} X}$ olur, çünkü benzer matrislerin determinantları aynıdır ve izleri aynıdır.
:::

Demek ki $\det e^{tX} = e^{t \operatorname{tr} X}$'tir ve $X \in \mathfrak{sl}_n$ olan $e^{tX}$ eğrileri $SL_n(\mathbb{R})$ içinde kalır.

::: example ex:lalg-exp-sl2 ($SL_2$'deki eğriler)
@eq:lalg-efh ile verilen taban için $e^2 = 0$, $e^{te} = I + te$ verir; bu, satırları $(1, t)$ ve $(0, 1)$ olan kaymadır. $h$ köşegen matrisi $e^{th} = \operatorname{diag}(e^{t}, e^{-t})$ verir. Her ikisinin de determinantı $1$'dir. İzi $0$'dan farklı bir matris için, satırları $(1, 1)$ ve $(0, 2)$ olan $X$'i alın. Özdeğerleri $1$ ve $2$'dir ve $e^{X}$'in satırları $(e, e^2 - e)$ ve $(0, e^2)$'dir; burada elemanlardaki $e$, Euler sayısıdır. Determinantı $e^3 = e^{\operatorname{tr} X}$'tir.
:::

## Birim elemandaki teğet vektörler

Tersine, $g(t)$, $g(0) = I$ olan türevlenebilir bir matris eğrisi olsun ve $X = g'(0)$ koyun. Çarpım kuralı, çarpanların sırası korunmak üzere, matris fonksiyonları için geçerlidir.

1. Bütün $t$ için $g(t) \in O_n$ ise, $g(t)^{\mathsf T} g(t) = I$ eşitliğinin $t = 0$'daki türevi $X^{\mathsf T} + X = 0$'dır. Demek ki $X \in \mathfrak{so}_n$'dir.
2. Bütün $t$ için $g(t) \in Sp_{2n}(\mathbb{R})$ ise, $g(t)^{\mathsf T} J_n g(t) = J_n$ eşitliğinin $t = 0$'daki türevi $X^{\mathsf T} J_n + J_n X = 0$'dır. Demek ki $X \in \mathfrak{sp}_{2n}$'dir.
3. Bütün $t$ için $g(t) \in SL_n(\mathbb{R})$ ise, $\det g(t)$'yi $\sigma$ permütasyonları üzerinden $\operatorname{sgn}(\sigma) \prod_i g_{i\sigma(i)}(t)$'nin toplamı olarak yazın. $\sigma \ne \mathrm{id}$ için çarpımın $t = 0$'da sıfır olan iki çarpanı vardır, dolayısıyla oradaki türevi $0$'dır. Köşegen elemanlarının çarpımının $0$'daki türevi $\operatorname{tr} X$'tir. Demek ki $0 = (\det g)'(0) = \operatorname{tr} X$ ve $X \in \mathfrak{sl}_n$ olur.

$e^{tX}$ eğrileriyle birlikte, $O_n$, $SL_n(\mathbb{R})$ ve $Sp_{2n}(\mathbb{R})$'nin $I$'daki teğet vektörleri tam olarak $\mathfrak{so}_n$, $\mathfrak{sl}_n(\mathbb{R})$ ve $\mathfrak{sp}_{2n}(\mathbb{R})$'dir, $GL_n(\mathbb{R})$'ninkiler ise $\mathfrak{gl}_n(\mathbb{R})$'nin tümüdür. $X \in \mathfrak{so}_3$ için $\det e^{tX} = e^{t \operatorname{tr} X} = 1$'dir, dolayısıyla $SO(3)$'ün teğet vektörleri $O_3$'ünkilerle aynıdır (@fig:lalg-tangent).

::: figure fig:lalg-tangent {fig=a9-lalg-tangent width=0.8}
$SL_2(\mathbb{R})$'nin, satırları $(1 + a, b)$ ve $(b, 1 + d)$ olan simetrik matrisleri $(1 + a)(1 + d) - b^2 = 1$ yüzeyini oluşturur. Yüzeyin $I$'daki, yani orijindeki teğet düzlemi $a + d = 0$'dır. $e^{th}$ eğrisi yüzeyin üzerindedir ve $h$'nin doğrusuna teğettir.
:::

## Grup komütatörü

::: proposition prop:lalg-group-commutator (Grup komütatörü) {lean="none: an expansion of exponentials to second order; the analysis of the error terms is long"}
$X$ ve $Y$ gerçek $n \times n$ matrisler olsun ve $C(t) = e^{tX} e^{tY} e^{-tX} e^{-tY}$ koyun. O zaman
$$ C(t) = I + t^2 [X, Y] + t^3 R(t) , $$ {#eq:lalg-group-commutator}
burada $R(t)$'nin her elemanı, $t$'nin, bütün $t$ için yakınsayan bir kuvvet serisidir. Özellikle $R(t)$, $|t| \le 1$ için sınırlıdır.
:::

::: proof
Dört çarpanın her elemanı, $t$'nin, bütün $t$ için yakınsayan bir kuvvet serisidir ve @prop:ps-product gereğince çarpımın her elemanı da öyledir. Demek ki bazı $C_k$ matrisleri için $C(t) = \sum_{k \ge 0} t^k C_k$'dir. $m = 1, 2, 3, 4$ için dört çarpanı, $A_1 = X$, $A_2 = Y$, $A_3 = -X$ ve $A_4 = -Y$ olmak üzere, $I + tA_m + \frac12 t^2 A_m^2 + \dots$ olarak yazın. O zaman $C_0 = I$ ve $C_1 = A_1 + A_2 + A_3 + A_4 = 0$'dır. Derecesi $2$ olan terim bir çarpanın $t^2$ kısmını ya da iki $m < m'$ çarpanının $t$ kısımlarını, sıraları korunarak, alır:
$$ C_2 = \tfrac12 \sum_m A_m^2 + \sum_{m < m'} A_m A_{m'} = (X^2 + Y^2) + (XY - X^2 - XY - YX - Y^2 + XY) = XY - YX . $$
$R(t) = \sum_{k \ge 3} t^{k - 3} C_k$ koyun. Elemanları, $C(t)$'ninkiler gibi, bütün $t$ için yakınsar, dolayısıyla süreklidir ve $[-1, 1]$ üzerinde sınırlıdır.
:::

Demek ki $X$, $Y$, $-X$ ve $-Y$ boyunca atılan dört adım kapanmaz. Aradaki boşluk, $t^3$ mertebesinden terimler dışında $t^2 [X, Y]$'dir (@fig:lalg-group-commutator). $X$ ve $Y$, yukarıdaki bir $G$ grubunun teğet vektörleri ise $C(t) \in G$'dir ve $s \ge 0$ için $s \mapsto C(\sqrt{s})$ eğrisinin $s = 0$'daki tek taraflı türevi $[X, Y]$'dir. Yukarıdaki hesaplar yalnızca tek taraflı bir türev gerektirir. Demek ki iki teğet vektörün parantezi yine bir teğet vektördür.

::: figure fig:lalg-group-commutator {fig=a9-lalg-group-commutator width=0.85}
$X = L_1$, $Y = L_2$ ve $t = 0.5$ için, sırayla $e^{-tY}$, $e^{-tX}$, $e^{tY}$ ve $e^{tX}$ ile hareket ettirilen $\mathbf{e}_1$ noktası, pozitif $x$ ekseninden bakıldığında. Nokta $C(t)\mathbf{e}_1 = (0.972, 0.226, 0.065)$'te durur; $0.237$'lik bu boşluk, öngörülen $t^2 L_3 \mathbf{e}_1 = 0.25\,\mathbf{e}_2$'ye yakındır.
:::

::: check chk:lalg-matrix-groups
1. $e^{tL_3}$'ü hesaplayın ve $SO(3)$ içinde olduğunu kontrol edin.
2. @prop:lalg-det-exp önermesini kullanarak $e^{X}$'in her kare matris $X$ için tersinir olduğunu gösterin.
3. $\mathfrak{sl}_2$'de $X = e$ ve $Y = f$ için $C(t)$'nin $t^2$ terimi nedir?
:::
