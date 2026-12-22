---
title: Modeller, geçerlilik ve sonuç
source: content/F2-logic/05-first-order-languages/06-fol-models.md
source_hash: "f2425fa7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sağlama, bir yapının bir formülü ne zaman doğru yaptığını söyler. Bu kısım onu, Bölüm 1'in önerme mantığı için kurduğu kavramlara çevirir: sağlayan atamaların yerine modeller, totolojilerin yerine geçerli formüller ve sonuç. Ayrıca cümle kümelerinin, sıralamalar ya da denklik bağıntıları gibi yapı sınıflarını nasıl betimlediğini gösterir.

## Modeller ve sonuç

::: definition def:fol-model (Model)
$\Gamma$, bir $\mathcal{L}$ dilinin cümlelerinden oluşan bir küme olsun. Her $\sigma \in \Gamma$ için $\mathfrak{A} \models \sigma$ olduğunda bir $\mathfrak{A}$ $\mathcal{L}$-yapısına $\Gamma$'nın bir **model**i denir ve $\mathfrak{A} \models \Gamma$ yazılır. $\Gamma$ kümesinin bir modeli varsa küme *sağlanabilir*dir.
:::

::: lean def:fol-model
:::

Aksiyomlar cümle olarak yazılır ve modelleri, onlara uyan yapılardır. Serbest değişkenleri olan bir $\varphi$ formülü için, her atama $\varphi$'yi sağladığında da $\mathfrak{A} \models \varphi$ yazarız. $\operatorname{FV}(\varphi) = \{x_1, \dots, x_n\}$ ise bu, ancak ve ancak $\mathfrak{A} \models \forall x_1 \cdots \forall x_n \, \varphi$ ise doğrudur. Bu yüzden bir aksiyomun serbest değişkenleri, bir cebir yasasının alışılmış $x + y = y + x$ yazılışında olduğu gibi, evrensel nicelenmiş diye okunur.

::: definition def:fol-consequence (Sonuç ve geçerlilik)
$\Gamma$ bir formül kümesi ve $\varphi$, $\mathcal{L}$'nin bir formülü olsun. Her $\mathfrak{A}$ $\mathcal{L}$-yapısı ve $\mathfrak{A}$ için her $s$ ataması için şu doğruysa $\varphi$'ye $\Gamma$'nın bir *sonuç*u denir ve $\Gamma \models \varphi$ yazılır: her $\gamma \in \Gamma$ için $\mathfrak{A} \models \gamma[s]$ ise $\mathfrak{A} \models \varphi[s]$. $\varnothing \models \varphi$ olduğunda, yani her yapı her atama altında $\varphi$'yi sağladığında, $\varphi$ formülüne **geçerli** (valid) denir ve $\models \varphi$ yazılır. $\varphi \models \psi$ ve $\psi \models \varphi$ ise $\varphi$ ve $\psi$ formülleri *mantıksal olarak denk*tir.
:::

::: lean def:fol-consequence
:::

Cümleler için $\Gamma \models \sigma$ şunu söyler: $\Gamma$'nın her modeli $\sigma$'nın da bir modelidir. $\models$ gösteriminin artık üç kullanımı var: solunda bir yapı olan $\mathfrak{A} \models \varphi[s]$, solunda bir formül kümesi olan $\Gamma \models \varphi$ ve solunda hiçbir şey olmayan $\models \varphi$. Bunları solda duran şey birbirinden ayırır. Geçerli formüller totolojilerin rolünü oynar ve mantıksal denklik, F1'deki [[logical-equivalence|mantıksal denklik]] kavramını niceleyicili formüllere genişletir.

@prop:plf-consequence-unsat ve @prop:plf-semantic-deduction ispatları, doğruluk atamalarının yerine yapılar ve atamalar konarak kelimesi kelimesine çalışır. Bu yüzden $\Gamma \models \varphi$ ancak ve ancak hiçbir yapı ve atama $\Gamma \cup \{\neg \varphi\}$'yi sağlamıyorsa doğrudur, $\Gamma \cup \{\varphi\} \models \psi$ de ancak ve ancak $\Gamma \models \varphi \to \psi$ ise doğrudur. $\Gamma \not\models \varphi$ göstermek için bir *karşı model* veririz: $\Gamma$'yı sağlayan ama $\varphi$'yi sağlamayan bir yapı ve bir atama.

## Aksiyomlar ve modelleri

İşte bazı aksiyom kümeleri. Bunları, evrensel nicelenmiş diye okunan serbest değişkenlerle yazıyoruz.

