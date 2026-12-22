---
title: "Çözümler"
source: content/T2-algebraic-number-theory/07-unit-theorem/solutions.md
source_hash: "9ca91fe5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:unth-opening
1. Üsleri çift sayı olan kuvvetlerin, çünkü $\operatorname{N}(1 + \sqrt2) = -1$'dir. $(1 + \sqrt2)^3 = 7 + 5\sqrt2$'dir ve tersi $5\sqrt2 - 7$'dir.
2. Normu $4 - 3 = 1$ olan $2 + \sqrt3$.
3. $\sqrt[3]3 - 1$, $(x + 1)^3 - 3$'ün bir köküdür, dolayısıyla normu $2$'dir ve bir birim değildir. $\sqrt[3]9 - 2$, $(x + 2)^3 - 9$'un bir köküdür, dolayısıyla normu $1$'dir ve bir birimdir.
:::

::: answer chk:unth-log
1. $\operatorname{Log}_K(\eta) = (0.881\ldots, -0.881\ldots)$. $H$, $x_1 + x_2 = 0$ doğrusudur ve $\Lambda_K$ bu vektörün tam sayı katlarından oluşur.
2. Bir tane karmaşık gömme çifti vardır, dolayısıyla $\operatorname{Log}_K(1 + i) = 2\log\sqrt2 = \log2$'dir. Koordinatların toplamı $\log\lvert\operatorname{N}(\alpha)\rvert$'dır ve yalnızca normu $\pm1$ olan elemanlar için $0$'dır.
3. Birincisi bir grup değildir: $\alpha = 2$ için görüntünün ters işaretlisi, normu $\pm2^{-n}$ olan bir tam sayıya ait olurdu. İkincisi, $x \in \mathbb{Q}^{\times}$ olan bütün $\log\lvert x\rvert$'lerin kümesidir. $\mathbb{R}$'de yoğundur, dolayısıyla ayrık değildir.
:::

::: answer chk:unth-dirichlet
1. İmzalar $(2, 1)$, $(0, 2)$ ve $(n, 0)$'dır. Ranklar $2$, $1$ ve $n - 1$'dir.
2. Burada $r = 0$'dır ve hiçbir $i \neq k$ indisi yoktur. Dizinin herhangi bir yerde küçülmesi gerekmez ve bir idealin iki üretecinin oranı, mutlak değeri $1$ olan bir birimdir.
3. Örneğin satırları $(1, -1)$ ve $(-1, 1)$ olan matris. Son adımda $\sum_ja_{ij} > 0$ sağlanmaz ve $x = (1, 1)$, $Ax = 0$'ın bir çözümüdür.
:::

::: answer chk:unth-regulator
1. $R_K = \log(2 + \sqrt3) = 1.316\ldots$. $7 + 4\sqrt3 = (2 + \sqrt3)^2$ olduğundan indeks $2$'dir.
2. Logaritmalar $kv_1 + v_2$ ve $lv_1 + v_2$'dir. Katsayıların determinantı $k - l$'dir. Demek ki koşul $k - l = \pm1$'dir.
3. Önceki gibi $(-0.809\ldots)(-0.220\ldots) - (0.588\ldots)(-0.588\ldots) = 0.178\ldots + 0.346\ldots = 0.525\ldots$.
:::

::: answer chk:unth-finding
1. Normlar $6$ ve $-6$'dır. Oran $\frac{4 + \sqrt{10}}{2 + \sqrt{10}} = \frac{(4 + \sqrt{10})(\sqrt{10} - 2)}{6} = \frac{1 + \sqrt{10}}3$'tür ve bu, halkada değildir. Demek ki iki ideal farklıdır. $2 - \sqrt{10}$ eşleniğinin normu da $-6$'dır ve $\frac{4 + \sqrt{10}}{2 - \sqrt{10}} = -(3 + \sqrt{10})$ bir birimdir.
2. $(\sqrt[3]9 - 2)^{-1} = 4 + 3\sqrt[3]3 + 2\sqrt[3]9 = 12.48\ldots$. Burada $A_K = (219/4)^{1/3} = 3.79\ldots$'dur ve $A_K^2 = 14.41\ldots$ daha büyüktür. Demek ki $\sqrt[3]9 - 2$'nin tersi temel birimdir.
3. $A_K = 44^{1/3} = 3.53\ldots$, $A_K^2 = 12.4\ldots$ ve $A_K^3 = 44$'tür. Demek ki $k \leq 2$'dir: $u$ birimi $\varepsilon_1$ ya da $\varepsilon_1^2$'dir.
:::

::: answer chk:unth-cm
1. $K^+ = \mathbb{Q}$ ile $\mathbb{Q}(\sqrt{-5})$, $K^+ = \mathbb{Q}(\zeta_7 + \zeta_7^{-1})$ ile $\mathbb{Q}(\zeta_7)$ ve $K^+ = \mathbb{Q}(\sqrt2)$ ile $\mathbb{Q}(\sqrt2, \sqrt{-3})$. $\mathbb{Q}(\sqrt[4]2)$ cisminin gerçek gömmeleri vardır.
2. $1 + \zeta_5 = \zeta_5^3(\zeta_5^{-3} + \zeta_5^{-2}) = \zeta_5^3 \cdot 2\cos(4\pi/5) = -\zeta_5^3\varphi$'dir, çünkü $2\cos(\pi/5) = \varphi$'dir.
3. $m = 2$'dir, indeks $2$'dir ve $\mathbb{Q}(\sqrt3)$'ün temel birimi $2 + \sqrt3$'tür. @eq:unth-cm-regulator gereğince $R_K = \log(2 + \sqrt3) = 1.316\ldots$'dır.
:::

