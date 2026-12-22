---
title: Çözümler
source: content/A1-linear-algebra/06-linear-maps/solutions.md
source_hash: "4f91625f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:linear-maps
1. $(x, y) \mapsto (y, x)$ ve $(x, y) \mapsto (2x - y, 0)$ doğrusaldır. $(x, y) \mapsto (x + 1, y)$ dönüşümü doğrusal değildir, çünkü $\mathbf{0}$'ı $(1, 0)$'a gönderir. $(x, y) \mapsto (|x|, y)$ dönüşümü de doğrusal değildir, çünkü $(-1, 0)$'ı $-T(1, 0) = (-1, 0)$'a değil, $(1, 0)$'a gönderir.
2. $(2, 0) = (1, 1) + (1, -1)$ olduğundan $T(2, 0) = (3, 1) + (1, -1) = (4, 0)$. Ayrıca $(0, 1) = \tfrac12(1, 1) - \tfrac12(1, -1)$ olduğundan $T(0, 1) = \tfrac12(3, 1) - \tfrac12(1, -1) = (1, 1)$.
3. $x(p + q) = xp + xq$ ve $x(cp) = c(xp)$. $x$ ile çarpma dereceyi bir artırır, bu yüzden $\mathcal{P}_2$'yi $\mathcal{P}_3$'e gönderir.
:::

::: answer chk:kernel-and-image
1. $(x - y, y - z) = \mathbf{0}$ eşitliği ancak ve ancak $x = y = z$ olduğunda sağlanır, bu yüzden çekirdek $(1, 1, 1)$ noktasından geçen doğrudur. Görüntü $T(1, 0, 0) = (1, 0)$ ve $T(0, 0, -1) = (0, 1)$ vektörlerini içerir, yani $\mathbb{R}^2$'dir.
2. Birebir değildir: $x(x - 1)$ vektörü $(0, 0)$'a gider. Örtendir: $c$ sabiti $(c, c)$'ye, $x$ ise $(0, 1)$'e gider ve bu vektörler $\mathbb{R}^2$'yi gerer.
3. Bir çözüm $2$ sabitidir. 0'daki değerlendirmenin çekirdeği $bx + cx^2$ polinomlarının kümesidir. Yani çözümler, bütün $b$, $c$ sayıları için $2 + bx + cx^2$'dir.
:::

::: answer chk:rank-nullity
1. Görüntü $\mathbb{R}^3$'tür, bu yüzden çekirdeğin boyutu $5 - 3 = 2$'dir.
2. Hayır. $\dim \mathcal{P}_4 = 5 > 4 = \dim \mathbb{R}^{2 \times 2}$ olduğundan @cor:dimension-bounds gereğince dönüşüm birebir değildir.
3. $c$ sabiti $c$'ye gider, bu yüzden dönüşüm örtendir ve rank 1'dir. Sıfırlık $4 - 1 = 3$'tür.
:::

::: answer chk:matrix-of-a-map
1. $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ ve $\begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \end{bmatrix}$, çünkü $\mathbf{e}_1 \mapsto (0, 1)$, $\mathbf{e}_2 \mapsto (0, 0)$ ve $\mathbf{e}_3 \mapsto (1, 0)$.
2. $T1 = (1, 0)$, $Tx = (1, 1)$ ve $Tx^2 = (0, 2)$, bu yüzden matris $\begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 2 \end{bmatrix}$'dir.
3. $\begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 2 \\ 0 & 0 & 0 \end{bmatrix}$. Bu matris $(4, -2, 5)$'i $(-2, 10, 0)$'a gönderir, yani $D(4 - 2x + 5x^2) = -2 + 10x$.
:::

