---
title: Uzunluk bir Hardy fonksiyonudur
source: content/F13-proof-theory/06-indp-unprovable/02-indp-cichon.md
source_hash: "7c704adb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Goodstein dizisinin bir teriminin bir ordinali ve bir tabanı vardır. @sec:ptot-hardy kısmındaki makinenin durumunun da aynı iki parçası vardır: bir $\alpha$ kodu ve bir $n$ sayısı. Makine bir $\lambda$ limitinden $\lambda[n]$'ye gider ve $n$'yi korur; $\alpha + 1$'den $\alpha$'ya gider ve $n$'ye 1 ekler. Dizi her adımda tabana 1 ekler. Bu iki süreç aynı yolda mı yürür?

## Büyüteç altında bir adım

4'ten sonraki ilk adımı alın. 2 tabanında ordinal $\omega^\omega$, 3 tabanında $\omega^2 \cdot 2 + \omega \cdot 2 + 2$'dir. Şimdi makine $\omega^\omega$ kodu ve 2 sayısıyla başlasın:
$$ \omega^\omega \to \omega^3 \to \omega^2 \cdot 3 \to \omega^2 \cdot 2 + \omega \cdot 3 \to \omega^2 \cdot 2 + \omega \cdot 2 + 3 \to \omega^2 \cdot 2 + \omega \cdot 2 + 2 . $$ {#eq:indp-one-step}
İlk dört adım, 2 sayısıyla yapılan limit adımlarıdır. Sonuncusu bir ardıl adımıdır ve sayıyı 3 yapar. Makine, sonraki terimin ordinaline, sonraki tabanla birlikte varır.

Bu neden işler? Sıranın, sonuncusu dışındaki bütün kodlarında $\omega$ yerine 3 koyun. Şunları elde edersiniz:
$$ 3^3 , \quad 3^3 , \quad 3^2 \cdot 3 , \quad 3^2 \cdot 2 + 3 \cdot 3 , \quad 3^2 \cdot 2 + 3 \cdot 2 + 3 , $$
ve bunların her biri 27'dir. 2 sayısıyla yapılan limit adımları 27 sayısını yalnızca yeniden yazar. Bir $3^{e + 1}$ kuvvetini üç tane $3^e$'ye bozarlar; kâğıt ve kalemle çıkarma yaparken onluk bozmanız gerektiğinde siz de böyle yaparsınız. Sonra ardıl adımı 1 çıkarır. Demek ki dizinin bir adımı, çıkarmayı hazırlayan birkaç limit adımından ve onu yapan bir ardıl adımından oluşan bir yürüyüştür (@fig:indp-cichon).

::: figure fig:indp-cichon {fig=f13-indp-cichon width=0.95}
4'ten sonraki bir adım, iki kez görülüyor. Üst sırada 2 tabanındaki 4 ve 3 tabanındaki 26 terimleri vardır. Alt sırada $\omega^\omega$'dan 2 sayısıyla başlayan yürüyüş vardır. Her kodun altında, $\omega$ yerine 3 konunca çıkan değeri durur. Bu değer, 1 çıkaran son adıma kadar 27'dir.
:::

Genel ispat için bu değerlere bir ad gerekir. Bir $\alpha$ kodu ve $c \ge 2$ olan bir $c$ sayısı için $v_c(\alpha)$, $\omega$ yerine $c$ koyunca çıkan sayı olsun:
$$ v_c(0) = 0 , \qquad v_c(\omega^{\alpha_1} + \dots + \omega^{\alpha_k}) = c^{v_c(\alpha_1)} + \dots + c^{v_c(\alpha_k)} . $$ {#eq:indp-value}
$K(\alpha)$ da $\alpha$'daki en büyük katsayı olsun; burada üslerin, onların üslerinin ve böyle devam ederek hepsinin içine de bakarız. Demek ki $K(\omega^{\omega \cdot 4} \cdot 2 + 3) = 4$ ve $K(0) = 0$. Bir kodun bir sayının kalıtsal yazımı olup olmadığına katsayılar karar verir: $\omega$ yerine $c$ konunca $\omega \cdot 3$ kodu 4 tabanında doğru bir yazım olur, 3 tabanında olmaz.

Tanım gereğince $v_b(o_b(m)) = m$, $v_{b + 1}(o_b(m)) = B_b(m)$ ve $K(o_b(m)) \le b - 1$'dir. Geri dönen bir yol da vardır:
$$ \text{eğer } K(\alpha) \le b - 1, \text{ o zaman } o_b(v_b(\alpha)) = \alpha . $$ {#eq:indp-back}
Bunu norm üzerinde tümevarımla ispatlarız. $\alpha_1 > \dots > \alpha_k$ ve $1 \le a_i \le b - 1$ olmak üzere $\alpha = \omega^{\alpha_1} \cdot a_1 + \dots + \omega^{\alpha_k} \cdot a_k$ olsun. Hipotez üsler için geçerlidir, demek ki $o_b(v_b(\alpha_i)) = \alpha_i$. @lem:oar-hereditary gereğince $o_b$ kesin artan olduğundan $v_b(\alpha_1), \dots, v_b(\alpha_k)$ sayıları da azalır. Demek ki $v_b(\alpha) = b^{v_b(\alpha_1)} \cdot a_1 + \dots + b^{v_b(\alpha_k)} \cdot a_k$, $b$ tabanında doğru basamaklarla yazılmıştır ve $o_b$, $\alpha$'yı geri verir.

::: lemma lem:indp-step (Dizinin bir adımı bir yürüyüştür) {lean="none: planned in math3-lean on the codes of Chapter 3"}
$b \ge 2$ ve $m \ge 1$ olsun ve $m' = B_b(m) - 1$, $b + 1$ tabanında duran sonraki terim olsun. $o_b(m)$'den $b$ sayısıyla başlayan yürüyüş, limit adımlarıyla bir ardıla gider ve bunların ardından gelen ardıl adımı $o_{b + 1}(m')$'ye götürür. Demek ki
$$ H_{o_b(m)}(b) = H_{o_{b + 1}(m')}(b + 1) . $$
:::

::: proof
Planın üç adımı vardır: yürüyüş bir $\beta + 1$ ardılına ulaşır, limit adımları $v_{b + 1}$ değerini değiştirmez ve $\beta$'nın katsayıları @eq:indp-back için yeterince küçük kalır.

*Adım 1.* $\alpha = o_b(m)$ olsun. $m \ge 1$ olduğundan 0 değildir. Bir limit adımı hiçbir zaman 0'a götürmez ve bir yürüyüş sonludur. Demek ki $\alpha$'dan başlayan limit adımları bir $\beta + 1$ ardılında biter.

*Adım 2.* Her $\lambda$ limiti için $v_{b + 1}(\lambda[b]) = v_{b + 1}(\lambda)$'dır. Norm üzerinde tümevarım kullanırız. $\omega^\delta$, $\lambda$'nın son terimi olsun. Öbür terimler değişmez. $\delta = \eta + 1$ ise $\omega^\delta$'nın yerine $\omega^\eta \cdot (b + 1)$ konur ve $e = v_{b + 1}(\eta)$ ile ikisinin de değeri $(b + 1)^{e + 1}$'dir. $\delta$ bir limitse $\omega^\delta$'nın yerine $\omega^{\delta[b]}$ konur ve tümevarım hipotezi gereğince $v_{b + 1}(\delta[b]) = v_{b + 1}(\delta)$ olur.

Demek ki $v_{b + 1}(\beta + 1) = v_{b + 1}(\alpha) = B_b(m)$ ve $v_{b + 1}(\beta) = B_b(m) - 1 = m'$.

*Adım 3.* $\gamma + \omega^\delta$, $K(\gamma) \le b$ ve $K(\delta) \le b$ olan bir normal toplam olsun. Şunu iddia ediyoruz: *$b$ sayısıyla yapılan limit adımları ondan, $K(\beta) \le b$ olan bir $\beta + 1$ ardılına götürür.* $\delta$ ordinali üzerinde, bütün $\gamma$'lar için birlikte tümevarım kullanırız.

$\delta = 0$ ise $\beta = \gamma$'dır. $\delta > 0$ olsun. $\delta$'yı $\delta = \gamma_1 + \omega^{\delta_1}$ normal toplamı olarak yazarız. O zaman $\delta_1 < \delta$ olur, bu yüzden hipotez gereğince limit adımları $\delta$'dan, $K(\eta) \le b$ olan bir $\eta + 1$ ardılına götürür. Üs bir limit olduğu sürece $\gamma + \omega^\delta$'dan bir adım, üste yapılan bir adımdır. Demek ki $\gamma + \omega^\delta$, $\gamma + \omega^{\eta + 1}$'e gider ve sonraki adım şuna götürür:
$$ \gamma + \omega^\eta \cdot (b + 1) = \gamma' + \omega^\eta \quad \text{burada} \quad \gamma' = \gamma + \omega^\eta \cdot b . $$
$\gamma$'nın bütün üsleri en az $\delta$'dır ve $\delta > \eta$. Demek ki $\gamma'$'de $\omega^\eta$'nın katsayısı $b$'dir, daha büyük değildir ve $K(\gamma') \le b$ olur. $\eta < \delta$ ve $\gamma'$ için hipotez iddiayı verir.

Şimdi iddiayı $K(\alpha) \le b - 1$ olan $\alpha = o_b(m)$'ye uygulayın. $K(\beta) \le b$ elde ederiz. $b + 1$ tabanı için @eq:indp-back gereğince $\beta = o_{b + 1}(v_{b + 1}(\beta)) = o_{b + 1}(m')$ olur.

Son olarak Hardy fonksiyonunu izleriz. $b$ sayısıyla yapılan limit adımları boyunca değişmez ve $H_{\beta + 1}(b) = H_\beta(b + 1)$'dir. Demek ki $H_\alpha(b) = H_\beta(b + 1)$.
:::

$m \ge 1$ koşulu gereklidir. $m = 0$ için dizi bitmiştir ve 0 kodundan başlayan bir yürüyüş yoktur.

## Son taban

Başka başlangıç tabanları olan Goodstein dizilerine de ihtiyacımız vardır. *$b$ tabanında $m$'den başlayan dizi*, $b$ tabanındaki $m$ terimiyle başlar ve aynı kuralla sürer. @thm:oar-goodstein gereğince biter. Son tabanı, 0 olan ilk terimin tabanıdır ve adım sayısı, son taban eksi $b$'dir.

::: theorem thm:indp-cichon (Bir Goodstein dizisinin uzunluğu) {lean="none: planned in math3-lean on the codes of Chapter 3"}
$b \ge 2$ ve $m \ge 0$ olsun. $b$ tabanında $m$'den başlayan dizinin son tabanı $H_{o_b(m)}(b)$'dir.

Özel olarak, $m$'den başlayan Goodstein dizisinin son tabanı $H_{o_2(m)}(2)$, adım sayısı $H_{o_2(m)}(2) - 2$'dir.
:::

::: proof
$B$ son taban olsun. $c = b, b + 1, \dots, B$ için $g_c$, $c$ tabanındaki terim olsun; demek ki $g_b = m$ ve $g_B = 0$. $c < B$ için $g_c \ge 1$'dir ve @lem:indp-step, $H_{o_c(g_c)}(c) = H_{o_{c + 1}(g_{c + 1})}(c + 1)$ der. Demek ki bütün bu değerler eşittir ve
$$ H_{o_b(m)}(b) = H_{o_B(0)}(B) = H_0(B) = B . $$
:::

Eşitliğin iki tarafından hiçbirinin tanımı öbürünü gerektirmez. Solda ordinaller üzerinde bir özyineleme vardır. Sağda hiç ordinal gerektirmeyen, sayılarla oynanan bir oyun vardır. Teorem Cichon'a aittir [@cichon1983] ve sonraki kısımdaki ispatlanamazlık ispatını kısaltır.

::: example ex:indp-last-bases (Son tabanlar)
@thm:ptot-hardy gereğince normal toplamlar için $H_{\gamma + \xi}(n) = H_\gamma(H_\xi(n))$ ve $H_{\omega^\alpha} = F_\alpha$'dır. $H_k(n) = n + k$ ve $H_\omega(n) = 2n + 1$ ile her küçük başlangıç için son tabanı elde ederiz.

| Başlangıç $m$ | $o_2(m)$ | Son taban $H_{o_2(m)}(2)$ |
| --- | --- | --- |
| 0 | $0$ | $2$ |
| 1 | $1$ | $3$ |
| 2 | $\omega$ | $5$ |
| 3 | $\omega + 1$ | $H_\omega(3) = 7$ |
| 4 | $\omega^\omega$ | $F_\omega(2) = F_3(2) = 3 \cdot 2^{402\,653\,211} - 1$ |
| 5 | $\omega^\omega + 1$ | $F_\omega(3) = F_4(3)$ |
| 6 | $\omega^\omega + \omega$ | $F_\omega(5) = F_6(5)$ |
| 7 | $\omega^\omega + \omega + 1$ | $F_\omega(7) = F_8(7)$ |
| 8 | $\omega^{\omega + 1}$ | $F_{\omega + 1}(2)$ |
| 19 | $\omega^{\omega^\omega} + \omega + 1$ | $F_{\omega^\omega}(7)$ |
| 100 | $\omega^{\omega^\omega + \omega} + \omega^{\omega^\omega + 1} + \omega^\omega$ | $F_{\omega^\omega + \omega}(F_{\omega^\omega + 1}(F_\omega(2)))$ |

$m = 19$ için $19 = 2^{2^2} + 2 + 1$ ve $H_{\omega + 1}(2) = 7$ eşitliklerini kullandık. 4'ten başlayarak tablodaki sayılar, ilki dışında, hesaplanabilecek bütün sayıların ötesindedir.
:::

Teorem yol hakkındaki soruları da cevaplar. 4'ten başlayan dizinin ordinali ne zaman $\omega^2$'ye eşittir? $(\omega^\omega, 2)$'den başlayan yürüyüş $(\omega^3, 2)$'den geçerek $(\omega^2 \cdot 3, 2)$'ye gider. @thm:ptot-hardy teoreminin 1. maddesi gereğince $\omega^2 \cdot 2$ kodundaki sayı $F_2(2) = 23$, $\omega^2$'deki sayı $F_2(23) = 402\,653\,183$'tür. Bunlar önceki kısımdaki tabanlardır.

::: pitfall pit:indp-start-with-base (Sayı tabanın yerine geçer)
Hardy fonksiyonu argüman olarak tabanı alır ve Goodstein dizisi 2 tabanıyla başlar. Demek ki son taban, her $m$ başlangıcı için, 2 argümanındaki bir değerdir. Başlangıç, ordinal yoluyla girer. $m$ büyüyünce ordinal yükselir, argüman ise aynı kalır.
:::

Son uyarı bize bundan sonra ne yapacağımızı söyler. Bölüm 5'te bir fonksiyon, $e_n$ kuleleri boyunca ilerliyor ve argümanı da $n$ ise $\mathsf{PA}$ için çok hızlıdır. Burada argüman her zaman 2'dir. Ordinalleri kule olan ve dizileri önce tabanı $n$'den büyük yapan $m$ başlangıçlarına ihtiyacımız vardır.

::: check chk:indp-cichon

1. 5 tabanındaki 60 teriminden sonraki terime, @eq:indp-one-step içindeki gibi bir yürüyüşle gidin. Kaç limit adımı vardır? 4 tabanındaki 41 terimi için kaç tane vardır?
2. $\omega^3 \cdot 2 + 1$, $\omega^\omega$ ve $\omega^{\omega \cdot 2}$ kodlarından hangileri en az bir $m$ için $o_2(m)$ biçimindedir?
3. $H_{o_3(4)}(3)$'ü iki yolla hesaplayın: hiyerarşiden ve 3 tabanında 4'ten başlayan diziden.
4. İspatın 3. adımı, $\gamma$'nın üslerinin $\eta$'dan büyük olduğunu nerede kullanır?
:::
