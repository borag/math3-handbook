---
title: Ultraçarpımlar
source: content/F2-logic/08-compactness-lowenheim-skolem/03-lsk-ultraproducts.md
source_hash: "2818634c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:lsk-compactness teoreminin ispatı, $T$ için bir modeli türetimler aracılığıyla bulur ve hiçbir model göstermez. Bu kısım modeli, $T$'nin sonlu alt kümelerinin modellerinden kurar. Araç ultraçarpımdır: birçok yapıyı alır ve tek bir yapı oluşturur; bu yapıda bir cümle, verilen yapıların “çoğunda” doğruysa doğrudur. “Çoğu” sözünün ne demek olduğunu Bölüm 2'deki bir ultrafiltre söyler. Kullandığımız ultrafiltre lemması seçim aksiyomunun bir biçimidir ve bu kısımda seçim aksiyomunu serbestçe kullanırız.

Serbest değişkenleri $x_1, \dots, x_n$ arasında olan bir formülü $\varphi(x_1, \dots, x_n)$ ile yazarız. Bir $\mathfrak{A}$ yapısının $a_1, \dots, a_n$ elemanları için, her $k$ için $s(x_k) = a_k$ olan bir $s$ ataması için $\mathfrak{A} \models \varphi[s]$ ise $\mathfrak{A} \models \varphi[a_1, \dots, a_n]$ yazarız. Çakışma lemması (@thm:fol-coincidence) gereğince $s$'nin öbür değişkenlerdeki değerleri önemli değildir. Bölümün geri kalanı bu gösterimi kullanır.

## Bir küme üzerinde ultrafiltreler

$I$ boş olmayan bir küme olsun. *$I$ üzerinde bir ultrafiltre*, $I$'nın tüm alt kümelerinin oluşturduğu $\mathcal{P}(I)$ Boole cebirinin bir ultrafiltresidir (@def:bool-ultrafilter). @def:bool-filter ve @prop:bool-ultrafilter-char gereğince, $I$'nın alt kümelerinden oluşan bir $U$ kümesi ancak ve ancak şu koşulları sağlıyorsa $I$ üzerinde bir ultrafiltredir:

1. $I \in U$ ve $\emptyset \notin U$;
2. $X \in U$ ve $Y \in U$ ise $X \cap Y \in U$;
3. $X \in U$ ve $X \subseteq Y \subseteq I$ ise $Y \in U$;
4. her $X \subseteq I$ için $X \in U$ ya da $I \setminus X \in U$.

$X \in U$ ifadesini “$X$ büyüktür” diye okuyun. Madde 1 ve 2 gereğince $X$ ve $I \setminus X$ birlikte büyük olamaz. @prop:bool-ultrafilter-char önermesinin 3. maddesi gereğince $X \cup Y$ büyükse $X$ ya da $Y$ büyüktür. Her $i_0 \in I$ için $\{X \subseteq I : i_0 \in X\}$ kümesi bir ultrafiltredir, yani $i_0$'ın *esas* ultrafiltresidir. $\{i_0\} \in U$ ise $U$, $i_0$'ın esas ultrafiltresidir. Gerçekten de $U$ içindeki bir $X$ kümesi $\{i_0\}$ ile kesişir, çünkü $X \cap \{i_0\} \in U$ boş değildir. $i_0$'ı içeren bir küme $\{i_0\}$'ı da içerir, dolayısıyla madde 3 gereğince $U$ içindedir. $U$ içindeki sonlu bir küme, sonlu sayıda $\{i\}$ kümesinin birleşimidir, bu yüzden bunlardan biri $U$ içindedir. Demek ki esas olmayan bir ultrafiltre hiçbir sonlu küme içermez ve madde 4 gereğince tümleyeni sonlu olan her kümeyi içerir. Bölüm 2'nin sonu, her sonsuz küme üzerinde böyle ultrafiltrelerin var olduğunu gösterdi. Sonraki lemma, ihtiyaç duyduğumuz ultrafiltreleri verir.

::: lemma lem:lsk-fip (Bir aileyi içeren ultrafiltreler)
$\mathcal{X}$, $I$'nın alt kümelerinden oluşan bir küme olsun ve $\mathcal{X}$'in sonlu sayıda üyesinin her $X_1 \cap \dots \cap X_k$ kesişimi ($k \geq 1$) boş olmasın. O zaman $\mathcal{X} \subseteq U$ olan, $I$ üzerinde bir $U$ ultrafiltresi vardır.
:::