::: answer chk:change-of-basis
1. $P = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$ ve $P^{-1} = \begin{bmatrix} 1 & -1 \\ -1 & 2 \end{bmatrix}$. $(3, 4)$'ün yeni koordinatları $P^{-1}(3, 4) = (-1, 5)$'tir ve gerçekten $-(2, 1) + 5(1, 1) = (3, 4)$.
2. $P = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$, $AP = \begin{bmatrix} 1 & 3 \\ 0 & 3 \end{bmatrix}$ ve $P^{-1}AP = \begin{bmatrix} 1 & 0 \\ 0 & 3 \end{bmatrix}$. $(1, 1)$ vektörü 3 katına uzar.
3. Hayır. İzleri 3 ve 4'tür ve @prop:similar-trace gereğince benzer matrislerin izi aynıdır.
:::

::: answer chk:isomorphisms
1. $\mathbb{R}^6$, $\mathcal{P}_5$ ve $\mathbb{R}^{2 \times 3}$ uzaylarının boyutu 6'dır, bu yüzden birbirleriyle izomorftur. $\mathcal{P}_6$'nın boyutu 7, $\mathbb{R}^{3 \times 3}$'ün boyutu 9'dur, bu yüzden bu ikisinin her biri diğerlerinin hiçbiriyle izomorf değildir.
2. Dönüşümün matrisi $\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$'dir, bu yüzden doğrusaldır. $x + y = 0$ ve $x - y = 0$ ise $x = y = 0$ olur, yani birebirdir ve @cor:injective-iff-surjective gereğince bir izomorfizmadır. Tersi $(u, v) \mapsto \bigl(\tfrac12(u + v),\ \tfrac12(u - v)\bigr)$'dir.
3. Hayır. İkinci sütun birincinin iki katıdır, yani sütunlar bağımlıdır, 3. önerme sağlanmaz ve dolayısıyla 4. önerme de sağlanmaz.
:::

::: answer chk:graphics
1. $\begin{bmatrix} 1 & 0 & -1 \\ 0 & 1 & 3 \\ 0 & 0 & 1 \end{bmatrix}$. Bu matris $(2, 2, 1)$'i $(1, 5, 1)$'e, yani $(1, 5)$ noktasına gönderir.
2. $\mathbf{c} = (1, 1)$ etrafında $180^\circ$ dönme $\mathbf{v} \mapsto -(\mathbf{v} - \mathbf{c}) + \mathbf{c} = -\mathbf{v} + (2, 2)$ biçimindedir ve matrisi $\begin{bmatrix} -1 & 0 & 2 \\ 0 & -1 & 2 \\ 0 & 0 & 1 \end{bmatrix}$'tir.
3. @eq:perspective gereğince $(3, 0, -6)$ noktası $(3/6, 0) = (0.5, 0)$ noktasında, $(3, 0, -12)$ noktası ise $(0.25, 0)$ noktasında görünür: iki kat uzaktaki nokta merkeze iki kat yakın görünür.
:::

## Alıştırmalar

::: solution exr:which-linear
1. Doğrusal değil: $T(2(1, 1)) = (4, 4)$ ama $2T(1, 1) = (4, 2)$.
2. Doğrusal: bu, $\begin{bmatrix} 2 & 0 & -1 \\ 0 & 0 & 0 \end{bmatrix}$ matrisinin dönüşümüdür.
3. Doğrusal: iki değerlendirmenin toplamıdır.
4. Doğrusal değil: $(2 \cdot 1)^2 = 4$ ama $2 \cdot 1^2 = 2$.
5. Doğrusal: $B(A + C) = BA + BC$ ve $B(cA) = c(BA)$.
6. Doğrusal değil: $(2I)^{\mathsf T}(2I) = 4I$ ama $2(I^{\mathsf T}I) = 2I$.
:::

::: solution exr:standard-matrices
1. $\mathbf{e}_1 \mapsto (\cos\theta, \sin\theta)$ ve $\mathbf{e}_2 \mapsto (-\sin\theta, \cos\theta)$, bu yüzden matris $\begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}$'dir.
2. Doğru üzerinde $\mathbf{e}_1$'e en yakın nokta $(\tfrac12, \tfrac12)$'dir ve aynısı $\mathbf{e}_2$ için de geçerlidir. Matris $\frac12\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$'dir.
3. $\begin{bmatrix} 1 & -1 & 0 \\ 0 & 0 & 2 \end{bmatrix}$.
4. $\mathbf{e}_1 \mapsto \mathbf{e}_2$, $\mathbf{e}_2 \mapsto \mathbf{e}_3$ ve $\mathbf{e}_3 \mapsto \mathbf{e}_1$, bu yüzden matris $\begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix}$'dir. Üç adım her koordinatı yerine geri götürür, bu yüzden küpü $I$'dır.
:::

