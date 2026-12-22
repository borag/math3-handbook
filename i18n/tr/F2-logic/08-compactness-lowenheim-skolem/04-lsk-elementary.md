---
title: Elemanter alt yapılar
source: content/F2-logic/08-compactness-lowenheim-skolem/04-lsk-elementary.md
source_hash: "9301ab09"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İzomorf yapılar aynı formülleri sağlar (@thm:fol-isomorphism-invariance). Bu kısım, iki yapının birbiriyle uyuşmasının daha zayıf yollarını inceler. İki yapı aynı cümleleri sağlayabilir; bir alt yapı da, değişkenlerin değerleri kendi elemanları olmak üzere, daha büyük yapıyla aynı formülleri sağlayabilir. Bu bağıntılar, @sec:lsk-downward ve @sec:lsk-upward kısımlarının araçlarıdır.

## Elemanter denklik

::: definition def:lsk-elementary-equivalence (Elemanter denklik)
İki $\mathcal{L}$-yapısı $\mathfrak{A}$ ve $\mathfrak{B}$, $\mathcal{L}$'nin aynı cümlelerini sağlıyorsa, yani $\operatorname{Th}(\mathfrak{A}) = \operatorname{Th}(\mathfrak{B})$ ise bu yapılar elemanter denktir ve $\mathfrak{A} \equiv \mathfrak{B}$ yazılır. Bu bağıntıya **elemanter denklik** (elementary equivalence) denir.
:::

::: lean def:lsk-elementary-equivalence
:::

@thm:fol-isomorphism-invariance gereğince izomorf yapılar elemanter denktir. Karşıtı doğru değildir. @prop:lsk-nonstandard-n önermesindeki $\mathfrak{M}$ yapısı $\operatorname{Th}(\mathfrak{N})$ teorisinin bir modelidir, bu yüzden $\operatorname{Th}(\mathfrak{N}) \subseteq \operatorname{Th}(\mathfrak{M})$ olur. Her $\sigma$ cümlesi için $\sigma$ ve $\neg \sigma$ cümlelerinden biri $\operatorname{Th}(\mathfrak{N})$ içindedir ve $\mathfrak{M}$ ikisini birden sağlamaz. Dolayısıyla $\operatorname{Th}(\mathfrak{M}) = \operatorname{Th}(\mathfrak{N})$ ve $\mathfrak{M} \equiv \mathfrak{N}$ olur, ama $\mathfrak{M} \not\cong \mathfrak{N}$ olur. Aynı akıl yürütme, $\operatorname{Th}(\mathfrak{A})$ teorisinin modellerinin tam olarak $\mathfrak{A}$ ile elemanter denk olan yapılar olduğunu gösterir.

## Elemanter alt yapılar

Bir alt yapı, niceleyicisiz formülleri daha büyük yapıyla aynı biçimde sağlar (@prop:fol-substructure-qf). Niceleyicilerle bu durum bozulabilir. $\mathfrak{A} = (\mathbb{N}, <)$ ve $\mathfrak{B} = (\mathbb{Z}, <)$ olsun. O zaman $\mathfrak{A} \subseteq \mathfrak{B}$ olur. $\exists y \, (y < x)$ formülü $0$ değerinde $\mathfrak{A}$ içinde yanlış, $\mathfrak{B}$ içinde ise doğrudur; tanık olan $-1$, $\mathbb{N}$'nin dışındadır.

::: definition def:lsk-elementary-substructure (Elemanter alt yapı)
$\mathfrak{A} \subseteq \mathfrak{B}$ olsun. Her $\varphi(x_1, \dots, x_n)$ formülü ve tüm $a_1, \dots, a_n \in A$ için şu koşul sağlanıyorsa $\mathfrak{A}$'ya $\mathfrak{B}$'nin bir **elemanter alt yapı** (elementary substructure) denir ve $\mathfrak{A} \preccurlyeq \mathfrak{B}$ yazılır:
$$ \mathfrak{A} \models \varphi[a_1, \dots, a_n] \quad \text{ancak ve ancak} \quad \mathfrak{B} \models \varphi[a_1, \dots, a_n] . $$
Ayrıca $\mathfrak{B}$'ye $\mathfrak{A}$'nın bir *elemanter genişlemesi* denir.
:::

::: lean def:lsk-elementary-substructure
:::

$n = 0$ durumu, $\mathfrak{A} \preccurlyeq \mathfrak{B}$ olmasının $\mathfrak{A} \equiv \mathfrak{B}$ olmasını gerektirdiğini gösterir. Karşıtı doğru değildir: @exr:lsk-shifted-n alıştırması, daha büyük yapıya izomorf olan ve bu yüzden onunla elemanter denk olan, ama elemanter alt yapı olmayan bir alt yapı verir. Bu bağıntı zincirler boyunca iyi davranır.

