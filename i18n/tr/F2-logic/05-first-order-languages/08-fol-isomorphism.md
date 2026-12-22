---
title: Alt yapılar, izomorfizmalar ve prenex biçim
source: content/F2-logic/05-first-order-languages/08-fol-isomorphism.md
source_hash: "5b5a14e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım yapıları karşılaştırır. Alt yapı, bir yapının fonksiyonları altında kapalı bir parçasıdır ve niceleyicisiz formülleri korur. İzomorfizma, elemanların yeniden adlandırılmasıdır ve bütün formülleri korur. Kısmın son parçası her formülü, bütün niceleyicilerin başta durduğu bir biçime getirir; sonraki bölümler bir formülün ne kadar karmaşık olduğunu bu biçimle ölçer.

## Alt yapılar

::: definition def:fol-substructure (Alt yapı)
$\mathfrak{A}$ ve $\mathfrak{B}$ birer $\mathcal{L}$-yapısı olsun. $A \subseteq B$ ise ve aşağıdakiler sağlanıyorsa $\mathfrak{A}$'ya $\mathfrak{B}$'nin bir **alt yapı**sı (substructure) denir ve $\mathfrak{A} \subseteq \mathfrak{B}$ yazılır:

1. her $c$ sabit sembolü için $c^{\mathfrak{A}} = c^{\mathfrak{B}}$;
2. her $n$-li $f$ fonksiyon sembolü ve bütün $a_1, \dots, a_n \in A$ için $f^{\mathfrak{A}}(a_1, \dots, a_n) = f^{\mathfrak{B}}(a_1, \dots, a_n)$;
3. her $n$-li $R$ bağıntı sembolü için $R^{\mathfrak{A}} = R^{\mathfrak{B}} \cap A^n$.
:::

::: lean def:fol-substructure
:::

Demek ki bir alt yapı evreniyle belirlenir: her $c^{\mathfrak{B}}$'yi içeren ve her $f^{\mathfrak{B}}$ altında kapalı olan, boş olmayan bir $A \subseteq B$ [[subset|alt kümesi]]. Bağıntılar $A$'ya kısıtlanır. Yalnızca bağıntı sembolleri olan bir dilde boş olmayan her alt küme bir alt yapının evrenidir.

::: example ex:fol-substructures (Alt yapılar)
1. $(\mathbb{Z}, <) \subseteq (\mathbb{Q}, <) \subseteq (\mathbb{R}, <)$; ayrıca boş olmayan her rasyonel sayı kümesi, sıralamayla birlikte, $(\mathbb{Q}, <)$'nun bir alt yapısıdır.
2. $\{0, +\}$ dilinde çift tam sayılar $(\mathbb{Z}, 0, +)$'nın bir alt yapısını oluşturur. $\{0, 1, +, \cdot\}$ dilinde oluşturmaz, çünkü $1$ çift değildir.
3. @fig:fol-structure-tables içindeki resimde verilen $\mathfrak{A}$ yapısında bir alt yapı $c^{\mathfrak{A}} = 0$'ı içerir ve $f^{\mathfrak{A}}$ altında kapalıdır, bu yüzden $0$, $1$, $2$ ve $3$'ü içerir. $\mathfrak{A}$'nın tek alt yapısı $\mathfrak{A}$'nın kendisidir.
:::

::: proposition prop:fol-substructure-qf (Alt yapılar niceleyicisiz formülleri korur)
$\mathfrak{A} \subseteq \mathfrak{B}$ olsun, $\varphi$ niceleyicisiz bir formül, $s$ de $\mathfrak{A}$ için bir atama olsun. O zaman ancak ve ancak $\mathfrak{B} \models \varphi[s]$ ise $\mathfrak{A} \models \varphi[s]$.
:::

::: proof
$A \subseteq B$ olduğundan $\mathfrak{A}$ için bir atama $\mathfrak{B}$ için de bir atamadır. Terimler üzerinde tümevarımla her $t$ terimi için $t^{\mathfrak{A}}[s] = t^{\mathfrak{B}}[s]$ olur: bu, değişkenler ve sabit sembolleri için madde 1'den gelir, fonksiyon sembollerinden de madde 2 ile geçer. $R(t_1, \dots, t_n)$ atomik formülü için değerler demeti $A^n$ içindedir ve madde 3 gereğince bu demet ancak ve ancak $R^{\mathfrak{B}}$ içindeyse $R^{\mathfrak{A}}$ içindedir. Eşitlikler ve $\bot$ iki yapıda aynıdır. Bağlaçlar tümevarımla gelir.
:::

