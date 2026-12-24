---
title: Çözümler
source: content/G17-geometric-group-theory/03-growth/solutions.md
source_hash: "b5cb8c54"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:grow-opening
1. $H(\mathbb{Z})$ için $\log_2 \frac{1793}{135} = 3.73$, $F_2$ için $\log_2 \frac{13121}{161} = 6.35$ buluruz. $F_2$ için olan sayı sınırsız büyür, çünkü $b(2n)/b(n)$ yaklaşık $3^n$'dir. $H(\mathbb{Z})$ için olan sayı $4$'e gider.
2. Evet. Her elemanın uzunluğu en çok $n$ olan bir indirgenmiş kelimesi vardır. Uzunluğu $k \geq 1$ olan en çok $4 \cdot 3^{k-1}$ indirgenmiş kelime vardır, çünkü bir harf kendi tersinden sonra gelmez.
:::

::: answer chk:grow-functions
1. $n^2$ ile $5n^2 + 1$ aynı tiptedir. $2^n$ ile $n^2 2^n$ de aynı tiptedir, çünkü $n^2 2^n \leq 2^{3n}$. $n^2 \log(n + 1)$ fonksiyonunun tipi bu ikisinden farklıdır: $n^2$'ye bölündüğünde sınırlı değildir ve $2^n$'den küçüktür.
2. Daha küçük olabilir, çünkü büyüme hızı $b(n)^{1/n}$ sayılarının en büyük alt sınırıdır. Bu nedenle daha büyük olamaz.
3. Evet, @prop:grow-invariant gereğince. $b_G(n) \leq C \, b_H(Cn)$ eşitsizliğinden $\omega_G \leq \omega_H^C$ elde ederiz, dolayısıyla $\omega_H > 1$.
:::

::: answer chk:grow-nilpotent
1. İki $x$ harfi iki $y$ harfinin üzerinden geçer. Dolayısıyla $4$ yer değiştirme vardır ve $y^2x^2 = x^2y^2z^{-4}$.
2. Burada $r_1 = 3$ ve $r_2 = 1$, dolayısıyla $D = 5$. İspat için her iki çarpanın üreteçlerini alın. Yarıçapı $2n$ olan yuvar, $|h| \leq n$ ve $|k| \leq n$ olan bütün $(h, k)$ elemanlarını içerir, yarıçapı $n$ olan yuvar ise yalnızca böyle elemanlar içerir. Dolayısıyla $b(n) \leq b_H(n)(2n + 1)$ ve $b(2n) \geq b_H(n)(2n + 1)$. @prop:grow-heisenberg gereğince tip $n^4 \cdot n = n^5$ olur.
3. Ağırlığı $c$'den büyük olan harfler $1$'dir ve onları sileriz. Başka gruplarda yer değiştirmeler her ağırlıkta yeni harfler oluşturur ve sıralama $n$'nin sabit bir kuvvetiyle bitmez.
:::

::: answer chk:grow-solvable
1. İspat $y_i = x^i y x^{-i} = yz^i$ elemanlarını kullanır. $y_1 = y_0z$ ve $y_2 = y_0z^2$ eşitliklerinden $y_2 = y_1 y_0^{-1} y_1$ elde ederiz. Dolayısıyla $m = 2$ olur ve $y_0, y_1$ elemanları $i \geq 0$ olan bütün $y_i$ elemanlarını üretir.
2. @lem:grow-kronecker gereğince bu sayı bir $\lambda$ birim kökü olurdu. O zaman $\lambda + \bar\lambda = \frac65$ iki birim kökün toplamı olurdu, dolayısıyla tam sayı katsayılı ve baş katsayısı $1$ olan bir polinomun kökü olurdu. Bu türden bir rasyonel sayı bir tam sayıdır.
3. $\pi$, $t$'yi $1$'e ve $a$'yı $0$'a göndersin. @prop:wmet-bs-normal gereğince çekirdek, $d \in \mathbb{Z}[\frac12]$ olmak üzere $u \mapsto u + d$ dönüşümlerinden oluşur. Bu $d$'lerin sonlu tanesinin ortak bir $2^i$ paydası vardır, dolayısıyla grubu üretmezler. @lem:grow-milnor gereğince büyüme üstel altı değildir.
:::

