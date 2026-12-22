---
title: Çözümler
source: content/P2-statistics/12-normal-linear-model/solutions.md
source_hash: "3919c941"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:nlm-model
1. $\hat{\sigma}^2 = \frac{24}{12} = 2$ ve $s^2 = \frac{24}{8} = 3$.
2. @eq:nlm-split gereğince, sabit her $\sigma^2$ için olabilirlik fonksiyonu, $\lVert\mathbf{y} - X\mathbf{b}\rVert^2$ ifadesinin en küçük olduğu yerde en büyüktür ve bu nokta $\sigma^2$'ye bağlı değildir.
3. $\mathbf{y} - X\hat{\boldsymbol{\beta}}$ artığı $X$'in sütun uzayına ortogonaldir ve $X(\hat{\boldsymbol{\beta}} - \mathbf{b})$ bu uzayın içindedir.
:::

::: answer chk:nlm-linear-unbiased
1. Evet, $\frac14, \frac12, \frac14$ ağırlıklarının toplamı 1'dir. Varyans $\sigma^2(\frac1{16} + \frac14 + \frac1{16}) = 0.375\sigma^2$ olur, ortalamanınki ise $\frac13\sigma^2$'dir.
2. $\sum_i c_i = \frac{-1 - 1 + 1 + 1}{6} = 0$ ve $\sum_i c_ix_i = \frac{-1 - 2 + 4 + 5}{6} = 1$.
3. Evet: $(2, 1, 1) = (1, 1, 0) + (1, 0, 1)$ satır uzayının içindedir. Bu, iki grup ortalamasının toplamıdır.
:::

::: answer chk:nlm-gauss-markov
1. $\mathbf{a} = (1, 3)$ için uç nokta kestiricisi $\sigma^2(1.325 - 2.25 + 1.125) = 0.2\sigma^2$ verir, en küçük kareler de $\sigma^2(1.1 - 1.8 + 0.9) = 0.2\sigma^2$ verir. İkisi de $\operatorname{Var}\bar Y$'ye eşittir.
2. Yansızlık: ridge kestiricisinin beklenen değeri $(X^{\mathsf T}X + \lambda I)^{-1}X^{\mathsf T}X\boldsymbol{\beta} \ne \boldsymbol{\beta}$ olur.
3. $\operatorname{Var}\mathbf{c}^{\mathsf T}\mathbf{Y} = \sigma^2\lVert\mathbf{c}\rVert^2$ formülü buna ihtiyaç duyar. Başka bir kovaryansla varyans başka bir kuadratik form ile ölçülür ve ortogonal ayrışım artık en küçük değeri vermez.
:::

::: answer chk:nlm-gls
1. Ağırlıklar $1, \frac14, \frac14$ ile orantılıdır, yani $\frac23, \frac16, \frac16$ olur.
2. $\operatorname{Cov}V^{-1/2}\boldsymbol{\varepsilon} = V^{-1/2}(\sigma^2V)V^{-1/2} = \sigma^2 I_n$.
3. Ağırlıklı eğim: $0.247\sigma^2$, sıradan eğimin varyansı ise $0.3\sigma^2$. Sıradan eğimin varyansı bunun $1.22$ katıdır.
:::

::: answer chk:nlm-quadratic-forms
1. Hayır. $\begin{pmatrix} 1 & 0.5 \\ 0.5 & 1 \end{pmatrix}$ matrisinin özdeğerleri $1.5$ ve $0.5$'tir, 0 ve 1 değildir.
2. Beklenen değer $4 + 6 = 10$, varyans $8 + 24 = 32$'dir.
3. $\mathbf{b} = \frac1n\mathbf{1}$ olmak üzere $\bar Z = \mathbf{b}^{\mathsf T}\mathbf{Z}$ ve $A = I - \frac1n\mathbf{1}\mathbf{1}^{\mathsf T}$ olmak üzere $\sum_i(Z_i - \bar Z)^2 = \mathbf{Z}^{\mathsf T}A\mathbf{Z}$ olur. $A\mathbf{b} = \mathbf{0}$ olduğundan önerme uygulanır.
:::

