---
title: "Katlılıklı eğriler"
source: content/G7-algebraic-varieties/06-plane-curves/02-pcrv-curves.md
source_hash: "6388df55"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Doğruya dönüşen bir konik

$\mathbb{P}^2$'deki $x(x - tz) = 0$ eğrileri $t \ne 0$ için doğru çiftleridir. $t = 0$ için iki doğru çakışır ve $V(x^2)$ kümesi bir konik olduğunu unutmuştur. Bu yüzden bir eğriyi bir küme olarak tanımlamayız. Onu bir denklem olarak tanımlarız.

$\mathbb{P}^2$'nin noktaları için $[x : y : z]$ yazarız ve $S = k[x, y, z]$ yazarız. Afin düzlem, $(x, y) = [x : y : 1]$ ile $z \ne 0$ parçasıdır ve $z = 0$ sonsuzdaki doğrudur. Demek ki $z$, Bölüm 2'deki $x_0$ değişkeninin rolünü oynar.

::: definition def:pcrv-curve (Cebirsel düzlem eğrisi)
$d \ge 1$ olsun. Derecesi $d$ olan bir **cebirsel düzlem eğrisi** (algebraic plane curve), sabit bir çarpan farkıyla, sıfırdan farklı bir $F \in S_d$ formudur: $k$'de $c \ne 0$ olmak üzere $F$ ve $cF$ aynı eğridir. *Noktaları* $V(F) \subseteq \mathbb{P}^2$'nin noktalarıdır. $F_i$'ler, hiçbir ikisi orantılı olmayan indirgenemez formlar olmak üzere $F = cF_1^{e_1} \cdots F_r^{e_r}$ olsun. $F_i$ eğrileri, eğrinin *bileşenleridir* ve $e_i$, $F_i$ *bileşeninin katlılığıdır*. $e_i \ge 2$ ise $F_i$'ye *katlı bileşen* ve ayrıca katlı çarpan deriz.
:::

::: lean def:pcrv-curve
:::

“$F$ eğrisi” ya da “$y^2z = x^3$ eğrisi” deriz. $f$ sabit olmamak üzere bir $f(x, y) = 0$ afin denklemi, $f^{\mathrm{h}}$ homojenleştirmesiyle verilen eğriyi gösterir. Öbür yönde $f(x, y) = F(x, y, 1)$ homojenlikten çıkarmadır. Bu işlem yalnızca $F$'nin $z$ çarpanlarını kaybeder (@lem:pvar-homogenization). Derecesi $1$, $2$, $3$, $4$ olan bir eğri sırasıyla bir doğru, bir konik, bir kübik, bir kuartiktir.

$V(F)$ kümesi eğriyi ne zaman belirler? $\mathbb{A}^3$ içinde afin koniye uygulanan @prop:avar-hypersurface gereğince $V(F)$'nin ideali şudur:
$$ I(V(F)) = (F_1F_2 \cdots F_r) . $$ {#eq:pcrv-ideal}
Demek ki katlı çarpanı olmayan bir eğri noktalarıyla belirlenir ve $V(F)$'nin bileşenleri $V(F_1), \dots, V(F_r)$'dir. Bunların her birinin boyutu $1$'dir (@thm:vdim-hypersurface).

::: proposition prop:pcrv-finite-singular (Az sayıda tekil nokta) {lean="none: Mathlib has no finiteness of the common zeros of two coprime plane curves, which needs resultants or Bezout's theorem"}
$F$, katlı çarpanı olmayan bir eğri olsun. O zaman $V(F)$'nin yalnızca sonlu sayıda tekil noktası vardır.
:::

::: proof
$V(F)$ varyetesinin pürüzsüz noktaları açık ve yoğundur (@thm:tspc-smooth-dense). Demek ki $\operatorname{Sing} V(F)$ kapalıdır ve bileşenlerin hiçbirini içermez. Bir bileşenle kesişimi, indirgenemez bir eğrinin kapalı bir has alt kümesidir. Böyle bir kümenin boyutu en çok $0$'dır ve küme sonludur.
:::

## Derecesi d olan bütün eğrilerin uzayı

$i + j + l = d$ olan $\binom{d + 2}{2}$ tane $x^iy^jz^l$ tek terimlisi vardır. Demek ki $F$'nin katsayıları, boyutu aşağıdaki sayı olan bir projektif uzayın bir noktasının koordinatlarıdır:
$$ \binom{d + 2}{2} - 1 = \frac{d(d + 3)}{2} . $$ {#eq:pcrv-dimension}
Doğrular bir $\mathbb{P}^2$, konikler bir $\mathbb{P}^5$, kübikler bir $\mathbb{P}^9$ oluşturur.

Örneğin $\operatorname{char} k \ne 2$ olsun. Bir konik, bir çarpan farkıyla, boyu $3$ olan, sıfırdan farklı bir simetrik $A$ matrisidir ve @thm:pvar-quadrics gereğince ancak ve ancak $\det A \ne 0$ ise indirgenemezdir. Öteki konikler $\mathbb{P}^5$ içinde kübik bir hiperyüzey oluşturur.

Bir $L$ doğrusu bir doğrusal formla verilir ve $F$'nin $L$'ye kısıtlaması, iki değişkenli, derecesi $d$ olan bir form ya da $0$'dır. $0$ değilse, her doğrusal çarpanı saydığımızda tam $d$ sıfırı vardır (@prop:pvar-line-hypersurface).

::: check chk:pcrv-curves
1. $\operatorname{char} k \ne 2$ iken $x^2y^2z - x^2z^3$ eğrisinin bileşenlerini ve bunların katlılıklarını bulun. Karakteristik $2$'de yanıt nasıl değişir?
2. Derecesi $5$ olan eğrilerin projektif uzayının boyutu nedir?
3. $k = \mathbb{C}$ için $x^3 + y^3 = 3xy$ eğrisinin sonsuzdaki noktaları hangileridir?
:::
