---
title: "Kaç genişleme vardır?"
source: content/T5-local-fields/06-unramified-ramified/07-lunr-finite.md
source_hash: "f179e857"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Q}$'nun sonsuz sayıda kuadratik genişlemesi vardır, $\mathbb{Q}_2$'nin ise yedi. Bu kısımda, karakteristiğe bölünmeyen her derece için böyle bir sayının sonlu olduğunu gösteriyor ve genişlemeleri tartıyoruz.

::: theorem thm:lunr-finitely-many (Verilmiş bir dereceden sonlu sayıda genişleme) {lean="none: the proof needs Krasner's lemma for families of Eisenstein polynomials and the compactness of their coefficients, which this library has not stated yet"}
$K$ bir yerel cisim olsun ve $n \geq 1$, $K$'nin karakteristiğine bölünmesin. O zaman $\bar K$, $K$'nin $n$ dereceli yalnızca sonlu sayıda genişlemesini içerir.
:::

::: proof
*Tam dallanan genişlemelere indirgeme.* $n$ dereceli bir $L$ genişlemesinin en büyük bir $L_0 = K_f$ dallanmamış parçası vardır; burada $f$, $n$'yi böler. Böyle sonlu sayıda cisim vardır. $L/K_f$ genişlemesi $\frac nf$ dereceli tam dallanan bir genişlemedir ve $K_f$, karakteristiği aynı olan bir yerel cisimdir. Demek ki şunu göstermek yeter: $K$'nin $n$ dereceli yalnızca sonlu sayıda tam dallanan genişlemesi vardır. $n \geq 2$ olduğunu varsayabiliriz.

