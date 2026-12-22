---
title: Çözümler
source: content/A2-advanced-linear-algebra/10-forms/solutions.md
source_hash: "9c36a3bd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:form-bilinear
Matris $A = \begin{pmatrix} 0 & 1 \\ 1 & 3 \end{pmatrix}$ olur. Matris simetrik olduğu için $B$ simetriktir. $\det A = -1 \neq 0$ olduğundan form dejenere olmayan bir formdur. $P = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ ile yeni matris $P^{\mathsf T}AP = \begin{pmatrix} 0 & 1 \\ 1 & 5 \end{pmatrix}$ olur.
:::

::: answer chk:form-orthogonal-bases
Matris $\begin{pmatrix} 1 & 3 \\ 3 & 5 \end{pmatrix}$ olur. $v_1 = (1, 0)$ vektörünü tutun ve $e_2$ yerine $v_2 = e_2 - 3e_1 = (-3, 1)$ vektörünü alın. O zaman $Q(v_2) = 9 - 18 + 5 = -4$ olur ve $v_1$, $v_2$ tabanındaki matris $\operatorname{diag}(1, -4)$ olur. Başka bir deyişle $Q = (x_1 + 3x_2)^2 - 4x_2^2$ olur.
:::

::: answer chk:form-quadratic
Matris $\begin{pmatrix} 3 & -2 & 0 \\ -2 & 0 & \frac12 \\ 0 & \frac12 & 0 \end{pmatrix}$ olur. @eq:form-polarization eşitliğinden $B(e_1, e_2) = \frac12(Q(e_1 + e_2) - Q(e_1) - Q(e_2)) = \frac12(-1 - 3 - 0) = -2$ bulunur. Bu, 1. satır ve 2. sütundaki elemandır.
:::

::: answer chk:form-inertia
Matris $\begin{pmatrix} 1 & 2 & 0 \\ 2 & 1 & 0 \\ 0 & 0 & 2 \end{pmatrix}$ olur. Pivotlar $1$, $1 - 4 = -3$ ve $2$'dir, bu yüzden imza $(2, 1)$'dir. Özdeğerler $3$, $-1$ ve $2$'dir ve işaretleri aynıdır.
:::

::: answer chk:form-quadrics
$3x^2 + 2xy + 3y^2$ ifadesinin matrisi $\begin{pmatrix} 3 & 1 \\ 1 & 3 \end{pmatrix}$ matrisidir ve özdeğerleri 4 ile 2'dir. İmza $(2, 0)$'dır, bu yüzden konik bir elipstir. $x^2 - y^2 - z^2$ formunun imzası $(1, 2)$'dir. Negatifinin imzası $(2, 1)$ ve değeri $-1$'dir, bu yüzden yüzey iki kanatlı hiperboloittir.
:::

::: answer chk:form-alternating
Matriste $a_{13} = 1$, $a_{23} = 2$ olur, köşegenin altında bunların negatifleri bulunur ve diğer elemanlar sıfırdır. $e_1 = (1, 0, 0)$ ve $f_1 = (0, 0, 1)$ alın, çünkü $B(e_1, f_1) = 1$. @alg:form-symplectic-basis algoritmasının 5. adımı $(0, 1, 0)$ yerine $(0, 1, 0) - 2e_1 = (-2, 1, 0)$ vektörünü koyar ve $B$'nin bu vektörle herhangi bir vektör üzerindeki değeri sıfırdır. Böylece $z_1 = (-2, 1, 0)$ radikali gerer ve rank 2'dir.
:::

::: answer chk:form-hermitian
$H(v_1, v_1) = 1$ olan $v_1 = (1, 0)$ vektörünü tutun. $a_{12} = 2i$ elemanını sıfırlamak için $v_2 = e_2 - 2ie_1 = (-2i, 1)$ alın. O zaman $H(v_1, v_2) = -2i + 2i = 0$ ve $H(v_2, v_2) = -3$ olur. İmza $(1, 1)$'dir. 3 ve $-1$ özdeğerleri aynı cevabı verir.
:::

## Alıştırmalar

