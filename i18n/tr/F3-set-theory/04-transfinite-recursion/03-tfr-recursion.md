---
title: Sonlu ötesi özyineleme teoremi
source: content/F3-set-theory/04-transfinite-recursion/03-tfr-recursion.md
source_hash: "532259dd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2'deki özyineleme teoremi, bir başlangıç değerinden ve bir sonraki değer için bir kuraldan yola çıkarak $\omega$ üzerinde bir fonksiyon tanımlar. Ordinaller üzerinde daha fazlasını istiyoruz: $\alpha$ noktasındaki değer, $\alpha$'nın altındaki bütün noktalardaki değerlere bağlı olabilir. Değerler keyfî kümeler de olabilir, bu yüzden fonksiyon bir sınıftır. Önce bunu kesin hâle getiriyoruz.

## Sınıf fonksiyonları

::: definition def:tfr-class-function (Sınıf fonksiyonu)
Bir *sınıf fonksiyonu* $F$, belki parametreler içeren bir $\psi(x, y)$ formülüyle verilir. Bu formül öyledir ki her $x$ için $\psi(x, y)$ sağlayan en çok bir $y$ vardır. $F$'nin *tanım kümesi*, böyle bir $y$'nin var olduğu $x$'lerin sınıfıdır ve $F(x)$ bu $y$'dir. Tanım kümesi bir $D$ sınıfı olduğunda $F$'nin $D$ üzerinde bir sınıf fonksiyonu olduğunu söyleriz.
:::

::: lean def:tfr-class-function
:::

Bölüm 1, sınıf fonksiyonlarını değiştirme aksiyomunda kullandı (@def:zfc-replacement): $F$'nin tanım kümesinin kapsadığı bir $A$ kümesi için $F[A] = \{F(x) : x \in A\}$ görüntüsü bir kümedir. Aynı aksiyom, $F \restriction A = \{(x, F(x)) : x \in A\}$ kısıtlamasını da verir. Bu bir kümedir ve @def:zrel-function anlamında bir fonksiyondur. Bütün kümeler üzerinde $x \mapsto \{x\}$ gibi bir sınıf fonksiyonu bir küme değildir, çünkü tanım kümesi bir küme değildir.

Ordinaller üzerinde bir $F$ sınıf fonksiyonu ve bir $\alpha$ ordinali için $F \restriction \alpha$ kümesi, $F$'nin $\alpha$'nın altındaki değerlerini listeleyen fonksiyondur. Özyineleme teoremi, $F(\alpha)$'yı bu listeye uygulanan bir kural olarak verebileceğimizi söyler.

## Teorem

