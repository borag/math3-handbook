---
title: Hopf monoidleri
source: content/F14-monoidal-categories/04-hopf-algebras/06-hpfm-hopf-monoids.md
source_hash: "99a46387"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Hopf cebirinin aksiyomları resimlerdir. $\otimes$'i, birim nesneyi ve bir çaprazlamayı kullanırlar. Dolayısıyla onları herhangi bir simetrik monoidal kategoride okuyabiliriz. Kümelerde ne söylerler?

## Tanım

::: definition def:hpfm-hopf-monoid (Hopf monoidi)
$\mathcal{C}$, simetrisi $\sigma$ olan bir simetrik monoidal kategori olsun. $\mathcal{C}$ içinde bir **Hopf monoidi** (Hopf monoid), bir $(\mu, \eta)$ monoid yapısı, bir $(\Delta, \varepsilon)$ komonoid yapısı ve bir $S \colon H \to H$ morfizması olan bir $H$ nesnesidir; öyle ki
$$ \Delta \circ \mu = (\mu \otimes \mu) \circ (1 \otimes \sigma \otimes 1) \circ (\Delta \otimes \Delta) , \quad \Delta \circ \eta = \eta \otimes \eta , \quad \varepsilon \circ \mu = \varepsilon \otimes \varepsilon , \quad \varepsilon \circ \eta = 1_I , $$ {#eq:hpfm-bimonoid}
$$ \mu \circ (S \otimes 1) \circ \Delta = \eta \circ \varepsilon = \mu \circ (1 \otimes S) \circ \Delta . $$ {#eq:hpfm-hopf-monoid}
:::

Vektör uzaylarındaki bir Hopf monoidi bir Hopf cebiridir. @prop:hpfm-convolution içindeki evrişim monoidi her monoidal kategoride vardır. Dolayısıyla @thm:hpfm-antipode ispatı, resimlerle yazıldığında, her Hopf monoidi için geçerlidir.

::: proposition prop:hpfm-set-hopf (Kümelerdeki Hopf monoidleri gruplardır)
$\mathcal{C}$, $\otimes = \times$ ve $I = 1$ ile, sonlu çarpımları olan bir kategori olsun. $\mathcal{C}$ içindeki bir Hopf monoidi, şu eşitlikleri sağlayan bir $S \colon H \to H$ morfizması olan bir $H$ monoid nesnesiyle aynı şeydir:
$$ \mu \circ (S, 1_H) = \eta \circ \varepsilon = \mu \circ (1_H, S) \colon H \to H . $$
$\mathcal{C} = \mathsf{Set}$ için bunlar gruplardır.
:::

::: proof
@prop:hpfm-set-comonoid gereğince $H$ nesnesinin, $\Delta$ köşegeniyle verilen tek bir komonoid yapısı vardır ve her morfizma bir komonoid morfizmasıdır. $H \times H$ nesnesinin de yalnız bir komonoid yapısı vardır, dolayısıyla $(1 \otimes \sigma \otimes 1) \circ (\Delta \otimes \Delta)$ onun köşegenidir. Demek ki $\mu$ ve $\eta$ komonoid morfizmalarıdır ve bunlar @eq:hpfm-bimonoid içindeki dört eşitliktir. Her monoid nesnesi için geçerlidirler. $(S \times 1) \circ \Delta = (S, 1_H)$ olduğundan @eq:hpfm-hopf-monoid aksiyomu yukarıda ayrı satırda yazılan eşitliktir. Kümelerde $S(h) h = 1 = h S(h)$ diye okunur.
:::

Böyle bir $S$'si olan bir monoid nesnesine *grup nesnesi* denir. Topolojik uzaylarda grup nesneleri topolojik gruplardır. Önerme, gruplardan Hopf cebirlerine geçiş adımını açıklar. Kümelerde her nesne tek bir yolla kopyalanabilir, bu yüzden kimse $\Delta$ yazmaz. Vektör uzaylarında böyle bir kopyalama yoktur ve $\Delta$ verinin bir parçası olur.

Bütün resimleri baş aşağı çevirirsek aksiyomlar değişmez. Demek ki $\mathcal{C}$ içindeki bir Hopf monoidi, $\mu, \eta$ ile $\Delta, \varepsilon$'un rolleri yer değiştirmiş olarak, $\mathcal{C}^{\mathrm{op}}$ içinde de bir Hopf monoididir. @sec:hpfm-frobenius bunu dual uzaylar için kullanır.

## Bir ters dönüşüm olarak antipot

Sonlu bir monoidin grup olup olmadığını kontrol etmek için çarpım tablosuna bakabilirsiniz: her satır bir permütasyon olmalıdır. Bir tek dönüşümle söylersek bu, $(x, y) \mapsto (x, xy)$'dir. Bir grup için bu, $G \times G$'nin birebir örten bir dönüşümüdür, bir kaymadır; @fig:hpfm-shear onu $\mathbb{Z}/5$ için gösteriyor.

::: figure fig:hpfm-shear {fig=f14-hpfm-shear width=0.95}
$\mathbb{Z}/5 \times \mathbb{Z}/5$ üzerinde $(x, y) \mapsto (x, x + y)$ dönüşümü. $x$ sütunu $x$ adım yukarı kaydırılır ve yukarıdan çıkan aşağıdan geri gelir. Renkler soldaki karenin satırlarını işaretler.
:::

::: theorem thm:hpfm-shear (Hopf olmak, kaymanın birebir örten olması demektir)
$H$ bir bicebir olsun ve şöyle tanımlayalım:
$$ \beta \colon H \otimes H \to H \otimes H , \qquad \beta(x \otimes y) = \sum x_1 \otimes x_2 y . $$ {#eq:hpfm-shear}
O zaman $H$, ancak ve ancak $\beta$ birebir örten ise bir Hopf cebiridir. Bu durumda $\beta^{-1}(x \otimes y) = \sum x_1 \otimes S(x_2) y$ ve $S(x) = (\varepsilon \otimes 1)(\beta^{-1}(x \otimes 1))$ olur.
:::

::: proof
*$S$'den $\beta^{-1}$'e.* $\gamma(x \otimes y) = \sum x_1 \otimes S(x_2) y$ olsun. O zaman
$$ \beta(\gamma(x \otimes y)) = \sum x_1 \otimes x_2 S(x_3) y = \sum x_1 \otimes \varepsilon(x_2) y = x \otimes y , $$
ve aynı biçimde $\gamma(\beta(x \otimes y)) = \sum x_1 \otimes S(x_2) x_3 y = x \otimes y$ olur. Demek ki $\beta$ birebir örtendir.

*$\beta^{-1}$'den $S$'ye.* $\beta$'nın tersi $\gamma$ olsun. Plan şudur: $\beta$'nın iki özelliği $\gamma$'ya geçer ve bunlar $\gamma$'yı bir $S$ için yukarıdaki biçimde olmaya zorlar. Sonra aksiyomu okuruz.

$\beta$ dönüşümü, ikinci çarpanın sağ tarafında $z$ ile çarpmayı korur: $\beta(x \otimes yz) = \beta(x \otimes y)(1 \otimes z)$. Birinci çarpandaki $\Delta$'yı da korur. Kobirleşme gereğince aşağıdaki eşitliğin her iki yanı $x \otimes y$'yi $\sum x_1 \otimes x_2 \otimes x_3 y$'ye gönderir:
$$ (\Delta \otimes 1) \circ \beta = (1 \otimes \beta) \circ (\Delta \otimes 1) . $$
İki özelliğin her iki yandan $\gamma$ ile bileşkesini alın. $\gamma(x \otimes yz) = \gamma(x \otimes y)(1 \otimes z)$ ve
$$ (\Delta \otimes 1) \circ \gamma = (1 \otimes \gamma) \circ (\Delta \otimes 1) . $$ {#eq:hpfm-shear-colinear}
elde ederiz. $S(x) = (\varepsilon \otimes 1)(\gamma(x \otimes 1))$ olsun. $x \otimes 1$'deki @eq:hpfm-shear-colinear eşitliğine $1 \otimes \varepsilon \otimes 1$'i uygulayın. Sol yan, kobirim yasası gereğince $\gamma(x \otimes 1)$ olur. Sağ yan $\sum x_1 \otimes S(x_2)$ olur. Birinci özellikle
$$ \gamma(x \otimes y) = \sum x_1 \otimes S(x_2) y . $$
elde edilir. Şimdi $\beta(\gamma(x \otimes 1)) = x \otimes 1$, $\sum x_1 \otimes x_2 S(x_3) = x \otimes 1$ olduğunu söyler. $\varepsilon \otimes 1$'i uygulayarak $\sum x_1 S(x_2) = \varepsilon(x) 1$ elde edin. Aynı biçimde $\gamma(\beta(x \otimes 1)) = x \otimes 1$, $\sum S(x_1) x_2 = \varepsilon(x) 1$ verir. Demek ki $S$ bir antipottur.
:::

::: example ex:hpfm-shear (Bir cebir üzerinde iki koçarpım)
1. $x$, $K[x]$ içinde ilkel olsun. $K[x] \otimes K[x] \cong K[x, y]$ içinde $\beta$ dönüşümü $f(x, y)$'yi $f(x + y, y)$'ye gönderir. Bu, tersi $f(x, y) \mapsto f(x - y, y)$ olan bir değişken dönüşümüdür. Demek ki $\beta$ birebir örtendir.
2. $x$, $K[x]$ içinde grup benzeri olsun. O zaman $\beta(x^m \otimes x^n) = x^m \otimes x^{m + n}$ olur. $x \otimes 1$ elemanı görüntüde değildir ve antipot yoktur.
:::

Teoremin koşulunda $S$ geçmez. Dolayısıyla teorem, antipodu bilinmeyen bir bicebir için bir testtir. Sonlu boyutlu bir $H$ için $\beta$ dönüşümü bir kare matristir ve test bir determinanttır. İspat yalnızca aksiyomları kullanır, dolayısıyla “birebir örten” yerine “izomorfizma” konarak her simetrik monoidal kategoride geçerlidir.

::: check chk:hpfm-hopf-monoids
1. @prop:hpfm-set-hopf ispatı, $\otimes$'in çarpım olmasını nerede kullanır?
2. $H = K[G]$ için $\beta$ ve $\beta^{-1}$'i taban üzerinde yazın.
3. Çarpmayla $M = \{0, 1\}$ monoidi için $K[M] \otimes K[M]$'nin, $\beta$ altındaki görüntüleri aynı olan farklı iki taban vektörünü bulun.
:::
