---
title: Anderson lemması
source: content/P7-mathematical-statistics/12-convolution-theorem/04-cvlm-anderson.md
source_hash: "dd38b849"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her düzenli limit dağılımı, gürültü eklenmiş $N(0, \Sigma)$'dır. Gürültü bir hatayı her zaman kötüleştirir mi? Varyans için evet. Başka kayıplar için bu, kayıp üzerinde bir koşul ve dışbükey kümeler üzerine bir teorem gerektirir.

## Kayıplar

::: definition def:cvlm-bowl (Çanak biçimli kayıp)
Ölçeklenmiş hata için bir $\ell \colon \mathbb{R}^m \to [0, \infty)$ kaybı, her $c \ge 0$ için $\{x : \ell(x) \le c\}$ kümesi kapalı, dışbükey ve $0$'a göre simetrikse bir **çanak biçimli kayıp**tır (bowl-shaped loss). Bu küme boş olabilir.
:::

- $\lvert x \rvert^2$, $\lvert x \rvert$ ve $c \ge 0$ ile $\mathbf{1}\{\lvert x \rvert > c\}$ fonksiyonları çanak biçimlidir; çanak biçimli bir $\ell$ ve $K > 0$ için $\min \{\ell, K\}$ de öyledir. $\mathbf{1}\{\lvert x \rvert > c\}$ ve $\min \{\lvert x \rvert^2, K\}$ fonksiyonları dışbükey değildir.
- $c > 0$ için $\mathbf{1}\{\lvert x \rvert \ge c\}$ fonksiyonu çanak biçimli değildir, çünkü $\{\lvert x \rvert < c\}$ kapalı değildir.

