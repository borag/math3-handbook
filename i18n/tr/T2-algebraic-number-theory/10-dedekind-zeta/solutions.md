---
title: "Çözümler"
source: content/T2-algebraic-number-theory/10-dedekind-zeta/solutions.md
source_hash: "8a9a326e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dzet-opening
1. $x^2 + y^2 \leq 10$ diskinin $37$ noktası vardır, dolayısıyla $I(10) = 36/4 = 9$'dur. Öteki sayım, $d = 1, 3, 5, 7, 9$'dan, $10 - 3 + 2 - 1 + 1 = 9$'dur.
2. Değer $\frac{2\pi}{2\sqrt8} = 1.11\ldots$'dir. Karakter $1, 3, 5, 7$'de $1, 1, -1, -1$'dir, dolayısıyla seri $1 + \frac13 - \frac15 - \frac17 + \frac19 + \frac1{11} - \cdots$'dir.
3. Değerlerden $0$ olmayanlar sırayla $1$ ve $-1$'dir. Demek ki ardışık değerlerin herhangi bir toplamı $-1$, $0$ ya da $1$'dir.
:::

::: answer chk:dzet-series
1. Katsayıların toplamları sınırlı olduğundan $s > 0$ için yakınsar. $s \leq 0$ için terimler $0$'a yakınsamaz. $s > 1$ için mutlak yakınsar.
2. $A(m) = 2\lfloor m/2\rfloor$'nin $m$'den farkı en çok $1$'dir. Demek ki $c = 1$ ve $b = 0$'dır. Fonksiyon $\sum 2(2k)^{-s} = 2^{1-s}\zeta(s)$'dir.
3. $m^{-s}$'nin katsayısı, $m$'nin pozitif bölenlerinin sayısıdır.
:::

::: answer chk:dzet-counting
1. $(\lfloor t\rfloor + 1)^2$ nokta vardır. Bu sayı $t^2$ ile $(t + 1)^2 = t^2 + 2t + 1 \leq t^2 + 3t$ arasındadır. Demek ki $C = 3$ yeterlidir.
2. $\Lambda$'nın eş hacmi $2$'dir ve ana terim $\frac{\pi}{2}t^2$'dir.
3. $k = \lfloor t\rfloor \geq 1$'de ve $t/k \leq 2$'de. Küçük $t$ için tek bir hücre bile fazla olabilir.
:::

::: answer chk:dzet-ideals
1. Burada $d_K = -20$ ve $w_K = 2$'dir, dolayısıyla $\kappa_K = \pi/\sqrt{20} = 0.702\ldots$'dir. $h_K = 2$ ile yaklaşık $1405$ ideal bekleriz ve bunların yaklaşık yarısı esastır.
2. $\varepsilon = (1 + \sqrt5)/2$ ile $F$ kümesi $1 \leq \lvert x_1/x_2\rvert < \varepsilon^2 = (3 + \sqrt5)/2$ ve $x_2 \neq 0$ ile verilir.
3. Her esas idealin $F$'de tam olarak $w_K$ üreteci vardır, dolayısıyla kafes noktaları her ideali $w_K$ kez sayar.
:::

::: answer chk:dzet-formula
1. $\mathbb{Q}(i)$ için $\frac{2\pi}{4 \cdot 2} = \frac{\pi}{4}$'tür. $\mathbb{Q}(\sqrt2)$ için $\frac{2\log(1 + \sqrt2)}{\sqrt8} = 0.623\ldots$'tür.
2. Çarpanlar $(1 - 2^{-s})^{-1}$, $(1 - 9^{-s})^{-1}$ ve $(1 - 5^{-s})^{-2}$'dir.
3. Rezidü $\frac{8 \cdot 0.525\ldots}{2 \cdot 7} = 0.300\ldots$'dür. $K$'nin üç gömmesinin hepsi gerçektir. $(2\pi)^{r_2}$ çarpanı karmaşık koordinatların açılarından gelir ve burada hiç yoktur.
:::

