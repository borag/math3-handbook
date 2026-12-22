---
title: Çözümler
source: content/A1-linear-algebra/03-matrices/solutions.md
source_hash: "07a16e03"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:matrices-as-maps
1. $A = \begin{bmatrix} 2 & 3 & 4 \\ 3 & 4 & 5 \end{bmatrix}$ ve $A(1, 0, -1) = (2 - 4, 3 - 5) = (-2, -2)$.
2. $\mathbf{e}_1$ ve $\mathbf{e}_2$'nin görüntüleri sütunlardır: $\begin{bmatrix} 1 & 0 \\ 2 & -1 \end{bmatrix}$.
3. $\begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}$ ve $(3, 4)$ noktası $(3, -4)$ noktasına gider.
:::

::: answer chk:product
1. $AB = \begin{bmatrix} 4 & 1 \\ 2 & 2 \end{bmatrix}$ ve $BA = \begin{bmatrix} 3 & 3 \\ 1 & 3 \end{bmatrix}$. Bunlar birbirinden farklıdır.
2. $AB$ tanımlıdır ve $2 \times 4$ boyutundadır. $BA$ tanımlı değildir, çünkü $B$'nin 4 sütunu, $A$'nın 2 satırı vardır.
3. $R_\alpha R_\beta$ çarpımının $(1, 1)$ elemanı $\cos\alpha\cos\beta - \sin\alpha\sin\beta = \cos(\alpha + \beta)$, $(2, 1)$ elemanı $\sin\alpha\cos\beta + \cos\alpha\sin\beta = \sin(\alpha + \beta)$ olur. İkinci sütun aynı biçimde bulunur. Çarpım önce $\beta$ kadar, sonra $\alpha$ kadar döndürür.
:::

::: answer chk:inverses
1. $ad - bc = 8 - 7 = 1$ olduğundan ters $\begin{bmatrix} 2 & -7 \\ -1 & 4 \end{bmatrix}$ olur. $A$ ile çarpımı $\begin{bmatrix} 8 - 7 & -14 + 14 \\ 2 - 2 & -7 + 8 \end{bmatrix} = I$ verir.
2. $4 - t^2 = 0$ olduğunda, yani $t = 2$ ya da $t = -2$ için.
3. $AA = I$ olduğundan $A^{-1} = A$. Yer değiştirme matrisi $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ bir örnektir: iki yer değiştirme başlangıca geri getirir.
:::

::: answer chk:elementary-matrices
1. $E_{31}(4) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 4 & 0 & 1 \end{bmatrix}$ ve tersi $E_{31}(-4)$'tür, aynı yerde $-4$ bulunur.
2. $P_{12}A = \begin{bmatrix} 3 & 4 \\ 1 & 2 \end{bmatrix}$ satırların yerini değiştirir. $AP_{12} = \begin{bmatrix} 2 & 1 \\ 4 & 3 \end{bmatrix}$ sütunların yerini değiştirir.
3. $\begin{bmatrix} 1 & 0 \\ 3 & 2 \end{bmatrix} = E_{21}(3)\,D_2(2) = \begin{bmatrix} 1 & 0 \\ 3 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$. Başka çarpımlar da doğrudur.
:::

::: answer chk:transpose
1. $\begin{bmatrix} 1 & 3 \\ 0 & -1 \\ 2 & 4 \end{bmatrix}$.
2. $(A + A^{\mathsf T})^{\mathsf T} = A^{\mathsf T} + (A^{\mathsf T})^{\mathsf T} = A^{\mathsf T} + A$.
3. $\mathbf{u}\mathbf{u}^{\mathsf T} = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$ ve $\mathbf{u}^{\mathsf T}\mathbf{u} = 1 + 4 = 5$.
:::

::: answer chk:blocks
1. Bloklar $\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ ve $\begin{bmatrix} 5 \end{bmatrix}$'tir. Her bloğun tersini alın: ters matris $\begin{bmatrix} -2 & 1 & 0 \\ \tfrac32 & -\tfrac12 & 0 \\ 0 & 0 & \tfrac15 \end{bmatrix}$ olur.
2. $B$'nin satırları da aynı biçimde bölünmelidir, $4 = 1 + 3$.
3. $\begin{bmatrix} I & B \\ 0 & I \end{bmatrix}^2 = \begin{bmatrix} I & B + B \\ 0 & I \end{bmatrix} = \begin{bmatrix} I & 2B \\ 0 & I \end{bmatrix}$.
:::

