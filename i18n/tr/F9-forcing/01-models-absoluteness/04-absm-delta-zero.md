---
title: Sınırlı formüller
source: content/F9-forcing/01-models-absoluteness/04-absm-delta-zero.md
source_hash: "fc1da6ee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Önceki kısımdaki testler, “$x \subseteq y$” ya da “$f$, $A$ için bir seçim fonksiyonudur” ifadelerinin $M$'de ve $\mathbf{V}$'de aynı anlama gelmesini gerektiriyordu. Şimdi bunu, belirli bir biçimdeki bütün formüller için bir kerede ispatlayalım.

::: definition def:absm-absolute (Mutlak formül)
$M \subseteq N$ sınıflar olsun. Bir $\varphi(x_1, \dots, x_n)$ formülüne $M, N$ için **mutlak formül** (absolute formula) denir, eğer bütün $a_1, \dots, a_n \in M$ için şu doğruysa:
$$ \varphi^M(a_1, \dots, a_n) \iff \varphi^N(a_1, \dots, a_n) . $$
Yalnızca $M$'den $N$'ye olan gerektirme geçerliyse $\varphi$'ye *yukarı doğru mutlak* denir. Yalnızca $N$'den $M$'ye olan geçerliyse *aşağı doğru mutlak* denir. $N = \mathbf{V}$ için “$M$ için mutlak” deriz.

$F$, bir $\psi(\bar{x}, y)$ formülüyle verilen bir sınıf fonksiyonu olsun. $F$'nin tanım kümesindeki bütün $\bar{a} \in M$ için $F(\bar{a}) \in M$ ise ve $\psi$, $M$ için mutlaksa, $F$'ye $M$ *için mutlak* denir.
:::

“$M$ için mutlak”, F3'teki “$M$, $\varphi$'yi yansıtır” ile aynıdır (@def:cum-reflects).

## Sınırı olan niceleyiciler

::: definition def:absm-delta-zero ($\Delta_0$ formülü)
Şu kurallarla kurulan formüllerin her birine **kümeler kuramının $\Delta_0$ formülü** (Δ₀ formula of set theory) ya da *sınırlı* formül denir.

1. $x \in y$ ve $x = y$ atomik formülleri $\Delta_0$'dır.
2. $\varphi$ ve $\psi$ $\Delta_0$ ise $\neg \varphi$, $\varphi \wedge \psi$, $\varphi \vee \psi$, $\varphi \to \psi$ ve $\varphi \leftrightarrow \psi$ de $\Delta_0$'dır.
3. $\varphi$ $\Delta_0$ ise ve $x$, $y$ farklı değişkenlerse, $\exists x\, (x \in y \wedge \varphi)$ ve $\forall x\, (x \in y \to \varphi)$ $\Delta_0$'dır. Bunları $\exists x \in y\ \varphi$ ve $\forall x \in y\ \varphi$ diye yazarız.
:::

F2'de aynı kavram aritmetik için vardır; orada sınır $x < y$'dir (@def:pa-delta-zero).

::: theorem thm:absm-delta-zero ($\Delta_0$ formülleri mutlaktır)
$M$ geçişken bir sınıf ve $\varphi$ bir $\Delta_0$ formülü olsun. O zaman $\varphi$, $M$ için mutlaktır.
:::

Bu bir şemadır: her $\varphi$ için bir teorem. İspatı kümeler hakkında hiçbir aksiyom kullanmaz.

::: proof
$\varphi$ üzerinde tümevarım kullanırız. Atomik bir formül kendi görelileştirmesine eşittir. $\varphi$ ve $\psi$, $M$ için mutlaksa $\neg \varphi$, $\varphi \wedge \psi$ ve öbür birleştirmeler de mutlaktır, çünkü görelileştirme bağlaçları korur.

$\varphi(y, \bar{z})$, $\exists x \in y\ \psi(x, y, \bar{z})$ formülü olsun ve $b, \bar{c} \in M$ olsun. O zaman $\varphi^M(b, \bar{c})$ şunu söyler: öyle bir $a \in M$ vardır ki $a \in b$ ve $\psi^M(a, b, \bar{c})$ olur. $M$ geçişken ve $b \in M$ olduğundan her $a \in b$, $M$'dedir. Bu yüzden “$a \in M$” koşulunu atabiliriz. $\psi$ için hipotez gereğince $\psi^M(a, b, \bar{c})$ yerine $\psi(a, b, \bar{c})$ koyabiliriz. Şunu elde ederiz: öyle bir $a \in b$ vardır ki $\psi(a, b, \bar{c})$ olur; bu da $\varphi(b, \bar{c})$'dir. $\forall x \in y\ \psi$ formülü ise $\neg \exists x \in y\ \neg \psi$ formülüdür.
:::

