---
title: Kofaktörler
source: content/A1-linear-algebra/07-determinants/05-cofactors.md
source_hash: "bfa43602"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:det-formula içindeki $n!$ terimi, 1. satırdan gelen çarpanlarına göre gruplayın. $a_{11}$ çarpanını taşıyan terimlerin toplamı, $a_{11}$ ile $n - 1$ boyutlu bir determinantın çarpımıdır. $a_{12}$ çarpanını taşıyan terimler için de durum aynıdır ve böyle devam eder. $n = 3$ için @eq:det-three şöyle yeniden gruplanır:
$$ \det A = a_{11}(a_{22}a_{33} - a_{23}a_{32}) - a_{12}(a_{21}a_{33} - a_{23}a_{31}) + a_{13}(a_{21}a_{32} - a_{22}a_{31}) . $$
Her parantez, 1. satır ve bir sütun silindiğinde geriye kalan $2 \times 2$ determinanttır. Bu, büyük bir determinantı daha küçüklere indirger.

::: definition def:minor (Minör)
$A$, $n \ge 2$ olan $n \times n$ bir matris olsun. $A$'nın $M_{ij}$ **minör**ü (minor), $A$'nın $i$. satırı ve $j$. sütunu silindiğinde geriye kalan $(n - 1) \times (n - 1)$ matrisin determinantıdır.
:::

::: lean def:minor
:::

::: definition def:cofactor (Kofaktör)
$A$'nın $(i, j)$ elemanının **kofaktör**ü (cofactor) $C_{ij} = (-1)^{i + j} M_{ij}$ sayısıdır.
:::

::: lean def:cofactor
:::

$(-1)^{i + j}$ işareti bir dama tahtası düzenini izler ve köşegen üzerinde $+$ vardır:
$$ \begin{bmatrix} + & - & + & \cdots \\ - & + & - & \cdots \\ + & - & + & \cdots \\ \vdots & \vdots & \vdots & \ddots \end{bmatrix} . $$

