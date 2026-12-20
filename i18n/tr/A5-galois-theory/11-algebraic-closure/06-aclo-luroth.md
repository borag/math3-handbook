---
title: Saf aşkın genişlemeler ve Lüroth teoremi
source: content/A5-galois-theory/11-algebraic-closure/06-aclo-luroth.md
source_hash: "6830a207"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Aşkınlık derecesi $n$ olan en basit genişlemeler, rasyonel fonksiyonlar cisimleri $K(t_1, \dots, t_n)$'dir. Bu kısımda $K(t)$'nin hangi alt cisimlerinin yine $K(t)$ gibi göründüğünü soruyoruz. Lüroth teoremi, $K$'nin kendisi dışında hepsinin böyle olduğunu söyler. Çember klasik örneği verir.

## Saf aşkın genişlemeler

::: definition def:aclo-pure (Saf aşkın genişleme)
$K$ üzerinde cebirsel bağımsız bir $B$ kümesi için $L = K(B)$ ise $L/K$ genişlemesine **saf aşkın genişleme** (purely transcendental extension) denir.
:::

O zaman $B$ bir aşkınlık tabanıdır ve $L$, $x_b$, $b \in B$ değişkenlerindeki rasyonel fonksiyonlar cismine izomorftur. @thm:aclo-degree-invariant gereğince her $L/K$ genişlemesi, saf aşkın bir genişlemenin cebirsel genişlemesidir: @fig:aclo-tower içindeki gibi $K \subseteq K(B) \subseteq L$. $K(B)$ cismi $B$'nin seçimine bağlıdır. $\mathbb{Q}(x)$ içinde hem $\mathbb{Q}(x)$ hem $\mathbb{Q}(x^2)$, $\mathbb{Q}$ üzerinde saf aşkındır ve $\mathbb{Q}(x)$, ikincisi üzerinde 2. dereceden cebirseldir.

$K(t)$'nin, tek bir rasyonel fonksiyonun ürettiği alt cisim üzerindeki derecesini hesaplamak kolaydır.

::: lemma lem:aclo-rational-degree (Bir rasyonel fonksiyonun derecesi)
$t$, $K$ üzerinde aşkın olsun ve $u = f(t)/g(t)$ olsun; burada $f, g \in K[t]$ aralarında asal olsun ve $u \notin K$ olsun. O zaman $u$, $K$ üzerinde aşkındır ve
$$ [K(t) : K(u)] = \max(\deg f, \deg g) . $$
$t$'nin $K(u)$ üzerindeki minimal polinomu, $f(X) - u\,g(X)$ polinomunun baş katsayısına bölünmüş hâlidir.
:::

::: proof
$m = \max(\deg f, \deg g)$ ve $F(X) = f(X) - u\,g(X)$ olsun. O zaman $F(t) = 0$. $F$ içinde $X^m$'nin katsayısı $a - ub$'dir; burada $a$ ve $b$, $f$ ve $g$ içinde $X^m$'nin katsayılarıdır ve ikisi birden 0 değildir. $u \notin K$ olduğundan bu katsayı 0 değildir. Yani $F$'nin derecesi $m \geq 1$'dir ve $t$, $K(u)$ üzerinde cebirseldir. $u$, $K$ üzerinde cebirsel olsaydı @thm:fext-algebraic-tower gereğince $t$ de cebirsel olurdu. Demek ki $u$ aşkındır ve $K[u]$ bir polinom halkasıdır.

Geriye $F$'nin $K(u)$ üzerinde indirgenemez olduğunu göstermek kalır. $F$'yi $K[u][X] = K[X][u]$ içinde bir eleman olarak görün. $K[X]$ üzerinde $u$'ya göre bir polinom olarak $F = f(X) - g(X)\,u$'dur; derecesi 1'dir ve katsayıları $f$ ile $g$ aralarında asaldır. $K[X][u]$ içindeki bir çarpanlara ayırmada çarpanlardan birinin $u$'ya göre derecesi 0'dır; bu, hem $f$'yi hem $g$'yi bölen bir $h(X)$ polinomudur. Yani $h$ sabittir ve $F$, $K[u][X]$ içinde indirgenemezdir. $F$, $K[u]$ üzerinde ilkeldir, çünkü katsayılarının ortak bir çarpanı $X$'e göre derecesi 0 olan bir çarpan olurdu. @prop:pring-irreducible-over-fraction-field gereğince $F$, $K(u)[X]$ içinde indirgenemezdir.
:::

