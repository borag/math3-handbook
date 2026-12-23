---
title: "Çözümler"
source: content/T2-algebraic-number-theory/03-ideal-factorization/solutions.md
source_hash: "e6b07c83"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:idfn-opening
1. $2 - \sqrt{-26} = 3 - (1 + \sqrt{-26})$'dır. Demek ki $3, 1 + \sqrt{-26}$ ve $3, 2 - \sqrt{-26}$ çiftlerinin her biri ötekinin bileşimlerinden oluşur.
2. Hayır. $\mathfrak{q}^2\mathfrak{q}' = \mathfrak{q} \cdot (3) = 3\mathfrak{q}$'dur. $3\mathfrak{q} = (\gamma)$ ise $\gamma \in (3)$ ve $\mathfrak{q} = (\gamma/3)$ olur, ama $\mathfrak{q}$ esas değildir.
3. $\delta = 4 + \sqrt{-5}$ olsun, dolayısıyla $\delta\delta' = 21$ olur. Çarpım $(21, 3\delta, 7\delta, \delta^2)$'dir. Bütün üreteçler $\delta$'nın katlarıdır ve $7\delta - 2 \cdot 3\delta = \delta$'dır. Demek ki çarpım $(4 + \sqrt{-5})$'tir.
:::

::: answer chk:idfn-dedekind
1. $2$'yi içeren idealler $(2) = \mathfrak{p}_2^2$'yi böler. Bunlar $(1)$, $\mathfrak{p}_2$ ve $(2)$'dir. $1 + \sqrt{-5}$'i içeren idealler $\mathfrak{p}_2\mathfrak{p}_3$'ü böler. Bunlar $(1)$, $\mathfrak{p}_2$, $\mathfrak{p}_3$ ve $(1 + \sqrt{-5})$'tir.
2. Toplamda küçük üsler, kesişimde büyük üsler bulunur. Demek ki toplam $\mathfrak{p}_2$, kesişim $\mathfrak{p}_2^2\mathfrak{p}_3 = 2\mathfrak{p}_3$'tür. Hiçbiri esas değildir. $2$ ve $3$ normları $a^2 + 5b^2$'nin değerleri değildir, dolayısıyla $\mathfrak{p}_2$'nin ve $\mathfrak{p}_3$'ün üreteci yoktur. $2\mathfrak{p}_3$'ün bir $\gamma$ üreteci, $\mathfrak{p}_3$'ün $\gamma/2$ üretecini verirdi.
3. İkincisi, yani birimler. Örneğin $(-1)(-4) = 2^2$'dir. $\mathbb{Z}$'de her ideal esastır, dolayısıyla birinci engel yoktur ve $a$ bir karedir ya da bir karenin eksi işaretlisidir.
:::

::: answer chk:idfn-norm
1. A7, @prop:dede-quadratic-primes gereğince $\operatorname{N}\mathfrak{p}_2 = 2$ ve $\operatorname{N}\mathfrak{p}_3 = 3$'tür. Norm çarpımsaldır, dolayısıyla $\operatorname{N}(\mathfrak{p}_2^3\mathfrak{p}_3) = 8 \cdot 3 = 24$ olur.
2. $(2)$'ye göre bölüm grubu $\mathbb{Z}/2 \oplus \mathbb{Z}/2$'dir, dolayısıyla $d_1 = d_2 = 2$'dir. $(1 + \sqrt{-5})$'in normu, $d_1 \mid d_2$ ile $6 = d_1d_2$'dir, dolayısıyla $d_1^2 \mid 6$ ve $d_1 = 1$, $d_2 = 6$ olur.
3. Hayır. Norm $\operatorname{N}(1 + 2i) = 5$'i böler. $5 = (1 + 2i)(1 - 2i)$ olduğundan ideal, normu $5$ olan $(1 + 2i)$'dir.
:::

::: answer chk:idfn-computing
1. $\sqrt{-5}, 1$ koordinatlarında $(3)$ idealinin satırları $(3, 0)$ ve $(0, 3)$'tür. $\mathfrak{p}_7$ için $7 \mid 3^2 + 5$'tir, dolayısıyla $\mathfrak{p}_7 = \mathbb{Z}7 + \mathbb{Z}(3 + \sqrt{-5})$ olur ve satırları $(1, 3)$ ve $(0, 7)$'dir.
2. $ac^2 = 4$ ya $(2)$ ideali olan $c = 2, a = 1, b = 0$'ı ya da $4 \mid b^2 + 5$ ile $c = 1, a = 4$'ü verir. $b = 0, 1, 2, 3$ için $b^2 + 5$'in değerleri $5, 6, 9, 14$'tür ve $4$ bunların hiçbirini bölmez. Demek ki yalnızca $(2)$ vardır.
3. $\theta, \theta^2, \theta^3 = 2$ elemanları $(\theta)$'nın bir tabanıdır. $\theta^2, \theta, 1$ koordinatlarında matrisin köşegeni $1, 1, 2$'dir ve öteki elemanları sıfırdır. Hermite normal biçimindedir ve norm $2$'dir.
:::

