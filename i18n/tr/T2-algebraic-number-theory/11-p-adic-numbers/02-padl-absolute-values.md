---
title: "Bir cisim üzerindeki mutlak değerler"
source: content/T2-algebraic-number-theory/11-p-adic-numbers/02-padl-absolute-values.md
source_hash: "2d520d59"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanım

Alışılmış mutlak değer ve $p$-adik mutlak değer aynı üç kuralı sağlar. Bunları tanım olarak alıyor ve onları başka neyin sağladığını soruyoruz.

::: definition def:padl-absolute-value (Mutlak değer)
$F$ bir cisim olsun. $F$ üzerindeki bir mutlak değer, yani bir **cisim üzerinde mutlak değer** (absolute value on a field), her $x \in F$'ye bir $\lvert x \rvert \geq 0$ gerçek sayısı veren ve bütün $x, y \in F$ için şunları sağlayan bir fonksiyondur:

1. ancak ve ancak $x = 0$ ise $\lvert x \rvert = 0$'dır;
2. $\lvert xy \rvert = \lvert x \rvert \lvert y \rvert$;
3. $\lvert x + y \rvert \leq \lvert x \rvert + \lvert y \rvert$.

Bütün $x \neq 0$ için $\lvert x \rvert = 1$ ise ona *aşikâr* denir. Daha güçlü olan $\lvert x + y \rvert \leq \max(\lvert x \rvert, \lvert y \rvert)$ kuralını sağlıyorsa ona **Arşimetçi olmayan mutlak değer** (nonarchimedean absolute value) denir. Aksi hâlde ona *Arşimetçi* denir.
:::

::: lean def:padl-absolute-value
:::

