---
title: Çözümler
source: content/P7-mathematical-statistics/05-m-estimators/solutions.md
source_hash: "10cfc507"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mzes-opening
1. Toplam $396$ azalır, dolayısıyla ortalama $6$ azalarak $20.21$'e iner. Ortanca $27$'de kalır. Üçüncü kestirim bu değeri dışarıda bırakır, dolayısıyla $27.75$'te kalır.
2. $27$'nin altında $28$, $27$'ye eşit $6$ ve üstünde $32$ değer vardır. Toplam $32 - 28 = 4$'tür.
3. İki ondalık basamağa yuvarlanmış olarak $10.75/\sqrt{66} = 1.32$ ve $5.08/\sqrt{64} = 0.64$'tür.
:::

::: answer chk:mzes-definition
1. $\psi_\theta(x) = \big( x - \mu, \, (x - \mu)^2 - v \big)$ alın. Veri üzerinden ortalamanın sıfırı $\big( \bar X, \, \frac1n \sum_i (x_i - \bar X)^2 \big)$ çiftidir.
2. $\theta = 27$'de altı tane $27$ değerinin işareti $0$'dır ve işaretlerin toplamı $32 - 28 = 4$'tür. $27$'nin biraz altındaki $\theta$ için toplam $38 - 28 = 10$, $27$'nin biraz üstünde ise $32 - 34 = -2$'dir. Demek ki toplam $27$'de işaret değiştirir ve $27$ yakınında hiçbir zaman $0$ değildir.
3. Hedef, $\tau - F(\theta)$'nın tek sıfırı, yani $P$'nin $F^{-1}(\tau)$ $\tau$-kantilidir.
:::

::: answer chk:mzes-consistency
1. Hayır. $\theta \to \infty$ için $M(\theta) \to 0 = M(0)$ olur, dolayısıyla $\lvert \theta \rvert \ge \varepsilon$ üzerinden supremum $M(0)$'dır.
2. $\Theta$'nın kompaktlığı sağlanmaz. Öteki koşullar sağlanır.
3. $m_\theta = -\lvert x - \theta \rvert$ ölçütü için $P m_\theta = -\frac12 (\lvert \theta \rvert + \lvert 1 - \theta \rvert)$ ortalaması en büyük değerini bütün $\Theta_0 = [0, 1]$ aralığında alır. Demek ki teorem, örneklem ortancasının $[0, 1]$'e uzaklığının $0$'a gittiğini söyler. Ortancanın tek bir noktaya yakınsaması gerekmez.
:::

::: answer chk:mzes-normality
1. Burada $V = 2$ ve $S = 4 \sigma^2$'dir, dolayısıyla varyans $4 \sigma^2 / 4 = \sigma^2$'dir. Çarpan sıfırları değiştirmez ve $V^{-1} S V^{-\mathsf T}$ içinde çarpanlar birbirini götürür.
2. $P W = -\frac14 P W^2$ adımında. Bu adım $\int_{\mathcal{X}_0} p_t \, d\mu = 1$ olmasını gerektirir. @pit:mzes-support içinde bu integral $1 - \theta^2$'dir.
3. Limit dağılımının varyansı $2$'dir, dolayısıyla standart hata $\sqrt{2/200} = 0.1$'dir.
:::

::: answer chk:mzes-misspecified
1. Skor $x - \theta$'dır, dolayısıyla $V = 1$ ve $S = 4$'tür. Sandviç $4$'tür ve bu, $\sqrt n \, (\bar X - \mu)$'nün doğru varyansıdır.
2. Limitte ikisi de doğru olurdu, çünkü o zaman $V = S$'dir.
3. Bağımsız gözlemler gruplardır, dolayısıyla $n = 3$'tür. $\hat S$ için büyük sayılar yasası ve merkezî limit teoremi çok sayıda grup gerektirir.
:::

::: answer chk:mzes-one-step
1. $\tilde V_n = 1$ ve $P_n \psi_{\tilde\theta_n} = \bar X - \tilde\theta_n$'dir, dolayısıyla $\hat\theta_n = \bar X$'tir.
2. İlk terim. $\sqrt n$ ile çarpıldıktan sonra bu, $o_P(1)$ ile, $n^{1/2 - 1/3} = n^{1/6}$ mertebesinde olan ve büyüyen bir çarpanın çarpımıdır.
3. $1000 / 0.811$, yani yaklaşık $1234$ veri gerekir.
:::

::: answer chk:mzes-least-absolute
1. Düzgün yoğunluk $\frac12$ ortancasında $1$'dir, dolayısıyla varyans $\frac14$'tür. Öteki yoğunluk $0$ ortancasında $\frac12$'dir, dolayısıyla varyans $1$'dir.
2. $0 < \theta_0 < 1$ için $\lambda$ fonksiyonu $s = 0$ yakınında $0$'dır. Demek ki türevi $0$'dır ve negatif değildir. $\theta_0 = 0$ ya da $1$ için $\lambda$ fonksiyonu $s = 0$'da sıçrar ve türevi yoktur.
3. $z_i$'ler üzerindeki iki koşul da sağlanmaz. $\frac1n \sum_{i \le n} 4^i$ ortalamaları $\infty$'a gider, $2^n / \sqrt n$ de öyle.
:::

::: answer chk:mzes-robustness
1. Çift sayı olan $n$'ler için. Tek sayı olan $n$ için $\frac{n + 1}{2n} > \frac12$'dir.
2. Burada $g = \lfloor 6.6 \rfloor = 6$'dır. Kırpılmış ortalama $6$ yanlış değere dayanabilir, $7$'ye dayanamaz.
3. Bir değer daha $0$ olursa verinin yarıdan fazlası eşit olur. O zaman ortanca ve MAD $0$'dır ve bu ölçeğe bölmek olanaksızdır.
:::

