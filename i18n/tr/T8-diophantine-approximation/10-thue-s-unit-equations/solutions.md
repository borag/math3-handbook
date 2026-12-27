---
title: Çözümler
source: content/T8-diophantine-approximation/10-thue-s-unit-equations/solutions.md
source_hash: "1f7d62ba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dsun-opening
1. $(5, 4)$ için: $125 + 100 - 160 - 64 = 1$. $(-9, 5)$ için: $-729 + 405 + 450 - 125 = 1$.
2. Üs $\kappa = \frac{3n+2}4 = \frac{14}4 = 3.5$ olur ve bu $4$'ten küçüktür.
3. Hayır. Form, iki farklı doğrusal form $G_1 = x + y$ ve $G_2 = 2x + 3y$ olmak üzere $c\,G_1^2G_2$ biçimindedir. Bu yüzden $s \geq 2$ durumu geçerlidir ve her $m \neq 0$ değeri sonlu sayıda kez alınır.
:::

::: answer chk:dsun-effective
1. Sol taraf $x(\theta_j - \theta_k) + y(-\theta_i\theta_j + \theta_j\theta_k + \theta_i\theta_k - \theta_j\theta_k) = (\theta_j - \theta_k)(x - \theta_iy)$, yani sağ taraftır.
2. $\Gamma$, $\frac{(\theta_j - \theta_k)\beta_i}{(\theta_i - \theta_j)\beta_k}$ ifadesine eşittir. Burada $\theta_j \neq \theta_k$ olur ve $\beta_i \neq 0$ olur, çünkü bütün $\beta_l$'lerin çarpımı $m \neq 0$'dır.
3. $\kappa = 3 - \frac1{100} = 2.99$.
:::

::: answer chk:dsun-solving
1. Eşlenikler $1 + 4\theta_i - 2\theta_i^2 = -27.140\ldots$, $0.00628\ldots$ ve $-5.8661\ldots$ sayılarıdır. Çarpımları $1$'dir. Kesin olarak: $\operatorname{N}(\varepsilon_2)$, $t^3 - 9t - 2$ ile $1 + 4t - 2t^2$ polinomlarının resültantıdır ve bu $1$'dir.
2. $\delta\beta_j/\beta_k = 1 + \Gamma$ gerçektir ve $(\frac12, \frac32)$ aralığındadır.
3. $\lvert a\rvert \leq 2$ ve $\lvert b\rvert \leq 1$ koşulları $5 \cdot 3 = 15$ ikili verir, işaretle birlikte $30$ sayı elde edilir.
:::

::: answer chk:dsun-hypergeometric
1. $X_1 = \binom{4/3}{0}\binom21 - \binom{4/3}{1}\binom11z = 2 - \frac43z$. $(1-z)^{-1/3} = 1 + \frac z3 + \dots$ ile $U_1 = 2 + \frac23z - \frac43z = 2 - \frac23z$ buluruz. $z = \frac3{128}$ noktasında $N_1 = 128$, $X_1 = \frac{63}{32}$ ve $U_1 = \frac{127}{64}$ olur, bu yüzden $a_1 = 4 \cdot 128 \cdot \frac{63}{32} = 1008$ ve $b_1 = 5 \cdot 128 \cdot \frac{127}{64} = 1270$ olur.
2. Dirichlet teoremi gereğince $\lvert\sqrt[3]2 - p/q\rvert < q^{-2}$ koşulunu sağlayan sonsuz sayıda $p/q$ vardır. $\kappa < 2$ ve büyük $q$ için bu, $c\,q^{-\kappa}$'dan küçüktür.
3. $j$'nin seçiminde: determinant $0$ olmadığından $(a_r, b_r)$ ve $(a_{r+1}, b_{r+1})$ vektörlerinin ikisi birden $(q, p)$ ile orantılı değildir, bu yüzden bunlardan biri için $a_jp - b_jq \neq 0$ olur.
:::

::: answer chk:dsun-s-unit
1. $A_1 = 10$, $B_1 = -8$, $C_1 = -2$ ve $c = 3$: $10 \cdot 1 - 8 \cdot 8 = -54 = -2 \cdot 27$.
2. $N \geq 1$ ve $1$'e yakın $\Lambda$ için $F_N(\Lambda)$, $3N - 0.97 > 0$ sayısına yakındır, bu yüzden Adım 2 hiçbir şey vermez. $N = 0$ için $\Delta_0 = ab' - ba'$ sayısı $P' \neq P$ olduğunda $0$ değildir, bu yüzden ikinci bir özdeşlik gerekmez ve Adım 3 $\Lambda \geq \frac53$ verir.
3. $a^2 + ab + b^2 = 0$ olan çözümler, yani $a/b$'nin ilkel bir üçüncü dereceden birim kök olduğu çözümler. O zaman $x$ ve $y$, yüksekliği $0$ olan birim köklerdir ve küçük çözümler arasındadır.
:::

