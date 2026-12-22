---
title: Aşağı doğru Löwenheim-Skolem teoremi
source: content/F2-logic/08-compactness-lowenheim-skolem/05-lsk-downward.md
source_hash: "e6cd7337"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yapı büyük olabilir, ama sayılabilir bir dil onun hakkında yalnızca sayılabilir çoklukta şey söyleyebilir. Bu kısım bu sayımı bir teoreme çevirir: sayılabilir bir dil için her yapının sayılabilir bir elemanter alt yapısı vardır ve bu alt yapının verilen bir sayılabilir kümeyi içermesini isteyebiliriz. İspat küçük yapıyı, Bölüm 7'deki Henkin kurulumunun sabit eklemesi gibi, tanık ekleyerek kurar.

## Skolem fonksiyonları

::: definition def:lsk-skolem-function (Skolem fonksiyonu)
$\mathfrak{B}$ bir $\mathcal{L}$-yapısı ve $\varphi(x_1, \dots, x_n, y)$ bir formül olsun. Her $b_1, \dots, b_n \in B$ için şu koşulu sağlayan bir $f_{\varphi} \colon B^n \to B$ fonksiyonuna $\mathfrak{B}$ içinde $\varphi$ için bir **Skolem fonksiyonu** (Skolem function) denir: $\mathfrak{B} \models \exists y \, \varphi[b_1, \dots, b_n]$ ise $\mathfrak{B} \models \varphi[b_1, \dots, b_n, f_{\varphi}(b_1, \dots, b_n)]$.
:::

::: lean def:lsk-skolem-function
:::

$n = 0$ için bir Skolem fonksiyonu $B$'nin bir elemanıdır; varsa $\exists y \, \varphi$ cümlesi için bir tanıktır. Skolem fonksiyonları vardır: $\mathfrak{B} \models \exists y \, \varphi[\vec{b}]$ olan her $\vec{b}$ demeti için tanıkların kümesi boş değildir ve bu kümeden bir eleman seçeriz. Öbür demetler için $B$'den herhangi bir eleman seçeriz. Genel olarak tanıkları seçen bir kural yoktur, bu yüzden bu adım seçim aksiyomunu kullanır (@rem:card-axiom-of-choice). Bazı yapılarda bir kural vardır: $\mathfrak{N}$ içinde en küçük tanığı alabiliriz, @ex:lsk-q-in-r örneğinde de ispat rasyonel bir tanığı bir kuralla verdi.

## Teorem

::: theorem thm:lsk-downward (Aşağı doğru Löwenheim-Skolem teoremi)
$\mathcal{L}$ sayılabilir bir dil, $\mathfrak{B}$ bir $\mathcal{L}$-yapısı ve $X \subseteq B$ sayılabilir bir küme olsun. O zaman $\mathfrak{B}$'nin, $X \subseteq A$ olacak biçimde sayılabilir bir $\mathfrak{A}$ elemanter alt yapısı vardır.
:::

Bu teoreme aşağı doğru biçimiyle **Löwenheim-Skolem teoremi** (Löwenheim-Skolem theorem) ya da aşağı doğru Löwenheim-Skolem teoremi denir.

::: proof
$\mathcal{L}$'nin formülleri sayılabilir bir sembol kümesi üzerinde sonlu dizgilerdir, bu yüzden @lem:henk-formulas-countable lemmasındaki gibi sayılabilir çoklukta formül vardır. Her $\varphi(x_1, \dots, x_n, y)$ formülü için $\mathfrak{B}$ içinde bir $f_{\varphi}$ Skolem fonksiyonu seçin. İlk aşama boş olmasın diye bir $b_0 \in B$ elemanı seçin. $A_0 \subseteq A_1 \subseteq A_2 \subseteq \dots$ kümelerini şöyle tanımlayın:
$$ A_0 = X \cup \{ b_0 \}, \qquad A_{k + 1} = A_k \cup \{ f_{\varphi}(a_1, \dots, a_n) : \varphi \text{ bir formül}, \ a_1, \dots, a_n \in A_k \} , $$
ve $A = \bigcup_{k} A_k$ olsun. @fig:lsk-skolem-hull içindeki resim aşamaları gösterir.