::: answer chk:mzes-huber
1. $\varepsilon \to 0$ için $k \to \infty$ olur ve bütün doğruya büyüyen bir küme üzerinde $\psi_k(y) = y$'dir. Her noktada $\psi_k / k \to 0$'dır. Kestirici ortalamaya dönüşür. $\varepsilon \to 1$ için $k \to 0$ ve $\psi_k / k \to \operatorname{sgn}$ olur. Kestirici ortancaya dönüşür.
2. Çünkü $F_0 = (1 - \varepsilon) \Phi + \varepsilon G$'dir ve $\varepsilon G$ parçası negatif olamaz.
3. $G([-k, k]) = 0$ olduğundan $\psi_k$'nin bedeli en büyük bedel olan $1.490$'dır. Ortalama için varyans $0.9 + 0.1 \cdot 100^2 = 1000.9$'dur.
:::

::: answer chk:mzes-heavy-tails
1. $(1, 3)$, $(10, 20)$ ve $(5, 7)$ bloklarının ortalamaları $2$, $15$ ve $6$'dır. Ortanca $6$'dır.
2. $e^{-K/8} \le 0.01$, dolayısıyla $K \ge 8 \ln 100 = 36.8$ gerekir. $1008$'in bu koşulu sağlayan en küçük böleni $42$'dir; blokların büyüklüğü $24$ olur. Sınır $2 \sigma \sqrt{42/1008} = 0.408 \sigma$'dır.
3. Sıralanmış veride bir bloğun değerleri komşudur. O zaman ortadaki blok ortalaması $\mu$'ye değil, dağılımın ortancasına yakındır. İspat başarısız olur, çünkü bir bloktaki değerler artık verinin dağılımına sahip değildir.
:::

::: answer chk:mzes-computing
1. Bütün ağırlıklar $1$'dir, dolayısıyla ortalamayı döndürür.
2. Aralık $(21.40, 33.36)$'dır. Altında $-44, -2, 16, 16, 19, 20, 21, 21$ olmak üzere $8$ değer vardır. Üstünde $34, 36, 36, 36, 36, 37, 39, 40$ olmak üzere $8$ değer vardır.
3. Önerme, tek bir $L$ fonksiyonunun değerlerini karşılaştırır ve $L$, kesme değerine bağlıdır. Her turda yeni bir ölçekle $L$ her seferinde başka bir fonksiyon olurdu ve değerleri büyüyebilirdi.
:::

## Alıştırmalar

::: solution exr:mzes-three-zeros
Ortalama $\frac{30}{5} = 6$, ortanca $4$ ve kırpılmış ortalama $\frac{2 + 4 + 5}{3} = 3.67$'dir.

- Ortalama: bütün $w_i = 1$ ve $\psi(u) = u$.
- Ortanca: bütün $w_i = 1$ ve $\psi(u) = \operatorname{sgn}(u)$. $\theta = 4$'te toplam $-2 + 0 + 2 = 0$'dır.
- Kırpılmış ortalama: $\psi(u) = u$; $1$ ve $18$ değerleri için $w_i = 0$, ötekiler için $w_i = 1$.

Yalnızca kırpılmış ortalamanın ağırlıkları veriye bağlıdır, çünkü hangi değerlerin kesileceğine verinin sırası karar verir. $18$, $180$ olursa ortalama $\frac{192}{5} = 38.4$ olur. Ortanca ve kırpılmış ortalama değişmez.
:::

::: solution exr:mzes-variance-influence
Dağılımı $(1 - t) P + t \delta_x$ olan bir değişkenin ortalaması $\mu + t (x - \mu)$'dür. Varyansı, karesinin ortalaması eksi ortalamasının karesidir. Bir ötelemeyle $\mu = 0$ alınırsa bu şudur:
$$ (1 - t) \sigma^2 + t x^2 - t^2 x^2 = (1 - t) \sigma^2 + t (1 - t) x^2 . $$
Genel olarak $x$'in yerini $x - \mu$ alır. $t = 0$'daki türev şudur:
$$ \operatorname{IF}(x) = (x - \mu)^2 - \sigma^2 . $$
Bunun bir sınırı yoktur, dolayısıyla büyük hata duyarlılığı $\infty$'dur.
:::

::: solution exr:mzes-gamma-shape
Veriler bir $c > 0$ sabitiyle çarpılırsa $\hat\mu_n$, $c$ ile çarpılır ve $\hat a_n = \hat\mu_n^2 / \hat v_n$ değişmez; burada $\hat v_n$ örneklemin varyansıdır. Bu yüzden $\mu = a$ alabiliriz. $\hat\mu_n$ ve $\hat a_n$ kestiricileri büyük sayılar yasası gereğince tutarlıdır ve $\psi$ bir polinomdur, dolayısıyla klasik koşullar sağlanır.