::: answer chk:dsun-counting
1. $(\frac19, \frac89)$, $(\frac89, \frac19)$, $(9, -8)$, $(-8, 9)$, $(\frac98, -\frac18)$ ve $(-\frac18, \frac98)$.
2. Madde (3): yükseklikler için hesaplanabilir bir sınır, sonlu bir aramayı bir ispata dönüştürür. Uygulamada sınır fazlasıyla büyüktür ve önce de Weger'in indirgemesi onu küçültür.
3. Bu koşul olmadan, $(x, y)$ bir çözüm olduğunda, $k$ sayısı $p_i$ asallarının bir çarpımı olmak üzere $(kx, ky)$ de bir çözümdür, çünkü $F(kx, ky) = k^nF(x, y)$ olur. Bu yüzden sonsuz sayıda çözüm olurdu.
:::

::: answer chk:dsun-more
1. Hayır: $3 + (-3) = 0$, $0$ olan bir kısmi toplamdır.
2. $L_{1v} = X_1 + X_2 + X_3$, $L_{2v} = X_2$ ve $L_{3v} = X_3$.
3. Mutlak değeri $\frac{3 + \sqrt5}2 > 1$ olur, bir birim kökün mutlak değeri ise $1$'dir.
:::

::: answer chk:dsun-abc
1. $\operatorname{rad}(1 \cdot 8 \cdot 9) = 6 < 9$.
2. $a = t^3$, $b = 1 - t^3$, $c = 1$: bir sabit çarpan farkıyla $\operatorname{rad}(abc) = t(1 - t^3)$ olur, bunun derecesi $4$'tür ve $\max \deg = 3 = 4 - 1$ olur.
3. $a' = b' = 0$'dan $a$ ve $b$'nin sabit olmasına geçilen adımda. Karakteristik $p$ iken $t^p$ polinomunun türevi $0$'dır.
:::

::: answer chk:dsun-integral-points
1. Burada $e_1 = 0$, $e_2 = 1$, $e_3 = -1$ ve $D = (0 - 1)(0 + 1)(1 + 1) = -2$ olur. Bu yüzden $d_i \in \{\pm1, \pm2\}$ olur.
2. Sonsuzdaki noktalar $x^3 - 2y^3$'ün sıfırlarıdır: gerçek yön $x = \sqrt[3]2\,y$ ve iki karmaşık yön, toplam üç tane. Bu yüzden eğrinin sonlu sayıda tam noktası vardır ve bu yine @thm:dsun-thue sonucudur.
3. $u + v = 1$ denklemi $(w_1 - w_2) + (w_2 - w_3) = w_1 - w_3$ özdeşliğinden gelir ve bu özdeşlik üç karekök gerektirir. İkinci dereceden bir $f$ için $y^2 = f(x)$ eğrisinin sonsuz sayıda tam noktası olabilir, Pell denklemi bunu gösterir.
:::

## Alıştırmalar

::: solution exr:dsun-six
Bir arama $(1, 0)$, $(0, 1)$, $(-1, -1)$, $(2, -1)$, $(1, 3)$ ve $(-3, -2)$ çözümlerini verir. $F = x^3 - 3xy^2 + y^3$ için
$$ F(-y, x - y) = -y^3 + 3y(x - y)^2 + (x - y)^3 = x^3 - 3xy^2 + y^3 , $$
eşitliği açarak elde edilir. Dönüşümün matrisinin karakteristik polinomu $t^2 + t + 1$'dir, bu yüzden matrisin küpü birim matristir. Yörüngeler $(1, 0) \mapsto (0, 1) \mapsto (-1, -1)$ ve $(2, -1) \mapsto (1, 3) \mapsto (-3, -2)$ biçimindedir. Başka çözüm yoktur [@bennett2001b, Kısım 1].
:::

