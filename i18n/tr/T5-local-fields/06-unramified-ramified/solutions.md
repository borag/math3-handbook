---
title: "Çözümler"
source: content/T5-local-fields/06-unramified-ramified/solutions.md
source_hash: "fa7c396d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lunr-opening
1. $-1 \equiv 7 \pmod 8$'dir, dolayısıyla $\sqrt{-1}$, $d = 7$ olan cisimdedir. $-2 = 2 \cdot (-1)$, $14$'ün sınıfındadır.
2. Hayır. $x = \sqrt7 + \sqrt3$ ve $y = \sqrt7 - \sqrt3 = x - 2\sqrt3$ olsun. O zaman $v(x) + v(y) = 2$'dir. $v(x) \neq 1$ ise $v(y) = \min(v(x), 1)$'dir ve toplam $2$ değildir. Demek ki $v(x) = 1$'dir ve $\frac x2$ bir birimdir.
3. Yalnızca $\mathbb{Q}_p(\sqrt\varepsilon)$. $\sqrt\varepsilon$'un sınıfı $\mathbb{F}_p$'de değildir. Öteki iki cisimde $v(\sqrt p) = \frac12$'dir, dolayısıyla $e = 2$ ve $f = 1$'dir.
:::

::: answer chk:lunr-unramified
1. İndirgeme, $\mathbb{F}_2$'de kökü olmayan, dolayısıyla indirgenemez olan $x^3 + x + 1$'dir. Genişleme, kalan sınıfı cismi $\mathbb{F}_8$ olan dallanmamış genişlemedir. Derecesi $3$'tür ve tam sayılar halkası her $a$ kökü için $\mathbb{Z}_2[a]$'dır.
2. $\bar g(x)$'in kökleri basit olmalıdır. Bu, kökün varlığını Newton yöntemiyle verir ve farklı köklerin sınıflarının farklı olduğunu gösterir.
3. $7$ modülündeki küpler $0, 1, 6$'dır. Demek ki $x^3 - 2$, $7$ modülünde indirgenemezdir ve genişleme $3$ dereceli dallanmamış bir genişlemedir. Galois'dır, çünkü kalan sınıfı cisimlerinin $\mathbb{F}_{343}/\mathbb{F}_7$ genişlemesi Galois'dır.
:::

::: answer chk:lunr-local
1. $2$'nin $7$, $11$ ve $15$ modüllerindeki mertebeleri $3$, $10$ ve $4$'tür.
2. Evet. $2$ sayısı $5$ modülünde bir kare değildir, dolayısıyla genişleme $2$ dereceli dallanmamış bir genişlemedir. Norm grubunun indeksi $2$, kareler grubunun indeksi $4$'tür. Her $x^2$ karesi $x$'in normudur.
3. $\varphi$, $1 + \pi$'yi sabit bırakır. Ama $(1 + \pi)^q \equiv 1 \pmod{\pi^2}$'dir, çünkü $p$ içteki binom katsayılarını böler. Demek ki $(1 + \pi)^q \neq 1 + \pi$'dir.
:::

::: answer chk:lunr-maximal
1. $L$, $\sqrt{-1}$'i içerir ve $L_0 = \mathbb{Q}_3(\sqrt{-1})$'dir. $L$'nin derecesi $4$'tür ve $e \geq 2$'dir.
2. $L = K_n$ cismi $K$ üzerinde Galois'dır. Demek ki $[LM : M] = [L : L \cap M]$'dir ve bu, $[L : K]$'yi böler.
3. Örneğin, bütün $j$'ler için $K_{2^j}$ üzerinde birim dönüşüm olan ve $n$ tek sayı olmak üzere bütün $K_n$'ler üzerinde $\varphi$'ye eşit olan eleman. Birinci özelliği olan bir $\varphi^i$ kuvveti için, bütün $j$'ler için $2^j \mid i$'dir, dolayısıyla $i = 0$'dır.
:::

