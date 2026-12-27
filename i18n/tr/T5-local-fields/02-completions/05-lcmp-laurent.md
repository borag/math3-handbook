---
title: "Formal Laurent serileri"
source: content/T5-local-fields/02-completions/05-lcmp-laurent.md
source_hash: "6a222974"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Eldesiz bir cisim

$k$ herhangi bir cisim olsun. $k$ üzerinde bir **formal Laurent serisi** (formal Laurent series), katsayılarıyla verilen
$$ x = \sum_{i \geq m} a_it^i , \qquad m \in \mathbb{Z}, \; a_i \in k , $$
toplamıdır. $k$'de bir yakınsaklık istenmez. İki seriyi katsayılarıyla toplarız ve çarpımın katsayıları, sonlu toplamlar olan $\sum_{i + j = n} a_ib_j$'lerdir. Bu serilerin kümesi $k((t))$ halkasıdır ve $k[[t]]$, $m = 0$ olanların halkasıdır (@prop:acmp-power-series). $x \neq 0$ için $v(x)$, $a_i \neq 0$ olan en küçük $i$ olsun. O zaman $v(xy) = v(x) + v(y)$ olur, çünkü en düşük katsayıların çarpımı 0 olmayan bir elemandır. Ayrıca $v(x + y) \geq \min(v(x), v(y))$'dir. Bir $c > 1$ sayısını sabit tutar ve $\lvert x \rvert = c^{-v(x)}$ ve $\lvert 0 \rvert = 0$ koyarız.

::: proposition prop:lcmp-laurent-field (Formal Laurent serileri cismi)
$k((t))$, ayrık değerlemesi olan bir tam cisimdir. Tam sayılar halkası $k[[t]]$'dir, kalan sınıfı cismi $k$'dir ve $t$ bir yerel üreteçtir. Bu cisim, rasyonel fonksiyonların $k(t)$ cisminin $t$'nin yerindeki tamlamasıdır.
:::

::: proof
*Tamlık.* $(x_n)$, $k((t))$'de bir Cauchy dizisi olsun. Her $i$ için $x_n$'deki $t^i$'nin katsayısı büyük $n$ için sabittir, çünkü $\lvert x_n - x_m \rvert < c^{-i}$, $t^i$'ye kadar olan katsayıların aynı olduğunu söyler. $a_i$ bu sabit olsun. $\lvert x_n \rvert$ değerleri sınırlıdır, dolayısıyla $t^m$'nin altındaki bütün katsayıların 0 olduğu bir $m$ vardır. O zaman $x_n \to \sum_{i \geq m} a_it^i$ olur.

*Tersler.* Demek ki $k[[t]]$ tamdır ve @prop:lcmp-series ile @eq:lcmp-geometric formülü onda geçerlidir, çünkü ispatları yalnızca $\lvert x \rvert$'in kurallarını kullanır. $x \neq 0$ olsun. O zaman $a \in k^\times$ ve $\lvert h \rvert < 1$ olmak üzere $x = at^m(1 - h)$'dir ve $x^{-1} = a^{-1}t^{-m}\sum_{n \geq 0} h^n$ olur. Demek ki $k((t))$ bir cisimdir. $k[[t]]$, $k$ ve $t$ hakkındaki ifadeler $v$'nin tanımından çıkar.

*Tamlama.* $k[t]$'deki bir $g \neq 0$ polinomunun 0'daki mertebesi, polinom olarak da seri olarak da aynıdır. Demek ki $k[t] \to k((t))$ içermesi, $k(t)$'nin, $t$ yerinin mutlak değerini koruyan bir gömmesine genişler. $\sum_{m \leq i \leq n} a_it^i$ toplamları $k(t)$'dedir ve $\sum_{i \geq m} a_it^i$'ye yakınsar. Demek ki $k(t)$ yoğundur ve @cor:lcmp-recognize iddiayı verir.
:::

::: lean prop:lcmp-laurent-field
:::

Burada $S = k$, bir cisim olan bir temsilciler kümesidir. @thm:lcmp-expansion teoreminin $\pi = t$'ye göre açılımı serinin kendisidir ve basamaklar eldesiz toplanır ve çarpılır.

## Öteki yerler

$a \in k$ için $t \mapsto t - a$ yerine koyması, $k(t)$'nin $k$ üzerinde bir otomorfizmasıdır. $t$'nin yerini $t - a$'nın yerine götürür. Demek ki $t - a$'daki tamlama, $t - a$ değişkenli seriler cismi olan $k((t - a))$'dır. Aynı biçimde $t \mapsto \frac1t$, $t$'nin yerini sonsuzdaki yere götürür ve oradaki tamlama $k((\frac1t))$'dir.

