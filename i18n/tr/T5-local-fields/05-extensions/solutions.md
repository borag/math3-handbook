---
title: "Çözümler"
source: content/T5-local-fields/05-extensions/solutions.md
source_hash: "158e1993"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lext-opening
1. $(1 + \sqrt3)(1 - \sqrt3) = -2$ ve $(3 + \sqrt3)(3 - \sqrt3) = 6$'dır. Demek ki ikisinin de büyüklüğü $2^{-1/2}$'dir.
2. $\lvert a \rvert \leq 1$ ve $\lvert b \rvert \leq 2^{1/2}$ gerekir. $\lvert b \rvert$, $2$'nin tam sayı üslü bir kuvveti olduğundan hem $a$ hem $b$, $\mathbb{Z}_2$'dedir. Demek ki cevap $\mathbb{Z}_2 + \mathbb{Z}_2\sqrt2$'dir.
3. $c^2 = 2$ olan bir $c \in \mathbb{Z}_7$ alalım. $\sqrt2 \mapsto c$ ve $\sqrt2 \mapsto -c$ dönüşümleri $\mathbb{Q}(\sqrt2)$'yi $\mathbb{Q}_7$'ye gömer ve her biri bir mutlak değer verir.
:::

::: answer chk:lext-norms
1. $\lvert y \rvert \leq \max(\lvert x \rvert, \lvert x - y \rvert)$'dir ve bu, birinci eşitsizliği verir. $\lvert x - y \rvert \leq \max(\lvert x \rvert, \lvert y \rvert)$ eşitsizliğinden ikincisini elde ederiz. $(1, 1)$'de iki norm da $1$'dir. $(0, 1)$'de $1$ ve $3$'tür.
2. Tabanlar ve maksimum normları için dönüşüm, matristen gelen bir $C$ sabitiyle $\lVert Ax \rVert \leq C\lVert x \rVert$ eşitsizliğini sağlar. Bütün normlar denktir, dolayısıyla böyle bir sınır bütün normlar için geçerlidir.
3. Evet. $1, \alpha$ elemanları $L$'nin $K$ üzerindeki bir tabanının parçasıdır. $L$'de yakınsaklık, bütün koordinatların yakınsaklığıdır.
:::

::: answer chk:lext-extension
1. $-1$ sayısı $\mathbb{Q}_5$'te bir karedir, dolayısıyla $\mathbb{Q}_5(i) = \mathbb{Q}_5$'tir. Cevap $i$ kökünün seçimine bağlıdır. $i \equiv 3 \pmod 5$ ise $\lvert 2 + i \rvert = \frac15$, $i \equiv 2$ ise $\lvert 2 + i \rvert = 1$'dir. $\mathbb{Q}$ üzerindeki norm, $\mathbb{Q}_5$ üzerindeki norm değildir.
2. $\mathbb{Q}$ cismi tam değildir. Bozulan adım @cor:lhen-ends sonucudur. $\frac{3 + \sqrt2}{3 - \sqrt2}$ elemanının normu $1$'dir, ama minimal polinomu olan $x^2 - \frac{22}7x + 1$'in katsayıları $\mathbb{Z}_{(7)}$'de değildir.
3. $a$'nın bütün eşleniklerinin büyüklüğü aynıdır ve $1$'den küçüktür. Katsayılar, işaret farkıyla, eşleniklerin çarpımlarının toplamlarıdır.
:::

::: answer chk:lext-ef
1. $\sqrt3$'ten $e = 2$ ve $i$'den $f = 2$ gelir, dolayısıyla derece $4$'tür. Bir taban $1, i, \sqrt3, i\sqrt3$'tür.
2. $l$ derecesi için $(1, l)$ ve $(l, 1)$.
3. İki tamlama da $\mathbb{F}_p((t))$'dir, çünkü $t$ ve $t^{-1}$'in polinomları orada yoğundur. Demek ki derece $1$'dir.
:::

::: answer chk:lext-newton-polygon
1. Noktalar $(0, 2)$, $(1, 2)$, $(3, 1)$, $(4, 0)$'dır. $(0, 2)$'den $(4, 0)$'a giden doğru parçası öteki ikisinin aşağısındadır. Demek ki dört kökün hepsinin değerlemesi $\frac12$'dir.
2. $0 < i < n$ olan $(i, v(a_i))$ noktaları, $(0, 1)$'den $(n, 0)$'a giden doğru parçasının yukarısında olmalıdır ve bu, $v(a_i) \geq 1$ demektir. Demek ki bu, bir Eisenstein polinomunun durumudur.
3. Kalan polinomu $y^2 + 1 = (y + 1)^2$'dir ve önerme onun hakkında hiçbir şey söylemez. Yerine koyma, kalan polinomu $y^2 + y + 1$ olan $4(z^2 + z - 1)$'i verir. Bu, $\mathbb{F}_2$ üzerinde indirgenemezdir. Demek ki $\mathbb{Q}_2(\sqrt5)$ için $e = 1$ ve $f = 2$'dir.
:::