::: solution exr:dsun-two
$x = \pm2^a$ ve $y = \pm2^b$ olsun. İkisi birden negatif olamaz. İkisi de pozitifse ikisi de $1$'den küçüktür, bu yüzden $a, b \leq -1$ ve $2^a + 2^b \leq 1$ olur, eşitlik yalnızca $a = b = -1$ için sağlanır. $y < 0 < x$ ise $2^a = 1 + 2^b$ olur. $b < 0$ için $2^{a-b} = 2^{-b} + 1$ tektir ve en az $3$'tür, bu olanaksızdır. $b > 0$ için sağ taraf tektir ve en az $3$'tür. Bu yüzden $b = 0$ ve $a = 1$ olur. Çözümler $(\frac12, \frac12)$, $(2, -1)$ ve $(-1, 2)$ ikilileridir.
:::

::: solution exr:dsun-ms-triple
Burada $a = (t + 1)^2$, $b = -(t - 1)^2$ ve $c = 4t$ aralarında asaldır, çünkü sıfırları $-1$, $1$, $0$ farklıdır. $\operatorname{rad}(abc) = t(t - 1)(t + 1)$ polinomunun derecesi $3$'tür ve $\max(\deg a, \deg b, \deg c) = 2 = 3 - 1$ olur.
:::

::: solution exr:dsun-reducible
*Doğrusal.* $L = ax + by$, $\gcd(a, b) = 1$ olmak üzere $F = cL^k$ olsun. $ax_0 + by_0 = 1$ olacak şekilde $x_0, y_0$ seçin. O zaman $(x_0 + tb, y_0 - ta)$ her $t \in \mathbb{Z}$ için $L = 1$ ve $F = c$ verir.

*İkinci dereceden.* $Q = ax^2 + bxy + ey^2$ olmak üzere $F = cQ^k$ olsun, burada $D = b^2 - 4ae > 0$ bir kare olmasın. O zaman $a \neq 0$ olur. $u^2 - Dv^2 = 1$ Pell denkleminin sonsuz sayıda çözümü vardır (@thm:pell-existence). $x = u - bv$ ve $y = 2av$ ile şunu buluruz:
$$ Q(x, y) = a(u^2 - 2buv + b^2v^2) + 2abuv - 2ab^2v^2 + 4a^2ev^2 = a(u^2 - Dv^2) = a . $$
Farklı $v$'ler farklı $y$'ler verir, bu yüzden sonsuz kez $F = ca^k$ olur.

*Kübik formlar.* $(x - 2y)^3 = 1$ denkleminin $(1 + 2t, t)$ çözümleri vardır. Tersine, bir kübik form bir kuadratik formun bir kuvvetinin sabit katı olamaz, çünkü $3$ tektir. Bu yüzden @prop:dsun-thue-condition gereğince bir $m \neq 0$ değerini sonsuz kez alan bir kübik form $cL^3$ biçimindedir.
:::

::: solution exr:dsun-catalan-small
$b = 0$ için $2^a = 0$, $a = 0$ için $3^b = 2$ elde edilir: olanaksız. $a, b \geq 1$ olsun. Modulo $3$, $2^a \equiv -1$ olur, bu yüzden $a$ tektir. $a = 1$ için $b = 1$ buluruz. $a \geq 2$ için modulo $4$ hesapla $3^b \equiv 1$ buluruz, bu yüzden $b = 2c$ çifttir ve $(3^c - 1)(3^c + 1) = 2^a$ olur. Farkı $2$ olan iki $2$ kuvveti $2$ ve $4$'tür, bu yüzden $c = 1$, $b = 2$ ve $a = 3$ olur. Çözümler $(a, b) = (1, 1)$ ve $(3, 2)$'dir.
:::

::: solution exr:dsun-two-three-five
$a, b, c \geq 1$ olsun.

*$a = 1$.* Modulo $3$, $5^c \equiv 2$ olur, bu yüzden $c$ tektir. Modulo $8$, $5^c \equiv 5$ olur, bu yüzden $3^b \equiv 3$ olur ve $b$ tektir. $b \geq 2$ ise modulo $9$, $5^c \equiv 2$ olur ve $5$'in modulo $9$ mertebesi $6$ olduğundan $c \equiv 5 \pmod 6$ olur. O zaman modulo $7$, $5^c \equiv 5^5 \equiv 3$ olur, bu yüzden $3^b \equiv 1$ ve $6 \mid b$ olur, bu da $b$'nin tek olmasıyla çelişir. Bu yüzden $b = 1$ ve $c = 1$ olur.

