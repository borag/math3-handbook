---
title: Simetrik matrisler
source: content/C3-numerical-linear-algebra/03-lu-cholesky/05-luc-symmetric.md
source_hash: "56061020"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Simetrik bir matrisin bağımsız elemanlarının sayısı genel bir matrisinkinin yarısı kadardır ve ayrışımının maliyeti de yarı yarıya olmalıdır. Pozitif tanımlı bir matris için bu, A1'deki $A = L L^{\mathsf T}$ Cholesky ayrışımıdır (@thm:cholesky, @alg:cholesky). Maliyeti yaklaşık $\frac{1}{3} n^{3}$ flop'tur, pivotlama gerektirmez ve C1, onun geriye doğru kararlı olduğunu büyüme çarpanı içermeyen bir sınırla ispatlamıştır (@thm:dls-cholesky-stable). Nedeni @thm:luc-schur-spd ile verilir: her Schur tümleyeni pozitif tanımlıdır, bu yüzden her pivot pozitiftir. Tanımlı olmayan bir simetrik matris için bunların hiçbiri geçerli değildir.

## LDLᵀ ayrışımı

Satır değişimleri, karşılık gelen sütun değişimleri olmadan yapılırsa simetriyi bozar. $i$ ve $j$ satırlarının $i$ ve $j$ sütunlarıyla birlikte değiştirildiği simetrik bir değişim simetriyi korur: her $P$ permütasyon matrisi için $P A P^{\mathsf T}$ simetriktir.

::: definition def:luc-ldlt (LDLᵀ ayrışımı)
Simetrik bir $A$ matrisinin **LDLᵀ ayrışımı** (LDLᵀ factorization), $P A P^{\mathsf T} = L D L^{\mathsf T}$ biçimindedir. Burada $P$ bir permütasyon matrisidir, $L$ birim alt üçgen matristir ve $D$ simetrik, blok köşegen bir matristir; blokların mertebesi 1 ya da 2'dir. $D$'nin $k$ ve $k + 1$ satırlarında mertebesi 2 olan bir bloğu varsa, $L$'nin $l_{k + 1, k}$ elemanı 0'dır.
:::

::: lean def:luc-ldlt
:::

Bütün blokların mertebesi 1 ve $P = I$ olduğunda bu, köşegen bir $D$ ile A1'deki $A = L D L^{\mathsf T}$ ayrışımıdır (@eq:ldlt).

::: proposition prop:luc-ldlt-exists (Pivotlamasız LDLᵀ) {lean="none: Mathlib has the LDL decomposition only for positive definite matrices, and the case of invertible leading blocks needs elimination without pivoting"}
$A$, $n$ mertebesinden simetrik bir matris olsun ve $k = 1, \dots, n - 1$ için $k$ mertebesinden baştaki blokları $A_k$ tersinir olsun. O zaman $L$ birim alt üçgen, $D$ köşegen olmak üzere $A = L D L^{\mathsf T}$ olur ve $\det A_0 = 1$ alınarak $d_k = \det A_k / \det A_{k - 1}$ bulunur.
:::

::: proof
@prop:luc-schur-det içindeki 1. madde gereğince $\det A_k$, yok etmenin ilk $k$ pivotunun çarpımıdır. Bu yüzden $d_1, \dots, d_{n - 1}$ pivotları sıfırdan farklıdır, yok etme değişim yapılmadan sonuna kadar çalışır ve @thm:lu ile $u_{kk} = d_k = \det A_k / \det A_{k - 1}$ olacak biçimde $A = L U$ elde edilir. $U = D M^{\mathsf T}$ yazın; burada $D$, $U$'nun köşegeni ve $M$ birim alt üçgen matristir. O zaman
$$ L^{-1} A L^{-\mathsf T} = D M^{\mathsf T} L^{-\mathsf T} . $$
Sol taraf simetriktir. $M^{\mathsf T} L^{-\mathsf T}$ birim üst üçgen olduğu için sağ taraf üst üçgendir. Böylece iki taraf da köşegendir ve sağ taraf $D$'ye eşittir. Bu nedenle $M^{\mathsf T} L^{-\mathsf T}$ matrisinin $k$. satırı, $d_k \ne 0$ iken, yani $k < n$ için $e_k^{\mathsf T}$'dir; $n$. satır ise matris birim üst üçgen olduğu için $e_n^{\mathsf T}$'dir. Dolayısıyla $M^{\mathsf T} L^{-\mathsf T} = I$, yani $M = L$ ve $A = L D L^{\mathsf T}$ olur.
:::

