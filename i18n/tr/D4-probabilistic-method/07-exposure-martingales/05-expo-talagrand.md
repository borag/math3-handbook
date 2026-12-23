---
title: "Talagrand eşitsizliği"
source: content/D4-probabilistic-method/07-exposure-martingales/05-expo-talagrand.md
source_hash: "4ff903b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sınırlı farklar eşitsizliği, $N$ değişken için $\sqrt{N}$ büyüklüğünde pencereler verir. Talagrand eşitsizliği koordinatlara ağırlıklar koyar ve sertifikalanabilir fonksiyonlar için, büyüklüğü değerin karekökü kadar olan pencereler verir.

## Dışbükey uzaklık

$\Omega_i$ sonlu kümeleriyle $\Omega = \Omega_1 \times \cdots \times \Omega_N$ olsun. $x, y \in \Omega$ için $u(x, y) \in \{0, 1\}^N$, $x_i \ne y_i$ olduğunda $u(x, y)_i = 1$, $x_i = y_i$ olduğunda $u(x, y)_i = 0$ olan vektör olsun. $v \in \mathbb{R}^N$'nin Öklid uzunluğunu $|v|$ ile gösteririz.

::: definition def:expo-convex-distance (Dışbükey uzaklık)
$A \subseteq \Omega$ boş olmayan bir küme ve $x \in \Omega$ olsun. $U_A(x) = \{u(x, y) : y \in A\}$ olsun ve $V_A(x)$, $U_A(x)$'in vektörlerinin dışbükey bileşimlerinin kümesi olsun. $x$'ten $A$'ya **dışbükey uzaklık** (convex distance) şudur:
$$ d_T(x, A) = \min\{ |v| : v \in V_A(x) \} . $$
:::

::: lean def:expo-convex-distance
:::

$V_A(x)$ kümesi kompakttır, bu yüzden minimum vardır. Buna **Talagrand'ın dışbükey uzaklığı** da denir. $x \in A$ ise $0 \in U_A(x)$ ve $d_T(x, A) = 0$'dır. $V_A(x)$'in her vektörü $[0, 1]^N$'dedir, dolayısıyla $d_T(x, A) \le \sqrt{N}$.

::: example ex:expo-convex-two (Bir ızgarada bir nokta ve üç nokta)
$\Omega = \{1, \dots, 5\}^2$, $A = \{(1, 3), (3, 1), (5, 5)\}$ ve $x = (3, 3)$ olsun. $A$'nın noktaları $(1, 0)$, $(0, 1)$ ve $(1, 1)$ vektörlerini verir. Bunların dışbükey örtüsünün 0'a en yakın noktası $(1/2, 1/2)$'dir, dolayısıyla $d_T(x, A) = 1/\sqrt{2}$, buna karşılık $d_H(x, A) = 1$'dir. @fig:expo-convex-distance iki resmi de gösteriyor.
:::

::: figure fig:expo-convex-distance {fig=d4-expo-convex-distance width=1}
(a) Her birinin 5 noktası olan iki uzayın çarpımı, $A = \{(1, 3), (3, 1), (5, 5)\}$ kümesi ve $x = (3, 3)$ noktası. (b) $A$'nın noktalarının $x$'ten farklı olduğu koordinatların $(1, 0)$, $(0, 1)$, $(1, 1)$ vektörleri, bunların dışbükey örtüsü ve 0'dan bu örtüye giden, uzunluğu $1/\sqrt{2} \approx 0.7071$ olan en kısa doğru parçası. $x$'in $A$'ya Hamming uzaklığı 1'dir.
:::

Dışbükey uzaklık, ancak ve ancak koordinatlar üzerindeki en az bir ağırlık seçimi, yani uzunluğu 1 olan bir vektör, $x$'i $A$'dan uzak bırakıyorsa büyüktür. Sonraki lemma bunun bir yönünü ispatlar.

