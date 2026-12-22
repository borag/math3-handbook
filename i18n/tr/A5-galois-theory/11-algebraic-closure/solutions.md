---
title: Çözümler
source: content/A5-galois-theory/11-algebraic-closure/solutions.md
source_hash: "aaa879f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:aclo-closed
1. $\mathbb{F}_2$ üzerinde $x^2 + x + 1$ polinomu 0'da ve 1'de 1 değerini alır. $\mathbb{F}_5$ üzerinde $a \neq 0$ için $a^4 = 1$ olur, bu yüzden $x^4 + 1$ polinomu 1 ve 2 değerlerini alır ve kökü yoktur. Yine de indirgenebilir: $\mathbb{F}_5[x]$ içinde $x^4 + 1 = (x^2 + 2)(x^2 + 3)$.
2. $\mathbb{C}$ cebirsel kapalı olduğu için (1) koşulu sağlanır ve (3) koşulu @thm:aclo-closed-equiv gereğince buradan çıkar. $\mathbb{R}[x]$ içinde $x^2 + 1$ indirgenemezdir, çünkü bir çarpanlara ayırma gerçek bir kök verirdi.
3. $\alpha^2 - 1 = \sqrt[3]{2}$ olduğundan $(\alpha^2 - 1)^3 = 2$ olur. Açınca $x^6 - 3x^4 + 3x^2 - 3$ bulunur ve $\alpha$ bunun bir köküdür.
:::

::: answer chk:aclo-closure
1. $\mathbb{C}$ değildir, çünkü $\pi \in \mathbb{C}$ sayısı $\mathbb{Q}(i)$ üzerinde cebirsel değildir. $\overline{\mathbb{Q}}$ öyledir: $\mathbb{Q}(i)$'yi içerir, $\mathbb{Q}$ üzerinde ve dolayısıyla $\mathbb{Q}(i)$ üzerinde cebirseldir ve @prop:aclo-qbar-closed gereğince cebirsel kapalıdır.
2. Monik polinomlar şunlardır: 1. dereceden $x$ ve $x + 1$; 2. dereceden $x^2$, $x^2 + 1$, $x^2 + x$, $x^2 + x + 1$. Her birine bir değişken karşılık gelir. $E_1$ cisminde $x_x$ sınıfı 0, $x_{x+1}$ sınıfı 1, $x_{x^2}$ sınıfı 0 ve $x_{x^2+1}$ sınıfı 1'dir, çünkü $x^2 + 1 = (x + 1)^2$. $x_{x^2+x}$ sınıfı $\mathfrak{m}$'ye bağlı olarak 0 ya da 1'dir. $x_{x^2+x+1}$ sınıfı $\mathbb{F}_2$ içinde değildir, çünkü $x^2 + x + 1$ polinomunun orada kökü yoktur.
3. $5$, $8$ ve $9$ sayılarının $n!$'i bölmesi gerekir. $5! = 120$ sayısı 9'a bölünmez, $6! = 720 = 16 \cdot 45$ sayısı ise üçüne de bölünür. Demek ki $n = 6$.
:::

::: answer chk:aclo-countable
1. Yedi sayı: $2x^2 + 2x - 1$ polinomundan $(\sqrt 3 - 1)/2 \approx 0.366$, $x^2 + 2x - 1$ polinomundan $\sqrt 2 - 1 \approx 0.414$, $2x - 1$ polinomundan $1/2$, $x^2 + x - 1$ polinomundan $(\sqrt 5 - 1)/2 \approx 0.618$, $2x^2 - 1$ polinomundan $\sqrt 2/2 \approx 0.707$, $x^2 + 2x - 2$ polinomundan $\sqrt 3 - 1 \approx 0.732$ ve $2x^2 + x - 2$ polinomundan $(\sqrt{17} - 1)/4 \approx 0.781$.
2. $f = 2x - 1$ ve $f' = 2$, yani $M = 2$ ve $c = 1/2$, $d = 1$. $p/q = 1/3$ için: $|1/2 - 1/3| = 1/6$ ve $c/q = 1/6$. Sınır eşitlikle sağlanır.
3. $L = 0.110001000000000000000001000000\dots$ olur ve 1'ler 1., 2., 6. ve 24. basamaklardadır. $n = 4$ için $n! = 24$ ve $(n+1)! = 120$. Üsler $d = 4$ için $96 - 120 = -24$, $d = 5$ için $120 - 120 = 0$'dır.
:::

