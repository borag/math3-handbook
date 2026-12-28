---
title: Alıştırmalar
source: content/C3-numerical-linear-algebra/05-singular-value-decomposition/exercises.md
source_hash: "50f31dee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:svdc-running {level=1}
$A = \begin{pmatrix} 3 & 0 \\ 4 & 5 \end{pmatrix}$ olsun.

1. $A^{\mathsf T} A$ matrisini ve özdeğerlerini hesaplayın, tekil değerlerin $3 \sqrt 5$ ve $\sqrt 5$ olduğunu gösterin.
2. $\sigma_1 \sigma_2 = \lvert \det A \rvert$ ve $\sigma_1^{2} + \sigma_2^{2} = \lVert A \rVert_F^{2}$ eşitliklerini kontrol edin.
3. @thm:svdc-perturbation gereğince, $A + E$ matrisinin tekil olması için $\lVert E \rVert_2$ ne kadar büyük olmalıdır?
:::

::: exercise exr:svdc-rank-diag {level=1}
$A = \operatorname{diag}(1, 10^{-3}, 10^{-12})$ olsun. $\tau = 10^{-8}$ için $\operatorname{rank}_\tau(A)$ değerini ve 2-normda bu rankta olan en yakın matrisi bulun. @eq:svdc-rank-gap eşitsizliği, $\lVert E \rVert_2 \le \eta$ koşulunu sağlayan her $A + E$ için aynı sayısal rankı hangi $\eta$ değerlerinde garanti eder?
:::

::: exercise exr:svdc-tik-half {level=1}
@eq:svdc-tik-filter ile verilen Tikhonov çarpanının $\sigma = \lambda$ noktasında $\tfrac12$ olduğunu gösterin. Çarpanın $0.99$ ve $0.01$ olduğu $\sigma$ değerlerini bulun ve @fig:svdc-filter içindeki resimle karşılaştırın.
:::

::: exercise exr:svdc-jordan-wielandt {level=2}
@prop:svdc-jordan-wielandt önermesini ispatlayın. Tekil değerleri 2 ve 1 olan $3 \times 2$ boyutlu bir matris için $J(A)$ matrisinin özdeğerlerini bulun.
:::

::: exercise exr:svdc-bidiag-cost {level=2}
@alg:svdc-bidiagonalize algoritmasının flop sayısını hesaplayın. $k$. adımın baş terim olarak $4(m - k + 1)(n - k) + 4(m - k)(n - k)$ flop tuttuğunu ve toplamın $4 m n^{2} - \tfrac43 n^{3}$ olduğunu gösterin.
:::

::: exercise exr:svdc-distance {level=2}
$A$ kare ve tekil olmayan bir matris olsun. $\sigma_n = \min \{ \lVert E \rVert_2 : A + E \text{ tekil} \}$ olduğunu gösterin ve bu değeri sağlayan rankı bir olan bir $E$ bulun. $\lVert A^{-1} \rVert_2^{-1}$ değerinin, en yakın tekil matrise olan uzaklık olduğu sonucuna varın.
:::

::: exercise exr:svdc-stacked {level=2}
@eq:svdc-stacked içindeki üst üste konmuş matrisin tekil değerlerinin $(\sigma_i^{2} + \lambda^{2})^{1/2}$ olduğunu gösterin ve koşul sayısını bulun. $\lambda$ küçükken üst üste konmuş matrisin Householder QR ayrışımı, $A^{\mathsf T} A + \lambda^{2} I$ matrisinin Cholesky ayrışımından neden daha iyidir?
:::

::: exercise exr:svdc-tsvd-min {level=2}
$\sigma_k > 0$ olmak üzere $x_k = \sum_{i \le k} (u_i^{\mathsf T} b / \sigma_i) v_i$ olsun. $x_k$ vektörünün $\lVert A_k x - b \rVert$ ifadesini en küçük yaptığını ve bu ifadeyi en küçük yapan diğer her vektörün $w \perp x_k$ olmak üzere $x_k + w$ biçiminde olduğunu, dolayısıyla $x_k$ vektörünün normunun en küçük olduğunu gösterin.
:::

::: exercise exr:svdc-chan {level=2}
QR ayrışımı ve ardından $R$ matrisinin iki köşegenleştirilmesinin $2 m n^{2} + 2 n^{3}$ flop tuttuğunu ve $m > \tfrac53 n$ olduğunda @alg:svdc-bidiagonalize algoritmasından daha ucuz olduğunu gösterin. $m / n \to \infty$ iken kazanç nedir?
:::

::: exercise exr:svdc-perturbation {level=3}
@thm:svdc-perturbation teoreminin ikinci bir ispatını Weyl eşitsizliğinden (@lem:weyl-singular) verin. Sonra aynı sınırın simetrik olmayan bir matrisin özdeğerleri için geçerli olmadığını, 2. mertebeden bir örnekle gösterin.
:::

::: exercise exr:svdc-filter {level=3}
@thm:svdc-filter teoremindeki $x_\lambda$ formülünün ikinci bir ispatını @prop:svdc-tikhonov-stacked önermesindeki denklemlerden verin. $A$ tam sütun rankına sahipse $\lambda \to 0$ iken $x_\lambda \to x_{\mathrm{LS}}$ olduğunu, genel durumda ise $x_\lambda \to A^{+} b$ olduğunu gösterin.
:::