::: lemma lem:expo-weights (Ağırlıklar alt sınırlar verir) {lean="none: Cauchy-Schwarz on the convex hull; the proof is long with the API of Mathlib"}
$A \subseteq \Omega$ boş olmayan bir küme, $x \in \Omega$ olsun ve $a \in \mathbb{R}^N$ için her $i$'de $a_i \ge 0$ ve $|a| = 1$ olsun. O zaman
$$ d_T(x, A) \ge \min_{y \in A} \sum_{i : x_i \ne y_i} a_i . $$
:::

::: proof
$\mu_y \ge 0$ ve $\sum_y \mu_y = 1$ ile $v = \sum_{y \in A} \mu_y u(x, y)$ olsun. $a$ ile $u(x, y)$'nin iç çarpımı $\sum_{i : x_i \ne y_i} a_i$'dir, dolayısıyla $a$ ile $v$'nin iç çarpımı en az lemmanın sağ tarafı $r$ kadardır. Cauchy-Schwarz eşitsizliği gereğince $|v| = |a| \, |v| \ge r$. Bu, her $v \in V_A(x)$ için geçerlidir.
:::

## Eşitsizlik

$\xi = (\xi_1, \dots, \xi_N)$, $\Omega$'nın koordinatları bağımsız olan rastgele bir noktası olsun. $A \subseteq \Omega$ için $\mathbb{P}(\xi \in A)$ yerine $\mathbb{P}(A)$ yazarız. Sonraki teoreme **Talagrand eşitsizliği** (Talagrand's inequality) denir.

