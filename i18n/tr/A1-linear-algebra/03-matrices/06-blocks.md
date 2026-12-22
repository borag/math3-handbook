---
title: Blok matrisler
source: content/A1-linear-algebra/03-matrices/06-blocks.md
source_hash: "7b6f7438"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir matrisin içinden yatay ve dikey çizgiler çizerseniz onu daha küçük matrislere, yani bloklarına bölersiniz. Uygulamadaki birçok matrisin, yalnızca bu görünümde ortaya çıkan bir yapısı vardır: büyük bir sıfır bloğu, bir birim blok ya da tekrar eden aynı blok. Bu kısmın kuralı şudur: kesimler uyuyorsa bloklar sayılar gibi çarpılır.

## Bloklarla çarpma

$A$'nın satırlarını $m_1, \dots, m_r$ büyüklüğünde gruplara, sütunlarını da $n_1, \dots, n_s$ büyüklüğünde gruplara bölün. Bu, bir [blok matris]{.idx} verir:
$$ A = \begin{bmatrix} A_{11} & \cdots & A_{1s} \\ \vdots & & \vdots \\ A_{r1} & \cdots & A_{rs} \end{bmatrix}, $$
burada $A_{IK}$, $I$ satır grubu ile $K$ sütun grubundaki $m_I \times n_K$ bloktur. $A$'nın sütunlarının kesimleri, $B$'nin satırlarının kesimleriyle uymalıdır.

::: proposition prop:block-product (Blok çarpımı)
$A$ blokları $A_{IK}$ olacak, $B$ de blokları $B_{KJ}$ olacak biçimde kesilsin ve $A$'nın sütun gruplarının büyüklükleri $B$'nin satır gruplarınınkiyle aynı olsun. O zaman $AB$, blokları şunlar olan blok matristir:
$$ (AB)_{IJ} = \sum_{K} A_{IK} B_{KJ} . $$
Özel olarak, her yönde iki kesim için
$$ \begin{bmatrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{bmatrix} \begin{bmatrix} B_{11} & B_{12} \\ B_{21} & B_{22} \end{bmatrix} = \begin{bmatrix} A_{11}B_{11} + A_{12}B_{21} & A_{11}B_{12} + A_{12}B_{22} \\ A_{21}B_{11} + A_{22}B_{21} & A_{21}B_{12} + A_{22}B_{22} \end{bmatrix}. $$
:::

::: proof
$AB$'nin $(i, j)$ elemanını alın; $i$. satır $I$ grubunda, $j$. sütun $J$ grubunda olsun. @eq:product-entry gereğince bu eleman $\sum_k a_{ik}b_{kj}$'dir. $k$ üzerindeki toplamı, $A$'nın sütunlarının $K$ gruplarına göre ayırın. Bir $K$ grubunun payı, $A_{IK}$'nın sütunları üzerindeki toplamdır. Bu da $A_{IK}B_{KJ}$'nin $(i, j)$ yerindeki elemanıdır. $K$ üzerinden toplamak, $\sum_K A_{IK}B_{KJ}$'nin elemanını verir.
:::

::: lean prop:block-product
:::

@sec:product kısmındaki dört yol özel durumlardır. $B$'yi sütunlarına bölün ve $A$'yı kesmeyin: bu, $AB = [\,A\mathbf{b}_1 \cdots A\mathbf{b}_p\,]$ verir. $A$'yı sütunlarına, $B$'yi satırlarına bölün: bu, dış çarpımların toplamını verir. @fig:block-structure kesimlerin nasıl uyması gerektiğini gösteriyor.

::: figure fig:block-structure {fig=a1-block-structure width=0.95}
$5 = 2 + 3$ ve $4 = 3 + 1$ boyutlarıyla iki $2 \times 2$ blok matrisin çarpımı. $A_{11}$ ve $B_{11}$ blokları ile bunların beslediği çarpım bloğu renklendirilmiştir. (a) $A$'nın sütunlarının kesimi, $B$'nin satırlarının kesimiyle uyuyor. (b) $(AB)_{11}$ bloğu, $2 \times 3$ boyutlu bir matris olan $A_{11}B_{11} + A_{12}B_{21}$'dir.
:::

## Blok üçgen sistemler

$A$ ve $D$ kare olmak üzere $\begin{bmatrix} A & B \\ 0 & D \end{bmatrix}$ biçimindeki bir blok matrise [blok üst üçgen]{.idx} denir. Bu matrisli bir sistem, üst üçgen bir sistem gibi ikiye ayrılır:
$$ \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} \begin{bmatrix} \mathbf{x} \\ \mathbf{y} \end{bmatrix} = \begin{bmatrix} \mathbf{f} \\ \mathbf{g} \end{bmatrix} \iff D\mathbf{y} = \mathbf{g} \text{ ve } A\mathbf{x} = \mathbf{f} - B\mathbf{y} . $$
Önce ikinci blok satırı $\mathbf{y}$ için, sonra birinci blok satırı $\mathbf{x}$ için çözün. Bu, bloklarla geriye doğru yerine koymadır.

