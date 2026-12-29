---
title: "Karamata'nın yöntemi"
source: content/N23-special-functions-asymptotics-approximation/04-tauberian-theorems/03-taub-karamata.md
source_hash: "72bb56d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir kuvvet serisinden toplamlara

Hardy ve Littlewood 1914'te, Abel ortalamalarından yakınsaklığa geri dönmek için $n a_n \ge -C$ koşulunun yeterli olduğunu ispatladı. 1930'da Jovan Karamata iki sayfalık bir ispat buldu [@karamata1930]. Fikri, terimleri $d_n \ge 0$ olan bir toplama bakmak ve $x^n$ ağırlıklarını başka ağırlıklara çevirmektir.

::: theorem thm:taub-karamata (Kuvvet serileri için Karamata teoremi) {lean="none: Mathlib has no Tauberian theorem for power series with nonnegative terms"}
Bütün $n \ge 0$'lar için $d_n \ge 0$ olsun; $D(x) = \sum_{n \ge 0} d_n x^n$, $0 \le x < 1$ için yakınsasın ve $x \to 1-$ iken $(1 - x) D(x) \to A$ olsun. O zaman şu geçerlidir:
$$ \frac1N \sum_{n=0}^{N} d_n \to A \qquad (N \to \infty) . $$
:::

