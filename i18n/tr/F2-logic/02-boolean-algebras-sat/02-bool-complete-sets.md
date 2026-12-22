---
title: Tam bağlaç kümeleri
source: content/F2-logic/02-boolean-algebras-sat/02-bool-complete-sets.md
source_hash: "82213b8f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Normal biçim teoreminin ikinci bir okunuşu var. Teorem bir formülden değil, bir tablodan başlar ve yalnızca $\neg$, $\wedge$ ve $\vee$ ile bir formül kurar. Demek ki bu üç bağlaç her tabloyu ifade edebilir. Bu kısım bu iddiayı kesinleştirir ve aynı işi yapabilen başka bağlaç kümeleri olup olmadığını sorar.

## Boole fonksiyonları

::: definition def:bool-function (Boole fonksiyonu)
$n$ argümanlı bir **Boole fonksiyonu** (Boolean function), $f \colon \{0, 1\}^n \to \{0, 1\}$ biçiminde bir fonksiyondur.
:::

::: lean def:bool-function
:::

Bölüm 1 bunlara doğruluk fonksiyonu dedi ve saydı: bunlardan $2^{2^n}$ tane vardır (@prop:plf-truth-function-count). $\operatorname{var}(\varphi) \subseteq \{p_1, \dots, p_n\}$ olan bir $\varphi$ formülünün Boole fonksiyonu $f_\varphi$'dir. Burada $v(p_i) = a_i$ olan atama için $f_\varphi(a_1, \dots, a_n) = \overline{v}(\varphi)$ olur. Bu türden iki formül, ancak ve ancak aynı fonksiyona sahipse denktir.

$k$ yerli bir bağlaç, $k$ argümanlı bir Boole fonksiyonuyla, yani tablosuyla verilir. Bölüm 1'deki beş bağlaç bu türdendir ve $\bot$ sıfır yerli bir bağlaçtır. Yeni bir örnek NAND'dir. $p \uparrow q$ diye yazılır ve değeri yalnızca iki parçanın da değeri 1 olduğunda 0'dır. F1'de bu $\neg(p \wedge q)$ idi. Burada kendi başına bir bağlaçtır.

::: definition def:bool-complete-set (Fonksiyonel olarak tam küme)
Her $n \geq 1$ için $n$ argümanlı her Boole fonksiyonu, yalnızca $S$'nin bağlaçlarını ve $p_1, \dots, p_n$ değişkenlerini kullanan bir formülün fonksiyonuysa $S$ bağlaç kümesine **fonksiyonel olarak tam** (functionally complete) denir.
:::

::: lean def:bool-complete-set
:::

::: theorem thm:bool-functional-completeness (Fonksiyonel tamlık)
$\{\neg, \wedge, \vee\}$ kümesi fonksiyonel olarak tamdır.
:::

::: proof
$f$, $n \geq 1$ argümanlı bir Boole fonksiyonu olsun. $f$ bir yerde 1 değerini alıyorsa, @thm:bool-normal-form ispatındaki $\delta$ formülü, yani $f(a) = 1$ olan $a$ satırlarından kurulan formül, $f$ fonksiyonuna sahiptir ve yalnızca $\neg$, $\wedge$, $\vee$ kullanır. $f$ sabit 0 ise $p_1 \wedge \neg p_1$ formülü $f$ fonksiyonuna sahiptir.
:::

::: lean thm:bool-functional-completeness
:::

## Diğer tam kümeler

$\neg$, $\wedge$ ve $\vee$ bağlaçları $S$ ile ifade edilebiliyorsa $S$ tamdır, çünkü bu durumda @thm:bool-functional-completeness teoremindeki formülde bunların her birinin yerine $S$ ile yazılmış karşılığını koyabiliriz. F1'de bunu birkaç küme için yaptınız (@exr:stmt-complete-sets, @exr:stmt-nand). Mantık yasalarıyla:

- $\{\neg, \wedge\}$ tamdır, çünkü $\psi \vee \chi \equiv \neg(\neg \psi \wedge \neg \chi)$. Aynı biçimde $\{\neg, \vee\}$ de tamdır;
- $\{\to, \bot\}$ tamdır, çünkü $\neg \psi \equiv \psi \to \bot$ ve $\psi \vee \chi \equiv \neg \psi \to \chi$ ve böylece $\{\neg, \vee\}$ elimizde olur;
- $\{\uparrow\}$ tamdır, çünkü $\neg \psi \equiv \psi \uparrow \psi$ ve $\psi \wedge \chi \equiv (\psi \uparrow \chi) \uparrow (\psi \uparrow \chi)$.

