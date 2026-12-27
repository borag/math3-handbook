---
title: Ardışık minimumlarla Siegel lemması
source: content/T8-diophantine-approximation/07-siegels-lemma/02-dsie-siegel.md
source_hash: "647c3499"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@lem:dgsc-siegel içindeki $(NA)^{M/(N-M)}$ sınırı yalnızca katsayıların büyüklüğünü kullanır. @ex:dgsc-two-equations içindeki sistem için bu sınır $7.348$'dir, ama büyüklüğü $1$ olan bir çözüm vardır. Tam sayı çözümler bir kafes oluşturur ve Bölüm 1 bu kafesin kısa vektörlerinin ne kadar uzun olduğunu söyler.

Bu kısımda $1 \leq M < N$ olsun ve $A$, rankı $M$ olan bir $M \times N$ tam sayı matrisi olsun. $V = \{x \in \mathbb{R}^N : Ax = 0\}$, boyutu $N - M$ olan bir uzay olsun ve $\Lambda = V \cap \mathbb{Z}^N$ olsun. $\lvert x\rvert_2 = (x_1^2 + \dots + x_N^2)^{1/2}$ uzunluğunu kullanırız ve bir $V \to \mathbb{R}^{N-M}$ izometrisi kafesleri $V$'ye taşır. Bir $N \times r$ matrisi $B$'nin sütunları, boyutu $r$ olan bir uzaydaki bir kafesin tabanıysa, bu kafesin eş hacmi $\sqrt{\det(B^{\mathsf T}B)}$ olur.

## Eş hacim

$A$'nın *minörleri*, $M$ sütununun $M \times M$ determinantlarıdır. Bunların en az biri sıfırdan farklıdır.