::: answer chk:lunr-eisenstein
1. Yalnızca birincisi. İkincisinde $v(9) = 2$'dir ve üçüncüsünde sabit terim bir birimdir. Üçüncüsü için $x = y - 1$ koyun. O zaman $(y - 1)^3 - 3(y - 1) + 1 = y^3 - 3y^2 + 3$ bir Eisenstein polinomudur.
2. $v_M(a_0) = e(M/K)$ değerlemesi $1$ olmalıdır. Demek ki ancak ve ancak $e(M/K) = 1$ ise $M$ üzerinde bir Eisenstein polinomudur.
3. $\Pi^3 - 2\Pi + 2 = 0$'dan $2 = \Pi(2 - \Pi^2)$ elde ederiz. Demek ki $\frac2\Pi = 2 - \Pi^2$'dir.
:::

::: answer chk:lunr-tame
1. Burada $g = \gcd(4, 2) = 2$'dir. Her birinde $2$ cisim olan $2$ sınıfta $4$ alt cisim vardır. Hiçbiri Galois değildir, çünkü her birinin kendisinden farklı bir eşleniği vardır.
2. $7$, $2^f - 1$'i böler, dolayısıyla $3$, $f$'yi böler.
3. $u$'nun sınıfındaki $w \in U_K$ elemanını bu verir. $\ell$, $k$'den büyükse $u$'nun sınıfı $k$'de olmayabilir.
:::

::: answer chk:lunr-finite
1. Minimumdaki $i = n$ terimi $n - 1 + n\,v_K(n)$'dir. Bu terim ancak ve ancak $1 \leq i < n$ için $v_K(ia_i) > v_K(n)$ ise en küçüktür. Bir örnek $x^n - \pi$'dir.
2. $\mathbb{Q}_2(i)$'nin derecesi $2$'dir, dolayısıyla $2^4 - 1 = 15$ tane vardır.
3. $x^3 + 3x^2 + 3$ için terimler $3 \cdot 1 + 1 = 4$ ve $3 \cdot 1 + 2 = 5$'tir, dolayısıyla $d(L) = 4$'tür. $x^3 - 3$ için yalnızca $5$ terimi kalır.
:::

::: answer chk:lunr-cyclotomic
1. $45 = 9 \cdot 5$'tir, dolayısıyla $e = \varphi(9) = 6$'dır. $3$'ün $5$ modülündeki mertebesi $4$'tür, dolayısıyla $f = 4$'tür.
2. $2$'nin $15$ modülündeki mertebesi $4$'tür. Demek ki her kök $4$ dereceli bir cisim üretir ve $8$ dereceli $\Phi_{15}(x)$'in iki çarpanı vardır.
3. $\zeta^3$'ün mertebesi $3$'tür, dolayısıyla $1 - \zeta^3$, $\mathbb{Q}_3(\zeta_3)$'ün bir yerel üretecidir. Değerleme $\frac12$'dir.
:::

::: answer chk:lunr-computing
1. Üç terimin değerlemeleri $6$, $4$ ve $5$'tir, dolayısıyla $v_L = 4$'tür. $\Pi^2 \cdot \Pi^2 = \Pi^4 = 2\Pi$'dir.
2. $\mathbb{Q}_2(\sqrt[3]2)$'de kalan sınıfı cismi $\mathbb{F}_2$'dir ve $h(0) = 1$ ile $h(1) = 3$ birimdir. Demek ki bütün sınıflar elenir ve kök yoktur. $\mathbb{Q}_7$'de $2$ ve $4$ sınıfları için $h(2) = 7$ ve $h(4) = 21$'dir ve $h'(2) = 5$ ile $h'(4) = 9$ birimdir. Demek ki iki kök vardır.
3. Eksik toplam $\frac29$'dur. $d(L) = 5$ olan sınıfın toplamı $\frac19$'dur, dolayısıyla $\frac19$ kalır. Bu, $d(L) = 4$ olan tek bir devirli cisimdir. Olanaklı öteki toplamlar olan $1$ ve $\frac13$ fazla büyüktür.
:::

## Alıştırmalar

::: solution exr:lunr-zeta-eight
$p = 2$ için genişleme, $e = 4$ ve $f = 1$ ile, tam dallanır (@thm:lunr-cyclotomic). Tek sayı olan $p$ için $e = 1$'dir ve $f$, $p$'nin $8$ modülündeki mertebesidir: $3^2 \equiv 7^2 \equiv 1$'dir, dolayısıyla $p = 3$ ve $p = 7$ için $f = 2$'dir. $p = 17 \equiv 1$ için $f = 1$'dir, dolayısıyla $\zeta_8 \in \mathbb{Q}_{17}$'dir.
:::