::: example ex:lcmp-three-places (Üç yerde tek bir fonksiyon)
$k(t)$'de $x = \frac{1}{1 - t}$ olsun. $t = 0$'da bu $1 + t + t^2 + \cdots$'dır. $t = 1$'de $-(t - 1)^{-1}$'dir; bu, tek terimli bir seridir ve $v = -1$'dir. Sonsuzda $u = \frac1t$ koyun. O zaman $x = \frac{u}{u - 1} = -(u + u^2 + u^3 + \cdots)$ ve $v = 1$ olur. 0, $-1$, 1 mertebelerinin toplamı, [[product-formula|çarpım formülünün]] istediği gibi, 0'dır (@prop:labs-product-formula).
:::

Derecesi $d > 1$ olan monik indirgenemez bir $P$ polinomunun yerinde basamaklar, derecesi $d$'den küçük olan polinomlardır ve @ex:lcmp-f9 örneğindeki gibi eldeleri vardır. O örnekte daha iyi basamaklar seçilebilir.

::: example ex:lcmp-better-digits (Bir tamlamanın içindeki $\mathbb{F}_9$ cismi)
$K$, $\mathbb{F}_3(t)$'nin $P = t^2 + 1$'deki tamlaması olsun. @sec:lcmp-opening kısmının kuralı, $1 - P$'nin, sabit terimi 1 olan bir $w \in \mathbb{F}_3[[P]]$ karekökünü bulur, çünkü 2, $\mathbb{F}_3$'te tersinirdir. İlk terimleri $w = 1 + P + P^2 + 2P^3 + \cdots$'dır. $\iota = \frac tw$ koyun. O zaman şu geçerlidir:
$$ \iota^2 = \frac{t^2}{w^2} = \frac{P - 1}{1 - P} = -1 . $$
Demek ki $K$, $\mathbb{F}_3(\iota) = \mathbb{F}_9$ cismini içerir. Bu cismin dokuz $a + b\iota$ elemanı bir temsilciler kümesidir, çünkü $\iota \equiv t \pmod P$'dir. Bu basamaklarla elde yoktur ve $K = \mathbb{F}_9((P))$ olur. Bölüm 4, karakteristiği $p$ olan, ayrık değerlemesi ve sonlu bir kalan sınıfı cismi olan her tam cisim için böyle bir seçimin var olduğunu ispatlar.
:::

## Hangi seriler rasyonel fonksiyondur

Bir rasyonel sayının basamakları bir konumdan sonra periyodiktir (@prop:padl-periodic). Sonlu bir cisim üzerindeki seriler için aynısı geçerlidir ve ispat daha kısadır.

::: proposition prop:lcmp-rational (Rasyonel seriler) {lean="none: Mathlib has no criterion for rational power series by linear recurrences"}
$k$ bir cisim ve $x = \sum_{i \geq 0} a_it^i \in k[[t]]$ olsun.