::: lean prop:fol-substructure-qf
:::

Niceleyiciler korunmaz. $(\mathbb{Q}, <)$ sıralaması
$$
\delta = \forall x \, \forall y \, (x < y \to \exists z \, (x < z \wedge z < y)) ,
$$
yoğunluk cümlesini sağlar, alt yapısı $(\mathbb{Z}, <)$ ise sağlamaz: $0$ ile $1$ arasında hiçbir tam sayı yoktur. $\mathbb{Q}$ içindeki $z = 1/2$ tanığı alt yapıda değildir. Ama $\theta$ niceleyicisiz olmak üzere $\forall x_1 \cdots \forall x_n \, \theta$ biçimindeki bir cümle $\mathfrak{B}$'den her alt yapıya geçer (@exr:fol-universal-substructure).

## İzomorfizmalar

::: definition def:fol-isomorphism (Yapıların izomorfizması)
$\mathfrak{A}$ ve $\mathfrak{B}$ birer $\mathcal{L}$-yapısı olsun. Aşağıdakileri sağlayan birebir örten bir $h \colon A \to B$ fonksiyonuna $\mathfrak{A}$'dan $\mathfrak{B}$'ye bir **izomorfizma** (isomorphism) denir:

1. her $c$ sabit sembolü için $h(c^{\mathfrak{A}}) = c^{\mathfrak{B}}$;
2. her $n$-li $f$ fonksiyon sembolü ve bütün $a_1, \dots, a_n \in A$ için $h(f^{\mathfrak{A}}(a_1, \dots, a_n)) = f^{\mathfrak{B}}(h(a_1), \dots, h(a_n))$;
3. her $n$-li $R$ bağıntı sembolü ve bütün $a_1, \dots, a_n \in A$ için ancak ve ancak $(h(a_1), \dots, h(a_n)) \in R^{\mathfrak{B}}$ ise $(a_1, \dots, a_n) \in R^{\mathfrak{A}}$.

$\mathfrak{A}$'dan $\mathfrak{B}$'ye bir izomorfizma varsa bu yapılara *izomorf* denir ve $\mathfrak{A} \cong \mathfrak{B}$ yazılır.
:::

::: lean def:fol-isomorphism
:::

Bir izomorfizma elemanları yeniden adlandırır ve dilin görebildiği her şeyi korur. Burada birebir örten, @def:bijective tanımındaki anlamdadır. Bir izomorfizmanın tersi bir izomorfizmadır, iki izomorfizmanın bileşkesi de bir izomorfizmadır; bu yüzden $\cong$, bir dilin yapıları üzerinde bir denklik bağıntısıdır. $n \mapsto 2n$ fonksiyonu $(\mathbb{Z}, 0, +)$'dan çift tam sayıların alt yapısına bir izomorfizmadır; yani bir yapı kendisinin bir öz alt yapısına izomorf olabilir. @fig:fol-isomorphism içindeki resim iki çizge arasında bir izomorfizma gösterir.

::: figure fig:fol-isomorphism {fig=f2-fol-isomorphism width=0.95}
$\{E\}$ dili için iki yapı ve aralarında bir $h$ izomorfizması. Soldaki, evreni $\{a, b, c, d\}$ olan $\mathfrak{G}$ çizgesidir; sağdakinin evreni $\{1, 2, 3, 4\}$'tür. $h$ fonksiyonu $a \mapsto 2$, $b \mapsto 3$, $c \mapsto 1$ ve $d \mapsto 4$ eşlemesini yapar; $\mathfrak{G}$'nin her ayrıtı sağda bir ayrıta gider ve sağdaki her ayrıt $\mathfrak{G}$'nin bir ayrıtından gelir.
:::

::: theorem thm:fol-isomorphism-invariance (İzomorfizmalar sağlamayı korur)
$h$, $\mathfrak{A}$'dan $\mathfrak{B}$'ye bir izomorfizma olsun. Her $\varphi$ formülü ve $\mathfrak{A}$ için her $s$ ataması için
$$
\mathfrak{A} \models \varphi[s] \quad \text{ancak ve ancak} \quad \mathfrak{B} \models \varphi[h \circ s] .
$$
Özel olarak, izomorf yapılar aynı cümleleri sağlar.
:::