::: answer chk:nlm-cochran
1. $\chi^2(1)$, $\chi^2(4)$ ve $\chi^2(15)$, bağımsız.
2. Toplamları $I_5$ olabilir; örneğin $\operatorname{diag}(1, 1, 0, 0, 0)$, $\operatorname{diag}(0, 0, 1, \frac12, 0)$ ve $\operatorname{diag}(0, 0, 0, \frac12, 1)$. Hepsi izdüşüm olamaz, çünkü teoremin karşıtı gereğince rankların toplamı o zaman 6 değil 5 olurdu.
3. $1$, $3$ ve $20$.
:::

::: answer chk:nlm-f-test
1. $F = \frac{12/2}{50/25} = 3$, serbestlik dereceleri 2 ve 25.
2. $\operatorname{RSS}_0$, $C\mathbf{b} = \mathbf{0}$ koşulunu sağlayan daha küçük $\mathbf{b}$ vektörleri kümesi üzerindeki minimumdur.
3. Ortalamalar sabitken $\lambda = \frac{1}{\sigma^2}\sum_i n_i(\mu_i - \bar\mu)^2$ grup büyüklüklerinde doğrusaldır.
:::

::: answer chk:nlm-ellipsoids
1. $\sqrt{3 \cdot 3.10} = 3.05$, bu da $t_{20, 0.025}$'in yaklaşık $1.46$ katıdır.
2. $X^{\mathsf T}X$ matrisinin küçük özdeğeri $0.845$'tir, çünkü yüklerin hepsi pozitiftir ve $\mathbf{1}$ ile $\mathbf{x}$ sütunları benzer yönlere bakar.
3. Daha geniş. Bant, bütün $x$ değerlerini aynı anda kapsamak için $t_{n-2, \alpha/2}$'den büyük olan $\sqrt{2F_{2, n-2, \alpha}}$'yi kullanır.
:::

::: answer chk:nlm-robustness
1. Normallik olmadan şunlar kalır: $\hat{\boldsymbol{\beta}}$ ve $s^2$'nin yansızlığı, $\sigma^2(X^{\mathsf T}X)^{-1}$ kovaryansı ve Gauss, Markov ve Aitken teoremleri. Kesin $t$, ki-kare ve $F$ dağılımları, dolayısıyla kesin düzeyler ve kapsamalar normallik ister.
2. Hayır. En büyük şapka değeri 0'a yakınsamaz, bu yüzden $F$'nin dağılımı o noktadaki hatanın dağılımına bağlıdır.
3. $(1 - 0.6)\sigma^2 = 0.4\sigma^2$.
:::

## Alıştırmalar

::: solution exr:nlm-blue-mean
1. $\mathbf{Y} = \mathbf{1}\mu + \boldsymbol{\varepsilon}$ ve $\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2\operatorname{diag}(1, 1, 4)$.
2. Ağırlıklar $1, 1, \frac14$ ile orantılıdır, yani $\frac49, \frac49, \frac19$ olur ve kestirim $\frac{4 \cdot 10.2 + 4 \cdot 9.8 + 10.6}{9} = 10.067$ bulunur.
3. Varyans $\sigma^2(\frac{16}{81} + \frac{16}{81} + \frac{4}{81}) = \frac{4}{9}\sigma^2 = 0.444\sigma^2$'dir. Sade ortalamanın varyansı $\frac{1 + 1 + 4}{9}\sigma^2 = 0.667\sigma^2$'dir.
:::

::: solution exr:nlm-one-coefficient
1. $T = \frac{1.5}{0.6} = 2.5$, yani $F = 6.25$ ve serbestlik dereceleri 1 ile 20'dir.
2. $6.25 > 4.351$ olduğundan $H_0$ reddedilir. $p$-değeri $0.021$'dir.
3. $s^2 = \frac{40}{20} = 2$ ve @thm:nlm-f-test teoreminin madde 1'i $\operatorname{RSS}_0 - \operatorname{RSS} = qFs^2 = 12.5$ verir, yani $\operatorname{RSS}_0 = 52.5$ olur.
:::

::: solution exr:nlm-cochran-df
1. $n = 30$ ve ranklar 1, 4 ve 25'tir.
2. 4 ve 25.
3. $4 + 25 = 29 = n - 1$. İki parça, boyutu $n - 1$ olan ve $\mathbf{1}$'e ortogonal alt uzayı ayrıştırır; iki kareler toplamının toplamı $\sum_{i,j}(Y_{ij} - \bar Y)^2$'dir.
:::

