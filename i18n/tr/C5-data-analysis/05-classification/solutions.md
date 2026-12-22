---
title: "Çözümler"
source: content/C5-data-analysis/05-classification/solutions.md
source_hash: "7cd7966d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:clf-opening
1. 400 eğitim tümöründe 37 hata yapar, yani bunların $363 / 400 = 0.9075$'inde doğrudur. Test kümesinde $156 / 169 = 0.923$'ünde doğrudur.
2. Her kötü huylu tümöre iyi huylu der, dolayısıyla 59 hata yapar; bu 0.349'luk bir orandır.
3. Test kümesi üzerinde seçilen bir eşik test kümesine uydurulmuş olur. O zaman test hatası bir eğitim hatasıdır ve yeni tümörler için iyimserdir.
:::

::: answer chk:clf-bayes
1. $x = 1.4236$'da iki $\pi_k f_k(x)$ terimi eşittir, dolayısıyla $p(x) = 1/2$'dir. $x = 0$'da $p(0) = 0.3 e^{-2} / (0.7 + 0.3 e^{-2}) = 0.0548$'dir.
2. $p_k(x)$'lerin toplamı 1'dir, dolayısıyla en büyüğü en az $1/K$'dir. Bu yüzden $R^* = 1 - E[\max_k p_k(X)] \le 1 - 1/K$ olur.
3. $c_0 = 3 c_1$ ile eşik $c_0 / (c_0 + c_1) = 3/4$'tür.
:::

::: answer chk:clf-lda
1. Her sınıf çifti bir doğru üzerinde eşit kalır. Genel olarak sınırlar, bir noktadan çıkan üç yarım doğrudur. Üç ortalama bir doğru üzerindeyse sınırlar en çok iki paralel doğrudur (ortadaki sınıf hiçbir zaman en olası değilse bir tane).
2. İki ortalama 20 sayı, iki kovaryans matrisi $2 \cdot 55 = 110$ sayı, bir önsel olasılık 1 sayı verir: toplam 131. LDA için $20 + 55 + 1 = 76$ gerekir.
3. $w^T B w$ de $w^T S_W w$ de $c^2$ ile çarpılır. Demek ki $w_1$'in yalnızca yönü belirlidir, uzunluğu ise $w_1^T S_W w_1 = 1$ gibi bir seçimdir.
:::

::: answer chk:clf-logistic
1. Bahis oranı $0.8 / 0.2 = 4$, log bahis oranı $\log 4 = 1.386$'dır.
2. Sınıflar $\ell$'ye yalnızca $\beta$'ya göre doğrusal olan $y_i \eta_i$ terimleriyle girer. Bunların ikinci türevleri 0'dır.
3. Evet. Satırları $(1, 1)$, $(1, 2)$, $(1, 3)$ olan matrisin sütun rankı tamdır. Ayıran bir $b$, $b_0 + b_1 \le 0$, $b_0 + 2 b_1 \ge 0$ ve $b_0 + 3 b_1 \le 0$ koşullarını sağlardı. Birincisi ve üçüncüsü $b_0 + 2 b_1 \le 0$ verir, dolayısıyla $b_0 + 2 b_1 = 0$'dır. O zaman $b_0 + b_1 = -b_1 \le 0$ ve $b_0 + 3 b_1 = b_1 \le 0$ olur, dolayısıyla $b_1 = 0$ ve $b_0 = 0$'dır. Hiçbir $b \ne 0$ ayırmaz ve @thm:clf-logistic-existence uygulanır.
:::

::: answer chk:clf-irls
1. $p_i = 1/2$ ve $w_i = 1/4$'tür, dolayısıyla $z_i = 0 + (1 - 1/2) / (1/4) = 2$ olur.
2. Ayıran bir yön boyunca her $p_i$ $y_i$'ye yakınsar; bu yüzden $|\beta|$ büyürken $X^T (y - p)$ gradyanı 0'a yakınsar. Test, herhangi bir maksimumdan uzakta küçük bir gradyan görür, çünkü hiçbir maksimum yoktur.
3. Her elemanın payını ve paydasını $e^{-c}$ ile çarpın.
:::