::: solution exr:lunr-sqrt-three
İz $6$, norm $9 - 3 = 6$'dır. Demek ki $3 + \sqrt3$, $x^2 - 6x + 6$ Eisenstein polinomunun bir köküdür ve @thm:lunr-eisenstein gereğince bir yerel üreteçtir. $(3 + \sqrt3)^2 = 12 + 6\sqrt3 = 6(2 + \sqrt3)$'tür. Demek ki $u = \frac1{3(2 + \sqrt3)} = \frac{2 - \sqrt3}3$'tür. $2 - \sqrt3$'ün normu $1$'dir, dolayısıyla $u$ bir birimdir.
:::

::: solution exr:lunr-seven
$7$ modülündeki sıfırdan farklı kareler $1, 2, 4$'tür.

- $-1 \equiv 6$, $3$ ve $5$ birimleri kare değildir. Üç cismin hepsi dallanmamış kuadratik genişlemedir.
- $50 \equiv 1$ bir karedir ve $2$ bir kare olduğundan $98 = 2 \cdot 7^2$ de bir karedir. Bu iki cisim $\mathbb{Q}_7$'dir.
- $7$ ve $14$'ün değerlemesi tek sayıdır, dolayısıyla bu cisimler dallanmıştır. $2$ oranı $\mathbb{Q}_7$'de bir karedir, dolayısıyla eşittirler.
:::

::: solution exr:lunr-five
$1$ sayısı bir karedir ve $2$, $5$ modülünde bir kare değildir. Demek ki $d = 2$'dir. Birim kök $\zeta = \frac{-1 + \sqrt{-3}}2$'dir. $-\frac32 \equiv 1 \pmod 5$'tir, dolayısıyla $c \in \mathbb{Z}_5$, $c \equiv 1 \pmod 5$ ile $-3 = 2c^2$'dir. $25$ modülünde $2$'nin tersi $13$'tür, dolayısıyla $c^2 \equiv -39 \equiv 11$'dir. $c = 1 + 5s$ ile $1 + 10s \equiv 11$ elde ederiz, dolayısıyla $s = 1$ ve $c \equiv 6$'dır. O zaman $a = -\frac12 \equiv 12$ ve $b = \frac c2 \equiv 3 \pmod{25}$ ile $\zeta = a + b\sqrt2$'dir.

Kontrol: $\zeta^2 + \zeta + 1 = 0$, $a^2 + 2b^2 + a + 1 \equiv 144 + 18 + 12 + 1 = 175 \equiv 0 \pmod{25}$ olmasını gerektirir.
:::

::: solution exr:lunr-zeta-twelve
@cor:lunr-cyclotomic gereğince:

- $p = 2$: $12 = 4 \cdot 3$, $e = \varphi(4) = 2$'dir ve $f = 2$, $2$'nin $3$ modülündeki mertebesidir;
- $p = 3$: $12 = 3 \cdot 4$, $e = \varphi(3) = 2$'dir ve $f = 2$, $3$'ün $4$ modülündeki mertebesidir;
- $p = 5$: $e = 1$'dir ve $5^2 \equiv 1 \pmod{12}$, $f = 2$ verir.

Demek ki $\mathbb{Q}_5$ üzerinde $2$ dereceli iki çarpan vardır. $c^2 = -1$ olan bir $c \in \mathbb{Z}_5$ alalım. O zaman şu geçerlidir:
$$ (x^2 - cx - 1)(x^2 + cx - 1) = (x^2 - 1)^2 - c^2x^2 = x^4 - x^2 + 1 . $$
:::

::: solution exr:lunr-cyclotomic-norm
1. $N = p^{n - m}$ olsun. @thm:lunr-cyclotomic gereğince $\mathbb{Q}_p(\zeta)$ cisminin $F = \mathbb{Q}_p(\zeta_{p^m})$ üzerindeki derecesi $N$'dir. $\zeta^N$'nin mertebesi $p^m$ olduğundan $x^N - \zeta^N$ polinomunun katsayıları $F$'dedir ve $\zeta$ onun bir köküdür. Demek ki bu, $\zeta$'nın $F$ üzerindeki minimal polinomudur. $1 - \zeta$'nın normu, onun $1$'deki değeri olan $1 - \zeta^N$'dir.
2. $p \nmid m'$ ile $m = p^sm'$ olsun. O zaman $m' > 1$'dir, çünkü $m$'nin $p$'den farklı bir asal böleni vardır. $1 - \zeta$ sayısı tamdır. Birim değilse $\zeta$'nın sınıfı $1$'dir. Demek ki $\zeta^{p^s}$'nin sınıfı da $1$'dir. Ama $\zeta^{p^s}$'nin mertebesi $p$ ile aralarında asal olan $m' > 1$'dir ve $x^{m'} - 1$, $p$ modülünde ayrılabilirdir. Demek ki farklı köklerin sınıfları farklıdır ve $\zeta^{p^s} = 1$'dir, bu ise bir çelişkidir.
:::