::: answer chk:lext-krasner
1. Öteki eşleniğin uzaklığı $\lvert 2\sqrt3 \rvert = 1$'dir. Demek ki lemma $\lvert b - a \rvert < 1$ için uygulanır, örneğin $b = 5 + \sqrt3$.
2. $a$ elemanı ayrılabilir değildir. Başka eşleniği yoktur, dolayısıyla @eq:lext-krasner koşulu bütün $b$'ler için geçerlidir. Sonuç $b = 0$ için geçersizdir, çünkü $a \notin K$'dir.
3. Burada $\rho = \lvert 2\sqrt5 \rvert = \frac12$ ve $R = 1$'dir, dolayısıyla sınır $\frac14$'tür. $x^2 - 9$ için $\lVert g - h \rVert = \lvert 4 \rvert = \frac14$'tür ve $x^2 - 9$ indirgenebilirdir.
:::

::: answer chk:lext-several
1. $13$ modülündeki küpler $0, 1, 5, 8, 12$'dir ve $10$ bunlardan biri değildir. Demek ki $x^3 - 10$, $13$ modülünde indirgenemezdir. $e = 1$ ve $f = 3$ olan yalnız bir yer vardır.
2. $m \equiv 1 \pmod 8$ için $e = f = 1$ olan iki yer vardır. $m \equiv 5 \pmod 8$ için $e = 1$ ve $f = 2$ olan yalnız bir yer vardır. $m \equiv 2, 3 \pmod 4$ için $e = 2$ ve $f = 1$ olan yalnız bir yer vardır.
3. $y \in L^\times$ için bütün $w \mid v$ üzerinden çarpım $\lvert N_{L/\mathbb{Q}}(y) \rvert_v$'dir. Bütün $v$'ler üzerinden çarpım, $N_{L/\mathbb{Q}}(y)$ rasyonel sayısı için çarpım formülü gereğince $1$'dir.
:::

::: answer chk:lext-galois
1. $D_w$ grubunun mertebesi $1$'dir ve $L_w = K_v$'dir.
2. $p = 2$ ve $p = 3$ için $2, 3, 6$'dan hiçbiri $\mathbb{Q}_p$'de bir kare değildir, dolayısıyla $D_w = G$'nin mertebesi $4$'tür. $p = 5$ için yalnızca $6$ bir karedir ve $D_w$'nin mertebesi $2$'dir ve $\sqrt6$'yı sabit bırakır. $p = 23$ için $5^2 \equiv 2$ ve $7^2 \equiv 3$'tür, dolayısıyla $D_w$'nin mertebesi $1$'dir.
3. @thm:lext-decomposition teoreminin 3. maddesi gereğince bu bir Galois genişlemesi değildir.
:::

::: answer chk:lext-complex
1. İspattaki akıl yürütme gereğince $\mathbb{Q}_p(s_m)$, $a_1, \dots, a_m$'yi içerir. Bunların hepsi, mertebesi $p^{m!} - 1$ olan bir birim kökün kuvvetleridir ve $a_m$ böyle bir köktür. Demek ki $\mathbb{Q}_p(s_m) = \mathbb{Q}_p(a_m)$'dir. $a_m$'nin sınıfının minimal polinomunun derecesi $m!$'dir ve $x^N - 1$'in aynı dereceli bir çarpanına yükselir. Demek ki derece $m!$'dir.
2. $p$ karakteristiğinde. Orada $\mathbb{F}_p((t))$'nin bir cebirsel kapanışının tamlaması cebirsel kapalıdır, yalnızca ayrılabilir genişlemeler altında kapalı olmakla kalmaz.
3. Hayır. $\mathbb{Q}_p$'nin sonlu bir genişlemesi tamdır, dolayısıyla kendi tamlamasıdır. Birleşim şunun içinde olurdu: $\bar{\mathbb{Q}}_p \neq \mathbb{C}_p$.
:::

## Alıştırmalar