::: answer chk:lu
1. Çarpan $l_{21} = 2$ olduğundan $L = \begin{bmatrix} 1 & 0 \\ 2 & 1 \end{bmatrix}$ ve $U = \begin{bmatrix} 2 & 3 \\ 0 & 1 \end{bmatrix}$.
2. $L\mathbf{c} = (1, 3)$ denkleminden $\mathbf{c} = (1, 1)$ bulunur. Sonra $U\mathbf{x} = (1, 1)$ denkleminden $x_2 = 1$ ve $x_1 = (1 - 3)/2 = -1$ çıkar.
3. $P = \begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix}$. $P$'nin sütunları $\mathbf{e}_2$, $\mathbf{e}_3$, $\mathbf{e}_1$'dir. $P^{\mathsf T}P$'nin $(i, j)$ elemanı $i$. ve $j$. sütunların iç çarpımıdır; bu $i = j$ için 1, $i \neq j$ için 0'dır.
:::

::: answer chk:walks
1. $A = \begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 0 \end{bmatrix}$ ve $A^2 = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 2 & 0 \\ 1 & 0 & 1 \end{bmatrix}$. $(A^2)_{13} = 1$, uzunluğu 2 olan tek yürüyüşü, yani $1, 2, 3$ yürüyüşünü sayar.
2. $1, 2, 1, 2$; $1, 3, 1, 2$; $1, 4, 1, 2$; $1, 2, 3, 2$; $1, 4, 3, 2$.
3. $A^{\mathsf T} = A$ olduğundan @prop:transpose-product ile $(A^k)^{\mathsf T} = (A^{\mathsf T})^k = A^k$ olur. Sözle: $i$'den $j$'ye giden bir yürüyüş geriye doğru okunursa $j$'den $i$'ye giden bir yürüyüştür.
:::

## Alıştırmalar

::: solution exr:products-small
1. $AB = \begin{bmatrix} 7 & 1 \\ -2 & 0 \end{bmatrix}$, $BA = \begin{bmatrix} 3 & 5 \\ 2 & 4 \end{bmatrix}$ ve $A^2 = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} = I$. Yani $AB \neq BA$ ve $A$ kendi tersidir.
2. $AC$ tanımlıdır, çünkü $A$'nın 2 sütunu, $C$'nin 2 satırı vardır. Boyutu $2 \times 3$'tür: $AC = \begin{bmatrix} -1 & 2 & 2 \\ 1 & -1 & 0 \end{bmatrix}$. $CA$ tanımlı değildir, çünkü $C$'nin 3 sütunu, $A$'nın 2 satırı vardır.
3. $A(2, -1) = 2(1, 0) - (2, -1) = (0, 1)$.
:::

::: solution exr:inverses-small
1. $ad - bc = 6 - 5 = 1$ olduğundan @eq:inverse-two ile ters $\begin{bmatrix} 2 & -1 \\ -5 & 3 \end{bmatrix}$ olur. Kontrol: $\begin{bmatrix} 3 & 1 \\ 5 & 2 \end{bmatrix} \begin{bmatrix} 2 & -1 \\ -5 & 3 \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}$.
2. $ad - bc = 4 - 4 = 0$ olduğundan ters yoktur. İkinci sütun birincinin iki katıdır, bu yüzden $A(2, -1) = \mathbf{0}$ olur ve hiçbir matris $\mathbf{0}$'ı $(2, -1)$'e geri getiremez.
3. $[\,A \;\, I\,]$ üzerinde Gauss-Jordan: $R_1 \to R_1 - 2R_2$ ve $R_3 \to \tfrac13 R_3$. Ters $\begin{bmatrix} 1 & -2 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & \tfrac13 \end{bmatrix}$ olur.
4. $R_1 \to R_1 - R_2$ ve $R_2 \to R_2 - R_3$ sol yarıda $I$'yı verir. Ters $\begin{bmatrix} 1 & -1 & 0 \\ 0 & 1 & -1 \\ 0 & 0 & 1 \end{bmatrix}$ olur. $A$'nın 1. satırı ile bu matrisin sütunlarının çarpımı $1$, $-1 + 1 = 0$ ve $-1 + 1 = 0$ verir; diğer satırlar için de aynı biçimde devam edilir.
:::

