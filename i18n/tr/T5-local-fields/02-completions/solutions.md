---
title: "Çözümler"
source: content/T5-local-fields/02-completions/solutions.md
source_hash: "0b692f73"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lcmp-opening
1. $y_4 = 1 + 4t + 6t^2 + 4t^3$ olsun. $y_4^2$'deki $t^4$'ün katsayısı $\mathbb{F}_7$'de $2 \cdot 4 \cdot 4 + 6 \cdot 6 = 68 = 5$'tir. Demek ki $2s = -5 = 2$ ve $s = 1$ olur.
2. $(1 + t)^4$'ün karesi $(1 + t)^8 = (1 + t)(1 + t)^7 = (1 + t)(1 + t^7)$'dir, çünkü karakteristik 7'de yedinci kuvvet toplamsaldır. Bu, $t^7$ modülünde $1 + t$'dir. $(1 + t)^4$'ün katsayıları $1, 4, 6, 4, 1$ ve sonra $t^6$'ya kadar $0, 0$'dır. Kuralın her adımının tam olarak bir çözümü vardır. Demek ki bunlar $\sqrt{1 + t}$'nin ilk yedi katsayısıdır.
3. Daha ilk adımda. Bilinmeyen $s$, $2s$ biçiminde geçer ve $\mathbb{F}_2$'de $2 = 0$'dır. Denklem, $c$ hatanın katsayısı olmak üzere, $0 = c$'dir. $1 + t$ için bu $0 = 1$'dir ve çözümü yoktur. Genel olarak $\mathbb{F}_2[[t]]$'deki bir kare $t$'nin yalnızca çift kuvvetlerini içerir.
:::

::: answer chk:lcmp-completion
1. $\lvert 50 \rvert = \frac{1}{25}$ ve $\lvert x - 50 \rvert < \lvert 50 \rvert$'dir. Demek ki $\lvert x \rvert = \frac{1}{25}$ olur.
2. $c = 9$ ile @prop:lcmp-invariants gereğince halka $\mathbb{Z}_3/9\mathbb{Z}_3$'e izomorftur. Dokuz elemanı vardır, bunlar $0, 1, \ldots, 8$'in sınıflarıdır.
3. Evet. $L$ tamlama olsun. $\mathbb{Q}$'nun $L$'deki kapanışı, @prop:lcmp-extension gereğince $\mathbb{Q}_7$'dir. $x^2 - 2$ polinomunun $\mathbb{Q}_7$'de iki kökü vardır, dolayısıyla $\sqrt 2 \in L$ kökü bunlardan biridir. Demek ki $\mathbb{Q}(\sqrt 2) \subseteq \mathbb{Q}_7$'dir ve $\mathbb{Q}_7$ tamdır, dolayısıyla $L$'de kapalıdır. $L$'nin yoğun bir alt cismini içerir, dolayısıyla $L = \mathbb{Q}_7$ olur.
:::

::: answer chk:lcmp-series
1. Toplam $\frac{1}{1 - 5} = -\frac14$'tür ve basamaklar $1, 1, 1, 1$'dir.
2. Evet. $a_0 = 1$, $a_1 = 2$ ve öteki bütün terimleri 0 alın. Toplam 3'tür. Toplamın mutlak değeri için formül, en büyük terimin yalnızca bir kez geçmesini gerektirir.
3. @cor:lcmp-product sonucunu $a_n = b_n = x^n$ ile kullanın. İç toplamın $n + 1$ tane $x^n$ terimi vardır, dolayısıyla sağ taraf $\sum_{n \geq 0} (n + 1)x^n$'dir. Sol taraf, @eq:lcmp-geometric gereğince $\frac{1}{(1 - x)^2}$'dir.
:::

::: answer chk:lcmp-expansion
1. $S = \{0, 1, 2, 3, 4\}$ için ilk basamak 3'tür ve $x_1 = \frac15(-2 - 3) = -1$'dir. $-1$'in basamağı 4'tür ve bir sonraki eleman yine $\frac15(-1 - 4) = -1$'dir. Demek ki basamaklar $3, 4, 4, 4, \ldots$'dir. $S = \{-2, -1, 0, 1, 2\}$ için $-2, 0, 0, \ldots$'dir.
2. $S = \{1, 2, 3, 4, 5\}$'te 0 sınıfının temsilcisi 5'tir. 5 elemanı $1 \cdot 5 + 0$'dır ve $0 = 5 + 4 \cdot 5 + 4 \cdot 5^2 + \cdots$'dır. Demek ki 5'in $m = 1$ olan $1 \cdot 5 + 5 \cdot 5^2 + 4 \cdot 5^3 + 4 \cdot 5^4 + \cdots$ açılımı vardır. $m = 0$ olan bir başka açılımı daha vardır: $5 + 5 \cdot 5 + 4 \cdot 5^2 + 4 \cdot 5^3 + \cdots$. İki açılım aynı elemana aittir ve $m$, $x$ tarafından belirlenmez.
3. $t^3 = t \cdot t^2 = t(P - 1) = -t + tP$'dir. Basamaklar $2t$, $t$ ve ondan sonra 0'dır.
:::

