---
title: Portmanteau teoremi
source: content/P3-probability-theory/05-weak-convergence/02-wconv-portmanteau.md
source_hash: "c8f5dea8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Zayıf yakınsaklık fonksiyonlar aracılığıyla tanımlanır. Bu kısım onu kümeler üzerine önermelere çevirir. Bu çevirinin beş denk biçimi vardır ve bunlar **portmanteau teoremi** (portmanteau theorem) adıyla bilinen tek bir teoremde toplanır. Portmanteau bir yol çantasıdır ve teorem de birçok önermeyi tek bir yerde taşır. Teoremden önce iki örnek, kümelerde neyin ters gidebileceğini gösterir.

## İki örnek

::: example ex:wconv-shrinking-normal (Bir noktaya büzülen normal dağılım)
$\mu_s$, $N(0, s^2)$ normal dağılımı olsun. $s \to 0$ iken $\mu_s \Rightarrow \delta_0$ olur; $\delta_0$, $0$ noktasındaki nokta kütlesidir. Gerçekten, $f \in C_b(\mathbb{R})$ ve standart normal $Z$ için baskın yakınsaklık teoremi gereğince $\int f \, d\mu_s = \mathbb{E}[f(sZ)] \to f(0)$ olur.

$F = [0, 1]$ kapalı kümesini ve $G = (0, 1)$ açık kümesini alın. İkisinin kütlesi de $\mu_s(F) = \mu_s(G) = \Phi(1/s) - \frac12$'dir. Bu değer $s = 0.5$ için $0.4772$'dir; $s = 0.2$ ve $s = 0.08$ için yuvarlanınca $0.5000$ olur. Limit, $F$'ye $1$ kütlesini, $G$'ye $0$ kütlesini verir. Böylece şunlar elde edilir:
$$ \lim_{s \to 0} \mu_s(F) = \tfrac12 < 1 = \delta_0(F) , \qquad \lim_{s \to 0} \mu_s(G) = \tfrac12 > 0 = \delta_0(G) . $$
:::

@fig:wconv-portmanteau, $\mu_s$ dağılımlarının yoğunluklarını $F$ ve $G$ kümeleriyle birlikte çizer.

::: figure fig:wconv-portmanteau {fig=p3-wconv-portmanteau width=1.0 panels=2}
$s = 0.5$, $0.2$ ve $0.08$ için $N(0, s^2)$ yoğunlukları, $2$ yüksekliğinde kesilmiş olarak. Limit $\delta_0$, $0$ noktasındadır. (a) Uç noktaları dolu çizilen $F = [0, 1]$ kapalı kümesi $0$'ı içerir: kütlesi limitte yukarı sıçrar. (b) Uç noktaları boş çizilen $G = (0, 1)$ açık kümesi $0$'ı içermez: kütlesi limitte düşer.
:::

::: example ex:wconv-point-masses (Hareket eden nokta kütleleri)
Bir metrik uzayda $x_n \to x$ olsun. O zaman $\delta_{x_n} \Rightarrow \delta_x$ olur, çünkü sınırlı ve sürekli her $f$ için $\int f \, d\delta_{x_n} = f(x_n) \to f(x)$'tir. Doğru üzerinde $x_n = 1/n$, $x = 0$ ve $A = (0, 1]$ kümesini alın. O zaman her $n$ için $\delta_{1/n}(A) = 1$, ama $\delta_0(A) = 0$'dır. $A$'nın sınırı $\{0, 1\}$'dir ve limit bütün kütlesini bu sınıra koyar.
:::

@fig:wconv-boundary nokta kütlelerini, $A$ kümesini ve $\delta_{1/n}(A)$ değerlerini çizer.

::: figure fig:wconv-boundary {fig=p3-wconv-boundary width=1.0 panels=2}
(a) $\delta_{1/n}$ dağılımlarının $1/n$ atomları, $0$'da açık olan $A = (0, 1]$ kümesi ve limit $\delta_0$'ın $0$ sınır noktasındaki atomu. (b) $\delta_0(A) = 0$ değerine (kesikli) yakınsamayan $\delta_{1/n}(A) = 1$ değerleri (dolu) ve $f(0) = 1$ değerine yakınsayan, $f(x) = \max(0, 1 - 2x)$ sürekli fonksiyonunun $f(1/n)$ değerleri (boş).
:::

