---
title: Çözümler
source: content/F2-logic/05-first-order-languages/solutions.md
source_hash: "73cf35da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fol-terms
1. Polonya biçimi $\cdot S + x S S 0 + y 0$'dır. Ağırlığı $-1 + 0 - 1 + 1 + 0 + 0 + 1 - 1 + 1 + 1 = 1$'dir, her terimde olduğu gibi.
2. $+ + x y z$, $(x + y) + z$ terimidir. $+ x + y$ dizgisinin ağırlığı $0$'dır ve terim değildir: içteki $+$ işaretinin ikinci argümanı yoktur. $S S S 0$, $S(S(S(0)))$ terimidir. $\cdot 0$ dizgisinin ağırlığı $0$'dır ve terim değildir.
3. Ağırlık $k \cdot (1 - 2) + V = 1$'dir. Burada $V$, değişkenlerin bulunuş sayısıdır. Demek ki $V = k + 1$.
:::

::: answer chk:fol-formulas
1. Resmî biçim $\forall x \, (R x c \to \exists y \, \neg R f y x)$'tir. Alt formülleri formülün kendisi, $(R x c \to \exists y \, \neg R f y x)$, $R x c$, $\exists y \, \neg R f y x$, $\neg R f y x$ ve $R f y x$'tir.
2. $\exists x \, (x < y)$ içinde $x$'in iki bulunuşu da bağlıdır ve $y$ serbesttir. $\forall y \, (y < x)$ içinde $y$'nin iki bulunuşu da bağlıdır ve $x$ serbesttir. Dolayısıyla $\operatorname{FV} = \{x, y\}$.
3. $\forall x \, (x = x)$, $\exists y \, \forall x \, (x = y)$ ve $0 < S(0)$ cümledir. $\forall x \, (x = y)$ formülünün serbest değişkeni $y$'dir.
:::

::: answer chk:fol-structures
1. $f^{\mathfrak{A}}(f^{\mathfrak{A}}(0)) = f^{\mathfrak{A}}(1) = 2$. $(1, 2)$ ve $(2, 2)$ ikilileri $R^{\mathfrak{A}}$ içindedir, bu yüzden $b = 1$ ve $b = 2$.
2. Bir yapı, $\{0, 1, 2\}$ üzerinde bir bağıntıdır, dolayısıyla $2^9 = 512$ yapı vardır. Katı tam sıralamalar bunların $3! = 6$ tanesidir, üç elemanın her sıralanışı için bir tane.
3. Hayır: bir yapının evreni boş değildir ve $c$ için bir eleman gerekir. Tek elemanı $0$ olan evrende seçenekler $c = 0$, $f(0) = 0$ ve $R = \varnothing$ ya da $R = \{(0, 0)\}$'dır: iki yapı.
:::

::: answer chk:fol-satisfaction
1. $\exists x \, R(x, x)$ doğrudur, $x = 2$ ile. İkinci cümle doğrudur: $1$'e $0$'dan, $2$'ye $1$'den, $3$'e $0$'dan ok gelir.
2. İkisi de doğrudur. Hiçbir iki köşe arasında iki yönde de ayrıt yoktur ve $d$'ye gelen ayrıt yoktur.
3. $\exists y \, (x < y)[s]$ doğrudur, $y = 2$ ile; madde 7 $s(y)$ değerini değiştirir, bu yüzden $0$ değeri hiç kullanılmaz. $(x < y)[s]$ ifadesi $1 < 0$ der ve bu yanlıştır. Burada $s(y)$ kullanılır.
:::

