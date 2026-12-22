---
title: Alt uzay zincirleri ve q-sayma
source: content/D2-combinatorics/04-q-analogues/06-qan-chains.md
source_hash: "bd5324a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$[n]$ kümesinin bir permütasyonu, elemanların bir sıralamasıdır. Bir $a_1 a_2 \cdots a_n$ sıralamasının ilk elemanlarından oluşan $\varnothing \subset \{a_1\} \subset \{a_1, a_2\} \subset \dots \subset [n]$ alt kümeleri bir alt küme zinciri oluşturur ve sıralama bu zincirden okunabilir. Bu kısım alt uzay zincirlerini aynı yolla sayar ve bölümün benzetmelerini bir sözlükte toplar.

## Maksimal zincirler

$\mathbb{F}_p^n$ uzayının alt uzayları, kapsamaya göre sıralandığında bir kısmi sıralama oluşturur. Bu sıralamanın [Hasse diyagramı]{.idx}nda her boyut için bir satır vardır ve $U \subset V$ ile $\dim V = \dim U + 1$ olduğunda $U$'dan yukarı, $V$'ye giden bir ayrıt vardır. Alt uzayların bir [maksimal zincir]{.idx}i, diğer adıyla bir tam [bayrak]{.idx}, şu biçimde bir dizidir:
$$ \{\mathbf{0}\} = U_0 \subset U_1 \subset U_2 \subset \dots \subset U_n = \mathbb{F}_p^n \qquad \text{burada } \dim U_i = i . $$
Bu, Hasse diyagramının altından üstüne giden bir yoldur. @fig:qan-chains içindeki resim $\mathbb{F}_2^3$ için diyagramı çizer. Orta satırlarda @fig:qan-fano içindeki 7 doğru ve 7 düzlem yer alır.

::: figure fig:qan-chains {fig=d2-qan-chains width=1.0}
$\mathbb{F}_2^3$ uzayının alt uzayları, kapsamaya göre sıralanmış hâlde. İkinci satırda sıfırdan farklı vektörlerin gerdiği $\langle \mathbf{v} \rangle$ doğruları, üçüncü satırda $\mathbf{a}^{\perp} = \{\mathbf{x} : a_1 x_1 + a_2 x_2 + a_3 x_3 = 0\}$ düzlemleri yer alır. Her doğru 3 düzlemin içindedir. Renkli yol, $7 \cdot 3 = 21$ maksimal zincirden biridir.
:::

$[n]$ kümesinin alt kümelerinin, her sıralama için bir tane olmak üzere $n!$ maksimal zinciri vardır. Alt uzaylarda faktöriyel, $q$-faktöriyele dönüşür.

::: theorem thm:qan-maximal-chains (Alt uzayların maksimal zincirleri) {lean="none: rests on thm:qan-subspace-count"}
$\mathbb{F}_p^n$ uzayının alt uzaylarının maksimal zincirlerinin sayısı $[n]_p!$'dir.
:::

::: proof
$\mathbb{F}_p^n$ uzayının her sıralı tabanı $(\mathbf{v}_1, \dots, \mathbf{v}_n)$, $U_i = \operatorname{span}(\mathbf{v}_1, \dots, \mathbf{v}_i)$ olan maksimal zinciri verir. Her maksimal zincir bu yolla ortaya çıkar: her $i$ için $\mathbf{v}_i$ vektörünü $U_i$ içinden, $U_{i-1}$ dışından seçin. Sabit bir zinciri veren sıralı tabanları sayalım. $\mathbf{v}_i$ vektörü $p^i$ vektörlü $U_i$ içinde olmalı, $p^{i-1}$ vektörlü $U_{i-1}$ içinde olmamalıdır. Bu koşulu sağlayan her seçim zinciri verir, bu yüzden her zincir
$$ \prod_{i=1}^{n} (p^i - p^{i-1}) = p^{\binom{n}{2}} (p - 1)^n $$
sıralı tabandan gelir. Sıralı tabanların @eq:qan-gl-order ile verilen sayısını bu sayıya bölün.
:::