::: solution exr:lunr-coprime-roles
$L \cap M$, $M$'nin bir parçası olarak $K$ üzerinde dallanmamıştır. @prop:lext-tower gereğince kalan sınıfı derecesi $f(L/K) = 1$'i böler. Demek ki derecesi $1$'dir.

Bileşik cisim için $e(LM/K) \geq e(L/K) = n$ ve $f(LM/K) \geq f(M/K) = r$'dir. Demek ki $[LM : K] = e(LM/K)f(LM/K) \geq nr$'dir. Bileşik cismin derecesi en çok $nr$'dir. Demek ki bunların hepsi eşitliktir. Kule kuralları gereğince $f(LM/M) = 1$ ve $e(LM/L) = 1$'dir. $LM/L$ genişlemesi @prop:lunr-composite gereğince dallanmamıştır; bu önerme kalan sınıfı cismi genişlemesinin ayrılabilirliğini de verir.
:::

::: solution exr:lunr-cubic-seven
$7$ modülündeki küpler $0, 1, -1$'dir. Demek ki $x^3 - 2$ ve $x^3 - 5$, $7$ modülünde indirgenemezdir ve ikisi de $3$ dereceli dallanmamış genişlemeyi verir. $5 \equiv -2$ olduğundan $-\frac52 \equiv 1 \pmod 7$'dir. Demek ki $c \in \mathbb{Z}_7$ ile $-\frac52 = c^3$'tür ve köklerin bir seçimi için $\sqrt[3]5 = -c\sqrt[3]2$'dir.

$7$ ve $14 = 2 \cdot 7$ için olan genişlemeler farklıdır: @cor:lunr-tame-count sonucunun ispatı gereğince yalnızca $2$ bir küp ise izomorfturlar ve bu yanlıştır.

Yalnız bir dallanmamış genişleme ve $e = 3$ tane tam dallanan genişleme vardır. Toplam $4$'tür. $\gcd(3, 6) = 3$ olduğundan hepsi Galois'dır.
:::

::: solution exr:lunr-quartic-five
Burada $e = 4$, $q = 5$ ve $g = \gcd(4, 4) = 4$'tür. @cor:lunr-tame-count gereğince, her birinde bir cisim olan $4$ sınıf vardır. Bunlar $u = 1, 2, 3, 4$ için $L_u = \mathbb{Q}_5(\sqrt[4]{5u})$'dur, çünkü birimlerin dördüncü kuvvetleri $5$ modülünde $1$'dir. $\mathbb{Q}_5$ cismi, mertebesi $4$ olan birim kökleri içerir. Demek ki $L_u$, $x^4 - 5u$'nun bütün köklerini içerir ve Galois'dır. Grubu $I$'dır ve bu, @prop:lunr-tame-group gereğince devirlidir.

$4$ dereceli tam dallanan devirli bir genişlemenin tek bir kuadratik alt cismi vardır; bu, burada $\mathbb{Q}_5(\sqrt{5u})$'dur. Bu cisim ancak ve ancak $u$, $5$ modülünde bir kare ise, dolayısıyla $u = 1$ ve $u = 4$ için $\sqrt5$'i içerir. @prop:lunr-zeta-p gereğince $\mathbb{Q}_5(\zeta_5)$ cismini $\sqrt[4]{-5}$ üretir ve $-1 \equiv 4$'tür. Demek ki bu $L_4$'tür.
:::