::: answer chk:idfn-classes
1. Bir değişmeli grupta $[\mathfrak{q}]$ sınıfının mertebesi $3$, $[\mathfrak{t}]$'ninki $2$'dir, dolayısıyla $[\mathfrak{q}\mathfrak{t}]$'nin mertebesi $6$'dır. Grubu üretir.
2. Evet. $3$ ve $7$ normları $a^2 + 5b^2$'nin değerleri değildir, dolayısıyla iki asalın hiçbiri esas değildir. Mertebesi $2$ olan bir grupta $1$'den farklı iki elemanın çarpımı $1$'dir.
3. Burada $t = 0$, $m = 26$ ve $\operatorname{N}\mathfrak{t} = 2$'dir. Döngü $104v^2 \leq 8$ olduğu sürece çalışır, dolayısıyla yalnızca $v = 0$ ortaya çıkar. O zaman $s = 2$, $\sqrt 8$'in tam kısmıdır ve adaylar $u = 1$ ve $u = -1$'dir. Normları $2$ değil $1$'dir, dolayısıyla üreteç yoktur.
:::

::: answer chk:idfn-elements
1. $(30) = (2)(3)(5) = \mathfrak{p}_2^2\,\mathfrak{p}_3\,\mathfrak{p}_3'\,(\sqrt{-5})^2$'dir. Normu $5$ olan $(\sqrt{-5})$ asalı esastır, öteki dördü değildir. Demek ki her uzunluk $2 + 4/2 = 4$'tür.
2. $(2) = \mathfrak{t}^2$ bir asal ideal değildir, dolayısıyla $2$ bir asal eleman değildir. İndirgenemezdir, çünkü $\mathfrak{t}$ esas değildir.
3. Birincisi $\mathcal{O}_K \oplus \mathfrak{p}_2\mathfrak{p}_3$'e izomorftur ve $\mathfrak{p}_2\mathfrak{p}_3 = (1 + \sqrt{-5})$ esastır. Demek ki serbesttir. İkincisi, $[\mathfrak{p}_2] \neq 1$ sınıfıyla @eq:idfn-steinitz biçimindedir, dolayısıyla serbest değildir.
:::

::: answer chk:idfn-ideal-numbers
1. $(2, \sqrt{-6})^2 = (4, 2\sqrt{-6}, -6)$, $6 - 4 = 2$'yi içerir ve bütün üreteçleri $2$'nin katlarıdır. Demek ki bu ideal $(2)$'dir ve $\sqrt 2$, verilen ideal için bir ideal sayıdır.
2. $(7 + 3\sqrt{-5})/\sqrt 2$'nin karesi $(49 - 45 + 42\sqrt{-5})/2 = 2 + 21\sqrt{-5}$'tir. Bu bir cebirsel tam sayıdır, dolayısıyla oran da öyledir ve $7 + 3\sqrt{-5} \in \mathfrak{p}_2$ olur. Gerçekten $7 + 3\sqrt{-5} = 4 + 3(1 + \sqrt{-5})$'tir.
3. Bir birim çarpanı farkıyla. $\beta\mathcal{O}_L = \beta_1\mathcal{O}_L$ ise $\beta_1/\beta$, $\mathcal{O}_L$'nin bir birimidir ve $\beta$'nın bir birimle her çarpımı da $\mathfrak{a}$ için bir ideal sayıdır.
:::

::: answer chk:idfn-equations
1. @lem:idfn-power-principal lemmasının kullanıldığı yerde: sınıf grubunun mertebesi $2$'dir ve $2$, $3$ üssü ile aralarında asaldır. Kareler için bu adım bozulur. $y^2 + 5 = x^2$ denkleminin $(3, 2)$ çözümü vardır ve $(2 + \sqrt{-5}) = \mathfrak{p}_3'^2$'dir; burada $\mathfrak{p}_3'$ esas değildir.
2. $d = 7$ için $x$ sayısı çift olabilir, çünkü $y^2 \equiv -7 \equiv 1 \pmod 4$'ün çözümleri vardır. $y = 1$ için $1 + \sqrt{-7}$ ve $1 - \sqrt{-7}$ sayılarının ikisi de tam sayılar halkasında $2$'ye bölünür, çünkü $(1 \pm \sqrt{-7})/2$ tam sayılardır. Demek ki iki ideal aralarında asal değildir.
3. $\varepsilon = -3 + \sqrt{-26}$. Normu $9 + 26 = 35 = x$'tir ve $a = -3$ için $a^3 - 78a = -27 + 234 = 207$'dir.
:::

## Alıştırmalar

::: solution exr:idfn-norm-three
$3 \mid 1^2 + 5$ olduğundan @prop:idfn-quadratic-ideals, $\mathbb{Z}3 + \mathbb{Z}(1 + \sqrt{-5})$'in normu $3$ olan bir ideal olduğunu gösterir. Her iki üreteci içerir ve $\mathfrak{p}_3$'ün içindedir, dolayısıyla $\mathfrak{p}_3$'tür.