::: answer chk:clf-knn
1. Her eğitim noktasının kendisine uzaklığı 0, öteki noktalara uzaklığı pozitiftir. Bu yüzden kendi en yakın komşusudur ve kendi sınıfını alır.
2. Her nokta eğitim kümesinin çoğunluk sınıfını alır; bir eşitliği en yakın noktanın sınıfı bozar.
3. $0.05$ ile $2 \cdot 0.05 \cdot 0.95 = 0.095$ arası.
:::

::: answer chk:clf-roc
1. Eğri $(0, 0)$'dan yukarı $(0, 1)$'e ve oradan yatay olarak $(1, 1)$'e gider; AUC 1'dir.
2. $e^s$ fonksiyonu artandır; bu yüzden ancak ve ancak $s_i > c$ ise $e^{s_i} > e^c$ olur ve skorların sırası ile eşitlikleri değişmez. $(F, T)$ noktaları aynıdır.
3. Her noktaya pozitif denir. Duyarlılık 1, özgüllük 0'dır.
:::

## Alıştırmalar

::: solution exr:clf-bayes-1d
Önsel olasılıklar eşitken $f_1(x) > f_0(x)$ olduğunda, yani $(x - b)^2 < (x - a)^2$, yani $x > m = (a + b)/2$ olduğunda sınıf 1 kazanır. Bir sınıf 0 noktası $m$'yi aştığında yanılınır; bunun olasılığı $1 - \Phi((m - a)/s) = \Phi(-(b - a)/(2 s))$'dir. Bir sınıf 1 noktası $m$'nin altında olduğunda yanılınır; bunun olasılığı aynıdır. Her birinin ağırlığı $1/2$ olduğundan $R^* = \Phi(-(b - a)/(2 s))$'dir.
:::

::: solution exr:clf-logit
Logitler $\log (1/9) = -2.197$, $0$ ve $\log 99 = 4.595$'tir. $t = \log (p / (1 - p))$ ile $\sigma(t) = 1 / (1 + (1 - p)/p) = p$ olur. Son olarak $1 - \sigma(t) = e^{-t} / (1 + e^{-t}) = 1 / (e^t + 1) = \sigma(-t)$'dir.
:::

::: solution exr:clf-sens-spec
Duyarlılık $56 / 59 = 0.949$, özgüllük $100 / 110 = 0.909$ ve hata oranı $13 / 169 = 0.077$'dir. İyi huylu tümörü olan bir hasta özgüllüğü önemser: böyle 110 hastanın 10'u yanlış alarm alır.
:::

::: hint exr:clf-penguins-two
İki gaga ölçümü de bulunan 151 Adelie ve 68 Chinstrap pengueni vardır. Önce iki ölçümü standartlaştırın. IRLS durulmazsa iki sınıfın ayrılmış olup olmadığını @thm:clf-logistic-existence ile test edin.
:::

::: solution exr:clf-cost-matrix
@thm:clf-bayes-optimal ispatındaki gibi, $g$'nin beklenen maliyeti $\int \sum_k C_{k g(x)} \, p_k(x) f(x) \, dx$'tir. Her $x$'te integrand, $g(x)$ $l$ üzerinden $\sum_k C_{kl} \, p_k(x)$'i minimize ettiğinde en küçüktür. $K = 2$ için $c_0 = C_{01}$ ve $c_1 = C_{10}$ koyun. Sınıf 1 demenin maliyeti $c_0 (1 - p(x))$, sınıf 0 demenin maliyeti $c_1 p(x)$'tir; dolayısıyla $p(x) > c_0 / (c_0 + c_1)$ olduğunda sınıf 1 kazanır.
:::