::: answer chk:lcmp-laurent
1. 0'da: $\frac{1}{t(t - 1)} = -\frac1t \cdot \frac{1}{1 - t} = -\sum_{i \geq -1} t^i$. Sonsuzda $u = \frac1t$ koyun. O zaman $\frac{1}{t^2(1 - u)} = \frac{u^2}{1 - u} = u^2 + u^3 + u^4 + \cdots$ olur.
2. Hayır. Dizide sonsuz sayıda 1 vardır ve aralarındaki boşluklar $1, 3, 5, 7, \ldots$'dir. Bir konumdan sonra periyodik olan bir dizide boşluklar sınırlıdır. @prop:lcmp-rational gereğince seri $\mathbb{F}_2(t)$'de değildir.
3. $\mathbb{F}_3$'te katsayılar $1, -1, 1, -1, \ldots$'dir. Demek ki eleman $\frac{1}{1 + t}$'dir.
:::

::: answer chk:lcmp-local-fields
1. Birincisi yerel kompakttır, çünkü $\mathbb{F}_5((\frac1t))$'dir. İkincisi $\mathbb{Q}((t))$'dir. Kalan sınıfı cismi olan $\mathbb{Q}$ sonsuzdur, dolayısıyla yerel kompakt değildir. Üçüncüsü tam değildir: $\mathbb{F}_5((t))$'de yoğundur ve ona eşit değildir. Demek ki yerel kompakt değildir.
2. $\lvert a \rvert \leq r$ olan $a \neq 0$'ın seçiminde. Aşikâr mutlak değer ve $r < 1$ için böyle bir $a$ yoktur.
3. $\lvert 50 \rvert_K = \frac{1}{25}$'tir. $t^3 - t = -t(1 - t^2)$ olduğundan ve $1 - t^2$ bir birim olduğundan $\lvert t^3 - t \rvert_K = \lvert t \rvert_K = \frac13$ olur.
:::

::: answer chk:lcmp-units
1. $\frac{18}{25} = 3^2 \cdot \frac{2}{25} = (-3)^2 \cdot \frac{2}{25}$'tir. Üs çift olduğundan birim ikisi için de aynıdır.
2. İndeks, $k^\times$'in eleman sayısı olan $q - 1$'dir. $U_K \to k^\times$ indirgemesi örtendir ve çekirdeği $U_K^{(1)}$'dir.
3. Kapalıdır: $\mathbb{Q}_5^\times$'i örten $5^nU_K$ açık kümelerinin her biri, grubun tam olarak bir elemanını içerir. Açık değildir, çünkü hiçbir $U_K^{(n)}$'yi içermez.
:::

::: answer chk:lcmp-global
1. $a = \sqrt[3]{2}$ olsun. O zaman $\lvert a \rvert^3 = \lvert 2 \rvert$'dir ve $\lvert 2 \rvert$, $\mathbb{Q}$'nun değer grubunu üretir. Demek ki $\lvert a \rvert$'nın sınıfının değer gruplarının bölüm grubundaki mertebesi 3'tür ve $e$, 3'e bölünür. $ef \leq 3$ ile $e = 3$ ve $f = 1$ elde ederiz.
2. $\mathbb{Q}$'nun sonlu bir genişlemesi değildir, çünkü $t$, $\mathbb{Q}$ üzerinde cebirsel değildir. Karakteristiği 0'dır, dolayısıyla $\mathbb{F}_q(t)$'nin bir genişlemesi değildir. $t$'deki tamlama $\mathbb{Q}((t))$'dir ve kalan sınıfı cismi sonsuzdur.
3. $K$'nin mutlak değeri de aşikârdır. Her iki değer grubu da $\{1\}$'dir, dolayısıyla $e = 1$ olur. Kalan sınıfı cisimleri $L$ ve $K$'dir, dolayısıyla $f = n$ olur.
:::

::: answer chk:lcmp-computing
1. $7 \equiv 1 \pmod 3$ olduğundan $w = 1$ ile başlarız. $n = 2$ için $1 \cdot (2 - 7) = -5 \equiv 4 \pmod 9$ elde ederiz. $n = 4$ için $4(2 - 28) = -104 \equiv 58 \pmod{81}$ elde ederiz. Kontrol: $7 \cdot 58 = 406 = 1 + 5 \cdot 81$. 58'in basamakları $1, 1, 0, 2$'dir.
2. Altı, çünkü $2^5 < 50 \leq 2^6$'dır.
3. 2\. adım bir $w$ bulamaz, çünkü bütün $w$'ler için $uw \equiv 0$'dır. Program bir hata döndürür.
:::

