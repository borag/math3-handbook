---
title: "Alıştırmalar"
source: content/C5-data-analysis/05-classification/exercises.md
source_hash: "d458d121"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:clf-bayes-1d {level=1}
Sınıf 0 normal ve beklenen değeri $a$, sınıf 1 normal ve beklenen değeri $b > a$ olsun; ikisinin de varyansı $s^2$, önsel olasılıkları eşit olsun. Bayes sınıflandırıcısını bulun ve $R^* = \Phi(-(b - a) / (2 s))$ olduğunu gösterin.
:::

::: exercise exr:clf-logit {level=1}
$p = 0.1$, $0.5$ ve $0.99$'un $\log (p / (1 - p))$ logitini bulun. Logitin, $\sigma$ lojistik fonksiyonunun tersi olduğunu ve $\sigma(-t) = 1 - \sigma(t)$ olduğunu gösterin.
:::

::: exercise exr:clf-sens-spec {level=1}
@sec:clf-opening kısmındaki karışıklık matrisinden eşik kuralının duyarlılığını, özgüllüğünü ve hata oranını bulun. İyi huylu tümörü olan bir hasta en çok hangi sayıyı önemserdi?
:::

::: exercise exr:clf-penguins-two {level=1 compute=true}
Adelie ve Chinstrap penguenlerini ve bunların gaga uzunluğu ile gaga derinliğini tutun. LDA'yı ve lojistik modeli uydurun, iki sınırı noktaların üzerine çizin ve her birinin eğitim hatalarını sayın.
:::

::: exercise exr:clf-cost-matrix {level=2}
$C_{kk} = 0$ olmak üzere, sınıf $l$ denen bir $k$ sınıfı noktasının maliyeti $C_{kl} \ge 0$ olsun. En küçük beklenen maliyete, $x$'e $\sum_k C_{kl} \, p_k(x)$'i minimize eden bir $l$ sınıfı diyerek ulaşıldığını gösterin. Bunun $K = 2$ için @prop:clf-cost-threshold önermesini verdiğini gösterin.
:::

::: exercise exr:clf-concave {level=2}
@prop:clf-concave önermesindeki karşıtı ispatlayın: $X$'in sütun rankı tam değilse $\ell$ kesin içbükey değildir. O zaman maksimum noktaları, eğer varsa, nasıl görünür?
:::

::: exercise exr:clf-softmax-hessian {level=2}
@prop:clf-softmax-hessian önermesini ispatlayın. Yarı tanımlılık için, bir nokta için $\operatorname{diag}(p) - p p^T$ matrisinin, $P(Y = k) = p_k$ olan rastgele bir $e_Y$ birim vektörünün kovaryans matrisi olduğunu gösterin.
:::

::: exercise exr:clf-first-step-midpoint {level=2}
@prop:clf-first-step önermesinde iki sınıfın büyüklükleri eşit, $n_0 = n_1$ olsun. $\beta = 0$'dan atılan ilk IRLS adımının kuralının $x$'e ancak ve ancak LDA sınıf 1 dediğinde sınıf 1 dediğini gösterin.
:::

::: exercise exr:clf-auc-small {level=2}
Beş pozitifin skorları 0.9, 0.8, 0.6, 0.6, 0.3, dört negatifin skorları 0.7, 0.6, 0.2, 0.1'dir. ROC eğrisini çizin ve AUC'yi hem @alg:clf-roc ile hem de ikilileri sayarak bulun.
:::

::: exercise exr:clf-digits-k {level=2 compute=true}
Rakamlarda, @sec:clf-irls kısmındaki ayırmayla, $k = 1, \dots, 15$ için k-NN'nin test hatalarını bulun. Sonra her pikseli, sabit olan pikselleri dışarıda bırakarak, eğitim ortalamaları ve standart sapmalarıyla standartlaştırın ve yineleyin. Standartlaştırmak burada neden yardımcı olmaz?
:::

::: exercise exr:clf-ridge-path {level=2 compute=true}
@eq:clf-ridge ile verilen cezalı lojistik modeli, eğitim tümörlerinin 30 ölçümünün hepsine $\lambda = 10^{-3}, 10^{-2}, \dots, 10^{2}$ için uydurun. $|\beta|$'yı, IRLS adımlarının sayısını ve test hatalarını $\lambda$'ya karşı çizin.
:::

::: exercise exr:clf-lean-sigmoid {level=2 lean=true}
Lojistik fonksiyonun $\sigma(-x) = 1 - \sigma(x)$ eşitliğini sağladığını Lean'de, Mathlib ile ispatlayın. Mathlib `Real.sigmoid x = (1 + exp (-x))⁻¹` tanımını kullanır.