Her $A_k$, $k$ üzerinde tümevarımla sayılabilirdir. $A_0$ sayılabilirdir. $A_k$ sayılabilirse her $A_k^n$ kümesi sayılabilirdir (@prop:card-product-countable) ve bir formülle $A_k^n$ içindeki bir demetten oluşan ikililer sayılabilir bir küme oluşturur. Böylece $A_{k + 1}$, sayılabilir kümelerin sayılabilir çoklukta görüntüsünün birleşimidir; @prop:card-countable-union ve @cor:card-image-countable gereğince sayılabilirdir. O zaman $A$ da @prop:card-countable-union gereğince sayılabilirdir. Bu adımlar sayılabilir kümelerin listelerini seçer; bu da, @rem:card-countable-choice açıklamasında anlatıldığı gibi, sayılabilir seçimi kullanır.

Sonra $A$, $\mathfrak{B}$'nin bir alt yapısının evrenidir. $f$ bir $n$-li fonksiyon sembolü ve $a_1, \dots, a_n \in A$ olsun. Aşamalar arttığı için bütün $a_i$ aynı $A_k$ aşamasında yer alır. $f(x_1, \dots, x_n) = y$ formülünün tek bir tanığı vardır, o da $f^{\mathfrak{B}}(a_1, \dots, a_n)$ elemanıdır; Skolem fonksiyonu bu elemanı verir ve eleman $A_{k + 1}$ içindedir. Aynı biçimde $c = y$ formülü $c^{\mathfrak{B}}$'yi $A_1$ içine koyar. Böylece $A$ sabitleri içerir, $\mathfrak{B}$'nin fonksiyonları altında kapalıdır ve boş değildir. $\mathfrak{A}$, $\mathfrak{B}$'nin evreni $A$ olan alt yapısı olsun.

Son olarak Tarski-Vaught testini uygularız (@thm:lsk-tarski-vaught). $a_1, \dots, a_n \in A$ ve $\mathfrak{B} \models \exists y \, \varphi[a_1, \dots, a_n]$ olsun. Bütün $a_i$ aynı $A_k$ aşamasında yer alır, bu yüzden $b = f_{\varphi}(a_1, \dots, a_n)$, $A_{k + 1} \subseteq A$ içindedir ve $\mathfrak{B} \models \varphi[a_1, \dots, a_n, b]$. Böylece $\mathfrak{A} \preccurlyeq \mathfrak{B}$ ve $X \subseteq A_0 \subseteq A$.
:::

::: lean thm:lsk-downward
:::

::: figure fig:lsk-skolem-hull {fig=f2-lsk-skolem-hull width=0.9}
Büyük $B$ evreninin içinde @thm:lsk-downward ispatının aşamaları. $A_0$ aşaması verilen sayılabilir kümeyi tutar. Her ok, bir Skolem fonksiyonunun bir aşamanın elemanlarındaki değeridir ve bir sonraki aşamaya düşer. Aşamaların birleşimi $A$ sayılabilirdir ve Tarski-Vaught testini geçer.
:::

Aynı ispat her büyüklükteki dil için işler. O zaman $A_0$, $X$'in büyüklüğündedir ya da ondan küçüktür ve her aşama, bir formül ile bir sonlu demetten oluşan her ikili için en çok bir eleman ekler. Bu sınırı, F3, Kümeler Teorisi'nin ispatladığı sonsuz kardinal aritmetiği verir.

::: remark rem:lsk-downward-general (Genel sınır)
$\mathfrak{B}$ bir $\mathcal{L}$-yapısı ve $X \subseteq B$ olsun. O zaman $\mathfrak{B}$'nin, $X \subseteq A$ olacak biçimde bir $\mathfrak{A}$ elemanter alt yapısı vardır ve $A$ kümesi; $X$, $\mathbb{N}$ ve $\mathcal{L}$'nin formüller kümesi arasından en büyüğünden daha büyük değildir. Sonsuz bir $X$ ve $X$'ten büyük olmayan bir dil için $|A| = |X|$ elde ederiz.
:::

## Gerçek sayılar cisminin sayılabilir bir parçası

