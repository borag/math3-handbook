---
title: Sayısal rank ve düşük ranklı yaklaşım
source: content/C3-numerical-linear-algebra/05-singular-value-decomposition/05-svdc-rank.md
source_hash: "6bdad851"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılış kısmı tek bir matris için makul üç rank buldu. Tekil değer ayrışımı bunu bir toleransla tanıma dönüştürür.

::: definition def:svdc-numerical-rank (Sayısal rank)
$A$, tekil değerleri $\sigma_1 \ge \sigma_2 \ge \dots$ olan gerçek bir $m \times n$ matris olsun ve $\tau \ge 0$ olsun. $A$ matrisinin $\tau$ toleransı için **sayısal rank** (numerical rank), $\sigma_i > \tau$ koşulunu sağlayan tekil değerlerin sayısı olan $\operatorname{rank}_\tau(A)$ sayısıdır.
:::

::: lean def:svdc-numerical-rank
:::

$\tau = 0$ için bu sayı rankın kendisidir. Eckart ve Young teoremi (@thm:eckart-young) gereğince, 2-normda rankı en çok $k$ olan en yakın matrisin uzaklığı $\sigma_{k + 1}$'dir. Dolayısıyla $\operatorname{rank}_\tau(A)$, $\lVert A - B \rVert_2 \le \tau$ koşulunu sağlayan $B$ matrislerinin ranklarının en küçüğüdür. @exr:svdc-distance alıştırması $k = n - 1$ durumunu ispatlar.

Tolerans, $A$'daki belirsizliğe uygun olmalıdır. Elemanlar çift duyarlıkla yapılmış bir hesaptan geliyorsa olağan seçim $\tau = \max(m, n)\, \varepsilon_{\mathrm{mach}} \sigma_1$'dir. Elemanlar birkaç basamak duyarlıkla ölçülmüşse $\tau$, ölçüm hatasının büyüklüğüdür.