1. $\{<\}$ dilinde bir katı sıralamanın aksiyomları: yansımasızlık $\neg (x < x)$ ve geçişkenlik $(x < y \wedge y < z) \to x < z$. Bir *katı tam sıralama* ayrıca üçlü karşılaştırılabilirliğe, $(x < y \vee x = y) \vee y < x$, bir *yoğun sıralama* ise ayrıca $x < y \to \exists z \, (x < z \wedge z < y)$ özelliğine sahiptir.
2. $\{E\}$ dilinde bir denklik bağıntısının aksiyomları: $E(x, x)$, $E(x, y) \to E(y, x)$ ve $(E(x, y) \wedge E(y, z)) \to E(x, z)$.
3. $\{e, \cdot\}$ dilinde bir grubun aksiyomları: $(x \cdot y) \cdot z = x \cdot (y \cdot z)$, $x \cdot e = x \wedge e \cdot x = x$ ve $\exists y \, (x \cdot y = e \wedge y \cdot x = e)$.

Birinci kümenin modelleri tam olarak katı sıralamalardır. İkincisinin modelleri, @def:equivalence-relation anlamında, tam olarak bir denklik bağıntısı olan kümelerdir. Üçüncünün modelleri tam olarak gruplardır. Katı sıralamalar hakkında yalnızca aksiyomları kullanan bir teorem, aksiyomların bir sonucudur. Örneğin bir katı sıralamanın aksiyomlarının bir sonucu $x < y \to \neg (y < x)$'tir: bir modelde $a < b$ ve $b < a$ ise geçişkenlikten $a < a$ olur, bunu da yansımasızlık yasaklar.

Üçlü karşılaştırılabilirlik, bir katı sıralamanın aksiyomlarının bir sonucu değildir. Bir karşı model, boş bağıntılı $\{0, 1\}$ evrenidir: yansımasız ve geçişkendir, $0$ ile $1$ ise karşılaştırılamaz. Bir aksiyomun diğerlerinden çıkmadığını göstermenin genel yolu budur: diğerlerinin, o aksiyomun sağlanmadığı bir modelini vermek.

## Geçerli formüller

::: proposition prop:fol-valid-examples (Bazı geçerli formüller)
Bütün $\varphi$ ve $\psi$ formülleri, bütün $x$ ve $y$ değişkenleri ve her $t$ terimi için şu formüller geçerlidir:

1. bir $\theta(p_1, \dots, p_n)$ totolojisinde her $p_i$ yerine bir $\varphi_i$ formülü konarak elde edilen her formül;
2. $\forall x \, \varphi \to \exists x \, \varphi$;
3. $\neg \forall x \, \varphi \leftrightarrow \exists x \, \neg \varphi$ ve $\neg \exists x \, \varphi \leftrightarrow \forall x \, \neg \varphi$;
4. $\exists x \, \forall y \, \varphi \to \forall y \, \exists x \, \varphi$;
5. $\forall x \, (\varphi \to \psi) \to (\forall x \, \varphi \to \forall x \, \psi)$;
6. $x \notin \operatorname{FV}(\varphi)$ olduğunda $\varphi \to \forall x \, \varphi$;
7. $t = t$.
:::

::: proof
Bir $\mathfrak{A}$ yapısı ve bir $s$ ataması seçelim.

1. $\mathfrak{A} \models \varphi_i[s]$ olduğunda $v(p_i) = 1$, aksi hâlde $v(p_i) = 0$ olacak biçimde bir $v$ doğruluk ataması tanımlayalım. @lem:plf-substitution-values lemmasındaki gibi $\theta$ üzerinde tümevarım, $\mathfrak{A}$'nın yerine koyma ile elde edilen formülü $s$ altında ancak ve ancak $\overline{v}(\theta) = 1$ ise sağladığını gösterir. $\theta$ bir totoloji olduğundan $\overline{v}(\theta) = 1$'dir.
2. Her $a \in A$ için $\mathfrak{A} \models \varphi[s(x \mid a)]$ ise, $A$ boş olmadığından bir $a$ için de öyledir.
3. @def:fol-satisfaction tanımının 4, 6 ve 7. maddeleri birinci formülün sol yanını “$\varphi$ her $a$ için $s(x \mid a)$ altında doğrudur, bu doğru değil” biçimine, sağ yanını ise “bir $a$ için $\varphi$, $s(x \mid a)$ altında yanlıştır” biçimine çevirir. F1'in değilleme yasası (@prop:negate-forall) gereğince bunlar aynıdır. İkinci formül, @prop:negate-exists ile aynı biçimde gösterilir.
4. Bu, F1'in @prop:exists-forall-implies-forall-exists önermesidir ve $a$ ile $b$'ye bağlı “$\mathfrak{A} \models \varphi[s(x \mid a)(y \mid b)]$” yüklemine uygulanır.
5. $\mathfrak{A}$'nın $s$ altında $\forall x \, (\varphi \to \psi)$ ve $\forall x \, \varphi$ formüllerini sağladığını varsayalım. Her $a$ için hem $\varphi \to \psi$ hem $\varphi$, $s(x \mid a)$ altında doğrudur, dolayısıyla $\psi$ da $s(x \mid a)$ altında doğrudur.
6. $\mathfrak{A} \models \varphi[s]$ ise, $s$ ve $s(x \mid a)$, $\operatorname{FV}(\varphi)$ üzerinde aynı değeri verdiğinden, @thm:fol-coincidence gereğince her $a$ için $\mathfrak{A} \models \varphi[s(x \mid a)]$ olur.
7. $t^{\mathfrak{A}}[s] = t^{\mathfrak{A}}[s]$.
:::

