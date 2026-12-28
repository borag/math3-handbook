---
title: Özdeğerler
source: content/D3-graph-theory/11-strongly-regular/02-srg-eigenvalues.md
source_hash: "e9dcdbe5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tanım, uzunluğu 2 olan yürüyüşleri sayar. Komşuluk matrisi de bunları sayar (@thm:walks), bu yüzden tanım tek bir matris denklemine dönüşür.

::: theorem thm:srg-matrix-equation (Matris denklemi) {lean="none: this library has only the equation for a strongly regular graph, not the converse"}
Ne tam ne de ayrıtsız olan bir $G$ çizgesi, ancak ve ancak komşuluk matrisi $A$ aşağıdaki eşitliği sağlıyorsa $(n, k, a, c)$ parametreli güçlü düzenli bir çizgedir:
$$ A^2 = kI + aA + c(J - I - A) . $$ {#eq:srg-matrix}
:::

::: proof
$A^2$ matrisinin $(u, v)$ konumundaki elemanı, $u$ köşesinden $v$ köşesine uzunluğu 2 olan yürüyüşlerin sayısıdır. $u = v$ için bu sayı $u$ köşesinin derecesidir. $u \ne v$ için bu sayı, $u$ ve $v$ köşelerinin ortak komşularının sayısıdır. $J - I - A$ matrisi, çizgenin tümleyeninin komşuluk matrisidir. Bu yüzden sağ tarafta $(u, u)$ konumundaki eleman $k$, komşu bir çiftin konumundaki eleman $a$, komşu olmayan bir çiftin konumundaki eleman $c$'dir. Dolayısıyla iki taraf ancak ve ancak @def:srg-strongly-regular içindeki üç koşul sağlanıyorsa eşittir.
:::

$G$ çizgesi $k$-düzenli olduğundan $A\mathbf 1 = k\mathbf 1$ olur ve $k$ bir özdeğerdir. Öbür özdeğerleri denklem belirler.

::: theorem thm:srg-three-eigenvalues (Üç özdeğer) {lean="none: Mathlib has the matrix equation of a strongly regular graph as `IsSRGWith.matrix_eq`, but not the eigenvalues that follow from it"}
$G$, $(n, k, a, c)$ parametreli, bağlantılı bir güçlü düzenli çizge olsun. O zaman $G$ çizgesinin tam üç farklı özdeğeri vardır: katlılığı 1 olan $k$ ve şu denklemin $r > s$ olan iki kökü:
$$ x^2 - (a - c)x - (k - c) = 0 . $$ {#eq:srg-quadratic}
Böylece $r$ ve $s$, $\Delta = (a - c)^2 + 4(k - c)$ olmak üzere $\frac12\big((a - c) \pm \sqrt{\Delta}\big)$ sayılarıdır.
:::

::: proof
@prop:gmx-perron-graph gereğince $k$ basit bir özdeğerdir ve özuzayı $\mathbf 1$ tarafından gerilir. $A$ simetrik olduğundan özvektörlerden oluşan ortogonal bir tabanı vardır (@thm:spectral-real) ve tabanın $\mathbf 1$ dışındaki her $\mathbf x$ vektörü $\mathbf 1$ vektörüne ortogonaldir. Bu yüzden $J\mathbf x = \mathbf 0$ olur. $A\mathbf x = \theta\mathbf x$ olsun. @eq:srg-matrix eşitliğini $\mathbf x$ vektörüne uygulayın:
$$ \theta^2\mathbf x = k\mathbf x + a\theta\mathbf x - c\mathbf x - c\theta\mathbf x . $$
$\mathbf x \ne \mathbf 0$ olduğundan $\theta^2 - (a - c)\theta - (k - c) = 0$ olur ve $\theta$, $r$ ya da $s$ sayısıdır. $a < k$ ve $c \le k$ olduğundan $\Delta > 0$ ve $r \ne s$ olur. $r$ ve $s$ sayılarından yalnızca biri ortaya çıkarsa, $G$ çizgesinin tam iki farklı özdeğeri olur ve @exr:gmx-three-eigenvalues gereğince $G$ tam çizgedir. Bu yanlıştır, bu yüzden ikisi de ortaya çıkar.
:::

$f$ ve $g$, $r$ ile $s$ özdeğerlerinin katlılıkları olsun. İki doğrusal denklem bunları belirler. Toplam $n$ özdeğer vardır ve toplamları $A$ matrisinin izidir, yani 0'dır:
$$ 1 + f + g = n , \qquad k + fr + gs = 0 . $$
$r - s = \sqrt\Delta$ ve $r + s = a - c$ eşitliklerini kullanarak çözeriz.

::: theorem thm:srg-multiplicities (Katlılıklar) {lean="none: rests on thm:srg-three-eigenvalues and a count with traces"}
@thm:srg-three-eigenvalues içindeki $r$ ve $s$ özdeğerlerinin katlılıkları şunlardır:
$$ f, \ g = \frac12\left( (n - 1) \mp \frac{2k + (n - 1)(a - c)}{\sqrt\Delta} \right) . $$ {#eq:srg-multiplicities}
:::

::: proof
İki denklemden $f(r - s) = -k - (n - 1)s$ ve $g(r - s) = k + (n - 1)r$ bulunur. $s = \frac12(a - c - \sqrt\Delta)$ ve $r = \frac12(a - c + \sqrt\Delta)$ yazın ve $\sqrt\Delta$ ile bölün.
:::

Petersen çizgesi için @eq:srg-quadratic denklemi $x^2 + x - 2 = 0$ olur, bu yüzden $r = 1$ ve $s = -2$ bulunur. Sonra $\Delta = 9$ olur ve @eq:srg-multiplicities ifadesi $f = \frac12(9 + 3/3) = 5$ ve $g = 4$ verir. Spektrum $3^1\, 1^5\, (-2)^4$'tür ve bu, @sec:gmx-matrices kısmında verilen spektrumdur. Tablo, örneklerin spektrumlarını gösterir ve her birini $k^1\, r^f\, s^g$ biçiminde yazar.

| çizge | $(n, k, a, c)$ | $r^f$ | $s^g$ |
| --- | --- | --- | --- |
| $C_5$ | $(5, 2, 0, 1)$ | $\big(\frac{-1 + \sqrt5}{2}\big)^2$ | $\big(\frac{-1 - \sqrt5}{2}\big)^2$ |
| $K_{3,3}$ | $(6, 3, 0, 3)$ | $0^4$ | $(-3)^1$ |
| kale çizgesi, $3 \times 3$ | $(9, 4, 1, 2)$ | $1^4$ | $(-2)^4$ |
| Petersen | $(10, 3, 0, 1)$ | $1^5$ | $(-2)^4$ |
| $T(5)$ | $(10, 6, 3, 4)$ | $1^4$ | $(-2)^5$ |
| $P(13)$ | $(13, 6, 2, 3)$ | $\big(\frac{-1 + \sqrt{13}}{2}\big)^6$ | $\big(\frac{-1 - \sqrt{13}}{2}\big)^6$ |
| Clebsch | $(16, 5, 0, 2)$ | $1^{10}$ | $(-3)^5$ |
| Hoffman-Singleton | $(50, 7, 0, 1)$ | $2^{28}$ | $(-3)^{21}$ |

$P(13)$ çizgesi @sec:srg-paley kısmında, Hoffman-Singleton çizgesi @sec:srg-moore kısmında ele alınır. Genel kale çizgesi ve $T(m)$ için @exr:srg-families-spectra alıştırmasına bakın.

@thm:srg-three-eigenvalues teoreminin karşıtı da doğrudur. Tam üç farklı özdeğeri olan bağlantılı bir düzenli çizge, güçlü düzenli çizgedir (@exr:srg-converse). Yani güçlü düzenli çizgeler, tam çizgelerden sonra en az sayıda özdeğeri olan bağlantılı düzenli çizgelerdir.

::: check chk:srg-eigenvalues
1. Parametreleri $(16, 6, 2, 2)$ olan, $4 \times 4$ tahtasının kale çizgesinin özdeğerlerini ve katlılıklarını bulun.
2. @eq:srg-matrix eşitliğini $C_5$ için, komşu olmayan iki köşenin konumundaki elemanda kontrol edin.
3. Petersen çizgesinin spektrumundan $\operatorname{tr} A^2$ değerini bulun ve onu @eq:gmx-traces ile karşılaştırın.
:::
