---
title: Normlar ve ortonormal tabanlar
source: content/A2-advanced-linear-algebra/08-complex-inner-products/02-cip-orthonormal.md
source_hash: "94a8a592"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Pisagor teoremi, Cauchy-Schwarz eşitsizliği ve ortonormal tabanlar A1'den küçük düzeltmelerle aktarılır ve bu düzeltmelerin hepsi tek bir formülden gelir. $u$ ve $v$ vektörleri için @def:cip-hermitian-inner-product içindeki kurallar şunu verir:
$$ \lVert u + v \rVert^2 = \langle u + v, u + v \rangle = \lVert u \rVert^2 + \langle u, v \rangle + \langle v, u \rangle + \lVert v \rVert^2 = \lVert u \rVert^2 + 2\operatorname{Re}\langle u, v \rangle + \lVert v \rVert^2 , $$ {#eq:cip-expand}
çünkü $a + \overline{a} = 2\operatorname{Re} a$. Yalnızca $\langle u, v \rangle$ sayısının gerçek kısmı görünür ve bu değişiklik kısım boyunca sürer.

## Uzunluklar ve Pisagor

Her $c$ karmaşık sayısı için uzunluk $\lVert cv \rVert = |c|\,\lVert v \rVert$ eşitliğini sağlar, çünkü $\langle cv, cv \rangle = \overline{c}c\langle v, v \rangle = |c|^2\lVert v \rVert^2$. Özel olarak $\lVert iv \rVert = \lVert v \rVert$ olur; @fig:cip-c2-vector içindeki resim bunu göstermişti.

$u$ ve $v$ ortogonal ise @eq:cip-expand şunu verir: $\lVert u + v \rVert^2 = \lVert u \rVert^2 + \lVert v \rVert^2$. $\mathbb{R}$ üzerinde bunun karşıtı da doğrudur, ama $\mathbb{C}$ üzerinde bozulur. $\mathbb{C}^1$ içinde $u = 1$ ve $v = i$ alın. O zaman $\lVert u + v \rVert^2 = |1 + i|^2 = 2 = \lVert u \rVert^2 + \lVert v \rVert^2$ olur, ama $\langle u, v \rangle = \overline{1}\,i = i \neq 0$. Pisagor yalnızca $\langle u, v \rangle$ sayısının gerçek kısmını görür.

A1'deki ortogonal ayrışım, katsayı doğru yuvada olmak koşuluyla aktarılır. $e \neq 0$ olsun ve $c = \langle e, v \rangle / \lVert e \rVert^2$ alın. O zaman şu eşitlik geçerlidir:
$$ \langle e, v - ce \rangle = \langle e, v \rangle - c\,\lVert e \rVert^2 = 0 , $$
yani $v = ce + w$ ve $w = v - ce$ vektörü $e$'ye ortogonaldir. İzdüşümünü aldığımız vektör doğrusal yuvaya gider.

## Cauchy-Schwarz eşitsizliği

::: theorem thm:cip-cauchy-schwarz (Cauchy-Schwarz)
Karmaşık bir iç çarpım uzayının bütün $u$ ve $v$ vektörleri için
$$ |\langle u, v \rangle| \le \lVert u \rVert\,\lVert v \rVert . $$
Eşitlik ancak ve ancak $u$ ve $v$ vektörlerinden biri ötekinin bir katı olduğunda sağlanır.
:::

::: proof
$u = 0$ ise iki taraf da 0'dır ve $u = 0 \cdot v$ olur. $u \neq 0$ olsun. Yukarıdaki gibi $v = cu + w$ yazın; burada $c = \langle u, v \rangle / \lVert u \rVert^2$ ve $w$ vektörü $u$'ya ortogonaldir. $cu$ ve $w$ vektörleri ortogonal olduğundan Pisagor şunu verir:
$$ \lVert v \rVert^2 = |c|^2\lVert u \rVert^2 + \lVert w \rVert^2 \ge |c|^2\lVert u \rVert^2 = \frac{|\langle u, v \rangle|^2}{\lVert u \rVert^2} . $$
$\lVert u \rVert^2$ ile çarpın ve karekök alın. Eşitlik ancak ve ancak $w = 0$ olduğunda sağlanır; bu da $v = cu$ olduğunu, yani $v$'nin $u$'nun bir katı olduğunu söyler.
:::

::: lean thm:cip-cauchy-schwarz
:::

Bu, A1'deki ispattır (@thm:orth-cauchy-schwarz); yalnızca $c^2$ yerine $|c|^2$ vardır. @eq:cip-expand ve $\operatorname{Re} a \le |a|$ ile şu bulunur:
$$ \lVert u + v \rVert^2 \le \lVert u \rVert^2 + 2|\langle u, v \rangle| + \lVert v \rVert^2 \le \lVert u \rVert^2 + 2\lVert u \rVert\,\lVert v \rVert + \lVert v \rVert^2 = (\lVert u \rVert + \lVert v \rVert)^2 , $$
bu da üçgen eşitsizliğidir.

## Kutuplama

Birkaç vektörün uzunlukları iç çarpımı geri verir. $\mathbb{R}$ üzerinde iki uzunluk yeter (@exr:cip-polarization-real). $\mathbb{C}$ üzerinde $i$'nin her kuvveti için bir tane olmak üzere dört uzunluk gerekir.

::: proposition prop:cip-polarization (Kutuplama özdeşliği)
Karmaşık bir iç çarpım uzayının bütün $u$ ve $v$ vektörleri için
$$ \langle u, v \rangle = \frac14 \sum_{k=0}^{3} i^k\,\lVert i^k u + v \rVert^2 = \frac14\left( \lVert u + v \rVert^2 - \lVert v - u \rVert^2 + i\lVert iu + v \rVert^2 - i\lVert v - iu \rVert^2 \right) . $$
:::

::: proof
$a = \langle u, v \rangle$ alın. @eq:cip-expand ve @eq:cip-first-slot ile $\lVert i^k u + v \rVert^2 = \lVert u \rVert^2 + \lVert v \rVert^2 + i^{-k}a + i^k\overline{a}$ olur. $i^k$ ile çarpın ve $k = 0, 1, 2, 3$ üzerinden toplayın. $\sum_k i^k = 0$ ve $\sum_k i^{2k} = 0$ olduğundan yalnızca $\sum_k a = 4a$ kalır.
:::

::: lean prop:cip-polarization
:::

Bu özdeşliğin @sec:cip-unitary için gereken bir kullanımı vardır. $T$, her $v$ için $\lVert Tv \rVert = \lVert v \rVert$ olan doğrusal bir dönüşüm olsun. O zaman $\lVert T(i^k u + v) \rVert = \lVert i^k u + v \rVert$ olur, dolayısıyla kutuplama $\langle Tu, Tv \rangle = \langle u, v \rangle$ verir. Uzunlukları koruyan doğrusal bir dönüşüm iç çarpımları da korur.

## Ortonormal tabanlar ve koordinatlar

$e_1, \dots, e_m$ listesi, $\langle e_j, e_k \rangle$ sayısı $j = k$ için 1 ve $j \neq k$ için 0 olduğunda ortonormaldir. A1'de olduğu gibi, ortonormal bir liste doğrusal bağımsızdır. $\sum_k c_ke_k = 0$ ise her $j$ için $0 = \langle e_j, \sum_k c_ke_k \rangle = c_j$ olur.

$e_1, \dots, e_n$, $V$'nin bir [[orthonormal-basis|ortonormal tabanı]] olsun ve $v = \sum_k c_ke_k$ yazın. $e_j$ ile iç çarpım bir katsayıyı ayıklar: $\langle e_j, v \rangle = c_j$. Bu yüzden
$$ v = \sum_{k=1}^{n} \langle e_k, v \rangle\,e_k . $$ {#eq:cip-coordinates}
$v$'nin koordinatları, taban vektörü ilk yuvada olacak biçimde $\langle e_k, v \rangle$ iç çarpımlarıdır. İki vektörün iç çarpımı ve uzunluk koordinatlardan çıkar:
$$ \langle u, v \rangle = \sum_{k=1}^{n} \overline{\langle e_k, u \rangle}\,\langle e_k, v \rangle, \qquad \lVert v \rVert^2 = \sum_{k=1}^{n} |\langle e_k, v \rangle|^2 . $$ {#eq:cip-parseval}
İkinci formül [Parseval özdeşliği]{.idx}dir. Birincisi için iki vektörü de @eq:cip-coordinates ile açın. Demek ki ortonormal koordinatlarda, $n$ boyutlu her karmaşık iç çarpım uzayı, @eq:cip-standard ile $\mathbb{C}^n$ gibi görünür.

::: check chk:cip-coordinates
$\mathbb{C}^2$ içinde $e_1 = (1, i)/\sqrt2$ ve $e_2 = (1, -i)/\sqrt2$ vektörleri ortonormaldir. $v = (1, 0)$ vektörünün bu tabandaki koordinatlarını bulun.
:::

## İzdüşüm ve Bessel eşitsizliği

$U$, ortonormal tabanı $e_1, \dots, e_m$ olan bir alt uzay olsun. $v$'nin $U$ üzerine ortogonal izdüşümü şudur:
$$ P_Uv = \sum_{k=1}^{m} \langle e_k, v \rangle\,e_k . $$ {#eq:cip-projection}
Her $\langle e_j, v - P_Uv \rangle$ sayısı 0'dır, yani $v - P_Uv$ vektörü $U$'ya ortogonaldir. A1'de olduğu gibi (@thm:best-approximation), $P_Uv$ noktası $U$'nun $v$'ye en yakın noktasıdır.

::: proposition prop:cip-bessel (Bessel eşitsizliği)
$e_1, \dots, e_m$, karmaşık bir $V$ iç çarpım uzayında ortonormal bir liste olsun. $V$'nin her $v$ vektörü için
$$ \sum_{k=1}^{m} |\langle e_k, v \rangle|^2 \le \lVert v \rVert^2 , $$
eşitlik ancak ve ancak $v$, $e_1, \dots, e_m$ vektörlerinin germesinde olduğunda sağlanır.
:::

::: proof
$U$, listenin germesi olsun. Pisagor'a göre $\lVert v \rVert^2 = \lVert P_Uv \rVert^2 + \lVert v - P_Uv \rVert^2$ olur ve $U$ içinde @eq:cip-parseval ile $\lVert P_Uv \rVert^2 = \sum_k |\langle e_k, v \rangle|^2$ bulunur. Eşitlik ancak ve ancak $v = P_Uv$ olduğunda sağlanır.
:::

::: lean prop:cip-bessel
:::

Bessel eşitsizliği, @ex:cip-functions içindeki $e_k$ listesinin hiçbir sonlu parçasının taban olmadığı fonksiyon uzaylarında önem taşır. @sec:cip-fourier onu orada kullanır.

## $\mathbb{C}$ üzerinde Gram-Schmidt

A1'deki [[gram-schmidt|Gram-Schmidt yöntemi]] (@alg:gram-schmidt) $\mathbb{C}$ üzerinde de adımlarını korur. Her katsayıda yeni taban vektörü, @eq:cip-projection içindeki gibi ilk yuvadadır.

::: algorithm alg:cip-gram-schmidt ($\mathbb{C}$ üzerinde Gram-Schmidt)
1. girdi: karmaşık bir iç çarpım uzayının doğrusal bağımsız $a_1, \dots, a_n$ vektörleri
2. $j = 1, \dots, n$ için:
3. | $w_j \leftarrow a_j$
4. | $k = 1, \dots, j - 1$ için:
5. | | $r_{kj} \leftarrow \langle q_k, a_j \rangle$
6. | | $w_j \leftarrow w_j - r_{kj}q_k$
7. | $r_{jj} \leftarrow \lVert w_j \rVert$
8. | $q_j \leftarrow w_j / r_{jj}$
9. $q_1, \dots, q_n$ vektörlerini ve $r_{kj}$ sayılarını döndürün
:::

Algoritmanın 6. adımı, $a_j$'nin $q_1, \dots, q_{j-1}$ vektörlerinin germesi üzerindeki izdüşümünü çıkarır. $a_j$ sütunlarını $A$ içine, $q_j$ vektörlerini $Q$ içine ve $r_{kj}$ sayılarını üst üçgen $R$ içine koyarsak $A = QR$ ve $Q^*Q = I$ elde ederiz; bu, karmaşık QR ayrışımıdır.

::: example ex:cip-gram-schmidt ($\mathbb{C}^3$ içinde iki vektör)
$a_1 = (1, i, 0)$ ve $a_2 = (0, 1, 1)$ alın. Önce $\lVert a_1 \rVert^2 = 1 + |i|^2 = 2$, yani $q_1 = (1, i, 0)/\sqrt2$. Sonra
$$ r_{12} = \langle q_1, a_2 \rangle = \frac{1}{\sqrt2}\left(\overline{1} \cdot 0 + \overline{i} \cdot 1 + 0 \cdot 1\right) = \frac{-i}{\sqrt2} . $$
Ardından $w_2 = a_2 - r_{12}q_1 = (0, 1, 1) + \tfrac{i}{2}(1, i, 0) = (\tfrac{i}{2}, \tfrac12, 1)$. Uzunluğunun karesi $\tfrac14 + \tfrac14 + 1 = \tfrac32$ olduğundan $r_{22} = \sqrt{3/2}$ ve $q_2 = (i, 1, 2)/\sqrt6$ bulunur. Kontrol olarak $\langle q_1, q_2 \rangle$, $\overline{1} \cdot i + \overline{i} \cdot 1 = i - i = 0$ sayısının bir katıdır.
:::

::: pitfall pit:cip-gram-schmidt-order (Yanlış sıradaki katsayı)
$\langle a_j, q_k \rangle$ katsayısı, doğru sayının eşleniğidir. @ex:cip-gram-schmidt içinde bu katsayı $w' = a_2 - \tfrac{i}{\sqrt2}q_1 = (-\tfrac{i}{2}, \tfrac32, 1)$ verir ve $\langle q_1, w' \rangle = -\sqrt2\,i \neq 0$ olur. Katsayılar gerçek olduğunda hata gizli kalır, bu yüzden kodu karmaşık verilerle test edin.
:::

Go paketi `cqr` yöntemin değiştirilmiş biçimini çalıştırır: $q_j$ bilinir bilinmez sonraki bütün sütunlardan $q_j$ yönündeki parçayı çıkarır. Kayan noktalı aritmetikte bu biçim ortogonallikten daha az kaybeder.

```go file=examples/A2/cqr/cqr.go region=gram-schmidt
for j := 0; j < n; j++ {
    v := cols[j] // a_j less its parts along q_0, ..., q_{j-1}
    size := cmat.Norm(v)
    if size <= tol*colNorm(a, j) {
        return nil, nil, ErrDependent
    }
    r[j][j] = complex(size, 0)
    qs[j] = make([]complex128, m)
    for i := range v {
        qs[j][i] = v[i] / complex(size, 0)
    }
    for k := j + 1; k < n; k++ { // remove the part along q_j
        c := cmat.Inner(qs[j], cols[k]) // <q_j, a_k>: q_j in the first slot
        r[j][k] = c
        for i := range cols[k] {
            cols[k][i] -= c * qs[j][i]
        }
    }
}
```

Testler @ex:cip-gram-schmidt örneğini, rastgele girdide $A = QR$ ve $Q^*Q = I$ eşitliklerini ve bağımlı bir sütun için hatayı kontrol eder.