::: solution exr:clf-concave
Log-olabilirlik $\beta$'ya yalnızca $X \beta$ üzerinden bağlıdır. Bir $v \ne 0$ için $X v = 0$ ise her $t$ için $\ell(\beta + t v) = \ell(\beta)$'dır; dolayısıyla $\ell$ bir doğru üzerinde sabittir ve kesin içbükey değildir. @eq:clf-loglik toplamının her terimi $\eta_i$'ye göre kesin içbükeydir, dolayısıyla $\eta \mapsto \ell$, $\eta = X \beta$'ya göre kesin içbükeydir. $\hat\beta$ bir maksimum noktasıysa her maksimum noktası için $X \beta = X \hat\beta$ aynıdır ve maksimum noktaları $\hat\beta + \ker X$ kümesidir.
:::

::: solution exr:clf-softmax-hessian
$i$ noktasının terimi $\ell_i = \eta_{i y_i} - \log \sum_l e^{\eta_{il}}$'dir. Bunun $\eta_{ik}$'ye göre türevi $\mathbf{1}\{y_i = k\} - p_{ik}$'dir ve $\partial p_{ik} / \partial \eta_{il} = p_{ik} (\delta_{kl} - p_{il})$'dir. $\partial \eta_{ik} / \partial \beta_k = x_i$ olduğundan zincir kuralı gradyanı ve blokları verir. $v = (v_1, \dots, v_K)$ için $a_k = x_i^T v_k$ koyun. $i$ noktası $-v^T \nabla^2 \ell \, v$'ye şu miktarı ekler:
$$ \sum_{k, l} a_k \, p_{ik} (\delta_{kl} - p_{il}) \, a_l = \sum_k p_{ik} a_k^2 - \Big( \sum_k p_{ik} a_k \Big)^2 , $$
bu, $P(Y = k) = p_{ik}$ olduğunda $a_Y$'nin varyansıdır. En az 0'dır. Matris biçiminde $\operatorname{diag}(p) - p p^T = E[e_Y e_Y^T] - E[e_Y] E[e_Y]^T$, $e_Y$'nin kovaryans matrisidir.
:::

::: solution exr:clf-first-step-midpoint
En küçük kareler sabit terimi $a = \bar r - \gamma^T \bar x$'tir. Burada $\bar r = 4 n_1 / n - 2 = 0$ ve $\bar x = (\hat\mu_0 + \hat\mu_1) / 2$'dir. Dolayısıyla ilk adım, $\gamma^T \big( x - \frac12 (\hat\mu_0 + \hat\mu_1) \big) > 0$ olduğunda sınıf 1 der. @prop:clf-first-step ve $S_W = (n - 2) \hat\Sigma$ gereğince eğimler, $c' > 0$ olmak üzere $\gamma = c' \hat\Sigma^{-1} d$'dir. Demek ki kural, $w = \hat\Sigma^{-1} d$ ile $w^T x - \frac12 (\hat\mu_1 + \hat\mu_0)^T w > 0$'dır. Bu, büyüklükler eşitken $\log (\hat\pi_1 / \hat\pi_0)$ terimi 0 olan @eq:clf-lda-odds içindeki LDA kuralıdır.
:::

::: solution exr:clf-auc-small
Azalan sırayla gruplar 0.9 (pozitif), 0.8 (pozitif), 0.7 (negatif), 0.6 (iki pozitif ve bir negatif), 0.3 (pozitif), 0.2 ve 0.1'dir (negatifler); $n_1 = 5$ ve $n_0 = 4$'tür. Eğri yukarı $(0, 0.4)$'e, yatay olarak $(0.25, 0.4)$'e, çapraz olarak $(0.5, 0.8)$'e, yukarı $(0.5, 1)$'e ve yatay olarak $(1, 1)$'e gider. Alanlar $0.1 + 0.15 + 0.25 + 0.25 = 0.75$'tir. İkililerle, pozitifler $4, 4, 2.5, 2.5, 2$ negatifi geçer; toplam 15'tir ve $15 / 20 = 0.75$ olur.
:::