::: answer chk:fol-models
1. $\{0, 1\}$ evrenini alın ve $R$ olarak eşitlik bağıntısı $\{(0, 0), (1, 1)\}$'i seçin. Her $x$ için $y = x$ vardır, ama hiçbir $y$ için hem $R(0, y)$ hem $R(1, y)$ doğru değildir.
2. Geçerlidir. Bir $a$ elemanı $R$'yi sağlamıyorsa $x = a$ alın: o zaman $R(x)$ yanlıştır ve koşullu önerme doğrudur. $R$'yi sağlamayan eleman yoksa $\forall y \, R(y)$ doğrudur ve her $x$ işe yarar. Evren boş olmadığı için böyle bir $x$ vardır.
3. $\forall x \, \forall y \, \forall z \, ((x = y \vee x = z) \vee y = z)$. Bu cümle $\neg \lambda_3$ ile mantıksal olarak denktir.
:::

::: answer chk:fol-substitution
1. Serbest $y$, $R(x, y)$ içindeki $y$'dir. Sonuç $\forall x \, R(x, f(x)) \wedge \exists y \, R(y, x)$ olur. $f(x)$ terimi yerine konabilir değildir: serbest $y$, $\forall x$ kapsamındadır ve $x$, $f(x)$ teriminin bir değişkenidir. Sonuç, amaçlanandan başka bir şey söyler.
2. Hayır. $R(z, x)$ içindeki serbest $x$, $\exists z$ kapsamındadır ve $z$, $f(z)$ teriminin bir değişkenidir.
3. $\varphi = R(x)$ ve $t = c$ alın. $\exists x \, R(x) \to R(c)$ formülü, $R = \{1\}$ ve $c = 0$ olan $\{0, 1\}$ yapısında yanlıştır.
:::

::: answer chk:fol-isomorphism
1. Yalnızca birim fonksiyon. Bir izomorfizma “$x$ en küçük elemandır” formülünü ve her elemandaki değerini korur, bu yüzden $0$'ı $0$'a götürür. Sonra $\{1, 2\}$ kümesini kendisine götürür ve sıralamayı korur, bu yüzden $1$ ve $2$'yi sabit bırakır.
2. $\forall x \, \exists y \, (x < y)$ cümlesi $(\mathbb{N}, <)$ içinde doğru, dört elemanlı sıralamada yanlıştır. “En büyük eleman vardır” diyen $\exists x \, \forall y \, \neg (x < y)$ cümlesinde durum tersinedir.
3. İkinci $x$'i $y$ olarak yeniden adlandırın: $\exists x \, R(x) \to \exists y \, S(y)$. Önce $\exists x$'i çıkarırsanız $\forall x \, \exists y \, (R(x) \to S(y))$ elde edersiniz. Önce $\exists y$'yi çıkarırsanız $\exists y \, \forall x \, (R(x) \to S(y))$ elde edersiniz.
:::

## Alıştırmalar

::: solution exr:fol-terms-formulas
1. Terim: $S(x) + y \cdot 0$.
2. İkisi de değil. Ağırlığı $0 - 1 + 1 = 0$'dır, bu yüzden terim değildir ve bağıntı sembolü de yoktur.
3. Formül: $S(0) < x + y$.
4. İkisi de değil: $=$ iki terim ister ve ondan sonra yalnızca $x$ gelir.
5. Formül: $\exists x \, (x < y \to \forall y \, (x = y))$.
6. İkisi de değil: $0$ bir sabit sembolüdür ve bir niceleyici değişken ister.
7. Formül: $\neg (x \cdot x = S(0))$.
:::

::: solution exr:fol-free-variables
1. $\{y\}$: $R(x, y)$ içindeki $y$ serbesttir, öbür $y$ ise $\exists y$ ile bağlanmıştır.
2. $\{x\}$: $R(x, c)$ içindeki $x$, $\exists x$ kapsamının dışındadır.
3. $\varnothing$, yani bu bir cümledir.
4. $\{x, z\}$: $x$ ilk parçada serbesttir, $z$ ikinci parçada serbesttir.

Madde 2'deki formül bir örnektir: $x$, $R(x, c)$ içinde serbest, $\exists x \, R(x, x)$ içinde bağlıdır.
:::