::: answer chk:aclo-independence
1. $f(x^2, y^3) = 0$ ise $\mathbb{Q}[X, Y]$ içindeki $f(X^2, Y^3)$ polinomu 0'dır. $f$'nin farklı $X^aY^b$ tek terimlileri farklı $X^{2a}Y^{3b}$ tek terimlilerine gider, bu yüzden $f = 0$. $u = x^2$, $v = y^3$ ve $w = xy$ için $w^6 = u^3v^2$ bağıntısı üçünün bağımlı olduğunu gösterir.
2. $\{x, y\}$ bağımsızdır ve $x + y \in \mathbb{Q}(x, y)$ elemanı $\mathbb{Q}(x, y)$ üzerinde cebirseldir. @lem:aclo-adjoin gereğince $\{x, y, x + y\}$ bağımlıdır. $x_3 - x_1 - x_2$ polinomu bu küme üzerinde sıfır olur.
3. $S' = \{x\}$. $t = xy$ elemanı $\mathbb{Q}(x, y)$ içindedir, bu yüzden $K(S)$ üzerinde cebirseldir. $t$, $\mathbb{Q}(x)$ üzerinde cebirsel olsaydı $y = t/x$ de öyle olurdu. $\mathbb{Q}(x, t)$ üzerindeki $xY - t$ polinomunun kökü $y$'dir.
:::

::: answer chk:aclo-bases
1. Cisim $\mathbb{Q}(x, y, z)$'dir, çünkü $xy/z$ bunun içindedir. Bir taban $\{x, y, z\}$'dir ve aşkınlık derecesi 3'tür.
2. Satırlar $(2x, -2y)$ ve $(1, -1)$'dir, determinant $2y - 2x \neq 0$. Rank 2'dir, yani ikisi bağımsızdır. Gerçekten $x + y = (x^2 - y^2)/(x - y)$, bu yüzden $\mathbb{Q}(x, y)$'yi üretirler.
3. $\mathbb{Q}(t)$'nin bir cebirsel kapanışı @exr:aclo-countable-closure gereğince sayılabilirdir, $\mathbb{C}$ ise değildir. Derece cinsinden: $\mathbb{Q}$ üzerinde aşkınlık derecesi 1'dir, $\mathbb{C}$'nin aşkınlık derecesi ise sayılamazdır.
:::

::: answer chk:aclo-luroth
1. $t^3$ ve $t + 1$ aralarında asaldır, bu yüzden derece $\max(3, 1) = 3$'tür. $(2t + 1)/(t - 3)$ için $ad - bc = -6 - 1 = -7 \neq 0$, yani derece 1'dir ve $\mathbb{Q}(u) = \mathbb{Q}(t)$.
2. $s = t^2$ olsun. O zaman $M = \mathbb{Q}(s^3, s^2 + s) \subseteq \mathbb{Q}(s)$. $[\mathbb{Q}(s) : M]$ derecesi $[\mathbb{Q}(s) : \mathbb{Q}(s^3)] = 3$ ve $[\mathbb{Q}(s) : \mathbb{Q}(s^2 + s)] = 2$ değerlerini böler, yani 1'dir. Demek ki $u = t^2$.
3. $x = (1 - 1/9)/(1 + 1/9) = 4/5$ ve $y = (2/3)/(10/9) = 3/5$. $t = q/p = 1/3$ ile formül $(8, 6, 10)$ üçlüsünü verir; bu, $(4, 3, 5)$ üçlüsünün iki katıdır.
:::

## Alıştırmalar

::: solution exr:aclo-real-algebraic
$x^2 + 1$ polinomunun $A \subseteq \mathbb{R}$ içinde kökü yoktur. $\alpha \in \overline{\mathbb{Q}}$ olsun. Eşleniği $\bar\alpha$ aynı rasyonel polinomun bir köküdür, bu yüzden $\bar\alpha \in \overline{\mathbb{Q}}$. $i \in \overline{\mathbb{Q}}$ olduğundan $a = (\alpha + \bar\alpha)/2$ ve $b = (\alpha - \bar\alpha)/2i$ gerçek sayıları $\overline{\mathbb{Q}}$ içindedir, yani $A$ içindedir. O zaman $\alpha = a + bi \in A(i)$. Tersine $A(i) \subseteq \overline{\mathbb{Q}}$. Demek ki $\overline{\mathbb{Q}} = A(i)$ ve $[\overline{\mathbb{Q}} : A] = 2$.
:::

