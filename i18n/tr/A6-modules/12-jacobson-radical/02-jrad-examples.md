---
title: Örnekler
source: content/A6-modules/12-jacobson-radical/02-jrad-examples.md
source_hash: "d288edc4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Nil ve nilpotent idealler

::: definition def:jrad-nil-ideal (Nil ve nilpotent idealler)
$R$'nin bir $I$ sol idealinin her elemanı nilpotent ise bu ideale **nil ideal** denir. Bir $m \geq 1$ için $I^m = 0$ ise bu ideale **nilpotent ideal** denir. Burada $I^m$, bütün $x_i \in I$ için $x_1 \cdots x_m$ çarpımlarının toplamlarından oluşan kümedir.
:::

::: lean def:jrad-nil-ideal
:::

Nilpotent bir sol ideal nildir, çünkü $x^m \in I^m$. Karşıtı doğru değildir. $R = k[x_1, x_2, \dots]/(x_1^2, x_2^3, x_3^4, \dots)$ halkasında $I$, $x_i$'ler tarafından üretilen ideal olsun. $I$'nın her elemanı, sabit terimi $0$ olan ve sonlu sayıda, birbiriyle değişmeli nilpotent elemana bağlı bir polinomdur, bu yüzden nilpotenttir. Ama $x_n^n \neq 0$ elemanı $I^n$ içindedir, bu yüzden her $n$ için $I^n \neq 0$.

::: proposition prop:jrad-nil-in-radical (Nil idealler radikalin içindedir)
$R$'nin her nil sol ideali $I$, $J(R)$ içindedir.
:::

::: proof
$x \in I$ ve $r \in R$ olsun. O zaman $rx \in I$ nilpotenttir, bu yüzden @prop:jrad-unit-criterion gereğince $1 - rx$ tersinirdir. @thm:jrad-characterizations gereğince $x \in J(R)$.
:::

::: lean prop:jrad-nil-in-radical
:::

Değişmeli bir halkada nilpotent elemanlar bir ideal oluşturur, bu yüzden $J(R)$ içindedirler.

## Tam sayılar ve yerel halkalar

**Tam sayılar.** $\mathbb{Z}$'nin maksimal idealleri $p\mathbb{Z}$'dir ve $\bigcap_p p\mathbb{Z} = 0$. Yani $J(\mathbb{Z}) = 0$. Buna rağmen $\mathbb{Z}$ yarı basit değildir: $n\mathbb{Z} \neq 0$ olan her ideal daha küçük $2n\mathbb{Z}$ idealini içerir, bu yüzden $\mathbb{Z}$'nin basit sol ideali yoktur. Radikali $0$ olan bir halka yarı basit olmak zorunda değildir.

**$\mathbb{Z}/n$ halkaları.** $n \geq 2$ olsun ve $r$, $n$'yi bölen farklı asalların çarpımı olsun. $\mathbb{Z}/n$'nin maksimal idealleri $p \mid n$ için $p\mathbb{Z}/n$'dir, bu yüzden
$$ J(\mathbb{Z}/n) = \bigcap_{p \mid n} p\mathbb{Z}/n = r\mathbb{Z}/n . $$
Nilpotent elemanlar da bunlardır: $x$, ancak ve ancak $n$'nin her asal çarpanı $x$'i bölüyorsa $n$ modülünde nilpotenttir. Yani ancak ve ancak $n$'nin kare çarpanı yoksa $J(\mathbb{Z}/n) = 0$ olur. $n = 72$ için $r = 6$, $J^2 = (36)$, $J^3 = 0$ ve $(\mathbb{Z}/72)/J \cong \mathbb{Z}/6$.