## Alıştırmalar

::: solution exr:lcmp-digits
@eq:lcmp-digit-step kuralını kullanın. $x_0 = \frac17$ için $s$ basamağı $7s \equiv 1 \pmod 5$ denkliğini sağlar, dolayısıyla $s = 3$ ve $x_1 = \frac15\bigl(\frac17 - 3\bigr) = -\frac47$ olur. Sonraki bütün elemanlar, $a$ bir tam sayı olmak üzere, $\frac a7$'dir ve basamak, $7s \equiv a \pmod 5$ olan $s$'dir. Paylar ve basamaklar şunlardır:
$$ \begin{array}{c|cccccc} a & 1 & -4 & -5 & -1 & -3 & -2 \\ \hline s & 3 & 3 & 0 & 2 & 1 & 4 \end{array} $$
Burada bir sonraki pay $\frac15(a - 7s)$'dir. $\frac17$'nin ilk altı basamağı $3, 3, 0, 2, 1, 4$'tür. $-1$ için basamak 4'tür ve yine $\frac15(-1 - 4) = -1$'dir. Demek ki bütün basamaklar 4'tür.
:::

::: solution exr:lcmp-series-coefficients
Katsayılar, $a_0 = 1$ ve $n < 0$ için $a_n = 0$ olmak üzere, $\mathbb{F}_2$'de $a_n = a_{n - 1} + a_{n - 3}$ eşitliğini sağlar. Demek ki $a_1 = 1$, $a_2 = 1$, $a_3 = a_2 + a_0 = 0$, $a_4 = a_3 + a_1 = 1$, $a_5 = a_4 + a_2 = 0$ olur. İlk altısı $1, 1, 1, 0, 1, 0$'dır. Sonra $a_6 = a_5 + a_3 = 0$, $a_7 = a_6 + a_4 = 1$, $a_8 = a_7 + a_5 = 1$ ve $a_9 = a_8 + a_6 = 1$ olur. $a_7, a_8, a_9$ katsayıları $a_0, a_1, a_2$'ye eşittir ve üç katsayı sonrakilerin hepsini belirler. Demek ki 7 bir periyottur. En küçük periyot 7'yi böler ve 1 değildir. Demek ki periyot 7'dir.
:::

::: solution exr:lcmp-residue-field
$P$ polinomunun $\mathbb{F}_2$'de kökü yoktur, dolayısıyla indirgenemezdir. @prop:lcmp-invariants gereğince kalan sınıfı cismi, dört elemanlı bir cisim olan $\mathbb{F}_2[t]/(P)$'dir. $0, 1, t, t + 1$ polinomları bir temsilciler kümesidir. $P$'ye bölme $t^3 = (t + 1)P + 1$ verir, çünkü $(t + 1)(t^2 + t + 1) = t^3 + 1$'dir. $t^3$'ün basamakları $1, t + 1$ ve ondan sonra 0'dır. $q = 4$ ile @def:lcmp-normalized gereğince $\lvert P \rvert_K = \frac14$ olur.
:::

::: solution exr:lcmp-which-converge
@prop:lcmp-series gereğince yalnızca terimler önemlidir.

(a) $\frac{3^n}{n^2}$'nin değerlemesi $n - 2v_3(n)$'dir ve $v_3(n) \leq \log_3 n$'dir. Değerleme sonsuza gider ve seri yakınsar.

(b) Bir $u_n$ tam sayısıyla $2^{3^n} = -1 + 3^{n + 1}u_n$ olduğunu gösteririz. $n = 0$ için $u_0 = 1$ alın. $n$ için geçerliyse $h = 3^{n + 1}u_n$ ile küp $(-1 + h)^3 = -1 + 3h - 3h^2 + h^3$'tür ve $3h$, $3h^2$ ve $h^3$, $3^{n + 2}$'ye bölünür. Demek ki terimler 0'a gider ve seri yakınsar.

(c) $\frac{1}{n(n + 1)}$'in mutlak değeri en az 1'dir, dolayısıyla seri ıraksar. $\mathbb{R}$'de aynı seri, toplamı 1 olmak üzere, yakınsar.
:::

::: solution exr:lcmp-exponential
Legendre formülü (@thm:cheb-legendre-formula) gereğince, $s_p(n)$, $n$'nin $p$ tabanındaki basamaklarının toplamı olmak üzere, $v_p(n!) = \frac{n - s_p(n)}{p - 1}$'dir. Demek ki $n \geq 1$ için şu geçerlidir:
$$ v_p\Bigl( \frac{p^n}{n!} \Bigr) = n - \frac{n - s_p(n)}{p - 1} > n \cdot \frac{p - 2}{p - 1} . $$
Tek sayı olan $p$ için bu sonsuza gider, dolayısıyla terimler 0'a gider ve seri yakınsar. $p = 2$ için değerleme $s_2(n)$'dir. Bütün $n = 2^j$'ler için bu 1'dir. Demek ki terimler 0'a gitmez ve seri ıraksar.
:::

