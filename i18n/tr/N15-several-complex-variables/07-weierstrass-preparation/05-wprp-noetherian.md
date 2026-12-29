---
title: "Faktöriyel bir Noether halkası"
source: content/N15-several-complex-variables/07-weierstrass-preparation/05-wprp-noetherian.md
source_hash: "eee17d99"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hazırlık teoremi, $\mathcal{O}_n$ üzerine soruları $\mathcal{O}_{n - 1}$ üzerindeki polinomlar üzerine sorulara dönüştürür. Demek ki teoremleri $n$ üzerinden tümevarımla ispatlayabiliriz. $\mathcal{O}_0 = \mathbb{C}$ halkası bir cisimdir ve her adım bir değişken ekler. @fig:wprp-induction bu kısmın planını gösterir. Sonraki kısım aynı adımları kullanır.

::: figure fig:wprp-induction {fig=n15-wprp-induction width=1.0}
Değişken sayısı üzerinden tümevarım. $n - 1$ değişken için soldaki iki teorem $z_n$'ye göre polinomlara geçer ve bir Weierstrass polinomuna bölme de polinomlardan $\mathcal{O}_n$'ye geçmeyi sağlar.
:::

Önce $W$'nin iki halkadaki, $\mathcal{O}_{n - 1}[z_n]$ ve $\mathcal{O}_n$'deki çarpanlarını karşılaştırırız. İkinci halka daha büyüktür. Daha çok tersinir elemanı vardır ve daha çok çarpanlara ayrılışı olabilir.

::: lemma lem:wprp-factors (Bir Weierstrass polinomunun çarpanları) {lean="none: rests on thm:wprp-preparation"}
$W$, $z_n$'ye göre, derecesi $k \ge 1$ olan bir Weierstrass polinomu olsun.

1. Monik $g, h \in \mathcal{O}_{n - 1}[z_n]$ polinomlarıyla $W = gh$ ise $g$ ve $h$ Weierstrass polinomlarıdır.
2. $g, h \in \mathcal{O}_n$ ile $W = gh$ ise, tersinir bir $v$ ve $W_1, W_2$ Weierstrass polinomları ile, $g = vW_1$ ve $h = v^{-1}W_2$'dir ve $W = W_1W_2$'dir.
3. $W$, ancak ve ancak $\mathcal{O}_{n - 1}[z_n]$'de indirgenemezse $\mathcal{O}_n$'de indirgenemezdir.
4. $W$, $\mathcal{O}_{n - 1}[z_n]$'nin bir asal elemanı ise $\mathcal{O}_n$'nin de bir asal elemanıdır.
:::

::: proof
1. $z' = 0$ için $\mathbb{C}[z_n]$'de monik çarpanlarla $z_n^k = g(0, z_n)h(0, z_n)$ elde ederiz. Demek ki bunlar $z_n$'nin kuvvetleridir ve $g$ ile $h$'nin alt katsayıları $z' = 0$'da $0$'dır.
2. $W$, $z_n$'ye göre düzenli olduğundan $g$ ve $h$ de öyledir. @thm:wprp-preparation gereğince, $v, v_2$ tersinir olmak üzere, $g = vW_1$ ve $h = v_2W_2$'dir. Demek ki $W = (vv_2)(W_1W_2)$'dir ve $W_1W_2$ bir Weierstrass polinomudur. Hazırlık teoremindeki teklik $vv_2 = 1$ ve $W = W_1W_2$ verir.
3. $\mathcal{O}_n$'nin tersinir olmayan iki elemanıyla $W = gh$ olsun. O zaman 2. maddedeki $W_1$ ve $W_2$'nin dereceleri en az 1'dir. Demek ki $W = W_1W_2$, $\mathcal{O}_{n - 1}[z_n]$'de bir çarpanlara ayrılıştır ve çarpanları orada tersinir değildir. Öteki yönde, $\mathcal{O}_{n - 1}[z_n]$'de tersinir olmayan çarpanlarla $W = gh$ olsun. Baş katsayıların çarpımı 1'dir, dolayısıyla $g$ ve $h$'yi monik yapabiliriz. İkisinden hiçbiri 1 değildir, dolayısıyla ikisinin de derecesi en az 1'dir. 1. madde gereğince bunlar Weierstrass polinomlarıdır ve $\mathcal{O}_n$'de tersinir değildirler.
4. $W$, $\mathcal{O}_n$'de $gh$'yi bölsün. $W$'ye bölün: $g = q_1W + r_1$ ve $h = q_2W + r_2$. O zaman $W$, $\mathcal{O}_n$'de $r_1r_2$'yi böler ve @cor:wprp-polynomial-quotient gereğince bunu $\mathcal{O}_{n - 1}[z_n]$'de de yapar. Demek ki $W$, $r_1$'i ya da $r_2$'yi böler, o zaman da $g$'yi ya da $h$'yi böler. $W(0) = 0$ olduğundan $W$ tersinir değildir.
:::