::: proposition prop:lsk-elementary-chain (Elemanter alt yapı zincirleri)
$\mathfrak{A}$, $\mathfrak{B}$ ve $\mathfrak{C}$ birer $\mathcal{L}$-yapısı olsun.

1. $\mathfrak{A} \preccurlyeq \mathfrak{B}$ ve $\mathfrak{B} \preccurlyeq \mathfrak{C}$ ise $\mathfrak{A} \preccurlyeq \mathfrak{C}$ olur.
2. $\mathfrak{A} \preccurlyeq \mathfrak{C}$, $\mathfrak{B} \preccurlyeq \mathfrak{C}$ ve $\mathfrak{A} \subseteq \mathfrak{B}$ ise $\mathfrak{A} \preccurlyeq \mathfrak{B}$ olur.
:::

::: proof
$\varphi(x_1, \dots, x_n)$ bir formül ve $a_1, \dots, a_n \in A$ olsun. Listeyi $\vec{a}$ ile gösterelim. @fig:lsk-elementary-chain içindeki resim durumu gösterir. Madde 1 için: $\mathfrak{A} \preccurlyeq \mathfrak{B}$ olduğundan $\mathfrak{A} \models \varphi[\vec{a}]$ ancak ve ancak $\mathfrak{B} \models \varphi[\vec{a}]$ ise doğrudur. $\vec{a}$, $B$ içinde olduğundan ve $\mathfrak{B} \preccurlyeq \mathfrak{C}$ olduğundan bu da ancak ve ancak $\mathfrak{C} \models \varphi[\vec{a}]$ ise doğrudur. Madde 2 için: $\mathfrak{A} \models \varphi[\vec{a}]$ ve $\mathfrak{B} \models \varphi[\vec{a}]$ ifadelerinin ikisi de ancak ve ancak $\mathfrak{C} \models \varphi[\vec{a}]$ ise doğrudur. Ayrıca $\mathfrak{A} \subseteq \mathfrak{B}$ verilmiştir.
:::

::: figure fig:lsk-elementary-chain {fig=f2-lsk-elementary-chain width=0.9}
İç içe evrenler olarak $\mathfrak{A} \preccurlyeq \mathfrak{B} \preccurlyeq \mathfrak{C}$ zinciri. Bir $\varphi(x)$ formülü $a \in A$ değerinde üç yapıda da aynı doğruluk değerini alır. $b \in B \setminus A$ değerinde bir formül, $\mathfrak{B}$ ve $\mathfrak{C}$ içinde aynı doğruluk değerini alır; $\mathfrak{A}$ ise onu $b$ değerinde değerlendiremez.
:::

## Tarski-Vaught testi

$\mathfrak{A} \preccurlyeq \mathfrak{B}$ tanımı $\mathfrak{A}$ içindeki doğruluğu sorar. Sıradaki test ise yalnızca $\mathfrak{B}$ içindeki doğruluğu sorar. Bu yüzden, $A$ üzerindeki yapı hakkında hiçbir şey bilmeden $B$'nin bir $A$ alt kümesine uygulanabilir.

::: theorem thm:lsk-tarski-vaught (Tarski-Vaught testi)
$\mathfrak{A} \subseteq \mathfrak{B}$ olsun. O zaman $\mathfrak{A} \preccurlyeq \mathfrak{B}$ ancak ve ancak şu koşul doğruysa doğrudur: her $\varphi(x_1, \dots, x_n, y)$ formülü ve tüm $a_1, \dots, a_n \in A$ için, $\mathfrak{B} \models \exists y \, \varphi[a_1, \dots, a_n]$ ise bir $b \in A$ için $\mathfrak{B} \models \varphi[a_1, \dots, a_n, b]$ olur.
:::

@thm:lsk-tarski-vaught teoremindeki koşula **Tarski-Vaught testi** (Tarski-Vaught test) denir. @fig:lsk-tarski-vaught içindeki resim testi gösterir.

::: proof
$\mathfrak{A} \preccurlyeq \mathfrak{B}$ ve $\mathfrak{B} \models \exists y \, \varphi[\vec{a}]$ olsun. O zaman $\mathfrak{A} \models \exists y \, \varphi[\vec{a}]$ olur, yani bir $b \in A$ için $\mathfrak{A} \models \varphi[\vec{a}, b]$ olur. $\mathfrak{A} \preccurlyeq \mathfrak{B}$ olduğundan $\mathfrak{B} \models \varphi[\vec{a}, b]$ olur.

