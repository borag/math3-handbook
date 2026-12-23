---
title: Hermitsel matrislerin özdeğerleri
source: content/A2-advanced-linear-algebra/13-matrix-analysis/05-man-min-max.md
source_hash: "df9e1d75"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hermitsel bir matris için bir önceki kısmın cevapları keskinleşir. Özdeğerler @thm:cip-self-adjoint-real gereğince gerçek sayılardır, bu yüzden onları sıralayabiliriz ve $\lambda_1(A) \ge \lambda_2(A) \ge \dots \ge \lambda_n(A)$ yazarız. Araç, A1'deki Rayleigh bölümüdür ve bu kez karmaşık iç çarpımla yazılır:
$$ R_A(x) = \frac{\langle x, Ax \rangle}{\langle x, x \rangle}, \qquad x \ne 0 . $$
@thm:spec-complex gereğince $A$ matrisinin, $A u_i = \lambda_i u_i$ olacak şekilde özvektörlerden oluşan bir ortonormal tabanı $u_1, \dots, u_n$ vardır. $x = \sum_i c_i u_i$ yazın. O zaman
$$ R_A(x) = \frac{\sum_i \lambda_i |c_i|^2}{\sum_i |c_i|^2} , $$ {#eq:man-rayleigh-average}
yani özdeğerlerin ağırlıklı bir ortalaması elde edilir. Bu, @thm:rayleigh içindeki gibi $\lambda_n \le R_A(x) \le \lambda_1$ sonucunu verir. Sonraki teorem her $\lambda_k$ değerini aynı yolla bulur.

::: theorem thm:man-courant-fischer (Courant ve Fischer) {lean="none: Mathlib has the largest and the smallest eigenvalue as extremes of the Rayleigh quotient, but not the min-max formula for each eigenvalue"}
$A$, $n \times n$ boyutlu bir Hermitsel matris olsun ve $1 \le k \le n$ olsun. O zaman
$$ \lambda_k(A) = \max_{\dim S = k} \; \min_{x \in S, \, x \ne 0} R_A(x) = \min_{\dim S = n - k + 1} \; \max_{x \in S, \, x \ne 0} R_A(x) , $$ {#eq:man-courant-fischer}
burada $S$, $\mathbb{C}^n$ içindeki verilen boyutlu alt uzayların hepsini dolaşır.
:::

::: proof
$S$ alt uzayının boyutu $k$ olsun ve $T$, $u_k, \dots, u_n$ vektörlerinin germesi olsun, yani boyutu $n - k + 1$ olsun. $k + (n - k + 1) > n$ olduğundan bu iki alt uzay, $x \ne 0$ olan bir vektörde kesişir. Bu $x$ için @eq:man-rayleigh-average içinde yalnızca $\lambda_k, \dots, \lambda_n$ ağırlık taşır, bu yüzden $R_A(x) \le \lambda_k$ olur. Yani her $S$ üzerindeki minimum en çok $\lambda_k$ kadardır. $S$, $u_1, \dots, u_k$ vektörlerinin germesi olduğunda her $x \in S$ için $R_A(x) \ge \lambda_k$ olur, bu yüzden maksimum $\lambda_k$ değerine eşittir. İkinci biçim aynı yolla ya da, $\lambda_k(-A) = -\lambda_{n - k + 1}(A)$ olduğundan, $-A$ için birinci biçimden çıkar.
:::

Teorem $\lambda_k$ değerini özvektörler olmadan tanımlar, bu yüzden farklı matrislerin özdeğerlerini karşılaştırmaya yarar. İlk sonuç H. Weyl'in 1912 tarihli eşitsizliğidir [@weyl1912].

::: corollary cor:man-weyl (Weyl) {lean="none: the proof needs the Courant-Fischer formula, which Mathlib does not have"}
$A$ ve $E$, $n \times n$ boyutlu Hermitsel matrisler olsun. Her $k$ için
$$ \lambda_k(A) + \lambda_n(E) \le \lambda_k(A + E) \le \lambda_k(A) + \lambda_1(E) . $$
Dolayısıyla $|\lambda_k(A + E) - \lambda_k(A)| \le \lVert E \rVert_2$ olur.
:::

::: proof
Her $x \ne 0$ için $R_{A + E}(x) = R_A(x) + R_E(x)$ ve $\lambda_n(E) \le R_E(x) \le \lambda_1(E)$ olur. Bu sınırları @eq:man-courant-fischer içindeki birinci biçime koyun. Son ifade için, $E$ normal olduğundan $\lVert E \rVert_2$, en büyük $|\lambda_i(E)|$ değeridir.
:::

Yani Hermitsel bir matrisin özdeğerleri en çok değişikliğin büyüklüğü kadar kayar ve $k$. özdeğer $k$. özdeğere gider. Bu, Bauer ve Fike sonucunun özdeğerleri eşleştiren Hermitsel biçimidir. A1, @lem:weyl-singular içinde tekil değerler için benzer bir eşitsizlik ispatladı. @exr:man-weyl-general özdeğerler için genel biçimi verir.

İkinci sonuç, $A$ matrisini bir esas alt matrisle karşılaştırır. Bu alt matris, bazı satırları ve aynı sütunları sildikten sonra kalandır.

::: corollary cor:man-interlacing (Cauchy iç içe geçme) {lean="none: the proof needs the Courant-Fischer formula, which Mathlib does not have"}
$A$, $n \times n$ boyutlu bir Hermitsel matris olsun ve $B$, $i$. satır ile $i$. sütun silindikten sonra kalan $(n - 1) \times (n - 1)$ boyutlu matris olsun. O zaman
$$ \lambda_1(A) \ge \lambda_1(B) \ge \lambda_2(A) \ge \lambda_2(B) \ge \dots \ge \lambda_{n - 1}(B) \ge \lambda_n(A) . $$
:::

::: proof
$W$, $x_i = 0$ olan $x \in \mathbb{C}^n$ vektörlerinin alt uzayı olsun. Böyle bir $x$ vektöründen $i$. elemanı silerek $y \in \mathbb{C}^{n - 1}$ elde edin. O zaman $R_B(y) = R_A(x)$ olur. Yani $\lambda_k(B)$, @eq:man-courant-fischer içindeki maksimin değeridir ve $W$ içindeki $k$ boyutlu alt uzaylar üzerinden alınır. Boyutu $k$ olan bütün alt uzaylar üzerindeki maksimum daha büyük ya da eşittir, bu yüzden $\lambda_k(B) \le \lambda_k(A)$ olur. $\lambda_k(B)$ için minimaks biçimi, $W$ içindeki $(n - 1) - k + 1 = n - k$ boyutlu alt uzayları alır. $\mathbb{C}^n$ içindeki boyutu $n - k$ olan bütün alt uzaylar üzerinde minimaks $\lambda_{k + 1}(A)$ değeridir, bu yüzden $\lambda_k(B) \ge \lambda_{k + 1}(A)$ olur.
:::

Sonucu tekrar tekrar uygulayın. Baştaki $A_1, A_2, \dots, A_n = A$ alt matrislerinin özdeğerleri o zaman @fig:man-interlacing içindeki örüntüyü oluşturur. Burada her satır, üstündeki satırın boşluklarını doldurur. Bölüm 14'teki Lanczos yöntemi çalışırken bu örüntüyü görür.

::: figure fig:man-interlacing {fig=a2-man-interlacing width=0.95}
Simetrik bir $5 \times 5$ $A$ matrisinin baştaki $k \times k$ alt matrisleri olan $A_k$ matrislerinin özdeğerleri, her $k$ için bir satır. $A_{k-1}$ matrisinin her özdeğeri, $A_k$ matrisinin birbirine komşu iki özdeğeri arasında yer alır (noktalı çizgiler). En büyük özdeğer $a_{11} = 2$ değerinden $5.79$ değerine çıkar, en küçük özdeğer ise $2$ değerinden $-0.69$ değerine düşer.
:::

::: check chk:man-min-max
1. Hermitsel bir $3 \times 3$ matrisin özdeğerleri $5$, $2$ ve $-1$'dir. $2 \times 2$ boyutlu bir esas alt matrisin özdeğerleri hakkında ne söyleyebilirsiniz?
2. Gerçek simetrik bir $E$ matrisinin her elemanının büyüklüğü en çok $0.01$'dir ve $E$ matrisi $10 \times 10$ boyutludur. Simetrik bir $A$ matrisine $E$ eklediğimizde her özdeğerin değişimini sınırlayın.
3. Hermitsel bir $A$ matrisinin her köşegen elemanı için $a_{ii} \le \lambda_1(A)$ olduğunu gösterin.
:::