::: answer chk:dzet-l-functions
1. $2$ sayısı $(\mathbb{Z}/5\mathbb{Z})^\times$'i üretir, dolayısıyla $\chi(2)$, $1, i, -1, -i$'den biridir. Birincinin kondüktörü $1$, ötekilerin $5$'tir.
2. $3$'ten, $1$ karakteri ve $\chi_{-3}$'ün ardında durduğu karakter gelir. $5$'ten, $5$ modülündeki her karakter için bir tane olmak üzere, dört karakter gelir.
3. $\zeta_K(s) = \zeta(s)L(s, \chi_{-4})L(s, \chi_8)L(s, \chi_{-8})$'dir. $3$'ün $8$ modülündeki mertebesi $2$'dir, dolayısıyla çarpanı $(1 - 9^{-s})^{-2}$'dir. $17 \equiv 1$ için $(1 - 17^{-s})^{-4}$'tür.
:::

::: answer chk:dzet-quadratic
1. Karakter $1, 2, 4, 8$'de $1$'dir ve bunların toplamı $15$'tir; $7, 11, 13, 14$'te $-1$'dir ve bunların toplamı $45$'tir. Demek ki $h = 30/15 = 2$'dir.
2. $\omega = e(1/3)$ ile $G(1) = \omega - \omega^2 = i\sqrt3$, $G(2) = \omega^2 - \omega = -i\sqrt3$ ve $G(3) = 1 - 1 = 0$ olur.
3. $L(1, \chi_8) = \frac{2\log(1 + \sqrt2)}{\sqrt8} = 0.623\ldots$'tür ve seri $1 - \frac13 - \frac15 + \frac17 + \cdots$'dir.
:::

::: answer chk:dzet-density
1. Bunlar, $10$ modülünde $10$ ile aralarında asal olan dört sınıftan $1$ ve $9$ sınıflarıdır. Yoğunluk $\frac12$'dir ve bu asallar $\mathbb{Q}(\sqrt5)$'te parçalanır.
2. Cismin derecesi $4$'tür ve cisim Galois'dır, dolayısıyla yoğunluk $\frac14$'tür. Koşullar $p \equiv \pm1 \pmod 8$ ve $p \equiv \pm1 \pmod{12}$, yani $p \equiv \pm1 \pmod{24}$'tür.
3. Bunlar, derecesi $6$ olan Galois kapanışında tam parçalanan asallardır. Yoğunluk $\frac16$'dır.
:::

::: answer chk:dzet-functional-equation
1. $r_1 + r_2 = 1$ olduğunda. Bunlar $\mathbb{Q}$ ve sanal kuadratik cisimlerdir. $\mathbb{Q}(i)$ için değer $-\frac14$'tür.
2. $a = 1, 2, 3, 4$ için $\frac{a^2}{25} - \frac a5$ sayıları $-\frac{4}{25}, -\frac{6}{25}, -\frac{6}{25}, -\frac{4}{25}$'tir ve $\chi_5(a)$, $1, -1, -1, 1$'dir. Toplam $\frac{12 - 8}{25}$'tir. $\frac16$ sabiti düşer.
3. $h\log\varepsilon$'dan söz eder. $\varepsilon$ büyük olduğunda bu çarpım $h = 1$ ile büyük olabilir.
:::

## Alıştırmalar

::: solution exr:dzet-gauss-ten
@eq:dzet-gauss-coefficients gereğince bunlar $1, 1, 0, 1, 2, 0, 0, 1, 1, 2$'dir. $1, 2, 4, 5, 8, 9, 10$ normları için idealler $(1)$, $(1 + i)$, $(2)$, $(2 \pm i)$, $(2 + 2i)$, $(3)$ ve $(3 \pm i)$'dir.
:::

::: solution exr:dzet-eisenstein
Burada $r_1 = 0$, $r_2 = 1$, $h_K = R_K = 1$, $w_K = 6$ ve $d_K = -3$'tür. Rezidü $\frac{2\pi}{6\sqrt3} = \frac{\pi}{3\sqrt3} = 0.604\ldots$'tür.
:::

::: solution exr:dzet-minus-seven
$7$ modülündeki kareler $1, 2, 4$'tür ve toplamları $7$'dir; öteki $3, 5, 6$ sınıflarının toplamı $14$'tür. Demek ki $h(-7) = -\frac{7 - 14}{7} = 1$'dir.
:::

