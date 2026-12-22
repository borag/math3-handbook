---
title: Filtreler, ultrafiltreler ve Stone teoremi
source: content/F2-logic/02-boolean-algebras-sat/05-bool-ultrafilters.md
source_hash: "bb1df2ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonsuz bir Boole cebirinin atomu olmayabilir, bu yüzden @thm:bool-finite-representation teoreminin ispatı sonsuz cebirlere genişlemez. M. H. Stone 1936'da her Boole cebirinin bir küme cebirine izomorf olduğunu ispatladı [@stone1936]. Onun ispatı atomların yerine maksimal idealleri koyar, biz de dual kavramı kullanıyoruz. Sonlu bir cebirin $a$ atomu, onun üstündeki elemanların kümesiyle belirlenir ve bu kümelerin, her Boole cebirinde anlamlı olan bir tanımı vardır. Bunlar ultrafiltrelerdir.

## Filtreler

::: definition def:bool-filter (Filtre)
Şu koşulları sağlayan bir $F \subseteq B$ alt kümesine $B$ Boole cebirinin bir **filtre**si (filter) denir: $1 \in F$; $a, b \in F$ ise $a \wedge b \in F$; $a \in F$ ve $a \leq b$ ise $b \in F$. $0 \notin F$ ise filtreye öz filtre denir.
:::

::: lean def:bool-filter
:::

Filtre, “büyük” elemanlardan oluşan bir kümedir ve her şeyi içermiyorsa öz filtredir. Örnekler:

1. Her $a \in B$ için $\{b : a \leq b\}$ kümesi bir filtredir, $a$'nın esas filtresidir. $a \neq 0$ ise öz filtredir.
2. $\mathcal{P}(\mathbb{N})$ içinde sonlu tümleyenli kümeler, esas olmayan bir öz filtre oluşturur.
3. $\mathcal{L}_V$ içinde, bir $\Gamma$ formül kümesi için $\Gamma \models \varphi$ olan $[\varphi]$ sınıfları bir filtre oluşturur. Bu filtre, @prop:plf-consequence-unsat gereğince ancak ve ancak $\Gamma$ sağlanabilirse özdür.

$0$, $\vee$ ve “altında” ile kurulan dual kavram idealdir.

$F$ bir filtre ve $b \in B$ ise $\{c : u \wedge b \leq c \text{ olacak şekilde bir } u \in F \text{ vardır}\}$ kümesi bir filtredir. Bu, $F$ ile $b$'yi içeren en küçük filtredir, yani $F$ ve $b$ tarafından üretilen filtredir. Bu filtre, ancak ve ancak her $u \in F$ için $u \wedge b \neq 0$ ise özdür.

## Ultrafiltreler

::: definition def:bool-ultrafilter (Ultrafiltre)
Başka hiçbir öz filtrenin içinde yer almayan bir $U$ öz filtresine $B$'nin bir **ultrafiltre**si (ultrafilter) denir. $B$'nin ultrafiltrelerinin kümesini $\operatorname{Ult}(B)$ ile yazarız.
:::

::: lean def:bool-ultrafilter
:::

Yani ultrafiltre, öz filtrelerin $\subseteq$ ile sıralanmış kümesinin maksimal elemanıdır. Sonlu bir Boole cebirinde ultrafiltreler, atomların esas filtreleridir (@fig:bool-ultrafilter).

::: figure fig:bool-ultrafilter {fig=f2-bool-ultrafilter width=0.55}
$a$'yı içeren kümelerin ultrafiltresi işaretlenmiş $\mathcal{P}(\{a, b, c\})$ küpü. Bu ultrafiltre, $\{a\}$ atomunun üstündeki elemanların kümesidir ve her $A$ ile tümleyeni çiftinden tek birini içerir.
:::

::: proposition prop:bool-ultrafilter-char (Ultrafiltreler)
$B$'nin bir $U$ öz filtresi için şunlar denktir:

1. $U$ bir ultrafiltredir;
2. her $a \in B$ için $a \in U$ ya da $a' \in U$;
3. her $a, b \in B$ için $a \vee b \in U$ ise $a \in U$ ya da $b \in U$.
:::

::: proof
1 ile 2'nin denk olduğunu ispatlarız; 3'ü @exr:bool-ultrafilter-char ekler. $U$ bir ultrafiltre ve $a \notin U$ olsun. $U$ ile $a$ tarafından üretilen filtre $U$'dan büyüktür, bu yüzden öz değildir ve bir $u \in U$ için $u \wedge a = 0$ olur. O zaman $u = u \wedge (a \vee a') = u \wedge a'$ olur, yani $u \leq a'$ ve $a' \in U$. Tersine, $U$ 2'yi sağlasın ve $G \supseteq U$ bir filtre olsun, öyle ki $G \setminus U$ içinde bir $a$ bulunsun. O zaman $a' \in U \subseteq G$ olur, yani $0 = a \wedge a' \in G$ ve $G$ öz değildir.
:::

::: lean prop:bool-ultrafilter-char
:::