::: solution exr:lunr-hidden-part
1. Birinci cisim, işaret farkıyla, $\frac{\sqrt{-3}}{\sqrt3} = \sqrt{-1}$'i içerir ve $\mathbb{Q}_3(\sqrt{-1})$ dallanmamıştır. İkincisi $\sqrt{21}$'i içerir ve $21 \equiv 5 \pmod 8$'dir, dolayısıyla bu, $\mathbb{Q}_2(\sqrt5)$ cismidir. İki durumda da $e \geq 2$ ve derece $4$'tür. Demek ki bunlar en büyük dallanmamış genişlemelerdir.
2. @prop:lunr-quadratic gereğince iki cisim $K(\sqrt\pi)$ ve $K(\sqrt{\varepsilon\pi})$'dir. Bileşik cisim $\sqrt\varepsilon$'u içerir, dolayısıyla $f \geq 2$'dir. Ayrıca $e \geq 2$'dir ve derece $4$'tür. $\mathbb{Q}_2$ için bu yanlıştır: $\mathbb{Q}_2(\sqrt2, \sqrt3)$, $2$, $3$ ve $6$ için olan kuadratik cisimleri içerir ve bunların hiçbiri dallanmamış değildir. Demek ki $f = 1$ ve $e = 4$'tür.
:::

::: solution exr:lunr-count-tame
$L$'nin derecesi $n$ ve kalan sınıfı derecesi $f$ olsun ve $e = \frac nf$ olsun. O zaman, $K = \mathbb{Q}_p$ olmak üzere, $L_0 = K_f$'dir ve $L$, $K_f$'nin $e$ dereceli tam dallanan bir genişlemesidir. Tersine, $K_f$'nin $\bar{\mathbb{Q}}_p$'deki $e$ dereceli her tam dallanan genişlemesi, $\mathbb{Q}_p$'nin $L_0 = K_f$ olan $n$ dereceli bir genişlemesidir. $e$, $p$ ile aralarında asal olduğundan @cor:lunr-tame-count gereğince bunlardan $e$ tane vardır. Bütün $f \mid n$ üzerinden toplam $\sum_{e \mid n} e = \sigma(n)$'dir.

$n = 2$ ve tek sayı olan $p$ için bu, @prop:lunr-quadratic önermesindeki gibi, $3$ verir.
:::

::: solution exr:lunr-tame-splitting
1. $\zeta$, mertebesi $e$ olan bir birim kök ve $\Pi$, $x^e - \pi$'nin bir kökü olsun. O zaman $M = K(\zeta, \Pi)$'dir ve @cor:lunr-each-degree gereğince $K(\zeta) = K_r$, $r$ dereceli dallanmamış bir genişlemedir. $x^e - \pi$ polinomu $K_r$ üzerinde bir Eisenstein polinomudur. Demek ki $[M : K] = er$'dir ve bu, grubun mertebesidir. $\sigma \in \operatorname{Gal}(M/K)$ için, $q$'nun bir $c$ kuvvetiyle $\sigma(\zeta) = \zeta^c$ ve $\sigma(\Pi) = \zeta^b\Pi$'dir. Demek ki $\sigma(\zeta^j\Pi) = \zeta^{cj + b}\Pi$'dir. $j$ üsleri üzerindeki etki, $j \mapsto cj + b$ dönüşümlerinin grubuna bir homomorfizmadır. Birebirdir, çünkü kökler $M$'yi üretir. O grubun da $er$ elemanı vardır, çünkü $q$'nun $e$ modülündeki mertebesi $r$'dir.
2. $j \mapsto j + 1$ ve $j \mapsto qj$ dönüşümleri ancak ve ancak $q \equiv 1 \pmod e$ ise birbiriyle değişmelidir. Bu durumda $r = 1$'dir ve grup, mertebesi $e$ olan devirli bir gruptur. Demek ki grup ancak ve ancak $e$, $q - 1$'i bölerse değişmelidir.
:::

::: solution exr:lunr-not-complete
$K^{ur}$, $n \geq 1$ için $F_n = K_{n!}$ cisimlerinin birleşimidir, çünkü $m \leq n$ için $K_m \subseteq K_{n!}$'dir. Her $F_n$, $K$'nin sonlu bir genişlemesidir, dolayısıyla tamdır. Dolayısıyla $K^{ur}$'de kapalıdır. Hiç disk içermez: $x \in F_n$ olsun ve $\lvert y \rvert < \rho$ olan bütün $y \in K^{ur}$ için $x + y \in F_n$ olduğunu varsayın. O zaman $F_n$ bütün bu $y$'leri içerir. $K^{ur}$'nin her elemanı böyle bir $y$'nin $\pi$'nin bir kuvvetine bölünmüş hâlidir, dolayısıyla $F_n = K^{ur}$'dir. Bu yanlıştır, çünkü $n \geq 1$ için $K_{(n + 1)!}$ daha büyüktür.