::: solution exr:fol-evaluate-four
1. Doğru: $f(c) = 1$ ve $f(f(f(f(0)))) = f(f(f(1))) = f(f(2)) = f(3) = 1$.
2. Doğru, $y = f(x)$ ile: $(0, 1)$, $(1, 2)$, $(2, 3)$ ve $(3, 1)$ ikilileri $R^{\mathfrak{A}}$ içindedir.
3. Yanlış: $(0, 1)$ ve $(1, 2)$ ikilileri $R^{\mathfrak{A}}$ içindedir, $(0, 2)$ değildir.
4. Yanlış: hiçbir $(b, 0)$ ikilisi $R^{\mathfrak{A}}$ içinde değildir.
5. $x = d$, $y = a$, $z = b$ için yanlış: $(d, a)$ ve $(a, b)$ ayrıtları vardır, $(b, d)$ yoktur.
6. Yanlış: ayrıtlar $(a, b)$, $(b, c)$, $(c, a)$ ve $(d, a)$'dır ve hiçbirinin tersi yoktur.
7. Doğru: her köşeden çıkan bir ayrıt vardır.
:::

::: solution exr:fol-evaluate-z5
1. İkisinde de doğru, $y = -x$ ile.
2. $\mathbb{Z}_5$ içinde doğru: $1 \cdot 1 = 2 \cdot 3 = 4 \cdot 4 = 1$. $\mathbb{Z}_6$ içinde $x = 2$ için yanlış, çünkü $2y$, $6$ modülünde çifttir.
3. $5$ asal olduğu için $\mathbb{Z}_5$ içinde doğru (F1, Bölüm 9). $\mathbb{Z}_6$ içinde yanlış: $2 \cdot 3 = 0$.
4. İkisinde de doğru, $x = 2$ ile: $2 \cdot 2 = 4$.
5. $\mathbb{Z}_5$ içinde doğru. $\mathbb{Z}_6$ içinde $x = 1$ için yanlış.
6. İkisinde de yanlış. Kareler $5$ modülünde $0, 1, 4$, $6$ modülünde $0, 1, 3, 4$'tür, bu yüzden $x = 2$'nin karekökü yoktur.
:::

::: solution exr:fol-count-structures
1. $2 \cdot 2^2 \cdot 2^4 = 128$: $c$ için iki seçenek, $f$ için dört fonksiyon, $R$ için on altı bağıntı.
2. Sabit için $n$ seçenek ve $A^2 \to A$ biçiminde $n^{n^2}$ fonksiyon vardır, dolayısıyla $n \cdot n^{n^2}$ yapı vardır. $n = 2$ için bu $2 \cdot 2^4 = 32$'dir.
3. Modeller simetrik bağıntılardır. Simetrik bir bağıntı, üç $(a, a)$ ikilisi ve $a \neq b$ olan üç $\{a, b\}$ kümesiyle belirlenir, dolayısıyla $2^6 = 64$ tane vardır.
:::

::: solution exr:fol-write-sentences
1. $\exists x \, \exists y \, \exists z \, (((\neg (x = y) \wedge \neg (x = z)) \wedge \neg (y = z)) \wedge \forall w \, ((w = x \vee w = y) \vee w = z))$.
2. $\forall x \, \neg (x < x)$, $\forall x \, \forall y \, \forall z \, ((x < y \wedge y < z) \to x < z)$, $\forall x \, \forall y \, ((x < y \vee x = y) \vee y < x)$, $\exists x \, \forall y \, (x = y \vee x < y)$ ve $\forall x \, \exists y \, (x < y)$ cümlelerinin tümel evetlemesi.
3. $\forall x \, \exists y \, (y \cdot y = x)$; ve $\forall x \, (\neg (x = 0) \to \exists y \, \exists z \, (((\neg (y = z) \wedge y \cdot y = x) \wedge z \cdot z = x) \wedge \forall w \, (w \cdot w = x \to (w = y \vee w = z))))$. İkisi de $\mathbb{Z}_5$ içinde yanlıştır, çünkü orada $2$'nin karekökü yoktur.
4. $\exists x \, \exists y \, (E(x, y) \wedge \forall z \, (E(x, z) \to z = y))$.
5. $\forall x \, \exists y \, (f(y) = x) \wedge \forall x \, \forall y \, (f(x) = f(y) \to x = y)$.
:::