::: solution exr:matrix-in-bases
1. $T1 = (1, 1)$, $Tx = (0, 1)$ ve $Tx^2 = (0, 1)$, bu yüzden matris $\begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 1 \end{bmatrix}$'dir.
2. $T\bigl(x(x - 1)\bigr) = (0, 0)$, bu yüzden matris $\begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 0 \end{bmatrix}$'dir.
3. İlk iki sütun bağımsızdır, bu yüzden rank 2'dir ve üçüncü sütun $x(x - 1)$'in çekirdekte olduğunu gösterir. @thm:rank-nullity-maps gereğince sıfırlık $3 - 2 = 1$'dir, yani çekirdek $x(x - 1)$'in katlarının kümesidir.
:::

::: solution exr:kernels-images
1. $D^2p = 0$ eşitliği ancak ve ancak $p$'nin derecesi en çok 1 olduğunda sağlanır, bu yüzden $\ker D^2 = \mathcal{P}_1$ olur ve boyutu 2'dir. Görüntü $\mathcal{P}_2$'dir, boyutu 3'tür ve $5 = 2 + 3$.
2. Çekirdek, izi 0 olan matrislerin kümesidir ve boyutu 8'dir. Görüntü $\mathbb{R}$'dir ve $9 = 8 + 1$.
3. Çekirdek, simetrik matrislerin kümesidir ve boyutu $n(n + 1)/2$'dir: köşegen üzerindeki ve köşegenin üstündeki elemanlar serbesttir. Her $B = A - A^{\mathsf T}$ için $B^{\mathsf T} = -B$ olur ve bu tür matrislerin uzayının boyutu $n(n - 1)/2$'dir. Teorem gereğince görüntünün boyutu $n^2 - n(n + 1)/2 = n(n - 1)/2$'dir, yani görüntü bu uzayın tamamıdır.
4. $MX = 0$ eşitliği ancak ve ancak $X$'in her sütunu $N(M)$ içinde, yani $(2, -1)$'in katları arasında olduğunda sağlanır. Bu yüzden çekirdeğin boyutu 2'dir. $MX$'in sütunları $C(M)$ içindedir, yani $(1, 2)$'nin katlarıdır ve böyle her matris bir değerdir: görüntünün boyutu 2'dir ve $4 = 2 + 2$.
:::

::: solution exr:shift-polynomial
1. $(p + q)(x + 1) = p(x + 1) + q(x + 1)$ ve $(cp)(x + 1) = c\,p(x + 1)$. $S1 = 1$, $Sx = 1 + x$ ve $Sx^2 = 1 + 2x + x^2$ olduğundan matris $\begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 2 \\ 0 & 0 & 1 \end{bmatrix}$'dir.
2. $p(x) \mapsto p(x - 1)$ dönüşümü $S$'yi geri alır. Matrisi $\begin{bmatrix} 1 & -1 & 1 \\ 0 & 1 & -2 \\ 0 & 0 & 1 \end{bmatrix}$'dir ve iki matrisin çarpımı $I$'dır.
3. $D1 = 0$, $D(x + 1) = 1$ ve $D(x + 1)^2 = 2(x + 1)$, bu yüzden matris $\begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 2 \\ 0 & 0 & 0 \end{bmatrix}$'dir ve $1, x, x^2$ tabanındaki matrisin aynısıdır. Taban değiştirme matrisi $P$'nin sütunları $[1]$, $[x + 1]$, $[(x + 1)^2]$'dir, yani $P = [S]$. @thm:change-of-basis ve @thm:composition-matrix gereğince yeni matris $[S]^{-1}[D][S] = [S^{-1}DS]$'dir. $p(x + 1)$'in türevi $p'(x + 1)$'dir, bu yüzden $DS = SD$ ve $S^{-1}DS = D$.
:::

