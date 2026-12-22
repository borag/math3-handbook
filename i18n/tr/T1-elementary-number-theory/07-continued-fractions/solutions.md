---
title: Çözümler
source: content/T1-elementary-number-theory/07-continued-fractions/solutions.md
source_hash: "93668c5a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cfr-finite
1. $43/19 = [2; 3, 1, 4]$ ve $19/43 = [0; 2, 3, 1, 4]$. $19/43 = 0 + 1/(43/19)$ olduğu için ikinci açılım, birincinin önüne bir 0 konmuş hâlidir.
2. $[3; 4] = \frac{13}{4}$, bu yüzden $[2; 3, 4] = 2 + \frac{4}{13} = \frac{30}{13}$ ve $[1; 2, 3, 4] = 1 + \frac{13}{30} = \frac{43}{30}$.
3. $5/3 = [1; 1, 2] = [1; 1, 1, 1]$.
:::

::: answer chk:cfr-convergents
1. $a_n = 2, 3, 1, 4$ için tablo $p_n = 2, 7, 9, 43$ ve $q_n = 1, 3, 4, 19$ verir. $n = 3$ için $p_3 q_2 - p_2 q_3 = 43 \cdot 4 - 9 \cdot 19 = 172 - 171 = 1 = (-1)^2$.
2. $x = 4$, $y = 9$ bir çözümdür. @sec:cfr-convergents içindeki gibi, bütün çözümler $t \in \mathbb{Z}$ olmak üzere $x = 4 + 19t$, $y = 9 + 43t$ biçimindedir.
3. $n \geq 1$ için $q_n = a_n q_{n-1} + q_{n-2} \geq q_{n-1}$ olur, çünkü $a_n \geq 1$ ve $q_{n-2} \geq 0$. $n \geq 2$ için $q_{n-2} \geq 1$ olduğundan eşitsizlik kesindir.
:::

::: answer chk:cfr-infinite
1. $\sqrt 2 - 1 = [0; 2, 2, 2, \dots]$ ve $1/\sqrt 2 = [0; 1, 2, 2, 2, \dots]$, çünkü $x > 1$ için $1/x = [0; a_0, a_1, \dots]$.
2. $41/29 = p_4/q_4$ ve $q_5 = 70$. Bu yüzden $1/(29 \cdot 99) < |\sqrt 2 - 41/29| < 1/(29 \cdot 70)$, yani fark $1/2871$ ile $1/2030$ arasındadır. Gerçek değer yaklaşık $1/2378$'dir.
3. Sıra numarası tek sayı olan yakınsayanlar $\frac32$ ve $\frac{17}{12}$, $\sqrt 2$'den büyüktür. Sıra numarası çift sayı olanlar, $1$ ve $\frac75$, ondan küçüktür.
:::

::: answer chk:cfr-best
1. $\frac75 = p_2/q_2$, $n \geq 1$ olan bir yakınsayandır, bu yüzden bir en iyi yaklaşımdır. $\frac43$ değildir: $|2\sqrt 2 - 3| \approx 0.172$ değeri $|3\sqrt 2 - 4| \approx 0.243$ değerinden küçüktür ve buradaki payda 2 daha küçüktür.
2. $|\pi - 22/7| \approx 0.00126$ ve $1/(2 \cdot 7^2) \approx 0.0102$. Ölçüt sağlanır ve gerçekten $\frac{22}{7} = p_1/q_1$.
3. Yakınsayanlar $\frac11, \frac32, \frac75$'dir ve sonraki payda 12, 10'u aşar. Bu yüzden $t = \lfloor (10 - 2)/5 \rfloor = 1$ olur ve ara kesir $\frac{3 + 7}{2 + 5} = \frac{10}{7}$ olur. $|\sqrt 2 - \frac75| \approx 0.01421$ ve $|\sqrt 2 - \frac{10}{7}| \approx 0.01436$ olduğundan cevap $\frac75$'dir.
:::

