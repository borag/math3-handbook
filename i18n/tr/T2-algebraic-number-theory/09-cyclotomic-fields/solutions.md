---
title: "Çözümler"
source: content/T2-algebraic-number-theory/09-cyclotomic-fields/solutions.md
source_hash: "027003bf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cyfd-opening
1. $x^3 + y^3 = (x + y)(x + \zeta_3 y)(x + \zeta_3^2 y)$. $x = 2$, $y = 1$ için ilk çarpan $3$'tür, öteki ikisinin çarpımı ise $4 - 2 + 1 = 3$'tür. Çarpım $9 = 8 + 1$'dir.
2. $T = -x/y$ için $T^p - 1 = -\frac{x^p}{y^p} - 1$ eşitliğini yalnızca tek sayı olan $p$ için elde ederiz. $x^p - y^p = \prod_i(x - \zeta^i y)$ formülü her $p$ için geçerlidir.
3. $-4$ sayısı $-1 \cdot 2^2$'dir ve $-1$ birimi $\mathbb{Z}$'de bir kare değildir. Doğru sonuç, her çarpanın bir birim ile bir karenin çarpımı olduğudur.
:::

::: answer chk:cyfd-integers
1. $n = 16$ için $\frac{16^8}{2^8} = 2^{24} = 16\,777\,216$'dır. $n = 20$ için $\frac{20^8}{2^8 \cdot 5^2} = 4\,000\,000$'dur. $\varphi(n)/2 = 4$ olduğundan iki işaret de $+$'dır.
2. Evet. $\zeta_5 + \zeta_5^4 = 2\cos\frac{2\pi}{5} = \frac{\sqrt5 - 1}{2}$'dir, dolayısıyla sayı $1 + \zeta_5 + \zeta_5^4$'tür.
3. Lemma, katsayılardan birinin $0$ olmasını gerektirir. Burada hepsi $1$'dir ve toplam $0$'dır.
:::

::: answer chk:cyfd-splitting
1. $p = 2$ için: $e = 2$, $f = 4$, $g = 1$. $p = 3$ ve $p = 7$ için: $e = 1$, $f = 4$, $g = 2$. $p = 5$ için: $e = 4$, $f = 1$, $g = 2$.
2. Bu cisim $H = \{1, -1\}$'e aittir. Demek ki bunlar $p \equiv \pm1 \pmod 7$ asallarıdır.
3. $7$'nin $5$ modülündeki mertebesi $4$'tür, dolayısıyla $7$'nin üstündeki biricik asalın normu $7^4$'tür. Normu $7$ olan bir eleman, normu $7$ olan bir asalı üretirdi.
:::

::: answer chk:cyfd-units
1. $u/\bar u = \zeta_7$'dir ve $2r \equiv 1 \pmod 7$, $r = 4$ verir. O zaman $\varepsilon = \zeta_7^{-4} + \zeta_7^{-3} = \zeta_7^3 + \zeta_7^4 = 2\cos\frac{6\pi}{7}$ olur.
2. Hayır. $\lambda/\bar\lambda$ oranı $-\zeta$'dır ve bu, $\zeta$'nın bir kuvveti değildir. Lemma birimler hakkındadır, $\lambda$ ise bir birim değildir.
3. $u = \zeta_5(1 + \zeta_5)$ ve $u/\bar u = \zeta_5^3$'tür. Demek ki $r = 4$ ve $\varepsilon = \zeta_5^{-3} + \zeta_5^{-2} = \zeta_5^2 + \zeta_5^3 = -\frac{1 + \sqrt5}{2}$ olur.
:::

::: answer chk:cyfd-regular
1. $\frac{5 + \zeta_3}{3}$ oranı $2$'ye yakındır ve kalan $5 + \zeta_3 - 6 = -\lambda$'dır. $\lambda$, $3$'ü böldüğünden bir en büyük ortak bölen $\lambda = 1 - \zeta_3$'tür.
2. $\mathfrak{a}$'nın sınıfının mertebesi $23$'ü ve $3$'ü böler, dolayısıyla $1$'dir.
3. Son adımda. $\mathfrak{p}^{11}$ ideali ancak ve ancak sınıfının $3$ mertebesi $11$'i bölüyorsa esastır.
:::

::: answer chk:cyfd-first-case
1. Fermat'nın küçük teoremi gereğince $x^p \equiv x \pmod p$'dir, dolayısıyla $p$ modülündeki denklik $x + y \equiv z$'dir. Bunun $p \nmid xyz$ olan $1 + 1 \equiv 2$ çözümü vardır.
2. Adım 1'de, üç sayıdan en az ikisinin $p$ modülünde farklı olduğunu ve $p \nmid x + y$ olduğunu görmek için, Adım 5'te ise $k = 0$ ve $k \geq 2$ için.
3. $x = y = 1$ için $i \neq 0$ olan $1 + \zeta^i$ sayıları birimdir, dolayısıyla ortak çarpan yoktur. $x = 2$, $y = 3$ için $2 + 3\zeta^i = 5 - 3(1 - \zeta^i)$'dir ve beş sayının hepsi $\lambda$'ya bölünür.
:::

