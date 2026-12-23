---
title: "Birimlerin yapısı"
source: content/T5-local-fields/04-complete-dvrs/07-lcdv-units.md
source_hash: "0c331fc7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K$, kalan sınıfı cisminin $q = p^f$ elemanı olan bir yerel cisim olsun. @prop:lcmp-units ve @prop:lcdv-filtration önermesinin 5. maddesi gereğince şu geçerlidir:
$$ K^\times = \pi^{\mathbb{Z}} \times \mu_{q - 1} \times U_K^{(1)} , $$ {#eq:lcdv-three-parts}
burada $\pi^{\mathbb{Z}}$, $\pi$'nin kuvvetlerinin grubu ve $\mu_{q - 1}$, mertebesi $p$ ile aralarında asal olan birim köklerin grubudur. Bu grup devirlidir ve mertebesi $q - 1$'dir. Geriye $U_K^{(1)}$ grubu kalır. Onu bir modül olarak yazıyoruz.

## Üssü p-adik olan kuvvetler

::: lemma lem:lcdv-zp-powers (Bir $\mathbb{Z}_p$-modül olarak esas birimler) {lean="none: Mathlib has no powers of units near 1 with p-adic exponents"}
$k$'nin karakteristiği $p > 0$ olsun, $u \in U_K^{(1)}$ ve $a \in \mathbb{Z}_p$ olsun. $a_j$ tam sayıları $\mathbb{Z}_p$'de $a$'ya yakınsıyorsa $u^{a_j}$, yalnızca $u$ ve $a$'ya bağlı olan bir $u^a \in U_K^{(1)}$ elemanına yakınsar. Bu işlemle $U_K^{(1)}$, çarpımsal yazılan bir $\mathbb{Z}_p$-modüldür ve her $U_K^{(n)}$ bir alt modüldür. $K$'nin karakteristiği $0$ ise $\log(u^a) = a\log u$'dur.
:::

::: proof
@lem:lcdv-congruence gereğince $u \equiv 1 \pmod \pi$, $u^{p^s} \equiv 1 \pmod{\pi^{s + 1}}$ verir. $a_i \equiv a_j \pmod{p^s}$ ise $u^{a_i} \equiv u^{a_j} \pmod{\pi^{s + 1}}$ olur. Demek ki dizi yakınsar ve limiti aynı $a$ olan iki dizi aynı $u^a$'yı verir. $U_K^{(1)}$ grubu kapalıdır, dolayısıyla limiti içerir. Şu kurallar
$$ u^{a + b} = u^au^b , \qquad (uw)^a = u^aw^a , \qquad (u^a)^b = u^{ab} $$ {#eq:lcdv-power-rules}
tam sayılar için geçerlidir. İlk ikisi hemen limite geçer. Üçüncüsü için $a_j \to a$ ve $b_j \to b$ tam sayılar olsun. Yukarıdaki denklikler gereğince $u^{a_jb_j}$, $(u^a)^{b_j}$'ye yakındır, çünkü $u^{a_j}$, $u^a$'ya yakındır ve üssü tam sayı olan kuvvetler bir denkliği korur. Her $U_K^{(n)}$ kapalıdır. Son iddia, $\log$ sürekli bir homomorfizma olduğundan çıkar.
:::

$p$ tek sayı ve $\mathbb{Q}_p$'de $u = 1 + p$ için $a \mapsto (1 + p)^a$ dönüşümü bir $\mathbb{Z}_p \to U_K^{(1)}$ izomorfizmasıdır. Gerçekten, $\log$, $U_K^{(1)}$'i $p\mathbb{Z}_p$'ye izomorf olarak gönderir ve $\log(1 + p)$'nin değerlemesi $1$'dir, dolayısıyla onun $\mathbb{Z}_p$ ile katları $p\mathbb{Z}_p$'yi doldurur.

## Karakteristik 0

::: theorem thm:lcdv-units-zero (Karakteristik 0'da birimler) {lean="none: the proof needs the p-adic logarithm, which Mathlib does not have"}
$K$, karakteristiği $0$ olan ve $\mathbb{Q}_p$ üzerindeki derecesi $d$ olan bir yerel cisim olsun. $K$'deki, mertebesi $p$'nin bir kuvveti olan birim kökler sonlu, devirli bir $\mu_{p^r}$ grubu oluşturur ve şu geçerlidir:
$$ U_K^{(1)} \cong \mu_{p^r} \times \mathbb{Z}_p^d , \qquad K^\times \cong \mathbb{Z} \times \mathbb{Z}/(q - 1) \times \mathbb{Z}/p^r \times \mathbb{Z}_p^d . $$ {#eq:lcdv-units-zero}
Birincisi bir $\mathbb{Z}_p$-modül izomorfizmasıdır ve ikisi de topolojik grupların izomorfizmasıdır.
:::

::: proof
$n > \frac{e_K}{p - 1}$ olsun. @thm:lcdv-log-exp gereğince logaritma bir $U_K^{(n)} \to \mathfrak{m}_K^n$ izomorfizmasıdır ve lemma gereğince $\mathbb{Z}_p$'nin etkisini korur. $\pi^n$ ile çarpma $\mathbb{Z}_p$-modüllerin bir $\mathcal{O}_K \to \mathfrak{m}_K^n$ izomorfizmasıdır ve @prop:lcdv-over-qp gereğince $\mathcal{O}_K \cong \mathbb{Z}_p^d$'dir. Demek ki $U_K^{(n)} \cong \mathbb{Z}_p^d$ olur.

$U_K^{(1)}/U_K^{(n)}$ grubu sonludur. Demek ki $U_K^{(1)}$ sonlu üreteçli bir $\mathbb{Z}_p$-modüldür ve @cor:snf-torsion-split gereğince sonlu üreteçli bir $T$ burulma modülüyle $U_K^{(1)} \cong T \times \mathbb{Z}_p^s$'dir. Böyle bir modül, bir $(\mathbb{Z}/p^N)^l$'nin bir bölüm modülü olduğundan sonludur. Rankları karşılaştırıyoruz. $U_K^{(n)} \to U_K^{(1)}/T$ dönüşümü birebirdir, çünkü $U_K^{(n)}$'nin burulması yoktur. Demek ki $d \leq s$'dir. $p^N = [U_K^{(1)} : U_K^{(n)}]$ için $u \mapsto u^{p^N}$ dönüşümü $\mathbb{Z}_p^s$ çarpanını $U_K^{(n)}$'nin içine gömer. Demek ki $s \leq d$'dir.

$T$'nin elemanları, bir $N$ için $u^{p^N} = 1$ olan $u \in U_K^{(1)}$'lerdir. @thm:lcdv-log-exp teoreminin 3. maddesi gereğince bunlar $K$'deki, mertebesi $p$'nin bir kuvveti olan birim köklerdir. $K^\times$'in sonlu bir alt grubu devirlidir (@prop:fab-field-cyclic). $\mathbb{Z}_p$-doğrusal bir $\mathbb{Z}_p^d \times T \to U_K^{(1)}$ dönüşümü süreklidir ve kompakt bir uzaydan bir Hausdorff uzayına birebir örten sürekli bir dönüşümün tersi süreklidir. @eq:lcdv-three-parts ile $K^\times$ üzerine iddia çıkar.
:::

::: corollary cor:lcdv-units-qp ($\mathbb{Q}_p$'nin birimleri) {lean="none: the proof needs the p-adic logarithm, which Mathlib does not have"}
Tek sayı olan $p$ için $\mathbb{Q}_p^\times \cong \mathbb{Z} \times \mathbb{Z}/(p - 1) \times \mathbb{Z}_p$'dir ve her birim, tam olarak bir $\zeta \in \mu_{p - 1}$ ve tam olarak bir $a \in \mathbb{Z}_p$ ile $\zeta(1 + p)^a$'dır. $p = 2$ için $\mathbb{Q}_2^\times \cong \mathbb{Z} \times \mathbb{Z}/2 \times \mathbb{Z}_2$'dir ve her birim, tam olarak bir işaret ve tam olarak bir $a \in \mathbb{Z}_2$ ile $\pm 5^a$'dır.
:::

::: proof
Tek sayı olan $p$ için $1 + p$'nin $U_K^{(1)}$'i ürettiğini yukarıda gördük. $p = 2$ için logaritma $1 + 4\mathbb{Z}_2$'yi $4\mathbb{Z}_2$'nin üzerine götürür ve $\log 5$'in değerlemesi $2$'dir. Demek ki $1 + 4\mathbb{Z}_2$, $5^a$'ların grubudur. $\mathbb{Z}_2$'nin her birimi $4$ modülünde $1$ ya da $-1$'dir, dolayısıyla tek bir biçimde $\pm 1$ ile $1 + 4\mathbb{Z}_2$'nin bir elemanının çarpımıdır.
:::

@fig:lcdv-units, $p = 5$ için üç parçayı çizer: bir tam sayı, bir birim kök ve bir $5$-adik tam sayı.

::: figure fig:lcdv-units {fig=t5-lcdv-units width=0.95}
$\mathbb{Q}_5^\times$'in üç parçası. Bir $5^m\zeta(1 + 5)^a$ elemanının bir $m \in \mathbb{Z}$ değerlemesi, bir $\zeta \in \{[1], [2], [3], [4]\}$ birim kökü ve kalan sınıflarının bir ağacı olarak çizilmiş bir $a \in \mathbb{Z}_5$ üssü vardır. İşaretli yol, $a \equiv 20 \pmod{25}$ ile $7 = [2] \cdot 6^a$'ya aittir.
:::

::: example ex:lcdv-unit-seven (7'nin $\mathbb{Q}_5^\times$'teki koordinatları)
@fig:lcdv-units içindeki gibi $7 = [2] \cdot 6^a$ yazın. $25$ modülünde $[2] \equiv 7$'dir, dolayısıyla $6^a \equiv 1 \pmod{25}$ olur ve $5$, $a$'yı böler. $125$ modülünde $[2] \equiv 57$ ve $7 \cdot 57^{-1} \equiv 101$'dir. $6^5 \equiv 26$ ve $6^{20} \equiv 26^4 \equiv 101 \pmod{125}$ olduğundan $a \equiv 20 \pmod{25}$ elde ederiz. Logaritma aynısını arama yapmadan verir: $a = \log(7/[2])/\log 6$'dır ve bu, $\frac{\log(7^4)}{4\log 6}$'dır.
:::

## Karakteristik p

::: theorem thm:lcdv-units-p (Karakteristik $p$'de birimler) {lean="none: the proof is long and is left to a later pass"}
$q = p^f$ ile $K = \mathbb{F}_q((t))$ olsun ve $w_1, \dots, w_f$, $\mathbb{F}_q$'nun $\mathbb{F}_p$ üzerinde bir tabanı olsun. $I$, $n \geq 1$ sayısının $p$ ile aralarında asal olduğu ve $1 \leq i \leq f$ olan $(n, i)$ çiftlerinin kümesi olsun. Şu dönüşüm
$$ \prod_{(n, i) \in I} \mathbb{Z}_p \to U_K^{(1)} , \qquad (a_{n, i}) \mapsto \prod_{(n, i) \in I} (1 + w_it^n)^{a_{n, i}} , $$ {#eq:lcdv-units-p}
topolojik grupların ve $\mathbb{Z}_p$-modüllerin bir izomorfizmasıdır. Demek ki $U_K^{(1)}$, $\mathbb{Z}_p$'nin sayılabilir çoklukta kopyasının bir çarpımıdır.
:::

::: proof
**Dönüşüm.** $(n, i)$'nin çarpanı $U_K^{(n)}$'dedir ve yalnızca sonlu sayıda çiftin $n$'si bir sınırın altındadır. Demek ki çarpım herhangi bir sırada yakınsar. @eq:lcdv-power-rules gereğince bir homomorfizmadır. Süreklidir: $t^N$ modülünde yalnızca $n < N$ olan sonlu sayıda $a_{n, i}$ ve bunların her birinin yalnızca sonlu sayıda basamağı önemlidir.

**Düzeyler.** $c_{n, i, s} \in \{0, \dots, p - 1\}$ basamaklarıyla $a_{n, i} = \sum_{s \geq 0} c_{n, i, s}p^s$ yazın. $p$ karakteristiğinde şu geçerlidir:
$$ (1 + w_it^n)^{p^s} = 1 + w_i^{p^s}t^{np^s} . $$
Her $m \geq 1$ tam sayısı, tam olarak bir $s \geq 0$ ve $p$ ile aralarında asal olan tam olarak bir $n$ için $np^s$'dir. Demek ki $(a_{n, i})$'nin görüntüsü, bütün $m = np^s \geq 1$'ler üzerinden, şu elemanların çarpımıdır:
$$ g_m = \prod_{i = 1}^f \bigl( 1 + w_i^{p^s}t^m \bigr)^{c_{n, i, s}} \in U_K^{(m)} . $$ {#eq:lcdv-level-factor}
$g_m$'nin $U_K^{(m)}/U_K^{(m + 1)} \cong \mathbb{F}_q$'daki sınıfı $\sum_i c_{n, i, s}w_i^{p^s}$'dir. $w \mapsto w^{p^s}$ dönüşümü, $\mathbb{F}_q$'nun $\mathbb{F}_p$ üzerinde bir otomorfizmasıdır, dolayısıyla $w_i^{p^s}$'ler de bir tabandır. Demek ki her $m$ için, $f$ basamağın $p^f$ seçimi her sınıfı tam olarak bir kez verir.

**Birebir örten.** $u \in U_K^{(1)}$ olsun. $m = 1$ için $ug_1^{-1} \in U_K^{(2)}$ olan tam olarak bir basamak seçimi vardır, sonra $m = 2$ için $u(g_1g_2)^{-1} \in U_K^{(3)}$ olan tam olarak bir seçim vardır ve böyle devam eder. Bütün $g_m$'lerin çarpımı $u$'dur. İki ailenin görüntüsü aynıysa aynı akıl yürütme düzey düzey basamaklarının eşit olduğunu gösterir. Kompakt bir uzaydan bir Hausdorff uzayına birebir örten sürekli bir dönüşüm bir homeomorfizmadır.
:::

::: example ex:lcdv-units-f2 (Karakteristik 2'de ilk çarpanlar)
Burada $f = 1$'dir ve üreteçler $1 + t, 1 + t^3, 1 + t^5, \ldots$'dir. $u = 1 + t + t^2$ alın. $u/(1 + t) = 1 + t^2/(1 + t) = 1 + t^2 + t^3 + \cdots$ olur. $m = 2 = 1 \cdot 2$ için çarpan $(1 + t)^2 = 1 + t^2$'dir. Sonraki adımda $1 + t^3$ çarpanını buluruz. Aslında $u(1 + t) = 1 + t^3$'tür, dolayısıyla $u = (1 + t)^{-1}(1 + t^3)$ olur ve $\mathbb{Z}_2$'de $-1 = 1 + 2 + 4 + \cdots$'dir.
:::

İki teorem farklı grupları betimler. $0$ karakteristiğinde $\mathbb{Z}_p$-modül $U_K^{(1)}$ sonlu üreteçlidir ve burulması olabilir. $p$ karakteristiğinde sonsuz sayıda üreteç gerektirir ve burulması yoktur. @eq:lcdv-log logaritması $p$ karakteristiğinde yoktur, çünkü $p \mid n$ olan terimlerin paydası $0$'dır.

::: check chk:lcdv-units
1. Hangi $a \in \mathbb{Z}_2$ için $5^a \equiv 1 \pmod{64}$'tür?
2. $K = \mathbb{Q}_3(\sqrt{-3})$ için $K^\times$, izomorfizma farkıyla nedir? @ex:lcdv-roots-of-order-p örneğini ve bu cismin mertebesi $9$ olan elemanı olmadığını kullanın.
3. $1 + t^2 + t^3 \in \mathbb{F}_2((t))$'yi $t^4$ modülünde üreteçlerin bir çarpımı olarak yazın.
:::
