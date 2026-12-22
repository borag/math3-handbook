---
title: Çözümler
source: content/A2-advanced-linear-algebra/09-spectral/solutions.md
source_hash: "a1ee7e0f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:spec-schur
Tek özdeğer 0'dır ve birim özvektörü $(0, 1)$'dir. $Q = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ alın. O zaman $Q^*AQ = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ olur ve bu matris üst üçgendir.
:::

::: answer chk:spec-normal
Evet, normaldir: $A^*A = AA^* = 2I$. Öz-eşlenik değildir, çünkü köşegen dışındaki iki eleman $i$ ve $i$'dir ve bunlar birbirinin eşleniği değildir.
:::

::: answer chk:spec-complex
Özdeğerler $i$ ve $-i$'dir, birim özvektörleri $(1, i)/\sqrt2$ ve $(1, -i)/\sqrt2$'dir. Böylece $U = \frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ i & -i \end{pmatrix}$ ve $D = \operatorname{diag}(i, -i)$ olur.
:::

::: answer chk:spec-real-normal
Gerçek normal biçim $\begin{pmatrix} 2 & 0 & 0 \\ 0 & 1 & -1 \\ 0 & 1 & 1 \end{pmatrix}$ matrisidir. Matris üç türden hiçbiri değildir. Simetrik değildir, çünkü $1 \pm i$ gerçek değildir. Çarpık simetrik değildir, çünkü 2 sanal eksen üzerinde değildir. Ortogonal değildir, çünkü $|1 + i| = \sqrt2 \neq 1$.
:::

::: answer chk:spec-commuting
Evet, çünkü ikinci matris, birinci matrisle $I$'nın toplamıdır. $(1, 1)/\sqrt2$ ve $(1, -1)/\sqrt2$ vektörleri ortak özvektörlerdir; özdeğerler birincisi için 2 ve 3, ikincisi için 0 ve 1'dir.
:::

::: answer chk:spec-positive
Yalnızca ikinci ve üçüncü. Özdeğerler birincide $3$ ve $-1$, ikincide $1$ ve $3$, üçüncüde $0$ ve $2$, dördüncüde $0$ ve $-1$'dir.
:::

::: answer chk:spec-polar
$T^*T = \operatorname{diag}(4, 9)$, bu yüzden $P = \operatorname{diag}(2, 3)$ ve $U = TP^{-1} = \operatorname{diag}(-1, i)$ olur.
:::

## Alıştırmalar

::: solution exr:spec-normal-check
1. $A^{\mathsf T}A = AA^{\mathsf T} = 2I$, bu yüzden $A$ normaldir. Simetrik değildir ve sütunlarının uzunluğu $\sqrt2$ olduğu için ortogonal de değildir. $-45$ derecelik bir dönmenin $\sqrt2$ katıdır.
2. Üst üçgendir ve köşegen değildir, bu yüzden @lem:spec-triangular-normal gereğince normal değildir.
3. $A^* = -A$ ve $A^*A = -A^2 = I$. Dolayısıyla $A$ üniter ve normaldir ama öz-eşlenik değildir.
4. Köşegen gerçektir ve $1 + i$ ile $1 - i$ elemanları birbirinin eşleniğidir, bu yüzden $A$ öz-eşlenik ve normaldir. İlk sütununun uzunluğu $\sqrt6$'dır, bu yüzden üniter değildir.
:::

::: solution exr:spec-schur-2
Karakteristik polinom $\lambda^2 - 6\lambda + 9$'dur, bu yüzden tek özdeğer 3'tür ve özvektörü $(1, 1)$'dir. $Q = \frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$ alın. O zaman $Q^*AQ = \begin{pmatrix} 3 & -4 \\ 0 & 3 \end{pmatrix}$ olur. Kontrol: $\lVert A \rVert_F^2 = 1 + 4 + 4 + 25 = 34 = 9 + 9 + 16$. Üçgen çarpan köşegen değildir, bu yüzden $A$, @lem:spec-triangular-normal gereğince normal değildir. Ayrıca tek özdeğeri 3 olan normal matris $3I$'dır.
:::

