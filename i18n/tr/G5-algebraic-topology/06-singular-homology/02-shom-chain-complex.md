---
title: "Zincir kompleksleri"
source: content/G5-algebraic-topology/06-singular-homology/02-shom-chain-complex.md
source_hash: "749b4c0b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:shom-examples kısmındaki simit, her boyut için bir tane olmak üzere serbest Abel gruplarının bir dizisini ve her birinden bir alttakine giden bir sınır dönüşümünü verdi. Arka arkaya alınan iki sınır sıfır verdi. Bu kısım böyle dizileri herhangi bir uzaydan ayrı olarak, cebir olarak inceler. Homolojileri, bir çekirdeğin bir görüntüye göre bölüm grubudur ve sonlu üreteçli serbest gruplar için tam sayı matrislerinin Smith normal biçimlerinden okunur.

## Kompleksler ve homolojileri

::: definition def:shom-chain-complex (Zincir kompleksi)
Bir $C$ **değişmeli grupların zincir kompleksi** (chain complex of abelian groups), her $n \in \mathbb{Z}$ için bir tane olmak üzere $C_n$ değişmeli gruplarından ve şu koşulu sağlayan $\partial_n \colon C_n \to C_{n-1}$ homomorfizmalarından oluşan bir ailedir:
$$ \partial_{n-1} \circ \partial_n = 0 \qquad \text{şu değerlerin her biri için: } n . $$ {#eq:shom-dd-zero}
$\partial_n$ dönüşümüne $n$ derecesindeki **sınır homomorfizması** (boundary homomorphism) denir. $Z_n(C) = \ker \partial_n$'nin elemanları $n$-çevrimler, $B_n(C) = \operatorname{im} \partial_{n+1}$'in elemanları $n$-sınırlardır. $n$ derecesindeki **homoloji grubu** (homology group) şu bölüm grubudur:
$$ H_n(C) = Z_n(C) / B_n(C) . $$
:::

::: lean def:shom-chain-complex
:::

@eq:shom-dd-zero koşulu $B_n(C) \subseteq Z_n(C)$ olduğunu söyler, dolayısıyla bölüm grubu tanımlıdır. Aynı sınıftaki iki çevrim homologdur: farkları bir sınırdır. Çoğu zaman indisi yazmaz ve $\partial \partial = 0$ yazarız. Bütün örneklerimizde $n < 0$ için, sonlu örneklerde ayrıca büyük $n$ için $C_n = 0$'dır. Böyle bir kompleksi soldan sağa bir dönüşümler satırı olarak yazarız:
$$ \cdots \to C_2 \xrightarrow{\partial_2} C_1 \xrightarrow{\partial_1} C_0 \to 0 . $$

Bir kompleks, $\ker \partial_n = \operatorname{im} \partial_{n+1}$ olduğunda, @def:quo-exact-sequence tanımındaki anlamda, $C_n$'de tamdır. Demek ki $H_n(C) = 0$, $C$'nin $C_n$'de tam olduğunu söyler ve homoloji, kompleksin tam olmaktan ne kadar uzak olduğunu ölçer.

Örneğin $\partial_1$ dönüşümü $2$ ile çarpma olmak üzere $C_1 = C_0 = \mathbb{Z}$ olsun ve öteki bütün gruplar $0$ olsun. O zaman $Z_1 = \ker \partial_1 = 0$, $Z_0 = \mathbb{Z}$ ve $B_0 = 2 \mathbb{Z}$'dir. Demek ki $H_1(C) = 0$ ve $H_0(C) = \mathbb{Z}/2$'dir. Serbest bir kompleksin homolojisinde burulma olabilir ve bu, @sec:shom-simplicial kısmında $\mathbb{R}P^2$ için olur.

## Zincir dönüşümleri

::: definition def:shom-chain-map (Zincir dönüşümü)
$C$ ve $D$ zincir kompleksleri olsun. Bir $f \colon C \to D$ **zincir dönüşümü** (chain map), şu koşulu sağlayan $f_n \colon C_n \to D_n$ homomorfizmalarından oluşan bir ailedir:
$$ \partial_n \circ f_n = f_{n-1} \circ \partial_n \qquad \text{şu değerlerin her biri için: } n . $$
:::

::: lean def:shom-chain-map
:::

$C_n$'den $D_{n-1}$'e giden dönüşümlerin karesi değişmelidir: önce $f$'yi, sonra $D$'nin sınırını uygulayabiliriz ya da önce $C$'nin sınırını, sonra $f$'yi. Birim dönüşüm bir zincir dönüşümüdür, zincir dönüşümlerinin bileşkesi de öyledir.

::: proposition prop:shom-chain-map-homology (Zincir dönüşümleri homoloji üzerinde etki eder)
Bir $f \colon C \to D$ zincir dönüşümü çevrimleri çevrimlere, sınırları sınırlara gönderir. Demek ki şu homomorfizmaları indükler:
$$ f_* \colon H_n(C) \to H_n(D) , \qquad f_*[z] = [f_n(z)] . $$
$f \colon C \to D$ ve $g \colon D \to E$ zincir dönüşümleri için $(g \circ f)_* = g_* \circ f_*$ olur ve $C$'nin birim dönüşümü $H_n(C)$'nin birim dönüşümünü indükler.
:::

::: proof
$\partial z = 0$ ise $\partial f(z) = f(\partial z) = 0$ olur. $z = \partial c$ ise $f(z) = f(\partial c) = \partial f(c)$ olur. Demek ki $f_n$, $Z_n(C)$'yi $Z_n(D)$'nin içine ve $B_n(C)$'yi $B_n(D)$'nin içine gönderir ve bölüm grupları arasında bir homomorfizma indükler. Bileşkeler için iki formül de temsilciler üzerinde geçerlidir: $(g \circ f)_*[z] = [g(f(z))] = g_* f_* [z]$.
:::

::: lean prop:shom-chain-map-homology
:::

## Zincir homotopileri

İki zincir dönüşümü, eşit olmadan homolojide aynı dönüşümü indükleyebilir. Bunun cebirsel nedeni bir zincir homotopisidir. Kısım 6.5, uzaylar arasındaki dönüşümlerin her homotopisinden bir zincir homotopisi kurar.

::: definition def:shom-chain-homotopy (Zincir homotopisi)
$f, g \colon C \to D$ zincir dönüşümleri olsun. $f$'den $g$'ye bir **zincir homotopisi** (chain homotopy), şu koşulu sağlayan $s_n \colon C_n \to D_{n+1}$ homomorfizmalarından oluşan bir ailedir:
$$ \partial_{n+1} \circ s_n + s_{n-1} \circ \partial_n = g_n - f_n \qquad \text{şu değerlerin her biri için: } n . $$ {#eq:shom-chain-homotopy}
Böyle bir homotopi varsa $f$ ve $g$ zincir homotoptur.
:::

::: lean def:shom-chain-homotopy
:::

$s_n$ dönüşümleri dereceyi bir artırır, dolayısıyla bir zincir dönüşümü değildir. @eq:shom-chain-homotopy eşitliğinin iki teriminin her biri bir $C_n \to D_n$ bileşkesidir.

::: proposition prop:shom-chain-homotopy (Zincir homotop dönüşümler homolojide aynıdır)
$f, g \colon C \to D$ zincir homotop ise her $n$ için $f_* = g_* \colon H_n(C) \to H_n(D)$ olur.
:::

::: proof
$z$ bir $n$-çevrim olsun. O zaman $\partial z = 0$'dır, dolayısıyla @eq:shom-chain-homotopy eşitliği $g(z) - f(z) = \partial s(z) + s(\partial z) = \partial s(z)$ verir. Bu bir sınırdır, dolayısıyla $[g(z)] = [f(z)]$ olur.
:::

::: lean prop:shom-chain-homotopy
:::

Zincir homotopisi, $C$'den $D$'ye giden zincir dönüşümleri üzerinde bir denklik bağıntısıdır. Bir $f \colon C \to D$ zincir dönüşümü, iki özelliği olan bir $g \colon D \to C$ zincir dönüşümü varsa bir zincir homotopi denkliğidir. $g \circ f$ dönüşümü $C$'nin birim dönüşümüne, $f \circ g$ ise $D$'nin birim dönüşümüne zincir homotoptur. O zaman @prop:shom-chain-map-homology ve @prop:shom-chain-homotopy gereğince $g_* f_*$ ve $f_* g_*$ birim dönüşümlerdir. Demek ki $f_*$ her derecede bir izomorfizmadır.

Örneğin $C$, $\partial_1 = 1$ ile $C_1 = C_0 = \mathbb{Z}$ olan kompleks olsun. $C \to C$ sıfır dönüşümü ve $C$'nin birim dönüşümü, $s_0 = 1 \colon C_0 \to C_1$ ve $s_1 = 0$ ile zincir homotoptur. Gerçekten $0$ derecesinde $\partial_1 s_0 = 1$, $1$ derecesinde $s_0 \partial_1 = 1$ elde ederiz. Demek ki bütün $n$ için $H_n(C) = 0$'dır; bunu elle de görebiliriz.

## Matrislerden homoloji

$C$, $C_n = \mathbb{Z}^{c_n}$ olan ve $n < 0$ ve $n > N$ için $c_n = 0$ olan bir kompleks olsun. O zaman her $\partial_n$, $c_{n-1}$ satırı ve $c_n$ sütunu olan bir $D_n$ tam sayı matrisiyle çarpmadır. $r_n$ rankı, $\mathbb{Q}$ üzerindeki ranktır. @thm:fab-smith gereğince $U$ ve $V$ unimodüler matrisleri vardır, öyle ki $U D_n V$ Smith biçimindedir: köşegen elemanları, pozitif olan $d_1 \mid d_2 \mid \cdots \mid d_{r_n}$ ve onlardan sonra sıfırlardır. Bu $d_i$'ler $D_n$'nin değişmez çarpanlarıdır ve $U D_n V$'nin rankı $D_n$ ile aynı $r_n$ sayısıdır. A4 aynı biçimi her esas ideal bölgesi üzerindeki matrisler için ispatlar (@thm:snf-smith). A4'ün vaadi buydu: Smith normal biçimi homolojiyi hesaplar.

::: theorem thm:shom-snf-homology (Smith normal biçimiyle homoloji) {lean="none: Mathlib has the Smith normal form, but not the homology of a chain complex of free groups by it"}
$C$, $C_n = \mathbb{Z}^{c_n}$ olan bir zincir kompleksi olsun ve $\partial_n$'nin rankı $r_n$ olsun. $d_1, \ldots, d_{r_{n+1}}$, $\partial_{n+1}$'in pozitif değişmez çarpanları olsun. O zaman
$$ H_n(C) \cong \mathbb{Z}^{c_n - r_n - r_{n+1}} \oplus \mathbb{Z}/d_1 \oplus \cdots \oplus \mathbb{Z}/d_{r_{n+1}} . $$ {#eq:shom-snf-homology}
:::

$\mathbb{Z}/1 = 0$ çarpanları düşer, dolayısıyla $H_n(C)$'nin burulması $\partial_{n+1}$'in $1$'den büyük değişmez çarpanlarından gelir.

::: proof
$U$ ve $V$ unimodüler olmak üzere $U D_{n+1} V$ Smith biçiminde olsun. $U^{-1}$'in sütunları $\mathbb{Z}^{c_n}$'nin bir $e_1, \ldots, e_{c_n}$ tabanını oluşturur. $r = r_{n+1}$ olmak üzere $D_{n+1} V$'nin sütunları $d_1 e_1, \ldots, d_r e_r$ ve onlardan sonra sıfırlardır. $V$ tersinir olduğundan bunlar $B_n = \operatorname{im} \partial_{n+1}$'i gerer. Demek ki $B_n$'nin tabanı $d_1 e_1, \ldots, d_r e_r$'dir.

$e_1, \ldots, e_r$ vektörleri çevrimlerdir. Gerçekten $d_i e_i$ bir sınırdır, bu yüzden bir çevrimdir; dolayısıyla $d_i \, \partial_n(e_i) = 0$ olur ve $\mathbb{Z}^{c_{n-1}}$'de burulma olmadığından $\partial_n(e_i) = 0$'dır. $A$, $e_1, \ldots, e_r$'nin gerdiği alt grup ve $W = Z_n \cap \langle e_{r+1}, \ldots, e_{c_n} \rangle$ olsun. Her $z$ çevrimi, $a \in A$ ve $w$ öteki taban vektörlerinin gergisinde olmak üzere $a + w$'dir ve $w = z - a$ bir çevrimdir. Demek ki $Z_n = A \oplus W$'dir.

$Z_n$ grubu $D_n$'nin çekirdeğidir. @thm:fab-subgroup-free gereğince serbesttir. Rankı, $D_n$'nin $\mathbb{Q}$ üzerindeki çekirdeğinin $c_n - r_n$ boyutudur. Gerçekten $Z_n$'nin bir tabanı $\mathbb{Q}$ üzerinde doğrusal bağımsız kalır. Bu taban o çekirdeği $\mathbb{Q}$ üzerinde gerer de: çekirdekteki rasyonel bir vektör, elemanlarının bir ortak paydasıyla çarpılınca $Z_n$'dedir. Demek ki $W$ serbesttir ve rankı $c_n - r_n - r$'dir. Şimdi $B_n \subseteq A$'dır ve
$$ H_n = \frac{A \oplus W}{B_n} \cong \frac{A}{B_n} \oplus W \cong \mathbb{Z}/d_1 \oplus \cdots \oplus \mathbb{Z}/d_r \oplus \mathbb{Z}^{c_n - r_n - r} . $$
:::

Yukarıdaki $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ örneği için $c_1 = c_0 = 1$, $r_1 = 1$'dir ve $\partial_1$'in değişmez çarpanı $2$'dir. Teorem, daha önce olduğu gibi, $H_0 \cong \mathbb{Z}^{1 - 0 - 1} \oplus \mathbb{Z}/2$ ve $H_1 \cong \mathbb{Z}^{1 - 1 - 0} = 0$ verir.

İspat, gruplardan fazlasını verir. $d_i > 1$ olan $e_i$ vektörleri, sınıfları burulmayı üreten çevrimlerdir ve $W$'nin bir tabanı, sınıfları serbest parçanın bir tabanını oluşturan çevrimler verir. Bir bilgisayar bunları $U$ ve $V$'den bulur.

## Algoritma

Hesap iki adım gerektirir: her sınır matrisinin Smith normal biçimi ve @thm:shom-snf-homology teoremindeki sayım. @thm:fab-smith teoreminin ispatı, satır ve sütun işlemleri olarak yazılmış birinci adımdır.

::: algorithm alg:shom-snf (Bir tam sayı matrisinin Smith normal biçimi)
1. girdi: $m$ satırlı ve $n$ sütunlu bir $A$ tam sayı matrisi; $t = 0$ alın
2. $A[t..m, t..n]$ bloğu sıfırsa $a_{00}, \ldots, a_{t-1, t-1}$ elemanlarını ve $t$ rankını döndürün
3. bloğun, mutlak değeri sıfırdan farklı ve en küçük olan bir elemanını, iki satırın ve iki sütunun yerlerini değiştirerek $(t, t)$ yerine taşıyın
4. her $i > t$ satırı için, $q = \lfloor a_{it} / a_{tt} \rfloor$ ile $t$ satırının $q$ katını $i$ satırından çıkarın. Aynısını $j > t$ sütunları için yapın. $t$ satırında ya da $t$ sütununda sıfırdan farklı bir eleman kalırsa adım 3'e gidin
5. $i, j > t$ olan bir $a_{ij}$ elemanı $a_{tt}$'ye bölünmüyorsa $i$ satırını $t$ satırına ekleyin ve adım 4'e gidin
6. $a_{tt} < 0$ ise $t$ satırını $-1$ ile çarpın; $t = t + 1$ alın ve adım 2'ye gidin
:::

Adım 3'ten her geçiş, bloktaki en küçük mutlak değeri küçültür, dolayısıyla döngüler durur. İşlemler $\mathbb{Z}$ üzerinde tersinirdir, dolayısıyla değişmez çarpanları korur. Sonuçta $a_{00} \mid a_{11} \mid \cdots$ olur, çünkü adım 5, $a_{tt}$'nin sonraki bütün elemanları bölmesini sağlar.

::: algorithm alg:shom-homology (Sınır matrislerinden homoloji)
1. girdi: $c_0, \ldots, c_N$ rankları ve $D_1, \ldots, D_N$ sınır matrisleri; $D_n$ matrisi $c_{n-1} \times c_n$ boyutundadır
2. $1$'den $N$'ye kadar her $n$ için $D_n$'nin değişmez çarpanlarını @alg:shom-snf ile bulun ve $r_n$ onların sayısı olsun; $r_0 = r_{N+1} = 0$ alın
3. $0$'dan $N$'ye kadar her $n$ için $b_n = c_n - r_n - r_{n+1}$ olsun
4. $T_n$, $D_{n+1}$'in $1$'den büyük değişmez çarpanlarının listesi olsun
5. her $n$ için $H_n \cong \mathbb{Z}^{b_n} \oplus \bigoplus_{d \in T_n} \mathbb{Z}/d$ döndürün
:::

`examples/G5/homology/homology.go` dosyasındaki `SNF` ve `Homology` fonksiyonları bu iki algoritmayı izler. Bir kompleksin matrislerinin elemanları $0$ ve $\pm 1$'dir, ama @alg:shom-snf algoritmasının ara elemanları büyüyebilir. Program `math/big` tam sayılarıyla çalışır, bu yüzden bunlar taşamaz.

::: example ex:shom-triangle (Bir üçgenin sınırı)
$C_1 = \mathbb{Z}^3$'ün tabanı $[0, 1]$, $[0, 2]$, $[1, 2]$ ve $C_0 = \mathbb{Z}^3$'ün tabanı $0$, $1$, $2$ olsun. $\partial [i, j] = j - i$ alın. O zaman
$$ D_1 = \begin{pmatrix} -1 & -1 & 0 \\ 1 & 0 & -1 \\ 0 & 1 & 1 \end{pmatrix} . $$
Üçüncü sütun, ikinci eksi birincidir ve ilk ikisi bağımsızdır, dolayısıyla $r_1 = 2$'dir. @alg:shom-snf $D_1$'i $\operatorname{diag}(1, 1, 0)$'a indirger. $r_0 = r_2 = 0$ ile $H_0 \cong \mathbb{Z}^{3 - 0 - 2} = \mathbb{Z}$ ve $H_1 \cong \mathbb{Z}^{3 - 2 - 0} = \mathbb{Z}$ elde ederiz. $[0, 1] - [0, 2] + [1, 2]$ çevrimi $H_1$'i üretir: üçgenin çevresinde bir kez dolanır.
:::

::: check chk:shom-chain-complex
1. $\partial_2(x) = (3x, 0)$ ve $\partial_1(x, y) = 0$ ile $C_2 = \mathbb{Z}$, $C_1 = \mathbb{Z}^2$ ve $C_0 = \mathbb{Z}$ olsun. $H_0$, $H_1$ ve $H_2$'yi bulun.
2. Bütün $n$ için $f_n = 0$ olan bir $f \colon C \to D$ zincir dönüşümünün sıfır dönüşümünü indüklediğini ve $s = 0$ ile $f' = 0$'a zincir homotop olduğunu gösterin.
3. Bir kompleks için $c_0 = 4$, $c_1 = 6$, $c_2 = 4$, $r_1 = 3$ ve $r_2 = 3$'tür ve bütün değişmez çarpanlar $1$'e eşittir. Homolojisini bulun.
:::