```lean
import Mathlib.Analysis.SpecialFunctions.Sigmoid

theorem clf_sigmoid_neg (x : ℝ) : Real.sigmoid (-x) = 1 - Real.sigmoid x := by
  sorry
```
:::

::: lean exr:clf-lean-sigmoid
:::

::: exercise exr:clf-tumour-four {level=2 compute=true}
10 ortalama ölçümle ve @sec:clf-opening kısmındaki ayırmayla LDA'nın, QDA'nın, lojistik modelin ve 5-NN'nin test hatalarını hesaplayın. Sonra bunu 30 ölçümün hepsiyle, lojistik modele $\lambda = 1$ cezasıyla, yineleyin.
:::

::: exercise exr:clf-excess-risk {level=3}
İki sınıf için, her $g$ sınıflandırıcısının $R(g) - R^* = E\big[ |2 p(X) - 1| \, \mathbf{1}\{g(X) \ne g^*(X)\} \big]$ eşitliğini sağladığını gösterin. $\hat p$, $p$'yi kestiriyorsa ve $g$, $\hat p > 1/2$ olduğunda sınıf 1 diyorsa $R(g) - R^* \le 2 E |\hat p(X) - p(X)|$ olduğu sonucunu çıkarın.
:::

::: exercise exr:clf-fisher-nearest-mean {level=3}
@thm:clf-fisher teoremindeki yönleri $w_j^T S_W w_j = 1$ olacak biçimde ölçekleyin. $S_W^{-1} = \sum_j w_j w_j^T$ olduğunu ve $\lambda_j = 0$ olduğunda $w_j^T \hat\mu_k$'nin bütün $k$'ler için aynı olduğunu gösterin. Önsel olasılıklar eşitken LDA'nın $x$'e, ilk $K - 1$ diskriminant koordinatında ortalaması en yakın olan sınıfı atadığı sonucunu çıkarın.
:::

::: exercise exr:clf-separation-limits {level=3}
Bir doğru üzerindeki dört noktanın, bir sabit terimle, $x = -1$ ve $x = 0$ olanları sınıf 0'da, $x = 0$ ve $x = 1$ olanları sınıf 1'dedir. Ayrılmanın yarı tam olduğunu ve $\sup \ell = -2 \log 2$ değerine ulaşılmadığını gösterin. Tam ayrılmada $\sup \ell = 0$ olduğunu gösterin.
:::

::: exercise exr:clf-auc-ranks {level=3}
$n$ skorun hepsine, eşit skorlara ranklarının ortalamasını vererek, en küçükten en büyüğe rank verin ve $S_1$ pozitiflerin ranklarının toplamı olsun. AUC'nin $\big( S_1 - n_1 (n_1 + 1) / 2 \big) / (n_0 n_1)$'e eşit olduğunu gösterin.
:::

::: exercise exr:clf-cover-hart {level=4 source=cover1967}
@prop:clf-cover-hart önermesindeki $R_{\mathrm{NN}} = E[2 p(X)(1 - p(X))]$ limitini varsayın. $R^* \le R_{\mathrm{NN}} \le 2 R^* (1 - R^*)$ sınırlarını Jensen eşitsizliğiyle ispatlayın. $K$ sınıf için limit $E[1 - \sum_k p_k(X)^2]$'dir; $R_{\mathrm{NN}} \le R^* (2 - K R^* / (K - 1))$ olduğunu ispatlayın.
:::

::: exercise exr:clf-albert-anderson {level=4 source=albert1984}
@thm:clf-logistic-existence teoremindeki rank koşulunu kaldırın. $\ell$'nin ancak ve ancak $X b \ne 0$ olan hiçbir $b$ sınıfları ayırmıyorsa bir maksimum noktası olduğunu ve maksimum noktalarının o zaman bir $\hat\beta + \ker X$ kümesi oluşturduğunu gösterin.
:::

## Konuşalım

- Tümörler için bir sınıflandırıcı 169 tümörde 9 hata yapıyor. Ona güvenmeden önce hangi tür hata yaptığını bilmek ister miydiniz?
- Lojistik model bir olasılık verir. Bir doktor, 0.3 kötü huylu olma olasılığını bir hastaya nasıl açıklamalıdır?
- Tümörler 1990'larda tek bir hastaneden gelmiştir. Sınıflandırıcı bugün başka bir hastanenin tümörlerinde kullanılırsa ne değişebilir?
