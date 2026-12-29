---
title: Sırayı unutan toplam
source: content/F13-proof-theory/03-ordinal-notations/03-onot-natural-sum.md
source_hash: "3bee22f3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:onot-opening kısmındaki oyunlardan ikisi, iki masada $\alpha$ ve $\beta$ durumlarıyla duruyor. İkisi için tek ordinal istiyoruz ve iki oyundan biri ne zaman bir hamle yaparsa bu ordinal azalmalı. F3'teki $\alpha + \beta$ toplamı buna uygun mudur? Birinci masada düzeyi 0 olan bir kutu, ikinci masada düzeyi 1 olan bir kutu olsun. O zaman $\alpha + \beta = 1 + \omega = \omega$. Oyuncu birinci masanın tek kutusunu kaldırır. Şimdi toplam $0 + \omega = \omega$ olur. Bir hamle yapıldı, ama ordinal değişmedi.

Olağan toplam bir sıralamayı başka birinin ardına koyar ve uzun bir sıralama, önündeki kısa bir sıralamayı soğurur. İki masanın bir sırası yoktur. Onları birleştirirsek, üzerinde bütün kutuların bulunduğu bir masa elde ederiz.

## Tanım

::: definition def:onot-natural-sum (Doğal toplam) {lean="none: planned in math3-lean with an own type of codes"}
$\alpha = \omega^{\alpha_1} + \dots + \omega^{\alpha_k}$ ve $\beta = \omega^{\beta_1} + \dots + \omega^{\beta_l}$ kod olsun. Bunların **doğal toplam**ı (natural sum) $\alpha \oplus \beta$, üsleri artmayacak biçimde sıralanmış $\alpha_1, \dots, \alpha_k, \beta_1, \dots, \beta_l$ olan koddur.
:::

Eşit üsler, geçtikleri sayıda korunur; bu yüzden doğal toplamın $k + l$ terimi vardır. F3'ün normal biçimleriyle aynı kural, $\alpha \oplus \beta$'yı bütün ordinaller için tanımlar. Buna yalnızca @sec:onot-multisets kısmında ihtiyacımız var ve bu kısmın ispatları bütün ordinaller için de geçerlidir. F3, $\oplus$ sembolünü başka bir şey için, iki sıralamanın toplamı için kullandı (@def:oar-ordered-sum). Bu kitapta ise her zaman doğal toplam anlamına gelir.