::: solution exr:lext-root-minus-three
$-3 \equiv 5 \pmod 8$ sayısı $\mathbb{Q}_2$'de bir kare değildir; değerlemesi tek sayı olduğundan $\mathbb{Q}_3$'te de bir kare değildir. Demek ki iki genişlemenin de derecesi $2$'dir. $1 + \sqrt{-3}$'ün normu $4$'tür ve bu, $\lvert 4 \rvert_2^{1/2} = \frac12$ ve $\lvert 4 \rvert_3^{1/2} = 1$ büyüklüklerini verir. $\sqrt{-3}$'ün normu $3$'tür ve bu, $1$ ve $3^{-1/2}$ verir. Gerçekten de $\frac{1 + \sqrt{-3}}2$, mertebesi $6$ olan bir birim köktür.
:::

::: solution exr:lext-quartic-polygon
Noktalar $(0, 3)$, $(2, 1)$ ve $(4, 0)$'dır ve hepsi köşedir. Eğimler $-1$ ve $-\frac12$'dir ve her birinin uzunluğu $2$'dir. Demek ki iki kökün değerlemesi $1$, iki kökün değerlemesi $\frac12$'dir. Birinci kenarın kalan polinomu, $\mathbb{F}_3$ üzerinde indirgenemez olan $1 + y^2$'dir. Demek ki onun çarpanı için $e = 1$ ve $f = 2$'dir. İkinci kenarın çarpanı için $e = 2$ ve $f = 1$'dir.
:::

::: solution exr:lext-two-quadratic
$2$ sayısı $5$ modülünde bir kare değildir. Demek ki $\mathbb{Q}_5(\sqrt2)$ için $f = 2$ ve $e = 1$, yerel üreteç $5$ ve taban $1, \sqrt2$'dir. $\mathbb{Q}_5(\sqrt5)$'te $\sqrt5$ elemanının değerlemesi $\frac12$'dir. Demek ki $e = 2$ ve $f = 1$, yerel üreteç $\sqrt5$ ve taban $1, \sqrt5$'tir.
:::

::: solution exr:lext-quintic-valuations
$\mathbb{Q}_5$ üzerinde köşeler $(0, 2)$, $(2, 1)$ ve $(5, 0)$'dır. Demek ki iki kökün değerlemesi $\frac12$, üç kökün değerlemesi $\frac13$'tür. @prop:lext-residual gereğince dereceleri $2$ ve $3$ olan çarpanlar, $e = 2$ ve $e = 3$ ile indirgenemezdir. $\mathbb{Q}_2$ üzerinde noktalar $(0, 0)$, $(2, 1)$, $(5, 0)$'dır. Çokgenin eğimi $0$ olan yalnız bir kenarı vardır ve bütün köklerin değerlemesi $0$'dır.
:::

::: solution exr:lext-dumas
1. $K$'nin tamlamasına geçebiliriz, çünkü orada indirgenemez olan bir polinom $K$ üzerinde indirgenemezdir. $h = v(a_0) - v(a_n)$ olsun. @thm:lext-newton-polygon gereğince bir $\alpha$ kökünün değerlemesi $\frac hn$'dir ve bu kesir en sade biçimdedir. Demek ki $n$, $K(\alpha)/K$'nin dallanma indeksini böler ve $\alpha$'nın derecesi en az $n$'dir.
2. $v(a_n) = 0$, $v(a_0) = 1$ ve $0 < i < n$ için $v(a_i) \geq 1$ olsun. $(0, 1)$'den $(n, 0)$'a giden doğru parçası $i > 0$ için $1$ yüksekliğinin aşağısındadır. Demek ki çokgen odur ve $1$, $n$ ile aralarında asaldır.
3. $2$'deki noktalar $(0, 2)$, $(1, 2)$ ve $(3, 0)$'dır. $(0, 2)$'den $(3, 0)$'a giden doğru parçasının $1$'deki yüksekliği $\frac43$'tür, dolayısıyla çokgen odur. $2$, $3$ ile aralarında asal olduğundan polinom indirgenemezdir. Eisenstein ölçütü uygulanmaz, çünkü $4$ sabit terimi böler.
:::