::: solution exr:spec-diagonalize
Matris öz-eşleniktir; özdeğerleri 0 ve 2, birim özvektörleri $u_1 = (1, i)/\sqrt2$ ve $u_2 = (i, 1)/\sqrt2$'dir. Böylece $U = \frac{1}{\sqrt2}\begin{pmatrix} 1 & i \\ i & 1 \end{pmatrix}$ ve $D = \operatorname{diag}(0, 2)$ olur. İzdüşümler $P_1 = u_1u_1^* = \frac12\begin{pmatrix} 1 & -i \\ i & 1 \end{pmatrix}$ ve $P_2 = u_2u_2^* = \frac12\begin{pmatrix} 1 & i \\ -i & 1 \end{pmatrix}$'dir; $P_1 + P_2 = I$ ve $A = 0P_1 + 2P_2$ olur.
:::

::: solution exr:spec-sqrt-2
$P$'nin $(1, 1)$ üzerinde özdeğeri 16, $(1, -1)$ üzerinde özdeğeri 4'tür. Bu yüzden $\sqrt P$'nin aynı vektörler üzerinde özdeğerleri 4 ve 2'dir ve $\sqrt P = \begin{pmatrix} 3 & 1 \\ 1 & 3 \end{pmatrix}$ olur. Bir $R$ karekökü $P = R^2$ ile değişmelidir, bu yüzden $P$'nin her özuzayını kendisine taşır. İki özuzay da doğru olduğundan $R$'nin bunlar üzerindeki özdeğerleri $\pm4$ ve $\pm2$'dir. Bu, hepsi öz-eşlenik olan dört karekök verir: $\pm\begin{pmatrix} 3 & 1 \\ 1 & 3 \end{pmatrix}$ ve $\pm\begin{pmatrix} 1 & 3 \\ 3 & 1 \end{pmatrix}$.
:::

::: solution exr:spec-polar-2
$T^{\mathsf T}T = \operatorname{diag}(1, 4)$, bu yüzden $P = \operatorname{diag}(1, 2)$ ve $U = TP^{-1} = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ olur. $P$ çarpanı ikinci ekseni 2 katına uzatır, $U$ ise düzlemi saat yönünün tersine 90 derece döndürür. Tekil değerler 2 ve 1'dir.
:::

::: solution exr:spec-normal-parts
1. $T^* = A - iB$. O zaman $T^*T = A^2 + iAB - iBA + B^2$ ve $TT^* = A^2 - iAB + iBA + B^2$ olur. Fark $2i(AB - BA)$'dır.
2. Bu, madde 1'den çıkar.
3. $A$ ile $B$ değişmelidir, bu yüzden @thm:spec-commuting, $Au_k = a_ku_k$ ve $Bu_k = b_ku_k$ olan bir $u_1, \dots, u_n$ ortonormal tabanı verir. O zaman $Tu_k = (a_k + ib_k)u_k$ olur. Taban $T$'yi köşegenleştirir, bu yüzden bunlar $T$'nin bütün özdeğerleridir.
:::

::: solution exr:spec-circulant
1. $(Sf_k)_j = f_k(j + 1) = \omega^{(j + 1)k}/\sqrt N = \omega^kf_k(j)$. $j + 1$ indisi $N$ modülüne göre alınır ve $\omega^{Nk} = 1$ olduğu için buna izin vardır.
2. $Cf_k = \sum_j c_jS^jf_k = \sum_j c_j\omega^{jk}f_k$.
3. $\hat c_k = 1 + 2i^k$, bu yüzden özdeğerler $3$, $1 + 2i$, $-1$ ve $1 - 2i$'dir. $U^*CU$ matrisini oluşturan bir program $\operatorname{diag}(3, 1 + 2i, -1, 1 - 2i)$ verir; diğer elemanlar $10^{-15}$'in altındadır.
:::

::: solution exr:spec-positive-tests
1. $P + Q$ öz-eşleniktir ve $\langle v, (P + Q)v \rangle = \langle v, Pv \rangle + \langle v, Qv \rangle \ge 0$.
2. $\langle v, Pv \rangle = \langle \sqrt Pv, \sqrt Pv \rangle = \lVert \sqrt Pv \rVert^2$. Bu 0 ise $\sqrt Pv = 0$ olur, dolayısıyla $Pv = \sqrt P\sqrt Pv = 0$.
3. @thm:spec-commuting gereğince $Pu_k = p_ku_k$ ve $Qu_k = q_ku_k$ olan ortak bir $u_k$ ortonormal tabanı vardır; burada $p_k$ ve $q_k$ en az 0'dır. O zaman $PQ$ öz-eşleniktir ve özdeğerleri $p_kq_k \ge 0$'dır, bu yüzden @thm:spec-square-root gereğince pozitiftir.
4. Çarpım $\begin{pmatrix} 1 & 0 \\ 1 & 0 \end{pmatrix}$'dir ve simetrik değildir.
:::