::: answer chk:cyfd-exponent-three
1. $x + y = 9$ için $v = 4$'tür. $1 + 8\omega$'nın normu $1 - 8 + 64 = 57 = 3 \cdot 19$'dur, dolayısıyla $v = 1$'dir ve aynısı $1 + 8\omega^2$ eşleniği için de doğrudur. $513 = 27 \cdot 19$ olduğundan toplam $6 = v(513)$'tür.
2. İniş, $u = 1$'den başka bir $u_1$ birimli bir denkleme götürür. Teorem yalnızca $u = 1$ hakkında olsaydı yeni denklem ona bir karşı örnek olmazdı.
3. $9$ modülünde sol taraf $0$ ya da $\pm2$, sağ taraf ise $\pm3$'tür. Farklar $\pm3$, $\pm1$ ve $\pm5$'tir ve $9$ bunların hiçbirini bölmez.
:::

::: answer chk:cyfd-criterion
1. $7$ modülünde $B_1 = -\frac12 = 3$'tür. $k = 2$ için eşitlik $1 + 3B_1 + 3B_2 = 0$'dır, dolayısıyla $3B_2 = -10 = 4$ ve $B_2 = 6$ olur. $B_3 = 0$ ile $k = 4$ için eşitlik $1 + 5B_1 + 10B_2 + 5B_4 = 0$'dır. Demek ki $5B_4 = -76 = 1$ ve $B_4 = 3$ olur. İki sınıf da $0$ değildir, dolayısıyla $7$ düzenlidir.
2. Düzensizdir, çünkü $16 \leq 3617 - 3$'tür.
3. $11$ için, payları $\pm1$ olan $B_2, \dots, B_8$'e ihtiyacımız vardır. $13$ için, payı $5$ olan $B_{10}$'a da ihtiyacımız vardır. $B_{12}$ sayısı gerekmez.
:::

::: answer chk:cyfd-jacobi
1. $3^0, \dots, 3^5$ kuvvetleri $1, 3, 2, 6, 4, 5$'tir. Demek ki $1, 6$'da $\chi = 1$, $3, 4$'te $\chi = \omega$ ve $2, 5$'te $\chi = \omega^2$'dir. $t = 2, 3, 4, 5, 6$ için $\chi(t)\chi(1 - t)$ çarpımları $\omega^2, 1, \omega^2, 1, \omega^2$'dir. Toplam, normu $1 - 3 + 9 = 7$ olan $2 + 3\omega^2 = -1 - 3\omega$'dır.
2. $244 = 1^2 + 27 \cdot 3^2$ ve $1 \equiv 1 \pmod 3$'tür. Demek ki $A = 1$ ve $\lvert B \rvert = 3$'tür ve $61 - 2 + 1 = 60$ nokta vardır.
3. $11 \equiv 2 \pmod 3$'tür, dolayısıyla $11$ nokta vardır.
:::

::: answer chk:cyfd-after
1. $\lfloor 2a/5 \rfloor$ üsleri $0, 0, 1, 1$'dir. $\sigma_3^{-1} = \sigma_2$ ve $\sigma_4^{-1} = \sigma_4$'tür. Demek ki ideal $\sigma_2(\mathfrak{a})\sigma_4(\mathfrak{a})$'dır.
2. Üsler $0$ ve $1$'dir, dolayısıyla $\sigma_2(\mathfrak{a}) = \bar{\mathfrak{a}}$'dır. $\mathbb{Z}[\zeta_3]$'ün bütün idealleri esastır, dolayısıyla bu yeni bir bilgi değildir.
3. İndisler $k = 62$ ve $k = 110$'dur, dolayısıyla gruplar $C_{95}$ ve $C_{47}$'dir. Teorem, $i$'si çift sayı olan $C_i$ hakkında hiçbir şey söylemez.
:::

## Alıştırmalar

::: solution exr:cyfd-norm-seven
$1 - \zeta_7$'nin eşlenikleri $1 \leq a \leq 6$ için $1 - \zeta_7^a$'dır ve bunlar, $\Phi_7(x) = 1 + x + \dots + x^6$'nın $r$ kökleri için $1 - r$ sayılarıdır. Demek ki norm $\Phi_7(1) = 7$'dir. Her $\frac{1 - \zeta_7^a}{1 - \zeta_7}$ oranı @eq:cyfd-ratio gereğince bir birimdir. Demek ki $7 = \prod_a(1 - \zeta_7^a)$, bir birim ile $(1 - \zeta_7)^6$'nın çarpımıdır.
:::

