---
title: Diferansiyel denklem ve komşular
source: content/N23-special-functions-asymptotics-approximation/07-hypergeometric-functions/04-hygf-ode.md
source_hash: "c3ddb890"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Denklem

Komşu katsayıların oranı $n$'nin rasyonel bir fonksiyonudur. Fonksiyon için bu, polinom katsayılı doğrusal bir diferansiyel denklem demektir. $\theta = z \frac{d}{dz}$ operatörü bunu görünür kılar, çünkü $\theta z^n = n z^n$'dir.

::: proposition prop:hygf-ode (Hipergeometrik denklem) {lean="none: Mathlib has no differential equation for the hypergeometric function"}
Şu denklemi ele alalım:
$$ z (1 - z) \, w'' + \big( c - (a + b + 1) z \big) \, w' - ab \, w = 0 . $$ {#eq:hygf-ode}

1. $c \notin \{0, -1, -2, \dots\}$ ise $F(a, b; c; z)$, $\mathbb{C} \setminus [1, \infty)$ üzerinde bir çözümdür. $0$ yakınında holomorf olan her çözüm onun bir sabit katıdır.
2. $c \notin \{2, 3, 4, \dots\}$ ise $z^{1-c} F(a - c + 1, b - c + 1; 2 - c; z)$, $D = \mathbb{C} \setminus \big( (-\infty, 0] \cup [1, \infty) \big)$ üzerinde bir çözümdür.
3. Bağlantılı bir $G \subseteq \mathbb{C} \setminus \{0, 1\}$ açık kümesi üzerinde holomorf çözümler, boyutu en çok 2 olan bir vektör uzayı oluşturur. $c \notin \mathbb{Z}$ ise $D$ üzerinde 1 ve 2'deki çözümler bir taban oluşturur.
:::