::: solution exr:lcmp-product
$a_n \to 0$ olsun. $n > N$ için $\lvert a_n \rvert < 1$ olan bir $N$ vardır. O zaman $\lvert 1 + a_n \rvert = 1$'dir, dolayısıyla bütün $n \geq N$ için $\lvert P_n \rvert = \lvert P_N \rvert$ olur. Şimdi $P_n - P_{n - 1} = P_{n - 1}a_n$'nin mutlak değeri $n > N$ için $\lvert P_N \rvert \lvert a_n \rvert$'dir ve bu 0'a gider. @prop:lcmp-series gereğince $P_0 + \sum_{n \geq 1} (P_n - P_{n - 1})$ serisi yakınsar ve kısmi toplamları $P_n$'lerdir. $P$ limiti için $\lvert P \rvert = \lvert P_N \rvert \neq 0$'dır.

Tersine, $P_n \to P \neq 0$ olsun. O zaman $1 + a_n = \frac{P_n}{P_{n - 1}} \to \frac PP = 1$ ve $a_n \to 0$ olur.
:::

::: solution exr:lcmp-density
$y$'nin açılımını $2^{N - 1}$'in basamağından sonra kesin. Bu, $\lvert y - y' \rvert_2 \leq 2^{-N}$ olan bir $y'$ rasyonel sayısını verir. $\frac{2^N}{3^M} < \varepsilon$ olan bir $M$ seçin. $j$ tam sayıları için $y' + \frac{2^Nj}{3^M}$ sayıları gerçek sayı doğrusu üzerinde, $\varepsilon$'dan küçük bir uzaklıkla, eşit aralıklıdır. Demek ki bunlardan biri olan $r$ için $\lvert r - x \rvert < \varepsilon$'dur. 3, $\mathbb{Z}_2$'de bir birim olduğundan $\lvert r - y' \rvert_2 \leq 2^{-N}$'dir ve $\lvert r - y \rvert_2 \leq 2^{-N}$ bundan çıkar.

Alıştırmadaki sayılar için $y' = 0$ ve $M = 4$ alın. $j = 10$ ile $r = \frac{80}{81}$ elde ederiz. O zaman $\lvert r - 1 \rvert = \frac{1}{81} < \frac{1}{10}$ ve $\lvert r \rvert_2 = \frac{1}{16} \leq \frac18$ olur.
:::

::: solution exr:lcmp-compact-subgroup
$\lvert x \rvert$ fonksiyonu $H$ üzerinde süreklidir, dolayısıyla bu kompakt kümede sınırlıdır. Bir $x \in H$ için $\lvert x \rvert \neq 1$ olduğunu varsayın. O zaman $\lvert x \rvert > 1$ ya da $\lvert x^{-1} \rvert > 1$'dir ve $x^{-1} \in H$'dir. Bu elemanın kuvvetleri $H$'dedir ve mutlak değerleri sınırlı değildir. Bu bir çelişkidir. Demek ki bütün $x \in H$ için $\lvert x \rvert = 1$ ve $H \subseteq U_K$ olur. Bir yerel cisim için $U_K$'nin kendisi @prop:lcmp-units gereğince kompakttır.
:::

::: solution exr:lcmp-index
$S$, $0 \in S$ olan bir temsilciler kümesi olsun. $q$ elemanı vardır. $s_i \in S$ olan $s_0 + s_1\pi + \cdots + s_{n - 1}\pi^{n - 1}$ toplamları, $\pi^n$ modülündeki her sınıfı tam olarak bir kez temsil eder. Bunu görmek için $x \in \mathcal{O}_K$ alalım. @eq:lcmp-digit-step kuralından gelen basamaklar, @eq:lcmp-digits gereğince, $x$'in sınıfında böyle bir toplam verir. $\hat K$'de uygulanan @thm:lcmp-expansion teoreminin 3. maddesi, farklı toplamların farklı sınıflarda olduğunu gösterir. Demek ki $q^n$ sınıf vardır.

$K$ bir yerel cisim olsun ve $n \geq 0$ ve bir $u$ birimiyle $x = \pi^nu$ olsun. O zaman $x\mathcal{O}_K = \pi^n\mathcal{O}_K$'dir ve indeks $q^n = \lvert x \rvert_K^{-1}$'dir.
:::