::: answer chk:grow-harmonic
1. $p^2 + q^2$ harmonik değildir: dört komşudaki ortalama $1$ kadar daha büyüktür. $p^3 - 3pq^2$ harmoniktir. $(p \pm 1)^3$ değerlerinin ortalaması $p^3 + 3p$'dir, dolayısıyla birinci terim $\frac12 \cdot 3p$ kadar artar ve ikinci terim $-3p \cdot \frac12$ kadar değişir.
2. Yalnızca sabit olanlar, @lem:grow-maximum gereğince, çünkü sonlu sayıda değer vardır.
3. Hayır. $H(\mathbb{Z})$ üzerinde $u = pr$ fonksiyonu harmoniktir: $x$ yönündeki iki komşunun ortalaması $pr$'dir, $y$ yönündeki iki komşunun ortalaması da öyledir. Ama $u(gy) = p(r + p) = pr + p^2$ ve $p^2$ harmonik değildir. Değişmeli bir grup için cevap evettir.
:::

::: answer chk:grow-kleiner
1. $m = 0$ ve sol taraf $1 + 0 + 1 = 2$. Sağda her noktada $|\nabla f|^2 = 2$, dolayısıyla bu taraf $2 \cdot 1 \cdot \frac53 \cdot 10 = \frac{100}{3}$ olur.
2. $f(x) = (-1)^x$ ve $R = 1$ alın. Sol taraf $3 \cdot 8 = 24$, sağ taraf $2 \cdot 7 = 14$ olur. Bu $f$ harmonik değildir, çünkü $x$'in komşularının ortalaması $-f(x)$'tir.
3. $b$ fonksiyonu uzun süre yavaş, sonra hızlı büyüyebilir. Varsayım yalnızca birçok $b(8r)/b(r)$ oranının çarpımını sınırlar. Dolayısıyla bunların her birini değil, çoğunu sınırlar.
:::

::: answer chk:grow-unitary
1. $90°$ için $\sin \frac{\gamma}{4} = \frac12$ buluruz, dolayısıyla $\gamma = 120°$. $180°$ için $\sin \frac{\gamma}{4} = 1$ buluruz, dolayısıyla $\gamma = 360°$ ve $[g, h] = 1$. Birbirine dik eksenler etrafındaki iki yarım dönüş değişmelidir.
2. $H(\mathbb{Z})$ polinom büyümelidir, dolayısıyla @thm:grow-unitary gereğince böyle bir alt grup sanal değişmeli olurdu. Ama $H(\mathbb{Z})$ öyle değildir. Sonlu indeksli bir alt grup, bir $m \geq 1$ için $x^m$ ve $y^m$ elemanlarını içerir ve $[x^m, y^m] = z^{m^2} \neq 1$.
3. $q = 2^2 - 1 = 3$ ve $0 < \epsilon \leq \frac{1}{48}$ olan her $\epsilon$. Öbür koşul $\epsilon < 2 \sin \frac{\pi}{2} = 2$'dir.
:::

::: answer chk:grow-gromov
1. @ex:grow-harmonic gereğince $V$'nin boyutu $2$'dir ve $p$ ile $q$'nun sınıfları bir tabandır. Bir öteleme onları sabitler kadar değiştirir, dolayısıyla $\Phi$ aşikârdır ve $G' = G$. $F = \alpha p + \beta q$ ise $c(g) = F(g)$ olur.
2. Daha $F$'nin varlığı: @thm:grow-harmonic-exists üstel altı büyüme gerektirir. $F_2$ grubunun harmonik Lipschitz fonksiyonları vardır, örneğin $\mathbb{R}$'ye giden homomorfizmaları. Ama @thm:grow-kleiner onlara uygulanamaz, çünkü yuvarlar $n$'nin her kuvvetinden daha hızlı büyür.
3. $G$'nin sonlu indeksli hiçbir alt grubu $\mathbb{Z}$ üzerine örten olarak gönderilemez, çünkü lemma $d \geq 1$ gerektirir. Gerçekte $G$ sonludur, çünkü sonsuz bir grupta $b(n) \geq n + 1$ olur.
:::

