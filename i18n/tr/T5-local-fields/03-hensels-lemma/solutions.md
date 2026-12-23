---
title: "Çözümler"
source: content/T5-local-fields/03-hensels-lemma/solutions.md
source_hash: "c5efcf5a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lhen-opening
1. Kökler $256$ modülünde $42, 44, 169$'dur, dolayısıyla $8$ modülünde $2$, $4$ ve $1$'dir. $0$ ve $6$ çözümleri bir kökün indirgemesi değildir.
2. $x^2$'nin katsayısı gereğince köklerin toplamı $-1$'dir ve $255 \equiv -1 \pmod{256}$'dır.
3. $2$ modülünde çözüm $1$'dir, $4$ modülünde çözümler $1$ ve $3$'tür, $8$ modülünde ise hiç çözüm yoktur, çünkü $8$ modülündeki kareler $0, 1, 4$'tür. Demek ki $x^2 - 5$'in $\mathbb{Z}_2$'de hiçbir kökü yoktur.
:::

::: answer chk:lhen-factorization
1. Sonraki basamaklar için $s, t$ ile, $126 = 1 + 5 \cdot 25$ olduğundan, $(x^2 + 7 + 25s)(x^2 + 18 + 25t)$ için $s + t \equiv -1$ ve $18s + 7t \equiv -5 \equiv 0 \pmod 5$ gerekir. Bu, $s = 2$, $t = 2$ ve $(x^2 + 57)(x^2 + 68)$ verir.
2. $x^2 - 6 \equiv (x - 1)(x + 1)$'dir. Demek ki $\rho \equiv 1 \pmod 5$ ve $\rho^2 = 6$ ile $x^2 - 6 = (x - \rho)(x + \rho)$ olur. $x^2 - 5 \equiv x^2$ için aralarında asal çarpanlara ayrılışların yalnızca bir sabit çarpanı olanları vardır ve teorem yeni bir şey vermez.
3. O zaman $g$, $\mathcal{O}$'nun bir birimidir ve $h = g^{-1}f$'dir. Bu, teorem olmadan da doğrudur.
:::

::: answer chk:lhen-ends
1. Ortadaki katsayı en büyüktür, dolayısıyla polinom çarpanlara ayrılır. Köklerin mutlak değerleri $\lvert 14/3 \rvert = \frac17$ ve $\lvert 3/7 \rvert = 7$'dir, dolayısıyla kökler farklıdır.
2. $\lvert f(0) \rvert > 1$'dir ve başka hiçbir katsayının mutlak değeri daha büyük değildir.
3. Hayır. $\lvert \frac13 \rvert_3 = 3$'tür ve uçlardaki katsayıların mutlak değerleri $1$ ve $\frac13$'tür.
:::

::: answer chk:lhen-roots
1. Dördü de. $2a - 1$ türevi her zaman bir birimdir ve $a^2 - a + 4$ her zaman çift sayıdır. $0$ ve $2$ başlangıçları, $4$ modülünde $0$ olan, çift sayı olan kökü verir. Köklerin toplamı $1$'dir, dolayısıyla $1$ ve $3$, $4$ modülünde $1$ olan kökü verir.
2. Kalan sınıfı cismi $\mathbb{F}_9$'dur, dolayısıyla $8$ tane vardır.
3. $3$ bir birim olduğundan $1 + \mathfrak{m}$'nin her elemanı bir küptür. Bir birim yalnızca $\mathbb{F}_4^\times$'teki sınıfı bir küpse bir küptür. Bu grubun mertebesi $3$'tür, dolayısıyla yalnızca $1 + \mathfrak{m}$'deki birimler küptür.
:::

::: answer chk:lhen-several
1. Determinant $2x^2 - 2y^2$'dir ve $(1, 2)$'de $-6$'dır, yani bir birimdir. İki polinomun oradaki değerleri $0$ ve $-5$'tir. Demek ki @thm:lhen-several, $\lvert J \rvert = 1$ ile uygulanır ve bulunan sıfır, $\lVert \xi - (1, 2) \rVert < 1$ olan biricik sıfırdır.
2. $(-2 + 3)^2 = 1$'dir. Demek ki iki çarpan her asal modülünde aralarında asaldır ve $\mathbb{Z}_5$ üzerinde tek bir biçimde yükselirler.
3. Hata $c$ ve resültant $2$'dir. Koşul $\lvert c \rvert < \frac14$'tür, dolayısıyla $c \in 8\mathbb{Z}_2$ olur.
:::