::: solution exr:form-matrix-change
Matris $A = \begin{pmatrix} 1 & 3 \\ 1 & 2 \end{pmatrix}$ matrisidir ve simetrik değildir. $P = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$ ile,
$$ P^{\mathsf T}AP = \begin{pmatrix} 7 & -3 \\ 1 & -1 \end{pmatrix} . $$
Örneğin $B(w_1, w_2) = 1 - 3 + 1 - 2 = -3$ olur. $\det A = -1 \neq 0$ olduğundan form dejenere olmayan bir formdur. Kontrol: $\det P^{\mathsf T}AP = -4 = (\det P)^2\det A$. Simetrik kısmın matrisi $\frac12(A + A^{\mathsf T}) = \begin{pmatrix} 1 & 2 \\ 2 & 2 \end{pmatrix}$, alterne kısmın matrisi $\frac12(A - A^{\mathsf T}) = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ matrisidir. Böylece $B(x, y) = (x_1y_1 + 2x_1y_2 + 2x_2y_1 + 2x_2y_2) + (x_1y_2 - x_2y_1)$ olur.
:::

::: solution exr:form-diagonalize
1. $a_{11} = 1$ pivotu $v_2 = e_2 - e_1$ verir ve geriye $\begin{pmatrix} 1 & 2 \\ 2 & 5 \end{pmatrix}$ bloğu kalır. Sonraki pivot 1'dir, $v_3 = e_3 - 2v_2 = (2, -2, 1)$ verir ve son pivot $5 - 4 = 1$'dir. Böylece $(1, 0, 0)$, $(-1, 1, 0)$, $(2, -2, 1)$ tabanı ortogonaldir, matris $I$'dır ve $Q = (x_1 + x_2)^2 + (x_2 + 2x_3)^2 + x_3^2$ olur. İmza $(3, 0)$'dır.
2. Matrisin köşegeni sıfırdır ve diğer elemanları $\frac12$'dir. $v_1 = e_1 + e_2$ onarımı $Q(v_1) = 1$ pivotunu verir. Sıfırlama, $Q(v_2) = -\frac14$ olan $v_2 = e_2 - \frac12v_1 = (-\frac12, \frac12, 0)$ ve $Q(v_3) = 1 - 1 - 1 = -1$ olan $v_3 = e_3 - v_1 = (-1, -1, 1)$ vektörlerini verir. $B(v_2, v_3) = 0$ olduğu görülür. Köşegen matris $\operatorname{diag}(1, -\frac14, -1)$ olur ve imza $(1, 2)$'dir.
:::

::: solution exr:form-classify
1. Sol taraf $(x - 2y)^2$ ifadesidir ve imzası $(1, 0)$'dır. Eğri, $x - 2y = 1$ ve $x - 2y = -1$ paralel doğru çiftidir.
2. $\begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$ matrisinin determinantı $-3$'tür, bu yüzden imza $(1, 1)$'dir ve eğri bir hiperboldür.
3. Sol taraf $(x + y)^2 + z^2$ ifadesidir, imzası $(2, 0)$'dır ve radikali $(1, -1, 0)$ tarafından gerilir. Yüzey, ekseni $(1, -1, 0)$ doğrultusunda olan, bir elips üzerindeki silindirdir.
4. @exr:form-diagonalize alıştırmasından imza $(1, 2)$'dir. Negatif formun imzası $(2, 1)$ ve değeri $-1$'dir, bu yüzden yüzey iki kanatlı hiperboloittir.
:::

::: solution exr:form-mixed-hessian
$f$ için Hesse matrisi $\begin{pmatrix} 2 & 3 \\ 3 & 2 \end{pmatrix}$ matrisidir ve determinantı $-5$'tir. İmza $(1, 1)$'dir, bu yüzden orijin bir eyer noktasıdır. $y = -x$ doğrusu boyunca $f = -x^2 < 0$ olur. $g$ için Hesse matrisi $\begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$ matrisidir ve pivotları 2 ile $\frac32$'dir. İmza $(2, 0)$'dır, bu yüzden orijin kesin bir minimumdur. Köşegen elemanlar yalnızca formun iki eksen üzerindeki değerlerini verir ve $3xy$ terimi $f$'yi eksenlerin arasında negatif yapar.
:::