Son olgu donanım için önemlidir. Tek türden NAND kapılarıyla kurulmuş bir yonga her Boole fonksiyonunu hesaplayabilir; @fig:bool-nand-gates içindeki resim bunu $\neg$, $\wedge$ ve $\vee$ için gösteriyor.

::: figure fig:bool-nand-gates {fig=f2-bool-nand-gates width=0.95}
NAND kapılarından yapılmış üç devre. Solda: iki girişi de $p$ olan tek bir kapı $\neg p$ değerini hesaplar. Ortada: $p$ ve $q$'nun NAND'ini, onu değilleyen bir kapı izler ve $p \wedge q$ hesaplanır. Sağda: iki kapı $p$ ve $q$'yu değiller, üçüncü bir kapı $\neg p \uparrow \neg q$ değerini hesaplar, bu da $p \vee q$'dur.
:::

## Tam olmayan kümeler

Bir kümenin tam olmadığını ispatlamak için, küme üzerindeki her formülün sahip olduğu ama bazı Boole fonksiyonlarının sahip olmadığı bir özellik bulun. Sonra her formülün bu özelliğe sahip olduğunu formüller üzerinde tümevarımla ispatlayın.

::: proposition prop:bool-monotone-incomplete (Tam olmayan bir küme)
$\varphi$, değişkenlerden yalnızca $\wedge$, $\vee$ ve $\to$ ile kurulmuş bir formül olsun. O zaman her değişkene 1 veren $v$ ataması için $\overline{v}(\varphi) = 1$ olur. Dolayısıyla $\{\wedge, \vee, \to\}$ fonksiyonel olarak tam değildir.
:::

::: proof
$\varphi$ üzerinde tümevarımla. Bir $p$ değişkeninin değeri $v(p) = 1$'dir. $\varphi = \psi \circ \chi$ ve $\circ \in \{\wedge, \vee, \to\}$ ise tümevarım hipotezi $\psi$ ve $\chi$'ye 1 değerini verir. $1 \wedge 1$, $1 \vee 1$ ve $1 \to 1$ ise hep 1'dir. Dolayısıyla küme üzerindeki hiçbir formül, $\neg p$ fonksiyonu olan $f(a) = 1 - a$ fonksiyonuna sahip olamaz.
:::

::: lean prop:bool-monotone-incomplete
:::

$\{\wedge, \vee\}$ kümesi için ikinci bir özellik geçerlidir. $\{0, 1\}^n$ kümesini koordinat koordinat sıralayın: her $i$ için $a_i \leq b_i$ ise $a \leq b$ olsun. $a \leq b$ iken $f(a) \leq f(b)$ oluyorsa $f$ Boole fonksiyonu *monotondur*. $\wedge$ ve $\vee$ fonksiyonları monotondur ve tümevarımla, $\wedge$ ve $\vee$ içeren her formülün fonksiyonu monotondur. Aslında iki sabit dışındaki her monoton fonksiyon böyle bir formülün fonksiyonudur: @thm:bool-functional-completeness ispatında tümel evetlemelerdeki negatif literalleri silin (@exr:bool-complete-sets).

Tam olmayan her küme bu türden bir nedenle tam olmaz. Post ölçütü, bir $S$ kümesinin ancak ve ancak beş sınıfın hiçbirinin içinde yer almıyorsa tam olduğunu söyler. Bu sınıflar şunlardır: $f(0, \dots, 0) = 0$ olan fonksiyonlar, $f(1, \dots, 1) = 1$ olan fonksiyonlar, monoton fonksiyonlar, $f(1 - a_1, \dots, 1 - a_n) = 1 - f(a_1, \dots, a_n)$ olan fonksiyonlar ve 2 modülünde $c_0 + c_1 a_1 + \dots + c_n a_n$ biçimindeki fonksiyonlar. Bunu ispatlamıyoruz. @prop:bool-monotone-incomplete önermesi ikinci sınıfla ilgilidir ve @exr:bool-iff-incomplete son sınıfı kullanır.

::: check chk:bool-complete-sets
1. $p \to q$ formülünü yalnızca $\uparrow$ ile yazın.
2. $\{\vee, \bot\}$ fonksiyonel olarak tam mıdır? Her değişkene 0 veren atamayı kullanın.
3. $p \to q$ formülünün fonksiyonu monoton mudur?
:::
