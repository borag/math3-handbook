---
title: Sonsuz boyutlu bir determinant
source: content/N24-integral-equations/02-fredholm-determinant/01-fdet-opening.md
source_hash: "e68bfbcc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$[0, 1]$ üzerinde $k(x, y) = \min(x, y) - xy$ çekirdeğini alın. @prop:cst-string gereğince $u = \lambda K u$ denklemi, $u(0) = u(1) = 0$ ile $-u'' = \lambda u$ ile aynıdır: bir telin saf tonlarını betimler. $u - Ku = g$ denklemini, yani şunu çözmek istiyoruz:
$$ u(x) - \int_0^1 k(x, y) \, u(y) \, dy = g(x) . $$ {#eq:fdet-opening}

Bir bilgisayar bütün $u(x)$ değerlerini saklayamaz. Bunlardan $n$ tanesini saklayabilir. $x_i = \frac in$ koyun ve integralin yerine, adımı $\frac1n$ olan bir toplam koyun. Bu, $u_i \approx u(x_i)$ sayıları için bir sistem verir:
$$ u_i - \frac1n \sum_{j=1}^n k(x_i, x_j) \, u_j = g(x_i) , \qquad i = 1, \dots, n . $$
Matrisi $I - K_n$'dir; burada $K_n$'nin elemanları $\frac1n k(x_i, x_j)$'dir. $n = 2$ için düğümler $\frac12$ ve $1$'dir. $K_2$'nin 0 olmayan tek elemanı $\frac12 k(\frac12, \frac12) = \frac18$'dir, dolayısıyla $\det(I - K_2) = \frac78$'dir. Tabloda bu determinantlardan daha fazlası vardır ve @fig:fdet-matrices matrislerin ikisini gösterir.

| $n$ | 1 | 2 | 4 | 8 | 16 |
| --- | --- | --- | --- | --- | --- |
| $\det(I - K_n)$ | 1 | .875 | .84955 | .84347 | .84197 |

::: figure fig:fdet-matrices {fig=n24-fdet-matrices width=0.86}
$n = 4$ (solda) ve $n = 16$ (sağda) için $K_n$ matrisleri. Kare ne kadar koyuysa $nK_n$'nin karşılık gelen elemanı o kadar büyüktür; değerler 0'dan (beyaz) $\frac14$'e kadardır.
:::

Matrisler büyür ve determinantların bir limiti var gibi görünür. Bir çarpım formülü onu bulur.

::: example ex:fdet-opening (Limit bir sinüstür)
$k(x, 1) = k(1, y) = 0$ olduğundan $K_n$'nin son satırı ve son sütunu 0'dır. Demek ki yalnızca $i, j < n$ indislerini kullanırız. Her $x \mapsto k(x, x_j)$ fonksiyonu $0$'da ve $1$'de 0'dır. $x_j$'nin solunda ve sağında doğrusaldır ve eğimi $x_j$'de 1 azalır. Demek ki $-k(x_{i-1}, x_j) + 2k(x_i, x_j) - k(x_{i+1}, x_j)$, $i = j$ için $\frac1n$, $i \ne j$ için 0'dır.

$T$, köşegeninde 2, onun yanında $-1$ ve başka yerlerde 0 olan $n - 1$ boyutlu matris olsun. Son cümle $T \cdot nK_n = \frac1n I$ der. Demek ki her $\lambda$ için
$$ \det(I - \lambda K_n) = \det\big(I - \tfrac{\lambda}{n^2} T^{-1}\big) = \frac{\det\big(T - \frac{\lambda}{n^2} I\big)}{\det T} . $$
$2 - \frac{\lambda}{n^2} = 2 \cos s$ yazın. Köşegeninde $2 \cos s$ ve onun yanında $-1$ olan $m$ boyutlu $d_m$ determinantı, $d_0 = 1$ ve $d_1 = 2 \cos s$ ile, $d_m = 2 \cos s \, d_{m-1} - d_{m-2}$'yi sağlar. Demek ki $d_m = \frac{\sin (m + 1) s}{\sin s}$'dir ve $s \to 0$ için bu $m + 1$'dir. Buradan
$$ \det(I - \lambda K_n) = \frac{\sin ns}{n \sin s} , \qquad \sin \frac s2 = \frac{\sqrt\lambda}{2n} . $$ {#eq:fdet-opening-exact}
$\lambda = 1$ için bu, tablodaki sayıları verir. $n \to \infty$ iken $ns \to \sqrt\lambda$ ve $n \sin s \to \sqrt\lambda$'dır, dolayısıyla limit şudur:
$$ D(\lambda) = \frac{\sin \sqrt\lambda}{\sqrt\lambda} , \qquad D(1) = \sin 1 = .84147\ldots $$
:::

Sağ taraf $\sqrt\lambda$'nın çift bir fonksiyonudur, dolayısıyla $\lambda$'nın bir tam fonksiyonudur. Sıfırları $n = 1, 2, \dots$ için $\lambda = n^2 \pi^2$'dir (@fig:fdet-sine). Demek ki limit, bir determinantın başlıca özelliğini korumuştur: ancak ve ancak homojen $u - \lambda K u = 0$ denkleminin bir $u \neq 0$ çözümü varsa sıfırdır.

Bu her çekirdek için doğru mudur? Bir sıfırın mertebesi ne anlama gelir? Çekirdek sürekli değilse ya da yalnızca bir operatör varsa geriye ne kalır? Bölümün soruları bunlardır.

::: check chk:fdet-opening
1. Bu kısmın çekirdeği için $\det(I - \lambda K_3)$'ü hesaplayın ve $\lambda = 1$ için @eq:fdet-opening-exact ile karşılaştırın.
2. $[0, 1]^2$ üzerinde $k(x, y) = 1$ alın. Her $n$ için $\det(I - \lambda K_n)$'yi ve $u = \lambda K u$'nun bir $u \ne 0$ çözümü olduğu $\lambda$'ları bulun.
3. Hangi $\lambda < 0$ için $D(\lambda) = \frac{\sin\sqrt\lambda}{\sqrt\lambda}$ 0'a eşittir?
:::