2\. kural $\lvert 1 \rvert = 1$ ve $\lvert {-1} \rvert = 1$ verir, dolayısıyla $\lvert x - y \rvert$, $F$ üzerinde bir uzaklıktır. Arşimetçi olmayan bir mutlak değer için bu uzaklık bir [[ultrametric|ultrametriktir]]. Onun bir olgusunu sürekli kullanıyoruz (N3, @prop:ms-p-adic-rules):
$$ \lvert x + y \rvert = \max(\lvert x \rvert, \lvert y \rvert) \quad \text{eğer } \lvert x \rvert \neq \lvert y \rvert . $$ {#eq:padl-isosceles}
Gerçekten, $\lvert x \rvert > \lvert y \rvert$ olsun. O zaman $\lvert x \rvert = \lvert (x + y) - y \rvert \leq \max(\lvert x + y \rvert, \lvert y \rvert)$ olur ve maksimum $\lvert y \rvert$ olamaz. Demek ki her üçgende, @fig:padl-triangles içindeki gibi, en uzun iki kenar eşittir. Tam olarak bir en büyük terimi olan bir toplamda büyüklüğü bu terim belirler.

::: figure fig:padl-triangles {fig=t2-padl-triangles width=0.95}
Köşeleri $\mathbb{Q}$'da olan üç üçgen ve $5$-adik uzaklıkta kenar uzunlukları. Her birinde en uzun iki kenar eşittir.
:::

::: proposition prop:padl-nonarchimedean (Tam sayılar üzerinde bir test) {lean="none: Mathlib has no lemma that an absolute value bounded by 1 on the integers satisfies the ultrametric inequality, and the proof is a binomial estimate"}
$F$ üzerindeki bir mutlak değer ancak ve ancak bütün $n$ tam sayıları için $\lvert n \rvert \leq 1$ ise Arşimetçi değildir. Burada $n$, $F$'nin $n \cdot 1$ elemanının yerine geçer.
:::

::: proof
Arşimetçi değilse $\lvert 1 + \dots + 1 \rvert \leq 1$ olur. Tersine, bütün $n$ tam sayıları için $\lvert n \rvert \leq 1$ ve $x, y \in F$ ile $M = \max(\lvert x \rvert, \lvert y \rvert)$ olsun. Binom formülü her $k \geq 1$ için şunu verir:
$$ \lvert x + y \rvert^k \leq \sum_{i = 0}^{k} \Bigl\lvert \binom ki \Bigr\rvert \lvert x \rvert^i \lvert y \rvert^{k - i} \leq (k + 1)M^k . $$
$k$-inci kökü alıyor ve $k \to \infty$ yapıyoruz. O zaman $\sqrt[k]{k + 1} \to 1$ ve $\lvert x + y \rvert \leq M$ olur.
:::

## Yerler

$\lvert x \rvert$ bir mutlak değer ve $0 < s \leq 1$ ise $\lvert x \rvert^s$ de bir mutlak değerdir, çünkü $a, b \geq 0$ için $(a + b)^s \leq a^s + b^s$'dir. Arşimetçi olmayan bir mutlak değer için her $s > 0$ alınabilir. Bu kuvvetlerin yakınsak dizileri aynıdır, dolayısıyla onları ayrı ayrı saymak istemiyoruz.

::: definition def:padl-place (Denk mutlak değerler, yerler)
$F$ üzerindeki iki mutlak değere, $\lvert x \rvert_1 = \lvert x \rvert_2^s$ eşitliğini bütün $x \in F$ için sağlayan bir $s > 0$ varsa *denk* denir. $K$ bir sayı cismi olsun. $K$ üzerindeki aşikâr olmayan denk mutlak değerlerin bir sınıfına $K$'nin bir yeri, yani bir **sayı cisminin yeri** (place of a number field) denir.
:::

::: lean def:padl-place
:::

::: pitfall pit:padl-square
Bir mutlak değerin her kuvvetinin bir mutlak değer olduğu doğru değildir. Alışılmış mutlak değerin karesi 3. kuralı sağlamaz, çünkü $\lvert 1 + 1 \rvert^2 = 4 > 1 + 1$'dir. Bu kareyle @sec:padl-places kısmında karşılaşacağız.
:::

::: proposition prop:padl-equivalent (Birim yuvarla denklik)
Bir $F$ cismi üzerindeki, aşikâr olmayan $\lvert x \rvert_1$ ve $\lvert x \rvert_2$ mutlak değerleri için şunlar denktir:

1. bu mutlak değerler denktir;
2. $F$'deki bir dizi, birincisi için ancak ve ancak ikincisi için $0$'a yakınsıyorsa $0$'a yakınsar;
3. $\lvert x \rvert_1 < 1$ olan her $x \in F$ için $\lvert x \rvert_2 < 1$'dir.
:::

::: lean prop:padl-equivalent
:::

1'den 2'ye adım tanımdan çıkar. 2'den 3'e adım $x, x^2, x^3, \dots$ dizisini kullanır. 3'ten 1'e adım @exr:padl-equivalent alıştırmasıdır.

## Rasyonel sayıların yerleri

::: theorem thm:padl-ostrowski (Ostrowski)
$\lvert x \rvert$, $\mathbb{Q}$ üzerinde aşikâr olmayan bir mutlak değer olsun. O zaman şunlardan tam olarak biri geçerlidir:

1. $0 < s \leq 1$ olan ve bütün $x \in \mathbb{Q}$ için $\lvert x \rvert = \lvert x \rvert_\infty^s$ olan bir $s$ vardır;
2. öyle tek bir $p$ asalı ve tek bir $s > 0$ vardır ki bütün $x \in \mathbb{Q}$ için $\lvert x \rvert = \lvert x \rvert_p^s$ olur.

Demek ki $\mathbb{Q}$'nun yerleri $\infty$ ve asallardır.
:::

::: lean thm:padl-ostrowski
:::

Buna **Ostrowski teoremi** (Ostrowski's theorem) denir. 2. kural gereğince pozitif $n$ tam sayıları için $\lvert n \rvert$'yi bulmak yeterlidir. İspatın, @prop:padl-nonarchimedean önermesinin ayırdığı iki durumu vardır.

::: proof
*Durum 1: bütün $n$ tam sayıları için $\lvert n \rvert \leq 1$.* O zaman mutlak değer Arşimetçi değildir. $\mathfrak{a} = \{n \in \mathbb{Z} : \lvert n \rvert < 1\}$ kümesi $\mathbb{Z}$'nin bir idealidir ve $1$'i içermez. $0$ değildir, çünkü aksi hâlde sıfırdan farklı bütün kesirlerin mutlak değeri $1$ olurdu. $m, n \notin \mathfrak{a}$ ise $\lvert mn \rvert = 1$ ve $mn \notin \mathfrak{a}$ olur. Demek ki $\mathfrak{a}$ sıfırdan farklı bir asal idealdir ve tek bir $p$ asalı için $\mathfrak{a} = p\mathbb{Z}$'dir. Şimdi, $p$'ye bölünmeyen $a, b$ tam sayılarıyla $x = p^k\frac ab$ olsun. O zaman $\lvert a \rvert = \lvert b \rvert = 1$ ve $\lvert x \rvert = \lvert p \rvert^k$ olur. $\lvert p \rvert = p^{-s}$ ile bu, $\lvert x \rvert_p^s$'dir. $p$'den başka hiçbir asalın mutlak değeri $1$'den küçük değildir, dolayısıyla $p$ biriciktir ve $s$ de biriciktir.

*Durum 2: bir $n_0$ tam sayısı için $\lvert n_0 \rvert > 1$.* $\lvert {-1} \rvert = 1$ olduğundan $n_0 > 1$ alabiliriz. $a, b > 1$ tam sayılar olsun. $0 \leq c_i < a$ ve $a^m \leq b^k$ ile $b^k$'yi $a$ tabanında $b^k = c_0 + c_1a + \dots + c_ma^m$ olarak yazıyoruz. Demek ki $m \leq k\frac{\log b}{\log a}$'dır. 3. kural gereğince $\lvert c_i \rvert \leq c_i < a$ olur. Demek ki şu geçerlidir:
$$ \lvert b \rvert^k \leq (m + 1)\, a \max(1, \lvert a \rvert)^m \leq \Bigl(k\frac{\log b}{\log a} + 1\Bigr)\, a \max(1, \lvert a \rvert)^{k\log b/\log a} . $$
$k$-inci kökü alıyor ve $k \to \infty$ yapıyoruz. Bu şunu verir:
$$ \lvert b \rvert \leq \max(1, \lvert a \rvert)^{\log b/\log a} . $$ {#eq:padl-compare}
$b = n_0$ için, her $a > 1$ tam sayısı için $\lvert a \rvert > 1$ olduğu çıkar. Demek ki @eq:padl-compare içindeki maksimum her zaman $\lvert a \rvert$'dir ve $\lvert b \rvert^{1/\log b} \leq \lvert a \rvert^{1/\log a}$ olur. $a$ ile $b$'nin yerini değiştiriyor ve eşitlik elde ediyoruz. Demek ki bütün $a$'lar için tek bir $s > 0$ sayısıyla $\lvert a \rvert^{1/\log a} = e^s$ ve $\lvert a \rvert = a^s$ olur. $2^s = \lvert 1 + 1 \rvert \leq 2$'den $s \leq 1$ elde ederiz. 2. kural gereğince formül bütün rasyonel sayılar için geçerlidir.

İki durum birbirini dışlar.
:::

## Çarpım formülü

Tek bir rasyonel sayı için bütün yerlere birden bakın (@fig:padl-product). $x = \frac{12}{35}$ için
$$ \lvert x \rvert_2 = \tfrac14 , \quad \lvert x \rvert_3 = \tfrac13 , \quad \lvert x \rvert_5 = 5 , \quad \lvert x \rvert_7 = 7 , \quad \lvert x \rvert_\infty = \tfrac{12}{35} , $$
olur ve öteki bütün $\lvert x \rvert_p$'ler $1$'dir. Bu sayıların çarpımı $\frac{1}{12} \cdot 35 \cdot \frac{12}{35} = 1$'dir.

::: figure fig:padl-product {fig=t2-padl-product width=0.95}
$\mathbb{Q}$'nun yerlerinde $\frac{12}{35}$ sayısı, logaritmik bir ölçekte. Sağa giden çubukların toplam uzunluğu, sola giden çubukların toplam uzunluğuna eşittir.
:::

::: proposition prop:padl-product (Çarpım formülü)
$x$ sıfırdan farklı bir rasyonel sayı olsun. O zaman sonlu sayıda asal dışında bütün $p$ asalları için $\lvert x \rvert_p = 1$'dir ve şu geçerlidir:
$$ \lvert x \rvert_\infty \cdot \prod_p \lvert x \rvert_p = 1 . $$ {#eq:padl-product}
:::

::: lean prop:padl-product
:::

Buna **çarpım formülü** (product formula) denir. Bu, $x$'in tek türlü çarpanlamasının başka bir biçimidir (@exr:padl-product). Bir rasyonel sayının bütün yerlerde küçük olamayacağını söyler. $\lvert p \rvert_p = p^{-1}$ kuvvetlerinin tam olarak böyle seçilmesinin nedeni budur: $\infty$'da alışılmış mutlak değeri tutarsak $s$ üslerinin başka her seçimi formülü bozar.

::: check chk:padl-absolute-values
1. $x = \frac{18}{25}$ için $\lvert x \rvert$'yi $\mathbb{Q}$'nun bütün yerlerinde bulun ve çarpım formülünü kontrol edin.
2. $\lvert x \rvert$, $\mathbb{Q}$ üzerinde $\lvert 6 \rvert = \frac12$ ve $\lvert 5 \rvert = 1$ olan bir mutlak değer olsun. Hangi yere ait olabilir? Yer belirli midir?
3. Sonlu bir cisim üzerindeki her mutlak değerin aşikâr olduğunu gösterin.
:::