::: solution exr:nlm-mle-bias
1. $E\frac{\operatorname{RSS}}{c} = \frac{m\sigma^2}{c}$ ve $\operatorname{Var}\frac{\operatorname{RSS}}{c} = \frac{2m\sigma^4}{c^2}$. Hata kareler ortalaması, varyans ile yanlılığın karesinin toplamıdır (@thm:pest-bias-variance).
2. $u = \frac1c$ alın ve $2mu^2 + (mu - 1)^2$ ifadesini en küçük yapın. $4mu + 2m(mu - 1)$ türevi $u = \frac{1}{m + 2}$ noktasında sıfır olur.
3. $m = 7$. Değerler $c = 7$ için $\frac27\sigma^4 = 0.286\sigma^4$, $c = 9$ için $0.222\sigma^4$ ve $c = 10$ için $0.230\sigma^4$'tür. En çok olabilirlik kestiricisinde $c = n = 10$'dur ve yansız $s^2$'yi geride bırakır.
:::

::: solution exr:nlm-projection-form
1. $J^2 = 3J$, dolayısıyla $A^2 = I - \frac23J + \frac19J^2 = A$ ve $B^2 = \frac19J^2 = B$. Ranklar izlere eşittir: 2 ve 1.
2. @thm:nlm-idempotent-chi-squared gereğince $\chi^2(2)$ ve $\chi^2(1)$. $AB = \frac13J - \frac19J^2 = 0$ olduğundan @prop:nlm-craig gereğince bağımsızdırlar.
3. $\mathbf{Z}^{\mathsf T}B\mathbf{Z} = \frac13(Z_1 + Z_2 + Z_3)^2 = 3\bar Z^2$ ve $\mathbf{Z}^{\mathsf T}A\mathbf{Z} = \sum_i Z_i^2 - 3\bar Z^2 = \sum_i(Z_i - \bar Z)^2$.
:::

::: solution exr:nlm-noncentral-direct
1. $E\,Y_i^2 = \operatorname{Var}Y_i + (EY_i)^2 = 1 + \mu_i^2$. $i$ üzerinden toplayın.
2. $\operatorname{Var}(2\mu_iZ_i + Z_i^2) = 4\mu_i^2 + 2 + 4\mu_i\operatorname{Cov}(Z_i, Z_i^2)$ ve $\operatorname{Cov}(Z_i, Z_i^2) = EZ_i^3 = 0$.
3. $Y_i^2$ terimleri bağımsızdır, bu yüzden varyans $\sum_i(2 + 4\mu_i^2) = 2r + 4\lambda$ olur.
:::

::: solution exr:nlm-two-rss
1. $F = \frac{30/3}{120/34} = 2.833$, serbestlik dereceleri 3 ve 34.
2. Hayır: $2.833 < 2.883$. $p$-değeri $0.053$'tür.
3. $\operatorname{RSS} = \operatorname{TSS}(1 - R^2)$ ve $\operatorname{RSS}_0 = \operatorname{TSS}(1 - R_0^2)$, dolayısıyla $F = \frac{(R^2 - R_0^2)/q}{(1 - R^2)/(n - p)}$.
:::

::: solution exr:nlm-wh-anscombe
1. $\sqrt{2 \cdot 4.2565} = 2.918$.
2. $x = 9$ noktasında $q = \frac1{11}$ ve yarı genişlikler, bant için $2.918 \cdot 1.2366 \cdot 0.3015 = 1.088$, noktasal aralık için $0.843$'tür. $x = 14$ noktasında $q = \frac1{11} + \frac{25}{110} = 0.318$ ve yarı genişlikler $2.035$ ile $1.578$ olur.
3. $q(x)$, $(x - \bar x)^2$'ye bağlıdır ve iki nokta da $\bar x = 9$'dan 5 uzaktadır.
:::