::: answer chk:unth-s-units
1. $x^3 - 2 \equiv x^3 \pmod 2$ olduğundan $2$'nin üstünde tek bir asal vardır. $5$ modülünde $x^3 - 2$ polinomu, $(x - 3)$ ile indirgenemez bir ikinci derece polinomun çarpımıdır, dolayısıyla $5$'in üstünde iki asal vardır. Rank $1 + 3 = 4$'tür.
2. $3$'ün üstündeki asallar $\mathfrak{p}_3 = (3, 1 + \sqrt{-5})$ ve onun $\bar{\mathfrak{p}}_3$ eşleniğidir. Hiçbiri esas değildir, çünkü $x^2 + 5y^2 = 3$'ün çözümü yoktur. Sınıf sayısı $2$'dir, dolayısıyla $\mathfrak{p}_3^2$ ve $\mathfrak{p}_3\bar{\mathfrak{p}}_3 = (3)$ esastır. $\mathfrak{p}_3^2 = (2 - \sqrt{-5})$'tir: $2 - \sqrt{-5}$'in normu $9$'dur, $2 - \sqrt{-5} = 3 - (1 + \sqrt{-5})$ olduğundan $\mathfrak{p}_3$'tedir ve $3$'e bölünmez. Bir $S$-birimin $(k, l)$ üsleri için $k + l$ çift sayıdır ve $(2, 0)$, $(1, 1)$ bu çiftlerin bir tabanıdır. Demek ki $-1$, $3$ ve $2 - \sqrt{-5}$ üreteçlerdir.
3. $1 + 1 = 2$'den @ex:unth-two örneğinin üç çözümü gelir. $1 + 2 = 3$'ten $(\frac13, \frac23)$, $(\frac23, \frac13)$, $(3, -2)$, $(-2, 3)$, $(\frac32, -\frac12)$ ve $(-\frac12, \frac32)$ gelir.
:::

::: answer chk:unth-norm-equations
1. $E_1 = \{1, -1, i, -i\}$'dir, çünkü sıfırdan farklı elemanların normları pozitiftir. Normu $5$ olan idealler $(2 + i)$ ve $(2 - i)$'dir. Demek ki her birinin dört elemanı olan iki sınıf vardır: $\pm(2 + i), \pm(1 - 2i)$ ve $\pm(2 - i), \pm(1 + 2i)$.
2. Hayır, çünkü bir kare $3$ modülünde hiçbir zaman $2$ değildir. Normu $1$ olan biricik ideal $(1)$ idealidir. $x^2 - 3y^2 = 1$ için tek bir sınıf verir, $x^2 - 3y^2 = -1$ için ise hiç sınıf vermez.
3. $\varphi^2 = (3 + \sqrt5)/2$ ve $\varphi^3 = 2 + \sqrt5$'tir. Demek ki $k = 3$'tür.
:::

## Alıştırmalar

::: solution exr:unth-ranks
$\mathbb{Q}(\zeta_7)$'nin derecesi $6$'dır ve gerçek gömmesi yoktur, çünkü bir gerçek cisim yalnızca $\pm1$ birim köklerini içerir. Demek ki imza $(0, 3)$ ve $r = 2$'dir. $\mathbb{Q}(\sqrt[3]2)$'nin imzası $(1, 1)$'dir ve $r = 1$'dir. $\mathbb{Q}(\sqrt2, \sqrt3)$'ün imzası $(4, 0)$'dır ve $r = 3$'tür.
:::

::: solution exr:unth-minus-three
Tam sayılar $a \equiv b \pmod 2$ olan $u = (a + b\sqrt{-3})/2$'lerdir ve $(a^2 + 3b^2)/4$ normu pozitiftir. Demek ki $u$ ancak ve ancak $a^2 + 3b^2 = 4$ ise bir birimdir. Çözümler $a = \pm2$, $b = 0$ ve $a = \pm1$, $b = \pm1$'dir. Bunlar $\pm1$, $(\pm1 \pm \sqrt{-3})/2$ altı sayısıdır.
:::

::: solution exr:unth-not-square
Her iki sayının da normu $1 - 2 = -1$'dir, çünkü bir kuadratik cisimde $\operatorname{N}(-1) = 1$'dir. Bir $\beta^2$ karesinin normu $\operatorname{N}(\beta)^2 \geq 0$'dır. Demek ki ikisi de bir kare değildir.
:::

::: solution exr:unth-finite
@thm:unth-dirichlet gereğince birimler grubu ancak ve ancak $r_1 + r_2 = 1$ ise sonludur. Demek ki $(r_1, r_2)$, $(1, 0)$ ya da $(0, 1)$'dir ve $r_1 + 2r_2$ derecesi $1$ ya da $2$'dir. Birinci durumda $K = \mathbb{Q}$'dur. İkinci durumda $K$, gerçek gömmesi olmayan bir kuadratik cisimdir, dolayısıyla bir sanal kuadratik cisimdir.
:::