@fig:absm-bounded bunun nedenini gösteriyor.

::: figure fig:absm-bounded {fig=f9-absm-bounded width=0.8}
$b = \{\{1\}, 2\}$ parametreli bir $\Delta_0$ formülünün görebildikleri. İlk sınırlı niceleyicisi $b$'nin elemanları üzerinde, sonraki onların elemanları üzerinde dolaşır ve bu böyle sürer. Bütün bu kümeler $\operatorname{TC}(b)$'dedir, yani kesikli çerçevenin içindedir. $b$'yi içeren geçişken bir sınıf bunların hepsini içerir. İçi boş noktalar başka kümelerdir; formül onları hiç sormaz.
:::

$\varphi(b)$'nin doğruluğu yalnızca $b$'ye ve $\operatorname{TC}(b)$'deki kümelere bağlıdır.

## Mutlak kavramların bir listesi

::: proposition prop:absm-basic-notions (Temel mutlak kavramlar)
Bu kavramlar ZF'de $\Delta_0$ formülleriyle tanımlanabilir. Bu yüzden her geçişken $M$ sınıfı için mutlaktırlar.

1. $x \subseteq y$; $x = \emptyset$; $z = \{x, y\}$; $z = x \cup y$; $z = x \cap y$; $z = x \setminus y$; $z = \bigcup x$; $z = x \cup \{x\}$.
2. $z = (x, y)$; “$z$ bir sıralı ikilidir”; $z = x \times y$.
3. “$r$ bir bağıntıdır”; “$f$ bir fonksiyondur”; $x \in \operatorname{dom} f$; $y \in \operatorname{ran} f$; $f(x) = y$; “$f$, $x$'ten $y$ üzerine birebir örten bir fonksiyondur”; $g = f \restriction x$.
4. “$x$ geçişkendir”; “$x$ bir ordinaldir”; “$x$ bir limit ordinaldir”; “$x$ bir doğal sayıdır”; $x = \omega$.
:::

::: proof
Her türden bir formülü ele alalım. Öbürleri aynı örüntüyü izler.

*Eşitlikler.* $z = \bigcup x$ iki kapsama söyler: $\forall y \in x\ \forall u \in y\ (u \in z)$ ve $\forall u \in z\ \exists y \in x\ (u \in y)$. Ayrıca $z = \{x, y\}$, $x \in z \wedge y \in z \wedge \forall u \in z\ (u = x \vee u = y)$ formülüdür.

*Sıralı ikililer.* Tanım gereği $(x, y) = \{\{x\}, \{x, y\}\}$. Bu yüzden $z = (x, y)$ şu formüldür:
$$ \exists u \in z\ \exists v \in z\ \bigl( u = \{x\} \wedge v = \{x, y\} \wedge \forall w \in z\ (w = u \vee w = v) \bigr) , $$
burada $u = \{x\}$ ve $v = \{x, y\}$, yukarıdaki $\Delta_0$ formüllerinin yerine geçer. “$z$ bir sıralı ikilidir” için $\exists x\, \exists y$ yazamayız, çünkü bu niceleyicilerin sınırı yoktur. Ama koordinatlar $z$'nin elemanlarının elemanlarıdır. Bu yüzden $\exists u \in z\ \exists x \in u\ \exists v \in z\ \exists y \in v\ (z = (x, y))$ yazarız.

*Bağıntılar ve fonksiyonlar.* “$r$ bir bağıntıdır”, $\forall p \in r\ (p \text{ bir sıralı ikilidir})$ formülüdür. “Öyle bir $y$ vardır ki $(x, y) \in f$ olur”, $\exists p \in f\ \exists v \in p\ \exists y \in v\ (p = (x, y))$ formülüdür ve bu da $x \in \operatorname{dom} f$ demektir. Bu yolla, $f$'deki ikililerin koordinatları üzerindeki her niceleyici üç sınır alır. “$f$ bir fonksiyondur”, $f$'nin bir bağıntı olduğunu ve $f$'deki birinci koordinatı aynı olan iki ikilinin eşit olduğunu söyler.

*Ordinaller.* “$x$ geçişkendir”, $\forall y \in x\ \forall z \in y\ (z \in x)$ formülüdür. Temel aksiyomu gereğince $x$ ancak ve ancak $x$ geçişken ve $\forall y \in x\ \forall z \in x\ (y \in z \vee y = z \vee z \in y)$ ise bir ordinaldir. Gerçekten de $\in$, $x$ üzerinde iyi temellidir, bu yüzden $\in$ ile verilen bir tam sıralama bir iyi sıralamadır. Bir $x$ ordinali, boş değilse ve $\forall y \in x\ \exists z \in x\ (y \in z)$ ise limittir. Doğal sayı, ne kendisi ne de bir elemanı limit olan bir $x$ ordinalidir. Son olarak $\omega$, hiçbir elemanı limit ordinal olmayan yegâne limit ordinaldir.
:::