::: proof
$G$, $I$'nın şu özellikteki $Y$ alt kümelerinin kümesi olsun: $Y = I$ ya da bir $k \geq 1$ ve $X_1, \dots, X_k \in \mathcal{X}$ için $Y \supseteq X_1 \cap \dots \cap X_k$. O zaman $G$, $\mathcal{P}(I)$'nın bir filtresidir: $I$'yı içerir, üst kümeler altında kapalıdır ve $Y \supseteq X_1 \cap \dots \cap X_k$ ile $Y' \supseteq X'_1 \cap \dots \cap X'_l$ için $Y \cap Y'$, bütün $X_j$ ve $X'_j$ kümelerinin kesişimini içerir. Her böyle kesişim boş olmadığından $G$ özdür. Ultrafiltre lemması (@thm:bool-ultrafilter-lemma) gereğince $G$ bir $U$ ultrafiltresi içinde yer alır ve $\mathcal{X} \subseteq G \subseteq U$ olur.
:::

::: lean lem:lsk-fip
:::

## Yapıların ultraçarpımı

$(\mathfrak{A}_i)_{i \in I}$, evrenleri $A_i$ olan $\mathcal{L}$-yapılarının bir ailesi olsun. $\prod_{i \in I} A_i$ *çarpımı*, her $i$ için $a(i) \in A_i$ olan, $I$ üzerindeki $a$ fonksiyonlarının kümesidir. $I$'yı bir sütunlar kümesi, $i$ sütununda da $\mathfrak{A}_i$ yapısı olarak düşünün; çarpımın bir $a$ elemanı her sütundan bir $a(i)$ elemanı seçer. Bir $\varphi(x_1, \dots, x_n)$ formülü ve çarpımdaki $a_1, \dots, a_n$ için
$$ \| \varphi[a_1, \dots, a_n] \| = \{ i \in I : \mathfrak{A}_i \models \varphi[a_1(i), \dots, a_n(i)] \} $$
kümesi, $\varphi$'nin doğru olduğu sütunların kümesidir.

::: definition def:lsk-ultraproduct (Ultraçarpım)
$U$, $I$ üzerinde bir ultrafiltre olsun. $a, b \in \prod_{i \in I} A_i$ için $\{i \in I : a(i) = b(i)\} \in U$ ise $a \sim_U b$ olsun ve $a$'nın sınıfını $[a]$ ile yazalım. Evreni $A = \{[a] : a \in \prod_{i \in I} A_i\}$ olan ve şu koşulları sağlayan $\mathfrak{A}$ $\mathcal{L}$-yapısına $\prod_{i \in I} \mathfrak{A}_i / U$ **ultraçarpım** (ultraproduct) denir:

1. $c^{\mathfrak{A}} = [a]$; burada her $i$ için $a(i) = c^{\mathfrak{A}_i}$;
2. $f^{\mathfrak{A}}([a_1], \dots, [a_n]) = [b]$; burada her $i$ için $b(i) = f^{\mathfrak{A}_i}(a_1(i), \dots, a_n(i))$;
3. $\| R(x_1, \dots, x_n)[a_1, \dots, a_n] \| \in U$ ise $([a_1], \dots, [a_n]) \in R^{\mathfrak{A}}$.

Bütün $\mathfrak{A}_i$ yapıları tek bir $\mathfrak{B}$ yapısıysa ultraçarpıma *ultrakuvvet* denir ve $\mathfrak{B}^I / U$ ile yazılır.
:::

::: lean def:lsk-ultraproduct
:::

$\sim_U$ bağıntısı bir denklik bağıntısıdır. $I \in U$ olduğundan yansımalıdır ve biçimi gereğince simetriktir. Madde 2 ve 3 gereğince geçişkendir, çünkü $\{i : a(i) = b(i)\} \cap \{i : b(i) = c(i)\} \subseteq \{i : a(i) = c(i)\}$. Tanım temsilcilerin seçimine bağlı değildir. $k = 1, \dots, n$ için $a_k \sim_U a'_k$ ise, her $k$ için $a_k(i) = a'_k(i)$ olan sütunların kümesi $n$ büyük kümenin kesişimidir, dolayısıyla büyüktür. Bu sütunlarda tanımın 2. maddesinin iki yanı birbirine eşittir, 3. maddesinin iki yanı da öyle. Böylece 2. maddedeki iki değer denktir ve 3. maddedeki iki küme, listenin 3. maddesi gereğince ya ikisi de büyüktür ya da ikisi de büyük değildir.