Böylece $[\mathbb{Q}(t) : \mathbb{Q}(t^2)] = 2$ olur ve minimal polinom $X^2 - t^2$'dir. Ayrıca $t + 1/t = (t^2 + 1)/t$ olduğundan $[\mathbb{Q}(t) : \mathbb{Q}(t + 1/t)] = 2$'dir ve minimal polinom $X^2 - (t + 1/t)X + 1$'dir. Özel olarak, ancak ve ancak $ad - bc \neq 0$ olmak üzere $u = (at + b)/(ct + d)$ ise $K(u) = K(t)$ olur.

## Lüroth teoremi

Sıradaki sonuç, Lüroth'un 1876'da ispatladığı **Lüroth teoremi**dir (Lüroth's theorem) [@luroth1876]. $K$ ile $K(t)$ arasındaki her cismi betimler.

::: theorem thm:aclo-luroth (Lüroth teoremi)
$t$, $K$ üzerinde aşkın olsun ve $M$, $K \subsetneq M \subseteq K(t)$ olan bir cisim olsun. O zaman bir $u \in M$ için $M = K(u)$ olur. Yani $M$, $K$ üzerinde aşkınlık derecesi 1 olan saf aşkın bir genişlemedir.
:::

İspat, $u$'yu $t$'nin $M$ üzerindeki minimal polinomunun katsayıları arasında bulur. Beş adımda ilerler.

::: proof
**Adım 1: $K(t)/M$ sonludur.** $v \in M \setminus K$ alın. @lem:aclo-rational-degree gereğince $[K(t) : K(v)]$ sonludur ve $K(v) \subseteq M$. Yani $n = [K(t) : M]$ sonludur. $t$'nin $M$ üzerindeki minimal polinomu
$$ P(X) = X^n + a_{n-1}X^{n-1} + \dots + a_0 \in M[X] $$
olsun.

**Adım 2: $u$'yu seçin.** Bazı $a_j$ katsayıları $K$ içinde değildir, yoksa $t$, $K$ üzerinde cebirsel olurdu. $u = a_j$ olsun ve $u = f(t)/g(t)$ yazın; burada $f, g \in K[t]$ aralarında asaldır. $m = \max(\deg f, \deg g)$ olsun. O zaman $K(u) \subseteq M$ olur, bu yüzden @lem:aclo-rational-degree ve kule yasası gereğince $m = [K(t) : K(u)] \geq [K(t) : M] = n$.

**Adım 3: paydaları temizleyin.** $P$'yi bir $c(t) \in K[t]$ polinomuyla öyle çarpın ki $Q(t, X) = c(t)P(X)$, $K[t][X]$ içinde olsun ve orada ilkel olsun. $Q$ içinde $X^n$'nin katsayısı $c(t)$'dir, $X^j$'nin katsayısı ise $c(t)f(t)/g(t)$'dir; ikisi de $t$'nin polinomlarıdır. $f$ ve $g$ aralarında asal olduğundan $g$, $c$'yi böler. Böylece $Q$'nun $t$'ye göre derecesi en az $\deg c \geq \deg g$ ve en az $\deg c - \deg g + \deg f \geq \deg f$'dir. Yani $\deg_t Q \geq m$.

**Adım 4: iki değişkenli bir polinom.** Şu polinomu alın:
$$ G(t, X) = f(X)g(t) - f(t)g(X) = g(t)\big(f(X) - u\,g(X)\big) . $$
$f(X) - u\,g(X) \in M[X]$ polinomunun kökü $t$'dir, bu yüzden $P$ onu $M[X]$ içinde böler. Dolayısıyla $Q$, $G = g(t)\bigl(f(X) - u\,g(X)\bigr)$ polinomunu $K(t)[X]$ içinde böler. $K[t]$ halkası üzerinde @lem:pring-divides-primitive gereğince $G = QR$ olur ve $R \in K[t][X]$'tir. $G$'nin $t$'ye göre derecesi en çok $m$'dir ve $\deg_t Q \geq m$ olduğundan $R$, $t$ içermez: $R \in K[X]$.

**Adım 5: $X$'e göre dereceleri karşılaştırın.** $R$'nin bir $\overline{K}$ cebirsel kapanışında bir $\alpha$ kökü olduğunu varsayalım. O zaman $G(t, \alpha) = f(\alpha)g(t) - f(t)g(\alpha) = 0$. $g(\alpha) \neq 0$ ise $u = f(t)/g(t) = f(\alpha)/g(\alpha)$ bir sabit olur; bu $u \notin K$ ile çelişir. $g(\alpha) = 0$ ise $f(\alpha) = 0$ olur; bu da $\gcd(f, g) = 1$ ile çelişir. Demek ki $R$ sıfırdan farklı bir sabittir ve $G$ ile $Q$'nun $X$'e göre dereceleri aynıdır. $G$'nin $X$'e göre derecesi, @lem:aclo-rational-degree ispatındaki hesaba göre $m$'dir ve $Q$'nun $X$'e göre derecesi $n$'dir. Yani $m = n$ ve $[K(t) : K(u)] = [K(t) : M]$. $K(u) \subseteq M$ olduğundan kule yasası $M = K(u)$ verir.
:::

::: example ex:aclo-luroth (Q(t) cisminin alt cisimlerinin üreteçleri)
1. $M = \mathbb{Q}(t^2, t^3)$, $t = t^3/t^2$ elemanını içerir, yani $M = \mathbb{Q}(t)$.
2. $M = \mathbb{Q}(t^4, t^6)$, $t^2 = t^6/t^4$ elemanını içerir ve $t^4$ ile $t^6$, $t^2$'nin kuvvetleridir. Yani $M = \mathbb{Q}(t^2)$ ve $\mathbb{Q}(t)$ içindeki indeksi 2'dir.
3. $t^2 + 1/t^2 = (t + 1/t)^2 - 2$ olduğundan $M = \mathbb{Q}(t + 1/t, t^2 + 1/t^2)$, $\mathbb{Q}(t + 1/t)$'ye eşittir. İspat üreteci bir katsayı olarak bulur: $t$'nin $M$ üzerindeki minimal polinomu $X^2 - (t + 1/t)X + 1$'dir.
4. $h(t) = h(-t)$ olan rasyonel fonksiyonların $M$ cismi için $[\mathbb{Q}(t) : M] = 2$'dir, çünkü $t \mapsto -t$, sabit cismi $M$ olan ve mertebesi 2 olan bir otomorfizmadır (@thm:ftgt-artin). $t$'nin $M$ üzerindeki minimal polinomu $X^2 - t^2$'dir, yani $M = \mathbb{Q}(t^2)$.
:::

$\mathbb{C}$ üzerinde teorem iki değişkene genişler. Aşkınlık derecesi 2 olan ve $\mathbb{C}(s, t)$'nin üzerinde sonlu olduğu, $\mathbb{C}$ ile $\mathbb{C}(s, t)$ arasındaki her cisim yine saf aşkındır. Bu, Castelnuovo teoremidir ve çok daha zordur. Karakteristiği $p$ olan cisimler üzerinde geçersiz olabilir. Üç değişkende $\mathbb{C}$ üzerinde bile geçersizdir: $\mathbb{C}$ ile $\mathbb{C}(s, t, r)$ arasında, aşkınlık derecesi 3 olan ve saf aşkın olmayan cisimler vardır.

## Çemberin parametrelenmesi

$h(x, y) = 0$ polinom denklemiyle verilen bir eğrinin fonksiyon cismi vardır: $h$ indirgenemez ise $K[x, y]/(h)$'nin kesirler cismi. $x^2 + y^2 = 1$ çemberi için bu cisim, $x$ aşkın ve $y^2 = 1 - x^2$ olan $K(x, y)$'dir; aşkınlık derecesi 1'dir. Lüroth teoremi bunun saf aşkın olup olmadığını sorar. Çember için öyledir ve üreteç geometriden gelir.

::: proposition prop:aclo-circle (Çember rasyoneldir)
$K$ karakteristiği 2 olmayan bir cisim olsun ve $K(x, y)$, $x^2 + y^2 = 1$ çemberinin fonksiyon cismi olsun. $t = y/(1 + x)$ olsun. O zaman $K(x, y) = K(t)$ olur, $t$, $K$ üzerinde aşkındır ve şu eşitlikler sağlanır:
$$ x = \frac{1 - t^2}{1 + t^2} , \qquad y = \frac{2t}{1 + t^2} . $$
:::

::: proof
$t$ elemanı $K(x, y)$ içindedir; $x$ aşkın olduğundan $1 + x \neq 0$ olduğuna dikkat edin. $y = t(1 + x)$ ve $y^2 = 1 - x^2 = (1 - x)(1 + x)$ eşitliklerinden $t^2(1 + x)^2 = (1 - x)(1 + x)$ elde ederiz. $1 + x$'e bölünce $t^2(1 + x) = 1 - x$ olur. Yani $x(1 + t^2) = 1 - t^2$. $1 + t^2$ sıfır olsaydı sol taraf 0 olurdu, sağ taraf ise $1 - t^2 = 2 \neq 0$ olurdu. Demek ki $1 + t^2 \neq 0$ ve $x = (1 - t^2)/(1 + t^2)$, sonra $y = t(1 + x) = 2t/(1 + t^2)$. Yani $x, y \in K(t)$ ve $K(x, y) = K(t)$. Cismin aşkınlık derecesi 1'dir, bu yüzden $t$ aşkındır.
:::

@fig:aclo-circle içindeki resim, bu doğrulardan üçünü ve verdikleri rasyonel noktaları gösterir.

::: figure fig:aclo-circle {fig=a5-aclo-circle width=0.8}
$(-1, 0)$ noktasından geçen ve eğimi $t$ olan doğru, $x^2 + y^2 = 1$ çemberiyle bir noktada daha kesişir: $((1 - t^2)/(1 + t^2), 2t/(1 + t^2))$. $t = 1/2$, $2/3$ ve $3/4$ olan doğrular $(3/5, 4/5)$, $(5/13, 12/13)$ ve $(7/25, 24/25)$ rasyonel noktalarını verir.
:::

Geometrik olarak $t$, @fig:aclo-circle içindeki gibi, $(-1, 0)$ ile $(x, y)$ noktalarından geçen doğrunun eğimidir. Rasyonel bir eğim rasyonel bir nokta verir ve $(-1, 0)$ noktasından farklı rasyonel bir nokta rasyonel bir eğim verir. Paydaları temizleyince $t = q/p$, $(p^2 - q^2, 2pq, p^2 + q^2)$ Pisagor üçlüsünü verir. $t = 2/3$ için bu üçlü $(5, 12, 13)$'tür.

$x^2 + y^2 = z^2$ konisi de aynı şekilde rasyoneldir ve aşkınlık derecesi 2'dir (@exr:aclo-cone). $y^2 = x^3 - x$ eğrisi öyle değildir: fonksiyon cisminin aşkınlık derecesi 1'dir ama saf aşkın değildir. Bu tür eğriler, T4'teki eliptik eğrilerdir.

::: check chk:aclo-luroth
1. $u = t^3/(t + 1)$ ve $u = (2t + 1)/(t - 3)$ için $[\mathbb{Q}(t) : \mathbb{Q}(u)]$ değerini hesaplayın.
2. $\mathbb{Q}(t^6, t^4 + t^2) = \mathbb{Q}(u)$ olacak şekilde bir $u$ bulun.
3. $t = 1/3$ için çemberin noktasını ve verdiği Pisagor üçlüsünü bulun.
:::