*$a \geq 2$.* Modulo $4$, $3^b \equiv 1$ olur, bu yüzden $b = 2\beta$ çifttir. Modulo $3$, $2^a \equiv 2^c$ olur, bu yüzden $a \equiv c \pmod 2$ olur. $c$ tek ise $a \geq 3$ tektir ve modulo $8$ hesapla $1 \equiv 5$ buluruz, bu yanlıştır. Bu yüzden $c = 2\gamma$ ve $(5^\gamma - 3^\beta)(5^\gamma + 3^\beta) = 2^a$ olur. Çarpanları $2^s < 2^t$ olarak yazın. Toplamları $2 \cdot 5^\gamma$, bir tek sayının $2$ katıdır, bu yüzden $s = 1$ ve $3^\beta + 1 = 2^{t-1}$ olur. Tek $\beta$ için $3^\beta + 1 \equiv 4 \pmod 8$ olur, bu yüzden $3^\beta + 1 = 4$ ve $\beta = 1$ olur. Çift $\beta \geq 2$ için $3^\beta + 1 \equiv 2 \pmod 8$ olur, bu olanaksızdır. Bu yüzden $\beta = 1$, $t = 3$, $\gamma = 1$ ve $a = 4$ olur.

Çözümler $(1, 1, 1)$ ve $(4, 2, 2)$'dir: $2 + 3 = 5$ ve $16 + 9 = 25$. $a, b, c \geq 0$ ile: $c = 0$ olanaksızdır. $a = 0$ için modulo $4$, $3^b \equiv 0$ gerekir, bu olanaksızdır. $b = 0$ için $5^c - 1 = 2^a$ olur. Tek $c$ için $5^c - 1 = 4(5^{c-1} + \dots + 1)$ olur ve buradaki toplam tektir, bu yüzden $5^c - 1 = 4$ ve $c = 1$ olur. Çift $c$ için $5^{c/2} + 1 \equiv 2 \pmod 4$ sayısı $2^a$'yı böler ve $2$'den büyüktür, bu olanaksızdır. Bu yüzden yalnızca $(2, 0, 1)$, yani $4 + 1 = 5$ eklenir.
:::

::: solution exr:dsun-mod-nine
Modulo $9$ küpler $0$, $1$ ve $8$'dir, bu yüzden modulo $9$, $2y^3 \in \{0, 2, 7\}$ olur. Modulo $9$, $x^3 - 2y^3$ farkları $0, 1, 2, 3, 6, 7, 8$ değerlerini alır, $5$ değerini hiçbir zaman almaz.
:::

::: solution exr:dsun-six-images
$x + y = 1$ eşitliğinden $\frac1x + \frac{x-1}x = 1$ ve $\frac1y + \frac{y-1}y = 1$ buluruz, sol taraflarda $S$-birimler vardır. Altı değer, $x \mapsto 1 - x$ ve $x \mapsto 1/x$ ile üretilen $6$ mertebeli grup altında $x$'in görüntüleridir. Özdeşlikten farklı bir dönüşüm $x$'i sabit bıraktığında daha az değer ortaya çıkar: $1 - x = x$ eşitliği $x = \frac12$ verir, $1/x = x$ eşitliği $x = -1$ verir, $x/(x - 1) = x$ eşitliği $x = 2$ verir, $1/(1 - x) = x$ ya da $(x - 1)/x = x$ eşitliği ise $x^2 - x + 1 = 0$ verir. Bu yüzden $\{\frac12, 2, -1\}$ yörüngesinin üç elemanı vardır ve $\sqrt{-3} \in K$ olduğunda $\{\frac{1 \pm \sqrt{-3}}2\}$ yörüngesinin iki elemanı vardır.
:::