$\psi$'nin $\mu$ ve $a$'ya göre türevleri $(-1, 0)$ ve $\big( -2a(x - \mu) - 2\mu, \, (x - \mu)^2 \big)$ satırlarıdır. $\mu = a$'da varyans $a$'dır, dolayısıyla şunlar elde edilir:
$$ V = \begin{pmatrix} 1 & 0 \\ 2a & -a \end{pmatrix} , \qquad V^{-1} = \begin{pmatrix} 1 & 0 \\ 2 & -\frac1a \end{pmatrix} . $$
$u = x - a$ olmak üzere $V^{-1} \psi$'nin ikinci elemanı şudur:
$$ 2u - \tfrac1a (a u^2 - a^2) = 2u - (u^2 - a) . $$
@eq:mzes-linear gereğince $\hat a_n$'nin limit dağılımının varyansı bu değişkenin varyansıdır. O da şudur:
$$ 4 E u^2 - 4 E u^3 + E u^4 - a^2 = 4a - 8a + 3a^2 + 6a - a^2 = 2a(a + 1) . $$
:::

::: solution exr:mzes-runaway
$P m_\theta = -\frac{\theta}{1 + \theta^2}$'dir; bu, $\theta = 0$'da $0$, başka yerde negatiftir. Demek ki $0$ tek maksimum noktasıdır. $P_n m_\theta - P m_\theta = \bar X \frac{\theta}{1 + \theta}$ farkının mutlak değerinin supremumu $\lvert \bar X \rvert$'tir ve bu $0$'a gider. Maksimum ayrılmış değildir, çünkü $\theta \to \infty$ için $P m_\theta \to 0$ olur.

*$\bar X > 0$ olsun.* $\theta \to \infty$ için $P_n m_\theta$ fonksiyonu $\bar X$'e gider, dolayısıyla supremumu en az $\bar X$'tir. Ayrıca $P_n m_\theta \le \bar X \frac{\theta}{1 + \theta}$'dır. $\hat\theta_n$ üzerindeki koşul $\bar X \frac{\hat\theta_n}{1 + \hat\theta_n} \ge \bar X (1 - \frac1n)$ verir. Demek ki $\frac{1}{1 + \hat\theta_n} \le \frac1n$, yani $\hat\theta_n \ge n - 1$'dir.

*$\bar X \le 0$ olsun.* $\theta = 0$'daki değer $0$'dır, dolayısıyla koşul şunu verir:
$$ - \frac{\hat\theta_n}{1 + \hat\theta_n^2} - \lvert \bar X \rvert \frac{\hat\theta_n}{1 + \hat\theta_n} \ge - \frac1n \lvert \bar X \rvert . $$
$\bar X = 0$ için bu, $\hat\theta_n = 0$ demektir. $\bar X < 0$ için $\frac{\hat\theta_n}{1 + \hat\theta_n} \le \frac1n$ verir, dolayısıyla $n \ge 3$ için $\hat\theta_n \le \frac{1}{n - 1} < n - 1$'dir.

Demek ki $n \ge 3$ için $\hat\theta_n \ge n - 1$ olayı, $\bar X > 0$ olayıdır. Simetriden olasılığı $\frac12 (1 - P(\bar X = 0))$'dır. Merkezî limit teoremi gereğince $P(\bar X = 0) \to 0$ olur, dolayısıyla olasılık $\frac12$'ye gider.
:::

::: solution exr:mzes-mean-variance
$\theta = (\mu, v)$ ile $\psi_\theta(x) = \big( x - \mu, \, (x - \mu)^2 - v \big)$ alın. $\dot\psi_\theta$ matrisinin satırları $(-1, 0)$ ve $(-2(x - \mu), -1)$'dir. Sınırlı bir kümedeki $\mu$ için normu, bir $c$ sabitiyle, en çok $c + 2 \lvert x \rvert$'tir, dolayısıyla 2. koşul sağlanır. Öteki koşullar, dördüncü moment sonlu olduğu için sağlanır. Sıfır, $\hat v_n = \frac1n \sum_i (X_i - \bar X)^2$ olmak üzere $(\bar X, \hat v_n)$ çiftidir ve büyük sayılar yasası gereğince tutarlıdır.

$\dot\psi$'nin hedefteki ortalaması eksi birim matristir, dolayısıyla $V = \mathbf{1}_2$'dir. $\mu_3$ ve $\mu_4$ merkezî momentleriyle şu sağlanır:
$$ \sqrt n \, \big( \bar X - \mu, \, \hat v_n - \sigma^2 \big) \Rightarrow N(0, S) , \qquad S = \begin{pmatrix} \sigma^2 & \mu_3 \\ \mu_3 & \mu_4 - \sigma^4 \end{pmatrix} . $$
$\frac1n$ yerine $\frac{1}{n - 1}$ çarpanıyla limit dağılımı aynıdır, çünkü fark $O_P(\frac1n)$'dir.

Normal modelde $(\mu, v)$ hakkındaki bilgi, elemanları $\frac{1}{\sigma^2}$ ve $\frac{1}{2 \sigma^4}$ olan köşegen matristir. Demek ki model $\sigma^2$ ve $2 \sigma^4$ varyanslarını ve $0$ kovaryansını verir. İki dağılım ancak ve ancak $\mu_3 = 0$ ve $\mu_4 = 3 \sigma^4$ ise uyuşur. $\mu_4$ daha büyükse normal model, varyans için fazla küçük bir standart hata verir.
:::

