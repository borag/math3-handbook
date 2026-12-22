---
title: Sıfırlar ve özdeşlik teoremi
source: content/N5-complex-analysis/04-integral-formula/05-cif-zeros.md
source_hash: "2b7520b1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n$ dereceli bir polinomun en çok $n$ kökü vardır, bu yüzden sonsuz çoklukta noktada sıfır olan bir polinom $0$'dır. Bir bölge üzerindeki holomorf fonksiyonlar bu kuralın bir benzerine uyar: fonksiyon $0$ olmadıkça sıfırları bölgenin içinde yığılamaz. Yani bir bölge üzerindeki holomorf fonksiyon, bölgede bir yığılma noktası olan herhangi bir kümedeki değerleriyle belirlenir.

## Bir sıfırın mertebesi

$f$, $a$ yakınında holomorf olsun ve $f(a) = 0$ olsun. @thm:cif-analytic gereğince, $a$ merkezli bir disk üzerinde $f(z) = \sum_n a_n (z - a)^n$ olur. Ya bütün katsayılar sıfırdır ve disk üzerinde $f = 0$ olur, ya da sıfır olmayan bir ilk katsayı vardır.

::: definition def:cif-order-of-zero (Sıfırın mertebesi)
$f$, $U$ açık kümesi üzerinde holomorf olsun, $a \in U$ olsun ve $f$, $a$ merkezli hiçbir disk üzerinde özdeş olarak $0$ olmasın. $f^{(m)}(a) \neq 0$ olacak şekildeki en küçük $m \ge 0$ sayısına $f$'nin $a$ noktasındaki **sıfırın mertebesi** (order of a zero) denir. Mertebesi $1$ olan sıfıra basit sıfır denir. $m \ge 1$ olduğunda $f$'nin $a$ noktasında mertebesi $m$ olan bir sıfırı vardır deriz.
:::

::: lean def:cif-order-of-zero
:::

::: proposition prop:cif-factor (Bir sıfırı dışarı çıkarmak)
$f$, $U$ üzerinde holomorf olsun ve $a$ noktasında mertebesi $m$ olan bir sıfıra sahip olsun. O zaman $f(z) = (z - a)^m g(z)$ olur; burada $g$, $U$ üzerinde holomorftur ve $g(a) \neq 0$ olur. Öyle bir $D(a, r)$ diski vardır ki $f$'nin bu disk üzerinde $a$ dışında sıfırı yoktur.
:::

::: proof
$a$ yakınında $f(z) = \sum_{n \ge m} a_n (z - a)^n = (z - a)^m \sum_{k \ge 0} a_{m + k} (z - a)^k$ olur ve $a_m \neq 0$'dır. $z \neq a$ için $g(z) = f(z)/(z - a)^m$ ve $g(a) = a_m$ alalım. O zaman $g$, $U \setminus \{a\}$ üzerinde holomorftur ve $a$ yakınında $\sum_k a_{m + k} (z - a)^k$ kuvvet serisine eşittir, dolayısıyla $a$ noktasında da holomorftur. $g$ sürekli olduğundan ve $g(a) \neq 0$ olduğundan, $g$'nin bir $D(a, r)$ diski üzerinde sıfırı yoktur ve orada $f(z) = 0$ yalnızca $z = a$ için olur.
:::

::: lean prop:cif-factor
:::

Örneğin $\sin z$, $0$ noktasında basit bir sıfıra sahiptir, çünkü $\sin' 0 = 1$'dir. $1 - \cos z = z^2/2 - z^4/24 + \dots$ ise mertebesi $2$ olan bir sıfıra sahiptir. $z^3 \sin z$ fonksiyonunun $0$ noktasında mertebesi $4$ olan bir sıfırı vardır, çünkü çarpımlarda mertebeler toplanır.

## Yalıtılmış sıfırlar

@prop:cif-factor içindeki yerel olgu, bir bölge üzerinde bütünsel bir olguya dönüşür.

::: proposition prop:cif-zeros-isolated (Sıfırlar yalıtılmıştır)
$U$ bir bölge olsun ve $f$, $U$ üzerinde holomorf olsun ve özdeş olarak $0$ olmasın. O zaman $f$'nin her sıfırının mertebesi sonludur ve $f$'nin sıfırlarının kümesinin $U$ içinde yığılma noktası yoktur.
:::

::: proof
$A$, bütün $n \ge 0$ için $f^{(n)}(a) = 0$ olan $a \in U$ noktalarının kümesi olsun. $a \in A$ ise $f$'nin $a$ çevresindeki Taylor serisi $0$'dır, dolayısıyla $f$, $a$ merkezli bir disk üzerinde $0$'dır ve bu disk $A$ içinde kalır. Yani $A$ açıktır. $a_k \in A$ ve $a_k \to a \in U$ ise, $f^{(n)}$ sürekli olduğundan her $n$ için $f^{(n)}(a) = \lim f^{(n)}(a_k) = 0$ olur. Yani $A$, $U$ içinde kapalıdır. Bir bölge bağlantılıdır (@def:mcon-connected), bu yüzden $A$ boştur ya da $U$'nun tamamıdır. $f$ özdeş olarak $0$ olmadığından $A$, $U$'nun tamamı değildir. Yani $A$ boştur ve her sıfırın mertebesi sonludur.