**Yerel halkalar.** $R$ yerel olsun ve $\mathfrak{m}$, tersinir olmayanların kümesi olsun (@def:flen-local-ring). @prop:flen-local-ideal gereğince $\mathfrak{m}$ tek maksimal sol idealdir, bu yüzden $J(R) = \mathfrak{m}$ ve $R/J(R)$ bir bölme halkasıdır. Tersine, $R/J(R)$ bir bölme halkası olsun. O zaman $R \neq 0$. $u \notin J(R)$ olan her elemanın görüntüsü tersinirdir, bu yüzden @prop:jrad-unit-criterion gereğince $u$ tersinirdir. Ayrıca $J(R)$ has bir sol idealdir, bu yüzden tersinir eleman içermez. Yani tersinir olmayanlar tam olarak $J(R)$'dir ve iki tersinir olmayanın toplamı tersinir değildir. Dolayısıyla $R$ yereldir.

Böylece $J(k[[x]]) = (x)$, çünkü bir kuvvet serisi ancak ve ancak sabit terimi $0$ değilse tersinirdir. Aynı şekilde $J(\mathbb{Z}_{(p)}) = p\mathbb{Z}_{(p)}$ ve $J(\mathbb{Z}/p^k) = (p)$. $k[[x]]$ halkasında radikal nil değildir: her $m$ için $x^m \neq 0$.

## Üçgensel matrisler

$T_n(k)$, bir $k$ cismi üzerinde üst üçgen $n \times n$ matrisler halkası ve $N_n$, kesin üst üçgen olanlar olsun.

::: proposition prop:jrad-triangular (Üçgensel bir halkanın radikali) {lean="none: the proof needs the ring of upper triangular matrices and a count of the entries of the powers of its strictly upper part, a long computation that is not in Lean yet"}
$J(T_n(k)) = N_n$. $N_n^i$ kuvveti, $l - j \geq i$ olmadıkça $a_{jl} = 0$ olan $a$ matrislerinin kümesidir, bu yüzden $N_n^n = 0$ ve $\dim_k N_n^i = (n - i)(n - i + 1)/2$.
:::

::: proof
Köşegeni tutan $f : T_n(k) \to k^n$ dönüşümü, çekirdeği $N_n$ olan örten bir halka homomorfizmasıdır, bu yüzden $N_n$ iki yanlı bir idealdir. $a \in N_n^i$ ve $b \in N_n$ için $ab$ çarpımının elemanları $(ab)_{jl} = \sum_m a_{jm} b_{ml}$ olur ve bir terimin sıfırdan farklı olması için $m - j \geq i$ ve $l - m \geq 1$ olması gerekir. Yani $l - j \geq i + 1$ olmadıkça $ab$ sıfırdır. Tersine $E_{jl} = E_{j,j+1} E_{j+1,l}$, bu yüzden $i$ üzerinden tümevarımla $l - j \geq i$ olan her $E_{jl}$, $N_n^i$ içindedir. $l - j \geq i$ olan elemanların sayısı $(n - i) + (n - i - 1) + \dots + 1$'dir. Özellikle $N_n^n = 0$, bu yüzden @prop:jrad-nil-in-radical gereğince $N_n \subseteq J(T_n(k))$.

$k^n$'nin maksimal idealleri $n$ koordinat dönüşümünün çekirdekleridir ve kesişimleri $0$'dır, bu yüzden $J(k^n) = 0$. @prop:jrad-quotient gereğince $f(J(T_n(k))) \subseteq J(k^n) = 0$, bu yüzden $J(T_n(k)) \subseteq \ker f = N_n$.
:::

$T_4(k)$ için $J$ radikalinin boyutu $6$, $J^2$'nin boyutu $3$'tür, $J^3 = k E_{14}$ ve $J^4 = 0$ (@fig:jrad-triangular). $T_4(k)/J$, $J/J^2$, $J^2/J^3$ ve $J^3$ bölüm uzaylarının boyutları $4$, $3$, $2$ ve $1$'dir.

::: figure fig:jrad-triangular {fig=a6-jrad-triangular width=0.95}
$T_4(k)$'nin $J$ radikalinin kuvvetleri. Vurgu renginde olan noktalar sıfırdan farklı olabilen elemanlardır: $J$'de $6$, $J^2$'de $3$ ve $J^3$'te $1$ tane. Her kuvvet, ana köşegene en yakın köşegeni kaybeder ve $J^4 = 0$.
:::