::: solution exr:spec-rotation-axis
1. $Q$'nun bütün özdeğerleri birim çember üzerindedir, bu yüzden gerçek normal biçiminde $\pm1$ elemanları ve $r = 1$ olan dönme blokları bulunur. Her bloğun determinantı 1'dir. 3 tek sayı olduğu için en az bir $\pm1$ elemanı vardır. Tek blokla, bu eleman $\det Q = 1$'dir. Üç elemanla, çarpımları 1'dir, bu yüzden biri 1'dir. Demek ki 1 bir özdeğerdir. Özvektörü eksendir ve ortogonal düzlemde $Q$ bir dönme bloğu gibi davranır.
2. İz, $Q \mapsto O^{\mathsf T}QO$ altında değişmez, bu yüzden $\operatorname{tr} Q = 1 + 2\cos\theta$.
3. $\operatorname{tr} Q = 2$, bu yüzden $\cos\theta = \frac12$ ve $\theta = 60$ derecedir. $3Q$'nun her satırının toplamı 3'tür, bu yüzden $Q(1, 1, 1) = (1, 1, 1)$ olur ve eksen $(1, 1, 1)$ noktasından geçen doğrudur.
:::

::: solution exr:spec-skew
1. $T^*T = -T^2 = TT^*$. $\lVert v \rVert = 1$ olmak üzere $Tv = \lambda v$ ise $\overline{\lambda} = \langle Tv, v \rangle = \langle v, T^*v \rangle = -\lambda$. Demek ki $\lambda$ sanal eksen üzerindedir.
2. Madde 1 gereğince $T$'nin gerçek özdeğerleri 0'dır ve dönme bloklarında $a = 0$'dır. $n$ tek sayı olduğu için gerçek normal biçimde bloklar dışında köşegen üzerinde en az bir eleman vardır ve bu eleman 0'dır. Bu yüzden $\det T = 0$.
3. $I - T$'nin $1 - \lambda$ özdeğerleri 0 değildir, bu yüzden $I - T$ tersinirdir. $W = (I + T)(I - T)^{-1}$ olsun. Çarpanlar $T$'nin polinomlarıdır, bu yüzden değişmelidir. O zaman $W^* = (I + T)^{-1}(I - T)$ ve $W^*W = (I + T)^{-1}(I - T)(I + T)(I - T)^{-1} = I$ olur.
:::

::: solution exr:spec-newton-2
1. $T^{-1} = \begin{pmatrix} 0 & 1 \\ -\frac12 & 0 \end{pmatrix}$, bu yüzden $X_0^{-*} = \begin{pmatrix} 0 & -\frac12 \\ 1 & 0 \end{pmatrix}$ ve $X_1 = \begin{pmatrix} 0 & -\frac54 \\ 1 & 0 \end{pmatrix}$ olur. Aynı şekilde $X_2 = \begin{pmatrix} 0 & -\frac{41}{40} \\ 1 & 0 \end{pmatrix}$.
2. $\begin{pmatrix} 0 & -s \\ 1 & 0 \end{pmatrix}$ matrisinin tersi $\begin{pmatrix} 0 & 1 \\ -1/s & 0 \end{pmatrix}$'dir ve eşlenik devriği $\begin{pmatrix} 0 & -1/s \\ 1 & 0 \end{pmatrix}$'dir. Ortalama kuralı verir.
3. Altı adım. $s_k - 1$ değerleri $0.25$, $0.025$, $3.0 \cdot 10^{-4}$, $4.6 \cdot 10^{-8}$ ve $1.1 \cdot 10^{-15}$'tir; altıncı adım hiçbir şeyi değiştirmez. Sonuç, @exr:spec-polar-2 alıştırmasındaki gibi $U = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ ve $P = \operatorname{diag}(1, 2)$'dir.
:::

::: hint exr:spec-normal-poly
1. $p(T)^* = \overline{p}(T^*)$; burada $\overline{p}$ eşlenik katsayılara sahiptir. $T$ ile $T^*$ değişmeli olduğu için $p(T)$ ile $\overline{p}(T^*)$ de değişmelidir.
2. $\lambda_1, \dots, \lambda_m$ farklı özdeğerler olsun. Lagrange interpolasyonu, $q(\lambda_j) = \overline{\lambda_j}$ olan bir $q$ verir. O zaman $q(T) = \sum_j q(\lambda_j)P_j = \sum_j \overline{\lambda_j}P_j = T^*$ olur, çünkü her $P_j$ öz-eşleniktir.
3. $ST = TS$ ise $S$, $q(T) = T^*$ ile değişmelidir.
:::