Zincir boyunca adım adım yukarı çıkan ikinci bir sayım da vardır. $\mathbb{F}_p^n$ uzayının doğruları, $U_1$ için $[n]_p$ seçenek verir. $U_i$ verildiğinde, onu içeren $i + 1$ boyutlu alt uzayların sayısı $[n - i]_p$'dir (@exr:qan-containing-line bunu ispatlamanızı ister). Böylece zincirlerin sayısı $[n]_p [n - 1]_p \cdots [1]_p$ olur. $\mathbb{F}_2^3$ için çarpanlar, @fig:qan-chains içindeki gibi $7$, $3$ ve $1$'dir.

## q-multinom katsayıları

Multinom katsayısı $\binom{n}{k_1, \dots, k_r}$, her $j$ harfinden $k_j$ tane içeren kelimeleri sayar (@thm:multinomial-count). Şimdi onun $q$-analogu geliyor.

::: definition def:qan-q-multinomial (q-multinom katsayısı)
$k_1, \dots, k_r \ge 0$ sayılarının toplamı $n$ olsun. Şu orana **q-multinom katsayısı** (q-multinomial coefficient) denir:
$$ \binom{n}{k_1, \dots, k_r}_q = \frac{[n]_q!}{[k_1]_q! \, [k_2]_q! \cdots [k_r]_q!} . $$ {#eq:qan-q-multinomial}
:::

::: lean def:qan-q-multinomial
:::

$r = 2$ için bu, $\binom{n}{k_1}_q$ Gauss binom katsayısıdır. Gauss binomlarının çarpımında faktöriyelleri sadeleştirin:
$$ \binom{n}{k_1, \dots, k_r}_q = \binom{k_1 + k_2}{k_2}_q \binom{k_1 + k_2 + k_3}{k_3}_q \cdots \binom{n}{k_r}_q . $$ {#eq:qan-multinomial-product}
Demek ki $q$-multinom katsayısı, negatif olmayan tam sayı katsayılı bir polinomdur ve $q = 1$ için değeri multinom katsayısıdır. Gauss binomunun iki anlamı buraya da geçer.

::: proposition prop:qan-multinomial-meaning (q-multinomun iki anlamı) {lean="none: rests on the words and the subspace counts with flags"}
$k_1, \dots, k_r \ge 0$ sayılarının toplamı $n$ olsun.

1. Her $j$ için $j$ harfinden $k_j$ tane içeren $u$ kelimeleri üzerinde $\sum_u q^{\operatorname{inv}(u)} = \binom{n}{k_1, \dots, k_r}_q$ olur.
2. Her $j$ için $\dim V_j - \dim V_{j-1} = k_j$ olan $\{\mathbf{0}\} = V_0 \subset V_1 \subset \dots \subset V_r = \mathbb{F}_p^n$ alt uzay zincirlerinin sayısı $\binom{n}{k_1, \dots, k_r}_p$'dir.
:::

::: proof
İki madde de $r$ üzerinden tümevarımla ispatlanır ve $r = 1$ durumu $1 = 1$ eşitliğidir. Madde 1 için $u$ içinde en büyük $r$ harfinin yerlerini birlerle, öteki yerleri sıfırlarla işaretleyin. Bu, $W(n, k_r)$ kümesinden bir $u'$ kelimesi verir. $u$ içinden $r$ harflerini silmek, $j < r$ için $j$ harfinden $k_j$ tane içeren bir $u''$ kelimesi verir. $(u', u'')$ ikilisi $u$'yu belirler. $u$'nun iki harfi de $r$'den küçük olan bir inversiyonu, $u''$'nün bir inversiyonudur. Bir $r$ harfi içeren bir inversiyon, daha küçük bir harften önce gelen bir $r$ harfidir ve bu, $u'$'nün bir inversiyonudur. Böylece $\operatorname{inv}(u) = \operatorname{inv}(u') + \operatorname{inv}(u'')$ olur ve @thm:qan-inversions-of-words ile tümevarım hipotezi $\binom{n}{k_r}_q \binom{n - k_r}{k_1, \dots, k_{r-1}}_q$ çarpımını verir. Bu da @eq:qan-multinomial-product eşitliğidir.

Madde 2 için önce $V_{r-1}$ alt uzayını seçin: $n - k_r$ boyutlu bir alt uzaydır ve @thm:qan-subspace-count gereğince $\binom{n}{n - k_r}_p = \binom{n}{k_r}_p$ yolla seçilir. Zincirin geri kalanı $V_{r-1}$ içinde bir zincirdir. $V_{r-1}$ uzayının $n - k_r$ vektörden oluşan bir tabanı vardır, bu yüzden $\mathbb{F}_p^{n - k_r}$ gibi davranır. Tümevarım hipotezine göre bunun için $\binom{n - k_r}{k_1, \dots, k_{r-1}}_p$ seçenek vardır.
:::

Bütün $k_j$'ler 1 olduğunda 1. madde @eq:qan-factorial-inversions eşitliği, 2. madde ise @thm:qan-maximal-chains olur.

## Sözlük

@fig:qan-dictionary içindeki resim bölümün benzetmelerini toplar. Solda alt kümeleriyle sonlu $[n]$ kümesi, sağda alt uzaylarıyla $\mathbb{F}_q^n$ uzayı vardır. Sağdaki her sayım $q$ cinsinden bir polinomdur ve $q = 1$ için soldaki sayıma dönüşür.

::: figure fig:qan-dictionary {fig=d2-qan-dictionary width=1.0}
Kümelerden alt uzaylara sözlük. Her satır, $[n]$ kümesi için bir nesneyi ya da kuralı, $\mathbb{F}_q^n$ uzayı için onun analoguyla eşleştirir. Sağdaki sayımlar $q = 1$ için soldakilere dönüşür.
:::

Satırlar bir örüntü izler. Bir kümenin büyüklüğü, bir alt uzayın boyutu olur. $n$ eleman sayısı, $[n]_q$ doğru sayısı olur. Kümelerin birleşimi, alt uzayların toplamı olur. $|A \cup B| + |A \cap B| = |A| + |B|$ kuralı @thm:dimension-of-sum içindeki kurala dönüşür. Bir kümenin $n!$ sıralaması, $[n]_q!$ maksimal zincir olur.

Sözlük kusursuz değildir. $[n]$ kümesinin bir $A$ alt kümesinin tek bir tümleyeni vardır: $[n] \setminus A$ kümesi. $k$ boyutlu bir $U$ alt uzayının ise birçok tümleyeni vardır: $U \cap W = \{\mathbf{0}\}$ olan $n - k$ boyutlu $W$ alt uzayları. Bunların sayısı $q^{k(n - k)}$ değerindedir ve $\binom{n}{k}_q$ polinomunun baş terimidir (@exr:qan-containing-line). Bu yüzden içerme ve dışlama gibi tümleyen kullanan işlemler biçim değiştirir. Bölüm 9 iki sıralamayı Möbius fonksiyonları üzerinden karşılaştırır.

Sözlüğün bir okuması, sol sütunun tek elemanlı bir cismin durumu olduğunu varsayar ve sonlu cisimler hakkındaki birçok sonucun bu anlamda kümeler için bir sürümü vardır. Tek elemanlı bir cisim yoktur ama örüntü $q$-analogların aranmasına yol gösterir. D5 doğrudan sağ sütunu kullanır: doğrusal bir kod $\mathbb{F}_q^n$ uzayının bir alt uzayıdır ve bu bölümün sayımları kodları sayar.

::: check chk:qan-chains
1. $\mathbb{F}_3^3$ uzayının kaç maksimal alt uzay zinciri vardır?
2. $\binom{4}{1, 2, 1}_q$ değerini @eq:qan-multinomial-product ile hesaplayın ve $q = 1$ değerini kontrol edin.
3. $\dim V_1 = 2$ olan $\{\mathbf{0}\} \subset V_1 \subset \mathbb{F}_2^3$ zincirlerini sayın ve @prop:qan-multinomial-meaning içindeki 2. maddeyle karşılaştırın.
:::