::: hint exr:clf-digits-k
1-NN, 3-NN ve 5-NN hataları 7, 9 ve 9'dur. Kenardaki birçok piksel hemen hemen her zaman 0'dır. Standartlaştırmak bunları küçük bir standart sapmaya böler ve oradaki küçük bir gürültü o zaman rakamın çizgileri kadar önem kazanır.
:::

::: hint exr:clf-ridge-path
$\lambda = 0.1$, 1 ve 10 için IRLS 11, 9 ve 8 adım alır ve her uyum 2 test hatası yapar. $\lambda$ 0'a doğru azaldıkça $|\beta|$ sınırsız büyür, çünkü sınıflar ayrılmıştır.
:::

::: solution exr:clf-lean-sigmoid
Mathlib'de bu özdeşlik `Real.sigmoid_neg` adıyla vardır.

```lean
import Mathlib.Analysis.SpecialFunctions.Sigmoid

theorem clf_sigmoid_neg (x : ℝ) : Real.sigmoid (-x) = 1 - Real.sigmoid x :=
  Real.sigmoid_neg x
```
:::

::: hint exr:clf-tumour-four
10 ortalamayla test hataları 9, 10, 12 ve 12'dir. 30 ölçümün hepsiyle LDA 7, QDA 8 ve cezalı lojistik model 2 hata yapar.
:::

::: solution exr:clf-excess-risk
@thm:clf-bayes-optimal ispatı gereğince $1 - R(g) = E[p_{g(X)}(X)]$'tir, dolayısıyla $R(g) - R^* = E[p_{g^*(X)}(X) - p_{g(X)}(X)]$ olur. $g = g^*$ olan yerde fark 0'dır. Farklı oldukları yerde $\max(p, 1 - p) - \min(p, 1 - p) = |2 p - 1|$'dir. İkinci iddia için $g(x) \ne g^*(x)$ olduğunu varsayalım. O zaman $p(x)$ ve $\hat p(x)$, $1/2$'nin zıt taraflarındadır ya da biri ona eşittir; dolayısıyla $|2 p - 1| = 2 |p - \tfrac12| \le 2 |p - \hat p|$ olur.
:::

::: solution exr:clf-fisher-nearest-mean
$w_j = L^{-T} v_j$ ile $w_j^T S_W w_j = v_j^T v_j = 1$ ve $\sum_j w_j w_j^T = L^{-T} \big( \sum_j v_j v_j^T \big) L^{-1} = L^{-T} L^{-1} = S_W^{-1}$ olur. $\lambda_j = 0$ ise $0 = w_j^T B w_j = \sum_k n_k (w_j^T (\hat\mu_k - \bar x))^2$'dir, dolayısıyla her $k$ için $w_j^T \hat\mu_k = w_j^T \bar x$ olur. Önsel olasılıklar eşitken LDA şunu minimize eder:
$$ (x - \hat\mu_k)^T \hat\Sigma^{-1} (x - \hat\mu_k) = (n - K) \sum_j \big( w_j^T x - w_j^T \hat\mu_k \big)^2 . $$
$\lambda_j = 0$ olan terimler $k$'ye bağlı değildir. En çok $K - 1$ özdeğer pozitiftir, dolayısıyla kararı ilk $K - 1$ koordinat verir.
:::