::: proposition prop:dsie-kernel-lattice (Çözümler kafesi) {lean="none: the pinned Mathlib has the covolume of a lattice that spans the space, and no Cauchy-Binet formula"}
$D$, $A$'nın minörlerinin en büyük ortak böleni olsun. O zaman $\Lambda$, $V$'de bir kafestir ve
$$ \operatorname{covol}(\Lambda) = \frac{\sqrt{\det(AA^{\mathsf T})}}D . $$ {#eq:dsie-covolume}
$\det(AA^{\mathsf T})$ sayısı minörlerin karelerinin toplamıdır.
:::

::: proof
Son cümle, $A$ ve $A^{\mathsf T}$ için Cauchy-Binet formülüdür (A2, @cor:wedge-cauchy-binet).

@thm:fab-smith (A3) gereğince, determinantları $\pm1$ olan öyle $P$ ve $Q$ tam sayı matrisleri vardır ki $PAQ = (\Delta \mid 0)$ olur; burada $\Delta$, elemanları $d_1, \dots, d_M > 0$ olan bir köşegen $M \times M$ matrisidir. @prop:fab-smith-minors gereğince $d_1 \cdots d_M = D$ olur. $Q_2$, $Q$'nun son $N - M$ sütununun matrisi olsun ve $A'$, $Q^{-1}$'in ilk $M$ satırının matrisi olsun.

*$\Lambda$'nın bir tabanı.* $x \in \mathbb{Z}^N$ için $z = Q^{-1}x \in \mathbb{Z}^N$ koyalım. O zaman $PAx = (\Delta \mid 0)z$ olur. Demek ki ancak ve ancak $z_1 = \dots = z_M = 0$ ise $Ax = 0$ olur ve bu, $x$'in $Q_2$'nin sütunlarının bir tam sayı kombinasyonu olduğu anlamına gelir. Dolayısıyla bu sütunlar $\Lambda$'nın bir tabanıdır. Bunlar $N - M$ bağımsız vektördür, bu yüzden $\Lambda$, $V$'de bir kafestir.

*İki determinant.* $A = P^{-1}(\Delta \mid 0)Q^{-1} = P^{-1}\Delta A'$ olur. Buradan şunu elde ederiz:
$$ \det(AA^{\mathsf T}) = \det(\Delta)^2\det(A'A'^{\mathsf T}) = D^2\det(A'A'^{\mathsf T}) . $$ {#eq:dsie-divide}
Geriye $\det(A'A'^{\mathsf T}) = \det(Q_2^{\mathsf T}Q_2)$ olduğunu göstermek kalır, çünkü sağ taraf $\operatorname{covol}(\Lambda)^2$'dir. $T = (A'^{\mathsf T} \mid Q_2)$, bir $N \times N$ matrisi olsun ve $A''$, $Q^{-1}$'in son $N - M$ satırının matrisi olsun. $Q^{-1}Q = I$ eşitliğinden $A'Q_2 = 0$ ve $A''Q_2 = I$ olduğunu okuruz. Dolayısıyla
$$ Q^{-1}T = \begin{pmatrix} A'A'^{\mathsf T} & 0 \\ A''A'^{\mathsf T} & I \end{pmatrix}, \qquad T^{\mathsf T}T = \begin{pmatrix} A'A'^{\mathsf T} & 0 \\ 0 & Q_2^{\mathsf T}Q_2 \end{pmatrix} . $$
Birinci matris $\det(T) = \pm\det(A'A'^{\mathsf T})$ verir. İkincisi $\det(T)^2 = \det(A'A'^{\mathsf T})\det(Q_2^{\mathsf T}Q_2)$ verir. @eq:dsie-divide gereğince $\det(A'A'^{\mathsf T}) \neq 0$ olduğundan iki determinant eşittir.
:::

$D$ neden ortaya çıkar? $x + 2y + 3z = 0$ ve $2x + 4y + 6z = 0$ denklemlerinin çözümleri aynıdır. İkinci satırın uzunluğu $\sqrt{56}$'dır ve $D = 2$'dir; oran her ikisi için $\sqrt{14}$ olur. @fig:dsie-kernel içinde bu kafesin hücresinin alanı $\sqrt{14} = 3.741\ldots$

::: figure fig:dsie-kernel {fig=t8-dsie-kernel width=0.8}
$x + 2y + 3z = 0$ denkleminin tam sayı çözümleri, kendi düzlemlerinde, bozulma olmadan çizilmiş hâlde. $(1, 1, -1)$ ve $(2, -1, 0)$ vektörleri bir tabandır. Boyalı hücrenin alanı $\sqrt{3 \cdot 5 - 1} = \sqrt{14}$'tür.
:::

## Birçok kısa çözüm

$V_r$, $\mathbb{R}^r$'nin birim yuvarının hacmi olsun ve şunu tanımlayalım:
$$ c(N) = \max_{1 \leq r < N}\frac{2^r}{V_r} . $$ {#eq:dsie-cn}
Örneğin $c(3) = \frac4\pi$ ve $c(4) = \frac6\pi$ olur.

::: theorem thm:dsie-siegel (Bütün çözümler için Siegel lemması) {lean="none: Mathlib has only the bound for one solution, Int.Matrix.exists_ne_zero_int_vec_norm_le"}
$A$, rankı $M < N$ olan bir $M \times N$ tam sayı matrisi olsun ve $D$, minörlerinin en büyük ortak böleni olsun. $Ax = 0$ sisteminin $N - M$ tane doğrusal bağımsız $x_1, \dots, x_{N-M} \in \mathbb{Z}^N$ çözümü vardır ve bunlar şunu sağlar:
$$ \prod_{i=1}^{N-M}\lvert x_i\rvert_2 \leq c(N)\,\frac{\sqrt{\det(AA^{\mathsf T})}}D . $$ {#eq:dsie-siegel}
$\lvert x\rvert_\infty \leq \lvert x\rvert_2$ olduğundan aynı sınır $\lvert x_i\rvert_\infty$ sayılarının çarpımı için de geçerlidir.
:::

::: proof
$r = N - M$ olsun ve $V$'yi bir izometriyle $\mathbb{R}^r$ ile özdeşleştirelim. $K$ birim yuvar olsun. Hacmi $V_r$'dir. @prop:dgeo-minima-attained gereğince $\lvert x_i\rvert_2 = \lambda_i$ olan bağımsız $x_1, \dots, x_r \in \Lambda$ vardır; burada $\lambda_i$ sayıları $K$'nin ardışık minimumlarıdır. Bir yuvar bir elipsoittir, bu yüzden @thm:dgeo-second-theorem teoreminin 2. maddesi $\lambda_1 \cdots \lambda_rV_r \leq 2^r\operatorname{covol}(\Lambda)$ verir. Şimdi @eq:dsie-covolume eşitliğini ve $2^r/V_r \leq c(N)$ eşitsizliğini kullanalım.
:::

$c(N)$ sabiti yalnızca $N$'ye bağlıdır. En küçük $x_i$ en çok hepsinin geometrik ortalaması kadardır, bu yüzden şunu sağlayan bir $x \neq 0$ çözümü vardır:
$$ \lvert x\rvert_\infty \leq \Bigl(c(N)\sqrt{\det(AA^{\mathsf T})}/D\Bigr)^{1/(N-M)} . $$ {#eq:dsie-one-solution}
Bütün katsayılar en çok $a$ ise $\sqrt{\det(AA^{\mathsf T})} \leq (\sqrt N\,a)^M$ olur; bu, satırların uzunluklarının çarpımıdır. Dolayısıyla büyük $a$ için sınırda $a$'nın kuvveti basit lemmadakiyle aynıdır. Kazanç, öbür çözümlerde ve eş hacmi küçük olan sistemlerdedir.

::: pitfall pit:dsie-not-a-basis (Bağımsız çözümlerin bir taban olması gerekmez)
$x_i$ vektörleri $V$'yi gerer, ama $\Lambda$'yı üretmeleri gerekmez. @ex:dgeo-not-a-basis içinde hiçbir taban minimumlara ulaşmaz. Bir taban için daha büyük bir sabit gerekir.
:::

::: example ex:dsie-kernel-six (Kısım 5.3'teki sistem)
$A$'nın satırları $(3, -7, 2, 9, -4, 1)$ ve $(5, 1, -8, 2, 6, -3)$ olsun. O zaman
$$ AA^{\mathsf T} = \begin{pmatrix} 160 & -17 \\ -17 & 139 \end{pmatrix}, \qquad \det(AA^{\mathsf T}) = 21951 . $$
$15$ minörden ikisi, $1, 2$ sütunlarından gelen $38$ ve $1, 4$ sütunlarından gelen $-39$'dur. Dolayısıyla $D = 1$'dir ve eş hacim $\sqrt{21951} = 148.158\ldots$ olur. Şu dört çözüm bağımsızdır:
$$ \begin{aligned} b_1 &= (1, 1, 0, 0, -1, 0) , & b_2 &= (1, 0, 1, 0, 2, 3) , \\ b_3 &= (2, -2, 2, -2, 1, -2) , & b_4 &= (0, 2, 3, 2, 2, -2) . \end{aligned} $$
Bunların skaler çarpımlarının matrisinin determinantı $21951$'dir. Dolayısıyla $b_1, \dots, b_4$, $\Lambda$'nın bir tabanıdır. Uzunlukları olan $\sqrt3$, $\sqrt{15}$, $\sqrt{21}$ ve $5$ dört minimumdur. Çarpımları $153.704\ldots$ olur ve @thm:dsie-siegel, $\frac{32}{\pi^2}\sqrt{21951} = 480.371\ldots$ değerine izin verir. Supremum normunda çarpım $1 \cdot 3 \cdot 2 \cdot 3 = 18$'dir.
:::

`examples/T8/auxiliary` içindeki `Kernel` fonksiyonu böyle tabanları Öklid algoritmasıyla, denklemleri birbiri ardına ele alarak bulur.

## Keskin biçim

Supremum normu için $c(N)$ sabitinin yerine $1$ konabilir.

::: theorem thm:dsie-bombieri-vaaler (Bombieri ve Vaaler) {lean="none: the pinned Mathlib has no volumes of slices of a cube and no successive minima"}
$A$, rankı $M < N$ olan bir $M \times N$ tam sayı matrisi olsun ve $D$, minörlerinin en büyük ortak böleni olsun. $Ax = 0$ sisteminin $N - M$ tane doğrusal bağımsız $x_i \in \mathbb{Z}^N$ çözümü vardır ve bunlar şunu sağlar:
$$ \prod_{i=1}^{N-M}\lvert x_i\rvert_\infty \leq \frac{\sqrt{\det(AA^{\mathsf T})}}D . $$ {#eq:dsie-bombieri-vaaler}
:::

Bu, $\mathbb{Q}$ üzerinde **Bombieri-Vaaler teoremi**dir (Bombieri-Vaaler theorem) [@bombierivaaler1983]. Onu ispatsız ifade ediyoruz ve sonraki hiçbir ispat onu kullanmaz. İspat, yuvarın yerine küpü alır: $\lvert x\rvert_\infty \leq 1$ küpünün $V$ ile kesitinin hacmi en az $2^{N-M}$'dir. $x_N = 0$ denkleminin gösterdiği gibi, $1$ sabiti en iyisidir.

Teorem, derecesi $d$ olan bir $K$ sayı cismi üzerinde de geçerlidir. $\lvert\cdot\rvert_v$, @def:dbak-height içindeki gibi, $K$'nin normalleştirilmiş mutlak değerleri olsun. $x \in K^N$, $x \neq 0$ için $H(x) = \prod_v\max_j\lvert x_j\rvert_v^{1/d}$ olsun. Matrisin büyüklüğü şudur:
$$ H_2(A) = \Bigl(\prod_{v \nmid \infty}\max_J\lvert\det A_J\rvert_v \cdot \prod_{\sigma}\det\bigl(\sigma(A)\,\overline{\sigma(A)}^{\mathsf T}\bigr)^{1/2}\Bigr)^{1/d} . $$
Burada $A_J$, $A$'nın $M \times M$ parçalarını, $\sigma$ ise $K$'nin $\mathbb{C}$ içine gömmelerini dolaşır. O zaman $Ax = 0$ sisteminin $\mathcal{O}_K^N$ içinde $N - M$ bağımsız çözümü vardır ve bunlar şunu sağlar:
$$ \prod_{i=1}^{N-M}H(x_i) \leq \lvert d_K\rvert^{(N-M)/(2d)}H_2(A) , $$ {#eq:dsie-bv-field}
burada $d_K$, $K$'nin diskriminantıdır [@bombierigubler2006, Kısım 2.9]. $K = \mathbb{Q}$ için bu, @eq:dsie-bombieri-vaaler eşitsizliğidir. Diskriminant, @cor:dgsc-siegel-number-field içindeki $c_K$ sabitinin yerini alır. @exr:dsie-quadratic-siegel alıştırması, gerçek kuadratik cisimler için bu türden daha zayıf bir sınırı ispatlar.

::: check chk:dsie-siegel
1. $6x + 10y + 15z = 0$ denkleminin tam sayı çözümlerinin kafesinin ve $\mathbb{Z}^2$ içinde $6x + 10y = 0$ denkleminin tam sayı çözümlerinin kafesinin eş hacmini bulun.
2. $c(5)$'i hesaplayın ve maksimumu hangi $r$'nin verdiğini söyleyin.
3. @thm:dsie-siegel neden $A$'nın rankının $M$ olduğu varsayımına ihtiyaç duyar?
:::