::: solution exr:dzet-euler-five
Tam sayılar halkası $\mathbb{Z}[\sqrt[3]2]$'dir. $5$ modülünde $x^3 - 2 = (x - 3)(x^2 + 3x + 4)$'tür ve ikinci çarpanın diskriminantı, kare olmayan $-7 \equiv 3$'tür. Demek ki normları $5$ ve $25$ olan iki asal vardır ve çarpan $(1 - 5^{-s})^{-1}(1 - 25^{-s})^{-1}$'dir. $2$ asalı, $(1 - 2^{-s})^{-1}$ çarpanıyla, tam dallanır. $7$ modülündeki küpler $0, 1, -1$'dir, dolayısıyla $x^3 - 2$'nin orada hiçbir kökü yoktur ve polinom indirgenemezdir. Çarpan $(1 - 343^{-s})^{-1}$'dir.
:::

::: solution exr:dzet-half-plane
1. Fark $s\int_m^{m+1}x^{-s-1}\,dx$'tir ve $\lvert x^{-s-1}\rvert = x^{-\sigma-1}$'dir.
2. $a_m = A(m) - A(m-1)$ ile şunu elde ederiz:
$$ \sum_{m=M+1}^{N}\frac{a_m}{m^s} = \frac{A(N)}{N^s} - \frac{A(M)}{(M+1)^s} + \sum_{m=M+1}^{N-1}A(m)\bigl(m^{-s} - (m+1)^{-s}\bigr) . $$
$\sigma > b$ olsun. İlk iki terim en çok $2CM^{b-\sigma}$'dır. $m \leq x$ için $\lvert A(m)\rvert \leq Cm^b \leq Cx^b$'dir, dolayısıyla son toplam en çok $C\lvert s\rvert\int_M^\infty x^{b-\sigma-1}\,dx = C\lvert s\rvert\frac{M^{b-\sigma}}{\sigma - b}$'dir. Yarı düzlemin kompakt bir alt kümesi üzerinde $\sigma \geq b + \delta$ ve $\lvert s\rvert \leq R$ olan $\delta > 0$ ve $R$ sayıları vardır. Orada toplam en çok $(2C + CR/\delta)M^{-\delta}$'dır ve bu, $M \to \infty$ için $0$'a yakınsar. Demek ki seri orada düzgün yakınsar ve Weierstrass teoremi gereğince toplam holomorftur.
3. $\sum a_mm^{-s_0}$'ın kısmi toplamları yakınsar, dolayısıyla sınırlıdır ve $b = 0$ alınabilir. 1. madde gereğince $\sum(a_mm^{-s_0})m^{-(s-s_0)}$ serisi $\operatorname{Re}(s - s_0) > 0$ için, kompakt alt kümeler üzerinde düzgün olarak, yakınsar.
:::

::: solution exr:dzet-euler
$\sigma = \operatorname{Re} s > 1$ olsun. $(\operatorname{N}\mathfrak{p})^{-\sigma}$'nın bütün asal idealler üzerinden toplamı en çok $\zeta_K(\sigma)$'dır, dolayısıyla sonludur ve çarpım mutlak yakınsar. Hiçbir çarpan $0$ değildir, dolayısıyla çarpım $0$ değildir. $X \geq 1$ için $\operatorname{N}\mathfrak{p} \leq X$ olan sonlu sayıda $\mathfrak{p}$ vardır. Bunların $\sum_k(\operatorname{N}\mathfrak{p})^{-ks}$ geometrik serilerini çarpıyoruz. Norm çarpımsaldır, dolayısıyla çarpım, bu $\mathfrak{p}$'lerin çarpımı olan bütün $\mathfrak{a}$ idealleri üzerinden $(\operatorname{N}\mathfrak{a})^{-s}$'nin toplamıdır ve tek türlü çarpanlama gereğince her biri tam bir kez ortaya çıkar. Normu en çok $X$ olan bütün idealler bunların arasındadır. Demek ki çarpımın $\zeta_K(s)$'den farkı, en çok $(\operatorname{N}\mathfrak{a})^{-\sigma}$'nın $\operatorname{N}\mathfrak{a} > X$ üzerinden toplamıdır. Bu, $0$'a yakınsar.
:::