::: answer chk:cfr-periodic
1. $y = [\overline{2; 1}]$, $y = 2 + 1/(1 + 1/y) = 2 + y/(y + 1)$ eşitliğini sağlar. Bu yüzden $y^2 - 2y - 2 = 0$ ve $y = 1 + \sqrt 3$ olur; burada $P = Q = 1$ ve $d = 3$.
2. $(P_k, Q_k, a_k)$ üçlüleri $(0, 1, 3)$, $(3, 5, 1)$, $(2, 2, 2)$, $(2, 5, 1)$, $(3, 1, 6)$ ve sonra yine $(3, 5, 1)$'dir. Demek ki $\sqrt{14} = [3; \overline{1, 2, 1, 6}]$.
3. Hayır: eşleniği $(1 - \sqrt{13})/2 \approx -1.30$, $-1$'den küçüktür. Bu yüzden açılım saf periyodik değildir. Gerçekte $(1 + \sqrt{13})/2 = [2; \overline{3}]$ ve $x_1 = (3 + \sqrt{13})/2$ indirgenmiştir.
:::

::: answer chk:cfr-famous
1. $a_n = 2, 1, 2, 1, 1, 4$ için indirgeme bağıntısı $p_n = 2, 3, 8, 11, 19, 87$ ve $q_n = 1, 1, 3, 4, 7, 32$ verir.
2. Açılım sonsuzdur, bu yüzden $e$ irrasyoneldir ve $A \neq 0$. $A \neq 0$ olan böyle bir denklemin kökü, @thm:cfr-lagrange-periodic gereğince periyodik açılımlı bir karesel irrasyonel olurdu. Periyodik bir açılım sonlu sayıda değer alır, ama $e$'nin kısmi bölümleri $2k$ sınırsızdır.
3. $\log_2 \frac43 + \log_2 \frac98 + \log_2 \frac{16}{15} = \log_2 \frac{4 \cdot 9 \cdot 16}{3 \cdot 8 \cdot 15} = \log_2 \frac{576}{360} = \log_2 \frac85$.
:::

## Alıştırmalar

::: solution exr:cfr-expand-rationals
$355/113 = [3; 7, 16]$ ve yakınsayanlar $3, \frac{22}{7}, \frac{355}{113}$'tir. Sonra $89/55 = [1; 1, 1, 1, 1, 1, 1, 1, 2]$ ve yakınsayanlar $1, 2, \frac32, \frac53, \frac85, \frac{13}{8}, \frac{21}{13}, \frac{34}{21}, \frac{89}{55}$'dur; bunlar Fibonacci sayılarının oranlarıdır. Son olarak $-17/5 = -4 + \frac35$, yani $-17/5 = [-4; 1, 1, 2]$ ve yakınsayanlar $-4, -3, -\frac72, -\frac{17}{5}$'dir.
:::

::: solution exr:cfr-sqrt-small
$\sqrt 3$ için $(P_k, Q_k, a_k)$ üçlüleri $(0, 1, 1)$, $(1, 2, 1)$, $(1, 1, 2)$'dir, yani $\sqrt 3 = [1; \overline{1, 2}]$. Yakınsayanlar $\frac11, \frac21, \frac53, \frac74, \frac{19}{11}, \frac{26}{15}, \frac{71}{41}$'dir ve $p^2 - 3q^2$ ifadesi $-2, 1, -2, 1, -2, 1, -2$ değerlerini alır.

$\sqrt 7$ için üçlüler $(0, 1, 2)$, $(2, 3, 1)$, $(1, 2, 1)$, $(1, 3, 1)$, $(2, 1, 4)$'tür, yani $\sqrt 7 = [2; \overline{1, 1, 1, 4}]$. Yakınsayanlar $\frac21, \frac31, \frac52, \frac83, \frac{37}{14}, \frac{45}{17}, \frac{82}{31}, \frac{127}{48}$'dir ve $p^2 - 7q^2$ ifadesi $-3, 2, -3, 1, -3, 2, -3, 1$ değerlerini alır. İki durumda da 1 değeri her periyodun sonunda gelir.
:::

::: solution exr:cfr-linear
$43/19 = [2; 3, 1, 4]$ için $p_2/q_2 = 9/4$ ve $43 \cdot 4 - 19 \cdot 9 = 1$. 5 ile çarpın: $x = 20$, $y = 45$ değerleri $43x - 19y = 5$ denklemini sağlar. @sec:cfr-convergents içindeki gibi, Öklid lemması bütün çözümleri verir: $t \in \mathbb{Z}$ olmak üzere $x = 20 + 19t$, $y = 45 + 43t$.

