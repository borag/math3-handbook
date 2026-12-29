---
title: Alıştırmalar
source: content/F13-proof-theory/03-ordinal-notations/exercises.md
source_hash: "587165c5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:onot-level-three {level=1}
@fig:onot-opening içindeki oyunda üç kutu yerine iki yeni kutu koyun. Düzeyi 3 olan bir kutu kaç hamleye yol açar? Oyuncu hep en küçük düzeydeki bir kutuyu kaldırıyorsa, hiçbir kutunun düzeyinin 1'in üstünde olmadığı ilk duruma kadar her durumun ordinalini yazın.
:::

::: exercise exr:onot-sort {level=1}
Şu altı kodu sıralayın: $\omega^\omega$, $\ \omega^5 \cdot 9 + \omega^4$, $\ \omega^\omega + \omega^5$, $\ \omega^{\omega \cdot 2}$, $\ \omega^{\omega + 3} \cdot 2$, $\ \omega^\omega \cdot 2$.
:::

::: exercise exr:onot-add {level=1}
$\alpha = \omega^{\omega + 1} + \omega^2 \cdot 2 + 3$ ve $\beta = \omega^{\omega + 1} \cdot 2 + \omega^3 + \omega$ olsun. $\alpha \oplus \beta$, $\alpha + \beta$ ve $\beta + \alpha$ toplamlarını hesaplayın.
:::

::: exercise exr:onot-tower-norm {level=1}
$\omega^{\omega^\omega} + \omega^2$ kodunun normunu hesaplayın ve ağacını çizin. Aynı normlu kodların en büyüğü ve en küçüğü hangisidir?
:::

::: exercise exr:onot-sum-below {level=2}
$\alpha$ ve $\beta$ kod olsun. $\alpha + \beta \le \alpha \oplus \beta$ ve $\beta \le \alpha + \beta$ olduğunu gösterin.
:::

::: exercise exr:onot-sums-equal {level=2}
$\alpha$ ve $\beta$, ikisi de $0$'dan farklı kodlar olsun. Ancak ve ancak $\alpha$'nın son üssü en az $\beta$'nın birinci üssü kadarsa $\alpha + \beta = \alpha \oplus \beta$ olduğunu gösterin. $\alpha + \beta$, $\beta + \alpha$ ve $\alpha \oplus \beta$'nın üçü birden ne zaman eşittir?
:::

::: exercise exr:onot-natural-product {level=2}
$\alpha$ ve $\beta$, üsleri $\alpha_1, \dots, \alpha_k$ ve $\beta_1, \dots, \beta_l$ olan kodlar olsun. Bunların *doğal çarpımı* $\alpha \otimes \beta$, sıralanmış $k \cdot l$ tane $\alpha_i \oplus \beta_j$ üssü olan koddur.

1. $(\omega + 1) \otimes (\omega + 1)$ doğal çarpımını ve $(\omega + 1) \cdot (\omega + 1)$ olağan çarpımını hesaplayın.
2. $\alpha \otimes \beta = \beta \otimes \alpha$ ve $\alpha \otimes (\beta \oplus \gamma) = (\alpha \otimes \beta) \oplus (\alpha \otimes \gamma)$ olduğunu gösterin.
3. $\alpha \ne 0$ ve $\beta < \gamma$ ise $\alpha \otimes \beta < \alpha \otimes \gamma$ olduğunu gösterin.
:::

::: exercise exr:onot-number-exponents {level=2}

1. Bir kodun ancak ve ancak bütün üsleri doğal sayıysa $\omega^\omega$'nın altında olduğunu gösterin. Buradan, bu biçimdeki kodların sıra tipinin $\omega^\omega$ olduğunu çıkarın.
2. En çok iki terimli ve üsleri doğal sayı olan kodların kümesinin sıra tipi nedir?
:::

::: exercise exr:onot-finite-splits {level=2}
$\alpha$ bir kod olsun. $\beta \oplus \gamma = \alpha$ olan yalnızca sonlu sayıda $(\beta, \gamma)$ ikilisi bulunduğunu gösterin ve bunların sayısı için bir formül bulun. $\omega^2 + \omega \cdot 3 + 1$ için kaç tane vardır? Aynısı olağan toplam için de doğru mudur?
:::

