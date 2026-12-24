---
title: Standart hatalar ve profil olabilirlik
source: content/P2-statistics/04-maximum-likelihood/08-mle-standard-errors.md
source_hash: "0dff1e4e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kestirimin yanında onun kesinliğini ölçen bir değer de gerekir. @thm:mle-asymptotic-normal gereğince en çok olabilirlik kestiricisinin varyansı yaklaşık olarak $\frac{1}{n I(\theta_0)}$'dır. Gerçek $\theta_0$ bilinmez, bu yüzden onun yerine bir kestirim koyarız. Bu kısım bunu yapmanın iki yolunu karşılaştırır, sonra birden fazla parametreli modelleri ele alır.

## İki standart hata

::: definition def:mle-observed-information (Gözlenen bilgi)
Log-olabilirliğin eğriliği olan $J_n(\theta) = -\ell_n''(\theta)$ ifadesine örneklemin **gözlenen bilgi**si (observed information) denir. En çok olabilirlik kestiricisinde bunu $J_n(\hat\theta)$ diye yazarız. Vektör parametre için $J_n(\theta) = -\nabla^2 \ell_n(\theta)$, Hesse matrisinin eksilisidir.
:::

::: lean def:mle-observed-information
:::

Beklenen bilgi $I_n(\theta) = E_\theta J_n(\theta)$, @thm:mle-information-identity gereğince gözlenen bilginin ortalamasıdır. İkisi de en çok olabilirlik kestiricisinin bir [[standard-error|standart hatasına]] götürür:
$$ \operatorname{se}_I = \frac{1}{\sqrt{I_n(\hat\theta)}} , \qquad \operatorname{se}_J = \frac{1}{\sqrt{J_n(\hat\theta)}} . $$
$I$ sürekliyse ve $\hat\theta_n$ tutarlıysa, olasılıkta $\frac{I(\hat\theta_n)}{I(\theta_0)} \to 1$ olur. Böylece @thm:sdist-slutsky gereğince $\frac{\hat\theta_n - \theta_0}{\operatorname{se}_I}$ ifadesi $\mathcal N(0, 1)$'e yakınsar ve @thm:mle-asymptotic-normal teoreminin koşulları altında aynısı $\operatorname{se}_J$ için de geçerlidir. O zaman şu yakınsama elde edilir:
$$ P_{\theta_0}\big( |\hat\theta_n - \theta_0| \le 1.96 \, \operatorname{se} \big) \to 0.95 , $$
ve $\hat\theta_n \pm 1.96 \, \operatorname{se}$, $\theta_0$ için yaklaşık $\%95$'lik bir aralıktır. Bölüm 5 bu tür aralıkları genel olarak inceler.

::: example ex:mle-seeds-se
Minh'in tohumları için $\hat p = 0.35$ ve $n = 20$'dir. Bernoulli modelinde iki bilgi, en çok olabilirlik kestiricisinde birbirine eşittir: $J_{20}(\hat p) = \frac{7}{\hat p^2} + \frac{13}{(1 - \hat p)^2} = \frac{20}{\hat p(1 - \hat p)} = I_{20}(\hat p)$. Böylece $\operatorname{se} = \sqrt{\frac{0.35 \cdot 0.65}{20}} \approx 0.107$ olur ve yaklaşık $\%95$'lik aralık $0.35 \pm 0.21$, yani $0.14$ ile $0.56$ arasıdır. Canan'ın çağrı süreleri için $I_n(\lambda) = \frac{n}{\lambda^2}$ ifadesi, $\hat\lambda = 0.77$ çevresinde $\operatorname{se} = \frac{\hat\lambda}{\sqrt 5} \approx 0.34$ verir. Beş gözlem bir hız hakkında az şey söyler.
:::

Doğal parametreli üstel ailelerde iki standart hata, @prop:mle-fisher-scoring gereğince eşittir. Başka yerlerde farklıdırlar. Ayşe'nin Cauchy verisi için $I_6 = 3$ değeri $\operatorname{se}_I = 0.577$ verir. $\hat\theta = 0.509$ noktasındaki eğrilik $J_6(\hat\theta) = 2.55$'tir ve bu $\operatorname{se}_J = 0.626$ verir. Gözlenen eğrilik, elimizdeki örneklemi anlatır. Burada altı noktanın dördü $\hat\theta$'dan 1'den fazla uzaktadır ve Cauchy dağılımı için böyle noktalar eğriliği küçültür.

::: pitfall pit:mle-se-boundary (0 olan bir standart hata)
Tom 15 parçayı test ediyor ve hepsi testi geçiyor. Bozulma oranının en çok olabilirlik kestiricisi $\hat p = 0$'dır ve yerine koyarak bulunan standart hata $\sqrt{\frac{0 \cdot 1}{15}} = 0$'dır. $0 \pm 0$ aralığı hiçbir parçanın asla bozulmadığını öne sürer, oysa 15 test bunu gösteremez. Asimptotik teori, $\theta_0$'ın $\Theta$ içinde olmasını ve normal biçim için yeterli veriyi gerektirir. Sınırda olabilirliğin kendisini kullanın: $L(p) = (1 - p)^{15}$, $p = 1 - e^{-1.92/15} \approx 0.12$ noktasında tepe değerinin $e^{-1.92}$ katına düşer.
:::

## Birden fazla parametre ve bozucu parametreler