::: exercise exr:svdc-tls {level=3}
@thm:svdc-tls teoreminin varsayımı altında $(A^{\mathsf T} A - \sigma_{n + 1}(C)^{2} I) x_{\mathrm{TLS}} = A^{\mathsf T} b$ olduğunu ve $\lVert x_{\mathrm{TLS}} \rVert \ge \lVert x_{\mathrm{LS}} \rVert$ olduğunu ispatlayın.
:::

::: exercise exr:svdc-implicit-shift {level=3}
@prop:svdc-implicit-shift önermesini ispatlayın. Önce $Q^{\mathsf T} T Q$ matrisinin indirgenmemiş bir üç köşegenli matris olduğunu gösterin. Sonra aynı ilk vektöre sahip iki üç köşegenli matris için, her sütunu önceki ikisinden belirleyen Bölüm 10'daki Lanczos indirgeme bağıntısını (@eq:arn-lanczos) kullanın.
:::

::: exercise exr:svdc-lcurve {level=3}
$\rho(\lambda) = \lVert A x_\lambda - b \rVert$ ve $\eta(\lambda) = \lVert x_\lambda \rVert$ olsun. @eq:svdc-lnorms eşitliğinden, $b$ vektörü $A$ matrisinin görüntü kümesine ortogonal değilse $\lambda$ büyüdükçe $\rho$ değerinin arttığını ve $\eta$ değerinin azaldığını, ayrıca $d(\eta^{2}) / d(\rho^{2}) = -1/\lambda^{2}$ olduğunu gösterin.
:::

::: exercise exr:svdc-demmel-kahan {level=4 source=demmel1990}
@thm:svdc-demmel-kahan teoremini ispatlayın. Önce köşegen $D_1$ ve $D_2$ için $\sigma_i(D_1 B D_2) \le \lVert D_1 \rVert_2 \lVert D_2 \rVert_2 \, \sigma_i(B)$ olduğunu gösterin. Sonra iki köşegenli bir matrisin bir elemanının $\alpha$ çarpanıyla değişmesini, $\lVert D_1 \rVert_2 \lVert D_2 \rVert_2 = \max(\lvert \alpha \rvert, 1/\lvert \alpha \rvert)$ olan böyle bir ölçekleme olarak yazın.
:::

::: exercise exr:svdc-history {level=4 source=stewart1993}
Beltrami ve Jordan tekil değer ayrışımını 1873 ve 1874'te buldu [@beltrami1873; @jordan1874]. Stewart'ın tarihçesini izleyerek her birinin ne ispatladığını anlatın. Schmidt'in ve Eckart ile Young'ın yaklaşım teoreminin tekil değer ayrışımıyla nasıl ilişkilendirildiğini açıklayın.
:::

::: exercise exr:svdc-deblur {level=2 compute=true}
`examples/C3/svd` paketini ya da kendi programınızı kullanın. $A$ = `Blur(128, 4)` matrisini ve bir sıçraması ile pürüzsüz bir kısmı olan kendi sinyalinizi oluşturun, sonra bağıl büyüklüğü önce $10^{-2}$, sonra $10^{-4}$ olan gürültü ekleyin.

1. Picard grafiğini çizin ve gürültünün nerede baskın çıktığını bulun.
2. En iyi kesik tekil değer ayrışımını ve L-eğrisinin köşesini bulun, hatalarını karşılaştırın.
3. İşlemi iki boyutta tekrarlayın: 48 mertebeli bir $X$ görüntüsünü $A X A^{\mathsf T}$ ile bulanıklaştırın ve $A$ matrisinin tekil değer ayrışımıyla düzeltin.
:::

::: exercise exr:svdc-lean {level=2 lean=true}
Lean'de Mathlib ile, satırları $(3, 0)$ ve $(4, 5)$ olan $A$ matrisi için $A^{\mathsf T} A$ matrisinin satırlarının $(25, 20)$ ve $(20, 25)$ olduğunu ve determinantının 225 olduğunu ispatlayın. `Matrix.mul_fin_two` ve `Matrix.det_fin_two_of` lemmaları çarpımı ve determinantı eleman eleman yazar, gerisini `norm_num` yapar.

```lean
import Mathlib

theorem svdc_gram :
    !![(3 : ℝ), 4; 0, 5] * !![(3 : ℝ), 0; 4, 5] = !![25, 20; 20, 25] ∧
      (!![(25 : ℝ), 20; 20, 25]).det = 225 := by
  sorry
```
:::

::: lean exr:svdc-lean
:::

## Konuşalım

- Sayısal rank bir toleransa bağlıdır. Onu kim seçmeli: program mı, kullanıcı mı, yoksa verinin kaynağı mı?
- L-eğrisinin köşesi gürültü hakkında bilgi gerektirmez. Ona ne zaman güvenirsiniz, ne zaman gürültü düzeyinin bir kestirimini tercih edersiniz?
- Toplam en küçük kareler her sütunun gürültülü olduğunu varsayar. Bunun doğru olduğu bir uydurma ve yanlış olduğu bir uydurma söyleyin.