::: proof
*Denklemin ikinci bir biçimi.* $\theta^2 w = z^2 w'' + z w'$ olduğundan bir hesap, @eq:hygf-ode denkleminin sol tarafının $z$ katının $\theta (\theta + c - 1) w - z (\theta + a)(\theta + b) w$ olduğunu gösterir. Demek ki $z \ne 0$ için denklem şudur:
$$ \theta (\theta + c - 1) \, w = z \, (\theta + a)(\theta + b) \, w . $$ {#eq:hygf-ode-theta}

*Madde 1.* 0 yakınında $w = \sum_n u_n z^n$ olsun. @eq:hygf-ode-theta içinde $z^{n+1}$'in katsayılarını karşılaştırırız. $z^0$'ın katsayısı iki tarafta da 0'dır ve $n \ge 0$ için
$$ (n + 1)(n + c) \, u_{n+1} = (n + a)(n + b) \, u_n . $$ {#eq:hygf-coefficient-recurrence}
$F$'nin katsayıları bunu sağlar. $c \notin \{0, -1, -2, \dots\}$ ise $u_0$ bütün $u_n$'leri belirler, dolayısıyla $w = u_0 F$'dir. Denklem 0 yakınında $F$ için geçerlidir ve özdeşlik teoremi gereğince $\mathbb{C} \setminus [1, \infty)$ üzerinde de geçerlidir.

*Madde 2.* Bir $s$ sayısı ve $D$ üzerinde holomorf bir $v$ için $\theta (z^s v) = z^s (\theta + s) v$'dir. @eq:hygf-ode-theta içine $w = z^{1-c} v$ koyar ve $z^{1-c}$'yi sadeleştiririz:
$$ (\theta + 1 - c) \, \theta \, v = z \, (\theta + a - c + 1)(\theta + b - c + 1) \, v . $$
Bu, $a$, $b$ ve $c$'nin yerinde $a - c + 1$, $b - c + 1$ ve $2 - c$ ile yine @eq:hygf-ode-theta denklemidir. Demek ki $2 - c \notin \{0, -1, -2, \dots\}$ ise 1. madde $v = F(a - c + 1, b - c + 1; 2 - c; z)$ çözümünü verir.

*Madde 3.* $z_0 \in G$ olsun. $z_0$ yakınında denklem, holomorf $p$ ve $q$ ile $w'' = p w' + q w$ biçimindedir. Art arda türev almak, $w$'nin $z_0$'daki bütün türevlerini $w(z_0)$ ve $w'(z_0)$ ile ifade eder. İki sayı da 0 ise $w$'nin Taylor serisi 0'dır ve $G$ üzerinde $w = 0$'dır. Demek ki $w \mapsto (w(z_0), w'(z_0))$ doğrusal dönüşümü birebirdir ve boyut en çok 2'dir.

$c \notin \mathbb{Z}$ olsun ve $D$ üzerinde $z^{1-c} F(a - c + 1, b - c + 1; 2 - c; z) = \lambda F(a, b; c; z)$ olduğunu varsayalım. İki hipergeometrik fonksiyon da 0'da 1'dir. Demek ki 0 yakınında $z^{1-c}$ fonksiyonu, 0'da holomorf olan bir fonksiyona eşittir. Ama $z^{1-c}$'nin $(-\infty, 0)$'ın bir noktasındaki yukarıdan ve aşağıdan limitleri $e^{2 \pi i (1 - c)} \ne 1$ çarpanı kadar farklıdır. Bu bir çelişkidir. Demek ki iki çözüm doğrusal bağımsızdır ve bir taban oluşturur.
:::

$c = 1$ ise iki çözüm eşittir. O zaman ikinci çözüm, @sec:frob-method kısmındaki yöntemle görüldüğü gibi $\ln z$ içerir. $c$ başka bir tam sayıysa iki fonksiyondan biri tanımlı değildir ve genel olarak yine bir logaritma ortaya çıkar.

0, 1 ve $\infty$ noktaları denklemin tekil noktalarıdır. $z \to 1 - z$ ve $z \to \frac1z$ değişken değiştirmeleri onların yerlerini değiştirir. Tablo, çözümlerin orada nasıl davrandığını gösteriyor. 1 ve $\infty$ satırları sonraki kısımdan gelir.

| Nokta | Üsler | Çözümler |
| --- | --- | --- |
| $0$ | $0$ ve $1 - c$ | $1$ ve $z^{1-c}$ gibi |
| $1$ | $0$ ve $c - a - b$ | $1$ ve $(1 - z)^{c-a-b}$ gibi |
| $\infty$ | $a$ ve $b$ | $z^{-a}$ ve $z^{-b}$ gibi |

::: example ex:hygf-second-solution (Arksinüsün denklemi)
$a = b = \frac12$ ve $c = \frac32$ olsun. Bir çözüm $F(\frac12, \frac12; \frac32; z) = \frac{\arcsin \sqrt z}{\sqrt z}$'dir. İkincisi $z^{-1/2} F(0, 0; \frac12; z) = \frac{1}{\sqrt z}$'dir. Demek ki $0 < z < 1$ için genel çözüm $\frac{1}{\sqrt z} (C_1 + C_2 \arcsin \sqrt z)$'dir.
:::

## Bitişik fonksiyonlar bağıntıları

Gauss, bir parametreleri 1 kadar farklı, ötekileri eşit olan iki $F$ fonksiyonuna bitişik dedi. Yalnızca değişen parametreyi yazarız: $F$, $F(a, b; c; z)$'dir ve $F(a + 1)$, $F(a + 1, b; c; z)$'dir. $F$ ile altı komşusundan ikisi arasındaki, katsayıları $a$, $b$, $c$ ve $z$'nin rasyonel fonksiyonları olan doğrusal bir bağıntıya **bitişik fonksiyonlar bağıntısı** (contiguous relation) denir. İki komşunun her seçimi bir bağıntı verir, dolayısıyla bunlardan 15 tane vardır. Üçünü ispatlıyoruz.

::: proposition prop:hygf-contiguous (Üç bitişik fonksiyonlar bağıntısı) {lean="none: Mathlib has no contiguous relations"}
$c \notin \{0, -1, -2, \dots\}$ ve $z \in \mathbb{C} \setminus [1, \infty)$ olsun. O zaman
$$ (c - a) \, F(a - 1) + \big( 2a - c + (b - a) z \big) \, F + a (z - 1) \, F(a + 1) = 0 , $$ {#eq:hygf-contiguous-a}
$$ (b - a) \, F + a \, F(a + 1) - b \, F(b + 1) = 0 . $$ {#eq:hygf-contiguous-ab}
Ayrıca $c \ne 1$ ise
$$ c (c - 1)(z - 1) \, F(c - 1) + c \big( c - 1 - (2c - a - b - 1) z \big) \, F + (c - a)(c - b) \, z \, F(c + 1) = 0 . $$ {#eq:hygf-contiguous-c}
:::

::: proof
Plan, her komşuyu $F$ ve $\theta F$ ile yazmaktır. O zaman iki komşu, $\theta F$ içermeyen bir bağıntı verir. Özdeşlik teoremi gereğince $|z| < 1$ almak yeter. Şunu öne sürüyoruz:
$$ \begin{aligned} a \, F(a + 1) &= \theta F + a F , \qquad (c - 1) \, F(c - 1) = \theta F + (c - 1) F , \\ (c - a) \, F(a - 1) &= (1 - z) \, \theta F + (c - a - bz) \, F , \\ \tfrac{(c - a)(c - b)}{c} \, z \, F(c + 1) &= (1 - z) \, \theta F + (c - a - b) \, z F . \end{aligned} $$ {#eq:hygf-neighbors}
$u_n$, $F$'nin katsayıları olsun. Birinci formül $a \, (a + 1)_n = (a + n) (a)_n$'dir ve $b$ için de aynı formül vardır. İkinci formül $(c - 1)(c)_n = (c - 1)_n (c - 1 + n)$'dir.

Üçüncü formül için $n \ge 1$ ve $p_n = \frac{(a)_{n-1} (b)_n}{(c)_n \, n!}$ olsun. O zaman $u_n = (n + a - 1) p_n$ ve $(n - 1 + b) u_{n-1} = n (n + c - 1) p_n$'dir ve $F(a - 1)$'de $z^n$'nin katsayısı $(a - 1) p_n$'dir. Demek ki sağ tarafta $z^n$'nin katsayısı şudur:
$$ (n + c - a) \, u_n - (n - 1 + b) \, u_{n-1} = p_n \big( (n + c - a)(n + a - 1) - n (n + c - 1) \big) = (c - a)(a - 1) \, p_n . $$
$z^0$ için iki tarafın da katsayısı $c - a$'dır.

Dördüncü formül için, @thm:hygf-gauss ispatındaki $n u_n - (n + 1) u_{n+1}$ hesabını kullanırız. Sağ tarafta $z^{n+1}$'in katsayısı şudur:
$$ (n + 1) u_{n+1} - n u_n + (c - a - b) u_n = u_n \, \frac{(c - a)(c - b)}{c + n} , $$
ve $\frac{c \, u_n}{c + n}$, $F(c + 1)$'de $z^n$'nin katsayısıdır.

*Bağıntılar.* Birinci formülün $(1 - z)$ katını üçüncüden çıkarır ve @eq:hygf-contiguous-a bağıntısını elde ederiz. Birinci formül ile $b$ için aynı formülün farkı @eq:hygf-contiguous-ab bağıntısıdır. İkinci formülün $(1 - z)$ katını dördüncüden çıkarır ve $c$ ile çarparız. Bu, @eq:hygf-contiguous-c bağıntısıdır.
:::

@eq:hygf-contiguous-c bağıntısı $z = 1$'de, Gauss teoreminin ispatındaki @eq:hygf-gauss-step adımıdır. @eq:hygf-neighbors içinde, parametreleri tam sayılar kadar farklı olan herhangi üç fonksiyonun neden doğrusal bir bağıntısı olduğunu da görürüz. Her biri $F$ ile $\theta F$'nin bir birleşimidir ve boyutu 2 olan bir uzaydaki üç vektör doğrusal bağımlıdır.

::: example ex:hygf-recurrence (İndirgeme bağıntısıyla polinomlar)
$F_n = F(-n, b; c; z)$ olsun. $a = -n$ ile @eq:hygf-contiguous-a bağıntısı şudur:
$$ (c + n) \, F_{n+1} = \big( c + 2n - (n + b) z \big) \, F_n - n (1 - z) \, F_{n-1} . $$
$b = \frac12$, $c = 1$ ve $z = \frac12$ için $F_0 = 1$ ve $F_1 = \frac34$ ile başlarız. İndirgeme bağıntısı $F_2 = 0.59375$ ve $F_3 = 0.4921875$ verir ve @eq:hygf-gauss toplamları aynı sayıları verir. $z = 1$'de son terim yok olur ve geriye $F_{n+1} = \frac{c - b + n}{c + n} F_n$ kalır. Bu yine Vandermonde toplamıdır.
:::

Bu türden bir indirgeme bağıntısının iki doğrusal bağımsız çözümü vardır. Öteki çözüm $F$'den hızlı büyürse yuvarlama hataları onunla birlikte büyür ve indirgeme bağıntısını öteki yönde kullanmak gerekir.

::: check chk:hygf-ode
1. @eq:hygf-ode denklemini $K$ için, yani $a = b = \frac12$, $c = 1$ için yazın. 0'daki üsler ne söyler?
2. @eq:hygf-contiguous-ab içinde $z^1$'in katsayılarını karşılaştırın.
3. $a = 1$, $b = \frac12$, $c = \frac12$ için, $0 < z < 1$ üzerinde çözümlerin bir tabanını kapalı biçimde bulun.
:::