::: theorem thm:wprp-noetherian (Filizler halkası Noether halkasıdır ve faktöriyeldir) {lean="none: rests on thm:wprp-division"}
Her $n \ge 0$ için $\mathcal{O}_n$ halkası bir Noether halkasıdır ve bir tek türlü çarpanlama bölgesidir.
:::

::: proof
$n$ üzerinden tümevarım kullanırız. $n = 0$ için halka bir cisimdir. $n \ge 1$ olsun ve teorem $\mathcal{O}_{n - 1}$ için geçerli olsun.

*Noether.* $I \ne 0$, $\mathcal{O}_n$'nin bir ideali olsun. @lem:wprp-regular gereğince doğrusal koordinatları, $I$, $z_n$'ye göre düzenli bir filiz içerecek biçimde seçebiliriz. @thm:wprp-preparation gereğince $I$ onun, derecesi bir $k$ olan $W$ Weierstrass polinomunu içerir. $z_n$'ye göre, derecesi $k$'den küçük polinomlar $\mathcal{O}_{n - 1}$ üzerinde, $\mathcal{O}_{n - 1}^k$'ye izomorf bir modül oluşturur. @cor:noeth-direct-sum gereğince bu bir Noether modülüdür. Demek ki $M' = \{r \in I : r \text{, derecesi şundan küçük bir polinom: } k\}$ alt modülünün $\mathcal{O}_{n - 1}$ üzerinde sonlu sayıda $R_1, \dots, R_s$ üreteci vardır. $g \in I$ olsun ve bölün: $g = qW + r$. O zaman $r = g - qW \in I$'dır, dolayısıyla $r \in M'$'dir. O hâlde $W, R_1, \dots, R_s$, $I$'yı üretir.

*Faktöriyel.* Artık $\mathcal{O}_n$ bir Noether tamlık bölgesidir. @prop:noeth-factorization-exists gereğince $0$'dan ve tersinir elemanlardan farklı her eleman, indirgenemez elemanların bir çarpımıdır. @prop:ufd-prime-criterion gereğince, indirgenemez bir $f$ elemanının asal olduğunu göstermeliyiz. Uygun doğrusal koordinatlarda, $u$ tersinir olmak üzere, $f = uW$'dir ve $W$ de indirgenemezdir. @lem:wprp-factors gereğince $W$, $\mathcal{O}_{n - 1}[z_n]$'de indirgenemezdir. @thm:pring-ufd gereğince bu halka bir tek türlü çarpanlama bölgesidir, dolayısıyla $W$ onun içinde asaldır. @lem:wprp-factors gereğince $W$, $\mathcal{O}_n$'de asaldır, $f$ de öyledir.
:::

::: corollary cor:wprp-dimension (Boyut ve düzenlilik) {lean="none: rests on thm:wprp-noetherian"}
$\mathcal{O}_n$ halkası, $n$ boyutlu bir [[regular-local-ring|düzenli yerel halkadır]] ve $z_1, \dots, z_n$ onun bir düzenli parametre sistemidir. Kesirler cismi içinde tam kapalıdır.
:::

::: proof
$0 \le j \le n$ olsun. $\mathcal{O}_n$'den son $n - j$ değişkenin filizlerinin halkası üzerine giden $f \mapsto f(0, \dots, 0, z_{j + 1}, \dots, z_n)$ dönüşümünün çekirdeği $(z_1, \dots, z_j)$'dir. Gerçekten de çekirdekteki bir serinin her terimi ilk $j$ değişkenden birini içerir ve terimleri @prop:wprp-ring ispatındaki gibi toplarız. Demek ki $(z_1, \dots, z_j)$ bir asal idealdir ve
$$ 0 \subset (z_1) \subset (z_1, z_2) \subset \dots \subset (z_1, \dots, z_n) = \mathfrak{m}_n $$
birbirinden farklı $n + 1$ asal idealin bir zinciridir. Demek ki $\dim \mathcal{O}_n \ge n$'dir. $\mathfrak{m}_n$ idealinin $n$ üreteci vardır, dolayısıyla @thm:kpit-height gereğince $\dim \mathcal{O}_n \le n$'dir. Bu, @def:rlr-regular-local ve @def:rlr-regular-parameters içindeki koşuldur. @prop:intx-ufd-normal gereğince bir tek türlü çarpanlama bölgesi tam kapalıdır.
:::