::: solution exr:x-derivative
1. $T x^k = x \cdot kx^{k-1} = kx^k$, bu yüzden matris köşegendir ve köşegen elemanları $0, 1, 2, 3$'tür.
2. Çekirdek, sabitlerin kümesidir. Görüntü $x$, $x^2$, $x^3$ tarafından gerilir: $p(0) = 0$ olan polinomların kümesidir.
3. $T - cI$ dönüşümünün matrisi köşegendir ve köşegen elemanları $-c, 1 - c, 2 - c, 3 - c$'dir. Bu dönüşüm ancak ve ancak hiçbir eleman 0 değilse, yani $c$ sayısı 0, 1, 2 ya da 3 değilse bir izomorfizmadır.
:::

::: solution exr:projection-change
1. $T(1, 2) = (1, 2)$ ve $T(-2, 1) = \mathbf{0}$, bu yüzden matris $\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$'dir.
2. $P = \begin{bmatrix} 1 & -2 \\ 2 & 1 \end{bmatrix}$ ile $A = P\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}P^{-1} = \begin{bmatrix} 1 & 0 \\ 2 & 0 \end{bmatrix} \cdot \frac15\begin{bmatrix} 1 & 2 \\ -2 & 1 \end{bmatrix} = \frac15\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$.
3. $A^2 = \frac1{25}\begin{bmatrix} 5 & 10 \\ 10 & 20 \end{bmatrix} = A$. Doğru üzerinde olan bir nokta zaten yerinden oynamaz, bu yüzden ikinci bir izdüşüm hiçbir şeyi değiştirmez.
:::

::: solution exr:sequence-shifts
1. $LR(a_1, a_2, \dots) = L(0, a_1, a_2, \dots) = (a_1, a_2, \dots)$. Ama $RL(a_1, a_2, \dots) = (0, a_2, a_3, \dots)$ olur ve bu, $a_1 \neq 0$ iken diziden farklıdır.
2. $\ker L$, $(c, 0, 0, \dots)$ dizilerinin kümesidir ve $L$ örtendir. $\ker R = \{\mathbf{0}\}$'dır ve $\operatorname{im} R$, $a_1 = 0$ olan dizilerin kümesidir. $R$ birebir olduğundan $\ker RL = \ker L$ ve $\operatorname{im} RL = \operatorname{im} R$.
3. Bir tabanda $S$ ve $T$ kare matris olur ve @thm:composition-matrix gereğince $[S][T] = I$'dır. @thm:one-sided-inverse gereğince $[T][S] = I$ de olur, yani $TS = I$.
:::

::: solution exr:isomorphism-basis
1. $\sum c_i\,T\mathbf{v}_i = \mathbf{0}$ ise $T(\sum c_i\mathbf{v}_i) = \mathbf{0}$ olur ve $T$ birebir olduğundan $\sum c_i\mathbf{v}_i = \mathbf{0}$'dır. Bağımsızlık her $i$ için $c_i = 0$ verir.
2. $W$ içindeki her $\mathbf{w}$, bir $\mathbf{v}$ için $T\mathbf{v}$'dir ve $\mathbf{v} = \sum c_i\mathbf{v}_i$'dir. Yani $\mathbf{w} = \sum c_i\,T\mathbf{v}_i$.
3. $T(U)$, $T$'nin $U$'ya kısıtlamasının görüntüsüdür; bu kısıtlama $U$'dan $W$'ye bir doğrusal dönüşümdür, bu yüzden @prop:kernel-image-subspaces gereğince bir alt uzaydır. Kısıtlama birebirdir, bu yüzden @thm:rank-nullity-maps gereğince $\dim T(U) = \dim U - 0$.
:::