::: answer chk:grow-intermediate
1. $b(110) = 1\,c(10) = 11\,d(0) = 110$. Sonra $b(010) = 0\,a(10) = 000$, dolayısıyla $a(b(010)) = 100$. Son olarak $abab = (c, a)(a, c) = (ca, ac)$.
2. $adadadad$ kelimesinde çift sayıda $a$ harfi vardır. $ada \cdot d = (b, 1)(1, b)$ olduğundan parçaları $bb$ ve $bb$'dir. Her ikisi de boş kelimeye indirgenir, dolayısıyla cevap evettir.
3. $b = (a, c)$ için toplam $2$, $d = (1, b)$ için $1$, $abab = (ca, ac)$ için $4$'tür. Uzunluklar $1$, $1$ ve $4$'tür. Yalnızca $a$ ve $b$ harflerinden oluşan bir kelime bir adımda kısalmaz, çünkü her $b$ iki harf verir. Yalnızca bir $d$ harfi işe yarar ve o geç gelebilir: $b$ harfi $c$'yi verir, sonra $c$ harfi $d$'yi verir ve $d$ harfi $1$ ile $b$'yi verir.
:::

## Alıştırmalar

::: solution exr:grow-line-dihedral
$\mathbb{Z}$'de yuvar $-n$ ile $n$ arasındaki tam sayılardan (uçlar dahil) oluşur, dolayısıyla $b(n) = 2n + 1$. $\mathbb{Z}/2 * \mathbb{Z}/2$ grubunda her elemanın, iki üretecin sırayla yer aldığı tek bir kelimesi vardır. Her $k \geq 1$ uzunluğu için böyle iki kelime vardır, çünkü ilk harf belirleyicidir. Dolayısıyla yine $b(n) = 1 + 2n$.
:::

::: solution exr:grow-free-times-z
Bir $(g, z^j)$ elemanının uzunluğu $|g| + |j|$'dir. $b_{F_2}(m) = 2 \cdot 3^m - 1$ ile şunu elde ederiz:
$$ b(n) = \sum_{|j| \leq n} \big( 2 \cdot 3^{n - |j|} - 1 \big) = 2 \Big( 3^n + 2 \cdot \frac{3^n - 1}{2} \Big) - (2n + 1) = 4 \cdot 3^n - 2n - 3 . $$
$n = 1$ için bu, olması gerektiği gibi $7$'dir. $n$. dereceden kök $3$'e gider, dolayısıyla büyüme hızı $3$'tür.
:::

::: solution exr:grow-short-ball
Uzunluğu $k \geq 1$ olan bir eleman varsa, onun en kısa kelimelerinden biri son harfi olmadan uzunluğu $k - 1$ olan bir eleman verir. Yarıçapı $0, 1, \dots, n$ olan kürelerin her birinin bir eleman içerdiğini varsayalım. O zaman $b(n) \geq n + 1$ olur, bu da varsayıma aykırıdır. Dolayısıyla bir $k \leq n$ yarıçaplı küre boştur. O zaman daha büyük bütün küreler de boştur ve $G = B(k)$ sonludur.
:::

::: solution exr:grow-harmonic-line
$S = \{ \pm 1 \}$ için denklem $f(x + 1) - f(x) = f(x) - f(x - 1)$ olur. Dolayısıyla fark bir $\beta$ sabitidir ve $f(x) = \alpha + \beta x$. Bu fonksiyonların hepsi Lipschitz'dir.

$S = \{ \pm 1, \pm 2 \}$ için denklem $f(x + 2) + f(x + 1) - 4f(x) + f(x - 1) + f(x - 2) = 0$ olur. Yan yana dört değer $f$'yi belirler, dolayısıyla çözümlerin boyutu $4$'tür. $\mu^x$ fonksiyonu ancak ve ancak şu eşitlik sağlanıyorsa bir çözümdür:
$$ \mu^4 + \mu^3 - 4\mu^2 + \mu + 1 = (\mu - 1)^2 (\mu^2 + 3\mu + 1) = 0 . $$
Dolayısıyla harmonik fonksiyonlar, $\mu = \frac{-3 + \sqrt5}{2}$ olmak üzere $\alpha + \beta x + \gamma \mu^x + \delta \mu^{-x}$ fonksiyonlarıdır. Bu dört fonksiyon çözümdür ve doğrusal bağımsızdır. $|\mu| < 1$ olduğundan son iki terim $\gamma \neq 0$ ya da $\delta \neq 0$ için Lipschitz değildir: biri bir yönde $|\mu|^{-|x|}$ gibi büyür. Dolayısıyla Lipschitz olanlar yine $\alpha + \beta x$ fonksiyonlarıdır.
:::