::: proposition prop:cofactor-expansion (Kofaktörlerle açılım)
$A$, $n \ge 2$ olan $n \times n$ bir matris olsun. Her $i$. satır için
$$ \det A = a_{i1}C_{i1} + a_{i2}C_{i2} + \dots + a_{in}C_{in} , $$ {#eq:cofactor-row}
ve her $j$. sütun için
$$ \det A = a_{1j}C_{1j} + a_{2j}C_{2j} + \dots + a_{nj}C_{nj} . $$ {#eq:cofactor-column}
:::

::: proof
1\. satırla başlayalım. 1. satır $a_{11}\mathbf{e}_1 + \dots + a_{1n}\mathbf{e}_n$ olduğundan, 1. kurala göre $\det A = \sum_j a_{1j} \det B_j$ olur. Burada $B_j$, $A$'nın 1. satırı $\mathbf{e}_j$ ile değiştirilmiş hâlidir. $B_j$ içinde, $j$. sütunda 1'in altını temizlemek için 1. satırın katlarını diğer satırlardan çıkarırız. Bu, $\det B_j$ değerini değiştirmez (@prop:axiom-consequences). Sonra $j$. sütunu, komşu sütunların $j - 1$ kez yer değiştirmesiyle öne alırız. @prop:det-transpose gereğince her yer değiştirme işareti değiştirir. Sonuç şu blok matristir:
$$ \begin{bmatrix} 1 & \mathbf{0} \\ \mathbf{0} & M \end{bmatrix} , $$
burada $M$, $A$'nın 1. satırı ve $j$. sütunu silinmiş hâlidir. Bu blok matrisin determinantı, $M$'nin fonksiyonu olarak, $n - 1$ boyutu için üç kuralı sağlar. Bu yüzden @thm:det-unique gereğince bu determinant $\det M = M_{1j}$ olur. Böylece $\det B_j = (-1)^{j-1} M_{1j} = (-1)^{1+j} M_{1j} = C_{1j}$ bulunur. Bu, $i = 1$ için @eq:cofactor-row eşitliğini ispatlar.

$i$. satır için, $i$. satırı komşu satırların $i - 1$ kez yer değiştirmesiyle en üste alırız. Diğer satırlar sıralarını korur. Bu yüzden yeni birinci satır boyunca minörler, $A$'nın $M_{i1}, \dots, M_{in}$ minörleridir ve işaret $(-1)^{i - 1}$ ile çarpılır. Bu, @eq:cofactor-row eşitliğini verir. $j$. sütun boyunca açılım, @prop:det-transpose gereğince $A^{\mathsf T}$'nin $j$. satırı boyunca açılımıdır.
:::

::: lean prop:cofactor-expansion
:::

@fig:cofactor-expansion, bir $3 \times 3$ determinantın ilk satırı boyunca açılımını gösteriyor. Satırın her elemanı, kendi satırında ve sütununda olmayan elemanların determinantıyla çarpılır.

::: figure fig:cofactor-expansion {fig=a1-cofactor-expansion width=1.0}
$A = \begin{bmatrix} 2 & 1 & 3 \\ 0 & 4 & 1 \\ 5 & 2 & 0 \end{bmatrix}$ matrisinin 1. satırı boyunca açılım. Her panelde silinen satır ve sütun gölgelidir, geriye kalan dört eleman minörü oluşturur. İşaretler $+$, $-$, $+$ ve $\det A = 2 \cdot (-2) - 1 \cdot (-5) + 3 \cdot (-20) = -59$ olur.
:::

## Sıfırlı bir satır seçin

Açılım her satır ya da sütun boyunca çalışır, bu yüzden çok sıfırı olan birini seçin: her sıfır eleman, bir minörün tamamını ortadan kaldırır. Üçgen bir matris için ilk sütun boyunca açılım, $a_{11}$ ile daha küçük bir üçgen determinantın çarpımını verir. Bu, yine @prop:triangular-det önermesidir.

::: example ex:cofactor-four ($4 \times 4$ bir determinant)
$A = \begin{bmatrix} 1 & 0 & 2 & 0 \\ 3 & 1 & 0 & 1 \\ 0 & 2 & 1 & 0 \\ 1 & 0 & 0 & 2 \end{bmatrix}$ olsun. 1. satırda iki sıfır var, bu yüzden
$$ \det A = 1 \cdot C_{11} + 2 \cdot C_{13} = \begin{vmatrix} 1 & 0 & 1 \\ 2 & 1 & 0 \\ 0 & 0 & 2 \end{vmatrix} + 2 \begin{vmatrix} 3 & 1 & 1 \\ 0 & 2 & 0 \\ 1 & 0 & 2 \end{vmatrix} . $$
İlk minörde $(0, 0, 2)$ satırı var ve bu satır boyunca açılım $2 \cdot (1 \cdot 1 - 0 \cdot 2) = 2$ verir. İkincisinde $(0, 2, 0)$ satırı var ve bu satır boyunca açılım $2 \cdot (3 \cdot 2 - 1 \cdot 1) = 10$ verir. $(-1)^{3+3}$ ve $(-1)^{2+2}$ işaretlerinin ikisi de $+$ olur. Böylece $\det A = 2 + 2 \cdot 10 = 22$ bulunur.
:::

Yok etme ve açılım birbirine iyi uyar. Determinantı değiştirmeyen satır işlemleriyle bir sütunu temizleyin, sonra yalnızca bir elemanın kaldığı bu sütun boyunca açın.

## Özyinelemeli bir yöntem

İlk satır boyunca açılımı her minöre yeniden uygulamak eksiksiz bir yöntemdir. Yazması kısadır. Durma noktası, determinantı boş çarpım olan 1 kabul edilen 0 boyutlu matristir. Böylece $1 \times 1$ bir $[a]$ matrisi için $a \cdot 1 = a$ elde edilir.

::: algorithm alg:det-cofactor (Kofaktörlerle determinant)
1. $n = 0$ ise $1$ döndürün
2. $d = 0$ olsun
3. $j = 1, 2, \dots, n$ için
4. | $M$, $A$'nın 1. satırı ve $j$. sütunu silinmiş hâli olsun
5. | $\det M$ değerini bu yöntemle bulup $d = d + (-1)^{1 + j} a_{1j} \cdot \det M$ yapın
6. $d$ değerini döndürün
:::

::: lean alg:det-cofactor
:::

Go fonksiyonu satırın sıfır elemanlarını atlar. Bu, yöntemin izin verdiği tek ucuz kazançtır.

```go file=examples/A1/det/cofactor.go region=recursive
n := len(a)
if n == 0 {
    return 1 // the empty product
}
d, sign := 0.0, 1.0
for j := 0; j < n; j++ {
    if a[0][j] != 0 {
        d += sign * a[0][j] * Cofactor(minor(a, j)) // a_1j times C_1j
    }
    sign = -sign // the signs alternate along the row
}
return d
```

Sorun maliyettedir. $T(n)$, $n$ boyutlu dolu bir matris için çarpma sayısı olsun. Yöntem $n - 1$ boyutlu $n$ çağrı ve $n$ çarpma daha yapar, yani $T(n) = nT(n - 1) + n$. $T(0) = 0$ ile $n!$'e bölelim: $T(n)/n! = T(n-1)/(n-1)! + 1/(n-1)!$, dolayısıyla $T(n)/n! = 1 + \tfrac1{1!} + \dots + \tfrac1{(n-1)!}$ olur ve bu $e \approx 2.72$ değerine yaklaşır. Maliyet $n!$ gibi büyür. $n = 20$ için yaklaşık $6.6 \cdot 10^{18}$ çarpma eder. Bu, bir dizüstü bilgisayar için yüzyıllar sürecek iştir. Yok etme için ise yaklaşık 5000 işlem yeter. `examples/A1/det` içindeki testler yöntemin süresini ölçer ve $n$'den $n + 1$'e her geçişte sürenin yaklaşık $n + 1$ katına çıktığını kontrol eder. Ölçülen süreleri @sec:cramer gösterir.

::: pitfall pit:cofactor-sign
$M_{ij}$ minörünün işareti yoktur, $C_{ij}$ kofaktörünün vardır. Dama tahtası işaretini unutmak, kofaktör açılımlarındaki en yaygın hatadır. 2. satır boyunca işaretler $-$ ile başlar.
:::

::: check chk:cofactors
1. $A = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 10 \end{bmatrix}$ için $M_{23}$ minörünü ve $C_{23}$ kofaktörünü bulun.
2. $\det \begin{bmatrix} 5 & 0 & 0 \\ 1 & 2 & 3 \\ 4 & 0 & 1 \end{bmatrix}$ değerini uygun bir satır ya da sütun boyunca açılımla hesaplayın.
3. $2 \times 2$ bir matrisin ilk satırı boyunca açılımın $ad - bc$ verdiğini gösterin.
:::