::: solution exr:dzet-minus-163
$p \leq 37$ için $\chi(p) = -1$'dir, dolayısıyla $m \leq 40$ için $\chi(m)$ değeri, $m$'nin, katlılıklarıyla sayılan asal çarpanlarının sayısı çift olduğunda $1$, tek olduğunda $-1$'dir. Seri şudur:
$$ 1 - \tfrac12 - \tfrac13 + \tfrac14 - \tfrac15 + \tfrac16 - \tfrac17 - \tfrac18 + \tfrac19 + \tfrac1{10} - \tfrac1{11} - \tfrac1{12} - \cdots = \frac{\pi}{\sqrt{163}} = 0.246\ldots . $$
Rezidü küçüktür, çünkü diskriminant büyüktür ve $h_K = 1$'dir. İdeallerin diliyle: bütün küçük asallar atıldır, dolayısıyla normu $41$'in altında olan idealler yalnızca $(1), (2), \dots, (6)$'dır.
:::

::: solution exr:dzet-quadratic
İki taraf da $\operatorname{Re} s > 1$ için mutlak yakınsayan Euler çarpımlarıdır, dolayısıyla $p$'deki çarpanları karşılaştırıyoruz. Sağda çarpan $(1 - p^{-s})^{-1}(1 - \chi_d(p)p^{-s})^{-1}$'dir. $p$ parçalanıyorsa normu $p$ olan iki asal vardır ve $\chi_d(p) = 1$'dir. İki taraf da $(1 - p^{-s})^{-2}$'dir. $p$ atıl ise normu $p^2$ olan tek bir asal vardır ve $\chi_d(p) = -1$'dir. İki taraf da $(1 - p^{-2s})^{-1}$'dir. $p$ dallanıyorsa normu $p$ olan tek bir asal vardır ve $\chi_d(p) = 0$'dır. İki taraf da $(1 - p^{-s})^{-1}$'dir.
:::

::: solution exr:dzet-disc
$N(t)$ karenin toplam alanı $N(t)$'dir. Bir karenin bir noktasının, karenin merkezine uzaklığı en çok $\frac{\sqrt2}{2}$'dir. Demek ki kareler, yarıçapı $t + \frac{\sqrt2}{2}$ olan diskin içindedir. Düzlemin her noktası, merkezinin koordinatları tam sayı olan bir karede olduğundan, yarıçapı $t - \frac{\sqrt2}{2}$ olan diski örterler. Dolayısıyla şu geçerlidir:
$$ \lvert N(t) - \pi t^2\rvert \leq \pi\left(\sqrt2\,t + \tfrac12\right) \leq \pi\left(\sqrt2 + \tfrac12\right)t < 7t . $$
:::

::: solution exr:dzet-zeta-eight
@prop:cyfd-splitting gereğince bunlar, tek sayı olan ve $8$ modülündeki mertebesi $1$ olan asallar, yani $p \equiv 1 \pmod 8$ asallarıdır. İlk beşi $17, 41, 73, 89, 97$'dir. Yoğunluk $\frac14$'tür. Üç kuadratik cismin karakterleri $\chi_{-4}$, $\chi_8$, $\chi_{-8}$'dir ve bu üçünün çarpımı, tek sayı olan her asalda $1$'dir. $p \not\equiv 1 \pmod 8$ için üç değerin hepsi birden $1$ değildir, dolayısıyla ikisi $-1$ ve biri $1$'dir. Ayrıntılı olarak, $5$ sayısı $\mathbb{Q}(i)$'yi, $7$ sayısı $\mathbb{Q}(\sqrt2)$'yi ve $3$ sayısı $\mathbb{Q}(\sqrt{-2})$'yi verir.
:::

::: solution exr:dzet-half-sum
$D = \lvert d\rvert$, $S = \sum_{0<a<D}a\chi_d(a) = -hD$ ve $H$ ile $T$, $\chi_d(a)$'nın ve $a\chi_d(a)$'nın $0 < a < D/2$ üzerinden toplamları olsun.

*Tek sayı olan $d$.* $\chi_d(D - a) = -\chi_d(a)$ ile $a, D - a$ çiftleri $S = 2T - DH$ verir. $0 < a < D/2$ olmak üzere, $D$'nin altındaki her çift sayı $2a$, her tek sayı $D - 2a$'dır. Demek ki şu geçerlidir:
$$ S = \chi_d(2)\sum_{0<a<D/2}\bigl(2a - (D - 2a)\bigr)\chi_d(a) = \chi_d(2)(4T - DH) . $$
$\chi_d(2) = \pm1$ olduğundan $\chi_d(2)S = 4T - DH$ ve $2S = 4T - 2DH$ elde ederiz. Fark $(\chi_d(2) - 2)S = DH$'dir ve $S = -hD$ ile bu, $(2 - \chi_d(2))h = H$'dir.