$\mathfrak{p}_3^2$'nin normu $9$'dur. $\alpha = 1 + \sqrt{-5}$ olsun. İdeal $9$'u, $3\alpha$'yı ve $\alpha^2 = -4 + 2\sqrt{-5}$'i, dolayısıyla $3\alpha - \alpha^2 = 7 + \sqrt{-5}$'i içerir. Şimdi $9 \mid 7^2 + 5 = 54$'tür, dolayısıyla $\mathbb{Z}9 + \mathbb{Z}(7 + \sqrt{-5})$, $\mathfrak{p}_3^2$'nin içinde, normu $9$ olan bir idealdir ve ikisi eşittir. Matrisin satırları $(1, 7)$ ve $(0, 9)$'dur. İdealin $2 - \sqrt{-5} = 9 - (7 + \sqrt{-5})$ elemanının normu $4 + 5 = 9$'dur, dolayısıyla bir üreteçtir.
:::

::: solution exr:idfn-minus-six
1. $\mathfrak{a}^2 = (4, 2\sqrt{-6}, -6)$, $6 - 4 = 2$'yi içerir ve bütün üreteçler $2$'nin katlarıdır. Demek ki $\mathfrak{a}^2 = (2)$ ve $(\operatorname{N}\mathfrak{a})^2 = 4$, dolayısıyla $\operatorname{N}\mathfrak{a} = 2$ olur. Bir üretecin normu $a^2 + 6b^2 = 2$ olurdu, bu olanaksızdır.
2. $\mathfrak{b}^2 = (9, 3\sqrt{-6}, -6)$, $9 - 6 = 3$'ü içerir, dolayısıyla $\mathfrak{b}^2 = (3)$ olur. $\mathfrak{a}\mathfrak{b} = (6, 2\sqrt{-6}, 3\sqrt{-6}, -6)$ ideali, dört üretecin hepsini bölen $\sqrt{-6}$'yı içerir, dolayısıyla $\mathfrak{a}\mathfrak{b} = (\sqrt{-6})$ olur. O hâlde $(6) = \mathfrak{a}\mathfrak{a}\mathfrak{b}\mathfrak{b}$'dir. $\mathfrak{a}^2 \cdot \mathfrak{b}^2$ gruplaması $2 \cdot 3$'tür, $\mathfrak{a}\mathfrak{b} \cdot \mathfrak{a}\mathfrak{b}$ gruplaması ise $-1$ birimi farkıyla $(\sqrt{-6})^2$'dir.
:::

::: solution exr:idfn-prime-norm
$\operatorname{N}\mathfrak{a}$ bir asal sayı olsun. O zaman $\mathfrak{a} \neq \mathcal{O}_K$'dir, dolayısıyla $\mathfrak{a}$'nın en az bir asal çarpanı vardır. Norm, asal çarpanların normlarının çarpımıdır ve bunların her biri $1$'den büyüktür. Demek ki tek bir çarpan vardır ve $\mathfrak{a}$ asaldır.

Karşıtı yanlıştır. A7, @prop:dede-quadratic-primes gereğince $\mathbb{Z}[i]$ içinde $(3)$ ideali, normu $9$ olan bir asaldır, çünkü $-1$, $3$ modülünde bir kare değildir.
:::

::: solution exr:idfn-gauss-four
$\omega = i$ ile @prop:idfn-quadratic-ideals önermesini kullanıyoruz. İdealleri $ac^2$ ve $a \mid b^2 + 1$ verir. $4$ normu için $c = 2$ ve $a = 1$, $(2)$'yi verir. $c = 1$ ve $a = 4$ için $4 \mid b^2 + 1$ gerekir; bu hiçbir zaman geçerli değildir. Demek ki $(2) = (1 + i)^2$, normu $4$ olan biricik idealdir. $5$ normu için $c = 1$ ve $5 \mid b^2 + 1$, $b = 2$ ve $b = 3$'ü verir. Bunlar $(2 + i)$ ve $\mathbb{Z}5 + \mathbb{Z}(3 + i) = (2 - i)$ idealleridir, çünkü $2 - i = 5 - (3 + i)$'nin normu $5$'tir.
:::