::: solution exr:affine-moves
1. Yansıma $(x, y)$'yi $(x, 2 - y)$'ye gönderir ve matrisi $\begin{bmatrix} 1 & 0 & 0 \\ 0 & -1 & 2 \\ 0 & 0 & 1 \end{bmatrix}$'dir.
2. $R = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ ve $\mathbf{c} = (1, 2)$ ile $R\mathbf{c} = (-2, 1)$ ve $\mathbf{c} - R\mathbf{c} = (3, 1)$. Matris $\begin{bmatrix} 0 & -1 & 3 \\ 1 & 0 & 1 \\ 0 & 0 & 1 \end{bmatrix}$'dir ve $(1, 2)$'yi sabit tutar.
3. $\mathbf{c}$ etrafında $\theta$ kadar dönmenin matrisi $R_\theta$ ve $\mathbf{c} - R_\theta\mathbf{c}$ bloklarından oluşur; $\mathbf{d}$ etrafında $-\theta$ kadar dönmenin blokları ise $R_{-\theta}$ ve $\mathbf{d} - R_{-\theta}\mathbf{d}$'dir. @prop:affine-matrix gereğince bileşkenin sol üst bloğu $R_{-\theta}R_\theta = I$'dır, yani bileşke bir ötelemedir.
:::

::: hint exr:rank-nullity-second-proof
Bağımsızlık için $\sum a_i\mathbf{u}_i + \sum b_j\mathbf{k}_j = \mathbf{0}$ ifadesine $T$'yi uygulayın: bu, $\sum a_i\mathbf{w}_i = \mathbf{0}$ verir. Germe için $T\mathbf{v} = \sum a_i\mathbf{w}_i$ yazın ve $\mathbf{v} - \sum a_i\mathbf{u}_i$ vektörünün çekirdekte olduğunu gösterin. Görüntünün boyutu sonludur, çünkü $T$, $V$'nin bir tabanını $\operatorname{im} T$'yi geren sonlu bir listeye gönderir.
:::

::: hint exr:kernel-equals-image
1. Eşit $k$ boyutları $3 = k + k$ verirdi.
2. $T(x_1, x_2, x_3, x_4) = (x_3, x_4, 0, 0)$ dönüşümünü deneyin.
3. Her $T\mathbf{v}$ görüntüdedir, yani çekirdektedir ve $T(T\mathbf{v}) = \mathbf{0}$'dır. Tersine, $T(T\mathbf{v}) = \mathbf{0}$ eşitliği $T\mathbf{v}$'nin çekirdekte olduğunu söyler.
:::

::: hint exr:product-rank
1. Her $ST\mathbf{v}$, $S$'nin bir değeridir. $ST$'nin görüntüsü, $S$'nin $\operatorname{im} T$'ye kısıtlamasının görüntüsüdür, bu yüzden @thm:rank-nullity-maps gereğince boyutu en çok $\dim \operatorname{im} T$'dir.
2. Standart tabanlarla @thm:composition-matrix teoremini kullanın.
3. $A = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$ ve $B = \begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix}$ matrislerini deneyin.
:::

::: hint exr:st-and-ts
1. $T\mathbf{v} = \mathbf{0}$ ise $\lambda\mathbf{v} = S(T\mathbf{v}) = \mathbf{0}$ olur ve bu imkânsızdır. O zaman $TS(T\mathbf{v}) = T(ST\mathbf{v}) = T(\lambda\mathbf{v}) = \lambda\,T\mathbf{v}$.
2. $T(x, y) = x$ ve $S(x) = (x, 0)$ dönüşümlerini $\mathbf{v} = (0, 1)$ ile deneyin.
:::

::: hint exr:space-of-maps
1. Koordinatlar toplamlara ve katlara uyar, bu yüzden sütun sütun $[S + T] = [S] + [T]$ ve $[cT] = c[T]$ olur. @prop:map-from-basis gereğince her matris tek bir doğrusal dönüşümün matrisidir.
2. @thm:isomorphic-iff-dimension teoremini kullanın.
3. $(i, j)$ yerinde 1 olan matris, $\mathbf{v}_j$'yi $\mathbf{w}_i$'ye ve $\mathcal{B}$'nin diğer taban vektörlerini $\mathbf{0}$'a gönderen dönüşüme aittir.
:::