::: example ex:lsk-countable-reals (Gerçek sayıların sayılabilir bir elemanter alt yapısı)
$\mathfrak{R} = (\mathbb{R}, 0, 1, +, -, \cdot, <)$ olsun. $X = \emptyset$ için @thm:lsk-downward gereğince sayılabilir bir $\mathfrak{A} \preccurlyeq \mathfrak{R}$ vardır. Böylece $\mathfrak{A}$, her pozitif elemanının bir karekökü olan ve derecesi tek sayı olan her polinomun bir kökü olan sıralı bir cisimdir. $\mathfrak{A}$ cismi $\mathbb{Q}$'yu içerir, çünkü $1$'i içerir ve $+$, $-$ ile, $\forall x \, (\neg x = 0 \to \exists y \, x \cdot y = 1)$ cümlesi gereğince de ters alma altında kapalıdır.

En küçük üst sınır özelliği $\mathfrak{A}$ içinde bozulur. $A$ sayılabilir ve $\mathbb{R}$ sayılamaz olduğundan (@ex:card-reals-uncountable), $r \notin A$ olan bir gerçek sayı vardır. $S = \{ a \in A : a < r \}$ olsun. $S$, $r$'nin altındaki rasyonelleri içerir ve $r$'nin üstündeki her rasyonel, $A$ içinde $S$ için bir üst sınırdır. $s \in A$ elemanının $S$'nin $A$ içindeki en küçük üst sınırı olduğunu varsayalım. O zaman $s \neq r$. $s < r$ ise $s < q < r$ olan bir $q$ rasyoneli $S$ içindedir ve $s$'den büyüktür. $s > r$ ise $r < q < s$ olan bir $q$ rasyoneli daha küçük bir üst sınırdır. İkisi de yanlıştır, bu yüzden $S$'nin $A$ içinde en küçük üst sınırı yoktur.
:::

Örnek, en küçük üst sınır özelliğinin bu dilde birinci mertebeden cümlelerin bir kümesiyle ifade edilemediğini gösterir. Bu özellik evrenin bütün alt kümelerinden söz eder, birinci mertebeden bir formül ise yalnızca elemanlar üzerinde niceleme yapar. @sec:lsk-limits kısmında bu noktaya döneceğiz.

## Skolem paradoksu

$T$, F3, Kümeler Teorisi'nin belirttiği biçimde $\{ \in \}$ dilindeki küme teorisi aksiyomları olsun ve $T$'nin tutarlı olduğunu varsayalım. @thm:henk-model-existence gereğince $T$'nin bir modeli vardır ve @thm:lsk-downward gereğince sayılabilir bir $\mathfrak{M}$ modeli vardır. Küme teorisinde $\mathbb{N}$'nin bütün alt kümelerinin kümesinin sayılamaz olduğu ispatlanır. Böylece $\mathfrak{M}$'nin “$x$ sayılamazdır” formülünü sağlayan bir $m$ elemanı vardır ama $M$'nin $e \in^{\mathfrak{M}} m$ olan $e$ elemanları yalnızca sayılabilir çokluktadır. Buna *Skolem paradoksu* denir.

Bu bir çelişki değildir. “$x$ sayılamazdır” formülü, $M$'nin hiçbir elemanının, $\mathfrak{M}$'nin doğal sayılarından $x$'in üyelerine giden birebir örten bir fonksiyon olmadığını söyler. Böyle bir fonksiyon $\mathfrak{M}$'nin dışında vardır ama $M$'nin bir elemanı değildir. Böylece $\mathfrak{M}$ içindeki “sayılabilir” ve “sayılamaz” sözcükleri, $\mathfrak{M}$'nin içerdiği fonksiyonlardan söz eder ve bunlar bütün fonksiyonlardan daha az olabilir.

::: check chk:lsk-downward
1. @thm:lsk-downward ispatında $a_1, \dots, a_n \in A$ elemanlarının hepsi neden aynı $A_k$ aşamasında yer alır?
2. $\mathfrak{B} = (\mathbb{R}, <)$ ve $X = \{ \sqrt{2} \}$ olsun. $\mathfrak{B}$'nin $X$'i içeren sayılabilir bir elemanter alt yapısını betimleyin. @ex:lsk-q-in-r örneğini kullanın.
3. $(\mathbb{N}, <)$'nin bütün elemanter alt yapılarını bulun. $\forall z \, \neg (z < y)$ ve $x < y \wedge \forall z \, \neg (x < z \wedge z < y)$ formülleri için Tarski-Vaught testini kullanın.
:::