::: solution exr:idfn-primes
1. @exr:nfld-infinitely-many-primes gereğince $\mathfrak{p}$ tek bir $p$ asal sayısı içerir. $\mathbb{Z}$'nin $\mathfrak{p} \cap \mathbb{Z}$ ideali $p\mathbb{Z}$'yi içerir ve $1$'i içermez. $p\mathbb{Z}$ bir maksimal ideal olduğundan ikisi eşittir.
2. Aynı alıştırma gereğince $\mathfrak{p}$ maksimaldir, dolayısıyla $\mathcal{O}_K/\mathfrak{p}$ bir cisimdir. @cor:nfld-ideal-rank gereğince sonludur. $\mathbb{Z} \to \mathcal{O}_K/\mathfrak{p}$'nin çekirdeği $p\mathbb{Z}$'dir, dolayısıyla cisim $\mathbb{F}_p$'yi içerir ve $f \geq 1$ ile $p^f$ elemanı vardır. $p\mathcal{O}_K \subseteq \mathfrak{p}$ olduğundan cisim, $\mathcal{O}_K/p\mathcal{O}_K$'nin bir bölüm halkasıdır. Bu grubun $p^n$ elemanı vardır, çünkü $\mathcal{O}_K \cong \mathbb{Z}^n$'dir. Demek ki $f \leq n$ olur.
3. Bir $\mathfrak{p}$ asalı ancak ve ancak $\mathfrak{p} \supseteq p\mathcal{O}_K$ ise $p$'yi içerir ve @prop:idfn-divides gereğince bu, ancak ve ancak $\mathfrak{p}$, $p\mathcal{O}_K$'yi bölerse geçerlidir. $p\mathcal{O}_K$ idealinin sonlu sayıda asal çarpanı vardır. En az bir asal çarpanı vardır, çünkü $p\mathcal{O}_K \neq \mathcal{O}_K$'dir: bölüm halkasının $p^n > 1$ elemanı vardır.
:::

::: solution exr:idfn-norm-inside
$m = \operatorname{N}\mathfrak{a}$ olsun. $\mathcal{O}_K/\mathfrak{a}$ toplamsal grubunun $m$ elemanı vardır, dolayısıyla elemanlarının her birinin $m$ katı $0$'dır. $1$'in yan kümesi için bu, $m \in \mathfrak{a}$ demektir.

Norm, $\mathfrak{a}$'daki en küçük pozitif tam sayı olmayabilir. $\mathbb{Z}[i]$'nin $(2)$ idealinin normu $4$'tür ve $2$'yi içerir.
:::

::: solution exr:idfn-finite
$m \leq X$ pozitif bir tam sayı olsun. Normu $m$ olan bir $\mathfrak{a}$ ideali $m$'yi içerir, dolayısıyla $m\mathcal{O}_K \subseteq \mathfrak{a} \subseteq \mathcal{O}_K$ olur. $\mathcal{O}_K/m\mathcal{O}_K$ bölüm grubu sonludur, dolayısıyla sonlu sayıda alt grubu vardır ve $\mathfrak{a}$ bunlardan birinin ters görüntüsüdür. Demek ki normu $m$ olan sonlu sayıda ideal vardır. $m \leq X$ olan sonlu sayıda $m$ vardır.
:::

::: solution exr:idfn-pid-gcd
1. $g \in (a, b)$ olduğundan $g = ra + sb$ olur. $a, b \in (g)$ olduğundan $g$, $a$ ve $b$'yi böler. $d$, $a$ ve $b$'yi bölerse $ra + sb = g$'yi de böler. Demek ki $g$ bir en büyük ortak bölendir.
2. Normlar $4$ ve $6$'dır. Bir ortak bölenin normu ikisini de böler, dolayısıyla $1$ ya da $2$'dir. $2$ değeri $a^2 + 5b^2$ biçiminde değildir, dolayısıyla her ortak bölen bir birimdir ve $1$ bir en büyük ortak bölendir. $2r + (1 + \sqrt{-5})s$ sayıları, normu $2$ olan ve $1$'i içermeyen $\mathfrak{p}_2$ idealini oluşturur.
:::

::: solution exr:idfn-prime-to-six
Normu $7$ olan $\mathfrak{p}_7 = (7, 3 + \sqrt{-5})$'i alın. $3^2 \equiv -5 \pmod 7$ olduğundan A7, @prop:dede-quadratic-primes gereğince $7$'nin üstünde bir asaldır. $7$ sayısı $a^2 + 5b^2$ biçiminde değildir, dolayısıyla $\mathfrak{p}_7$ esas değildir. Sınıf grubunun mertebesi $2$'dir, dolayısıyla $\mathfrak{p}_7 \sim \mathfrak{p}_2$ olur.

$\lambda$'yı bulmak için, $3 + \sqrt{-5} = 2 + (1 + \sqrt{-5})$'in $\mathfrak{p}_2$'de ve $\mathfrak{p}_7$'de olduğuna ve normunun $14$ olduğuna dikkat edin. İki asal farklıdır, dolayısıyla $(3 + \sqrt{-5}) \subseteq \mathfrak{p}_2\mathfrak{p}_7$ olur ve ikisinin de normu $14$'tür. Demek ki $\mathfrak{p}_2\mathfrak{p}_7 = (3 + \sqrt{-5})$ olur. $\mathfrak{p}_2^2 = (2)$ ile $2\mathfrak{p}_7 = \mathfrak{p}_2^2\mathfrak{p}_7 = (3 + \sqrt{-5})\mathfrak{p}_2$ elde ederiz. Demek ki $\lambda = (3 + \sqrt{-5})/2$ ile $\mathfrak{p}_7 = \lambda\mathfrak{p}_2$ olur. Öteki çözümler $-1$ ile çarpımlardır.
:::