::: solution exr:grow-z3-spheres
$|p| + |q| + |r| = n$ olan bir $(p, q, r)$ noktası için $r$'yi sabit tutalım. $|r| = n$ ise $p = q = 0$ olur. $1 \leq j \leq n$ olmak üzere $|r| = n - j$ ise $4j$ tane $(p, q)$ ikilisi vardır. $r = 0$ değeri bir kez, öbürleri iki kez ortaya çıkar. Dolayısıyla sayı şudur:
$$ 2 + 4n + 2 \sum_{j=1}^{n-1} 4j = 2 + 4n + 4n(n - 1) = 4n^2 + 2 . $$
Küreler üzerinden toplam şudur:
$$ b(n) = 1 + 2n + 4 \cdot \frac{n(n + 1)(2n + 1)}{6} = \frac{(2n + 1)(3 + 2n^2 + 2n)}{3} . $$
:::

::: solution exr:grow-free-subgroup
$L \geq 1$, en az $|x|$ ve $|y|$ kadar olsun. $x$ ve $y$ ile yazılan, uzunluğu $m$ olan $2^m$ kelime vardır. Bunlar uzunluğu en çok $Lm$ olan farklı elemanlar verir, dolayısıyla $b(Lm) \geq 2^m$. $Lm$. dereceden kök $\omega \geq 2^{1/L} > 1$ verir. $x$ ve $y$ serbest bir alt grubun serbest üreteçleriyse, ters içermeyen iki farklı kelime iki farklı indirgenmiş kelimedir. Dolayısıyla farklı elemanlar verirler ve birinci kısım uygulanır.
:::

::: solution exr:grow-bs
$\epsilon_0, \dots, \epsilon_n \in \{ 0, 1 \}$ için $a^{\epsilon_0} t \, a^{\epsilon_1} t \cdots a^{\epsilon_n} t$ elemanını alın. Uzunluğu en çok $2n + 2$'dir. $u$ üzerinde önce son harf etki eder. Dolayısıyla bu elemanın dönüşümü şudur:
$$ u \mapsto \epsilon_0 + 2(\epsilon_1 + 2(\epsilon_2 + \dots + 2(\epsilon_n + 2u) \cdots )) = 2^{n+1}u + \sum_{i=0}^{n} \epsilon_i 2^i . $$
Bir sayının yalnız bir ikili açılımı vardır, dolayısıyla bu $2^{n+1}$ dönüşüm birbirinden farklıdır. @prop:wmet-bs-normal gereğince elemanlar da farklıdır. Buradan $b(2n + 2) \geq 2^{n+1}$ çıkar.
:::

::: solution exr:grow-bounded-harmonic
$s \in S$ olsun. $u(x) = f(x + s) - f(x)$ fonksiyonu, $\mathbb{Z}^2$ değişmeli olduğundan harmoniktir ve sınırlıdır. $M$ onun en küçük üst sınırı olsun ve $u(x_k) \to M$ olacak şekilde $x_k$ noktaları seçin. $f_k(x) = f(x_k + x)$ fonksiyonları, $f$ ile aynı sınıra sahip harmonik fonksiyonlardır. @thm:grow-harmonic-exists ispatının 3. adımındaki gibi, bir alt dizi her noktada harmonik bir $F$ fonksiyonuna yakınsar ve $F$ de sınırlıdır. Bütün $x$ için $F(x + s) - F(x) \leq M$ olur ve $x = 0$ için eşitlik vardır. @lem:grow-maximum gereğince harmonik $F(x + s) - F(x)$ fonksiyonu sabittir, dolayısıyla $M$'dir. O zaman bütün $j \geq 1$ için $F(js) = F(0) + jM$ olur. $F$ sınırlı olduğundan $M = 0$.