Ultrafiltreler, $\mathbf{2}$'ye giden homomorfizmaların ikinci bir biçimidir. $g \colon B \to \mathbf{2}$ bir homomorfizma ise $\{a : g(a) = 1\}$ bir ultrafiltredir. $U$ bir ultrafiltre ise $a \in U$ için $g_U(a) = 1$, aksi hâlde $g_U(a) = 0$ olarak tanımlanan fonksiyon bir homomorfizmadır: $U$ bir filtre olduğu için $\wedge$ işlemini korur, tümleyenleri ise @prop:bool-ultrafilter-char gereğince korur. $\mathcal{L}_V$ için bu, ultrafiltrelerin yine doğruluk atamaları olduğunu söyler: $v$, $v$'nin sağladığı formüllerin sınıflarından oluşan ultrafiltreyi verir.

## Ultrafiltre lemması

::: lemma lem:bool-ultrafilter-exists (Ultrafiltre lemması, sayılabilir durum)
$B$ sayılabilir bir Boole cebiri olsun. $B$'nin her $F$ öz filtresi bir ultrafiltrenin içinde yer alır.
:::

::: proof
$B$'nin elemanlarını $b_0, b_1, b_2, \dots$ diye listeleyin. $F_0 = F$ olsun. Bir $F_k$ öz filtresi verildiğinde, $F_k$ ile $b_k$ tarafından üretilen filtre öz ise $F_{k+1}$ bu filtre olsun, değilse $F_k$ ile $b_k'$ tarafından üretilen filtre olsun. İkincisi bu durumda özdür: $u, w \in F_k$ için $u \wedge b_k = 0$ ve $w \wedge b_k' = 0$ ise $u \leq b_k'$ ve $w \leq b_k$ olur, yani $u \wedge w \leq b_k' \wedge b_k = 0$ ve $0 \in F_k$ olur, bu da yanlıştır.

$U$, $F_0 \subseteq F_1 \subseteq \dots$ zincirinin birleşimi olsun. Bir filtrenin her koşulu en çok iki eleman içerir ve bu elemanlar tek bir $F_k$ içinde yer alır, dolayısıyla $U$ bir filtredir ve $0 \notin U$. Her $k$ için $b_k$ ya da $b_k'$, $F_{k+1} \subseteq U$ içinde bulunur. @prop:bool-ultrafilter-char gereğince $U$ bir ultrafiltredir.
:::

::: lean lem:bool-ultrafilter-exists
:::

İspat, listenin sırasıyla her eleman için bir karar verir. $\mathcal{P}(\mathbb{N})$ gibi sayılamaz bir $B$ için böyle bir liste yoktur. Lemma yine geçerlidir ama ispatı Zorn lemmasını gerektirir ve bunu bu bölümün Bağlantı kısmı verir.

## Stone temsil teoremi

::: theorem thm:bool-stone (Stone temsil teoremi)
$B$, her öz filtresi bir ultrafiltrenin içinde yer alan bir Boole cebiri olsun, örneğin sayılabilir bir cebir. $X = \operatorname{Ult}(B)$ ve $s(a) = \{U \in X : a \in U\}$ olsun. O zaman $s$, $B$'den $\mathcal{P}(X)$'e giden birebir bir homomorfizmadır. Yani $B$, $X$'in alt kümelerinden oluşan $s(B)$ Boole cebirine izomorftur.
:::

::: proof
Bir $U$ ultrafiltresi için, $U$ bir filtre olduğundan ancak ve ancak $a \in U$ ve $b \in U$ ise $a \wedge b \in U$ olur, yani $s(a \wedge b) = s(a) \cap s(b)$. @prop:bool-ultrafilter-char gereğince $a$ ile $a'$ elemanlarından tek biri $U$ içinde yer alır, yani $s(a') = X \setminus s(a)$. Demek ki $s$ bir homomorfizmadır.

$a \neq b$ olsun. O zaman $a \not\leq b$ ya da $b \not\leq a$ olur; genelliği bozmadan $a \not\leq b$ olsun. O zaman $a \wedge b' \neq 0$ olur, çünkü aksi hâlde $a = a \wedge (b \vee b') = a \wedge b$ olurdu. $a \wedge b'$ elemanının esas filtresi özdür, bu yüzden bir $U$ ultrafiltresinin içinde yer alır. O zaman $a \in U$ ve $b' \in U$ olur, yani $b \notin U$. Böylece $U \in s(a) \setminus s(b)$ ve $s(a) \neq s(b)$.
:::

::: lean thm:bool-stone
:::

$s$ dönüşümü, $B$'nin **Stone temsili**dir (Stone representation). Sonlu bir $B$ için ultrafiltreler atomların esas filtreleridir ve $s$, @thm:bool-finite-representation teoremindeki $h$ dönüşümüdür. $\mathcal{L}_V$ için $X$, $V$ üzerindeki doğruluk atamalarının kümesidir ve $s([\varphi])$, $\varphi$'yi sağlayan atamaların kümesidir. Böylece her formül, onu sağlayan atamaların kümesiyle temsil edilir ve $\models$ sıralaması, Bölüm 1'deki gibi atama kümelerinin içerilmesine dönüşür.

::: check chk:bool-ultrafilters
1. $\mathcal{P}(\{a, b, c\})$ cebirinin ultrafiltrelerini listeleyin.
2. $\{A \subseteq \{a, b, c\} : a \in A \text{ ve } b \in A\}$ bir filtre midir? Bir ultrafiltre midir?
3. $\mathcal{L}_{\{p, q\}}$ içinde $p = 1$, $q = 0$ atamasına hangi ultrafiltre karşılık gelir? İçerdiği atomu söyleyin.
:::
