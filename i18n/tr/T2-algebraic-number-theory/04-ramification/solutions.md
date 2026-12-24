---
title: "Çözümler"
source: content/T2-algebraic-number-theory/04-ramification/solutions.md
source_hash: "6a446e98"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ramk-opening
1. $20$ modülünde bu asallar $1$, $3$ ve $9$'dur. Demek ki üç denkliğin üçünün de çözümü vardır.
2. $13^2 = 169 = 6 \cdot 29 - 5$'tir. Asallar $(29, \sqrt{-5} - 13)$ ve $(29, \sqrt{-5} + 13)$'tür.
3. Her iki durumda da yalnız bir tane: $p = 2$ için $x = 0$, $p = 3$ için $x = 2$.
:::

::: answer chk:ramk-efg
1. Bütün $e_i$'ler $1$'dir, dolayısıyla $f_i$'lerin toplamı $4$'tür. Listeler $4$; $1, 3$; $2, 2$; $1, 1, 2$ ve $1, 1, 1, 1$'dir.
2. $e_1 + e_2 = 5$'tir, dolayısıyla çiftler $(1, 4)$, $(2, 3)$, $(3, 2)$ ve $(4, 1)$'dir. Her çiftte sayılardan en az biri $1$'den büyüktür, dolayısıyla $\mathfrak{p}$ dallanır.
3. $\mathfrak{p}$, $K$'nin $p$'nin üstündeki bir asalı ve $\mathfrak{P}$, $L$'nin $\mathfrak{p}$'nin üstündeki bir asalı olsun. $\mathfrak{P}$'nin $p$ üzerindeki $e$ ve $f$ sayıları $1$'dir ve bunlar $\mathfrak{p}$'nin sayılarının katlarıdır. Demek ki $K$'nin $p$'nin üstündeki bütün asalları için $e = f = 1$'dir.
:::

::: answer chk:ramk-kummer-dedekind
1. Burada $d = -7$'dir. $2$ asalı tam parçalanır, çünkü $-7 \equiv 1 \pmod 8$'dir. $11$ de öyledir, çünkü $-7 \equiv 4 = 2^2$'dir. $3$ ve $5$ asalları atıldır, çünkü $-7 \equiv 2 \pmod 3$ ve $-7 \equiv 3 \pmod 5$ kare değildir. $7$ asalı dallanır.
2. Çarpım $x^3 + 11x^2 + 33x + 20 \equiv x^3 - 2$'dir. $x^2 + 7x + 5$'in diskriminantı $29 \equiv 7$'dir ve $11$ modülündeki kareler $0, 1, 3, 4, 5, 9$'dur. Demek ki çarpan indirgenemezdir. Asallar, normu $11$ olan $(11, \theta + 4)$ ve normu $121$ olan $(11, \theta^2 + 7\theta + 5)$'tir.
3. $x\mathbb{Z}[i] \subseteq \mathbb{Z}[2i]$ olmak üzere $x = a + bi$ olsun. O zaman $x$ ve $ix = -b + ai$, $\mathbb{Z}[2i]$'dedir, dolayısıyla $b$ ve $a$ çift sayıdır. Tersine $2\mathbb{Z}[i] \subseteq \mathbb{Z}[2i]$'dir. Demek ki kondüktör $2\mathbb{Z}[i]$'dir.
:::

::: answer chk:ramk-criterion
1. Polinomun diskriminantı $-23$'tür. $p \neq 23$ için bu, $p$ modülünde $0$ değildir. Demek ki tekrarlanan bir çarpan yoktur ve $p$, $m$ indeksini bölmez. @thm:nrmd-index gereğince $m^2$, $23$'ü böler. Demek ki $m = 1$'dir.
2. $u(x) = x - \frac{1 + d}{2}$ ile $x^2 - d = (x - 1)^2 + 2u(x)$'tir. $x - 1$ polinomu, ancak ve ancak $u(1) = \frac{1 - d}{2}$ çift sayı ise, yani $d \equiv 1 \pmod 4$ ise $\bar u(x)$'i böler. Bu, $\sqrt d$'nin indeksinin $2$ olduğu durumdur.
3. Hayır. Bu durumda $\mathcal{O}_K/2\mathcal{O}_K \cong \mathbb{F}_2 \times \mathbb{F}_4 \cong \mathbb{F}_2[x]/(x(x^2 + x + 1))$'dir. $b \in \mathcal{O}_K$, $x$'in sınıfına karşılık gelsin. O zaman $1, b, b^2$, $2$ modülünde $\mathcal{O}_K$'nin bir tabanıdır. Demek ki $\mathbb{Q}$ üzerinde bağımsızdırlar ve onları bir tam tabanla ifade eden matrisin determinantı tek sayıdır. Bunun mutlak değeri $b$'nin indeksidir.
:::