::: solution exr:lu-three
1. Sütun 1: $l_{21} = 2$ ve $l_{31} = 4$ çarpanları $(0, 1, 1)$ ve $(0, 3, 5)$ satırlarını verir. Sütun 2: $l_{32} = 3$ çarpanı $(0, 0, 2)$ satırını verir. Böylece
$$ L = \begin{bmatrix} 1 & 0 & 0 \\ 2 & 1 & 0 \\ 4 & 3 & 1 \end{bmatrix}, \qquad U = \begin{bmatrix} 2 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 2 \end{bmatrix} . $$
2. $L\mathbf{c} = (4, 10, 24)$: $c_1 = 4$, $c_2 = 10 - 8 = 2$, $c_3 = 24 - 16 - 6 = 2$. $U\mathbf{x} = (4, 2, 2)$: $x_3 = 1$, $x_2 = 2 - 1 = 1$, $x_1 = (4 - 1 - 1)/2 = 1$. Yani $\mathbf{x} = (1, 1, 1)$ ve $A(1, 1, 1) = (4, 10, 24)$ bunu doğrular.
3. $\begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ l & 1 \end{bmatrix} \begin{bmatrix} a & b \\ 0 & d \end{bmatrix} = \begin{bmatrix} a & b \\ la & lb + d \end{bmatrix}$ olsun. $(1, 1)$ elemanı $a = 0$ verir, sonra $(2, 1)$ elemanı $1 = la = 0$ verir, bu yanlıştır. $P = P_{12}$ ile $PA = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ zaten üst üçgendir, yani $L = I$ ve $U = PA$.
:::

::: solution exr:transpose-practice
1. $AB = \begin{bmatrix} 5 & 2 & -1 \\ 11 & 4 & -3 \\ 17 & 6 & -5 \end{bmatrix}$, dolayısıyla $(AB)^{\mathsf T} = \begin{bmatrix} 5 & 11 & 17 \\ 2 & 4 & 6 \\ -1 & -3 & -5 \end{bmatrix}$. $B^{\mathsf T} = \begin{bmatrix} 1 & 2 \\ 0 & 1 \\ -1 & 0 \end{bmatrix}$ ve $A^{\mathsf T} = \begin{bmatrix} 1 & 3 & 5 \\ 2 & 4 & 6 \end{bmatrix}$ ile $B^{\mathsf T}A^{\mathsf T}$ çarpımı aynı matrisi verir.
2. $A^{\mathsf T}A = \begin{bmatrix} 1 + 9 + 25 & 2 + 12 + 30 \\ 2 + 12 + 30 & 4 + 16 + 36 \end{bmatrix} = \begin{bmatrix} 35 & 44 \\ 44 & 56 \end{bmatrix}$. Her eleman $A$'nın iki sütununun iç çarpımıdır ve iç çarpım sıraya bağlı değildir.
3. $\begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix} \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} = \begin{bmatrix} 0 & 1 \\ 2 & 0 \end{bmatrix}$. Simetrik değildir (@pit:symmetric-product).
:::

::: solution exr:powers
1. $A^2 = \begin{bmatrix} 1 & 2 \\ 0 & 1 \end{bmatrix}$ ve $A^3 = \begin{bmatrix} 1 & 3 \\ 0 & 1 \end{bmatrix}$. Tahmin $A^n = \begin{bmatrix} 1 & n \\ 0 & 1 \end{bmatrix}$ biçimindedir. $n = 1$ için doğrudur. $n$ için doğruysa $A^{n+1} = A^nA = \begin{bmatrix} 1 & 1 + n \\ 0 & 1 \end{bmatrix}$ olur. Her kuvvet bir kaymadır ve kaymalar toplanır.
2. $D^n = \begin{bmatrix} 2^n & 0 \\ 0 & (-1)^n \end{bmatrix}$. Köşegen bir matriste her köşegen elemanı aynı kuvvete yükseltilir.
3. $R^2 = \begin{bmatrix} -1 & 0 \\ 0 & -1 \end{bmatrix} = -I$, yani $180^\circ$ dönme; her $\mathbf{x}$ noktasını $-\mathbf{x}$'e götürür. $R^4 = (-I)^2 = I$: dört çeyrek tur her noktayı yerine geri getirir.
4. $N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$. $\mathbf{e}_2$'yi $\mathbf{e}_1$'e, $\mathbf{e}_1$'i $\mathbf{0}$'a gönderir, bu yüzden iki adım her vektörü $\mathbf{0}$'a gönderir.
:::