::: proof
Önce, $t$ üzerinde tümevarımla, her $t$ terimi için $h(t^{\mathfrak{A}}[s]) = t^{\mathfrak{B}}[h \circ s]$ olur: bir değişken için iki taraf da $h(s(x))$'tir, bir sabit sembolü için madde 1'i, $f(t_1, \dots, t_n)$ için de madde 2'yi ve tümevarım hipotezini kullanın. Şimdi $\varphi$ üzerinde, bütün $s$ atamaları için aynı anda tümevarım kullanın.

$R(t_1, \dots, t_n)$ için madde 3 ve terimlerle ilgili olgu iddiayı verir. $t_1 = t_2$ için: $h$ birebir olduğundan $t_1^{\mathfrak{A}}[s] = t_2^{\mathfrak{A}}[s]$ ancak ve ancak $h(t_1^{\mathfrak{A}}[s]) = h(t_2^{\mathfrak{A}}[s])$ ise doğrudur, bu da $t_1^{\mathfrak{B}}[h \circ s] = t_2^{\mathfrak{B}}[h \circ s]$ demektir. Bağlaçlar tümevarım hipotezinden çıkar.

$\forall x \, \psi$ için: $h \circ (s(x \mid a)) = (h \circ s)(x \mid h(a))$ olduğuna dikkat edin. Böylece $\mathfrak{A} \models \forall x \, \psi[s]$, her $a \in A$ için $\mathfrak{A} \models \psi[s(x \mid a)]$ demektir; tümevarım hipotezi gereğince bu, her $a \in A$ için $\mathfrak{B} \models \psi[(h \circ s)(x \mid h(a))]$ demektir. $h$ örten olduğundan $a$ bütün $A$ üzerinde değişirken $h(a)$ bütün $B$ üzerinde değişir; bu yüzden bu, her $b \in B$ için $\mathfrak{B} \models \psi[(h \circ s)(x \mid b)]$ demektir, bu da $\mathfrak{B} \models \forall x \, \psi[h \circ s]$'dir. $\exists x \, \psi$ durumu aynıdır.
:::

::: lean thm:fol-isomorphism-invariance
:::

İspat, $h$'nin her özelliğini yalnız bir yerde kullanır. Bağıntı maddesi bağıntı sembollerini, birebirlik $=$'yi, örtenlik de niceleyicileri halleder. examples/F2/fol içindeki testler teoremi, $\{0, 1, 2, 3\}$'ün bir birebir örten fonksiyonuyla taşınmış $\mathfrak{A}$ yapısı üzerinde, bir formül listesi ve bütün atamalar için kontrol eder.

Teorem, iki yapının izomorf olmadığını göstermenin ana aracıdır: birinde doğru, ötekinde yanlış olan bir cümle bulun. @fig:fol-zq-orders içindeki resim sıralamalarla iki örnek gösterir.

::: figure fig:fol-zq-orders {fig=f2-fol-zq-orders width=0.95}
Cümlelerle birbirinden ayrılan üç sıralama. $(\mathbb{N}, <)$'nin en küçük elemanı vardır, $(\mathbb{Z}, <)$'nin yoktur, bu yüzden $\exists x \, \forall y \, \neg (y < x)$ cümlesi onları ayırır. $(\mathbb{Z}, <)$'de $0$ ile $1$ arasında bir boşluk vardır, $(\mathbb{Q}, <)$'da ise her aralıkta bir nokta vardır, bu yüzden $\delta$ yoğunluk cümlesi onları ayırır.
:::

Demek ki $(\mathbb{N}, <)$, $(\mathbb{Z}, <)$ ve $(\mathbb{Q}, <)$ izomorf değildir, oysa F1, Bölüm 10 gereğince üç kümenin büyüklüğü aynıdır. Teoremin karşıtı yanlıştır. $(\mathbb{Q}, <)$ ve $(\mathbb{R}, <)$ sıralamaları izomorf değildir, çünkü $\mathbb{Q}$ sayılabilir, $\mathbb{R}$ ise sayılabilir değildir, bu yüzden aralarında hiç birebir örten fonksiyon yoktur. Yine de, Bölüm 9'un ispatladığı gibi, aynı cümleleri sağlarlar. Birinci mertebeden cümleler izomorf olmayan bazı yapıları ayırt edebilir, ama hepsini değil.

$n$ eleman üzerinde $\{E\}$ için bir yapı, $2^{n^2}$ bağıntıdan biridir; elemanların bir permütasyonu iki bağıntıdan birini ötekine götürüyorsa bu iki bağıntı izomorf yapılar verir. Her permütasyonu deneyen bir program $n = 1, 2, 3$ için $2$, $10$ ve $104$ sınıf bulur; @exr:fol-relations-three alıştırmasında $104$ elle bulunur.

## Prenex biçim