::: solution exr:idfn-minus-13
$-13 \equiv 3 \pmod 4$ olduğundan tam sayılar halkası $R = \mathbb{Z}[\sqrt{-13}]$'tür. $y^2 + 13 = x^3$ olsun ve $\delta = y + \sqrt{-13}$ ve $\delta' = y - \sqrt{-13}$ koyun.

$(\delta)$'yı ve $(\delta')$'nü bölen bir $\mathfrak{p}$ asalı $x$'i ve $2\sqrt{-13}$'ü içerir. Demek ki $p \in \mathfrak{p}$ asal sayısı $x$'i ve $52$'yi böler. $p = 2$ ise $y^2 \equiv -13 \equiv 3 \pmod 4$ olur, bu olanaksızdır. $p = 13$ ise $13 \mid y$ ve $13^2 \mid x^3 - y^2 = 13$ olur, bu yanlıştır. Demek ki idealler aralarında asaldır ve @prop:idfn-product-power gereğince $(\delta) = \mathfrak{a}^3$ olur.

Sınıf grubunun mertebesi, $3$ ile aralarında asal olan $2$'dir, dolayısıyla @lem:idfn-power-principal gereğince $\mathfrak{a}$ esastır. $R$'nin birimleri $\pm 1$'dir ve ikisi de küptür. Demek ki $a, b$ tam sayıları ile $\delta = (a + b\sqrt{-13})^3$ ve şu olur:
$$ y = a^3 - 39ab^2, \qquad 1 = b(3a^2 - 13b^2) . $$
Demek ki $b = \pm 1$ ve, aynı işaretle, $3a^2 = 13 \pm 1$ olur. $b = 1$ için $3a^2 = 14$ olanaksızdır. $b = -1$ için $3a^2 = 12$, $a = \pm 2$ verir. O zaman $x = a^2 + 13b^2 = 17$ ve $y = a^3 - 39a = \mp 70$ olur. Tersine $70^2 + 13 = 4913 = 17^3$'tür.
:::

::: solution exr:idfn-units-modulo
1. $\mathfrak{a} = \prod \mathfrak{p}_i^{k_i}$ olsun. A7, @prop:dede-crt gereğince $\mathcal{O}_K/\mathfrak{a}$'dan $\mathcal{O}_K/\mathfrak{p}_i^{k_i}$ halkalarının çarpımına giden dönüşüm örtendir. Birebirdir, çünkü bütün $\mathfrak{p}_i^{k_i}$'lerde olan bir eleman @prop:idfn-divides gereğince $\mathfrak{a}$'dadır. Demek ki bir halka izomorfizmasıdır ve birimlerin sayıları çarpılır. $\mathcal{O}_K/\mathfrak{p}^k$'yi düşünün. $x \notin \mathfrak{p}$ ise $x\mathcal{O}_K + \mathfrak{p}^k$ hiçbir asala bölünmez, çünkü böyle bir asal $\mathfrak{p}^k$'yi içerirdi ve dolayısıyla $\mathfrak{p}$ olurdu. Demek ki $x\mathcal{O}_K + \mathfrak{p}^k = \mathcal{O}_K$ olur ve $x$, $\mathfrak{p}^k$ modülünde bir birimdir. $x \in \mathfrak{p}$ ise $x$, $\mathfrak{p}^k$ modülünde bir birim değildir. Demek ki birimlerin sayısı, $\operatorname{N}\mathfrak{p}^k$ eksi $\mathfrak{p}/\mathfrak{p}^k$'nin elemanlarının sayısıdır; bu ikincisi @thm:idfn-norm-multiplicative gereğince $\operatorname{N}\mathfrak{p}^{k-1}$'dir. Bu, $\operatorname{N}\mathfrak{p}^k\bigl(1 - \frac{1}{\operatorname{N}\mathfrak{p}}\bigr)$'dir ve bunların $i$ üzerinden çarpımı, iddia edilen sayıdır.
2. $\varphi(\mathfrak{a})$ bu sayı olsun. $x\mathcal{O}_K$ ile $\mathfrak{a}$ aralarında asal ise $x^{\varphi(\mathfrak{a})} \equiv 1 \pmod{\mathfrak{a}}$ olur. $x$'in yan kümesi bir birimdir ve mertebesi, birimler grubunun mertebesini böler.
3. $(6) = \mathfrak{p}_2^2\,\mathfrak{p}_3\,\mathfrak{p}_3'$'nün normu $36$'dır ve $36 \cdot \frac12 \cdot \frac23 \cdot \frac23 = 8$'dir.
:::