::: solution exr:geometric-maps
1. $\mathbf{e}_1 \mapsto -\mathbf{e}_1$ ve $\mathbf{e}_2 \mapsto \mathbf{e}_2$, dolayısıyla matris $\begin{bmatrix} -1 & 0 \\ 0 & 1 \end{bmatrix}$ olur.
2. $\mathbf{e}_1 \mapsto \tfrac{1}{\sqrt2}(1, 1)$ ve $\mathbf{e}_2 \mapsto \tfrac{1}{\sqrt2}(-1, 1)$, dolayısıyla matris $\tfrac{1}{\sqrt2} \begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix}$ olur. Bu, $\theta = 45^\circ$ için $R_\theta$'dır.
3. Doğrunun $\mathbf{e}_1$'e en yakın noktası $(\tfrac12, \tfrac12)$'dir, $\mathbf{e}_2$ için de aynıdır. Yani $P = \begin{bmatrix} \tfrac12 & \tfrac12 \\ \tfrac12 & \tfrac12 \end{bmatrix}$.
4. $y = x$ doğrusuna göre yansıma $P_{12} = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$'dir ve önce o etki eder, bu yüzden sağda durur: $R_{90}P_{12} = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix} \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} = \begin{bmatrix} -1 & 0 \\ 0 & 1 \end{bmatrix}$. Bu, 1. maddedeki $y$ eksenine göre yansımadır. Bir noktada: $(x, y) \mapsto (y, x) \mapsto (-x, y)$.
5. $P^2$'nin her elemanı $\tfrac14 + \tfrac14 = \tfrac12$'dir, yani $P^2 = P$. İlk izdüşüm her noktayı doğru üzerine koyar ve doğru üzerindeki bir nokta kendi en yakın noktasıdır, bu yüzden ikinci izdüşüm onu oynatmaz.
:::

::: solution exr:commuting
1. $N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ olmak üzere $A = I + N$ yazın. O zaman $AB = BA$ ancak ve ancak $NB = BN$ ise geçerlidir. $B = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$ için $NB = \begin{bmatrix} c & d \\ 0 & 0 \end{bmatrix}$ ve $BN = \begin{bmatrix} 0 & a \\ 0 & c \end{bmatrix}$. Yani $c = 0$ ve $d = a$: cevap, $\begin{bmatrix} a & b \\ 0 & a \end{bmatrix}$ biçimindeki bütün matrislerdir.
2. $DB = \begin{bmatrix} a & b \\ 2c & 2d \end{bmatrix}$ ve $BD = \begin{bmatrix} a & 2b \\ c & 2d \end{bmatrix}$. Yani $b = 2b$ ve $2c = c$, bunlar $b = c = 0$ verir: cevap, bütün köşegen matrislerdir.
3. Her matrisle değişmeli olan bir $B$ matrisi $A$ ile ve $D$ ile de değişmelidir. 2. maddeye göre köşegendir, yani $b = 0$ ve 1. maddeye göre $d = a$. Yani $B = aI$. Tersine, her $M$ için $(cI)M = cM = M(cI)$.
:::

