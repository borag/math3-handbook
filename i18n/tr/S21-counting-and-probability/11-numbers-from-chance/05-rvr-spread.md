---
title: "Ortalamadan ne kadar uzak"
source: content/S21-counting-and-probability/11-numbers-from-chance/05-rvr-spread.md
source_hash: "0f8cc6e6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir panayırda üç oyunun oynama ücreti aynı. A oyunu her zaman 2 lira öder. B oyunu 0 ya da 4 lira öder, her birinin olasılığı $\frac{1}{2}$. C oyunu $\frac{1}{10}$ olasılıkla 20 lira, aksi hâlde 0 lira öder. Her oyunun beklenen kazancı 2 liradır. Ama oyunlar birbirine benzemez. A oyununda kazancı oynamadan önce bilirsiniz. C oyununda 10 oyunun 9'unda hiçbir şey kazanmazsınız, ara sıra da büyük bir tutar kazanırsınız. Beklenen değer bu farkı görmez. Değerlerin ortalamadan ne kadar yayıldığını ölçen ikinci bir sayıya ihtiyacımız var. @fig:rvr-spread üç oyunu gösterir.

::: figure fig:rvr-spread {fig=s21-rvr-spread width=0.95}
A, B ve C oyunlarındaki kazançların dağılımları. Kesikli çizgi her oyunda beklenen kazancı, yani 2'yi gösterir. Standart sapmalar 0, 2 ve 6'dır.
:::

## Varyans ve standart sapma

Bir değerin ortalamadan farkı $X - E(X)$'tir. Bu farkın ortalaması, @prop:rvr-linear gereğince $E(X) - E(X) = 0$ olur, çünkü pozitif ve negatif farklar birbirini götürür. Bu yüzden önce farkların karesini alırız.

::: definition def:rvr-variance (Varyans ve standart sapma) {lean="none: the school form of ProbabilityTheory.variance for a random variable with finitely many values"}
$X$, beklenen değeri $E(X)$ olan bir rastgele değişken olsun. $X$'in **varyans**ı, $E(X)$'ten uzaklığın karesinin ortalamasıdır:
$$ \operatorname{Var}(X) = E\Big(\big(X - E(X)\big)^2\Big). $$
$\sigma = \sqrt{\operatorname{Var}(X)}$ sayısına $X$'in **standart sapma**sı denir.
:::

Varyans, karelerin ortalaması olduğu için en az 0'dır. Varyans yalnızca $X$, 1 olasılıkla $E(X)$'e eşit olduğunda 0'dır. Standart sapmanın birimi $X$'in birimiyle aynıdır: $X$ metre cinsinden bir uzunluksa $\operatorname{Var}(X)$ metrekare cinsindendir, $\sigma$ ise metre cinsindendir. Kabaca $\sigma$, $X$'in ortalamasından tipik uzaklığıdır.

::: example ex:rvr-three-games (Üç oyun)
A oyununda kazanç her zaman 2'dir, bu yüzden $\operatorname{Var}(A) = 0$ ve $\sigma = 0$ olur. B oyununda 2'den fark $-2$ ya da 2'dir ve karesi her zaman 4'tür, bu yüzden $\operatorname{Var}(B) = 4$ ve $\sigma = 2$ olur. C oyununda farkın karesi $\frac{9}{10}$ olasılıkla $(0 - 2)^2 = 4$, $\frac{1}{10}$ olasılıkla $(20 - 2)^2 = 324$'tür. Buradan şu sonuç çıkar:
$$ \operatorname{Var}(C) = 4 \cdot \frac{9}{10} + 324 \cdot \frac{1}{10} = 3.6 + 32.4 = 36, $$
Ayrıca $\sigma = 6$ olur.
:::

## Daha kısa bir yol

::: theorem thm:rvr-shortcut (Karenin ortalamasından varyans)
Her $X$ rastgele değişkeni için şu eşitlik geçerlidir:
$$ \operatorname{Var}(X) = E(X^2) - E(X)^2. $$
:::

::: proof
$m = E(X)$ olsun; bu bir sayıdır. O zaman $(X - m)^2 = X^2 - 2mX + m^2$ olur. Beklenen değerin doğrusallığı ve @prop:rvr-linear gereğince şu eşitlik geçerlidir:
$$ \operatorname{Var}(X) = E(X^2) - 2m E(X) + m^2 = E(X^2) - 2m^2 + m^2 = E(X^2) - m^2. $$
:::

::: example ex:rvr-die-var (Tek zar)
Tek zar için $E(X) = \frac{7}{2}$ ve @pit:rvr-square gereğince $E(X^2) = \frac{91}{6}$ olur. Buradan şu sonuç çıkar:
$$ \operatorname{Var}(X) = \frac{91}{6} - \frac{49}{4} = \frac{182 - 147}{12} = \frac{35}{12} \approx 2.92, $$
Ayrıca $\sigma \approx 1.71$ olur.
:::

$P(A) = p$ olan bir $I_A$ gösterge değişkeni için $I_A^2 = I_A$ olur, çünkü $0^2 = 0$ ve $1^2 = 1$'dir. Yani $E(I_A^2) = p$ olur ve şu eşitlik geçerlidir:
$$ \operatorname{Var}(I_A) = p - p^2 = p(1 - p). $$
Bu değer en büyük değerini, yani $\frac{1}{4}$ değerini $p = \frac{1}{2}$ iken alır. $p = 0$ ve $p = 1$ iken, yani sonuç kesinken, 0'dır.

