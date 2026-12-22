---
title: Burulma ve sıfırlayanlar
source: content/A4-rings/08-modules/07-modh-torsion.md
source_hash: "5637bf4a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Sıfırlayanlar

Bir vektör uzayında $c \neq 0$ olmak üzere $cv = 0$ ise $v = 0$ olur. Bir modülde bu doğru değildir: $\mathbb{Z}/6$ içinde $3 \cdot 2 = 0$. Bir elemanı sıfırlayan skalerler bir ideal oluşturur.

Bir $R$-modül $M$'nin bir $m$ elemanının *sıfırlayanı* şu kümedir:
$$ \operatorname{Ann}(m) = \{ r \in R : rm = 0 \} , $$
$M$'nin sıfırlayanı ise $\operatorname{Ann}(M) = \{ r \in R : \text{her } m \in M \text{ için } rm = 0 \}$ kümesidir. İkisi de $R$'nin idealidir: $rm = sm = 0$ ise her $a \in R$ için $(ar + s)m = a(rm) + sm = 0$ olur. Bu, A2, Bölüm 3'teki dual uzayda bir alt uzayın sıfırlayanı değildir; o sıfırlayan doğrusal formlardan oluşan bir kümedir.

::: proposition prop:modh-cyclic (Devirli modüller)
$m$, bir $R$-modülünün bir elemanı olsun. O zaman $Rm \cong R / \operatorname{Ann}(m)$ olur. Yani devirli bir modül, bir $I$ ideali için $R/I$'ye izomorftur ve $I$ onun sıfırlayanıdır.
:::

::: proof
$\varphi: R \to Rm$, $\varphi(r) = rm$ dönüşümü örten bir homomorfizmadır ve çekirdeği $\operatorname{Ann}(m)$'dir. Birinci izomorfizma teoremini uygulayın. $R/I$ modülünün sıfırlayanı $I$'dir, çünkü $r(a + I) = I$ eşitliği her $a$ için ancak ve ancak $r \cdot 1 \in I$ ise geçerlidir.
:::

::: lean prop:modh-cyclic
:::

$R = \mathbb{Z}$ için bu, A3'teki devirli bir grubun $\mathbb{Z}/n$ ya da $\mathbb{Z}$ olduğu ifadesidir. Bir $T$ operatörü ve bir $v$ vektörü için ise $v, Tv, T^2 v, \dots$ vektörlerinin gerdiği devirli alt uzayın $F[x]/(p)$'ye izomorf olduğunu söyler. Burada $p$, $p(T)v = 0$ olan en küçük dereceli monik polinomdur.

## Burulma

Bu kısmın geri kalanında $R$ bir tamlık bölgesidir.

::: definition def:modh-torsion (Burulma)
$R$ bir tamlık bölgesi ve $M$ bir $R$-modül olsun. $R$ içinde bir $r \neq 0$ için $rm = 0$ ise, yani $\operatorname{Ann}(m) \neq 0$ ise, $m \in M$ elemanına **modülün burulma elemanı** (torsion element of a module) denir. $M$'nin burulma elemanlarının kümesi $M_{\mathrm{tors}}$ ile gösterilir. $M_{\mathrm{tors}} = M$ ise $M$ modülüne **burulma modülü** (torsion module) denir. $M_{\mathrm{tors}} = 0$ ise $M$ *burulmasız*dır.
:::

::: lean def:modh-torsion
:::

$R = \mathbb{Z}$ için bunlar, bir değişmeli grubun burulma elemanları ve burulma alt grubudur (A3, @def:fab-torsion).

::: proposition prop:modh-torsion-submodule (Burulma alt modülü)
$R$ bir tamlık bölgesi ve $M$ bir $R$-modül olsun. O zaman $M_{\mathrm{tors}}$, $M$'nin bir alt modülüdür ve $M / M_{\mathrm{tors}}$ burulmasızdır.
:::

::: proof
$0$ elemanı burulma elemanıdır, çünkü $1 \cdot 0 = 0$. $m, n$ burulma elemanları olsun ve sıfırdan farklı $a, b \in R$ için $am = 0$, $bn = 0$ olsun. $R$ bir tamlık bölgesi olduğundan $ab \neq 0$ olur ve her $r \in R$ için şu eşitlik vardır:
$$ ab(rm + n) = rb(am) + a(bn) = 0 . $$
Demek ki $rm + n$ burulma elemanıdır ve $M_{\mathrm{tors}}$ alt modül testini geçer.

