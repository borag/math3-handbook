---
title: "Bir parametre için Bayes kuralı"
source: content/P2-statistics/07-bayesian-inference/01-conj-posterior.md
source_hash: "d9a632be"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki bölümlerde $\theta$ parametresi sabit ve bilinmeyen bir sayıdır, yalnızca veriler rastgeledir. Bayes çıkarımı $\theta$'ya da bir dağılım verir. Bu dağılım $\theta$ hakkında bildiklerimizi anlatır ve veriler onu değiştirir.

::: definition def:conj-prior (Önsel dağılım)
$\{f(x \mid \theta) : \theta \in \Theta\}$, kütle ya da yoğunluk fonksiyonlarıyla verilen bir model olsun. $\Theta$ üzerinde $\pi(\theta)$ kütle ya da yoğunluk fonksiyonuna sahip bir dağılıma **önsel dağılım** (prior distribution) denir. Önsel dağılım ile modelin oluşturduğu çift, $(\theta, X)$ için $\pi(\theta) f(x \mid \theta)$ yoğunluğuna sahip bir ortak dağılım tanımlar.
:::

::: lean def:conj-prior
:::

$f(x; \theta)$ yerine $f(x \mid \theta)$ yazarız, çünkü model artık $X$'in $\theta$ verildiğinde [[conditional-density|koşullu yoğunluğu]]dur. $x = (x_1, \dots, x_n)$ örneklemi için $f(x \mid \theta) = \prod_i f(x_i \mid \theta)$, @def:mle-likelihood içindeki $L_n(\theta)$ olabilirlik fonksiyonudur. $X$'in marjinal dağılımının yoğunluğu şudur:
$$ m(x) = \int_\Theta \pi(\theta) f(x \mid \theta) \, d\theta , $$ {#eq:conj-marginal}
$\Theta$ sayılabilir olduğunda integralin yerine bir toplam yazılır.

::: definition def:conj-posterior (Sonsal dağılım)
$X = x$ verildiğinde $\theta$'nın koşullu dağılımına **sonsal dağılım** (posterior distribution) denir. $m(x) > 0$ olduğunda yoğunluğu şudur:
$$ \pi(\theta \mid x) = \frac{\pi(\theta) f(x \mid \theta)}{m(x)} . $$ {#eq:conj-posterior}
:::

::: lean def:conj-posterior
:::

Sonlu bir $\Theta$ için @eq:conj-posterior, $\{\theta = \theta_j\}$ olaylarını neden, $\{X = x\}$ olayını sonuç alarak Bayes kuralıdır (@thm:bayes). Yoğunluklar için ise @def:conditional-density içindeki koşullu yoğunluk tanımıdır. Paydadaki $m(x)$, $\theta$'ya bağlı değildir. Bu yüzden genellikle şöyle yazarız:
$$ \pi(\theta \mid x) \propto \pi(\theta) \, L(\theta) : $$ {#eq:conj-proportional}
sonsal dağılım, önsel dağılımla olabilirlik fonksiyonunun çarpımıyla orantılıdır. Sonsal dağılımı bulmak için çarpın, sonra integrale bölün. Olabilirlik fonksiyonunun $\theta$ içermeyen her çarpanı sadeleşir. Bu yüzden orantılı olan iki olabilirlik fonksiyonu aynı sonsal dağılımı verir.

::: example ex:conj-grid (Bir ızgara üzerinde sonsal dağılım)
Minh'in 20 tohumundan 14'ü çimleniyor. $p$'nin yalnızca $0, 0.1, \dots, 1$ biçimindeki 11 değeri alabildiğini ve her birinin önsel olasılığının $\frac{1}{11}$ olduğunu varsayın. Olabilirlik fonksiyonu $\binom{20}{14} p^{14}(1-p)^6$'dır ve binom katsayısı sadeleşir. Sonsal dağılım $\frac{p^{14}(1-p)^6}{\sum_j p_j^{14}(1-p_j)^6}$'dır:

| $p$ | 0.3 | 0.4 | 0.5 | 0.6 | 0.7 | 0.8 | 0.9 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\pi(p \mid x)$ | 0.0005 | 0.0102 | 0.0776 | 0.2613 | 0.4026 | 0.2292 | 0.0186 |

Diğer dört değerin sonsal olasılıkları $10^{-4}$'ün altındadır, $p = 0$ ve $p = 1$'in olasılığı ise 0'dır. $p \ge 0.6$ için sonsal olasılık $0.912$'dir. @fig:conj-grid çubukları gösteriyor.
:::

::: figure fig:conj-grid {fig=p2-conj-grid width=0.8}
20 tohumdan 14'ü çimlendikten sonra $p = 0, 0.1, \dots, 1$ ızgarası üzerindeki sonsal dağılım. Izgara üzerindeki düz bir önsel dağılımdan başlanmıştır (açık renkli çubuklar, yükseklik $\frac{1}{11}$). Sonsal dağılımın (koyu çubuklar) modu 0.7'dedir. Eğri, $[0, 1]$ aralığının tamamında düz bir önsel dağılım için sonsal yoğunluk $\operatorname{Beta}(15, 7)$'dir ve ızgara adımı 0.1 ile ölçeklenmiştir.
:::

Izgara bir ya da iki parametre için işe yarar. İnce bir ızgarayla her sonsal dağılıma yaklaşılabilir ve hiçbir formül gerekmez. Maliyeti boyutla birlikte üstel olarak artar, bu yüzden çok parametreli durumlarda sonraki ciltler Monte Carlo yöntemlerini kullanır. Bu bölüm, $m(x)$ integralini açık biçimde veren önsel dağılımları arar.

Bu türden ilk problem, Bayes'in ölümünden sonra Richard Price'ın Royal Society'ye gönderdiği bir denemede yer alır [@bayes1763]. Düz bir masanın üzerine rastgele bir top atılır ve topun bir kenar boyunca konumu düzgün dağılır. Sonra ikinci bir top $n$ kez atılır ve ikinci topun kaç kez birincinin soluna düştüğü sayılır. Bayes, birinci topun konumunun verilen iki sınır arasında kalma olasılığını buldu. Fiziksel düzen, onun düzgün önsel dağılımını bir varsayım değil, deneyin bir gerçeği yaptı. Laplace 1774'te aynı türden bir sonuca Bayes'in çalışmasını bilmeden ulaştı ve düzgün önsel dağılımı bir ilke olarak aldı [@laplace1774; @stigler1986, Bölüm 3].

::: pitfall pit:conj-zero-prior (Sıfır önsel olasılık kalıcıdır)
$\pi(\theta_0) = 0$ ise, @eq:conj-proportional gereğince her veri için $\pi(\theta_0 \mid x) = 0$ olur. Hiçbir kanıt, önsel dağılımın dışladığı bir değerin olasılığını değiştiremez. @ex:conj-grid örneğinde $p = 0.73$ değerinin hiç olasılığı yoktur. İmkânsız olduğunu bilmediğiniz her değere pozitif bir önsel olasılık verin.
:::

::: check chk:conj-posterior
1. @ex:conj-grid örneğinde $\binom{20}{14}$ çarpanını neden atabiliriz?
2. Bir hastalık testinin duyarlılığı 0.9, yanlış pozitif oranı 0.05 ve yaygınlık 0.01'dir. $\theta \in \{0, 1\}$ durumunu parametre olarak alın. Pozitif bir testten sonra hastalığın sonsal olasılığını bulun.
:::