::: solution exr:aclo-qpi
Hayır: $\pi$, @prop:aclo-hermite-lindemann gereğince aşkındır. Bu yüzden $\{\pi\}$ bir aşkınlık tabanıdır ve aşkınlık derecesi 1'dir. $t \mapsto \pi$ dönüşümü bir $\mathbb{Q}(t) \to \mathbb{Q}(\pi)$ izomorfizmasıdır, bu yüzden @lem:aclo-rational-degree gereğince $[\mathbb{Q}(\pi) : \mathbb{Q}(\pi^2)] = [\mathbb{Q}(t) : \mathbb{Q}(t^2)] = 2$. Evet: $\pi^2$ de aşkındır, yani iki cisim de $\mathbb{Q}(t)$'ye izomorftur.
:::

::: solution exr:aclo-basis-examples
1. Cisim $\mathbb{Q}(x, y, z)$ üzerinde cebirseldir, çünkü $\sqrt{xy}$ sayısı $X^2 - xy$ polinomunun köküdür ve $(x + y)/z$ elemanı $\mathbb{Q}(x, y, z)$ içindedir. Bir taban $\{x, y, z\}$'dir ve derece 3'tür.
2. Cisim $\mathbb{Q}(x)$ üzerinde cebirseldir, bu yüzden derece 1'dir ve taban $\{x\}$'tir. Cisim $\mathbb{Q}(x^{1/6})$'ya eşittir, çünkü $x^{1/6} = x^{1/2}/x^{1/3}$; dolayısıyla $\{x^{1/6}\}$ başka bir tabandır.
3. Cisim $x = ((x + y) + (x - y))/2$ ve $y$ elemanlarını içerir, yani $\mathbb{Q}(x, y)$'dir ve derecesi 2'dir. Hem $\{x, y\}$ hem de $\{x + y, x - y\}$ birer tabandır.
:::

::: solution exr:aclo-sin-one
$\sin 1$ cebirsel olsun. O zaman $\cos 1$, katsayıları cebirsel olan $X^2 - (1 - \sin^2 1)$ polinomunun köküdür, bu yüzden @prop:aclo-qbar-closed gereğince $\cos 1 \in \overline{\mathbb{Q}}$. O zaman $e^i = \cos 1 + i \sin 1$ cebirsel olur. Ama $i$ cebirsel ve sıfırdan farklıdır, bu yüzden @prop:aclo-hermite-lindemann gereğince $e^i$ aşkındır. Aynı ispat $\cos 1$ için de geçerlidir. $\ln 3$ cebirsel olsaydı sıfırdan farklı olurdu ve $e^{\ln 3} = 3$ aşkın olurdu.
:::

::: solution exr:aclo-fp-count
$\mathbb{F}_2$ üzerinde dereceleri 4'ten küçük olan elemanlar $\mathbb{F}_{16}$ cisminin bir has alt cismindedir; bu alt cisim $\mathbb{F}_4$ ya da $\mathbb{F}_2$'dir. Bu yüzden derecesi tam 4 olan $16 - 4 = 12$ eleman vardır. Derecesi 12'nin 12'den küçük bir böleni olan elemanlar $\mathbb{F}_{2^6}$ ya da $\mathbb{F}_{2^4}$ içindedir ve bunların kesişimi $\mathbb{F}_{2^2}$'dir. Bu yüzden derecesi tam 12 olan $4096 - (64 + 16 - 4) = 4020$ eleman vardır. 12. dereceden her monik indirgenemez polinomun kökleri bunlardan 12 tanesi olduğundan böyle $4020/12 = 335$ polinom vardır.
:::

::: solution exr:aclo-two-factorial
$b \geq 2$, $q_n = b^{n!}$ ve $p_n/q_n = \sum_{k=1}^{n} b^{-k!}$ olsun. Serinin kalanı pozitiftir ve en çok şu kadardır:
$$ \sum_{j \geq (n+1)!} b^{-j} = \frac{b}{b - 1}\,b^{-(n+1)!} \leq \frac{2}{q_n^{\,n+1}} . $$
İlk eşitsizlikte eşitlik olmaz, çünkü seri pek çok kuvveti atlar. $m$ verildiğinde $n \geq m$ alın. $q_n \geq 2$ olduğundan $2/q_n^{n+1} \leq 1/q_n^n \leq 1/q_n^m$. Böylece $q_n \geq 2$ iken $0 < |x - p_n/q_n| < 1/q_n^m$ olur. $b = 2$ için bu, ilk ifadedir.
:::