::: solution exr:unth-fundamental
@thm:unth-dirichlet gereğince $\Lambda_K$ kafesinin bir $v_1, \dots, v_r$ tabanı vardır. $\operatorname{Log}_K(\varepsilon_i) = v_i$ olan $\varepsilon_i$ birimlerini seçin. O zaman $s = r$ ile @eq:unth-form iddianın kendisidir.

Şimdi $\varepsilon_1, \dots, \varepsilon_r$ herhangi birimler ve $w_i = \operatorname{Log}_K(\varepsilon_i)$ olsun. Her birimin bir $\zeta\varepsilon_1^{k_1}\cdots\varepsilon_r^{k_r}$ biçimi varsa onun $\operatorname{Log}_K$'si $\sum_ik_iw_i$'dir, dolayısıyla $w_i$'ler $\Lambda_K$'yi üretir. Tersine, $w_i$'ler $\Lambda_K$'yi üretsin. $r$ boyutlu $H$ uzayını gererler, dolayısıyla doğrusal bağımsızdırlar. Bir $u$ birimi için $\operatorname{Log}_K(u) = \sum_ik_iw_i$ olan biricik $k_i$ tam sayıları vardır. O zaman $\zeta = u\varepsilon_1^{-k_1}\cdots\varepsilon_r^{-k_r}$, $\operatorname{Log}_K$'nin $\mu_K$ çekirdeğindedir ve $u$ ile $k_i$'ler tarafından belirlenir.
:::

::: solution exr:unth-regulator
$w_1, \dots, w_r$, $M$'nin satırları olsun ve $N$, satırları $w_1, \dots, w_r$ ve $e = (1, \dots, 1)/\sqrt{r + 1}$ olan $(r + 1) \times (r + 1)$ matris olsun.

1\. ve 3. maddeler. Bir $j$ sütunu seçin ve öteki bütün sütunları ona ekleyin. $N$'nin determinantı değişmez. Her $w_i$'nin koordinatlarının toplamı $0$'dır, dolayısıyla $j$ sütunu artık ilk $r$ satırda $0$'dır, son satırda ise $(r + 1)/\sqrt{r + 1} = \sqrt{r + 1}$'dir. $j$ sütununa göre açarız ve şunu elde ederiz:
$$ \lvert\det N\rvert = \sqrt{r + 1}\,\lvert\det M_j\rvert , $$
burada $M_j$, $j$ sütunu silinmiş $M$'dir. Sol taraf $j$'ye bağlı değildir; bu 1. maddedir. $e$ vektörünün uzunluğu $1$'dir ve $H$'ye diktir. Demek ki $w_1, \dots, w_r, e$'nin hücresinin hacmi olan $\lvert\det N\rvert$, $w_1, \dots, w_r$'nin $H$'deki hücresinin hacminin $1$ katıdır. Bu 3. maddedir.

2\. madde. Bir temel birimler sistemi için $w_i$'ler $\Lambda_K$'yi üretir, dolayısıyla $H$'nin bir tabanıdır. $e$ ile birlikte $\mathbb{R}^{r+1}$'in bir tabanıdırlar. Demek ki $\det N \neq 0$'dır ve sayı pozitiftir. $w_1', \dots, w_r'$ ikinci bir sisteme aitse her ikisi de $\Lambda_K$ serbest Abel grubunun tabanıdır. Demek ki determinantı $\pm1$ olan bir $B$ tam sayı matrisi ile $M' = BM$ olur (A3, @prop:fab-unimodular). Her iki tarafta son sütunu siler ve $\lvert\det M_{r+1}'\rvert = \lvert\det B\rvert\lvert\det M_{r+1}\rvert = \lvert\det M_{r+1}\rvert$ elde ederiz.
:::

::: solution exr:unth-minus-23
1. $n = 3$ ile @prop:nrmd-trinomial gereğince $x^3 - x - 1$'in diskriminantı $-(27 - 4) = -23$'tür. Karesizdir, dolayısıyla $\mathcal{O}_K = \mathbb{Z}[a]$ ve $d_K = -23$'tür (@cor:nrmd-squarefree). $a^3 - a = 1$'den $a(a^2 - 1) = 1$ elde ederiz, dolayısıyla $a^2 - 1 = a^{-1}$'dir.
2. $\varepsilon$ birimi gerçektir ve $\pm1$ değildir, dolayısıyla derecesi $3$'tür. $d_K < 0$ olduğundan öteki eşlenikler $z$ ve $\bar z$'dir ve $\varepsilon\lvert z\rvert^2$ normdur. Pozitiftir, dolayısıyla $1$'dir ve $\lvert z\rvert = \varepsilon^{-1/2}$'dir. İz $s = \varepsilon + 2\operatorname{Re}z \geq \varepsilon - 2\varepsilon^{-1/2} > 1 - 2 = -1$'dir. Bir tam sayıdır, dolayısıyla $s \geq 0$'dır.

$g$ polinomunun biricik gerçek kökü $\varepsilon$'dur, dolayısıyla gerçek $y < \varepsilon$ için $g(y) < 0$ ve $y > \varepsilon$ için $g(y) > 0$'dır. Şimdi $g(1) = t - s < 0$'dır, dolayısıyla $t \leq s - 1$ olur. $a^3 - 1 = a$ ile şunu elde ederiz:
$$ g(a) = a - sa^2 + ta \leq a - sa^2 + (s - 1)a = -sa(a - 1) \leq 0 . $$
Ama $a \geq \varepsilon$, $g(a) \geq 0$ verir. Demek ki $g(a) = 0$ ve $a = \varepsilon$'dur. Buradan hiçbir birim $1$ ile $a$'nın kesin olarak arasında değildir ve $a$ temel birimdir.
:::