$U$, $i_0$'ın esas ultrafiltresiyse $a \sim_U b$ ifadesi $a(i_0) = b(i_0)$ demektir ve ultraçarpım $\mathfrak{A}_{i_0}$ ile izomorftur. Yani yalnızca esas olmayan ultrafiltreler yeni yapılar verir. @fig:lsk-ultraproduct içindeki resim sütunları gösterir.

::: figure fig:lsk-ultraproduct {fig=f2-lsk-ultraproduct width=0.95}
Bir ultraçarpım. $\mathfrak{A}_0, \mathfrak{A}_1, \mathfrak{A}_2, \dots$ yapıları sütunlarda durur. Ultraçarpımın bir $[a]$ elemanı her sütundan bir eleman seçer; iki seçim, sütunların büyük bir kümesinde uyuşuyorsa aynı elemanı adlandırır. Bir $\sigma$ cümlesi bazı sütunlarda doğru, bazılarında yanlıştır. Doğru olduğu sütunlar $\| \sigma \|$ kümesini oluşturur ve $\sigma$ ultraçarpımda ancak ve ancak bu küme $U$ içindeyse doğrudur.
:::

::: example ex:lsk-ultrapower-n (Doğal sayıların bir ultrakuvveti)
$U$, $\mathbb{N}$ üzerinde esas olmayan bir ultrafiltre olsun ve $\mathfrak{M} = \mathfrak{N}^{\mathbb{N}} / U$, @sec:lsk-uses kısmındaki $\mathfrak{N}$ yapısının ultrakuvveti olsun. $\mathfrak{M}$'nin bir elemanı, doğal sayılardan oluşan bir $(a(0), a(1), a(2), \dots)$ dizisinin sınıfıdır. @def:lsk-ultraproduct tanımının 1. ve 2. maddeleri gereğince $\bar{n}$ sayı teriminin $\mathfrak{M}$ içindeki değeri $(n, n, n, \dots)$ sabit dizisinin sınıfıdır. $d = [(0, 1, 2, 3, \dots)]$ olsun. Her $n$ için $n < i$ olan $i$ sütunlarının kümesinin tümleyeni sonludur, bu yüzden $U$ içindedir ve $\bar{n}^{\mathfrak{M}} <^{\mathfrak{M}} d$ olur. Yani $d$, @prop:lsk-nonstandard-n önermesindeki $c$ elemanı gibi bütün sayı terimlerinin üstündedir. Sonraki teorem, $\mathfrak{M}$'nin $\operatorname{Th}(\mathfrak{N})$'nin bir modeli olduğunu gösterir.
:::

## Łoś teoremi

Terimlerin değerleri sütun sütun hesaplanır. $t(x_1, \dots, x_n)$ bir terim ve $\mathfrak{A} = \prod_{i \in I} \mathfrak{A}_i / U$ olsun. O zaman $t$'nin $\mathfrak{A}$ içinde $[a_1], \dots, [a_n]$ noktasındaki değeri $[b]$'dir; burada $b(i)$, $t$'nin $\mathfrak{A}_i$ içinde $a_1(i), \dots, a_n(i)$ noktasındaki değeridir. Bu, @def:lsk-ultraproduct tanımının 1. ve 2. maddelerinden $t$ üzerinde tümevarımla çıkar. Formüllere ise, sonraki teoremin söylediği gibi, ultrafiltre karar verir.

::: theorem thm:lsk-los (Łoś)
$U$, $I$ üzerinde bir ultrafiltre olsun, $\mathfrak{A} = \prod_{i \in I} \mathfrak{A}_i / U$ olsun ve $\varphi(x_1, \dots, x_n)$ bir formül olsun. Bütün $a_1, \dots, a_n \in \prod_{i \in I} A_i$ için
$$ \mathfrak{A} \models \varphi[[a_1], \dots, [a_n]] \quad \text{ancak ve ancak} \quad \| \varphi[a_1, \dots, a_n] \| \in U . $$
Özel olarak, bir $\sigma$ cümlesi $\mathfrak{A}$ içinde ancak ve ancak $\{i \in I : \mathfrak{A}_i \models \sigma\} \in U$ ise doğrudur.
:::