::: solution exr:mzes-uniform
*Madde 1.* $x > 0$ için, $\theta \ge x$ ise $m_\theta(x) = -\ln \theta$ ve $\theta < x$ ise $-\infty$ olsun. $\Theta = [a, b]$ kümesi kompakttır. Bu, $\theta$'nın fonksiyonu olarak $[x, \infty)$ üzerinde süreklidir ve öncesinde $-\infty$'dur, dolayısıyla üstten yarı süreklidir. $m_\theta^r(x)$ fonksiyonu $x$ ile artmaz, dolayısıyla ölçülebilirdir. En çok $-\ln a$'dır, dolayısıyla pozitif kısmının ortalaması sonludur. $P_{\theta_0}$ altında şu sağlanır:
$$ P m_\theta = \begin{cases} -\ln \theta, & \theta \ge \theta_0 , \\ -\infty, & \theta < \theta_0 , \end{cases} $$
çünkü $\theta < \theta_0$ ise $X > \theta$'nın olasılığı pozitiftir. Demek ki $\theta_0$ tek maksimum noktasıdır ve tutarlılığı @thm:mzes-wald verir. Kestirici, en büyük değer $X_{(n)}$ olmak üzere $\hat\theta_n = \max(a, X_{(n)})$'dir.

*Madde 2.* $x < \theta$ için skor $-\frac1\theta$'dır. $\theta_0$'daki ortalaması $-\frac{1}{\theta_0} \ne 0$'dır, dolayısıyla 1. koşul sağlanmaz. 2. koşul da sağlanmaz: $\theta_0$ yakınındaki $x < \theta_0$ için yoğunluk, $\theta$'nın fonksiyonu olarak $\theta = x$'te sıçrar, dolayısıyla skorun orada değeri yoktur.

$t \ge 0$ ve büyük $n$ için şu sağlanır:
$$ P \big( n (\theta_0 - X_{(n)}) > t \big) = \Big( 1 - \frac{t}{n \theta_0} \Big)^n \to e^{-t/\theta_0} . $$
$X_{(n)} < a$'nın olasılığı $0$'a gider. Demek ki $n (\theta_0 - \hat\theta_n)$, ortalaması $\theta_0$ olan üstel dağılıma yakınsar. Hız $\frac1n$'dir ve limit dağılımı normal değildir.
:::

::: solution exr:mzes-expectile
$\rho(u) = \lvert \tau - \mathbf{1}\{u < 0\} \rvert \, u^2$ olsun. Türevi olan $\psi(u) = 2 \lvert \tau - \mathbf{1}\{u < 0\} \rvert \, u$ sürekli ve kesin artandır, dolayısıyla $\rho$ dışbükeydir. $\theta \mapsto E \, \psi(X - \theta)$ fonksiyonu sürekli ve kesin azalandır ve $\infty$'dan $-\infty$'a gider. Demek ki tam olarak bir $e$ sıfırı vardır. Bu, tek en alçak noktadır ve şu denklemi çözer:
$$ \tau \, E (X - e)^+ = (1 - \tau) \, E (e - X)^+ . $$
@thm:mzes-convex-normal teoreminin 2. maddesini $\theta_0 = e$ ile kullanırız. $X$'in varyansı sonlu olduğundan $\psi^2$'nin ortalamaları sonludur. Dağılımın $e$'de kütlesi yoktur, dolayısıyla $\lambda$'nın $0$'daki türevi $-2V$'dir; burada
$$ V = \tau P(X > e) + (1 - \tau) P(X < e) > 0 . $$
Ayrıca $E \, \psi(X - e)^2 = 4S$'dir; burada
$$ S = \tau^2 E \big( (X - e)^+ \big)^2 + (1 - \tau)^2 E \big( (e - X)^+ \big)^2 . $$
$2$ çarpanları birbirini götürür ve limit dağılımı $\sqrt n \, (\hat e_n - e) \Rightarrow N(0, S/V^2)$ ile verilir. $\tau = \frac12$ için bu, ortalama için merkezî limit teoremidir.

$N(0, 1)$ için $E (X - e)^+ = \varphi_0(e) - e \Phi(-e)$ ve $E (e - X)^+ = \varphi_0(e) + e \Phi(e)$'dir. $\tau = 0.9$ için ikiye bölme yöntemi $e = 0.8616$ verir. $E ((X - e)^+)^2 = (1 + e^2) \Phi(-e) - e \varphi_0(e)$ ile $V = 0.2556$ ve $S = 0.0988$ elde ederiz, dolayısıyla varyans $1.512$'dir.
:::

::: solution exr:mzes-mom-breakdown
$\lceil \frac K2 \rceil / n$'dir. $a$, değişiklikten önceki blok ortalamalarının mutlak değerlerinin en büyüğü olsun.

$\frac K2$'den az değer değiştirilirse $\frac K2$'den az blok değişir. Blok ortalamalarının yarıdan fazlası $[-a, a]$'dadır, ortancaları da öyle.

Şimdi $\lceil \frac K2 \rceil$ bloğun her birinde bir değeri, bloğun ortalaması $t > a$ olacak biçimde değiştirin. Tek sayı olan $K$ için ortanca $t$'dir. Çift sayı olan $K$ için $t$ ile en az $-a$ olan bir sayının ortalamasıdır. Demek ki en az $\frac12 (t - a)$'dır ve $t$ ile birlikte büyür.

$n = 1008$ ve $K = 56$ için $\frac{28}{1008} = \frac{1}{36}$, yani yaklaşık $\%2.8$'dir. Bu kestirici, verinin büyük bir payının yanlış olması için değil, ağır kuyruklar için yapılmıştır.
:::

::: solution exr:mzes-overdispersion
Poisson regresyonu için $A''(\eta) = e^\eta$ ve $e^{x^{\mathsf T} \beta_0} = E(y \mid x)$'tir. Demek ki Kısım 5.5'teki matrislerle şu sağlanır:
$$ S = E \operatorname{Var}(y \mid x) \, x x^{\mathsf T} = \phi \, E \, e^{x^{\mathsf T} \beta_0} x x^{\mathsf T} = \phi V , $$
ve $V^{-1} S V^{-1} = \phi V^{-1}$'dir. Olağan kovaryans matrisi $V^{-1}$'den gelir.