::: exercise exr:onot-other-choice {level=2}
Başka bir kitap $\omega^\omega$ limiti için başka bir dizi seçebilir, örneğin
$$ 1, \quad 2, \quad \omega, \quad \omega \cdot 2, \quad \omega^2, \quad \omega^2 \cdot 2, \quad \omega^3, \quad \omega^3 \cdot 2, \quad \dots $$
Yerler $0, 1, 2, \dots$ diye numaralanır. Bu dizi kesin artar ve supremumu $\omega^\omega$'dır.

1. Bu seçimle @lem:onot-norm-step içindeki madde 2'nin ve madde 3'ün geçersiz olduğunu gösterin.
2. Her $\lambda$ limiti için $\lambda[0] < \lambda[1] < \dots < \lambda$ ve supremumu $\lambda$ olacak biçimde herhangi bir dizi seçimi verilmiş olsun. $\lambda[g_\lambda(0)], \lambda[g_\lambda(1)], \dots$ dizileri madde 1, 2 ve 3'ü sağlayacak biçimde $\mathbb{N}$'den $\mathbb{N}$'ye $g_\lambda$ fonksiyonları bulunduğunu gösterin.
:::

::: exercise exr:onot-norm-sums {level=2}
$N(\alpha \oplus \beta) = N(\alpha) + N(\beta)$ ve $N(\alpha + \beta) \le N(\alpha) + N(\beta)$ olduğunu gösterin. İkinci iddiada eşitlik ne zaman geçerlidir? $N(\alpha)$, $N(\beta)$'nın 1000 katı olacak biçimde $\alpha < \beta$ kodları bulun.
:::

::: exercise exr:onot-walks {level=2}
$\alpha$'dan $n$ sayısıyla yürüyüş $\beta$'ya uğruyorsa $\alpha \to_n \beta$ yazın. (Demek ki $\alpha \to_n \alpha$.)

1. $\gamma + \xi$, $\gamma$'nın son üssünün en az $\xi$'nin birinci üssü kadar olduğu bir toplam olsun. $\xi \to_n \eta$ ise $\gamma + \xi \to_n \gamma + \eta$ olduğunu gösterin.
2. $\xi \to_n \eta$ ise $\omega^\xi \to_n \omega^\eta$ olduğunu gösterin.
3. Her $\lambda$ limiti için $\lambda[n + 1] \to_{n + 1} \lambda[n]$ olduğunu gösterin.
4. $\alpha \to_n \beta$ ise $\alpha \to_{n + 1} \beta$ olduğunu çıkarın.
:::

::: exercise exr:onot-count-codes {level=2 compute=true}
Normu 9, 10, 11 ve 12 olan kodların sayısını iki yolla hesaplayın: kodları listeleyen, `examples/F13/ordinals` içindeki `Codes` fonksiyonuyla ve @eq:onot-trees eşitliğini kullanan ve hiçbir şey listelemeyen bir programla. Normu 100 olan kodların sayısı kaç basamaklıdır?
:::

::: exercise exr:onot-lean-compare {level=2 lean=true}
@def:onot-code içindeki ifadeleri Lean'de, $0$ için bir sabiti ve $\omega^a + u$ için bir kurucusu olan tümevarımsal bir tip olarak yazın. @alg:onot-compare içindeki karşılaştırmayı ve kodlar için bir testi tanımlayın. Lean'e `decide` ile $\omega^{\omega^2 + 1} + \omega^2 \cdot 5 < \omega^{\omega^2 + 1} + \omega^3$ olduğunu ve $1 + \omega$'nın kod olmadığını kontrol ettirin. Karşılaştırmanın yalnızca eşit ifadeler için “eşit” verdiğini ve iki argüman yer değiştirirse tersine döndüğünü ispatlayın.
:::