Varsayım $x^n$ ağırlıkları hakkındadır; sonuç ise $n \le N$ için 1, $n > N$ için 0 olan ağırlıklar hakkındadır. $x = e^{-1/N}$ olsun. O zaman ancak ve ancak $x^n \ge \frac1e$ ise $n \le N$'dir. Demek ki keskin kesme $x^n$'nin bir fonksiyonudur ve şu geçerlidir:
$$ \sum_{n=0}^{N} d_n = \sum_{n=0}^{\infty} d_n x^n g(x^n) , \qquad g(t) = \begin{cases} 1/t & \text{eğer } \frac1e \le t \le 1 , \\ 0 & \text{eğer } 0 \le t < \frac1e . \end{cases} $$ {#eq:taub-cut}
$g$ bir polinom olsaydı teorem varsayımdan hemen çıkardı. $g$ fonksiyonunun bir sıçraması vardır, dolayısıyla hiçbir polinom dizisi ona düzgün yakınsamaz. Ama yalnızca tek taraflı sınırlara ve yakın bir integrale ihtiyacımız vardır. @fig:taub-karamata böyle iki polinom gösterir.

::: figure fig:taub-karamata {fig=n23-taub-karamata width=0.85}
$g$ fonksiyonu (kalın) $t = \frac1e$'de 0'dan $e$'ye sıçrar. $p \le g \le P$ polinomlarının derecesi 10'dur. $[0, 1]$ üzerindeki integralleri $0.710$ ve $1.340$, $g$'nin integrali 1'dir.
:::

::: proof
İspatın iki adımı vardır. Önce $g$'nin altında ve üstünde, integralleri yakın olan polinomlar buluruz. Ardından varsayımı her $t^m$ kuvveti için kullanırız ve $d_n \ge 0$ koşulu eşitsizlikleri toplamlara taşır.

*Adım 1. Her $\varepsilon > 0$ için, $[0, 1]$ üzerinde $p \le g \le P$ ve $\int_0^1 (P - p) \, dt \le \varepsilon$ olan $p$ ve $P$ polinomları vardır.* $0 < \eta \le \frac14$ olsun. $G_+$ fonksiyonu $[\frac1e - \eta, \frac1e]$ aralığının dışında $g$'ye eşittir ve bu aralıkta 0'dan $e$'ye doğrusal olarak gider. $G_-$ fonksiyonu $[\frac1e, \frac1e + \eta]$ aralığının dışında $g$'ye eşittir ve bu aralıkta 0'dan $g(\frac1e + \eta)$'ya doğrusal olarak gider. İkisi de süreklidir ve $g$, $[\frac1e, 1]$ üzerinde azalan olduğundan $G_- \le g \le G_+$'dır. Alanlar şunlardır:
$$ \int_0^1 (G_+ - g) \, dt = \frac{e \eta}{2} , \qquad \int_0^1 (g - G_-) \, dt \le e \eta . $$
@thm:weierstrass-approximation gereğince, $[0, 1]$ üzerinde $|P - (G_+ + \eta)| \le \eta$ ve $|p - (G_- - \eta)| \le \eta$ olan $P$ ve $p$ polinomları vardır. O zaman $p \le G_- \le g \le G_+ \le P$'dir. Ayrıca $P - G_+ \le 2\eta$ ve $G_- - p \le 2\eta$'dır. $P - p$'nin integrali en çok $\frac{e\eta}{2} + e\eta + 4\eta \le 9 \eta$'dır ve $\eta \le \frac\varepsilon9$ alırız.

*Adım 2.* $m \ge 0$ için $y = x^{m+1}$ koymak şunu verir:
$$ (1 - x) \sum_{n=0}^{\infty} d_n x^n (x^n)^m = \frac{1 - x}{1 - x^{m+1}} \cdot (1 - y) D(y) \to \frac{A}{m + 1} = A \int_0^1 t^m \, dt \qquad (x \to 1-) . $$
Demek ki her $q$ polinomu için $(1 - x) \sum d_n x^n q(x^n) \to A \int_0^1 q(t) \, dt$ olur. Şimdi $p$ ve $P$, 1. adımdaki gibi olsun ve $x = e^{-1/N}$ olsun. $d_n x^n \ge 0$ olduğundan @eq:taub-cut şunu verir:
$$ (1 - x) \sum_{n=0}^{\infty} d_n x^n p(x^n) \le \big( 1 - e^{-1/N} \big) \sum_{n=0}^{N} d_n \le (1 - x) \sum_{n=0}^{\infty} d_n x^n P(x^n) . $$
$N \to \infty$ iken sol taraf $A \int_0^1 p \, dt$'ye, sağ taraf $A \int_0^1 P \, dt$'ye yakınsar. İki limitin de $A \int_0^1 g \, dt = A$'ya uzaklığı en çok $A \varepsilon$'dur. $\varepsilon$ keyfî olduğundan ortadaki ifade $A$'ya yakınsar. Son olarak $N (1 - e^{-1/N}) \to 1$'dir.
:::

$d_n \ge 0$ varsayımı bir kez kullanılır ve atılamaz. $d_n = (-1)^n n$ için $(1 - x) D(x) = -\frac{(1 - x) x}{(1 + x)^2} \to 0$'dır, ama $N$'ye kadar olan toplamların $N$'ye oranı sırayla $\frac12$'ye ve $-\frac12$'ye yakındır.

::: example ex:taub-one-sided (Bir sıçramanın iki yanında polinomlar)
Küçük dereceler için polinomları elle bulabiliriz. Şunlar verilsin:
$$ p(t) = \frac{t (e t - 1)}{e - 1} , \qquad P(t) = t \big( 1 + e + e^2 - e (e + 1) t \big) . $$
$[0, \frac1e]$ üzerinde $p \le 0 \le g$'dir. $[\frac1e, 1]$ üzerinde $t \, p(t)$ fonksiyonu $1$'e kadar artar, dolayısıyla $p(t) \le \frac1t$'dir. $[0, \frac1e]$ üzerinde $P \ge 0$'dır. $[\frac1e, 1]$ üzerinde $t P(t)$ fonksiyonu önce artar, sonra azalır ve iki uçta da 1'dir, dolayısıyla $P(t) \ge \frac1t$'dir. İntegraller şunlardır:
$$ \int_0^1 p \, dt = \frac{1}{e - 1} \Big( \frac e3 - \frac12 \Big) = 0.2363 , \qquad \int_0^1 P \, dt = \frac{1 + e + e^2}{2} - \frac{e (e + 1)}{3} = 2.1846 . $$
Demek ki @thm:taub-karamata teoreminin varsayımları altında $\frac1N \sum_{n \le N} d_n$ sayıları limitte $0.236 A$ ile $2.185 A$ arasındadır. Bu bile doğru büyüme mertebesini gösterir. Daha yüksek dereceler çarpanları iyileştirir. Tabloda her derece için, sayısal bir eniyilemeden elde edilen en iyi integraller vardır.

| Derece | en büyük $\int p$ | en küçük $\int P$ |
| --- | --- | --- |
| $2$ | $0.236$ | $2.185$ |
| $4$ | $0.435$ | $1.801$ |
| $6$ | $0.584$ | $1.538$ |
| $8$ | $0.656$ | $1.422$ |
| $10$ | $0.710$ | $1.340$ |
| $12$ | $0.741$ | $1.298$ |

İntegraller 1'e yakınsar, ama yavaşça. Yöntem limiti ispatlar, hız hakkında ise az şey söyler.
:::

## Hardy ve Littlewood'un teoremi

::: theorem thm:taub-hardy-littlewood (Hardy-Littlewood Tauber teoremi) {lean="none: Mathlib has Abel's theorem on power series and no converse of it"}
$a_0, a_1, \dots$ gerçek sayılar olsun; $f(x) = \sum_{n \ge 0} a_n x^n$, $0 \le x < 1$ için yakınsasın ve $x \to 1-$ iken $f(x) \to s$ olsun. $C$, bütün $n \ge 1$'ler için $n a_n \ge -C$ olan bir sabit olsun. O zaman $\sum_{n \ge 0} a_n$ yakınsar ve toplamı $s$'dir.
:::

::: proof
$C \ge 0$ alabiliriz. @thm:taub-tauber-second gereğince, $n a_n$ sayılarının ortalamalarının 0'a yakınsadığını göstermek yeter. $d_n = n a_n + C$ sayıları negatif değildir; dolayısıyla $(1 - x) \sum d_n x^n$'nin limitini bilirsek @thm:taub-karamata bunların ortalamalarını verir. Bunun için $(1 - x) f'(x)$ gerekir ve önce onun limitini buluruz.

*Adım 1. $x \to 1-$ iken $(1 - x) f'(x) \to 0$ olur.* $0 \le x < 1$ için
$$ f''(x) = \sum_{n=2}^{\infty} (n - 1) \, n a_n \, x^{n-2} \ge -C \sum_{n=2}^{\infty} (n - 1) x^{n-2} = - \frac{C}{(1 - x)^2} . $$ {#eq:taub-second-derivative}
$0 < \eta < 1$ olsun. Taylor formülünü (@thm:taylor-lagrange) $x$'te, $\eta (1 - x)$ ve $-\eta (1 - x)$ adımlarıyla uygularız.

$x' = x + \eta (1 - x)$ için $x$ ile $x'$ arasında, şunu sağlayan bir $\xi$ vardır:
$$ f(x') = f(x) + \eta (1 - x) f'(x) + \tfrac12 \eta^2 (1 - x)^2 f''(\xi) . $$
$1 - \xi \ge (1 - \eta) (1 - x)$ olduğundan @eq:taub-second-derivative, $(1 - x)^2 f''(\xi) \ge - \frac{C}{(1 - \eta)^2}$ verir. Demek ki
$$ (1 - x) f'(x) \le \frac{f(x') - f(x)}{\eta} + \frac{C \eta}{2 (1 - \eta)^2} . $$
$x$, 1'e yakınken pozitif olan $x'' = x - \eta (1 - x)$ için $x''$ ile $x$ arasında, şunu sağlayan bir $\xi$ vardır:
$$ f(x'') = f(x) - \eta (1 - x) f'(x) + \tfrac12 \eta^2 (1 - x)^2 f''(\xi) . $$
Şimdi $1 - \xi \ge 1 - x$'tir, dolayısıyla $(1 - x)^2 f''(\xi) \ge -C$ ve
$$ (1 - x) f'(x) \ge \frac{f(x) - f(x'')}{\eta} - \frac{C \eta}{2} . $$
Sabit $\eta$ ile $x \to 1-$ iken $x', x'' \to 1-$ de olur ve iki fark bölümü 0'a yakınsar. Demek ki $(1 - x) f'(x)$'in üst limiti en çok $\frac{C \eta}{2 (1 - \eta)^2}$, alt limiti en az $-\frac{C\eta}{2}$'dir. $\eta$ keyfî olduğundan limit 0'dır.

*Adım 2. $n a_n$'nin ortalamaları 0'a yakınsar.* $n \ge 0$ için $d_n = n a_n + C$ olsun, yani $d_0 = C$. O zaman $d_n \ge 0$'dır ve
$$ (1 - x) \sum_{n=0}^{\infty} d_n x^n = (1 - x) x f'(x) + C \to C \qquad (x \to 1-) . $$
@thm:taub-karamata, $\frac1n \sum_{k=0}^{n} d_k \to C$ verir. Bu yüzden
$$ \frac1n \sum_{k=1}^{n} k a_k = \frac1n \sum_{k=0}^{n} d_k - C \, \frac{n + 1}{n} \to 0 . $$

*Adım 3.* @thm:taub-tauber-second gereğince $\sum a_n$ serisi $s$'ye yakınsar.
:::

Bu teorem **Hardy-Littlewood Tauber teoremi**dir (Hardy-Littlewood Tauberian theorem). $f(x)$'in $s$'ye ne kadar hızlı yakınsadığı üzerine bir varsayımı yoktur ve $s_n \to s$ için bir hız vermez. Koşul tek taraflıdır. $C = 0$ için, yani $n \ge 1$ olan bütün $a_n$'ler negatif değilken, teorem kolaydır: kısmi toplamlar artar ve $\sum_{n \le N} a_n x^n \le f(x)$ sınırlı olduklarını gösterir. Teoremin gücü, negatif olanların büyüklüğü $\frac Cn$'yi aşmadıkça iki işaretten terimlere de izin verilmesindedir.

Üç yıl önce Littlewood, teoremi iki taraflı bir koşulla ve karmaşık terimler için ispatlamıştı.

::: corollary cor:taub-littlewood (Littlewood teoremi) {lean="none: Mathlib has Abel's theorem on power series and no converse of it"}
$a_0, a_1, \dots$ karmaşık sayılar olsun; $f(x) = \sum_{n \ge 0} a_n x^n$, $0 \le x < 1$ için yakınsasın ve $x \to 1-$ iken $f(x) \to s$ olsun. $C$, bütün $n \ge 1$'ler için $n |a_n| \le C$ olan bir sabit olsun. O zaman $\sum_{n \ge 0} a_n$ yakınsar ve toplamı $s$'dir.
:::

::: proof
Gerçek $x$ için $f(x)$'in gerçek kısmı $\sum (\operatorname{Re} a_n) x^n$'dir ve $\operatorname{Re} s$'ye yakınsar. $n \operatorname{Re} a_n \ge -C$ olduğundan @thm:taub-hardy-littlewood, $\sum \operatorname{Re} a_n = \operatorname{Re} s$ verir. Sanal kısımların ispatı aynıdır.
:::

$\frac Cn$'den daha zayıf olup yine de işe yarayan bir sınır var mıdır? Littlewood olmadığını gösterdi: ne kadar yavaş olursa olsun $\varphi(n) \to \infty$ ise $n |a_n| \le \varphi(n)$ koşulu yetmez. @exr:taub-littlewood-best ispata götürür.

::: check chk:taub-karamata
1. $d_n = 1 + (-1)^n$ olsun. @thm:taub-karamata içindeki $A$ limitini bulun ve sonucu kontrol edin.
2. $[0, 1]$ üzerinde $p \le g$ olan bir $p$ polinomu için $p(0)$'ın işareti ne olmalıdır ve $P(1)$ hangi değerin altına inemez?
3. @thm:taub-hardy-littlewood, $n \ge 1$ için $a_n = \frac{(-1)^n}{\sqrt n}$ olan seriye uygulanabilir mi? Seri yakınsar mı?
:::