Tersine, test sağlansın. $\varphi$ içindeki bağlaçların ve niceleyicilerin sayısı üzerinde tümevarımla, $A$ içindeki tüm $\vec{a}$ için $\mathfrak{A} \models \varphi[\vec{a}]$ ancak ve ancak $\mathfrak{B} \models \varphi[\vec{a}]$ ise doğru olduğunu gösteririz. Atomik $\varphi$ için bu, @prop:fol-substructure-qf önermesidir. Bağlaç durumları, @def:fol-satisfaction tanımının maddelerinden ve tümevarım hipotezinden çıkar. $\varphi$, $\exists y \, \psi(\vec{x}, y)$ olsun. $\mathfrak{A} \models \varphi[\vec{a}]$ ise bir $b \in A$ için $\mathfrak{A} \models \psi[\vec{a}, b]$ olur. O zaman tümevarım hipotezi gereğince $\mathfrak{B} \models \psi[\vec{a}, b]$ ve dolayısıyla $\mathfrak{B} \models \varphi[\vec{a}]$ olur. $\mathfrak{B} \models \varphi[\vec{a}]$ ise test, $\mathfrak{B} \models \psi[\vec{a}, b]$ olacak biçimde bir $b \in A$ verir. Tümevarım hipotezi gereğince $\mathfrak{A} \models \psi[\vec{a}, b]$ olur, yani $\mathfrak{A} \models \varphi[\vec{a}]$ olur. $\varphi$, $\forall y \, \psi(\vec{x}, y)$ olsun. O zaman $\mathfrak{B} \models \varphi[\vec{a}]$ ancak ve ancak $\mathfrak{B} \models \exists y \, \neg \psi[\vec{a}]$ ise bozulur. Test $\neg \psi$ için uygulanırsa bu, ancak ve ancak bir $b \in A$ için $\mathfrak{B} \models \neg \psi[\vec{a}, b]$ ise doğrudur. Tümevarım hipotezi gereğince bu, ancak ve ancak bir $b \in A$ için $\mathfrak{A} \models \neg \psi[\vec{a}, b]$ ise, yani ancak ve ancak $\mathfrak{A} \models \varphi[\vec{a}]$ bozuluyorsa doğrudur.
:::

::: lean thm:lsk-tarski-vaught
:::

::: figure fig:lsk-tarski-vaught {fig=f2-lsk-tarski-vaught width=0.9}
Tarski-Vaught testi. $A$ evreni $B$'nin bir parçasıdır. $A$ içindeki $\vec{a}$ parametreleri için $\varphi(\vec{a}, y)$ formülünün tanıkları $B$ içindedir (noktalar). Test, bunlardan en az birinin, dolu nokta gibi, $A$ içinde olmasını ister. Bütün tanıklar $A$'nın dışındaysa, örneğin $\mathbb{N} \subseteq \mathbb{Z}$ için $0$ değerinde $\exists y \, (y < x)$ formülünde olduğu gibi, $\mathfrak{A}$ bir elemanter alt yapı değildir.
:::

::: example ex:lsk-q-in-r (Gerçek sayılar içinde rasyonel sayılar)
$\mathfrak{A} = (\mathbb{Q}, <)$ ve $\mathfrak{B} = (\mathbb{R}, <)$ olsun. Testle $\mathfrak{A} \preccurlyeq \mathfrak{B}$ olduğunu gösteririz. $a_1 < \dots < a_n$ rasyonel sayılar olsun ve bir $b$ gerçek sayısı için $\mathfrak{B} \models \varphi[a_1, \dots, a_n, b]$ olsun. $b$, $a_k$ sayılarından biriyse $\mathbb{Q}$ içindedir. Değilse $b$, $a_1, \dots, a_n$ sayılarının doğruyu böldüğü açık aralıklardan birindedir. Aynı aralıkta bir $q$ rasyonel sayısı seçin. $h \colon \mathbb{R} \to \mathbb{R}$, bu aralığın dışında birim fonksiyon olsun; aralık üzerinde ise $h$, $b$'nin her iki yanında doğrusal olsun, $h(b) = q$ olsun ve uç noktaları sabit bıraksın. İlk ve son aralıkta $h$, $b$'nin sınırsız yanında bir ötelemedir. O zaman $h$ artan ve birebir örten olduğundan $\mathfrak{B}$'den $\mathfrak{B}$'ye bir izomorfizmadır ve $h(a_k) = a_k$ olur. @thm:fol-isomorphism-invariance gereğince $\mathfrak{B} \models \varphi[a_1, \dots, a_n, q]$ olur. Böylece test, $q \in \mathbb{Q}$ tanığıyla sağlanır.
:::

