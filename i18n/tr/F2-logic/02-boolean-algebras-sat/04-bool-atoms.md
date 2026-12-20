---
title: Atomlar ve sonlu Boole cebirleri
source: content/F2-logic/02-boolean-algebras-sat/04-bool-atoms.md
source_hash: "9aa30ebe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathcal{P}(X)$ içinde her küme, içindeki tek elemanlı kümelerin birleşimidir. Bu kısım aynı yapı taşlarını her sonlu Boole cebirinde bulur ve sonlu bir Boole cebirinin kılık değiştirmiş bir kuvvet kümesi olduğunu ispatlar.

## Atomlar

::: definition def:bool-atom (Atom)
$b \leq a$ olduğunda $b = 0$ ya da $b = a$ olan bir $a \neq 0$ elemanına $B$ Boole cebirinin bir **atom**u denir. Atomların kümesini $\operatorname{At}(B)$ ile yazarız.
:::

::: lean def:bool-atom
:::

$\mathcal{P}(X)$ cebirinin atomları $x \in X$ için $\{x\}$ kümeleridir, $\mathbf{2}$ cebirinin atomu ise 1'dir. $V = \{p_1, \dots, p_n\}$ için $\mathcal{L}_V$ cebirinde atomlar, @thm:bool-normal-form ispatındaki tümel evetlemelerin $2^n$ tane $[\mu_v]$ sınıfıdır. Her biri $V$ üzerinde tek bir atama tarafından sağlanır ve onun altındaki bir formül ya bu atama tarafından sağlanır ya da hiçbir atama tarafından sağlanmaz. @fig:bool-cube içindeki resim, üç atomuyla birlikte $\mathcal{P}(\{a, b, c\})$ cebirini gösteriyor.

::: figure fig:bool-cube {fig=f2-bool-cube width=0.55}
$\mathcal{P}(\{a, b, c\})$ Boole cebiri bir küp olarak çizilmiştir. En altta $\varnothing$, en üstte $\{a, b, c\}$ vardır. $A$'dan $A \cup \{x\}$'e yukarı doğru bir ayrıt gider. Üç atom $\{a\}$, $\{b\}$ ve $\{c\}$ ilk düzeydedir ve her eleman, altındaki atomların birleşimidir.
:::

::: lemma lem:bool-atom-split (Atomlar ve tümleyenler)
$a$ bir atom, $b$ de $B$'nin bir elemanı olsun. O zaman $a \leq b$ ve $a \leq b'$ koşullarından tek biri doğrudur. Farklı iki atom $a$ ve $c$ için $a \wedge c = 0$ olur.
:::

::: proof
$a \wedge b \leq a$ olduğundan ya $a \wedge b = a$ olur ve bu durumda $a \leq b$ olur, ya da $a \wedge b = 0$ olur. İkinci durumda $a = a \wedge (b \vee b') = (a \wedge b) \vee (a \wedge b') = a \wedge b'$ olur, yani $a \leq b'$. İkisi birden doğru olamaz, çünkü o zaman $a \leq b \wedge b' = 0$ olurdu. İki atom için $a \wedge c \leq a$ olduğundan $a \wedge c$, $0$ ya da $a$'dır. $a$ ise $0 \neq a \leq c$ olur ve dolayısıyla $a = c$ olur.
:::

::: lean lem:bool-atom-split
:::

$B$ sonluysa ve $b \neq 0$ ise $b$'nin altında bir atom vardır: $b$'nin altındaki sonlu sayıda sıfırdan farklı eleman arasından, altında sıfırdan farklı başka eleman bulunmayan birini alın.

## Sonlu cebirlerin temsili

