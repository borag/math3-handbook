---
title: Çözümler
source: content/C3-numerical-linear-algebra/05-singular-value-decomposition/solutions.md
source_hash: "79eb653c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:svdc-opening
1. Matris simetriktir ve $x^{\mathsf T} A x$, $\lvert \sum_j x_j e^{\mathrm i j \omega} \rvert^{2}$ ifadesinin Gauss fonksiyonunun Fourier dönüşümüne göre integralidir; bu da pozitiftir. Böylece $A$ pozitif tanımlı bir matristir.
2. 44. $10^{-8}$ büyüklüğündeki hatalar içinde matris, rankı 44 olan bir matristen ayırt edilemez.
3. $64 \varepsilon_{\mathrm{mach}} = 128 u$.
:::

::: answer chk:svdc-perturbation
1. Mutlak hata en çok $10^{-15}$'tir; bu, $10^{-5}$ bağıl hata demektir, yani yaklaşık 5 basamak.
2. @prop:svdc-jordan-wielandt ve @exr:svdc-running gereğince $J(A)$ matrisinin özdeğerleri $\pm 3 \sqrt 5$ ve $\pm \sqrt 5$'tir.
3. Değer en çok $\lVert E \rVert_2$ kadar kayar. Vektör yaklaşık olarak $\lVert E \rVert_2$ bölü en yakın diğer tekil değere olan boşluk kadar kayar; bu boşluk küçük olabilir.
:::

::: answer chk:svdc-bidiagonal
1. @fig:svdc-bidiagonal-steps içindeki gibi soldan dört, sağdan iki.
2. $B^{\mathsf T} B = \begin{pmatrix} 1 & 3 \\ 3 & 13 \end{pmatrix}$.
3. Hayır. Maliyeti $\tfrac83 n^{3}$ yerine $4 n^{3}$ olur.
:::

::: answer chk:svdc-golub-reinsch
1. $d_{lo}$, $f_{lo}$ ve kaydırmaya bağlıdır; kaydırma da bloğun son iki sütununa bağlıdır.
2. $\lVert B \rVert_2$ ile yapılan bir test, küçük bir tekil değere göre büyük olan elemanları sıfırlar ve bu tekil değeri yok eder. Komşularla yapılan test daha güvenlidir, ama $f_i$'yi 0 yapmak bir ölçekleme değildir, bu yüzden @thm:svdc-demmel-kahan bunu kapsamaz. Demmel ve Kahan tam bağıl doğruluk için daha keskin bir test kullanır.
3. Her yeni eleman, her biri küçük bir bağıl hata taşıyan eski elemanların çarpımı ya da oranıdır, bu yüzden @thm:svdc-demmel-kahan uygulanır. Kaydırmalı adım $\mu$'yü çıkarır ve sadeleşme olabilir.
:::

::: answer chk:svdc-rank
1. Üç. $10^{-3} > 10^{-6} + 10^{-7}$ ve $10^{-9} < 10^{-6} - 10^{-7}$ olduğundan @eq:svdc-rank-gap sağlanır ve rank değişmez.
2. $10 (1000 + 800 + 1) = 18\,010$; buna karşılık $8 \cdot 10^{5}$.
3. @prop:svdc-truncated-error gereğince $\sigma_6$.
:::

::: answer chk:svdc-regularization
1. Bunlar $u_i^{\mathsf T} b_{\mathrm{ex}} + u_i^{\mathsf T} e$ değerleridir. Birinci kısım $\sigma_i$ ile birlikte düşer, ikinci kısım ise her $i$ için $\lVert e \rVert / 8$ büyüklüğündedir.
2. $9 / 10$.
3. Tek bir tekil değer ayrışımı: bir kez $O(n^{3})$, sonra her $\lambda$ için $O(n)$ maliyeti vardır; her QR ise $O(n^{3})$'e mal olur.
:::

::: answer chk:svdc-tls
1. $A$ tam sütun rankına sahipse $\sigma_{n + 1}(C) = 0 < \sigma_n(A)$ olur ve $x_{\mathrm{TLS}}$, $A x = b$ denkleminin kesin çözümüdür; bu çözüm aynı zamanda $x_{\mathrm{LS}}$'dir.
2. $t$ içindeki hatalar noktaları yatay yönde dağıtır ve yalnızca $y$'yi düzelten en küçük kareler yöntemi doğruyu yatıklaştırır. Toplam en küçük kareler ikisini de düzeltir.
3. O zaman $\sigma_n(A) = 0 \le \sigma_{n + 1}(C)$ olur ve algoritma 3. satırda durur.
:::

