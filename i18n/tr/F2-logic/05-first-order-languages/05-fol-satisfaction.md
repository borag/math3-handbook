---
title: Sağlama
source: content/F2-logic/05-first-order-languages/05-fol-satisfaction.md
source_hash: "c591f8f7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yapı bir dilin sembollerine anlam verir ama değişkenlere vermez. $x < y$ formülü, $(\mathbb{N}, <)$ içinde $x$ ve $y$ için bazı değerlerde doğru, bazılarında yanlıştır. Bu yüzden önce değişkenlerin değerlerini sabitleriz. Sonra her terimin değeri ve her formülün doğruluğu özyineleme ile gelir. Bir önerme formülünün $\overline{v}(\varphi)$ değeri de bir doğruluk ataması $v$'den böyle gelmişti.

## Değişken atamaları ve terimlerin değerleri

::: definition def:fol-assignment (Değişken ataması)
$\mathfrak{A}$, evreni $A$ olan bir yapı olsun. $\mathfrak{A}$ için bir **değişken ataması** (variable assignment), değişkenler kümesinden $A$'ya giden bir $s$ fonksiyonudur. Bir $x$ değişkeni ve bir $a \in A$ elemanı için $s(x \mid a)$ ataması, $x$ dışındaki her değişkende $s$ ile aynı olan ve $x$'te $a$ değerini alan atamadır.
:::

::: lean def:fol-assignment
:::

Yani $s(x \mid a)(x) = a$ ve $y \neq x$ için $s(x \mid a)(y) = s(y)$ olur. $s(x \mid a)(y \mid b)$ ataması önce $x$'i, sonra $y$'yi değiştirir. $x \neq y$ ise iki değişikliğin sırası önemli değildir ve $s(x \mid a)(y \mid b) = s(y \mid b)(x \mid a)$ olur. $x = y$ ise ikinci değişiklik geçerli olur: $s(x \mid a)(x \mid b) = s(x \mid b)$.

::: proposition prop:fol-term-value (Bir terimin değeri)
$\mathfrak{A}$ bir yapı ve $s$, $\mathfrak{A}$ için bir atama olsun. Terimlerden $A$'ya giden ve aşağıdaki koşulları sağlayan tek bir $t \mapsto t^{\mathfrak{A}}[s]$ fonksiyonu vardır:

1. her $x$ değişkeni için $x^{\mathfrak{A}}[s] = s(x)$;
2. her $c$ sabit sembolü için $c^{\mathfrak{A}}[s] = c^{\mathfrak{A}}$;
3. her $n$-li $f$ fonksiyon sembolü ve $t_1, \dots, t_n$ terimleri için $(f t_1 \cdots t_n)^{\mathfrak{A}}[s] = f^{\mathfrak{A}}(t_1^{\mathfrak{A}}[s], \dots, t_n^{\mathfrak{A}}[s])$.
:::

::: proof
Üç madde, değeri terimler üzerinde özyinelemeyle tanımlar. @thm:fol-unique-readability gereğince her terim üç biçimden tek birindedir ve parçaları belirlidir. Bu yüzden özyineleme, @thm:plf-recursion-formulas teoreminin ispatındaki gibi tek bir fonksiyon verir.
:::

::: lean prop:fol-term-value
:::

$t^{\mathfrak{A}}[s]$ elemanı, $t$'nin $\mathfrak{A}$ içinde $s$ altındaki *değeri*dir. @ex:fol-term örneğindeki $(x + S(0)) \cdot y$ terimi için $\mathfrak{N}$ içinde $s(x) = 2$ ve $s(y) = 3$ alalım. Maddeler önce $0^{\mathfrak{N}}[s] = 0$, sonra $S(0)^{\mathfrak{N}}[s] = 1$, sonra $(x + S(0))^{\mathfrak{N}}[s] = 3$ verir ve değer $3 \cdot 3 = 9$ olur. Hesap, @fig:fol-term-tree içindeki resimde görülen oluşum ağacını yapraklardan köke doğru izler. @fig:fol-structure-tables içindeki resimde verilen $\mathfrak{A}$ yapısında kapalı $f(f(c))$ terimi her atama altında $f^{\mathfrak{A}}(f^{\mathfrak{A}}(0)) = f^{\mathfrak{A}}(1) = 2$ değerini alır.