$89/55$ için sondan bir önceki yakınsayan $34/21$'dür ve $89 \cdot 21 - 34 \cdot 55 = -1$. Bu yüzden $89 \cdot (-21) + 55 \cdot 34 = 1$ olur ve bütün çözümler $t \in \mathbb{Z}$ olmak üzere $x = -21 + 55t$, $y = 34 - 89t$'dir.
:::

::: solution exr:cfr-value
$y = [\overline{2; 3}]$ olsun. O zaman $y = 2 + 1/(3 + 1/y) = 2 + y/(3y + 1)$, yani $3y^2 - 6y - 2 = 0$ ve pozitif kök $y = 1 + \sqrt{15}/3$ olur. Buradan şu bulunur:
$$
[1; \overline{2, 3}] = 1 + \frac1y = 1 + \frac{3}{3 + \sqrt{15}} = 1 + \frac{3(\sqrt{15} - 3)}{6} = \frac{-1 + \sqrt{15}}{2} .
$$
Kontrol olarak $(\sqrt{15} - 1)/2 \approx 1.4365$ ve açılım $1, 2, 3, 2, 3$ ile başlar.
:::

::: solution exr:cfr-constant
$x = [a; a, a, \dots]$ değeri $x = a + 1/x$ eşitliğini sağlar, çünkü $x_1$'in açılımı $x$'in açılımıdır. Bu yüzden $x^2 - ax - 1 = 0$ ve $x > 0$ için $x = \bigl(a + \sqrt{a^2 + 4}\bigr)/2$ bulunur. $a = 1$ için bu $\varphi = (1 + \sqrt 5)/2$, $a = 2$ için $(2 + \sqrt 8)/2 = 1 + \sqrt 2$ olur.
:::

::: solution exr:cfr-sqrt-families
$a^2 < a^2 + 1 < (a + 1)^2$ olduğundan $\sqrt{a^2 + 1}$'in tam kısmı $a$'dır. Sonra $x_1 = 1/(\sqrt{a^2 + 1} - a) = \sqrt{a^2 + 1} + a$ olur, tam kısmı $2a$'dır ve $x_1 - 2a = \sqrt{a^2 + 1} - a = 1/x_1$. Bu yüzden $x_2 = x_1$ ve $\sqrt{a^2 + 1} = [a; \overline{2a}]$.

$a \geq 1$ için $a^2 < a^2 + 2 < (a + 1)^2$ olduğundan yine $a_0 = a$. Şimdi $x_1 = 1/(\sqrt{a^2 + 2} - a) = (\sqrt{a^2 + 2} + a)/2$. Pay $2a$ ile $2a + 2$ arasındadır, bu yüzden $a_1 = a$ ve $x_1 - a = (\sqrt{a^2 + 2} - a)/2$. Sonra $x_2 = 2/(\sqrt{a^2 + 2} - a) = \sqrt{a^2 + 2} + a$, yani $a_2 = 2a$ ve $x_3 = 1/(\sqrt{a^2 + 2} - a) = x_1$. Demek ki $\sqrt{a^2 + 2} = [a; \overline{a, 2a}]$.

$a \geq 2$ için aynı adımlar $\sqrt{a^2 - 1} = [a - 1; \overline{1, 2a - 2}]$ verir. Burada $x_1 = (\sqrt{a^2 - 1} + a - 1)/(2a - 2)$ ifadesinin tam kısmı 1'dir ve $x_2 = \sqrt{a^2 - 1} + a - 1$. $a = 2$ için bu $\sqrt 3 = [1; \overline{1, 2}]$ olur.
:::

::: solution exr:cfr-between
$\delta = p_{n+1} q_n - p_n q_{n+1} = \pm 1$ yazın. Determinant $\pm 1$ olduğundan $p = u p_n + v p_{n+1}$ ve $q = u q_n + v q_{n+1}$ olacak şekilde $u$ ve $v$ tam sayıları vardır. O zaman
$$
p q_n - p_n q = v \delta, \qquad p_{n+1} q - p q_{n+1} = u \delta .
$$
$p/q$ iki yakınsayanın kesin olarak arasında olduğundan $p/q - p_n/q_n$ ve $p_{n+1}/q_{n+1} - p/q$ farklarının ikisi de $\delta$ ile aynı işarettedir. Bu yüzden $u \geq 1$ ve $v \geq 1$ olur ve $q = u q_n + v q_{n+1} \geq q_n + q_{n+1} > q_{n+1}$. En küçük payda $u = v = 1$ için, yani $(p_n + p_{n+1})/(q_n + q_{n+1})$ kesri için elde edilir.
:::