::: solution exr:svdc-running
1. $A^{\mathsf T} A = \begin{pmatrix} 25 & 20 \\ 20 & 25 \end{pmatrix}$ matrisinin $(1, 1)$ ve $(1, -1)$ için özdeğerleri $45$ ve $5$'tir. Böylece $\sigma_1 = 3 \sqrt 5$ ve $\sigma_2 = \sqrt 5$.
2. $\sigma_1 \sigma_2 = 15 = \lvert \det A \rvert$ ve $45 + 5 = 9 + 16 + 25$.
3. $A + E$ tekilse $\sigma_2(A + E) = 0$ olur ve teorem $\lVert E \rVert_2 \ge \sqrt 5$ verir. $E = -\sqrt 5 \, u_2 v_2^{\mathsf T}$ matrisi bu değere ulaşır.
:::

::: solution exr:svdc-rank-diag
Rank 2'dir ve rankı 2 olan en yakın matris $\operatorname{diag}(1, 10^{-3}, 0)$ matrisidir; uzaklık $10^{-12}$'dir. $10^{-3} > 10^{-8} + \eta$ ve $10^{-12} < 10^{-8} - \eta$ koşulları $\eta < 10^{-8} - 10^{-12}$ için sağlanır.
:::

::: solution exr:svdc-tik-half
$\sigma = \lambda$ noktasında çarpan $\lambda^{2} / (2 \lambda^{2})$ olur. Çarpan, $\sigma = \sqrt{99} \, \lambda \approx 9.95 \lambda$ noktasında $0.99$, $\sigma = \lambda / \sqrt{99} \approx 0.1005 \lambda$ noktasında $0.01$ olur; bunlar resimdeki $10 \lambda$ ve $\lambda / 10$ onluk kademelerine yakındır.
:::

::: solution exr:svdc-jordan-wielandt
$J(A) (u_i, \pm v_i) = (\pm A v_i, A^{\mathsf T} u_i) = (\pm \sigma_i u_i, \sigma_i v_i) = \pm \sigma_i (u_i, \pm v_i)$. $j > n$ için $u_j$, $A$'nın görüntü kümesine ortogonaldir, bu yüzden $A^{\mathsf T} u_j = 0$ ve $J(A)(u_j, 0) = 0$ olur. İlk $2n$ vektör $1/\sqrt 2$ ile ölçeklendikten sonra $2n + (m - n) = m + n$ vektör ortonormaldir; yani tam bir özvektör kümesi oluştururlar. $3 \times 2$ örneğinde özdeğerler $\pm 2$, $\pm 1$ ve $0$'dır.
:::

::: solution exr:svdc-bidiag-cost
$P_k$ matrisinin uzunluğu $m - k + 1$'dir ve $k + 1, \dots, n$ sütunlarına etki eder; maliyeti $4(m - k + 1)(n - k)$ floptur. $Q_k$ matrisinin uzunluğu $n - k$'dir ve $k + 1, \dots, m$ satırlarına etki eder; maliyeti $4(m - k)(n - k)$ floptur. Baş terim düzeyinde toplam $8 \sum_{j = 0}^{n - 1} (m - j)(n - j) \approx 8 (\tfrac12 m n^{2} - \tfrac16 n^{3})$ olur; @prop:qrl-householder-cost ispatındaki gibi.
:::

::: solution exr:svdc-distance
$A + E$ tekilse $\sigma_n(A + E) = 0$ olur ve @thm:svdc-perturbation, $\lVert E \rVert_2 \ge \sigma_n$ sonucunu verir. $E = -\sigma_n u_n v_n^{\mathsf T}$ matrisinin normu $\sigma_n$'dir ve $(A + E) v_n = 0$ olur. Son olarak $\lVert A^{-1} \rVert_2 = 1/\sigma_n$.
:::

::: solution exr:svdc-stacked
Gram matrisi $A^{\mathsf T} A + \lambda^{2} I = V (\Sigma^{\mathsf T} \Sigma + \lambda^{2} I) V^{\mathsf T}$ matrisinin özdeğerleri $\sigma_i^{2} + \lambda^{2}$'dir. Dolayısıyla koşul sayısı $((\sigma_1^{2} + \lambda^{2}) / (\sigma_n^{2} + \lambda^{2}))^{1/2}$ olur. Üst üste konmuş matrisin Householder QR ayrışımı geriye doğru kararlıdır (@thm:qrl-householder-stable). $A^{\mathsf T} A$ matrisini oluşturmak koşul sayısının karesini alır ve küçük $\lambda$ için $u \sigma_1^{2}$ büyüklüğünde yuvarlama hataları ekler; bunlar $\lambda^{2}$'yi aşabilir.
:::