Demek ki $K^{ur}$, içi boş olan kapalı kümelerin sayılabilir bir birleşimidir. Boş olmayan tam bir metrik uzayın böyle bir gösterimi yoktur (@cor:cplt-baire). Demek ki $K^{ur}$ tam değildir.
:::

::: solution exr:lunr-degree-p
$(\mathbb{Z}/p^2)^\times$ grubu, mertebesi $p(p - 1)$ olan devirli bir gruptur. Demek ki mertebesi $p - 1$ olan tek bir alt grubu vardır. Bu, $p$ dereceli biricik $L$ alt cismine karşılık gelir. $L$, tam dallanan bir genişlemenin parçası olarak tam dallanır.

$p = 3$ için $\zeta$'nın mertebesi $9$ ve $\theta = \zeta + \zeta^{-1}$ olsun. O zaman $\theta^3 = \zeta^3 + \zeta^{-3} + 3\theta = -1 + 3\theta$'dır. Demek ki $\theta$, $x^3 - 3x + 1$'in bir köküdür ve $\theta + 1$, $(x - 1)^3 - 3(x - 1) + 1 = x^3 - 3x^2 + 3$'ün bir köküdür. Bu bir Eisenstein polinomudur, dolayısıyla $\theta$'nın derecesi $3$'tür. @eq:lunr-d-formula gereğince terimler, $i = 2$ için $3 \cdot 1 + 1 = 4$ ve $i = 3$ için $3 \cdot 1 + 2 = 5$'tir. Demek ki $d(L) = 4$'tür.
:::

::: solution exr:lunr-mass-tame
1. $\Pi$ bir kök ve $L = K(\Pi)$ olsun. $\Pi^n = -a_0 - a_1\Pi - \dots - a_{n - 1}\Pi^{n - 1}$'de birinciden sonraki bütün terimler için $v_L \geq n + 1$'dir. Demek ki $w \in U_L^{(1)}$ ile $\Pi^n = -a_0w$'dir. $n$, $q$ ile aralarında asal olduğundan $z \in U_L$ ile $w = z^n$'dir (@prop:lhen-powers). Demek ki $(\Pi/z)^n = -a_0$'dır. $x^n + a_0$ polinomu bir Eisenstein polinomudur ve bir kökü $L$'dedir. Demek ki $L$'yi bu kök üretir.
2. @cor:lunr-tame-count gereğince $L$'nin sınıfı yalnızca $-\frac{a_0}\pi$ biriminin $k^\times/k^{\times n}$'deki sınıfına bağlıdır. Bu grubun $\gamma = \gcd(n, q - 1)$ elemanı vardır ve her biri, $a_0$ katsayılarının aynı $\frac1\gamma$ payı için ortaya çıkar. $L$'nin otomorfizmalarının sayısı, $x^n + a_0$'ın $L$'deki köklerinin sayısıdır, bu ise $\gamma$'dır. Ayrıca $d(L) = n - 1$'dir. Demek ki pay, ileri sürüldüğü gibi, $\frac1{\lvert \operatorname{Aut}(L/K) \rvert}q^0$'dır. Her sınıfın $\frac n\gamma$ alt cismi vardır ve kütle formülünün bütün terimleri $1$'dir. Demek ki toplam $\gamma \cdot \frac n\gamma = n$'dir.
:::

::: solution exr:lunr-mass-two
$q$ tek sayı ise ikisi için de $d(L) = 1$ olan iki dallanmış kuadratik genişleme vardır. Toplam $1 + 1 = 2$'dir. Şimdi $q$ çift sayı ve $e = v_K(2) \geq 1$ olsun.

