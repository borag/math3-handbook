---
title: Tamlık bölgelerinin kesirler cisimleri
source: content/A4-rings/03-domains-fractions/05-idom-fractions.md
source_hash: "6c43ad8e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eşlik eden cilt, rasyonel sayıları tam sayılardan kurdu. Bir rasyonel sayı, $b \neq 0$ olan $(a, b)$ tam sayı ikililerinin bir sınıfıdır ve $(a, b)$ ile $(c, d)$ ikilileri, $ad = bc$ olduğunda aynı rasyonel sayıyı verir (@def:rat-pair). Bu kurulum yalnızca değişmeli halkanın kurallarını ve sadeleştirmeyi kullanır. Bu yüzden her tamlık bölgesi için çalışır ve tamlık bölgesini içeren bir cisim verir.

## İkililer üzerindeki bağıntı

$R$ bir tamlık bölgesi olsun ve $R^{*} = R \setminus \{0\}$ olsun. İkinci bileşeni sıfırdan farklı $(a, b)$ ikililerinin $R \times R^{*}$ kümesi üzerinde bağıntıyı şöyle tanımlayalım:
$$ (a, b) \sim (c, d) \quad \text{koşul: } \quad ad = bc . $$

::: proposition prop:idom-pairs-relation (Bağıntı bir denklik bağıntısıdır)
$\sim$ bağıntısı, $R \times R^{*}$ üzerinde bir [[equivalence-relation|denklik bağıntısıdır]].
:::

::: proof
Bağıntı yansıyandır, çünkü $ab = ba$. Simetriktir, çünkü $ad = bc$ eşitliğinden $cb = da$ çıkar. Geçişkenlik için $ad = bc$ ve $cf = de$ olsun. Birinci eşitliği $f$ ile çarpın ve ikinciyi kullanın: $adf = bcf = bde$. Buradan $d(af - be) = 0$ bulunur. $d \neq 0$ ve $R$ bir tamlık bölgesi olduğundan $af = be$ olur ve $(a, b) \sim (e, f)$ elde edilir.
:::

::: lean prop:idom-pairs-relation
:::

Bu, eşlik eden cildin ispatının kelimesi kelimesine aynısıdır. Halka kurallarının ötesindeki tek adım $d$'nin sadeleştirilmesidir. Bu adım olmadan bağıntı geçişken olmaz. $\mathbb{Z}/6$ içinde ikinci bileşeni sıfırdan farklı bütün ikililere izin verin. O zaman $1 \cdot 3 = 1 \cdot 3$ olduğundan $(1, 1) \sim (3, 3)$ olur ve $3 \cdot 1 = 3 \cdot 3 = 3$ olduğundan $(3, 3) \sim (3, 1)$ olur. Ama $1 \cdot 1 \neq 1 \cdot 3$ olduğundan $(1, 1) \not\sim (3, 1)$ olur. @fig:idom-pairs içindeki resim ikilileri iki durumda da gösterir.

::: figure fig:idom-pairs {fig=a4-idom-pairs width=0.95}
Solda: $b \neq 0$ olan $(a, b)$ tam sayı ikilileri; $b$ yatay, $a$ dikey olarak çizilmiştir. $\tfrac12$ sınıfı, $0$'dan geçen bir doğru üzerindeki işaretli $(1, 2)$, $(2, 4)$, $(3, 6)$ noktalarının ve bunların negatiflerinin kümesidir. Sağda: $\mathbb{Z}/6$ içindeki $b \neq 0$ olan $(a, b)$ ikilileri. Boyalı hücreler $(3, 3)$ ile bağıntılı ikililerdir. Bunlardan ikisi, $(1, 1)$ ve $(3, 1)$, daire içine alınmıştır: birbiriyle bağıntılı değildirler.
:::

$(a, b)$ ikilisinin [[equivalence-class|denklik sınıfını]] $\frac{a}{b}$ ya da $a/b$ ile yazarız. Yani ancak ve ancak $ad = bc$ ise $a/b = c/d$ olur. Özellikle her $c \neq 0$ için $a/b = ac/bc$ olur.

## İşlemler