*Polinomların uzayı.* $n$ dereceli bir Eisenstein polinomu, şu uzayın bir $(a_0, \dots, a_{n - 1})$ noktasıdır:
$$ \mathcal{E}_n = (\mathfrak{m} \setminus \mathfrak{m}^2) \times \mathfrak{m}^{n - 1} . $$ {#eq:lunr-space}
$\mathcal{O}_K$ halkası kompakttır (@thm:lcmp-locally-compact) ve $\mathfrak{m}$ ile $\mathfrak{m} \setminus \mathfrak{m}^2$ kapalı alt kümelerdir. Demek ki $\mathcal{E}_n$ kompakttır (@thm:tcpt-finite-product).

*Yakın polinomlar.* Her $g \in \mathcal{E}_n$ indirgenemezdir. Türevin baş katsayısı $n \neq 0$'dır, dolayısıyla $g(x)$ aynı zamanda ayrılabilirdir. $g(x)$'in bir $a$ kökünü sabit tutalım. @prop:lext-near-polynomials gereğince $g$'nin $\mathcal{E}_n$'de öyle bir $W_g$ açık komşuluğu vardır ki her $h \in W_g$'nin, $K(b) = K(a)$ olan bir $b$ kökü vardır. $h(x)$'in öteki kökleri bu cismin eşleniklerini üretir. Demek ki $W_g$'deki bütün polinomların kökleri birlikte en çok $n$ farklı cisim üretir.

*Kompaktlık.* $W_g$ kümelerinden sonlu sayıda tanesi $\mathcal{E}_n$'yi örter. @thm:lunr-eisenstein gereğince $n$ dereceli her tam dallanan genişlemeyi $\mathcal{E}_n$'deki bir polinomun bir kökü üretir. Demek ki bunlardan sonlu sayıda vardır.
:::

$n$ üzerindeki koşul gereklidir. $p$ karakteristiğinde, Bölüm 10'daki @thm:lpos-artin-schreier gereğince, $p$ dereceli sonsuz sayıda genişleme vardır. İspat bir noktada bozulur: $x^p - t$'nin yakınında yukarıdaki gibi bir komşuluk yoktur, çünkü bu polinom ayrılabilir değildir.

$n = 2$ için sayıyı biliyoruz.

::: proposition prop:lunr-quadratic (Kuadratik genişlemeler) {lean="none: the proof needs the square classes of a local field, which this library has not stated yet"}
$K$, kalan sınıfı cisminde $q$ eleman olan bir yerel cisim olsun ve karakteristiğin $2$ olmadığını varsayın.

1. $q$ tek sayı ise $K$'nin üç kuadratik genişlemesi vardır. $\varepsilon$, sınıfı bir kare olmayan bir birim olmak üzere, $K(\sqrt\varepsilon)$ dallanmamıştır. $K(\sqrt\pi)$ ve $K(\sqrt{\varepsilon\pi})$ dallanmıştır.
2. $K$, $\mathbb{Q}_2$'nin $d$ dereceli bir genişlemesi ise $K$'nin $2^{d + 2} - 1$ kuadratik genişlemesi vardır. Bunlardan yalnız biri dallanmamıştır.
:::

::: proof
Her kuadratik genişleme $K(\sqrt c)$'dir ve $K(\sqrt c) = K(\sqrt{c'})$ ancak ve ancak $\frac c{c'}$, $K$'de bir kare ise geçerlidir. Demek ki genişlemeler, $1$'in sınıfı dışında, $K^\times/K^{\times 2}$'deki sınıflardır ve @cor:lcdv-square-classes onları sayar. @cor:lunr-each-degree gereğince bunlardan tam olarak biri dallanmamıştır. Tek sayı olan $q$ için $x^2 - \varepsilon$ polinomu $\mathfrak{m}$ modülünde indirgenemezdir, dolayısıyla bu $K(\sqrt\varepsilon)$'dur.
:::

## d(L) sayısı

Daha ince bir sayım her cisme bir ağırlık verir. Bu sayım, bir genişlemenin ne kadar dallandığını ölçen bir sayı kullanır. $L/K$, $n$ dereceli tam dallanan ayrılabilir bir genişleme ve $\Pi$, Eisenstein polinomu $g(x)$ olan bir yerel üreteç olsun. Şunu koyuyoruz:
$$ d(L) = v_K(\operatorname{disc} g) = v_L(g'(\Pi)) . $$ {#eq:lunr-d}
İki değer eşittir, çünkü $\operatorname{disc} g = \pm N_{L/K}(g'(\Pi))$ ve $f(L/K) = 1$'dir (@thm:lext-ef).

::: lemma lem:lunr-discriminant ($d(L)$ sayısı yalnızca $L$'ye bağlıdır) {lean="none: the proof is long and is left to a later pass"}
$d(L)$ sayısı, $L$'nin bütün $\Pi$ yerel üreteçleri için aynıdır. $g(x)$'in katsayıları, $a_n = 1$ olmak üzere, $a_i$ ise şu geçerlidir:
$$ d(L) = \min_{1 \leq i \leq n} \bigl( n\,v_K(ia_i) + i - 1 \bigr) . $$ {#eq:lunr-d-formula}
Demek ki $d(L) \geq n - 1$'dir ve eşitlik ancak ve ancak $L/K$ uysal ise geçerlidir.
:::

::: proof
$\Pi'$, polinomu $h(x)$ olan başka bir yerel üreteç olsun. $\Pi$'nin kuvvetleri ve $\Pi'$'nün kuvvetleri, $\mathcal{O}_L$'nin $\mathcal{O}_K$ üzerindeki iki tabanıdır. Taban değişiminin $C$ matrisinin ve tersinin elemanları $\mathcal{O}_K$'dedir, dolayısıyla $\det C$ bir birimdir. Bir polinomun diskriminantı, @def:nrmd-discriminant tanımındaki gibi, kuvvetlerinden oluşan tabanın $\operatorname{Tr}(\Pi^{i + j})$ izlerinin matrisinin determinantıdır. Demek ki $\operatorname{disc} h = (\det C)^2\operatorname{disc} g$'dir ve değerlemeler eşittir.

$g'(\Pi) = \sum_{i = 1}^{n} ia_i\Pi^{i - 1}$'de $i$ teriminin değerlemesi $v_L = n\,v_K(ia_i) + i - 1$'dir. Bu sayılar $n$ modülünde birbirinden farklıdır, dolayısıyla en küçüğü toplamın değerlemesidir. $i = n$ terimi $n\,v_K(n) + n - 1$ verir. $i < n$ olan terimler en az $n$ verir. Demek ki $d(L) \geq n - 1$'dir ve eşitlik ancak ve ancak $n$, $K$'nin bir birimi ise geçerlidir.
:::

Formül $d(L)$'yi katsayılardan okur. Bölüm 8'de aynı sayı, $L/K$'nin diskriminantının üssüdür.

## Kütle formülü

$K$'nin karakteristiği $n$'yi bölmüyorsa $\mathcal{E}_n$ uzayı, izomorf cisimlerin her sınıfı için bir tane olmak üzere, sonlu sayıda açık parçaya bölünür. Her parça ne kadar büyüktür? $\mathfrak{m}$'nin yüksek bir kuvveti modülündeki kalan sınıflarının payıyla ölçüyoruz.

::: example ex:lunr-discs ($\mathbb{Q}_2$ üzerindeki altı dallanmış kuadratik cisim)
$a, b \in 2\mathbb{Z}_2$ ve $\frac b2$ bir birim olmak üzere $g(x) = x^2 + ax + b$ olsun. Cisim, $c = (\frac a2)^2 - b$ ile $\mathbb{Q}_2(\sqrt c)$'dir.

*$v(a) = 1$.* Burada $(\frac a2)^2 \equiv 1 \pmod 8$'dir, dolayısıyla $c \equiv 1 - b$'dir. $b \equiv 2 \pmod 8$ için bu $7$, $b \equiv 6$ için $3$'tür. Demek ki $d(L) = 2$ olan iki cismin her biri, $v(a) = 1$ olan polinomların yarısını alır. Bu, bütün polinomların $\frac14$ payıdır.

*$v(a) \geq 2$.* $a = 4a_1$ ve $b = 2b_1$ yazın. O zaman $c = 2(2a_1^2 - b_1)$'dir. $a_1$ çift sayı ise $2a_1^2 - b_1$'in $8$ modülündeki sınıfı $-b_1$'inkidir. $a_1$ tek sayı ise $2 - b_1$'inkidir. İki durumda da $b_1$ biriminin $8$ modülündeki dört sınıfı dört birimi verir, dolayısıyla $d(L) = 3$ olan her cisim $\frac18$ payını alır.

Toplam, olması gerektiği gibi, $2 \cdot \frac14 + 4 \cdot \frac18 = 1$'dir. @fig:lunr-finite parçaları gösterir.
:::

::: figure fig:lunr-finite {fig=t5-lunr-finite width=0.95}
$\mathbb{Z}_2$ üzerindeki $x^2 + ax + b$ Eisenstein polinomları. Bir sütun $a$'nın $8$ modülündeki bir sınıfı, bir satır $b$'nin $16$ modülündeki bir sınıfıdır. Bir hücredeki sayı, cismin $\mathbb{Q}_2(\sqrt c)$ olduğu $c$'dir. $v(a) = 1$ olan sütunları iki cisim, ötekileri dört cisim doldurur.
:::

Örnekte pay $\frac12 \cdot 2^{-(d(L) - 1)}$'dir. Genel olarak $L$'nin sınıfının payı şudur:
$$ \frac{1}{\lvert \operatorname{Aut}(L/K) \rvert} \cdot q^{-(d(L) - n + 1)} . $$ {#eq:lunr-share}
Bunu ispatlamıyoruz. Düşünce şöyledir. $L$'nin her yerel üretecini minimal polinomuna gönderin. Bu, yerel üreteçler kümesinden, yani daha küçük bir diski çıkarılmış bir diskten, $\mathcal{E}_n$'ye bir dönüşümdür. Görüntünün her noktası $\lvert \operatorname{Aut}(L/K) \rvert$ yerel üreteçten gelir. Dönüşümün hacimleri nasıl değiştirdiğini bir Jacobi determinantı söyler ve bu, normalleştirmeden sonra $q^{-(d(L) - n + 1)}$'dir. Uysal genişlemeler için hiç hacim kaybolmaz.

$L$'nin sınıfı $\bar K$'nin $n/\lvert \operatorname{Aut}(L/K) \rvert$ alt cisminden oluşur. Bütün payların toplamı $1$'dir. Demek ki $q^{-(d(L) - n + 1)}$'in, $\bar K$'nin bütün bu $L$ alt cisimleri üzerinden toplamı $n$'dir.

::: theorem thm:lunr-mass (Serre kütle formülü, ispatsız ifade edilmiştir) {lean="none: the book states this result without a proof"}
$K$, kalan sınıfı cisminde $q$ eleman olan bir yerel cisim ve $n \geq 1$ olsun. O zaman
$$ \sum_{L} q^{-(d(L) - n + 1)} = n , $$ {#eq:lunr-mass}
olur; burada $L$, $K$'nin $\bar K$'deki $n$ dereceli tam dallanan ayrılabilir genişlemelerini dolaşır.
:::

Buna **Serre kütle formülü** (Serre's mass formula) denir ([@serre1978]). $K$'nin karakteristiği $n$'yi bölüyorsa toplamın sonsuz sayıda terimi vardır ve $n$'ye yakınsar. Sağ taraf $K$'ye bağlı değildir: çok sayıda genişlemesi olan bir cismin, $d(L)$'si büyük olan genişlemeleri vardır.

::: example ex:lunr-mass-check (İki kontrol)
$K = \mathbb{Q}_2$ ve $n = 2$ için terimler $2^{-(d(L) - 1)}$'dir. Açılış, $d(L) = 2$ olan iki cisim ve $d(L) = 3$ olan dört cisim verir. Demek ki toplam $2 \cdot \frac12 + 4 \cdot \frac14 = 2$'dir.

$q$ ile aralarında asal olan $n$ için bütün terimler $1$'dir. Demek ki formül, $\bar K$'de $n$ dereceli $n$ tane tam dallanan genişleme olduğunu söyler. Bu, @cor:lunr-tame-count sonucudur.
:::

$p$, $n$'yi bölmüyorsa yalnızca tam dallananları değil, $n$ dereceli bütün genişlemeleri sayabiliriz. Kalan sınıfı derecesi $f$ olan her $L$ genişlemesi $K_f$ cismi üzerinde tam dallanır ve orada @cor:lunr-tame-count yeniden uygulanır.

::: example ex:lunr-small-degrees ($\mathbb{Q}_p$'nin kuadratik, kübik ve dördüncü dereceden genişlemeleri)
$n = 2$ ve $p \neq 2$ olsun. $f = 2$ olan yalnız bir genişleme ve $e = 2$ olan iki genişleme vardır. Demek ki, @prop:lunr-quadratic önermesindeki gibi, üç tane vardır. $n = 3$ ve $p \neq 3$ olsun. $f = 3$ olan yalnız bir genişleme ve $e = 3$ olan üç genişleme vardır. Demek ki dört tane vardır.

$n = 4$ ve $p \neq 2$ olsun. $f = 4$ olan yalnız bir genişleme ve $e = 4$ olan dört genişleme vardır. $e = f = 2$ olan bir genişleme, $2$ dereceli $K_2$ dallanmamış cismini içerir ve $K_2$'nin iki dallanmış kuadratik genişlemesinden biridir. Demek ki dördüncü dereceden $1 + 2 + 4 = 7$ genişleme vardır. @exr:lunr-count-tame her $n$ için sayıyı verir.

Dört kübik cisim sınıflara nasıl ayrılır? Yalnız biri dallanmamıştır. $p \equiv 1 \pmod 3$ ise $\mathbb{Q}_p$, küpleri $1$ olan birim kökleri içerir, üç dallanmış cismin her biri Galois'dır ve dört sınıf vardır. $p \equiv 2 \pmod 3$ ise üç dallanmış cisim $\mathbb{Q}_p(\zeta_3^i\sqrt[3]p)$ eşlenikleridir ve iki sınıf vardır.

$p$, $n$'yi bölüyorsa daha çok cisim vardır. $\mathbb{Q}_2$'nin $3$ değil $7$ kuadratik genişlemesi vardır. @sec:lunr-computing kısmında göreceğimiz gibi $\mathbb{Q}_3$'ün $4$ değil $22$ kübik genişlemesi vardır. Bu durumlarda kütle formülünün terimleri $1$'den küçüktür, dolayısıyla aynı toplam için onlardan daha çok gerekir.
:::

@fig:lunr-mass, $2$ ve $3$ dereceleri için terimleri gösterir. $\mathbb{Q}_3$'ün bu şekildeki kübik genişlemeleri @sec:lunr-computing kısmında listelenmiştir.

::: figure fig:lunr-mass {fig=t5-lunr-mass width=0.95}
Kütle formülünün terimleri. Her kutu $\bar K$'nin bir $L$ alt cismidir ve yüksekliği $q^{-(d(L) - n + 1)}$'dir. $2$ derecesinin sütunlarının toplam yüksekliği $2$, $3$ derecesinin sütunlarının toplam yüksekliği $3$'tür. Uysal durumlarda yüksekliği $1$ olan $n$ kutu vardır.
:::

::: check chk:lunr-finite
1. @eq:lunr-d-formula ile, $0$ karakteristiğinde $d(L) \leq n - 1 + n\,v_K(n)$ olduğunu gösterin. Hangi polinomlar bu değere ulaşır?
2. $\mathbb{Q}_2(i)$'nin kaç kuadratik genişlemesi vardır?
3. $\mathbb{Q}_3$ üzerinde $x^3 + 3x^2 + 3$'ün bir kökü için ve $x^3 - 3$'ün bir kökü için $d(L)$'yi hesaplayın.
:::
