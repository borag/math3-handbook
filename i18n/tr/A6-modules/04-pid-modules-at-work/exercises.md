---
title: Alıştırmalar
source: content/A6-modules/04-pid-modules-at-work/exercises.md
source_hash: "8cdc235a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pidm-smith-three {level=1}
$\begin{pmatrix} 2 & 4 & 4 \\ -6 & 6 & 12 \\ 10 & -4 & -16 \end{pmatrix}$ matrisinin Smith normal biçimini işlemlerle bulun ve minörlerle kontrol edin. Bu matris, hangi değişmeli grubun bağıntılar matrisidir?
:::

::: exercise exr:pidm-order-72 {level=1}
1. Mertebesi $72$ olan altı değişmeli grubun değişmez çarpanlarını yazın.
2. Bunlardan hangisi $\mathbb{Z}/4 \oplus \mathbb{Z}/18$, hangisi $\mathbb{Z}/6 \oplus \mathbb{Z}/12$ grubudur?
3. Her grupta mertebesi $2$ olan ve mertebesi $3$ olan elemanları sayın.
:::

::: exercise exr:pidm-relations-two {level=1}
$e_1, e_2$ üreteçleri ve $2e_1 + 4e_2 = 0$ ile $6e_1 + 2e_2 = 0$ bağıntıları olan değişmeli grubu bulun.
:::

::: exercise exr:pidm-hermite-two {level=1}
$\begin{pmatrix} 3 & 6 & 9 \\ 4 & 5 & 6 \end{pmatrix}$ matrisinin Hermite normal biçimini bulun. $(1, 2, 3)$, satırların gerdiği $\mathbb{Z}^3$ alt grubunda mıdır?
:::

::: exercise exr:pidm-cycle-four {level=1}
Köşeleri sırayla $1, 2, 3, 4$ olan $C_4$ döngü çizgesini alın ve çukur olarak $4$ köşesini seçin.

1. $1, 2, 3$ köşeleri üzerindeki sekiz kararlı konfigürasyonu yazın.
2. @def:pidm-recurrent ile verilen sınamayı $(0, 1, 1)$, $(1, 0, 0)$ ve $(0, 1, 0)$ üzerinde uygulayın.
3. Dört kalıcı konfigürasyonu bulun.
:::

::: exercise exr:pidm-integer-solutions {level=2}
$6x + 10y + 15z = 7$ denkleminin bütün tam sayı çözümlerini bulun. $6x + 10y + 15z = 0$ denkleminin çözümleri için bir taban verin ve bunun bir taban olduğunu kontrol edin.
:::

::: exercise exr:pidm-square-diagonal {level=2}
$G$, $13$ köşegeni olan $1, 2, 3, 4$ karesi olsun.

1. Laplace matrisi $L$'yi ve indirgenmiş Laplace matrisi $L_4$'ü yazın.
2. $L_4$'ün Smith normal biçimini işlemlerle bulun ve $K(G) \cong \mathbb{Z}/8$ olduğunu çıkarın.
3. Kararlı konfigürasyonları bulun ve bunlardan $8$ tanesinin kalıcı olduğunu kontrol edin.
:::

::: exercise exr:pidm-jordan-four {level=2}
$4 \times 4$ karmaşık bir $A$ matrisi için $xI - A$ matrisinin Smith normal biçimi $\operatorname{diag}(1, 1, x - 2, (x - 2)(x - 3)^2)$ olsun.

1. $A$'nın karakteristik polinomunu ve minimal polinomunu bulun.
2. $A$'nın rasyonel biçimini ve Jordan biçimini bulun.
3. $A - 2I$ ve $A - 3I$ matrislerinin ranklarını bulun.
:::

::: exercise exr:pidm-repeated-root {level=2}
$a_{n+3} = -a_{n+2} + a_{n+1} + a_n$ bağıntısının genel çözümünü ve $a_0 = 1$, $a_1 = 0$, $a_2 = 3$ olan çözümünü bulun.
:::

::: exercise exr:pidm-system-ode {level=2}
$A = \begin{pmatrix} 1 & 1 \\ -1 & 3 \end{pmatrix}$ olsun.

1. $A$'nın Jordan biçimini bulun.
2. $x' = Ax$ sisteminin çözümlerinde hangi fonksiyonların göründüğünü söylemek için @prop:pidm-exp-jordan önermesini kullanın.
3. $x(0) = (1, 0)$ olan çözümü bulun ve kontrol edin.
:::

::: exercise exr:pidm-compute {level=2 compute=true}
$W_n$ tekerleği, $C_n$ döngüsüne, döngünün bütün $n$ köşesine bağlı bir köşe daha eklenerek elde edilir.

1. `examples/A6/pidwork` ile ya da kendi programınızla $n = 3, \dots, 12$ için $K(W_n)$'nin değişmez çarpanlarını hesaplayın.
2. Sayıları Fibonacci sayıları $F_n$ ve Lucas sayıları $L_n$ ile karşılaştırın ($F_1 = F_2 = 1$, $L_1 = 1$, $L_2 = 3$) ve tek ve çift $n$ için $K(W_n)$'yi tahmin edin.
:::