::: answer chk:lhen-congruences
1. $3$ modülünde $(0, \pm1)$ ve $(\pm1, 0)$ olmak üzere $4$ sıfır vardır ve hepsi pürüzsüzdür. Demek ki sayılar $4$, $12$ ve $36$'dır.
2. $4 \mid x^2 - 2y^2$'den $x$'in çift olduğunu, sonra $4 \mid 2y^2$ olduğunu elde ederiz ve $y$ çifttir. @prop:lhen-compactness gereğince denklemin yalnızca $(0, 0)$ sıfırı vardır, dolayısıyla $2$, $\mathbb{Q}_2$'de bir kare değildir.
3. $2x$ türevi her sıfırda $2$ modülünde $0$'dır, dolayısıyla hiçbir sıfır pürüzsüz değildir.
:::

::: answer chk:lhen-henselian
1. Evet. Maksimal ideal $0$'dır ve indirgeme hiçbir şeyi değiştirmez.
2. $x^2 - 17$ ve $a = 1$ alın. O zaman $\lvert -16 \rvert_2 = \frac1{16} < \frac14 = \lvert 2 \rvert_2^2$'dir, ama $17$, $\mathbb{Q}$'da bir kare değildir.
3. $\mathbb{F}_7^\times$'teki kareler $1, 2, 4$'tür. Demek ki $A$, $2$'nin ve $15 \equiv 1$'in bir karekökünü içerir, $3$'ün ise hiçbir karekökünü içermez.
:::

::: answer chk:lhen-computing
1. $2^{10} = 1024 \geq 1000$ gerekir, dolayısıyla $10$ adım. Adım adım ilerleyen ispat $999$ adım gerektirir.
2. Polinom indirgenemezdir. $\mathbb{Z}$ üzerindeki bir çarpanın derecesi, $2, 3$ sayılarından bazılarının toplamıdır ve aynı zamanda $1, 4$ sayılarından bazılarının toplamıdır. Yalnızca $0$ ve $5$ her iki koşulu da sağlar.
3. $5$ modülünde polinom $x^4 - 1 = (x - 1)(x + 1)(x - 2)(x + 2)$'dir. $(x - 1)(x - 2) \equiv x^2 + 2x + 2$ ve $(x + 1)(x + 2) \equiv x^2 - 2x + 2$ çarpımları $\mathbb{Z}$ üzerindeki çarpanlardır.
:::

## Alıştırmalar

::: solution exr:lhen-root-minus-one
$5^2 = 25 = -1 + 2 \cdot 13$'tür. $x = 5 + 13s$ ile $13^2$ modülündeki koşul $2 + 10s \equiv 0 \pmod{13}$'tür, dolayısıyla $s = 5$ ve $x = 70$ olur. Sonraki adımda $70^2 + 1 = 4901 = 29 \cdot 13^2$'dir ve $29 + 140s \equiv 0 \pmod{13}$, $s = 1$ ve $x = 239$ verir. Şimdi $239^2 + 1 = 57122 = 2 \cdot 13^4$'tür, dolayısıyla sonraki basamak $0$'dır. Bir kök şudur:
$$ 5 + 5 \cdot 13 + 1 \cdot 13^2 + 0 \cdot 13^3 + \cdots . $$
Öteki, onun negatifidir: $13^4$ modülünde $28561 - 239 = 28322 = 8 + 7 \cdot 13 + 11 \cdot 13^2 + 12 \cdot 13^3$.
:::

::: solution exr:lhen-cubes-seven
$7$ sayısı bir küp değildir, çünkü $1$ mertebesi $3$'e bölünmez. Bir $u$ birimi ancak ve ancak $\mathbb{F}_7^\times$'teki sınıfı bir küpse bir küptür, çünkü $x^3 - \bar u$'nun kökleri basittir. Oradaki küpler $\pm1$'dir. Demek ki $6 \equiv -1$ ve $8 = 2^3$ küptür, $2$ ise değildir.
:::