::: solution exr:aclo-symmetric-independent
$E = \mathbb{Q}(x + y, xy)$ olsun. $x$ ve $y$ elemanları $T^2 - (x + y)T + xy \in E[T]$ polinomunun kökleridir, bu yüzden $\mathbb{Q}(x, y)$, $E$ üzerinde cebirseldir. @thm:aclo-degree-invariant içindeki 1. madde gereğince $\{x + y, xy\}$ kümesi $E$'nin bir $B$ aşkınlık tabanını içerir ve o zaman $\mathbb{Q}(x, y)$, $\mathbb{Q}(B)$ üzerinde cebirseldir. Demek ki $B$, $\mathbb{Q}(x, y)$'nin bir aşkınlık tabanıdır ve $|B| = 2$. Bu yüzden $B = \{x + y, xy\}$ ve bu küme bağımsızdır. Üç değişken için $x_1, x_2, x_3$ elemanları $T^3 - e_1T^2 + e_2T - e_3$ polinomunun kökleridir ve aynı ispat $|B| = 3$ verir.
:::

::: solution exr:aclo-cone
$R = \mathbb{Q}[x, y]$ yazın. $R[z]/(z^2 - x^2 - y^2)$ bölüm halkası $1, z$ tabanlı serbest bir $R$-modüldür, bu yüzden $R$ bu halkaya birebir olarak gömülür ve $x$ ile $y$, $F$ içinde bağımsızdır. $F$ cismi $z^2 = x^2 + y^2$ olan $\mathbb{Q}(x, y)(z)$'dir ve $\mathbb{Q}(x, y)$ üzerinde cebirseldir. Demek ki $\operatorname{trdeg}_{\mathbb{Q}} F = 2$.

$F$ içinde $z \neq 0$. $u = x/z$ ve $v = y/z$ olsun; $u^2 + v^2 = 1$ ve $F = \mathbb{Q}(z, u, v)$. $v^2 = 1 - u^2$ olduğundan $F$, $\mathbb{Q}(z, u)$ üzerinde cebirseldir, bu yüzden $\{z, u\}$ bir aşkınlık tabanıdır ve $u$, $K = \mathbb{Q}(z)$ üzerinde aşkındır. Böylece $K(u, v)$, çemberin $K$ üzerindeki fonksiyon cismidir. @prop:aclo-circle gereğince $K(u, v) = K(t)$ olur ve
$$ t = \frac{v}{1 + u} = \frac{y/z}{1 + x/z} = \frac{y}{z + x} . $$
Dolayısıyla $F = \mathbb{Q}(z, t)$. Aşkınlık derecesi 2'dir ve iki üreteci vardır, bu yüzden $z$ ile $t$ bağımsızdır ve $F$ saf aşkındır.
:::

::: solution exr:aclo-t-squared
$u = t^2$ için, $f = t^2$, $g = 1$ ile @lem:aclo-rational-degree dereceyi 2, minimal polinomu $X^2 - t^2$ olarak verir. $u = t^3/(t + 1)$ için $t^3$ ve $t + 1$ aralarında asaldır, çünkü $-1$, $t^3$'ün kökü değildir. Derece $\max(3, 1) = 3$'tür ve minimal polinom $X^3 - u(X + 1) = X^3 - uX - u$'dur. $ad - bc \neq 0$ olan $u = (at + b)/(ct + d)$ için pay ve payda aralarında asaldır ve $u \notin \mathbb{Q}$, yani derece 1'dir ve $\mathbb{Q}(u) = \mathbb{Q}(t)$. $ad - bc = 0$ ise $u$ ya sabittir ya da tanımsızdır.
:::

