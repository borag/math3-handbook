---
title: "Bir çarpanlara ayrılışı yükseltmek"
source: content/T5-local-fields/03-hensels-lemma/02-lhen-factorization.md
source_hash: "7a4edbec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir polinomun bir $a$ kökü bir $x - a$ çarpanıdır. Demek ki çarpanlar üzerine bir lemma, kökler üzerine lemmayı içerir. $5$ modülünde hiç kökü olmayan bir polinomla deneyelim.

::: example ex:lhen-quartic (5'in kuvvetleri modülünde dördüncü dereceden bir polinom)
$\mathbb{Z}_5$ üzerinde $f(x) = x^4 + 1$ olsun. $5$ modülündeki kareler $0, 1, 4$'tür ve $f(x) \equiv (x^2 + 2)(x^2 + 3)$'tür. Çarpanlar aralarında asaldır. $25$ modülünde bir çarpanlara ayrılış arıyor ve şunları koyuyoruz:
$$ g = x^2 + 2 + 5s , \qquad h = x^2 + 3 + 5t . $$
O zaman $gh \equiv x^4 + 5(1 + s + t)x^2 + 6 + 5(3s + 2t) \pmod{25}$ olur. Bu, ancak ve ancak $s + t \equiv -1$ ve $3s + 2t \equiv -1 \pmod 5$ ise $x^4 + 1$'dir. Çözüm $s = 1$, $t = 3$'tür, dolayısıyla şu geçerlidir:
$$ x^4 + 1 \equiv (x^2 + 7)(x^2 + 18) \pmod{25} . $$
İki koşul doğrusaldır ve sistemin determinantı $5$ modülünde $0$ değildir. Çarpanların aralarında asal olması burada gereklidir. Sonraki adım aynı sistemi başka bir sağ tarafla kullanır. Sonsuza dek sürdürerek $x^4 + 1 = (x^2 + i)(x^2 - i)$ elde ederiz; burada $-1$'in karekökü şudur:
$$ i = 2 + 1 \cdot 5 + 2 \cdot 5^2 + 1 \cdot 5^3 + 3 \cdot 5^4 + \cdots \in \mathbb{Z}_5 . $$ {#eq:lhen-i}
@fig:lhen-lift içindeki tablo her adımdan sonraki basamakları gösterir.
:::

::: figure fig:lhen-lift {fig=t5-lhen-lift width=0.9}
$x^4 + 1$'in $\mathbb{Z}_5$ üzerindeki iki çarpanının sabit terimleri, her adımdan sonra $5$ tabanındaki basamaklarıyla. Bir adım her çarpanda bir basamak daha belirler ve ondan önceki basamaklara dokunmaz.
:::

$K$'nin değer grubu yoğunsa ne bir yerel üreteç ne de bir sonraki basamak vardır. Aşağıdaki ispat, $\pi$ yerine ilk hatanın bir katsayısını kullanır. Bu düşünce, değer grubunun ayrık olmasını gereksiz kılar.

::: theorem thm:lhen-factorization (Çarpanlara ayırma için Hensel lemması) {lean="none: Mathlib has Hensel's lemma for roots, but not for factorizations"}
$K$ tam olsun ve $\bar f \neq 0$ olmak üzere $f \in \mathcal{O}[x]$ olsun. Aralarında asal $g_1, h_1$ polinomlarıyla $k[x]$'te $\bar f = g_1h_1$ olsun. O zaman şunları sağlayan $g, h \in \mathcal{O}[x]$ vardır:
$$ f = gh , \qquad \bar g = g_1 , \qquad \bar h = h_1 , \qquad \deg g = \deg g_1 . $$ {#eq:lhen-factorization}
$g_1$ monikse $g$'nin monik olduğu tam olarak bir böyle çift vardır.
:::

Buna **çarpanlara ayırma için Hensel lemması** (Hensel's lemma for factorizations) denir. $h$'nin derecesi $\deg f - \deg g$'dir ve $\deg h_1$'den büyük olabilir. İki çarpanın da derecesini korumasını isteyemeyiz, çünkü $\bar f$'nin derecesi $f$'ninkinden küçük olabilir.

::: proof
*Plan.* Herhangi $g_0, h_0$ yükseltmeleriyle başlıyor ve yaptığımız iki hatanın en büyük katsayısına $c$ diyoruz. Sonra çarpanları $c^2, c^3, \dots$ modülünde iyileştiriyoruz. Her adım $c$ modülünde tek bir doğrusal denklem çözer. Biriciklik, aşağıdaki @cor:lhen-unique-factors sonucudur.

*Başlangıç.* $m = \deg g_1$ ve $d = \deg f$ olsun. $g_1$'in başkatsayısını $h_1$'e taşıyor ve $g_1$'in monik olduğunu varsayıyoruz. Sonunda onun bir yükseltmesi geri taşınır. O zaman $\deg h_1 = \deg \bar f - m \leq d - m$ olur. $g_0$ monik ve derecesi $m$, ayrıca $\deg h_0 \leq d - m$ olacak biçimde, indirgemeleri $g_1$ ve $h_1$ olan $g_0, h_0 \in \mathcal{O}[x]$ seçin. $g_1$ ve $h_1$ aralarında asal olduğundan $\bar ag_1 + \bar bh_1 = 1$ olan $a, b \in \mathcal{O}[x]$ vardır. Şu polinomların katsayıları
$$ f - g_0h_0 \qquad \text{ve} \qquad ag_0 + bh_0 - 1 $$ {#eq:lhen-errors}
$\mathfrak{m}$'dedir. $c$, bunların mutlak değeri en büyük olanlarından biri olsun. $c = 0$ ise $f = g_0h_0$'dır ve ispat biter. Aksi hâlde $0 < \lvert c \rvert < 1$'dir. Polinomlar için $c^n$ modülünde bir denklik, farkın bütün katsayılarının $c^n\mathcal{O}$'da olması demektir. Demek ki $f \equiv g_0h_0$ ve $ag_0 + bh_0 \equiv 1 \pmod c$'dir.

*Tek bir adım.* $n \geq 1$ olsun ve $g, h$, $f \equiv gh \pmod{c^n}$, $g \equiv g_0$ ve $h \equiv h_0 \pmod c$ koşullarını sağlasın; burada $g$ monik, derecesi $m$ ve $\deg h \leq d - m$ olsun. $g + c^nu$ ve $h + c^nw$, $c^{n + 1}$ modülünde doğru olacak biçimde, $\deg u < m$ ve $\deg w \leq d - m$ olan $u, w \in \mathcal{O}[x]$ arıyoruz. $r \in \mathcal{O}[x]$ ve $\deg r \leq d$ ile $f - gh = c^nr$ yazın. Şu geçerlidir:
$$ f - (g + c^nu)(h + c^nw) = c^n(r - gw - hu) - c^{2n}uw , $$
dolayısıyla $g_0w + h_0u \equiv r \pmod c$ olması yeterlidir.

$1 \equiv ag_0 + bh_0$ denkliğini $r$ ile çarpıyor ve $br$'yi monik $g_0$ polinomuna bölüyoruz. Bu, $\deg u < m$ ile $br = sg_0 + u$ ve şunu verir:
$$ r \equiv arg_0 + brh_0 = (ar + sh_0)g_0 + uh_0 \pmod c . $$ {#eq:lhen-step}
$w$, $ar + sh_0$ polinomunun, katsayıları $c\mathcal{O}$'da olan terimleri atılmış hâli olsun. O zaman $g_0w + h_0u \equiv r \pmod c$ olur. $r - h_0u$ polinomunun derecesi en çok $d$'dir. $g_0$ monik olduğundan $g_0w$'nin başkatsayısı $w$'ninkiyle aynıdır ve bu $c\mathcal{O}$'da değildir. Demek ki $\deg w \leq d - m$'dir.

*Limit.* $g_0, h_0$ ile başlıyor ve adımı $n = 1, 2, \dots$ için yineliyoruz. $n$-inci adımdan sonraki çarpanlar öncekilerden $c^n$'nin bir katı kadar farklıdır. Dereceler sınırlıdır, $\lvert c \rvert^n \to 0$'dır ve $K$ tamdır, dolayısıyla katsayılar yakınsar. $\mathcal{O}$ halkası $K$'de kapalıdır. $g, h \in \mathcal{O}[x]$ limitleri bütün $n$'ler için $f \equiv gh \pmod{c^n}$ koşulunu sağlar, dolayısıyla $f = gh$'dir. İndirgemeleri $g_1, h_1$'dir ve $g$ moniktir, derecesi $m$'dir.
:::

Ayrık bir değer grubu için $c = \pi$ de alabiliriz. Yoğun bir değer grubu için en büyük bir $\lvert c \rvert < 1$ yoktur, ama iki polinomun yalnızca sonlu sayıda katsayısı vardır ve bu yeterlidir.

## Aralarında asal çarpanlar

Teoremdeki çarpanlar $K$ üzerinde aralarında asal olmaktan fazlasını sağlar. $\mathcal{O}[x]$'in birim idealini üretirler. Bunun için [[resultant|resültant]] gerekir. $g$, bir $A$ halkası üzerinde derecesi $m$ olan monik bir polinomsa $A[x]/(g)$, tabanı $1, x, \dots, x^{m - 1}$ olan bir serbest $A$-modüldür. Şöyle tanımlıyoruz:
$$ \operatorname{Res}(g, h) = \det\bigl( A[x]/(g) \to A[x]/(g) , \; r \mapsto hr \bigr) . $$ {#eq:lhen-resultant}
$A = K$ ve bir cebirsel kapanış üzerinde $g = \prod(x - \alpha_i)$ için bu, $\prod h(\alpha_i)$'dir, çünkü $h(\alpha_i)$'ler, katlılıklarıyla birlikte, dönüşümün özdeğerleridir. Demek ki @def:splf-resultant ile uyuşur. $m = 0$ için determinant $1$'dir.

::: lemma lem:lhen-coprime (Aralarında asal indirgemeler) {lean="none: Mathlib has the resultant, but not its link with coprime reductions over a local ring"}
$A$, maksimal ideali $\mathfrak{m}$ ve kalan sınıfı cismi $k$ olan bir değişmeli yerel halka olsun. $g$ monik olmak üzere $g, h \in A[x]$ olsun. $\bar g, \bar h$ indirgemeleri ancak ve ancak $\operatorname{Res}(g, h)$, $A$'nın bir birimiyse $k[x]$'te aralarında asaldır. Bu durumda $ag + bh = 1$ olan $a, b \in A[x]$ vardır.
:::

::: proof
$\operatorname{Res}(g, h)$'nin indirgemesi $\operatorname{Res}(\bar g, \bar h)$'dir. Bu, ancak ve ancak $\bar h$ ile çarpma $k[x]/(\bar g)$ üzerinde birebir örtense, yani $\bar h$, $\bar g$ modülünde bir birimse $0$ değildir. $A$'nın bir elemanı ancak ve ancak indirgemesi $0$ değilse bir birimdir. Determinant bir birimse $A[x]/(g)$ üzerinde $h$ ile çarpma birebir örtendir, dolayısıyla bu halkada bir $b$ için $bh = 1$'dir.
:::

::: corollary cor:lhen-unique-factors (Yalnız bir yükseltme) {lean="none: the proof needs the lemma on coprime reductions, which this library has not stated yet"}
$A$ bir değişmeli yerel halka olsun ve $g, g'$ monik olmak üzere $A[x]$'te $f = gh = g'h'$ olsun. $\bar g = \bar g'$ ve $\bar h = \bar h'$ ise ve $\bar g, \bar h$ aralarında asalsa $g = g'$ ve $h = h'$ olur.
:::

::: proof
$\bar g$ ve $\bar h'$ polinomları aralarında asaldır. @lem:lhen-coprime gereğince $ag + bh' = 1$ olan $a, b$ vardır. Demek ki $g' = ag g' + bh'g' = g(ag' + bh)$ olur. Monik $g$ ve $g'$ polinomlarının dereceleri aynıdır, dolayısıyla $g = g'$'dür. O zaman $g$ monik olmak üzere $g(h - h') = 0$ olur ve $h = h'$'dür.
:::

Bu, @thm:lhen-factorization teoreminin ispatını bitirir. Sonuç tamlık gerektirmez ve $\mathcal{O}/\pi^n$ halkaları için de geçerlidir. Demek ki @fig:lhen-lift içindeki basamaklar zorunludur: $x^4 + 1$'in $5^n$ modülünde, indirgemeleri verilen monik çarpanlara yalnız bir ayrılışı vardır.

::: example ex:lhen-cubic-first (Kübik polinom için ilk adım)
@eq:lhen-cubic içindeki $P(x)$ polinomunun $\mathbb{Z}_2$ üzerindeki indirgemesi, çarpanları aralarında asal olan $x^2 \cdot (x + 1)$'dir. Demek ki $\xi \equiv 1 \pmod 2$ ve monik bir $Q(x) \equiv x^2$ ile $P(x) = Q(x)(x - \xi)$ olur. @eq:lhen-cubic-split ve $\mathbb{Z}/8$'e uygulanan @cor:lhen-unique-factors gereğince şu geçerlidir:
$$ Q(x) \equiv x(x + 2) , \qquad \xi \equiv 1 \pmod 8 . $$ {#eq:lhen-cubic-q}
Daha çok adım $Q(x) \equiv x^2 + 170x + 56$ ve $\xi \equiv 169 \pmod{256}$ verir. Teorem $Q(x)$'in çarpanları hakkında hiçbir şey söylemez, çünkü $x^2$, sabit olmayan aralarında asal polinomların bir çarpımı değildir. $Q(x)$'in iki kökü için @sec:lhen-several gerekir.
:::

::: pitfall pit:lhen-degree (Öteki çarpan büyüyebilir)
$\mathbb{Z}_5$ üzerinde $f(x) = 5x^2 + x + 1$ olsun. İndirgeme, derecesi $1$ olan $x + 1$'dir. $g_1 = x + 1$ ve $h_1 = 1$ ile teorem, $g$ monik ve derecesi $1$ olmak üzere $f = gh$ verir. $h$ çarpanının indirgemesi $1$'dir, ama derecesi $1$ ve başkatsayısı $5$'tir. Demek ki $f(x)$'in $\mathbb{Z}_5$'te yalnız bir kökü vardır ve ötekinin mutlak değeri $5$'tir. $\deg h = \deg h_1$ isterseniz böyle bir çarpanlara ayrılış yoktur.
:::

::: check chk:lhen-factorization
1. @ex:lhen-quartic örneğini sürdürün: $x^4 + 1$'in $125$ modülündeki çarpanlara ayrılışını bulun.
2. @thm:lhen-factorization, $\mathbb{Z}_5$ üzerinde $f(x) = x^2 - 6$ için ve $x^2 - 5$ için hangi çarpanlara ayrılışları verir?
3. $g_1$ bir sabitse teorem ne söyler?
:::
