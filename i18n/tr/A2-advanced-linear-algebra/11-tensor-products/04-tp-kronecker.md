---
title: Dönüşümlerin tensör çarpımı ve Kronecker çarpımı
source: content/A2-advanced-linear-algebra/11-tensor-products/04-tp-kronecker.md
source_hash: "e9f5f318"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$S : V \to V'$ ve $T : W \to W'$ gibi iki doğrusal dönüşüm, $V \otimes W$ uzayının iki çarpanı üzerinde aynı anda etki eder. Koordinatlarda bu, alışılmış çarpımdan farklı bir matris çarpımı verir.

::: proposition prop:tp-map-product (Dönüşümlerin tensör çarpımı)
$S : V \to V'$ ve $T : W \to W'$ doğrusal olsun. Şu koşulu sağlayan tek bir $S \otimes T : V \otimes W \to V' \otimes W'$ doğrusal dönüşümü vardır:
$$ (S \otimes T)(v \otimes w) = Sv \otimes Tw \quad \text{şu değerlerin her biri için: } v \in V, \ w \in W. $$
$S' : V'' \to V$ ve $T' : W'' \to W$ doğrusal dönüşümleri için $(S \otimes T)(S' \otimes T') = SS' \otimes TT'$ olur ve $\mathrm{id}_V \otimes \mathrm{id}_W$, $V \otimes W$ uzayının birim dönüşümüdür. $S$ ve $T$ tersinir ise $S \otimes T$ de tersinirdir ve tersi $S^{-1} \otimes T^{-1}$'dir.
:::

::: proof
$(v, w) \mapsto Sv \otimes Tw$ dönüşümü çift doğrusaldır, bu yüzden evrensel özellik böyle tek bir doğrusal dönüşüm verir. Çarpım kuralının iki tarafı da $v \otimes w$ elemanını $SS'v \otimes TT'w$ elemanına götüren doğrusal dönüşümlerdir ve saf tensörler uzayı gerer, bu yüzden bu iki dönüşüm eşittir. Birim dönüşümle ilgili iddia aynı biçimde ispatlanır, tersle ilgili iddia da çarpım kuralından çıkar.
:::

::: lean prop:tp-map-product
:::

## Kronecker çarpımı