$\mu_x = E(y \mid x)$ olsun. $(y - \mu_x)^2 / \mu_x$'in ortalaması $\phi$'dir, dolayısıyla $k = 2$ katsayıyla doğal bir kestirim şudur:
$$ \hat\phi = \frac{1}{n - k} \sum_{i = 1}^n \frac{(y_i - \hat\mu_i)^2}{\hat\mu_i} . $$
Dokuma tezgâhları için $\hat\mu_i$ grubun ortalamasıdır ve $\hat\phi = \frac{17}{34} \big( \frac{270.5}{36.39} + \frac{69.8}{21.67} \big) = 5.33$'tür. Yeni standart hata $0.064 \cdot \sqrt{5.33} = 0.148$'dir. Sandviç $0.136$ verir. İkisi farklıdır, çünkü varyansın ortalamaya oranı birinci grupta $7.4$, ikincisinde $3.2$'dir. Sandviçin sabit bir $\phi$'ye ihtiyacı yoktur.
:::

::: solution exr:mzes-two-starts
*Madde 1.* @thm:mzes-one-step gereğince iki kestirici de, ilk terimleri aynı olmak üzere, $\sqrt n \, (\hat\theta_n - \theta_0) = V^{-1} G_n \psi_{\theta_0} + o_P(1)$'i sağlar. İki eşitliğin farkı, kestiricilerin farkının $\sqrt n$ katının $o_P(1)$ olduğunu gösterir.

*Madde 2.* Başlangıç $\theta_0$'a yakınsar, dolayısıyla teoremin ispatındaki gibi $\tilde V_n \to V$ olur ve @eq:mzes-one-step-error geçerlidir. Bunun ilk terimi olan $\tilde V_n^{-1} (\tilde V_n - W_n) (\tilde\theta_n - \theta_0)$'ı sınırlandırırız. $W_n$ matrisi, $-P_n \dot\psi_\theta$'nın $\theta_0$'dan $\tilde\theta_n$'ye giden doğru parçası üzerinden ortalamasıdır ve $\tilde V_n = - P_n \dot\psi_{\tilde\theta_n}$'dir. Böylece şu elde edilir:
$$ \lvert \tilde V_n - W_n \rvert \le P_n L \cdot \lvert \tilde\theta_n - \theta_0 \rvert . $$
Burada $P_n L \to P L$ ve $\tilde V_n^{-1} \to V^{-1}$ olur, dolayısıyla ikisi de $O_P(1)$'dir. Bu yüzden @eq:mzes-one-step-error içindeki ilk terim en çok $O_P(1) \, \lvert \tilde\theta_n - \theta_0 \rvert^2 = o_P(1/\sqrt n)$'dir. İkinci terim, $\sqrt n$ ile çarpıldıktan sonra $V^{-1} G_n \psi_{\theta_0} + o_P(1)$ verir. Demek ki @eq:mzes-linear bu başlangıç için de sağlanır.
:::

::: solution exr:mzes-random-design
Limit dağılımı $\sqrt n \, (\hat\beta_n - \beta_0) \Rightarrow N \big( 0, \frac14 J^{-1} Q J^{-1} \big)$ ile verilir. @ex:mzes-lad örneğini izliyoruz.

$h = \sqrt n \, (\beta - \beta_0)$ ve $c_i = z_i^{\mathsf T} h / \sqrt n$ olsun. $z_i$ verildiğinde hatanın bir yoğunluğu vardır, dolayısıyla hemen hemen kesin olarak $e_i \ne 0$'dır. Dışbükey $A_n(h) = \sum_i (\lvert e_i - c_i \rvert - \lvert e_i \rvert)$ fonksiyonu şudur:
$$ A_n(h) = - \sum_i c_i \operatorname{sgn}(e_i) + \sum_i R_i , \qquad R_i = 2 \int_0^{c_i} \big( \mathbf{1}\{e_i \le u\} - \mathbf{1}\{e_i \le 0\} \big) \, du . $$

*Kalanların ortalaması.* $F(u \mid z)$, $z$ verildiğinde $e$'nin dağılım fonksiyonu olsun. O zaman şu sağlanır:
$$ n \, E(R_1 \mid z_1) = 2 n \int_0^{c_1} \big( F(u \mid z_1) - F(0 \mid z_1) \big) \, du . $$
Sabit bir $z_1$ için $c_1 \to 0$ olur ve yoğunluk $0$'da sürekli olduğundan $F(u \mid z_1) - F(0 \mid z_1) = f(0 \mid z_1) \, u + o(u)$'dur. Demek ki sağ taraf $f(0 \mid z_1) (z_1^{\mathsf T} h)^2$'ye gider. $f \le C$ olduğundan sağ taraf hiçbir zaman $C (z_1^{\mathsf T} h)^2$'den büyük değildir. $Q$ sonlu olduğundan bunun ortalaması sonludur. Baskın yakınsaklıkla $\sum_i E R_i = n E R_1 \to h^{\mathsf T} J h$ olur.

*Varyans.* $0 \le R_1 \le 2 \lvert c_1 \rvert \mathbf{1}\{\lvert e_1 \rvert \le \lvert c_1 \rvert\}$'dir. $\sum_i R_i$'nin varyansı en çok şudur:
$$ n E R_1^2 \le 4 \, E \Big( (z_1^{\mathsf T} h)^2 \, \mathbf{1} \big\{ \lvert e_1 \rvert \le \lvert z_1^{\mathsf T} h \rvert / \sqrt n \big\} \Big) . $$
$e_1 \ne 0$ olduğundan gösterge hemen hemen kesin olarak $0$'a gider. Demek ki ortalama, baskın yakınsaklıkla $0$'a gider. Dolayısıyla olasılıkta $\sum_i R_i \to h^{\mathsf T} J h$ olur.