1. Ancak ve ancak şu koşulu sağlayan $d \geq 1$, $c_1, \ldots, c_d \in k$ ve $N \geq d$ varsa $x \in k(t)$ olur:
$$ a_n = c_1a_{n - 1} + c_2a_{n - 2} + \cdots + c_da_{n - d} \qquad \text{şu değerlerin hepsi için: } n \geq N . $$ {#eq:lcmp-recursion}
2. $k$ sonluysa ancak ve ancak $(a_i)$ dizisi bir konumdan sonra periyodikse $x \in k(t)$ olur.
:::

::: proof
1. @eq:lcmp-recursion geçerli olsun ve $h = 1 - c_1t - \cdots - c_dt^d$ koyun. $n \geq N$ için $hx$'teki $t^n$'nin katsayısı $a_n - c_1a_{n - 1} - \cdots - c_da_{n - d} = 0$'dır. Demek ki $hx$ bir polinomdur ve $x \in k(t)$ olur.

Tersine, $g$ ve $h$ ortak çarpanı olmayan polinomlar olmak üzere $x = \frac gh$ olsun. $t$, $h$'yi bölseydi $g$'yi bölmezdi ve $v(x) < 0$ olurdu. Demek ki $h(0) \neq 0$'dır. $g$ ve $h$'yi $h(0)$'a bölün. O zaman $h = 1 - c_1t - \cdots - c_dt^d$ olur; burada $d \geq 1$'dir ve bazı $c_i$'ler 0 olabilir. $n > \deg g$ ve $n \geq d$ için $hx = g$'deki $t^n$'nin katsayısı 0'dır ve bu, @eq:lcmp-recursion eşitliğidir.

2. Bütün $n \geq N$ için $a_{n + m} = a_n$ ise @eq:lcmp-recursion $d = m$, $c_m = 1$ ve öteki $c_i = 0$ ile geçerlidir. Tersine, @eq:lcmp-recursion geçerli olsun. $d$ tane $(a_{n - d}, \ldots, a_{n - 1})$ elemanı $a_n$'yi, dolayısıyla sonraki bütün katsayıları belirler. $k$'nin $d$ elemanından oluşan yalnızca sonlu sayıda liste vardır. Demek ki aynı liste iki $n$ sayısı için ortaya çıkar ve oradan sonra dizi periyodiktir.
:::

Sonsuz $k$ için 2. madde yanlış olabilir: $\mathbb{Q}$ üzerinde $\frac{1}{1 - 2t} = \sum 2^nt^n$ periyodik değildir.

::: example ex:lcmp-fibonacci ($p$ modülünde Fibonacci sayıları)
$x = \frac{1}{1 - t - t^2}$'nin katsayıları, $a_0 = a_1 = 1$ ile $a_n = a_{n - 1} + a_{n - 2}$ eşitliğini sağlar. Bunlar $k$'deki Fibonacci sayılarıdır. $\mathbb{F}_2$ üzerinde bunlar 3 periyoduyla $1, 1, 0, 1, 1, 0, \ldots$'dir. Demek ki
$$ \frac{1}{1 - t - t^2} = (1 + t)(1 + t^3 + t^6 + \cdots) = \frac{1 + t}{1 + t^3} , $$
olur ve gerçekten $\mathbb{F}_2[t]$'de $1 + t^3 = (1 + t)(1 + t + t^2)$'dir. $\mathbb{F}_3$ üzerinde periyot 8, $\mathbb{F}_5$ üzerinde 20'dir (@fig:lcmp-laurent).

Tersine, $x$'in $\mathbb{F}_2$'deki katsayıları, $0, 1, 1$ yinelenmek üzere, $1, 0, 1, 1, 0, 1, 1, \ldots$ olsun. İlk 1'den sonraki parça $t(t + t^2)(1 + t^3 + \cdots)$'dır. Demek ki şu geçerlidir:
$$ x = 1 + \frac{t^2(1 + t)}{1 + t^3} = 1 + \frac{t^2}{1 + t + t^2} = \frac{1 + t}{1 + t + t^2} . $$
:::

::: figure fig:lcmp-laurent {fig=t5-lcmp-laurent width=0.95}
$\frac{1}{1 - t - t^2}$'nin $\mathbb{F}_2$, $\mathbb{F}_3$ ve $\mathbb{F}_5$ üzerindeki ilk 24 katsayısı. Bir hücrenin tonu basamağını gösterir ve bir ayraç bir periyodu işaretler. Periyotlar 3, 8 ve 20'dir.
:::

## Aynı görünen iki uzay

::: example ex:lcmp-homeomorphic ($\mathbb{Z}_2$ ve $\mathbb{F}_2[[t]]$)
Her iki halkada da basamaklar 0 ve 1'dir.
$$ \mathbb{Z}_2 \to \mathbb{F}_2[[t]] , \qquad \sum s_i2^i \mapsto \sum s_it^i $$
dönüşümü @thm:lcmp-expansion gereğince birebir örtendir. Teoremin 3. maddesi gereğince $2^n$ modülündeki sınıfları $t^n$ modülündeki sınıflara götürür, dolayısıyla bir homeomorfizmadır. İkinci halka için $c = 2$ ile uzaklıkları da korur. T2, $\mathbb{Z}_2$'nin Cantor kümesine homeomorf olduğunu gösterdi (@prop:padl-cantor), dolayısıyla $\mathbb{F}_2[[t]]$ de öyledir.

Ama hiçbir halka izomorfizması yoktur. $\mathbb{F}_2[[t]]$'de $1 + 1 = 0$'dır, $\mathbb{Z}_2$'de ise $1 + 1 = 2 \neq 0$'dır. Toplamsal gruplar da izomorf değildir, çünkü $x + x = 0$ bunların yalnızca birinin bütün elemanları için geçerlidir.
:::

Demek ki $\mathcal{O}_K$'nin topolojisi $K$ hakkında az şey söyler. Eldeler için bir formülün $\mathbb{F}_p$'den $\mathbb{Z}_p$'yi nasıl kurduğu, Bölüm 9'un konusudur.

::: check chk:lcmp-laurent
1. $\frac{1}{t^2 - t}$'nin $k$ üzerinde 0'daki ve sonsuzdaki açılımını bulun.
2. $1 + t + t^4 + t^9 + t^{16} + \cdots$ serisi $\mathbb{F}_2(t)$'de midir?
3. $\mathbb{F}_3(t)$'nin hangi elemanının katsayıları $1, 2, 1, 2, 1, 2, \ldots$'dir?
:::
