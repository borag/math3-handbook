---
title: R^d içinde Gauss vektörleri ve merkezî limit teoremi
source: content/P3-probability-theory/07-lindeberg-feller/05-lind-multivariate.md
source_hash: "4d68d143"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rastgele vektörler için merkezî limit teoremi, $\mathbb{R}^d$ üzerinde bir normal dağılıma ihtiyaç duyar. Yoğunluklar bunun için doğru araç değildir, çünkü limit bir alt uzayda yoğunlaşmış olabilir. Doğru araç karakteristik fonksiyonlardır ve bütün teoriyi kısaltırlar.

## Gauss vektörleri

::: example ex:lind-correlated-pair (Korelasyonlu bir çift)
$Z_1, Z_2$ bağımsız ve standart normal olsun ve $X = (Z_1, \ 0.8 Z_1 + 0.6 Z_2)$ olsun. $0.8^2 + 0.6^2 = 1$ olduğundan her koordinat standart normaldir ve $\operatorname{Cov}(X_1, X_2) = 0.8$ olur. $t = (t_1, t_2)$ için bağımsızlık ve @prop:chf-table şunu verir:
$$ \varphi_X(t) = \mathbb{E} e^{i (t_1 + 0.8 t_2) Z_1 + i \, 0.6 t_2 Z_2} = e^{-(t_1 + 0.8 t_2)^2/2 - 0.36 t_2^2/2} = e^{-(t_1^2 + 1.6 t_1 t_2 + t_2^2)/2} . $$
Üs, $\Sigma = \begin{pmatrix} 1 & 0.8 \\ 0.8 & 1 \end{pmatrix}$ kovaryanslar matrisi ile $-\frac12 \langle t, \Sigma t \rangle$ biçimindedir. Bu vektör, $\rho = 0.8$ ile @def:bivariate-normal tanımındaki iki değişkenli normal dağılıma sahiptir. Her $\langle a, X \rangle$ izdüşümü normaldir: $a = (1, 1)$ için bu $1.8 Z_1 + 0.6 Z_2$ olur ve varyansı $3.6 = \langle a, \Sigma a \rangle$ değerindedir. @fig:lind-gaussian-vector içindeki resim, çiftten ve bir izdüşümden alınan bir örneklemi gösterir.
:::

::: figure fig:lind-gaussian-vector {fig=p3-lind-gaussian-vector width=1.0 panels=2}
(a) @ex:lind-correlated-pair örneğindeki çiftin $2000$ değerinden $1000$ tanesi; dağılımın $\%50$'sini ve $\%95$'ini içeren $\langle x, \Sigma^{-1} x \rangle = c$ elipsleri ve $a = (1, 1)/\sqrt{2}$ yönü. (b) $2000$ tane $\langle a, X \rangle$ izdüşümünün histogramı ve varyansı $\langle a, \Sigma a \rangle = 1.8$ olan normal yoğunluk.
:::

