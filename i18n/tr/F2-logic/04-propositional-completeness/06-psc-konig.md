---
title: König lemması
source: content/F2-logic/04-propositional-completeness/06-psc-konig.md
source_hash: "c462e2c2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:psc-compactness kısmındaki kompaktlık ispatı türetimlerden geçiyordu. Bu kısım yalnızca atamaları kullanan bir ispat verir. Sağlayan atamayı her seferinde bir değişken ekleyerek kurar ve sonsuz ikili dizgi ağaçları hakkında bir lemmaya ihtiyaç duyar: König lemması.

## İkili dizgilerin ağaçları

İkili dizgi, $0$ ve $1$ sembollerinden oluşan sonlu bir dizidir. Boş dizginin uzunluğu $0$'dır. @sec:plf-formulas kısmındaki gibi, bir $\sigma$ dizgisi $\sigma \tau$ dizgisinin başlangıç dilimidir. Bir $\sigma$ dizgisi için $\sigma 0$ ve $\sigma 1$ dizgileri onun iki çocuğudur.

::: definition def:psc-string-tree (İkili dizgiler ağacı)
Bir üyesinin her başlangıç dilimi yine kendi üyesi olan, ikili dizgilerden oluşan bir $T$ kümesine **ikili dizgiler ağacı** (tree of binary strings) denir. $T$'nin üyelerine düğüm denir.
:::

::: lean def:psc-string-tree
:::

Yani boş olmayan bir ağaç boş dizgiyi, yani kökünü içerir. Bütün ikili dizgilerin kümesi bir ağaçtır, uzunluğu en çok $5$ olan dizgilerin kümesi de öyledir. $11$ içermeyen dizgilerin kümesi de bir ağaçtır: böyle bir dizginin başlangıç dilimi de $11$ içermez. $\{1, 10\}$ kümesi ağaç değildir, çünkü $1$'in başlangıç dilimi olan boş dizgiyi içermez.

::: definition def:psc-infinite-path (Sonsuz yol)
Bir $T$ ikili dizgiler ağacından geçen *sonsuz yol*, her $n$ için $b_0 b_1 \dots b_{n - 1}$ dizgisi $T$'de olacak biçimde $0$ ve $1$'lerden oluşan sonsuz bir $b = (b_0, b_1, b_2, \dots)$ dizisidir.
:::

::: lean def:psc-infinite-path
:::

Sonsuz yol, $\mathbb{N}$'den $\{0, 1\}$'e bir fonksiyondur (@def:sequence). Sonsuz yolu olan bir ağaç sonsuzdur, çünkü yolun her uzunluktaki başlangıç dilimini içerir. Lemma karşıtını verir.

::: theorem thm:psc-konig (König lemması)
Her sonsuz ikili dizgiler ağacının bir sonsuz yolu vardır.
:::

::: proof
$T$'nin bir $\sigma$ düğümüne, $T$'nin sonsuz çoklukta üyesinin başlangıç dilimi $\sigma$ ise büyük diyelim. Kök büyüktür, çünkü $T$'nin her üyesinin başlangıç dilimi boş dizgidir ve $T$ sonsuzdur.

$\sigma$ büyük olsun. $T$'nin başlangıç dilimi $\sigma$ olan her üyesi ya $\sigma$'nın kendisidir, ya başlangıç dilimi $\sigma 0$'dır, ya da başlangıç dilimi $\sigma 1$'dir. Bunlar birleşimi sonsuz olan üç kümedir ve ilkinin tek bir üyesi vardır. Bu yüzden diğer ikisinden biri sonsuzdur. Diyelim ki $\sigma 0$ için olan küme sonsuz. Bu küme boş değildir ve $\sigma 0$ üyelerinin başlangıç dilimidir, dolayısıyla $\sigma 0 \in T$ ve $\sigma 0$ büyüktür. Yani her büyük düğümün büyük bir çocuğu vardır.

$b_n$'yi özyinelemeyle tanımlayalım: $b_0 \dots b_{n - 1} 0$ büyükse $b_n = 0$, değilse $b_n = 1$. $n$ üzerinde tümevarımla, her $n$ için $b_0 \dots b_{n - 1}$ dizgisi büyüktür. Boş dizgi büyüktür ve $b_0 \dots b_{n - 1}$ büyükse çocuklarından biri büyüktür, özyineleme de büyük bir çocuğu seçer. Her büyük dizgi $T$'dedir, dolayısıyla $b$, $T$'den geçen bir sonsuz yoldur.
:::