::: solution exr:fol-coincidence-terms
1. $t$ bir $x$ değişkeniyse $x \in \operatorname{var}(t)$ olur, bu yüzden $s_1(x) = s_2(x)$. $t$ bir sabit sembolüyse iki değer de $c^{\mathfrak{A}}$'dır. $t = f(t_1, \dots, t_n)$ ise $s_1$ ve $s_2$ her $\operatorname{var}(t_i) \subseteq \operatorname{var}(t)$ üzerinde uyuşur. Bu yüzden $t_i$ terimlerinin değerleri tümevarım hipotezine göre uyuşur ve @prop:fol-term-value önermesinin 3. maddesine göre $t$ teriminin iki değeri de uyuşur.
2. $(\mathbb{N}, <)$ içinde $\varphi = x < y$ alın. $s_1(y) = s_2(y) = 3$, $s_1(x) = 0$ ve $s_2(x) = 5$ olsun, iki atama başka yerlerde eşit olsun.
3. Tanım, her atama $\sigma$'yı sağlıyorsa $\sigma$'nın doğru olduğunu söyler. @thm:fol-coincidence teoremine göre ya bütün atamalar $\sigma$'yı sağlar ya da hiçbiri sağlamaz. Bu yüzden “yanlış”, “hiçbir atama $\sigma$'yı sağlamaz” demektir ve ancak ve ancak $\sigma$ doğru değilse $\mathfrak{A} \models \neg \sigma$ doğrudur.
:::

::: solution exr:fol-countermodel
1. Evren $\{0, 1\}$, $R = \{0\}$, $S = \{1\}$.
2. Aynı yapı.
3. Evren $\{0, 1\}$, $R = \{(0, 1), (1, 0)\}$.
4. $(\mathbb{N}, <)$: her $n$ için $n + 1$ vardır, sıralama geçişkendir ve hiçbir $n$ için $n < n$ değildir.

Şimdi $\mathfrak{A}$ sonlu olsun ve hipotezi sağlasın. Bir $a_0 \in A$ seçin, sonra her $k$ için $(a_k, a_{k + 1}) \in R^{\mathfrak{A}}$ olacak şekilde $a_{k + 1}$ seçin. Geçişkenlikten, bütün $i < j$ için $(a_i, a_j) \in R^{\mathfrak{A}}$. $A$ sonlu olduğundan bazı $i < j$ için $a_i = a_j$ olur ve o zaman $(a_i, a_i) \in R^{\mathfrak{A}}$.
:::

::: solution exr:fol-z-q-addition
1. $\forall x \, \exists y \, (y + y = x)$. $\mathbb{Q}$ içinde $y = x/2$ ile doğrudur, $\mathbb{Z}$ içinde $x = 1$ için yanlıştır. @thm:fol-isomorphism-invariance teoremine göre yapılar izomorf değildir.
2. $\forall x \, ((((x + x) + x) + x) + x = 0)$.
3. $n \mapsto 2n$ dönüşümü $\mathbb{Z}$'den $2\mathbb{Z}$'ye birebir örtendir, $0$'ı $0$'a götürür ve $2(m + n) = 2m + 2n$ sağlanır. Yani bir izomorfizmadır ve @thm:fol-isomorphism-invariance iddiayı verir.
:::