::: solution exr:idfn-class-prime-to
$c$ bir sınıf ve $\mathfrak{a}$, $\mathcal{O}_K$'nin $c^{-1}$ sınıfındaki bir ideali olsun. $\mathfrak{p}_1, \dots, \mathfrak{p}_r$, $\mathfrak{b}$'yi bölen asallar olsun. A7, @prop:dede-crt önermesinin ikinci maddesi gereğince sıfırdan farklı öyle bir $\alpha \in \mathfrak{a}$ vardır ki bütün $i$'ler için $v_{\mathfrak{p}_i}(\alpha) = v_{\mathfrak{p}_i}(\mathfrak{a})$ olur. ($r = 0$ ise sıfırdan farklı herhangi bir $\alpha \in \mathfrak{a}$ alın.) O zaman $\alpha \in \mathfrak{a}$ olduğundan $\alpha\mathfrak{a}^{-1}$, $\mathcal{O}_K$'nin bir idealidir. $c$ sınıfındadır ve her $\mathfrak{p}_i$'deki üssü $0$'dır. Demek ki $\mathfrak{b}$ ile aralarında asaldır.
:::

::: solution exr:idfn-minus-14
$-14 \equiv 2 \pmod 4$ olduğundan $\mathbb{Z}[\sqrt{-14}]$ halkası tam sayılar halkasıdır. Norm $a^2 + 14b^2$'dir ve $27$'ye kadar olan değerleri $0, 1, 4, 9, 14, 15, 16, 18, 23, 25$'tir. $5^2 + 14 \cdot 2^2 = 81$ eşitliği ikinci ayrılışı verir.

1. $3$'ün, birim olmayan ve $3$ ile ilişkili olmayan bir çarpanının normu $3$'tür; bu bir değer değildir. Demek ki $3$ indirgenemezdir. $5 \pm 2\sqrt{-14}$, birim olmayan iki elemanın bir çarpımı ise bunların normları $3$ ve $27$ ya da $9$ ve $9$'dur. $3$ değeri ortaya çıkmaz, $9$ ise yalnızca $\pm 3$ için ortaya çıkar. Ama $3$, $5 \pm 2\sqrt{-14}$'ü bölmez. Demek ki bu iki sayı indirgenemezdir.
2. $1^2 \equiv -14 \pmod 3$'tür. A7, @prop:dede-quadratic-primes gereğince $\mathfrak{p}$ ve eşleniği $\mathfrak{p}'$, $3$'ün üstündeki asallardır, farklıdırlar ve $\mathfrak{p}\mathfrak{p}' = (3)$'tür. $(5 + 2\sqrt{-14})$ idealinin normu $3^4$'tür, dolayısıyla bir $i$ için $\mathfrak{p}^i\mathfrak{p}'^{4-i}$'dir. $(3) = \mathfrak{p}\mathfrak{p}'$ içinde değildir, dolayısıyla $\mathfrak{p}^4$ ya da $\mathfrak{p}'^4$'tür. Şimdi $5 + 2\sqrt{-14} = 3 + 2(1 + \sqrt{-14})$, $\mathfrak{p}$ içindedir, dolayısıyla ideal $\mathfrak{p}^4$'tür. $[\mathfrak{p}]$'nin mertebesi $4$'ü böler. $\mathfrak{p}^2$ esas olsaydı üretecinin normu $9$ olurdu, dolayısıyla $\mathfrak{p}^2 = (3) = \mathfrak{p}\mathfrak{p}'$ ve $\mathfrak{p} = \mathfrak{p}'$ olurdu; bu yanlıştır. Demek ki mertebe $4$'tür.
:::

::: solution exr:idfn-extension
$\mathfrak{a} \subseteq \mathfrak{a}\mathcal{O}_L \cap K$ içermesi tanımdan çıkar. $x \in \mathfrak{a}\mathcal{O}_L \cap K$ olsun. Her $y \in \mathfrak{a}^{-1}$ için $xy$ çarpımı $K$'dedir ve şu geçerlidir:
$$ xy \in \mathfrak{a}^{-1}\mathfrak{a}\mathcal{O}_L = \mathcal{O}_L . $$
Demek ki $xy$, $K$'de bir cebirsel tam sayıdır, yani $xy \in \mathcal{O}_K$'dir. O hâlde $x\mathfrak{a}^{-1} \subseteq \mathcal{O}_K$ olur. $\mathfrak{a}$ ile çarpmak $x\mathcal{O}_K \subseteq \mathfrak{a}$ verir, dolayısıyla $x \in \mathfrak{a}$ olur.

$\mathfrak{a}\mathcal{O}_L = \mathfrak{b}\mathcal{O}_L$ ise $K$ ile kesişimleri eşittir, dolayısıyla $\mathfrak{a} = \mathfrak{b}$ olur.
:::