## İndirgenemez polinomlar ve indirgenemez filizler

Katsayıları $\mathbb{C}[z]$'de olan bir Weierstrass polinomu $\mathbb{C}[z, w]$'de indirgenemez olup yine de $\mathcal{O}_2$'de çarpanlarına ayrılabilir.

::: example ex:wprp-split ($w^2 = z^2 + z^3$ eğrisi)
$W = w^2 - z^2 - z^3$'ün çarpanlarının sayısı halkaya bağlıdır. $\mathbb{C}[z, w]$'de indirgenemezdir: bir çarpanlara ayrılış, bir $a(z)$ polinomu ve $a^2 = z^2(1 + z)$ ile $(w - a)(w + a)$ olurdu, ama $1 + z$ bir kare değildir. $\mathcal{O}_2$'de $1 + z$ filizinin $\sqrt{1 + z} = 1 + \frac{z}{2} - \cdots$ karekökü vardır ve şu geçerlidir:
$$ w^2 - z^2 - z^3 = \left( w - z\sqrt{1 + z} \right) \left( w + z\sqrt{1 + z} \right) . $$
@fig:wprp-split içindeki eğrinin $0$ yakınında iki dalı vardır: $w = \pm(z + \frac{z^2}{2} - \cdots)$. $z < 0$ için bunlar $(-1, 0)$ noktasında yeniden buluşur ve bir ilmek oluşturur. Bir filiz yalnızca kesişmeyi görür.
:::

::: figure fig:wprp-split {fig=n15-wprp-split width=0.9}
$w^2 = z^2 + z^3$'ün gerçek noktaları. Solda: eğrinin bütünü, kendisini $0$'da kesen bir eğridir. Sağda: $0$'ın çevresindeki küçük bir karede, teğetleri $w = z$ ve $w = -z$ olan iki pürüzsüz dal vardır.
:::

$w^2 - z^3$ filizi indirgenemezdir. Bir çarpanlara ayrılış $a^2 = z^3$ olan bir $a \in \mathcal{O}_1$ verirdi, ama bir karenin mertebesi çift sayıdır.

## Yakın noktalarda ortak çarpanlar

$0$ yakınında holomorf olan bir $f$ fonksiyonunun, $0$ yakınındaki her $c$ noktasında bir $f_c$ filizi vardır. $f_0$'ın hangi özellikleri $f_c$'ye geçer? Ortak çarpanı olmamak böyle bir özelliktir.

::: proposition prop:wprp-coprime (Aralarında asal filizler aralarında asal kalır) {lean="none: rests on thm:wprp-noetherian"}
$f$ ve $g$, $0 \in \mathbb{C}^n$ yakınında holomorf olsun ve $f_0$ ile $g_0$ filizlerinin $\mathcal{O}_n$'de tersinir elemanlardan başka ortak çarpanı olmasın. O zaman $0$'ın öyle bir $V$ komşuluğu vardır ki her $c \in V$ için $f_c$ ve $g_c$ filizlerinin $\mathcal{O}_{n, c}$'de tersinir elemanlardan başka ortak çarpanı yoktur.
:::

::: proof
$f_0 = 0$ ise $g_0$ tersinirdir ve $0$ yakınındaki $c$'ler için $g_c$ tersinirdir. Filizlerden biri tersinirse aynısı geçerlidir. Demek ki ikisi de sıfırdan farklı olsun ve ikisi de tersinir olmasın. Uygun doğrusal koordinatlarda ikisi de $z_n$'ye göre düzenlidir ve tersinir çarpan farkıyla $W_1$ ve $W_2$ Weierstrass polinomlarıdır. $K$, $R = \mathcal{O}_{n - 1}$'in kesirler cismi olsun.

