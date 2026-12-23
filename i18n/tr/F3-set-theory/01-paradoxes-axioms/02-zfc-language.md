---
title: Küme teorisinin dili
source: content/F3-set-theory/01-paradoxes-axioms/02-zfc-language.md
source_hash: "db08d8e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 1.1'deki ayırma kuralı, bir $A$ kümesinden $\{x \in A : P(x)\}$ kümesini ayırır. Hangi $P$ özelliklerini kullanabilir? “$x$, bu odadaki bir kişinin on kelimeyle tarif edebildiği bir kümedir” özelliği iyi bir özellik değildir, çünkü anlamı belli değildir. Zermelo “belirli” özellikler istedi ama bunların tam olarak ne olduğunu söylemedi. Küme teorisinin bugün kullandığı cevap kesindir: bir özellik, küçük bir dilin formülüdür. Bu kısım dili verir.

## Formüller

Dilde, kümelerin yerine geçen $x$, $y$, $z$, $a$, $b$, $A$, $B$ gibi değişkenler vardır. Değişkenler arasına konan iki işaret vardır, $\in$ ve $=$. Bunlara F1'in mantık işaretleri eklenir.

::: definition def:zfc-formula (Küme teorisinin formülü)
*Küme teorisinin formülleri* şu kurallarla kurulur.

1. $x$ ve $y$ değişkenleri için $x \in y$ ve $x = y$ dizileri formüldür. Bunlara atomik formüller denir.
2. $\varphi$ ve $\psi$ formül ise $\neg \varphi$, $(\varphi \wedge \psi)$, $(\varphi \vee \psi)$, $(\varphi \to \psi)$ ve $(\varphi \leftrightarrow \psi)$ de formüldür.
3. $\varphi$ bir formül ve $x$ bir değişken ise $\forall x \, \varphi$ ve $\exists x \, \varphi$ formüldür.
:::

::: lean def:zfc-formula
:::

Bir değişkenin formülde hiçbir niceleyicinin bağlamadığı bir bulunuşu varsa değişken o formülde *serbesttir*; bu, F1, Kısım 2.2'deki gibidir. $x$'in serbest olabileceği bir formülü $\varphi(x)$ ile yazarız. Diğer serbest değişkenleri, yani *parametreleri* adlandırmak istediğimizde $\varphi(x, p_1, \dots, p_k)$ yazarız. F2 bu tür formülleri birer nesne olarak inceler. Burada onları “özellik”in kesin bir biçimi olarak kullanırız ve F1'in mantığıyla okuruz.

Bu kitaptaki bütün diğer işaretler kısaltmadır. Her biri $\in$ ve $=$ ile yazılmış bir formülün yerine geçer.

::: example ex:zfc-abbreviations (Kısaltmalar)
1. $x \subseteq y$, $\forall z \, (z \in x \to z \in y)$ yerine geçer.
2. $x = \emptyset$, $\forall z \, \neg (z \in x)$ yerine geçer, yani $x$'in hiç elemanı yoktur.
3. $z = \{x, y\}$, $\forall w \, (w \in z \leftrightarrow (w = x \vee w = y))$ yerine geçer.
4. $z = \bigcup x$, $\forall w \, (w \in z \leftrightarrow \exists y \, (y \in x \wedge w \in y))$ yerine geçer.
5. $z = \mathcal{P}(x)$, $\forall w \, (w \in z \leftrightarrow w \subseteq x)$ yerine geçer. Burada $w \subseteq x$, 1. maddeyle açılır.
6. $\forall y \in x \; \varphi$, $\forall y \, (y \in x \to \varphi)$ yerine, $\exists y \in x \; \varphi$ ise $\exists y \, (y \in x \wedge \varphi)$ yerine geçer.
:::

3\. maddedeki formül, $\{x, y\}$ kümesinin var olduğunu söylemez. Bir $z$ kümesinin $\{x, y\}$ olmasının ne demek olduğunu söyler. Çiftleme aksiyomu ise böyle bir $z$'nin var olduğunu söyler. Aynı biçimde $\bigcup$ ya da $\mathcal{P}$ gibi her işaret anlamını iki adımda kazanır. Bir formül $z$'nin ne zaman o küme olduğunu söyler, bir aksiyom ya da bir teorem de böyle tek bir $z$ bulunduğunu söyler.

Dil küçüktür ama F1'in bütün matematiği için yeterlidir. Bu bölümün geri kalanı ve Bölüm 2, bu dilde “$f$, $A$'dan $B$'ye bir fonksiyondur” ve “$n$ bir doğal sayıdır” cümlelerinin nasıl söyleneceğini gösterir. Her yeni sözcük bir formülün kısaltmasıdır. Formül uzundur ama onu hiçbir zaman açıkça yazmanız gerekmez.

## Sınıflar