1. $x^2 - \pi u$ polinomu bir Eisenstein polinomudur. @eq:lunr-d-formula gereğince $d(L) = 2e + 1$'dir.
2. $\Pi = \frac{\sqrt c - 1}{\pi^j}$ olsun. O zaman $(1 + \pi^j\Pi)^2 = c$ şunu verir:
$$ \Pi^2 + \frac2{\pi^j}\Pi - \pi u = 0 . $$
Burada $v_K(2/\pi^j) = e - j \geq 1$'dir. Demek ki bu bir Eisenstein polinomudur ve $d(L) = \min(2(e - j), 2e + 1) = 2(e - j)$'dir.
3. Düzeylerdeki kareleri hesaplıyoruz. $x \in \mathcal{O}_K$ ve $a \geq 0$ için $1 + \pi^ax$'in karesi $1 + 2\pi^ax + \pi^{2a}x^2$'dir. Ortadaki terimin değerlemesi en az $e + a$'dır.

*$0 < j < e$ olan $2j$ düzeyi.* $a = j$ için $2a < e + a$'dır. Demek ki kare, $\pi^{2j + 1}$ modülünde $1 + \pi^{2j}x^2$'dir. $x \mapsto x^2$ dönüşümü $k$ üzerinde örtendir. Demek ki $U_K^{(2j)}$'nin her elemanı, bir kare ile $U_K^{(2j + 1)}$'in bir elemanının çarpımıdır ve $G_{2j} = G_{2j + 1}$'dir. $j = 0$ için de aynısı geçerlidir, çünkü $k^\times$'in her elemanı bir karedir.

*$j < e$ olan $2j + 1$ düzeyi.* Bir $w$ birimi için $w^2 \in U_K^{(1)}$ olsun. $x \mapsto x^2$ dönüşümü $k$ üzerinde birebirdir, dolayısıyla $w \in U_K^{(1)}$'dir. $w \neq 1$ ise $a \geq 1$ ve bir $x$ birimiyle $w = 1 + \pi^ax$'tir. $a < e$ ise $w^2$ tam olarak $2a$ düzeyindedir. $a \geq e$ ise $U_K^{(2e)}$'dedir. Demek ki $U_K^{(2j + 1)}$'deki bir kare zaten $U_K^{(2j + 2)}$'dedir. Dolayısıyla $G_{2j + 1}/G_{2j + 2} \cong U_K^{(2j + 1)}/U_K^{(2j + 2)}$'nin $q$ elemanı vardır.

*$2e$ düzeyi.* @prop:lhen-powers gereğince $U_K^{(2e + 1)}$'in bütün elemanları karedir, dolayısıyla $G_{2e + 1}$ aşikârdır. $2 = \pi^e\eta$ olsun. $1 + \pi^ex$'in karesi $1 + \pi^{2e}(x^2 + \eta x)$'tir. $k$ üzerindeki $x \mapsto x^2 + \eta x$ dönüşümü toplamsaldır ve çekirdeğinin $2$ elemanı vardır, dolayısıyla görüntüsünün indeksi $2$'dir. Önceki adım gereğince $U_K^{(2e)}$'deki bir kare için $a \geq e$'dir. Demek ki $G_{2e}$'nin iki elemanı vardır.

*Sayım.* Demek ki $G_{2j + 1}$'in $2q^{e - j}$ elemanı vardır ve $2q^{e - j} - 2q^{e - j - 1} = 2q^{e - j - 1}(q - 1)$ sınıf $G_{2j + 1}$'dedir ama $G_{2j + 2}$'de değildir. 2\. madde gereğince bunlar $d(L) = 2(e - j)$ olan tam dallanan cisimler verir. Birimlerin bütün sınıflarının sayısı $2q^e$'dir. Demek ki $d(L) = 2e + 1$ olan $2q^e$ tane $\pi u$ sınıfı da vardır. $G_{2e}$'deki aşikâr olmayan sınıf dallanmamış genişleme olmak zorundadır, çünkü tam olarak bir sınıf dallanmamış bir genişleme verir. Bütün $q^{-(d(L) - 1)}$'lerin toplamı şudur:
$$ 2q^e \cdot q^{-2e} + \sum_{j = 0}^{e - 1} 2q^{e - j - 1}(q - 1) \cdot q^{1 - 2(e - j)} = 2q^{-e} + 2(q - 1)\sum_{s = 1}^{e} q^{-s} = 2q^{-e} + 2(1 - q^{-e}) = 2 . $$
:::

