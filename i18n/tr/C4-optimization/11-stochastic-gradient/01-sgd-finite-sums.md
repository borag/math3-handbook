---
title: "Sonlu toplamlar ve stokastik gradyanlar"
source: content/C4-optimization/11-stochastic-gradient/01-sgd-finite-sums.md
source_hash: "b71f045a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir modeli veriye uydurma problemlerinin çoğu aynı biçimdedir: minimize edilecek fonksiyon, her örnek için bir terim olmak üzere, veri üzerinden bir ortalamadır.

## Sonlu toplamlar

::: definition def:sgd-finite-sum (Sonlu toplam problemi)
Her $f_i \colon \mathbb{R}^d \to \mathbb{R}$ terimi türevlenebilir olmak üzere,
$$ f(x) = \frac1n \sum_{i=1}^n f_i(x) $$ {#eq:sgd-finite-sum}
fonksiyonunu $x \in \mathbb{R}^d$ üzerinde minimize etme problemine **sonlu toplam problemi** (finite-sum problem) denir. Bir minimum noktası için $x^*$ ve $f^* = f(x^*)$ yazarız.
:::

::: lean def:sgd-finite-sum
:::

$f$'nin gradyanı terimlerin gradyanlarının ortalamasıdır: $\nabla f(x) = \frac1n \sum_i \nabla f_i(x)$. Bu yüzden $f$'nin bir gradyanı $n$ terim gradyanına mal olur. Bu bölümdeki bütün yöntemlerin işini terim gradyanı sayısıyla ölçeriz. Veri üzerinden bir *geçiş*, bunlardan $n$ tanesidir, yani $f$'nin bir gradyanının maliyetidir.

En küçük kareler sonlu bir toplamdır. $a_1, \dots, a_n \in \mathbb{R}^d$, bir $A$ matrisinin satırları ve $b \in \mathbb{R}^n$ olsun. O zaman
$$ f(x) = \frac{1}{2n} \lVert Ax - b \rVert^2 = \frac1n \sum_{i=1}^n \frac12 \big( \langle a_i, x \rangle - b_i \big)^2 , \qquad \nabla f_i(x) = \big( \langle a_i, x \rangle - b_i \big) a_i . $$
$f$'nin Hesse matrisi $A^{\mathsf T} A / n$'dir, dolayısıyla $f$, $L = \lambda_{\max}(A^{\mathsf T} A)/n$ ile L-pürüzsüzdür. $f_i$ teriminin Hesse matrisi $a_i a_i^{\mathsf T}$'dir ve $f_i$, $\lVert a_i \rVert^2$ sabitiyle L-pürüzsüzdür. @fig:sgd-opening içindeki problemde $\mathbb{R}^{10}$ içinde $n = 1000$ satır vardır, $L = 0.341$ ve Hesse matrisinin en küçük özdeğeri $\mu = 0.0208$'dir.

Genel duruma **ampirik risk minimizasyonu** (empirical risk minimization) denir. Elimizde $i = 1, \dots, n$ için $(a_i, y_i)$ örnekleri, parametreleri $x$ olan bir model ve modelin $(a, y)$ örneğindeki hatasını ölçen bir $\ell(x; a, y) \ge 0$ kaybı vardır. Ampirik risk, $\frac1n \sum_i \ell(x; a_i, y_i)$ ortalama kaybıdır; bu, $f_i(x) = \ell(x; a_i, y_i)$ olan sonlu bir toplamdır. $\frac{\lambda}{2} \lVert x \rVert^2$ gibi bir ceza her terimin içine konabilir.

## Stokastik gradyanlar

::: definition def:sgd-stochastic-gradient (Stokastik gradyan)
$f$, @eq:sgd-finite-sum biçiminde sonlu bir toplam olsun ve $i$ indisi $\{1, \dots, n\}$ üzerinde düzgün dağılsın, yani her indisin olasılığı $1/n$ olsun. $\nabla f_i(x)$ [[random-variable-school|rastgele değişkenine]] $f$'nin $x$ noktasındaki **stokastik gradyan**ı (stochastic gradient) denir. Onun $x$ noktasındaki varyansı şudur:
$$ \sigma^2(x) = \frac1n \sum_{i=1}^n \lVert \nabla f_i(x) - \nabla f(x) \rVert^2 . $$ {#eq:sgd-variance}
:::

::: lean def:sgd-stochastic-gradient
:::

Stokastik gradyan bir terim gradyanına mal olur. Bu bir rastgele vektördür ve rastgele indis üzerinden, ileride de bir çalıştırmanın bütün rastgele indisleri üzerinden alınan [[expected-value|beklenen değeri]] $\mathbb{E}$ ile yazarız.

::: proposition prop:sgd-unbiased (Stokastik gradyan yansızdır)
Her $x$ için $\mathbb{E}\, \nabla f_i(x) = \nabla f(x)$ olur ve
$$ \mathbb{E} \lVert \nabla f_i(x) - \nabla f(x) \rVert^2 = \sigma^2(x) = \frac1n \sum_{i=1}^n \lVert \nabla f_i(x) \rVert^2 - \lVert \nabla f(x) \rVert^2 . $$ {#eq:sgd-variance-shortcut}
:::

::: proof
Her indisin olasılığı $1/n$'dir, dolayısıyla $\mathbb{E}\, \nabla f_i(x) = \frac1n \sum_i \nabla f_i(x)$ olur ve bu $\nabla f(x)$'tir. @eq:sgd-variance-shortcut içindeki ilk eşitlik @eq:sgd-variance tanımıdır. İkincisi için $\lVert \nabla f_i(x) - \nabla f(x) \rVert^2 = \lVert \nabla f_i(x) \rVert^2 - 2 \langle \nabla f_i(x), \nabla f(x) \rangle + \lVert \nabla f(x) \rVert^2$ açılımını yazın ve $i$ üzerinden ortalama alın. Önermenin ilk iddiasına göre ortadaki terimin ortalaması $-2 \lVert \nabla f(x) \rVert^2$'dir. Bu, @thm:rvr-shortcut ile verilen $\operatorname{Var} X = \mathbb{E} X^2 - (\mathbb{E} X)^2$ kısa yol kuralının her elemana uygulanıp toplanmış hâlidir.
:::

::: lean prop:sgd-unbiased
:::

Demek ki stokastik gradyan ortalamada doğrudur: $\nabla f(x)$'in yansız bir kestirimidir. Hatası $\sigma^2(x)$ ile ölçülür. Bir minimum noktasında $\nabla f(x^*) = 0$'dır ve @eq:sgd-variance-shortcut, $\sigma^2(x^*) = \frac1n \sum_i \lVert \nabla f_i(x^*) \rVert^2$ verir. Bu, her $i$ için $\nabla f_i(x^*) = 0$ olmadıkça pozitiftir; bu istisna ise bir en küçük kareler problemi bütün satırlarına kesin olarak uyduğunda ortaya çıkar.

$a_1, \dots, a_n$ sayılar olsun ve $\mathbb{R}$ üzerinde $f_i(x) = \frac12 (x - a_i)^2$ olsun. O zaman $f(x) = \frac{1}{2n} \sum_i (x - a_i)^2$, en küçük değerini $\bar a = \frac1n \sum_i a_i$ ortalamasında alır ve $\nabla f_i(x) - \nabla f(x) = \bar a - a_i$ olur. Dolayısıyla her $x$ için $\sigma^2(x) = \frac1n \sum_i (a_i - \bar a)^2$'dir: stokastik gradyanın varyansı, sayıların $\sigma^2$ varyansıdır ve bütün noktalarda aynıdır. Bu probleme *ortalama örneği* deriz.

::: check chk:sgd-finite-sums
$0, 1, 5$ sayılarıyla ortalama örneğini alın. $\bar a$ ve $\sigma^2$ değerlerini bulun. $x = 1$ noktasındaki üç stokastik gradyanı yazın ve @prop:sgd-unbiased ile @eq:sgd-variance-shortcut iddialarını kontrol edin. $x = \bar a$ noktasında en güçlü çeken terim hangisidir?
:::

## Lojistik regresyon

Örnekler $(a_i, y_i)$ olsun; burada $a_i \in \mathbb{R}^d$ ve $y_i \in \{-1, 1\}$ etiketlerdir. Doğrusal bir model $\operatorname{sign} \langle a, x \rangle$ etiketini öngörür. Lojistik regresyon her etikete bir olasılık verir: $a$'nın $y$ etiketinin olasılığı $1/(1 + e^{-y \langle a, x \rangle})$'tir. Bu, S24'teki [[logistic-function|lojistik fonksiyonun]] $y \langle a, x \rangle$ noktasındaki değeridir (@def:twf-logistic) ve @prop:twf-logistic gereğince iki etiketin olasılıkları toplamı $1$'dir. $m = y \langle a, x \rangle$ niceliği örneğin marjinidir. Model doğru etiketi öngördüğünde pozitiftir, bunu güvenle yaptığında ise büyüktür.

::: definition def:sgd-logistic-loss (Lojistik kayıp)
$\ell(m) = \log(1 + e^{-m})$ değerine $m$ marjininin **lojistik kayıp** (logistic loss) değeri denir. $\lambda \ge 0$ cezalı lojistik regresyon şu sonlu toplamı minimize eder:
$$ f(x) = \frac1n \sum_{i=1}^n f_i(x) , \qquad f_i(x) = \log\big( 1 + e^{-y_i \langle a_i, x \rangle} \big) + \frac{\lambda}{2} \lVert x \rVert^2 . $$ {#eq:sgd-logistic}
:::

::: lean def:sgd-logistic-loss
:::

$\ell(m)$ kaybı, doğru etiketin olasılığının logaritmasının eksi işaretlisidir. Dolayısıyla $\lambda = 0$ için lojistik regresyon, gözlenen etiketlerin en olası olduğu parametreleri seçer. @fig:sgd-logistic içindeki resim onu, hataları sayan kayıpla ve destek vektör makinelerinin $\max(0, 1 - m)$ menteşe kaybıyla karşılaştırır. Hata sayısının türevi, türevlenebilir olduğu her yerde $0$'dır, bu yüzden gradyan yöntemleri onu kullanamaz. Lojistik kayıp, $1/\log 2$ çarpanı farkıyla, onun için pürüzsüz ve dışbükey bir sınırdır.

::: figure fig:sgd-logistic {fig=c4-sgd-logistic width=1}
$m = y \langle a, x \rangle$ marjinine karşı üç kayıp. Hataları sayan kayıp $m \le 0$ için $1$, $m > 0$ için $0$'dır. $\max(0, 1 - m)$ menteşe kaybı dışbükeydir ve $m = 1$'de bir köşesi vardır. $\log(1 + e^{-m})$ lojistik kaybı dışbükey ve pürüzsüzdür; $m = 0$'da değeri $\log 2 = 0.693$, eğimi $-\frac12$'dir. $\max(0, -m)$'nin üstünde kalır ve onun en çok $\log 2$ kadar üstündedir.
:::

::: proposition prop:sgd-logistic-gradient (Lojistik kaybın gradyanı)
Lojistik kaybın türevleri $\ell'(m) = -1/(1 + e^{m})$ ve $\ell''(m) = 1/\big((1 + e^m)(1 + e^{-m})\big)$'dir ve $0 < \ell''(m) \le \frac14$ olur. $m_i = y_i \langle a_i, x \rangle$ olmak üzere @eq:sgd-logistic toplamının terimleri şunları sağlar:
$$ \nabla f_i(x) = -\frac{y_i}{1 + e^{m_i}} \, a_i + \lambda x , \qquad \nabla^2 f_i(x) = \ell''(m_i) \, a_i a_i^{\mathsf T} + \lambda I . $$ {#eq:sgd-logistic-gradient}
:::

::: proof
$\log(1 + e^{-m})$'nin türevi $-e^{-m}/(1 + e^{-m}) = -1/(1 + e^m)$'dir. Bunun türevi $e^m/(1 + e^m)^2$'dir ve $1/\big((1 + e^m)(1 + e^{-m})\big)$'ye eşittir. Payda $2 + e^m + e^{-m} \ge 4$'tür, dolayısıyla $0 < \ell''(m) \le \frac14$ olur. Zincir kuralı gereğince $\ell(y_i \langle a_i, x \rangle)$'in gradyanı $\ell'(m_i) y_i a_i$, Hesse matrisi ise $y_i^2 = 1$ ile $\ell''(m_i) y_i^2 a_i a_i^{\mathsf T}$'dir. Ceza $\lambda x$ ve $\lambda I$ ekler.
:::

::: lean prop:sgd-logistic-gradient
:::

Bir terimin gradyanı, $a_i$'nin bir katı ile cezanın toplamıdır. Marjini büyük olan bir örnek $x$'i az hareket ettirir.

::: proposition prop:sgd-logistic-convex (Lojistik regresyon dışbükey ve pürüzsüzdür) {lean="none: the smoothness constant of the sum needs the largest eigenvalue of a matrix, which is long to link to smoothness in Lean"}
@eq:sgd-logistic toplamının her $f_i$ terimi dışbükeydir ve $\lVert a_i \rVert^2/4 + \lambda$ sabitiyle L-pürüzsüzdür. $f$ toplamı, satırları $a_i$ olan $A$ matrisi için $L = \lambda_{\max}(A^{\mathsf T} A)/(4n) + \lambda$ ile L-pürüzsüzdür. $\lambda > 0$ olduğunda her $f_i$ ve $f$, $\lambda$ modülüyle kuvvetli dışbükeydir.
:::

::: proof
Bir $u$ birim vektörü için $u^{\mathsf T} a_i a_i^{\mathsf T} u = \langle a_i, u \rangle^2 \le \lVert a_i \rVert^2$ olur. Dolayısıyla @eq:sgd-logistic-gradient, $\lambda I \preceq \nabla^2 f_i(x) \preceq (\lVert a_i \rVert^2/4 + \lambda) I$ verir. Hesse matrislerinin ortalaması $\nabla^2 f(x) \preceq \frac{1}{4n} \sum_i a_i a_i^{\mathsf T} + \lambda I = \frac{1}{4n} A^{\mathsf T} A + \lambda I$ koşulunu sağlar. Dışbükeylik @prop:cvxf-hessian-test önermesinden, pürüzsüzlük ve kuvvetli dışbükeylik ise @prop:cvxf-hessian-bounds önermesinden çıkar.
:::

$\ell''$ üzerindeki $\frac14$ sınırına yalnızca $m = 0$'da ulaşılır ve büyük marjinler için $\ell''(m)$ küçüktür. Bu yüzden kuvvetli dışbükeylik cezadan gelir ve $\lambda$ çoğu zaman küçüktür. @fig:sgd-svrg içindeki lojistik problemde $\mathbb{R}^{10}$ içinde $n = 1000$ örnek vardır ve $\lambda = 10^{-3}$'tür. Sabitleri $f$ için $L = 0.0839$, terimler için $L_{\max} = \max_i \lVert a_i \rVert^2/4 + \lambda = 0.552$ ve $\mu \ge \lambda = 10^{-3}$'tür.

::: check chk:sgd-logistic
$a = (1, 2)$ ve $y = -1$ olan bir örnek alın ve $\lambda = 0$ olsun. $x = (1, 0)$ noktasında marjini, kaybı ve @eq:sgd-logistic-gradient ile gradyanı hesaplayın. Negatif gradyan boyunca küçük bir adım marjini artırır mı, azaltır mı?
:::