::: solution exr:unth-sqrt-ten
$10 \equiv 2 \pmod 4$ olduğundan $\mathcal{O}_K = \mathbb{Z}[\sqrt{10}]$'dur. $u = x + y\sqrt{10} > 1$ bir birim olsun. O zaman $\lvert u'\rvert = 1/u < 1$'dir, dolayısıyla $2x = u + u' > 0$ ve $2y\sqrt{10} = u - u' > 0$ olur. Buradan $x, y \geq 1$ ve $x^2 = 10y^2 \pm 1$ çıkar. $y = 1$ için bu, $x = 3$ verir ve daha büyük $y$ için $x$ de daha büyüktür. Demek ki normu $-1$ olan $3 + \sqrt{10}$, $1$'den büyük en küçük birimdir. Temel birim odur ve $R_K = \log(3 + \sqrt{10}) = 1.818\ldots$'dir.
:::

::: solution exr:unth-gauss-s-units
Asallar $(1 + i)$, $(2 + i)$ ve $(2 - i)$'dir ve hepsi esastır. Burada $r = 0$'dır, dolayısıyla rank $3$'tür ve $S$-birimler, $0 \leq k \leq 3$ ve $a, b, c \in \mathbb{Z}$ olmak üzere $i^k(1 + i)^a(2 + i)^b(2 - i)^c$'dir.

$\operatorname{N}(3 + i) = 10$ ve $3 + i = (1 + i)(2 - i)$'dir. Ayrıca $10 = 2 \cdot 5 = -i(1 + i)^2(2 + i)(2 - i)$'dir. Demek ki şu geçerlidir:
$$ \frac{3 + i}{10} = \frac{1}{-i(1 + i)(2 + i)} = i\,(1 + i)^{-1}(2 + i)^{-1} . $$
:::

::: solution exr:unth-finite-index
$\varepsilon_1, \dots, \varepsilon_r$ temel birimler, $\zeta_i \in \mu_K$ ve $A = (a_{ij})$ bir tam sayı matrisi olmak üzere $\eta_i = \zeta_i\prod_j\varepsilon_j^{a_{ij}}$ olsun. $\zeta\prod_j\varepsilon_j^{k_j} \mapsto (k_1, \dots, k_r)$ dönüşümü, $\mathcal{O}_K^{\times}$'ten $\mathbb{Z}^r$'nin üzerine giden, çekirdeği $\mu_K$ olan bir homomorfizmadır. $\mu_K\langle\eta_1, \dots, \eta_r\rangle$'yi $A$'nın satırlarının ürettiği gruba gönderir. Demek ki alt grubun indeksi, $A$'nın satır grubunun $\mathbb{Z}^r$'deki indeksidir.

$D$ ve $D_0$, son sütun silinmiş olarak, $\eta_i$'lerin ve $\varepsilon_j$'lerin logaritmalarının determinantları olsun. Birincinin matrisi $A$ ile ikincinin matrisinin çarpımıdır, dolayısıyla $D = \det A \cdot D_0$ ve $\lvert D_0\rvert = R_K$'dir. $\operatorname{Log}_K(\eta_i)$ vektörleri doğrusal bağımsızdır, dolayısıyla @prop:unth-regulator önermesinin 3. maddesi için yapılan hesap gereğince $D \neq 0$'dır. Buradan $\det A \neq 0$'dır ve indeks $\lvert\det A\rvert = \lvert D\rvert/R_K$'dir (A3, @prop:fab-index-det).
:::

