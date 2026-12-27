---
title: Değişmeli bir halka üzerinde determinantlar
source: content/A6-modules/08-tensor-algebras/04-talg-determinants.md
source_hash: "a76eb8c8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## En üst kuvvetten determinant

$A$, $R$ üzerinde bir $n \times n$ matris olsun. $(x_1, \dots, x_k) \mapsto Ax_1 \wedge \dots \wedge Ax_k$ dönüşümü alterne olduğu için $\Lambda^k(R^n)$ üzerinde bir $\Lambda^k(A)$ doğrusal dönüşümü verir ve $\Lambda^k(AB) = \Lambda^k(A)\Lambda^k(B)$ olur. $\Lambda^n(R^n)$ modülü serbesttir ve tabanı $e_{1 \dots n} = e_1 \wedge \dots \wedge e_n$ elemanıdır.

::: proposition prop:talg-det-top (En üst kuvvet üzerinde determinant) {lean="none: this library has not stated the formula for the wedge product yet"}
$R$ üzerindeki her $n \times n$ matris $A$ için şu eşitlik vardır:
$$ Ae_1 \wedge Ae_2 \wedge \dots \wedge Ae_n = (\det A)\, e_1 \wedge e_2 \wedge \dots \wedge e_n . $$ {#eq:talg-det-top}
Dolayısıyla $R$ üzerindeki bütün $n \times n$ matrisler $A$ ve $B$ için $\det(AB) = \det A \det B$ olur.
:::

::: proof
$Ae_j = \sum_i a_{ij} e_i$ yazarak açın. Tekrarlanan bir $e_i$ içeren terimler $0$'dır ve $e_{\sigma(1)} \wedge \dots \wedge e_{\sigma(n)} = \operatorname{sgn}(\sigma)\, e_{1 \dots n}$ olur. Böylece katsayı $\sum_\sigma \operatorname{sgn}(\sigma) a_{\sigma(1)1} \cdots a_{\sigma(n)n}$ olur. Bu, $\sigma$ yerine $\sigma^{-1}$ alınmış hâliyle @eq:det-formula formülüdür. Sonra $\Lambda^n(AB) = \Lambda^n(A)\Lambda^n(B)$ eşitliği çarpım kuralını verir.
:::

Bu, @thm:wedge-det-top teoreminin bir halka üzerindeki hâlidir ve @thm:det-product teoreminden farklı olarak bölme kullanmaz.

## Ek matris

@def:adjugate tanımındaki ek matris, $R$ üzerinde de anlamlıdır.

::: proposition prop:talg-adjugate (Bir halka üzerinde ek matris)
Değişmeli bir $R$ halkası üzerindeki her $n \times n$ matris $A$ için şu eşitlikler vardır:
$$ A \operatorname{adj}(A) = \operatorname{adj}(A) A = (\det A)\, I . $$ {#eq:talg-adjugate}
:::

::: proof
$X = (x_{ij})$, $P = \mathbb{Z}[x_{11}, \dots, x_{nn}]$ üzerindeki değişkenler matrisi olsun. $X \operatorname{adj}(X) - (\det X) I$ matrisinin her $g$ elemanı bir polinomdur ve $\mathbb{Q}$ üzerinde @prop:adjugate gereğince her tam sayı noktasında sıfır olur. Bu yüzden @thm:pring-roots ve değişken sayısı üzerinden tümevarımla $g = 0$ olur. Şimdi $x_{ij} \mapsto a_{ij}$ ile tanımlanan $P \to R$ homomorfizmasını uygulayın (@prop:pring-universal, her değişken için bir kez uygulanır). Öbür çarpım da aynıdır.
:::

::: lean prop:talg-adjugate
:::

::: proposition prop:talg-det-unit (Tersinir matrisler)
$R$ üzerindeki bir $n \times n$ matris $A$ için, ancak ve ancak $\det A$, $R$'nin tersinir bir elemanı ise $A$ tersinirdir. O durumda $A^{-1} = (\det A)^{-1} \operatorname{adj}(A)$ olur.
:::

::: proof
$AB = I$ ise @prop:talg-det-top gereğince $\det A \det B = \det I = 1$ olur, yani $\det A$ tersinirdir. $\det A$ tersinir bir $u$ elemanı ise @eq:talg-adjugate eşitliğinden $u^{-1} \operatorname{adj}(A)$, $A$'nın iki yanlı bir tersidir.
:::

::: lean prop:talg-det-unit
:::

::: example ex:talg-adjugate-zt ($\mathbb{Z}[t]$ üzerinde bir matris)
Şu matrisleri alalım:
$$ A = \begin{bmatrix} t & 1 & 0 \\ 0 & t & 1 \\ 1 & 0 & t \end{bmatrix} , \qquad \operatorname{adj}(A) = \begin{bmatrix} t^2 & -t & 1 \\ 1 & t^2 & -t \\ -t & 1 & t^2 \end{bmatrix} . $$
İlk satır $\det A = t \cdot t^2 - 1 \cdot (0 - 1) = t^3 + 1$ değerini verir ve @fig:talg-adjugate içindeki resim @eq:talg-adjugate eşitliğini kontrol eder. $\mathbb{Z}[t]$'nin tersinir elemanları $\pm 1$'dir, bu yüzden $A$ tersinir değildir. $t = 0$ için $A$ bir permütasyon matrisidir ve tersi $\operatorname{adj}(A)$'dır. $t = 1$ için determinant $2$'dir, yani matris $\mathbb{Q}$ üzerinde tersinirdir ama $\mathbb{Z}$ üzerinde değildir.
:::

::: figure fig:talg-adjugate {fig=a6-talg-adjugate width=0.95}
@ex:talg-adjugate-zt için $A \operatorname{adj}(A)$ çarpımı. Köşegen dışında terimler birbirini götürür; $(1, 2)$ elemanı için bu işaretlenmiştir.
:::

## Bir halka üzerinde Cayley-Hamilton

$\chi_A(x) = \det(xI - A)$ karakteristik polinomu (@def:characteristic-polynomial) $n$ dereceli ve moniktir. A4 cildi @thm:canf-cayley-hamilton teoremini bir cisim üzerinde ispatladı. Ek matris, onu her değişmeli halka üzerinde verir.

::: theorem thm:talg-cayley-hamilton (Değişmeli bir halka üzerinde Cayley-Hamilton)
$A$, $R$ üzerinde bir $n \times n$ matris olsun ve $\chi_A(x) = x^n + c_{n-1}x^{n-1} + \dots + c_0$ olsun. O zaman şu eşitlik geçerlidir:
$$ \chi_A(A) = A^n + c_{n-1} A^{n-1} + \dots + c_1 A + c_0 I = 0 . $$
:::

::: proof
$R[x]$ halkası üzerinde @prop:talg-adjugate önermesini $xI - A$ matrisine uygulayın:
$$ (xI - A)\, B(x) = \chi_A(x)\, I , \qquad B(x) = \operatorname{adj}(xI - A) . $$
$B(x)$'in elemanlarının derecesi en çok $n - 1$'dir. $B(x) = \sum_{k=0}^{n-1} B_k x^k$ yazın ve $B_{-1} = B_n = 0$ ile $c_n = 1$ alın. $x^k$ katsayılarını karşılaştırın:
$$ B_{k-1} - AB_k = c_k I \qquad (0 \leq k \leq n) . $$
Soldan $A^k$ ile çarpıp toplayın. Ardışık terimler birbirini götürür:
$$ \chi_A(A) = \sum_{k=0}^{n} c_k A^k = \sum_{k=0}^{n} \left( A^k B_{k-1} - A^{k+1} B_k \right) = A^0 B_{-1} - A^{n+1} B_n = 0 . $$
:::

::: lean thm:talg-cayley-hamilton
:::

@ex:talg-adjugate-zt içindeki $A$ için $\chi_A(x) = (x - t)^3 - 1$ olur, dolayısıyla $(A - tI)^3 = I$ olur. Gerçekten de $A - tI$, bir $3$-devrin matrisidir.

## Sonlu üreteçli modüllerin örten dönüşümleri

::: proposition prop:talg-surjective-injective (Örten olan birebir olur)
$M$ sonlu üreteçli bir $R$-modül ve $f: M \to M$ örten bir $R$-doğrusal dönüşüm olsun. O zaman $f$ birebirdir, dolayısıyla bir izomorfizmadır.
:::

::: proof
$x \cdot m = f(m)$ ile $M$'yi bir $R[x]$-modülü yapın. $m_1, \dots, m_n$, $M$'yi üretsin. $f$ örten olduğu için bazı $b_{ij} \in R$ değerleri için $m_i = \sum_j b_{ij} x \cdot m_j$ olur. $P = (b_{ij}x)$ alırsak $(I - P)$, $m_j$'lerin oluşturduğu sütunu sıfırlar. $\operatorname{adj}(I - P)$ ile çarpın: @eq:talg-adjugate gereğince $\det(I - P)\, m_j = 0$ olur. Şimdi $\det(I - P) = 1 + x q(x)$ olduğundan her $m$ için $m + q(f)(f(m)) = 0$ olur. $f(m) = 0$ ise $m = 0$ olur.
:::

::: lean prop:talg-surjective-injective
:::

@prop:injf-prufer içindeki Prüfer grubunda $p$ ile çarpma örtendir ve çekirdeği $p$ elemanlıdır: bu grup sonlu üreteçli değildir. $\mathbb{Z}$ üzerinde $2$ ile çarpma birebirdir ama örten değildir. Sonuç olarak, $R^n$'yi üreten $n$ eleman bir taban oluşturur.

::: check chk:talg-determinants
1. $\mathbb{Z}/6$ üzerinde $\begin{bmatrix} 1 & 2 \\ 3 & 1 \end{bmatrix}$ matrisi tersinir mi? $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ matrisi tersinir mi?
2. $\mathbb{Z}[t]$ üzerinde $A = \begin{bmatrix} 0 & 1 \\ t & 0 \end{bmatrix}$ için $\chi_A$ polinomunu yazın ve $\chi_A(A) = 0$ eşitliğini kontrol edin.
3. $f$, $\bigoplus_{i \geq 1} \mathbb{Z}$ üzerinde $f(e_1) = 0$ ve $f(e_{i+1}) = e_i$ ile tanımlanan dönüşüm olsun. $f$'nin örten olduğunu ve birebir olmadığını gösterin. @prop:talg-surjective-injective önermesinin hangi koşulu sağlanmıyor?
:::