::: hint exr:spec-schur-inequality
$A = QTQ^*$ yazın; burada $T$ üst üçgendir. Frobenius normu üniter matrislerle çarpmada değişmez, bu yüzden @eq:spec-schur-norm eşitsizliği verir. Eşitlik ancak ve ancak $T$ köşegen ise sağlanır. $T$ köşegense $A$ normaldir. $A$ normalse $T$ normal ve üçgendir, bu yüzden @lem:spec-triangular-normal gereğince köşegendir.
:::

::: hint exr:spec-polar-unique
1. $\sqrt{T^*T} = T$ ve $U = I$ ile $U = \operatorname{diag}(1, -1)$ ikisi de işe yarar.
2. @thm:spec-polar teoremini $T^*$'a uygulayın; $T^* = V\sqrt{TT^*}$ elde edilir. Sonra eşlenikleri alın.
3. $UP = PU$ ise $TT^* = UP^2U^* = P^2 = T^*T$. Tersine, $T$ normalse $P^2 = UP^2U^*$. $UPU^*$ operatörü pozitiftir ve karesi $UP^2U^*$'dir, bu yüzden @thm:spec-square-root içindeki teklik gereğince $UPU^* = P$.
:::

::: hint exr:spec-go-normal
1. $A = \operatorname{diag}(1, 2)$ ve $B = \operatorname{diag}(1, 0)$, bu yüzden $H = \operatorname{diag}(1 + c, 2)$. $c = 1$ olduğunda tekrarlanan bir özdeğeri vardır.
2. $c = 1$ ile $QHQ^*$ matrisi $2I$'dır. Jacobi yöntemi köşegen bir matris görür ve $U = I$ verir. O zaman $\langle u_k, T'u_k \rangle$ sayıları $T'$'nin özdeğerleri değil köşegen elemanlarıdır ve $U^*T'U$ köşegen değildir. Örneğin $Q = \frac{1}{\sqrt5}\begin{pmatrix} 1 & 2i \\ 2i & 1 \end{pmatrix}$ yanlış değerler olan $1.8 + 0.2i$ ve $1.2 + 0.8i$'yi verir.
3. Sabit bir $c$ için, $a_k + cb_k = a_l + cb_l$ olan iki özdeğer alın. Rastgele bir normal matriste özdeğerler bu denklemi 0 olasılıkla sağlar.
:::

::: hint exr:spec-numerical-range-normal
1. $Q^*TQ = \begin{pmatrix} \lambda_1 & c \\ 0 & \lambda_2 \end{pmatrix}$ biçimindeki bir Schur biçiminde Frobenius normu $T$'ninkiyle aynıdır.
2. Elips ancak ve ancak $c = 0$ ise doğru parçasıdır ve @lem:spec-triangular-normal gereğince ancak ve ancak $T$ normal ise $c = 0$ olur.
3. İki odak da 0'dır ve küçük eksen 2'dir, bu yüzden $W(T)$, merkezi 0 ve yarıçapı 1 olan kapalı disktir. Bu, Toeplitz'in yoludur [@toeplitz1918].
:::

::: hint exr:spec-newton-converges
1. $\frac12(s + 1/s) - 1 = (s^2 - 2s + 1)/(2s)$.
2. $T = W\Sigma V^*$ yazın. O zaman $X_k = W\Sigma_kV^*$ ve $X_k - U = W(\Sigma_k - I)V^*$ olur. Madde 1'i her tekil değere uygulayın ve $\lVert X_k^{-1} \rVert_2 = 1/\min s$ değerini kullanın.
3. Küçük bir $\sigma_n$, $1/(2\sigma_n)$ civarında bir ilk adım verir ve sonraki adımlar büyük tekil değerleri yalnızca yarıya indirir. Bu yaklaşık $\log_2(1/\sigma_n)$ adım sürer. $\mu_k$ ile, $\mu_k\sigma_1$ ve $\mu_k\sigma_n$ sayılarının çarpımı 1'dir, bu yüzden bir adım sonra aynı değere giderler. Higham, ölçeklenmiş yöntemin az sayıda adım gerektirdiğini gösterir [@higham1986].
:::
