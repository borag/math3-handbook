---
title: Nesne olarak formüller
source: content/F2-logic/01-propositional-formulas/01-plf-formulas.md
source_hash: "be3a7627"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1'deki $(p \wedge q) \Rightarrow \neg r$ gibi bir formül, önermeler için bir kalıptı: $p$, $q$ ve $r$ yerine önermeler koyarsanız bir önerme elde edersiniz. Bu kitapta bir formül, sembollerden oluşan sonlu bir dizgidir; sayılarla yaptığımız gibi sayabildiğimiz, kesebildiğimiz ve karşılaştırabildiğimiz bir şeydir. Bu kısım sembolleri belirler ve hangi dizgilerin formül olduğunu söyler.

## Semboller

::: definition def:plf-propositional-variable (Önerme değişkenleri ve semboller)
Her doğal sayı için bir tane olmak üzere $p_0, p_1, p_2, \dots$ sembollerine **önerme değişkenleri** (propositional variables) denir. Diğer semboller $\bot$ sabiti, $\neg$, $\wedge$, $\vee$, $\to$ ve $\leftrightarrow$ bağlaçları ve $($ ile $)$ parantezleridir. Bir *dizgi*, sembollerden oluşan sonlu bir dizidir.
:::

::: lean def:plf-propositional-variable
:::

Önerme değişkenleri için $p$, $q$ ve $r$ de yazarız. Her değişken tek bir semboldür: $p_{12}$ üç değil, tek bir semboldür. “Falsum” diye okunan $\bot$ sabiti, sabit bir yanlış önermenin yerini tutar. $\to$ bağlacı, F1'in $\Rightarrow$ ile yazdığı “eğer ... ise” bağlacıdır; yeni okun nedeni aşağıda gelecek. Bir dizginin uzunluğu, sembollerinin sayısıdır. İki dizginin uzunlukları aynıysa ve her yerde aynı sembol bulunuyorsa bu iki dizgi eşittir. $\sigma\tau$ dizgisi, $\sigma$'nın ardından $\tau$ gelen dizgidir ve $\sigma$, $\sigma\tau$'nun bir *başlangıç dilimi*dır; $\tau$ boş değilse $\sigma$ bir öz başlangıç dilimidir.

Değişkenler kümesi sayılabilirdir (F1, Kısım 10.3). Sonraki bazı bölümler daha fazla değişken gerektirir ve bu bölümün her sonucu, aynı ispatlarla, herhangi bir değişkenler kümesi için geçerlidir.

## Formüller

Formül, değişkenlerden ve $\bot$'dan bağlaçlarla adım adım kurabildiğimiz bir dizgidir. Adımların listesi, dizginin bir formül olduğunun belgesidir.

::: definition def:plf-formula (Formül)
Her $\sigma_k$ terimi şu biçimlerden birinde olan sonlu bir $\sigma_1, \dots, \sigma_n$ dizgiler dizisine *kuruluş dizisi* denir:

1. bir önerme değişkeni ya da $\bot$;
2. bir $i < k$ için $\neg \sigma_i$;
3. bazı $i, j < k$ için $(\sigma_i \wedge \sigma_j)$, $(\sigma_i \vee \sigma_j)$, $(\sigma_i \to \sigma_j)$ ya da $(\sigma_i \leftrightarrow \sigma_j)$.

Bir dizgi bir kuruluş dizisinin son dizgisiyse bu dizgiye **önerme formülü** (propositional formula) ya da kısaca formül denir. 1. biçimdeki formüllere *atomik* denir.
:::

::: lean def:plf-formula
:::

İkili bağlaçlar bir çift parantezle gelir, $\neg$ ise parantezsiz gelir. Dört ikili bağlacın herhangi biri için $\circ$ yazarız; böylece 3. biçim $(\sigma_i \circ \sigma_j)$ olur.

::: example ex:plf-construction (Bir kuruluş dizisi)
@fig:plf-opening içindeki $((p \wedge q) \to \neg r)$ dizgisi bir formüldür, çünkü şu bir kuruluş dizisidir:
$$ p, \quad q, \quad (p \wedge q), \quad r, \quad \neg r, \quad ((p \wedge q) \to \neg r) . $$
Her dizgi ya bir değişkendir ya da listede daha önce gelen dizgilerden yapılmıştır. Dizi tek değildir: $r, \neg r, p, q, (p \wedge q), ((p \wedge q) \to \neg r)$ dizisi de olur, içine fazladan dizgiler konmuş her dizi de olur.
:::

Bir kuruluş dizisindeki her dizgi bir formüldür, çünkü dizinin o dizgiye kadar olan kısmı yine bir kuruluş dizisidir. Bu, bir formülün biçimiyle ilgili ilk olguyu verir.

::: lemma lem:plf-forms (Dört biçim)
Her $\varphi$ formülü ya bir değişkendir, ya $\bot$'dur, ya bir $\psi$ formülü için $\neg \psi$'dir ya da $\psi$ ve $\chi$ formülleri ve bir $\circ$ ikili bağlacı için $(\psi \circ \chi)$'dir. Son iki durumda $\psi$ ve $\chi$, $\varphi$'den kısadır.
:::

::: proof
$\varphi$ ile biten bir kuruluş dizisi alın. Son dizgi, @def:plf-formula tanımındaki 1, 2 ya da 3. biçimdedir. 2. durumda bu dizgi $\neg \sigma_i$'dir ve $\sigma_1, \dots, \sigma_i$ bir kuruluş dizisi olduğu için $\sigma_i$ bir formüldür. 3. durum, iki dizgiyle aynı biçimde gider. $\neg \psi$ dizgisinde $\psi$'dekinden bir sembol fazla vardır; $(\psi \circ \chi)$ dizgisinde ise $\psi$ ile $\chi$'nin toplamından üç sembol fazla vardır.
:::