::: solution exr:svdc-tsvd-min
$y = V^{\mathsf T} x$ ve $c = U^{\mathsf T} b$ ile $\lVert A_k x - b \rVert^{2} = \sum_{i \le k} (\sigma_i y_i - c_i)^{2} + \sum_{i > k} c_i^{2}$ olur. En küçük yapan vektörlerde $i \le k$ için $y_i = c_i / \sigma_i$ ve $i > k$ için $y_i$ keyfidir. Böylece $x = x_k + w$ olur; burada $w$, $v_{k + 1}, \dots, v_n$ vektörlerinin gerdiği uzaydadır ve $\lVert x \rVert^{2} = \lVert x_k \rVert^{2} + \lVert w \rVert^{2}$.
:::

::: solution exr:svdc-chan
QR'nin maliyeti $2 m n^{2} - \tfrac23 n^{3}$'tür; $R$ üzerinde @alg:svdc-bidiagonalize algoritmasının maliyeti $4 n^{3} - \tfrac43 n^{3} = \tfrac83 n^{3}$'tür; toplam $2 m n^{2} + 2 n^{3}$ eder. Bu toplam, $2 m n^{2} > \tfrac{10}{3} n^{3}$, yani $m > \tfrac53 n$ olduğunda $4 m n^{2} - \tfrac43 n^{3}$'ten küçüktür. $m / n \to \infty$ iken maliyetlerin oranı $\tfrac12$'ye yaklaşır.
:::

::: solution exr:svdc-perturbation
$X = A$, $Y = E$ ve $j = 1$ ile @lem:weyl-singular, $\sigma_i(A + E) \le \sigma_i(A) + \lVert E \rVert_2$ sonucunu verir. $X = A + E$ ve $Y = -E$ ile $\sigma_i(A) \le \sigma_i(A + E) + \lVert E \rVert_2$ sonucunu verir. Özdeğerler için $A = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ ve $E = \begin{pmatrix} 0 & 0 \\ \epsilon & 0 \end{pmatrix}$ matrisleri $\pm \sqrt{\epsilon}$ özdeğerlerini verir; bunlar $\epsilon < 1$ iken $\lVert E \rVert_2 = \epsilon$'dan daha fazla kayar.
:::

::: solution exr:svdc-filter
Tam tekil değer ayrışımıyla $A^{\mathsf T} A + \lambda^{2} I = V (\Sigma^{\mathsf T} \Sigma + \lambda^{2} I) V^{\mathsf T}$ ve $A^{\mathsf T} b = V \Sigma^{\mathsf T} c$ olur. Böylece $V^{\mathsf T} x_\lambda$ vektörünün elemanları $\sigma_i c_i / (\sigma_i^{2} + \lambda^{2}) = \varphi_i c_i / \sigma_i$ olur. $\lambda \to 0$ iken $\sigma_i > 0$ için $\varphi_i \to 1$ olur ve $\sigma_i = 0$ olan terimler 0'dır. Limit $\sum_{\sigma_i > 0} (c_i / \sigma_i) v_i = A^{+} b$ olur; bu, tam sütun rankı için $x_{\mathrm{LS}}$'dir.
:::

::: solution exr:svdc-tls
$C^{\mathsf T} C v = \sigma^{2} v$ denkleminin üst bloğu, $w = (v_1, \dots, v_n)$ ile $A^{\mathsf T} A w + A^{\mathsf T} b \, v_{n + 1} = \sigma^{2} w$ olur. $-v_{n + 1}$'e bölünce $A^{\mathsf T} A x - A^{\mathsf T} b = \sigma^{2} x$ elde edilir. $A$'nın tekil değer ayrışımında $x_{\mathrm{TLS}}$ katsayıları $\sigma_i c_i / (\sigma_i^{2} - \sigma^{2})$, $x_{\mathrm{LS}}$ katsayıları $c_i / \sigma_i$'dir. $\sigma_i > \sigma \ge 0$ olduğundan birincilerin her biri mutlak değerce karşılık gelen ikinciden küçük değildir.
:::

::: solution exr:svdc-implicit-shift
$T$ matrisinin köşegen dışı elemanları $d_i f_i \ne 0$'dır, bu yüzden $T - \mu I$ indirgenmemiş ve tersinirdir. QR ayrışımında $R$ tersinirdir ve $Q = (T - \mu I) R^{-1}$ matrisi $q_{k + 1, k} \ne 0$ olan üst Hessenberg matristir. Böylece $Q^{\mathsf T} T Q = R Q + \mu I$ alt köşegeni sıfırdan farklı bir üst Hessenberg matristir ve simetriktir; dolayısıyla indirgenmemiş üç köşegenli bir matristir. $\bar B^{\mathsf T} \bar B = \bar V^{\mathsf T} T \bar V$ matrisi $\bar V e_1 = \pm Q e_1$ ile üç köşegenlidir. @eq:arn-lanczos yineleme bağıntısı gereğince, köşegen dışı elemanlar sıfırdan farklı olduğundan $Q$'nun her sütunu işaret farkıyla önceki ikisinden elde edilir. $\bar V$ sütunları da aynı bağıntıya uyar. Tümevarım $\bar V = Q D$ verir, sonra da @eq:svdc-implicit çıkar.
:::