::: solution exr:lext-exponential
1. $k = 0, \dots, 6$ için $1/k!$'in değerlemeleri $0, 0, -1, -1, -3, -3, -4$'tür. Köşeler $(0, 0)$, $(4, -3)$ ve $(6, -4)$'tür. Demek ki dört kökün değerlemesi $\frac34$, iki kökün değerlemesi $\frac12$'dir.
2. Yükseklikler $-v_p(k!)$'dir. İlk eğim, $m_1 = \max_{k \geq 1} \frac{v_p(k!)}k < \frac1{p - 1}$ ile $-m_1$'dir ve $m_1$ köklerin değerlemelerinin en büyüğüdür. $p \mid n$ olduğundan bütün $k < n$ için $v_p(n!) > v_p(k!)$'dir. Demek ki son kenar aşağı iner ve bütün eğimler negatiftir. Dolayısıyla bütün köklerin değerlemesi pozitiftir.
3. $n$'yi bölen bir $p$ asalı seçin. Rasyonel bir kökün değerlemesi $0 < m < 1$ olan bir $m$ tam sayısı olurdu. Bu olanaksızdır.
:::

::: solution exr:lext-not-equivalent
$\mathbb{Q}$'nunkini genişleten bir mutlak değer bir normdur. $y = 3 - \sqrt2$ olsun. O zaman $y(3 + \sqrt2) = 7$'dir. $3 + c \equiv 6$ olduğundan $\lvert y \rvert_2 = \lvert 3 + c \rvert = 1$'dir. Demek ki $y$'nin birinci dönüşüm altındaki $3 - c$ görüntüsünün değerlemesi $1$'dir ve $\lvert y \rvert_1 = \frac17$ olur. Dolayısıyla bütün $m$ için $\lvert y^m \rvert_1 = 7^{-m}$ ve $\lvert y^m \rvert_2 = 1$'dir. Öyle bir $a > 0$ yoktur ki bütün $x$ için $a\lvert x \rvert_2 \leq \lvert x \rvert_1$ olsun.
:::

::: solution exr:lext-gaussian-tensor
$x^2 + 1$'i çarpanlarına ayırıyoruz. $p = 2$ için $x = z + 1$ yerine koyması $z^2 + 2z + 2$ verir, dolayısıyla cebir, $e = 2$ ve $f = 1$ olan $\mathbb{Q}_2(i)$ cismidir. $p = 3$ için polinom $3$ modülünde indirgenemezdir, dolayısıyla cebir, $e = 1$ ve $f = 2$ olan $\mathbb{Q}_3(i)$ cismidir. $p = 5$ için $c^2 = -1$ olan bir $c \in \mathbb{Z}_5$ vardır. Cebir, $i \mapsto (c, -c)$ ile $\mathbb{Q}_5 \times \mathbb{Q}_5$'tir. $\frac12(1 \otimes 1 - i \otimes c)$ elemanı $\frac12(1 - c^2, 1 + c^2) = (1, 0)$'a gider.
:::

::: solution exr:lext-krasner-root-two
1. Öteki eşlenik $-\sqrt2$'dir ve uzaklığı $\lvert 2\sqrt2 \rvert = 2^{-3/2}$'dir. Demek ki lemma bütün $r \leq 2^{-3/2}$ için geçerlidir.
2. $s = \lvert \sqrt{10} - \sqrt2 \rvert$ ve $t = \lvert \sqrt{10} + \sqrt2 \rvert$ olsun. O zaman $st = \lvert 8 \rvert = 2^{-3}$'tür ve iki elemanın farkının büyüklüğü $2^{-3/2}$'dir. $s \neq t$ ise büyük olanı $2^{-3/2}$'dir ve o zaman öteki de $2^{-3/2}$'dir. Demek ki $s = t = 2^{-3/2}$'dir. $\mathbb{Q}_2(\sqrt{10})$ cismi $\sqrt2$'yi içermez, çünkü $5$, $\mathbb{Q}_2$'de bir kare değildir. Daha büyük bir $r$ için iddia $b = \sqrt{10}$ ile bozulur.
:::

::: solution exr:lext-trace-onto
$w_1, \dots, w_n \in \mathcal{O}_L$'nin sınıfları $\ell$'nin $k$ üzerindeki bir tabanı olsun. $e = 1$ olduğundan @thm:lext-ef gereğince bunlar $\mathcal{O}_L$'nin $\mathcal{O}_K$ üzerindeki bir tabanıdır. $y \in \mathcal{O}_L$ için $y$ ile çarpmanın matrisinin $\pi$ modülündeki indirgemesi, $\ell$ üzerinde $\bar y$ ile çarpmanın matrisidir. Demek ki $\operatorname{Tr}_{L/K}(y)$'nin sınıfı $\operatorname{Tr}_{\ell/k}(\bar y)$'dir. Ayrılabilir bir genişleme için iz sıfır değildir. Demek ki $u = \operatorname{Tr}_{L/K}(y)$ bir birim olacak biçimde bir $y$ vardır. $c \in \mathcal{O}_K$ için $\operatorname{Tr}_{L/K}(cu^{-1}y) = c$ elde ederiz.