Dolayısıyla bütün $x$ ve bütün $s \in S$ için $f(x + s) \leq f(x)$. $x$ ve $s$ yerine $x + s$ ve $-s$ koyunca bu, $f(x) \leq f(x + s)$ verir. Dolayısıyla $f$ sabittir.
:::

::: solution exr:grow-one-sequence
Sonsuz sayıda $n$ için $b(n) \leq Cn^d$ olacak şekilde bir $C$ varsa, $G$'nin $P(d)$ özelliği vardır diyelim. Önceki gibi $d$'yi bir tam sayı alabiliriz.

*Özellik kalıtılır.* Bütün $n \geq 1$ için $b_H(n) \leq c \, b_G(cn)$ olsun ve $G$'nin $P(d)$ özelliği olsun. $b_G(n) \leq Cn^d$ ve $n \geq c$ ise $k = \lfloor n/c \rfloor$ olsun. O zaman $n \leq 2ck$ ve $b_H(k) \leq c \, b_G(n) \leq cC(2ck)^d$ olur. Bu $k$'ler sonsuz sayıdadır. Dolayısıyla @prop:grow-invariant gereğince $P(d)$ üreteçlere bağlı değildir ve sonlu üreteçli alt gruplara ve bölümlere geçer. $P(d)$ özelliği olan bir grubun büyümesi üstel altıdır, çünkü $b(n)^{1/n}$ dizisinin bir limiti vardır ve bir alt dizi için bu limit $1$'dir. Dolayısıyla @thm:grow-harmonic-exists, @lem:grow-milnor ve @thm:grow-milnor-wolf böyle bir grup için değişiklik olmadan geçerlidir.

*Kleiner teoremi.* İspatının yalnızca 3. adımı kuvveti kullanır. $b(n) \leq Cn^d$ ve $2^J \leq n < 2^{J+1}$ olsun. O zaman $u_J \leq d(J + 1) + \log_2 C$ olur ve $R = 2^J$ olmak üzere $Q_R$'nin matrisinin elemanları için olan sınır $v_J \leq (d + 2)J + c'$ verir. Bu, sonsuz sayıda $J$ için geçerlidir. $w_j$ azalmayan olsun ve bu $J$'ler için $w_J \leq eJ + c''$ olsun. $w_{j+p} - w_j$ farklarının $j_0 \leq j \leq J - p$ üzerinden toplamı en çok $p(w_J - w_{j_0})$, dolayısıyla en çok $peJ$ artı bir sabittir. Büyük $J$ için, bu $j$'lerin $w_{j+p} - w_j > 4p(e + 1)$ olanlarının payı yine $\frac14$'ten küçüktür. Dolayısıyla aynı sabitler için üç sınırı da sağlayan bir $j$ ölçeği vardır. Gerisi değişmez.

*Üniter teorem.* $\Gamma$'nın, bir $d \geq 1$ tam sayısıyla $P(d)$ özelliği olsun. İlk açıklama gereğince $\Gamma_\epsilon$ ve onun 2. adımdaki bölümleri bu özelliğe sahiptir. 5. adımda, $S'$ üreteçleri için $b(k) \leq C'k^d$ olan sonsuz sayıda $k$ vardır. Bu türden büyük bir $k$ için $3q \cdot 2^m \leq k < 6q \cdot 2^m$ olacak şekilde $m$ seçin. O zaman $2^{(d+1)m} \leq b(k) \leq C'(6q \cdot 2^m)^d$, dolayısıyla $2^m \leq C'(6q)^d$ olur. Bu, büyük $m$ için yanlıştır.

*Çekirdek.* @lem:grow-kernel içinde $k \geq 2$ olmak üzere $b_G(k) \leq Ck^d$ olsun ve $n = \lfloor k/2 \rfloor$ olsun. O zaman $(n + 1) \, b_K(n) \leq b_G(2n) \leq b_G(k) \leq C(2n + 1)^d \leq 3^d Cn^d$. Dolayısıyla sonsuz sayıda $n$ için $b_K(n) \leq 3^d C n^{d-1}$ olur ve $K$'nin $P(d - 1)$ özelliği vardır.