::: lean thm:psc-konig
:::

Dallanması sonlu olan sonsuz bir ağacın bir yol boyunca derinlemesine de sonsuz olması gerektiğini söyleyen bu sonuca **König lemması** (König's lemma) denir. @fig:psc-binary-tree, $11$ içermeyen dizgilerin ağacını ve sonsuz yollarından birini gösteriyor. İspat yolu sonlu sürede kurmaz. Bir düğümün büyük olup olmadığına karar vermek için altındaki sonsuz çoklukta düğüm hakkında bilgi sahibi olmamız gerekir.

::: figure fig:psc-binary-tree {fig=f2-psc-binary-tree width=0.9}
$11$ içermeyen ikili dizgilerin ağacı, $4$ derinliğe kadar çizilmiş, solda $0$, sağda $1$ ile. Her düğüm kendi dizgisiyle etiketlenmiştir ve $11$ içeren dizgiler ağaçta değildir (açık renk). İşaretli çizgi, $0, 1, 0, 1, \dots$ sonsuz yolunun başlangıcıdır. Bu yolun her düğümü büyüktür.
:::

## König lemmasından kompaktlık

$\Gamma$, $p_0, p_1, \dots$ değişkenlerindeki formüllerden oluşan bir küme olsun. $\sigma = \sigma_0 \dots \sigma_{n - 1}$ ikili dizgisini kısmi bir atama olarak okuyun: $i < n$ için $p_i$'ye $\sigma_i$ değerini verir, diğer değişkenlere değer vermez. Bir $\varphi$ formülünün bütün değişkenleri $p_0, \dots, p_{n - 1}$ arasındaysa $\varphi$, $\sigma$ tarafından karara bağlanır. O zaman $\sigma$, @prop:plf-coincidence gereğince $\varphi$'ye bir değer verir.

$\Gamma$'nın *kısmi atamalar ağacı*, $\sigma$'nın karara bağladığı $\Gamma$ formüllerinden hiçbirinin $\sigma$ altında $0$ değerini almadığı $\sigma$ dizgilerinden oluşan $T_\Gamma$ kümesidir. Bu bir ağaçtır: $\sigma$, $\tau$'nun başlangıç dilimiyse $\sigma$'nın karara bağladığı her formülü $\tau$ da aynı değerle karara bağlar, bu yüzden $\tau \in T_\Gamma$ olması $\sigma \in T_\Gamma$ olmasını gerektirir.

::: theorem thm:psc-compactness-konig (König lemmasıyla kompaktlık)
Sonlu sağlanabilir her formül kümesi sağlanabilirdir.
:::

::: proof
$\Gamma$ sonlu sağlanabilir olsun. $T_\Gamma$'nın her $n$ uzunluğunda bir düğümü olduğunu gösterelim. $\Gamma_n$, $\Gamma$'nın uzunluğu $n$ olan dizgilerin karara bağladığı formüllerinin kümesi olsun. $\Gamma_n$ sonsuz olabilir ama uzunluğu $n$ olan yalnızca $2^n$ dizgi vardır. Her $\varphi \in \Gamma_n$ için $S_\varphi$, $\varphi$'nin altında $1$ değerini aldığı uzunluğu $n$ olan dizgilerin kümesi olsun. Böyle kümelerin sayısı en çok $2^{2^n}$'dir. Bir $S_\varphi$ olarak ortaya çıkan her $S$ kümesi için $S_\varphi = S$ olan bir $\varphi \in \Gamma_n$ formülü seçelim ve $\Delta$ bu seçilen formüllerin sonlu kümesi olsun. O zaman uzunluğu $n$ olan bir dizgi, ancak ve ancak $\varphi \in \Delta$ olan bütün $S_\varphi$ kümelerindeyse $\varphi \in \Gamma_n$ olan bütün $S_\varphi$ kümelerindedir. $\Delta$ sonlu olduğundan bir $u$ ataması onu sağlar. $\sigma = u(p_0) \dots u(p_{n - 1})$ dizgisi $\Delta$'yı sağlar, dolayısıyla $\Gamma_n$'yi de sağlar. $\sigma$'nın bir başlangıç diliminin karara bağladığı her formül $\Gamma_n$'dedir, bu yüzden $\sigma \in T_\Gamma$.

Böylece $T_\Gamma$ sonsuzdur ve @thm:psc-konig gereğince bir $b$ sonsuz yolu vardır. $v(p_i) = b_i$ olsun. Her $\varphi \in \Gamma$ sonlu çoklukta değişken içerir, dolayısıyla bir $n$ için $b_0 \dots b_{n - 1}$ tarafından karara bağlanır. Bu dizgi $T_\Gamma$'dadır, bu yüzden $\varphi$ onun altında $0$ değerini almaz ve $\overline{v}(\varphi) = 1$ olur. Yani $v$, $\Gamma$'yı sağlar.
:::

::: lean thm:psc-compactness-konig
:::

Sonlu bir $\Gamma$ için $T_\Gamma$ bir arama ağacıdır. Kökten başlayan derinlik öncelikli arama, bir formül yanlış olur olmaz o düğümü keser ve $\Gamma$'nın tamamını karara bağlayan ilk düğümde durur. @fig:psc-partial-assignments küçük bir örnekte aramayı gösteriyor ve examples/F2/sat içindeki `Branch` fonksiyonu bunu yürütür:

```go file=examples/F2/sat/countermodel.go region=branch
nodes++
for _, g := range at[n] {
    if g.Eval(v) == 0 {
        return false // the node is cut: a formula of Γ is false under it
    }
}
if n == len(vars) {
    return true // a branch of full length
}
for _, b := range []int{0, 1} {
    v[vars[n]] = b
    if walk(n + 1) {
        return true
    }
}
delete(v, vars[n])
return false
```

Burada `at[n]`, $\Gamma$'nın $n$ derinliğinde karara bağlanan ve daha önce karara bağlanmayan formüllerini listeler. Bu, birim yayılımı ve saf literaller olmadan DPLL algoritmasının aramasıdır.

::: figure fig:psc-partial-assignments {fig=f2-psc-partial-assignments width=0.8}
$\Gamma = \{p \vee q, \neg p, q \to r\}$ kümesinin kısmi atamalar ağacı, değişkenler $p$, $q$, $r$ sırasında. Çarpı, altında $\Gamma$'nın bir formülünün yanlış olduğu bir düğümü işaretler ve o formül yanına yazılmıştır. $1$ düğümü $\neg p$ ile, $00$ düğümü $p \vee q$ ile, $010$ düğümü $q \to r$ ile kesilir. $011$ dalı (işaretli) $\Gamma$'yı sağlar. Arama altı düğümü ziyaret eder ve $1$ düğümünün alt ağacına hiç girmez.
:::

## Haritaları boyamak ve düzlemi döşemek

Harita, bazı çiftleri komşu olan ülkelerden oluşan bir kümedir. Dört renkle boyama, komşu ülkeler farklı renk alacak biçimde her ülkeye $1$, $2$, $3$, $4$ renklerinden birini verir. Dört renk teoremi, düzlemde çizilmiş ve ülkeleri bağlantılı olan sonlu çoklukta ülkeli her haritanın dört renkle boyanabileceğini söyler. İspatı birçok durumu bilgisayarla denetler ve biz onu vermiyoruz.

::: example ex:psc-four-colors (Sonsuz haritalar)
Düzlemdeki bir haritanın sayılabilir çoklukta $C_0, C_1, \dots$ ülkesi olsun. Her $C_i$ ülkesi ve her $c \in \{1, 2, 3, 4\}$ rengi için “$C_i$ ülkesinin rengi $c$” diye okunan $p_{i, c}$ değişkenlerini alalım. $\Gamma$ her $i$ için $p_{i, 1} \vee p_{i, 2} \vee p_{i, 3} \vee p_{i, 4}$ formülünü ve $c \neq d$ için $\neg (p_{i, c} \wedge p_{i, d})$ formüllerini içersin. Komşu her $C_i$ ve $C_j$ çifti için $\Gamma$, her $c$ için $\neg (p_{i, c} \wedge p_{j, c})$ formülünü içersin. $\Gamma$'nın sonlu bir alt kümesi sonlu çoklukta ülkeden söz eder. Bu ülkeler sonlu bir harita oluşturur ve dört renk teoremi gereğince bu haritanın dört renkle bir boyaması vardır, bu boyama alt kümeyi sağlar. Kompaktlıkla $\Gamma$ sağlanabilirdir ve sağlayan bir atama bütün haritayı boyar.
:::

Karo, dört kenarının her birinde bir renk bulunan birim karedir. Sonlu bir karo kümesi seçelim. Hücreler, köşeleri $\mathbb{Z}^2$'de olan birim karelerdir ve her hücreyi sol alt köşesi $(x, y)$ ile adlandırırız. Düzlemin bir bölgesinin döşemesi, bölgenin her hücresine bir karonun bir kopyasını döndürmeden koyar. Ortak kenarı olan iki hücrenin bu kenardaki rengi aynı olmalıdır. @fig:psc-tiles üç karoluk bir küme ve bir karenin bir döşemesini gösteriyor.

::: proposition prop:psc-tiling (Düzlemi döşemek)
Sonlu bir karo kümesi her $n \geq 1$ için $n \times n$ hücrelik her kareyi döşesin. O zaman bütün düzlemi döşer.
:::

::: proof
Karolar $t_1, \dots, t_k$ olsun. Her $(x, y)$ hücresi ve her $j \leq k$ için “$(x, y)$ hücresinde $t_j$ var” diye okunan bir $p_{x, y, j}$ değişkeni alalım. $\Gamma$, her $(x, y)$ hücresi için şunları içersin:

1. $p_{x, y, 1} \vee \dots \vee p_{x, y, k}$ ve $i \neq j$ için $\neg (p_{x, y, i} \wedge p_{x, y, j})$;
2. $t_i$'nin sağ kenarı ile $t_j$'nin sol kenarı farklı renkteyse $\neg (p_{x, y, i} \wedge p_{x + 1, y, j})$;
3. $t_i$'nin üst kenarı ile $t_j$'nin alt kenarı farklı renkteyse $\neg (p_{x, y, i} \wedge p_{x, y + 1, j})$.

Sağlayan bir atama, düzlemin bir döşemesidir. $\Gamma$'nın sonlu bir alt kümesi sonlu çoklukta hücreden söz eder ve bu hücreler bir $n$ için $n \times n$ hücrelik bir karenin içindedir. O karenin, doğru yere kaydırılmış bir döşemesi alt kümeyi sağlar. Kompaktlıkla $\Gamma$ sağlanabilirdir.
:::

::: figure fig:psc-tiles {fig=f2-psc-tiles width=0.95}
Solda: her kenarında bir renk olan üç karoluk bir küme. Sağda: bu karolarla $4 \times 4$ hücrelik bir karenin döşemesi. Her iç kenar boyunca iki hücrenin rengi aynıdır. @prop:psc-tiling gereğince, böyle bütün kareleri döşeyen bir karo kümesi düzlemi döşer.
:::

İspatta karelerin döşemelerinin birbiriyle uyuşması gerekmez: $10 \times 10$ karenin bir döşemesi, $5 \times 5$ karenin seçilen döşemesini genişletmek zorunda değildir. Kompaktlık düzlemin tek bir döşemesini bulur ve König lemması bunun nasıl olduğunu açıklar. $(0, 0)$ çevresindeki $1, 3, 5, \dots$ boyutlu karelerin döşemeleri dallanması sonlu bir ağaç oluşturur ve bir sonsuz yol düzlemin bir döşemesidir. Sonlu her karo kümesinin düzlemi döşeyip döşemediğine karar veren bir algoritma yoktur. F5 hesaplama teorisinin bu tür sorularını ele alır.

::: check chk:psc-konig
1. En çok iki tane $1$ sembolü içeren ikili dizgilerin kümesi bir ağaç mıdır? Sonsuz yolu var mıdır?
2. @fig:psc-partial-assignments içinde arama $00$'dan sonra hangi düğümü ziyaret eder?
3. @ex:psc-four-colors örneğindeki haritanın ülkelerinin sayılabilir çoklukta olması, ispatımızda neden gerekir?
:::