::: answer chk:ramk-discriminant
1. Yalnızca $23$. $23$ modülünde $x^3 - x - 1 \equiv (x - 10)^2(x - 3)$'tür. İki asal için $e = 2$ ve $e = 1$, ikisi için de $f = 1$'dir.
2. $m$ indeksi ile $-283 = m^2d_K$'dir ve $283$ asaldır. Demek ki $m = 1$ ve $d_K = -283$'tür ve yalnızca $283$ dallanır.
3. $21 \equiv 1 \pmod 4$'tür, dolayısıyla $d_K = 21$'dir ve $3$ ile $7$ dallanır. $15 \equiv 3 \pmod 4$'tür, dolayısıyla $d_K = 60$'tır ve $2$, $3$ ve $5$ dallanır.
:::

::: answer chk:ramk-different
1. $\omega = (1 + \sqrt5)/2$ ile $1, \omega$ bir tam tabandır. $\alpha = x + y\sqrt5$ olsun. O zaman $\operatorname{Tr}(\alpha) = 2x = a$ ve $\operatorname{Tr}(\alpha\omega) = x + 5y = b$ tam sayı olmalıdır. Demek ki $\sqrt5\,\alpha = 5y + x\sqrt5 = \frac{(2b - a) + a\sqrt5}{2}$, cismin keyfî bir tam sayısıdır, çünkü $2b - a \equiv a \pmod 2$'dir. Dual $\frac{1}{\sqrt5}\mathcal{O}_K$'dir ve diferent, normu $5 = d_K$ olan $(\sqrt5)$'tir.
2. Burada $e = p - 1$, $p$'ye bölünmez. Demek ki üs $p - 2$'dir. $(1 - \zeta_p)$'nin normu $p$'dir, başka hiçbir asal dallanmaz ve $\operatorname{N}\mathfrak{D} = p^{p-2}$'dir. Bu, diskriminantın mutlak değeridir.
3. Polinomun diskriminantı da $-44$'tür, dolayısıyla indeks $1$'dir. $2$ modülünde polinom $(x + 1)^3$'tür. Demek ki $e = 3$'tür ve $2 \nmid 3$ olduğundan üs $2$'dir. $11$ modülünde polinom $(x - 3)^2(x - 6)$'dır. Demek ki $e = 2$ ve $e = 1$'dir, üsler ise $1$ ve $0$'dır. Diferentin normu $2^2 \cdot 11 = 44$'tür.
:::

::: answer chk:ramk-galois
1. $e > 1$ ve $efg = 6$ şunları verir: $(2, 1, 3)$, $(2, 3, 1)$, $(3, 1, 2)$, $(3, 2, 1)$ ve $(6, 1, 1)$.
2. $2$ asalı $\mathbb{Q}(i)$'de dallanır, $\mathbb{Q}(\sqrt5)$'te ise atıldır. Demek ki $e = f = 2$ ve $g = 1$'dir. O hâlde $D$ grubun tamamıdır ve $I = \operatorname{Gal}(L/\mathbb{Q}(\sqrt5))$'tir. $5$ asalı $\mathbb{Q}(\sqrt5)$'te dallanır ve $\mathbb{Q}(i)$'de parçalanır. Demek ki $e = g = 2$ ve $f = 1$'dir ve $D = I = \operatorname{Gal}(L/\mathbb{Q}(i))$'dir.
3. $A_3$'ün sabit cismi $\mathbb{Q}(\omega)$'dır. Onun içinde $7 = (3 + \omega)(2 - \omega)$'dır, çünkü $\omega^2 = -1 - \omega$'dır. İki çarpan, normu $7$ olan asallar üretir ve bunların her biri $L$'de atıldır.
:::

::: answer chk:ramk-frobenius
1. $2$'nin $15$ modülündeki mertebesi $4$'tür ve $\varphi(15) = 8$'dir. Demek ki $f = 4$ ve $g = 2$'dir. $7^2 \equiv 9$ ve $9^2 \equiv 1$ olduğundan $7$'nin $20$ modülündeki mertebesi $4$'tür. Demek ki yine $f = 4$ ve $g = 2$'dir.
2. $\zeta_8$'in seçimi farkıyla $\sqrt2 = \zeta_8 + \zeta_8^{-1}$'dir. $a \equiv \pm 1 \pmod 8$ için $\sigma_a$ onu sabit bırakır, $\sigma_{\pm 3}$ ise işaretini değiştirir. Demek ki $p \equiv \pm 1 \pmod 8$ asalları tam parçalanır.
3. Mertebeler $f = 2$, $3$ ve $1$'dir. Sınıflar, $3$ transpozisyon, uzunluğu $3$ olan $2$ devir ve birim elemandır.
:::

::: answer chk:ramk-shapes
1. $p$, $K$'de ancak ve ancak Galois kapanışında tam parçalanırsa, yani Frobenius sınıfı birim eleman ise tam parçalanır. Yoğunluk $1/n!$'dir.
2. Derecesi $3$ olan bir Galois genişlemesinde dallanmamış bir asal ya tam parçalanır ya da atıldır. Grubun, mertebesi $1$ olan bir elemanı ve mertebesi $3$ olan iki elemanı vardır. Oranlar $\frac13$ ve $\frac23$'tür.
3. $109 = 1^2 + 27 \cdot 2^2$ ve $127 = 10^2 + 27 \cdot 1^2$'dir.
:::