::: solution exr:fol-valid-or-not
1. Geçerli: $R(x) \wedge S(x)$ için bir tanık $a$, hem $\exists x \, R(x)$ hem $\exists x \, S(x)$ için tanıktır.
2. Geçerli: $R$ için bir tanık $a$, $R(a) \to S(a)$'yı sağlar, dolayısıyla $S(a)$ doğrudur.
3. Geçerli değil. Evren $\{0, 1\}$, $R = \{0\}$, $S = \varnothing$. O zaman $\forall x \, R(x)$ yanlıştır, bu yüzden hipotez doğrudur ve $R(0) \to S(0)$ yanlıştır.
4. Geçerli. Bir $b$ elemanının $\forall x \, (R(x, b) \leftrightarrow \neg R(x, x))$ formülünü sağladığını varsayın. $x = b$ alın: o zaman $R(b, b) \leftrightarrow \neg R(b, b)$ olur ve hiçbir doğruluk değeri bunu sağlamaz. Bu, “$x \in y$” yerine $R(x, y)$ yazılmış hâliyle @thm:russell teoreminin ispatıdır.
5. Geçerli: her eleman $c^{\mathfrak{A}}$'ya eşitse evren $\{c^{\mathfrak{A}}\}$'dır ve herhangi iki eleman eşittir.
6. Geçerli değil: tek elemanlı her yapıda yanlıştır.
:::

::: solution exr:fol-count-models
Program, $n = 1, 2, 3, 4$ için $1, 3, 19, 219$ kısmi sıralama ve $1, 2, 5, 15$ denklik bağıntısı verir. F1, Bölüm 6'ya göre bir küme üzerindeki denklik bağıntısı, kümenin sınıflarına bölüntüsüyle aynı şeydir (@def:partition). Yani ikinci liste, $n$ elemanlı bir kümenin bölüntülerini sayar. $n = 3$ için bunlar şunlardır: tek sınıf, bir elemanı ayırmanın üç yolu ve üç sınıf. $1 + 3 + 1 = 5$.

$n = 4$ için program $2^{16} = 65\,536$ bağıntıyı test eder ve her biri için geçişkenlik aksiyomunda en çok $n^3 = 64$ duruma bakar. Bu, bir saniyeden kısa sürer. $n = 5$ için $2^{25}$ bağıntı vardır, yani $512$ katı kadar, ve her testin maliyeti yaklaşık iki katıdır. Yansıyanlık gibi bir aksiyomu sağlamadığı erken anlaşılan bağıntıları atlamak aramayı kısaltır.
:::

::: solution exr:fol-simultaneous-substitution
1. Terimler için $x_i[\bar t / \bar x] = t_i$ olur, $x_i$'lerden biri olmayan bir değişken ve bir sabit sembolü aynı kalır ve $f(u_1, \dots, u_k)[\bar t / \bar x] = f(u_1[\bar t / \bar x], \dots, u_k[\bar t / \bar x])$ olur. Formüller için atomik formülün terimlerinde yerine koyun, bağlaçlardan geçin ve $(Q y \, \psi)[\bar t / \bar x] = Q y \, \psi[\bar t' / \bar x']$ tanımlayın. Burada $\bar t' / \bar x'$, $x_i = y$ olduğunda $t_i / x_i$ ikilisi çıkarılmış listedir.
2. $R(x, y)[y/x, x/y]$ ifadesi $x$'in yerine $y$'yi ve $y$'nin yerine $x$'i aynı anda koyar ve $R(y, x)$ verir. Teker teker yapılırsa $R(x, y)[y/x] = R(y, y)$ olur, sonra $R(y, y)[x/y] = R(x, x)$ olur.
3. Her $i$ için $\varphi$ içinde $x_i$'nin hiçbir serbest bulunuşu, $t_i$'nin bir değişkeni üzerindeki niceleyicinin kapsamında değilse $\bar t$'ye $\varphi$ içinde $\bar x$ için yerine konabilir deyin. İspat, @thm:fol-substitution teoreminin ispatıdır. Terimler için $(u[\bar t / \bar x])^{\mathfrak{A}}[s] = u^{\mathfrak{A}}[s']$ eşitliği $u$ üzerinde tümevarımla gelir. $Q y \, \psi$ niceleyici durumunda $x_i = y$ olan ya da $x_i \notin \operatorname{FV}(Q y \, \psi)$ olan ikilileri atın. @thm:fol-coincidence teoremine göre bu iki tarafı da değiştirmez. Kalan her ikili için $y \notin \operatorname{var}(t_i)$ olur, bu yüzden $t_i$ terimi $s(y \mid a)$ altında ve $s$ altında aynı değere sahiptir ve $y \neq x_i$ olduğundan $(s(y \mid a))' = s'(y \mid a)$. $\psi$ için $s(y \mid a)$ altındaki tümevarım hipotezi, her $a$ için iddiayı verir.
:::