::: exercise exr:pidm-lean {level=2 lean=true}
Mathlib'de `ZMod.chineseRemainder`, $m$ ve $n$'nin aralarında asal olduğunun ispatını alır ve `ZMod (m * n) ≃+* ZMod m × ZMod n` halka izomorfizmasını verir. $\mathbb{Z}/6 \cong \mathbb{Z}/2 \times \mathbb{Z}/3$ olduğunu halkalar olarak ispatlayın.

```lean
example : ZMod 6 ≃+* ZMod 2 × ZMod 3 :=
  sorry
```
:::

::: exercise exr:pidm-hermite-count {level=3}
1. @thm:pidm-hermite teoremini kullanarak $\mathbb{Z}^3$'ün indeksi $N$ olan alt gruplarının, $\det = N$ olan ve Hermite normal biçiminde yazılan $3 \times 3$ matrislerle eşleştiğini gösterin.
2. Bir $p$ asalı için $\mathbb{Z}^3$'ün indeksi $p$ olan $p^2 + p + 1$ alt grubu olduğunu gösterin.
3. İndeksi $2$ olan yedi alt grubu yazın.
:::

::: exercise exr:pidm-local-global {level=3}
$A$, $m \times n$ tam sayı matrisi ve $b \in \mathbb{Z}^m$ olsun. $Ax = b$ denkleminin ancak ve ancak her $N \geq 2$ için $Ax \equiv b \pmod N$ denkleminin çözümü varsa $\mathbb{Z}^n$ içinde çözümü olduğunu gösterin. $Ax = b$ denkleminin rasyonel çözümü olup tam sayı çözümü olmayan bir örnek verin.
:::

::: exercise exr:pidm-critical-tree {level=3}
$T$, en az iki köşesi olan bir ağaç ve $q$ bir köşe olsun. $u \neq q$, komşusu $w$ olan bir yaprak olsun.

1. Bir sütun işleminin ve bir satır işleminin $L_q(T)$'yi $(1) \oplus L_q(T - u)$ matrisine dönüştürdüğünü gösterin.
2. $K(T) = 0$ olduğunu, yani $T$'nin tek bir kalıcı konfigürasyonu olduğunu çıkarın. Bu konfigürasyonun her $v \neq q$ köşesine $\deg v - 1$ çip koyduğunu gösterin.
:::

::: exercise exr:pidm-recurrence-module {level=3}
$k$ cismi üzerinde $f = x^d + c_{d-1}x^{d-1} + \dots + c_0$ olsun.

1. $u \in S_f$, $u_0 = \dots = u_{d-2} = 0$ ve $u_{d-1} = 1$ olan çözüm olsun. $u, x \cdot u, \dots, x^{d-1} \cdot u$ elemanlarının $S_f$'nin $k$ üzerinde bir tabanı olduğunu gösterin.
2. $g \mapsto g \cdot u$ dönüşümünün $k[x]$-modülleri olarak $k[x]/(f) \cong S_f$ izomorfizmasını verdiğini çıkarın.
3. $S_f$'nin sıfırlayanının $(f)$ olduğunu çıkarın.
:::

::: exercise exr:pidm-hermite1851 {level=4 source=hermite1851}
Hermite, tam sayı katsayılı bir doğrusal form sistemini üçgensel bir sisteme indirgedi ve @def:pidm-hermite-form ile verilen biçim onun adını taşır.

1. $\mathbb{Z}^n$'nin indeksi $N$ olan alt gruplarının sayısının, $d_i$ pozitif olmak üzere $N = d_1 d_2 \cdots d_n$ sıralı çarpanlamaları üzerinden $d_2 d_3^2 \cdots d_n^{n-1}$ değerlerinin toplamı olduğunu gösterin.
2. $n = 2$ için bunun, @prop:snf-sublattice-count önermesindeki gibi $N$'nin bölenlerinin toplamı olduğunu kontrol edin.
3. $\mathbb{Z}^3$'ün indeksi $p^2$ olan $1 + p + 2p^2 + p^3 + p^4$ alt grubu olduğunu gösterin. Bu sayı $p = 2$ için $35$'tir.
:::

::: exercise exr:pidm-sandpile {level=4 source=dhar1990}
$G$, $q$ çukuru olan bağlantılı bir çizge ve $\beta_v$, $v$'den $q$'ya giden ayrıtların sayısı olsun.

1. $q$ dışındaki her $v$ köşesini bir kez ateşlemenin $c$'yi $c - \beta$'ya dönüştürdüğünü gösterin. Kalıcı bir $c$'nin, $c + \beta$'nın kararlı hâli olduğunu çıkarın.
2. Bir köşeyi ateşlemenin, $c$'nin $\mathbb{Z}^{n-1}/L_q\mathbb{Z}^{n-1}$ içindeki yan kümesini değiştirmediğini gösterin.
3. Çukuru $4$ olan $C_4$ üzerinde $(1, 0, 1)$'in, $0$'ın yan kümesindeki kalıcı konfigürasyon olduğunu ve $c \mapsto c_1 + 2c_2 + 3c_3 \bmod 4$ dönüşümünün dört kalıcı konfigürasyonu $\mathbb{Z}/4$ üzerine eşlediğini gösterin.
4. @thm:pidm-recurrent-group teoreminin ispatını [@biggs1999] içinde okuyun ve çukuru $3$ olan $K_3$ üzerinde kontrol edin.
:::