::: theorem thm:tfr-recursion (Sonlu ötesi özyineleme)
$G$, bütün kümeler üzerinde bir sınıf fonksiyonu olsun. Ordinaller üzerinde öyle bir $F$ sınıf fonksiyonu vardır ki
$$ F(\alpha) = G(F \restriction \alpha) \quad \text{şu ordinallerin her biri için: } \alpha . $$ {#eq:tfr-recursion}
:::

Teoremin verdiği ilkeye **sonlu ötesi özyineleme** (transfinite recursion) denir. Örneğin $g$ bir fonksiyon olduğunda $G(g)$ onun görüntü kümesi, aksi hâlde $\emptyset$ olsun. O zaman $F(\alpha) = \{F(\beta) : \beta < \alpha\}$ olur ve @thm:tfr-induction gereğince her $\alpha$ için $F(\alpha) = \alpha$ bulunur.

::: proof
Tanım kümesi $\alpha$ ordinali olan ve her $\beta < \alpha$ için $g(\beta) = G(g \restriction \beta)$ sağlayan bir $g$ fonksiyonuna *$\alpha$-yaklaşımı* diyelim. Bu, $F$'nin $\alpha$'nın altındaki bir parçasıdır. Üç iddiayı ispatlıyoruz.

*İddia 1: iki yaklaşım, ikisinin de tanımlı olduğu yerde uyuşur.* $g$ bir $\alpha$-yaklaşımı, $h$ bir $\gamma$-yaklaşımı ve $\alpha \le \gamma$ olsun. $\beta < \alpha$ için $g(\beta) = h(\beta)$ olduğunu, $\alpha$ iyi sıralaması üzerinde @thm:tfr-induction ile gösteririz. $g$ ve $h$, $\beta$'nın altında uyuşuyorsa $g \restriction \beta = h \restriction \beta$ olur, dolayısıyla $g(\beta) = G(g \restriction \beta) = G(h \restriction \beta) = h(\beta)$. Özellikle her $\alpha$ için en çok bir $\alpha$-yaklaşımı vardır.

*İddia 2: her $\alpha$ ordinali için bir $\alpha$-yaklaşımı vardır.* @thm:tfr-induction içindeki madde 2'yi kullanırız. Her $\beta < \alpha$ için bir $\beta$-yaklaşımı $g_\beta$ olduğunu varsayalım; İddia 1 gereğince bu yaklaşım tektir. $\beta \mapsto g_\beta$ kuralı $\alpha$ kümesi üzerinde bir sınıf fonksiyonudur, bu yüzden değiştirme aksiyomuyla
$$ g = \{(\beta, G(g_\beta)) : \beta < \alpha\} $$
bir kümedir ve tanım kümesi $\alpha$ olan bir fonksiyondur. $\gamma < \beta < \alpha$ olsun. O zaman $g_\beta \restriction \gamma$ bir $\gamma$-yaklaşımıdır, dolayısıyla $g_\gamma$'dır ve $g_\beta(\gamma) = G(g_\beta \restriction \gamma) = G(g_\gamma) = g(\gamma)$ olur. Yani $g \restriction \beta = g_\beta$ ve $g(\beta) = G(g_\beta) = G(g \restriction \beta)$. Böylece $g$ bir $\alpha$-yaklaşımıdır.

*İddia 3: $F$'nin tanımı.* $\psi(\alpha, y)$ şunu söylesin: $\alpha$ bir ordinaldir ve $y = G(g)$ olan bir $\alpha$-yaklaşımı $g$ vardır. İddia 1 ve 2 gereğince bu, ordinaller üzerinde $F(\alpha) = G(g_\alpha)$ olan bir $F$ sınıf fonksiyonu tanımlar. $\beta < \alpha$ için $g_\alpha \restriction \beta$ fonksiyonu $g_\beta$'dır, dolayısıyla $g_\alpha(\beta) = G(g_\beta) = F(\beta)$. Buradan $F \restriction \alpha = g_\alpha$ ve $F(\alpha) = G(F \restriction \alpha)$ bulunur.
:::

::: lean thm:tfr-recursion
:::

@fig:tfr-approximations içindeki resim yaklaşımları gösterir. Her biri bir ordinal üzerinde bir fonksiyondur ve daha uzun olan, daha kısa olanların her birini sürdürür. Bu yüzden birleşimleri bütün ordinaller üzerinde bir fonksiyondur ve bu birleşim $F$'dir. Ama bir kümeler sınıfının birleşimi genel olarak bir sınıftır, bir küme değildir ve ispat onu bir küme olarak oluşturmaz. İspat $F$'yi $\psi$ formülüyle verir.

::: figure fig:tfr-approximations {fig=f3-tfr-approximations width=0.9}
Sonlu ötesi özyinelemeyle tanımlanan bir $F$ fonksiyonuna $g_3$, $g_\omega$ ve $g_{\omega + 2}$ yaklaşımları. $g_\alpha$ yaklaşımının her $\beta < \alpha$ için bir değeri vardır. Açık renkli dikey çizgiler aynı $\beta$'daki değerleri birleştirir: iki yaklaşım ikisinin de değeri olduğu yerde uyuşur, bu yüzden her satır üstündeki satırları sürdürür. Renkli gösterilen $F$ fonksiyonu bunların birleşimidir.
:::

## Değiştirme aksiyomunun devreye girdiği yer

İddia 2, $g$ kümesini $\beta < \alpha$ için $g_\beta$ yaklaşımlarından oluşturur. $\alpha = \delta + 1$ ardıl ordinali için bunun yerine $g_\delta$'ya bir ikili ekleyebilirdik. Ama bir $\lambda$ limitinde $g_\lambda$, sonsuz sayıda yaklaşımın birleşimidir ve Zermelo'nun 1908 tarihli sisteminin aksiyomları, genel olarak hepsini içeren bir kümenin var olduğunu ispatlamaz. Değiştirme aksiyomu $\{g_\beta : \beta < \lambda\}$ kümesini verir ve teoremin vazgeçemeyeceği adım budur. Bölüm 1, değiştirme aksiyomuna ihtiyaç duyan bir küme gösterdi (@ex:zfc-replacement-tower) ve onun ispatı bu türden bir özyinelemedir.

## Teklik

::: proposition prop:tfr-recursion-unique (Çözüm tektir)
$F$ ve $F'$, ordinaller üzerinde her $\alpha$ ordinali için $F(\alpha) = G(F \restriction \alpha)$ ve $F'(\alpha) = G(F' \restriction \alpha)$ sağlayan sınıf fonksiyonları olsun. O zaman her $\alpha$ için $F(\alpha) = F'(\alpha)$ olur.
:::

::: proof
@thm:tfr-induction içindeki madde 2 ile. Her $\beta < \alpha$ için $F(\beta) = F'(\beta)$ ise $F \restriction \alpha = F' \restriction \alpha$ olur, dolayısıyla $F(\alpha) = G(F \restriction \alpha) = G(F' \restriction \alpha) = F'(\alpha)$.
:::

::: lean prop:tfr-recursion-unique
:::

## İyi temelli bir bağıntı üzerinde özyineleme

Aynı ispat, bir $A$ kümesi üzerindeki iyi temelli bir $R$ bağıntısı için de işler. Bu durumda bir $F(x)$ değeri, $x$'e ve $x$'in öncüllerindeki değerlere bağlı olabilir. $F \restriction \operatorname{pred}_R(x)$ kısıtlaması $F \restriction \alpha$'nın yerini, @prop:tfr-well-founded-induction ise @thm:tfr-induction teoreminin yerini alır.

::: theorem thm:tfr-recursion-wf (İyi temelli bir bağıntı üzerinde özyineleme)
$R$, bir $A$ kümesi üzerinde iyi temelli bir bağıntı olsun ve $G$, bütün küme ikilileri üzerinde iki değişkenli bir sınıf fonksiyonu olsun. Tanım kümesi $A$ olan ve şunu sağlayan tek bir $F$ fonksiyonu vardır:
$$ F(x) = G(x, F \restriction \operatorname{pred}_R(x)) \quad \text{şu değerlerin her biri için: } x \in A . $$
:::

::: lean thm:tfr-recursion-wf
:::

@sec:tfr-well-founded içindeki rank bir örnektir: $G(x, g)$, $g$'nin en büyük değerinin bir fazlasıdır, $g$ boşsa $0$'dır. Burada $F$ bir kümedir, çünkü tanım kümesi $A$ kümesidir. @exr:tfr-recursion-proof alıştırmasında ispatı siz yazacaksınız; orada yaklaşımlar, $A$'nın $R$ altında aşağı doğru kapalı alt kümeleri üzerinde tanımlanır.

::: check chk:tfr-recursion
1. Bir $g$ fonksiyonu için $G(g) = \bigcup \operatorname{ran} g$ olsun, başka her $x$ kümesi için $G(x) = \emptyset$ olsun. @thm:tfr-recursion içindeki $F$ fonksiyonu nedir?
2. Bir $g$ fonksiyonu için $G(g) = \{\operatorname{ran} g\}$ olsun. $F(0)$, $F(1)$ ve $F(2)$ değerlerini hesaplayın.
3. İspatın İddia 2'sinde $g$ kümesini hangi aksiyom verir? İspat bütün yaklaşımların birleşimini neden oluşturamaz?
:::