*Çift $d$.* Burada $d_1 \in \{-4, 8, -8\}$ ve tek sayı olan $d_2$ ile $d = d_1d_2$'dir. $D/2 = \frac{\lvert d_1\rvert}{2}\lvert d_2\rvert$ olur. Demek ki $a + D/2$, $\lvert d_2\rvert$ modülünde $a$'dır ve $\lvert d_1\rvert$ modülünde $a + \frac{\lvert d_1\rvert}{2}$'dir. Tek sayı olan $a$ için bu, @thm:dzet-gauss-sum teoreminin ispatındaki gibi, $\chi_{d_1}$'in işaretini değiştirir. Dolayısıyla
$$ S = \sum_{0<a<D/2}\bigl(a - (a + D/2)\bigr)\chi_d(a) = -\frac D2H , $$
olur, çünkü çift sayılarda ve $D/2$'de değer $0$'dır. Demek ki $h = \frac H2$'dir ve $\chi_d(2) = 0$'dır.
:::

::: solution exr:dzet-residues
$d = -p$ olsun. Bu, $\chi_d(a) = \left(\frac ap\right)$ olan bir temel diskriminanttır ve $d < -4$'tür. @eq:dzet-half-sum içindeki toplam, $p/2$'nin altındaki kalanların sayısı eksi kalan olmayanların sayısıdır. Bu toplam, $h \geq 1$ ve $\chi_d(2) = \pm1$ ile $(2 - \chi_d(2))h$'dir, dolayısıyla pozitiftir. $p \equiv 3 \pmod 8$ için $d \equiv 5 \pmod 8$'dir, dolayısıyla $\chi_d(2) = -1$ olur ve toplam $3h$'dir.
:::

::: solution exr:dzet-bauer
$M = KL$ bileşik cismi $\mathbb{Q}$ üzerinde Galois'dır. $H_K$ ve $H_L$, $M$'nin $K$ üzerindeki ve $L$ üzerindeki grupları olsun. O zaman $H_K \cap H_L = 1$'dir. @prop:ramk-split-subfield gereğince $p$ ancak ve ancak her $D(\mathfrak{P})$ ayrışma grubu $H_K$'nin ve $H_L$'nin içinde ise $K$'de ve $L$'de tam parçalanır. Bu, $D(\mathfrak{P}) = 1$ olduğu, yani $p$'nin $M$'de tam parçalandığı anlamına gelir.

Şimdi $K$'de tam parçalanan asalların, sonlu sayıda asal dışında, $L$'de de tam parçalandığını varsayın. O zaman sonlu sayıda asal dışında $M$'de tam parçalanırlar. @thm:dzet-split-density gereğince $\frac{1}{[K:\mathbb{Q}]} \leq \frac{1}{[M:\mathbb{Q}]}$ olur. Demek ki $[M : \mathbb{Q}] \leq [K : \mathbb{Q}]$'dur ve $K \subseteq M$, $M = K$ ve $L \subseteq K$ verir. İkisinde de aynı asallar tam parçalanıyorsa $L \subseteq K$ ve $K \subseteq L$ olur.
:::

::: solution exr:dzet-no-root
$a$, $f$'nin bir kökü, $K = \mathbb{Q}(a)$, $n = [K : \mathbb{Q}] \geq 2$ ve $L$, $K$'nin derecesi $N$ olan Galois kapanışı olsun. Sonlu sayıda $p$ dışında $p$ asalı $\mathbb{Z}[a]$'nın indeksini bölmez ve $f$'nin $p$ modülünde hiçbir katlı kökü yoktur. @thm:ramk-kummer-dedekind gereğince bu $p$'ler için $f$'nin $p$ modülündeki köklerinin sayısı $n_1(p)$'dir. Sonlu bir kümenin dışındaki bütün $p$'ler için $n_1(p) \geq 1$ olduğunu varsayın. $K$'de tam parçalanan asallar $L$'de tam parçalanan asallardır ve bunlar için $n_1(p) = n$'dir. Demek ki @thm:dzet-split-density gereğince $s \to 1$ için
$$ \sum_p\frac{n_1(p)}{p^s} \geq \sum_p\frac{1}{p^s} + (n - 1)\sum_{p \text{ parçalanır}}\frac{1}{p^s} + O(1) = \left(1 + \frac{n-1}{N} + o(1)\right)\log\frac{1}{s-1} $$
olur. @lem:dzet-degree-one gereğince sol taraf $\log\frac{1}{s-1} + O(1)$'dir. Bu bir çelişkidir.
:::