::: solution exr:block-triangular-inverse
1. @prop:block-product gereğince
$$ \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} \begin{bmatrix} A^{-1} & -A^{-1}BD^{-1} \\ 0 & D^{-1} \end{bmatrix} = \begin{bmatrix} AA^{-1} & -AA^{-1}BD^{-1} + BD^{-1} \\ 0 & DD^{-1} \end{bmatrix} = \begin{bmatrix} I & 0 \\ 0 & I \end{bmatrix} . $$
Diğer sırada köşe bloğu $A^{-1}B - A^{-1}BD^{-1}D = 0$ olur ve köşegen bloklar $I$'dır.
2. $M$'yi $2 \times 2$ bloklara bölün: $A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$, $B = \begin{bmatrix} 1 & 0 \\ 2 & 1 \end{bmatrix}$ ve $D = I$. O zaman $A^{-1} = \begin{bmatrix} 1 & -1 \\ 0 & 1 \end{bmatrix}$ ve $-A^{-1}B = -\begin{bmatrix} -1 & -1 \\ 2 & 1 \end{bmatrix}$, dolayısıyla
$$ M^{-1} = \begin{bmatrix} 1 & -1 & 1 & 1 \\ 0 & 1 & -2 & -1 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix} . $$
3. $\begin{bmatrix} A & 0 \\ C & D \end{bmatrix}^{-1} = \begin{bmatrix} A^{-1} & 0 \\ -D^{-1}CA^{-1} & D^{-1} \end{bmatrix}$. Bunu bulmak için $\begin{bmatrix} A^{-1} & 0 \\ X & D^{-1} \end{bmatrix}$ biçiminde bir ters arayın. Çarpımın köşe bloğu $CA^{-1} + DX$'tir ve bu $X = -D^{-1}CA^{-1}$ için $0$ olur. Diğer sırada köşe bloğu $XA + D^{-1}C = 0$ olur. 1. maddenin devriğini de alabilirsiniz.
:::

::: solution exr:counting-walks
1. Komşuluk matrisi $A = \begin{bmatrix} 0 & 1 & 0 & 0 \\ 1 & 0 & 1 & 0 \\ 0 & 1 & 0 & 1 \\ 0 & 0 & 1 & 0 \end{bmatrix}$'tir. Karesi $A^2 = \begin{bmatrix} 1 & 0 & 1 & 0 \\ 0 & 2 & 0 & 1 \\ 1 & 0 & 2 & 0 \\ 0 & 1 & 0 & 1 \end{bmatrix}$'dir. Küpü $A^3 = \begin{bmatrix} 0 & 2 & 0 & 1 \\ 2 & 0 & 3 & 0 \\ 0 & 3 & 0 & 2 \\ 1 & 0 & 2 & 0 \end{bmatrix}$'tür.
2. Yürüyüşler $1, 2, 1, 2$ ve $1, 2, 3, 2$'dir. Bu iki yürüyüştür ve $(A^3)_{12} = 2$.
3. $(A^2)_{ii} = \sum_k a_{ik}a_{ki} = \sum_k a_{ik}^2 = \sum_k a_{ik}$, çünkü $a_{ki} = a_{ik}$ ve her eleman 0 ya da 1'dir. Son toplam $i$'nin komşularını sayar. Sözle: $i$'den yine $i$'ye giden uzunluğu 2 olan bir yürüyüş bir komşuya gider ve geri döner.
4. Her ayrıt tek numaralı bir köşeyi çift numaralı bir köşeye bağlar. Bu yüzden yürüyüşün her adımı köşenin paritesini değiştirir ve $i$'den başlayan ve uzunluğu $k$ olan bir yürüyüş, $j - i - k$ sayısı çift olan bir $j$ köşesinde biter. $k + i + j$ tek sayı olduğunda $j - i - k$ de tek sayıdır, yani yürüyüş yoktur ve eleman 0'dır. $A^2$ ve $A^3$'ün satranç tahtası örüntüsü bunu gösterir.
:::

