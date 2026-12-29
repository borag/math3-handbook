---
title: "Hiperyüzeyler ve birebir dönüşümler"
source: content/N15-several-complex-variables/08-analytic-sets/03-aset-hypersurface.md
source_hash: "b5c9a81a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir fonksiyonun sıfırlarıyla başlıyoruz. Burada sıfırlar teoreminin, bölmeyle yapılan kısa bir ispatı vardır. Uygulama olarak @sec:aset-opening kısmının birinci sorusunu cevaplıyoruz.

Filizlerin çarpanlara ayrılışı tek türlü belirlidir (@thm:wprp-noetherian). Demek ki $f \ne 0$ ve $f(0) = 0$ olan her $f \in \mathcal{O}_n$ filizi

$$ f = u f_1^{k_1} \cdots f_s^{k_s} , $$ {#eq:aset-factorization}

biçimindedir; burada $u$ tersinirdir, üsler $k_i \ge 1$'dir ve $f_i$ indirgenemez filizlerinin hiçbiri bir başkası ile tersinir bir filizin çarpımı değildir. Bütün $k_i$'ler $1$ ise $f$'nin katlı çarpanı olmadığını söyleriz.

::: theorem thm:aset-hypersurface (Bir fonksiyonun sıfırları) {lean="none: rests on thm:wprp-division"}
$f \in \mathcal{O}_n$, @eq:aset-factorization içindeki gibi ve $g = f_1 \cdots f_s$ olsun.

1. $\mathcal{I}(\mathcal{V}(f)) = (g)$'dir. $\mathcal{V}(f)$'nin indirgenemez bileşenleri $\mathcal{V}(f_1), \dots, \mathcal{V}(f_s)$'dir.
2. $f$'nin katlı çarpanı olmasın. O zaman $0$'ın şu özelliği olan açık bir $U$ komşuluğu vardır: $A = \{z \in U : f(z) = 0\}$'ın bir $a$ noktası ancak ve ancak $f'(a) \ne 0$ ise düzenlidir ve düzenli bir noktanın yakınında $A$'nın boyutu $n - 1$'dir. Düzenli noktalar $A$'da yoğundur.
:::

İspatın planı: $\mathcal{V}(f)$ üzerinde sıfır olan bir $h$ filizi, $g$'nin Weierstrass polinomuna bölünür. Kalanın sıfırları çok fazladır, dolayısıyla $0$'dır. 2. madde için 1. maddeyi $0$ yakınındaki bütün noktalarda uygularız.

::: proof
1. @lem:wprp-regular ve @thm:wprp-preparation gereğince doğrusal koordinatları, $g$, tersinir bir filiz ile $z_n$'ye göre, derecesi $k \ge 1$ olan bir $W$ Weierstrass polinomunun çarpımı olacak biçimde seçeriz. $W$'nin katlı çarpanı yoktur. @prop:wprp-discriminant gereğince $\Delta(z')$ diskriminantı özdeş olarak $0$ değildir. $h \in \mathcal{O}_n$, $\mathcal{V}(f) = \mathcal{V}(W)$ üzerinde sıfır olsun. @lem:wprp-good gereğince $W$ için iyi olan ve şunları sağlayacak kadar küçük bir $P = P' \times D$ polidiski vardır: $h$, $\bar P$ yakınında holomorftur ve $W$'nin $P$'deki bütün sıfırlarında sıfırdır. @thm:wprp-division ile böleriz: $P$ üzerinde, derecesi $k$'den küçük bir $r(z', \cdot)$ polinomuyla $h = qW + r$. $\Delta(z') \ne 0$ ise $W(z', \cdot)$'nin $D$'de $k$ farklı sıfırı vardır ve $r(z', \cdot)$ bunların her birinde sıfırdır. Demek ki $r(z', \cdot) = 0$'dır. $\Delta(z') \ne 0$ olan noktalar @thm:hsev-identity gereğince $P'$'de yoğundur. O hâlde $r = 0$ ve $h \in (W) = (g)$'dir. Öteki kapsama geçerlidir, çünkü $f$ ve $g$'nin sıfırları aynıdır.

   İndirgenemez bir $f_i$ için bu, $\mathcal{I}(\mathcal{V}(f_i)) = (f_i)$ der. Faktöriyel bir halkada bu ideal asaldır, dolayısıyla @prop:aset-components gereğince $\mathcal{V}(f_i)$ indirgenemezdir. $\mathcal{V}(f)$ filizi $\mathcal{V}(f_i)$'lerin birleşimidir. $\mathcal{V}(f_i) \subseteq \mathcal{V}(f_j)$ ise $f_j \in (f_i)$'dir, dolayısıyla $i = j$'dir.

