---
title: Peano aritmetiğinde ispatı yok
source: content/F13-proof-theory/06-indp-unprovable/03-indp-goodstein.md
source_hash: "549f1508"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık son tabanı kesin olarak biliyoruz ve $\mathsf{PA}$'nın hangi fonksiyonların tam olduğunu ispatlayabildiğini Bölüm 5'ten biliyoruz. Bu kısım ikisini birleştirir. Önce $\mathsf{PA}$'dan neyi ispatlamasının istendiğini özenle söylemeliyiz.

## Cümle

Bir aritmetik teorisi “dizi” sözcüğünü bilmez. Ama bir Goodstein dizisinin adımı basit bir hesaplamadır. $m$'nin $b$ tabanındaki basamakları, $B_b(m)$ artırması ve bir kod olarak $o_b(m)$ ordinali, üslerin sayıdan küçük olduğu özyinelemelerden gelir. Demek ki bu fonksiyonlar ilkel özyinelemelidir. $g$, $\mathsf{PRA}$'nın şu eşitlikleri sağlayan fonksiyon sembolü olsun:
$$ g(m, 0) = m , \qquad g(m, k + 1) = B_{k + 2}(g(m, k)) \mathbin{\dot{-}} 1 , $$
burada $x \mathbin{\dot{-}} 1$, $x > 0$ için $x - 1$'dir ve $0 \mathbin{\dot{-}} 1 = 0$'dır. Demek ki $g(m, k)$, $m$'den başlayan dizinin $k + 2$ tabanındaki terimidir ve ilk 0'dan sonra bütün değerler 0'dır.
$$ \forall m \, \exists k \; g(m, k) = 0 $$ {#eq:indp-goodstein}
cümlesi, her Goodstein dizisinin bittiğini söyler. $\mathsf{PA}$ içinde, bu kitapta $\mathsf{PRA}$'nın her formülü gibi, $g$'nin çevirisiyle okunur. @thm:oar-goodstein gereğince doğrudur.

Doğru bir cümle $\mathsf{PA}$ içinde çürütülemez, çünkü $\mathsf{PA}$'nın bütün aksiyomları $\mathbb{N}$ içinde doğrudur. Demek ki $\mathsf{PA}$ onu ispatlamıyorsa ona karar vermez. Bir $T$ teorisi için bir **bağımsızlık sonucu** (independence result), $T$'nin belirli bir cümleyi ne ispatladığını ne de çürüttüğünü söyleyen bir teoremdir. Bu bölümün bütün cümleleri için bir yarı bu biçimde kolaydır, iş öbür yarıdadır.

## Doğru başlangıçlar

Son tabanı $F_{\varepsilon_0}(n) = F_{e_n}(n)$'den büyük olan $m$ başlangıçlarına ihtiyacımız vardır. $e_0 = \omega$, $e_{k + 1} = \omega^{e_k}$ ve $2_0 = 1$, $2_{k + 1} = 2^{2_k}$ kulelerini hatırlayın. 2 tabanında $2_{k + 1}$ sayısı ikilerden bir kuledir ve ikilerin yerini $\omega$ alır:
$$ o_2(2_1) = o_2(2) = \omega = e_0 , \qquad o_2(2_{k + 2}) = o_2(2^{2_{k + 1}}) = \omega^{o_2(2_{k + 1})} , \quad \text{demek ki} \quad o_2(2_{k + 1}) = e_k . $$ {#eq:indp-towers}
$2_{n + 2}$ başlangıcının ordinali $e_{n + 1} = \omega^{e_n}$, son tabanı $F_{e_n}(2)$'dir. İndis doğrudur, argüman ise çok küçüktür. Bu yüzden ilk kulenin arkasına ikinci bir kule koyarız. Yürüyüşün ona ait parçası önce gelir, çünkü bir yürüyüş sağdan çalışır, ve bu parça tabanı büyütür.

| $k$ | Başlangıç $2_k + 2_{k - 1}$ | Ordinal | Son taban |
| --- | --- | --- | --- |
| 1 | $2 + 1 = 3$ | $\omega + 1$ | $7$ |
| 2 | $4 + 2 = 6$ | $\omega^\omega + \omega$ | $F_\omega(5)$ |
| 3 | $16 + 4 = 20$ | $\omega^{\omega^\omega} + \omega^\omega$ | $F_{\omega^\omega}(F_\omega(2))$ |
| 4 | $65\,536 + 16$ | $\omega^{\omega^{\omega^\omega}} + \omega^{\omega^\omega}$ | $F_{e_2}(F_{\omega^\omega}(2))$ |

::: theorem thm:indp-goodstein (Goodstein teoreminin $\mathsf{PA}$ içinde ispatı yoktur) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
Her $n$ için $t(n) = 2_{n + 2} + 2_{n + 1}$ olsun. $t(n)$'den başlayan Goodstein dizisinin son tabanı $F_{\varepsilon_0}(n)$'den büyüktür.

@eq:indp-goodstein cümlesi doğrudur ve $\mathsf{PA}$ onu ispatlamaz. $\mathsf{PA}$, $\forall n \, \exists k \; g(t(n), k) = 0$ cümlesini bile ispatlamaz.
:::

::: proof
Önce son tabanı olağan matematikte hesaplarız. Sonra $\mathsf{PA}$ içindeki bir ispatı, $\mathsf{PA}$'nın tam olduğunu ispatladığı ve bunun için çok yavaş olan bir programa çeviririz.

*Son taban.* $2_{n + 1} > 2_n$ olmak üzere $t(n) = 2^{2_{n + 1}} + 2^{2_n}$'dir. Demek ki @eq:indp-towers gereğince $t(n)$'nin ordinali $e_{n + 1} + e_n$'dir ve bu toplam normaldir. $c$, ordinali $e_n$ olan $2_{n + 1}$'den başlayan Goodstein dizisinin son tabanı olsun. Demek ki $c = H_{e_n}(2)$. @thm:indp-cichon ve @thm:ptot-hardy gereğince $t(n)$'den başlayan dizinin son tabanı şudur:
$$ H_{e_{n + 1} + e_n}(2) = H_{e_{n + 1}}(H_{e_n}(2)) = H_{\omega^{e_n}}(c) = F_{e_n}(c) . $$ {#eq:indp-exact}
$c$ ne kadar büyüktür? Bir artırma bir sayıyı hiçbir zaman küçültmez, demek ki bir adım en çok 1 eksiltir. $2_{n + 1}$'den başlayan dizi en az $2_{n + 1}$ adım gerektirir ve $c \ge 2 + 2_{n + 1} > n$ olur. @thm:ptot-domination teoreminin 2. maddesi gereğince $F_{e_n}$ kesin artandır. Demek ki
$$ F_{e_n}(c) > F_{e_n}(n) = F_{\varepsilon_0}(n) . $$

*İspat yok.* $\mathsf{PA}$'nın $\forall n \, \exists k \; g(t(n), k) = 0$ cümlesini ispatladığını varsayalım. $t$ fonksiyonu ilkel özyinelemelidir, demek ki $R(n, k) = \bigl( g(t(n), k) = 0 \bigr)$, $\mathsf{PRA}$'nın niceleyicisiz bir formülüdür. @lem:ptot-search gereğince, $u(n, k) = k + 2$ ile, böyle bir $k$ arayan ve $k + 2$'yi yazdıran bir $e$ programı vardır ve $\mathsf{PRA}$ şunu ispatlar:
$$ \exists s \, \mathrm{Run}(\bar{e}, n, s) \leftrightarrow \exists k \, R(n, k) . $$
Demek ki $\mathsf{PA}$, $e$'nin her $n$ için durduğunu ispatlar. $h$, $e$'nin hesapladığı fonksiyon olsun. $\mathsf{PA}$ içinde ispatlanabilir biçimde tamdır ve @cor:ptot-epsilon sonucunun 1. maddesi gereğince $\varepsilon_0$'dan küçük öyle bir $\alpha$ kodu vardır ki bütün $n$ için $h(n) \le F_\alpha(n + 1)$ olur.

$h(n)$ sayısı, terimin 0 olduğu bir $k + 2$ tabanıdır. Demek ki en az son taban kadardır ve bütün $n$ için $h(n) > F_{\varepsilon_0}(n)$ olur. Ama @cor:ptot-epsilon sonucunun 2. maddesi gereğince $F_{\varepsilon_0}$ fonksiyonu büyük $n$ için $F_\alpha(n + 1)$'den büyüktür. Bu bir çelişkidir.

$\mathsf{PA}$, @eq:indp-goodstein cümlesini ispatlasaydı $t(n)$ başlangıçları için olan cümleyi de ispatlardı. @thm:oar-goodstein gereğince her iki cümle de doğrudur.
:::

Bu ispatta $\mathsf{PA}$'nın ordinaller hakkında ne bilmesi gerekti? Hiçbir şey. $\mathsf{PA}$ bir programın durduğunu ispatlar ve ondan aldığımız yalnızca budur. Hiyerarşiyle karşılaştırma dışarıda, kodların iyi sıralı olduğunu kullanabildiğimiz yerde yapıldı. Bu, bölümdeki bütün ispatlanamazlık ispatlarının örüntüsüdür:

1. İfade “her $x$ için $R(x, y)$ olan bir $y$ vardır” biçimindedir ve bir program $R(x, y)$'yi kontrol edebilir.
2. $\mathsf{PA}$ onu ispatlıyorsa $y$'yi arayan program ispatlanabilir biçimde tamdır.
3. $n$'nin ilkel özyinelemeli bir fonksiyonundan gelen uygun $x$ başlangıçları için her $y$, $F_{\varepsilon_0}(n)$'den büyüktür.

Her ifade için yalnızca üçüncü madde yeni bir fikir gerektirir.

## Her başlangıç için bir ispat

İkinci bir soru vardır ve onu ilkiyle karıştırmak kolaydır. Bir başlangıç alın, diyelim ki 4. $\exists k \; g(\bar{4}, k) = 0$ cümlesi doğrudur. $\mathsf{PA}$ onu ispatlar mı?

İspatlar, hem de gülünç bir nedenle. $k = 3 \cdot 2^{402\,653\,211} - 3$ sayısı bir tanıktır ve kapalı terimler arasındaki doğru bir eşitlik, iki tarafı hesaplayarak ispatlanabilir. Bu ispat yazılamayacak kadar uzundur. Ama başka bir ispat vardır ve o kısadır. $\alpha$, $\varepsilon_0$'dan küçük sabit bir kodsa, $\mathsf{PA}$, $\alpha$'dan küçük kodlar boyunca sonlu ötesi tümevarımı bilir. 4'ten başlayan dizi için, hatta ordinali $\alpha$'dan küçük olan bütün diziler için böyle bir $\alpha$ yeter.

$G(b, m, j)$, $b$ tabanında $m$'den başlayan dizinin $j$ numaralı terimi için fonksiyon sembolü olsun. Demek ki $G(b, m, 0) = m$, $G(b, m, j + 1) = B_{b + j}(G(b, m, j)) \mathbin{\dot{-}} 1$ ve $g(m, k) = G(2, m, k)$. $\hat{o}(b, m)$, $o_b(m)$'nin kodu için fonksiyon sembolü olsun.

::: proposition prop:indp-each-start (Her başlangıç için bir ispat) {lean="none: Mathlib has no Peano arithmetic with its proofs"}

1. $\varepsilon_0$'dan küçük her $\alpha$ kodu için $\mathsf{PA}$ şunu ispatlar:
$$ \forall b \ge 2 \; \forall m \, \bigl( \hat{o}(b, m) \prec \alpha \rightarrow \exists j \; G(b, m, j) = 0 \bigr) . $$

2. Her $m$ sayısı için $\mathsf{PA}$, $m$'den başlayan Goodstein dizisinin bittiğini ispatlar.
:::

::: proof
$A(a)$, $\forall b \ge 2 \; \forall m \, \bigl( \hat{o}(b, m) = a \rightarrow \exists j \; G(b, m, j) = 0 \bigr)$ formülü olsun. Bu formül, ilk ordinali $a$ olan bütün dizilerin bittiğini söyler. Plan şudur: $\mathsf{PA}$, $A$'nın ilerleyici olduğunu ispatlar, gerisini de @thm:gent-lower yapar.

*Bir adım hakkında olgular.* $\mathsf{PA}$, bütün $b \ge 2$ ve bütün $m$ için aşağıdakileri ispatlar.

- $\hat{o}(b, m)$ bir koddur ve 0 ise $m = 0$'dır.
- $m < m'$ ise $\hat{o}(b, m) \prec \hat{o}(b, m')$. Ayrıca $\hat{o}(b + 1, B_b(m)) = \hat{o}(b, m)$ ve $B_b(m) \ge m$.
- $m > 0$ ve $m' = B_b(m) \mathbin{\dot{-}} 1$ ise bütün $j$ için $G(b, m, j + 1) = G(b + 1, m', j)$.

İlk ikisi, aynı tümevarımdan çıkan $B_b(m) \ge m$ dışında, @lem:oar-hereditary lemmasının ifadeleridir. F3'teki ispatları, sayılar üzerinde güçlü tümevarımı, basamaklar hakkında olguları ve iki normal biçimin farklı oldukları ilk yerde karşılaştırılmasını kullanır. Bunlar aritmetiğin formülleri için olağan tümevarımlardır ve kodların karşılaştırılması @prop:onot-arithmetization önermesindedir. Üçüncüsü, $G$ için eşitliklerle $j$ üzerinde bir tümevarımdır.

*$A$ ilerleyicidir.* $\mathsf{PA}$ içinde çalışırız. $a$, bütün $a' \prec a$ için $A(a')$'nün geçerli olduğu bir kod ve $\hat{o}(b, m) = a$ olsun. $m = 0$ ise $j = 0$ bir tanıktır. $m > 0$ ise $m' = B_b(m) \mathbin{\dot{-}} 1$ olsun. O zaman $m' < B_b(m)$ olur, demek ki
$$ \hat{o}(b + 1, m') \prec \hat{o}(b + 1, B_b(m)) = \hat{o}(b, m) = a . $$
$A(\hat{o}(b + 1, m'))$ gereğince $G(b + 1, m', j) = 0$ olan bir $j$ vardır ve o zaman $G(b, m, j + 1) = 0$'dır. Demek ki $A(a)$ geçerlidir ve $\mathsf{PA} \vdash \mathrm{Prog}(A)$.

*Madde 1.* @thm:gent-lower gereğince $\mathsf{PA} \vdash \mathrm{TI}(\alpha, A)$. $\mathrm{Prog}(A)$ ile birlikte bu, bütün $a \prec \alpha$ için $A(a)$'yı verir ve iddia budur.

*Madde 2.* $\alpha = o_2(m) + 1$ olsun. Bu, $\varepsilon_0$'dan küçük bir koddur ve $\mathsf{PA}$, $\hat{o}(2, \bar{m}) \prec \alpha$'yı bir hesaplamayla ispatlar. $b = 2$ ile 1. madde $\exists j \; g(\bar{m}, j) = 0$'ı verir.
:::

Demek ki $\mathsf{PA}$ cümleyi 0 başlangıcı için, 1 başlangıcı için, 2 başlangıcı için ve böyle devam ederek ispatlar. “Bütün $m$ için” cümlesini ispatlamaz. Farklı $m$'ler için ispatlar, farklı $o_2(m) + 1$ ordinallerine kadar sonlu ötesi tümevarım kullanır ve bu ordinallerin $\varepsilon_0$'ın altında bir sınırı yoktur. Bütün $m$ için bir ispat, bunların hepsini sonlu bir ispata sığdırmak zorunda kalırdı. $\mathsf{PA}$'ya bir aksiyom daha, bu tek $A$ formülü için $\mathrm{TI}(\varepsilon_0, A)$ formülünü verirsek yukarıdaki ispat @eq:indp-goodstein cümlesini hemen verir.

::: pitfall pit:indp-for-each (Her sayı için ve bütün sayılar için)
“Her $m$ için $\mathsf{PA}$, $\varphi(\bar{m})$'yi ispatlar” sonsuz sayıda ispat hakkında bir ifadedir. “$\mathsf{PA}$, $\forall m \, \varphi(m)$'yi ispatlar” bir ispat hakkında bir ifadedir. İkincisi birincisini gerektirir. @eq:indp-goodstein cümlesi, birincisinin ikincisini gerektirmediğini gösterir.
:::

Bunu Bölüm 4'teki $\mathsf{PA}$'nın tutarlılığı ile karşılaştırın. Orada da $\mathsf{PA}$ tek tek her $p$ sayısını kontrol edebilir ve $p$'nin bir çelişkinin ispatı olmadığını ispatlayabilir. Bunu bütün $p$ için birlikte ispatlayamaz. Ama neden başkaydı. O ispat, kendi ispatlarından söz eden bir cümleden geçer. Burada neden büyümedir: cümlenin bir ispatı son taban için bir sınır verirdi ve son taban böyle hiçbir sınıra uymaz.

::: check chk:indp-goodstein

1. $t(0)$, $t(1)$ ve ordinallerini hesaplayın.
2. İspat $c > n$ olduğunu kullanır. İkinci kule olmadan $2_{n + 2}$ başlangıçları için ne bozulurdu?
3. $A(a)$ formülünde taban için bir niceleyici vardır. $A$'nın ilerleyici olduğunun ispatı ona nerede ihtiyaç duyar?
4. 16'dan küçük başlangıçların bütün Goodstein dizilerini bir ispatla ele almak için 1. maddede hangi $\alpha$'ya ihtiyacınız vardır?
:::
