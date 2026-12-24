---
title: Bir formülün adlandırabildiği kümeler
source: content/F9-forcing/02-constructible-universe/01-cstr-opening.md
source_hash: "8e5863dd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V_3$ kümesinin dört elemanı vardır: $0$, $1 = \{0\}$, $\{1\}$ ve $2 = \{0, 1\}$. $V_3$ içinde $1$ elemanı için doğru olan ve başka hiçbir eleman için doğru olmayan bir $\varphi(x)$ formülü arıyoruz. Formül $\in$, $=$, mantık işaretleri ve $V_3$ üzerinde değişen değişkenler kullanabilir. Dört küme için adlar kullanamaz.

Şunu deneyin: “her küme $x$'in bir elemanıdır ya da $x$'tir ya da $x$'i içerir”. $x = 1$ için bu doğrudur: $0 \in 1$ olur ve $1$, hem $\{1\}$ kümesinin hem de $2$'nin bir elemanıdır. $x = 0$ için yanlıştır, çünkü $0$ ile $\{1\}$ ilişkili değildir. $x = \{1\}$ için aynı nedenle yanlıştır. $x = 2$ için yanlıştır, çünkü $\{1\}$ ile $2$ ilişkili değildir. Demek ki bu formül $1$'i seçer. Dört elemanın hepsi için formüller, her birinin kısa okunuşuyla birlikte şöyledir.

| eleman | formül $\varphi(x)$ | okunuşu |
|---|---|---|
| $0$ | $\neg \exists y\ y \in x$ | $x$ boştur |
| $1$ | $\forall y\ (y \in x \vee y = x \vee x \in y)$ | $x$ diğer her kümeyle ilişkilidir |
| $\{1\}$ | $\exists y\, \exists z\ (z \in y \wedge y \in x \wedge z \notin x)$ | $x$ geçişken değildir |
| $2$ | $\exists y\, \exists z\ (y \in z \wedge y \in x \wedge z \in x)$ | $x$'in, biri diğerinin içinde olan iki elemanı vardır |

Artık $V_3$'ün 16 alt kümesinden her birinin de bir formülü vardır. $\{0, 2\}$ için “$x$ boştur ya da $x$'in, biri diğerinin içinde olan iki elemanı vardır” formülünü alırız. Genel olarak elemanların formüllerini “ya da” ile birleştiririz. Bazı alt kümeler için daha kısa bir formül vardır: “en az bir $y$ için $x \in y$” formülü $\{0, 1\}$ kümesini seçer. Bölümün başındaki @fig:cstr-opening alt kümeler için böyle formüller içerir.

Demek ki bir formül $V_3$'ün her alt kümesini adlandırabilir. Aynısı $V_4$ ve onun 65 536 alt kümesi için ve $n \in \omega$ olmak üzere her $V_n$ için de doğrudur. $A$'nın kuvvet kümesi ile “$A$'nın bir formülün seçtiği alt kümeleri”nin aynı şey olduğunu düşünebiliriz.

## İlk sonsuz aşama

Şimdi kalıtsal sonlu kümelerin kümesi olan $V_\omega$'yı alalım. Bir formül, işaretlerden oluşan sonlu bir dizgidir ve işaretler numaralanabilir. Bu yüzden yalnızca sayılabilir çoklukta formül vardır. Her formülün $V_\omega$'nın sonlu sayıda sabit elemanından söz etmesine de izin verebiliriz. Bu hiçbir şeyi değiştirmez, çünkü $V_\omega$ sayılabilirdir ve elemanlarının yalnızca sayılabilir çoklukta sonlu listesi vardır. Ama $V_\omega$'nın sayılamaz çoklukta alt kümesi vardır (@cor:card-power-nat-uncountable). Bu yüzden $V_\omega$'nın alt kümelerinin çoğu için bir formül yoktur.

Formülü olmayan bir alt kümeyi gösterebiliriz bile. $\varphi_0, \varphi_1, \varphi_2, \dots$ bir serbest değişkenli bütün formüllerin bir listesi olsun ve $D$ şu küme olsun:
$$ D = \{n \in \omega : \varphi_n \text{ şurada yanlıştır: } V_\omega \text{, şu değer için: } x = n\} . $$
$\varphi_n$ formülü $D$'yi seçiyorsa, $n \in D$ ancak ve ancak $\varphi_n$ formülü $n$ için yanlış ise, yani $n \notin D$ ise geçerlidir. Bu bir çelişkidir, bu yüzden listedeki hiçbir formül $D$'yi seçmez. $D$'yi sözcüklerle betimledik ve yine de $V_\omega$ üzerindeki hiçbir formül onu söylemez. “$\varphi_n$, $V_\omega$ içinde yanlıştır” sözleri $V_\omega$'dan dışarıdan söz eder.

Bir sonraki aşama olan $V_{\omega + 1}$, $V_\omega$'nın bütün alt kümelerini içerir: adı olanları da olmayanları da. Kuvvet kümesi aksiyomu bu alt kümelerin neler olduğunu söylemez. CH sorusu bunlardan kaç tane olduğudur ve burada aksiyomlar sessizdir. Kurt Gödel daha dikkatli bir inşa istedi:

> Yeni bir aşama, yalnızca bir formülün önceki aşamadan seçtiği alt kümeleri alırsa ne olur?

İlk aşamalar değişmez. $\omega + 1$'de yeni aşama sayılabilirdir, $V_{\omega + 1}$ ise değildir. Ordinaller olduğu sürece devam ederiz. Bütün aşamaların birleşimi, $\mathbf{L}$ denen bir sınıftır. Onun içinde her kümenin nasıl yapıldığını biliriz ve Bölüm 3 bu sayede onun gerçek sayılarını sayabilir.

Bu bölümün geri kalanı üç soruyu yanıtlar. Birleşim, ZF aksiyomlarını sağlar mı? İnşa, onu içinde yaptığımız evrene bağlı mıdır? Ve bir küme, aşamalardan biri olduğunu nasıl anlayabilir?

::: check chk:cstr-opening
1. $V_3$ içinde $\{0, 1, 2\}$ kümesini seçen bir formül yazın.
2. $V_3$'ün hangi alt kümesini $\exists y\, (y \in x \wedge \neg \exists z\ z \in y)$ formülü seçer?
3. $A = \{0, \{1\}\}$ olsun. Elemanların hiçbiri diğerinin elemanı değildir. Bir formül $A$ içinde $\{0\}$ kümesini seçebilir mi?
:::