## Alıştırmalar

::: solution exr:ramk-sqrt-5
Halka, $a = \sqrt{-5}$ ve $f(x) = x^2 + 5$ ile $\mathbb{Z}[a]$'dır, dolayısıyla her $p$'ye izin vardır. $2$ modülünde $f(x) \equiv (x + 1)^2$'dir, dolayısıyla $e = 2$, $f = 1$ ile $(2) = (2, a + 1)^2$ olur. $3$ modülünde $f(x) \equiv x^2 - 1 = (x - 1)(x + 1)$'dir, dolayısıyla ikisi için de $e = f = 1$ olmak üzere $(3) = (3, a - 1)(3, a + 1)$ olur. $5$ modülünde $f(x) \equiv x^2$'dir, dolayısıyla $e = 2$, $f = 1$ ile $(5) = (5, a)^2 = (a)^2$ olur.
:::

::: solution exr:ramk-sqrt-10
$10 \equiv 2 \pmod 4$ olduğundan halka $\mathbb{Z}[\sqrt{10}]$'dur. $7$ modülündeki kareler $0, 1, 2, 4$'tür ve $10 \equiv 3$'tür. Demek ki $(7)$, normu $49$ olan bir asaldır. $13$ modülünde $6^2 = 36 \equiv 10$'dur. Demek ki şu geçerlidir:
$$ (13) = (13, \sqrt{10} - 6)(13, \sqrt{10} + 6) . $$
Çarpanlardan biri $(x + y\sqrt{10})$ olsaydı, normu $x^2 - 10y^2 = \pm 13$'ü, dolayısıyla $x^2 \equiv \pm 3 \pmod 5$'i verirdi. $5$ modülündeki kareler $0, 1, 4$'tür. Demek ki çarpanlar esas değildir.
:::

::: solution exr:ramk-zeta-7
$2$, $4$, $8 \equiv 1$ kuvvetleri, $2$'nin $7$ modülündeki mertebesinin $3$ olduğunu gösterir. Demek ki $f = 3$ ve $g = 6/3 = 2$'dir. $2$ modülünde şu geçerlidir:
$$ x^6 + x^5 + x^4 + x^3 + x^2 + x + 1 \equiv (x^3 + x + 1)(x^3 + x^2 + 1) . $$
Çarpanların $\mathbb{F}_2$'de kökü yoktur, dolayısıyla derecesi $3$ olan indirgenemez polinomlardır. Tam sayılar halkası $\mathbb{Z}[\zeta_7]$'dir ve @thm:ramk-kummer-dedekind, $f = 3$ olan iki asal verir.
:::

::: solution exr:ramk-sqrt-23
$-23 \equiv 1 \pmod 4$'tür, dolayısıyla $d_K = -23$'tür ve yalnızca $23$ dallanır: $(23) = (\sqrt{-23})^2$. $-23 \equiv 1 \pmod 8$ olduğundan $2$ tam parçalanır. $-23 \equiv 1 \pmod 3$ olduğundan $3$ de öyledir. $-23 \equiv 2 \pmod 5$ bir kare olmadığından $5$ atıldır.
:::

::: solution exr:ramk-cbrt7
$\theta = \sqrt[3]{7}$ olsun. $x^3 - 7$'nin diskriminantı $-27 \cdot 49$'dur, dolayısıyla indeksi yalnızca $3$ ve $7$ bölebilir. $7 \not\equiv 0, 1, 8 \pmod 9$ olduğundan @ex:ramk-criterion-pure gereğince $3$ bölmez. $p = 7$ için $f(x) = x^3 + 7 \cdot (-1)$'dir ve $x$, $u(x) = -1$'i bölmez. Demek ki indeks $1$'dir. Şimdi

- $x^3 - 7 \equiv (x + 1)(x^2 + x + 1) \pmod 2$'dir, dolayısıyla normlar $2$ ve $4$ olmak üzere $(2) = (2, \theta + 1)(2, \theta^2 + \theta + 1)$ olur;
- $x^3 - 7 \equiv (x + 2)^3 \pmod 3$'tür, dolayısıyla $(3) = (3, \theta + 2)^3$ olur;
- $x^3 - 7 \equiv (x + 2)(x^2 + 3x + 4) \pmod 5$'tir ve ikinci çarpanın $-7 \equiv 3$ diskriminantı bir kare değildir, dolayısıyla $(5)$, normları $5$ ve $25$ olan asalların bir çarpımıdır;
- $x^3 - 7 \equiv x^3 \pmod 7$'dir, dolayısıyla $(7) = (7, \theta)^3 = (\theta)^3$ olur.
:::