$m + M_{\mathrm{tors}}$, bölüm modülünün bir burulma elemanı olsun; $r \neq 0$ için $r(m + M_{\mathrm{tors}}) = 0$ olsun. O zaman $rm$ burulma elemanıdır: bir $s \neq 0$ için $s(rm) = 0$. Yani $sr \neq 0$ olmak üzere $(sr)m = 0$ olur ve $m$ burulma elemanıdır. Dolayısıyla $m + M_{\mathrm{tors}}$, bölüm modülünde $0$'dır.
:::

::: lean prop:modh-torsion-submodule
:::

::: pitfall pit:modh-torsion-domain (Sıfır bölenleri olan bir halkada burulma)
İspat $ab \neq 0$ olmasına ihtiyaç duyar. $R = \mathbb{Z}/6$ üzerinde $M = R$ alın. $2$ ve $3$ elemanları burulma elemanıdır, çünkü $3 \cdot 2 = 0$ ve $2 \cdot 3 = 0$. Toplamları $5$ ise burulma elemanı değildir: o bir tersinir elemandır ve $r \cdot 5 = 0$ ise $r = 0$ olur. Yani $M$'nin burulma elemanları bir alt modül oluşturmaz.
:::

::: example ex:modh-torsion (Burulma alt modülleri)
1. $\mathbb{Z} \oplus \mathbb{Z}/4$ içinde $(a, b)$ elemanı ancak ve ancak $a = 0$ ise burulma elemanıdır. Yani burulma alt modülü $0 \oplus \mathbb{Z}/4$'tür ve bölüm modülü $\mathbb{Z}$'dir.
2. $\mathbb{Q}/\mathbb{Z}$'nin her elemanı burulma elemanıdır: $b \cdot (a/b + \mathbb{Z}) = 0$. Yani $\mathbb{Q}/\mathbb{Z}$ sonsuz olmasına karşın bir burulma $\mathbb{Z}$-modülüdür.
3. $V$, $F$ üzerinde $n$ boyutlu bir vektör uzayı ve $T$, $V$ üzerinde bir operatör olsun. Her $v$, $V_T$ içinde burulma elemanıdır: $v, Tv, \dots, T^n v$ biçimindeki $n + 1$ vektör bağımlıdır ve bu, derecesi en çok $n$ olan, sıfırdan farklı bir $f$ için $f \cdot v = 0$ verir. Yani $V_T$ bir burulma $F[x]$-modülüdür. Sıfırlayanı, $T$'nin minimal polinomunun ürettiği idealdir.
4. Bir tamlık bölgesi üzerinde serbest bir modül burulmasızdır. $r \neq 0$ için $r \sum_i r_i e_i = \sum_i (r r_i) e_i = 0$ ise bütün $r r_i = 0$ olur, yani bütün $r_i = 0$ olur.
:::

4\. maddenin karşıtı doğru değildir: $\mathbb{Q}$, serbest olmayan burulmasız bir $\mathbb{Z}$-modülüdür (@prop:modh-q-not-free). Bölüm 9, bu karşıtın bir esas ideal bölgesi üzerinde sonlu üreteçli modüller için geçerli olduğunu gösterir. Orada sonlu üreteçli her modül, burulma alt modülü ile bir serbest modülün direkt toplamıdır. Örnekteki 1. madde bunun küçük bir hâlidir.

::: check chk:modh-torsion
1. $\mathbb{Z}/6 \oplus \mathbb{Z}^2$ modülünün burulma alt modülünü, bir $\mathbb{Z}$-modül olarak bulun.
2. $\operatorname{Ann}(\mathbb{Z}/4 \oplus \mathbb{Z}/6)$ kümesini, $\mathbb{Z}$'nin bir ideali olarak bulun.
3. $\mathbb{R}^2$ üzerinde $T(a, b) = (b, 0)$ olsun. $\mathbb{R}[x]$ içinde $\operatorname{Ann}((1, 0))$ ve $\operatorname{Ann}((0, 1))$ kümelerini bulun.
:::
