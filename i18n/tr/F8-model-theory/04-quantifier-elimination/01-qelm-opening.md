---
title: Bir kümenin gölgesi
source: content/F8-model-theory/04-quantifier-elimination/01-qelm-opening.md
source_hash: "b34c5237"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x^2 + bx + c = 0$ hakkındaki soru her cisimde anlamlıdır. Formül aynı kalır, ama gölge değişir. Bu kısım gölgeyi üç cisim üzerinde hesaplar ve rasyonel sayılar üzerinde, hiçbir elemenin betimleyemeyeceği bir kümeyle karşılaşır.

## Bir niceleyici bir izdüşümdür

$\varphi(x, y)$, $x$'in bir değişken ve $y$'nin $n$ değişkenli bir sıralı olduğu bir formül olsun. Bu formül $\varphi(\mathfrak{M}) \subseteq M^{1 + n}$ kümesini tanımlar. $\exists x \, \varphi(x, y)$ formülü, en az bir $a \in M$ için $(a, b) \in \varphi(\mathfrak{M})$ olan bütün $b \in M^n$'lerin kümesini tanımlar. Bu, $\varphi(\mathfrak{M})$'nin, birinci koordinatı unutan izdüşüm altındaki görüntüsüdür. Ona $\varphi(\mathfrak{M})$'nin *gölgesi* diyoruz.

Bir formülün kuruluşundaki öbür adımların izdüşüme ihtiyacı yoktur. $\neg$, $\wedge$ ve $\vee$ sembolleri tümleyeni, kesişimi ve birleşimi verir. Dolayısıyla niceleyicisi olmayan bir formül, atomik formüllerin kümelerinden bu üç işlemle kurulan bir küme tanımlar. $\exists x$ niceleyicisini elemek, bir gölgeyi bu yolla betimlemek demektir.

## Üç cisim

::: example ex:qelm-three-fields (Çözülebilen ikinci dereceden denklemler)
İçinde $2 \neq 0$ olan bir cisim üzerinde $S = \{(b, c) : \text{en az bir } x \text{ için } x^2 + bx + c = 0\}$ olsun. Şu eşitlik vardır:
$$ 4 (x^2 + bx + c) = (2x + b)^2 - (b^2 - 4c) . $$
Demek ki bir çözüm, ancak ve ancak $b^2 - 4c$ cisimde bir kareyse vardır: $d^2 = b^2 - 4c$ eşitliğinden $x = (d - b) / 2$ çözümünü elde ederiz.

1. $\mathbb{C}$ içinde her sayı bir karedir, dolayısıyla $S$ bütün düzlemdir. Niceleyicisi olmayan formül $b = b$'dir.
2. $\mathbb{R}$ içinde kareler $\geq 0$ olan sayılardır, dolayısıyla $S$, $b^2 \geq 4c$ kümesidir. Formül sıralamayı kullanır. $\exists x \, (x^2 + bx + c = 0)$ formülü ise kullanmaz.
3. $\mathbb{Q}$ içinde $b^2 - 4c$ sayısı bir rasyonel sayının karesi olmalıdır. $(1, -1)$ noktası $b^2 \geq 4c$ koşulunu sağlar, ama $S$ içinde değildir, çünkü $\sqrt{5}$ rasyonel değildir.
:::

@fig:qelm-three-fields üç cevabı aynı noktalarda gösterir.

::: figure fig:qelm-three-fields {fig=f8-qelm-three-fields width=0.98}
$\lvert b \rvert, \lvert c \rvert \leq 4$ olan tam sayılar için $(b, c)$ noktaları. Dolu bir nokta, $x^2 + bx + c = 0$ denkleminin o cisimde bir çözümü olduğu anlamına gelir. Eğri $b^2 = 4c$'dir. Resim, koordinatları tam sayı olmayan noktaları göstermez. $\mathbb{Q}$ üzerinde, eğrinin altındaki her noktanın yakınında iki türden de noktalar vardır.
:::