::: solution exr:idfn-gcd
1. $\mathfrak{g} = (a, b)$ olsun; bu, bir $m \geq 1$ için $\mathfrak{g}^m$ esas olan, sıfırdan farklı bir idealdir. @thm:idfn-ideal-numbers gereğince $\mathfrak{g}\mathcal{O}_L = g\mathcal{O}_L$ olan bir $L \supseteq K$ sayı cismi ve bir $g \in \mathcal{O}_L$ vardır. $a, b \in g\mathcal{O}_L$ olduğundan $g$ ikisini de böler. $\mathfrak{g}\mathcal{O}_L$ ideali, $r, s \in \mathcal{O}_L$ olmak üzere bütün $ra + sb$'lerin kümesidir ve $g$'yi içerir.
2. $a$ ve $b$'nin $\mathcal{O}_L$ içindeki bir ortak böleni her $ra + sb$'yi, dolayısıyla $g$'yi böler.
3. $\alpha = 1 + \sqrt{-5}$ ve $\gamma = \alpha/\sqrt 2$ olsun; $\gamma$, @ex:idfn-sqrt-2 gereğince bir tam sayıdır. $2$'yi $\mathfrak{p}_2^2 = (2)$'nin $4$, $2\alpha$, $\alpha^2$ üreteçleriyle yazıyoruz. $\alpha^2 = -4 + 2\sqrt{-5}$ olduğundan şu geçerlidir:
$$ 2 = 2\alpha - \alpha^2 - 4 . $$
$\sqrt 2$'ye bölmek $\sqrt 2 = \sqrt 2\,\alpha - \gamma\alpha - 2\sqrt 2$ verir. Demek ki $r = -\sqrt 2$ ve $s = \sqrt 2 - \gamma$ işe yarar.
:::

::: solution exr:idfn-carlitz-converse
1. $\mathfrak{p} \in c$ ve $\mathfrak{r} \in c^{-1}$ asallar olsun. $\mathfrak{p}^m$, $\mathfrak{r}^m$ ve $\mathfrak{p}\mathfrak{r}$ idealleri esastır. Üreteçleri $\pi$, $\rho$ ve $\sigma$ olsun. $i$ tane $\mathfrak{p}$ çarpanının çarpımının sınıfı $c^i$'dir ve bu, $0 < i < m$ için $1$ değildir. Demek ki $\pi$ indirgenemezdir, $\rho$ da öyledir. $\mathfrak{p}$ ve $\mathfrak{r}$ idealleri esas değildir, dolayısıyla $\sigma$ indirgenemezdir. Şimdi $(\pi)(\rho) = \mathfrak{p}^m\mathfrak{r}^m = (\sigma)^m$'dir. Demek ki $\pi\rho$, bir birim çarpı $\sigma^m$'dir. Birim, $\sigma$ çarpanlarından birine katılabilir. Demek ki $\pi\rho$'nun uzunlukları $2$ ve $m$ olan ayrılışları vardır ve $m \geq 3$'tür.
2. $c_1 \neq c_2$, $1$'den farklı iki sınıf olsun. O zaman $c_3 = c_1c_2$, $1$ değildir, çünkü $c_1c_2 = 1$, $c_2 = c_1^{-1} = c_1$ verirdi. $\mathfrak{p}_i$, $c_i$ içinde bir asal olsun. $\mathfrak{p}_1\mathfrak{p}_2\mathfrak{p}_3$ çarpımının sınıfı $c_3^2 = 1$'dir, dolayısıyla bir $\tau$ üreteci vardır. $\mathfrak{p}_i$'lerin hiçbiri tek başına esas değildir. Bunlardan ikisinin bir çarpımının sınıfı üçüncünün sınıfıdır, çünkü $c_3^{-1} = c_3$ ve ötekiler için de böyledir; dolayısıyla esas değildir. Demek ki $\tau$ indirgenemezdir. Her $\mathfrak{p}_i^2$'nin, indirgenemez olan bir $\pi_i$ üreteci vardır. O zaman $\tau^2$, bir birim çarpı $\pi_1\pi_2\pi_3$'tür ve uzunlukları $2$ ve $3$ olan ayrılışları vardır.
3. $\operatorname{Cl}(K)$'nin sonlu olduğunu ve ikiden çok elemanı olduğunu varsayalım. Her sınıfın mertebesi sonludur. Bir mertebe en az $3$ ise 1. madde uygulanır. Değilse bütün $c^2 = 1$'dir ve 2. madde uygulanır. Her iki durumda da bir tam sayının iki farklı uzunlukta ayrılışları vardır, dolayısıyla $\mathcal{O}_K$ yarı faktöriyel değildir.
4. $\mathbb{Z}[\sqrt{-26}]$'nın hiçbir elemanının normu $5$ değildir, dolayısıyla $5$ indirgenemezdir ve A7, @prop:dede-quadratic-primes gereğince $\mathfrak{r} = (5, 2 + \sqrt{-26})$ ile $(5) = \mathfrak{r}\mathfrak{r}'$ olur. $109^2 + 26 \cdot 12^2 = 11\,881 + 3744 = 15\,625 = 5^6$'dır, dolayısıyla şu geçerlidir:
$$ 5^6 = (109 + 12\sqrt{-26})(109 - 12\sqrt{-26}) . $$
Sol tarafın uzunluğu $6$'dır. $(109 + 12\sqrt{-26})$ idealinin normu $5^6$'dır ve ideal $(5)$'in içinde değildir, dolayısıyla $\mathfrak{r}^6$ ya da $\mathfrak{r}'^6$'dır. $\mathfrak{r}$'nin sınıfının mertebesi $6$'dır: $\mathfrak{r}^2$ ve $\mathfrak{r}^3$ kuvvetleri esas değildir. $\mathfrak{r}^2$'nin bir üretecinin normu $25$ olurdu, dolayısıyla $\pm 5$ olurdu, ama $\mathfrak{r}^2 \neq \mathfrak{r}\mathfrak{r}'$'dür. $\mathfrak{r}^3$'ün bir üretecinin normu $125$ olurdu, ama $125$, $99$ ve $21$ kare olmadığından $a^2 + 26b^2 = 125$'in çözümü yoktur. 1. maddedeki gibi, sağdaki iki çarpan da indirgenemezdir. Demek ki $15\,625$'in uzunlukları $2$ ve $6$'dır.
:::