Ayrışımın maliyeti yaklaşık $\frac{1}{3} n^{3}$ flop'tur, çünkü her Schur tümleyeninin güncellenmesi yalnızca alt üçgenini gerektirir. Ancak @prop:luc-ldlt-exists içindeki varsayım bozulabilir ve simetrik değişimler bunu her zaman onaramaz. Şu matrise bakın:
$$ J = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} $$
Bu matris tersinir ve simetriktir. İki permütasyon da $P J P^{\mathsf T} = J$ verir. Köşegen bir $D$ ile $J = L D L^{\mathsf T}$ olması için $d_1 = j_{11} = 0$ ve sonra $l_{21} d_1 = j_{21} = 1$ gerekir. Bu mümkün değildir. Bu yüzden $J$'nin kendisi pivot olmalıdır, yani $D$'de mertebesi 2 olan bir blok. Her köşegen eleman, köşegen dışındaki elemanların yanında küçükse mertebesi 1 olan pivotlar küçüktür ve büyüme fazladır.

## Bunch ve Kaufman'ın pivotlaması

J. R. Bunch ve L. Kaufman, her adımda en çok iki sütunu tarayan, maliyeti yaklaşık kısmi pivotlamanınki kadar olan ve büyümeyi sınırlayan bir strateji buldu [@bunch1977]. Strateji şu sayıyı kullanır:
$$ \alpha = \frac{1 + \sqrt{17}}{8} \approx 0.6404 . $$ {#eq:luc-alpha}

::: definition def:luc-bunch-kaufman (Bunch-Kaufman pivotlama)
Simetrik bir matrisin LDLᵀ ayrışımının $k$. adımında, $\lambda$ etkin bloğun $k$. sütununda köşegenin altındaki elemanların en büyük mutlak değeri olsun. $r$, böyle bir elemanın satırı olsun. $\lambda = 0$ ise sütun zaten yok edilmiştir ve $a_{kk}$ mertebesi 1 olan bir pivottur. Aksi hâlde $\sigma$, $r$ sütununda köşegen dışındaki elemanların en büyük mutlak değeri olsun. **Bunch-Kaufman pivotlama** (Bunch-Kaufman pivoting) şunu seçer:

1. $\lvert a_{kk} \rvert \ge \alpha \lambda$ ise mertebesi 1 olan $a_{kk}$ pivotunu;
2. değilse, $\lvert a_{kk} \rvert \sigma \ge \alpha \lambda^{2}$ ise mertebesi 1 olan $a_{kk}$ pivotunu;
3. değilse, $\lvert a_{rr} \rvert \ge \alpha \sigma$ ise, $k$ ile $r$'nin simetrik değişiminden sonra mertebesi 1 olan $a_{rr}$ pivotunu;
4. değilse, $k + 1$ ile $r$'nin simetrik değişiminden sonra mertebesi 2 olan $\begin{pmatrix} a_{kk} & a_{rk} \\ a_{rk} & a_{rr} \end{pmatrix}$ pivotunu.
:::

::: lean def:luc-bunch-kaufman
:::

`BunchKaufman` fonksiyonu bu seçimi yapar, sonra bir ya da iki sütunu yok eder.

Altında $a_{ik}$ elemanları bulunan mertebesi 1 olan bir pivot, etkin bloğu onun Schur tümleyeniyle değiştirir: $a_{ij} \leftarrow a_{ij} - a_{ik} a_{kj} / a_{kk}$. Altında iki sütunluk $C$ bloğu bulunan mertebesi 2 olan bir $E$ pivotu, etkin bloğu $A_{22} - C E^{-1} C^{\mathsf T}$ ile değiştirir; bu da yine bir Schur tümleyenidir. $\rho_n$ büyüme çarpanı, bütün bu blokların en büyük elemanının $A$'nın en büyük elemanına oranıdır; C1'deki gibi.

::: theorem thm:luc-bunch-kaufman-growth (Bunch-Kaufman pivotlamasının büyümesi) {lean="none: the bound is about the whole run of the pivoting algorithm, and Mathlib has no symmetric elimination with pivoting"}
$A$ simetrik ve tersinir olsun. O zaman Bunch-Kaufman pivotlamanın seçtiği her pivot tersinirdir ve
$$ \rho_n \le \Bigl( 1 + \frac{1}{\alpha} \Bigr)^{n - 1} \approx 2.56^{\, n - 1} . $$ {#eq:luc-bk-growth}
:::

::: proof
$\mu$, bir adımdan önce etkin bloktaki en büyük mutlak değer olsun. $r$ sütunu $\lambda$ büyüklüğünde $a_{kr}$ elemanını içerdiği için $\lambda \le \sigma \le \mu$ olur. Mertebesi 1 olan bir pivotla yapılan adımın $\mu$'yu en çok $1 + 1/\alpha$ ile, mertebesi 2 olan bir pivotla yapılan adımın ise en çok $1 + 2/(1 - \alpha)$ ile çarptığını göstereceğiz.

Durum 1: $\lvert a_{ik} / a_{kk} \rvert \le \lambda / (\alpha \lambda) = 1/\alpha$, dolayısıyla $\lvert a_{ij} - (a_{ik} / a_{kk}) a_{kj} \rvert \le \mu + \mu/\alpha$. Durum 2: $\lvert a_{ik} a_{kj} / a_{kk} \rvert \le \lambda^{2} / \lvert a_{kk} \rvert \le \sigma/\alpha \le \mu/\alpha$. Durum 3: $r$ sütununun köşegen dışı elemanları en çok $\sigma$'dır ve pivot en az $\alpha \sigma$'dır, bu yüzden çarpanların büyüklüğü, durum 1'deki gibi, en çok $1/\alpha$'dır. Durum 1 ve 3'te pivot sıfırdan farklıdır, çünkü $\lambda > 0$. Durum 2'de pivot, kendi eşitsizliği sayesinde sıfırdan farklıdır. $\lambda = 0$ ise etkin bloğun $k$ sütunu köşegen dışında 0'dır ve etkin blok @prop:luc-schur-det içindeki 2. madde gereğince tersinirdir, bu yüzden $a_{kk} \ne 0$; adım başka hiçbir şeyi değiştirmez.

Durum 4: burada $\lvert a_{kk} \rvert < \alpha \lambda^{2}/\sigma$ ve $\lvert a_{rr} \rvert < \alpha \sigma$ olduğundan $\lvert a_{kk} a_{rr} \rvert < \alpha^{2} \lambda^{2}$ ve
$$ \lvert \det E \rvert = \lvert a_{kk} a_{rr} - a_{rk}^{2} \rvert \ge \lambda^{2} - \lvert a_{kk} a_{rr} \rvert > (1 - \alpha^{2}) \lambda^{2} > 0 . $$
Bu nedenle $E^{-1} = \frac{1}{\det E} \begin{pmatrix} a_{rr} & -a_{rk} \\ -a_{rk} & a_{kk} \end{pmatrix}$ matrisinin elemanlarının mutlak değeri, $\frac{1}{(1 - \alpha^{2}) \lambda^{2}} \begin{pmatrix} \alpha \sigma & \lambda \\ \lambda & \alpha \lambda^{2}/\sigma \end{pmatrix}$ matrisinin elemanlarınınkinden büyük değildir. $C$'nin bir satırında $k$ sütunundan gelen en çok $\lambda$ büyüklüğünde bir eleman ve $r$ sütunundan gelen en çok $\sigma$ büyüklüğünde bir eleman vardır. Böylece $C E^{-1} C^{\mathsf T}$ matrisinin her elemanı için şu sınır geçerlidir:
$$ \frac{\lambda^{2} \alpha \sigma + 2 \lambda \sigma \lambda + \sigma^{2} \alpha \lambda^{2}/\sigma}{(1 - \alpha^{2}) \lambda^{2}} = \frac{2 (1 + \alpha) \sigma}{1 - \alpha^{2}} = \frac{2 \sigma}{1 - \alpha} \le \frac{2 \mu}{1 - \alpha} . $$

@eq:luc-alpha içindeki $\alpha$ sayısı $4 \alpha^{2} - \alpha - 1 = 0$ denklemini sağlar ve bu denklem $(1 + 1/\alpha)^{2} = 1 + 2/(1 - \alpha)$ ile denktir (@exr:luc-alpha). Yani iki sütunu yok eden mertebe 2'lik bir adım, $\mu$'yu en çok $(1 + 1/\alpha)^{2}$ katına çıkarır; bu, mertebe 1'lik iki adımınkiyle aynıdır. Etkin bloğu değiştiren her adımdan sonra en az bir sütun kalır, bu yüzden güncellemeyle en çok $n - 1$ sütun yok edilir ve @eq:luc-bk-growth elde edilir.
:::

Sınır, kısmi pivotlamanın $2^{n - 1}$ sınırından büyüktür ve orada olduğu gibi, uygulamadaki matrisler ondan çok uzak kalır. `TestBunchKaufman` testi, $B$ standart normal olmak üzere rastgele $B + B^{\mathsf T}$ simetrik matrislerini ayrıştırır. $n = 5$, 20 ve 100 için mertebesi 2 olan 1, 4 ve 25 pivot, 2.18, 2.78 ve 11.4 büyüme çarpanları ve $\max \lvert P A P^{\mathsf T} - L D L^{\mathsf T} \rvert / \max \lvert a_{ij} \rvert$ için $4.6 \cdot 10^{-16}$, $1.1 \cdot 10^{-15}$ ve $3.5 \cdot 10^{-14}$ değerlerini bulur. N. Higham, bu pivotlamayla yapılan ayrışımın norm bazında geriye doğru kararlı olduğunu ispatlamıştır [@higham2002, Bölüm 11].

Bir zayıflık kalır. Sınır, Schur tümleyenlerinin elemanlarıyla ilgilidir, $L$'nin elemanlarıyla değil. Durum 2'de $a_{ik}/a_{kk}$ çarpanları $\sigma/(\alpha \lambda)$ kadar büyük olabilir ve bunun bir sınırı yoktur. C. Ashcraft, R. Grimes ve J. Lewis, $L$'nin büyük elemanlarının çözümü bozabileceğini gösterdi. Mertebesi 2 olan pivot için, $L$'nin elemanlarını $\max(1/\alpha, 1/(1 - \alpha))$ ile sınırlayan bir kale araması önerdiler [@ashcraft1998]. LAPACK her iki biçimi de sunar.

::: check chk:luc-symmetric
1. @def:luc-bunch-kaufman içindeki durumlardan hangisi $J$ için geçerlidir ve $L$ ile $D$ nedir?
2. @eq:luc-alpha içindeki $\alpha$'yı dört basamakla, $1 + 1/\alpha$'yı üç basamakla hesaplayın.
3. Simetrik bir değişim bir matrisin simetrisini neden korur?
:::