::: solution exr:lhen-factor-three
$3$ modülünde polinom $x^3 - x = x(x - 1)(x + 1)$'dir. Çarpanlar aralarında asaldır. Her sınıfta $27$ modülündeki kökleri arıyoruz. $0, 3, 6$'daki değerler $6, 30, 216$'dır ve $216 = 8 \cdot 27$'dir, dolayısıyla $6$, $27$ modülünde bir köktür. Aynı biçimde $25$ ve $23$'ü buluruz. Toplam, olması gerektiği gibi, $54 \equiv 0$'dır ve şu geçerlidir:
$$ x^3 - x + 6 \equiv (x - 6)(x - 25)(x - 23) \equiv (x - 6)(x + 2)(x + 4) \pmod{27} . $$
:::

::: solution exr:lhen-no-simple-root
$f(x) = x^2 - 17$ alın. $2$ modülünde bu, $(x + 1)^2$'dir. $\mathbb{Q}$ üzerinde indirgenemezdir ve $\lvert 17 - 1 \rvert_2 < \lvert 2 \rvert_2^2$ olduğundan (@prop:lhen-powers) $\mathbb{Z}_2$'de bir kökü vardır.
:::

::: solution exr:lhen-artin-schreier
$\mathbb{Q}_2$'deki bir kök $\mathbb{Z}_2$'dedir, çünkü polinom moniktir ve katsayıları $\mathbb{Z}_2$'dedir. Her $x \in \mathbb{Z}_2$ için $x^2 + x$ sayısı çifttir. Demek ki bir kök $a$'yı çift olmaya zorlar. $a$ çiftse indirgeme, iki basit kökü olan $x(x + 1)$'dir ve ikisi de yükselir.

Polinomun ancak ve ancak $1 - 4a$ diskriminantı bir kareyse bir kökü vardır. Demek ki $1 - 4a$ biçimindeki bir birim ancak ve ancak $a$ çiftse, yani birim $8$ modülünde $1$ ise bir karedir. $4$ modülünde $3$ olan birimler $4$ modülünde kare değildir. Bu, $\mathbb{Z}_2$'nin birimleri arasındaki kareleri $2$'ye bölmeden verir.
:::

::: solution exr:lhen-not-integral
$g(y) = y^nf(1/y)/a_0 = y^n + \frac{a_1}{a_0}y^{n - 1} + \dots + \frac{a_{n - 1}}{a_0}y + \frac1{a_0}$ olsun. İndirgenemezdir, çünkü $g(y)$'nin bir çarpanlara ayrılışı $f(x)$'in bir çarpanlara ayrılışını verir. Sabit terimi $p\mathbb{Z}_p$'dedir. @cor:lhen-ends sonucunun 2. maddesi gereğince $g(y) \in \mathbb{Z}_p[y]$'dir. $h_1(0) \neq 0$ ve $r \geq 1$ ile $\bar g = y^rh_1$ yazın. $r < n$ ise @thm:lhen-factorization, derecesi $r$ olan bir çarpan verir. Demek ki $\bar g = y^n$'dir ve $1 \leq i \leq n - 1$ için $\lvert a_i/a_0 \rvert < 1$ olur.

$g(y) = y^3 + p^2y^2 + p^3y + p^4$ ile $f(x) = x^3 + p^{-1}x^2 + p^{-2}x + p^{-4}$ bir örnektir. Derecesi $3$ olan ve kökü olmayan bir polinom indirgenemezdir. $g(y) = 0$ olsun ve $s$, $y \in \mathbb{Q}_p$'nin mertebesi olsun. Dört terimin mertebeleri $3s$, $2 + 2s$, $3 + s$ ve $4$'tür. $s \leq 1$ için birincisi, $s \geq 2$ için sonuncusu ötekilerin hepsinden küçüktür. Demek ki toplam $0$ değildir.
:::

::: solution exr:lhen-quartic-every-prime
$\mathbb{Q}$ üzerinde, $(x + 1)^4 + 1 = x^4 + 4x^3 + 6x^2 + 4x + 2$ için $2$'de Eisenstein ölçütünü kullanın. $2$ modülünde $x^4 + 1 = (x^2 + 1)^2$'dir. $p$ tek sayı olsun. $-1$ ve $2$'nin ikisi de $p$ modülünde kare değilse çarpımları $-2$ bir karedir. Demek ki $r^2 = -1$, $2$ ya da $-2$ olan bir $r$ vardır ve üç durumda sırasıyla şu geçerlidir:
$$ x^4 + 1 = (x^2 + r)(x^2 - r) , \quad (x^2 + rx + 1)(x^2 - rx + 1) , \quad (x^2 + rx - 1)(x^2 - rx - 1) . $$
:::