::: solution exr:dsun-golden
$\varphi = \frac{1 + \sqrt5}2$ olsun ve $u'$, $u$'nun eşleniği olsun. $n = uu' = \pm1$ ve $s = u + u' \in \mathbb{Z}$ olsun. O zaman $(1 - u)(1 - u') = 1 - s + n = \pm1$ olur. $n = 1$ için $s \in \{1, 3\}$, $n = -1$ için $s \in \{-1, 1\}$ buluruz. $t^2 - t + 1$ polinomunun gerçek kökü yoktur. Ötekiler şunları verir: $t^2 - 3t + 1$, $\varphi^2$ ve $\varphi^{-2}$ köklerini; $t^2 - t - 1$, $\varphi$ ve $-\varphi^{-1}$ köklerini; $t^2 + t - 1$, $-\varphi$ ve $\varphi^{-1}$ köklerini. Bu yüzden altı birim vardır: $\varphi^2, \varphi^{-2}, \varphi, -\varphi^{-1}, -\varphi, \varphi^{-1}$. Örneğin $1 - \varphi = -\varphi^{-1}$ olur.
:::

::: solution exr:dsun-norm-two
$\mathfrak{p}$'nin normu $2$ olsun, yani $\mathcal{O}_K/\mathfrak{p} = \mathbb{F}_2$ olsun. Bir birimin görüntüsü sıfırdan farklı bir elemandır, bu da $1$'dir. Bu yüzden $1 - u \in \mathfrak{p}$ olur ve $1 - u$ bir birim değildir.
:::

::: solution exr:dsun-davenport
$n = \deg f \geq 1$ ve $h = f^3 - g^2 \neq 0$ olsun. $\deg h \geq 3n$ ise $\deg h \geq \frac n2 + 1$ olur. Değilse $\deg g^2 = 3n$ olur, bu yüzden $\deg g = \frac{3n}2$ olur. $f^3$, $-g^2$ ve $h$ polinomları ikişer ikişer aralarında asaldır, çünkü herhangi ikisinin ortak bir çarpanı $f$ ile $g$'yi böler. Hepsi birden sabit değildir. @thm:dsun-mason-stothers gereğince şu elde edilir:
$$ 3n \leq \deg\operatorname{rad}(f^3g^2h) - 1 \leq n + \tfrac{3n}2 + \deg h - 1 , $$
bu yüzden $\deg h \geq \frac n2 + 1$ olur.
:::

::: solution exr:dsun-degenerate
$(2^k, -2^k, \frac12, \frac12)$ her $k \in \mathbb{Z}$ için bir çözümdür ve $2^k - 2^k = 0$ kısmi toplamını içerir. @thm:dsun-many gereğince yalnızca sonlu sayıda dejenere olmayan çözüm vardır, bu yüzden bütün ötekilerin $0$ olan bir kısmi toplamı vardır.
:::

::: solution exr:dsun-recurrence
$t^2 - 2t + 3$ karakteristik polinomunun basit kökleri $\alpha, \bar\alpha = 1 \pm \sqrt{-2}$'dir ve $u_n = (\alpha^n - \bar\alpha^n)/(2\sqrt{-2})$ olur, bu yüzden katsayıların ikisi de $0$'dan farklıdır. $\alpha/\bar\alpha = \alpha^2/3 = \frac{-1 + 2\sqrt{-2}}3$ oranının izi $-\frac23$'tür, bu yüzden bu oran bir cebirsel tam sayı değildir ve bir birim kök değildir. Modulo $3$ indirgeme bağıntısı $u_{n+2} \equiv 2u_{n+1}$ olur, bu yüzden $n \geq 1$ için $u_n \equiv 2^{n-1} \not\equiv 0$ olur.
:::

::: solution exr:dsun-syzygy-two
Tanımdan $A_2 = \binom70\binom42a^2 + \binom71\binom32ab + \binom72\binom22b^2 = 6a^2 + 21ab + 21b^2$, $B_2 = 21a^2 + 21ab + 6b^2$ ve $C_2 = 6(a + b)^2 - 21(a + b)b + 21b^2 = 6a^2 - 9ab + 6b^2$ olur. $C_2$'yi $(a + b)^5$ ile çarpmak, $6, 21, 21, 0, 0, 21, 21, 6$ katsayılarını verir; bunlar $a^7, a^6b, \dots, b^7$ terimlerinin katsayılarıdır. Bunlar $A_2a^5 + B_2b^5$'in katsayılarıdır.

$N = 1$ ile madde (3) için: $A_1 = 2a + 4b$, $B_1 = -4a - 2b$ ve $k_1 = \binom42\binom41 = 24$. İspata göre $M = \kappa(abc)^3(a^2 + ab + b^2)$ olur ve bir değer $\kappa$'yı belirler. $(a, b) = (1, 1)$ noktasında: $M = 6 \cdot 48 - 48 \cdot (-6) = 576 = 24 \cdot 2^3 \cdot 3$. $c = -1$ olan $(1, -2)$ noktasında: yine $M = (-6)(3)(-32) - 48 \cdot 0 = 576 = 24 \cdot 2^3 \cdot 3$.
:::

::: solution exr:dsun-abc-fermat
$d = \gcd(x, y)$ olan bir çözüm, aralarında asal $(x/d, y/d, z/d)$ çözümünü verir, bu yüzden $x, y, z$ aralarında asal ve $n \geq 4$ olsun. O zaman $\operatorname{rad}(x^ny^nz^n) \leq xyz < z^3$ olur ve @eq:dsun-abc eşitsizliği $\varepsilon = \frac16$ ile, $K = \max(K_{1/6}, 1)$ olmak üzere $z^n < K z^{7/2}$ verir. Bu yüzden $z^{n - 7/2} < K$ olur, bu $z$'yi sınırlar ve aralarında asal çözümler sonlu sayıdadır. $z \geq 2$ olduğundan ayrıca $2^{n - 7/2} < K$ olur, bu yüzden $n \geq n_0 = 4 + \log_2K$ için çözüm yoktur.
:::

::: solution exr:dsun-from-units
Kısım 10.2'deki gibi $F$'yi monik alabiliriz; kökleri $\theta_1, \dots, \theta_n$ bir $L$ cismindedir ve $\beta_l = x - \theta_ly$ olur. $\beta_1\cdots\beta_n = m$ olduğundan $\mathcal{O}_L$'nin her $(\beta_l)$ ideali $(m)$'yi böler. $S$, $\mathcal{O}_L$'nin $m\prod_{i\neq j}(\theta_i - \theta_j)$'yi bölen asallarının kümesi olsun. O zaman bütün $\beta_l$ ve $\theta_i - \theta_j$ sayıları $S$-birimdir. $1, 2, 3$ indislerini alın, $n \geq 3$ olduğundan bu olanaklıdır. @eq:dsun-siegel-identity özdeşliğini $(\theta_2 - \theta_3)\beta_1$'e bölmek $u + v = 1$ verir, burada
$$ u = \frac{(\theta_1 - \theta_3)\beta_2}{(\theta_2 - \theta_3)\beta_1}, \qquad v = -\frac{(\theta_1 - \theta_2)\beta_3}{(\theta_2 - \theta_3)\beta_1} , $$
sayılarının ikisi de $S$-birimdir. @thm:dsun-s-unit gereğince $u$ sonlu sayıda değer alır, $y \neq 0$ için $t = x/y$ olmak üzere $\beta_2/\beta_1 = (t - \theta_2)/(t - \theta_1)$ de öyle. $t$'nin bu dönüşümü $\theta_1 \neq \theta_2$ olduğundan birebirdir, bu yüzden $x/y$ sonlu bir kümededir. @thm:dsun-thue ispatındaki gibi, her kesir en çok iki çözüm verir ve $y = 0$ en çok iki çözüm verir. @thm:dsun-bounds içindeki madde (3) ile ispat hesaplanabilir bir sınır verir.
:::

::: solution exr:dsun-compute
Arama on denklem bulur: $1 + 1 = 2$, $1 + 2 = 3$, $1 + 3 = 4$, $1 + 8 = 9$, $2 + 9 = 11$, $3 + 8 = 11$, $1 + 11 = 12$, $11 + 16 = 27$, $1 + 32 = 33$ ve $1 + 242 = 243$. Kısım 10.6'daki sayıma göre bunlar $3 + 6 \cdot 9 = 57$ ikili verir. Arama yalnızca en az $57$ çözüm olduğunu ispatlar. Listenin tam olduğunun bir ispatı, çözümler için bir sınır gerektirir, örneğin de Weger'in yöntemiyle.
:::

::: solution exr:dsun-lean
Mathlib'in `Polynomial.flt` teoremi, $n \neq 0$ olan bir $k$ cismi üzerindeki polinomlar için Fermat teoremini ifade eder. $n \geq 3$ ve $a^n + b^n = c^n$ koşulunu sağlayan sıfırdan farklı $a$, $b$, $c$ için, $a$ ve $b$ aralarında asalsa üçünün de `natDegree` değeri $0$'dır. İspatı, Mason ve Stothers teoremi olan `Polynomial.abc` teoremini kullanır. Sonucunun ilk kısmı iddianın kendisidir.

```lean
import Mathlib.NumberTheory.FLT.Polynomial

open Polynomial

example {a b c : ℚ[X]} (ha : a ≠ 0) (hb : b ≠ 0) (hc : c ≠ 0)
    (hab : IsCoprime a b) (heq : a ^ 3 + b ^ 3 = c ^ 3) : a.natDegree = 0 := by
  exact (Polynomial.flt (k := ℚ) (by norm_num) (by norm_num) ha hb hc hab heq).1
```
:::