::: solution exr:cyfd-disc-fifteen
Burada $\varphi(15) = 8$'dir. Formül, $(-1)^4 = 1$ işaretiyle, $\frac{15^8}{3^{8/2} \cdot 5^{8/4}} = \frac{3^8 \cdot 5^8}{3^4 \cdot 5^2} = 3^4 \cdot 5^6 = 81 \cdot 15\,625 = 1\,265\,625$ verir. İkinci yol, diskriminantı $-3$ ve derecesi $2$ olan $\mathbb{Q}(\zeta_3)$'ü ve diskriminantı $125$ ve derecesi $4$ olan $\mathbb{Q}(\zeta_5)$'i kullanır. Demek ki diskriminant $(-3)^4 \cdot 125^2 = 81 \cdot 15\,625$'tir. Dallanan asallar $3$ ve $5$'tir.
:::

::: solution exr:cyfd-split-five
$2$'nin $5$ modülündeki mertebesi $4$'tür, dolayısıyla $2$ atıldır ve üstündeki biricik asal, normu $16$ olan $(2)$'dir. $11 \equiv 1 \pmod 5$ olduğundan $11$ asalı, normu $11$ olan dört asala tam parçalanır. @ex:cyfd-factor-five gereğince $2 + \zeta_5$ elemanının normu $11$'dir. Demek ki $2 + \zeta_5$, $2 + \zeta_5^2$, $2 + \zeta_5^3$ ve $2 + \zeta_5^4$ eşlenikleri, normu $11$ olan asallar üretir. Galois grubu dört asal üzerinde geçişli etki eder, dolayısıyla her asal bir kez ortaya çıkar.
:::

::: solution exr:cyfd-forty-nine
$1 + 2^7 = 129 = 2 \cdot 49 + 31$ ve $3^7 = 2187 = 44 \cdot 49 + 31$'dir. Demek ki $x^7 + y^7 = z^7$ denkleminin $49$ modülünde $(1, 2, 3)$ çözümü vardır ve $7 \nmid 1 \cdot 2 \cdot 3$'tür. Dolayısıyla $49$ modülündeki bir denklik, $3$ ve $5$ üsleri için $9$ ve $25$ modülünde olduğu gibi bir çelişki veremez.
:::

::: solution exr:cyfd-one-plus-zeta
$\zeta = \zeta_n$ olsun. $1 + \zeta = \frac{1 - \zeta^2}{1 - \zeta}$'dır. $n$ tek sayı olduğundan $\zeta = (\zeta^2)^{(n+1)/2}$ olur. Demek ki $\frac{1 - \zeta}{1 - \zeta^2} = 1 + \zeta^2 + \dots + \zeta^{2 \cdot \frac{n-1}{2}}$ tersi de $\mathbb{Z}[\zeta]$'nın içindedir.

$r = \frac{n+1}{2}$ olsun. O zaman $1 + \zeta = \zeta^r(\zeta^{-r} + \zeta^{1-r})$ ve $1 - r \equiv r \pmod n$ olur. Demek ki ikinci çarpan $\zeta^r + \zeta^{-r}$'dir, gerçek bir sayıdır.