::: lean lem:plf-forms
:::

Karşıtı da doğrudur: bir değişken ve $\bot$ formüldür, $\psi$ ve $\chi$ formülse $\neg \psi$ ve $(\psi \circ \chi)$ de formüldür. $\psi$ için bir kuruluş dizisini $\chi$ için bir kuruluş dizisine ekleyin ve yeni dizgiyi sona koyun. Demek ki formüller, üç kuralın ürettiği dizgilerdir. Başka bir deyişle formüller kümesi, atomik formülleri içeren ve kurallar altında kapalı olan en küçük dizgiler kümesidir (@exr:plf-smallest-set).

Lemma, bir dizginin formül olmadığını göstermeye de yarar. $(p)$ dizgisi bir parantezle başlar, bu yüzden $(\psi \circ \chi)$ biçiminde olmalıdır, ama hiçbir ikili bağlaç içermez. $p \wedge q$ dizgisinde birden çok sembol vardır ve dizgi bir değişkenle başlar; bu yüzden dört biçimden hiçbirinde değildir.

::: example ex:plf-not-formulas (Formül olmayan dizgiler)
Şu dizgilerin hiçbiri formül değildir: $\neg$, $p q$, $(p \wedge q$, $(p \wedge q \vee r)$, $(\neg p)$, $)p($. $(p \wedge q \vee r)$ dizgisine bakalım: $(\psi \circ \chi)$ biçiminde olsaydı $\circ$ bağlacı $\wedge$ ya da $\vee$ olurdu. $\circ = \wedge$ ise $\chi = q \vee r$, $\circ = \vee$ ise $\psi = p \wedge q$ çıkar. Yukarıdaki akıl yürütmeye göre bunların hiçbiri formül değildir.
:::

Parantezler dizgileri uzatır. Formüller hakkında yazarken en dıştaki parantez çiftini atarız: $(p \wedge q)$ yerine $p \wedge q$, $((p \wedge q) \to \neg r)$ yerine $(p \wedge q) \to \neg r$ yazarız. Başka hiçbir parantezi atmayız. Bu yalnızca yazışımızla ilgili bir anlaşmadır; formüllerin kendileri bütün parantezlerini korur. Sembol sayısının önemli olduğu yerde formülü eksiksiz yazarız.

## Nesne dili ve üst dil

Bu kitap aynı anda iki dil kullanır ve bunları birbirinden ayırmak işe yarar. Formüller, incelediğimiz dil olan *nesne dilinin* dizgileridir. Formüller hakkında ispatladığımız önermeler ise *üst dildedir*; üst dil, F1'in matematiğiyle birlikte kullandığımız Türkçedir. “$(p \to q)$ bir formüldür” cümlesi, nesne dilinin bir dizgisi hakkında üst dilde kurulmuş bir önermedir. @fig:plf-object-meta içindeki resim bu iki katmanı gösteriyor.

::: figure fig:plf-object-meta {fig=f2-plf-object-meta width=0.95}
İki katman. Altta: formüller, yani nesne dilinin dizgileri. Üstte: formüller hakkında üst dilde kurulmuş önermeler. F1'in çift oku $\Rightarrow$ yalnızca üst katmanda, önermeler arasında durur; bir formülün içindeki ok $\to$'dur.
:::

İki okun nedeni budur. Bir formülün içinde, nesne dilinin bir sembolü olan $\to$ okunu yazarız. Üst dilin önermeleri arasında ise F1'deki gibi $\Rightarrow$ ve $\Leftrightarrow$ yazarız ve bunlarla F1'in kurallarına göre akıl yürütürüz. Yani “$\varphi$ bir totolojidir $\Rightarrow$ $\neg \varphi$ sağlanabilir değildir” formüller hakkında bir önermedir, $(p \to \neg \neg p)$ ise bir formüldür.

$\varphi$, $\psi$ ve $\chi$ Yunan harfleri, üst dilde formüllere verilen adlardır; $\Gamma$ ve $\Delta$ ise formül kümelerinin adlarıdır. Bunlar nesne dilinin sembolleri değildir. $(\varphi \wedge \psi)$ yazdığımızda, bir sol parantezden, $\varphi$ dizgisinden, $\wedge$ sembolünden, $\psi$ dizgisinden ve bir sağ parantezden oluşan dizgiyi kastederiz. Ayrı satırda gösterilen bir formüldeki $p$ gibi bir harf, nesne dilinin bir değişkenidir.

Bu ayrım bir zevk meselesi değildir. Bölüm 11'de bir aritmetik formülü, dizgilerin sayılarla kodlanması yoluyla formüller hakkında bir şey söyler. Bir formülün söylediği ile bizim o formül hakkında söylediğimiz arasında net bir çizgi olmazsa Gödel'in argümanı ifade bile edilemez.

Lean'de ve F4'te formüller tümevarımsal bir tip oluşturur; yani bir formül baştan bir ağaçtır. Biz dizgilerle çalışırız, çünkü hem bir ispat denetleyicisi hem de bir okur metin okur ve asıl iş, metinden ağaca geçişte yatar.

::: check chk:plf-formulas
1. $(\neg (p \vee q) \leftrightarrow (\neg p \wedge \neg q))$ için bir kuruluş dizisi yazın.
2. Şu dizgilerden hangileri formüldür: $\neg \neg p$, $(\neg p)$, $(p \to (q \to p))$, $((p \vee q)$?
3. “$(p \to q)$ bir formüldür” bir formül müdür, yoksa üst dilin bir önermesi mi?
:::