::: solution exr:lcmp-not-isomorphic
1. $\zeta \in \mathbb{Q}_p$ bir birim kök olsun. O zaman $\lvert \zeta \rvert_p = 1$'dir. $\zeta$'nın $p$ modülündeki sınıfının mertebesi $p - 1$'i böler, dolayısıyla $K = \mathbb{Q}_p$ için $\eta = \zeta^{p - 1}$, $U_K^{(1)}$'dedir. $\eta = 1$ olduğunu gösteririz. Aksi hâlde $\eta$'nın bir kuvvetinin mertebesi bir $r$ asalıdır. Onu $0 < \lvert h \rvert_p \leq \frac1p$ olmak üzere $1 + h$ olarak yazın. O zaman şu geçerlidir:
$$ 0 = (1 + h)^r - 1 = rh + \binom r2h^2 + \cdots + h^r . $$
$r \neq p$ ise ilk terimin mutlak değeri $\lvert h \rvert_p$'dir, ötekilerin hepsininki ise en çok $\lvert h \rvert_p^2 < \lvert h \rvert_p$'dir. $r = p$ ise ilk teriminki $\frac1p\lvert h \rvert_p$'dir. Ortadaki terimlerin binom katsayısında bir $p$ çarpanı vardır, dolayısıyla onlarınki en çok $\frac1p\lvert h \rvert_p^2$'dir. Sonuncununki, $p \geq 3$ olduğundan, $\lvert h \rvert_p^p \leq p^{-(p - 1)}\lvert h \rvert_p < \frac1p\lvert h \rvert_p$'dir. Her iki durumda da tam olarak bir terim en büyüktür, dolayısıyla toplam 0 değildir. Bu bir çelişkidir.

2. Her iki asal da tek sayı olsun ve cisimlerin izomorf olduğunu varsayın. @prop:padl-roots-of-unity gereğince $x^{l - 1} = 1$'in $\mathbb{Q}_l$'deki çözümleri $l - 1$ elemanlı bir gruptur. Bir cismin çarpımsal grubunun sonlu bir alt grubu devirlidir. Demek ki $\mathbb{Q}_l$ ve böylece $\mathbb{Q}_p$ de, mertebesi $l - 1$ olan bir birim kök içerir. 1. madde gereğince $l - 1$, $p - 1$'i böler. Aynı biçimde $p - 1$, $l - 1$'i böler, dolayısıyla $p = l$ olur, bu bir çelişkidir.

Şimdi $p = 2$ ve $l$ tek sayı olsun. Bir izomorfizma, kareler modülünde $\mathbb{Q}_2^\times$'ten kareler modülünde $\mathbb{Q}_l^\times$'e bir izomorfizma verirdi. @prop:padl-squares gereğince bu grupların 8 ve 4 elemanı vardır.
:::

::: solution exr:lcmp-infinite-algebraic
$L$'nin mutlak değeri aşikâr değildir ve Arşimetçi değildir, dolayısıyla $L$, @thm:lcmp-locally-compact gereğince bir yerel cisimdir. $\Pi$, $L$'nin bir yerel üreteci, $\pi$ de $K$'nin bir yerel üreteci olsun. O zaman bir $e \geq 1$ tam sayısıyla $\lvert \pi \rvert = \lvert \Pi \rvert^e$'dir. $L$'nin $\ell$ kalan sınıfı cismi sonludur, dolayısıyla $k$ üzerindeki $f$ derecesi sonludur. $x_1, \ldots, x_f \in \mathcal{O}_L$, $\ell$'nin $k$ üzerindeki bir tabanını temsil etsin ve $S$, $K$ için $0 \in S$ olan bir temsilciler kümesi olsun. O zaman $s_i \in S$ olan $\sum_i s_ix_i$ toplamları $L$ için bir $S'$ temsilciler kümesidir ve $0 \in S'$'dür.

$n \geq 0$ için $0 \leq j < e$ olmak üzere $n = me + j$ yazın ve $\Pi_n = \pi^m\Pi^j$ koyun. O zaman $\lvert \Pi_n \rvert = \lvert \Pi \rvert^n$ olur. $z \in \mathcal{O}_L$ olsun. @thm:lcmp-expansion teoreminin ispatındaki gibi, bütün $N$'ler için $z - \sum_{n < N} c_n\Pi_n \in \Pi^N\mathcal{O}_L$ olan $c_n \in S'$'ler buluruz: bu farkın $\Pi_N$'ye oranının sınıfı bir sonraki $c_N$'yi verir. Demek ki $z = \sum c_n\Pi_n$ olur. $c_n = \sum_i s_{ni}x_i$ yazın. @lem:lcmp-double-series gereğince sırayı değiştirebiliriz ve şu geçerlidir:
$$ z = \sum_{i = 1}^f \sum_{j = 0}^{e - 1} \Bigl( \sum_{m \geq 0} s_{me + j, \, i} \, \pi^m \Bigr) x_i\Pi^j . $$
İç seriler $K$'de yakınsar, çünkü $K$ tamdır. Demek ki $ef$ tane $x_i\Pi^j$ elemanı, $K$ üzerindeki $L$ vektör uzayını üretir: $z \in L$ için bir $\pi^mz$, $\mathcal{O}_L$'dedir. Demek ki $L$, $K$'nin sonlu bir genişlemesidir. Sonsuz bir cebirsel genişleme sonlu değildir, dolayısıyla yerel kompakt değildir.
:::