::: solution exr:ramk-cbrt10
$\theta^3 = 10$ ile $b^2 = (7 + 4\theta + \theta^2)/3$ ve $b^3 = (19 + 7\theta + 4\theta^2)/3$ hesaplanır. Demek ki $b^3 - b^2 - 3b - 3 = 0$ olur, çünkü $\theta$ ve $\theta^2$'nin katsayıları birbirini götürür ve $\frac{19 - 7}{3} - 1 - 3 = 0$'dır. $b$ sayısı rasyonel değildir, dolayısıyla derecesi $3$'tür ve $x^3 - x^2 - 3x - 3$ onun minimal polinomudur. $3$ modülünde bu $x^2(x - 1)$'dir. $b$'nin indeksi $1$ olduğundan şu geçerlidir:
$$ (3) = (3, b)^2(3, b - 1) . $$
Demek ki $3$ dallanır, ama tam dallanmaz. $x^3 - 10 \equiv (x - 1)^3$ ayrılışı bunun hakkında hiçbir şey söylemez, çünkü $3$, $\theta$'nın indeksini böler.
:::

::: solution exr:ramk-tower
$\mathfrak{a}$, $L$'nin bir kesirli ideali olsun ve $T = \operatorname{Tr}_{L/K}(\mathfrak{a})$ olsun; bu bir $\mathcal{O}_K$-modülüdür. Bir kesirli ideal ancak ve ancak izleri $\mathcal{O}_F$'de ise $\mathfrak{D}_{L/F}^{-1}$'in içindedir, çünkü $\mathcal{O}_L$ ile çarpma altında kapalıdır. Aynısı $L/K$ ve $K/F$ için de geçerlidir. İz geçişlidir ve $K$ üzerinde doğrusaldır. Demek ki aşağıdakiler denktir:

- $\mathfrak{a} \subseteq \mathfrak{D}_{L/F}^{-1}$;
- $\operatorname{Tr}_{K/F}(T) \subseteq \mathcal{O}_F$;
- $T \subseteq \mathfrak{D}_{K/F}^{-1}$;
- $\mathfrak{D}_{K/F}T \subseteq \mathcal{O}_K$;
- $\operatorname{Tr}_{L/K}(\mathfrak{D}_{K/F}\mathfrak{a}) \subseteq \mathcal{O}_K$;
- $\mathfrak{D}_{K/F}\mathfrak{a} \subseteq \mathfrak{D}_{L/K}^{-1}$;
- $\mathfrak{a} \subseteq (\mathfrak{D}_{L/K} \cdot \mathfrak{D}_{K/F}\mathcal{O}_L)^{-1}$.

($T = 0$ ise bunların hepsi geçerlidir.) Demek ki $\mathfrak{D}_{L/F}^{-1}$ ve $(\mathfrak{D}_{L/K} \cdot \mathfrak{D}_{K/F}\mathcal{O}_L)^{-1}$ kesirli idealleri aynı kesirli idealleri içerir ve eşittir.

$F = \mathbb{Q}$ için normları alıyoruz. @thm:ramk-different-norm ve @cor:ramk-norm-extension gereğince şu geçerlidir:
$$ \lvert d_L \rvert = \operatorname{N}\mathfrak{D}_L = \operatorname{N}\mathfrak{D}_{L/K} \cdot (\operatorname{N}\mathfrak{D}_K)^{[L : K]} = \operatorname{N}\mathfrak{D}_{L/K} \cdot \lvert d_K \rvert^{[L : K]} . $$
$\mathfrak{D}_{L/K}$ idealinin normu pozitif bir tam sayıdır, dolayısıyla $d_K^{[L : K]}$, $d_L$'yi böler.
:::

::: solution exr:ramk-composite
$N$, $\mathbb{Q}$'nun $KL$'yi içeren ve grubu $G$ olan bir Galois genişlemesi olsun; $H_K$ ve $H_L$, $K$ ve $L$'yi sabit bırakan alt gruplar olsun. $\mathfrak{P}$, $N$'nin $p$'nin üstündeki bir asalı olsun. @prop:ramk-split-subfield gereğince $D(\mathfrak{P}) \subseteq H_K$ ve $D(\mathfrak{P}) \subseteq H_L$ olur. $H_K \cap H_L$ kesişimi, $KL$'yi sabit bırakan gruptur. Demek ki $p$'nin üstündeki her $\mathfrak{P}$ için $D(\mathfrak{P}) \subseteq \operatorname{Gal}(N/KL)$'dir ve aynı önerme $p$'nin $KL$'de tam parçalandığını söyler.
:::

::: solution exr:ramk-i-sqrt5
@exr:ramk-composite ve @chk:ramk-efg gereğince $p$, $L = \mathbb{Q}(i, \sqrt5)$'te ancak ve ancak $\mathbb{Q}(i)$'de ve $\mathbb{Q}(\sqrt5)$'te tam parçalanırsa tam parçalanır. Bu, $p \equiv 1 \pmod 4$ ve $p \equiv \pm 1 \pmod 5$, yani $p \equiv 1, 9 \pmod{20}$ demektir.