::: solution exr:aclo-countable-closure
$K$ sayılabilir ve $E/K$ cebirsel olsun. $K[x]$ halkası sayılabilirdir, çünkü bir polinom $K$'nin elemanlarından oluşan sonlu bir listedir (@prop:card-finite-sequences). Her $\alpha \in E$, $K[x]$ içinde sıfırdan farklı bir polinomun köküdür ve böyle her polinomun $E$ içinde sonlu sayıda kökü vardır. Demek ki $E$ sonlu kümelerin sayılabilir bir birleşimidir ve @prop:card-countable-union gereğince sayılabilirdir. Bu, $\overline{\mathbb{F}}_p$ ve $\overline{\mathbb{Q}}$ için ve $\mathbb{Q}(t)$'nin bir cebirsel kapanışı için geçerlidir, çünkü $\mathbb{Q}(t)$ polinom ikililerinin bölümlerinden oluşan bir küme olarak sayılabilirdir. $\mathbb{C}$ cismi sayılamazdır, bu yüzden bunların hiçbirine izomorf değildir.
:::

::: solution exr:aclo-compute
1. `Digits(30)` çıktısı `110001000000000000000001000000`'dır. Kısmi toplamlar $p_1/q_1 = 1/10$, $p_2/q_2 = 11/100$, $p_3/q_3 = 110001/10^6$ ve $p_4/q_4 = 110001000000000000000001/10^{24}$'tür.
2. $d \cdot n! - (n+1)!$ üssü, $d = 2, 3, 4$ için: $n = 1$ iken $0, 1, 2$; $n = 2$ iken $-2, 0, 2$; $n = 3$ iken $-12, -6, 0$; $n = 4$ iken $-72, -48, -24$. Nicelik, $e$ üssü için $10^e$ ile $2 \cdot 10^e$ arasındadır. Bu yüzden nicelik tam da $n = 4$ ve $d = 2, 3, 4$ ikililerinde $10^{-20}$'nin altındadır.
3. `SqrtTwoMin(1000)` çıktısı $0.3431\dots = 6 - 4\sqrt 2$'dir ve $q = 2$'de elde edilir. Sınır $1/(2\sqrt 2 + 1) = 0.2612\dots$ olduğundan fazlasıyla sağlanır.
4. `Elementary(3, k)` ve `PowerSum(3, 2)` ile rank 3'tür, yani derece 3'tür. Tek bir $x^2 + y^2 + z^2$ polinomu rank 1 ve derece 1 verir.
:::

::: solution exr:aclo-lean
Lemma, $m = 10$ için bir Liouville sayısı verir; $2 \leq 10$ yan koşulu `norm_num` ile ispatlanır. Sonra `Liouville.transcendental`, bunu $\mathbb{Z}$ üzerinde aşkınlığa çevirir.

```lean
example : Transcendental ℤ (liouvilleNumber 10) := by
  exact (liouville_liouvilleNumber (by norm_num)).transcendental
```
:::

::: solution exr:aclo-countable-construction
Her $E_n$, $E_{n-1}$ üzerinde sonludur, bu yüzden $E$ birleşimi @thm:fext-algebraic-tower gereğince $K$ üzerinde cebirseldir. Bir zincirin birleşimi olarak bir cisimdir. $f \in E[x]$ polinomunun derecesi en az 1 olsun ve $\beta$, $E$'nin bir genişlemesinde $f$'nin bir kökü olsun (@cor:rquo-root-exists). O zaman $\beta$, $E$ üzerinde cebirseldir, dolayısıyla @thm:fext-algebraic-tower gereğince $K$ üzerinde de cebirseldir. $K$ üzerindeki minimal polinomu monik ve derecesi en az 1'dir, yani bir $N$ için $f_N$'dir. $f_N$ polinomu $E_N$ üzerinde $\prod_i (x - \gamma_i)$ olarak parçalanır ve $\beta$ bunun köklerinden biridir, bu yüzden bir $i$ için $\beta = \gamma_i$. Demek ki $\beta \in E_N \subseteq E$ ve $E$ cebirsel kapalıdır.
:::

::: solution exr:aclo-cbrt2
$|\alpha - p/q| \geq 1$ ise sınır sağlanır. Aksi hâlde $|p/q| < \alpha + 1$. $\alpha$ irrasyonel olduğundan $p^3 - 2q^3$ tam sayısı 0 değildir, bu yüzden
$$ \Big|\alpha - \frac pq\Big| = \frac{|p^3 - 2q^3|}{q^3\,|p^2/q^2 + \alpha p/q + \alpha^2|} \geq \frac{1}{q^3\big((\alpha + 1)^2 + \alpha(\alpha + 1) + \alpha^2\big)} . $$
Payda $(3\alpha^2 + 3\alpha + 1)q^3 \approx 9.54\,q^3$ olur ve bu $0.105/q^3$ verir. @thm:aclo-liouville ispatı $f = x^3 - 2$ ve $M = 3(\alpha + 1)^2 \approx 15.32$ kullanır, bu yüzden yalnızca $c \approx 0.065$ verir. $q \leq 2000$ için $q^3|\alpha - p/q|$ niceliğinin gerçek en küçük değeri $0.2599$'dur ve $p = q = 1$'de elde edilir.
:::