## Devirli grupların grup cebirleri

$k$, karakteristiği $p$ olan bir cisim olsun ve $C_n = \langle g \rangle$. @def:lmod-group-algebra gereğince $k[C_n] \cong k[t]/(t^n - 1)$ olur; burada $t = g$'dir. $p \nmid m$ olmak üzere $n = p^a m$ yazalım ve $q = p^a$ olsun. Karakteristik $p$'de $(u - 1)^p = u^p - 1$ olduğundan $t^n - 1 = (t^m - 1)^q$ elde ederiz.

::: proposition prop:jrad-group-algebra (Devirli bir grup cebirinin radikali) {lean="none: the proof needs the group algebra of a cyclic group as a quotient of a polynomial ring and a factorization in characteristic p, a long argument that is not in Lean yet"}
$\operatorname{char} k = p$ ve yukarıdaki gibi $n = qm$ olsun, $h = t^m - 1$ alalım. O zaman $J(k[C_n]) = (h)$, $J^i$ kuvveti $(h^i)$'dir ve $0 \leq i < q$ için $J^i/J^{i+1}$'in boyutu $m$'dir. Yani $J^q = 0$ ve $J^{q-1} \neq 0$. Özellikle $J(\mathbb{F}_p[C_p]) = (g - 1)$.
:::

::: proof
$A = k[t]/(h^q)$ ve $I = (h)$ olsun. O zaman $I^i = (h^i)$ ve $I^q = 0$, bu yüzden @prop:jrad-nil-in-radical gereğince $I \subseteq J(A)$. Bölüm halkası $A/I \cong k[t]/(h)$'dir. $h' = mt^{m-1}$ türevi $0$ değildir, çünkü $k$'de $m \neq 0$ olur; ayrıca $\gcd(h, h') = 1$'dir. Yani $h$'nin tekrarlanan çarpanı yoktur ve @thm:rcrt-crt gereğince $k[t]/(h)$ cisimlerin çarpımıdır. Radikali, yukarıdaki $k^n$ için olduğu gibi $0$'dır. @prop:jrad-quotient gereğince $J(A)$'nın $A/I$ içindeki görüntüsü $0$'dır, bu yüzden $J(A) = I$. Son olarak $(h^i)/(h^q)$'nın boyutu $qm - im$'dir, bu yüzden her $J^i/J^{i+1}$ katmanının boyutu $m$'dir.
:::

$\mathbb{F}_3[C_3]$ için $J$ radikalinin tabanı $g - 1$, $(g - 1)^2$'dir ve $J^2$, grubun elemanlarının toplamı olan $(g - 1)^2 = 1 + g + g^2$ ile gerilir. Katmanların her birinin boyutu $1$'dir (@fig:jrad-group-algebra). $\mathbb{F}_2[C_6]$ için $q = 2$ ve $m = 3$: radikal $(g^3 - 1)$'dir ve boyutu $3$ olan iki katmanı vardır.

::: figure fig:jrad-group-algebra {fig=a6-jrad-group-algebra width=0.8}
$\mathbb{F}_3[C_3]$'ün radikal serisi, $J = (g - 1)$. Cebirin boyutu $3$, $J$ radikalinin boyutu $2$ ve $1 + g + g^2$ ile gerilen $J^2$'nin boyutu $1$'dir. Her aşağı adım bir boyut götürür ve $J^3 = 0$.
:::

::: check chk:jrad-examples
1. $J(\mathbb{Z}/45)$'i ve $J^m = 0$ olan en küçük $m$'yi bulun.
2. $T_3(k)$ için $J$ ve $J^2$'nin boyutlarını bulun.
3. $J(\mathbb{F}_5[C_{10}])$'u ve katmanlarının boyutlarını bulun.
:::