::: solution exr:unth-artin
1. $u \neq \pm1$ gerçek sayısı bir birimdir, dolayısıyla rasyonel değildir ve derecesi $3$'tür. Demek ki $1, u, u^2$, $K$'nin bir tabanıdır ve @thm:nrmd-index gereğince $\mathbb{Z}[u]$'nun indeksi sonludur ve $\lvert\operatorname{disc}\mathbb{Z}[u]\rvert \geq \lvert d_K\rvert$'dir. $d_K < 0$ olduğundan öteki $z, \bar z$ eşlenikleri gerçek değildir. $u\lvert z\rvert^2$ normu pozitiftir, dolayısıyla $1$'dir ve $\lvert z\rvert = u^{-1/2} = x^{-1}$'dir. $z = x^{-1}e^{i\varphi}$ yazın. O zaman şunlar geçerlidir:
$$ \lvert u - z\rvert^2 = x^4 - 2xc + x^{-2} = 2x(\xi - c), \qquad \lvert z - \bar z\rvert^2 = 4x^{-2}(1 - c^2) . $$
Diskriminant $(u - z)^2(u - \bar z)^2(z - \bar z)^2$'dir. Mutlak değeri $4x^2(\xi - c)^2 \cdot 4x^{-2}(1 - c^2) = 16(1 - c^2)(\xi - c)^2$'dir.
2. $x > 1$ olduğundan $x^3 + x^{-3} > 2$, dolayısıyla $\xi > 1$'dir. $g(c) = (1 - c^2)(\xi - c)^2$ ve $h(c) = 2c^2 - \xi c - 1$ olsun. O zaman şu geçerlidir:
$$ g'(c) = -2c(\xi - c)^2 - 2(1 - c^2)(\xi - c) = 2(\xi - c)h(c) . $$
$h(-\frac12) = \frac12(\xi - 1) > 0$, $h(0) = -1 < 0$ ve $h(1) = 1 - \xi < 0$'dır. $h$'nin grafiği, kolları yukarıya açılan bir paraboldür. Demek ki $h$'nin $(-\frac12, 0)$'da tek bir $c_0$ sıfırı vardır, $[-1, c_0)$'da pozitif ve $(c_0, 1]$'de negatiftir. Buradan $g$ en büyük değerini $c_0$'da alır. Orada $\xi c_0 = 2c_0^2 - 1$'dir, dolayısıyla $(\xi - c_0)^2 = \xi^2 + 2 - 3c_0^2$ ve $c_0^2\xi^2 = 4c_0^4 - 4c_0^2 + 1$ olur. Bu şunu verir:
$$ g(c_0) = (1 - c_0^2)(\xi^2 + 2 - 3c_0^2) = \xi^2 + 1 - c_0^2 - c_0^4 . $$
3. $c_1 = -\frac1{2x^3}$ olsun; bu, $(-\frac12, 0)$'da bir sayıdır. O zaman şu geçerlidir:
$$ h(c_1) = \frac{x^{-6}}2 + \frac{1 + x^{-6}}4 - 1 = \frac34(x^{-6} - 1) < 0 . $$
Demek ki $c_0 < c_1 < 0$ ve $4c_0^2 > 4c_1^2 = x^{-6} = u^{-3}$'tür. Şimdi $16\xi^2 = 4(x^3 + x^{-3})^2 = 4u^3 + 8 + 4u^{-3}$'tür. Hepsi birlikte şunu verir:
$$ \lvert d_K\rvert \leq \lvert\operatorname{disc}\mathbb{Z}[u]\rvert \leq 4u^3 + 24 + 4u^{-3} - 16c_0^2 - 16c_0^4 < 4u^3 + 24 . $$
:::

::: solution exr:unth-cm
1. $w = u/\bar u$ olsun. $\bar u = c(u)$ sayısı da bir birimdir, dolayısıyla $w$ bir cebirsel tam sayıdır. @eq:unth-conjugation gereğince $K$'nin her $\sigma$ gömmesi için $\lvert\sigma(\bar u)\rvert = \lvert\overline{\sigma(u)}\rvert = \lvert\sigma(u)\rvert$'dur. Demek ki $w$'nin bütün eşleniklerinin mutlak değeri $1$'dir ve $w$ bir birim köktür (@thm:nfld-kronecker).
2. 1\. madde gereğince $\phi(u) = u/\bar u$ olan $\phi \colon E \to \mu_K$ dönüşümü bir homomorfizmadır. Çekirdeği, $\bar u = u$ olan birimlerden oluşur ve bunlar $K^+$'dadır. Demek ki çekirdek $E^+$'dır. $\zeta \in \mu_K$ için $\bar\zeta = \zeta^{-1}$, dolayısıyla $\phi(\zeta) = \zeta^2$'dir. Buradan $\phi(\mu_KE^+) = \mu_K^2$ olur. Bir $\zeta \in \mu_K$ için $\phi(u) = \zeta^2$ ise $\phi(u\zeta^{-1}) = 1$'dir, dolayısıyla $u\zeta^{-1} \in E^+$ ve $u \in \mu_KE^+$ olur. Demek ki $\mu_KE^+$, $\phi(u)$'nun $\mu_K^2$'de olduğu bütün $u$'ların kümesidir. $E \to \mu_K/\mu_K^2$ homomorfizmasının çekirdeğidir. $\mu_K$ grubu, mertebesi çift sayı olan bir devirli gruptur (@prop:nfld-roots-of-unity), dolayısıyla $\mu_K/\mu_K^2$'nin mertebesi $2$'dir. Buradan indeks $1$ ya da $2$'dir ve ancak ve ancak bir $\phi(u)$, $\mu_K^2$'de değilse $2$'dir.
:::

::: solution exr:unth-cyclic-cubic
$K$'nin bütün gömmelerinin görüntüsü aynıdır. Derece tek sayıdır, dolayısıyla bir gerçek gömme vardır ve üçü de gerçektir. $\sigma_1$ bunlardan biriyse ötekiler $\sigma_1\sigma$ ve $\sigma_1\sigma^2$'dir. Demek ki bu sırayla $v = \operatorname{Log}_K(u) = (l_1, l_2, l_3)$ için, $T^3 = 1$ olan bir $T$ doğrusal dönüşümü ile $\operatorname{Log}_K(\sigma(u)) = (l_2, l_3, l_1) = Tv$ olur. $K$'deki birim kökler $\pm1$'dir, dolayısıyla $v \neq 0$'dır.

$v$ ve $Tv$'nin doğrusal bağımlı olduğunu varsayın. O zaman $c \in \mathbb{R}$ ile $Tv = cv$ ve $v = T^3v = c^3v$, dolayısıyla $c = 1$ olur. O zaman $l_1 = l_2 = l_3$'tür ve $0$ toplamı $v = 0$ verir, bu ise bir çelişkidir. Demek ki bağımsızdırlar ve $r = 2$ ile @exr:unth-finite-index alıştırması sonlu indeksi verir. Aynısı, grubu yine üreten $\sigma^2$ için de geçerlidir.