::: solution exr:aclo-tower-additive
Kümeler ayrıktır, çünkü $B$'nin her elemanı $L$ içindedir ve $L$ üzerinde cebirseldir, $C$ ise $L$ üzerinde bağımsızdır.

Bağımsızlık. $f$, $K$ üzerinde bir polinom olsun ve birbirinden farklı $b_i \in B$ ile $c_j \in C$ için $f(b_1, \dots, b_r, c_1, \dots, c_s) = 0$ olsun. $f = \sum_\gamma g_\gamma(X)\,Y^\gamma$ yazın; toplam $c$ değişkenlerindeki $Y^\gamma$ tek terimlileri üzerindendir. $C$, $L$ üzerinde bağımsız olduğundan ve $g_\gamma(b) \in L$ olduğundan bütün $g_\gamma(b) = 0$. $B$, $K$ üzerinde bağımsız olduğundan bütün $g_\gamma = 0$. Demek ki $f = 0$.

Cebirsellik. $M$'nin $K(B \cup C)$ üzerinde cebirsel olan elemanları bir cisim oluşturur. Bu cisim $C$'yi içerir ve $L$'yi de içerir, çünkü $L$, $K(B)$ üzerinde cebirseldir. Demek ki $L(C)$'yi içerir. $M$, $L(C)$ üzerinde cebirseldir, bu yüzden @thm:fext-algebraic-tower gereğince $K(B \cup C)$ üzerinde cebirseldir. Böylece $B \cup C$ bir aşkınlık tabanıdır ve birleşim ayrık olduğundan $|B \cup C| = |B| + |C|$.
:::