::: example ex:absm-ordered-pair (Küçük bir kümede “bir sıralı ikilidir”)
$M = \{0, 1, 2, \{1\}, z\}$ olsun; burada $z = (0, 1) = \{\{0\}, \{0, 1\}\} = \{1, 2\}$. $M$ kümesi geçişkendir. “$z$ bir sıralı ikilidir” formülü $\exists u \in z$ ile başlar. $u = 1$ ve $x = 0 \in u$ alırız. Sonra $v = 2$ ve $y = 1 \in v$ alırız ve $z = (0, 1)$ doğrudur: $u = \{0\}$, $v = \{0, 1\}$ ve $z$'nin başka elemanı yoktur. Cevap, $z$'yi içeren her geçişken kümede aynıdır. $M' = \{0, z\}$ kümesi geçişken değildir. $M'$'de hiçbir $u \in z$ yoktur, bu yüzden $M'$ $z$'nin boş olduğunu söyler.
:::

Önerme, $M$'nin istediğimiz kümeleri içerdiğini söylemez: $\{1, 2\} \notin \omega$. Çiftleme, birleşim ve ayırma $M$'de doğruysa $M$; $\{x, y\}$, $(x, y)$, $x \cup y$, $\bigcup x$, $x \setminus y$, $\operatorname{dom} f$ ve $\operatorname{ran} f$ altında kapalıdır. $M$'de yerine koyma da doğruysa $M$, $x \times y$ altında da kapalıdır: önce bir $a \in x$ için $\{a\} \times y$ kümesini, sonra bunların hepsinin kümesini, sonra da onun birleşimini oluşturun.

## Sınırı olmayan bir niceleyici

::: definition def:absm-sigma-one ($\Sigma_1$ ve $\Pi_1$)
$\varphi$ bir $\Delta_0$ formülü olsun. Bir $\exists y_1 \dots \exists y_k\, \varphi$ formülüne $\Sigma_1$, bir $\forall y_1 \dots \forall y_k\, \varphi$ formülüne $\Pi_1$ denir. $T$ bir teori olsun. $T$, bir formülün bir $\Sigma_1$ formülüne denk olduğunu ve ayrıca bir $\Pi_1$ formülüne denk olduğunu ispatlıyorsa, bu formüle $T$ *içinde* $\Delta_1$ denir.
:::

::: corollary cor:absm-sigma-one ($\Sigma_1$ yukarı çıkar, $\Pi_1$ aşağı iner)
$M$ geçişken bir sınıf olsun.

1. Her $\Sigma_1$ formülü $M$ için yukarı doğru mutlaktır ve her $\Pi_1$ formülü $M$ için aşağı doğru mutlaktır.
2. $\varphi$, $T$ içinde $\Delta_1$ ise ve $T$'nin aksiyomları $M$'de ve $\mathbf{V}$'de doğruysa, $\varphi$ $M$ için mutlaktır.
:::

::: proof
*Madde 1.* $\varphi(\bar{y}, \bar{x})$ $\Delta_0$ olsun. $\bar{a} \in M$ ise ve bir $\bar{b} \in M$ için $\varphi^M(\bar{b}, \bar{a})$ ise, @thm:absm-delta-zero gereğince $\varphi(\bar{b}, \bar{a})$ olur. Bu yüzden $\exists \bar{y}\, \varphi(\bar{y}, \bar{a})$, $\mathbf{V}$'de doğrudur. Bir $\Pi_1$ formülünün değillemesi bir $\Sigma_1$ formülüne denktir ve bu, öbür iddiayı verir.

*Madde 2.* $T$, $\varphi \leftrightarrow \sigma$ ve $\varphi \leftrightarrow \pi$ formüllerini ispatlasın; burada $\sigma$ bir $\Sigma_1$, $\pi$ bir $\Pi_1$ formülüdür. Bu denklikler $M$'de ve $\mathbf{V}$'de doğrudur. $\varphi^M(\bar{a})$ ise $\sigma^M(\bar{a})$ olur, madde 1 gereğince $\sigma(\bar{a})$ olur ve böylece $\varphi(\bar{a})$ olur. $\varphi(\bar{a})$ ise $\pi(\bar{a})$ olur, bu yüzden $\pi^M(\bar{a})$ olur ve böylece $\varphi^M(\bar{a})$ olur.
:::

Madde 2 için $T$'nin yalnızca iki ispatta geçen sonlu sayıdaki aksiyomu gerekir. @fig:absm-hierarchy içindeki resme bakın.