::: definition def:bool-homomorphism (Boole cebirlerinin homomorfizması)
$h(a \vee b) = h(a) \vee h(b)$, $h(a \wedge b) = h(a) \wedge h(b)$, $h(a') = h(a)'$, $h(0) = 0$ ve $h(1) = 1$ koşullarını sağlayan bir $h \colon B \to C$ fonksiyonuna **Boole cebirlerinin homomorfizması** (homomorphism of Boolean algebras) denir. İzomorfizma, bire bir örten olan bir homomorfizmadır.
:::

::: lean def:bool-homomorphism
:::

De Morgan yasalarına göre $\wedge$ işlemini ve tümleyeni koruyan bir fonksiyon $\vee$ işlemini de korur, çünkü $a \vee b = (a' \wedge b')'$ olur. Fonksiyon 0'ı ve 1'i de korur, çünkü $0 = a \wedge a'$ ve $1 = 0'$ olur.

::: theorem thm:bool-finite-representation (Sonlu Boole cebirleri)
$B$ sonlu bir Boole cebiri ve $A = \operatorname{At}(B)$ olsun. $h(b) = \{a \in A : a \leq b\}$ fonksiyonu, $B$'den $\mathcal{P}(A)$ üzerine bir izomorfizmadır. Dolayısıyla $B$'nin $2^n$ elemanı vardır; burada $n$ atomların sayısıdır.
:::

::: proof
Her $a$ atomu için ancak ve ancak $a \leq b$ ve $a \leq c$ ise $a \leq b \wedge c$ olur, dolayısıyla $h(b \wedge c) = h(b) \cap h(c)$ olur. @lem:bool-atom-split gereğince $h(b') = A \setminus h(b)$ olur. Yani $h$ bir homomorfizmadır.

Her $b$ elemanının, $h(b)$ içindeki atomların birleşimi $c$ olduğunu gösterelim. $h(b)$ içindeki her atom $b$'nin altındadır, dolayısıyla $c \leq b$ olur. $b \wedge c' \neq 0$ ise $b \wedge c'$ altında bir $a$ atomu vardır. O zaman $a \leq b$ olur, yani $a \in h(b)$ ve $a \leq c$ olur; ayrıca $a \leq c'$ olur. Bu, @lem:bool-atom-split ile çelişir. Demek ki $b \wedge c' = 0$ olur ve $b = b \wedge (c \vee c') = b \wedge c$ olur, yani $b \leq c$. Dolayısıyla $b = c$ olur ve $h(b) = h(b_1)$ eşitliği $b = b_1$ verir: $h$ bire birdir.

Her $S \subseteq A$ için $b$, $S$'nin birleşimi olsun. $S$'nin her atomu $b$'nin altındadır. $S$ içinde olmayan bir $a$ atomu $b$'nin altında olsaydı, dağılma özelliğine göre $a = a \wedge b$, $s \in S$ için $a \wedge s$ elemanlarının birleşimi olurdu ve bunların her biri @lem:bool-atom-split gereğince 0 olurdu; bu bir çelişkidir. Demek ki $h(b) = S$ olur ve $h$ örtendir.
:::

::: lean thm:bool-finite-representation
:::

Sonsuz durum farklıdır. $\mathbb{N}$'nin sonlu ve sonlu tümleyenli alt kümelerinin Boole cebirinin atomları $\{n\}$ kümeleridir. Aynı $h$ onu $\mathcal{P}(\mathbb{N})$ içine taşır ama üzerine taşımaz, çünkü çift sayılar kümesi bir değer değildir (@exr:bool-finite-cofinite). Sayılabilir sonsuz bir $V$ için $\mathcal{L}_V$ cebirinin ise hiç atomu yoktur (@exr:bool-atomless).

## Serbest Boole cebirleri

$V = \{p_1, \dots, p_n\}$ için $\mathcal{L}_V$ cebirinin $2^n$ atomu vardır, dolayısıyla @thm:bool-finite-representation gereğince $2^{2^n}$ elemanı vardır. Bunlar @prop:plf-truth-function-count önermesindeki $2^{2^n}$ Boole fonksiyonuyla örtüşür ve her eleman, altındaki atomların birleşimidir; bu da @thm:bool-normal-form teoremindeki DNF'dir. Yani normal biçim teoremi, $\mathcal{L}_V$ için sonlu temsil teoremidir.

Her $v$ doğruluk ataması, $[\varphi] \mapsto \overline{v}(\varphi)$ ile verilen bir $\mathcal{L}_V \to \mathbf{2}$ homomorfizması verir. Denk formüllerin değeri aynı olduğu için bu iyi tanımlıdır ve doğruluk tablolarına göre işlemleri korur. Ters yönde, bir $g \colon \mathcal{L}_V \to \mathbf{2}$ homomorfizması $v(p) = g([p])$ atamasını verir ve formüller üzerinde tümevarımla her $\varphi$ için $g([\varphi]) = \overline{v}(\varphi)$ olur. Yani $\mathbf{2}$'ye giden homomorfizmalar doğruluk atamalarıdır. Genel olarak, $V$'den bir $C$ Boole cebirine giden her fonksiyon, $\mathcal{L}_V \to C$ biçiminde tek bir homomorfizmaya genişler ve bu nedenle $\mathcal{L}_V$ cebirine $V$ üzerinde serbest Boole cebiri denir.

::: check chk:bool-atoms
1. Sonlu bir Boole cebirinin eleman sayısı şunlardan hangisi olabilir: 6, 8, 16, 24?
2. $\{a, c\}$ kümesini $\mathcal{P}(\{a, b, c\})$ cebirinin atomlarının birleşimi olarak yazın.
3. ancak ve ancak $a \in A$ ise $h(A) = 1$ olan $\mathcal{P}(\{a, b\}) \to \mathbf{2}$ dönüşümü bir homomorfizma mıdır?
:::