$p = 2$ için $e = f = 2$, $g = 1$'dir, $p = 5$ için ise $e = g = 2$, $f = 1$'dir (@chk:ramk-galois). Öteki her asal dallanmamıştır, çünkü $d_L = 400$'dür. Ayrışma grubu devirlidir ve $L$'nin grubu, mertebesi $2$ olan iki grubun çarpımıdır. Demek ki $p$ tam parçalanmıyorsa $f = 2$ ve $g = 2$'dir. Atıl bir asalın, mertebesi $4$ olan devirli bir ayrışma grubu olurdu ve böyle bir grup yoktur.
:::

::: solution exr:ramk-eisenstein
1. $p$ bütün $c_i$'leri bölmek ve $p^2 \nmid c_0$ olmak üzere $a^n = -(c_{n-1}a^{n-1} + \dots + c_1a + c_0)$ olsun. $\mathfrak{p}$, $K$'nin $p$'nin üstündeki bir asalı, $v$ onun değerlemesi ve $e = v(p)$ dallanma indeksi olsun. O zaman $a^n \in p\mathcal{O}_K$, dolayısıyla $v(a) \geq 1$ olur. $v(c_0) = e$'dir ve $i \geq 1$ için $v(c_ia^i) \geq e + i\,v(a) > e$'dir. Demek ki $n\,v(a) = v(a^n) = e$ olur. $e \leq n$ olduğundan $e = n$ ve $v(a) = 1$ elde ederiz. Demek ki $p$ tam dallanır.
2. $\mathfrak{p} \nmid \mathfrak{b}$ olmak üzere $a\mathcal{O}_K = \mathfrak{p}\mathfrak{b}$'nin normu $p \cdot \operatorname{N}\mathfrak{b}$'dir ve $p \nmid \operatorname{N}\mathfrak{b}$'dir, çünkü $\mathfrak{p}$, $p$'nin üstündeki biricik asaldır. Demek ki $p$, $\operatorname{N}(a)$'yı tam bir kez böler. $g(x)$, $K$ üzerinde $a$ ile çarpmanın karakteristik polinomu olsun. Onun indirgemesi, $\mathcal{O}_K/p\mathcal{O}_K = \mathcal{O}_K/\mathfrak{p}^n$ üzerinde $a$ ile çarpmanın karakteristik polinomudur. $a^n \in \mathfrak{p}^n$ olduğundan bu dönüşüm nilpotenttir. Demek ki $\bar g(x) = x^n$'dir ve $p$, $g(x)$'in birinciden sonraki bütün katsayılarını böler. Sabit terim $\pm\operatorname{N}(a)$'dır. Demek ki $g(x)$, $p$ asalında Eisenstein'dır. İndirgenemezdir ve $a$ onun köküdür, dolayısıyla $a$'nın minimal polinomudur ve $[\mathbb{Q}(a) : \mathbb{Q}] = n$'dir.
:::

::: solution exr:ramk-decomposition
1. $\sigma \notin D$ ise $\sigma\mathfrak{P} \neq \mathfrak{P}$'dir. Demek ki Çin kalan teoremi gereğince, $\mathfrak{P}$ modülünde $\bar a$ sınıfında olan ve bütün $\sigma \notin D$'ler için $a \in \sigma\mathfrak{P}$ olan bir $a \in \mathcal{O}_L$ vardır. $h(x) = \prod_{\sigma \in G}(x - \sigma(a))$ polinomunun katsayıları $\mathcal{O}_K$'dedir. $\sigma \notin D$ için $\sigma^{-1} \notin D$ de geçerlidir, dolayısıyla $a \in \sigma^{-1}\mathfrak{P}$ ve $\sigma(a) \in \mathfrak{P}$ olur. $m$, bu $\sigma$'ların sayısı olsun. $\bar\sigma$, $\sigma$'nın $\ell$ üzerindeki etkisi olmak üzere, $\mathfrak{P}$ modülünde $\bar h(x) = x^m\prod_{\sigma \in D}(x - \bar\sigma(\bar a))$'dır. $\bar h(x)$'in katsayıları $k$'dedir ve $\bar a$ bir köktür. $\gamma \in \operatorname{Gal}(\ell/k)$ olsun. O zaman $\gamma(\bar a)$ da bir köktür ve $0$ değildir. Demek ki bir $\sigma \in D$ için $\gamma(\bar a) = \bar\sigma(\bar a)$ olur. $\bar a$, $\ell^\times$'i ürettiğinden $\gamma = \bar\sigma$'dır. Demek ki homomorfizma örtendir.

   $\mathfrak{P}$'nin yörüngesinin $g$ elemanı vardır, dolayısıyla $\lvert D \rvert = \lvert G \rvert/g = ef$ olur. $\operatorname{Gal}(\ell/k)$ grubu, mertebesi $f$ olan bir devirli gruptur ve çekirdek $I$'dır. Demek ki $D/I$, mertebesi $f$ olan bir devirli gruptur ve $\lvert I \rvert = e$'dir.