::: solution exr:form-hermitian-2
İlk matris için determinant $2 - |1 + i|^2 = 0$ ve iz 3'tür, bu yüzden özdeğerler 3 ve 0'dır. İmza $(1, 0)$'dır ve form dejeneredir, radikali $(1 + i, -2)$ tarafından gerilir. İkinci matris için determinant $-1$'dir, bu yüzden özdeğerlerin işaretleri zıttır. Özdeğerler 1 ve $-1$'dir, imza $(1, 1)$'dir ve form dejenere olmayan bir formdur.
:::

::: solution exr:form-perp-dim
$n = \dim V$ ve $k = \dim W$ olsun. $V$ içindeki her $v$ vektörünü $W$ üzerindeki $w \mapsto B(w, v)$ doğrusal forma gönderin. Bu $V \to W^*$ dönüşümü örtendir: $B$ dejenere olmadığı için $V$'den $V^*$'a giden $v \mapsto B(\cdot, v)$ dönüşümü bir izomorfizmadır ve $W$ üzerindeki her doğrusal form, $V$ üzerindeki bir doğrusal forma genişletilebilir. Çekirdeği $W^\perp$ olduğundan $\dim W^\perp = n - k$ olur. $W$ içindeki her $w$ ve $W^\perp$ içindeki $v$ için $B(v, w) = \pm B(w, v) = 0$ olur, bu yüzden $W \subseteq (W^\perp)^\perp$ olur. İkisinin de boyutu $n - (n - k) = k$ olduğundan eşittirler. Son olarak $W \cap W^\perp$, $B$'nin $W$'ye kısıtlamasının radikalidir. Bu 0 ise boyut sayımı $V = W \oplus W^\perp$ verir, 0 değilse toplam direkt değildir.
:::

::: solution exr:form-quadratic-polynomial
$Q$ bir kuadratik form olsun. $B_Q$ tanımı gereğince $Q(u + v) = Q(u) + Q(v) + B_Q(u, v)$ olur. Bunu $u = x_1e_1$ ve $v = x_2e_2 + \dots + x_ne_n$ için uygulayın ve aynısını $v$ için tekrarlayın:
$$ Q(x) = \sum_i x_i^2Q(e_i) + \sum_{i < j} x_ix_jB_Q(e_i, e_j) . $$
Böylece $c_{ii} = Q(e_i)$ ve $i < j$ için $c_{ij} = B_Q(e_i, e_j)$ olur. Hiçbir bölme yoktur, bu yüzden yöntem karakteristik 2'de de çalışır. Tersine, bu biçimdeki bir $Q$ polinomu için $Q(ax) = a^2Q(x)$ olur ve $Q(x + y) - Q(x) - Q(y) = \sum_{i \le j} c_{ij}(x_iy_j + y_ix_j)$ çift doğrusaldır.
:::

::: solution exr:form-two-squares
$a^2 = b^2$ ise $(a - b)(a + b) = 0$ olur, yani $b = \pm a$. $a \neq 0$ için $a$ ve $-a$ sayıları farklıdır, çünkü $p$ tek sayıdır. Böylece $p - 1$ sıfırdan farklı sayı $(p - 1)/2$ sıfırdan farklı kare verir ve 0 ile birlikte $(p + 1)/2$ kare vardır. $\{a^2\}$ kümesinin ve $\{c - b^2\}$ kümesinin her birinin $\mathbb{F}_p$ içinde $(p + 1)/2$ elemanı vardır. Eleman sayılarının toplamı $p + 1 > p$ olduğundan kesişirler: bazı $a$ ve $b$ için $a^2 = c - b^2$ olur. $\mathbb{F}_2$ içinde de doğrudur, çünkü $0 = 0^2 + 0^2$ ve $1 = 1^2 + 0^2$.
:::

