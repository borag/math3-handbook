---
title: Çözümler
source: content/P5-information-theory/02-divergence-information/solutions.md
source_hash: "3ce96776"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mutu-opening
1. Değer $\frac12 \log 1.5 + \frac12 \log 0.5 = -0.208$ olur.
2. İlk yazı bütün parasını alır, bu yüzden logaritma $-\infty$ olur. Maliyette $0.5 \log \frac{0.5}0 = \infty$ terimi vardır. Gelebilecek bir yüze hiç para yatırmamak en kötü hatadır.
:::

::: answer chk:mutu-divergence
1. $D(p \,\Vert\, q) = 2 \cdot \frac12 \log 2 = 1$. Öteki yönde $q$ üçüncü yerde pozitiftir ve $p$ orada $0$'dır, bu yüzden $D(q \,\Vert\, p) = \infty$.
2. $x \in A$ için $p_A(x)/p(x)$ oranı $1/p(A)$'dır. Buna göre $D(p_A \,\Vert\, p) = \log \frac1{p(A)}$.
3. Eşitlik için bütün $i$'ler için $a_i n = a$ olması gerekir. Buna göre bütün $a_i$'ler eşittir ve bu, hepsinin $0$ olduğu durumu da içerir.
:::

::: answer chk:mutu-information
1. $Y$, $X$'in bir fonksiyonudur, bu yüzden $H(Y \mid X) = 0$ ve $I(X; Y) = H(Y) = 1$.
2. @thm:entr-bounds gereğince $I(X; Y) \le H(Y) \le 20$ bittir. Özet değeri $20$ bitlik kelimeler üzerinde düzgün dağılmışsa $20$'dir.
3. $I(X_1; Y) = 0$ ve $I(X_2; Y \mid X_1) = 0$, çünkü $X_1$ ve $X_2$ ne olursa olsun $X_3$, $Y$'yi hilesiz bir bit yapar. $X_1$ ve $X_2$ biliniyorsa $Y$, $X_3$'ü verir, bu yüzden $I(X_3; Y \mid X_1, X_2) = 1$. Bilginin tamamı son bitle gelir.
:::

::: answer chk:mutu-convexity
1. $U$, $\mathbb{P}(U = 1) = \lambda$ olan bir bit olsun; $X$'in dağılımı $U = 1$ ise $p_1$, $U = 0$ ise $p_2$ olsun. O zaman $X$'in dağılımı $p$'dir. @eq:mutu-mean-divergence gereğince sol taraf $I(U; X)$'tir ve $I(U; X) \le H(U) = h(\lambda)$.
2. Her iki kanal da $1$ bit verir, çünkü girdi çıktıdan bulunabilir. Karışımın her girdi için hilesiz bir çıktı biti vardır, bu yüzden bilgisi $0$'dır.
:::

::: answer chk:mutu-data-processing
1. $0$ ile $0.1$ arasındadır. En çok iki sayının küçüğü kadardır ve $0$ olabilir.
2. $k + 1$ adımdan sonraki iki dağılım $p_k W$ ve $q_k W$'dir; burada $W$ bir adımın kanalıdır. @thm:mutu-divergence-processing şunu verir: $D(p_{k+1} \,\Vert\, q_{k+1}) \le D(p_k \,\Vert\, q_k)$.
3. $X$ ve $R$ bağımsız hilesiz bitler, $Y = (X, R)$ ve $Z = g(Y) = X$ olsun. Her iki sayı da $1$'dir. $Y$'nin $R$ parçası $X$ hakkında hiçbir şey söylemez.
:::

::: answer chk:mutu-contraction
1. İki gürültü birlikte biti $0.1 * 0.2 = 0.26$ olasılıkla çevirir. $(1 - 0.52)^2 = 0.2304$ olur ve bu $0.64 \cdot 0.36$'dır.
2. @ex:mutu-three-bits içindeki gibi, $1 - 2p_n = (1 - 2p)^n$ olmak üzere $I(U; Y^n) = 1 - h(p_n)$ olur. Bu en çok $(1 - 2p)^{2n}$'dir, teorem ise $(1 - 2p)^2$ verir. Büyük $n$ için parite neredeyse her şeyi kaybeder.
3. $X_n$ ile $X^{n-1}$'in bağımsız olduğu adım, yani @eq:mutu-independent-condition. $U = X_1 = X_2$ için $J = I(U; X_1 \mid X_2) = 0$ olur, ama $I(U; Y_1) > 0$.
:::