Sınıflar üzerinde okuldaki toplamı ve çarpımı tanımlarız:
$$ \frac{a}{b} + \frac{c}{d} = \frac{ad + bc}{bd}, \qquad \frac{a}{b} \cdot \frac{c}{d} = \frac{ac}{bd} . $$ {#eq:idom-frac-ops}
Burada $R$ bir tamlık bölgesi olduğundan $bd \neq 0$ olur, bu yüzden sağ taraflar $R \times R^{*}$ içindeki ikililerin sınıflarıdır. $R$'nin tamlık bölgesi olmasına ihtiyaç duyduğumuz ikinci yer burasıdır.

İşlemler iyi tanımlıdır: sonuç, seçtiğimiz ikililere bağlı değildir. $a/b = a'/b'$ olsun, yani $ab' = a'b$. Çarpım için $ac \cdot b'd = a'c \cdot bd$ olur, çünkü her iki taraf da $ab'cd$'ye eşittir. Toplam için
$$ (ad + bc)b'd = ab'd^2 + bb'cd = a'bd^2 + bb'cd = (a'd + b'c)bd . $$
Böylece $(a, b)$ ve $(a', b')$ için sonuçlar aynıdır. Aynı akıl yürütme ikinci ikili için de geçerlidir.

::: definition def:idom-field-of-fractions (Kesirler cismi)
$R$ bir tamlık bölgesi olsun. $a, b \in R$ ve $b \neq 0$ olmak üzere $a/b$ sınıflarının, @eq:idom-frac-ops işlemleriyle birlikte $\operatorname{Frac} R$ kümesine $R$'nin **kesirler cismi** (field of fractions) denir.
:::

::: lean def:idom-field-of-fractions
:::

::: theorem thm:idom-fraction-field (Kesirler cismi bir cisimdir)
$R$ bir tamlık bölgesi olsun.

1. $\operatorname{Frac} R$, sıfırı $0/1$ ve birim elemanı $1/1$ olan bir cisimdir.
2. $\iota : R \to \operatorname{Frac} R$, $\iota(a) = a/1$ dönüşümü birebir bir halka homomorfizmasıdır.
3. $\operatorname{Frac} R$'nin her elemanı, $R$ içindeki bazı $a$ ve $b \neq 0$ için $\iota(a)\iota(b)^{-1}$ biçimindedir.
:::

::: proof
1. Değişmeli halkanın kuralları sınıflar için geçerlidir, çünkü her biri $a, b, c, d, e, f$ cinsinden ifadeler arasındaki bir özdeşliktir. Örneğin dağılma özelliğinin iki tarafı da, $b$ çarpanı $a/b = ac/bc$ ile sadeleştirildikten sonra $(acf + ade)/(bdf)$ ifadesine indirgenir. Kontroller, $\mathbb{Z}$ yerine $R$ alınarak @prop:rat-pair-field-ops içindeki kontrollerdir. Sonra $1 \cdot 1 \neq 0 \cdot 1$ olduğundan $1/1 \neq 0/1$ olur. $a/b \neq 0/1$ olsun. O zaman $a \neq 0$ olur, dolayısıyla $b/a$ bir sınıftır ve $(a/b)(b/a) = ab/ba = 1/1$ olur. Demek ki $\operatorname{Frac} R$ bir cisimdir.
2. @eq:idom-frac-ops gereğince $a/1 + c/1 = (a + c)/1$ ve $(a/1)(c/1) = ac/1$ olur, ayrıca $\iota(1) = 1/1$ olur. $a/1 = 0/1$ ise $a \cdot 1 = 0 \cdot 1$ olur, yani $a = 0$. Böylece $\iota$'nın çekirdeği $0$'dır.
3. $a/b = (a/1)(1/b)$ olur ve $1/b$, $b/1$'in tersidir.
:::

::: lean thm:idom-fraction-field
:::

Rasyonel sayılarda olduğu gibi $a$ ile $a/1$ özdeşleştirilir. O zaman $R$, $\operatorname{Frac} R$ içinde bir alt halkadır ve $a/b = ab^{-1}$ bu cisimde bir orandır.

## Örnekler

::: example ex:idom-fraction-fields (Kesirler cisimleri)
1. $\operatorname{Frac} \mathbb{Z} = \mathbb{Q}$. Bu, eşlik eden cildin kurulumudur.
2. $F$ bir cisimse $\operatorname{Frac} F = F$ olur. Gerçekten de her $a/b$ sınıfı $(ab^{-1})/1$'e eşittir, çünkü $a \cdot 1 = b \cdot ab^{-1}$.
3. Bir $F$ cismi için $\operatorname{Frac} F[x]$, $g \neq 0$ olan $f/g$ polinom oranlarının $F(x)$ cismidir. $F = \mathbb{R}$ için bunlar, biçimsel oranlar olarak okuldaki rasyonel fonksiyonlardır. A2, $\mathbb{Q}(x)$ ve $\mathbb{F}_p(x)$ ile tanışmıştı.
4. Ayrıca $\operatorname{Frac} \mathbb{Z}[x] = \mathbb{Q}(x)$ olur, çünkü $f/g = (mf)/(mg)$ olur ve ortak bir $m$ paydası katsayılardaki bütün kesirleri temizler.
:::

Kuadratik tam sayılar halkası için kesirler cisminin somut bir biçimi vardır. $x$ ve $y \neq 0$, $\mathbb{Z}[\sqrt d]$ içinde olsun. O zaman @sec:idom-quadratic içindeki gibi $x/y = x\bar y/N(y)$ olur ve $N(y)$ sıfırdan farklı bir tam sayıdır. Böylece her oran, rasyonel $r$ ve $s$ ile $r + s\sqrt d$ biçimindedir.

::: example ex:idom-gaussian-fractions (Q(i) cismi)
$\mathbb{Q}(i)$, $r, s \in \mathbb{Q}$ olmak üzere $r + si$ karmaşık sayılarının kümesi olsun. Bu, $\mathbb{C}$'nin bir alt cismidir: çarpımlar altında kapalıdır ve $(r + si)^{-1} = (r - si)/(r^2 + s^2)$ olur. İki Gauss tam sayısının her oranı bu cismin içindedir. Örneğin
$$ \frac{1 + 2i}{3 - i} = \frac{(1 + 2i)(3 + i)}{(3 - i)(3 + i)} = \frac{1 + 7i}{10} = \frac{1}{10} + \frac{7}{10}i . $$
Tersine, $r$ ve $s$'nin ortak bir $m$ paydası için $r + si = (a + bi)/m$ olur. Böylece $\mathbb{Q}(i)$, $x$ ve $y$ elemanları $\mathbb{Z}[i]$ içinde olan $x/y$ oranlarının kümesidir ve $\operatorname{Frac} \mathbb{Z}[i]$, $\mathbb{Q}(i)$'nin bir kopyasıdır. @sec:idom-universal bunu kesinleştirir, @exr:idom-frac-gaussian ise bunu ispatlar. Aynı biçimde $\operatorname{Frac} \mathbb{Z}[\sqrt 2]$, rasyonel $r$ ve $s$ ile $r + s\sqrt 2$ gerçek sayılarının $\mathbb{Q}(\sqrt 2)$ cisminin bir kopyasıdır.
:::

@sec:idom-localization kısmındaki @fig:idom-tower içindeki resim bu halka çiftlerinden üçünü çizer: $\mathbb{Q}$ içinde $\mathbb{Z}$, $\mathbb{Q}(i)$ içinde $\mathbb{Z}[i]$ ve $F(x)$ içinde $F[x]$.

::: pitfall pit:idom-frac-needs-domain (Yalnızca tamlık bölgelerinin kesirler cismi vardır)
Sıfır bölenleri olan bir halka bir cismin içinde bulunamaz, çünkü bir cismin alt halkası bir tamlık bölgesidir. Bu yüzden kurulum $\mathbb{Z}/6$ için bozulmalıdır ve iki yerde bozulur: bağıntı geçişken değildir ve iki paydanın $bd$ çarpımı $0$ olabilir. @sec:idom-localization yalnızca bazı paydaları kullanır ve bu da her iki sorunu önler.
:::

::: check chk:idom-fractions
1. $\operatorname{Frac} \mathbb{Z}$ içinde $(2, 6)$, $(-1, -3)$, $(5, 15)$ ve $(3, 1)$ ikililerinden hangileri $(1, 3)$ ile bağıntılıdır?
2. $\mathbb{Q}(x)$ içinde $\dfrac{1}{x} + \dfrac{1}{x + 1}$ ve $\dfrac{x}{x + 1} \cdot \dfrac{x + 1}{x^2}$ ifadelerini hesaplayın.
3. $\dfrac{2 + i}{1 + i}$ ve $\dfrac{1}{1 + \sqrt 2}$ sayılarını $r + si$ ve $r + s\sqrt 2$ biçimlerinde yazın.
:::