2. 1\. maddenin koordinatlarında $f$'nin yerine $W$ koyabiliriz, çünkü tersinir bir çarpan ne sıfırları ne de bir $a$ sıfırındaki $f'(a) \ne 0$ koşulunu değiştirir. *Önce $W$ ve $\partial W/\partial z_n$'nin tersinir elemanlardan başka ortak çarpanı olmadığını gösteririz.* $p$ indirgenemez bir ortak çarpan ve $W = pq$ olsun. @lem:wprp-factors gereğince $p$ için, derecesi $m \ge 1$ olan bir Weierstrass polinomu alabiliriz. O zaman $p$, $\frac{\partial p}{\partial z_n}q$'yu böler ve $q$'yu bölmez. Demek ki $\frac{\partial p}{\partial z_n}$'yi böler. Bu, $z_n$'ye göre $m - 1$. dereceden bir polinomdur, dolayısıyla $p$'ye bölünmesinde kendi kalanıdır. Baş katsayısı $m \ne 0$'dır ve bu bir çelişkidir.

   @prop:wprp-coprime gereğince $0$'ın öyle bir $U$ komşuluğu vardır ki hiçbir $c \in U$'da $W$ ve $\partial W/\partial z_n$'nin filizlerinin tersinir elemanlardan başka ortak çarpanı yoktur. Demek ki $W$'nin $\mathcal{O}_{n, c}$'de katlı çarpanı yoktur: $p^2$, $W$'yi bölüyorsa $p$ iki filizi de böler. $c$ noktasında 1. madde şunu verir:
   $$ \mathcal{I}(A_c) = (W_c) \text{, her nokta için: } c \in A . $$ {#eq:aset-principal-near}

   $a \in A$ düzenli ve boyutu $k'$ olsun. @eq:aset-regular-ideal gereğince $\mathcal{I}(A_a)$ idealini $n - k'$ tane $\zeta_j$ koordinatı üretir. Bu ideal bir esas idealdir ve $0$ değildir, dolayısıyla $k' < n$'dir. $k' \le n - 2$ için farklı iki koordinat $W_a$'nın katları olurdu, ama bunlar indirgenemezdir ve biri öteki ile tersinir bir filizin çarpımı değildir. Demek ki $k' = n - 1$'dir ve tersinir bir $v$ ile $W_a = v \zeta_n$'dir. O hâlde $W'(a) = v(a)\zeta_n'(a) \ne 0$'dır. Tersine, $W'(a) \ne 0$ ise @prop:hsev-equations gereğince $A$, $a$ yakınında $n - 1$ boyutlu bir altmanifolddur.

   *Düzenli noktalar yoğundur.* $c \in A$'nın, $A$'nın düzenli noktası bulunmayan bir komşuluğu olduğunu varsayalım. O zaman bütün $\partial W/\partial z_j$'ler $c$ yakınında $A$ üzerinde sıfırdır, dolayısıyla @eq:aset-principal-near gereğince $W_c$'nin katlarıdır. Ama $m \ge 1$, $W_c$'nin mertebesi ve $p$, onun $m$. dereceden kısmı olsun. En az bir $\partial p/\partial z_j$, $0$ değildir, dolayısıyla $\partial W/\partial z_j$'nin mertebesi $m - 1$'dir. $W_c$'nin bir katının mertebesi en az $m$'dir. Bu bir çelişkidir.
:::

2\. maddedeki varsayım gereklidir. $\mathbb{C}^2$'deki $z^2 = 0$ kümesi düzenli noktalardan oluşur, ama $z^2$'nin türevi bunların hepsinde $0$'dır.

::: example ex:aset-umbrella (Şemsiye)
$f = x^2 - y^2z$ ve $A = \{f = 0\} \subseteq \mathbb{C}^3$ olsun. Değişkenlerin başka adlarıyla @ex:wprp-umbrella gereğince $f$, $\mathcal{O}_3$'te indirgenemezdir. Demek ki $A_0$ filizi indirgenemezdir ve $\mathcal{I}(A_0) = (f)$'dir. Türev $f' = (2x, -2yz, -y^2)$'dir. Ancak ve ancak $x = y = 0$ ise $0$'dır. Demek ki tekil noktalar $z$-ekseninin noktalarıdır.

$c \ne 0$ olan bir $(0, 0, c)$ noktasında $z$'nin holomorf bir $s(z)$ kökü vardır ve
$$ f = (x - s(z)y)(x + s(z)y) . $$ {#eq:aset-umbrella}
İki çarpanın da türevi $0$ değildir. Demek ki $A$'nın bu noktada iki bileşeni vardır, ikisi de düzenlidir ve $z$-ekseninde buluşurlar. Gerçek $c > 0$ için onları @fig:aset-three içinde sağda görürüz. $c < 0$ için $s(c)$ kökü sanaldır ve iki bileşenin gerçek noktaları yalnızca eksenin noktalarıdır. Karmaşık küme $c \ne 0$ olan bütün noktalarda aynı görünür.

$0$'da küme indirgenemezdir, oysa istediğimiz kadar yakın noktalarda iki bileşeni vardır. $z$, $0$'ın çevresinde bir kez dolaştığında $s(z)$ kökünün işareti değişir ve iki yaprak yer değiştirir. @fig:aset-sheets kümeyi $z$'nin üç gerçek değeri için gösterir.
:::

::: figure fig:aset-sheets {fig=n15-aset-sheets width=1.0 panels=3}
$z = 1$, $z = \frac14$ ve $z = 0$ ile $x^2 = y^2z$ şemsiyesinin gerçek noktaları. $s = \sqrt z$ olmak üzere düz çizgi $x = sy$'ye, kesikli çizgi $x = -sy$'ye aittir. $z = 0$ için iki doğru çakışır. $z$, $\mathbb{C}$'de $0$'ın çevresinde bir kez dolaştığında $s$ sayısının işareti değişir ve düz çizgi ile kesikli çizgi yer değiştirir.
:::

## Birebir dönüşümler

Tek değişkenli birebir bir fonksiyonun türevinin sıfırı yoktur. Gerçek fonksiyonlar için bu, $x^3$'ün gösterdiği gibi, yanlıştır. @sec:aset-opening kısmındaki sivri noktalı eğri, bunun daha büyük boyutlu bir uzaya giden holomorf dönüşümler için yanlış olduğunu gösterir.

::: theorem thm:aset-injective (Birebir holomorf dönüşümler) {lean="none: rests on thm:aset-hypersurface"}
$\Omega \subseteq \mathbb{C}^n$ açık, $F : \Omega \to \mathbb{C}^n$ holomorf ve birebir olsun. O zaman bütün $z \in \Omega$ için $\det F'(z) \ne 0$'dır. $F(\Omega)$ görüntüsü açıktır ve $F : \Omega \to F(\Omega)$ biholomorftur.
:::

Plan: $n$ üzerinden tümevarım, $F'(a)$ matrisinin $0$ ya da tersinir olduğunu gösterir. Determinantın sıfırları olsaydı $n - 1$ boyutlu bir küme üzerinde $F' = 0$ olurdu ve $F$ orada sabit olurdu. @fig:aset-injective, $n = 2$ için birinci adımı gösterir.

::: figure fig:aset-injective {fig=n15-aset-injective width=1.0 panels=2}
$n = 2$ için ispatın birinci adımı. Yeni koordinatlarda $F$, $(\zeta_1, \zeta_2) \mapsto (\zeta_1, H(\zeta_1, \zeta_2))$'dir. Her düşey doğruyu kendisine götürür ve bunların her biri üzerinde birebirdir. Resimde $H = \zeta_2 + \frac12\zeta_1 + \frac12\zeta_1\zeta_2$'dir.
:::

::: proof
$n = 1$ için bu, @prop:argp-univalent-derivative önermesidir. $n \ge 2$ olsun ve teorem daha az değişken için geçerli olsun. $J = \det F'$ koyarız.

*Adım 1: her $a \in \Omega$ için $F'(a)$'nın $r$ rankı $0$ ya da $n$'dir.* $0 < r < n$ olduğunu varsayalım. $a = 0$ ve $F(0) = 0$ alabiliriz. Değişkenlerin ve $F$'nin bileşenlerinin sırasını, $(\partial F_i/\partial z_j)_{i, j \le r}$ matrisi $0$'da tersinir olacak biçimde değiştiririz. @thm:hsev-inverse gereğince
$$ \zeta_1 = F_1(z), \ \dots, \ \zeta_r = F_r(z), \quad \zeta_{r + 1} = z_{r + 1}, \ \dots, \ \zeta_n = z_n $$
fonksiyonları $0$ yakınında koordinatlardır. Bu koordinatlarda $F$, $H$'nin $n - r$ bileşeni olmak üzere $G(\zeta) = (\zeta_1, \dots, \zeta_r, H(\zeta))$'dır. @fig:aset-injective içindeki gibi, $\zeta' = (\zeta_1, \dots, \zeta_r)$ ile $\zeta = (\zeta', \zeta'')$ yazın. $\zeta' = 0$ için $\zeta'' \mapsto H(0, \zeta'')$ dönüşümü $\mathbb{C}^{n - r}$'de $0$ yakınında birebirdir, çünkü $G$ öyledir. Tümevarım gereğince $\det \frac{\partial H}{\partial \zeta''}(0) \ne 0$'dır. $G'(0)$ matrisinin köşegeninde $1$ ve $\frac{\partial H}{\partial \zeta''}(0)$ blokları, onların yukarısında $0$ vardır. Demek ki tersinirdir ve $F'(0)$'ın rankı $n$'dir. Bu, $r < n$ ile çelişir.

*Adım 2: $J$'nin sıfırı yoktur.* $J(a) = 0$ olduğunu varsayalım. $a$'nın çevresindeki bir yuvarda $J = 0$ ise orada rank $n$'den küçüktür. Adım 1 gereğince $0$'dır, dolayısıyla $F$ yuvar üzerinde sabittir ve birebir değildir. $J$, $a$ yakınında özdeş olarak $0$ değilse $g$, onun $a$'daki filizinin farklı indirgenemez çarpanlarının çarpımı olsun. @thm:aset-hypersurface gereğince $\{J = 0\} = \{g = 0\}$ kümesinin $a$ yakınında düzenli bir $b$ noktası vardır ve küme $b$ yakınında $n - 1 \ge 1$ boyutlu bir $M$ altmanifoldudur. $M$'nin her noktasında rank $n$'den küçüktür, dolayısıyla Adım 1 gereğince $M$ üzerinde $F' = 0$'dır. $\gamma$, bir diskten $M$'ye giden birebir holomorf bir dönüşüm olsun. O zaman $(F \circ \gamma)' = F'(\gamma)\gamma' = 0$'dır, dolayısıyla $F$, $\gamma$'nın görüntüsü üzerinde sabittir. Bu, birebirlikle çelişir.

Demek ki $\Omega$ üzerinde $J$'nin sıfırı yoktur. @thm:hsev-inverse gereğince $F$ yerel olarak biholomorftur. O hâlde görüntüsü açıktır ve tersi holomorftur.
:::

İspat, boyutu en az 1 olan bir sıfır kümesi gerektirir, dolayısıyla $n = 1$ durumu başka bir yerden gelmelidir. Orada bu, $k \ge 2$ için $z^k$'nin $0$ yakınında birebir olmadığı teoremidir.

::: check chk:aset-hypersurface
1. $\mathbb{C}^2$'de $f = z^2w$ olsun. $0$'da $\mathcal{I}(\mathcal{V}(f))$'yi ve $f = 0$ kümesinin düzenli noktalarını bulun.
2. $F(z, w) = (z, zw)$ için $\det F' = 0$ olan noktaları ve orada $F'$'nin rankını bulun. Adım 1'in hangi sonucu geçerli değildir ve bu neden bir çelişki değildir?
:::
