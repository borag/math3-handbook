---
title: Alıştırmalar
source: content/F2-logic/05-first-order-languages/exercises.md
source_hash: "1481052e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:fol-terms-formulas {level=1}
$\mathcal{L}_{\mathrm{ar}}$ dilinde, her dizgi için terim mi, formül mü, yoksa hiçbiri mi olduğuna karar verin. Her terimi ve her formülü alışılmış gösterimle yazın.

1. $+ S x \cdot y 0$
2. $S + x$
3. ${<} S 0 + x y$
4. $\forall x = x$
5. $\exists x \, ({<} x y \to \forall y = x y)$
6. $\forall 0 \, {<} 0 0$
7. $\neg = \cdot x x S 0$
:::

::: exercise exr:fol-free-variables {level=1}
$\{c, f, R\}$ dilinde her formül için $\operatorname{FV}(\varphi)$ kümesini bulun ve hangi formüllerin cümle olduğunu söyleyin.

1. $\forall x \, (R(x, y) \to \exists y \, R(y, x))$
2. $\exists x \, R(x, x) \wedge R(x, c)$
3. $\forall x \, \forall y \, (R(x, y) \to R(f(y), f(x)))$
4. $\exists z \, (f(z) = x) \to \forall x \, (f(z) = x)$

Sonra $\operatorname{FV}(\varphi) = \{x\}$ olan ve $x$'in bağlı bir bulunuşu da olan bir $\varphi$ formülü verin.
:::

::: exercise exr:fol-evaluate-four {level=1}
@fig:fol-structure-tables içindeki resimde verilen $\mathfrak{A}$ yapısında her cümleye karar verin ve bir tanık ya da bir karşı örnek verin.

1. $f(c) = f(f(f(f(c))))$
2. $\forall x \, \exists y \, (R(x, y) \wedge \neg (y = x))$
3. $\forall x \, \forall y \, \forall z \, ((R(x, y) \wedge R(y, z)) \to R(x, z))$
4. $\exists x \, R(x, c)$

@fig:fol-digraph-structure içindeki resimde verilen $\mathfrak{G}$ çizgesinde her cümleye karar verin.

5. $\forall x \, \forall y \, \forall z \, ((E(x, y) \wedge E(y, z)) \to E(z, x))$
6. $\exists x \, \exists y \, (E(x, y) \wedge E(y, x))$
7. $\forall x \, (\exists y \, E(y, x) \to \exists y \, E(x, y))$
:::

::: exercise exr:fol-evaluate-z5 {level=1}
$\{0, 1, +, \cdot\}$ dilindeki her cümleye $\mathbb{Z}_5$ içinde ve $\mathbb{Z}_6$ içinde karar verin.

1. $\forall x \, \exists y \, (x + y = 0)$
2. $\forall x \, (\neg (x = 0) \to \exists y \, (x \cdot y = 1))$
3. $\forall x \, \forall y \, (x \cdot y = 0 \to (x = 0 \vee y = 0))$
4. $\exists x \, (x \cdot x = 1 + 1 + 1 + 1)$
5. $\forall x \, (x + x + x + x + x = 0)$
6. $\forall x \, \exists y \, (y \cdot y = x)$
:::

::: exercise exr:fol-count-structures {level=1}
1. $\{c, f, R\}$ dili için kaç yapının evreni $\{0, 1\}$'dir?
2. Bir sabit sembolü ve bir ikili fonksiyon sembolü olan bir dil için, önceden belirlenmiş $n$ elemanlı bir evreni olan kaç yapı vardır? $n = 2$ için sayıyı hesaplayın.
3. Evreni $\{0, 1, 2\}$ olan ve $\{E\}$ dili için kaç yapı $\forall x \, \forall y \, (E(x, y) \to E(y, x))$ cümlesinin modelidir?
:::

::: exercise exr:fol-write-sentences {level=2}
Her özellik için bir cümle yazın.

1. Boş dilde: evrenin tam üç elemanı vardır.
2. $\{<\}$ dilinde: $<$, en küçük elemanı olan ve en büyük elemanı olmayan bir katı tam sıralamadır.
3. $\{0, 1, +, \cdot\}$ dilinde: her elemanın bir karekökü vardır; ve $0$ dışındaki her elemanın tam iki karekökü vardır.
4. $\{E\}$ dilinde: tek bir çıkan ayrıtı olan bir köşe vardır.
5. $\{c, f, R\}$ dilinde: $f$ bire bir örtendir.