::: solution exr:fol-homomorphism-positive
1. Önce @thm:fol-isomorphism-invariance teoreminin ispatındaki gibi $h(t^{\mathfrak{A}}[s]) = t^{\mathfrak{B}}[h \circ s]$ olur. $R(t_1, \dots, t_n)$ için 3. maddenin tek yönünü kullanın. $t_1 = t_2$ için: $\mathfrak{A}$ içindeki değerler eşitse $h$ altındaki görüntüleri de eşittir. $\wedge$ ve $\vee$ için tümevarım hipotezini kullanın. $\exists x \, \psi$ için: $\mathfrak{A}$ içindeki bir $a$ tanığı, $\mathfrak{B}$ içinde $h(a)$ tanığını verir, çünkü $h \circ (s(x \mid a)) = (h \circ s)(x \mid h(a))$. $\forall x \, \psi$ için: her $b \in B$ bir $a$ için $h(a)$'dır ve $\psi$ formülü $\mathfrak{A}$ içinde $s(x \mid a)$ altında, dolayısıyla $\mathfrak{B}$ içinde $(h \circ s)(x \mid b)$ altında sağlanır.
2. $A = B = \{0, 1\}$, $R^{\mathfrak{A}} = \varnothing$, $R^{\mathfrak{B}} = \{(0, 0)\}$ olsun ve $h$ birim fonksiyon olsun. O zaman $\forall x \, \neg R(x, x)$ cümlesi $\mathfrak{A}$ içinde doğru, $\mathfrak{B}$ içinde yanlıştır.
3. Örtenlik yalnızca $\forall$ durumunda kullanılır. Birebirlik kullanılmaz: $=$ durumu yalnızca eşit elemanların görüntülerinin eşit olmasını ister.
:::

::: solution exr:fol-prenex-forms
1. $(\forall x \, R(x) \wedge \exists y \, S(y)) \to \exists z \, (R(z) \wedge S(z))$ biçiminde yeniden adlandırın. Hipotez $\forall x \, \exists y \, (R(x) \wedge S(y))$ ile denktir. @lem:fol-prenex-rules lemmasının 3. maddesi onun niceleyicilerini öbür niceleyiciye çevirerek dışarı taşır, 4. maddesi de $\exists z$'yi dışarı taşır: $\exists x \, \forall y \, \exists z \, ((R(x) \wedge S(y)) \to (R(z) \wedge S(z)))$.
2. $\neg \forall x \, \exists y \, (R(x) \to S(x, y))$, sonra $\exists x \, \forall y \, \neg (R(x) \to S(x, y))$.
3. Cümleyi $(\exists x \, R(x) \to \exists y \, S(y)) \wedge (\exists y \, S(y) \to \exists x \, R(x))$ olarak yazın ve ikinci parçayı $\exists u \, S(u) \to \exists w \, R(w)$ olarak yeniden adlandırın. Parçalar $\forall x \, \exists y \, (R(x) \to S(y))$ ve $\forall u \, \exists w \, (S(u) \to R(w))$ olur ve tümel evetleme $\forall x \, \exists y \, \forall u \, \exists w \, ((R(x) \to S(y)) \wedge (S(u) \to R(w)))$ olur, dört niceleyiciyle. Özgün cümlenin iki niceleyicisi dört oldu, çünkü $\leftrightarrow$ her parçayı iki kez kullanır.
4. Evren $\{0, 1\}$, $R = \{0\}$, $S = \{1\}$: $\forall x \, (R(x) \vee S(x))$ doğru, $\forall x \, R(x) \vee \forall x \, S(x)$ yanlıştır. @thm:fol-prenex teoreminin ispatı önce iki parçanın bağlı değişkenlerini birbirinden ayırarak yeniden adlandırır ve $\forall x \, R(x) \vee \forall y \, S(y)$ elde eder. Bu da $\forall x \, \forall y \, (R(x) \vee S(y))$ ile denktir.
:::