$\mathbb{Q}_2(\sqrt2)$ için $\mathcal{O}_L = \mathbb{Z}_2 + \mathbb{Z}_2\sqrt2$'dir ve $a + b\sqrt2$'nin izi $2a$'dır. Demek ki görüntü $2\mathbb{Z}_2$'dir.
:::

::: solution exr:lext-one-side
1. En sade biçimde $v(\alpha) = \frac hn$'dir. Demek ki $n \mid e$'dir ve $ef \leq n$ eşitsizliğinden $e = n$, $f = 1$ çıkar. $\alpha^s\pi^t$'nin değerlemesi $\frac{sh}n + t = \frac1n$'dir ve bu, en küçük pozitif değerdir.
2. $h = v_L(\alpha)$ olsun. O zaman $v(\alpha) = \frac hn$ en sade biçimdedir ve $n$, $e(K(\alpha)/K)$'yi böler. Demek ki $[K(\alpha) : K] \geq n$ ve $K(\alpha) = L$'dir. @cor:lext-slopes gereğince minimal polinomun çokgeninin yalnız bir kenarı vardır. Eğimi $-\frac hn$'dir ve $(n, 0)$'da biter, dolayısıyla $(0, h)$'de başlar.
3. $\alpha^5 = 27$ olsun, dolayısıyla $h = 3$ ve $n = 5$'tir. $s = 2$ ve $t = -1$ ile $\Pi = \alpha^2/3$ elde ederiz. O zaman $\Pi^5 = 3^6/3^5 = 3$'tür ve minimal polinom $x^5 - 3$'tür.
:::

::: solution exr:lext-finitely-between
1. Genişleme ayrılabilirdir ve $\mathbb{Q}_p$'nin sonlu bir $N$ Galois genişlemesinin içindedir. $\mathbb{Q}_p$ ile $N$ arasındaki cisimler, sonlu bir grubun alt gruplarına karşılık gelir.
2. $L$'nin değer grubu $v(\tau) = \frac1p$'yi içerir, dolayısıyla $p \mid e$'dir. $K$'nin kalan sınıfı cismi $\mathbb{F}_p(s)$'dir ve $L$'ninki $s$'nin bir $p$-inci kökünü içerir, dolayısıyla $p \mid f$'dir. Derece en çok $p^2$'dir. Dolayısıyla $e = f = p$ ve derece $p^2$'dir.
3. $(\sigma + c\tau)^p = s + c^pt \in K$'dir. Demek ki $M_c = K(\sigma + c\tau)$'nun derecesi en çok $p$'dir. $c \neq c'$ ile $M_c = M_{c'}$ ise bu cisim $(c - c')\tau$'yu, dolayısıyla $\tau$'yu ve $\sigma$'yı içerir. O zaman derecesi $p^2$ olan $L$'dir. Bu bir çelişkidir. $K$ cismi sonsuzdur.
:::

::: solution exr:lext-fourth-root
1. $2$'de $x^4 - 2$ polinomunun eğimi $-\frac14$ olan yalnız bir kenarı vardır. Demek ki $e = 4$ ve $f = 1$ olan yalnız bir yer vardır ve tamlama $\mathbb{Q}_2(\sqrt[4]2)$'dir. Karakteristiği $5$ olan bir cisimde $x^4 - 2$'nin bir kökünün mertebesi $16$'dır, çünkü $2$'nin mertebesi $4$'tür. $16 \mid 5^d - 1$ olan en küçük $d$, $4$'tür, dolayısıyla polinom $5$ modülünde indirgenemezdir. $e = 1$ ve $f = 4$ olan yalnız bir yer vardır. $7$'de $x^4 - 2 \equiv (x - 2)(x + 2)(x^2 + 4)$'tür ve $-4 \equiv 3$, $7$ modülünde bir kare değildir. Demek ki $e = 1$ ve $f = 1, 1, 2$ olan üç yer vardır.
2. $2 - \alpha$'nın normu $2^4 - 2 = 14$'tür. $2$'de $v(\alpha) = \frac14 < v(2)$'dir, dolayısıyla $\lvert 2 - \alpha \rvert_w = 2^{-1/4}$'tür. Dördüncü kuvveti $\frac12 = \lvert 14 \rvert_2$'dir. $7$'de $c \in \mathbb{Z}_7$, $c \equiv 2$ olan kök olsun. $\alpha \mapsto -c$ için $2 + c$ elemanı bir birimdir. Derecesi $2$ olan yer için $2 - \alpha$'nın normu $4 + c^2 \equiv 1$'dir, yani bir birimdir. $(2 - c)(2 + c)(4 + c^2) = 16 - c^4 = 14$'tür. Demek ki $\alpha \mapsto c$ olan yerde $\lvert 2 - \alpha \rvert_w = \lvert 14 \rvert_7 = \frac17$'dir ve ötekilerde büyüklük $1$'dir. Çarpım $\frac17 = \lvert 14 \rvert_7$'dir.
:::