2. $L/L^D$'nin grubu $D$'dir. $L$'nin $\mathfrak{P} \cap L^D$'nin üstündeki asallarını geçişli olarak permüte eder ve $\mathfrak{P}$'yi sabit bırakır. Demek ki bu asal yalnızca $\mathfrak{P}$'dir. $e'$ ve $f'$, $\mathfrak{P}$'nin $\mathfrak{P} \cap L^D$ üzerindeki sayıları olsun. O zaman $e'f' = \lvert D \rvert = ef$ olur. @eq:ramk-tower-ef gereğince $e'$, $e$'yi ve $f'$, $f$'yi böler. Demek ki $e' = e$ ve $f' = f$'dir ve $\mathfrak{P} \cap L^D$'nin $\mathfrak{p}$ üzerindeki sayıları $1$ ve $1$'dir.

3. $\ell'$, $\mathfrak{P} \cap L^I$'nın kalan sınıfı cismi olsun. $L/L^I$'nın grubu $I$'dır ve bu, aynı zamanda $\mathfrak{P}$'nin bu genişlemedeki ayrışma grubu ve eylemsizlik grubudur. 1. madde gereğince $I \to \operatorname{Gal}(\ell/\ell')$ örtendir. Ama $I$'nın her elemanı $\ell$ üzerinde birim dönüşüm olarak etki eder. Demek ki $\ell = \ell'$'dür ve $\mathfrak{P}$'nin $\mathfrak{P} \cap L^I$ üzerindeki kalan sınıfı derecesi $1$'dir. Dallanma indeksi $\lvert I \rvert = e = [L : L^I]$'dır, dolayısıyla $\mathfrak{P} \cap L^I$, $L$'de tam dallanır. 2. madde ve @eq:ramk-tower-ef ile $\mathfrak{P} \cap L^I$'nın $\mathfrak{P} \cap L^D$ üzerindeki sayıları $1$ ve $f$'dir. $[L^I : L^D] = \lvert D \rvert/\lvert I \rvert = f$ olduğundan $\mathfrak{P} \cap L^D$ asalı $L^I$'da atıldır.
:::

::: solution exr:ramk-unramified
1. $L = \mathbb{Q}(i, \sqrt5)$ ve $d_L = 400$'dür, dolayısıyla bir $p \neq 2, 5$'in üstündeki bir asal $\mathbb{Q}$ üzerinde ve ayrıca $K$ üzerinde dallanmamıştır. $\mathfrak{P}$, $L$'nin $2$'nin üstündeki bir asalı olsun. $2$, $\mathbb{Q}(\sqrt5)$'te dallanmamış olduğundan $\mathfrak{P}$'nin $2$ üzerindeki dallanma indeksi en çok $[L : \mathbb{Q}(\sqrt5)] = 2$'dir. Ama $K$'de zaten $2$'dir. Demek ki $K$'den $L$'ye $1$'dir. $5$ için aynı biçimde $\mathbb{Q}(i)$'yi kullanın.
2. $K$ üzerindeki normlar $x^2 + 5y^2$'dir. Normu $2$, $3$ ya da $7$ olan bir asal esas değildir, çünkü $x^2 + 5y^2$ bu sayılardan hiçbiri değildir. $2$, $3$ ve $7$ asalları $\mathbb{Q}(\sqrt5)$'te atıldır, dolayısıyla $L$'nin bunların üstündeki her asalının kalan sınıfı derecesi çift sayıdır. $K$'de bunların asallarının kalan sınıfı derecesi $1$'dir. Demek ki $K$'nin bu asalları $L$'de atıldır.

   Öteki asallar esastır. Bunlar $(\sqrt{-5})$, $(11)$ ve $29$'un üstündeki iki $(3 \pm 2\sqrt{-5})$ asalıdır. $5$ asalı $\mathbb{Q}(i)$'de parçalanır, dolayısıyla $L$'nin onun üstünde en az iki asalı vardır ve $(\sqrt{-5})$ tam parçalanır. $11$ asalı $\mathbb{Q}(\sqrt5)$'te parçalanır, dolayısıyla $(11)$, $L$'de tam parçalanır. $29$ asalı $20$ modülünde $9$'dur ve $L$'de tam parçalanır (@exr:ramk-i-sqrt5); $K$'deki çarpanları da öyledir.
:::