::: theorem thm:expo-talagrand (Talagrand eşitsizliği) {lean="none: Talagrand's inequality is not in Mathlib; the induction is long"}
$A \subseteq \Omega$ ve $\mathbb{P}(A) > 0$ olsun. O zaman
$$ \mathbb{E}\big[ e^{d_T(\xi, A)^2/4} \big] \le \frac{1}{\mathbb{P}(A)} , $$ {#eq:expo-talagrand-moment}
ve her $t \ge 0$ için
$$ \mathbb{P}(A) \, \mathbb{P}\big( d_T(\xi, A) \ge t \big) \le e^{-t^2/4} . $$ {#eq:expo-talagrand}
:::

İspat, analizden bir olgu gerektirir.

::: lemma lem:expo-exponent (Tümevarım için bir sınır) {lean="none: a real inequality whose proof is a case study of a function; the proof is long"}
$0 \le r \le 1$ olan her $r$ için $r^{-\lambda} e^{(1 - \lambda)^2/4} \le 2 - r$ olan bir $\lambda \in [0, 1]$ vardır; burada $r = 0$ için de $r^{-0} = 1$'dir.
:::

::: proof
$r \le e^{-1/2}$ ise $\lambda = 0$ alın. O zaman $e^{1/4} \approx 1.2840$ ve $2 - r \ge 2 - e^{-1/2} \approx 1.3935$'tir. $e^{-1/2} < r \le 1$ ise $0 \le y < 1/2$ ile $r = e^{-y}$ yazın ve $\lambda = 1 - 2y$ alın. O zaman $r^{-\lambda} e^{(1 - \lambda)^2/4} = e^{y - 2y^2 + y^2} = e^{y - y^2}$ olur ve $h(y) = \ln(2 - e^{-y}) - y + y^2 \ge 0$ olduğunu göstermemiz gerekir. Burada $h(0) = 0$ ve $h'(y) = e^{-y}/(2 - e^{-y}) - 1 + 2y$'dir, dolayısıyla $h'(0) = 0$. $w = e^{-y} \in (0, 1]$ ile
$$ h''(y) = 2 - \frac{2w}{(2 - w)^2} = \frac{2 \big( (2 - w)^2 - w \big)}{(2 - w)^2} = \frac{2 (1 - w)(4 - w)}{(2 - w)^2} \ge 0 . $$
Demek ki $h'$, $h'(0) = 0$'dan başlayarak artar ve $y \ge 0$ için $h \ge h(0) = 0$ olur.
:::

::: proof
@eq:expo-talagrand-moment eşitsizliğini $N$ üzerinde tümevarımla ispatlarız. O zaman Markov eşitsizliği @eq:expo-talagrand eşitsizliğini verir, çünkü
$$ \mathbb{P}\big( d_T(\xi, A) \ge t \big) = \mathbb{P}\big( e^{d_T(\xi, A)^2/4} \ge e^{t^2/4} \big) \le e^{-t^2/4} \, \mathbb{E}\big[ e^{d_T(\xi, A)^2/4} \big] . $$

$N = 1$ ve $q = \mathbb{P}(A)$ olsun. O zaman $d_T(x, A)$, $x \in A$ için 0, $x \notin A$ için 1'dir. $e^{1/4} \le 2$ ve $(1 - q)^2 \ge 0$ olduğundan
$$ \mathbb{E}\big[ e^{d_T(\xi, A)^2/4} \big] = q + (1 - q) e^{1/4} \le 2 - q \le \frac{1}{q} . $$

$N \ge 1$ olsun, iddianın $N$ için geçerli olduğunu varsayın ve $\Omega' = \Omega_1 \times \cdots \times \Omega_N$ ile $\Omega = \Omega' \times \Omega_{N+1}$ olsun. $x = (x', \omega)$ ve $\xi = (\xi', \xi_{N+1})$ yazın ve $\mathbb{P}'$, $\xi'$'nün dağılımı olsun. $\omega \in \Omega_{N+1}$ için $A_\omega = \{y' : (y', \omega) \in A\}$ olsun ve $B = \bigcup_\omega A_\omega$, $A$'nın $\Omega'$ üzerine izdüşümü olsun.

Önce uzaklıkları karşılaştırırız. $(y', \omega'') \in A$ ile $y' \in B$ olsun. O zaman $u(x, (y', \omega''))$, $u(x', y')$'nün sonuna 0 ya da 1 eklenmiş hâline eşittir, dolayısıyla her koordinatı en çok $(u(x', y'), 1)$'in aynı koordinatı kadardır. $y' \in A_\omega$ ise $u(x, (y', \omega)) = (u(x', y'), 0)$'dır. $s \in V_B(x')$ olsun, $A_\omega \ne \emptyset$ ise $t \in V_{A_\omega}(x')$ olsun ve $0 \le \lambda \le 1$ olsun. Dışbükey bileşimler alınınca $V_A(x)$, her koordinat için $0 \le v_i \le w_i$ olan bir $v$ vektörü içerir; burada $w = ((1 - \lambda) s + \lambda t, \, 1 - \lambda)$'dır. $|\cdot|^2$ dışbükey olduğundan
$$ d_T(x, A)^2 \le |w|^2 \le (1 - \lambda)^2 + (1 - \lambda) |s|^2 + \lambda |t|^2 . $$
En iyi $s$ ve $t$ ile
$$ d_T(x, A)^2 \le (1 - \lambda)^2 + (1 - \lambda) \, d_T(x', B)^2 + \lambda \, d_T(x', A_\omega)^2 , $$ {#eq:expo-talagrand-step}
ve $\lambda = 0$ için bu, $A_\omega = \emptyset$ olduğunda da geçerlidir.

Şimdi $\omega$'yı sabitleyin ve $r = \mathbb{P}'(A_\omega)/\mathbb{P}'(B)$ olsun; $A_\omega \subseteq B$ ve $\mathbb{P}'(B) \ge \mathbb{P}(A) > 0$ olduğundan bu $[0, 1]$'dedir. $\lambda$'yı @lem:expo-exponent ile seçin; $r = 0$ olduğunda $\lambda = 0$ olsun. @eq:expo-talagrand-step eşitsizliğinin 4'e bölünmüş hâlinin üstelini ve $\xi'$ üzerinden beklenen değerini alın. $0 < \lambda < 1$ için Hölder eşitsizliği (N6, @thm:lsp-holder), $1/(1 - \lambda)$ ve $1/\lambda$ üsleriyle
$$ \mathbb{E}\big[ e^{d_T((\xi', \omega), A)^2/4} \big] \le e^{(1 - \lambda)^2/4} \, \mathbb{E}\big[ e^{d_T(\xi', B)^2/4} \big]^{1 - \lambda} \, \mathbb{E}\big[ e^{d_T(\xi', A_\omega)^2/4} \big]^{\lambda} , $$
verir ve aynısı $\lambda = 0$ ile $\lambda = 1$ için Hölder eşitsizliği olmadan geçerlidir. $N$ için olan iddia gereğince sağ taraf en çok şu kadardır:
$$ e^{(1 - \lambda)^2/4} \, \mathbb{P}'(B)^{-(1 - \lambda)} \, \mathbb{P}'(A_\omega)^{-\lambda} = \frac{r^{-\lambda} e^{(1 - \lambda)^2/4}}{\mathbb{P}'(B)} \le \frac{1}{\mathbb{P}'(B)} \Big( 2 - \frac{\mathbb{P}'(A_\omega)}{\mathbb{P}'(B)} \Big) . $$
$\xi_{N+1}$ koordinatı $\xi'$'nden bağımsızdır ve $\mathbb{P}(A) = \sum_\omega \mathbb{P}(\xi_{N+1} = \omega) \, \mathbb{P}'(A_\omega)$'dır. Bu yüzden $\omega$ üzerinden beklenen değer, $q = \mathbb{P}(A)/\mathbb{P}'(B) \in (0, 1]$ ile
$$ \mathbb{E}\big[ e^{d_T(\xi, A)^2/4} \big] \le \frac{1}{\mathbb{P}'(B)} \Big( 2 - \frac{\mathbb{P}(A)}{\mathbb{P}'(B)} \Big) = \frac{q (2 - q)}{\mathbb{P}(A)} \le \frac{1}{\mathbb{P}(A)} , $$
verir, çünkü $q (2 - q) = 1 - (1 - q)^2$'dir.
:::

Eşitsizlik, olasılığı $1/2$ olan bir kümeye sınırlı bir dışbükey uzaklık içinde hemen hemen her şeyin bulunduğunu söyler: $\mathbb{P}(d_T(\xi, A) \ge t) \le 2 e^{-t^2/4}$. Sınırda $N$ yoktur. Hamming uzaklığı aynı ifade için $\sqrt{N}$ yarıçapını gerektirir (@thm:expo-cube).

## Sertifikalanabilir fonksiyonlar

Dışbükey uzaklık, büyük değerlerinin küçük tanıkları olan fonksiyonlarda karşılığını verir.

::: definition def:expo-certifiable (Sertifikalanabilir fonksiyon)
$f \colon \Omega \to \{0, 1, 2, \dots\}$ bir fonksiyon olsun. $f(y) \ge s$ olan her $y \in \Omega$ ve her $s \ge 1$ tam sayısı için, $|I| \le s$ olan ve bütün $i \in I$ için $z_i = y_i$ olan her $z \in \Omega$ için $f(z) \ge s$ olmasını sağlayan bir $I \subseteq [N]$ kümesi varsa $f$'ye **sertifikalanabilir fonksiyon** (certifiable function) denir.
:::

::: lean def:expo-certifiable
:::

$y$'nin $I$'daki koordinatları, öteki koordinatlar ne olursa olsun $f \ge s$ olduğuna sertifika olur. Bir en uzun artan alt dizinin uzunluğu sertifikalanabilirdir: artan bir alt dizinin $s$ terimi, uzunluğun en az $s$ olduğuna sertifika olur. $G(n, p)$'nin ayrıt sayısı, sertifika olarak $s$ ayrıtın $s$ ikilisiyle, sertifikalanabilirdir.

::: theorem thm:expo-certifiable (Sertifikalanabilir fonksiyonların yoğunlaşması) {lean="none: rests on thm:expo-talagrand"}
$f$ sertifikalanabilir olsun, $x$ ile $x'$ bir koordinatta farklı olduğunda hep $|f(x) - f(x')| \le 1$ olsun ve $X = f(\xi)$ olsun. Her $b \ge 1$ tam sayısı ve her $t > 0$ için
$$ \mathbb{P}\big( X \le b - t\sqrt{b} \big) \, \mathbb{P}(X \ge b) \le e^{-t^2/4} . $$ {#eq:expo-certifiable}
:::

::: proof
$A = \{x : f(x) \le b - t\sqrt{b}\}$ olsun. $\mathbb{P}(A) = 0$ ise ispatlanacak bir şey yoktur, bu yüzden $\mathbb{P}(A) > 0$ olsun. $f(y) \ge b$ olmasının $d_T(y, A) \ge t$ olmasını gerektirdiğini gösteririz. O zaman $\mathbb{P}(X \ge b) \le \mathbb{P}(d_T(\xi, A) \ge t)$ olur ve @thm:expo-talagrand, @eq:expo-certifiable eşitsizliğini verir.

$f(y) \ge b$ olsun ve $I$, $s = b$ için bir sertifika olsun. $I = \emptyset$ ise her yerde $f \ge b$ ve $A = \emptyset$ olur, bu ise yanlıştır. Demek ki $I \ne \emptyset$. $|a| = 1$ olacak biçimde, $i \in I$ için $a_i = 1/\sqrt{|I|}$ ve $i \notin I$ için $a_i = 0$ olsun. $z \in A$ olsun ve $z'$, $I$ üzerinde $y$ ile, $I$'nın dışında $z$ ile aynı olsun. O zaman $f(z') \ge b$. $z'$ ve $z$ noktaları, $y_i \ne z_i$ olan $k$ tane $i \in I$ koordinatında farklıdır, dolayısıyla $f(z') \le f(z) + k$. Demek ki $k \ge b - f(z) \ge t\sqrt{b}$ ve
$$ \sum_{i : y_i \ne z_i} a_i = \frac{k}{\sqrt{|I|}} \ge \frac{t \sqrt{b}}{\sqrt{b}} = t , $$
çünkü $|I| \le b$'dir. Bu, her $z \in A$ için geçerlidir, dolayısıyla @lem:expo-weights $d_T(y, A) \ge t$ verir.
:::

$X$'in bir [[median|ortancasının]], $\mathbb{P}(X \le m) \ge 1/2$ ve $\mathbb{P}(X \ge m) \ge 1/2$ olan bir $m$ sayısı olduğunu anımsayın. Tam sayı değerli bir $X$'in tam sayı olan bir ortancası vardır: $\mathbb{P}(X \le m) \ge 1/2$ olan en küçük $m$ tam sayısı; bunun için $\mathbb{P}(X \ge m) = 1 - \mathbb{P}(X \le m - 1) > 1/2$'dir.

::: corollary cor:expo-median (Ortanca etrafında yoğunlaşma) {lean="none: rests on thm:expo-certifiable"}
$f$ ve $X$, @thm:expo-certifiable teoremindeki gibi, $m$, $X$'in tam sayı olan bir ortancası ve $t > 0$ olsun.

1. $m \ge 1$ ise $\mathbb{P}(X \le m - t\sqrt{m}) \le 2 e^{-t^2/4}$.
2. $b \ge 1$, $b - t\sqrt{b} \ge m$ olan bir tam sayı ise $\mathbb{P}(X \ge b) \le 2 e^{-t^2/4}$.
:::

::: proof
1. @eq:expo-certifiable eşitsizliğinde $b = m$ alın ve $\mathbb{P}(X \ge m) \ge 1/2$'ye bölün.
2. Burada $\mathbb{P}(X \le b - t\sqrt{b}) \ge \mathbb{P}(X \le m) \ge 1/2$'dir. @eq:expo-certifiable eşitsizliğini buna bölün.
:::

İki kuyruğun da ölçeği $\sqrt{N}$ değil, $\sqrt{m}$'dir. Pencere simetrik değildir: $b = m + u$ ile 2. madde $u \ge t\sqrt{m + u}$ gerektirir, dolayısıyla üst kuyruğun ölçeği $\sqrt{m + u}$'dur.

::: check chk:expo-talagrand
1. $A = \{y\}$ bir nokta olsun. $d_T(x, A) = \sqrt{d_H(x, y)}$ olduğunu gösterin.
2. $G(n, p)$'nin yalıtılmış köşelerinin sayısı, $N$ ikili göstergesinin bir fonksiyonu olarak, sertifikalanabilir bir fonksiyon mudur?
3. $X$, hilesiz bir paranın $N$ atışındaki turaların sayısı, atışların bir fonksiyonu olarak, olsun. Sertifikalanabilir midir ve @cor:expo-median onun için ne verir?
:::