*Gromov teoremi.* Tümevarımın iddiası, $P(d)$ özelliği olan sonlu üreteçli bir grubun sanal nilpotent olduğudur. $d = 0$ için $b$ fonksiyonu sonsuz sayıda yerde en çok $C$'dir. Azalmayan bir fonksiyondur, dolayısıyla $G$ sonludur. $d \geq 1$ için üç adım, yukarıdaki dört kısımla birlikte aynıdır.
:::

::: solution exr:grow-square-root
*Parçalar.* $aca = (d, a)$, $d = (1, b)$, $b = (a, c)$ ve $c = (a, d)$ eşitliklerimiz var. Bunlar $a, b, c, d$'nin görüntüleridir. Dolayısıyla $\sigma$ her iki parçada çarpımları korur. $\sigma(w)$'nin ikinci parçası $w$'dir, birinci parçası ise $a, b, c, d$ yerine $d, 1, a, a$ konan kelimedir. Bu parça $\langle a, d \rangle$ içindedir. Bu grubun en çok $8$ elemanı vardır, çünkü $a^2 = d^2 = (ad)^4 = 1$. Eleman sayısı $8$'dir, çünkü $ad$'nin mertebesi $4$'tür ve $a$, $ad$'nin bir kuvveti değildir.

*Uzunluklar.* $w$, uzunluğu en çok $n$ olan bir indirgenmiş kelime olsun. En çok $\frac12(n + 1)$ tane $a$ harfi vardır ve bunların her biri üç harf olur. Dolayısıyla $\sigma(w)$'nin en çok $n + (n + 1) = 2n + 1$ harfi vardır.

*Eşitsizlik.* Her $u \in B(n)$ için uzunluğu en çok $n$ olan bir indirgenmiş kelime seçin ve $\sigma(u) = (x_u, u)$ onun görüntüsünün elemanı olsun. $u, v \in B(n)$ için şöyle tanımlayalım:
$$ g = \sigma(u) \cdot a \, \sigma(v) \, a = (x_u, u)(v, x_v) = (x_u v, \, u x_v) . $$
Uzunluğu en çok $2(2n + 1) + 2 = 4n + 4$'tür. $g$, $x_u$ ve $x_v$'yi bilirsek $u$ ve $v$'yi de biliriz. $64$ tane $(x_u, x_v)$ ikilisi vardır. Dolayısıyla en çok $64$ tane $(u, v)$ ikilisi aynı $g$'yi verir ve $b(n)^2 \leq 64 \, b(4n + 4)$ olur.

*Sınır.* $\beta(n) = b(n)/64$ olsun. O zaman $\beta(4n + 4) \geq \beta(n)^2$. @sec:grow-opening kısmındaki tabloya göre $b(7) = 176$, dolayısıyla $\beta(7) \geq 2$. $n_0 = 7$ ve $n_{i+1} = 4n_i + 4$ olsun. O zaman $\beta(n_i) \geq 2^{2^i}$ ve $n_i + \frac43 = 4^i \cdot \frac{25}{3}$ olur. $n \geq 7$ için $n_i \leq n < n_{i+1}$ olacak şekilde $i$ seçin. O zaman $n < 4^{i+1} \cdot \frac{25}{3}$, dolayısıyla $2^i > \frac{\sqrt{3n}}{10}$ ve
$$ b(n) \geq b(n_i) \geq 2^{2^i} \geq 2^{0.17 \sqrt n} . $$
:::

::: solution exr:grow-abac
@eq:grow-parts ve @ex:grow-orders gereğince şunlar geçerlidir:
$$ \begin{aligned} abac &= (c, a)(a, d) = (ca, ad) , \\ abad &= (c, a)(1, b) = (c, ab) , \\ acad &= (d, a)(1, b) = (d, ab) . \end{aligned} $$
Bir ikilinin mertebesi, iki mertebenin en küçük ortak katıdır. $ca$, $ac$'nin tersidir, dolayısıyla mertebesi $8$'dir ve $ad$'nin mertebesi $4$'tür. Dolayısıyla $abac$'nin mertebesi $8$'dir. $c$ ve $d$'nin mertebeleri $2$, $ab$'nin mertebesi $16$'dır. Dolayısıyla $abad$ ve $acad$'nin mertebesi $16$'dır.
:::

::: solution exr:grow-linear
$s(j)$, uzunluğu $j$ olan elemanların sayısı olsun.