::: solution exr:ramk-frobenius-23
1. @prop:ramk-cycles gereğince $p$ modülündeki kökleri sayıyoruz. $p = 2, 3, 13, 29, 31$ için hiç kök yoktur. Demek ki polinom indirgenemezdir, devir uzunluğu $3$'tür ve $L$'de $f = 3$, $g = 2$'dir. $p = 5, 7, 11, 17, 19$ için tek bir kök vardır: $2$, $5$, $6$, $5$ ve $6$. Demek ki bir Frobenius elemanı bir transpozisyondur ve $f = 2$, $g = 3$'tür.
2. $f$ sayısı ancak ve ancak Frobenius elemanları transpozisyon, yani tek permütasyon ise çift sayıdır. Diskriminantın karekökü, $i < j$ için $a_i - a_j$ farklarının çarpımıdır ve tek olan bir permütasyon onun işaretini değiştirir. Demek ki $f$ ancak ve ancak $p$'nin $\mathbb{Q}(\sqrt{-23})$ üzerindeki Frobenius elemanı $1$ değilse çift sayıdır. $q = 23$ ve $q^* = -23$ ile @thm:ramk-reciprocity gereğince bu, $p$'nin $23$ modülünde bir kare olmadığı anlamına gelir. Teoremin ispatı gereğince bu, $p = 2$ için de geçerlidir. $23$ modülündeki kareler $1, 2, 3, 4, 6, 8, 9, 12, 13, 16, 18$'dir ve $2$, $3$, $13$, $29 \equiv 6$ ve $31 \equiv 8$'i içerirler.
3. Kübik cisimde $(23) = \mathfrak{p}^2\mathfrak{q}$'dur (@chk:ramk-discriminant). Demek ki $e$ çift sayıdır ve $g \geq 2$'dir. $efg = 6$'dan $e = 2$, $f = 1$ ve $g = 3$ elde ederiz.
:::

::: solution exr:ramk-three-quadratics
$13$, $17$ ve $221 = 13 \cdot 17$'nin hiçbiri $\mathbb{Q}$'da bir kare değildir, dolayısıyla rasyonel kök yoktur. $p = 2$ için $x = 1$ alın. $13$ modülünde $17 \equiv 2^2$'dir ve $17$ modülünde $13 \equiv 8^2$'dir. Başka bir $p$ için, $13$ ve $17$, $p$ modülünde kare değilse çarpımları $221$ bir karedir, çünkü Legendre sembolü çarpımsaldır.

$L = \mathbb{Q}(\sqrt{13}, \sqrt{17})$ olsun. Grubunun mertebesi $4$'tür ve grup devirli değildir. Dallanmamış bir asalın $D$ ayrışma grubu devirlidir, dolayısıyla $\lvert D \rvert \leq 2$'dir. Dallanan asallar $13$ ve $17$'dir. $13$, $\mathbb{Q}(\sqrt{17})$'de ve $17$, $\mathbb{Q}(\sqrt{13})$'te parçalandığından bunlar için $\lvert D \rvert = ef = 2$'dir. Demek ki $L^D$ cismi $\mathbb{Q}(\sqrt{13})$, $\mathbb{Q}(\sqrt{17})$ ve $\mathbb{Q}(\sqrt{221})$'den birini içerir ve @prop:ramk-split-subfield gereğince $p$ onun içinde parçalanır. Bu, üç çarpandan birinin bir kökünü verir.
:::

::: solution exr:ramk-infinitely-many
$L$, $K$'nin Galois kapanışı olsun ve bir $a$ tam sayısı ile onun $f(x)$ minimal polinomu için $L = \mathbb{Q}(a)$ olsun.

*Bir $f(m)$ değerini bölen ve $\operatorname{disc} f$'yi bölmeyen bir $p$ asalı $K$'de tam parçalanır.* Böyle bir $p$, $a$'nın indeksini bölmez ve $p$ dallanmamıştır. $\bar f(x)$ polinomunun bir kökü vardır, dolayısıyla $L$'nin $p$'nin üstündeki bir asalı için $f = 1$'dir. @thm:ramk-transitive gereğince hepsi için $e = f = 1$'dir. Demek ki $p$, $L$'de, o zaman $K$'de de tam parçalanır.

*Sonsuz sayıda asal, $f(x)$'in değerlerini böler.* $f(0) = 0$ ise $f(x) = x$'tir ve bu açıktır. Değilse $c = f(0)$ olsun ve yalnızca $p_1, \dots, p_s$'nin değerleri böldüğünü varsayalım. $P$ bunların çarpımı olsun. O zaman $f(cPt) = c\,(1 + P\,w(t))$ olur; burada $w(t)$, katsayıları tam sayı olan ve sabit olmayan bir polinomdur. Büyük bir $t$ tam sayısı için $1 + P\,w(t)$ sayısı $\pm 1$ değildir. Bir asal böleni vardır ve bu, $p_i$'lerden hiçbiri değildir. Bu bir çelişkidir. $\operatorname{disc} f$'yi yalnızca sonlu sayıda asal böler, dolayısıyla iddia çıkar.
:::