*Limit dağılımı.* Demek ki @eq:mzes-quadratic, $V = 2J$ ve $U_n = - \frac{1}{\sqrt n} \sum_i z_i \operatorname{sgn}(e_i)$ ile sağlanır. $J$ matrisi pozitif yarı tanımlı ve tersinirdir, dolayısıyla pozitif tanımlıdır. $z_i \operatorname{sgn}(e_i)$ terimleri bağımsız ve aynı dağılımlıdır. $z$ verildiğinde $e$'nin ortancası $0$ olduğundan ortalamaları $0$'dır. Kovaryans matrisleri $E z z^{\mathsf T} = Q$'dur. Merkezî limit teoremi gereğince $U_n \Rightarrow N(0, Q)$ olur. @thm:mzes-convex-normal teoreminin 1. maddesi $\sqrt n \, (\hat\beta_n - \beta_0) = - \frac12 J^{-1} U_n + o_P(1)$ verir ve iddia budur.

$f(0 \mid z) = f(0)$, $z$'ye bağlı değilse $J = f(0) Q$'dur ve dağılım, @eq:mzes-lad-law içindeki dağılımdır. Genel olarak matris yine bir sandviçtir.
:::

::: solution exr:mzes-median-bias
*Madde 1.* $F = (1 - \varepsilon) \Phi + \varepsilon G$ olsun ve $\theta$, $F$'nin bir ortancası olsun. O zaman $F((-\infty, \theta)) \le \frac12$'dir. Bu kütle en az $(1 - \varepsilon) \Phi(\theta)$'dır. Demek ki $\Phi(\theta) \le \frac{1}{2(1 - \varepsilon)}$, yani $\theta \le b$'dir. $\varepsilon < \frac12$ olduğundan $b$ sayısı sonludur. $-X$'in dağılımı için aynı akıl yürütme $\theta \ge -b$ verir.

$G$'nin bütün kütlesi bir $x > b$ noktasında olsun. O zaman $F((-\infty, b]) = (1 - \varepsilon) \Phi(b) = \frac12$'dir, dolayısıyla $b$, $F$'nin bir ortancasıdır.

*Madde 2.* $H$'nin yoğunluğu şu olsun:
$$ h(x) = (1 - \varepsilon) \max \big( \varphi_0(x - b), \, \varphi_0(x + b) \big) . $$
$x > 0$ için birinci fonksiyon, $x < 0$ için ikinci fonksiyon daha büyüktür. Demek ki $h$'nin integrali $(1 - \varepsilon) \cdot 2 \Phi(b) = 1$'dir. $h - (1 - \varepsilon) \varphi_0(x - b)$ fonksiyonu negatif değildir ve integrali $\varepsilon$'dur. Demek ki bir $G_1$ dağılımının yoğunluğunun $\varepsilon$ katıdır ve $H = (1 - \varepsilon) N(b, 1) + \varepsilon G_1$'dir. Aynı biçimde $H = (1 - \varepsilon) N(-b, 1) + \varepsilon G_2$'dir.

$X$'in dağılımı $H$ olsun. Birinci biçim gereğince $X - b$'nin dağılımı, ikinci biçim gereğince $X + b$'nin dağılımı $\mathcal{Q}$'dadır. $T$'nin bu iki dağılımdaki değerleri $T(H) - b$ ve $T(H) + b$'dir. Aralarındaki uzaklık $2b$'dir, dolayısıyla en az birinin mutlak değeri $b$'den küçük değildir.

Demek ki böyle hiçbir $T$'nin en büyük yanlılığı ortancanınkinden küçük değildir.
:::

::: solution exr:mzes-huber-scale
$c_n = k \hat\sigma_n$ ve $c_0 = k \sigma_0$ olsun ve $\psi_c(u) = \max(-c, \min(c, u))$, kesme değeri $c$ olan $\rho_c$ Huber kaybının türevi olsun. Alıştırmanın denklemi $\sum_i \psi_{c_n}(X_i - \theta) = 0$'dır, çünkü $\hat\sigma_n \psi(u / \hat\sigma_n) = \psi_{c_n}(u)$'dur. $h = \sqrt n \, (\theta - \theta_0)$ için şunu alalım:
$$ A_n(h) = \sum_i \Big( \rho_{c_n} \big( Y_i - \tfrac{h}{\sqrt n} \big) - \rho_{c_n}(Y_i) \Big) , $$
ve $B_n(h)$, $c_n$ yerine $c_0$ ile aynı toplam olsun. İkisi de dışbükeydir ve $\hat h_n = \sqrt n \, (\hat\theta_n - \theta_0)$, $A_n$'nin bir en alçak noktasıdır, çünkü $A_n$'nin türevi orada $0$'dır.

*Bilinen ölçek.* Simetriden $E \, \psi_{c_0}(Y_1) = 0$'dır. $Y_1$'in dağılımının $\pm c_0$'da kütlesi yoktur, dolayısıyla $\lambda(s) = E \, \psi_{c_0}(Y_1 - s)$'nin $0$'daki türevi $-p$'dir. @thm:mzes-convex-normal teoreminin 2. maddesinin ispatı her $h$ için şunu gösterir:
$$ B_n(h) = \tfrac12 p h^2 + U_n h + o_P(1) , \qquad U_n = - \frac{1}{\sqrt n} \sum_i \psi_{c_0}(Y_i) . $$