::: solution exr:lext-cp-invariants
1. @prop:lcmp-invariants gereğince $\mathbb{C}_p$'nin yerine $\bar{\mathbb{Q}}_p$ koyabiliriz. Değer grubu @cor:lext-conjugates gereğince $p^{\mathbb{Q}}$'dur. Kalan sınıfı cismi, sonlu genişlemelerin kalan sınıfı cisimlerinin birleşimidir, dolayısıyla $\mathbb{F}_p$ üzerinde cebirseldir. Bütün $n$ için, mertebesi $p^n - 1$ olan birim köklerin sınıflarını, dolayısıyla bütün $\mathbb{F}_{p^n}$ cisimlerini içerir.
2. $\bar{\mathbb{Q}}_p$ cismi $\mathbb{C}_p$'de yoğundur. $\beta \in \bar{\mathbb{Q}}_p$'nin $\mathbb{Q}_p$ üzerindeki minimal polinomu $g(x)$ olsun. Aynı dereceli, monik ve $g(x)$'e yakın bir $h \in \mathbb{Q}[x]$ için @lem:lext-continuity, $h(x)$'in $\beta$'ya yakın bir kökünü verir. Cebirsel sayılar sayılabilir çokluktadır (@prop:aclo-countable).
3. $0 < \lvert c \rvert \leq r$ olan bir $c \in \mathbb{C}_p$ seçin. Mertebeleri $p$ ile aralarında asal olan farklı $\zeta$, $\zeta'$ birim kökleri için $\lvert c\zeta - c\zeta' \rvert = \lvert c \rvert$'dir. Böyle sonsuz sayıda birim kök vardır. Demek ki yuvar, yakınsak alt dizisi olmayan bir dizi içerir.
:::

::: solution exr:lext-henselian-unique
**Genişlemeler vardır.** $\hat K$, $K$'nin tamlaması olsun. $K$'nin sonlu bir $L$ genişlemesi, $K$ üzerinde, $\hat K$'nin bir cebirsel kapanışına gömülür ve oradaki mutlak değer $L$ üzerinde bir mutlak değer verir.

1. Genişlemelerin biricik olduğunu varsayın. O zaman $\bar K$'nin $K$'ninkini genişleten yalnızca bir mutlak değeri vardır ve $K$ üzerindeki her $\sigma$ otomorfizması için $x \mapsto \lvert \sigma(x) \rvert$ ona eşittir. $g \in \mathcal{O}[x]$, $\bar K$'deki kökleri $\alpha_1, \dots, \alpha_n$ olan monik ve indirgenemez bir polinom olsun. Köklerin büyüklüğü en çok $1$'dir ve kökler eşleniktir. Bir $\sigma$ otomorfizması, $\bar K$'nin kalan sınıfı cisminin $k$ üzerinde bir otomorfizmasını verir. Demek ki $\bar\alpha_i$ sınıfları $k$ üzerinde eşleniktir ve hepsinin minimal polinomu aynı $r(x)$'tir. $\bar g(x)$'in her indirgenemez çarpanının bir $\bar\alpha_i$ kökü vardır, dolayısıyla $\bar g(x)$, $r(x)$'in bir kuvvetidir.

    Şimdi $f \in \mathcal{O}[x]$ monik olsun ve $\bar f(x)$'in basit bir $\bar a \in k$ kökü olsun. $f(x)$'in $K$ üzerindeki monik indirgenemez çarpanlarının köklerinin büyüklüğü en çok $1$'dir, dolayısıyla bu çarpanlar $\mathcal{O}[x]$'tedir. Bunlardan birinin, $g(x)$'in, indirgemesinin $\bar a$ kökü vardır. Bu indirgeme $x - \bar a$'nın bir kuvvetidir ve kök basit olduğundan $\bar g(x) = x - \bar a$'dır. Demek ki $g(x)$'in derecesi $1$'dir ve kökü $\mathcal{O}$'da, $\bar a$ sınıfındadır. Dolayısıyla $\mathcal{O}$ bir Hensel halkasıdır.