::: answer chk:mutu-pinsker
1. Toplam varyasyon en çok $\sqrt{0.001 \cdot \frac{\ln 2}2} = 0.0186$'dır. Buna göre olasılık $0.281$ ile $0.319$ arasındadır.
2. Yalnızca $a = \frac12$ için. $a \ne \frac12$ için @eq:mutu-pinsker-derivative ile verilen türev, $b = \frac12$ dışında, $a$ ile $\frac12$ arasındaki bütün $b$'ler için kesin işarete sahiptir. Buna göre $b = \frac12$'deki değer, $b = a$'daki $0$ değerinden büyüktür.
3. Her ikisi de kullanılabilir, çünkü toplam varyasyon simetriktir. $D(q \,\Vert\, p) = 0.02905$ sayısı $D(p \,\Vert\, q) = 0.02945$ sayısından biraz küçüktür, bu yüzden daha iyi olan $n \ge 81$ sınırını verir, $n \ge 80$ sınırını değil.
:::

::: answer chk:mutu-testing
1. Yanlış alarmlar $p$ altındaki hatadır, gözden kaçırdığımız hastalar ise $q$ altındaki hatadır. Buna göre üs $D(p \,\Vert\, q)$'dur, yani sağlıklıların dağılımının hastaların dağılımından ıraksamasıdır.
2. $10^{-6}$, $2^{-19.9}$'dur. Buna göre $n$, $\sqrt n$ mertebesinde bir terim farkıyla yaklaşık $\frac{19.9}{0.5} \approx 40$'tır.
3. $p$ altında ilk iki harfin $2^n$ kelimesinin hepsinin olasılığı $2^{-n}$'dir ve her birinin $q$ altındaki olasılığı $4^{-n}$'dir. Bunlardan $\lceil 0.99 \cdot 2^n \rceil$ tanesine ihtiyacımız vardır, bu yüzden $\beta_n = \lceil 0.99 \cdot 2^n \rceil 4^{-n} \approx 0.99 \cdot 2^{-n}$. Burada $D = 1$ ve $\sigma = 0$'dır. Sınırlar $n$ ve $n + \log \frac2{0.99} = n + 1.01$'dir, gerçek değer ise yaklaşık $n + 0.01$'dir.
:::

::: answer chk:mutu-max-entropy
1. Düzgün dağılımın beklenen değeri $1$'dir ve üç harf üzerindeki bütün dağılımlar içinde en büyük entropi onundur. Beklenen değer $2$ için yalnız bir dağılım mümkündür; bütün olasılık $2$ harfindedir.
2. İki bağımsız bitin dağılımı. $X$ ve $Y$'nin dağılımları sabittir ve $H(X, Y) = H(X) + H(Y) - I(X; Y)$. Buna göre ilk iki terim sabittir. En büyük değerde $I(X; Y) = 0$ olur.
3. Orta noktanın $C$'de olmasının gerektiği biriciklik kısmında ve $p_t \in C$ içeren adımda. Varlık bunu kullanmaz.
:::

## Alıştırmalar

::: solution exr:mutu-loaded-dice
1. $p(x)/q(x)$ oranlarının logaritmaları $-1, 0, 0, 1, 2, 2$'dir. Buna göre $D(p \,\Vert\, q) = -\frac14 + \frac18 + \frac28 + \frac28 = 0.375$. Öteki yönde işaretler değişir ve $D(q \,\Vert\, p) = \frac12 - \frac1{16} - \frac2{32} - \frac2{32} = 0.3125$ olur.
2. Soru sayıları $\log \frac1{q(x)}$'tir, bu yüzden beklenen değer @eq:mutu-cross gereğince $H(p) + D(p \,\Vert\, q)$ olur. Burada $H(p) = 2 \cdot \frac14 \cdot 2 + 4 \cdot \frac18 \cdot 3 = 2.5$. Ona $2.875$ soru gerekir. $2, 2, 3, 3, 3, 3$ soruyla beklenen değer $2.5$'tir.
:::