*Fark.* $g = \psi_{c_n} - \psi_{c_0}$ olsun. $\rho_c(Y - v/\sqrt n)$'nin $v$'ye göre türevi $-\frac{1}{\sqrt n} \psi_c(Y - v/\sqrt n)$'dir, dolayısıyla şu elde edilir:
$$ A_n(h) - B_n(h) = - \int_0^h \frac{1}{\sqrt n} \sum_i g \big( Y_i - \tfrac{v}{\sqrt n} \big) \, dv . $$
$g$ fonksiyonu $\lvert u \rvert \le \min(c_n, c_0)$ olduğu yerde $0$'dır. $\lvert u \rvert \ge \max(c_n, c_0)$ olduğu yerde $(c_n - c_0) \operatorname{sgn}(u)$'dur. Her yerde $\lvert g \rvert \le \lvert c_n - c_0 \rvert$'dır. $j(y) = \operatorname{sgn}(y) \, \mathbf{1}\{\lvert y \rvert > c_0\}$ ve $\delta_n = \lvert c_n - c_0 \rvert + \lvert h \rvert / \sqrt n$ olsun. $\big\lvert \lvert y \rvert - c_0 \big\rvert > \delta_n$ ve $\lvert v \rvert \le \lvert h \rvert$ ise $y$ ve $y - v/\sqrt n$ iki kesme değerinin de aynı yanındadır ve $g(y - v/\sqrt n) = (c_n - c_0) \, j(y)$'dir. Öteki $y$'ler için iki taraf en çok $2 \lvert c_n - c_0 \rvert$ kadar farklıdır. Demek ki bütün $\lvert v \rvert \le \lvert h \rvert$ için şu sağlanır:
$$ \Big\lvert \frac{1}{\sqrt n} \sum_i g \big( Y_i - \tfrac{v}{\sqrt n} \big) \Big\rvert \le \sqrt n \, \lvert c_n - c_0 \rvert \, \big( \lvert P_n j \rvert + 2 q_n \big) , $$
burada $P_n j = \frac1n \sum_i j(Y_i)$'dir ve $q_n$, $Y_i$'lerin $\big\lvert \lvert Y_i \rvert - c_0 \big\rvert \le \delta_n$ olanlarının payıdır.

Ölçek üzerindeki varsayım gereğince $\sqrt n \, \lvert c_n - c_0 \rvert = O_P(1)$'dir. $j$ tek fonksiyondur, dolayısıyla simetriden $E \, j(Y_1) = 0$'dır ve $P_n j \to 0$ olur. Her $\delta > 0$ için $1$'e giden bir olasılıkla $\delta_n \le \delta$'dır. O zaman $q_n$ en çok, $Y_i$'lerin $\big\lvert \lvert Y_i \rvert - c_0 \big\rvert \le \delta$ olanlarının payıdır ve bu pay, aynı olayın $Y_1$ için olasılığına gider. $\delta \to 0$ için bu olasılık $P(\lvert Y_1 \rvert = c_0) = 0$'a gider. Demek ki olasılıkta $q_n \to 0$ olur ve her $h$ için $A_n(h) - B_n(h) = o_P(1)$'dir.

*Sonuç.* Demek ki $A_n$, $V = p$ ve bu $U_n$ ile @eq:mzes-quadratic koşulunu sağlar. @thm:mzes-convex-normal teoreminin 1. maddesi $\hat h_n = - U_n / p + o_P(1)$ verir. Merkezî limit teoremi gereğince $U_n \Rightarrow N(0, E \min(Y_1^2, c_0^2))$ olur ve iddia budur.

*Simetri* iki kez kullanılır: hedef $\theta_0$ olsun diye $E \, \psi_{c_0}(Y_1) = 0$ için ve $E \, j(Y_1) = 0$ için. İkinci ortalama $0$ değilse $\sqrt n \, (c_n - c_0) \, E \, j(Y_1)$ terimi kalır ve ölçeğin hatası limit dağılımına girer.
:::

::: solution exr:mzes-mean-tail
*Madde 1.* $0 < q < 1$ olsun ve $X$, $a^2 q = \sigma^2$ olmak üzere, her biri $\frac q2$ olasılıkla $a$ ya da $-a$, diğer durumlarda $0$ olsun. Ortalama $0$ ve varyans $\sigma^2$'dir. $X_1, \ldots, X_n$'nin tam olarak birinin $0$'dan farklı olma olasılığı $n q (1 - q)^{n - 1}$'dir. Bu olay üzerinde $\lvert \bar X \rvert = \frac an = \frac{\sigma}{n \sqrt q}$'dur.

$0 < x \le 1$ ve $q < 1$ olmak üzere $q = \frac xn$ olsun. O zaman olay üzerinde $\lvert \bar X \rvert = \sigma / \sqrt{n x}$'tir ve olayın olasılığı için şunu ileri sürüyoruz:
$$ x \Big( 1 - \frac xn \Big)^{n - 1} \ge x e^{-x} . $$
Gerçekten, $0 \le y < 1$ için $\ln(1 - y) \ge - \frac{y}{1 - y}$'dir. $y = \frac xn$ ile, $x \le 1$ olduğundan, $(n - 1) \ln(1 - y) \ge - \frac{(n - 1) x}{n - x} \ge -x$ elde ederiz.