*Küçük bir küre.* $\frac{n}{2} < k \leq n$ olan en az $\frac{n}{2}$ tane $k$ tam sayısı vardır ve bunların $s(k)$ değerlerinin toplamı en çok $b(n) \leq Cn$'dir. Dolayısıyla bu $k$'lerden biri için $s(k) \leq 2C$ olur. Ayrıca $k > \frac{n}{2} \geq 4C^2 \geq 2C$, dolayısıyla $s(k) \leq k$.

*Sonsuz bir kelime.* $S$ kümesini sıralayın. Her $g \in G$ için $w(g)$, $g$'nin en kısa kelimeleri arasında sözlük sırasına göre ilk olanı olsun. $w(g)$'nin bir parçasının yerine, aynı elemanın aynı uzunlukta ve daha önce gelen bir kelimesi konabilseydi, $w(g)$ ilk kelime olmazdı. Dolayısıyla $w(g)$'nin her parçası yine bir $w(h)$ kelimesidir. Sonsuz sayıda $w(g)$ kelimesi vardır ve $S$ sonludur. Dolayısıyla bir $s_1$ ilk harfi sonsuz kez ortaya çıkar, bu kelimeler arasında bir $s_2$ ikinci harfi sonsuz kez ortaya çıkar ve bu böyle sürer. Bu, her sonlu parçası bir $w(h)$ kelimesi olan sonsuz bir $\xi = s_1s_2s_3 \cdots$ kelimesi verir.

*Kelime periyodik hâle gelir.* $p(j)$, $\xi$ içindeki uzunluğu $j$ olan farklı parçaların sayısı olsun. Farklı parçalar, uzunluğu $j$ olan farklı $h$ elemanlarının $w(h)$ kelimeleridir, dolayısıyla $p(k) \leq s(k) \leq k$. Her parça sağa doğru sürdürülebilir, dolayısıyla $p$ azalmayandır. $p(1) = 1$ ise $\xi$'de yalnızca bir harf vardır ve $\xi$, uzunluğu $1$ olan bir periyotla periyodiktir. $p(1) \geq 2$ ise bir $j < k$ için $p(j) = p(j + 1)$ olur, çünkü aksi hâlde $p(k) \geq k + 1$ olurdu. Bu $j$ için, uzunluğu $j$ olan her parçadan sonra gelebilecek yalnızca bir harf vardır. $\xi$'deki ilk $p(j) + 1$ yerden ikisi, uzunluğu $j$ olan aynı parçayla başlar ve $\xi$ oradan sonra aynı biçimde sürer. Dolayısıyla $\xi$, uzunluğu $l \leq p(j) \leq p(k) \leq 2C$ olan bir $v$ kelimesiyle $vvv \cdots$ biçiminde biter.

*Alt grup.* $\xi$'nin her parçası bir en kısa kelimedir, dolayısıyla $i \geq 1$ için $|v^i| = il$. Dolayısıyla $v$'nin mertebesi sonsuzdur. $Z = \langle v \rangle$ olsun ve $m$, $Zg$ yan kümelerinin sayısı olsun, ya da $m = \infty$ olsun. Köşeleri yan kümeler, ayrıtları $Zg$'den $Zgs$'ye giden ayrıtlar olan çizge bağlantılıdır. Dolayısıyla $Z$'ye olan her uzaklık için, en büyüğüne kadar, bir yan küme vardır ve en az $\min(m, \lfloor \frac{n}{2} \rfloor + 1)$ yan kümenin uzaklığı en çok $\frac{n}{2}$'dir. Bunların her birinde $|g| \leq \frac{n}{2}$ olan bir $g$ elemanı alın. $|i| \, l \leq \frac{n}{2}$ olan $v^ig$ elemanları farklı $i$'ler ve farklı yan kümeler için farklıdır ve $B(n)$ içindedir. Bu $i$'lerin sayısı $2 \lfloor \frac{n}{2l} \rfloor + 1 \geq \frac{n}{2l} \geq \frac{n}{4C}$'dir. Dolayısıyla şu geçerlidir:
$$ \frac{n}{4C} \cdot \min \Big( m, \Big\lfloor \frac{n}{2} \Big\rfloor + 1 \Big) \leq b(n) \leq Cn , $$
ve minimum en çok $4C^2$'dir. $\lfloor \frac{n}{2} \rfloor + 1 > \frac{n}{2} \geq 4C^2$ olduğundan minimum $m$'dir. Dolayısıyla $m \leq 4C^2$.