::: solution exr:mutu-three-bits-sum
$S$'nin dağılımı $(\frac18, \frac38, \frac38, \frac18)$'dir ve $H(S) = 1.811$. $X_1$ biliniyorsa $S - X_1$, iki hilesiz bitin toplamıdır ve entropisi $1.5$'tir. Buna göre $I(X_1; S) = 0.311$. $X_1$ ve $X_2$ biliniyorsa geriye bir hilesiz bit kalır, bu yüzden $I(X_1, X_2; S) = 0.811$. $X_2$ verildiğinde $S$ toplamı $X_1 + X_3$ ile aynı şeyi söyler, bu yüzden @ex:mutu-two-bits gereğince $I(X_1; S \mid X_2) = 0.5$. Bu, zincir kuralıyla uyuşur: $I(X_2; S) + I(X_1; S \mid X_2) = 0.311 + 0.5$.
:::

::: solution exr:mutu-infinite
1. $D(p \,\Vert\, q) = \infty$, çünkü $q$ ikinci harfe $0$ verir. $D(q \,\Vert\, p) = \log \frac1{0.9} = 0.152$.
2. Ancak ve ancak ikinci harf ortaya çıkarsa “$p$” deyin. Bu, $q$ altında hiçbir zaman olmaz. Geriye kalan yalnız bir kelime vardır: her yerinde birinci harf bulunan kelime. Bunun $q$ altındaki olasılığı $1$'dir, bu yüzden $A$'da olmamalıdır. $p$ altındaki hata $0.9^n$'dir. Bu hata $n \ge \frac{\ln 100}{\ln(1/0.9)} = 43.7$ için, yani $n = 44$'ten itibaren en çok $0.01$'dir.
:::

::: solution exr:mutu-self
$I(X; Y) = H(Y) - H(Y \mid X)$ eşitliğini kullanın. $Y = X$ için ve $Y = g(X)$ için ikinci terim $0$'dır. Buna göre değerler $H(X)$ ve $H(g(X))$'tir.

$I(X; Y) = H(X) - H(X \mid Y)$ olduğundan, $I(X; Y) = H(X)$ eşitliği ancak ve ancak $H(X \mid Y) = 0$ ise sağlanır. Bu, pozitif olasılıklı her $y$ için $Y = y$ verildiğinde $X$'in dağılımının bir noktada toplandığı anlamına gelir. Buna göre bir $g$ fonksiyonu için $1$ olasılıkla $X = g(Y)$ olur.
:::

::: solution exr:mutu-markov-condition
1. Bu, @thm:mutu-data-processing ispatının ilk satırıdır: $I(X; Y) + 0 = I(X; Z) + I(X; Y \mid Z)$. Buna göre $I(X; Y \mid Z) \le I(X; Y)$.
2. $X_0 \to X_1 \to X_2$ bir Markov üçlüsüdür. Buna göre değer $I(X_0; X_1) - I(X_0; X_2) = 0.531 - 0.320 = 0.211$ olur.
:::

::: solution exr:mutu-entropy-concave
$0 < \lambda < 1$ ve $s = \lambda p + (1 - \lambda) r$ olsun. $x$'i sabit tutup lemmayı $a_1 = \lambda p(x)$, $a_2 = (1 - \lambda) r(x)$, $b_1 = \lambda$ ve $b_2 = 1 - \lambda$ için kullanın. O zaman $b = 1$ olur ve
$$ \lambda p(x) \log p(x) + (1 - \lambda) r(x) \log r(x) \ge s(x) \log s(x) . $$
$x$ üzerinden toplayın ve işareti değiştirin. Eşitlik ancak ve ancak her $x$ için eşitlik varsa, yani $a_1 = b_1 a$ ise sağlanır. Bu, $\lambda p(x) = \lambda s(x)$ demektir; buna göre $p(x) = s(x)$ ve dolayısıyla $p(x) = r(x)$. Eşitlik ancak ve ancak $p = r$ ise sağlanır.
:::