## Tarski'nin tanımı

::: definition def:fol-satisfaction (Sağlama)
$\mathfrak{A}$ bir $\mathcal{L}$-yapısı olsun. $\mathcal{L}$'nin $\varphi$ formülleri ile $\mathfrak{A}$ için $s$ atamaları arasındaki, “$\mathfrak{A}$, $\varphi$'yi $s$ altında sağlar” diye okunan **sağlama bağıntısı** (satisfaction relation) $\mathfrak{A} \models \varphi[s]$, $\varphi$ üzerinde özyineleme ile şöyle tanımlanır:

1. $\mathfrak{A} \models \bot[s]$ hiçbir $s$ için doğru değildir;
2. $t_1^{\mathfrak{A}}[s] = t_2^{\mathfrak{A}}[s]$ olduğunda $\mathfrak{A} \models (t_1 = t_2)[s]$;
3. $(t_1^{\mathfrak{A}}[s], \dots, t_n^{\mathfrak{A}}[s]) \in R^{\mathfrak{A}}$ olduğunda $\mathfrak{A} \models R(t_1, \dots, t_n)[s]$;
4. $\mathfrak{A} \models \psi[s]$ doğru olmadığında $\mathfrak{A} \models \neg \psi[s]$;
5. $\mathfrak{A} \models \psi[s]$ ve $\mathfrak{A} \models \chi[s]$ olduğunda $\mathfrak{A} \models (\psi \wedge \chi)[s]$; $\vee$, $\to$ ve $\leftrightarrow$ için de aynısı, kendi doğruluk tablolarıyla;
6. her $a \in A$ için $\mathfrak{A} \models \psi[s(x \mid a)]$ olduğunda $\mathfrak{A} \models \forall x \, \psi[s]$;
7. bir $a \in A$ için $\mathfrak{A} \models \psi[s(x \mid a)]$ olduğunda $\mathfrak{A} \models \exists x \, \psi[s]$.
:::

::: lean def:fol-satisfaction
:::

Madde 1 ile 5, @thm:plf-valuation-extension teoremindeki önerme kurallarıdır; değişkenlerin yerinde atomik formüller vardır. Madde 6 ve 7 yenidir. Atamayı değiştirirler: $\forall x \, \psi$ formülüne $s$ altında karar vermek için $\psi$'ye başka birçok atama altında karar veririz, $A$'nın her elemanı için bir atama. Böylece özyineleme her $\psi$ formülü için onu sağlayan bütün atamaların kümesini tanımlar ve bunu bütün atamalar için aynı anda yapar. Tanım, değerleri atama kümelerinde olan, @thm:plf-recursion-formulas anlamında formüller üzerinde bir özyinelemedir; @prop:fol-formula-readability onu iyi tanımlı yapar.

Tanım, niceleyicileri F1'in de kullandığı üst dilin “her ... için” ve “bazı ... için” sözleriyle açıklar. Onları daha basit bir şeye indirgemez. Amacı başkadır: bir yapıda doğruluğun ne olduğunu bütün formüller için bir kerede sabitler, böylece bütün formüller hakkındaki teoremleri tümevarımla ispatlayabiliriz.

::: example ex:fol-satisfaction (İki sonlu yapıda cümleler)
@fig:fol-structure-tables içindeki resimde verilen $\mathfrak{A}$ yapısında:

