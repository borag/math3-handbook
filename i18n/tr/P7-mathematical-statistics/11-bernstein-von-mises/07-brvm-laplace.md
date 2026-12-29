---
title: Laplace yöntemi ve modellerin karşılaştırılması
source: content/P7-mathematical-statistics/11-bernstein-von-mises/07-brvm-laplace.md
source_hash: "d5d1321a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:brvm-posterior paydasındaki $\int L_n \, d\pi$ sayısı, modelin önseliyle birlikte *marjinal olabilirliği*dir. Bir Bayes faktörü (@def:conj-bayes-factor) böyle iki sayının oranıdır. $\ell_n = \ln L_n$ ve $J_n(\theta) = - P_n \dot s_\theta$ yazarız, dolayısıyla $-n J_n(\theta)$, $\ell_n$'nin ikinci türevlerinin matrisidir.

::: theorem thm:brvm-laplace (Marjinal olabilirlik için Laplace yöntemi) {lean="none: not in Mathlib"}
Veri $P_{\theta_0}$'dan gelsin ve şunları varsayın:

1. $s_\theta = \nabla_\theta \ln p_\theta$ skoru, $V = I = I(\theta_0)$ ile $\theta_0$'da klasik koşulları (@def:mzes-classical) sağlar;
2. $\theta_0$ çevresindeki bir yuvarda önselin, $\theta_0$'da sürekli olan ve $\pi(\theta_0) > 0$ koşulunu sağlayan bir yoğunluğu vardır;
3. $1$'e giden bir olasılıkla $\ell_n$ fonksiyonu en büyük değerini ölçülebilir bir $\hat\theta_n$ noktasında alır. Her küçük $\delta > 0$ için öyle bir $\eta > 0$ vardır ki, yine $1$'e giden bir olasılıkla, şu sağlanır:
$$ \ell_n(\theta) \le \ell_n(\hat\theta_n) - n \eta \qquad \text{eğer } \lvert \theta - \theta_0 \rvert \ge \delta . $$ {#eq:brvm-peak}

O zaman şu geçerlidir:
$$ \int_\Theta L_n \, d\pi = \Big( \frac{2\pi}{n} \Big)^{k/2} \, \frac{L_n(\hat\theta_n) \, \pi(\hat\theta_n)}{\sqrt{\det I}} \, ( 1 + o_P(1) ) . $$ {#eq:brvm-laplace}
:::

Son çarpanı olmadan sağ taraf **marjinal olabilirliğin Laplace yaklaşımı**dır (Laplace approximation of the evidence) (@fig:brvm-laplace). Uygulamada $I$'nın yerini $J_n(\hat\theta_n)$ alır; @eq:brvm-curvature gereğince buna izin vardır.

::: proof
3\. koşul gereğince olasılıkta $\hat\theta_n \to \theta_0$ olur. $0 < \tau < \frac12$ olsun. Simetrik matrisler için, $B - A$'nın negatif özdeğeri yoksa $A \le B$ yazarız.

*$\theta_0$'ın yakınında.* $q_\delta$, $\lvert \dot s_\theta - \dot s_{\theta_0} \rvert$'nin $\lvert \theta - \theta_0 \rvert \le \delta$ üzerindeki supremumu olsun. Baskın yakınsaklıkla $\delta \to 0$ iken $E q_\delta \to 0$ olur ve bu yuvarda $\lvert J_n(\theta) - J_n(\theta_0) \rvert \le P_n q_\delta$'dır. Büyük sayılar yasası gereğince, $1$'e giden bir olasılıkla şunu sağlayan bir $\delta$ vardır:
$$ (1 - \tau) I \le J_n(\theta) \le (1 + \tau) I \qquad \text{şunların hepsi için: } \lvert \theta - \theta_0 \rvert \le \delta . $$ {#eq:brvm-curvature}
$\delta$'yı, yuvarda $\lvert \pi(\theta) - \pi(\theta_0) \rvert \le \tau \pi(\theta_0)$ da olacak kadar küçük seçeriz. $\hat\theta_n$, yarıçapı yuvarınkinin yarısı olan iç yuvarda olsun. Orada $\ell_n$'nin gradyanı $0$'dır. Bu yüzden Taylor formülü, yuvardaki bütün $\theta$'lar için şunu verir:
$$ \begin{gathered} \ell_n(\theta) = \ell_n(\hat\theta_n) - \frac n2 (\theta - \hat\theta_n)^{\mathsf T} \tilde J \, (\theta - \hat\theta_n) , \\ (1 - \tau) I \le \tilde J \le (1 + \tau) I . \end{gathered} $$ {#eq:brvm-taylor}
Burada $\tilde J$, $J_n$ matrislerinin $\hat\theta_n$'den $\theta$'ya giden doğru parçası üzerindeki ağırlıklı bir ortalamasıdır.

*İki sınır.* $c_n = (2\pi/n)^{k/2} (\det I)^{-1/2} = \int e^{-\frac n2 u^{\mathsf T} I u} \, du$ olsun. @eq:brvm-taylor ve @eq:brvm-peak gereğince şu sağlanır:
$$ \frac{1}{L_n(\hat\theta_n)} \int_\Theta L_n \, d\pi \le (1 + \tau) \, \pi(\theta_0) \, (1 - \tau)^{-k/2} c_n + e^{-n\eta} . $$
Yuvar, $\lvert \theta - \hat\theta_n \rvert \le \frac\delta2$ olan bütün $\theta$'ları içerir. Demek ki sol taraf en az şudur:
$$ (1 - \tau) \, \pi(\theta_0) \int_{\lvert u \rvert \le \delta/2} e^{-\frac n2 (1 + \tau) u^{\mathsf T} I u} \, du = (1 - \tau) \, \pi(\theta_0) \, (1 + \tau)^{-k/2} c_n \, (1 + o(1)) . $$
$e^{-n\eta}/c_n \to 0$ olduğundan ve $\tau$ istediğimiz kadar küçük olabildiğinden, sol tarafın $\pi(\theta_0) c_n$'ye bölümü olasılıkta $1$'e gider. Ayrıca $\pi(\hat\theta_n) \to \pi(\theta_0)$ olur.
:::

*Koşul 3.* Doğal parametresiyle bir üstel ailede olduğu gibi $\Theta$ dışbükey ve $\ell_n$ içbükey olsun. @prop:mzes-roots gereğince skorun $\theta_0$'a yakınsayan bir $\hat\theta_n$ sıfırı vardır. @eq:brvm-taylor gereğince $\ell_n$, $\lvert \theta - \hat\theta_n \rvert = \frac\delta2$ küresi üzerinde, $\lambda$, $I$'nın en küçük özdeğeri olmak üzere, tepesinin en az $\frac n4 \lambda (\frac\delta2)^2$ kadar altındadır. İçbükey bir fonksiyon kürenin dışında daha da azalır. Demek ki @eq:brvm-peak, $\eta = \lambda \delta^2/16$ ile geçerlidir. Kompakt bir $\Theta$ ve birebir bir model için, $\ln (p_\theta/p_{\theta_0})$ oradaki koşulları sağlıyorsa, @thm:mzes-wald teoreminin ispatındaki örtme düşüncesi bunu verir.

::: figure fig:brvm-laplace {fig=p7-brvm-laplace width=0.98 panels=2}
Bir paranın en büyük değerine bölünmüş olabilirliği (düz) ve Laplace yönteminin normal eğrisi (kesikli). (a) $10$ atışta $3$ tura. Kesikli eğrinin altındaki alan ötekinin $1.066$ katıdır. (b) $100$ atışta $36$ tura; oran $1.007$'dir.
:::

## Bir parametrenin bedeli

$M_0$ ve $M_1$, önselleri olan ve parametre kümeleri $\Theta_j \subseteq \mathbb{R}^{k_j}$, $k_0 < k_1$ olan modeller olsun. Bir $g \colon \Theta_0 \to \Theta_1$ dönüşümü için $M_0$'ın $\beta$'daki yoğunluğu $M_1$'in $g(\beta)$'daki yoğunluğu ise $M_0$, $M_1$'in *içindedir*. $\hat\ell_j$, $\ell_n$'nin $M_j$ üzerindeki supremumu olsun ve $B_{10}$, $M_1$'in marjinal olabilirliğinin $M_0$'ınkine bölümü olsun. $k_0 = 0$ için $M_0$ modeli, $\theta_1 \in \Theta_1$ olmak üzere tek bir $P_{\theta_1}$ dağılımıdır; marjinal olabilirliği $L_n(\theta_1)$'dir ve $g(\Theta_0) = \{ \theta_1 \}$'dir.

::: corollary cor:brvm-bic (Schwarz ölçütü) {lean="none: rests on thm:brvm-laplace"}
$M_0$, $M_1$'in içinde olsun ve $M_1$, $\theta_0 \in \Theta_1$ gerçek parametresinde @thm:brvm-laplace teoreminin koşullarını sağlasın.

1. $M_0$'ın bu koşulları sağladığı bir $\beta_0$ noktası için $\theta_0 = g(\beta_0)$ olsun ya da $k_0 = 0$ ve $\theta_1 = \theta_0$ olsun. O zaman $\hat\ell_1 - \hat\ell_0 = O_P(1)$'dir ve şu sağlanır:
$$ \ln B_{10} = \hat\ell_1 - \hat\ell_0 - \frac{k_1 - k_0}{2} \ln n + O_P(1) . $$ {#eq:brvm-bic}
Demek ki olasılıkta $B_{10} \to 0$ olur.
2. $\theta_0$'ın $g(\Theta_0)$ kümesine uzaklığı pozitif olsun. O zaman öyle bir $\eta > 0$ vardır ki $1$'e giden bir olasılıkla $\ln B_{10} \ge \frac{n \eta}{2}$ ve $\hat\ell_1 - \hat\ell_0 \ge n\eta$ olur.
:::

::: proof
@eq:brvm-laplace gereğince $M_1$'in marjinal olabilirliğinin logaritması $\hat\ell_1 - \frac{k_1}{2} \ln n + O_P(1)$'dir.

*Madde 1.* Aynısı $M_0$ için de geçerlidir ve fark @eq:brvm-bic eşitliğidir. $\hat\ell_1 \ge \hat\ell_0 \ge \ell_n(\theta_0)$'dır. $\theta = \theta_0$ ile @eq:brvm-taylor gereğince $\hat\ell_1 - \ell_n(\theta_0)$ farkı, $1$'e giden bir olasılıkla, en çok $n (\hat\theta_n - \theta_0)^{\mathsf T} I (\hat\theta_n - \theta_0)$'dır. @thm:mzes-asymptotic-normal gereğince bu $O_P(1)$'dir.

*Madde 2.* $\delta > 0$, en çok bu uzaklık kadar ve 3. koşul onun için geçerli olacak kadar küçük olsun. @eq:brvm-peak gereğince $1$'e giden bir olasılıkla $\hat\ell_0 \le \hat\ell_1 - n \eta$ olur. $M_0$'ın marjinal olabilirliği en çok $e^{\hat\ell_0}$'dır, dolayısıyla $\ln B_{10} \ge n \eta - \frac{k_1}{2} \ln n + O_P(1)$ olur.
:::

*Schwarz ölçütü*, $\hat\ell_j - \frac{k_j}{2} \ln n$'si en büyük olan modeli alır. Sonucun koşulları altında, iç içe iki modelden doğru olanı $1$'e giden bir olasılıkla alır. Gideon Schwarz onu Bayes çözümünün baş kısmı olarak buldu [@schwarz1978].

::: example ex:brvm-coin-evidence ($100$ atışta $36$ tura)
$M_0$ hilesiz para olsun ve $M_1$'in önseli düzgün olsun. $M_1$'in marjinal olabilirliği $\int_0^1 \theta^{36} (1 - \theta)^{64} \, d\theta$'dır; bu bir beta fonksiyonudur. Bu, $\ln B_{10} = 1.8481$ verir. $I$ yerine $J_n(\hat\theta_n) = \frac{1}{0.36 \cdot 0.64}$ ile Laplace yöntemi $1.8553$ verir. Ölçüt $1.6703$ verir, çünkü $\frac12 \ln \frac{2\pi}{J_n}$ sabitini atar.

$\frac12$ önsel olasılıkları için hilesiz paranın sonsal olasılığı $1/(1 + e^{1.8481}) = 0.1361$'dir. Kesin iki yönlü p-değeri $0.0066$'dır.
:::

::: check chk:brvm-laplace
1. @eq:brvm-laplace içinde $n^{-k/2}$ çarpanı neden ortaya çıkar?
2. $M_1$'in önsel yoğunluğu $\hat\theta_n$ yakınında onda birine iniyor. $\ln B_{10}$ nasıl değişir ve ölçüt bunu görür mü?
:::