2. Sonlu bir $L/K$ genişlemesinde mutlak değerin iki farklı genişlemesi olduğunu varsayın. $K$'nin karakteristiği $p$ ise her $y \in L$'nin, $K$ üzerinde ayrılabilir olan bir $y^{p^m}$ kuvveti vardır. Demek ki ikisi maksimal ayrılabilir alt genişleme üzerinde farklıdır. Bu, $K$'nin sonlu bir $N$ Galois genişlemesinin içindedir ve iki mutlak değer de $N$'ye genişler. Demek ki $N$'nin $v$'nin üstünde en az iki yeri vardır. $v$ mutlak değeri aşikâr değildir, çünkü aşikâr olanın sonlu bir genişlemeye yalnızca bir genişlemesi vardır.

    $w$, $D_w$ ve $Z$ alıştırmadaki gibi olsun. $D_w = \operatorname{Gal}(N/Z)$ grubu, $N$'nin $w|_Z$'nin üstündeki yerlerini geçişli olarak permüte eder ve $w$'yi sabit bırakır. Demek ki $N$'nin $v$'nin üstündeki bir $w' \neq w$ yerinin $Z$'ye kısıtlaması $w|_Z$'den farklıdır. $Z$ üzerinde zayıf yaklaşım (@thm:labs-weak-approximation) gereğince alıştırmadaki gibi bir $b \in Z$ vardır.

    $\sigma \in D_w$ için $\sigma(b) = b$'dir. $\sigma \notin D_w$ için $\lvert \sigma(b) \rvert_w = \lvert b \rvert_{\sigma^{-1}w} < 1$'dir, oysa $\lvert b \rvert_w = 1$'dir. Demek ki $b$'nin, $b$ dışındaki bütün eşleniklerinin $w$'deki büyüklüğü $1$'den küçüktür ve en az bir eşlenik daha vardır. $b$'nin $K$ üzerindeki $g(x)$ minimal polinomunun katsayıları $\mathcal{O}$'dadır ve indirgemesi $m \geq 2$ ile $x^{m - 1}(x - 1)$'dir. Demek ki $1$, indirgemenin basit bir köküdür. $\mathcal{O}$ bir Hensel halkası olsaydı $g(x)$'in $K$'de bir kökü olurdu. Ama $g(x)$, derecesi $m \geq 2$ olan indirgenemez bir polinomdur. Demek ki $\mathcal{O}$ bir Hensel halkası değildir.
:::

::: solution exr:lext-not-spherical
1. $r_n$'nin yerine $\lvert x \rvert$'in en çok $r_n$ olan en büyük değerini koyabiliriz ve diskler değişmez. O zaman $r_1 \geq r_2 \geq \dots$'dir, çünkü $D_{n+1} \subseteq D_n$'dir. $r_n$'ler $0$'a yakınsamıyorsa bir $n$'den itibaren sabittir. O zaman diskler oradan itibaren eşittir, çünkü bir diskin her noktası bir merkezdir. $r_n \to 0$ ise $a_n$ merkezleri bir Cauchy dizisidir. Limiti bütün disklerdedir, çünkü diskler kapalıdır.
2. @exr:lext-cp-invariants alıştırması gereğince sayılabilir yoğun bir $\{c_1, c_2, \dots\}$ alt kümesi vardır. $r_n = p^{1/n}$ olsun. Bu dizi azalarak $1$'e yakınsar. $D_1$, yarıçapı $r_1$ olan ve $c_1 \notin D_1$ olan bir disk olsun. $D_{n - 1}$, $a$ merkeziyle verilmişse $\lvert y \rvert = r_{n - 1}$ olan bir $y \in \mathbb{C}_p$ seçin. $a$ çevresindeki ve $a + y$ çevresindeki, yarıçapı $r_n < r_{n - 1}$ olan diskler $D_{n - 1}$'in içindedir ve ortak noktaları yoktur. Demek ki bunlardan biri $c_n$'yi içermez ve onu $D_n$ olarak alıyoruz.

    $x$'in bütün $D_n$'lerde olduğunu varsayın. $\lvert x - c_m \rvert \leq 1$ olan bir $m$ vardır. $1 < r_m$ ve $x \in D_m$ olduğundan $c_m \in D_m$ elde ederiz. Bu bir çelişkidir.