1. $\mathfrak{A} \models \forall x \, R(x, f(x))$, çünkü $(a, f^{\mathfrak{A}}(a))$ ikilileri $(0, 1)$, $(1, 2)$, $(2, 3)$ ve $(3, 1)$'dir ve her biri $R^{\mathfrak{A}}$ içindedir.
2. $\mathfrak{A} \models \exists x \, \forall y \, \neg R(y, x)$, tanık $x = 0$ ile: $R^{\mathfrak{A}}$ tablosunun $0$ sütununda $1$ yoktur.
3. $\mathfrak{A} \models \forall x \, \neg (f(x) = c)$, çünkü $f^{\mathfrak{A}}$ $1$, $2$, $3$ ve $1$ değerlerini alır, $0$'ı asla almaz. Bu yüzden $\mathfrak{A} \models \forall x \, \exists y \, (f(y) = x)$ ifadesi $x = 0$'da bozulur: $f^{\mathfrak{A}}$ fonksiyonu örten değildir.
4. $\mathfrak{A} \models \forall x \, \forall y \, (R(x, y) \to R(y, x))$ ifadesi $x = 0$ ve $y = 1$'de bozulur.

@fig:fol-digraph-structure içindeki resimde verilen $\mathfrak{G}$ çizgesinde her köşeden çıkan bir ayrıt vardır, bu yüzden $\mathfrak{G} \models \forall x \, \exists y \, E(x, y)$. $d$ köşesine gelen ayrıt yoktur, bu yüzden $\forall y \, \exists x \, E(x, y)$ cümlesi $\mathfrak{G}$ içinde yanlıştır. Niceleyicilerin sırası önemlidir.
:::

@fig:fol-satisfaction-recursion içindeki resim, dört elemanlı sıralamada $\forall x \, \exists y \, (x < y)$ formülü üzerinde özyinelemenin işleyişini gösterir. Her $\forall$ ve her $\exists$ evren üzerinde dallanır ve yapraklar tam atamalar altındaki atomik formüllerdir.

::: figure fig:fol-satisfaction-recursion {fig=f2-fol-satisfaction-recursion width=0.95}
$\forall x \, \exists y \, (x < y)$ formülünün $(\{0, 1, 2, 3\}, <)$ içinde sağlanması. Kök, $x$'in $a$ değerine göre dallanır ve her $\exists y$ düğümü $y$'nin $b$ değerine göre dallanır. Bir yaprak, $s(x \mid a)(y \mid b)$ altındaki $x < y$ atomik formülüdür, doğru ya da yanlıştır. Yapraklarından biri doğruysa $\exists y$ düğümü doğrudur. $a = 3$ için hiçbir yaprak doğru değildir, bu yüzden kök yanlıştır.
:::

## Yalnızca serbest değişkenler önemlidir

$\exists y \, (x < y)$ formülünün $s$ altındaki doğruluğu $s(x)$'e bağlıdır, başka hiçbir şeye bağlı değildir: $s(y)$ değeri madde 7'de değiştirilir ve öbür değişkenler formülde geçmez. Bu genel olarak doğrudur.

::: theorem thm:fol-coincidence (Çakışma lemması)
$\mathfrak{A}$ bir yapı, $\varphi$ bir formül, $s_1$ ve $s_2$ de $\operatorname{FV}(\varphi)$ üzerinde aynı olan atamalar olsun. O zaman $\mathfrak{A} \models \varphi[s_1]$ ancak ve ancak $\mathfrak{A} \models \varphi[s_2]$.
:::

::: proof
Önce terimler için aynı olguya ihtiyacımız var: $s_1$ ve $s_2$, $\operatorname{var}(t)$ üzerinde aynıysa $t^{\mathfrak{A}}[s_1] = t^{\mathfrak{A}}[s_2]$. Bu, terimler üzerinde tümevarımla çıkar (@exr:fol-coincidence-terms). Şimdi iddiayı $\varphi$ üzerinde tümevarımla, bütün $s_1$, $s_2$ ikilileri için aynı anda ispatlayalım.