::: definition def:lind-gaussian-vector (Gauss vektörü)
$\mu \in \mathbb{R}^d$ olsun ve $\Sigma$, simetrik pozitif yarı tanımlı bir $d \times d$ matris olsun (@def:positive-semidefinite). $\mathbb{R}^d$ içindeki bir rastgele vektör $X$ için aşağıdaki eşitlik geçerliyse $X$'e ortalaması $\mu$ ve kovaryansı $\Sigma$ olan bir **Gauss vektörü** (Gaussian vector) denir:
$$ \varphi_X(t) = \mathbb{E} e^{i \langle t, X \rangle} = \exp\Big( i \langle t, \mu \rangle - \frac12 \langle t, \Sigma t \rangle \Big) \qquad \text{şu değerlerin her biri için: } t \in \mathbb{R}^d . $$ {#eq:lind-gaussian-chf}
Bunu $X \sim N(\mu, \Sigma)$ diye yazarız. @prop:chf-vector-uniqueness gereğince dağılım, $\mu$ ve $\Sigma$ ile belirlidir.
:::

$\Sigma$ matrisi tekil olabilir. $d = 1$ ve $\Sigma = 0$ için dağılım $\mu$ noktasındaki nokta kütlesidir. $(Z, Z)$ vektörü için matris $\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$ olur ve dağılım köşegen üzerinde yoğunlaşır. Böyle dağılımların $\mathbb{R}^d$ üzerinde yoğunluğu yoktur.

::: proposition prop:lind-gaussian-linear (Gauss vektörlerinin özellikleri)
1. Her $\mu$ ve her simetrik pozitif yarı tanımlı $\Sigma$ için bir Gauss vektörü $N(\mu, \Sigma)$ vardır: $\Sigma = A A^{\mathsf T}$ ise ve $Z$'nin koordinatları bağımsız ve standart normal ise $\mu + AZ \sim N(\mu, \Sigma)$ olur.
2. $\mathbb{R}^d$ içinde $X \sim N(\mu, \Sigma)$ ise, $B$ bir $m \times d$ matris ve $c \in \mathbb{R}^m$ ise $BX + c \sim N(B \mu + c, B \Sigma B^{\mathsf T})$ olur.
3. Bir rastgele vektör $X$, ancak ve ancak her $a \in \mathbb{R}^d$ için $\langle a, X \rangle$ normal ya da sabit ise Gauss vektörüdür.
4. $X \sim N(\mu, \Sigma)$ ise $\mathbb{E} X = \mu$ ve $\operatorname{Cov}(X_i, X_j) = \Sigma_{ij}$ olur.
:::

::: proof
1. @thm:spectral-real gereğince $\Sigma = Q \Lambda Q^{\mathsf T}$ olur; burada $Q$ ortogonal ve $\Lambda$ köşegendir. $\Lambda$'nın elemanları, $Q$'nun $q$ sütunları için $\langle q, \Sigma q \rangle \ge 0$ değerleridir. Bu yüzden $A = Q \Lambda^{1/2}$ gerçektir ve $A A^{\mathsf T} = \Sigma$ olur. @prop:chf-vector-uniqueness ve @prop:chf-table gereğince $\varphi_Z(s) = \prod_j e^{-s_j^2/2} = e^{-\lvert s \rvert^2/2}$ olur. Buradan
$$ \varphi_{\mu + AZ}(t) = e^{i \langle t, \mu \rangle} \, \mathbb{E} e^{i \langle A^{\mathsf T} t, Z \rangle} = e^{i \langle t, \mu \rangle - \lvert A^{\mathsf T} t \rvert^2 / 2} , $$
elde edilir ve $\lvert A^{\mathsf T} t \rvert^2 = \langle t, A A^{\mathsf T} t \rangle = \langle t, \Sigma t \rangle$ olur.

2. $s \in \mathbb{R}^m$ için $\langle s, BX + c \rangle = \langle B^{\mathsf T} s, X \rangle + \langle s, c \rangle$ olur. Böylece $\varphi_{BX + c}(s) = e^{i \langle s, c \rangle} \varphi_X(B^{\mathsf T} s)$ elde edilir; bu, $B\mu + c$ ve $B \Sigma B^{\mathsf T}$ ile @eq:lind-gaussian-chf eşitliğidir. Bu matris simetrik ve pozitif yarı tanımlıdır, çünkü $\langle s, B \Sigma B^{\mathsf T} s \rangle = \langle B^{\mathsf T} s, \Sigma B^{\mathsf T} s \rangle \ge 0$.

3. $X \sim N(\mu, \Sigma)$ ise, $1 \times d$ boyutlu $a^{\mathsf T}$ matrisiyle 2. madde $\langle a, X \rangle \sim N(\langle a, \mu \rangle, \langle a, \Sigma a \rangle)$ verir; bu, $\langle a, \Sigma a \rangle = 0$ olduğunda sabittir. Tersine, her $\langle a, X \rangle$ normal ya da sabit olsun. $a$'yı birim vektörler arasından alırsak her koordinatın varyansı sonludur. Dolayısıyla $\mu = \mathbb{E} X$ ve kovaryanslar matrisi $\Sigma$ vardır ve $\Sigma$ pozitif yarı tanımlıdır. $\langle a, X \rangle$ değişkeninin ortalaması $\langle a, \mu \rangle$, varyansı $\langle a, \Sigma a \rangle$ olduğundan $\varphi_X(a) = \varphi_{\langle a, X \rangle}(1) = e^{i \langle a, \mu \rangle - \langle a, \Sigma a \rangle / 2}$ olur.

4. Madde 3 gereğince her $a$ için $\langle a, X \rangle \sim N(\langle a, \mu \rangle, \langle a, \Sigma a \rangle)$ olur. $a = e_i$ birim vektörleri $\mathbb{E} X_i = \mu_i$ ve $\operatorname{Var} X_i = \Sigma_{ii}$ verir. $a = e_i + e_j$ vektörleri $\operatorname{Var}(X_i + X_j) = \Sigma_{ii} + 2 \Sigma_{ij} + \Sigma_{jj}$ verir ve böylece $\operatorname{Cov}(X_i, X_j) = \Sigma_{ij}$ olur.
:::

::: proposition prop:lind-uncorrelated-independent (Korelasyonsuz Gauss koordinatları bağımsızdır)
$X \sim N(\mu, \Sigma)$ olsun. $\Sigma$ köşegen ise $X_1, \ldots, X_d$ koordinatları bağımsızdır. Daha genel olarak, koordinatlar iki gruba ayrılırsa ve birinci gruptaki $i$ ile ikinci gruptaki $j$ için $\Sigma_{ij} = 0$ ise, iki grup bağımsızdır.
:::

::: proof
Köşegen bir $\Sigma$ için @eq:lind-gaussian-chf içindeki üs $\sum_j (i t_j \mu_j - \Sigma_{jj} t_j^2 / 2)$ olur. Böylece $\varphi_X(t) = \prod_j \varphi_{X_j}(t_j)$ elde edilir; @prop:lind-gaussian-linear önermesinin 3. maddesi gereğince $X_j \sim N(\mu_j, \Sigma_{jj})$ olur. @prop:chf-vector-uniqueness önermesinin 2. maddesi gereğince koordinatlar bağımsızdır. İki grup için $\varphi_X$, aynı biçimde, birinci $t_j$ grubunun bir fonksiyonu ile ikinci grubun bir fonksiyonunun çarpımına ayrışır. @prop:chf-vector-uniqueness ispatı iki alt vektöre aynı biçimde uygulanır.
:::

$X$'in Gauss vektörü olması koşulu, koordinatların normal olması koşuluna zayıflatılamaz. @pit:jd-normal-marginals, kovaryansı $0$ olan ama bağımlı olan iki standart normal değişken verir. Bu çift bir Gauss vektörü değildir, çünkü $X + Y$'nin $0$'da bir atomu vardır.

## R^d içinde merkezî limit teoremi

::: theorem thm:lind-multivariate (R^d içinde merkezî limit teoremi)
$X_1, X_2, \ldots$, $\mathbb{R}^d$ içinde aynı dağılıma sahip, bağımsız rastgele vektörler olsun; ortalamaları $\mu$ olsun, ikinci momentleri sonlu olsun ve kovaryanslar matrisi $\Sigma$ olsun. O zaman
$$ \frac{X_1 + \cdots + X_n - n \mu}{\sqrt{n}} \Rightarrow N(0, \Sigma) . $$
:::

::: proof
$T_n$ soldaki vektör olsun ve $W \sim N(0, \Sigma)$ olsun. $a \in \mathbb{R}^d$ sabit olsun. $\langle a, X_k \rangle$ değişkenleri bağımsızdır, aynı dağılıma sahiptir, ortalamaları $\langle a, \mu \rangle$ ve varyansları $v = \langle a, \Sigma a \rangle$ değerindedir. $v > 0$ ise @thm:chf-clt, $\langle a, T_n \rangle \Rightarrow N(0, v)$ verir. $v = 0$ ise hemen hemen kesin olarak $\langle a, X_k \rangle = \langle a, \mu \rangle$ olur ve $\langle a, T_n \rangle = 0$ olur. Her iki durumda da @prop:lind-gaussian-linear önermesinin 3. maddesi gereğince $\langle a, T_n \rangle \Rightarrow \langle a, W \rangle$ olur. @thm:chf-cramer-wold gereğince $T_n \Rightarrow W$ elde edilir.
:::

Lindeberg koşulu da aynı biçimde genişler. Vektörlerden oluşan bir üçgensel dizinin izdüşümleri her yönde bu koşulu sağlıyorsa ve satır toplamlarının kovaryansları $\Sigma$'ya yakınsıyorsa, satır toplamları $N(0, \Sigma)$'ya yakınsar. @exr:lind-vector-lindeberg alıştırması bunun ispatını istiyor.

## Pearson ki-kare istatistiği

Hilesiz bir zarı $n = 600$ kez atın ve $O_1, \ldots, O_6$ yüzlerin gelme sayıları olsun. @def:sim-chi-squared içindeki Pearson istatistiği $X^2 = \sum_i (O_i - 100)^2 / 100$ olur. Tohum $2$ ile Go programı deneyi $20\,000$ kez tekrarlar. $X^2$'nin ortalaması $5.0134$ çıkar ve $X^2 > 11.0705$ olayı çalıştırmaların $0.0505$ oranında gerçekleşir. $\chi^2(5)$ ki-kare dağılımı için ortalama $5$ ve olasılık $0.05$'tir. @fig:lind-multinomial içindeki resim dağılımın tamamını gösterir. P1 bu limiti ispatsız ifade etmişti. İspat şudur.

::: figure fig:lind-multinomial {fig=p3-lind-multinomial width=0.8}
Hilesiz bir zarın $600$ atışından oluşan $20\,000$ deney için Pearson istatistiğinin histogramı ve $\chi^2(5)$ yoğunluğu. Taralı $X^2 > 11.07$ kuyruğunun $\chi^2(5)$ altındaki olasılığı $0.05$'tir.
:::

::: proposition prop:lind-pearson (Pearson istatistiğinin limit dağılımı)
$\sum_i p_i = 1$ olacak biçimde $p_1, \ldots, p_k > 0$ olsun. $J_1, J_2, \ldots$ bağımsız olsun ve $\mathbb{P}(J = i) = p_i$ olsun; $O_i$, $J_m = i$ koşulunu sağlayan $m \le n$ indislerinin sayısı olsun ve $X_n^2 = \sum_i (O_i - n p_i)^2 / (n p_i)$ olsun. O zaman $X_n^2 \Rightarrow \chi^2(k - 1)$ olur.
:::

::: proof
$q = (\sqrt{p_1}, \ldots, \sqrt{p_k})$ olsun; bu bir birim vektördür. Tek bir $J$ denemesi için $V$, koordinatları $V_i = (\mathbf{1}\{J = i\} - p_i)/\sqrt{p_i}$ olan vektör olsun. O zaman $\mathbb{E} V = 0$ olur ve kovaryanslar şunlardır:
$$ \operatorname{Cov}(V_i, V_j) = \frac{p_i \mathbf{1}\{i = j\} - p_i p_j}{\sqrt{p_i p_j}} = \mathbf{1}\{i = j\} - q_i q_j , $$
dolayısıyla kovaryanslar matrisi $P = I - q q^{\mathsf T}$ olur. Koordinatları $(O_i - n p_i)/\sqrt{n p_i}$ olan $Y_n$ vektörü, $n$ denemenin toplamı olan $(V^{(1)} + \cdots + V^{(n)})/\sqrt{n}$ vektörüdür. @thm:lind-multivariate gereğince $Y_n \Rightarrow W \sim N(0, P)$ olur. $y \mapsto \lvert y \rvert^2$ dönüşümü süreklidir, bu yüzden @thm:wconv-mapping gereğince $X_n^2 = \lvert Y_n \rvert^2 \Rightarrow \lvert W \rvert^2$ olur.

Geriye $\lvert W \rvert^2$'nin dağılımını bulmak kalır. $P$ matrisi, $q^\perp$ hiperdüzlemi üzerine ortogonal izdüşümdür (@def:orthogonal-projection). Simetriktir ve $P^2 = P$ sağlar. $Z$, $\mathbb{R}^k$ içinde standart normal olsun. @prop:lind-gaussian-linear önermesinin 2. maddesi gereğince $PZ \sim N(0, P P^{\mathsf T}) = N(0, P)$ olur; yani $\lvert W \rvert^2$, $\lvert PZ \rvert^2$ ile aynı dağılıma sahiptir. $u_k = q$ vektörünü $\mathbb{R}^k$'nın bir ortonormal tabanı olan $u_1, \ldots, u_k$'ya tamamlayın ve $U$, satırları $u_i$ olan ortogonal matris olsun. O zaman $UZ \sim N(0, U U^{\mathsf T}) = N(0, I)$ olur, dolayısıyla @prop:lind-uncorrelated-independent gereğince $\langle u_i, Z \rangle$ sayıları bağımsız ve standart normaldir. $PZ = \sum_{i < k} \langle u_i, Z \rangle u_i$ olduğundan şu elde edilir:
$$ \lvert PZ \rvert^2 = \sum_{i=1}^{k-1} \langle u_i, Z \rangle^2 \sim \chi^2(k - 1) , $$
burada @def:cl-chi-squared tanımından sonra verilen olgu kullanıldı. @exr:lind-chi-squared aynı sonucu moment üreten fonksiyonlarla yeniden ispatlar.
:::

İspat, $k - 1$ değerinin nereden geldiğini gösterir. Sayımlar $\sum_i O_i = n$ eşitliğini sağlar, dolayısıyla $\langle q, Y_n \rangle = \sum_i (O_i - n p_i)/\sqrt{n} = 0$ olur ve $Y_n$, $k - 1$ boyutlu $q^\perp$ hiperdüzleminde bulunur. Limit dağılımın $\mathbb{R}^k$ üzerinde yoğunluğu yoktur; karakteristik fonksiyonlarla verilen tanımın doğru tanım olmasının nedeni de budur.

::: check chk:lind-multivariate
1. $X \sim N(0, \Sigma)$ olsun ve $\Sigma$, @ex:lind-correlated-pair örneğindeki matris olsun. $X_1 - X_2$'nin dağılımını bulun ve $X_1$ ile $X_2 - cX_1$ bağımsız olacak biçimde bir $c$ sayısı bulun.
2. Zar için $p_i = \frac16$ olur. @prop:lind-pearson ispatındaki $P$ matrisini yazın ve $P q = 0$ olduğunu kontrol edin.
3. Koordinatları bağımsız normal değişkenler olan her vektör bir Gauss vektörü müdür?
:::