::: solution exr:lhen-hyperbola
$p$ modülünde denklem, $2p - 1$ sıfırı olan $xy = 0$'dır. Türevler $y$ ve $x$'tir, dolayısıyla $(0, 0)$ dışındaki bütün sıfırlar pürüzsüzdür. $n \geq 2$ için $(0, 0)$'ın üstünde hiçbir sıfır yoktur, çünkü o zaman $xy$, $p^2$'ye bölünür, $p$ ise bölünmez. Demek ki @prop:lhen-smooth gereğince $p^n$ modülünde $2(p - 1)p^{n - 1}$ sıfır vardır. Kural $(0, 0)$'da geçersizdir; onun üstünde $p$ değil, $0$ sıfır vardır.
:::

::: solution exr:lhen-roots-power-series
Bunlar $\mathbb{F}_q^\times$'in elemanlarıdır. $n = p^rm$ ve $p \nmid m$ ile $\zeta^n = 1$ olsun. O zaman $(\zeta^m - 1)^{p^r} = \zeta^n - 1 = 0$'dır, dolayısıyla $\zeta^m = 1$ olur. @prop:lhen-roots-of-unity gereğince mertebesi $p$ ile aralarında asal olan tam olarak $q - 1$ birim kök vardır. $q - 1$ sabit böyle köklerdir.
:::

::: solution exr:lhen-accuracy
1. @prop:lhen-newton gereğince $\lvert \xi - a \rvert = \lvert f(a) \rvert/\lvert 2a \rvert = \lvert 2a \rvert\,t$'dir. Bu, $n = 0$ için iddiadır. Adım, $u = \xi^2$ ile $a_{n + 1} = \frac12(a_n + u/a_n)$'dir, dolayısıyla şu geçerlidir:
$$ a_{n + 1} - \xi = \frac{(a_n - \xi)^2}{2a_n} . $$
$\lvert a_n - a \rvert < \lvert 2a \rvert \leq \lvert a \rvert$'dır, dolayısıyla $\lvert a_n \rvert = \lvert a \rvert$ olur. Tümevarımla $\lvert \xi - a_{n + 1} \rvert = \lvert 2a \rvert^2t^{2^{n + 1}}/\lvert 2a \rvert$ olur.
2. Burada $f(3) = 7$ ve $f'(3) = 6$'dır, dolayısıyla $t = \frac17$ ve $\lvert \xi - a_n \rvert = 7^{-2^n}$ olur. $2^n \geq 100$ gerekir, dolayısıyla $7$ adım. Bunlar tam olarak $128$ basamak verir. Birinci adım, $(\frac{11}6)^2 - 2 = \frac{49}{36}$ ile, $\frac{11}6$ verir.
:::

::: solution exr:lhen-selmer-small
*$2$ asalı.* $y = 0$, $z = 1$ koyun. $3x^3 + 5 = 0$ denkleminin $2$ modülünde $1$ basit kökü vardır.

*$5$ asalı.* $z = 0$, $y = 1$ koyun. $5$ modülünde $3x^3 + 4 = 0$ denkleminin $3$ kökü vardır, çünkü $3 \cdot 27 + 4 = 85$'tir. $9 \cdot 9$ türevi $5$ modülünde $0$ değildir.

*$3$ asalı.* $x = 0$, $z = 1$ koyun. $f(y) = 4y^3 + 5$ ve $a = 7$ için $f(7) = 1377 = 3^4 \cdot 17$ ve $f'(7) = 12 \cdot 49$'dur. Demek ki $\lvert f(7) \rvert_3 = 3^{-4} < 3^{-2} = \lvert f'(7) \rvert_3^2$ olur ve @prop:lhen-newton bir kök verir.

Denklemin $z = 0$ ve $x^3 = -\frac43y^3$ olan gerçek sıfırı da vardır. Selmer, denklemin $(0, 0, 0)$'dan başka rasyonel sıfırı olmadığını ispatladı [@selmer1951].
:::

::: solution exr:lhen-selmer-large
@prop:lhen-smooth gereğince $p$ modülünde $(0, 0, 0)$'dan başka bir sıfır bulmak yeterlidir. Orada $x \neq 0$ ise $9x^2$ türevi $0$ değildir; $y$ ve $z$ benzerdir.