Tek serbest değişkenli bir $\varphi(x)$ formülü, onu doğru yapan $x$ kümelerini seçer. Bu kümeler bazen bir küme oluşturur, bazen oluşturmaz.

::: definition def:zfc-class (Sınıf)
$\{x : \varphi(x, p_1, \dots, p_k)\}$ biçimindeki bir topluluğa **sınıf** (class) denir; burada $\varphi$ bir formül, $p_1, \dots, p_k$ sabit kümelerdir. $a \in \{x : \varphi(x)\}$ önermesi, $\varphi(a)$ için bir kısaltmadır. Bir $C$ sınıfı, $\forall x \, (x \in c \leftrightarrow x \in C)$ olacak şekilde bir $c$ kümesi varsa *kümedir*. Küme olmayan sınıfa **öz sınıf** (proper class) denir.
:::

::: lean def:zfc-class
:::

Sınıf bir konuşma biçimidir. “$a$, $C$ sınıfındadır” dediğimizde, $a$'nın $C$'nin formülünü sağladığını kastederiz. Sınıflar teorinin nesneleri değildir ve hiçbir değişken onların üzerinde dolaşmaz. Her $c$ kümesi, $x \in c$ formülüyle verilen bir sınıftır.

::: example ex:zfc-classes (Sınıflar)
1. Bütün kümelerin sınıfı $\mathbf{V} = \{x : x = x\}$.
2. Russell sınıfı $\{x : x \notin x\}$.
3. $\{x : x = \{y, z\}$ olacak şekilde $y$ ve $z$ vardır$\}$ sınıfı, yani bir ya da iki elemanlı bütün kümelerin sınıfı.
4. Bir $A$ kümesi için $\{x : x \in A \wedge x \notin x\}$ sınıfı. Bu, Kısım 1.3'teki ayırma aksiyomu gereğince bir kümedir.
:::

İlk iki sınıf özdür. Russell sınıfı için bu, Russell paradoksudur. $\mathbf{V}$ için bunu aşağıda @thm:zfc-no-universal-set gösterir. Üçüncü sınıf da özdür (@exr:zfc-singletons-proper). Demek ki bir sınıf, ancak aksiyomlar aynı elemanlara sahip bir küme verdiğinde kümedir.

Sınıfları $\mathbf{V}$ gibi kalın yazarız. F1'in işlemleri sınıflara genişler. $C$ ve $D$ sınıfları için $C \subseteq D$, $C$'deki her kümenin $D$'de olduğu anlamına gelir. $C \cap D$ ise “$\varphi_C(x) \wedge \varphi_D(x)$” formülüyle verilen sınıftır. Bir sınıf üzerindeki fonksiyona, örneğin $\mathbf{V}$ üzerinde $x \mapsto \{x\}$ fonksiyonuna, *sınıf fonksiyonu* denir. Böyle bir fonksiyon, bir $\psi(x, y)$ formülüyle verilir: sınıftaki her $x$ için $\psi(x, y)$ koşulunu sağlayan tek bir $y$ vardır. Kısım 1.5'teki değiştirme aksiyomu sınıf fonksiyonlarını kullanır.

::: pitfall
Sınıflar üzerinden niceleme yapmayın. “Her $C$ sınıfı için” dilin bir önermesi değildir, çünkü bir değişken yalnızca bir kümenin yerine geçer. Bir teorem bütün sınıflar hakkındaysa, bu her formül için bir tane olmak üzere bir teorem listesidir ve buna *şema* denir. Ayırma ve değiştirme aksiyomları bu anlamda şemadır.
:::

## Aksiyomlar

ZFC teorisi, bu dilde yazılmış bir önerme listesidir. Her önermeye aksiyom denir. Küme teorisinin teoremleri ise aksiyomlardan F1'in mantığıyla çıkan önermelerdir. Sonraki dört kısım aksiyomları şu sırayla verir:

1. genişleme ve ayırma (Kısım 1.3);
2. çiftleme, birleşim ve kuvvet kümesi (Kısım 1.4);
3. sonsuzluk ve değiştirme (Kısım 1.5);
4. temel ve seçim (Kısım 1.6).

Teorinin nesneleri kümelerdir ve başka bir şey yoktur. Küme olmayan sayılar, noktalar ya da fonksiyonlar yoktur. Bölüm 2 hepsini küme olarak kurar. Bu, teoriyi küçük yapar ve F1'in her nesnesini, elemanları küme olan, onların elemanları da küme olan ve bu böyle $\emptyset$'ye kadar inen bir küme yapar.

::: check chk:zfc-language
1. $x \cap y = \emptyset$ ifadesini $\in$ ve $=$ ile bir formül olarak yazın.
2. “$x$'in tek bir elemanı vardır” ifadesini bir formül olarak yazın.
3. $\{x : x \in x\}$ bir sınıf mıdır? Bir küme midir? Her cevap için bir gerekçe verin. İkincisi için Kısım 1.6'daki temel aksiyomunu kullanın.
:::