::: solution exr:lcmp-transcendental
$d \geq 1$ ve $c_d \neq 0$ olmak üzere $g(Y) = \sum_{j = 0}^d c_jY^j$ ile $g(x) = 0$ olduğunu varsayın. Ortak bir paydayla çarptıktan sonra $c_j \in k[t]$ alabiliriz. $C$, $c_j$'lerin en büyük derecesi olsun. $x_n = \sum_{i = 1}^n t^{i!}$, derecesi $n!$ olan bir polinom olsun. O zaman $g(x_n)$, $t$'nin derecesi en çok $d \cdot n! + C$ olan bir polinomudur ya da 0'dır.

Öte yandan $x - x_n$, $k[[t]]$'de $t^{(n + 1)!}$'e bölünür. $g(x) - g(x_n) = -g(x_n)$ farkı $x - x_n$'ye bölünür, dolayısıyla $t^{(n + 1)!}$, $g(x_n)$'yi böler. Büyük $n$ için $(n + 1)! = (n + 1) \cdot n! > d \cdot n! + C$'dir. O zaman $g(x_n) = 0$ olur. Demek ki $g$'nin $k(t)$ cisminde sonsuz sayıda farklı $x_n$ sıfırı vardır ve $g = 0$ olur. Bu bir çelişkidir.

$k$ sonlu ya da sayılabilir olsun. O zaman $k(t)$ sayılabilirdir, $k(t)$ üzerindeki polinomların kümesi de öyledir. Bunlardan 0 olmayan her birinin sonlu sayıda sıfırı vardır. Demek ki $k((t))$'nin yalnızca sayılabilir sayıda elemanı $k(t)$ üzerinde cebirseldir. Ama $k((t))$, 0 ve 1 basamaklarının her dizisi için bir eleman içerir ve bu dizilerin kümesi sayılabilir değildir.
:::

::: solution exr:lcmp-no-subsequence
1. $x_1, x_2, \ldots \in \mathcal{O}_K$'yi farklı kalan sınıflarında seçin. O zaman $i \neq j$ için $\lvert x_i - x_j \rvert = 1$'dir, dolayısıyla hiçbir alt dizi bir Cauchy dizisi değildir. $x \in x_n + \mathfrak{m}_K$ için $g(x) = n$ ve öteki $x \in \mathcal{O}_K$'ler için $g(x) = 0$ tanımlayın. $\mathfrak{m}_K$ modülündeki sınıflar açıktır ve $g$ bunların her birinde sabittir. Demek ki $g$ süreklidir ve sınırlı değildir.

2. $x \in \mathfrak{m}_K$ olan $\lvert x \rvert$ değerlerinin kümesinin en büyük elemanı yoktur. Aksi hâlde @thm:lcmp-locally-compact teoreminin ispatı değerlemenin ayrık olduğunu gösterir. $s \leq 1$ bu kümenin supremumu olsun. $0 < \lvert x_1 \rvert < \lvert x_2 \rvert < \cdots$ ve $\lvert x_n \rvert \to s$ olan $x_n \in \mathfrak{m}_K$ seçin. $i < j$ için $\lvert x_i - x_j \rvert = \lvert x_j \rvert \geq \lvert x_1 \rvert > 0$'dır. Demek ki hiçbir alt dizi bir Cauchy dizisi değildir. $x \in \mathfrak{m}_K$ için $g(x) = \lvert x \rvert$ ve $\lvert x \rvert = 1$ için $g(x) = 0$ olsun. $\mathfrak{m}_K$ açık ve kapalı olduğundan $g$ süreklidir. Supremumu $s$'dir ve $s$, $g$'nin bir değeri değildir.
:::

::: solution exr:lcmp-finite-index
1. $H$, indeksi sonlu bir $m$ olan bir alt grup olsun. $K/H$ grubunun $m$ elemanı vardır, dolayısıyla bütün $x \in K$ için $mx \in H$, yani $mK \subseteq H$ olur. Karakteristik 0'dır, dolayısıyla $K$ cisminde $m \neq 0$ ve $mK = K$'dir. Demek ki $H = K$ olur.