::: definition def:tp-kronecker (Kronecker çarpımı)
$m \times n$ boyutlu $A = [a_{ij}]$ matrisi ile $p \times q$ boyutlu $B$ matrisinin **Kronecker çarpımı** (Kronecker product), $mp \times nq$ boyutlu şu blok matristir:
$$ A \otimes B = \begin{bmatrix} a_{11} B & a_{12} B & \cdots & a_{1n} B \\ \vdots & \vdots & & \vdots \\ a_{m1} B & a_{m2} B & \cdots & a_{mn} B \end{bmatrix}. $$ {#eq:tp-kronecker}
$(i - 1)p + k$ numaralı satır ile $(j - 1)q + l$ numaralı sütundaki elemanı $a_{ij} b_{kl}$'dir.
:::

::: lean def:tp-kronecker
:::

@fig:tp-kronecker-pattern içindeki resim, iki $2 \times 2$ matris için blok desenini gösteriyor. İki sütun vektörünün Kronecker çarpımı bir sütun vektörüdür: $u \in F^m$ ve $w \in F^p$ için $u \otimes w$ vektörünün blokları $u_1 w, \dots, u_m w$'dir. @eq:tp-matrices izomorfizması altında bu vektör, satır satır okunan $u w^{\mathsf T}$ matrisidir.

::: figure fig:tp-kronecker-pattern {fig=a2-tp-kronecker-pattern width=1}
$A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ ve $B = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ matrislerinin Kronecker çarpımı. Kalın çizgiler $A \otimes B$ matrisini $B$ boyutunda dört bloğa ayırır ve $(i, j)$ yerindeki blok $a_{ij} B$'dir.
:::

Matrislerin tensör çarpımı adı da kullanılır ve bir sonraki teorem bu adı haklı çıkarır.

::: theorem thm:tp-kronecker-matrix ($S \otimes T$ dönüşümünün matrisi)
$S : V \to V'$ dönüşümünün, $V$ uzayının $e_1, \dots, e_n$ tabanında ve $V'$ uzayının $e'_1, \dots, e'_m$ tabanında matrisi $m \times n$ boyutlu $A$ olsun. $T : W \to W'$ dönüşümünün de, $W$ uzayının $f_1, \dots, f_q$ tabanında ve $W'$ uzayının $f'_1, \dots, f'_p$ tabanında matrisi $p \times q$ boyutlu $B$ olsun. $V \otimes W$ uzayının $e_j \otimes f_l$ tabanını ve $V' \otimes W'$ uzayının $e'_i \otimes f'_k$ tabanını sözlük sırasıyla sıralayın:
$$ e_1 \otimes f_1, \ e_1 \otimes f_2, \ \dots, \ e_1 \otimes f_q, \ e_2 \otimes f_1, \ \dots, \ e_n \otimes f_q, $$
ikinci tabanı da aynı biçimde sıralayın. O zaman $S \otimes T$ dönüşümünün bu tabanlardaki matrisi $A \otimes B$'dir.
:::

::: proof
$A$ ve $B$ matrislerinin sütunları $Se_j = \sum_i a_{ij} e'_i$ ve $Tf_l = \sum_k b_{kl} f'_k$ eşitliklerini verir. Böylece
$$ (S \otimes T)(e_j \otimes f_l) = Se_j \otimes Tf_l = \sum_{i=1}^{m} \sum_{k=1}^{p} a_{ij} b_{kl} \, e'_i \otimes f'_k. $$
$e_j \otimes f_l$ taban vektörü, $V \otimes W$ tabanının sırasında $(j - 1)q + l$ numaralıdır ve $e'_i \otimes f'_k$ vektörü, $V' \otimes W'$ tabanının sırasında $(i - 1)p + k$ numaralıdır. Dolayısıyla matrisin $(i - 1)p + k$ numaralı satır ile $(j - 1)q + l$ numaralı sütundaki elemanı $a_{ij} b_{kl}$'dir ve bu, $A \otimes B$ matrisinin elemanıdır.
:::

::: lean thm:tp-kronecker-matrix
:::

@prop:tp-map-product ile birlikte bu teorem, dönüşümler için kuralları matrisler için kurallara çevirir.

::: proposition prop:tp-kronecker-rules (Kronecker çarpımının kuralları)
Çarpımların tanımlı olduğu boyutlardaki matrisler için,

1. $(A \otimes B)(C \otimes D) = AC \otimes BD$;
2. $(A \otimes B)^{\mathsf T} = A^{\mathsf T} \otimes B^{\mathsf T}$;
3. $A$ ve $B$ tersinir ise $(A \otimes B)^{-1} = A^{-1} \otimes B^{-1}$;
4. $A$ ve $B$ kare matris ise $\operatorname{tr}(A \otimes B) = \operatorname{tr} A \cdot \operatorname{tr} B$.
:::

::: proof
Madde 1, @prop:tp-map-product önermesindeki çarpım kuralının @thm:tp-kronecker-matrix üzerinden okunmasıdır; burada $A$, $B$, $C$, $D$, sütun vektörlerinden oluşan uzaylar arasındaki dönüşümlerin matrisleridir. Madde 3, madde 1'den çıkar. Madde 2 için $(A \otimes B)^{\mathsf T}$ matrisinin $(j - 1)q + l$ numaralı satır ile $(i - 1)p + k$ numaralı sütundaki elemanı $a_{ij} b_{kl}$'dir ve bu, $A^{\mathsf T} \otimes B^{\mathsf T}$ matrisinin aynı yerdeki elemanıdır. Madde 4 için $A \otimes B$ matrisinin köşegen blokları $a_{11} B, \dots, a_{nn} B$'dir, bu yüzden iz $\sum_i a_{ii} \operatorname{tr} B$ olur.
:::

::: lean prop:tp-kronecker-rules
:::

Kronecker çarpımı değişmeli değildir, ama @thm:tp-isomorphisms teoremindeki $V \otimes W \to W \otimes V$ izomorfizması taban vektörlerinin yerlerini değiştirir. Bu yüzden iki permütasyon matrisi $P$ ve $Q$ için $B \otimes A = P (A \otimes B) Q$ olur ve $A$ ile $B$ kare matris ise $P = Q^{-1}$'dir.

`examples/A2/tensor/kron.go` dosyasındaki Go fonksiyonu `Kron`, @def:tp-kronecker tanımındaki $a_{ij} b_{kl}$ elemanlarını 0'dan başlayan indislerle doldurur. Testleri, @fig:tp-kronecker-pattern içindeki örneği ve @prop:tp-kronecker-rules önermesinin 1. maddesini rastgele matrislerde kontrol eder.

## Özdeğerler ve determinant

::: proposition prop:tp-kronecker-eigen ($A \otimes B$ matrisinin özdeğerleri) {lean="none: the proof needs the triangular form of A and B over C and the Kronecker product of two triangular matrices, and it is long"}
$A$, özdeğerleri $\lambda_1, \dots, \lambda_n$ olan karmaşık $n \times n$ bir matris ve $B$, özdeğerleri $\mu_1, \dots, \mu_m$ olan karmaşık $m \times m$ bir matris olsun. Her liste cebirsel katlılıklarıyla verilmiştir. O zaman $A \otimes B$ matrisinin $nm$ özdeğeri $\lambda_i \mu_k$ çarpımlarıdır ve $A \otimes I_m + I_n \otimes B$ matrisinin özdeğerleri $\lambda_i + \mu_k$ toplamlarıdır.
:::

::: proof
@thm:inv-triangularization gereğince, üst üçgen $R$ ve $R'$ matrisleriyle $A = P R P^{-1}$ ve $B = Q R' Q^{-1}$ yazılabilir. @prop:tp-kronecker-rules önermesinin 1. ve 3. maddeleri gereğince $A \otimes B$ matrisi $R \otimes R'$ matrisine benzerdir ve bu matris, köşegen elemanları $\lambda_i \mu_k$ olan bir üst üçgen matristir; @exr:tp-kronecker-eigen-proof alıştırması bunu ve toplamla ilgili iddiayı kontrol eder.
:::

Determinant karmaşık sayılara ihtiyaç duymaz ve her cisim üzerinde geçerlidir.

::: proposition prop:tp-kronecker-det (Kronecker çarpımının determinantı)
$F$ üzerinde $n \times n$ boyutlu bir $A$ matrisi ve $m \times m$ boyutlu bir $B$ matrisi için
$$ \det(A \otimes B) = (\det A)^m (\det B)^n. $$ {#eq:tp-kronecker-det}
:::

::: proof
@prop:tp-kronecker-rules önermesinin 1. maddesi gereğince $A \otimes B = (A \otimes I_m)(I_n \otimes B)$ olur. İkinci çarpan, $n$ tane $B$ bloğu olan bir blok köşegen matristir. Birincisi, kurallardan sonraki açıklama gereğince bir $P$ permütasyon matrisi için $P^{-1}(I_m \otimes A)P$ matrisidir. @thm:det-product ile verilen çarpım kuralı $(\det A)^m (\det B)^n$ sonucunu verir.
:::

::: lean prop:tp-kronecker-det
:::

## vec özdeşliği

Birçok matris denkleminde bilinmeyen, $AXB = C$ örneğindeki gibi bir çarpımın ortasındadır. Tensör çarpımı bunları sıradan doğrusal denklem sistemlerine çevirir. $n \times p$ boyutlu bir $X$ matrisinin sütunlarını, ilk sütun en üstte olacak şekilde üst üste dizerek elde edilen $np$ uzunluğundaki sütuna, @fig:tp-vec-trick içindeki (a) resminde olduğu gibi, $\operatorname{vec} X$ deyin. O zaman $\operatorname{vec}$, $F^{n \times p}$ uzayından $F^{np}$ uzayına bir izomorfizmadır ve $u \in F^n$ ile $w \in F^p$ sütunları için $\operatorname{vec}(u w^{\mathsf T}) = w \otimes u$ olur, çünkü $u w^{\mathsf T}$ matrisinin $j$ numaralı sütunu $w_j u$'dur.

::: proposition prop:tp-vec (vec özdeşliği)
$m \times n$ boyutlu $A$, $n \times p$ boyutlu $X$ ve $p \times q$ boyutlu $B$ matrisleri için
$$ \operatorname{vec}(AXB) = (B^{\mathsf T} \otimes A) \operatorname{vec} X. $$ {#eq:tp-vec}
:::

::: proof
İki taraf da $X$'e göre doğrusaldır ve $u w^{\mathsf T}$ matrisleri $F^{n \times p}$ uzayını gerer, bu yüzden $X = u w^{\mathsf T}$ almak yeterlidir. O zaman $AXB = (Au)(B^{\mathsf T} w)^{\mathsf T}$ olur ve
$$ \operatorname{vec}(AXB) = B^{\mathsf T} w \otimes Au = (B^{\mathsf T} \otimes A)(w \otimes u) = (B^{\mathsf T} \otimes A) \operatorname{vec} X, $$
burada $w$ ve $u$ sütun vektörleri için @prop:tp-kronecker-rules önermesinin 1. maddesi kullanıldı.
:::

::: lean prop:tp-vec
:::

::: figure fig:tp-vec-trick {fig=a2-tp-vec-trick width=1}
(a) $\operatorname{vec}$ dönüşümü $X$ matrisinin sütunlarını üst üste dizer. (b) $3 \times 3$ boyutlu bir $A$ matrisi ve $2 \times 2$ boyutlu bir $B$ matrisi için @eq:tp-vec eşitliğindeki boyutlar: $6 \times 6$ boyutlu $B^{\mathsf T} \otimes A$ matrisinin dört bloğu $b_{ji} A$'dır ve bu matris 6 uzunluğundaki $\operatorname{vec} X$ sütununa etki eder.
:::

Özdeşlik ters yönde de işe yarar ve bu yön zaman kazandırır. $mq \times np$ boyutlu $B^{\mathsf T} \otimes A$ matrisini bir $v$ vektörüyle çarpmak için bir program bu matrisi oluşturmak zorunda değildir. $v$ vektörünü bir $X$ matrisinin sütunlarına böler ve $AXB$ çarpımını hesaplar.

::: algorithm alg:tp-vec-trick (Kronecker matrisiyle çarpım)
1. $A$ matrisi $m \times n$, $B$ matrisi $p \times q$ boyutlu olsun ve $v$ vektörünün uzunluğu $np$ olsun
2. $v$ vektörünü $n$ uzunluğunda $p$ sütuna bölün: $\operatorname{vec} X = v$ olan $n \times p$ boyutlu $X$ matrisi
3. $Y = (AX)B$ çarpımını hesaplayın
4. $\operatorname{vec} Y$ vektörünü döndürün
:::

`examples/A2/tensor/kron.go` dosyasındaki Go fonksiyonu `KronMulVec` bu adımları izler.

Dört boyutun hepsi $n$ olduğunda işlem sayısı $2n^4$'ten $4n^3$'e, bellek de $n^4$ sayıdan $n^2$ sayıya düşer. $n = 40$ için paketin karşılaştırma testleri, oluşturulmuş matrisle 28.5 ms, @alg:tp-vec-trick ile 0.59 ms ölçtü. İşlem sayısı 20 katlık bir farkı açıklar, gerisi bellekten gelir: oluşturulmuş matris 20 MB yer tutar ve bu, önbelleğin alabileceğinden fazladır.

## Sylvester denklemi

$A$ matrisi $m \times m$, $B$ matrisi $n \times n$ ve bilinmeyen $X$ matrisi $m \times n$ boyutlu olmak üzere $AX + XB = C$ denklemi Sylvester denklemidir. Kontrol teorisinde ve diferansiyel denklemlerin kararlılığı incelenirken karşımıza çıkar. @eq:tp-vec eşitliğinden, $AX = AXI_n$ ve $XB = I_m X B$ yazılarak bu denklemin
$$ (I_n \otimes A + B^{\mathsf T} \otimes I_m) \operatorname{vec} X = \operatorname{vec} C $$ {#eq:tp-sylvester}
biçiminde $mn$ boyutlu bir doğrusal denklem sistemi olduğu görülür.

::: corollary cor:tp-sylvester (Sylvester denkleminin tek bir çözümü ne zaman olur) {lean="none: the proof needs the eigenvalues of the Kronecker sum, which this library has not stated yet"}
$A$ ve $B$ karmaşık kare matrisler olsun. $AX + XB = C$ denkleminin her $C$ için tek bir $X$ çözümü, ancak ve ancak $A$'nın hiçbir $\lambda$ özdeğeri ile $B$'nin hiçbir $\mu$ özdeğeri $\lambda + \mu = 0$ eşitliğini sağlamıyorsa, yani $A$ ile $-B$'nin ortak özdeğeri yoksa vardır.
:::

::: proof
@eq:tp-sylvester sisteminin her sağ taraf için tek bir çözümü, ancak ve ancak matrisi tersinirse, yani 0 bu matrisin bir özdeğeri değilse vardır. $B^{\mathsf T}$ matrisi $B$ ile aynı $\mu_k$ özdeğerlerine sahiptir. Bu yüzden, çarpanlar $B^{\mathsf T}$, $A$ sırasıyla alınarak uygulanan @prop:tp-kronecker-eigen gereğince, $I_n \otimes A + B^{\mathsf T} \otimes I_m$ matrisinin özdeğerleri $\mu_k + \lambda_i$ toplamlarıdır.
:::

::: check chk:tp-kronecker
1. $\begin{bmatrix} 1 & -1 \end{bmatrix} \otimes \begin{bmatrix} 2 \\ 3 \end{bmatrix}$ ve $\begin{bmatrix} 2 \\ 3 \end{bmatrix} \otimes \begin{bmatrix} 1 & -1 \end{bmatrix}$ çarpımlarını hesaplayın.
2. $3 \times 3$ boyutlu bir $A$ matrisinin determinantı 2, $2 \times 2$ boyutlu bir $B$ matrisinin determinantı 5'tir. $\det(A \otimes B)$ değerini bulun. $\operatorname{tr} B = 4$ ise $\operatorname{tr}(I_3 \otimes B)$ değerini de bulun.
3. $\operatorname{vec}\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ vektörünü yazın. $B = I$ olduğunda @eq:tp-vec içinde $AX$ ifadesinin hangi matrise dönüştüğünü de yazın.
:::