Aynı fikir tersi de bulur. $A$ ve $D$ tersinir ise
$$ \begin{bmatrix} A & B \\ 0 & D \end{bmatrix}^{-1} = \begin{bmatrix} A^{-1} & -A^{-1}BD^{-1} \\ 0 & D^{-1} \end{bmatrix}, $$ {#eq:block-triangular-inverse}
olur. Bunu @exr:block-triangular-inverse alıştırmasında @prop:block-product ile kontrol edersiniz. $B = 0$ olan bir blok köşegen matriste ters, blokları $A^{-1}$ ve $D^{-1}$ olan blok köşegen bir matristir.

::: example ex:block-inverse (Blok üçgen bir matrisin tersi)
$M = \begin{bmatrix} I & B \\ 0 & I \end{bmatrix}$ olsun. Burada birim bloklar $k$ boyutlu, $B$ herhangi bir $k \times k$ bloktur. @eq:block-triangular-inverse gereğince $M^{-1} = \begin{bmatrix} I & -B \\ 0 & I \end{bmatrix}$ olur. Bu, @eq:elementary-inverses içindeki $E_{12}(c)^{-1} = E_{12}(-c)$ eşitliğinin blok biçimidir.
:::

## Bloklar ve hız

Bir bilgisayar matrisi bir tablo olarak görmez. Bellekte uzun bir sayı dizisi görür ve belleği, küçük ve hızlı bir depo olan [önbellek]{.idx} üzerinden kısa parçalar hâlinde okur. Önbellekten okumak, ana bellekten okumanın yaklaşık yüzde biri kadar maliyetlidir. @alg:matrix-product içindeki çarpım, $A$'nın her satırı için $B$'nin tamamını okur. $B$ önbellekten büyükse $A$'nın her satırı $B$'yi yeniden ana bellekten getirir.

@prop:block-product bir çare sunar. Her matrisi $t$ boyutlu kare karolara bölün. $t$, üç karo önbelleğe birlikte sığacak kadar küçük olsun. Sonra karo karo çarpın: her $A_{IK}B_{KJ}$ karo çarpımı yalnızca önbellekteki verilerle çalışır. İşlemler aynı $2n^3$ işlemdir, yalnızca sıraları farklıdır. Go listesi, karolu çarpımdır.

```go file=examples/A1/mat/mul.go region=blocked
// MulBlocked returns ab, computed tile by tile. A tile is a t by t
// block; three tiles, one of each matrix, fit in the cache together.
func MulBlocked(a, b Matrix, t int) (Matrix, error) {
    m, n, p := len(a), len(b), cols(b)
    if cols(a) != n || t < 1 {
        return nil, ErrShape
    }
    c := Zero(m, p)
    for i0 := 0; i0 < m; i0 += t {
        for k0 := 0; k0 < n; k0 += t {
            for j0 := 0; j0 < p; j0 += t {
                // C[I, J] += A[I, K] B[K, J] for the tiles I, K, J.
                for i := i0; i < min(i0+t, m); i++ {
                    ci := c[i]
                    for k := k0; k < min(k0+t, n); k++ {
                        aik := a[i][k]
                        bk := b[k]
                        for j := j0; j < min(j0+t, p); j++ {
                            ci[j] += aik * bk[j]
                        }
                    }
                }
            }
        }
    }
    return c, nil
}
```

@fig:blocked-speed döngülerin ölçülen hızını karşılaştırıyor.

::: figure fig:blocked-speed {fig=a1-blocked-speed width=0.8}
İki $n \times n$ matrisin çarpımı için üç döngünün ölçülen hızı, saniyedeki milyar işlem olarak, $n$'ye karşı. Elemanlara göre döngü $B$'yi sütun sütun okur. En yavaş olan odur ve $n = 1024$'te diğerlerinin hızının yaklaşık beşte biriyle çalışır. @alg:matrix-product içindeki satırlara göre döngü, dört kata kadar daha hızlıdır. $t = 64$ ile karolu döngü, $n = 256$'dan itibaren en hızlısıdır. Her nokta, kitabın Go performans ölçümlerinin 8 çekirdekli, paylaşımlı bir sunucuda üç çalıştırmasının en iyisidir.
:::

BLAS gibi matris çarpımı kütüphane rutinleri daha da ileri gider. Önbelleğin her düzeyi için bir tane olmak üzere birkaç boyutta karolar ve aynı anda birkaç sayıya etki eden komutlar kullanırlar. Golub ve Van Loan bu yöntemleri anlatır [@golubvanloan2013, Kısım 1.3 ve 1.5].

::: pitfall pit:block-order
Bloklar değişmeli değildir. $(AB)_{IJ} = \sum_K A_{IK}B_{KJ}$ ifadesinde $A$'nın bloğu solda kalır. @eq:inverse-two içindeki $\begin{bmatrix} a & b \\ c & d \end{bmatrix}^{-1}$ formülünün, çarpanların sırası serbest bırakılarak yazılmış bir blok biçimi yoktur.
:::

::: check chk:blocks
1. $\begin{bmatrix} 1 & 2 & 0 \\ 3 & 4 & 0 \\ 0 & 0 & 5 \end{bmatrix}$ matrisini bir blok köşegen matris olarak bölün ve blokları kullanarak tersini bulun.
2. $A$ $5 \times 4$, $B$ $4 \times 6$ boyutlu ise ve $A$'nın sütunları $4 = 1 + 3$ olarak kesilmişse, $B$'nin satırları nasıl kesilmelidir?
3. $\begin{bmatrix} I & B \\ 0 & I \end{bmatrix}^2$ matrisini bloklarla hesaplayın.
:::