*Açıklama.* Kaynakta [@wilkievandendries1984] tek bir küre üzerine bir koşul ve indeks için başka bir sınır vardır.
:::

::: solution exr:grow-harmonic-dimension
$E_n(f)$ sayısı, $\mathcal{H}_n$ üzerindeki bir iç çarpımdan gelen bir normun karesidir, çünkü $E_n(f) = 0$ olan bir fonksiyon sabittir. $|y| \leq 2$ için $\mathcal{H}_n$ üzerindeki $f \mapsto f(y) - f(1)$ doğrusal dönüşümü, bir $u_y \in \mathcal{H}_n$ elemanıyla iç çarpımdır. $M$, elemanları $u_y(x) - u_y(1)$ olan simetrik matris olsun; bu elemanlar $u_x$ ile $u_y$'nin iç çarpımlarıdır. $\mathcal{H}_n$'den $\mathbb{R}^{B(2)}$'ye giden, koordinatları $f(y) - f(1)$ olan dönüşümün kendi eşleniğiyle çarpımı $M$'dir. Dolayısıyla $M$'nin özdeğerleri, $\sum_{|x| \leq 2}(f(x) - f(1))^2$ toplamının $E_n(f) = 1$ olan ortogonal yönlerdeki değerleridir ve en büyük özdeğer maksimumdur. $B(n)$ üzerinde tanımlı ve küre üzerinde $0$ olan bir fonksiyon, $E_n$ için $\mathcal{H}_n$'ye ortogonaldir. Dolayısıyla $u_y$, doğrusal denklemlerin iki çözümünün farkıdır: biri bütün yuvar üzerinde, öbürü küre üzerinde $0$ değerleriyle. Program her ikisini de eşlenik gradyan yöntemiyle bulur.

| | $n = 3$ | $n = 5$ | $n = 9$ |
| --- | --- | --- | --- |
| $\mathbb{Z}^2$, birinci ve ikinci | $20.34$ | $18.30$ | $16.99$ |
| $\mathbb{Z}^2$, üçüncü | $8.10$ | $2.86$ | $0.86$ |
| $H(\mathbb{Z})$, birinci ve ikinci | $232.4$ | $137.9$ | $115.4$ |
| $H(\mathbb{Z})$, üçüncü | $232.4$ | $50.9$ | $15.1$ |

Her iki grupta da iki özdeğer büyük kalır ve üçüncüsü küçülür. $\operatorname{Lip}(f) \leq 1$ olan harmonik bir $f$ fonksiyonu için bütün $n$ değerlerinde $E_n(f) \leq |S|$ olur. Bunlardan üçünün $B(2)$'ye kısıtlamaları sabitler farkıyla bağımsız olsaydı, üç özdeğer pozitif bir sınırın üstünde kalırdı. Dolayısıyla sayılar, harmonik Lipschitz fonksiyonlarının her iki grupta da sabitler farkıyla $2$ boyutlu olduğunu düşündürür. $\mathbb{Z}^2$ için bunu @ex:grow-harmonic içinde ispatladık. Bunlar $p$ ve $q$'nun bileşimleridir.
:::

::: solution exr:grow-lean-submultiplicative
$n$ üzerinde tümevarım kullanırız. Tümevarım adımı, eşitsizliği $n$ ve $1$ için alır.

```lean
example (b : ℕ → ℕ) (k : ℕ) (h0 : b 0 = 1) (h1 : b 1 = 2 * k + 1)
    (hb : ∀ m n, b (m + n) ≤ b m * b n) (n : ℕ) :
    b n ≤ (2 * k + 1) ^ n := by
  induction n with
  | zero => simp [h0]
  | succ n ih =>
    calc b (n + 1) ≤ b n * b 1 := hb n 1
      _ ≤ (2 * k + 1) ^ n * (2 * k + 1) := by
        rw [h1]
        exact Nat.mul_le_mul_right _ ih
      _ = (2 * k + 1) ^ (n + 1) := (pow_succ _ n).symm
```
:::