İki örnekte de sorun kümenin sınırındadır. Limitin kapalı bir kümedeki kütlesi en az kütlelerin limiti kadardır, açık bir kümedeki kütlesi ise en çok onun kadardır. Sınırında limit kütlesi olmayan kümeler iyi davranır.

::: definition def:wconv-continuity-set (Süreklilik kümesi)
$\mu$, bir $S$ metrik uzayı üzerinde bir dağılım olsun. Bir $A \subseteq S$ Borel kümesinin $\partial A = \overline{A} \setminus A^\circ$ sınırı için $\mu(\partial A) = 0$ ise $A$'ya $\mu$'nün bir **süreklilik kümesi** (continuity set) denir.
:::

$\mathbb{R}$ üzerinde dağılım fonksiyonu $F$ olan bir dağılım için $(a, b]$ aralığı, ancak ve ancak $F$ hem $a$'da hem $b$'de sürekliyse bir süreklilik kümesidir. Yoğunluğu olan bir dağılım için her aralık bir süreklilik kümesidir; $\mathbb{R}^d$ üzerinde yoğunluğu olan bir dağılım için $\mathbb{R}^d$'deki her yuvar da öyledir.

## Teorem

Bir $L$ sabiti ve her $x, y$ için $|f(x) - f(y)| \le L \, d(x, y)$ ise $f : S \to \mathbb{R}$ fonksiyonu *Lipschitz*'tir. Kapalı bir $F$ kümesi ve $k \ge 1$ için
$$ f_k(x) = \max\big(0, \; 1 - k \, d(x, F)\big) $$ {#eq:wconv-fk}
fonksiyonu $L = k$ ile Lipschitz'tir, değerlerini $[0, 1]$ içinde alır, $F$ üzerinde $1$'e eşittir ve $F$'ye uzaklığı $1/k$ ya da daha fazla olan noktalarda $0$'dır. $F$ kapalı olduğundan $x \notin F$ için $d(x, F) > 0$'dır, dolayısıyla $k \to \infty$ iken $f_k$ azalarak $\mathbf{1}_F$'ye yakınsar.

::: theorem thm:wconv-portmanteau (Portmanteau teoremi)
$\mu_n$ ve $\mu$, bir $S$ metrik uzayı üzerinde dağılımlar olsun. Aşağıdakiler denktir.

1. $\mu_n \Rightarrow \mu$.
2. Sınırlı her Lipschitz $f$ fonksiyonu için $\int f \, d\mu_n \to \int f \, d\mu$.
3. Her $F$ kapalı kümesi için $\limsup_n \mu_n(F) \le \mu(F)$.
4. Her $G$ açık kümesi için $\liminf_n \mu_n(G) \ge \mu(G)$.
5. $\mu$'nün her $A$ süreklilik kümesi için $\mu_n(A) \to \mu(A)$.
:::

::: proof
(1) ⇒ (2). Sınırlı bir Lipschitz fonksiyonu sınırlı ve süreklidir.

(2) ⇒ (3). $F$ kapalı ve $f_k$, @eq:wconv-fk içindeki gibi olsun. $\mathbf{1}_F \le f_k$ olduğundan
$$ \limsup_n \mu_n(F) \le \lim_n \int f_k \, d\mu_n = \int f_k \, d\mu . $$
$k \to \infty$ iken baskın yakınsaklık teoremi gereğince $\int f_k \, d\mu \to \mu(F)$ olur.

(3) ⇔ (4). Açık bir kümenin tümleyeni kapalıdır ve $\mu_n(G) = 1 - \mu_n(G^c)$'dir.

(3) ve (4) ⇒ (5). $A$ bir süreklilik kümesi olsun. Üç küme birbirinden $\partial A$'nın alt kümeleri kadar farklı olduğu için $\mu(\overline{A}) = \mu(A^\circ) = \mu(A)$ olur. Böylece şu elde edilir:
$$ \limsup_n \mu_n(A) \le \limsup_n \mu_n(\overline{A}) \le \mu(\overline{A}) = \mu(A) = \mu(A^\circ) \le \liminf_n \mu_n(A^\circ) \le \liminf_n \mu_n(A) . $$

(5) ⇒ (1). $f \in C_b(S)$ olsun. $a > 0$ ve $b$ sabitleriyle $f \mapsto af + b$ değişikliğini yaptıktan sonra $0 < f < 1$ varsayabiliriz. $t \in (0, 1)$ için $\{f > t\}$ kümesi açıktır ve kapanışı $\{f \ge t\}$ kapalı kümesinin içindedir, dolayısıyla $\partial \{f > t\} \subseteq \{f = t\}$ olur. Farklı $t$'ler için $\{f = t\}$ kümeleri ayrıktır, dolayısıyla bunlardan $\mu$'ye göre kütlesi pozitif olanlar en çok sayılabilir sayıdadır. Geri kalan her $t$ için $\{f > t\}$ bir süreklilik kümesidir ve $\mu_n(f > t) \to \mu(f > t)$ olur. Kuyruk formülü (@prop:fub-tail-formula) gereğince
$$ \int f \, d\mu_n = \int_0^1 \mu_n(f > t) \, dt \to \int_0^1 \mu(f > t) \, dt = \int f \, d\mu , $$
burada $[0, 1]$ üzerinde baskın yakınsaklık kullanılır: integrandlar $1$ ile sınırlıdır ve uzunluğu $0$ olan sayılabilir bir $t$ kümesinin dışında yakınsar.
:::

@ex:wconv-shrinking-normal örneğinde $F = [0, 1]$ ve $G = (0, 1)$ için (3) ve (4) eşitsizlikleri kesindir. @ex:wconv-point-masses örneğinde $A = (0, 1]$, $\delta_0$'ın bir süreklilik kümesi değildir ve (5) bu küme için bozulur. (2) biçimi ispatlarda yararlıdır, çünkü Lipschitz fonksiyonlar için sınır bulmak kolaydır. Doğru üzerinde $A = (-\infty, x]$ ile (5) biçimi, @prop:wconv-cdf önermesinin önce ispatladığımız yarısıdır.

## Çok sayıda süreklilik kümesi

Bu bölümün ispatlarında yeterince süreklilik kümesine ihtiyacımız var. Bunları yuvarlar sağlar. $x \in S$ olsun. $B(x, r) = \{y : d(x, y) < r\}$ açık yuvarının sınırı $\{y : d(x, y) = r\}$ küresinin içindedir. Farklı $r$'ler için küreler ayrıktır, dolayısıyla bunlardan $\mu$'ye göre kütlesi pozitif olanlar en çok sayılabilir sayıdadır. Yani her $x$ için $B(x, r)$ yuvarı, sayılabilir sayıda $r$ dışında her $r > 0$ için $\mu$'nün bir süreklilik kümesidir. Aynı biçimde, ispatın son adımındaki gibi, $f$ sürekliyse $\{f > t\}$ kümesi sayılabilir sayıda $t$ dışında her $t$ için bir süreklilik kümesidir.

$\mu$'nün süreklilik kümeleri bir cebir oluşturur: $\partial(A^c) = \partial A$ ve $\partial(A \cup B) \subseteq \partial A \cup \partial B$.

::: example ex:wconv-binomial-interval (Binom dağılımları altında bir aralık)
$X_n$, @sec:wconv-histograms kısmındaki $p = 0.3$ için standartlaştırılmış binom sayısı ve $Z$ standart normal olsun. $[-1, 1]$ aralığı normal dağılımın bir süreklilik kümesidir, dolayısıyla $\mathbb{P}(|X_n| \le 1) \to \mathbb{P}(|Z| \le 1) = 0.6827$ olur. Go programı $n = 10$, $100$ ve $1000$ için $0.7004$, $0.6740$ ve $0.6830$ verir. @prop:wconv-lattice önermesindeki $A$ kümesinin sınırı $\mathbb{R}$'dir, çünkü hem $A$ hem tümleyeni yoğundur; bu yüzden $A$ bir süreklilik kümesi değildir.
:::

::: check chk:wconv-portmanteau
1. @ex:wconv-shrinking-normal örneğindeki $\mu_s = N(0, s^2)$ dağılımları için $\lim_s \mu_s(F) = 0$ ve $\delta_0(F) = 1$ olan kapalı bir $F$ kümesi bulun.
2. Hangi $(a, b]$ aralıkları, ortalaması $2$ olan Poisson dağılımının süreklilik kümesidir?
3. İspatın (2) ⇒ (3) adımında $F$ neden kapalı olmalıdır?
:::