$c \in U$ sıfırların bir yığılma noktası olsaydı, süreklilikten $f(c) = 0$ olurdu ve $c$ mertebesi sonlu bir sıfır olurdu. @prop:cif-factor gereğince, $c$ merkezli ve içinde başka sıfır bulunmayan bir disk vardır; bu bir çelişkidir.
:::

::: lean prop:cif-zeros-isolated
:::

Dolayısıyla bir bölge üzerindeki sıfır olmayan bir holomorf fonksiyonun her $K \subseteq U$ kompakt kümesinde yalnızca sonlu çoklukta sıfırı vardır: sonsuz çoklukta sıfır olsaydı, @thm:cpt-sequential-equivalence gereğince $K$ içinde bir yığılma noktası olurdu. $U$ sayılabilir çoklukta kompakt kümenin birleşimi olduğundan, bütün sıfırların kümesi sayılabilirdir.

## Özdeşlik teoremi

::: theorem thm:cif-identity (Özdeşlik teoremi)
$U$ bir bölge olsun ve $f$ ile $g$, $U$ üzerinde holomorf olsun. $f = g$ eşitliği, $U$ içinde yığılma noktası olan bir $E \subseteq U$ kümesi üzerinde geçerliyse, $U$'nun tamamında $f = g$ olur.
:::

::: proof
$f - g$ fonksiyonunun sıfırları $E$'yi içerir, dolayısıyla $U$ içinde bir yığılma noktaları vardır. @prop:cif-zeros-isolated gereğince, $f - g$ özdeş olarak $0$'dır.
:::

::: lean thm:cif-identity
:::

Buna **özdeşlik teoremi** (identity theorem) denir. Bir bölge üzerindeki holomorf fonksiyon, bir doğru parçası üzerindeki, küçük bir disk üzerindeki ya da limiti bölgede olan, birbirinden farklı noktalardan oluşan yakınsak bir dizi üzerindeki değerleriyle belirlenir. Özellikle $\mathbb{R}$ üzerindeki her fonksiyonun, $\mathbb{R}$'yi içeren bir bölgeye en çok bir holomorf genişlemesi vardır. Bu yüzden Bölüm 2'deki $e^z$, $\sin z$ ve $\cos z$, gerçek fonksiyonların olası tek genişlemeleridir.

::: example ex:cif-permanence (Özdeşlikler taşınır)
$\sin^2 x + \cos^2 x = 1$ özdeşliği gerçek $x$ için geçerlidir. $\sin^2 z + \cos^2 z - 1$ tam fonksiyonu $\mathbb{R}$ üzerinde sıfırdır ve $\mathbb{R}$'nin $\mathbb{C}$ içinde yığılma noktaları vardır, dolayısıyla fonksiyon $\mathbb{C}$ üzerinde sıfırdır. Aynı argüman, N1'deki $\sin(x + y) = \sin x \cos y + \cos x \sin y$ toplam formülünü iki adımda taşır. Önce gerçek bir $y$ sabitleyin ve iki tarafı $x$'in tam fonksiyonları olarak karşılaştırın. Sonra karmaşık bir $x$ sabitleyin ve iki tarafı $y$'nin fonksiyonları olarak karşılaştırın. Bir gerçek aralıkta geçerli olan, holomorf fonksiyonlar arasındaki her özdeşlik bütün bölgede geçerlidir.
:::

Yığılma noktası $U$ içinde olmalıdır. @fig:cif-zeros, $\sin(1/z)$ fonksiyonunun $\mathbb{C} \setminus \{0\}$ üzerindeki sıfırlarını gösteriyor. Bunlar sıfır olmayan $k$ tam sayıları için $1/(k\pi)$ noktalarıdır ve yığılma noktaları $0$'dır; bu nokta bölgede değildir. Fonksiyon $0$ değildir ve bu durum özdeşlik teoremiyle çelişmez.

::: figure fig:cif-zeros {fig=n5-cif-zeros width=1}
(a) $1 \le |k| \le 12$ için $\sin(1/z)$ fonksiyonunun $1/(k\pi)$ sıfırları. Bu sıfırlar delik olarak çizilen $0$ noktasına doğru yığılır. (b) $0.03 \le x \le 0.4$ için $\sin(1/x)$ fonksiyonunun grafiği. $x$, $0$'a doğru azaldıkça grafik $0$'ı gitgide daha sık keser.
:::

::: pitfall
Özdeşlik teoremi bağlantılı bir tanım kümesi ister. $U = \mathbb{D} \cup D(3, 1)$ üzerinde, $\mathbb{D}$ üzerinde $0$ ve $D(3, 1)$ üzerinde $1$ olan fonksiyon holomorftur ve $\mathbb{D}$'nin tamamında $0$ fonksiyonuyla çakışır. Teorem, $\mathbb{R}^2$'nin açık kümeleri üzerindeki holomorf olmayan gerçek analitik fonksiyonlar için de geçerli değildir: $xy$ her iki eksen üzerinde sıfırdır ama $0$ değildir.
:::

::: check chk:cif-zeros
1. $z^2 (e^z - 1)$, $\sin z - z$ ve $\cos(z^2) - 1$ fonksiyonlarının $0$ noktasındaki sıfırının mertebesini bulun.
2. Bütün $n \ge 2$ için $f(1/n) = (-1)^n / n$ olan, $\mathbb{D}$ üzerinde holomorf bir $f$ var mıdır?
3. $f$ tam fonksiyon olsun ve $x \in [0, 1]$ için $f(x) = x^3$ olsun. $f(i)$ değerini bulun.
:::