## Elemanter gömmeler

::: definition def:lsk-elementary-embedding (Elemanter gömme)
$\mathfrak{A}$ ve $\mathfrak{B}$ birer $\mathcal{L}$-yapısı olsun. Bir $h \colon A \to B$ fonksiyonu, her $\varphi(x_1, \dots, x_n)$ formülü ve tüm $a_1, \dots, a_n \in A$ için şu koşulu sağlıyorsa, $h$'ye $\mathfrak{A}$'nın $\mathfrak{B}$ içine bir **elemanter gömme** (elementary embedding) denir:
$$ \mathfrak{A} \models \varphi[a_1, \dots, a_n] \quad \text{ancak ve ancak} \quad \mathfrak{B} \models \varphi[h(a_1), \dots, h(a_n)] . $$
:::

::: lean def:lsk-elementary-embedding
:::

Bir elemanter gömme birebirdir: tanımı $x_1 = x_2$ formülüne uygulayın. $c = x_1$, $f(x_1, \dots, x_n) = x_{n + 1}$ ve $R(x_1, \dots, x_n)$ atomik formülleriyle, $h[A]$ görüntüsünün $\mathfrak{B}$'nin bir alt yapısının evreni olduğu ve $h$'nin $\mathfrak{A}$'dan bu alt yapı üzerine bir izomorfizma olduğu çıkar. Görüntü, $\mathfrak{B}$'nin bir elemanter alt yapısıdır. Tersine, bir elemanter alt yapının içerme dönüşümü bir elemanter gömmedir, her izomorfizma da öyledir. Yani bir elemanter gömme, bir elemanter alt yapı üzerine bir izomorfizmadır. Ultrakuvvetler elemanter gömmeler verir.

::: proposition prop:lsk-diagonal (Köşegen gömme)
$\mathfrak{B}$ bir $\mathcal{L}$-yapısı ve $U$, $I$ üzerinde bir ultrafiltre olsun. $b$'yi, $b$ değerini alan sabit fonksiyonun sınıfına götüren $d \colon B \to B^I / U$ dönüşümü, $\mathfrak{B}$'nin $\mathfrak{B}^I / U$ içine bir elemanter gömmesidir.
:::

::: proof
$\varphi(x_1, \dots, x_n)$ bir formül, $b_1, \dots, b_n \in B$ olsun ve $\hat{b}_k$, $b_k$ değerini alan sabit fonksiyon olsun. Her $i$ sütununda yapı $\mathfrak{B}$ ve değerler $b_1, \dots, b_n$ olur. Bu yüzden $\| \varphi[\hat{b}_1, \dots, \hat{b}_n] \|$, $\mathfrak{B} \models \varphi[b_1, \dots, b_n]$ ise $I$, değilse $\emptyset$ olur. @thm:lsk-los gereğince $\mathfrak{B}^I / U \models \varphi[d(b_1), \dots, d(b_n)]$ ancak ve ancak $\mathfrak{B} \models \varphi[b_1, \dots, b_n]$ ise doğrudur.
:::

::: lean prop:lsk-diagonal
:::

@ex:lsk-ultrapower-n örneğinde $d(n)$, $\bar{n}$ teriminin değeridir. Bu yüzden sayı terimlerinin değerleri, $\mathfrak{M}$'nin $\mathfrak{N}$'ye izomorf bir elemanter alt yapısını oluşturur. Aynı biçimde, gerçek sayıların $\mathfrak{R}$ cismi, @sec:lsk-ultraproducts kısmındaki, sonsuz küçük $\varepsilon$ elemanını içeren ultrakuvvete elemanter olarak gömülür.

::: check chk:lsk-elementary
1. $(\mathbb{N}, <)$, $(\mathbb{Z}, <)$ ile elemanter denk midir? Cevabı gösteren bir cümle verin.
2. $\mathfrak{A} \subseteq \mathfrak{B}$ ve $\mathfrak{A} \preccurlyeq \mathfrak{B}$ olsun ve $A$ sonlu olsun. $A = B$ olduğunu gösterin. $A$'nın $a_1, \dots, a_n$ elemanlarında $\exists y \, (\neg y = x_1 \wedge \dots \wedge \neg y = x_n)$ formülünü kullanın.
3. @ex:lsk-q-in-r örneğinde $a_1 = 1$ ve $a_2 = 2$ iken $b = \sqrt{2}$ hangi aralıktadır? $h(\sqrt{2}) = \tfrac{3}{2}$ olan bir $h$ dönüşümü yazın.
:::