::: solution exr:cfr-reverse
$n = 0$ için $p_0/p_{-1} = a_0 = [a_0]$. $n \geq 1$ için indirgeme bağıntısı şunu verir:
$$
\frac{p_n}{p_{n-1}} = a_n + \frac{p_{n-2}}{p_{n-1}} = a_n + \frac{1}{p_{n-1}/p_{n-2}} ,
$$
ve $n$ üzerinden tümevarım iddiayı ispatlar. Burada $a_0 \geq 1$ olması bütün $p_n \geq 1$ yapar. Aynı argüman $q_1/q_0 = a_1$'den başlayarak $q_n/q_{n-1}$ için de işler. $67/29 = [2; 3, 4, 2]$ için $p_3/p_2 = 67/30 = [2; 4, 3, 2]$ ve $q_3/q_2 = 29/13 = [2; 4, 3]$.
:::

::: solution exr:cfr-periods
$d$ üzerinde `Sqrt` kullanan bir döngü bir saniyeden kısa sürer. $d \leq 10^5$ olan tam kare olmayanlar arasında 11 486 tanesinin periyodunun uzunluğu tek sayıdır. En uzun periyodun uzunluğu 750'dir ve $d = 95\,131$ için görülür. $d \leq 200$ için en uzunu 22'dir ve $d = 166$ için görülür, @fig:cfr-sqrt-periods içindeki gibi.
:::

::: solution exr:cfr-best-converse
$p/q$ bir en iyi yaklaşım olsun. $q \geq 1 = q_0$ ve $q_n \to \infty$ olduğundan $q_n \leq q$ koşulunu sağlayan en büyük $n$ vardır ve o zaman $q < q_{n+1}$. $p/q \neq p_n/q_n$ olduğunu varsayın. O zaman @thm:cfr-best-approximation, $|qx - p| > |q_n x - p_n|$ verir. Ama $q_n \leq q$ olduğundan bu, en iyi yaklaşımın tanımıyla çelişir. Bu yüzden $p/q = p_n/q_n$.

$p_0/q_0 = a_0$ yakınsayanı her zaman bir en iyi yaklaşım değildir. $x = \varphi \approx 1.618$ için $|1 \cdot x - 2| \approx 0.382$ değeri $|1 \cdot x - 1| \approx 0.618$ değerinden küçüktür. Genel olarak $a_0$ ancak ve ancak $a_1 = 1$ ise en iyi yaklaşım değildir.
:::

::: solution exr:cfr-two-consecutive
@prop:cfr-alternating gereğince $x$, iki yakınsayanın kesin olarak arasındadır, bu yüzden @prop:cfr-determinant gereğince şu bulunur:
$$
\left| x - \frac{p_n}{q_n} \right| + \left| x - \frac{p_{n+1}}{q_{n+1}} \right| = \left| \frac{p_{n+1}}{q_{n+1}} - \frac{p_n}{q_n} \right| = \frac{1}{q_n q_{n+1}} .
$$
İki hatanın da kendi $q$ değeri için en az $1/(2q^2)$ olduğunu varsayın. O zaman $1/(q_n q_{n+1}) \geq 1/(2q_n^2) + 1/(2q_{n+1}^2)$. Ama $1/(2q_n^2) + 1/(2q_{n+1}^2) \geq 1/(q_n q_{n+1})$, çünkü fark $(1/q_n - 1/q_{n+1})^2/2$'dir. Bu yüzden her yerde eşitlik vardır ve $|x - p_n/q_n| = 1/(2q_n^2)$ olur. Bu da $x$'i rasyonel yapar; bu bir çelişkidir.
:::