::: solution exr:nlm-m-positive
$M$ simetriktir ve $\mathbf{u}^{\mathsf T}M\mathbf{u} = (C^{\mathsf T}\mathbf{u})^{\mathsf T}G(C^{\mathsf T}\mathbf{u}) \ge 0$ olur; eşitlik yalnızca $C^{\mathsf T}\mathbf{u} = \mathbf{0}$ ise sağlanır. $C$'nin rankı $q$ olduğundan $C$'nin $q$ satırı bağımsızdır, bu yüzden $C^{\mathsf T}\mathbf{u} = \mathbf{0}$ koşulu $\mathbf{u} = \mathbf{0}$ sonucunu verir. Rank koşulu olmazsa $M$ yalnızca pozitif yarı tanımlıdır.
:::

::: solution exr:nlm-ellipsoid-order
1. $\mathbf{v}^{\mathsf T}\Sigma_i^{-1}\mathbf{w}$ iç çarpımında Cauchy-Schwarz eşitsizliği $|\mathbf{a}^{\mathsf T}\mathbf{u}| \le \sqrt{\mathbf{a}^{\mathsf T}\Sigma_i\mathbf{a}}\sqrt{\mathbf{u}^{\mathsf T}\Sigma_i^{-1}\mathbf{u}}$ verir, dolayısıyla $\mathbf{u} \in E_i$ ise sınır sağlanır. Tersine, $\mathbf{a} = \Sigma_i^{-1}\mathbf{u}$ ve $Q = \mathbf{u}^{\mathsf T}\Sigma_i^{-1}\mathbf{u}$ alın: sınır $Q \le \sqrt{kQ}$ olur, yani $Q \le k$.
2. $\mathbf{u} \in E_1$ ise her $\mathbf{a}$ için $|\mathbf{a}^{\mathsf T}\mathbf{u}| \le \sqrt{k\,\mathbf{a}^{\mathsf T}\Sigma_1\mathbf{a}} \le \sqrt{k\,\mathbf{a}^{\mathsf T}\Sigma_2\mathbf{a}}$ olur, dolayısıyla $\mathbf{u} \in E_2$.
3. $\Sigma_1 = \operatorname{Cov}\hat{\boldsymbol{\beta}}$ ve $\Sigma_2 = \operatorname{Cov}\tilde{\boldsymbol{\beta}}$ alın. $\mathbf{a} = (1, 3)$ için $\Sigma_2\mathbf{a} = \Sigma_1\mathbf{a}$ olur, bu yüzden iki elipsin normali $\mathbf{a}$ olan teğet doğruları ve $\pm\frac{\sqrt k\,\Sigma_1\mathbf{a}}{\sqrt{\mathbf{a}^{\mathsf T}\Sigma_1\mathbf{a}}}$ değme noktaları aynıdır.
:::

::: solution exr:nlm-restricted
1. $\lVert\mathbf{y} - X\mathbf{b}\rVert^2 + 2\boldsymbol{\mu}^{\mathsf T}C\mathbf{b}$ ifadesinin gradyanını sıfıra eşitleyin: $X^{\mathsf T}X\mathbf{b} = X^{\mathsf T}\mathbf{y} - C^{\mathsf T}\boldsymbol{\mu}$, yani $\mathbf{b} = \hat{\boldsymbol{\beta}} - GC^{\mathsf T}\boldsymbol{\mu}$. Kısıt $M\boldsymbol{\mu} = C\hat{\boldsymbol{\beta}}$ verir.
2. $K = I - GC^{\mathsf T}M^{-1}C$ olmak üzere $\tilde{\boldsymbol{\beta}} = K\hat{\boldsymbol{\beta}}$, dolayısıyla $\operatorname{Cov}\tilde{\boldsymbol{\beta}} = \sigma^2KGK^{\mathsf T}$. Açın ve $CGC^{\mathsf T} = M$ eşitliğini kullanın: çapraz terimlerden ikisi son terimi götürür ve geriye $\sigma^2(G - GC^{\mathsf T}M^{-1}CG)$ kalır.
3. $C\boldsymbol{\beta} = \mathbf{0}$ iken $E\tilde{\boldsymbol{\beta}} = K\boldsymbol{\beta} = \boldsymbol{\beta} - GC^{\mathsf T}M^{-1}C\boldsymbol{\beta} = \boldsymbol{\beta}$ olur ve kovaryansların farkı $\sigma^2GC^{\mathsf T}M^{-1}CG$'dir; bu da pozitif yarı tanımlıdır. Teorem, her $\boldsymbol{\beta}$ için yansız olan kestiricileri karşılaştırır ve $\tilde{\boldsymbol{\beta}}$ yalnızca $H_0$ altında yansızdır. İndirgenmiş modelde bu, en küçük kareler kestiricisidir.
:::