Bir formülün niceleyicileri her zaman başa taşınabilir.

::: definition def:fol-prenex (Prenex biçim)
Her $Q_i$ $\forall$ ya da $\exists$, $x_1, \dots, x_n$ değişkenleri birbirinden farklı ve $\theta$ niceleyicisiz olmak üzere $Q_1 x_1 \, Q_2 x_2 \cdots Q_n x_n \, \theta$ biçimindeki bir formüle **prenex biçim**de (prenex form) denir. $Q_1 x_1 \cdots Q_n x_n$ dizgisine *önek*, $\theta$'ya *matris* denir.
:::

::: lean def:fol-prenex
:::

Örneğin $\delta$ yoğunluk cümlesi prenex biçimde değildir; $\forall x \, \forall y \, \exists z \, (x < y \to (x < z \wedge z < y))$ ise ona mantıksal olarak denk bir prenex formüldür. Bir formülü prenex biçime getiren hamleler şunlardır.

::: lemma lem:fol-prenex-rules (Niceleyicileri taşımak)
$x$, $x \notin \operatorname{FV}(\psi)$ olan bir değişken olsun. O zaman soldaki her formül sağdaki formüle mantıksal olarak denktir:

1. $\neg \forall x \, \varphi$ ve $\exists x \, \neg \varphi$; $\neg \exists x \, \varphi$ ve $\forall x \, \neg \varphi$;
2. $\forall x \, \varphi \wedge \psi$ ve $\forall x \, (\varphi \wedge \psi)$; $\exists x \, \varphi \wedge \psi$ ve $\exists x \, (\varphi \wedge \psi)$; $\wedge$ yerine $\vee$ ile de, $\psi$ $\wedge$'nin ya da $\vee$'nin solundayken de aynısı;
3. $\forall x \, \varphi \to \psi$ ve $\exists x \, (\varphi \to \psi)$; $\exists x \, \varphi \to \psi$ ve $\forall x \, (\varphi \to \psi)$;
4. $\psi \to \forall x \, \varphi$ ve $\forall x \, (\psi \to \varphi)$; $\psi \to \exists x \, \varphi$ ve $\exists x \, (\psi \to \varphi)$.
:::

::: proof
Madde 1, @prop:fol-valid-examples önermesinin 3. maddesidir. Öbürleri için $\mathfrak{A}$'yı ve $s$'yi sabitleyin ve şuna dikkat edin: $x \notin \operatorname{FV}(\psi)$ olduğundan @thm:fol-coincidence gereğince $\psi$, ancak ve ancak $s$ altında doğruysa $s(x \mid a)$ altında doğrudur. Madde 3'ün ilk denkliğini ispatlıyoruz; gerisi benzerdir.

$\mathfrak{A} \models (\forall x \, \varphi \to \psi)[s]$ olsun. Bir $a$ için $\varphi$, $s(x \mid a)$ altında yanlışsa $\varphi \to \psi$, $s(x \mid a)$ altında doğrudur ve $\exists x \, (\varphi \to \psi)$ doğrudur. Değilse $\forall x \, \varphi$ doğrudur, dolayısıyla $\psi$ $s$ altında, bu yüzden her $a$ için $s(x \mid a)$ altında doğrudur; herhangi bir $a \in A$ seçin, $A$ boş olmadığından böyle bir $a$ vardır. Tersine, bir $a$ için $\varphi \to \psi$, $s(x \mid a)$ altında doğru olsun. $\forall x \, \varphi$ $s$ altında doğruysa $\varphi$ $s(x \mid a)$ altında doğrudur, dolayısıyla $\psi$ $s(x \mid a)$ altında, bu yüzden $s$ altında doğrudur.
:::

$\forall x \, \varphi \to \psi$ kuralı $\forall$'ı $\exists$'e çevirir, çünkü niceleyici, $\neg \forall x \, \varphi \vee \psi$ formülündeki gibi, koşullu önermenin hipotezinde durur. Bazı kurallar evrenin boş olmadığı olgusunu kullanır. Boş bir evrende $\psi$ yanlışken $\forall x \, (\varphi \wedge \psi)$ doğru, $\forall x \, \varphi \wedge \psi$ ise yanlış olurdu. @def:fol-structure tanımının boş olmayan bir evren istemesinin bir nedeni budur.

::: theorem thm:fol-prenex (Prenex biçim)
Her $\varphi$ formülü, aynı serbest değişkenleri olan, prenex biçimde bir formüle mantıksal olarak denktir.
:::