::: solution exr:mutu-sufficient
1. $\mathbb{P}(U = u, T = t) > 0$ olan $u$ ve $t$ için $\mathbb{P}(T = t \mid U = u) = g(t, u) \sum_{x' : T(x') = t} k(x')$ olur. Buna göre $T(x) = t$ için
$$ \mathbb{P}(X = x \mid T = t, U = u) = \frac{k(x)}{\sum_{x' : T(x') = t} k(x')} . $$
Bu, $u$'ya bağlı değildir, bu yüzden $U \to T \to X$. $T$, $X$'in bir fonksiyonu olduğundan $U \to X \to T$ de geçerlidir. @thm:mutu-data-processing içindeki eşitlik durumu gereğince $I(U; T) = I(U; X)$.

2. $j$ yüzünün $n_j$ kez geldiği bir kelimenin olasılığı $\prod_j u(j)^{n_j}$'dir. Bu, $u$'nun ve $T = (n_1, \ldots, n_6)$'nın bir fonksiyonudur ve $k = 1$'dir. Buna göre altı $n_j$ sayısı hiçbir şey kaybetmez.
:::

::: solution exr:mutu-binomial
1. $p^n$ ve $q^n$, iki madenî para için kelimelerin dağılımları olsun. O zaman @prop:mutu-divergence-chain gereğince $D(p^n \,\Vert\, q^n) = n \, d(a \,\Vert\, b)$ olur. Tura sayısı kelimenin bir fonksiyonudur, bu yüzden $D(B_{n,a} \,\Vert\, B_{n,b}) \le n \, d(a \,\Vert\, b)$. Bir kelimenin olasılıklarının oranı, $k$ tura için $\frac{a^k (1 - a)^{n - k}}{b^k (1 - b)^{n - k}}$ olur. Bu oran $k$ turalı bütün kelimeler için eşittir, bu yüzden $B_{n,a}(k)/B_{n,b}(k)$ aynı sayıdır. Dolayısıyla her iki ıraksama da aynı logaritmanın beklenen değeridir ve eşittirler.
2. $100 \cdot 0.02945 = 2.945$ bit.
:::

::: solution exr:mutu-chi-square
1. Logaritma $(0, \infty)$ üzerinde içbükeydir. $-\log$ fonksiyonuna ve $p(x) > 0$ olan $x$ noktalarına uygulanan @prop:jensen-finite gereğince
$$ \sum_x p(x) \log \frac{p(x)}{q(x)} \le \log \sum_x \frac{p(x)^2}{q(x)} . $$
Her yerde $\frac{(p - q)^2}q = \frac{p^2}q - 2p + q$ olduğundan $\sum_x \frac{p(x)^2}{q(x)} = 1 + \chi^2(p, q)$ olur. İkinci eşitsizlik $\ln(1 + t) \le t$'dir.

2. $t = d_{TV}(p, q)$ olsun. Her $\lvert p(x) - q(x) \rvert$ en çok $t$'dir ve toplamları $2t$'dir. Buna göre $\sum_x (p(x) - q(x))^2 \le 2t^2$ ve $\chi^2(p, q) \le 2t^2/q_0$. Madde 1'i kullanın.

3. Burada $\chi^2 = 2 \cdot \frac{0.01}{0.5} = 0.04$. Sınırlar $\log 1.04 = 0.0566$ ve $\frac{0.04}{\ln 2} = 0.0577$'dir. Iraksama $0.0290$'dır ve Pinsker en az $0.0289$ verir. Buna göre madde 1'deki sınırlar gerçek değerin yaklaşık iki katıdır.
:::

::: solution exr:mutu-uniform-chain
$u$ düzgün dağılım olsun, o hâlde $uW = u$. @thm:mutu-divergence-processing gereğince $D(p_{k+1} \,\Vert\, u) = D(p_k W \,\Vert\, uW) \le D(p_k \,\Vert\, u)$. $D(p \,\Vert\, u) = \log m - H(p)$ olduğundan bu, $H(p_{k+1}) \ge H(p_k)$ demektir.
:::

::: solution exr:mutu-stationary
1. $\pi W = \pi$ olur. Buna göre $D(p_{k+1} \,\Vert\, \pi) = D(p_k W \,\Vert\, \pi W) \le D(p_k \,\Vert\, \pi)$.
2. $0.1 \pi_1 = 0.4 \pi_2$ eşitliğinden $\pi = (0.8, 0.2)$ buluruz. Dağılımlar $(0, 1)$, $(0.4, 0.6)$, $(0.6, 0.4)$ ve $(0.7, 0.3)$'tür. Iraksamalar $2.322$, $0.551$, $0.151$ ve $0.041$'dir. Entropiler $0$, $0.971$, $0.971$ ve $0.881$'dir. Entropi önce artar, sonra azalır; bu yüzden @exr:mutu-uniform-chain içindeki düzgün durağan dağılım gereklidir.
:::

::: solution exr:mutu-erasure
Harf kaybolursa $E = 1$, kaybolmazsa $E = 0$ olsun. $E$, $Y$'nin bir fonksiyonudur ve $(U, X)$'ten bağımsızdır. Buna göre $I(U; Y) = I(U; E, Y) = I(U; E) + I(U; Y \mid E) = I(U; Y \mid E)$. $E = 1$ verildiğinde $Y = e$ sabittir ve bilgi $0$'dır. $E = 0$ verildiğinde $Y = X$ olur ve $(U, X)$'in dağılımı koşulla değişmez, bu yüzden bilgi $I(U; X)$'tir. Beklenen değer $(1 - \alpha) I(U; X)$ olur.
:::

::: solution exr:mutu-small-tilt
$\lvert g \rvert \le M$ ve $\lvert \varepsilon \rvert M \le \frac12$ olsun. O zaman bütün $q_\varepsilon(x) \ge 0$ olur ve toplamları $1$'dir.

1. $D(p \,\Vert\, q_\varepsilon) = -\frac1{\ln 2} \sum_x p(x) \ln(1 + \varepsilon g(x))$. @thm:taylor-lagrange gereğince $\ln(1 + t) = t - \frac{t^2}2 + O(t^3)$ eşitliği $\lvert t \rvert \le \frac12$ için geçerlidir. Doğrusal terimlerin toplamı $0$'dır, çünkü $\sum_x p(x) g(x) = 0$. İkinci dereceden terimler iddiayı verir.
2. $D(q_\varepsilon \,\Vert\, p) = \frac1{\ln 2} \sum_x p(x) (1 + \varepsilon g(x)) \ln(1 + \varepsilon g(x))$ ve $(1 + t) \ln(1 + t) = t + \frac{t^2}2 + O(t^3)$. Doğrusal terimler yine $0$'dır.
:::

::: solution exr:mutu-chernoff
1. $0 \le \lambda \le 1$ için $r_\lambda(x) = p(x)^\lambda q(x)^{1 - \lambda} 2^{-\varphi(\lambda)}$ olsun, ki bu bir dağılımdır, ve $v(x) = \log \frac{p(x)}{q(x)}$ olsun. $p^\lambda q^{1 - \lambda} = q \, 2^{\lambda v}$ olduğundan, @eq:mutu-mean-derivative için yapılan hesap şunu verir:
$$ \varphi'(\lambda) = \sum_x r_\lambda(x) v(x) , \qquad \varphi''(\lambda) = \ln 2 \cdot \Big( \sum_x r_\lambda(x) v(x)^2 - \varphi'(\lambda)^2 \Big) . $$
Parantez, $v$'nin $r_\lambda$ altındaki varyansıdır. $v$ sabit olsaydı $p$, $q$'nun bir katı olurdu, yani $p = q$ olurdu. Dolayısıyla $\varphi'' > 0$ olur ve $\varphi$ kesin dışbükeydir.

   Ayrıca $\varphi(0) = \varphi(1) = 0$. Buna göre minimum negatiftir ve $\varphi'(\lambda^*) = 0$ olan bir $\lambda^* \in (0, 1)$ noktasında alınır. $r = r_{\lambda^*}$ olsun. $\log \frac{r}{q} = \lambda^* v + C$ ve $\log \frac rp = (\lambda^* - 1) v + C$ ve $\sum_x r(x) v(x) = 0$ eşitliklerinden $D(r \,\Vert\, q) = C = D(r \,\Vert\, p)$ elde ederiz.

2. $A$, $p^n(x^n) > q^n(x^n)$ olan kelimelerin kümesi olsun. $A$ üzerinde $q^n \le (p^n)^{\lambda^*} (q^n)^{1 - \lambda^*}$ olur ve $A$ dışında aynı sınır $p^n$ için geçerlidir. $(p^n)^{\lambda^*} (q^n)^{1 - \lambda^*}$ ifadesinin bütün kelimeler üzerinden toplamı $\big( \sum_x p(x)^{\lambda^*} q(x)^{1 - \lambda^*} \big)^n = 2^{-nC}$ olur. Buna göre $q^n(A) \le 2^{-nC}$ ve $p^n(A^c) \le 2^{-nC}$.

3. $A$ herhangi bir test olsun. O zaman $r^n(A) \ge \frac12$ ya da $r^n(A^c) \ge \frac12$ olur. Birinci durumda @eq:mutu-stein eşitsizliğinin sağ yarısını $(r, q)$ ikilisi ve $\varepsilon = \frac12$ için kullanın. Bu, $q^n(A) \ge 2^{-nC - 2\sigma \sqrt n - 2}$ verir; burada $\sigma^2$, $\log \frac{r}{q}$'nun $r$ altındaki varyansıdır. İkinci durumda $(r, p)$ ikilisi $p^n(A^c)$ için aynı türden bir sınır verir. $c$, iki $2 \sigma$ sayısının büyüğü olsun.

$0.5$ ve $0.6$ madenî paraları için $C = 0.0073$ buluruz. Bu, $D(p \,\Vert\, q)$'nun dörtte biridir: her iki hata birlikte yaklaşık dört kat örnek gerektirir.
:::

::: solution exr:mutu-best-constant
$U$ verildiğinde $X$ bitinin olasılıkları $\frac12 \pm \delta$, @eq:mutu-star gereğince $Y$'nin olasılıkları $\frac12 \pm (1 - 2p) \delta$ olur. $X$ ve $Y$ hilesizdir. Buna göre $I(U; X) = d(\frac12 + \delta \,\Vert\, \frac12)$ ve $I(U; Y) = d(\frac12 + (1 - 2p) \delta \,\Vert\, \frac12)$. @thm:mutu-pinsker ispatının son adımı gereğince $d(\frac12 + \varepsilon \,\Vert\, \frac12)/\varepsilon^2 \to \frac2{\ln 2}$. Buna göre oran $(1 - 2p)^2$'ye yakınsar ve daha küçük hiçbir çarpan bütün $\delta$'lar için geçerli değildir.
:::

::: solution exr:mutu-tree
$\eta = (1 - 2p)^2$ olsun. Derinlik üzerinden tümevarımla, ağacın bütün bitleri hilesizdir.

1. $2$ modülüne göre $S' = S + N$ olsun; $N$ gürültüsü $S$'den bağımsızdır. Bütün $s', z$ için $\mathbb{P}(S' = s', N = z) = \mathbb{P}(S = s' + z) \, \mathbb{P}(N = z) = \frac12 \mathbb{P}(N = z)$ olur; burada $s' + z$, $2$ modülüne göredir. Buna göre $N$, $S'$'den bağımsızdır ve $S = S' + N$, $S'$'nin gürültülü bir kopyasıdır. $L'$ kelimesi $S'$'den ve çocuğun altındaki gürültülerden oluşur. Bu gürültüler $(S', N)$'den bağımsızdır, bu yüzden $N$, $(S', L')$'den bağımsızdır. Dolayısıyla $L' \to S' \to S$ olur; burada ikinci adım ikili simetrik kanaldır. $U = L'$, $X = S'$ ve $Y = S$ ile @thm:mutu-contraction şunu verir: $I(S; L') \le \eta \, I(S'; L')$.

2. $L^{(1)}, \ldots, L^{(b)}$, $L_n$'nin $b$ çocuğun altındaki parçaları olsun. $S$ verildiğinde bunlar bağımsızdır. Buna göre
$$ I(S; L_n) = H(L_n) - H(L_n \mid S) \le \sum_{i=1}^b H(L^{(i)}) - \sum_{i=1}^b H(L^{(i)} \mid S) = \sum_{i=1}^b I(S; L^{(i)}) , $$
bu, @cor:entr-subadditivity ve entropi için zincir kuralı gereğincedir. Madde 1 gereğince her terim, bir çocuk ile onun altında $n - 1$ derinliğindeki bitler arasındaki bilginin en çok $\eta$ katıdır. Bu bilgi $I(S; L_{n-1})$'dir, çünkü bir çocuğun altındaki ağaç aynı türden bir ağaçtır. Buna göre $I(S; L_n) \le b \eta \, I(S; L_{n-1})$. $I(S; L_0) = H(S) = 1$ ile iddia tümevarımla çıkar.

   @thm:mutu-contraction-many gürültüden önce bağımsız bitler gerektirir. $n - 1$ derinliğindeki bitler bağımsız değildir, çünkü aynı kökten gelirler. $b$ çocuklu bir düğüm gürültüden önce $b$ eşit bit verir. $1$ derinliği ve $b = 2$ için bu, @sec:mutu-contraction kısmındaki iki gürültülü bakış örneğidir; orada $\eta$ çarpanı fazla küçüktür.

3. $I(S; L_n)$, $(S, L_n)$'nin ortak dağılımının, marjinallerinin çarpımından ıraksamasıdır. $\{(s, l) : g(l) = s\}$ olayının çarpım altındaki olasılığı $\frac12$'dir, çünkü orada $S$, $L_n$'den bağımsız hilesiz bir bittir. @thm:mutu-pinsker gereğince $I(S; L_n) \ge \frac2{\ln 2} \big( \mathbb{P}(g(L_n) = S) - \frac12 \big)^2$ olur, bu da iddiadır. $b \eta < 1$ için bilgi $0$'a yakınsar ve her tahmin en çok $\frac12 + o(1)$ olasılıkla doğrudur. Yaprakların sayısı artar, ama kök kaybolur. Örneğin $b = 2$ ve $p = 0.2$, $b \eta = 0.72$ verir ve $n = 10$ için her tahmin en çok $0.614$ olasılıkla doğrudur.
:::

::: solution exr:mutu-four-bits
1. Beş gürültünün hepsi için en büyük değer $1 - h(p)$'dir. Bu değer $0.9192$, $0.7136$, $0.5310$, $0.1887$ ve $0.0290$'dır. Bu değeri yalnızca sekiz $x_i$ ve $1 - x_i$ fonksiyonu alır. Program, `examples/P5/divergence/` içindeki `All` programıdır ve testi bunu kontrol eder.
2. İkinci değerler $0.8947$, $0.6687$, $0.4810$, $0.1606$ ve $0.0241$'dir. Beş gürültünün hepsi için bunlar aynı $128$ fonksiyona aittir: bir $x_i$ ya da $1 - x_i$ fonksiyonundan yalnız bir kelimede farklı olanlara. Bir örnek, $x_4 = 0$ olan kelimelerin biri dışında hepsinde $1$ olan fonksiyondur.
:::

::: solution exr:mutu-lean-log-sum
$t > 0$ için `Real.log_le_sub_one_of_pos` lemması $\frac{bt}a$ noktasında $a - bt \le a \ln \frac ab - a \ln t$ verir. İki terim ve $t = (a_1 + a_2)/(b_1 + b_2)$ için sol tarafların toplamı $0$'dır.

```lean
import Mathlib.Analysis.SpecialFunctions.Log.Basic
import Mathlib.Tactic

theorem log_sum_term {a b t : ℝ} (ha : 0 < a) (hb : 0 < b) (ht : 0 < t) :
    a - b * t ≤ a * Real.log (a / b) - a * Real.log t := by
  have h := Real.log_le_sub_one_of_pos (show 0 < b * t / a by positivity)
  rw [Real.log_div (mul_pos hb ht).ne' ha.ne', Real.log_mul hb.ne' ht.ne'] at h
  rw [Real.log_div ha.ne' hb.ne']
  have ha0 : a ≠ 0 := ha.ne'
  have h1 : a * (b * t / a) = b * t := by
    field_simp
  have h2 := mul_le_mul_of_nonneg_left h ha.le
  rw [mul_sub a (b * t / a), h1] at h2
  linarith

theorem log_sum_two {a₁ a₂ b₁ b₂ : ℝ} (ha₁ : 0 < a₁) (ha₂ : 0 < a₂)
    (hb₁ : 0 < b₁) (hb₂ : 0 < b₂) :
    (a₁ + a₂) * Real.log ((a₁ + a₂) / (b₁ + b₂)) ≤
      a₁ * Real.log (a₁ / b₁) + a₂ * Real.log (a₂ / b₂) := by
  have ht : 0 < (a₁ + a₂) / (b₁ + b₂) := by positivity
  have h₁ := log_sum_term ha₁ hb₁ ht
  have h₂ := log_sum_term ha₂ hb₂ ht
  have h₃ : b₁ * ((a₁ + a₂) / (b₁ + b₂)) + b₂ * ((a₁ + a₂) / (b₁ + b₂)) = a₁ + a₂ := by
    have hb : b₁ + b₂ ≠ 0 := by positivity
    rw [← add_mul]
    field_simp
  linarith
```
:::