::: solution exr:translation-trick
1. $T(a, b)(x, y, 1) = (x + a \cdot 1, y + b \cdot 1, 1) = (x + a, y + b, 1)$.
2. İki matrisin çarpımının üçüncü sütunu $(a + c, b + d, 1)$, ilk iki sütunu $\mathbf{e}_1$, $\mathbf{e}_2$'dir, yani çarpım $T(a + c, b + d)$'dir. Önce $(a, b)$ kadar, sonra $(c, d)$ kadar kaydırmak, toplam kadar kaydırmaktır. Yani $T(a, b)T(-a, -b) = T(0, 0) = I$ ve $T(a, b)$'nin tersi $T(-a, -b)$'dir.
3. @prop:block-product gereğince $\hat M \begin{bmatrix} \mathbf{x} \\ 1 \end{bmatrix} = \begin{bmatrix} M\mathbf{x} + \mathbf{0} \\ \mathbf{0}^{\mathsf T}\mathbf{x} + 1 \end{bmatrix} = \begin{bmatrix} M\mathbf{x} \\ 1 \end{bmatrix}$.
4. İlk hareket önce etki eder, bu yüzden sağda durur: matris $T(1, 0)\,\hat R_{90}\,T(-1, 0)$'dır. Sonra
$$ \hat R_{90}\,T(-1, 0) = \begin{bmatrix} 0 & -1 & 0 \\ 1 & 0 & -1 \\ 0 & 0 & 1 \end{bmatrix}, \qquad T(1, 0)\,\hat R_{90}\,T(-1, 0) = \begin{bmatrix} 0 & -1 & 1 \\ 1 & 0 & -1 \\ 0 & 0 & 1 \end{bmatrix} . $$
$(1, 0, 1)$'i $(0 + 0 + 1, 1 + 0 - 1, 1) = (1, 0, 1)$'e gönderir, yani $(1, 0)$'ı yerinde tutar. Orijini $(1, -1)$'e gönderir; bu, orijinin $(1, 0)$ etrafında $90^\circ$ döndürülmüş hâlidir.
:::

::: solution exr:symmetric-split
1. $S^{\mathsf T} = \tfrac12 (A^{\mathsf T} + A) = S$ ve $K^{\mathsf T} = \tfrac12 (A^{\mathsf T} - A) = -K$. Toplam $S + K = \tfrac12 A + \tfrac12 A = A$'dır.
2. $S + K = S' + K'$ eşitliğinden $X = S - S' = K' - K$ elde ederiz. Bu $X$, simetrik matrislerin farkı olarak simetriktir ve çarpık simetrik matrislerin farkı olarak çarpık simetriktir. Yani $X = X^{\mathsf T} = -X$, bu da $X = 0$ verir. Yani $S' = S$ ve $K' = K$.
3. $\begin{bmatrix} 1 & 2 \\ 4 & 3 \end{bmatrix} = \begin{bmatrix} 1 & 3 \\ 3 & 3 \end{bmatrix} + \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$.
4. $\mathbf{x}^{\mathsf T}K\mathbf{x}$ sayısı $1 \times 1$ bir matristir, bu yüzden devriğine eşittir: $\mathbf{x}^{\mathsf T}K^{\mathsf T}\mathbf{x} = -\mathbf{x}^{\mathsf T}K\mathbf{x}$. Yani 0'dır. O zaman $\mathbf{x}^{\mathsf T}A\mathbf{x} = \mathbf{x}^{\mathsf T}S\mathbf{x} + \mathbf{x}^{\mathsf T}K\mathbf{x} = \mathbf{x}^{\mathsf T}S\mathbf{x}$.
:::

::: hint exr:one-sided-inverse-proof
1. $B\mathbf{x} = \mathbf{0}$ eşitliğini soldan $A$ ile çarpın: $\mathbf{x} = AB\mathbf{x} = A\mathbf{0} = \mathbf{0}$.
2. $[\,B \;\, \mathbf{y}\,]$ matrisli homojen sistemin $n + 1$ bilinmeyeni ve $n$ denklemi vardır, bu yüzden sıfırdan farklı bir $(\mathbf{w}, t)$ çözümü vardır, $B\mathbf{w} + t\mathbf{y} = \mathbf{0}$. $t = 0$ ise $\mathbf{w} \neq \mathbf{0}$ için $B\mathbf{w} = \mathbf{0}$ olur, bu 1. maddeye aykırıdır. Yani $t \neq 0$ ve $\mathbf{z} = -\mathbf{w}/t$ işe yarar.
3. $BA\mathbf{y} = BAB\mathbf{z} = B(AB)\mathbf{z} = B\mathbf{z} = \mathbf{y}$. $\mathbf{y} = \mathbf{e}_j$ alın; $BA$'nın $j$. sütununun $\mathbf{e}_j$ olduğunu görürsünüz. Lean ifadesi math3-lean'in `Exercises` kütüphanesindedir.
:::