::: solution exr:dzet-cube-coefficients
$a_{p^k}$ sayısı, $k$'yi $p$'nin üstündeki kalan sınıfı derecelerinin bir toplamı olarak, her asal için $k_i \geq 0$ ile birer $f_ik_i$ toplananı olacak biçimde, yazmanın yollarının sayısıdır.

- $p = 2$ ve $p = 3$ için derecesi $1$ olan tek bir asal vardır ve $a_{p^k} = 1$'dir.
- $p \equiv 2 \pmod 3$, $p \neq 2$ için $x \mapsto x^3$ dönüşümü $p$ modülünde birebir örtendir. Demek ki tek bir kök vardır ve dereceler $1$ ve $2$'dir. O zaman $a_{p^k} = \lfloor k/2\rfloor + 1$ olur.
- $p \equiv 1 \pmod 3$ için üç kök vardır ya da hiç kök yoktur. $2$, $p$ modülünde bir küpse $a_{p^k} = \binom{k+2}{2}$'dir. Değilse derecesi $3$ olan tek bir asal vardır ve $a_{p^k}$, $3 \mid k$ için $1$, aksi hâlde $0$'dır.

Katsayılar çarpımsaldır. $2$, $7$ modülünde bir küp olmadığından $a_7 = 0$'dır ve $a_1, \dots, a_{12}$'nin ötekilerinin hepsi $1$'dir. Demek ki $I_K(10) = 9$'dur. $a_{25} = 2$ ile $775 = 25 \cdot 31$'dir ve $4^3 = 64 \equiv 2 \pmod{31}$, $a_{31} = 3$ verir. Demek ki $a_{775} = 6$'dır.
:::

::: solution exr:dzet-perlis
1. $\left(\frac{-1}{p}\right)\left(\frac2p\right) = \left(\frac{-2}{p}\right)$ olduğundan $2, -2, -1$'den biri $p$ modülünde bir karedir. $\pm2 = u^2$ ise $u^8 = 16$ olur. $-1 = i^2$ ise $(1 + i)^2 = 2i$ ve $(1 + i)^8 = 16$ olur. Demek ki $p$ modülünde $16 = t^8$'dir. $p \nmid 6$ için $x^8 - 3$ ve $x^8 - 48$'in diskriminantları $p$ ile aralarında asaldır, dolayısıyla @thm:ramk-kummer-dedekind $\mathbb{Z}[\alpha]$'ya ve $\mathbb{Z}[\beta]$'ya uygulanır. $p$ modülünde $x^8 - 48 = t^8\bigl((x/t)^8 - 3\bigr)$'tür. Demek ki iki polinomun indirgenemez çarpanları, aynı derecelerle, birbirine karşılık gelir.

2. *$3$ asalı.* İki polinom da $3$ asalında Eisenstein polinomudur. Demek ki $3$, $K$'de ve $L$'de tam dallanır.

*$K$'de $2$ asalı.* $(x + 1)^8 - 3$ polinomunun sabit terimi $-2$'dir ve birinci ile sonuncu arasındaki bütün katsayılar çifttir. $2$ asalında bir Eisenstein polinomudur, dolayısıyla $2$, $K$'de tam dallanır.