$R(t_1, \dots, t_n)$ atomik formülü için @lem:fol-free-variables gereğince $\operatorname{FV}(\varphi)$ her $i$ için $\operatorname{var}(t_i)$'yi içerir. Böylece her $i$ için $t_i^{\mathfrak{A}}[s_1] = t_i^{\mathfrak{A}}[s_2]$ olur ve madde 3'ün iki tarafı aynıdır. $t_1 = t_2$ ve $\bot$ formülleri benzerdir. $\operatorname{FV}(\psi)$ ve $\operatorname{FV}(\chi)$, $\operatorname{FV}((\psi \circ \chi))$'nin alt kümeleri olduğundan bağlaçlar tümevarım hipotezinden çıkar.

$\varphi = \forall x \, \psi$ olsun, yani $\operatorname{FV}(\varphi) = \operatorname{FV}(\psi) \setminus \{x\}$. Her $a \in A$ için $s_1(x \mid a)$ ve $s_2(x \mid a)$ atamaları $\operatorname{FV}(\psi)$ üzerinde aynıdır: $x$'te ikisi de $a$ değerini alır ve $\operatorname{FV}(\psi)$'nin her öbür değişkeninde, orada aynı olan $s_1$ ve $s_2$ ile aynıdırlar. Tümevarım hipotezine göre her $a$ için $\mathfrak{A} \models \psi[s_1(x \mid a)]$ ancak ve ancak $\mathfrak{A} \models \psi[s_2(x \mid a)]$. Böylece madde 6'nın iki koşulu aynıdır. $\exists x \, \psi$ durumu, madde 7 ile aynı biçimde gösterilir.
:::

::: lean thm:fol-coincidence
:::

Bir $\sigma$ cümlesi için $\operatorname{FV}(\sigma)$ boştur, bu yüzden bütün atamalar onun üzerinde aynıdır. O zaman ya her atama $\sigma$'yı sağlar ya da hiçbiri sağlamaz. Her atama $\sigma$'yı sağlıyorsa $\mathfrak{A} \models \sigma$ yazarız ve $\sigma$'nın $\mathfrak{A}$ içinde *doğru* olduğunu söyleriz, aksi durumda $\sigma$ $\mathfrak{A}$ içinde yanlıştır. Böylece bir cümle, F1'deki bir önerme gibi, bir yapıda doğru ya da yanlıştır.

Bir $\varphi(x_1, \dots, x_n)$ formülü ve $a_1, \dots, a_n \in A$ elemanları için, her $i$ için $s(x_i) = a_i$ olan bir $s$ ataması ile $\mathfrak{A} \models \varphi[s]$ olduğunda $\mathfrak{A} \models \varphi[a_1, \dots, a_n]$ yazarız. @thm:fol-coincidence gereğince $s$'nin öbür değişkenlerdeki seçimi önemli değildir. Örneğin $\mathfrak{N} \models \exists z \, (x + S(z) = y)[2, 5]$, tanık $z = 2$ ile. Genel olarak $\mathfrak{N} \models \exists z \, (x + S(z) = y)[a, b]$ ancak ve ancak $a < b$ ise doğrudur. Formül, sıralamayı yalnızca $+$ ve $S$ ile tanımlar. Bölüm 9, formüllerin bu biçimde tanımladığı kümeleri inceler.

## Program ile sağlama

Sonlu bir yapı için tanım bir algoritmadır. Her madde daha küçük formüller hakkında sonlu sayıda soru sorar, madde 6 ve 7 de her elemanı sırayla dener.

::: algorithm alg:fol-eval (Sonlu bir yapıda sağlama)
Girdi: evreni $\{0, 1, \dots, n - 1\}$ olan sonlu bir $\mathfrak{A}$ yapısı, bir $\varphi$ formülü ve $\varphi$'nin değişkenleri üzerinde bir $s$ ataması. Çıktı: $\mathfrak{A} \models \varphi[s]$ olup olmadığı.