*$z_n$ içermeyen bir denklem.* $W_1$ ve $W_2$'yi $R[z_n]$'nin indirgenemez elemanlarına ayırın. Baş katsayıların çarpımı 1'dir, dolayısıyla bütün çarpanları monik alabiliriz. @lem:wprp-factors gereğince bunlar Weierstrass polinomlarıdır ve @prop:pring-irreducible-over-fraction-field gereğince $K[z_n]$'de indirgenemezdir. $W_1$ ve $W_2$'nin $K[z_n]$'de ortak bir indirgenemez çarpanı olduğunu varsayalım. O zaman $W_1$'in bir çarpanı ile $W_2$'nin bir çarpanı $R[z_n]$'de $K$'nin bir elemanı farkıyla uyuşur ve ikisi de monik olduğundan eşittirler. Demek ki derecesi en az 1 olan bu Weierstrass polinomu $\mathcal{O}_n$'de ortak bir çarpandır. Bu, varsayımla çelişir. Demek ki $W_1$ ve $W_2$, $K[z_n]$'de aralarında asaldır ve $A, B \in K[z_n]$ ile $AW_1 + BW_2 = 1$'dir. Ortak bir paydayla çarparız:
$$ A_1W_1 + B_1W_2 = h , \qquad A_1, B_1 \in R[z_n], \quad 0 \ne h \in \mathcal{O}_{n - 1} . $$ {#eq:wprp-bezout}

*Yakın noktalar.* Üzerinde bütün fonksiyonlar holomorf olan, @eq:wprp-bezout geçerli olan ve $f$ ile $g$, $W_1$ ile $W_2$'nin sıfırsız fonksiyonlarla çarpımı olan bir $V = V' \times D$ polidiski seçin. $c = (c', c_n) \in V$ olsun ve $p \in \mathcal{O}_{n, c}$, $f_c$ ve $g_c$'nin $p(c) = 0$ olan ortak bir çarpanı olsun. @eq:wprp-bezout gereğince $p$, $\mathcal{O}_{n, c}$'de $h$'yi böler. $W_1$'i de böler. $W_1(c', \cdot)$ polinomu moniktir, dolayısıyla özdeş olarak $0$ değildir ve $p$, $c$'de $z_n$'ye göre, mertebesi $\ge 1$ olan düzenli bir filizdir. @lem:wprp-good gereğince $c'$ yakınındaki her $z'$ için $p(z', \cdot)$'nin $c_n$ yakınında bir sıfırı vardır. Demek ki $c'$ yakınındaki her $z'$ için $h(z') = 0$'dır. @thm:hsev-identity gereğince $V'$ üzerinde $h = 0$'dır ve bu bir çelişkidir.
:::

$h$ fonksiyonu $W_1$ ve $W_2$'nin [[resultant|resültantı]] olabilir. $w^2 - z$ ve $w - z$ için $h = z^2 - z$'dir. İki fonksiyonun ortak bir sıfırının olduğu $z = 0$ ve $z = 1$'de $0$'dır.

İndirgenemez filizlerin bu özelliği yoktur.

::: example ex:wprp-umbrella (Yakın noktalarda çarpanlarına ayrılan indirgenemez bir filiz)
$\mathbb{C}^3$'ün $(w, v, z)$ koordinatlarıyla $f = z^2 - wv^2$ olsun. Bu, $z$'ye göre bir Weierstrass polinomudur. $0$'da bir çarpanlara ayrılış, $a^2 = wv^2$ ile $(z - a)(z + a)$ olurdu, ama $wv^2$'nin mertebesi 3, yani tek sayıdır. Demek ki $f_0$ indirgenemezdir. $w_0 \ne 0$ ile $c = (w_0, 0, 0)$ noktasında holomorf bir $\sqrt{w}$ karekökü vardır ve $f_c = (z - v\sqrt{w})(z + v\sqrt{w})$'nin, tersinir olmayan iki çarpanı vardır. $0$'ın her komşuluğunda böyle noktalar vardır. $c$'deki iki çarpan aralarında asaldır.
:::

## Pürüzsüz filizler halkası

Teorem, fonksiyonların holomorf olmasını kullanır. $\mathcal{E}$, $\mathbb{R}$ üzerindeki $C^\infty$ sınıfından karmaşık değerli fonksiyonların $0$'daki filizlerinin halkası olsun. $f(x) - f(0) = x \int_0^1 f'(tx) \, dt$ eşitliğinden $\mathcal{E}$'nin, maksimal ideali $(x)$ olan bir yerel halka olduğunu görürüz. $J$, bütün mertebelerden türevleri $0$'da $0$ olan filizlerin ideali olsun. $J$, $x = 0$'daki değeri $0$ olmak üzere, $e^{-1/x^2}$'nin filizini içerir, dolayısıyla $J \ne 0$'dır. $f \in J$ ise, $g \in \mathcal{E}$ olmak üzere, $f = xg$'dir ve $g$'nin Taylor serisi de $0$'dır. Demek ki $J = xJ$'dir. $J$'nin sonlu sayıda üreteci olsaydı @thm:jrad-nakayama gereğince $J = 0$ olurdu. Demek ki $\mathcal{E}$ bir Noether halkası değildir.

::: check chk:wprp-noetherian
1. $w^2 - z^5$, $\mathcal{O}_2$'de indirgenemez midir? $w^2 - z^4$ öyle midir?
2. $\mathcal{O}_1$'deki bir filizin neden, tersinir çarpan farkıyla, yalnızca bir indirgenemez çarpanı olabilir?
:::