*$L$'de $2$ asalı.* Aynı biçimde $(x + 1)^4 - 3$, $2$'nin $M$'de tam dallandığını gösterir. $\mathfrak{q}$, $2$'nin üstündeki asal olsun. $\pi = b - 1$ sayısı bu polinomun bir köküdür, normu $\pm2$'dir ve $(\pi) = \mathfrak{q}$'dur. $3 = (1 + \pi)^4$'ten şunu elde ederiz:
$$ \pi^4 = 2(1 - 2\pi - 3\pi^2 - 2\pi^3) , $$
ve $2$, $\pi^4$ ile $\mathfrak{q}$'da birim olan bir sayının çarpımıdır, dolayısıyla $2/\pi^4 \equiv 1 \pmod{\pi^2}$ olur. Dolayısıyla $u = 2b/\pi^4 \equiv b = 1 + \pi \pmod{\pi^2}$'dir. $\beta^2 = 2\alpha^2 = 2b$ olduğundan $M$ cismi $L$'nin içindedir ve $\sqrt u = \beta/\pi^2$ ile $L = M(\beta) = M(\sqrt u)$ olur. Derece $[L : M] = 2$'dir. $\mathfrak{Q}$, $L$'nin $\mathfrak{q}$'nun üstündeki bir asalı ve $\mathfrak{q}$ üzerindeki dallanma indeksi $e$ olsun. $u - 1 = (\sqrt u - 1)(\sqrt u + 1)$ sayısının $\mathfrak{q}$'daki değerlemesi $1$'dir, dolayısıyla $\mathfrak{Q}$'daki değerlemesi $e$'dir. Çarpanlardan biri $\mathfrak{Q}$'nun içindedir ve farkları $2$ olduğundan öteki de öyledir. Demek ki $e \geq 2$'dir. O zaman $\mathfrak{Q}$, $\mathfrak{q}$'nun üstündeki biricik asaldır ve kalan sınıfı derecesi $1$'dir.

3. Madde 1 ve 2 gereğince $\zeta_K$ ve $\zeta_L$'nin Euler çarpanları her asalda uyuşur. Demek ki $\zeta_K = \zeta_L$'dir. $K$ ve $L$'nin izomorf olduğunu varsayın. O zaman $K$, $x^8 - 48$'in bir kökünü içerir. $K \subset \mathbb{R}$ olduğundan bu kök gerçektir, dolayısıyla $\pm\beta$'dır. O zaman $\sqrt2 = \beta/\alpha$, $K$'nin içindedir. $M$ cismi $\sqrt2$'yi içermez. İçerseydi $M = \mathbb{Q}(\sqrt2, \sqrt3)$, $\mathbb{Q}$ üzerinde Galois olurdu, ama $x^4 - 3$'ün $ib$ kökü $M \subset \mathbb{R}$'nin içinde değildir. Demek ki $[K : M] = 2$ ve $\alpha = \sqrt b$ olduğundan $M(\sqrt2) = K = M(\sqrt b)$ olur. $M(\sqrt2)$ ve $M(\sqrt b)$ kuadratik genişlemeleri yalnızca $2b$, $M$'de bir kareyse eşittir. Ama o zaman $\beta \in M$ ve $L = M$ olur. Bu bir çelişkidir.
:::

::: solution exr:dzet-compute-hr
@alg:dzet-ideal-count algoritmasının programı $I_K(10^5)$'i verir ve limitin yerine $X = 10^5$ konan @eq:dzet-hr şunu verir:

| polinom | $x^3 - 2$ | $x^3 - x - 1$ | $x^3 + x^2 - 2x - 1$ | $x^3 - x^2 - 3x - 3$ |
| --- | --- | --- | --- | --- |
| $I_K(10^5)$ | $81\,471$ | $36\,820$ | $30\,037$ | $114\,204$ |
| $h_KR_K \approx$ | $1.3475$ | $0.2810$ | $0.5256$ | $3.1482$ |

Regülatörler ilk iki cisim için $1.347\ldots$ ve $0.281\ldots$, üçüncü için $0.525\ldots$'tir. $\mathbb{Q}(\sqrt[3]{10})$ olan dördüncü için $3.148\ldots$'dir (@ex:unth-pure-cubics, @exr:unth-minus-23, @prop:unth-real-cubic). Demek ki sınıf sayıları $1$ olmalıdır.
:::

::: solution exr:dzet-lean
Bir limitin kuvveti, kuvvetlerin limitidir ve $(s - 1)^2\zeta(s)^2 = \bigl((s - 1)\zeta(s)\bigr)^2$'dir.

```lean
import Mathlib.NumberTheory.LSeries.RiemannZeta

open Filter Topology in
example : Tendsto (fun s : ℂ => (s - 1) ^ 2 * riemannZeta s ^ 2)
    (𝓝[≠] 1) (𝓝 1) := by
  have h := riemannZeta_residue_one.pow 2
  simpa [mul_pow] using h
```
:::
