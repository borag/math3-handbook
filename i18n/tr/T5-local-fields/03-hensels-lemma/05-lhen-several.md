---
title: "Birkaç bilinmeyen"
source: content/T5-local-fields/03-hensels-lemma/05-lhen-several.md
source_hash: "7f024ec4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Newton yöntemi bir denklem sistemi için de işe yarar. Türev bir matrise dönüşür ve onun determinantı $f'(a)$'nın yerini alır. Bir $z = (z_1, \dots, z_n) \in K^n$ vektörünün normu $\lVert z \rVert = \max \lvert z_i \rvert$'dir.

::: theorem thm:lhen-several (Birkaç bilinmeyenli Hensel lemması) {lean="none: Mathlib has Hensel's lemma only for one unknown"}
$K$ tam olsun ve $F = (f_1, \dots, f_n)$, $\mathcal{O}[x_1, \dots, x_n]$'de polinomlar olsun. $M(x)$, $\partial f_i/\partial x_j$ türevlerinin matrisi ve $J(x) = \det M(x)$ olsun. $a \in \mathcal{O}^n$ için şu geçerli olsun:
$$ \lVert F(a) \rVert < \lvert J(a) \rvert^2 . $$ {#eq:lhen-several}
O zaman $F(\xi) = 0$ ve $\lVert \xi - a \rVert < \lvert J(a) \rvert$ olan tam olarak bir $\xi \in \mathcal{O}^n$ vardır. Bu nokta şunları sağlar:
$$ \lVert \xi - a \rVert \leq \frac{\lVert F(a) \rVert}{\lvert J(a) \rvert} , \qquad \lvert J(\xi) \rvert = \lvert J(a) \rvert . $$ {#eq:lhen-several-distance}
:::

::: proof
*Plan.* $h = -M(a)^{-1}F(a)$ Newton adımını atıyor ve $\lVert F \rVert$ çok daha küçük olurken $\lvert J \rvert$'nin değişmediğini gösteriyoruz. Sonra limiti alıyoruz.

*İki kestirim.* $\delta = \lvert J(a) \rvert$ koyun, dolayısıyla $0 < \delta \leq 1$'dir. $x, h \in \mathcal{O}^n$ için $h$'nin kuvvetlerine göre açıyor ve şunu elde ediyoruz:
$$ F(x + h) = F(x) + M(x)h + R , \qquad \lVert R \rVert \leq \lVert h \rVert^2 , $$ {#eq:lhen-several-taylor}
çünkü $R$'nin katsayıları $\mathcal{O}$'dadır ve her terimin $h$'ye göre derecesi en az $2$'dir. Aynı biçimde $\lvert J(x + h) - J(x) \rvert \leq \lVert h \rVert$ olur. $M^*(x)$ ek matris olsun, dolayısıyla $M^*(x)M(x) = J(x)I$'dır. Elemanları $\mathcal{O}$'dadır. $J(x) \neq 0$ ise her $z \in K^n$ için şu geçerlidir:
$$ \lVert M(x)^{-1}z \rVert = \lVert J(x)^{-1}M^*(x)z \rVert \leq \lvert J(x) \rvert^{-1}\lVert z \rVert . $$ {#eq:lhen-several-inverse}

*Tek bir adım.* $t = \lVert F(a) \rVert/\delta^2 < 1$ ve $h = -M(a)^{-1}F(a)$ koyun. @eq:lhen-several-inverse gereğince $\lVert h \rVert \leq t\delta < \delta$'dır. Demek ki $a' = a + h$, $\mathcal{O}^n$'dedir ve $\lvert J(a') \rvert = \delta$'dır. @eq:lhen-several-taylor gereğince $F(a') = R$'dir, dolayısıyla $\lVert F(a') \rVert \leq t^2\delta^2$ olur. Demek ki $a'$, aynı $\delta$ ile ve $t$ yerine $t^2$ ya da daha küçüğüyle @eq:lhen-several koşulunu sağlar.

*Limit.* Adımı yineliyor ve $\lVert a_{i + 1} - a_i \rVert \leq \delta t^{2^i}$ ve $\lVert F(a_i) \rVert \leq \delta^2t^{2^i}$ olan bir $a_0 = a, a_1, a_2, \dots$ dizisi elde ediyoruz. Bu, her koordinatta bir Cauchy dizisidir. $\xi \in \mathcal{O}^n$ limiti $F(\xi) = 0$ ve $\lVert \xi - a \rVert \leq \delta t = \lVert F(a) \rVert/\delta$ koşullarını sağlar. Bu, $\delta$'dan küçük olduğundan $\lvert J(\xi) \rvert = \delta$'dır.

*Yalnız bir sıfır.* $\xi$ ve $\xi + h$, $a$'ya uzaklığı $\delta$'dan küçük olan sıfırlar olsun. O zaman $\lVert h \rVert < \delta$ ve $\lvert J(\xi) \rvert = \delta$'dır. $\xi$'deki @eq:lhen-several-taylor gereğince $M(\xi)h = -R$'dir ve @eq:lhen-several-inverse gereğince şu geçerlidir:
$$ \lVert h \rVert \leq \delta^{-1}\lVert R \rVert \leq \delta^{-1}\lVert h \rVert^2 . $$
$h \neq 0$ ise bu, $\delta \leq \lVert h \rVert$ verir, bu ise bir çelişkidir.
:::

$n = 1$ için bu, @prop:lhen-newton önermesidir; şu farkla ki orada uzaklık kesin olarak bilinir. Birkaç bilinmeyenle uzaklık için yalnızca bir üst sınırımız vardır. $J(a)$ bir birimse varsayım, $a$'nın $\mathfrak{m}$ modülünde, matrisi tersinir olan bir sıfır olduğunu söyler ve bu sıfır tek bir biçimde yükselir.

## Maksimal ideal modülünde aralarında asal olmayan çarpanlar

Bir $f = gh$ çarpanlara ayrılışı, $g$ ve $h$'nin katsayılarının bir denklem sistemidir. Ona hangi determinant karşılık gelir?

::: corollary cor:lhen-resultant (Resültantla yükseltme) {lean="none: the proof needs Hensel's lemma in several unknowns, which Mathlib does not have"}
$K$ tam olsun ve $g_0$ monik ve $\deg(f - g_0h_0) < \deg f$ olmak üzere $f, g_0, h_0 \in \mathcal{O}[x]$ olsun. Şunun geçerli olduğunu varsayalım:
$$ \lVert f - g_0h_0 \rVert < \lvert \operatorname{Res}(g_0, h_0) \rvert^2 . $$ {#eq:lhen-resultant-condition}
O zaman $f = gh$ olan $g, h \in \mathcal{O}[x]$ vardır; burada $g$ moniktir ve derecesi $g_0$'ınkidir, $\deg h = \deg h_0$'dır ve şu geçerlidir:
$$ \lVert g - g_0 \rVert , \ \lVert h - h_0 \rVert \ \leq \ \frac{\lVert f - g_0h_0 \rVert}{\lvert \operatorname{Res}(g_0, h_0) \rvert} . $$ {#eq:lhen-resultant-distance}
:::

::: proof
$d = \deg f$ ve $m = \deg g_0$ olsun. Derece üzerine varsayım, $\deg h_0 = d - m$ olduğunu ve $h_0$'ın başkatsayısının $f$'ninki olduğunu söyler. $\deg u < m$ ve $\deg w < d - m$ ile $g = g_0 + u$ ve $h = h_0 + w$ arıyoruz. O zaman $u$ ve $w$'nin $d$ katsayısı bilinmeyenlerdir. $f - gh$'deki $x^d$'nin katsayısı her durumda $0$'dır ve öteki $d$ katsayı denklemlerdir.

$gh$'nin $u = w = 0$ noktasında $u$ ve $w$'ye göre doğrusal kısmı $(u, w) \mapsto g_0w + h_0u$'dur. Bunun determinantını derecesi $d$'den küçük polinomlar üzerinde hesaplıyoruz. $g_0$ monik olduğundan $j < d - m$ olan $g_0x^j$ ve $i < m$ olan $x^i$ polinomları $\mathcal{O}$ üzerinde bir tabandır. Alışılmış $1, x, \dots, x^{d - 1}$ tabanından geçişin determinantı $\pm1$'dir. Bu tabanda $w \mapsto g_0w$ kısmı birim dönüşümdür. $u \mapsto h_0u$ kısmı, $g_0$'ın katları modülünde, $\mathcal{O}[x]/(g_0)$ üzerinde $h_0$ ile çarpmadır. Demek ki @eq:lhen-resultant gereğince determinant $\pm\operatorname{Res}(g_0, h_0)$'dır. Şimdi @thm:lhen-several iddiayı verir.
:::

$\operatorname{Res}(g_0, h_0)$ bir birimse yine aralarında asal indirgemeler durumundayız. $g_0 = x - a$ için $h_0$, $f(x) = (x - a)h_0(x) + f(a)$'daki bölüm polinomu olsun. O zaman $\operatorname{Res}(g_0, h_0) = h_0(a) = f'(a)$ olur ve @eq:lhen-resultant-condition Newton'ın koşuludur. Demek ki $m = 1$ için sonuç, @prop:lhen-newton önermesindeki kökün varlığını verir.

::: example ex:lhen-cubic-second (Saklı iki kök)
@ex:lhen-cubic-first örneğini bitiriyoruz. $Q(x)$ çarpanı $Q(x) \equiv x(x + 2) \pmod 8$ koşulunu sağlar. $g_0 = x$ ve $h_0 = x + 2$ alın. O zaman $\operatorname{Res}(x, x + 2) = 2$'dir ve şu geçerlidir:
$$ \lVert Q(x) - x(x + 2) \rVert \leq \tfrac18 < \tfrac14 = \lvert 2 \rvert_2^2 . $$
Demek ki $\alpha, \beta \in \mathbb{Z}_2$ ile $Q(x) = (x - \alpha)(x - \beta)$ olur. Çarpanların $x$ ve $x + 2$'ye uzaklığı en çok $\frac18 : \frac12 = \frac14$'tür, dolayısıyla $\alpha \equiv 0$ ve $\beta \equiv 2 \pmod 4$ olur. Bunlar $256$ modülünde $44$ ve $42$ kökleridir.

Doğrudan @eq:lhen-cubic-split eşitliğinden de başlayabiliriz. $g_0 = x$ ve $h_0 = (x - 1)(x + 2)$ için resültant $h_0(0) = -2$ ve hata $8$'dir. $g_0 = x + 2$ ve $h_0 = x(x - 1)$ için resültant $h_0(-2) = 6$'dır. $g_0 = x - 1$ ve $h_0 = x(x + 2)$ için $h_0(1) = 3$'tür. Üç durumda da hata yeterince küçüktür.
:::

::: example ex:lhen-double-factor (Koşulun dışarıda bıraktıkları)
$\mathbb{Z}_5$ üzerinde $f(x) = x^2 - 5$ ve $g_0 = h_0 = x$ olsun. Hata $5$ ve resültant $0$'dır, dolayısıyla sonuç bir şey söylemez. Söylememelidir de, çünkü $f(x)$ indirgenemezdir. $\mathbb{Z}_2$ üzerinde $f(x) = x^2 - 12$ için $g_0 = x - 2$ ve $h_0 = x + 2$ alın. Hata $8$ ve resültant $4$'tür ve $\frac18$, $\frac1{16}$'dan küçük değildir. Gerçekten, $12 = 4 \cdot 3$, $\mathbb{Q}_2$'de bir kare değildir. $x^2 - 68$ için hata $64$'tür ve $\frac1{64} < \frac1{16}$'dır. Demek ki $68 = 4 \cdot 17$ bir karedir.
:::

::: pitfall pit:lhen-more-unknowns (Denklemlerden çok bilinmeyen)
@thm:lhen-several, bilinmeyen sayısı kadar denklem gerektirir. Denklemler daha azsa önce öteki bilinmeyenler için $\mathcal{O}$'da değerler seçin. Sonra türevler matrisinin, determinantı yeterince büyük olan bir kare kısmını kullanın. Bilinmeyenlerden çok denklem varsa hiçbir seçim işe yaramaz. $x = 0$ ve $x = p^m$ denklemlerinin $p^m$ modülünde ortak bir sıfırı vardır, $\mathbb{Z}_p$'de ise hiç yoktur.
:::

::: check chk:lhen-several
1. $x^2 + y^2 = 5$, $xy = 7$ sisteminin $\mathbb{Z}_5^2$'de $x \equiv 1$ ve $y \equiv 2 \pmod 5$ olan tam olarak bir çözümü olduğunu gösterin.
2. $\operatorname{Res}(x^2 + 2, x^2 + 3)$'ü hesaplayın. Bu, @ex:lhen-quartic hakkında ne söyler?
3. Hangi $c \in \mathbb{Z}_2$ için @cor:lhen-resultant, $g_0 = x - 1$ ve $h_0 = x + 1$ ile, $x^2 - 1 - c$'nin $\mathbb{Q}_2$ üzerinde çarpanlara ayrıldığını gösterir?
:::