$p \equiv 2 \pmod 3$ ise $3$, $p - 1$ ile aralarında asaldır ve $\mathbb{F}_p$'nin her elemanı bir küptür. $y = 1$, $z = 0$ ve $x^3 = -\frac43$ alın.

$p \equiv 1 \pmod 3$ ve $n = \frac{p - 1}3$ olsun. $3, 4, 5$ katsayılarından ikisinin, diyelim $a$ ve $b$'nin, $C_0$'ın aynı yan kümesinde olduğunu varsayalım. O zaman $-1 = (-1)^3$ olduğundan $-b/a$ bir küptür. Demek ki $ax^3 + b = 0$'ın bir çözümü vardır; üçüncü koordinat $0$'dır.

Şimdi üç katsayı farklı yan kümelerde olsun. $u + v + w = 0$ olan $u \in C_0$, $v \in C_1$ ve $w \in C_2$ gerekir. O zaman her terim katsayı çarpı bir küp biçimindedir. $u$'ya bölüyor ve $-1 \in C_0$'ı kullanıyoruz. Demek ki $v + 1 \in C_2$ olan bir $v \in C_1$ gerekir.

$N_{ij}$, indisler $3$ modülünde olmak üzere, $v + 1 \in C_j$ olan $v \in C_i$'lerin sayısı olsun. $v \mapsto -1 - v$ dönüşümü $N_{ij} = N_{ji}$ verir. $1 + \frac1v = \frac{v + 1}v$ olduğundan $v \mapsto 1/v$ dönüşümü $N_{ij} = N_{-i, j - i}$ verir. Demek ki şu geçerlidir:
$$ N_{11} = N_{20} = N_{02} , \qquad N_{10} = N_{01} . $$
$v = -1$ dışarıda kaldığından $N_{0j}$'nin $j$ üzerinden toplamı $n - 1$'dir; $N_{1j}$'nin toplamı ise $n$'dir. Demek ki şu geçerlidir:
$$ N_{12} = n - N_{01} - N_{02} = N_{00} + 1 \geq 1 . $$
:::

::: solution exr:lhen-factor-digits
$G = g - g^*$ ve $H = h - h^*$ koyun. $g$ ve $g^*$'ın dereceleri eşittir, dolayısıyla $\deg G < \deg g$ olur. Şu geçerlidir:
$$ f - f^* = gH + h^*G . $$
$c$, $G$ ya da $H$'nin mutlak değeri en büyük olan bir katsayısı olsun. $c = 0$ durumu aşikârdır. Eşitlik $\lVert f - f^* \rVert \leq \lvert c \rvert$ verir. Eşitsizliğin kesin olduğunu varsayalım. $c$'ye bölüyor ve indirgiyoruz. $G/c$ ve $H/c$'nin, ikisi birden $0$ olmayan indirgemeleri için $G_1, H_1 \in k[x]$ ile $\bar gH_1 = -\bar hG_1$ elde ederiz. $\bar g$ ve $\bar h$ aralarında asal olduğundan $\bar g$, $G_1$'i böler. Derece gereğince $G_1 = 0$ ve sonra $H_1 = 0$ olur, bu ise bir çelişkidir.

Demek ki $\pi^m$ modülünde $f$, iki çarpanın da katsayılarının $m$ basamağının hepsini belirler. Daha fazlasını belirlemez, çünkü $g$'nin sonraki basamaktaki bir değişikliği $f$'yi yalnızca sonraki basamakta değiştirir.
:::

::: solution exr:lhen-liouville
$f(x) \in \mathbb{Z}[x]$ sıfırdan farklı, derecesi $d$ ve $f(\xi) = 0$ olsun ve $C$, katsayılarının mutlak değerlerinin toplamı olsun. $s_N$ tam sayıları farklıdır, dolayısıyla büyük $N$ için $f(s_N) \neq 0$'dır. $\mathbb{Z}_p$'de $s_N - \xi$ sayısı $f(s_N) - f(\xi) = f(s_N)$'yi böler. Demek ki $p^{(N + 1)!}$, $f(s_N)$'yi böler ve $\mathbb{R}$'nin alışılmış mutlak değeriyle şu geçerlidir:
$$ p^{(N + 1)!} \leq \lvert f(s_N) \rvert \leq C s_N^d \leq C(2p^{N!})^d $$
Demek ki $(N + 1)! - dN! = N!\,(N + 1 - d)$ sınırlıdır, bu ise yanlıştır.
:::