@thm:lsk-los teoremine **Łoś teoremi** (Łoś's theorem) denir. $a_1, \dots, a_n$ için $\vec{a}$, $[a_1], \dots, [a_n]$ için $[\vec{a}]$ yazarız.

::: proof
$\varphi$ içindeki bağlaçların ve niceleyicilerin sayısı üzerinde tümevarımla.

1. Atomik formüller. $\| \bot \| = \emptyset \notin U$ ve $\bot$, $\mathfrak{A}$ içinde yanlıştır. $t = u$ için $t$ ve $u$'nun $[\vec{a}]$ noktasındaki değerleri $[b]$ ve $[b']$'dir; $b(i)$ ve $b'(i)$ bu değerlerin $i$ sütunundaki karşılıklarıdır. Böylece $\mathfrak{A} \models (t = u)[[\vec{a}]]$ ancak ve ancak $\{i : b(i) = b'(i)\} \in U$ ise doğrudur ve bu küme $\| (t = u)[\vec{a}] \|$ kümesidir. $R(t_1, \dots, t_m)$ için aynı akıl yürütme @def:lsk-ultraproduct tanımının 3. maddesini kullanır.
2. $\neg \varphi$. Tümevarım hipotezi gereğince $\mathfrak{A} \models \neg \varphi[[\vec{a}]]$ ancak ve ancak $\| \varphi[\vec{a}] \| \notin U$ ise doğrudur. Özellikler listesinin 1. ve 4. maddeleri gereğince bu, ancak ve ancak tümleyeni olan $\| \neg \varphi[\vec{a}] \|$ kümesi $U$ içindeyse doğrudur.
3. $\varphi \wedge \psi$. $\| (\varphi \wedge \psi)[\vec{a}] \| = \| \varphi[\vec{a}] \| \cap \| \psi[\vec{a}] \|$. Madde 2 ve 3 gereğince bu küme ancak ve ancak iki küme de $U$ içindeyse $U$ içindedir. Tümevarım hipotezi gereğince bu, ancak ve ancak $\mathfrak{A}$ hem $\varphi$'yi hem $\psi$'yi sağlıyorsa doğrudur.
4. $\varphi \vee \psi$. $\| (\varphi \vee \psi)[\vec{a}] \| = \| \varphi[\vec{a}] \| \cup \| \psi[\vec{a}] \|$. İki kümenin birleşimi, listenin 3. maddesi ve @prop:bool-ultrafilter-char önermesinin 3. maddesi gereğince ancak ve ancak kümelerden biri $U$ içindeyse $U$ içindedir.
5. $\exists y \, \varphi(\vec{x}, y)$. $\mathfrak{A} \models \exists y \, \varphi[[\vec{a}]]$ olsun. O zaman bir $b$ için $\mathfrak{A} \models \varphi[[\vec{a}], [b]]$ olur ve tümevarım hipotezi gereğince $\| \varphi[\vec{a}, b] \| \in U$ olur. Bu küme $\| \exists y \, \varphi[\vec{a}] \|$ içinde yer alır, dolayısıyla bu ikinci küme de $U$ içindedir. Tersine, $X = \| \exists y \, \varphi[\vec{a}] \| \in U$ olsun. Her $i \in X$ için $\mathfrak{A}_i \models \varphi[\vec{a}(i), b(i)]$ olacak biçimde $b(i) \in A_i$ seçin; $i \notin X$ için $b(i)$, $A_i$'nin herhangi bir elemanı olsun. O zaman $X \subseteq \| \varphi[\vec{a}, b] \|$ olur, yani bu küme $U$ içindedir ve tümevarım hipotezi gereğince $\mathfrak{A} \models \varphi[[\vec{a}], [b]]$ olur. Böylece $\mathfrak{A} \models \exists y \, \varphi[[\vec{a}]]$ olur.

$\varphi \to \psi$, $\varphi \leftrightarrow \psi$ ve $\forall y \, \varphi$ durumları benzerdir ve @exr:lsk-los-forall alıştırması bunları ister. Teoremin son cümlesi $n = 0$ durumudur.
:::

::: lean thm:lsk-los
:::

@fig:lsk-los-step içindeki resim durum 5'i gösterir. İspatta seçim yapılan tek yer burasıdır: her sütunda bir tanık seçilir ve bu, seçim aksiyomunun bir kullanımıdır.

::: figure fig:lsk-los-step {fig=f2-lsk-los-step width=0.9}
Łoś teoreminde $\exists y \, \varphi$ adımı. $X = \| \exists y \, \varphi[\vec{a}] \|$ büyük kümesinin her $i$ sütununda bir $b(i)$ tanığı seçilir (dolu noktalar). $X$ dışında $b(i)$ keyfîdir (boş noktalar). $\varphi$, $X$'in bütün sütunlarında doğru olduğundan ultraçarpımın $[b]$ elemanı, $[\vec{a}]$ ile birlikte $\varphi$'yi sağlar.
:::

Bir $\mathfrak{B}^I / U$ ultrakuvveti için bir cümle ya bütün sütunlarda doğrudur ya da hiçbirinde. Dolayısıyla ultrakuvvet, tam olarak $\mathfrak{B}$'nin sağladığı cümleleri sağlar. @ex:lsk-ultrapower-n örneğinde $\mathfrak{M}$ ultrakuvveti, bütün sayı terimlerinin üstünde bir elemanı olan bir $\operatorname{Th}(\mathfrak{N})$ modelidir: hiçbir türetim ve kompaktlık kullanılmadan kurulmuş standart olmayan bir model.

## Ultraçarpımlardan kompaktlık

::: corollary cor:lsk-compactness-ultraproduct (Ultraçarpımlarla kompaktlık)
$T$ bir cümle kümesi olsun ve $T$'nin her sonlu alt kümesinin bir modeli olsun. O zaman $T$'nin sonlu alt kümelerinin modellerinin bir ultraçarpımı, $T$'nin bir modelidir.
:::

::: proof
$I$, $T$'nin sonlu alt kümelerinin kümesi olsun ve her $\Delta \in I$ için $\Delta$'nın bir $\mathfrak{A}_\Delta$ modelini seçin. $\sigma \in T$ için $X_\sigma = \{\Delta \in I : \sigma \in \Delta\}$ olsun. Bu kümelerin sonlu sayıda tanesinin ortak bir üyesi vardır: $\{\sigma_1, \dots, \sigma_k\} \in X_{\sigma_1} \cap \dots \cap X_{\sigma_k}$. @lem:lsk-fip gereğince her $X_\sigma$'yı içeren, $I$ üzerinde bir $U$ ultrafiltresi vardır. $\mathfrak{A} = \prod_{\Delta \in I} \mathfrak{A}_\Delta / U$ olsun. $\sigma \in T$ ve $\Delta \in X_\sigma$ için $\mathfrak{A}_\Delta$, $\Delta$'nın bir modelidir, dolayısıyla $\mathfrak{A}_\Delta \models \sigma$. Böylece $\{\Delta : \mathfrak{A}_\Delta \models \sigma\}$ kümesi $X_\sigma$'yı içerir ve $U$ içindedir. @thm:lsk-los gereğince $\mathfrak{A} \models \sigma$.
:::

Bu ispat hiçbir türetim kullanmaz ve her büyüklükteki dil için çalışır. Mathlib'deki kompaktlık ispatı budur. İlk ispatın tamlık teoremini kullandığı yerde bu ispat ultrafiltre lemmasını kullanır.

## Bakış: sonsuz küçük sayılar

$\mathfrak{R}$, $\{0, 1, +, -, \cdot, <\}$ dilinde gerçek sayıların sıralı cismi olsun ve $U$, $\mathbb{N}$ üzerinde esas olmayan bir ultrafiltre olsun. $\mathfrak{R}^{\mathbb{N}} / U$ ultrakuvveti, $\mathfrak{R}$'nin sağladığı her cümleyi sağlar. Yani bir sıralı cisimdir, pozitif elemanlarının her birinin bir karekökü vardır ve derecesi tek sayı olan her polinomun bu cisimde bir kökü vardır. $\varepsilon = [(1, \tfrac{1}{2}, \tfrac{1}{3}, \dots)]$ elemanı pozitiftir. Her $r > 0$ gerçek sayısı için $\tfrac{1}{i + 1} < r$ olan $i$ sütunlarının kümesinin tümleyeni sonludur, bu yüzden $\varepsilon$, $r$ sabit dizisinin sınıfının altındadır. Demek ki $\varepsilon$ sonsuz küçük bir pozitif sayıdır. Limitler yerine bu sayılarla yapılan analiz, standart olmayan analizin konusudur. N3, Gerçek Analiz bu konuya bir bakış sunar.

::: check chk:lsk-ultraproducts
1. $I = \{0, 1, 2\}$ olsun. $I$ üzerindeki her ultrafiltrenin esas olduğunu gösterin.
2. @ex:lsk-ultrapower-n örneğinde $[(0, 1, 0, 1, 0, 1, \dots)]$ elemanı $\bar{0}^{\mathfrak{M}}$'a mı, $\bar{1}^{\mathfrak{M}}$'e mi eşittir? $\mathfrak{N}$ içinde doğru olan hangi cümle ikisinden birini zorunlu kılar?
3. @cor:lsk-compactness-ultraproduct sonucunun ispatında $U$'yu neden tek bir $\Delta$ sonlu alt kümesinin esas ultrafiltresi olarak alamayız?
:::
