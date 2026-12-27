---
title: Tanımlanabilir alt kümeler
source: content/F9-forcing/02-constructible-universe/02-cstr-definable.md
source_hash: "d3f91e07"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A$, $\{0, \{1\}\}$ kümesi olsun. $y \in x$ formülü bütün $x, y \in A$ için yanlıştır, bu yüzden $0$ ve $\{1\}$, $(A, \in)$ içinde aynı görünür. Bir $\varphi(x)$ formülü ya bunların ikisini birden seçer ya da hiçbirini seçmez. Ama bir formül $0$ elemanından da söz edebilirse, $x = 0$ formülü $\{0\}$ kümesini, değillemesi de $\{\{1\}\}$ kümesini seçer. Böylece parametre olmadan iki alt küme, bir parametreyle ise dördünü de elde ederiz. F2 böyle alt kümelere [[definable-set|tanımlanabilir]] der (@def:dfn-definable). Şimdi bunları bir kümede topluyoruz.

$A$ bir küme, $\varphi$ bir formülün kodu, $a$ da değerleri $A$'da olan ve $\varphi$'nin belki $x_0$ dışında bütün serbest değişkenlerinde tanımlı bir atama olsun. $a$ atamasının $x_0$'daki değeri $b$ yapılınca elde edilen atamayı $a[0 \mapsto b]$ ile gösteririz. Şöyle tanımlayalım:
$$ D(A, \varphi, a) = \{b \in A : (A, \in) \models \varphi[a[0 \mapsto b]]\} . $$ {#eq:cstr-d}

::: definition def:cstr-def (Tanımlanabilir kuvvet kümesi)
$A$ bir küme olsun. $A$'nın **tanımlanabilir kuvvet kümesi** (definable power set) şudur:
$$ \operatorname{Def}(A) = \{D(A, \varphi, a) : \varphi \text{ bir formülün kodudur ve } a \text{ yukarıdaki gibi bir atamadır}\} . $$
Elemanları, $A$'nın, $(A, \in)$ üzerinde $A$'dan parametrelerle tanımlanabilir olan alt kümeleridir.
:::

Bu, ZF içinde tek bir tanımdır, bir şema değildir. İçindeki formüller kodlardır, yani $V_\omega$ içindeki kümelerdir ve $(A, \in)$ içindeki doğruluk, Kısım 1.5'teki gibi, kümeler arasında bir bağıntıdır. Bir formülün değişkenleri $A$ üzerinde gezer, hiçbir zaman bütün kümeler üzerinde gezmez. @fig:cstr-def-step bir adımı gösteriyor.

::: figure fig:cstr-def-step {fig=f9-cstr-def-step width=0.95}
$A = V_3$ için $A$'dan $\operatorname{Def}(A)$'ya bir adım. $x \in y$ formülü, $y = 2$ parametresiyle $A$'nın iki elemanını seçer. Bunların oluşturduğu alt küme, $\operatorname{Def}(A)$'nın bir elemanıdır.
:::

$A = \emptyset$ için tek bir alt küme vardır ve onu $x_0 = x_0$ tanımlar. Yani $\operatorname{Def}(\emptyset) = \{\emptyset\}$. Sonraki önerme, sürekli kullandığımız olguları içerir.

::: proposition prop:cstr-def-basic (İlk özellikler)
$A$ bir küme olsun.

1. $\operatorname{Def}(A) \subseteq \mathcal{P}(A)$ ve $A \in \operatorname{Def}(A)$.
2. $X, Y \in \operatorname{Def}(A)$ ise $X \cup Y$, $X \cap Y$ ve $A \setminus X$ kümeleri $\operatorname{Def}(A)$ içindedir.
3. $A$'nın her sonlu alt kümesi $\operatorname{Def}(A)$ içindedir.
4. $A$ geçişken ise $A \subseteq \operatorname{Def}(A)$ olur ve $\operatorname{Def}(A)$ geçişkendir.
:::

::: proof
Madde 1, $A$ için $x_0 = x_0$ formülü alınarak @eq:cstr-d eşitliğinden açıktır. Madde 2'de önce serbest değişkenleri yeniden adlandırırız, öyle ki iki formülün ortak serbest değişkeni yalnızca $x_0$ olsun. O zaman $\varphi \vee \psi$, $\varphi \wedge \psi$ ve $\neg \varphi$ bu üç kümeyi tanımlar. Madde 3'te $x_0 = x_1 \vee \dots \vee x_0 = x_n$ formülü, $a_1, \dots, a_n$ parametreleriyle $\{a_1, \dots, a_n\}$ kümesini tanımlar, $x_0 \ne x_0$ da $\emptyset$ kümesini tanımlar.

Madde 4 için $a \in A$ olsun. $A$ geçişken olduğundan $a = \{b \in A : b \in a\}$ olur ve $x_0 \in x_1$ formülü, $a$ parametresiyle bu kümeyi tanımlar. Yani $a \in \operatorname{Def}(A)$. Şimdi $X \in \operatorname{Def}(A)$ ise $X \subseteq A \subseteq \operatorname{Def}(A)$ olur. Yani $\operatorname{Def}(A)$ geçişkendir.
:::

$\operatorname{Def}(A)$ içindeki sonsuz sayıda kümenin birleşimi $\operatorname{Def}(A)$ içinde olmak zorunda değildir. $V_\omega$'nın her alt kümesi sonlu kümelerin bir birleşimidir ve Kısım 2.1, bunların çoğunun tanımlanabilir olmadığını buldu.

## Sonlu kümeler

::: proposition prop:cstr-def-finite (Sonlu kümeler)
$A$ sonlu bir küme olsun.

1. $\operatorname{Def}(A) = \mathcal{P}(A)$.
2. $A$ ayrıca geçişken ise $A$'nın her alt kümesi $(A, \in)$ üzerinde parametresiz tanımlanabilirdir.
:::

::: proof
Madde 1, @prop:cstr-def-basic önermesinin 3. maddesidir. Madde 2 için $A$ boş olmasın. $\in$-özyinelemesiyle her $a \in A$ için, $A$ içinde yalnızca $a$ için doğru olan parametresiz bir $\delta_a(v)$ formülü buluruz. Bu formül, $v$'nin elemanlarının, en az bir $b \in a$ için $\delta_b$'yi sağlayan kümeler olduğunu söyler. $A$ geçişken olduğundan böyle bir $v$, $a$ ile aynı elemanlara sahiptir, yani $v = a$ olur. Kısım 1.9 aynı formülleri kullanır. $X \subseteq A$ için, $a \in X$ olan $\delta_a(x_0)$ formüllerinin tikel evetlemesi $X$'i tanımlar. $X = \emptyset$ için $x_0 \ne x_0$ alın.
:::

Bu kısmın başındaki $\{0, \{1\}\}$ kümesi, madde 2 için geçişken bir kümenin gerektiğini gösterir. Geçişken bir kümede iki farklı elemanın $A$ içindeki elemanları farklıdır ve $\delta_a$ formülleri bunu kullanır. $\{0, \{1\}\}$ içinde ise $\{1\}$'in $1$ elemanı eksiktir.

::: example ex:cstr-delta ($V_3$ içinde $\delta_a$ formülleri)
$\delta_0(v)$ için şunu elde ederiz: $\forall u\ u \notin v$. Sonra $\delta_1(v)$, $\forall u\ (u \in v \leftrightarrow \delta_0(u))$ formülüdür, yani $v$ boş kümeyi içerir ve başka hiçbir şey içermez. Aynı şekilde $\delta_{\{1\}}(v)$, $\forall u\ (u \in v \leftrightarrow \delta_1(u))$ formülüdür ve $\delta_2(v)$, $\forall u\ (u \in v \leftrightarrow \delta_0(u) \vee \delta_1(u))$ formülüdür. Bütün parçaları açık yazılınca $\delta_2$ dört niceleyici içerir. Kısım 2.1'de $2$ için verilen formülde iki niceleyici vardır. Genel yöntem her durumda bir formül verir, ama en kısasını vermez.
:::

## İşlem mutlaktır

Kısım 2.5'te inşayı iki evrende karşılaştırıyoruz. Bunun için iki evrenin her adımda uyuşması gerekir. Kuvvet kümesinin bu özelliği yoktur: sayılabilir geçişken bir $M$ modeli, $\omega$'nın alt kümelerinden yalnızca sayılabilir çoklukta olanını içerir. Tanımlanabilir kuvvet kümesinin ise bu özelliği vardır.

::: proposition prop:cstr-def-absolute (Tanımlanabilir kuvvet kümesi mutlaktır)
$M$, kuvvet kümesi aksiyomu dışındaki ZF aksiyomlarının içinde doğru olduğu geçişken bir sınıf olsun. $A \in M$ ise $\operatorname{Def}(A) \in M$ ve $\operatorname{Def}^M(A) = \operatorname{Def}(A)$ olur.
:::

::: proof
$A \in M$ olsun ve $S$, @def:cstr-def tanımındaki gibi bir kod ile bir atamadan oluşan bütün $(\varphi, a)$ ikililerinin kümesi olsun. @prop:absm-recursive-notions önermesinin 4. maddesini kullanırız. Kodların kümesi ve atamaların kümesi $M$ içindedir ve bunlar $M$'de ve $\mathbf{V}$'de aynıdır. $(A, \in) \models \varphi[a]$ bağıntısı için de aynısı geçerlidir. Bir kodun serbest değişkenleri, kodlar üzerinde aynı türden bir özyinelemeyle verilir. Yani $S \in M$ olur ve $M$, $S$'nin tanımını doğru okur.

$(\varphi, a) \in S$ için $D(A, \varphi, a)$ kümesi, $M$ içindeki ayırma aksiyomu gereğince $M$ içindedir. @eq:cstr-d eşitliğindeki formülün doğruluk değeri, her $b \in A$ için $M$'de ve $\mathbf{V}$'de aynıdır. Yani $M$ aynı $D(A, \varphi, a)$ kümesini hesaplar. $M$ içinde $S$ kümesine uygulanan yerine koyma aksiyomu gereğince şu küme $M$ içindedir:
$$ \{D(A, \varphi, a) : (\varphi, a) \in S\} $$
Bu küme $\operatorname{Def}(A)$'dır ve $M$'nin $\operatorname{Def}(A)$ dediği küme de budur.
:::

$M = \mathbf{V}$ için ispat, $\operatorname{Def}(A)$'nın bir küme olduğunu ve bunun için kuvvet kümesi aksiyomuna ihtiyacımız olmadığını söyler. İspat, @rem:absm-finite-list açıklamasındaki gibi, yalnızca sonlu sayıda aksiyom kullanır.

::: remark rem:cstr-true-omega (Hangi formüller?)
Kümeler teorisinin iyi temelli olmayan bir modelinin yanlış doğal sayıları olabilir (Kısım 1.7). O zaman işaret sayısı yanlış bir doğal sayı olan “formülleri” de vardır ve bu modelin $\operatorname{Def}(A)$'sı, hiçbir gerçek formülün tanımlamadığı kümeler içerebilir. Önermedeki gibi geçişken bir $M$, gerçek $\omega$'yı ve gerçek $V_\omega$'yı içerir. Yani kodları, yazabildiğimiz formüllerin kodlarıdır.
:::

::: pitfall
$\operatorname{Def}(A)$ içindeki “tanımlanabilir”, $A$ kümesi üzerinde tanımlanabilir demektir. Kısım 2.1'deki $D$ kümesi, kümeler teorisinin $V_\omega$ hakkındaki bir formülüyle betimlenir ve $\operatorname{Def}(V_\omega)$ içinde değildir. Parametreler işe yaramaz. @prop:cstr-def-finite önermesinin ispatındaki $\delta_a$ özyinelemesi $V_\omega$ içinde de işler. Her $a \in V_\omega$, $\delta_a$'yı sağlayan biricik kümedir, bu yüzden $\delta_a$'yı $a$ parametresinin yerine yazabiliriz. “Tanımlanabilir” sözünü okuduğunuzda, hangi yapı üzerinde ve hangi parametrelerle olduğunu sorun.
:::

::: check chk:cstr-definable
1. $\operatorname{Def}(\{\emptyset\})$ ve $\operatorname{Def}(\operatorname{Def}(\{\emptyset\}))$ kümelerini bulun.
2. $\delta_{\{1\}}$ formülünü, $\{0, 1, \{1\}\}$ kümesi için bütün parçalarını açık yazarak yazın. Kaç niceleyicisi vardır?
3. $A$ sonsuz olsun. $A$'nın tümleyeni sonlu olan her alt kümesi $\operatorname{Def}(A)$ içinde midir?
4. @prop:cstr-def-absolute önermesinin ispatı, $M$ içindeki yerine koyma aksiyomunu nerede kullanır?
:::