Madde 3'teki cümlelerden hangileri $\mathbb{Z}_5$ içinde doğrudur?
:::

::: exercise exr:fol-coincidence-terms {level=2}
1. $s_1$ ve $s_2$, $\operatorname{var}(t)$ üzerinde aynı değeri alsın. $t$ üzerinde tümevarımla $t^{\mathfrak{A}}[s_1] = t^{\mathfrak{A}}[s_2]$ olduğunu ispatlayın.
2. Bir yapı, bir $\varphi$ formülü ve $\operatorname{FV}(\varphi)$ içindeki tek bir değişken dışında her değişkende aynı değeri alan iki atama verin; öyle ki atamalardan biri $\varphi$'yi sağlasın, öbürü sağlamasın.
3. Cümleler için $\mathfrak{A} \models \sigma$ tanımının @thm:fol-coincidence teoremini nerede kullandığını açıklayın.
:::

::: exercise exr:fol-countermodel {level=2}
Her formül için bir karşı model verin.

1. $\forall x \, (R(x) \vee S(x)) \to (\forall x \, R(x) \vee \forall x \, S(x))$
2. $(\exists x \, R(x) \wedge \exists x \, S(x)) \to \exists x \, (R(x) \wedge S(x))$
3. $\forall x \, \exists y \, R(x, y) \to \exists x \, R(x, x)$
4. $(\forall x \, \exists y \, R(x, y) \wedge \forall x \, \forall y \, \forall z \, ((R(x, y) \wedge R(y, z)) \to R(x, z))) \to \exists x \, R(x, x)$

Sonra madde 4'teki formülün her sonlu yapıda doğru olduğunu gösterin.
:::

::: exercise exr:fol-z-q-addition {level=2}
1. $\{0, +\}$ dilinde $(\mathbb{Q}, 0, +)$ içinde doğru, $(\mathbb{Z}, 0, +)$ içinde yanlış olan bir cümle verin. İki yapının izomorf olmadığı sonucunu çıkarın.
2. $\{0, +\}$ dilinde $(\mathbb{Z}_5, 0, +)$ içinde doğru, $(\mathbb{Z}, 0, +)$ içinde yanlış olan bir cümle verin.
3. $2\mathbb{Z}$, çift tam sayılar kümesi olsun. $(\mathbb{Z}, 0, +)$ ve $(2\mathbb{Z}, 0, +)$ yapılarının aynı cümleleri sağladığını gösterin.
:::

::: exercise exr:fol-valid-or-not {level=2}
Her formülün geçerli olup olmadığına karar verin. Bir ispat ya da bir karşı model verin.

1. $\exists x \, (R(x) \wedge S(x)) \to (\exists x \, R(x) \wedge \exists x \, S(x))$
2. $\forall x \, (R(x) \to S(x)) \to (\exists x \, R(x) \to \exists x \, S(x))$
3. $(\forall x \, R(x) \to \forall x \, S(x)) \to \forall x \, (R(x) \to S(x))$
4. $\neg \exists y \, \forall x \, (R(x, y) \leftrightarrow \neg R(x, x))$
5. $\forall x \, (x = c) \to \forall x \, \forall y \, (x = y)$
6. $\exists x \, \exists y \, \neg (x = y)$
:::

::: exercise exr:fol-count-models {level=2 compute=true}
examples/F2/fol içindeki `CountModels` fonksiyonunu ya da kendi programınızı kullanarak, evreni $\{0, 1, \dots, n - 1\}$ olan modelleri $n = 1, 2, 3, 4$ için sayın:

1. $\{<\}$ dilinde, $<$ sembolü $\leq$ olarak okunmak üzere kısmi sıralama aksiyomlarının: yansıyanlık, ters simetriklik ve geçişkenlik;
2. bir denklik bağıntısının aksiyomlarının.

Denklik bağıntıları için bulunan sayıları F1, Bölüm 6 ile açıklayın. Programınız $n = 4$ için ne kadar sürüyor ve $n = 5$ neden çok daha uzun sürüyor?
:::

::: exercise exr:fol-simultaneous-substitution {level=3}
Birbirinden farklı $x_1, \dots, x_n$ değişkenleri için *eşzamanlı yerine koyma* $\varphi[t_1/x_1, \dots, t_n/x_n]$, her $x_i$'nin her serbest bulunuşunu tek adımda $t_i$ ile değiştirir.