Bir gerçek kuadratik cisimde $u\sigma(u) = \pm1$'dir. Demek ki $\operatorname{Log}_K(\sigma(u)) = -\operatorname{Log}_K(u)$'dur ve ikisi her zaman bağımlıdır, örneğin $u = 1 + \sqrt2$ için.
:::

::: solution exr:unth-zeta-8
$\zeta = (1 + i)/\sqrt2$ sayısı bir ilkel sekizinci birim köktür ve minimal polinomu $x^4 + 1$ olmak üzere $K = \mathbb{Q}(\zeta)$'dır. $w$, $\mu_K$'nin mertebesi olsun. O zaman $8$, $w$'yi böler ve Euler fonksiyonunun $\varphi(w)$ değeri $4$'ü böler (@prop:nfld-roots-of-unity), dolayısıyla $w = 8$'dir. $\lambda = 1 - \zeta$'nın normu, $x^4 + 1$'in $1$'deki $2$ değeridir ve $\lambda/\bar\lambda = -\zeta = \zeta^5$'tir.

İndeksin $2$ olduğunu varsayın. @prop:unth-cm gereğince, $k$ tek sayı olmak üzere $u/\bar u = \zeta^k$ olan bir $u$ birimi vardır. O zaman $\beta = u/\lambda$ için $\beta/\bar\beta = \zeta^{k-5}$ olur; $k - 5 = 2j$ üssü çift sayıdır. Demek ki $\gamma = \zeta^{-j}\beta$, $\gamma = \bar\gamma$'yı sağlar ve $\gamma \in K^+ = \mathbb{Q}(\sqrt2)$'dir. Buradan $\operatorname{N}_{K/\mathbb{Q}}(\gamma) = \operatorname{N}_{K^+/\mathbb{Q}}(\gamma)^2$ bir rasyonel sayının karesidir. Öte yandan $K$'den gelen normlar pozitiftir, dolayısıyla $\operatorname{N}_{K/\mathbb{Q}}(\gamma) = 1/\operatorname{N}_{K/\mathbb{Q}}(\lambda) = \frac12$'dir. Bu bir kare değildir, bu ise bir çelişkidir. Demek ki indeks $1$'dir. $m = 2$ ile @eq:unth-cm-regulator gereğince $R_K = 2\log(1 + \sqrt2) = 1.762\ldots$ elde ederiz.
:::