::: hint exr:nilpotent
1. Çarpımı açın. Toplam sadeleşir ve $I - N^k = I$ olur. Diğer sıradaki çarpım aynı toplamdır; ya da @thm:one-sided-inverse kullanın.
2. $N^2 = \begin{bmatrix} 0 & 0 & 3 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}$ ve $N^3 = 0$, dolayısıyla $(I - N)^{-1} = I + N + N^2 = \begin{bmatrix} 1 & 1 & 5 \\ 0 & 1 & 3 \\ 0 & 0 & 1 \end{bmatrix}$. Bir çarpımla kontrol edin.
3. $j - i < k$ olduğunda $(N^k)_{ij} = 0$ olduğunu $k$ üzerinden tümevarımla gösterin. Tümevarım adımında @eq:product-entry kullanılır: $(N^kN)_{ij} = \sum_l (N^k)_{il}\,n_{lj}$ içinde sıfırdan farklı bir terim için $l - i \geq k$ ve $j - l \geq 1$ gerekir.
4. $N$ tersinirse @prop:inverse-product gereğince $N^k$ de tersinirdir. Ama $N^k = 0$ ve her $\mathbf{x}$ için $0\mathbf{x} = \mathbf{0}$.
:::

::: hint exr:second-difference-lu
1. $k$. adımdan önce $k$. satırın $(0, \dots, 0, p_k, -1, 0, \dots)$ olduğunu, pivot $p_k$'nin $k$. sütunda bulunduğunu ve $k + 1$ ile $n$ arasındaki satırların hâlâ $K_n$'nin satırları olduğunu gösterin. $k$. adım yalnızca $k + 1$. satırı, $-1/p_k$ çarpanıyla değiştirir ve yeni pivot $p_{k+1} = 2 - 1/p_k$ olur. $p_1 = 2$ ve $p_k = \tfrac{k+1}{k}$ ile bu, $p_{k+1} = 2 - \tfrac{k}{k+1} = \tfrac{k+2}{k+1}$ verir.
2. $U$'nun köşegeninde pivotlar, üstünde $-1$ vardır. $L$'nin köşegeninin altında çarpanlar vardır. $2 \cdot \tfrac32 \cdot \tfrac43 \cdots \tfrac{n+1}{n}$ çarpımı sadeleşerek $n + 1$ olur. Bölüm 7 bu sayının $K_n$'nin determinantı olduğunu gösterir.
3. $K_3$'ün 2. satırı ile $\begin{bmatrix} 3 & 2 & 1 \\ 2 & 4 & 2 \\ 1 & 2 & 3 \end{bmatrix}$ matrisinin sütunlarının çarpımı $-3 + 4 - 1 = 0$, $-2 + 8 - 2 = 4$ ve $-1 + 4 - 3 = 0$ verir. 1. ve 3. satırlar için de aynısını yapın.
:::

::: hint exr:triangular-products
1. $(LM)_{ij} = \sum_k l_{ik}m_{kj}$ içinde sıfırdan farklı bir terim için $k \leq i$ ve $j \leq k$ gerekir, yani $j \leq i$. $i = j$ için yalnızca $k = i$ kalır, bu yüzden köşegen elemanlar çarpılır.
2. Birim alt üçgen bir matrisi $L = I - N$ diye yazın; burada $N$ köşegeni sıfır olan alt üçgen bir matristir. @exr:nilpotent alıştırmasının 3. maddesinin devriği $N^n = 0$ verir, yani $L^{-1} = I + N + \dots + N^{n-1}$. 1. maddeye göre her terim alt üçgendir.
3. $U = DV$ yazın; $D$, $U$'nun köşegeni ve $V = D^{-1}U$ birim üst üçgendir. O zaman $U^{-1} = V^{-1}D^{-1}$ olur ve $V^{-1}$ için 2. maddenin devriği yeter.
4. Hem alt hem üst üçgen olan bir matris köşegendir ve birim, köşegenin 1 olması demektir. @thm:lu içinde $L_1U_1 = L_2U_2$ eşitliği $L_2^{-1}L_1 = U_2U_1^{-1}$ verir. Sol taraf birim alt üçgen, sağ taraf üst üçgendir, bu yüzden ikisi de $I$'dır.
:::