Çift $n$ için $1 + \zeta_n = 1 - (-\zeta_n)$ yazıyoruz. $4 \mid n$ ise $-\zeta_n$'nin mertebesi $n$'dir. Tek sayı olan $m$ ile $n = 2m$ ise mertebesi $m$'dir. @lem:cyfd-lambda ve @exr:cyfd-one-minus-zeta gereğince, mertebesi $j > 1$ olan bir $\xi$ birim kökü için $1 - \xi$ sayısı ancak ve ancak $j$ bir asal kuvveti değilse bir birimdir. Demek ki $1 + \zeta_n$'nin birim olmadığı değerler tam olarak $n = 2$ (burada $0$'dır), $k \geq 2$ olan $n = 2^k$ ve tek sayı olan bir asalın bir $q > 1$ kuvvetiyle $n = 2q$'dur.
:::

::: solution exr:cyfd-one-minus-zeta
$\frac{x^n - 1}{x - 1} = \prod_{d \mid n,\, d > 1}\Phi_d(x)$'tir ve $x = 1$ için bu, $n = \prod_{d \mid n,\, d > 1}\Phi_d(1)$ verir. $d = p^i$ bir asal kuvveti ise $\Phi_d(1) = p$ olur. $n$'yi tam $a$ kez bölen her $p$ asalı için böyle $a$ tane bölen vardır: $d = p, \dots, p^a$. Demek ki asal kuvvetleri birlikte $n$ çarpanını verir. Dolayısıyla $\Phi_d(1)$'in bütün öteki bölenler üzerinden çarpımı $1$'dir. Bu sayılar tam sayıdır, dolayısıyla her biri $\pm1$'dir. $n$ bir asal kuvveti değilse $\operatorname{N}(1 - \zeta_n) = \Phi_n(1) = \pm1$ olur ve @prop:nrmd-units gereğince $1 - \zeta_n$ bir birimdir.
:::

::: solution exr:cyfd-discriminant
1. @thm:cyfd-integers ve @prop:nrmd-power-basis gereğince diskriminantın mutlak değeri $\lvert\operatorname{N}(\Phi_q'(\zeta_q))\rvert$'dur. Eşitlik $\lvert\operatorname{N}(\Phi_q'(\zeta_q))\rvert = \frac{q^m}{\lvert\operatorname{N}(\zeta_q^{q/p} - 1)\rvert}$ verir. $\zeta_q^{q/p} = \zeta_p$ sayısı bir ilkel $p$-inci birim köktür. $\mathbb{Q}(\zeta_p)$ cisminin derecesi $p - 1$'dir ve $\zeta_p - 1$'in bu cisimden normu $\pm p$'dir. $\mathbb{Q}(\zeta_q)$'nun onun üzerindeki derecesi $\frac{m}{p-1} = \frac qp$'dir. Demek ki $\mathbb{Q}(\zeta_q)$'dan norm $\pm p^{q/p}$'dir.
2. 1\. madde ve $\frac qp = \frac{\varphi(q)}{p-1}$ gereğince mutlak değer $q > 2$ asal kuvvetleri için doğrudur. İki tarafın da $1$ olduğu $q = 2$ için de doğrudur. Şimdi @thm:cyfd-integers teoreminin ispatındaki gibi $n = qm$ olsun. Diskriminant $d_K^{\varphi(m)}d_L^{\varphi(q)}$'dur. $\varphi(q)\varphi(m) = \varphi(n)$ ile mutlak değeri şudur:
$$ \frac{q^{\varphi(n)}}{p^{\varphi(n)/(p-1)}} \cdot \frac{m^{\varphi(n)}}{\prod_{\ell \mid m}\ell^{\varphi(n)/(\ell-1)}} = \frac{n^{\varphi(n)}}{\prod_{\ell \mid n}\ell^{\varphi(n)/(\ell-1)}} , $$
burada $\ell$ asalları dolaşır. $n \geq 3$ için cismin gerçek bir gömmesi yoktur, çünkü $\zeta_n$'nin hiçbir eşleniği gerçek değildir. Demek ki $r_2 = \frac{\varphi(n)}{2}$'dir ve işareti @prop:nrmd-sign verir.
:::

::: solution exr:cyfd-small-units
1. Dört $\lvert\sigma_a(x)\rvert^2$ sayısı pozitiftir ve çarpımları $\operatorname{N}(x)^2 \geq 1$'dir. Aritmetik ortalama en az geometrik ortalama kadardır, dolayısıyla $\frac{T(x)}{4} \geq 1$ olur.
2. Kısım 4 gereğince birimler, $\gamma = \frac{1 + \sqrt5}{2}$ ile $u = \pm\zeta_5^j\gamma^k$'dir. $\sigma_1, \sigma_4$, $\gamma$'yı sabit bırakır; $\sigma_2, \sigma_3$ ise onu $-\gamma^{-1}$'e gönderir. Demek ki $T(u) = 2(\gamma^{2k} + \gamma^{-2k})$ olur. $k = 0$ için bu $4$'tür. $k = \pm1$ için $2 \cdot 3 = 6$'dır, çünkü $\gamma^2 + \gamma^{-2} = (\gamma - \gamma^{-1})^2 + 2 = 3$ olur. $k = \pm2$ için $2(3^2 - 2) = 14$'tür ve daha büyük $\lvert k \rvert$ için daha büyüktür. Demek ki $T(u) < 14$ olan birimler $\pm\zeta_5^j$, $\pm\zeta_5^j\gamma$ ve $\pm\zeta_5^j\gamma^{-1}$'dir. Bunlar $30$ tanedir.
:::

::: solution exr:cyfd-eleven
1. $11 \nmid a$ ise $(a^5)^2 = a^{10} \equiv 1 \pmod{11}$, dolayısıyla $a^5 \equiv \pm1$ olur. $11 \nmid xyz$ olduğunu varsayın. O zaman $11$ modülünde $x^5 + y^5$, $0$ ya da $\pm2$'dir, $z^5$ ise $\pm1$'dir. Bu olanaksızdır.
2. $29 \nmid a$ ise $a^7$, $\mathbb{F}_{29}$'da $t^4 = 1$'in bir köküdür. $12^2 = 144 \equiv -1$ olduğundan kökler $\pm1$ ve $\pm12$'dir. Bunlardan ikisinin toplamları $0$, $\pm2$, $\pm11$, $\pm13$ ve $\pm24$'tür ve $24 \equiv -5$'tir. Bunların hiçbiri $29$ modülünde $\pm1$ ya da $\pm12$ değildir.
:::

::: solution exr:cyfd-b32
1. $37 \cdot 208\,360\,028\,141 = 7\,709\,321\,041\,217$ ve $32 \leq 37 - 3$'tür. Kummer ölçütü gereğince $37$ düzensizdir.
2. $17$ için $B_2, \dots, B_{14}$'ün paylarına ihtiyacımız vardır; bunlar $\pm1$, $5$, $-691$ ve $7$'dir. $691 = 40 \cdot 17 + 11$'dir, dolayısıyla $17$ bunların hiçbirini bölmez. $19$ için $3617 = 190 \cdot 19 + 7$'ye de ihtiyacımız vardır ve $691 = 36 \cdot 19 + 7$'dir. $23$ için $B_{20}$'ye kadar olan paylara ihtiyacımız vardır. $691$, $3617$, $43\,867$ ve $174\,611$'in $23$ modülündeki kalanları $1$, $6$, $6$ ve $18$'dir. Hiçbiri $0$ değildir, dolayısıyla üç asal da düzenlidir.
3. Ölçüt $p - 3 = 34$'e kadar olan indisleri kullanır. $k = p - 1 = 36$ için @eq:cyfd-bernoulli eşitliğindeki $k + 1 = 37$ katsayısı $37$ modülünde $0$'dır ve von Staudt ve Clausen teoremi gereğince $37$, $B_{36}$'nın paydasını böler.
:::

::: solution exr:cyfd-euclidean-five
1. $a = 0$ terimini eklersek $\sum_{a=0}^{4}\bigl\lvert\sum_i x_i\zeta_5^{ai}\bigr\rvert^2 = \sum_{i,j}x_ix_j\sum_{a=0}^{4}\zeta_5^{a(i-j)} = 5\sum_i x_i^2$ olur. $a = 0$ için olan terim $(\sum_i x_i)^2$'dir. Demek ki $T(x) = 5\sum x_i^2 - (\sum x_i)^2$ olur. Bu ifadede her $x_i^2$'nin katsayısı $4$, $i < j$ olan her $x_ix_j$'nin katsayısı $-2$'dir. Bu, $\sum_{i<j}(x_i - x_j)^2$'dir.
2. $x_i$'lerin kesirli kısımlarını uzunluğu $1$ olan bir çemberin üzerine koyun. Beş nokta çemberi beş boşluğa böler ve bir boşluğun uzunluğu en az $\frac15$'tir. Çemberi bu boşlukta kesin. O zaman bütün noktalar doğru üzerinde uzunluğu en çok $\frac45$ olan bir aralıktadır ve $x_i$'lerden tam sayılar kadar farklıdır.
3. $x_i$'lerin tam sayılar kadar değiştirilmesi $x$'i $\mathbb{Z}[\zeta_5]$'in bir $\kappa$ elemanı kadar değiştirir. $\sum_{i<j}(x_i - x_j)^2$ fonksiyonu her değişkene göre dışbükeydir, dolayısıyla aralık üzerinde, her $x_i$ iki uçtan biri olduğunda en büyüktür. Bir uçta $k$ nokta varken toplam $k(5 - k)\frac{16}{25} \leq 6 \cdot \frac{16}{25} = \frac{96}{25}$'tir. Aritmetik ve geometrik ortalama eşitsizliği gereğince şu geçerlidir:
$$ \lvert\operatorname{N}(x - \kappa)\rvert = \Bigl(\prod_{a=1}^{4}\lvert\sigma_a(x - \kappa)\rvert^2\Bigr)^{1/2} \leq \Bigl(\frac{T(x - \kappa)}{4}\Bigr)^2 \leq \Bigl(\frac{24}{25}\Bigr)^2 < 1 . $$
$\mathbb{Q}(\zeta_5)$'in her elemanı $\sum x_i\zeta_5^i$ biçimindedir. Demek ki $\beta \neq 0$ olan $\alpha, \beta \in \mathbb{Z}[\zeta_5]$ için $x = \alpha/\beta$ alır ve $\lvert\operatorname{N}(\beta)\rvert$ ile çarparız. Bu, kalanlı bölmedir.
:::

::: solution exr:cyfd-jacobi
(a) $J(\chi_0, \chi_0) = \sum_t 1 = p$ ve $J(\chi_0, \chi) = \sum_t\chi(1 - t) = 0$'dır. $J(\chi, \chi_0)$ toplamı $\sum_t\chi(t) = 0$'dır.

(b) $t = 1$ için olan terim $0$'dır. $t \neq 1$ için $\chi(t)\bar\chi(1 - t) = \chi\bigl(\frac{t}{1 - t}\bigr)$'dir. $t \mapsto s = \frac{t}{1-t}$ dönüşümü, tersi $s \mapsto \frac{s}{1+s}$ olmak üzere, $\mathbb{F}_p \setminus \{1\}$'den $\mathbb{F}_p \setminus \{-1\}$'e birebir örten bir dönüşümdür. Demek ki toplam $\sum_{s \neq -1}\chi(s) = 0 - \chi(-1)$'dir.

\(c) ve (d) için $\chi$ ve $\psi$ aşikâr olmasın. O zaman şu geçerlidir:
$$ g(\chi)g(\psi) = \sum_{r \in \mathbb{F}_p}\Bigl(\sum_{s \in \mathbb{F}_p}\chi(s)\psi(r - s)\Bigr)\zeta_p^r . $$
$r \neq 0$ için $s = rt$ koyarız ve iç toplam $\chi(r)\psi(r)J(\chi, \psi)$'dir. $r = 0$ için $\psi(-1)\sum_{s \neq 0}\chi(s)\psi(s)$'dir.

(c) $\psi = \bar\chi$ olsun. $r \neq 0$ için iç toplam $J(\chi, \bar\chi) = -\chi(-1)$'dir, $r = 0$ için ise $\chi(-1)(p - 1)$'dir. $\sum_{r \neq 0}\zeta_p^r = -1$ olduğundan çarpım $\chi(-1) + \chi(-1)(p - 1) = \chi(-1)p$'dir. Ayrıca $t \mapsto -t$ değişken değiştirmesiyle $\overline{g(\chi)} = \sum_t\bar\chi(t)\zeta_p^{-t} = \chi(-1)g(\bar\chi)$ olur. Demek ki $\lvert g(\chi)\rvert^2 = \chi(-1)^2p = p$'dir.

(d) $\chi\psi \neq \chi_0$ ise $r = 0$ için iç toplam $0$'dır. Demek ki $g(\chi)g(\psi) = J(\chi, \psi)\sum_{r \neq 0}\chi(r)\psi(r)\zeta_p^r = J(\chi, \psi)g(\chi\psi)$ olur. (c) gereğince üç Gauss toplamının da mutlak değeri $\sqrt p$'dir, dolayısıyla $\lvert J(\chi, \psi)\rvert = \sqrt p$ olur.
:::

::: solution exr:cyfd-quadratic-subfield
1. Galois grubu, mertebesi $p - 1$ çift sayısı olan bir devirli gruptur. Demek ki indeksi $2$ olan tek bir alt grubu vardır ve karesiz bir $d \neq 1$ ile tek bir $E = \mathbb{Q}(\sqrt d)$ kuadratik alt cismi vardır. Bir $\ell \neq p$ asalı $\mathbb{Q}(\zeta_p)$'de dallanmamıştır, dolayısıyla $E$'de de dallanmamıştır. @thm:ramk-discriminant gereğince $d_E$'yi yalnızca $p$ böler. Demek ki $d_E$ tek sayıdır ve $d_E = d \equiv 1 \pmod 4$ olur. $d$'nin biricik asal çarpanı $p$'dir, dolayısıyla $d = p$ ya da $d = -p$ olur. Bu ikisinden tek biri $4$ modülünde $1$'dir ve o, $p^*$'dır.
2. $(\mathbb{Z}/8\mathbb{Z})^\times$ grubu, mertebesi $2$ olan iki grubun bir çarpımıdır, dolayısıyla indeksi $2$ olan üç alt grubu vardır. Alt cisimlerde yalnızca $2$ dallanabilir. Demek ki $d$'nin tek sayı olan bir asal çarpanı yoktur ve $d$; $-1$, $2$ ya da $-2$'dir. Üç alt cisim olduğundan üç sayının hepsi ortaya çıkar. Alt cisimler $\mathbb{Q}(i)$, $\mathbb{Q}(\sqrt2)$ ve $\mathbb{Q}(\sqrt{-2})$'dir.
:::

::: solution exr:cyfd-two-forms
1. $\operatorname{N}(x - y\omega) = x^2 + xy + y^2$'dir. $3$ modülünde bu $(x - y)^2$'dir, dolayısıyla $0$ ya da $1$'dir. Demek ki bu biçimdeki bir asal $3$'tür ya da $3$ modülünde $1$'dir. Tersine $3 = 1 + 1 + 1$'dir. $p \equiv 1 \pmod 3$ ise $p$, $\mathbb{Q}(\omega)$'da tam parçalanır ve $p$'nin üstündeki bir asalın normu $p$'dir. Bu asal @prop:cyfd-euclidean gereğince esastır. $x - y\omega$ üretecinin normu $p$'dir.
2. $p = x^2 + 3y^2$ ise $p \equiv x^2 \pmod 3$ olur. Demek ki $p = 3$ ya da $p \equiv 1 \pmod 3$ olur. Tersine $3 = 0^2 + 3 \cdot 1^2$'dir. $p \equiv 1 \pmod 3$ için $\alpha = a + b\omega$'nın normu $p$ olsun. O zaman $\omega\alpha = -b + (a - b)\omega$ ve $\omega^2\alpha = (b - a) - a\omega$ olur. $\omega$'nın katsayıları $b$, $a - b$ ve $-a$'dır. Toplamları $0$'dır, dolayısıyla üçü birden tek sayı olamaz. Dolayısıyla üç sayıdan biri, $c$ ve $e$ tam sayılarıyla $c + 2e\omega = (c - e) + e\sqrt{-3}$'tür. Normu $p = (c - e)^2 + 3e^2$'dir.
:::

::: solution exr:cyfd-infinitely-many
1. $n = 2k$ için formül $\lvert B_n \rvert = \frac{2 \cdot n!}{(2\pi)^n}\zeta(n) \geq \frac{2 \cdot n!}{(2\pi)^n}$ verir; burada $\zeta$ zeta fonksiyonudur. Demek ki $\left\lvert\frac{B_n}{n}\right\rvert \geq \frac{2(n-1)!}{(2\pi)^n}$ olur ve bu sonsuza ıraksar, çünkü faktöriyel her kuvvetten daha hızlı büyür.
2. $M = 2(p_1 - 1)\cdots(p_s - 1)$ olsun. 1\. madde gereğince $M$'nin $\left\lvert\frac{B_n}{n}\right\rvert > 1$ olan bir $n$ katı vardır. $\frac{B_n}{n}$'nin en sade biçimindeki payı $\pm1$ değildir ve $0$ değildir. Demek ki bir $p$ asal çarpanı vardır. $p - 1$, $n$'yi bölüyorsa von Staudt ve Clausen teoremi gereğince $p$, $B_n$'nin paydasını böler ve $\frac{B_n}{n}$'nin payını bölemez. Demek ki $p - 1 \nmid n$ olur. Bu, $p_1, \dots, p_s$'yi ve, $n$ çift sayı olduğundan, $2$ ile $3$'ü de dışlar. $m$, $n$'nin $p - 1$ modülündeki kalanı olsun. Çift sayıdır ve $0$ değildir, dolayısıyla $2 \leq m \leq p - 3$ olur. Kummer denkliği gereğince $\frac{B_m}{m} \equiv \frac{B_n}{n} \equiv 0 \pmod p$ olur. Demek ki $p$, $B_m$'nin payını böler ve ölçüt gereğince $p$ düzensizdir. Listede değildir. Demek ki hiçbir sonlu liste bütün düzensiz asalları içermez.
:::

::: solution exr:cyfd-class-number-one
1. $L = \mathbb{Q}(\zeta_n)$ ve $K = \mathbb{Q}(\sqrt{-23}) \subseteq \mathbb{Q}(\zeta_{23}) \subseteq L$ olsun. $\mathfrak{p}$, $K$'nin $2$'nin üstündeki bir asalı olsun. $\mathfrak{p}\mathcal{O}_L = (\alpha)$ olduğunu varsayın. Her $\sigma \in \operatorname{Gal}(L/K)$, $\mathfrak{p}\mathcal{O}_L$'yi kendisine gönderir. Demek ki $\beta = \prod_\sigma\sigma(\alpha)$, $\mathcal{O}_K$'nin içindedir ve $h = [L : K] = \varphi(n)/2$ ile $\beta\mathcal{O}_L = \mathfrak{p}^h\mathcal{O}_L$ olur. @lem:idfn-extension gereğince $\mathfrak{p}^h = (\beta)$ olur. Demek ki, $3 \nmid \varphi(n)$ olmasına aykırı olarak, $3$, $h$'yi böler. $\mathfrak{p}\mathcal{O}_L$ ideali esas değildir.
2. $-47 \equiv 1 \pmod 8$'dir, dolayısıyla $K = \mathbb{Q}(\sqrt{-47})$'de $(2) = \mathfrak{p}\mathfrak{p}'$ olur. $a^2 + 47b^2 = 8$ denkleminin çözümü yoktur, dolayısıyla $\mathfrak{p}$ esas değildir. $\frac{9 + \sqrt{-47}}{2}$ sayısının normu $\frac{81 + 47}{4} = 32$'dir ve sayı $2$'ye bölünmez. Demek ki $\mathfrak{p}^5$'i ya da $\mathfrak{p}'^5$'i üretir ve $\mathfrak{p}$'nin sınıfının mertebesi $5$'tir. $\mathbb{Q}(\zeta_{47})$'nin $K$ üzerindeki derecesi $23$'tür ve $5 \nmid 23$'tür. 1. maddedeki gibi, $\mathfrak{p}\mathcal{O}_L$ esas değildir.
3. $K = \mathbb{Q}(\sqrt{-31})$'de $2$'nin üstündeki asalların sınıflarının mertebesi $3$'tür, çünkü $a^2 + 31b^2 = 8$'in çözümü yoktur ve $\frac{1 + \sqrt{-31}}{2}$'nin normu $8$'dir. Ama $\mathbb{Q}(\zeta_{31})$'in $K$ üzerindeki derecesi $3$'ün bir katı olan $15$'tir. Demek ki norm akıl yürütmesi bir çelişki vermez. Masley ve Montgomery'nin teoremi gereğince halkada tek türlü çarpanlama geçerli değildir, ama bu farklı bir ispat gerektirir.
4. Bu madde bir okuma projesidir. Sınıf sayısı için ya da onun bir çarpanı için, $n$ ile büyüyen bir alt sınırı ve geriye kalan sonlu listenin ele alınma yolunu arayın. Arka planı Bölüm 10'un sınıf sayısı formülüdür.
:::

::: solution exr:cyfd-compute-irregular
$1000$'den küçük, tek sayı olan $167$ asal için @alg:cyfd-irregular algoritmasını kullanın. $64$ düzensiz asal vardır.

| Aralık | Düzensiz asallar |
|---|---|
| $0$'dan $250$'ye | $37$, $59$, $67$, $101$, $103$, $131$, $149$, $157$, $233$ |
| $250$'den $500$'e | $257$, $263$, $271$, $283$, $293$, $307$, $311$, $347$, $353$, $379$, $389$, $401$, $409$, $421$, $433$, $461$, $463$, $467$, $491$ |
| $500$'den $750$'ye | $523$, $541$, $547$, $557$, $577$, $587$, $593$, $607$, $613$, $617$, $619$, $631$, $647$, $653$, $659$, $673$, $677$, $683$, $691$, $727$ |
| $750$'den $1000$'e | $751$, $757$, $761$, $773$, $797$, $809$, $811$, $821$, $827$, $839$, $877$, $881$, $887$, $929$, $953$, $971$ |

Üç indisi olan asallar $292, 336, 338$ ile $491$, sonra $20, 174, 338$ ile $617$ ve $236, 242, 554$ ile $647$'dir. İki indisi olan on bir asal vardır: $157$, $353$, $379$, $467$, $547$, $587$, $631$, $673$, $691$, $809$ ve $929$. Örneğin $691$'in indisleri $12$ ve $200$'dür. $5$'ten itibaren olan $166$ asaldan $102$, $50$, $11$ ve $3$ tanesinin sırasıyla $0$, $1$, $2$ ve $3$ indisi vardır. Paylar $0.614$, $0.301$, $0.066$ ve $0.018$'dir. Poisson dağılımınınkiler $0.607$, $0.303$, $0.076$ ve $0.013$'tür.
:::

::: solution exr:cyfd-lean
`cube` ifadesi dokuz sınıfın bir kontrolüdür: $\mathbb{Z}/9\mathbb{Z}$'de ya $3a = 0$ ya da $a^3 = \pm 1$'dir. `key`'de, $3a$, $3b$ ya da $3c$ $0$ ise $3abc = 0$ olur. Değilse $a^3 + b^3 = c^3$, $\pm 1 \pm 1 = \pm 1$ biçiminde bir bağıntıdır ve $9$ modülünde yanlıştır. Demek ki $9 \mid 3xyz$ ve $3 \mid xyz$ olur.

```lean
import Mathlib.Data.ZMod.Basic
import Mathlib.Tactic.LinearCombination
import Mathlib.Tactic.Ring

theorem first_case_three (x y z : ℤ) (h : ¬ (3 : ℤ) ∣ x * y * z) :
    x ^ 3 + y ^ 3 ≠ z ^ 3 := by
  intro e
  have cube : ∀ a : ZMod 9, 3 * a = 0 ∨ a ^ 3 = 1 ∨ a ^ 3 = -1 := by
    decide
  have key : ∀ a b c : ZMod 9, a ^ 3 + b ^ 3 = c ^ 3 →
      3 * (a * b * c) = 0 := by
    intro a b c e
    rcases cube a with ha | ha | ha
    · linear_combination (b * c) * ha
    all_goals rcases cube b with hb | hb | hb
    any_goals linear_combination (a * c) * hb
    all_goals rcases cube c with hc | hc | hc
    any_goals linear_combination (a * b) * hc
    all_goals
      rw [ha, hb, hc] at e
      exact absurd e (by decide)
  have e9 : (x : ZMod 9) ^ 3 + (y : ZMod 9) ^ 3 = (z : ZMod 9) ^ 3 := by
    exact_mod_cast congrArg (Int.cast : ℤ → ZMod 9) e
  have h9 : ((3 * (x * y * z) : ℤ) : ZMod 9) = 0 := by
    push_cast
    exact key x y z e9
  have d : (9 : ℤ) ∣ 3 * (x * y * z) :=
    (ZMod.intCast_zmod_eq_zero_iff_dvd _ 9).mp h9
  omega
```
:::