Sayısal rank ancak kararlıysa yararlıdır ve @thm:svdc-perturbation bunun ne zaman olduğunu söyler. $\lVert E \rVert_2 \le \eta$ olsun ve şu koşullar sağlansın:
$$ \sigma_k(A) > \tau + \eta , \qquad \sigma_{k + 1}(A) < \tau - \eta . $$ {#eq:svdc-rank-gap}
O zaman $\sigma_k(A + E) > \tau$ ve $\sigma_{k + 1}(A + E) < \tau$ olur, dolayısıyla böyle her $E$ için $\operatorname{rank}_\tau(A + E) = k$ olur. Tekil değerlerin $\tau$ çevresinde belirsizlikten daha geniş bir boşluğu varsa rank iyi tanımlıdır. @fig:svdc-opening içindeki resimde böyle bir boşluk yoktur: $10^{-14}$ ile $10^{-2}$ arasındaki her tolerans diziyi bir yerden keser. O zaman sayısal rank $\tau$'ya bağlıdır.

## Kesik tekil değer ayrışımı

Tekil değer ayrışımını rankı bir olan $n$ matrisin toplamı olarak yazın ve ilk $k$ tanesini tutun:
$$ A_k = \sum_{i = 1}^{k} \sigma_i u_i v_i^{\mathsf T} = U_k \Sigma_k V_k^{\mathsf T} . $$ {#eq:svdc-ak}
Bu, $k$ ranklı **kesik tekil değer ayrışımı**dır (truncated SVD). $A$ için standart **düşük ranklı yaklaşım**dır (low-rank approximation). $mn$ sayı yerine $k(m + n + 1)$ sayı ister ve bir vektörle çarpmayı $O(k(m + n))$ flop ile yapar.

::: proposition prop:svdc-truncated-error (Kesik tekil değer ayrışımının hatası) {lean="none: the optimality part is the Eckart-Young theorem, which needs the minimax characterization of the singular values, and Mathlib has no SVD of a rectangular matrix"}
$0 \le k < \min(m, n)$ için
$$ \lVert A - A_k \rVert_2 = \sigma_{k + 1} , \qquad \lVert A - A_k \rVert_F = \Bigl( \sum_{j > k} \sigma_j^{2} \Bigr)^{1/2} , $$ {#eq:svdc-ak-error}
olur ve rankı en çok $k$ olan hiçbir matris, bu iki normun hiçbirinde $A$'ya daha yakın değildir.
:::

::: proof
$A - A_k = \sum_{j > k} \sigma_j u_j v_j^{\mathsf T}$ farkında $u_j$ ve $v_j$ ortonormaldir. Bu yüzden bu toplam, $\sigma_{k + 1} \ge \sigma_{k + 2} \ge \dots$ tekil değerleriyle farkın bir tekil değer ayrışımıdır. @thm:norm-sigma gereğince 2-normu en büyük tekil değer olan $\sigma_{k + 1}$'dir, Frobenius normu da kareler toplamının köküdür. Rankı en çok $k$ olan hiçbir matrisin daha iyi olmadığı @thm:eckart-young ile gösterilir.
:::

@fig:svdc-image içindeki resim, bir disk, bir çapraz çubuk ve bir kare içeren bir görüntünün kesik tekil değer ayrışımını gösterir. Görüntünün rankı 25'tir ve tekil değerleri başta hızla düşer: $\sigma_2 / \sigma_1 = 0.39$, $\sigma_6 / \sigma_1 = 0.14$ ve $\sigma_{21} / \sigma_1 = 0.027$. 5 ranklı yaklaşım diski ve kareyi gösterir. Ancak bir sütun profili ile bir satır profilinin çarpımından çok uzak olan çapraz çubuk bulanıklaşır ve çevresinde dalgalanmalar görünür. 20 ranklı yaklaşım görüntüye yakındır.

::: figure fig:svdc-image {fig=c3-svdc-image width=0.95}
Program tarafından çizilen $48 \times 48$ boyutlu bir görüntü (gölgeli bir zemin üzerinde bir disk, çapraz bir çubuk ve bir kare) ve onun 1, 5 ve 20 ranklı kesik tekil değer ayrışımları. $\lVert A - A_k \rVert_F / \lVert A \rVert_F$ bağıl hataları 0.50, 0.23 ve 0.039'dur. Her biri, @eq:svdc-ak-error içindeki kuyruk toplamının kökünün $\lVert A \rVert_F$'ye bölünmesine eşittir.
:::

## Rastgele tekil değer ayrışımı

Büyük bir matris için tam tekil değer ayrışımı $O(mn^{2})$ flop tutar. Yalnızca ilk $k$ terim isteniyorsa bu çok fazladır. A2 (@sec:nla-randomized), $A$'nın sütun uzayını birkaç rastgele $A \omega$ örneğinden buldu. İşi sonra küçük bir matrisin tekil değer ayrışımı bitirir. Bu, **rastgele tekil değer ayrışımı**dır (randomized SVD) [@halko2011].

::: algorithm alg:svdc-randomized (Rastgele tekil değer ayrışımı)
1. elemanları bağımsız standart normal olan $n \times \ell$ boyutlu bir $\Omega$ matrisi çekin; $\ell = k + p$
2. $Q \leftarrow$ $A \Omega$ sütunlarının bir ortonormal tabanı
3. $q$ kez yineleyin: $Q \leftarrow$ $A \, (A^{\mathsf T} Q \text{ matrisinin bir ortonormal tabanı})$ matrisinin bir ortonormal tabanı
4. $C \leftarrow Q^{\mathsf T} A$, $\ell \times n$ boyutlu bir matris
5. $C = \tilde U \Sigma V^{\mathsf T}$ tekil değer ayrışımını @alg:svdc-bidiagonalize ve @alg:svdc-golub-reinsch ile hesaplayın
6. $Q \tilde U$ ve $V$ matrislerinin ilk $k$ sütununu ve $\sigma_1, \dots, \sigma_k$ değerlerini döndürün
:::

$A$ ile çarpımlar her geçişte $O(mn\ell)$ flop tutar. 3. satır, $A$'yı $\sigma_j^{2q + 1}$ tekil değerli $(A A^{\mathsf T})^{q} A$ ile değiştiren $q$ kuvvet adımı yapar. Aradaki ortonormal tabanlar, küçük yönlerin yuvarlama yüzünden kaybolmasını önler. Sonuç, $Q Q^{\mathsf T} A$ matrisinin kesik tekil değer ayrışımıdır. Bu yüzden 2-normdaki hatası en çok $\lVert A - Q Q^{\mathsf T} A \rVert_2 + \sigma_{k + 1}(Q Q^{\mathsf T} A) \le \lVert A - Q Q^{\mathsf T} A \rVert_2 + \sigma_{k + 1}$ olur ve rastgele seçimin denetlediği terim birinci terimdir.

::: proposition prop:svdc-randomized (Halko, Martinsson ve Tropp) {lean="none: the mean over a Gaussian random matrix needs the moments of Gaussian matrices and of their pseudoinverses, which Mathlib does not have"}
$k \ge 2$ ve $p \ge 2$ olsun, $k + p \le \min(m, n)$ olsun ve $Q$, @alg:svdc-randomized algoritmasının 1. ve 2. satırlarından gelsin. O zaman $\Omega$ üzerinden ortalama şu eşitsizliği sağlar:
$$ \mathbb{E} \, \lVert A - Q Q^{\mathsf T} A \rVert_F \le \Bigl( 1 + \frac{k}{p - 1} \Bigr)^{1/2} \Bigl( \sum_{j > k} \sigma_j^{2} \Bigr)^{1/2} . $$ {#eq:svdc-hmt}
:::

Bu, [@halko2011] kaynağındaki Teorem 10.5'tir. Spektral norm biçimi, A2'deki @eq:nla-halko eşitsizliğidir. Frobenius normunda en iyi $k$ ranklı hata ikinci çarpandır, dolayısıyla $p = k + 1$ ile ortalama hata en iyinin en çok $\sqrt 2$ katıdır. `TestRandomized` testi, A2'deki matrisi alır: boyutu $200 \times 150$, $\sigma_j = 0.85^{j - 1}$ ve $k = 10$, $p = 5$. 10 ranklı sonucun spektral hatası kuvvet adımı olmadan $1.18 \sigma_{11}$, bir kuvvet adımıyla $1.001 \sigma_{11}$'dir.

::: check chk:svdc-rank
1. $\sigma(A) = (5, 2, 10^{-3}, 10^{-9})$ ve $\tau = 10^{-6}$ için $\operatorname{rank}_\tau(A)$ kaçtır? $A$, $\lVert E \rVert_2 = 10^{-7}$ olan bir $E$ ile pertürbe edilirse bu değişir mi?
2. $1000 \times 800$ boyutlu bir matrisin 10 ranklı kesik tekil değer ayrışımı kaç sayı ister?
3. @fig:svdc-image içindeki matris için $\lVert A - A_5 \rVert_2$ değeri tekil değerler cinsinden nedir?
:::