::: solution exr:cfr-gauss-measure
$1/x$'in kesirli kısmı $y$, ancak ve ancak bir $k \geq 1$ tam sayısı için $1/(k + t) \leq x < 1/k$ ise $t$'yi aşmaz. Bu olaylar birbirini dışlar, bu yüzden $G(s) = \log_2(1 + s)$ olmak üzere şu bulunur:
$$
P(y \leq t) = \sum_{k \geq 1} \Bigl( G\bigl(\tfrac1k\bigr) - G\bigl(\tfrac{1}{k + t}\bigr) \Bigr) = \sum_{k \geq 1} \Bigl( \log_2 \frac{k + 1}{k} - \log_2 \frac{k + 1 + t}{k + t} \Bigr) .
$$
$k \leq K$ üzerindeki toplam sadeleşir ve $\log_2(K + 1) - \log_2 \frac{K + 1 + t}{1 + t}$ olur; bu ifade $\log_2(1 + t)$'ye yakınsar. Benzer biçimde, ancak ve ancak $1/(k + 1) < x \leq 1/k$ ise $\lfloor 1/x \rfloor = k$ olur ve bunun olasılığı şudur:
$$
\log_2 \frac{k + 1}{k} - \log_2 \frac{k + 2}{k + 1} = \log_2 \frac{(k + 1)^2}{k(k + 2)} = \log_2 \Bigl( 1 + \frac{1}{k(k + 2)} \Bigr) .
$$
Demek ki $x = [0; a_1, a_2, \dots]$ bu dağılıma uyuyorsa, tam kısımları çıkarılmış bütün tam bölümleri de aynı dağılıma uyar ve her $a_n$ Gauss-Kuzmin yasasına kesin olarak uyar. Kuzmin teoremi, $x_n - a_n$ dağılımının, düzgün dağılım gibi makul her başlangıç dağılımı için bu dağılıma yakınsadığını söyler.
:::

::: solution exr:cfr-hurwitz-proof
$k = n$ ve $k = n + 1$ için $|x - p_k/q_k| \geq 1/(\sqrt 5\, q_k^2)$ olduğunu varsayın. @exr:cfr-two-consecutive alıştırmasındaki gibi şu bulunur:
$$
\frac{1}{q_n q_{n+1}} = \left| x - \frac{p_n}{q_n} \right| + \left| x - \frac{p_{n+1}}{q_{n+1}} \right| \geq \frac{1}{\sqrt 5} \left( \frac{1}{q_n^2} + \frac{1}{q_{n+1}^2} \right) .
$$
$\sqrt 5\, q_n q_{n+1}$ ile çarpmak, $\lambda = q_{n+1}/q_n$ için $\lambda + 1/\lambda \leq \sqrt 5$ verir. Bu yüzden $\lambda^2 - \sqrt 5 \lambda + 1 \leq 0$ olur ve $\lambda$, $1/\varphi$ ile $\varphi$ köklerinin arasındadır. $\lambda$ rasyonel olduğundan $\lambda < \varphi$.

Sınır $k = n + 2$ için de sağlanmasaydı, aynı argüman $\mu = q_{n+2}/q_{n+1} < \varphi$ verirdi. Ama $\mu = a_{n+2} + q_n/q_{n+1} \geq 1 + 1/\lambda > 1 + 1/\varphi = \varphi$. Demek ki ardışık her üç yakınsayandan en az biri sınırı sağlar ve böyle sonsuz çoklukta kesir vardır.
:::

::: solution exr:cfr-galois
Adım 1. $x$ indirgenmiş olsun ve $a_0 = \lfloor x \rfloor \geq 1$ olsun. O zaman $x_1 = 1/(x - a_0) > 1$ ve eşlenik alınca $x_1' = 1/(x' - a_0)$ olur. $x' < 0$ olduğundan $x' - a_0 < -1$, dolayısıyla $-1 < x_1' < 0$. Demek ki $x_1$ indirgenmiştir ve tümevarımla her $x_k$ de öyledir.

Adım 2. $x' = a_0 + 1/x_1'$ eşitliğinden $-1/x_1' = a_0 - x'$ elde ederiz; $-1 < x' < 0$ olduğundan bu değer $a_0$ ile $a_0 + 1$ arasındadır. Bu yüzden $a_0 = \lfloor -1/x_1' \rfloor$ ve $x = a_0 + 1/x_1$, $x_1$ tarafından belirlenir.

