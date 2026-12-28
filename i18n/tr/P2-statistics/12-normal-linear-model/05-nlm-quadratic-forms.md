---
title: Normal vektörlerde kuadratik formlar
source: content/P2-statistics/12-normal-linear-model/05-nlm-quadratic-forms.md
source_hash: "4022b34b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İstatistikte bir kareler toplamı, verideki bir [[quadratic-form|kuadratik form]] olan $\mathbf{Y}^{\mathsf T}A\mathbf{Y}$ ifadesidir. Artık kareler toplamında $A = I - H$, uyum değerlerinin kareler toplamında $A = H$, $F$ istatistiğinin payında ise $A = H - P_0$ olur. Burada $P_0$, daha küçük bir modelin şapka matrisidir. Bölüm 2, bir $P$ izdüşümü için $\mathbf{Z}^{\mathsf T}P\mathbf{Z}$ ifadesinin dağılımını buldu (@thm:sdist-projection-chi-squared). Bu kısım, ki-kare dağılımı veren tek matrislerin izdüşümler olduğunu gösterir, iki formun ne zaman bağımsız olduğunu bulur ve ortalama sıfır olmadığında dağılımı bulur.

## Hangi formlar ki-karedir

$\mathbf{Z}$, $\mathbb{R}^n$ içinde standart normal bir vektör, $A$ da $n \times n$ boyutunda simetrik bir matris olsun. Spektral teorem (@thm:spectral-real) gereğince $A = U\Lambda U^{\mathsf T}$ yazılır. Burada $U$ ortogonal, $\Lambda = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$ olur. $\mathbf{W} = U^{\mathsf T}\mathbf{Z}$ vektörü standart normaldir (@prop:sdist-orthogonal-invariance), bu yüzden şu eşitlik geçerlidir:
$$ \mathbf{Z}^{\mathsf T}A\mathbf{Z} = \mathbf{W}^{\mathsf T}\Lambda\mathbf{W} = \sum_{j=1}^n \lambda_j W_j^2 . $$ {#eq:nlm-weighted-sum}
Standart normal bir vektördeki her kuadratik form, ağırlıkları $A$'nın özdeğerleri olan, bağımsız $\chi^2(1)$ değişkenlerinin ağırlıklı toplamıdır. Beklenen değeri $\sum_j \lambda_j = \operatorname{tr} A$, varyansı $2\sum_j \lambda_j^2$'dir. $W_j^2$'nin [[moment-generating-function|moment üreten fonksiyonu]] $t < \frac12$ için $(1 - 2t)^{-1/2}$'dir (@prop:sdist-chi-squared-mgf). Bu yüzden $0$'a yakın $t$ için şu eşitlik geçerlidir:
$$ E\,e^{t\mathbf{Z}^{\mathsf T}A\mathbf{Z}} = \prod_{j=1}^n (1 - 2\lambda_j t)^{-1/2} . $$ {#eq:nlm-qf-mgf}

::: theorem thm:nlm-idempotent-chi-squared (Ki-kare dağılımlı kuadratik formlar)
$\mathbf{Z}$, $\mathbb{R}^n$ içinde standart normal bir vektör, $A$ da $n \times n$ boyutunda simetrik bir matris olsun. O zaman ancak ve ancak $A^2 = A$ ve $\operatorname{rank} A = r$ ise $\mathbf{Z}^{\mathsf T}A\mathbf{Z} \sim \chi^2(r)$ olur.
:::

::: proof
$A^2 = A$ ve rankı $r$ olsun. Her özdeğer $\lambda^2 = \lambda$ koşulunu sağlar, yani $0$ ya da $1$'dir. $1$'e eşit özdeğerlerin sayısı rank $r$'dir. @eq:nlm-weighted-sum gereğince $\mathbf{Z}^{\mathsf T}A\mathbf{Z}$, bağımsız $r$ tane $\chi^2(1)$ değişkeninin toplamıdır ve dağılımı $\chi^2(r)$'dir.

Tersine, $\mathbf{Z}^{\mathsf T}A\mathbf{Z} \sim \chi^2(r)$ olsun. İki moment üreten fonksiyon $0$ civarında eşittir. Bu yüzden @eq:nlm-qf-mgf eşitliğinin karesini alıp ters çevirince şu eşitlik elde edilir:
$$ \prod_{j=1}^n (1 - 2\lambda_j t) = (1 - 2t)^r $$
Bu eşitlik $0$ civarındaki bir aralıkta her $t$ için geçerlidir. İki taraf da $t$'nin polinomudur ve bir aralıkta eşit olan iki polinom eşittir. Sağ tarafın tek kökü $t = \frac12$'dir, katlılığı $r$'dir ve derecesi $r$'dir. Sol tarafın her $\lambda_j \ne 0$ için bir $\frac{1}{2\lambda_j}$ kökü vardır ve derecesi sıfırdan farklı $\lambda_j$'lerin sayısıdır. Demek ki tam $r$ özdeğer sıfırdan farklıdır ve her biri $1$'dir. O zaman $\Lambda^2 = \Lambda$ olur, dolayısıyla $A^2 = U\Lambda^2U^{\mathsf T} = A$ ve $\operatorname{rank} A = r$ bulunur.
:::

::: lean thm:nlm-idempotent-chi-squared
:::

$A^2 = A$ olan simetrik bir matris, ortogonal bir [[projection-matrix|izdüşüm matrisidir]] (@prop:orth-projection-matrix). Teorem bu yüzden şunu söyler: standart normal bir vektördeki kuadratik form ancak ve ancak matrisi bir izdüşümse ki-karedir. Serbestlik derecesi o zaman ranka, yani ize eşittir.

@fig:nlm-quadratic-form teoremi bir simülasyonla gösteriyor. $\operatorname{tr} A$ ortalaması dağılımı tek başına belirlemez. İzi doğru olan ama özdeğerleri $0$ ve $1$'den farklı olan bir matris başka bir şekil verir.

::: figure fig:nlm-quadratic-form {fig=p2-nlm-quadratic-form width=1}
$\mathbb{R}^6$ içindeki 20 000 standart normal $\mathbf{Z}$ vektörü için $\mathbf{Z}^{\mathsf T}A\mathbf{Z}$ histogramları (tohum 5) ve $\chi^2(3)$ yoğunluğu. (a) paneli: $A$, rastgele seçilmiş 3 boyutlu bir alt uzaya izdüşümdür ve histogram yoğunluğu izler. (b) paneli: $A = \operatorname{diag}(2, 0.5, 0.5, 0, 0, 0)$ aynı $3$ izine, yani aynı ortalamaya sahiptir. Ama varyans $6$ yerine $2(4 + 0.25 + 0.25) = 9$ olur ve histogramın kuyruğu daha uzundur.
:::

## Bağımsız formlar

::: proposition prop:nlm-craig (Bağımsız kuadratik formlar)
$\mathbf{Z}$, $\mathbb{R}^n$ içinde standart normal bir vektör olsun. $A$ ve $B$, $AB = 0$ olan $n \times n$ boyutunda simetrik matrisler olsun. O zaman $\mathbf{Z}^{\mathsf T}A\mathbf{Z}$ ve $\mathbf{Z}^{\mathsf T}B\mathbf{Z}$ bağımsızdır. $\mathbf{b} \in \mathbb{R}^n$ için $A\mathbf{b} = \mathbf{0}$ ise $\mathbf{b}^{\mathsf T}\mathbf{Z}$ ve $\mathbf{Z}^{\mathsf T}A\mathbf{Z}$ de bağımsızdır.
:::

::: proof
$L_A$ ve $L_B$, $A$ ile $B$'nin sütun uzayları, $P_A$ ve $P_B$ de bunlara izdüşümler olsun. $A$ simetrik olduğundan sıfır uzayı $L_A$'nın ortogonal tümleyenidir. $AB = 0$ koşulu, $B$'nin her sütununun $A$'nın sıfır uzayında olduğunu söyler. Bu yüzden $L_B$, $L_A$'ya ortogonaldir. Ayrıca $A = P_AAP_A$ olur, çünkü $AP_A = A$ ($A$'nın sütunları $L_A$ içindedir) ve $P_AA = (AP_A)^{\mathsf T} = A$. Bu yüzden şu eşitlikler geçerlidir:
$$ \mathbf{Z}^{\mathsf T}A\mathbf{Z} = (P_A\mathbf{Z})^{\mathsf T}A(P_A\mathbf{Z}) , \qquad \mathbf{Z}^{\mathsf T}B\mathbf{Z} = (P_B\mathbf{Z})^{\mathsf T}B(P_B\mathbf{Z}) . $$
Birincisi $P_A\mathbf{Z}$'nin, ikincisi $P_B\mathbf{Z}$'nin fonksiyonudur. Bu iki vektör @cor:sdist-independent-projections gereğince bağımsızdır, dolayısıyla iki form da bağımsızdır. İkinci iddia için, $A\mathbf{b} = \mathbf{0}$ koşulu $\mathbf{b}$'yi $L_A$'nın ortogonal tümleyenine koyar ve $\mathbf{b}^{\mathsf T}\mathbf{Z} = \mathbf{b}^{\mathsf T}P\mathbf{Z}$ olur. Burada $P$, $\mathbf{b}$'nin doğrusuna izdüşümdür. Aynı argüman uygulanır.
:::

::: lean prop:nlm-craig
:::

Doğrusal model için $A = I - H$ ve $B = H$ alın. O zaman $AB = H - H^2 = 0$ olur ve önerme, artık kareler toplamı ile uyumun bağımsız olduğunu bir kez daha verir.

## Merkezî olmayan ki-kare dağılımı

Bir alternatif hipotez altında, bir test istatistiğine giren vektörlerin ortalaması sıfır değildir. $\mathbf{Y} \sim \mathcal{N}_r(\boldsymbol{\mu}, I_r)$ olsun. $Q\boldsymbol{\mu} = \lVert\boldsymbol{\mu}\rVert\mathbf{e}_1$ olan ortogonal bir $Q$ matrisi seçin. O zaman @prop:sdist-orthogonal-invariance gereğince $Q\mathbf{Y} \sim \mathcal{N}_r(\lVert\boldsymbol{\mu}\rVert\mathbf{e}_1, I_r)$ olur ve $\lVert Q\mathbf{Y} \rVert = \lVert \mathbf{Y} \rVert$'dir. Demek ki $\lVert\mathbf{Y}\rVert^2$'nin dağılımı $\boldsymbol{\mu}$'ye yalnızca $\lVert\boldsymbol{\mu}\rVert^2$ üzerinden bağlıdır.

::: definition def:nlm-noncentral-chi-squared (Merkezî olmayan ki-kare ve F dağılımları)
$\mathbf{Y} \sim \mathcal{N}_r(\boldsymbol{\mu}, I_r)$ ve $\lambda = \lVert\boldsymbol{\mu}\rVert^2$ olsun. $\lVert\mathbf{Y}\rVert^2$'nin dağılımına $r$ serbestlik dereceli ve $\lambda$ merkezî olmama parametreli **merkezî olmayan ki-kare dağılımı** (noncentral chi-squared distribution) denir ve $\chi^2(r, \lambda)$ ile yazılır. $U \sim \chi^2(q, \lambda)$ ve $W \sim \chi^2(m)$ bağımsızsa, $\frac{U/q}{W/m}$'nin dağılımına **merkezî olmayan F dağılımı** (noncentral F distribution) denir ve $F(q, m, \lambda)$ ile yazılır.
:::

::: lean def:nlm-noncentral-chi-squared
:::

$\lambda = 0$ için bunlar, Bölüm 2'deki $\chi^2(r)$ ve $F(q, m)$ dağılımlarıdır.

::: proposition prop:nlm-noncentral-mean (Merkezî olmayan ki-kare dağılımının özellikleri)
$U \sim \chi^2(r, \lambda)$ olsun.

1. $E\,U = r + \lambda$ ve $\operatorname{Var}U = 2r + 4\lambda$.
2. $t < \frac12$ için $E\,e^{tU} = (1 - 2t)^{-r/2}\exp\big(\frac{\lambda t}{1 - 2t}\big)$.
3. $U$, bir Poisson karışımının dağılımına sahiptir: $J \sim \operatorname{Poisson}(\frac{\lambda}{2})$ ise ve $J = j$ verildiğinde $U' \sim \chi^2(r + 2j)$ ise, $U'$ ile $U$ aynı dağılıma sahiptir.
4. $\mathbf{Y} \sim \mathcal{N}_n(\boldsymbol{\mu}, I_n)$ ise ve $A$, $A^2 = A$ ve rankı $r$ olan simetrik bir matris ise, $\mathbf{Y}^{\mathsf T}A\mathbf{Y} \sim \chi^2(r, \boldsymbol{\mu}^{\mathsf T}A\boldsymbol{\mu})$.
:::

::: proof
*Madde 2.* $\boldsymbol{\mu} = \sqrt\lambda\,\mathbf{e}_1$ alın. O zaman bağımsız standart normal $Z_j$'ler için $U = (\sqrt\lambda + Z_1)^2 + Z_2^2 + \dots + Z_r^2$ olur. İntegralde tam kareye tamamlama, $t < \frac12$ için şunu verir:
$$ E\,e^{t(a + Z)^2} = \int_{-\infty}^{\infty} \frac{1}{\sqrt{2\pi}} e^{t(a + z)^2 - z^2/2}\,dz = (1 - 2t)^{-1/2}\exp\Big(\frac{a^2t}{1 - 2t}\Big) . $$
Diğer $r - 1$ terim için $(1 - 2t)^{-(r-1)/2}$ ile çarpın.

*Madde 1.* Madde 2'deki fonksiyonun logaritması $K(t) = -\frac r2\ln(1 - 2t) + \frac{\lambda t}{1 - 2t}$'dir. O zaman $K'(0) = r + \lambda$ ve $K''(0) = 2r + 4\lambda$ olur. Bunlar beklenen değer ve varyanstır (@thm:mgf-moments).

*Madde 3.* Karışımın üreten fonksiyonu şudur:
$$ \sum_{j=0}^\infty e^{-\lambda/2}\frac{(\lambda/2)^j}{j!}(1 - 2t)^{-r/2 - j} = (1 - 2t)^{-r/2}\exp\Big(-\frac\lambda2 + \frac{\lambda/2}{1 - 2t}\Big) , $$
Ayrıca $-\frac\lambda2 + \frac{\lambda/2}{1 - 2t} = \frac{\lambda t}{1 - 2t}$'dir. İki fonksiyon $t < \frac12$ için eşittir, bu yüzden dağılımlar @thm:mgf-uniqueness gereğince eşittir.

*Madde 4.* @thm:spectral-real gereğince ortonormal $\mathbf{u}_j$'lerle $A = \sum_{j=1}^r \mathbf{u}_j\mathbf{u}_j^{\mathsf T}$ yazın. O zaman $\mathbf{Y}^{\mathsf T}A\mathbf{Y} = \sum_{j=1}^r (\mathbf{u}_j^{\mathsf T}\mathbf{Y})^2$ olur. $(\mathbf{u}_1^{\mathsf T}\mathbf{Y}, \dots, \mathbf{u}_r^{\mathsf T}\mathbf{Y})$ vektörü normaldir, kovaryansı $I_r$'dir ve ortalaması $(\mathbf{u}_j^{\mathsf T}\boldsymbol{\mu})_j$'dir. Bu ortalamanın uzunluğunun karesi $\sum_j (\mathbf{u}_j^{\mathsf T}\boldsymbol{\mu})^2 = \boldsymbol{\mu}^{\mathsf T}A\boldsymbol{\mu}$'dür.
:::

::: lean prop:nlm-noncentral-mean
:::

Madde 3 bir hesaplama yolu verir. $\chi^2(r, \lambda)$'nın dağılım fonksiyonu, merkezî olanların Poisson ortalamasıdır ve `linmodel` içindeki `NoncentralChiSquaredCDF` fonksiyonu bu seriyi toplar. Madde 1, merkezî olmama parametresinin ortalamayı $\lambda$ kadar sağa kaydırdığını ve dağılımı genişlettiğini gösterir.

::: example ex:nlm-chi-squared-power (Bir ki-kare testinin gücü)
Üç alet aynı nicelikleri varyansı 1 olan hatalarla ölçüyor ve okumaların ortalamaları $\boldsymbol{\mu} \in \mathbb{R}^3$'tür. $\boldsymbol{\mu} = \mathbf{0}$ testi $0.05$ düzeyinde, $\lVert\mathbf{Y}\rVert^2 > \chi^2_{3, 0.05} = 7.815$ olduğunda ret verir. Alternatif altında $\lVert\mathbf{Y}\rVert^2 \sim \chi^2(3, \lVert\boldsymbol{\mu}\rVert^2)$ olur ve @fig:nlm-noncentral gücü verir: $\lVert\boldsymbol{\mu}\rVert^2 = 2$ iken $0.192$, $5$ iken $0.441$, $10$ iken $0.761$. Güç, $\boldsymbol{\mu}$'ye yalnızca uzunluğu üzerinden bağlıdır.
:::

::: figure fig:nlm-noncentral {fig=p2-nlm-noncentral width=1}
$\lambda = 0, 2, 5, 10$ için $\chi^2(3, \lambda)$ yoğunlukları ve eksende işaretli $3 + \lambda$ ortalamaları. Kesikli çizgi, $\chi^2(3)$'ün $\%5$'lik üst noktası olan $7.815$'tir. Bunun sağındaki alan sırasıyla $0.05$, $0.192$, $0.441$ ve $0.761$'dir.
:::

::: pitfall pit:nlm-noncentrality (Merkezî olmama parametresi için üç uzlaşım)
Bu kitap, ortalama $r + \lambda$ olsun diye $\lambda = \lVert\boldsymbol{\mu}\rVert^2$ kullanır. Bazı kitaplar ve programlar madde 3'teki Poisson değişkeni $J$'nin ortalaması olan $\frac{\lambda}{2}$'ye, bazıları da $\sqrt\lambda = \lVert\boldsymbol{\mu}\rVert$'ye bu adı verir. Yanlış uzlaşımla hesaplanan bir güç gerçeğin çok uzağında kalır. Bir tabloyu ya da kütüphane fonksiyonunu kullanmadan önce onu $r + \lambda$ ortalamasıyla kontrol edin.
:::

::: check chk:nlm-quadratic-forms
1. $(Z_1, Z_2)$ standart normal iken $Z_1^2 + Z_1Z_2 + Z_2^2$ ki-kare midir? Matrisinin özdeğerlerini kullanın.
2. $\chi^2(4, 6)$'nın ortalamasını ve varyansını bulun.
3. $\mathbf{Z}$, $\mathbb{R}^n$ içinde standart normal olsun. @prop:nlm-craig gereğince $\bar Z$ ve $\sum_i (Z_i - \bar Z)^2$ neden bağımsızdır?
:::