::: solution exr:aclo-c-subfield
$B$, $\mathbb{C}/\mathbb{Q}$'nun bir aşkınlık tabanı olsun. $\mathbb{C}$ sayılamaz olduğundan $B$ sonsuzdur. $b \in B$ alın ve $B' = B \setminus \{b\}$ olsun; $|B'| = |B|$. $L'$, $\mathbb{Q}(B')$ üzerinde cebirsel olan karmaşık sayıların kümesi olsun. @prop:aclo-qbar-closed gereğince cebirsel kapalıdır ve $B'$, $L'/\mathbb{Q}$'nun bir aşkınlık tabanıdır. Bu yüzden $\operatorname{trdeg}_{\mathbb{Q}} L' = |B'| = |B|$ ve @prop:aclo-closed-isomorphic gereğince $L' \cong \mathbb{C}$. Ama $b \notin L'$, çünkü $b$, $\mathbb{Q}(B')$ üzerinde aşkındır. Demek ki $L'$ bir has alt cisimdir.
:::

::: solution exr:aclo-galois-qbar
$F_n = \mathbb{Q}(\sqrt{p_1}, \dots, \sqrt{p_n})$ olsun. Varsayıma göre $x^2 - p_{n+1}$, $\sqrt{p_{n+1}}$'nin $F_n$ üzerindeki minimal polinomudur. $\sigma_n \colon F_n \to F_n$ dönüşümlerini tümevarımla kurun. $\sigma_0$, $\mathbb{Q}$'nun birim dönüşümü olsun. $p_{n+1}$'i sabit bırakan $\sigma_n$ verildiğinde @thm:splf-extension onu $\sqrt{p_{n+1}} \mapsto \varepsilon_{n+1}\sqrt{p_{n+1}}$ olacak şekilde $F_{n+1}$'e genişletir. Her $\sigma_n$, $F_n$'nin bir otomorfizmasıdır ve $\sigma_{n+1}$, $\sigma_n$'yi genişletir. Bunların birleşimi $F$'nin bir $\sigma$ otomorfizmasıdır. Farklı işaret dizileri farklı $\sigma$ verir ve sayılamaz sayıda dizi vardır.

$L = C = \overline{\mathbb{Q}}$ ve $K = F$ ile @thm:aclo-uniqueness gereğince her $\sigma$, bir $\tau \colon \overline{\mathbb{Q}} \to \overline{\mathbb{Q}}$ homomorfizmasına genişler. 2. madde uygulanır, çünkü $\overline{\mathbb{Q}}$, $\sigma(F) = F$ üzerinde cebirseldir, bu yüzden $\tau$ bir otomorfizmadır. Farklı $\sigma$'lar farklı $\tau$'lar verir.
:::

::: solution exr:aclo-luroth-subfield
$w = t + 1/t$ ile $a = t^2 + t^{-2} = w^2 - 2$ ve $b = t^3 + t^{-3} = w^3 - 3w = w(a - 1)$ olur. Demek ki $M \subseteq \mathbb{Q}(w)$ ve $a \neq 1$ olduğundan $w = b/(a - 1) \in M$. Böylece $u = t + 1/t = (t^2 + 1)/t$ ile $M = \mathbb{Q}(w)$ olur ve @lem:aclo-rational-degree gereğince $[\mathbb{Q}(t) : M] = 2$. Genel olarak @thm:aclo-luroth, $u \notin \mathbb{Q}$ olan bir $u$ için $M = \mathbb{Q}(u)$ verir. O zaman @lem:aclo-rational-degree gereğince $u$ aşkındır ve @prop:fext-transcendental gereğince $\mathbb{Q}(u) \cong \mathbb{Q}(t)$.
:::

::: solution exr:aclo-liouville-1844
$x = \sum_k a_k 10^{-k!}$ olsun ve $p_n/q_n$, $n$'ye kadar olan kısmi toplam olsun; $q_n = 10^{n!}$. Kalan pozitiftir ve en çok $2\sum_{k > n} 10^{-k!} < 4 \cdot 10^{-(n+1)!} = 4/q_n^{n+1}$ kadardır. $q_n \geq 10$ olduğundan bu, $1/q_n^n$'den küçüktür ve @ex:aclo-liouville-constant içindeki ispat uygulanır. $x$'in ondalık açılımında $k!$ basamağında $a_k$ vardır, başka yerde 0 vardır ve hiç 9 yoktur; bu yüzden farklı diziler farklı sayılar verir. $\{1, 2\}$ içindeki diziler sayılamaz bir küme oluşturur, bu yüzden sayılamaz sayıda Liouville sayısı vardır.

Yoğunluk için $x$ bir Liouville sayısı ve $r = a/b$ bir rasyonel sayı olsun, $b \geq 1$. $m$ verildiğinde $0 < |x - p/q| < 1/q^n$ olan bir $p/q$ alın; burada $n$, $2^{n - m} \geq b^m$ olacak kadar büyüktür. O zaman $x + r - (pb + aq)/(qb) = x - p/q$ olur ve $q^{n-m} \geq 2^{n-m} \geq b^m$ olduğundan $1/q^n \leq 1/(qb)^m$. Demek ki $x + r$ bir Liouville sayısıdır. $x + r$, $r \in \mathbb{Q}$ sayıları $\mathbb{R}$ içinde yoğundur.
:::

::: solution exr:aclo-cantor-1874
$N$ yüksekliğindeki bir polinomda $n \leq N$ ve $|a_i| \leq N$ olur, bu yüzden bunlardan sonlu sayıda vardır. Yüksekliği en çok $N$ olan polinomların kökleri sonlu bir küme oluşturur ve bu kümeleri $N = 1, 2, \dots$ için art arda listelemek bütün gerçek cebirsel sayıların listesini verir.

Yükseklik 1: $x$, kökü 0. Yükseklik 2: $x - 1$ ve $x + 1$, kökleri $\pm 1$; $x^2$ polinomu indirgenebilirdir. Yükseklik 3: $x \pm 2$ ve $2x \pm 1$, kökleri $\pm 2$ ve $\pm 1/2$; bir de gerçek kökü olmayan $x^2 + 1$. $x^2 - 1$, $x^2 \pm x$ ve $x^3$ polinomları indirgenebilirdir ve $2x^2$ ilkel değildir. Yükseklik 4'te 12 gerçek sayı vardır: $x \pm 3$ ve $3x \pm 1$ polinomlarından $\pm 3$ ve $\pm 1/3$, $x^2 - 2$ polinomundan $\pm\sqrt 2$, $2x^2 - 1$ polinomundan $\pm \sqrt 2/2$ ve $x^2 \pm x - 1$ polinomlarından $(\pm 1 \pm \sqrt 5)/2$.
:::