Adım 3. @thm:cfr-lagrange-periodic gereğince bir $j \geq 0$ ve $l \geq 1$ için $x_j = x_{j+l}$. $j \geq 1$ ise 1. adıma göre $x_{j-1}$ ve $x_{j-1+l}$ indirgenmiştir ve 2. adım $x_{j-1} = x_{j-1+l}$ verir. Aşağı inerek $x_0 = x_l$ bulunur, yani $x$'in açılımı saf periyodiktir.

Adım 4. $x = [\overline{a_0; \dots, a_{k-1}}]$ olsun. O zaman $a_0 = a_k \geq 1$, yani $x > 1$. Ayrıca $x = [a_0; \dots, a_{k-1}, x]$, bu yüzden @thm:cfr-recurrence gereğince $x$, $f(t) = q_{k-1} t^2 + (q_{k-2} - p_{k-1}) t - p_{k-2}$ polinomunun bir köküdür. Öbür kök $x'$'dür. Şimdi $f(0) = -p_{k-2} < 0$ ve $a_0 \geq 1$ olduğundan $f(-1) = (q_{k-1} - q_{k-2}) + (p_{k-1} - p_{k-2}) > 0$. Bu yüzden $f$'nin $(-1, 0)$ aralığında bir kökü vardır ve $x > 1$ olduğundan bu kök $x'$'dür. Demek ki $x$ indirgenmiştir.

Tersine çevrilmiş periyot için @sec:cfr-convergents içindeki matris çarpımı şunu verir:
$$
\begin{pmatrix} p_{k-1} & p_{k-2} \\ q_{k-1} & q_{k-2} \end{pmatrix} = \begin{pmatrix} a_0 & 1 \\ 1 & 0 \end{pmatrix} \cdots \begin{pmatrix} a_{k-1} & 1 \\ 1 & 0 \end{pmatrix} .
$$
Her çarpan simetriktir, bu yüzden devrik, çarpanların ters sırayla çarpımıdır. Böylece $z = [\overline{a_{k-1}; \dots, a_0}]$, $z = (p_{k-1} z + q_{k-1})/(p_{k-2} z + q_{k-2})$ eşitliğini sağlar, yani $p_{k-2} z^2 + (q_{k-2} - p_{k-1}) z - q_{k-1} = 0$. $z = -1/t$ koyup $-t^2$ ile çarpın: bu $f(t) = 0$ verir. $f$'nin kökleri $x$ ve $x'$'dür, bu yüzden $-1/z$, $x$ ya da $x'$'dür. $z > 1$ olduğundan $-1/z$, $(-1, 0)$ aralığındadır, dolayısıyla $-1/z = x'$ ve $z = -1/x'$.
:::

::: solution exr:cfr-niven
$(a - bx)^n$ ifadesini açın: $c_j$ tam sayılar olmak üzere $f(x) = \frac{1}{n!} \sum_{j=n}^{2n} c_j x^j$. Bu yüzden $j < n$ ve $j > 2n$ için $f^{(j)}(0) = 0$ ve $n \leq j \leq 2n$ için $f^{(j)}(0) = j!\, c_j/n!$ bir tam sayıdır. Ayrıca $a - b(a/b - x) = bx$ olduğundan $f(\pi - x) = f(x)$. Bu yüzden $f^{(j)}(\pi) = (-1)^j f^{(j)}(0)$ da bir tam sayıdır ve $F(0)$ ile $F(\pi)$ de öyledir.

$f^{(2n+2)} = 0$ olduğundan $F'' + F = f$ olur. Böylece şu bulunur:
$$
\frac{d}{dx} \bigl( F'(x) \sin x - F(x) \cos x \bigr) = F''(x) \sin x + F(x) \sin x = f(x) \sin x ,
$$
ve buradan $\int_0^\pi f(x) \sin x \, dx = F(\pi) + F(0)$ bulunur; bu bir tam sayıdır.

$0 < x < \pi$ için $x^n < \pi^n$ ve $0 < a - bx < a$ olduğundan $0 < f(x) \sin x < \pi^n a^n/n!$. Bu yüzden integral, 0 ile $\pi (\pi a)^n/n!$ arasında kesin olarak yer alır ve bu sayı büyük $n$ için 1'den küçüktür. 0 ile 1 arasında kesin olarak yer alan bir tam sayı yoktur, bu yüzden $\pi$ irrasyoneldir.
:::