2. $n \geq 1$ için $H_n$, $a_n = 0$ olan $\sum a_it^i$ serilerinin kümesi olsun. Bu, $\mathbb{F}_q$'nun üzerine $\sum a_it^i \mapsto a_n$ homomorfizmasının çekirdeğidir, dolayısıyla indeksi $q$'dur. $t^{n + 1}\mathbb{F}_q[[t]]$ açık alt grubunu içerir. Demek ki açık bir alt grubun yan kümelerinin bir birleşimidir ve açıktır. $H_n$ grupları farklıdır, çünkü $m \neq n$ için $t^n \in H_m$ ve $t^n \notin H_n$'dir.
:::

::: solution exr:lcmp-closed-subgroups
$H$, $\mathbb{Z}_p$'nin kapalı bir alt grubu olsun ve $h \in H$ ve $a \in \mathbb{Z}_p$ olsun. $a_n \to a$ olan tam sayılar seçin. O zaman $H$ bir grup olduğundan $a_nh \in H$'dir. Ayrıca $a_nh \to ah$'dir ve $H$ kapalıdır, dolayısıyla $ah \in H$ olur. Demek ki $H$ bir idealdir. $H \neq 0$ ise $h \in H$'nin değerlemesi, $H$'deki en küçük değerleme olan $n$ olsun. O zaman bir $u$ birimiyle $h = p^nu$ ve $H = p^n\mathbb{Z}_p$ olur. Demek ki kapalı alt gruplar 0 ve $n \geq 0$ olan $p^n\mathbb{Z}_p$ gruplarıdır. Bunların hepsi kapalıdır.

$\mathbb{F}_p[[t]]$'de sabitlerin $\mathbb{F}_p$ kümesi sonlu bir alt gruptur, dolayısıyla kapalıdır. Bir ideal değildir, çünkü $t \cdot 1$ bir sabit değildir. Tam sayılar $\mathbb{Z}_p$'de yoğundur. $\mathbb{F}_p[[t]]$'de 1'in katları yalnızca $p$ tane sabittir ve ispat orada durur.
:::