::: solution exr:clf-separation-limits
Tasarım satırları $(1, -1)$, $(1, 0)$, $(1, 0)$, $(1, 1)$'dir. $b = (0, 1)$ vektörü sınıf 0'da $x_i^T b = -1, 0$, sınıf 1'de $0, 1$ verir; dolayısıyla ayırır ve $x = 0$ olan iki noktada eşitlik vardır. $x = 0$'daki iki noktanın $\eta = \beta_0$ değeri aynıdır ve her sınıfta biri vardır; dolayısıyla terimlerinin toplamı $\log \sigma(\beta_0) + \log (1 - \sigma(\beta_0)) \le -2 \log 2$'dir. Bu yüzden $\ell \le -2 \log 2$ olur. $\beta = (0, t)$ boyunca öteki iki terim 0'a, toplam ise $-2 \log 2$'ye yakınsar. @thm:clf-logistic-existence gereğince maksimum noktası yoktur. Hiçbir $b$ tam olarak ayırmaz: $x = 0$ olan iki nokta, sınıf 0 için $b_0 < 0$, sınıf 1 için $b_0 > 0$ gerektirir. $b$ ile tam ayrılmada her $-\log (1 + e^{-t s_i x_i^T b})$ terimi $t \to \infty$ iken 0'a yakınsar ve her zaman $\ell < 0$'dır; dolayısıyla $\sup \ell = 0$ olur.
:::

::: solution exr:clf-auc-ranks
Bir skorun rankı, ondan küçük skorların sayısı ile $(t + 1)/2$'nin toplamıdır; burada $t$, kendisi de dahil, ona eşit skorları sayar. Bir $i$ pozitifi için bu sayıları negatifler ve pozitifler olarak ayırın. Negatifler $N_i = \#\{\text{altındaki negatifler}\} + \frac12 \#\{\text{eşit negatifler}\}$ verir ve $N_i$'lerin toplamı, @eq:clf-auc içindeki $n_0 n_1 \cdot \mathrm{AUC}$ ikili sayısıdır. Pozitifler, $i$'nin yalnızca pozitifler içindeki rankını verir ve bu rankların toplamı $n_1 (n_1 + 1)/2$'dir.
:::

::: solution exr:clf-cover-hart
$m = \min(p, 1 - p) \le 1/2$ olsun; böylece $R^* = E[m]$ ve $2 p (1 - p) = 2 m (1 - m)$ olur. $1 - m \ge 1/2$ olduğundan $2 m (1 - m) \ge m$'dir; bu, $R^* \le R_{\mathrm{NN}}$ verir. $m \mapsto 2 m (1 - m)$ fonksiyonu içbükeydir, dolayısıyla Jensen eşitsizliği $E[2 m (1 - m)] \le 2 E[m] (1 - E[m])$ verir. $K$ sınıf için $r = 1 - \max_k p_k$ olsun, böylece $R^* = E[r]$ olur. Öteki $K - 1$ sonsalın toplamı $r$'dir, dolayısıyla Cauchy-Schwarz eşitsizliği gereğince karelerinin toplamı en az $r^2 / (K - 1)$'dir. O zaman $1 - \sum_k p_k^2 \le 1 - (1 - r)^2 - r^2 / (K - 1) = 2 r - K r^2 / (K - 1)$ olur. Bu, $r$'ye göre içbükeydir ve Jensen eşitsizliği $R_{\mathrm{NN}} \le R^* (2 - K R^* / (K - 1))$ verir.
:::

::: solution exr:clf-albert-anderson
$n \times r$ boyutlu bir $X_1$ matrisinin sütunları, $X$'in sütun uzayının bir tabanı olsun. Her $X \beta$, tek bir $\gamma$ için $X_1 \gamma$'ya eşittir ve $\ell(\beta)$ yalnızca $\gamma$'ya bağlıdır. $X b \ne 0$ olan bir $b$, ancak ve ancak $X_1 \gamma = X b$ olan $\gamma \ne 0$, $X_1$ için ayırıyorsa ayırır. $X_1$'in sütun rankı tam olduğundan @thm:clf-logistic-existence ona uygulanır. Teorem, ancak ve ancak böyle bir $b$ yoksa bir $\hat\gamma$ maksimum noktası verir ve $\hat\gamma$ tektir. O zaman $\ell$'nin maksimum noktaları $X \beta = X_1 \hat\gamma$ olan $\beta$'lar, yani $\hat\beta + \ker X$ kümesidir.
:::