::: hint exr:rank-normal-form
1. İspattaki $\mathcal{B} = (\mathbf{v}_1, \dots, \mathbf{v}_r, \mathbf{k}_1, \dots, \mathbf{k}_q)$ tabanını alın ve $T\mathbf{v}_1, \dots, T\mathbf{v}_r$ listesini $W$'nin bir $\mathcal{C}$ tabanına tamamlayın.
2. $\mathbb{R}^n$ ve $\mathbb{R}^m$ tabanları değiştirildikten sonra her iki matris de aynı $N_r$ matrisine eşit olur. Karşıtı için, tersinir çarpanlar rankı değiştirmez; bunu @prop:similar-trace ispatında olduğu gibi kullanın.
:::

::: hint exr:hermite-interpolation
1. $p(0) = p'(0) = 0$ koşulları $p = x^2(a + bx)$ verir. Sonra $p(1) = a + b = 0$ ve $p'(1) = 2a + 3b = 0$ koşulları $a = b = 0$ verir. İki uzayın da boyutu 4'tür, bu yüzden @cor:injective-iff-surjective sonucunu kullanın.
2. $p = 1 + cx^2 + dx^3$ ve $1 + c + d = 0$, $2c + 3d = 0$ koşulları $p = 1 - 3x^2 + 2x^3$ verir.
3. $H^{-1}\mathbf{e}_i$ polinomlarının dördü $\mathcal{P}_3$'ün bir tabanıdır. Uç noktaları ve uç eğimleri verilen bir eğrinin her parçası bunların tek bir bileşimidir ve komşu parçalar bir köşe oluşmadan birleşir.
:::

::: hint exr:sylvester-rank
$A$'nın $C(B)$ üzerindeki dönüşümünün görüntüsü $C(AB)$, çekirdeği $N(A) \cap C(B)$'dir. Yani $\operatorname{rank}(AB) = \operatorname{rank} B - \dim(N(A) \cap C(B)) \ge \operatorname{rank} B - \dim N(A)$ ve $\dim N(A) = n - \operatorname{rank} A$. $AB = 0$ iken eşitlik için, $r$ tane 1'i ve sonra sıfırları olan $n \times n$ köşegen $A$ matrisini ve $r$ tane sıfırı ve sonra birleri olan $B$ matrisini alın.
:::

::: hint exr:rodrigues-rotation
1. Dönme $(\mathbf{k} \cdot \mathbf{v})\mathbf{k}$ vektörünü sabit tutar. $\mathbf{k}$'ye ortogonal düzlemde $\mathbf{k} \times \mathbf{v}_\perp$ vektörü, aynı uzunlukta ve $90^\circ$ döndürülmüş $\mathbf{v}_\perp$'dir, bu yüzden dönme $\mathbf{v}_\perp$'yi $(\cos t)\mathbf{v}_\perp + (\sin t)\,\mathbf{k} \times \mathbf{v}_\perp$ vektörüne gönderir. $\mathbf{k} \times \mathbf{v}_\perp = \mathbf{k} \times \mathbf{v}$ eşitliğini kullanın.
2. $(\mathbf{k} \cdot \mathbf{v})\mathbf{k} = \mathbf{k}\mathbf{k}^{\mathsf T}\mathbf{v}$ ve $\mathbf{k} \times \mathbf{v} = K\mathbf{v}$.
3. $\cos t = -\tfrac12$, $\sin t = \tfrac{\sqrt3}{2}$ ve bütün elemanları $\tfrac13$ olan $\mathbf{k}\mathbf{k}^{\mathsf T}$ matrisiyle sonuç $R = \begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix}$ olur.
4. @ex:rotation-about-point içinde olduğu gibi $\mathbf{c}$'yi orijine taşıyın, döndürün ve geri taşıyın. `examples/A1/graphics/transform.go` dosyasındaki `RotateAxis` fonksiyonu, orijinden geçen bir doğru etrafındaki dönmeyi kurar.
:::