::: solution exr:nlm-three-tests
1. $x > 0$ için $x - 1 \ge \ln x \ge 1 - \frac1x$. Bunu $x = \rho$ ile uygulayın ve $n$ ile çarpın.
2. $\rho = 1 + \frac{qF}{n - p}$, $F$'de artandır ve her istatistik $\rho$'da artandır.
3. Her test $F$ bir sabitin üstündeyken reddeder ve kesin düzey sabiti $F_{q, n-p, \alpha}$ olarak belirler. Ortak nokta $\chi^2_{q, \alpha}$ ile, madde 1'deki eşitsizlikler $W$'nun en sık, $\mathrm{LM}$'nin en seyrek reddetmesini sağlar.
:::

::: solution exr:nlm-independence-converse
1. @eq:nlm-weighted-sum gereğince varyans $2\sum_j\lambda_j^2 = 2\operatorname{tr}S^2$'dir.
2. Bağımsızlık $\operatorname{Var}(Q_A + Q_B) = 2\operatorname{tr}A^2 + 2\operatorname{tr}B^2$ verir. Madde 1, $2\operatorname{tr}(A + B)^2 = 2\operatorname{tr}A^2 + 2\operatorname{tr}B^2 + 4\operatorname{tr}(AB)$ verir. Böylece $\operatorname{tr}(AB) = 0$.
3. $\operatorname{tr}((BA)^{\mathsf T}BA) = \operatorname{tr}(AB^2A) = \operatorname{tr}(ABA) = \operatorname{tr}(A^2B) = \operatorname{tr}(AB)$. Sol taraf $BA$ elemanlarının karelerinin toplamıdır, dolayısıyla $BA = 0$ ve $AB = (BA)^{\mathsf T} = 0$.
:::

::: hint exr:nlm-cochran-1934
Toplamları toplam kareler toplamını veren formların ranklarına ilişkin koşulu arayın ve onu @thm:nlm-cochran içindeki $\sum_i r_i = n$ koşuluyla karşılaştırın. Kovaryans analizi için hangi formları topladığını ve her birinin kaç serbestlik derecesi olduğunu bulun.
:::

::: hint exr:nlm-aitken-1936
Kareler toplamında artıkları ağırlıklandıran matrisi bulun; bu matris $V^{-1}$'in işlevini görür. İspatı, @thm:nlm-gauss-markov teoreminin madde 1'indeki gibi, yansız herhangi bir doğrusal bileşimin varyansını kendi kestiricisinin varyansıyla karşılaştırır.
:::

::: hint exr:nlm-plackett-1950
Madde 1 için sağ tarafı $A + \mathbf{x}\mathbf{x}^{\mathsf T}$ ile çarpın ve sadeleştirin. Madde 2 için yeni kestirimi $(A + \mathbf{x}\mathbf{x}^{\mathsf T})^{-1}(X^{\mathsf T}\mathbf{y} + \mathbf{x}y)$ biçiminde yazın ve madde 1'i kullanın; $\mathbf{k}$ vektörü terimleri toplar.
:::

::: solution exr:nlm-compute
1. Sınır $\frac{1.36}{\sqrt{4000}} = 0.0215$'tir ve uzaklığın tohumların yaklaşık $\%95$'inde bunun altında kalması gerekir. `TestSimulatedFUnderNull` testi aynı kontrolü $\sigma = 2$ ve 12 tohumuyla çalıştırır.
2. Burada $\lambda = 5.625$'tir ve $F_{2, 12, 0.05} = 3.885$ değerinin üstündeki payın $0.449$'dan farkı yaklaşık $0.02$'yi aşmamalıdır.
3. Grup başına $n$ ile $\lambda = 1.125n$ ve serbestlik dereceleri 2 ile $3n - 3$'tür. Güç $n = 12$ için $0.891$, $n = 13$ için $0.917$'dir, yani grup başına 13 gerekir.
:::