::: solution exr:svdc-lcurve
$\sigma_i > 0$ için $\varphi_i' = d\varphi_i / d\lambda = -2 \lambda \sigma_i^{2} / (\sigma_i^{2} + \lambda^{2})^{2} < 0$ olur. @eq:svdc-lnorms içinde $\rho^{2}$ terimleri büyür ve $\eta^{2}$ terimleri küçülür; $\sigma_i > 0$ olan bir $c_i \ne 0$ varsa bu kesin biçimde olur. Sonra $d(\eta^{2}) / d\lambda = \sum 2 \varphi_i \varphi_i' c_i^{2} / \sigma_i^{2}$ ve $d(\rho^{2}) / d\lambda = -\sum 2 (1 - \varphi_i) \varphi_i' c_i^{2}$ olur. $\varphi_i / \sigma_i^{2} = 1/(\sigma_i^{2} + \lambda^{2}) = (1 - \varphi_i) / \lambda^{2}$ olduğundan oran $-1/\lambda^{2}$'dir.
:::

::: solution exr:svdc-demmel-kahan
Min-maks karakterizasyonu gereğince $\sigma_i(X Y) \le \lVert X \rVert_2 \sigma_i(Y)$ ve $\sigma_i(Y X) \le \lVert X \rVert_2 \sigma_i(Y)$ olur; bu, ilk iddiayı verir. $d_k$'yi $\alpha$ ile ölçeklemek için $D_1$ matrisinin $k, \dots, n$ satırlarına $\alpha$, $D_2$ matrisinin $k + 1, \dots, n$ sütunlarına $1/\alpha$ koyun, başka yerlere bir koyun. $f_k$'yi ölçeklemek için $D_2$ matrisinin $k + 1, \dots, n$ sütunlarına $\alpha$, $D_1$ matrisinin $k + 1, \dots, n$ satırlarına $1/\alpha$ koyun. Her ölçekleme her $\sigma_i$'yi iki yönde de en çok $\max(\lvert \alpha \rvert, 1/\lvert \alpha \rvert)$ çarpanı kadar kaydırır. $2n - 1$ ölçeklemeyi sırayla uygulayın ve çarpanları çarpın.
:::

::: solution exr:svdc-history
Stewart [@stewart1993], Beltrami'nin $A^{\mathsf T} A$ ve $A A^{\mathsf T}$ matrislerinin özvektörlerinden yararlanarak tekil değerleri farklı olan gerçek kare matrisleri ele aldığını bildirir. Jordan bağımsız olarak genel durumu, birim vektörler üzerinde $x^{\mathsf T} A y$ ifadesini en büyük yapıp deflasyon uygulayarak ele aldı. Schmidt yaklaşım teoremini 1907'de integral operatörleri için ispatladı. Eckart ve Young bunu 1936'da matrisler için yeniden buldu [@eckart1936] ve teorem onların adıyla kaldı.
:::

::: solution exr:svdc-deblur
$10^{-2}$ gürültüyle katsayılar gürültü düzeyine $10^{-4}$ gürültüden daha erken ulaşır; bu yüzden kullanılabilir terim sayısı azalır ve hatalar büyür. Sıçrama bulanık kalır, çünkü sonraki tekil vektörlere ihtiyaç duyar. İki boyutta simetrik $A$ için $B = A X A$ ve $\hat X = V F V^{\mathsf T}$ olur; burada $f_{ij} = \varphi_{ij} (u_i^{\mathsf T} B u_j) / (\sigma_i \sigma_j)$.
:::

::: solution exr:svdc-lean
`Matrix.mul_fin_two` çarpımı $3 \cdot 3 + 4 \cdot 4$ gibi dört elemanın matrisine çevirir ve `norm_num` bunları hesaplar. `Matrix.det_fin_two_of` ise $25 \cdot 25 - 20 \cdot 20 = 225$ verir.

```lean
import Mathlib

theorem svdc_gram :
    !![(3 : ℝ), 4; 0, 5] * !![(3 : ℝ), 0; 4, 5] = !![25, 20; 20, 25] ∧
      (!![(25 : ℝ), 20; 20, 25]).det = 225 := by
  constructor
  · rw [Matrix.mul_fin_two]
    norm_num
  · rw [Matrix.det_fin_two_of]
    norm_num
```
:::