$\mathbb{R}$ ve $\mathbb{C}$ üzerinde niceleyiciyi bir formülden eleyebildik. Bunun bütün formüller için yapılabildiği, Bölüm 5 ve 6'nın konusudur. $\mathbb{Q}$ üzerinde ise daha bu formülde olmaz.

::: proposition prop:qelm-rational-squares (Rasyonel sayılar üzerinde eleme yoktur)
$(\mathbb{Q}, +, -, \cdot, 0, 1, <)$ sıralı cisminde niceleyicisi olmayan hiçbir formül, parametrelerle bile, $x^2 + bx + c = 0$ denkleminin bir çözümü olan $(b, c)$ ikililerinin $S$ kümesini tanımlamaz.
:::

::: proof
$\theta(b, c)$'nin $S$'yi tanımladığını varsayalım. O zaman $\theta(0, c)$, $-c$'nin bir rasyonel kare olduğu $c$ sayılarının $S_0$ kümesini tanımlar. Yalnızca $c$ değişkenini içeren, parametreli bir atomik formül, rasyonel katsayılı bir $p$ polinomu için $p(c) = 0$'a ya da $p(c) > 0$'a denktir. $p$, $0$ değilse sonlu sayıda gerçek kökü vardır ve $\mathbb{R}$'deki ara değer teoremi (@thm:intermediate-value) gereğince komşu iki kök arasında işareti değişmez. $\theta(0, c)$ içinde geçen, $0$'dan farklı bütün polinomların köklerini alın. $u$ bunların hepsinden küçük olsun. O zaman $\theta(0, c)$'nin doğruluk değeri bütün $c < u$ rasyonel sayıları için aynıdır. Ama bu $S_0$ için yanlıştır. $-n^2 < u$ olan bir $n \geq 1$ tam sayısı seçin. O zaman $-n^2 \in S_0$ ve, $\sqrt{2}$ rasyonel olmadığından, $-2n^2 \notin S_0$ olur.
:::

İspat bir örüntü gösterir. Bir değişkenli, niceleyicisi olmayan bir formül yalnızca yalın kümeler tanımlayabilir. Dolayısıyla bir teoride ancak bütün tanımlanabilir kümeleri aynı anlamda yalınsa niceleyici eleme vardır. Niceleyici eleme varsa da tanımlanabilir kümeleri biliriz.

## Dile bağlı olan nedir

Sıralama için sembolü olmayan $\mathbb{R}$ cisminde $S$ kümesi yine tanımlanabilirdir, ama $b^2 \geq 4c$ elimizde yoktur. Yine $b = 0$ koyun. Sıralama olmadan $c$'deki bir atomik formül $p(c) = 0$ der, dolayısıyla sonlu bir kümeyi ya da $\mathbb{R}$'nin tamamını tanımlar. O zaman niceleyicisi olmayan bir formül sonlu bir kümeyi ya da sonlu bir kümenin tümleyenini tanımlar. $-c$'nin bir kare olduğu $c$'lerin kümesi $c \leq 0$ yarım doğrusudur ve bunların hiçbiri değildir. Demek ki niceleyici bu formülden $\mathbb{R}$ cisminde elenemez, ama sıralı cisimde elenebilir. İki yapının tanımlanabilir kümeleri aynıdır, çünkü $u \leq v$, ancak ve ancak $v - u$ bir kareyse geçerlidir (@ex:dfn-reals). Eleme, kümelerin olduğu kadar dilin de bir özelliğidir.

::: check chk:qelm-opening

1. $\mathbb{R}$ üzerinde $xy = 1$ kümesinin $y$ ekseni üzerindeki gölgesini ve $x^2 + y^2 = 1$'in gölgesini bulun. İkisini de niceleyicisiz yazın.
2. $\lvert c \rvert \leq 10$ olan hangi $c$ tam sayıları için $x^2 + 3x + c = 0$'ın rasyonel bir çözümü vardır?
3. İki elemanlı cisim üzerinde hangi $(b, c)$ için $x^2 + bx + c = 0$'ın bir çözümü vardır? @ex:qelm-three-fields örneğindeki formül neden işe yaramaz?
:::