::: solution exr:fol-relations-three
1. $\pi(E) = E$ ve $(a, b) \in E$ ise $(\pi(a), \pi(b)) \in E$ olur ve bu $(a, b)$ ikilisinin yörüngesi boyunca sürer. Yani $E$ yörüngelerin birleşimidir ve yörüngelerin her birleşimi işe yarar. $k$ yörünge varsa böyle $2^k$ bağıntı vardır. Birim permütasyonun $9$ ikili üzerinde $9$ yörüngesi vardır: $512$ bağıntı. Bir transpozisyonun, diyelim $0$ ile $1$'in, yörüngeleri $\{(0, 0), (1, 1)\}$, $\{(0, 1), (1, 0)\}$, $\{(0, 2), (1, 2)\}$, $\{(2, 0), (2, 1)\}$ ve $\{(2, 2)\}$'dir: $2^5 = 32$. Uzunluğu $3$ olan bir devrin büyüklüğü $3$ olan üç yörüngesi vardır: $2^3 = 8$.
2. $(512 + 3 \cdot 32 + 2 \cdot 8)/6 = 624/6 = 104$.
3. $\{0, 1\}$ üzerinde: birim permütasyon $16$ bağıntıyı sabit bırakır, transpozisyon $2^2 = 4$ bağıntıyı sabit bırakır, dolayısıyla $(16 + 4)/2 = 10$ sınıf vardır. İlmeklere göre sınıflar şunlardır. İlmek yoksa $0$ ile $1$ arasında hiç ayrıt yoktur, bir ayrıt vardır ya da iki ayrıt vardır (3 sınıf). İki ilmek varsa aynısı doğrudur (3 sınıf). Bir ilmek varsa ayrıt yoktur, iki ayrıt vardır, ilmekli elemandan çıkan bir ayrıt vardır ya da ona giren bir ayrıt vardır (4 sınıf).
:::

::: solution exr:fol-universal-substructure
1. $\sigma = \forall x_1 \cdots \forall x_n \, \theta$ cümlesi $\mathfrak{B}$ içinde doğru olsun ve $s$, $\mathfrak{A}$ için bir atama olsun. O zaman $s$ aynı zamanda $\mathfrak{B}$ için bir atamadır, bu yüzden $\mathfrak{B} \models \theta[s]$ olur ve @prop:fol-substructure-qf önermesine göre $\mathfrak{A} \models \theta[s]$ olur. $s$ keyfî olduğundan $\mathfrak{A} \models \sigma$.
2. $\mathfrak{A}$ içinde $\theta$ için $a_1, \dots, a_n \in A$ tanıkları $B$ içinde de elemandır ve @prop:fol-substructure-qf önermesine göre $\theta$ bunlar için $\mathfrak{B}$ içinde sağlanır.
3. Katı tam sıralamanın üç aksiyomu evrenseldir. Sıralaması ona kısıtlanmış boş olmayan bir alt küme, @def:fol-substructure tanımı gereğince bir alt yapıdır, bu yüzden madde 1 uygulanır.
4. $\delta$, evrensel bir $\sigma$ cümlesine denk olsaydı $(\mathbb{Q}, <) \models \sigma$ olurdu, dolayısıyla madde 1'den $(\mathbb{Z}, <) \models \sigma$ ve böylece $(\mathbb{Z}, <) \models \delta$ olurdu. Bu yanlıştır.
:::