$x = 2 \delta$ alın. Bu en çok $\ln 2 < 1$'dir. $\delta \le \frac12 \ln 2$ için $e^{-2\delta} \ge \frac12$ olduğundan olasılık en az $2 \delta e^{-2\delta} \ge \delta$'dır. Olay üzerinde $\lvert \bar X \rvert = \sigma / \sqrt{2 n \delta}$'dır. Dağılım $n$'ye ve $\delta$'ya bağlıdır.

*Madde 2.* $x e^{-x}$ fonksiyonu $[0, 1]$ üzerinde $0$'dan $e^{-1} = 0.368$'e artar. Demek ki $\delta < e^{-1}$ için $x e^{-x} = \delta$ olan tam olarak bir $x(\delta) \in (0, 1)$ vardır. İddia gereğince en az $\delta$ olasılıkla $\lvert \bar X \rvert = \sigma / \sqrt{n \, x(\delta)}$'dır. $x(\delta) = e^{x(\delta)} \delta$'dır ve $\delta \to 0$ için $x(\delta) \to 0$ olur. Demek ki her $n$ için $2$ çarpanının yerine $e^{x(\delta)} \to 1$ konabilir. Chebyshev eşitsizliğinin çarpanı $1$'dir, dolayısıyla eşitsizlik bu çarpan farkıyla keskindir.

*Madde 3.* Bir $C$ sabitinin bu özelliği taşıdığını varsayın. $\delta \ln \frac1\delta \to 0$ olduğundan küçük $\delta$ için $\frac{1}{2 \delta} > C^2 \ln \frac1\delta$'dır. O zaman $\sigma / \sqrt{2 n \delta} > C \sigma \sqrt{\ln(1/\delta)/n}$ olur. $\delta < \frac12 \ln 2$ için 1. maddedeki olasılık en az $2 \delta e^{-2 \delta} > \delta$'dır. Demek ki bu dağılım için hata, $\delta$'dan büyük bir olasılıkla, $C \sigma \sqrt{\ln(1/\delta)/n}$'nin üstündedir ve bu bir çelişkidir.
:::

::: solution exr:mzes-coverage
Şekil parametresi $2$ ve ortalaması $1$ olan gama dağılımının bir değeri, ortalaması $1$ olan iki bağımsız üstel değişkenin toplamının yarısıdır. Sandviçli aralık, $\hat v = \frac1n \sum_i (x_i - \bar x)^2$ olmak üzere $\bar X \pm 1.96 \sqrt{\hat v / n}$'dir: burada $\hat V = \bar x^{-2}$ ve $\hat S = \hat v \, \bar x^{-4}$'tür. Her $n$ için $40\,000$ örneklemle paylar şöyledir:

| $n$ | olağan aralık | sandviçle |
| --- | --- | --- |
| $20$ | $0.983$ | $0.912$ |
| $50$ | $0.990$ | $0.934$ |
| $200$ | $0.993$ | $0.945$ |
| limit | $0.994$ | $0.950$ |

Olağan aralık fazla uzundur ve $\theta_0$'ı fazla sık içerir. Sandviçli aralığın limiti doğrudur, ama küçük bir $n$ için $\theta_0$'ı fazla seyrek içerir, çünkü çarpık bir dağılımda $\hat v$ sık sık fazla küçüktür. Program, `examples/P7/mest/mest_test.go` içindeki `TestGammaCoverage`'dır.
:::

::: solution exr:mzes-lean
Metindeki gibi, en az $\varepsilon$ olan bir hata $2 \Delta_n \ge \eta$ olmasını zorunlu kılar. Demek ki olay $\{\Delta_n \ge \frac\eta2\}$'nin içindedir ve ölçüsü $0$'a gider.

```lean
open MeasureTheory Filter

example {Ω Θ : Type*} [MeasurableSpace Ω] [PseudoMetricSpace Θ] {μ : Measure Ω}
    (M : Θ → ℝ) (Mn : ℕ → Ω → Θ → ℝ) (θ₀ : Θ) (est : ℕ → Ω → Θ) (Δ : ℕ → Ω → ℝ)
    (hΔ : ∀ n ω θ, |Mn n ω θ - M θ| ≤ Δ n ω)
    (hlim : TendstoInMeasure μ Δ atTop (fun _ => 0))
    (hsep : ∀ ε > 0, ∃ η > 0, ∀ θ, ε ≤ dist θ θ₀ → M θ ≤ M θ₀ - η)
    (hest : ∀ n ω, Mn n ω θ₀ ≤ Mn n ω (est n ω)) :
    TendstoInMeasure μ est atTop (fun _ => θ₀) := by
  rw [tendstoInMeasure_iff_dist] at hlim ⊢
  intro ε hε
  obtain ⟨η, hη, h⟩ := hsep ε hε
  refine tendsto_of_tendsto_of_tendsto_of_le_of_le tendsto_const_nhds
    (hlim (η / 2) (half_pos hη)) (fun _ => zero_le) (fun n => measure_mono ?_)
  intro ω hω
  have h1 := h _ hω
  have h2 := abs_le.mp (hΔ n ω (est n ω))
  have h3 := abs_le.mp (hΔ n ω θ₀)
  have h4 := hest n ω
  show η / 2 ≤ dist (Δ n ω) 0
  rw [Real.dist_eq, sub_zero]
  linarith [h2.2, h3.1, le_abs_self (Δ n ω)]
```

Yalnızca $M_n(\theta_0) \le M_n(\hat\theta_n)$ kullanılır, $\hat\theta_n$'nin bir en yüksek nokta olduğu kullanılmaz. $\mu$ ölçüsünün bir olasılık olması ve hiçbir fonksiyonun ölçülebilir olması gerekmez.
:::