$\theta \in \mathbb R^k$ parametresi için asimptotik kovaryans matrisi $\frac1n I(\theta_0)^{-1}$'dir ve $\hat\theta_j$ koordinatının standart hatası, $(I_n(\hat\theta)^{-1})_{jj}$ ya da $(J_n(\hat\theta)^{-1})_{jj}$ köşegen elemanının karekökündür. Çoğu zaman yalnızca bir koordinat ilgimizi çeker ve diğerleri bozucu parametrelerdir. @ex:mle-gamma-shape örneğindeki gama modelinde, bir gözlemin $(a, b)$ cinsinden bilgisi şudur:
$$ I(a, b) = \begin{pmatrix} \psi'(a) & -1/b \\ -1/b & a/b^2 \end{pmatrix} , \qquad (I^{-1})_{11} = \frac{a}{a\psi'(a) - 1} . $$
$n = 500$ ve $\hat a = 2.623$ olan, simülasyonla üretilmiş örneklem için bu, `GammaFit`'in döndürdüğü değer olan $\operatorname{se}(\hat a) = 0.157$ verir. Hız bilinseydi standart hata $\frac{1}{\sqrt{n\psi'(\hat a)}} = 0.066$ olurdu. $b$'yi bilmemek $a$ için hatayı iki katından fazlasına çıkarır, çünkü iki parametre birbiriyle ödünleşir: daha büyük bir şekil parametresi ile daha büyük bir hız, $\frac ab$ ortalamasını sabit tutar.

## Profil olabilirlik

::: definition def:mle-profile (Profil olabilirlik)
Parametre $(\psi, \lambda)$ olsun; burada $\psi$ ilgilenilen, $\lambda$ bozucu parametredir. $\psi$'nin **profil olabilirlik** (profile likelihood) fonksiyonu şudur:
$$ \ell_p(\psi) = \sup_{\lambda} \ell_n(\psi, \lambda) . $$
:::

::: lean def:mle-profile
:::

$\ell_p$'nin maksimumu en çok olabilirlik kestiricisi $\hat\psi$'dadır, çünkü önce $\lambda$ üzerinden sonra $\psi$ üzerinden maksimize etmek, ikisi üzerinden birden maksimize etmektir. Gama modelinde @ex:mle-gamma-shape örneğindeki $n\,p(a)$ ifadesi, şekil parametresinin profil log-olabilirliğidir. Onun eğriliği $n(\psi'(\hat a) - \frac{1}{\hat a})$, yukarıdaki $(I_n^{-1})_{11}$ ifadesinin tersidir. Bu genel olarak geçerlidir: profilin maksimumdaki eğriliği, bozucu parametreleri hesaba katan standart hatayı verir.

Profil, normal yaklaşım gerektirmeyen aralıklar da verir. Tepe değerinin en çok $1.92$ altında kalan değerlerin kümesi,
$$ \{ \psi : \ell_p(\psi) \ge \ell_p(\hat\psi) - 1.92 \} , $$
yaklaşık $\%95$'lik bir aralıktır. $1.92$ sayısı, bir serbestlik dereceli ki-kare dağılımının 0.95 kantili olan $3.84$'ün yarısıdır. Bölüm 6 bunun nedenini açıklar. $\ell_p$ bir parabol olduğunda bu küme $\hat\psi \pm 1.96\,\operatorname{se}$ aralığıdır. $\ell_p$ çarpıksa küme çarpıklığı izler.

::: example ex:mle-profile-sigma
Sara'nın on ağırlığı için $\psi = \sigma$ alın ve bozucu parametre $\mu$ olsun. Her $\sigma$ için en iyi $\mu$ değeri $\bar x$'tır, bu yüzden bir sabit farkıyla $\ell_p(\sigma) = -10 \ln\sigma - \frac{15.54}{2\sigma^2}$ olur. En büyük değerini $\hat\sigma = 1.247$ noktasında alır. @fig:mle-profile içindeki resim onu gösterir. Tepe değerinin en çok 1.92 altında kalan küme, $0.850$ ile $2.081$ arasındaki aralıktır. Bir gözlem için $I(\sigma) = \frac{2}{\sigma^2}$ ifadesinden yerine koyarak bulunan standart hata $\frac{\hat\sigma}{\sqrt{20}} = 0.279$'dur ve $\hat\sigma \pm 1.96 \cdot 0.279$ aralığı $0.700$ ile $1.793$ arasındadır. Profil aralığı, olabilirliğin yavaş düştüğü yukarıya daha uzağa, aşağıya ise daha az uzağa uzanır.
:::

::: figure fig:mle-profile {fig=p2-mle-profile width=1}
Sara'nın on ağırlığı için $\sigma$'nın profil log-olabilirliği; maksimumu 0 olacak biçimde kaydırılmıştır. Tepe değerinin en çok 1.92 altında kalan $\sigma$ değerleri, 0.85 ile 2.08 arasında, $\hat\sigma = 1.25$ etrafında simetrik olmayan bir aralık oluşturur.
:::

Tohumlar için aynı kural $\ell(p) = 7\ln p + 13 \ln(1 - p)$ üzerinde $0.168$ ile $0.568$ arasında bir aralık verir. Bu, standart hatadan gelen, $0.14$ ile $0.56$ arasındaki aralığa yakındır ama 0'dan uzağa kaymıştır. İki yöntem örneklem büyük olduğunda uyuşur. Örneklem küçükse ya da parametre bir sınıra yakınsa profil daha iyidir.

::: check chk:mle-standard-errors
1. Kenji'nin 2, 0, 3, 1 sayımlarında $\hat\lambda = 1.5$'tir. $\operatorname{se}_I$ ve $\operatorname{se}_J$ değerlerini bulun.
2. Bir gözlem için $I(\theta) = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ olan bir modelde $\hat\theta_1$'in asimptotik varyansını ve $\theta_2$ bilindiğinde asimptotik varyansını bulun.
3. @ex:mle-profile-sigma örneğinde $\sigma$ için profil aralığı neden $\hat\sigma$'nın üstünde altından daha uzundur?
:::