::: solution exr:lunr-compute-cubic
Program her $p$ için, $p$'nin yeterince büyük bir kuvveti modülündeki Eisenstein polinomlarını dolaşır ve her sınıf için bir polinom tutar. $s$ otomorfizması olan bir sınıf $\frac ns$ alt cisim içerir.

*Kübik genişlemeler.* $\mathbb{Q}_2$ ve $\mathbb{Q}_5$ için, $x^3 - p$'nin verdiği, yalnız bir otomorfizması olan ve $d(L) = 2$ olan tek bir sınıf vardır. Üç alt cismin her biri $1$ terimini verir ve toplam $3$'tür. $\mathbb{Q}_3$ için, $6 + 6 + 9 = 21$ alt cisimle, @ex:lunr-cubic-three örneğindeki dokuz sınıf vardır. Kütle formülü geçerlidir, çünkü $6 \cdot \frac13 + 6 \cdot \frac19 + 9 \cdot \frac1{27} = 3$'tür. Dallanmamış genişlemeyle birlikte $\bar{\mathbb{Q}}_p$'de, $p = 2, 3, 5$ için, $3$ dereceli $4$, $22$ ve $4$ alt cisim vardır.

*$\mathbb{Q}_2$'nin dördüncü dereceden genişlemeleri.* $48$ sınıf vardır. Bu tablo onları otomorfizmaların sayısına göre sıralar.

| $d(L)$ üssü | $1$ otomorfizmalı sınıflar | $2$ otomorfizmalı sınıflar | $4$ otomorfizmalı sınıflar | alt cisimler | kütledeki pay |
| --- | --- | --- | --- | --- | --- |
| $4$ | $1$ | $0$ | $0$ | $4$ | $2$ |
| $6$ | $1$ | $2$ | $0$ | $8$ | $1$ |
| $8$ | $2$ | $2$ | $4$ | $16$ | $\frac12$ |
| $9$ | $0$ | $8$ | $0$ | $16$ | $\frac14$ |
| $10$ | $0$ | $8$ | $0$ | $16$ | $\frac18$ |
| $11$ | $0$ | $12$ | $8$ | $32$ | $\frac18$ |

Alt cisimlerin sayısı her satırda @ex:lunr-quartic-two ile uyuşur, toplam $92$'dir ve son sütunun toplamı $4$'tür.
:::

::: solution exr:lunr-lean-cube-roots
```lean
open Polynomial

theorem no_root_int (z : ℤ_[2]) : z ^ 2 + z + 1 ≠ 0 := by
  intro h
  have hz : (PadicInt.toZMod z) ^ 2 + PadicInt.toZMod z + 1 = 0 := by
    simpa using congrArg (PadicInt.toZMod (p := 2)) h
  generalize PadicInt.toZMod z = w at hz
  revert w
  decide

theorem no_root (x : ℚ_[2]) : x ^ 2 + x + 1 ≠ 0 := by
  intro h
  have hx : ‖x‖ ≤ 1 := by
    by_contra hlt
    have hlt : 1 < ‖x‖ := lt_of_not_ge hlt
    have h1 : ‖x + 1‖ ≤ ‖x‖ :=
      (Padic.nonarchimedean x 1).trans (by simp [hlt.le])
    have h2 : ‖x‖ ^ 2 = ‖x + 1‖ := by
      rw [← norm_pow, show x ^ 2 = -(x + 1) by linear_combination h, norm_neg]
    nlinarith
  exact no_root_int ⟨x, hx⟩ (Subtype.ext h)

theorem irreducible_cube_roots : Irreducible (X ^ 2 + X + 1 : ℚ_[2][X]) := by
  have hd : (X ^ 2 + X + 1 : ℚ_[2][X]).natDegree = 2 := by compute_degree!
  refine Polynomial.irreducible_of_degree_le_three_of_not_isRoot (by simp [hd]) ?_
  intro x hx
  exact no_root x (by simpa using hx)
```
Bir cisim üzerinde $2$ dereceli bir polinom, kökü yoksa indirgenemezdir. $\mathbb{Q}_2$'deki bir $x$ kökü $\mathbb{Z}_2$'de olurdu, çünkü $\lvert x \rvert > 1$, $\lvert x^2 + x + 1 \rvert = \lvert x \rvert^2$ verir. $x$'in indirgemesi $x^2 + x + 1$'in $\mathbb{F}_2$'de bir kökü olurdu ve böyle bir kök yoktur.
:::