1. Onu, @def:fol-term-substitution tanımındaki gibi, terimler ve formüller üzerinde özyinelemeyle tanımlayın.
2. $R(x, y)[y/x, x/y] = R(y, x)$ olduğunu, buna karşılık $(R(x, y)[y/x])[x/y] = R(x, x)$ olduğunu gösterin. Demek ki eşzamanlı yerine koyma, değişkenlerin teker teker yerine konmasıyla aynı şey değildir.
3. Eşzamanlı yerine koyma için “yerine konabilir” kavramını tanımlayın ve şunu ispatlayın: her $t_i$, $\varphi$ içinde $x_i$ için yerine konabilirse, ancak ve ancak $\mathfrak{A} \models \varphi[s']$ ise $\mathfrak{A} \models \varphi[t_1/x_1, \dots, t_n/x_n][s]$; burada her $i$ için $s'(x_i) = t_i^{\mathfrak{A}}[s]$ ve diğer $y$ değişkenleri için $s'(y) = s(y)$'dir.
:::

::: exercise exr:fol-homomorphism-positive {level=3}
$h \colon A \to B$, @def:fol-isomorphism tanımının 1. ve 2. maddelerini, 3. maddesinin ise yalnızca bir yönünü sağlayan bire bir örten bir fonksiyon olsun: $(a_1, \dots, a_n) \in R^{\mathfrak{A}}$ ise $(h(a_1), \dots, h(a_n)) \in R^{\mathfrak{B}}$.

1. $\varphi$, $\bot$ dışındaki atomik formüllerden yalnızca $\wedge$, $\vee$, $\forall$ ve $\exists$ ile kurulmuş olsun. $\mathfrak{A} \models \varphi[s]$ ise $\mathfrak{B} \models \varphi[h \circ s]$ olduğunu ispatlayın.
2. Böyle bir $h$ ve $\neg$ içeren, $\mathfrak{A}$ içinde doğru, $\mathfrak{B}$ içinde yanlış olan bir formül örneği verin.
3. Madde 1'in ispatı $h$'nin örten olduğunu nerede kullanıyor? $h$'nin bire bir olduğunu kullanıyor mu?
:::

::: exercise exr:fol-prenex-forms {level=3}
1. $(\forall x \, R(x) \wedge \exists x \, S(x)) \to \exists x \, (R(x) \wedge S(x))$ formülünün bir prenex biçimini bulun.
2. $\neg \forall x \, (R(x) \to \exists y \, S(x, y))$ formülünün bir prenex biçimini bulun.
3. $\exists x \, R(x) \leftrightarrow \exists y \, S(y)$ formülünün bir prenex biçimini bulun ve içindeki niceleyicileri sayın.
4. $\forall x \, R(x) \vee \forall x \, S(x)$ formülünün $\forall x \, (R(x) \vee S(x))$ formülüne mantıksal olarak denk olmadığını bir karşı modelle gösterin. @thm:fol-prenex ispatının hangi adımı bu hatayı önler?
:::

::: exercise exr:fol-relations-three {level=3}
$\{0, 1, 2\}$ kümesinin bir $\pi$ permütasyonu, bu küme üzerindeki bir $E$ bağıntısını $\pi(E) = \{(\pi(a), \pi(b)) : (a, b) \in E\}$ bağıntısına götürür. Bir $\pi$ permütasyonu bir bağıntıyı ötekine götürüyorsa, bu iki bağıntı $\{E\}$ dili için izomorf yapılar verir.

1. $\pi(E) = E$ olan bir $E$ bağıntısının, ikililer kümesi üzerinde $\pi$'nin yörüngelerinin birleşimi olduğunu gösterin ve altı permütasyonun her biri için $\pi(E) = E$ olan bağıntıları sayın.
2. Sınıf sayısının bu altı sayının ortalaması olduğunu söyleyen Burnside sayma lemmasını kullanarak $104$ izomorfizma sınıfı olduğunu gösterin.
3. Aynısını $\{0, 1\}$ için yapın ve $10$ cevabını sınıfların bir listesiyle kontrol edin.
:::

::: exercise exr:fol-universal-substructure {level=3}
$\theta$ niceleyicisiz olmak üzere $\forall x_1 \cdots \forall x_n \, \theta$ biçimindeki bir cümleye *evrensel* cümle, $\exists x_1 \cdots \exists x_n \, \theta$ biçimindeki bir cümleye *varlıksal* cümle denir.

1. $\mathfrak{A} \subseteq \mathfrak{B}$ ise ve bir evrensel cümle $\mathfrak{B}$ içinde doğruysa, onun $\mathfrak{A}$ içinde de doğru olduğunu ispatlayın.
2. $\mathfrak{A} \subseteq \mathfrak{B}$ ise ve bir varlıksal cümle $\mathfrak{A}$ içinde doğruysa, onun $\mathfrak{B}$ içinde de doğru olduğunu ispatlayın.
3. Bir katı tam sıralamanın, sıralama ona kısıtlanarak, her boş olmayan alt kümesinin de bir katı tam sıralama olduğu sonucunu çıkarın.
4. $\delta$ yoğunluk cümlesinin hiçbir evrensel cümleye mantıksal olarak denk olmadığını gösterin.
:::

::: exercise exr:fol-tarski-sequences {level=4 source=tarski1971}
Bu alıştırma sağlama tanımını atamalar yerine dizilerle yazar. Kaynaktaki makalede sağlama tanımını okuyun ve onu @def:fol-satisfaction ile karşılaştırın. $\mathfrak{A}$ bir yapı olsun ve bir $\mathbb{N} \to A$ fonksiyonuna *dizi* diyelim; böylece $(a_0, a_1, a_2, \dots)$ dizisi $v_i$ değişkenine $a_i$ değerini atar.

1. $s \mapsto (s(v_0), s(v_1), \dots)$ eşlemesinin atamalardan dizilere bire bir örten bir fonksiyon olduğunu gösterin.
2. @def:fol-satisfaction tanımının 6. ve 7. maddelerini diziler için yazın: kendisinden yalnızca $i$. yerde farklı olabilen her dizi $\varphi$'yi sağlıyorsa, bir dizi $\forall v_i \, \varphi$'yi sağlar.
3. Bir cümlenin ya bütün diziler tarafından ya da hiçbir dizi tarafından sağlandığını gösterin.
4. Doğruluğun neden yalnızca cümleler üzerinde bir özyinelemeyle tanımlanamayacağını açıklayın: hangi madde, cümle olmayan bir formülün doğruluğunu gerektirir?
:::

::: exercise exr:fol-many-sorted {level=4 source=enderton2001}
*Çok türlü* bir dilin bir türler kümesi, her türden değişkenleri ve argümanları ile değerleri belirli türlerde olan sembolleri vardır. Bir yapının her $i$ türü için boş olmayan bir $A_i$ evreni vardır ve $i$ türünden bir değişkeni niceleyen bir niceleyici $A_i$ üzerinde değişir. Örneğin bir cisim üzerindeki bir vektör uzayı, skalerler ve vektörler olmak üzere iki türlü bir yapıdır.

1. Her $i$ türü için yeni bir tekli $S_i$ bağıntı sembolü kullanarak çok türlü bir $\mathcal{L}$ dilini tek türlü bir $\mathcal{L}^*$ diline çevirin. $\mathcal{L}$ dilindeki her $\varphi$ formülünü, $i$ türünden $x$ için $\forall x \, \psi$ yerine $\forall x \, (S_i(x) \to \psi^*)$, $\exists x \, \psi$ yerine $\exists x \, (S_i(x) \wedge \psi^*)$ yazarak $\mathcal{L}^*$ dilindeki bir $\varphi^*$ formülüne çevirin.
2. $A_i$ kümelerinin ayrık olduğunu varsayarak, çok türlü bir $\mathfrak{A}$ yapısını, evreni $A_i$ kümelerinin birleşimi olan bir $\mathfrak{A}^*$ $\mathcal{L}^*$-yapısına çevirin. Bir fonksiyon sembolünün kendi türleri dışında nasıl yorumlanacağını söyleyin.
3. $\mathcal{L}$ dilindeki her $\sigma$ cümlesi için ancak ve ancak $\mathfrak{A}^* \models \sigma^*$ ise $\mathfrak{A} \models \sigma$ olduğunu ispatlayın.
4. Modelleri, madde 2'deki seçim farkıyla, tam olarak $\mathfrak{A}^*$ yapıları olan bir $\mathcal{L}^*$ cümle kümesi yazın.
:::