::: exercise exr:onot-two-power {level=3}
Her kod, $\alpha_1 \ge \dots \ge \alpha_k \ge 1$ ve $n$ bir sayı olmak üzere $\alpha = \omega^{\alpha_1} + \dots + \omega^{\alpha_k} + n$ olarak yazılabilir. Bir $\xi \ge 1$ üssü için, $\xi$ bir sayıysa $\xi^- = \xi - 1$, değilse $\xi^- = \xi$ olsun. Şöyle tanımlayın:
$$ 2^\alpha = \omega^{\alpha'} \cdot 2^n \quad \text{burada} \quad \alpha' = \omega^{\alpha_1^-} + \dots + \omega^{\alpha_k^-} . $$ {#eq:onot-two-power}

1. $2^{\omega + 5}$, $2^{\omega \cdot 32}$, $2^{\omega^2 + \omega \cdot 3 + 1}$ ve $2^{\omega^\omega + \omega \cdot 2}$ kuvvetlerini hesaplayın.
2. $2^\alpha \oplus 2^\alpha = 2^{\alpha + 1}$ olduğunu gösterin.
3. $\alpha < \beta$ ise $2^\alpha < 2^\beta$ olduğunu gösterin.
4. Bu kodun değerinin, F3'teki $2^{o(\alpha)}$ ordinal kuvveti olduğunu gösterin.
5. $\mathsf{PRA}$ bu olgulardan hangilerini ispatlar?
:::

::: exercise exr:onot-no-next {level=3}
$\mathbb{N}$'nin, tipi $\omega$ olan ve şu özelliği taşıyan hesaplanabilir bir $\sqsubset$ doğrusal sıralamasını bulun: Hiçbir program her $x$ için $\sqsubset$ sıralamasında bir sonraki büyük elemanı bulmaz.
:::

::: exercise exr:onot-computable-types {level=3}
*Hesaplanabilir iyi sıralama*, $D$'yi iyi sıralayan karar verilebilir bir $\sqsubset$ bağıntısıyla birlikte karar verilebilir bir $D \subseteq \mathbb{N}$ kümesidir.

1. Hesaplanabilir iyi sıralamaların tiplerinin, ordinallerin bir başlangıç dilimini oluşturduğunu gösterin: $\alpha$ böyle bir tipse ve $\beta < \alpha$ ise $\beta$ da böyle bir tiptir.
2. $\varepsilon_0$ ve $\varepsilon_0 + 1$'in böyle tipler olduğunu gösterin.
3. Sayılabilir ordinallerin en az birinin böyle bir tip olmadığını ve bunların en küçüğünün bir limit olduğunu gösterin.
:::

::: exercise exr:onot-descent-back {level=4 source=hirst1994}
$L$, doğal sayıların bir kümesi üzerinde bir doğrusal sıralama olsun. $L$ üzerinde sonlu bir çoklu kümeyi $x_1 \ge x_2 \ge \dots \ge x_l$ listesi olarak yazarız ve listeleri @def:onot-code içindeki madde 2'deki gibi karşılaştırırız. @prop:onot-multiset-type ispatı gereğince bu, $L$ üzerindeki çoklu küme sıralamasıdır. $M_0, M_1, M_2, \dots$, kesin azalan sonsuz bir liste dizisi olsun. Amaç, $L$ içinde kesin azalan sonsuz bir dizidir. İspat, kullandığı her kümeyi adıyla belirtmelidir. *Aritmetiksel kavrama*, şunu söyleyen aksiyom şemasıdır: Aritmetiğin, verilen kümelerden de söz edebilen her formülü bir sayı kümesi tanımlar.

1. $p \ge 1$ bir yer, $s$ bir aşama olsun. İlk $p - 1$ bileşenin $s$ aşamasından başlayarak değişmediğini ve $p$ yerindeki bileşenlerin tekrar tekrar değiştiğini varsayın. $i \ge s$ olan her $M_i$'nin en az $p$ bileşeni olduğunu gösterin ve $L$ içindeki diziyi bulun.
2. Şimdi böyle bir yer olmadığını varsayın. Her $p$ için, bir aşamadan başlayarak bütün listelerin en az $p$ bileşeni olduğunu ve $p$ yerindeki bileşenin bir aşamadan başlayarak hep aynı $c_p$ sayısı olduğunu gösterin. $c_1, c_2, \dots$ dizisini hangi formül tanımlar?
3. $q_i$, $M_i$ ile $c$ dizisinin farklı olduğu ilk yer olsun. Bu yerin var olduğunu, $M_i$'nin orada $c$'ninkinden büyük bir bileşeni bulunduğunu ve $q_i$'nin sonsuza gittiğini gösterin.
4. $c$'nin sonsuz sayıda yerde kesin azaldığını gösterin.
5. $c$ dizisine bir küme olarak nerede ihtiyaç duyarsınız ve bu dizi, @def:ahier-jump anlamında $(M_i)$ dizisinden ne kadar uzaktır? İspat, “$X$ bir iyi sıralamaysa $\omega^X$ bir iyi sıralamadır” önermesi hakkında ne söyler?
:::
