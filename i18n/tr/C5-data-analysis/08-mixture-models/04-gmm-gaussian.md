---
title: "Gauss karışımları için EM"
source: content/C5-data-analysis/08-mixture-models/04-gmm-gaussian.md
source_hash: "54f7dd1f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Gauss karışımı için E adımı @eq:gmm-responsibility ile verilen Bayes formülüdür ve M adımının da kapalı bir biçimi vardır.

## M adımı

M adımı, $\gamma_{ij} \ge 0$ ve $\sum_j \gamma_{ij} = 1$ olan sabit $\gamma_{ij}$ sorumlulukları için @eq:gmm-q-mixture fonksiyonunu maksimize eder; $N_j = \sum_i \gamma_{ij}$'dir, dolayısıyla $N_1 + \dots + N_k = n$ olur.

::: theorem thm:gmm-m-step (Bir Gauss karışımının M adımı) {lean="none: this library has only the formula for the weights, not for the means and the covariances"}
Bütün $j$'ler için $N_j > 0$ olsun ve şunları koyun:
$$ \hat\pi_j = \frac{N_j}{n} , \qquad \hat\mu_j = \frac{1}{N_j} \sum_{i=1}^{n} \gamma_{ij} x_i , \qquad \hat\Sigma_j = \frac{1}{N_j} \sum_{i=1}^{n} \gamma_{ij} (x_i - \hat\mu_j)(x_i - \hat\mu_j)^{\mathsf T} . $$ {#eq:gmm-m-step}
Her $\hat\Sigma_j$ pozitif tanımlıysa $\hat\theta$, @eq:gmm-q-mixture fonksiyonunun tek maksimum noktasıdır.
:::

::: proof
@eq:gmm-q-mixture fonksiyonu, yalnızca ağırlıklara bağlı olan $\sum_j N_j \log \pi_j$ ile her bileşen için bir $Q_j(\mu_j, \Sigma_j) = \sum_i \gamma_{ij} \log f(x_i; \mu_j, \Sigma_j)$ teriminin toplamıdır. Üç parçanın hepsi, $u > 0$ için $\log u \le u - 1$ eşitsizliğini kullanır; eşitlik yalnızca $u = 1$'de sağlanır.

Ağırlıklar. $\pi_1, \dots, \pi_k > 0$ sayılarının toplamı 1 olsun. O zaman
$$ \sum_j N_j \log \pi_j - \sum_j N_j \log \hat\pi_j = \sum_j N_j \log \frac{\pi_j}{\hat\pi_j} \le \sum_j N_j \Big( \frac{\pi_j}{\hat\pi_j} - 1 \Big) = n \sum_j \pi_j - n = 0 , $$
çünkü $N_j / \hat\pi_j = n$'dir. Eşitlik bütün $j$'ler için $\pi_j = \hat\pi_j$ olmasını gerektirir.

Ortalamalar. $j$'yi ve pozitif tanımlı bir $\Sigma$'yı sabitleyin ve $A = \Sigma^{-1}$ koyun. $\sum_i \gamma_{ij} (x_i - \hat\mu_j) = 0$ olduğundan $x_i - \mu = (x_i - \hat\mu_j) + (\hat\mu_j - \mu)$ yazıp açmak şunu verir:
$$ \sum_i \gamma_{ij} (x_i - \mu)^{\mathsf T} A (x_i - \mu) = \sum_i \gamma_{ij} (x_i - \hat\mu_j)^{\mathsf T} A (x_i - \hat\mu_j) + N_j (\hat\mu_j - \mu)^{\mathsf T} A (\hat\mu_j - \mu) . $$
Son terim, $\mu = \hat\mu_j$ olmadıkça pozitiftir. Demek ki her $\Sigma$ için $Q_j(\mu, \Sigma)$, $\mu = \hat\mu_j$'de en büyüktür.

Kovaryanslar. $\mu = \hat\mu_j$'de $S = \hat\Sigma_j$ yazın. Kuadratik form bir [[trace|iz]]dir, $\sum_i \gamma_{ij} (x_i - \hat\mu_j)^{\mathsf T} \Sigma^{-1} (x_i - \hat\mu_j) = N_j \operatorname{tr}(\Sigma^{-1} S)$, dolayısıyla
$$ Q_j(\hat\mu_j, \Sigma) = -\frac{N_j}{2} \big( g(\Sigma) + p \log(2\pi) \big) , \qquad g(\Sigma) = \log\det\Sigma + \operatorname{tr}(\Sigma^{-1} S) . $$
$\Sigma \ne S$ için $g(\Sigma) > g(S)$ olduğunu gösteririz. $B = S^{1/2} \Sigma^{-1} S^{1/2}$ olsun; bu, özdeğerleri $\lambda_1, \dots, \lambda_p > 0$ olan simetrik, pozitif tanımlı bir matristir. O zaman $\operatorname{tr} B = \operatorname{tr}(\Sigma^{-1} S)$ ve $\det B = \det S / \det \Sigma$'dır, dolayısıyla
$$ g(\Sigma) - g(S) = \operatorname{tr} B - \log\det B - p = \sum_{l=1}^{p} (\lambda_l - \log \lambda_l - 1) \ge 0 . $$
Eşitlik bütün $l$'ler için $\lambda_l = 1$, yani $B = I$, yani $\Sigma = S$ olmasını gerektirir.
:::

Her $\gamma_{ij}$ 0 ya da 1 olduğunda M adımı, her kümenin örneklem ortalamasını ve $N_j$ böleniyle [[sample-covariance|örneklem kovaryansı]]nı verir.

$p + 1$'den az sayıda farklı nokta üzerindeki bir bileşenin $\hat\Sigma_j$ matrisi tekildir. Alt eşik bununla başa çıkar: M adımından sonra $\hat\Sigma_j = U \Lambda U^{\mathsf T}$ yazar ve $\varepsilon$'un altındaki her özdeğeri $\varepsilon$'a yükseltiriz. @exr:gmm-m-step-calculus ayrıca, bu matrisin bütün özdeğerleri en az $\varepsilon$ olan kovaryanslar üzerinde $Q_j$'yi maksimize ettiğini gösterir; dolayısıyla @thm:gmm-em-ascent hâlâ geçerlidir.

## Algoritma

Yoğunluklar alttan taşabilir. Bu yüzden E adımı, $\Sigma_j$'nin [[cholesky-factorization|Cholesky çarpanı]]ndan elde edilen $a_{ij} = \log \pi_j + \log f(x_i; \mu_j, \Sigma_j)$'yi, önce en büyük $a_{ij}$ dışarı alınarak hesaplanan $\ell_i = \log \sum_j e^{a_{ij}}$ [[log-sum-exp|log-sum-exp]] değerini ve $\gamma_{ij} = e^{a_{ij} - \ell_i}$'yi kullanır.

::: algorithm alg:gmm-em (Bir Gauss karışımı için EM)
1. girdi: $x_1, \dots, x_n$ noktaları, bir $\theta_0$ başlangıcı, $\varepsilon$ alt eşiği, bir $\tau$ toleransı ve adımlar için bir $T$ sınırı
2. E adımı: $\theta_0$'dan $\gamma_{ij}$'yi ve $\ell_0 = \ell(\theta_0)$'ı log-sum-exp ile hesaplayın
3. $t = 1, \dots, T$ için:
4. | M adımı: @eq:gmm-m-step ile $\hat\pi_j$, $\hat\mu_j$ ve $\hat\Sigma_j$'yi hesaplayın ve her $\hat\Sigma_j$'nin $\varepsilon$'un altındaki her özdeğerini $\varepsilon$'a yükseltin
5. | E adımı: yeni $\hat\theta$ parametrelerinden $\gamma_{ij}$'yi ve $\ell_t = \ell(\hat\theta)$'yı log-sum-exp ile hesaplayın
6. | $\ell_t - \ell_{t-1} < \tau$ ise: $\hat\theta$ ve $\gamma$'yı döndürün
7. $\hat\theta$ ve $\gamma$'yı döndürün
:::

Go programının döngüsü:

```go file=examples/C5/mixture/mixture.go region=gmm-em
m := m0
gamma, ll := EStep(X, m)
trace := []float64{ll}
for t := 1; t <= iters; t++ {
    m = MStep(X, gamma, floor) // the M step
    gamma, ll = EStep(X, m)    // the E step, which also gives the log-likelihood
    trace = append(trace, ll)
    if ll-trace[t-1] < tol {
        return m, trace, t
    }
}
```

Her adımın maliyeti $O(nkp^2 + kp^3)$ işlemdir. Paket, k-ortalamalar++ tohumlamasından (@alg:kmc-plusplus) gelen ortalamalarla, her biri bütün verinin kovaryansına eşit olan kovaryanslarla ve eşit ağırlıklarla başlar.

## İki boyutta Old Faithful

Süresi ölçülmüş 221 püskürme $x_i \in \mathbb{R}^2$ noktalarını verir: püskürmeden önceki bekleme süresi ve püskürmenin süresi, dakika cinsinden.

@fig:gmm-steps, $k = 2$ ile $(50, 5.45)$ ve $(70, 3.70)$ ortalamalarından başlayan bir çalıştırmayı izler.

::: figure fig:gmm-steps {fig=c5-gmm-steps width=0.95}
Old Faithful'un süresi ölçülmüş 221 püskürmesi üzerinde $k = 2$ ile EM; püskürme süresine karşı bekleme süresi, dakika cinsinden. Dört panel, başlangıcı ve 3, 10 ve 21 adımdan sonraki uyumu gösterir; $\ell$ sırasıyla $-1262.39$, $-1108.49$, $-1054.88$ ve $-1046.39$'dur. Her elips, bir bileşenin kovaryansı için, onun ortalamasından Mahalanobis uzaklığı 2 olan noktaların kümesidir. İki renk, her paneldeki uyumun sert kümelerini gösterir. Başlangıçtaki elipsler çerçevenin dışına taşar.
:::

Uydurulan bileşenler şunlardır:
$$ \pi_1 = 0.3706 , \quad \mu_1 = (83.98, 1.97) , \qquad \pi_2 = 0.6294 , \quad \mu_2 = (65.20, 4.38) . $$
Birinci bileşen, uzun bekleme sürelerinden sonra gelen kısa püskürmeleri tutar. İkincisi, herhangi bir uzunluktaki bekleme sürelerinden sonra gelen uzun püskürmeleri tutar.

@fig:gmm-responsibilities içindeki resimde hiçbir noktanın 0.1 ile 0.9 arasında bir sorumluluğu yoktur ve sert kümelerde 82 ve 139 püskürme vardır. Doğru üzerindeki bekleme sürelerinde 299 noktanın 19'u belirsizdi: çeşitleri ayıran, püskürme süresidir.

::: figure fig:gmm-responsibilities {fig=c5-gmm-responsibilities width=0.95}
Süresi ölçülmüş 221 püskürmeye $k = 2$ bileşenin iki uyumu, Mahalanobis uzaklığı 2 olan elipslerle. Her nokta, birinci bileşenin, yani ortalama bekleme süresi daha uzun olanın, o nokta için sorumluluğuna göre tonlanmıştır. Solda: 20 çalıştırmanın en iyisi, $\ell = -1046.39$. Sağda: 20 çalıştırmanın 7'sinin ulaştığı, $\ell = -1094.62$ olan bir yerel maksimum. Püskürmeleri bekleme süresine göre böler; ortalamaları $(82.01, 2.85)$ ve $(55.63, 4.55)$'tir.
:::

::: check chk:gmm-gaussian
1. Doğru üzerindeki üç noktanın 1. bileşen için sorumlulukları 1, 0.5 ve 0, değerleri 0, 2 ve 4'tür. $N_1$ ve $\hat\mu_1$ nedir?
2. E adımı $\log \sum_j e^{a_{ij}}$'yi neden önce en büyük $a_{ij}$'yi dışarı alarak hesaplar?
3. @thm:gmm-m-step ispatında, maksimumda bütün özdeğerleri 1'e eşit olan matris hangisidir?
:::