::: solution exr:idfn-compute
$\omega = (1 + \sqrt{-23})/2$ olsun, dolayısıyla $\omega^2 = \omega - 6$ ve $\operatorname{N}(b + \omega) = b^2 + b + 6$ olur. @prop:idfn-quadratic-ideals gereğince normu en çok $50$ olan idealler, $ac^2 \leq 50$, $0 \leq b < a$ ve $a \mid b^2 + b + 6$ olan üçlülerden gelir. İki $\mathfrak{a}$ ve $\mathfrak{b}$ ideali ancak ve ancak $\mathfrak{a}\mathfrak{b}'$ esas ise aynı sınıftadır (@lem:idfn-conjugate) ve bunu @alg:idfn-generator belirler. `examples/T2/ideals` paketinde `Classes` fonksiyonu vardır. $3$ sınıfta $98$ ideal bulur. $(1)$'in sınıfında $32$ ideal, $\mathfrak{c} = (2, \omega)$ ve $\mathfrak{c}' = (2, 1 + \omega)$'nın sınıflarının her birinde $33$ ideal vardır.

@prop:idfn-class-bound, sınıfların sayısını uzun liste olmadan verir. Sınır $\sqrt{23/3} < 3$'tür ve normu en çok $2$ olan idealler $(1)$, $\mathfrak{c}$ ve $\mathfrak{c}'$'dür. $u + v\omega$'nın normu $u^2 + uv + 6v^2$'dir ve $4$ katı $(2u + v)^2 + 23v^2$'dir. Bu hiçbir zaman $8$ değildir, dolayısıyla $\mathfrak{c}$ esas değildir. $-2 + \omega \in \mathfrak{c}$ sayısının normu $4 - 2 + 6 = 8$'dir ve bu sayı $2$'nin bir katı değildir. $\mathfrak{c}\mathfrak{c}' = (2)$ olduğundan $\mathfrak{c}^3$'ü üretir. Demek ki $[\mathfrak{c}]$'nin mertebesi $3$'tür.

İdeallerin normu olan ve elemanların normu olmayan $m \leq 50$ sayıları $2, 3, 13, 29, 31, 41, 46, 47, 50$'dir.
:::

::: solution exr:idfn-lean
```lean
import Mathlib.RingTheory.Ideal.Norm.AbsNorm
import Mathlib.NumberTheory.Zsqrtd.GaussianInt
import Mathlib.RingTheory.DedekindDomain.PID

/-- The basis `1, i` of the Gaussian integers. -/
noncomputable def basisOneI : Module.Basis (Fin 2) ℤ GaussianInt :=
  .ofEquivFun
    { toFun := fun z => ![z.re, z.im]
      invFun := fun v => ⟨v 0, v 1⟩
      map_add' := fun x y => by ext i; fin_cases i <;> simp
      map_smul' := fun c x => by ext i; fin_cases i <;> simp
      left_inv := fun x => by simp
      right_inv := fun v => by ext i; fin_cases i <;> simp }

example (a : GaussianInt) :
    Ideal.absNorm (Ideal.span {a}) = (a.re ^ 2 + a.im ^ 2).natAbs := by
  have : Module.Free ℤ GaussianInt := .of_basis basisOneI
  have : Module.Finite ℤ GaussianInt := .of_basis basisOneI
  rw [Ideal.absNorm_span_singleton, Algebra.norm_eq_matrix_det basisOneI, Matrix.det_fin_two]
  simp [Algebra.leftMulMatrix_eq_repr_mul, basisOneI]
  ring_nf
```

İki `have` satırı Lean'e $\mathbb{Z}[i]$'nin sonlu bir tabanı olan bir serbest Abel grubu olduğunu söyler. Yeniden yazma, idealin normunu $z \mapsto az$'nin $1, i$ tabanındaki matrisinin determinantına dönüştürür. Matrisin satırları $x, -y$ ve $y, x$'tir ve determinantı $x^2 + y^2$'dir.
:::