Madde 1'deki formüller *totolojik*tir: geçerlilikleri önerme mantığından gelir ve niceleyiciler hakkında hiçbir olguya gerek duymaz. Örneğin $\forall x \, R(x) \vee \neg \forall x \, R(x)$ totolojiktir; $p \vee \neg p$ formülünde $p$ yerine $\forall x \, R(x)$ konmuş hâlidir. $\forall x \, R(x) \to R(c)$ formülü @cor:fol-instance gereğince geçerlidir ama totolojik değildir: önerme biçimi olan $p \to q$ bir totoloji değildir.

Madde 4'teki formülün karşıtı geçerli değildir. Boş dilde $\forall y \, \exists x \, (x = y)$ her yapıda doğrudur, tanık $x = y$'dir. $\exists x \, \forall y \, (x = y)$ ise yalnızca tek elemanlı yapılarda doğrudur. Bu yüzden iki elemanlı bir yapı, $\forall y \, \exists x \, (x = y) \to \exists x \, \forall y \, (x = y)$ için bir karşı modeldir. Madde 6'daki yan koşul gereklidir: $x = c \to \forall x \, (x = c)$ formülü, iki elemanlı bir yapıda $s(x) = c^{\mathfrak{A}}$ olan bir atama altında yanlıştır.

## Elemanları saymak

Boş dil de elemanların sayısından söz edebilir. $n \geq 1$ için
$$
\lambda_n = \exists x_1 \, \exists x_2 \cdots \exists x_n \bigwedge_{1 \leq i < j \leq n} \neg (x_i = x_j) ,
$$
olsun. Burada büyük tümel evetleme, sola doğru gruplanmış $\binom{n}{2}$ tane $\neg (x_i = x_j)$ formülünün tümel evetlemesidir ve $\lambda_1 = \exists x_1 \, \neg \bot$'dur.

::: proposition prop:fol-at-least-n (Cümlelerle saymak)
Her $\mathfrak{A}$ yapısı ve her $n \geq 1$ için:

1. ancak ve ancak $A$'nın en az $n$ elemanı varsa $\mathfrak{A} \models \lambda_n$;
2. ancak ve ancak $A$'nın tam $n$ elemanı varsa $\mathfrak{A} \models \lambda_n \wedge \neg \lambda_{n + 1}$;
3. ancak ve ancak $A$ sonsuzsa $\mathfrak{A}$, $\{\lambda_n : n \geq 1\}$ kümesinin bir modelidir.
:::

::: proof
@def:fol-satisfaction tanımının 7. maddesi $n$ kez uygulanınca: her $\neg (x_i = x_j)$'yi sağlayan, yani $i < j$ için $a_i \neq a_j$ olan $a_1, \dots, a_n \in A$ varsa $\mathfrak{A} \models \lambda_n$ olur. Böyle elemanlar ancak ve ancak $A$'nın en az $n$ elemanı varsa vardır. Madde 2 ve 3, madde 1'den çıkar.
:::

::: lean prop:fol-at-least-n
:::

Demek ki “evrenin tam $n$ elemanı vardır” ve “evren sonsuzdur” birinci mertebeden mantıkta söylenebilir: birincisi tek bir cümleyle, ikincisi sonsuz bir cümle kümesiyle. Bölüm 8, “evren sonludur” sözünün hiçbir cümle kümesiyle söylenemeyeceğini gösterir.

Bağıntı sembolü olan cümleler daha ince sınıflar ayırır. $\{0, 1, \dots, n - 1\}$ evreninde, bir katı tam sıralamanın aksiyomlarının modelleri, elemanların en küçükten en büyüğe her dizilişine karşılık gelen $n!$ tane katı tam sıralamadır. examples/F2/fol içindeki `CountModels` fonksiyonu, @alg:fol-eval algoritmasını $n$ elemanlı küme üzerindeki her bağıntıda çalıştırır ve $n = 1, \dots, 5$ için $1$, $2$, $6$, $24$ ve $120$ model sayar. $n = 5$ için, yansımasızlığı sağlamayan $(a, a)$ çifti içeren bağıntıları atlar. @exr:fol-count-models alıştırmasında başka aksiyomların modelleri aynı biçimde sayılır.

::: check chk:fol-models
1. $\forall x \, \exists y \, R(x, y) \to \exists y \, \forall x \, R(x, y)$ için bir karşı model verin.
2. $\exists x \, (R(x) \to \forall y \, R(y))$ geçerli midir? (İki durumu deneyin: bir eleman $R$'yi sağlamıyor ya da böyle bir eleman yok.)
3. Boş dilde, en çok iki elemanlı yapılarda doğru, öbür yapılarda yanlış olan bir cümle yazın.
:::