Boş olmayan bir $\{\ell \le c\}$ kümesi $x$'i, $-x$'i ve dolayısıyla $0$'ı içerir. Demek ki $\ell(0)$ en küçük değerdir. Kümeler kapalı olduğundan $\ell$ *alttan yarı süreklidir*: $x_n \to x$ ise $\liminf \ell(x_n) \ge \ell(x)$ olur. Böyle bir kayıp için dağılımda bir limit tek yönlü bir eşitsizlik verir:
$$ Y_n \Rightarrow Y \quad \text{ise} \quad \liminf_{n \to \infty} E \, \ell(Y_n) \ge E \, \ell(Y) . $$ {#eq:cvlm-lsc}
Gerçekten de $E \, \ell(Y_n) = \int_0^\infty P(\ell(Y_n) > c) \, dc$'dir. $\{\ell > c\}$ kümesi açıktır, dolayısıyla $\liminf P(\ell(Y_n) > c) \ge P(\ell(Y) > c)$ olur (@thm:wconv-portmanteau). Şimdi Fatou lemmasını kullanın. Burada ve aşağıda ortalamalar $\infty$ olabilir.

## İntegraller için bir eşitsizlik

::: lemma lem:cvlm-prekopa-leindler (Prékopa ve Leindler) {lean="none: not in Mathlib"}
$0 < \lambda < 1$ olsun ve $f, g, q \colon \mathbb{R}^d \to [0, \infty]$ şunu sağlayan Borel fonksiyonları olsun:
$$ q \big( (1 - \lambda) x + \lambda y \big) \ge f(x)^{1 - \lambda} g(y)^\lambda \qquad \text{şunların hepsi için: } x, y . $$ {#eq:cvlm-pl-condition}
O zaman şu sağlanır:
$$ \int q \, dx \ge \Big( \int f \, dx \Big)^{1 - \lambda} \Big( \int g \, dx \Big)^\lambda . $$ {#eq:cvlm-pl}
Burada $0 \cdot \infty = 0$'dır.
:::

::: proof
Bir $C$ kümesinin Lebesgue ölçüsünü $\lvert C \rvert$ ile gösteririz.

*Doğru üzerindeki kümeler.* $C, D \subset \mathbb{R}$ kompakt ve boş olmayan kümeler olsun. O zaman $\lvert C + D \rvert \ge \lvert C \rvert + \lvert D \rvert$'dir. $C$ ve $D$'nin ötelenmesi ölçüleri değiştirmez, bu yüzden $\max C = 0 = \min D$ olsun. O zaman $C + D$, $C$'yi ve $D$'yi içerir ve bu iki kümenin ortak noktası yalnızca $0$'dır.

*Boyut 1, sınırlı fonksiyonlar.* $\int f$ ya da $\int g$ $0$ ise ispatlanacak bir şey yoktur. Değilse $F$ ve $G$, $f$ ve $g$'nin supremumları olsun ve $F, G < \infty$ olsun. $f$'yi $F$'ye, $g$'yi $G$'ye ve $q$'yu $F^{1 - \lambda} G^\lambda$'ya böleriz. O zaman @eq:cvlm-pl-condition hâlâ geçerlidir ve @eq:cvlm-pl eşitsizliğinin iki tarafına aynı çarpan gelir. Bu yüzden $F = G = 1$ olsun. $0 < t < 1$ için $\{f > t\}$ ve $\{g > t\}$ kümeleri boş değildir. $f(x) > t$ ve $g(y) > t$ ise $q((1 - \lambda) x + \lambda y) > t$'dir. Demek ki boş olmayan bütün kompakt $C \subseteq \{f > t\}$ ve $D \subseteq \{g > t\}$ kümeleri için şu sağlanır:
$$ \lvert \{q > t\} \rvert \ge \lvert (1 - \lambda) C + \lambda D \rvert \ge (1 - \lambda) \lvert C \rvert + \lambda \lvert D \rvert . $$
Bir Borel kümesinin Lebesgue ölçüsü, kompakt alt kümeleri üzerinden alınan supremumdur. Demek ki $\lvert \{q > t\} \rvert \ge (1 - \lambda) \lvert \{f > t\} \rvert + \lambda \lvert \{g > t\} \rvert$'dir. $t \in (0, 1)$ üzerinden integral alırız. $f, g \le 1$ olduğundan şu elde edilir:
$$ \int q \ge (1 - \lambda) \int f + \lambda \int g \ge \Big( \int f \Big)^{1 - \lambda} \Big( \int g \Big)^\lambda , $$
Son adım, ağırlıklı aritmetik ve geometrik ortalamalar arasındaki eşitsizliktir.

*Boyut 1, bütün fonksiyonlar.* $\min \{f, K\}$ ve $\min \{g, K\}$ fonksiyonları aynı $q$ ile @eq:cvlm-pl-condition koşulunu sağlar. $K \to \infty$ alın ve monoton yakınsaklığı kullanın.

*Daha yüksek boyutlar.* Lemma $d - 1$ boyutta geçerli olsun ve $\mathbb{R}^d$'nin noktalarını $r \in \mathbb{R}$ ile $(x, r)$ biçiminde yazın. $\bar f(r) = \int f(x, r) \, dx$ olsun; $\bar g$ ve $\bar q$'yu aynı biçimde tanımlayın. Bunlar Borel fonksiyonlarıdır (@thm:fub-tonelli). $r_0, r_1$ ve $r = (1 - \lambda) r_0 + \lambda r_1$'i sabitleyin. $f(\cdot, r_0)$, $g(\cdot, r_1)$ ve $q(\cdot, r)$ fonksiyonları koşulu $d - 1$ boyutta sağlar, dolayısıyla $\bar q(r) \ge \bar f(r_0)^{1 - \lambda} \bar g(r_1)^\lambda$'dır. Bu, doğru üzerinde $\bar f, \bar g, \bar q$ için koşuldur. Boyutun 1 olduğu durum @eq:cvlm-pl eşitsizliğini verir.
:::

@fig:cvlm-prekopa doğru üzerinde bir durumu gösterir.

::: figure fig:cvlm-prekopa {fig=p7-cvlm-prekopa width=0.8}
Doğru üzerinde iki yoğunluk $f$ (düz) ve $g$ (kesikli) ve $\lambda = \frac12$ için @eq:cvlm-pl-condition koşulunu sağlayan en küçük $q$ fonksiyonu (kalın, renkli). $q$'nun $z$ noktasındaki değeri, $\frac{x + y}{2} = z$ olan bütün çiftler üzerinden $\sqrt{f(x) g(y)}$'nin en büyük değeridir. $q$'nun altındaki alan $1.19$'dur ve lemma bunun en az $1$ olduğunu söyler.
:::

## Lemma

Sıradaki sonuç **Anderson lemması**dır (Anderson's lemma).

::: lemma lem:cvlm-anderson (Anderson) {lean="none: not in Mathlib"}
$Z$'nin $\mathbb{R}^m$ üzerindeki dağılımı $N(0, \Sigma)$ olsun; burada $\Sigma$ tekil olabilir.

1. $C \subseteq \mathbb{R}^m$ kapalı, dışbükey ve $0$'a göre simetrik olsun. O zaman her $\theta \in \mathbb{R}^m$ için şu sağlanır:
$$ P(Z + \theta \in C) \le P(Z \in C) . $$ {#eq:cvlm-anderson}
2. $\ell$ çanak biçimli olsun ve $W$, $Z$'den bağımsız bir rastgele vektör olsun. O zaman şu sağlanır:
$$ E \, \ell(Z + W) \ge E \, \ell(Z) . $$ {#eq:cvlm-noise}
:::

::: proof
*Madde 1.* $U$, $\mathbb{R}^m$ üzerinde standart normal ve $A A^{\mathsf T} = \Sigma$ olmak üzere $Z = A U$ yazın. $p(x)$, $U$'nun yoğunluğu, yani bir sabit çarpı $e^{-\lvert x \rvert^2/2}$ olsun ve şunları alalım:
$$ \begin{aligned} f(x) &= p(x) \mathbf{1} \{A x + \theta \in C\} , \\ g(x) &= p(x) \mathbf{1} \{A x - \theta \in C\} , \\ q(x) &= p(x) \mathbf{1} \{A x \in C\} . \end{aligned} $$
@eq:cvlm-pl-condition koşulunu $\lambda = \frac12$ için kontrol ederiz. $f(x) g(y) \ne 0$ ise $A x + \theta$ ve $A y - \theta$, $C$'dedir, dolayısıyla ortadaki $A \frac{x + y}{2}$ noktası da $C$'dedir. Ayrıca $\lvert \frac{x + y}{2} \rvert^2 \le \frac12 \lvert x \rvert^2 + \frac12 \lvert y \rvert^2$'dir, dolayısıyla $p(\frac{x + y}{2}) \ge \sqrt{p(x) p(y)}$ olur. Koşul sağlanır ve @eq:cvlm-pl şunu verir:
$$ P(Z \in C) \ge \sqrt{P(Z + \theta \in C) \, P(Z - \theta \in C)} . $$
$C$ kümesi simetriktir ve $- Z$'nin dağılımı $Z$'ninkidir, dolayısıyla sağdaki iki olasılık eşittir.

*Madde 2.* Her $c \ge 0$ için Madde 1'i $\{\ell \le c\}$ kümesine ve $W$'nin sabit bir değerine uygulayın ve $W$ üzerinden ortalama alın. Bu, $P(\ell(Z + W) > c) \ge P(\ell(Z) > c)$ verir. $c \in (0, \infty)$ üzerinden integral alın.
:::

Doğru üzerinde iki integral doğrudan karşılaştırılabilir (@exr:cvlm-interval-lean).

::: example ex:cvlm-interval (Bir aralık ve üç kayıp)
$Z \sim N(0, 1)$ ve $C = [-1, 1]$ olsun. $C$'nin $N(\theta, 1)$ altındaki kütlesi $\Phi(1 - \theta) - \Phi(-1 - \theta)$'dır. $\theta = 0, 1, 2$ için bu $0.683$, $0.477$ ve $0.157$'dir. @fig:cvlm-anderson düzlemde bir kümeyi gösterir.

$x^2$, $\lvert x \rvert$ ve $\mathbf{1}\{\lvert x \rvert > 1\}$ kayıpları için $Z$'nin ortalama kaybı $1$, $\sqrt{2/\pi} = 0.798$ ve $0.317$'dir. Varyansı 1 olan normal bir ortalamanın hiçbir düzenli kestiricisinin ortalama kaybı limitte bundan küçük değildir.
:::

::: figure fig:cvlm-anderson {fig=p7-cvlm-anderson width=0.98 panels=2}
Düzlemde normal bir yoğunluğun düzey eğrileri (gri) ve dışbükey, simetrik bir $C$ kümesi. (a) Yerindeki kümenin kütlesi $0.662$'dir. (b) $- \theta$ vektörü kadar taşınmış küme. Kütlesi olan $0.343$, $Z + \theta \in C$ olasılığıdır.
:::

$T_n$, @thm:cvlm-convolution içindeki gibi düzenli olsun, dolayısıyla $L$, $Z \sim N(0, \Sigma)$ ve bağımsız bir $R$ ile $Z + R$'nin dağılımıdır. @eq:cvlm-lsc ve @eq:cvlm-noise gereğince her çanak biçimli $\ell$ ve her $h$ için şu sağlanır:
$$ \liminf_{n \to \infty} E_{n,h} \, \ell \big( \sqrt n \, ( T_n - \psi(\theta_0 + \tfrac{h}{\sqrt n}) ) \big) \ge E \, \ell(Z) . $$ {#eq:cvlm-regular-loss}
Demek ki $N(0, \Sigma)$, düzenli kestiriciler arasında, bütün çanak biçimli kayıplar için birden en iyi limit dağılımıdır.

::: check chk:cvlm-anderson
1. $\ell(x) = \lvert x_1 \rvert + \mathbf{1}\{x_2 \ne 0\}$, $\mathbb{R}^2$ üzerinde çanak biçimli midir?
2. $Z \sim N(0, 1)$ ve $\frac12$ olasılıklarla $W = \pm 1$ olsun. $P(\lvert Z + W \rvert \le 1)$ ile $P(\lvert Z \rvert \le 1)$'i karşılaştırın.
3. Madde 1'in ispatının hangi adımı $C = [0, 2]$ için geçerli olmaz?
:::