::: hint exr:trace-ab
1. $\operatorname{tr}(AB) = \sum_{i=1}^m \sum_{j=1}^n a_{ij}b_{ji}$ ve $\operatorname{tr}(BA) = \sum_{j=1}^n \sum_{i=1}^m b_{ji}a_{ij}$. İki çift toplamın terimleri aynıdır.
2. 1\. maddeye göre $\operatorname{tr}(AB - BA) = 0$, ama $\operatorname{tr} I = n$.
3. $A = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$, $B = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ ve $C = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$ deneyin. O zaman $ABC = A$ olur ve izi 1'dir; $AC = 0$ olduğundan $ACB = 0$'dır. $ABC$'den $BCA$'ya döngüsel bir değişiklik izi asla değiştirmez: bu, $A$ ve $BC$ çarpanlarına uygulanan 1. maddedir.
:::

::: hint exr:strassen
1. Her $M_k$'yi açın ve benzer terimleri bir araya getirin. Örneğin $M_1 + M_4 - M_5 + M_7$'nin on iki terimi vardır ve $a_{11}b_{11} + a_{12}b_{21}$ dışında hepsi ikişer ikişer birbirini götürür. $M_k$ içindeki her çarpımda $a$ solda, $b$ sağda kalır, bu yüzden ispat bloklar için de çalışır.
2. $k$ düzeyle, boyutu $n$ olan her çarpım boyutu $n/2$ olan 7 çarpıma dönüşür, bu yüzden boyutu 1 olan $7^k$ çarpım kalır. $7^k = 2^{k\log_2 7} = n^{\log_2 7}$ eşitliğini kullanın.
3. 18 toplama, boyutu $n/2$ olan bloklarla yapılır, yani $T(n) = 7T(n/2) + 18(n/2)^2$. Geometrik seriyi toplayın: $T(2^k) \leq 7^k + 18 \cdot 4^{k-1} \sum_{i=0}^{k-1} (7/4)^i \leq 7 \cdot 7^k$.
4. @alg:matrix-product ve @sec:blocks kısmındaki bloklu çarpımla karşılaştırın. $s$'nin tipik değerleri yüzler mertebesindedir. Hızlı yöntemin hatası $n$ ile, @alg:matrix-product algoritmasının hatasından daha hızlı büyür; hızlı çarpımları [@golubvanloan2013, Kısım 1.3] ele alır.
:::

::: hint exr:band-lu-count
1. $k$ adımı üzerinden tümevarım kullanın. $k$. satırın sıfırdan farklı elemanları yalnızca $k$ ile $k + w$ arasındaki sütunlardadır ve yalnızca $k + 1$ ile $k + w$ arasındaki satırların $k$. sütunda sıfırdan farklı bir elemanı vardır. Bu yüzden adım yalnızca $U$'nun $k + 1$ ile $k + w$ arasındaki satırlarında ve sütunlarında bulunan $w \times w$ bloğunu değiştirir ve bu blok bandın içindedir.
2. Her adım $w$ çarpan üretir ve her çarpan bir çarpma ve bir çıkarmayla $w$ elemanı değiştirir. Bu, adım başına yaklaşık $2w^2$ işlem, toplamda $2nw^2$ işlem demektir. $w = 1$ için: ayrışım satır başına 3 işlem alır, $L$ ile çözüm 2, $U$ ile çözüm 3 işlem alır.
3. $\begin{bmatrix} 1 & 1 & 0 \\ 2 & 1 & 1 \\ 0 & 1 & 1 \end{bmatrix}$ alın. Kısmi pivotlama 1. ve 2. satırların yerini değiştirir ve yeni 1. satır olan $(2, 1, 1)$'in köşegenin iki yer sağında sıfırdan farklı bir elemanı vardır. $k$. adımın pivot satırı $A$'nın $k$ ile $k + w$ arasındaki satırlarından birinden gelir, bu yüzden sıfırdan farklı elemanları en çok $k + 2w$ sütununa uzanır. Bir satırın önceki pivot satırlarıyla değiştirilmesi bu sınırı korur. [@golubvanloan2013, Kısım 4.3] tam argümanı verir.
:::