:::

::: solution exr:lext-compute-degrees
Tablo $99$ polinomu sayar ve türler, çarpanların $(e, f)$ ikilileridir.

| Çarpanlar $(e, f)$ | $p = 2$ | $p = 3$ |
|---|---|---|
| $(1, 1)$, $(1, 1)$, $(1, 2)$ | $25$ | $9$ |
| $(1, 1)$, $(1, 1)$, $(2, 1)$ | $1$ | $5$ |
| $(1, 1)$, $(1, 3)$ | $0$ | $28$ |
| $(1, 1)$, $(3, 1)$ | $16$ | $17$ |
| $(1, 2)$, $(1, 2)$ | $0$ | $12$ |
| $(1, 4)$ | $25$ | $21$ |
| $(2, 2)$ | $2$ | $1$ |
| $(4, 1)$ | $28$ | $6$ |
| karar verilmedi | $2$ | $0$ |

Karar verilen her durumda $ef$ çarpımlarının toplamı $4$'tür. $p = 2$ için, $a$ tek sayı ise durum $\bar g(x)$'ten bellidir. $b$ de tek sayı ise $\bar g(x) = x^4 + x + 1$ indirgenemezdir. $b$ çift sayı ise $\bar g(x) = x(x + 1)(x^2 + x + 1)$'dir.

Algoritma $p = 2$ için $x^4 + 4x + 4$ ve $x^4 + 8x + 4$'e karar vermez. Çokgenin eğimi $-\frac12$ olan yalnız bir kenarı vardır ve kalan polinomu $\mathbb{F}_2$ üzerinde $y^2 + 1 = (y + 1)^2$'dir. Karar vermek için $\alpha$, $a = 4$ ya da $a = 8$ ile $x^4 + ax + 4$'ün bir kökü olsun, dolayısıyla $v(\alpha) = \frac12$'dir. Şu geçerlidir:
$$ (\alpha^2 + 2\alpha + 2)(\alpha^2 - 2\alpha + 2) = \alpha^4 + 4 = -a\alpha . $$
İki çarpanın farkı, değerlemesi $\frac52$ olan $4\alpha$'dır. Çarpanların değerlemeleri farklı olsaydı küçük olanı $\frac52$ olurdu ve toplamları $5$'ten büyük olurdu. Ama toplam $v(a) + \frac12 \leq \frac72$'dir. Demek ki iki değerleme eşittir ve $a = 4$ için $\frac54$, $a = 8$ için $\frac74$'tür. Dolayısıyla $4$, $e$'yi böler ve iki polinom da $e = 4$ ve $f = 1$ ile indirgenemezdir.
:::

::: solution exr:lext-lean-spectral
```lean
import Mathlib.Analysis.Normed.Unbundled.SpectralNorm

variable {K L : Type*} [NontriviallyNormedField K] [Field L] [Algebra K L]

theorem spectral_extends (c : K) :
    spectralNorm K L (algebraMap K L c) = ‖c‖ :=
  spectralNorm_extends c

theorem spectral_sqrt [IsUltrametricDist K] [Algebra.IsAlgebraic K L]
    {a : L} {c : K} (h : a ^ 2 = algebraMap K L c) :
    spectralNorm K L a = ‖c‖ ^ (1 / 2 : ℝ) := by
  have h2 : spectralNorm K L a ^ 2 = ‖c‖ := by
    rw [← isPowMul_spectralNorm a one_le_two, h, spectralNorm_extends]
  rw [← h2, ← Real.sqrt_eq_rpow, Real.sqrt_sq (spectralNorm_nonneg a)]
```
Birinci teorem Mathlib'in bir lemmasıdır. İkincisi için kuvvet kuralını, `isPowMul_spectralNorm`'u kullanıyoruz: $a^m$'nin spektral normu, $a$'nınkinin $m$-inci kuvvetidir. Demek ki $\lvert a \rvert^2 = \lvert c \rvert$'dir ve karekökü alıyoruz. Kuvvet kuralı tam bir cisim gerektirmez. Mathlib'de iki eleman için çarpım kuralı `spectralMulAlgNorm`'dur ve orada, @thm:lext-extension teoremindeki gibi, $K$ tam olmalıdır.
:::