::: proposition prop:rvr-var-linear (Ölçek değişimi)
Her $X$ rastgele değişkeni ve her $a$, $b$ sayısı için $\operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X)$ olur. $aX + b$'nin standart sapması da $X$'in standart sapmasının $|a|$ katıdır.
:::

::: proof
@prop:rvr-linear gereğince $aX + b - E(aX + b) = a\big(X - E(X)\big)$ olur. Bunun karesi $a^2 \big(X - E(X)\big)^2$'dir ve ortalaması $a^2 \operatorname{Var}(X)$'tir. Karekökünü alın.
:::

$b$ kadar bir kaydırma bütün değerleri aynı miktarda oynatır, bu yüzden yayılımı değiştirmez. Metreden santimetreye geçmek gibi bir birim değişimi ise standart sapmayı 100 ile çarpar.

## Bağımsız rastgele değişkenlerin toplamı

Bir toplamın ortalaması için @thm:rvr-linearity hiçbir koşul istemez. Bir toplamın varyansı için bir koşul gerekir. Bölüm 9'da $A$ ve $B$ olayları $P(A \cap B) = P(A)P(B)$ olduğunda [[independent-events-school|bağımsız]] olur. $X$ ve $Y$ rastgele değişkenlerine, $X$'in her $x$ değeri ve $Y$'nin her $y$ değeri için $X = x$ ve $Y = y$ olayları bağımsızsa bağımsız deriz. İki zardaki sayılar bu anlamda bağımsızdır.

::: theorem thm:rvr-independent (Bağımsız rastgele değişkenlerin çarpımı ve toplamı)
$X$ ve $Y$ bağımsız rastgele değişkenlerse $E(XY) = E(X)E(Y)$ olur ve şu eşitlik geçerlidir:
$$ \operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y). $$
:::

::: proof
Çıktıları, $X$ ve $Y$'nin $(x, y)$ değer çiftine göre gruplara ayırın. @thm:rvr-outcomes teoreminin ispatındaki gibi şu eşitlik geçerlidir:
$$ \begin{aligned} E(XY) &= \sum_{x, y} xy\, P(X = x \text{ ve } Y = y) = \sum_{x, y} xy\, P(X = x) P(Y = y) \\ &= \Big(\sum_x x P(X = x)\Big)\Big(\sum_y y P(Y = y)\Big). \end{aligned} $$
Bu, $E(X)E(Y)$'dir. Varyans için $(X + Y)^2$'yi açın ve @thm:rvr-shortcut teoremini kullanın:
$$ \begin{aligned} \operatorname{Var}(X + Y) &= E(X^2) + 2E(XY) + E(Y^2) - \big(E(X) + E(Y)\big)^2 \\ &= \operatorname{Var}(X) + \operatorname{Var}(Y) + 2\big(E(XY) - E(X)E(Y)\big). \end{aligned} $$
Son parantez 0'dır.
:::

Aynı açılım, $X_1, \dots, X_n$ gibi $n$ rastgele değişken için de, herhangi ikisi bağımsız olduğunda işe yarar: o zaman $\operatorname{Var}(X_1 + \dots + X_n) = \operatorname{Var}(X_1) + \dots + \operatorname{Var}(X_n)$ olur. İki zarın toplamı $S$ için $\operatorname{Var}(S) = \frac{35}{12} + \frac{35}{12} = \frac{35}{6}$ ve $\sigma \approx 2.42$ olur. Bölüm 12 bu kuralı $n$ denemedeki başarı sayısı için kullanır.

::: pitfall pit:rvr-double (Aynı zarı iki kez almak)
Kim şöyle diyor: “$\operatorname{Var}(X + X) = \operatorname{Var}(X) + \operatorname{Var}(X) = 2 \operatorname{Var}(X)$.” Ama $X + X = 2X$ ve @prop:rvr-var-linear, $\operatorname{Var}(2X) = 4 \operatorname{Var}(X)$ verir. Toplam kuralı bağımsız rastgele değişkenler ister ve $X$ kendisinden bağımsız değildir. Tek bir atışı ikiye katlamak, iki atışı toplamaktan daha çok yayılım verir: bir zar için $2X$ değişkeninde $\sigma \approx 3.42$ olur, ama iki zarın toplamında $\sigma \approx 2.42$ olur.
:::

::: check chk:rvr-spread
1. Bir rastgele değişken 1 ve 5 değerlerini alıyor, her birinin olasılığı $\frac{1}{2}$. Varyansını ve standart sapmasını bulun.
2. Bir zarın iki atışında altı gelme sayısının varyansını, @chk:rvr-distribution kutusundaki tabloyla bulun. Cevabı @thm:rvr-independent ile kontrol edin.
3. $X$ rastgele değişkeni için $E(X) = 10$ ve $\sigma = 3$. $Y = 2X - 5$ ve $Z = 100 - X$'in ortalamasını ve standart sapmasını bulun.
4. A, B ve C oyunlarından hangisini seçerdiniz, neden? Beklenen değer seçmenize yardım eder mi?
:::