::: solution exr:lhen-algebraic-series
1. $\mathbb{Q}((t))$'nin $\mathbb{Q}(t)$ üzerinde cebirsel olan elemanları, $t \in K_0$ olan bir $K_0$ cismi oluşturur. $A$ halkası onun değerleme halkasıdır; değer grubu $\mathbb{Q}((t))$'ninkidir ve kalan sınıfı cismi $\mathbb{Q} \subset A$'dır. $f(x) \in A[x]$ monik olsun ve $t$ modülünde basit bir kökü olsun. Bu kök tam olan $\mathbb{Q}[[t]]$ halkasındaki bir köke yükselir. O kök $K_0$ üzerinde cebirseldir, dolayısıyla $\mathbb{Q}(t)$ üzerinde cebirseldir ve $A$'dadır.
2. $x^2 - (1 + t)$ polinomunun $t$ modülünde $1$ basit kökü vardır, dolayısıyla $A$'da bir kökü vardır. $e(t)$'nin cebirsel olduğunu ve $\mathbb{Q}(t)$ üzerindeki minimal polinomunun $x^d + c_{d - 1}x^{d - 1} + \dots + c_0$ olduğunu varsayalım. $x = e(t)$ koyuyor ve $e' = e$ ile türev alıyoruz. Sonra denklemin kendisinin $d$ katını çıkarıyoruz. Bu, şunu verir:
$$ \sum_{i < d} \bigl( c_i' + (i - d)c_i \bigr)e^i = 0 . $$
$d$ derecesi minimaldir, dolayısıyla bütün katsayılar $0$'dır ve $c_0' = dc_0$ olur. $e \neq 0$ olduğundan burada $c_0 \neq 0$'dır. İki polinomun bir oranı için, payın ve paydanın dereceleri farkı türevde fonksiyondakinden küçüktür ya da türev $0$'dır. Demek ki $c_0' = dc_0$ olanaksızdır.
3. $t$'nin polinomları $A$'dadır ve $e(t)$'nin kısmi toplamları $e(t) \notin A$'ya yakınsar. İkinci ispat @prop:lhen-algebraic önermesindeki gibidir: $\mathbb{Q}(t)$ sayılabilirdir, dolayısıyla $A$ sayılabilirdir. $\mathbb{Q}[[t]]$ halkası sayılabilir değildir ve $A$ onda yoğundur.
:::

::: solution exr:lhen-near-polynomials
*Tam katsayılara indirgeme.* $f(x)$'in her $a_i$ katsayısı için $p^{r(n - i)}a_i \in \mathbb{Z}_p$ olan bir $r \geq 0$ seçin. $\lVert f - g \rVert \leq 1$ için bu, $g(x)$ için de geçerlidir. $p^{rn}f(x/p^r)$ ve $p^{rn}g(x/p^r)$ polinomlarının kökleri, eski köklerin $p^r$ ile çarpılmış hâlleridir ve bu iki polinomun uzaklığı en çok $\lVert f - g \rVert$'dir. Bu yüzden $f, g \in \mathbb{Z}_p[x]$ alalım. O zaman $\mathbb{Q}_p$'deki bütün kökler $\mathbb{Z}_p$'dedir.

*Köklerin yakınında.* $\xi_1, \dots, \xi_s$, $f(x)$'in $\mathbb{Z}_p$'deki kökleri ve $B_i$, $\lvert x - \xi_i \rvert < \lvert f'(\xi_i) \rvert$ diski olsun. @prop:lhen-newton gereğince $\xi_i$, $f(x)$'in $B_i$'deki biricik köküdür. Kesişen iki disk iç içedir, dolayısıyla $B_i$'ler ayrıktır. $\delta$, $\lvert f'(\xi_i) \rvert$'lerin en küçüğü ya da $s = 0$ ise $1$ olsun ve $\lVert f - g \rVert < \delta^2$ olsun. O zaman $\lvert g'(\xi_i) \rvert = \lvert f'(\xi_i) \rvert \geq \delta$ ve $\lvert g(\xi_i) \rvert < \delta^2$ olur. Demek ki $g(x)$'in $B_i$'de tam olarak bir kökü vardır.

*Köklerden uzakta.* $B_i$ diskleri çıkarılmış $\mathbb{Z}_p$ kümesi kapalıdır, dolayısıyla kompakttır. Boşsa ispat biter. Aksi hâlde $\lvert f(x) \rvert$'in bu küme üzerinde bir $\mu > 0$ minimumu vardır. $\lVert f - g \rVert < \mu$ için $g(x)$ polinomunun orada hiçbir kökü yoktur. Demek ki $\varepsilon = \min(\delta^2, \mu)$ yeterlidir.

$x^2$ polinomunun yalnız bir kökü vardır. Onun yakınında $x^2 - p^{2r}$'nin iki kökü vardır, $x^2 - p^{2r + 1}$'in ise hiç kökü yoktur.
:::

::: solution exr:lhen-no-compactness
1. $a \in C_m$ olup olmaması yalnızca $t$ modülünde $a$'ya bağlıdır. Demek ki $C_m$ ve tümleyeni sınıfların birleşimleridir ve ikisi de açıktır. Bütün $m$'ler için $\geq m$ olan hiçbir tam sayı yoktur, dolayısıyla kesişim boştur. Demek ki $\mathcal{O}$ kompakt değildir. İspattaki $Z_m$ kümeleri yine kapalıdır, boş değildir ve iç içedir, ama $t^m$ modülünde sonsuz sayıda sınıf vardır ve son adım geçersizdir.
2. $f$ ve $f'$ polinomları $\mathbb{Q}((t))$ üzerinde aralarında asaldır. Bir ortak paydayla çarptıktan sonra, $uf + vf' = c$ olan $u, v \in \mathcal{O}[x]$ ve sıfırdan farklı bir $c \in \mathcal{O}$ vardır. $\lvert t \rvert^m < \lvert c \rvert^2$ olan bir $m$ ve $\lvert f(a) \rvert \leq \lvert t \rvert^m$ olan bir $a \in \mathcal{O}$ seçin. O zaman $\lvert u(a)f(a) \rvert < \lvert c \rvert$'dir, dolayısıyla $\lvert f'(a) \rvert \geq \lvert v(a)f'(a) \rvert = \lvert c \rvert$ olur. Şimdi $\lvert f(a) \rvert < \lvert c \rvert^2 \leq \lvert f'(a) \rvert^2$'dir ve @prop:lhen-newton bir kök verir.
:::

::: solution exr:lhen-two-absolute-values
$K$'nin ayrılabilir kapalı olmadığını varsayalım. O zaman derecesi $n \geq 2$ olan monik, indirgenemez, ayrılabilir bir $g(x) \in K[x]$ vardır. $K$ cismi, aşikâr olmayan bir mutlak değeri olduğundan sonsuzdur. Farklı $c_i \in K$ ile $h(x) = (x - c_1) \cdots (x - c_n)$ olsun. Zayıf yaklaşımı (@thm:labs-weak-approximation) her katsayıya uyguluyoruz. Her $\varepsilon > 0$ için, derecesi $n$ olan ve şunları sağlayan monik bir $f(x) \in K[x]$ vardır:
$$ \lVert f - g \rVert_1 < \varepsilon , \qquad \lVert f - h \rVert_2 < \varepsilon . $$

*İkinci mutlak değer.* @exr:lhen-near-polynomials alıştırmasındaki gibi, uygun bir $b \in K^\times$ ile $x$ yerine $x/b$ koyuyor ve $h, f$'nin katsayılarının $\mathcal{O}_2$'de olduğunu varsayıyoruz. $h(c_1) = 0 \neq h'(c_1)$'dir. $\varepsilon$ küçükse $\lvert f'(c_1) \rvert_2 = \lvert h'(c_1) \rvert_2$ ve $\lvert f(c_1) \rvert_2 < \lvert f'(c_1) \rvert_2^2$ olur. @thm:lhen-henselian teoreminin 3. maddesi gereğince $f(x)$'in bir $\eta \in K$ kökü vardır.

*Birinci mutlak değer.* Yine $g, f$'nin katsayılarının $\mathcal{O}_1$'de olduğunu varsayabiliriz. $f(x)$ monik olduğundan $\eta \in \mathcal{O}_1$ ve $\lvert g(\eta) \rvert_1 = \lvert (g - f)(\eta) \rvert_1 < \varepsilon$ olur. @exr:lhen-no-compactness alıştırmasındaki gibi $u, v \in \mathcal{O}_1[x]$ ile bir $ug + vg' = c \neq 0$ eşitliği vardır. $\varepsilon \leq \lvert c \rvert_1^2$ için bu, $\lvert g(\eta) \rvert_1 < \lvert g'(\eta) \rvert_1^2$ verir. Demek ki @thm:lhen-henselian teoreminin 3. maddesi gereğince $g(x)$'in $K$'de bir kökü vardır. Oysa $g(x)$ indirgenemezdir ve derecesi en az $2$'dir, bu ise bir çelişkidir.

$\mathbb{Q}_p$ cismi ayrılabilir kapalı değildir, çünkü $x^2 - p$ indirgenemezdir. Demek ki $\mathbb{Q}_p$'yi tam yapan, aşikâr olmayan ve Arşimetçi olmayan mutlak değer, denklik farkıyla, yalnızca $p$-adik mutlak değerdir. Arşimetçi olanı da olanaksızdır. @thm:labs-archimedean gereğince cisim $\mathbb{R}$'ye ya da $\mathbb{C}$'ye izomorf olurdu. Birincisinde $1 - 4p$'nin karekökü yoktur, ikincisinde $x^2 - p$'nin bir kökü vardır. Schmidt teoremi tam cisimler için ispatladı [@schmidt1933].
:::

::: solution exr:lhen-compute-degree-twelve
$3$, $5$ ve $7$ modüllerinde indirgemenin çok katlı bir çarpanı vardır. $11$ modülünde yoktur ve indirgeme, dereceleri $1, 2, 2, 3, 4$ olan $5$ indirgenemez çarpanın çarpımıdır:
$$ (x + 6)(x^2 + 4x + 8)(x^2 + x + 4)(x^3 - x + 3)(x^4 + x^2 + x + 2) . $$
Burada $M = 30$'dur, dolayısıyla $\mathbb{Z}$ üzerindeki çarpanların bütün katsayıları $32^{12} = 2^{60}$'tan küçüktür. $11^n > 2^{61}$ gerekir ve $n = 18$ böyle ilk $n$'dir. Yükseltilmiş çarpanları birer birer test ediyoruz. Son ikisinin yükseltmeleri yine $x^3 - x + 3$ ve $x^4 + x^2 + x + 2$'dir ve ikisi de polinomu böler. İlk üç yükseltmenin $18$ ya da daha çok basamaklı katsayıları vardır. Örneğin birincisi şudur:
$$ x - 681982148453077202 , $$
ve sabit terimi $30$'u bölmez. Demek ki üçünün hiçbiri $\mathbb{Z}$ üzerinde bir çarpan değildir. Çarpımlarının bir has çarpanı olsaydı üçünden biri ya da öteki ikisinin çarpımı bir çarpan olurdu. Her iki durumda da üçünden biri bölerdi. Demek ki $5$ test yeterlidir ve üçüncü çarpan bölüm polinomudur:
$$ (x^3 - x + 3)(x^4 + x^2 + x + 2)(x^5 + 2x^3 - x^2 + 5) . $$
:::

::: solution exr:lhen-lean-simple-root
Mathlib'in `hensels_lemma` teoremi, $\mathbb{Z}_p$ için @prop:lhen-newton önermesidir. Burada `Polynomial.eval` olan `Polynomial.aeval`'dan söz eder.

```lean
import Mathlib.NumberTheory.Padics.Hensel

open Polynomial

theorem simple_root_lifts (p : ℕ) [Fact p.Prime] (f : Polynomial ℤ_[p]) (a : ℤ_[p])
    (h0 : ‖f.eval a‖ < 1) (h1 : ‖f.derivative.eval a‖ = 1) :
    ∃ z : ℤ_[p], f.eval z = 0 ∧ ‖z - a‖ < 1 := by
  have h : ‖f.aeval a‖ < ‖f.derivative.aeval a‖ ^ 2 := by
    simpa [Polynomial.coe_aeval_eq_eval, h1] using h0
  obtain ⟨z, hz, hza, -⟩ := hensels_lemma h
  refine ⟨z, ?_, ?_⟩
  · simpa [Polynomial.coe_aeval_eq_eval] using hz
  · simpa [Polynomial.coe_aeval_eq_eval, h1] using hza
```
:::