::: figure fig:absm-hierarchy {fig=f9-absm-hierarchy width=0.85}
Formüllerin dört sınıfı ve doğruluğun geçişken bir $M$ sınıfı ile $\mathbf{V}$ arasında geçtiği yön. $\Delta_0$ formülleri mutlaktır. $\Sigma_1$ formülleri yukarı çıkar, çünkü $M$'deki bir tanık $\mathbf{V}$'de de bir tanıktır. $\Pi_1$ formülleri aşağı iner. $\Delta_1$ formülleri, $T$ teorisinin modelleri için her ikisini de yapar.
:::

Örneğin “$x$ sayılabilirdir”, $\exists f\ (f \text{ birebir fonksiyon, tanım kümesi } x \text{, değer kümesi } \omega)$ biçimindeki $\Sigma_1$ formülüdür. Burada $\omega$, $w = \omega$ olan ikinci bir $\exists w$ niceleyicisi gerektirir. Bir $M$ modeli $x$'in sayılabilir olduğunu söylüyorsa $x$ sayılabilirdir. Kısım 1.7'nin gösterdiği gibi, karşıtı doğru değildir. “$R$, $A$ üzerinde iyi temellidir” bir $\Pi_1$ formülüdür: $A$'nın boş olmayan bir alt kümesi olan her $X$'in bir $R$-minimal elemanı vardır. Kısım 1.5, bunun ZF'de $\Sigma_1$ de olduğunu gösterir.

## Değişen kavramlar

::: example ex:absm-not-absolute (Mutlak olmayan üç kavram)
$M$, $\omega + 2 = \{0, 1, 2, \dots, \omega, \omega + 1\}$ ordinali olsun. Bu geçişken bir kümedir ve elemanları ordinallerdir.

1. *“$x$ bir kardinaldir”.* Bu, $x$'in bir ordinal olduğunu ve hiçbir fonksiyonun $x$'in bir elemanını $x$ üzerine örten biçimde göndermediğini söyler. $M$'nin hiçbir elemanı sıralı ikili değildir, çünkü $M$'nin boş olmayan her elemanı $0$'ı içerir, bir ikilinin $\{a\}$ ve $\{a, b\}$ elemanlarının ise her ikisi de boş değildir. Bu yüzden $M$'de $\emptyset$ dışında fonksiyon yoktur. $M$, $\omega + 1$'in bir kardinal olduğunu söyler; bu, $\mathbf{V}$'de yanlıştır.
2. *“$x$ sayılamazdır”.* Aynı nedenle $M$, $\omega + 1$'in sayılamaz olduğunu söyler. $\mathbf{V}$'de ise sayılabilirdir.
3. *“$y$, $x$'in kuvvet kümesidir”.* $2$'nin alt kümeleri $0$, $1$, $\{1\}$ ve $2$'dir. $M$'de yalnızca $0$, $1$ ve $2$ vardır. Bu yüzden $M$, $3 = \{0, 1, 2\}$'nin $2$'nin kuvvet kümesi olduğunu söyler. Genel olarak $M$, $n + 1$'in $n$'nin kuvvet kümesi olduğunu söyler.
:::

Üçü de $\Pi_1$ kavramlarıdır: “her fonksiyon için” ya da “her alt küme için” diye başlarlar. Küçük bir modelde bazı fonksiyonlar ve alt kümeler eksiktir, bu yüzden model böyle bir önermeye, karşı örnek bulunmadığı için inanabilir. $\omega + 2$ modeli az sayıda aksiyomu sağlar. Ama Kısım 1.7'nin gösterdiği gibi, birçok aksiyomun sayılabilir geçişken bir modeli de aynı hataları yapar.

::: pitfall
“$x$ sonludur”, “$x$ sayılabilirdir” ifadesine benzer ama kuvvet kümesi aksiyomu çıkarılmış ZF'nin geçişken modelleri için mutlaktır. $x \in M$ sonluysa, bir $n \in \omega$'dan $x$ üzerine birebir örten bir fonksiyon $M$'nin sonlu bir alt kümesidir ve $M$, çiftleme ve birleşim gereğince kendi sonlu alt kümelerini içerir. Bu yüzden “sonlu” yukarı çıktığı gibi aşağı da iner.
:::

::: check chk:absm-delta-zero
1. “$z = x \cap y$” ve “$x$ tek elemanlı bir kümedir” ifadelerini $\Delta_0$ formülleri olarak yazın.
2. “$x$ ve $y$ eşgüçlüdür” $\Sigma_1$ mi, $\Pi_1$ mi, yoksa her ikisi midir? Hangi yönde mutlaktır?
3. $M \subseteq N$ geçişken sınıflar olsun ve $\alpha \in M$, $N$'de bir kardinal olsun. $\alpha$, $M$'de bir kardinal midir?
:::