::: solution exr:ramk-root-everywhere
1. $p = 3$ ise $1$, $x^2 + x + 1$'in bir köküdür. $p \equiv 1 \pmod 3$ ise $\mathbb{F}_p^\times$'in mertebesi $3$ olan bir elemanı vardır ve bu, $x^2 + x + 1$'in bir köküdür. $p \equiv 2 \pmod 3$ ise küp alma $\mathbb{F}_p$'nin birebir örten bir dönüşümüdür ve $x^3 = 2$'nin bir çözümü vardır. Rasyonel kök yoktur.
2. Önce $f$'yi sadeleştiriyoruz. $c$ baş katsayı ve $n$ derece ise $c^{n-1}f(x/c)$ moniktir ve katsayıları tam sayıdır. $r$, $f$'nin $p$ modülünde bir kökü ise $cr$ yeni polinomun bir köküdür ve hiçbir kök rasyonel değildir. Tekrarlanan indirgenemez çarpanları da kaldırabiliriz. Demek ki $f$ monik ve kökleri birbirinden farklı olsun; $L$ parçalanma cismi ve $G$ grubu olsun. Chebotarev teoremi gereğince her $\sigma \in G$ için, Frobenius sınıfında $\sigma$ bulunan bir $p \nmid \operatorname{disc} f$ asalı vardır. $f$'nin $p$ modülünde bir kökü olduğundan derecesi $1$ olan bir çarpanı vardır. @prop:ramk-cycles gereğince $\sigma$'nın uzunluğu $1$ olan bir devri vardır.
3. $f$, 2. maddedeki gibi olsun. $f$ indirgenemezse ve derecesi $n \geq 2$ ise $G$ kökler üzerinde geçişlidir. Burnside lemması (A3, @thm:act-burnside) gereğince $G$'nin bir elemanının sabit bıraktığı köklerin sayısı ortalama $1$'dir. Birim elemanınki $n > 1$'dir, dolayısıyla bir elemanınki sıfırdır. Bu, 2. madde ile çelişir. Demek ki $f$ indirgenebilirdir ve derecesi $1$ olan çarpanı yoktur. $2$ ve $3$ derecelerinde bu olanaksızdır, $4$ derecesinde ise derecesi $2$ olan iki farklı çarpan vardır. $H_1$ ve $H_2$, $G$'nin birinci ve ikinci çarpanın köklerini sabit bırakan alt grupları olsun. Bunlar has alt gruplardır. $G$'nin, ikinci dereceden bir çarpanın bir kökünü sabit bırakan bir elemanı her iki kökü de sabit bırakır. Demek ki 2. madde gereğince $G$'nin her elemanı $H_1$'de ya da $H_2$'dedir. Bir grup iki has alt grubun birleşimi değildir: $\sigma \notin H_1$ ve $\tau \notin H_2$ alın. O zaman $\sigma \in H_2$ ve $\tau \in H_1$'dir ve $\sigma\tau$ ikisinde de değildir. Demek ki derece en az $5$'tir.
:::

::: solution exr:ramk-compute-23
$10\,000$'den küçük $1229$ asal vardır, dolayısıyla $1228$ tanesi kalır. @alg:ramk-frobenius algoritmasındaki `Frobenius` fonksiyonu şunları verir:

| biçim | asallar | oran | öngörülen |
| --- | --- | --- | --- |
| tam parçalanır | 193 | 0.1572 | 0.1667 |
| normlar $p$ ve $p^2$ | 627 | 0.5106 | 0.5000 |
| atıl | 408 | 0.3322 | 0.3333 |

Grup $S_3$'tür, çünkü $-23$ diskriminantı bir kare değildir. Tam parçalanan ilk beş asal $59$, $101$, $167$, $173$ ve $211$'dir.
:::

::: solution exr:ramk-lean
Tek üreteçli iki idealin çarpımını, üreteçlerin çarpımı üretir. İkinci iddia için $(2 + i) = (2 - i)$ olsaydı $2 + i = (2 - i)c$ olurdu. $c = a + bi$'nin gerçek ve sanal kısımları $2 = 2a + b$ ve $1 = 2b - a$'yı sağlar. Demek ki $5a = 3$ olur; bu olanaksızdır ve bunu `omega` bulur.

```lean
import Mathlib

example :
    Ideal.span {(5 : GaussianInt)} =
        Ideal.span {(⟨2, 1⟩ : GaussianInt)} *
          Ideal.span {(⟨2, -1⟩ : GaussianInt)} ∧
      Ideal.span {(⟨2, 1⟩ : GaussianInt)} ≠
        Ideal.span {(⟨2, -1⟩ : GaussianInt)} := by
  constructor
  · rw [Ideal.span_singleton_mul_span_singleton]
    congr 2
  · intro h
    have h1 : (⟨2, 1⟩ : GaussianInt) ∈
        Ideal.span {(⟨2, -1⟩ : GaussianInt)} :=
      h ▸ Ideal.mem_span_singleton_self _
    obtain ⟨c, hc⟩ := Ideal.mem_span_singleton.mp h1
    have hre := congrArg Zsqrtd.re hc
    have him := congrArg Zsqrtd.im hc
    simp only [Zsqrtd.re_mul, Zsqrtd.im_mul] at hre him
    omega
```
:::