::: solution exr:lcmp-rational-exponents
1. $x, y \in K$, 0'dan farklı ve en küçük üsleri $a = v(x)$ ve $b = v(y)$ olsun. $xy$'deki $t^s$'nin katsayısı, iki destekteki $r + r' = s$ olan $(r, r')$ çiftleri için çarpımların toplamıdır. O zaman $r \leq s - b$ ve $r' \leq s - a$'dır, dolayısıyla sonlu sayıda çift vardır. Aynı biçimde sonlu sayıda çift için $r + r' < B$'dir, dolayısıyla $xy \in K$ olur. Değişmeli bir halkanın kuralları, polinomlardaki gibi çıkar. En düşük terimlerin çarpımı 0 değildir, dolayısıyla $v(xy) = v(x) + v(y)$'dir ve $v(x + y) \geq \min(v(x), v(y))$'dir.

*Tam.* $(x_n)$ bir Cauchy dizisi olsun. Her $B$ sınırı için $r < B$ olan bütün $t^r$'lerin katsayıları, $n \geq N(B)$ olan bütün $x_n$'lerde aynıdır. $a_r$, $t^r$'nin son katsayısı olsun. $B$'nin altında $x = \sum a_rt^r$ toplamı $x_{N(B)}$ ile aynıdır, dolayısıyla $x \in K$ ve $x_n \to x$ olur.

*Cisim.* $x \neq 0$ olsun. O zaman $a \in k^\times$ ve $\lvert h \rvert < 1$ ile $x = at^r(1 - h)$'dir. $K$ tam olduğundan $\sum h^n$ serisi yakınsar ve toplamı $(1 - h)^{-1}$'dir. Demek ki $x$'in bir tersi vardır.

Değer grubu, $r \in \mathbb{Q}$ olan $c^{-r}$'lerin kümesidir ve yoğundur. $v(x) \geq 0$ olan elemanlar $\mathcal{O}_K$'yi oluşturur ve $x \mapsto a_0$, $\mathcal{O}_K$'nin $k$ üzerine, çekirdeği $\mathfrak{m}_K$ olan bir homomorfizmasıdır.

2. $x = \sum_{n \geq 1} t^{n + 1/n}$ alın. Üsler sonsuza gider. $n + \frac1n$'nin paydası $n$'dir ve $k((t^{1/m}))$'deki bütün üslerin paydaları $m$'yi böler.

3. $A$ ve $B$ destekler olsun. $A \times B$'deki sonsuz sayıda farklı $(a_i, b_i)$ çiftinin toplamının aynı $s$ olduğunu varsayın. O zaman $a_i$'ler farklıdır. $a_i$'lerin kümesinin bir en küçük elemanı vardır, kümenin geri kalanının da bir tane vardır ve bu böyle sürer. Demek ki çiftlerden sonsuz sayıda seçip onları $a_1 < a_2 < \cdots$ olacak biçimde numaralandırabiliriz. O zaman $b_i = s - a_i$'ler kesin azalandır ve kümelerinin en küçük elemanı yoktur. Bu bir çelişkidir. Demek ki çarpımın her katsayısı sonlu bir toplamdır.

Çarpımın desteği $A + B$'nin içindedir. Bu küme iyi sıralı olmasaydı kesin azalan bir $a_i + b_i$ dizisi olurdu. $(a_i)$ dizisinin $a_{i_1} \leq a_{i_2} \leq \cdots$ olan bir alt dizisi vardır: değeri en küçük olan bir indis, sonra daha sonraki indisler arasında değeri en küçük olan birini alın ve böyle sürdürün. Onun boyunca $b_i$'ler kesin azalandır, bu bir çelişkidir.

4. $-\frac{1}{p^n}$ üsleri artarak 0'a gider, dolayısıyla destek iyi sıralıdır. 0'ın altında sonsuz sayıda elemanı vardır, dolayısıyla $y \notin K$'dir. $N \geq 1$ için $y_N$, $n \leq N$ olan terimlerin toplamı olmak üzere $y = y_N + z_N$ olsun. O zaman karakteristik $p$'de $y^p = y_N^p + z_N^p$ ve $y_N^p = \sum_{n = 1}^N t^{-1/p^{n - 1}}$ olur. $z_N$'deki üsler en az $-\frac{1}{p^{N + 1}}$'dir, dolayısıyla $z_N^p$'dekiler en az $-\frac{1}{p^N}$'dir. Demek ki her $s < 0$ üssü için $y^p$'deki $t^s$'nin katsayısı, büyük bir $N$'nin gösterdiği gibi, $\frac1t + y$'dekidir. $s \geq 0$ için her iki katsayı da 0'dır, çünkü $y$'deki ve $y^p$'deki bütün üsler negatiftir. Demek ki $y^p = \frac1t + y$ olur.
:::

::: solution exr:lcmp-thousand-digits
@sec:lcmp-computing kısmının `Inverse` programı 10 tur gerektirir. `examples/T5/completion` içindeki `TestThousandDigits` testi bu değerleri ve çarpımları kontrol eder.

| | 0 ile 9 arasındaki basamaklar | 995 ile 999 arasındaki basamaklar | 0'a eşit basamaklar |
| --- | --- | --- | --- |
| $\mathbb{Z}_7$'de $\frac1x$ | 1, 6, 0, 6, 6, 0, 5, 2, 4, 0 | 6, 5, 6, 5, 5 | 135 |
| $\mathbb{F}_7[[t]]$'de $\frac1y$ | 1, 6, 1, 6, 0, 1, 5, 3, 4, 1 | 0, 3, 4, 0, 4 | 142 |

İlk fark 2 konumundadır. Her iki ters de $\pi^3$ modülünde $1 - \pi + \pi^2$ ile başlar. $\pi = t$ için bu $1 + 6t + t^2$'dir. $\pi = 7$ için $1 + 6 \cdot 7$'dir, çünkü $-7 + 49 = 6 \cdot 7$'dir. Her basamak eşit olasılıklı olsaydı yaklaşık $\frac{1000}{7} \approx 143$ sıfır beklerdik. Her iki sayı da bu sayıya yakındır.
:::

::: solution exr:lcmp-lean
Mathlib'de ifade, herhangi bir sırayla alınan toplamlar için vardır: `NonarchimedeanAddGroup.summable_of_tendsto_cofinite_zero`. Terimlerin `cofinite` filtresi boyunca 0'a gitmesini ister: 0'ın her komşuluğu için yalnızca sonlu sayıda terim dışarıdadır. $\mathbb{N}$ üzerinde bu filtre `atTop`'tur. `instance` bildirimleri, $K$'nin toplamsal grubunun Arşimetçi olmadığını ve tam olduğunu bulur. Toplanabilir bir ailenin bir toplamı vardır ve `Finset.range n` üzerindeki kısmi toplamlar ona gider.

```lean
import Mathlib

open Filter Topology

example {K : Type*} [NormedField K] [IsUltrametricDist K] [CompleteSpace K]
    (a : ℕ → K) (h : Tendsto a atTop (𝓝 0)) :
    ∃ s, Tendsto (fun n => ∑ i ∈ Finset.range n, a i) atTop (𝓝 s) := by
  have hs : Summable a := by
    apply NonarchimedeanAddGroup.summable_of_tendsto_cofinite_zero
    rwa [Nat.cofinite_eq_atTop]
  exact ⟨∑' i, a i, hs.hasSum.tendsto_sum_nat⟩
```
:::