::: proof
Önce her $\psi \leftrightarrow \chi$ parçasını, @prop:fol-valid-examples önermesinin 1. maddesi gereğince ona mantıksal olarak denk olan $(\psi \to \chi) \wedge (\chi \to \psi)$ ile değiştirin ve @lem:fol-replacement lemmasını kullanın. Şimdi $\leftrightarrow$ içermeyen formüller üzerinde tümevarım kullanın. Her adımda yeni formülün serbest değişkenleri eskisininkilerle aynıdır.

Atomik bir formül, boş önekle, prenex biçimdedir. $\varphi = Q x \, \psi$ ise ve $\psi$, $\psi^*$ prenex formülüne denkse, @lem:fol-replacement gereğince $\varphi$, $Q x \, \psi^*$'a denktir. $x$ değişkeni $\psi^*$'ın önekinde geçiyorsa önce o içteki bağlı değişkeni @prop:fol-renaming ile yeniden adlandırın; o zaman $Q x \, \psi^*$ prenex biçimdedir. $\varphi = \neg \psi$ ise ve $\psi$, $Q_1 x_1 \cdots Q_n x_n \, \theta$'ya denkse, @lem:fol-prenex-rules lemmasının 1. maddesi $n$ kez uygulanınca $\neg$'yi her niceleyiciyi aşarak içeri taşır ve her $Q_i$'yi öbür niceleyiciye çevirir.

$\circ$, $\wedge$, $\vee$ ve $\to$'dan biri olmak üzere $\varphi = \psi \circ \chi$ olsun; $\psi^*$ ve $\chi^*$ da $\psi$'nin ve $\chi$'nin prenex biçimleri olsun. @prop:fol-renaming ile $\psi^*$'ın ve $\chi^*$'ın bağlı değişkenlerini yeni değişkenlere yeniden adlandırın; böylece bir formülün hiçbir bağlı değişkeni öbür formülde geçmez ve bütün bağlı değişkenler birbirinden farklı olur. Şimdi $\psi^* = Q x \, \psi'$ olsun. O zaman $x \notin \operatorname{FV}(\chi^*)$ olur, bu yüzden @lem:fol-prenex-rules lemmasının 2. ve 3. maddeleri $Q x$'i $\psi^* \circ \chi^*$'ın başına taşır; $\circ$, $\to$ ise niceleyici öbürüne dönüşür. Bunu $\psi^*$'ın her niceleyicisi için, sonra madde 2 ve madde 4 ile $\chi^*$'ın her niceleyicisi için tekrarlayın. Sonuç prenex biçimdedir.
:::

::: lean thm:fol-prenex
:::

İspat bir algoritmadır. @fig:fol-prenex-steps içindeki resim onu bir formül üzerinde çalıştırır.

::: figure fig:fol-prenex-steps {fig=f2-fol-prenex-steps width=0.95}
$\forall x \, R(x, y) \to \neg \exists x \, R(y, x)$ formülünün prenex biçimi, adım adım. Her satır üstündeki satıra mantıksal olarak denktir. Adları sağda yazılan kurallar önce $\neg$'yi içeri iter (madde 1) ve $\forall x$'i hipotezden $\exists x$ olarak dışarı çeker (madde 3). Sonra ikinci bağlı $x$'i $z$ diye yeniden adlandırır ve $\forall z$'yi sonuçtan dışarı çeker (madde 4).
:::

Bir formülün birçok prenex biçimi vardır. @fig:fol-prenex-steps içindeki resimde önce $\forall z$'yi dışarı çekip $\forall z \, \exists x \, (R(x, y) \to \neg R(y, z))$'yi elde edebilirdik. Önek, bir formülün karmaşıklığının ilk ölçüsünü verir. Öneğinde yalnızca $\forall$ olan bir prenex formüle *evrensel*, yalnızca $\exists$ olana *varlıksal* denir. @exr:fol-universal-substructure alıştırması gereğince, bir yapıda doğru olan evrensel bir cümle her alt yapıda doğrudur.

::: check chk:fol-isomorphism
1. $(\{0, 1, 2\}, <)$'dan kendisine bütün izomorfizmaları bulun.
2. $(\mathbb{N}, <)$'da doğru, $(\{0, 1, 2, 3\}, <)$'te yanlış olan bir cümle ve $(\{0, 1, 2, 3\}, <)$'te doğru, $(\mathbb{N}, <)$'da yanlış olan bir cümle verin.
3. $\exists x \, R(x) \to \exists x \, S(x)$ formülünü iki farklı yoldan prenex biçime getirin.
:::