1. $\varphi$ atomik ise terimlerinin değerlerini @prop:fol-term-value ile hesaplayın ve madde 2'yi ya da 3'ü test edin; $\bot$ yanlış verir
2. $\varphi$, $\neg \psi$ ya da $(\psi \circ \chi)$ ise $\psi$'yi ve $\chi$'yi $s$ altında değerlendirin ve bağlacın doğruluk tablosunu uygulayın
3. $\varphi$, $\exists x \, \psi$ ise: $a = 0, 1, \dots, n - 1$ için $\psi$'yi $s(x \mid a)$ altında değerlendirin ve doğru veren ilk $a$'da doğru döndürün; hiçbiri doğru vermezse yanlış döndürün
4. $\varphi$, $\forall x \, \psi$ ise: $a = 0, 1, \dots, n - 1$ için $\psi$'yi $s(x \mid a)$ altında değerlendirin ve yanlış veren ilk $a$'da yanlış döndürün; hiçbiri yanlış vermezse doğru döndürün
:::

$\varphi$'nin $k$ niceleyici altında bulunan bir alt formülü en çok $n^k$ kez değerlendirilir: bu $k$ değişkenin değerlerinin her seçimi için bir kez. Böylece algoritma en çok $|\varphi| \cdot n^{\operatorname{qd}(\varphi)}$ alt formülü değerlendirir; burada $|\varphi|$, $\varphi$'nin uzunluğudur. Maliyet niceleyici derinliğiyle hızla büyür: $100$ elemanlı bir yapıda dört iç içe niceleyicili bir cümle en çok $10^8$ adım ister. examples/F2/fol içindeki `Sat` fonksiyonu algoritmayı uygular. Niceleyiciler için olan kısmı `s` eşlemesini yerinde değiştirir ve sonunda eski değeri geri koyar:

```go file=examples/F2/fol/eval.go region=eval
want := f.Kind == Ex // ∃ looks for an element that satisfies the body, ∀ for one that does not
old, had := s[f.Var]
found := false
for a := 0; a < m.N && !found; a++ {
    s[f.Var] = a // the assignment s(x | a)
    found = m.Sat(f.A, s) == want
}
if had {
    s[f.Var] = old
} else {
    delete(s, f.Var)
}
return found == want
```

Testler @ex:fol-satisfaction örneğindeki cümleleri kontrol eder. $\mathbb{Z}_5$ içinde $\forall x \, (\neg (x = 0) \to \exists y \, (x \cdot y = 1))$ ve $\forall x \, \forall y \, (x \cdot y = 0 \to (x = 0 \vee y = 0))$ cümlelerinin doğru, $\forall x \, \exists y \, (y \cdot y = x)$ cümlesinin ise yanlış olduğunu doğrularlar, çünkü $2$ sayısı $5$ modülünde bir kare değildir.

Sonsuz bir yapıda madde 6 ve 7 sonsuz sayıda eleman üzerinde dolaşır ve tanım bir algoritma vermez. Bu, tanımın bir kusuru değildir. Bölüm 11, $\mathfrak{N}$ içinde doğru olan cümleler kümesinin bir aritmetik formülle tanımlanamayacağını bile gösterir.

::: check chk:fol-satisfaction
1. $\mathfrak{A}$ içinde $\exists x \, R(x, x)$ ve $\forall x \, (\neg (x = c) \to \exists y \, R(y, x))$ cümlelerine karar verin.
2. $\mathfrak{G}$ içinde $\forall x \, \forall y \, (E(x, y) \to \neg E(y, x))$ ve $\exists x \, \forall y \, \neg E(y, x)$ cümlelerine karar verin.
3. $(\{0, 1, 2, 3\}, <)$ içinde $s(x) = 1$ ve $s(y) = 0$ olsun. $\exists y \, (x < y)[s]$ ve $(x < y)[s]$ ifadelerine karar verin ve iki cevabın $s(y)$'yi kullanışlarının neden farklı olduğunu açıklayın.
:::