::: solution exr:form-jacobi-minors
İlk $k - 1$ adımın onarım gerektirmediğini varsayın. Bu adımlar önceki satırların katlarını sonraki satırlara ekledi, sütunlar için de aynısı yapıldı. Böyle adımlar her öncü esas minörü korur ve sol üstteki $k \times k$ bloğu $\operatorname{diag}(d_1, \dots, d_k)$ köşegen matrisi yapmıştır. Böylece $D_k = d_1 \cdots d_k$ ve $d_k = D_k/D_{k-1} \neq 0$ olur. Demek ki $k$. adım da onarım gerektirmez. Şimdi ancak ve ancak $D_k$ ile $D_{k-1}$ zıt işaretliyse $d_k < 0$ olur, bu yüzden $n_-$ işaret değişimlerinin sayısıdır. Örnekte $D_1 = 2$, $D_2 = -3$ ve $D_3 = -11$ olur. $1, 2, -3, -11$ dizisinin tek bir işaret değişimi vardır ve pivotlar $2$, $-\frac32$ ve $\frac{11}{3}$'tür. İmza $(2, 1)$'dir.
:::

::: solution exr:form-parabola
Burada $A = \begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix}$, $b = (-1, -1)$ ve $c = 0$ olur. $Ax_0 = -b$ sistemi $x_0 - y_0 = 1$ ve $-x_0 + y_0 = 1$ denklemlerini verir ve bunların ortak çözümü yoktur. Yeni koordinatlarda $(x - y)^2 = 2u^2$ ve $-2x - 2y = -2\sqrt2\,v$ olur, bu yüzden denklem $v = u^2/\sqrt2$ olur ve bir paraboldür. Genel olarak, eksenleri @thm:spectral-real gereğince $A = \operatorname{diag}(\lambda, 0)$ ve $\lambda > 0$ olacak biçimde döndürün. Denklem $\lambda x^2 + 2b_1x + 2b_2y + c = 0$ olur. Merkez ancak ve ancak $b_2 = 0$ ise vardır, bu yüzden burada $b_2 \neq 0$ olur. Tam kareye tamamlama $\lambda(x + b_1/\lambda)^2 = -2b_2y + c'$ verir ve bu bir paraboldür.
:::

::: solution exr:form-symplectic-4
$B(e_1, e_2) = 1$ olduğundan ilk çift $e_1 = (1, 0, 0, 0)$, $f_1 = (0, 1, 0, 0)$ olur. 5. adım $v_3 + e_1 = (1, 0, 1, 0)$ ve $v_4 - f_1 = (0, -1, 0, 1)$ verir ve bu ikisinin $B$ değeri 2'dir. $\mathbb{Q}$ üzerinde ikinci çift $e_2 = (1, 0, 1, 0)$ ve $f_2 = (0, -\frac12, 0, \frac12)$ olur ve rank 4'tür. $\mathbb{F}_2$ üzerinde 2 sayısı 0'dır, bu yüzden $(1, 0, 1, 0)$ ve $(0, 1, 0, 1)$ vektörleri radikali gerer ve rank 2'dir. Pfaffian $a_{12}a_{34} - a_{13}a_{24} + a_{14}a_{23} = 1 - 0 + 1 = 2$ ve $\det A = 4$'tür. Rank ancak ve ancak cisimde $\det A \neq 0$ ise 4'tür ve $\mathbb{F}_2$ içinde $4 = 0$ olur. Go'da `SymplecticBasis(field.Q{}, a)` çağrısı $m = 2$ döndürür, aynı çağrı `field.NewFp(2)` cismiyle $m = 1$ döndürür.
:::

::: solution exr:form-count-conic
Program bütün $p^2$ ikili üzerinde döngü kurar. İlk sayım $p = 3, 7, 11, 19, \dots$ için $p + 1$, $p = 5, 13, 17, 29, \dots$ için $p - 1$'dir, yani $p - (-1)^{(p-1)/2}$'dir. İkinci sayım, $p$ 4'e bölündüğünde kalan 3 ise 1, kalan 1 ise $2p - 1$'dir. İkinci durumda $-1 = s^2$ olur ve $x^2 + y^2 = (x - sy)(x + sy)$ ifadesi 0'dan geçen iki doğru üzerinde sıfırdır, bu iki doğrunun tek bir ortak noktası vardır. $(-1, 0)$ noktasından geçen $t$ eğimli bir doğru, $1 + t^2 = 0$ olmadıkça eğriyi bir noktada daha keser. Böylece $p$ eğimin her biri için eğrinin bir noktası vardır; buna $(-1, 0)$ noktasının kendisi eklenir ve her izotrop eğim için bir nokta çıkarılır.
:::

