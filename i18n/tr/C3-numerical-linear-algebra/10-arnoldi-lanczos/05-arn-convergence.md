---
title: Uç özdeğerlere yakınsama
source: content/C3-numerical-linear-algebra/10-arnoldi-lanczos/05-arn-convergence.md
source_hash: "cb2b8fb2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:arn-minimal ile verilen polinom bakış açısı, en büyük ve en küçük Ritz değerlerinin neden ilk yakınsadığını açıklar. Bu kısımda $A$ simetriktir, özdeğerleri $\lambda_1 > \lambda_2 \ge \dots \ge \lambda_n$ ve ortonormal özvektörleri $u_1, \dots, u_n$'dir. Başlangıç vektörü $c_1 \ne 0$ olan bir birim vektör $v_1 = \sum_i c_i u_i$'dir. $\phi_1$, $v_1$ ile $u_1$ arasındaki açıdır, yani
$$ \tan^{2} \phi_1 = \frac{\sum_{i \ge 2} c_i^{2}}{c_1^{2}} . $$
$k$. adımın Ritz değerlerini $\theta_1 \ge \theta_2 \ge \dots \ge \theta_k$ biçiminde sıralarız.

## Kaniel ve Paige sınırı

En büyük Ritz değeri, $T_k$ matrisinin en büyük özdeğeridir. Bir boyutlu Courant-Fischer teoremine (@thm:man-courant-fischer) göre bu değer, $s^{\mathsf T} T_k s / s^{\mathsf T} s$ Rayleigh bölümünün maksimumudur. $y = V_k s$ alınca bu bölüm $y^{\mathsf T} A y / y^{\mathsf T} y$ olur ve $y$, $\mathcal{K}_k$ üzerinde dolaşır. Böylece
$$ \theta_1 = \max_{y \in \mathcal{K}_k, \, y \ne 0} \frac{y^{\mathsf T} A y}{y^{\mathsf T} y} = \max_{\deg p \le k - 1} \frac{v_1^{\mathsf T} p(A) A \, p(A) v_1}{v_1^{\mathsf T} p(A)^{2} v_1} . $$ {#eq:arn-theta-max}
Her $p$ polinomu $\theta_1$ için bir alt sınır verir. Kuvvet yöntemi $p(t) = t^{k - 1}$ polinomunu kullanır. Bir Chebyshev polinomu çok daha iyi sonuç verir.

::: theorem thm:arn-kaniel-paige (Kaniel ve Paige) {lean="none: the proof needs the Courant-Fischer characterization of the largest Ritz value over the Krylov space, and Mathlib has no minimax characterization of the eigenvalues"}
$\lambda_2 > \lambda_n$ olsun. Çöküş olmadan yapılan $k$ Lanczos adımından sonra
$$ 0 \le \lambda_1 - \theta_1 \le (\lambda_1 - \lambda_n) \left( \frac{\tan \phi_1}{C_{k - 1}(1 + 2 \gamma)} \right)^{2} , \qquad \gamma = \frac{\lambda_1 - \lambda_2}{\lambda_2 - \lambda_n} , $$ {#eq:arn-kaniel-paige}
olur. Burada $C_{k - 1} = T_{k - 1}$, $k - 1$ dereceli Chebyshev polinomudur (@def:bap-chebyshev-t). $T_k$ Lanczos matrisi olduğu için adı değiştirilmiştir.
:::

::: proof
Ritz değerleri $[\lambda_n, \lambda_1]$ aralığındadır, bu yüzden $\lambda_1 - \theta_1 \ge 0$ olur. $p$, $p(\lambda_1) \ne 0$ olan ve derecesi en çok $k - 1$ olan bir polinom, $y = p(A) v_1$ olsun. O zaman $y^{\mathsf T} y = \sum_i c_i^{2} p(\lambda_i)^{2}$ ve $y^{\mathsf T} A y = \sum_i c_i^{2} p(\lambda_i)^{2} \lambda_i$ olur, dolayısıyla
$$ \lambda_1 - \frac{y^{\mathsf T} A y}{y^{\mathsf T} y} = \frac{\sum_{i \ge 2} c_i^{2} p(\lambda_i)^{2} (\lambda_1 - \lambda_i)}{\sum_{i} c_i^{2} p(\lambda_i)^{2}} \le (\lambda_1 - \lambda_n) \frac{\sum_{i \ge 2} c_i^{2} p(\lambda_i)^{2}}{c_1^{2} p(\lambda_1)^{2}} \le (\lambda_1 - \lambda_n) \tan^{2} \phi_1 \max_{i \ge 2} \frac{p(\lambda_i)^{2}}{p(\lambda_1)^{2}} . $$
@eq:arn-theta-max ile sol taraf en az $\lambda_1 - \theta_1$ kadardır. Şimdi şu polinomu alalım:
$$ p(t) = C_{k - 1} \Bigl( 1 + 2 \, \frac{t - \lambda_2}{\lambda_2 - \lambda_n} \Bigr) . $$
$t \mapsto 1 + 2 (t - \lambda_2)/(\lambda_2 - \lambda_n)$ dönüşümü $[\lambda_n, \lambda_2]$ aralığını $[-1, 1]$ üzerine gönderir ve bu aralıkta $\lvert C_{k - 1} \rvert \le 1$ olur. Böylece $i \ge 2$ için $\lvert p(\lambda_i) \rvert \le 1$ olur. Ayrıca $p(\lambda_1) = C_{k - 1}(1 + 2 \gamma) \ge 1$ olduğundan bu değer sıfır değildir.
:::

Sınırın daha basit bir biçimi vardır. @eq:bap-chebyshev-outside ile $x \ge 1$ için $C_m(x) \ge \frac{1}{2} \bigl( x + \sqrt{x^{2} - 1} \bigr)^{m}$ olur. $x = 1 + 2 \gamma$ için $x^{2} - 1 = 4 \gamma (1 + \gamma)$ olur ve şu eşitlik bulunur:
$$ x + \sqrt{x^{2} - 1} = 1 + 2 \gamma + 2 \sqrt{\gamma (1 + \gamma)} = \bigl( \sqrt{\gamma} + \sqrt{1 + \gamma} \bigr)^{2} . $$
Böylece
$$ \lambda_1 - \theta_1 \le 4 (\lambda_1 - \lambda_n) \tan^{2} \phi_1 \, \bigl( \sqrt{\gamma} + \sqrt{1 + \gamma} \bigr)^{-4(k - 1)} . $$ {#eq:arn-kp-rate}
Hata her adımda en az $\rho = (\sqrt{\gamma} + \sqrt{1 + \gamma})^{-4}$ çarpanıyla azalır. Küçük $\gamma$ için bu çarpan $1 - 4 \sqrt{\gamma}$'ya yakındır. Kuvvet yöntemi $p(t) = t^{k - 1}$ seçimidir. Pozitif tanımlı $A$ için aynı hesap ona adım başına $(\lambda_2 / \lambda_1)^{2}$ çarpanını verir. Aralık küçükse kuvvet yöntemine $1 - \lambda_2 / \lambda_1$ girer, Lanczos'a ise bunun karekökü girer. Eşlenik gradyan yöntemi de en dik iniş yöntemine göre aynı kazancı sağlar.

## Bir örnek

$A = \operatorname{diag}(1, 2, \dots, 100)$ olsun ve $v_1$'in elemanları eşit olsun. O zaman $\gamma = 1/98$, $\tan^{2} \phi_1 = 99$, Lanczos çarpanı $\rho = 0.668$ olur ve kuvvet yönteminin çarpanı $0.99^{2} = 0.9801$'dir. 30 çarpımdan sonra kuvvet yöntemi $\lambda_1 = 100$'ün 1.22 altındadır. @fig:arn-kaniel-paige, Lanczos hatasını @eq:arn-kaniel-paige sınırıyla karşılaştırıyor. $k = 30$ için hata $6.4 \cdot 10^{-4}$, sınır 0.33'tür; burada $C_{29}(1 + 2/98) = 173.44$ olur. $k = 40$ için hata $7.2 \cdot 10^{-7}$, sınır $5.8 \cdot 10^{-3}$'tür.

::: figure fig:arn-kaniel-paige {fig=c3-arn-kaniel-paige width=0.85}
$A = \operatorname{diag}(1, \dots, 100)$ ve elemanları eşit olan $v_1$ için $k$ Lanczos adımının en büyük Ritz değerinin $\lambda_1 - \theta_1$ hatası (noktalar) ile $\gamma = 1/98$ ve $\tan^{2} \phi_1 = 99$ için @eq:arn-kaniel-paige sınırı (eğri), logaritmik ölçekte. $k = 20$ ile $k = 40$ arasında hata adım başına 0.57 çarpanıyla, sınır 0.67 çarpanıyla azalır.
:::

Hata sınırdan daha hızlı azalır ve hızı $k$ ile artar. $\theta_2$, $\lambda_2$'ye yaklaşınca Lanczos polinomu oraya bir kök koyar ve spektrumun geri kalanında bağıl aralık büyür. Bölüm 12 aynı etkiyle eşlenik gradyan yönteminde karşılaşır.

## Uçlar neden önce gelir

Sınır, $\lambda_1 - \lambda_2$ aralığının geri kalanın $\lambda_2 - \lambda_n$ yayılımına oranına bağlıdır. @fig:arn-opening içindeki matris için $\gamma = 3.6 \cdot 10^{-4}$ ve $\rho = 0.927$ olur. Bu yüzden Ritz değerinin $\lambda_1$'i $\lambda_2$'den ayırması için çok adım gerekir. 8 civarındaki özdeğer öbeğine çok daha erken ulaşır ve 30 adımdan sonraki 0.0126 hatası, spektrumun 8 olan genişliğine göre küçüktür.

Diğer Ritz değerleri için Saad [@saad1980] aynı biçimde bir sınır ispatladı. $\lambda_j$ için polinom, $(t - \theta_1) \cdots (t - \theta_{j - 1})$ ile $k - j$ dereceli bir Chebyshev polinomunun çarpımıdır ve aralık $\gamma_j = (\lambda_j - \lambda_{j + 1})/(\lambda_{j + 1} - \lambda_n)$ olur. Spektrumun ortasındaki bir özdeğer için $j$ büyüktür ve iki yanda yakın özdeğerler vardır, bu yüzden sınır pek bir şey söylemez. Tek bir noktada büyük, iki yanında küçük olan bir polinomun derecesi yüksek olmalıdır. En küçük özdeğerler $-A$'nın en büyük özdeğerleridir ve $\gamma = (\lambda_{n - 1} - \lambda_n)/(\lambda_1 - \lambda_{n - 1})$ ile aynı sınıra uyarlar.

::: check chk:arn-convergence
1. $A = \operatorname{diag}(1, \dots, 100)$ için en küçük özdeğerde $\gamma$ ve @eq:arn-kp-rate içindeki $\rho$ hızı nedir?
2. Her adımdan sonra neden $\theta_1 \ge v_1^{\mathsf T} A v_1$ olur?
3. $v_1 \perp u_1$ ise kesin aritmetikte $\theta_1$ hangi özdeğere yaklaşır?
:::