::: solution exr:unth-two-three
$x + y = 1$ bir çözüm olsun. Ortak çarpanı olmayan $p, p', q$ tam sayıları ile $x = p/q$ ve $y = p'/q$ yazın. O zaman $p + p' = q$'dur, dolayısıyla üçünden herhangi ikisi aralarında asaldır. Her $\ell \neq 2, 3$ asalı için $v_\ell(p) = v_\ell(p') = v_\ell(q)$'dur. Demek ki böyle hiçbir asal bunlardan birini bölmez ve her biri $\pm2^a3^b$'dir. $p + p' - q = 0$'da mutlak değeri en büyük olan terimin mutlak değeri, öteki iki mutlak değerin toplamıdır. Demek ki mutlak değerler, $A + B = C$ olmak üzere $A \leq B < C$'dir.

$A, B, C$'den en çok biri $2$'ye ve en çok biri $3$'e bölünür. Demek ki bunlardan biri $1$'dir ve bu, $A$'dır. $B = 1$ ise $C = 2$'dir. $B > 1$ ise $B$ ve $C$, $1$'den büyük ve aralarında asal olan $2^a3^b$ sayılarıdır. Demek ki $a, b \geq 1$ olmak üzere biri $2^a$, öteki $3^b$'dir ve $2^a - 3^b = \pm1$ olur.

*Durum* $2^a = 3^b + 1$. O zaman $2^a \equiv 1 \pmod 3$'tür, dolayısıyla $a = 2c$ çift sayıdır ve $3^b = (2^c - 1)(2^c + 1)$ olur. Her iki çarpan da $3$'ün bir kuvvetidir ve farkları $2$'dir. Demek ki bunlar $1$ ve $3$'tür ve $4 = 3 + 1$ olur.

*Durum* $3^b = 2^a + 1$. $a = 1$ için bu, $3 = 2 + 1$'dir. $a \geq 2$ için $3^b \equiv 1 \pmod 4$'tür, dolayısıyla $b = 2c$ çift sayıdır ve $2^a = (3^c - 1)(3^c + 1)$ olur. Her iki çarpan da $2$'nin bir kuvvetidir ve farkları $2$'dir. Demek ki bunlar $2$ ve $4$'tür ve $9 = 8 + 1$ olur.

Demek ki $(A, B, C)$, $(1, 1, 2)$, $(1, 2, 3)$, $(1, 3, 4)$ ya da $(1, 8, 9)$'dur. Tersine, $A + B = C$ şu çözümleri verir:
$$ \frac AC + \frac BC = 1, \qquad \frac CA - \frac BA = 1, \qquad \frac CB - \frac AB = 1 , $$
her biri, terimlerin iki sıralanışıyla. $A \neq B$ olan her üçlü için bunlar $6$ çözümdür. $A = B = 1$ için birinci çözüm her iki sırada da aynıdır, ikinci ve üçüncü ise birbirine eşittir, dolayısıyla $3$ çözüm vardır. Bir $(x, y)$ çözümü $p, p', q$'yu ortak bir işaret farkıyla belirler, dolayısıyla üçlüyü belirler. Toplam sayı $3 + 3 \cdot 6 = 21$'dir.
:::

::: solution exr:unth-remak
1. $\varepsilon > 1$ temel birim olsun, dolayısıyla $R = R_K = \log\varepsilon$ ve $\varepsilon' = \pm\varepsilon^{-1}$'dir. $\mathcal{O}_K = \mathbb{Z}[(d_K + \sqrt{d_K})/2]$ olduğundan, $x, y$ tam sayıları ile $\varepsilon = (x + y\sqrt{d_K})/2$ yazabiliriz. O zaman $y\sqrt{d_K} = \varepsilon - \varepsilon' > 0$, dolayısıyla $y \geq 1$ olur ve şu geçerlidir:
$$ \sqrt{d_K} \leq \varepsilon - \varepsilon' \leq \varepsilon + \varepsilon^{-1} = 2\cosh R . $$
Eşitlik ancak ve ancak $y = 1$ ve $\varepsilon' = -\varepsilon^{-1}$ ise geçerlidir. O zaman $x = \varepsilon + \varepsilon' > 0$ olmak üzere $\operatorname{N}(\varepsilon) = (x^2 - d_K)/4 = -1$ ve $d_K = x^2 + 4$'tür. Tersine, $x \geq 1$ ile $d_K = x^2 + 4$ olsun. O zaman $\eta = (x + \sqrt{d_K})/2$, $\eta + \eta^{-1} = \sqrt{d_K}$ olan bir birimdir. Önceki gibi, her $u > 1$ birimi $u + u^{-1} \geq u - u' \geq \sqrt{d_K}$'yi sağlar ve $t \geq 1$ için $t + t^{-1}$ artar. Demek ki $\eta$ temel birimdir ve eşitlik geçerlidir. Örnekler $d_K = 5, 8, 13, 29$'dur.
2. $\varepsilon > 1$, gerçek gömmedeki temel birim olsun. O zaman $r = 1$ ve $R_K = \log\varepsilon$'dur ve @lem:unth-artin, $\lvert d_K\rvert < 4\varepsilon^3 + 24 = 4e^{3R_K} + 24$ verir.
3. $K_q = \mathbb{Q}(\sqrt2, \sqrt{-q})$ olsun. Bu, gerçek alt cismi $\mathbb{Q}(\sqrt2)$ olan bir CM cismidir ve $\mathbb{Q}(\sqrt2)$'nin regülatörü $\log(1 + \sqrt2)$'dir. $m = 2$ ile @eq:unth-cm-regulator gereğince onun regülatörü $2\log(1 + \sqrt2)$ ya da $\log(1 + \sqrt2)$'dir. $K_q$'nun kuadratik alt cisimleri $\mathbb{Q}(\sqrt2)$, $\mathbb{Q}(\sqrt{-q})$ ve $\mathbb{Q}(\sqrt{-2q})$'dur. Demek ki $K_q$ cisimleri farklı $q$'lar için farklıdır. Hermite teoremi (@thm:geon-hermite) gereğince, her $X$ için, bunların yalnızca sonlu sayıdasında $\lvert d_K\rvert \leq X$'tir. Demek ki regülatörleri sınırlı olduğu halde diskriminantları sınırlı değildir.
:::

::: solution exr:unth-pure-table
@alg:unth-cubic algoritmasının araması $23$ ve $29$ dışında her $m$ için birimi verir. Bu ikisi için bir birimi başka bir yolla bulduk ve onun bir kuvvet olmadığını aşağıda kontrol ediyoruz. $\theta = \sqrt[3]m$ ile sonuçlar şöyledir.

| $m$ | $\varepsilon$ | $R_K$ |
|---|---|---|
| $2$ | $1 + \theta + \theta^2$ | $1.347\ldots$ |
| $3$ | $4 + 3\theta + 2\theta^2$ | $2.524\ldots$ |
| $5$ | $41 + 24\theta + 14\theta^2$ | $4.811\ldots$ |
| $6$ | $109 + 60\theta + 33\theta^2$ | $5.789\ldots$ |
| $7$ | $4 + 2\theta + \theta^2$ | $2.441\ldots$ |
| $10$ | $(23 + 11\theta + 5\theta^2)/3$ | $3.148\ldots$ |
| $11$ | $89 + 40\theta + 18\theta^2$ | $5.587\ldots$ |
| $12$ | $55 + 24\theta + \tfrac{21}2\theta^2$ | $5.105\ldots$ |
| $13$ | $94 + 40\theta + 17\theta^2$ | $5.642\ldots$ |
| $14$ | $29 + 12\theta + 5\theta^2$ | $4.465\ldots$ |
| $15$ | $5401 + 2190\theta + 888\theta^2$ | $9.692\ldots$ |
| $17$ | $324 + 126\theta + 49\theta^2$ | $6.879\ldots$ |
| $19$ | $(14 + 5\theta + 2\theta^2)/3$ | $2.629\ldots$ |
| $20$ | $11 + 4\theta + \tfrac32\theta^2$ | $3.493\ldots$ |
| $21$ | $1705 + 618\theta + 224\theta^2$ | $8.539\ldots$ |
| $22$ | $793 + 283\theta + 101\theta^2$ | $7.774\ldots$ |
| $23$, aşağıya bakın | $2\,166\,673\,601 + 761\,875\,860\theta + 267\,901\,370\theta^2$ | $22.595\ldots$ |
| $26$ | $9 + 3\theta + \theta^2$ | $3.283\ldots$ |
| $28$ | $(10 + 4\theta + \theta^2)/6$ | $1.654\ldots$ |
| $29$ | aşağıya bakın | $40.270\ldots$ |
| $30$ | $811 + 261\theta + 84\theta^2$ | $7.796\ldots$ |

Öteki dört sayı, zaten tabloda olan cisimler verir, çünkü $\sqrt[3]4 = \sqrt[3]2^{\,2}$, $\sqrt[3]9 = \sqrt[3]3^{\,2}$, $\sqrt[3]{18} = \sqrt[3]{12}^{\,2}/2$ ve $\sqrt[3]{25} = \sqrt[3]5^{\,2}$'dir. En küçük regülatör $m = 2$ ve $m = 4$ için $1.347\ldots$'dir. En büyüğü $m = 29$ için $40.270\ldots$'dir.

$m = 23$ için aramanın $267\,901\,370$ adıma, $m = 29$ için yaklaşık $10^{16}$ adıma ihtiyacı olurdu. Orada kafesleri kullanırız. $s \geq 0$ için $\alpha \in \mathcal{O}_K$'ye şu uzunluğu verin:
$$ q_s(\alpha) = e^{-2s}\alpha^2 + 2e^s\lvert\sigma_2(\alpha)\rvert^2 . $$
Aritmetik ve geometrik ortalama eşitsizliği gereğince $\alpha \neq 0$ için $q_s(\alpha) \geq 3\lvert\operatorname{N}(\alpha)\rvert^{2/3} \geq 3$'tür. $s = \log\varepsilon$ için $q_s(\varepsilon) = 3$'tür, dolayısıyla $\varepsilon$ en kısa vektörlerden biridir. $s$'yi küçük adımlarla büyütün. Son adımın tabanını yeni $q_s$ için yeniden indirgeyin ve kısa vektörlerin normunun $1$ olup olmadığını test edin. $m = 29$ için bu, büyüklüğü $1/4$ olan yaklaşık $160$ adımdan sonra şunu verir:
$$ \varepsilon = 102866541757601689 + 33481749309704842\,\theta + 10897883001448120\,\theta^2 . $$

Tablonun $m = 23$ için verdiği $\varepsilon$ sayısı aynı yöntemden gelir. Geriye, önce $m = 29$ için olmak üzere, her iki birimin de temel olduğunu göstermek kalır. $\varepsilon = \varepsilon_1^k$ ise $k \leq \log\varepsilon/\log A_K = 13.9\ldots$'dur. Demek ki $\varepsilon$'un $n \leq 13$ asalları için bir $n$-inci kuvvet olmaması yeter. @ex:unth-pure-cubics örneğindeki gibi, bir $p \equiv 1 \pmod n$ asalı ve $t^3 \equiv 29 \pmod p$ olan bir $t$ tam sayısı alırız. $\theta \mapsto t$ dönüşümü $\varepsilon$'u $p$ modülünde bir $w$ sınıfına gönderir. $w^{(p-1)/n} \not\equiv 1$ ise $\varepsilon$ bir $n$-inci kuvvet değildir.

| $n$ | $2$ | $3$ | $5$ | $7$ | $11$ | $13$ |
|---|---|---|---|---|---|---|
| $p$ | $5$ | $7$ | $11$ | $71$ | $23$ | $53$ |
| $t$ | $4$ | $1$ | $6$ | $40$ | $8$ | $40$ |
| $w$ | $2$ | $2$ | $7$ | $2$ | $8$ | $4$ |
| $w^{(p-1)/n}$ | $4$ | $4$ | $5$ | $30$ | $18$ | $44$ |

$m = 23$ için $\varepsilon$'un normu $1$'dir ve $\log\varepsilon/\log A_K = 8.28\ldots$'dir. Demek ki, bu kez $t^3 \equiv 23 \pmod p$ ile, $n \leq 7$ asalları yeter.

| $n$ | $2$ | $3$ | $5$ | $7$ |
|---|---|---|---|---|
| $p$ | $11$ | $31$ | $11$ | $29$ |
| $t$ | $1$ | $12$ | $1$ | $25$ |
| $w$ | $2$ | $3$ | $2$ | $20$ |
| $w^{(p-1)/n}$ | $10$ | $25$ | $4$ | $7$ |

$\varepsilon \leq A_K^2$ sınırı, $m = 2, 3, 4, 7, 9, 14, 19, 20, 26, 28$ için birimin temel olduğunu hemen ispatlar. En yakın durum, $\varepsilon = 12.48\ldots$ ve $A_K^2 = 14.41\ldots$ olan $m = 3$'tür. Öteki $m$'ler için aramanın argümanına ya da kalanlarla bir teste ihtiyacımız vardır.
:::

::: solution exr:unth-lean
```lean
import Mathlib.NumberTheory.Zsqrtd.Basic

example (k : ℕ) : IsUnit ((⟨1, 1⟩ : ℤ√2) ^ k) := by
  have h : (⟨1, 1⟩ : ℤ√2) * ⟨-1, 1⟩ = 1 := by
    ext <;> simp
  exact (IsUnit.of_mul_eq_one _ h).pow k
```
:::