::: solution exr:fol-tarski-sequences
1. Ters dönüşüm, bir $(a_0, a_1, \dots)$ dizisini $v_i \mapsto a_i$ atamasına götürür.
2. Her $j \neq i$ için $b_j = a_j$ olan her $\bar b$ dizisi $\varphi$'yi sağlıyorsa $\bar a$ dizisi $\forall v_i \, \varphi$'yi sağlar. Böyle dizilerden en az biri $\varphi$'yi sağlıyorsa $\bar a$ dizisi $\exists v_i \, \varphi$'yi sağlar. Madde 1'deki eşleme altında bu $\bar b$ dizileri $s(v_i \mid b)$ atamalarıdır, bu yüzden bu maddeler madde 6 ve 7'dir.
3. Bu, madde 1'deki eşleme ile taşınmış @thm:fol-coincidence teoremidir.
4. $\forall x \, \varphi$ maddesi, her $a$ elemanı için, $x$'in anlamı $a$ iken $\varphi$'nin doğru olup olmadığını bilmeyi ister. $\varphi$ formülünde $x$ serbestse $\varphi$ bir cümle değildir ve kendi başına bir doğruluk değeri yoktur. Bu yüzden bir özyineleme bütün formüller için bir şey tanımlamalıdır ve bu şey sağlamadır. Doğruluk, cümleler için özel durumdur.
:::

::: solution exr:fol-many-sorted
1. Formüller üzerinde bir özyinelemenin her adımında çeviriyi uygulayın. Atomik formüller olduğu gibi kalır.
2. $A^* = \bigcup_i A_i$ ve $S_i^{\mathfrak{A}^*} = A_i$ olsun. Her bağıntı ve sabit sembolünü $\mathfrak{A}$ içindeki gibi yorumlayın. Argümanları $i_1, \dots, i_n$ türünde ve değerleri $j$ türünde olan bir $f$ fonksiyon sembolü için, her $k$ için $b_k \in A_{i_k}$ olduğunda $f^{\mathfrak{A}^*}(\bar b) = f^{\mathfrak{A}}(\bar b)$ olsun, aksi hâlde $A_j$ içinden sabit bir eleman olsun. Bu seçim çevrilmiş formüller için önemli değildir.
3. $\varphi$ üzerinde tümevarımla, $i$ türündeki değişkenleri $A_i$ içine götüren her $s$ ataması için ancak ve ancak $\mathfrak{A}^* \models \varphi^*[s]$ ise $\mathfrak{A} \models \varphi[s]$ olduğunu ispatlayın. Atomik durum, terimlerin aynı değere sahip olmasından gelir. Niceleyici durumunda, $\forall x \, (S_i(x) \to \psi^*)$ formülü $\mathfrak{A}^*$ içinde ancak ve ancak $A_i$ içindeki her $x$ değeri için $\psi^*$ doğruysa doğrudur ve böyle her atama yine uygun türdendir.
4. Her $i$ türü için: $\exists x \, S_i(x)$. $i \neq j$ olan iki tür için: $\forall x \, \neg (S_i(x) \wedge S_j(x))$. Sonlu sayıda tür varsa: $\forall x \, (S_1(x) \vee \dots \vee S_m(x))$. $i$ türündeki her $c$ sabit sembolü için: $S_i(c)$. Madde 2'deki gibi her $f$ için: $\forall x_1 \cdots \forall x_n \, ((S_{i_1}(x_1) \wedge \dots \wedge S_{i_n}(x_n)) \to S_j(f(x_1, \dots, x_n)))$. Bu cümlelerin bir modeli, $S_i$ kümelerine kısıtlandığında çok türlü bir $\mathfrak{A}$ yapısıdır ve model, $f$ fonksiyonunun kendi türlerinin dışındaki değerleri dışında $\mathfrak{A}^*$ ile uyuşur.
:::