Olağan toplam da kodlardan okunabilir. $\alpha_i < \beta_1$ olan bir $\omega^{\alpha_i}$ terimi $\omega^{\beta_1}$ tarafından soğurulur (@lem:oar-absorb). Bu yüzden $\beta \ne 0$ için
$$ \alpha + \beta = \omega^{\alpha_1} + \dots + \omega^{\alpha_i} + \omega^{\beta_1} + \dots + \omega^{\beta_l}, $$ {#eq:onot-ordinary-sum}
olur; burada $i$, $\alpha_i \ge \beta_1$ olan son yerdir ve böyle bir yer yoksa $i = 0$'dır. Bu, katsayısız kodlar için @alg:oar-add algoritmasıdır.

::: example ex:onot-sums (İki toplam)
$\alpha = \omega^2 + \omega \cdot 3 + 1$ ve $\beta = \omega^\omega + \omega \cdot 2$ olsun. Üsler $2, 1, 1, 1, 0$ ve $\omega, 1, 1$'dir. Birlikte sıralanınca, @fig:onot-natural-sum içindeki gibi, $\omega, 2, 1, 1, 1, 1, 1, 0$ olurlar. Demek ki
$$ \begin{aligned} \alpha \oplus \beta &= \omega^\omega + \omega^2 + \omega \cdot 5 + 1, \\ \alpha + \beta &= \omega^\omega + \omega \cdot 2, \\ \beta + \alpha &= \omega^\omega + \omega^2 + \omega \cdot 3 + 1 . \end{aligned} $$
$\alpha + \beta$ içinde $\alpha$'nın tamamı kaybolur, çünkü $\alpha$'nın her üssü $\omega$'nın altındadır. $\beta + \alpha$ içinde $\beta$'nın iki $\omega$ terimi kaybolur, çünkü bunlar $\omega^2$'nin önünde durur.
:::

::: figure fig:onot-natural-sum {fig=f13-onot-natural-sum width=0.9}
$\omega^2 + \omega \cdot 3 + 1$ ile $\omega^\omega + \omega \cdot 2$'nin doğal toplamı. Soldaki ve sağdaki iki sütun sıralıdır; ortadaki sütun her seferinde sıradaki iki terimin büyüğünü alır. Hiçbir terim kaybolmaz.
:::

## Terimleri sayma

Bir kod sıralı bir listedir, bu yüzden her üssün kaç kez geçtiğiyle belirlenir. $m_\alpha(\xi)$, $\alpha$ içindeki $\omega^\xi$ terimlerinin sayısı olsun. Tanım şunu söyler:
$$ m_{\alpha \oplus \beta}(\xi) = m_\alpha(\xi) + m_\beta(\xi) \quad \text{şunlar için: bütün } \xi . $$ {#eq:onot-count-sum}
Sıralama da bu sayılardan okunabilir.

::: lemma lem:onot-count (Sayarak karşılaştırma) {lean="none: planned in math3-lean with an own type of codes"}
$\alpha \ne \beta$ olsun ve $\xi$, $m_\alpha(\xi) \ne m_\beta(\xi)$ olan en büyük üs olsun. O zaman ancak ve ancak $m_\alpha(\xi) < m_\beta(\xi)$ ise $\alpha < \beta$ olur.
:::

::: proof
Böyle bir $\xi$ vardır, çünkü sonlu sayıda üs geçer ve $\alpha \ne \beta$'dır. $m_\alpha(\xi) < m_\beta(\xi)$ olsun. $\xi$'nin üstündeki üsler $\alpha$ ve $\beta$ içinde eşit sayıda geçer. Bu yüzden iki sıralı liste bu üslerin yerlerinde ve bunlardan sonraki, üssü $\xi$ olan $m_\alpha(\xi)$ yerde aynıdır. Onlardan sonraki yerde $\beta$'da bir kez daha $\xi$ vardır. Orada $\alpha$'da daha küçük bir üs vardır ya da $\alpha$ bitmiştir. Her iki durumda da @def:onot-code gereğince $\alpha < \beta$. $m_\alpha(\xi) > m_\beta(\xi)$ ise aynı argüman $\beta < \alpha$ verir.
:::

::: proposition prop:onot-natural-sum (Doğal toplamın yasaları) {lean="none: planned in math3-lean with an own type of codes"}
Bütün $\alpha$, $\beta$ ve $\gamma$ kodları için:

1. $\alpha \oplus \beta = \beta \oplus \alpha$, $(\alpha \oplus \beta) \oplus \gamma = \alpha \oplus (\beta \oplus \gamma)$ ve $\alpha \oplus 0 = \alpha$ olur;
2. $\beta < \gamma$ ise $\alpha \oplus \beta < \alpha \oplus \gamma$ ve $\beta \oplus \alpha < \gamma \oplus \alpha$ olur;
3. $\alpha \oplus \beta = \alpha \oplus \gamma$ ise $\beta = \gamma$ olur;
4. $\alpha < \omega^\gamma$ ve $\beta < \omega^\gamma$ ise $\alpha \oplus \beta < \omega^\gamma$ olur.
:::

::: proof

1. Doğal sayıların toplaması bu yasalara uyduğu için, @eq:onot-count-sum gereğince iki yanda sayılar aynıdır. Aynı sayıları veren iki kod aynı sıralı listedir.
2. $\xi$, $\beta$ ile $\gamma$'nın sayılarının farklı olduğu en büyük üs olsun. @lem:onot-count gereğince $m_\beta(\xi) < m_\gamma(\xi)$. İki yana $m_\alpha$ ekleyin. $\alpha \oplus \beta$ ile $\alpha \oplus \gamma$'nın sayıları $\xi$'nin üstünde aynıdır ve $\xi$'de birincisi daha küçüktür. Bu yüzden @lem:onot-count gereğince $\alpha \oplus \beta < \alpha \oplus \gamma$. İkinci iddia madde 1'den çıkar.
3. $\beta \ne \gamma$ ise ikisinden biri daha küçüktür ve madde 2 farklı toplamlar verir.
4. Birinci üssü $\delta_1$ olan bir $\delta \ne 0$ kodu, ancak ve ancak $\delta_1 < \gamma$ ise $\omega^\gamma$'nın altındadır. $\delta_1 < \gamma$ ise birinci yer belirler. $\delta_1 \ge \gamma$ ise $\delta \ge \omega^\gamma$ olur, çünkü $\omega^\gamma$'nın yalnızca bir terimi vardır. Bu yüzden $\alpha$ ile $\beta$'nın bütün üsleri $\gamma$'nın altındadır ve $\alpha \oplus \beta$'nın üsleri bunların aynısıdır.
:::

Demek ki iki masadaki oyun $\alpha \oplus \beta$ ordinalini alır ve madde 2 gereğince her masadaki her hamle onu küçültür. Bölüm 4 bunu, bir kesmeyle biten bir türetim için kullanır. Böyle bir türetimin yükseklikleri $\alpha$ ve $\beta$ olan iki parçası vardır ve parçalardan birini kısaltan bir adım, bütünün yüksekliğini de düşürmelidir.

Olağan toplam bu yasaların yalnızca bir bölümüne uyar. Birleşmelidir ve sağda kesin artar: $\beta < \gamma$ ise $\alpha + \beta < \alpha + \gamma$ (@prop:oar-add-laws). Değişmeli değildir, çünkü $1 + \omega = \omega < \omega + 1$. Solda kesin artmaz, çünkü $0 < 1$ olduğu hâlde $0 + \omega = 1 + \omega$. @thm:onot-order-type teoreminin ispatında gördüğümüz gibi madde 4 onun için de geçerlidir. İki toplam @exr:onot-sum-below ve @exr:onot-sums-equal alıştırmalarında karşılaştırılır: $\alpha + \beta \le \alpha \oplus \beta$ olur ve ikisi ancak ve ancak hiçbir şey soğurulmuyorsa eşittir.

::: pitfall pit:onot-not-continuous (Limitler)
Doğal toplam limitlerle uyumlu değildir. $n$ sayıları $\omega$'ya doğru artar, $1 \oplus n = n + 1$ toplamları da $\omega$'ya doğru artar, ama $1 \oplus \omega = \omega + 1$'dir. Olağan toplamda ise @prop:oar-add-laws içindeki madde 7 gereğince $1 + \omega$, bütün $1 + n$ sayılarının supremumudur. Olağan toplam supremumlarla tanımlanır. Doğal toplam parçaları sayar.
:::

::: check chk:onot-natural-sum

1. $(\omega^3 + \omega) \oplus (\omega^3 + 2)$ doğal toplamını ve iki olağan toplamı hesaplayın.
2. $\alpha$, $\gamma$'dan çok daha büyükse, $\beta < \gamma$ için $\alpha \oplus \beta < \alpha \oplus \gamma$ olur mu? Bunu size ispatın hangi parçası söyler?
3. $\alpha + \beta = \beta + \alpha$ ve $\alpha + \beta < \alpha \oplus \beta$ olan $\alpha$ ve $\beta$ bulun ya da neden böyle kodların olmadığını söyleyin.
:::