::: hint exr:form-signature-stable
$(p, q)$, $A$ matrisinin imzası olsun ve $p + q = n$ olsun. $x^{\mathsf T}Ax > 0$ olan $p$ boyutlu bir $U$ alt uzayı alın ve $m > 0$, $x^{\mathsf T}Ax$ ifadesinin $U$ içindeki birim vektörler üzerindeki en küçük değeri olsun. $\lVert A' - A \rVert < m$ için $A'$ matrisinin formu $U$ üzerinde hâlâ pozitiftir. Aynısını $q$ için yapın ve $n'_+ + n'_- \le n$ eşitsizliğini kullanın. Örnek için $\operatorname{diag}(1, 0)$ yakınında $\operatorname{diag}(1, \varepsilon)$ ve $\operatorname{diag}(1, -\varepsilon)$ matrislerini karşılaştırın.
:::

::: hint exr:form-odd-skew
$\det A$, $\det A^{\mathsf T}$ ve $\det(-A) = (-1)^n\det A$ değerlerini karşılaştırın ve 2'ye bölün. $\mathbb{F}_2$ üzerinde $1 \times 1$ türünden $(1)$ matrisine bakın. Alterne bir matrisin rankı çifttir ve çift bir sayı, tek sayı olan $n$'den küçüktür.
:::

::: hint exr:form-trace-signature
$X = S + K$ matrisini simetrik bir kısma ve çarpık simetrik bir kısma ayırın. $\operatorname{tr}(SK) = 0$, $\operatorname{tr}(S^2) = \sum_{i,j} s_{ij}^2$ ve $\operatorname{tr}(K^2) = -\sum_{i,j} k_{ij}^2$ olduğunu gösterin. Sonra iki kısmın boyutlarını sayın. $\operatorname{tr}(X^{\mathsf T}Y) = \sum_{i,j} x_{ij}y_{ij}$ formu pozitif tanımlıdır.
:::

::: hint exr:form-hermitian-real-part
@thm:form-hermitian-inertia teoremindeki gibi bir $v_1, \dots, v_n$ tabanı alın. $v_1, iv_1, \dots, v_n, iv_n$ vektörlerinin $S$ için ortogonal olan gerçek bir taban olduğunu ve $S(iv_k, iv_k) = S(v_k, v_k) = H(v_k, v_k)$ olduğunu gösterin. $\omega$ için $\omega(u, v) = S(iu, v)$ eşitliğini kullanın: $\omega$'nın radikalindeki bir vektör $S$'nin radikalindedir.
:::

::: hint exr:form-witt-cancellation
$Q$'nun ortogonal bir tabanı sayesinde, $a \neq 0$ olan 1 boyutlu bir $ax^2$ formunu sadeleştirmek yeterlidir. O zaman bütün uzayın bir $\Phi$ formu vardır ve $\Phi(u) = \Phi(w) = a$ olan iki $u$ ve $w$ vektörü vardır, $Q_1$ ve $Q_2$ ise $\Phi$'nin $u^\perp$ ve $w^\perp$ üzerindeki kısıtlamalarıdır. $\Phi(u + w) + \Phi(u - w) = 4a \neq 0$ olduğundan ikisinden biri 0 değildir. Birinci durumda $s_{u-w}$ dönüşümünün, ikinci durumda $s_ws_{u+w}$ dönüşümünün $u$'yu $w$'ye götürdüğünü gösterin. Dönüşüm $\Phi$'yi korur, bu yüzden $u^\perp$'yi $w^\perp$'ye götürür.
:::

::: hint exr:form-finite-field
@exr:form-two-squares alıştırmasındaki sayımı $q$ elemanlı cisimde tekrarlayarak, sıfırdan farklı her $a$ ve $b$ için $ax^2 + by^2 = c$ denkleminin bir çözümü olduğunu gösterin. Böylece rankı en az 2 olan dejenere olmayan bir form 1 değerini alır. $Q(v) = 1$ olan bir $v$ vektörünün doğrusunu ayırın ve tümevarım kullanarak $x_1^2 + \dots + x_{n-1}^2 + dx_n^2$ biçimine ulaşın. $d$'nin sıfırdan farklı karelere göre sınıfı determinantın sınıfıdır ve böyle iki sınıf vardır.
:::
