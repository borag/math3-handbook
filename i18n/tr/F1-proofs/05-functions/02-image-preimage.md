---
title: Görüntü ve ters görüntü
source: content/F1-proofs/05-functions/02-image-preimage.md
source_hash: "a8a3ccc1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fonksiyon elemanları elemanlara gönderir. Kümeleri de kümelere gönderir: $f$'yi tanım kümesinin bir alt kümesindeki her elemana uygulayabilir ve değerleri toplayabiliriz. Geriye de gidebiliriz: değer kümesinin bir alt kümesinden, tanım kümesinde o alt kümeye düşen elemanlara geçeriz. Bu kısım iki işlemi tanımlıyor ve bunların kümelerin hangi yasalarını koruduğunu buluyor.

## Bir kümenin görüntüsü

::: definition def:fun-image (Görüntü)
$f \colon A \to B$ olsun ve $S \subseteq A$ olsun. Şu kümeye $S$'nin $f$ altındaki **görüntü**sü (image) denir:
$$ f(S) = \{f(s) \mid s \in S\} = \{b \in B \mid b = f(s) \text{, şu elemanlardan biri için: } s \in S\} . $$
:::

::: lean def:fun-image
:::

Yani @def:fun-range tanımındaki görüntü kümesi, bütün tanım kümesinin görüntüsü $f(A)$'dır. Sözle, $b \in f(S)$ demek, $S$'nin bir elemanının $b$'ye gittiği demektir. $b \in f(S)$ olduğunu ispatlamak için böyle bir eleman gösterirsiniz.

::: example ex:fun-image-square (Kare alma altında görüntüler)
$f \colon \mathbb{R} \to \mathbb{R}$, $f(x) = x^2$ olsun.

1. $f(\{-1, 1, 2\}) = \{1, 4\}$. $-1$ ve $1$ elemanları aynı değeri verir ve görüntü onu bir kez yazar.
2. $f([-1, 2]) = [0, 4]$. $-1 \leq x \leq 2$ olan her $x^2$ değeri $[0, 4]$ içindedir. Tersine, her $y \in [0, 4]$ için $y = f(\sqrt{y})$ olur ve $\sqrt{y} \in [0, 2] \subseteq [-1, 2]$ olur.
3. $f([1, 3]) = [1, 9]$ olur, ama $f([-3, -1] \cup [1, 3])$ de $[1, 9]$ olur.
:::

Madde 2, @fig:image-preimage içindeki resmin sol panelidir. Bir aralığın görüntüsü, tahmin edebileceğiniz uçlara sahip olmak zorunda değildir: $[-1, 2]$ aralığının uçları $1$ ve $4$'e gider, ama görüntü, $x = 0$ noktasındaki değer olan 0'dan başlar.

## Bir kümenin ters görüntüsü

::: definition def:preimage (Ters görüntü)
$f \colon A \to B$ olsun ve $T \subseteq B$ olsun. Şu kümeye $T$'nin $f$ altındaki **ters görüntü**sü (preimage) denir:
$$ f^{-1}(T) = \{a \in A \mid f(a) \in T\} . $$
:::

::: lean def:preimage
:::

Sözle, $a \in f^{-1}(T)$ demek $f(a) \in T$ demektir. Ters görüntülerle çalışmak için gereken tek şey bu satırdır. $a$ ve $f^{-1}(T)$ hakkındaki bir önermeyi, $f(a)$ ve $T$ hakkındaki bir önermeye çevirir.

::: example ex:fun-preimage-square (Kare alma altında ters görüntüler)
Yine $\mathbb{R}$ üzerinde $f(x) = x^2$ olsun.

1. $f^{-1}(\{4\}) = \{-2, 2\}$ ve $f^{-1}(\{0\}) = \{0\}$.
2. $f^{-1}(\{-1\}) = \varnothing$, çünkü hiçbir gerçek sayının karesi negatif değildir.
3. $f^{-1}([1, 4]) = [-2, -1] \cup [1, 2]$, çünkü $1 \leq x^2 \leq 4$ ancak ve ancak $1 \leq \lvert x \rvert \leq 2$ olduğunda doğrudur.
:::

@fig:image-preimage içindeki resim iki işlemi yan yana gösteriyor. Görüntü, yatay eksenden eğriye çıkar ve oradan düşey eksene geçer. Ters görüntü ters yöne gider.

::: figure fig:image-preimage {fig=f1-image-preimage width=0.95}
$f(x) = x^2$ fonksiyonu. (a) $x$-ekseni üzerindeki $[-1, 2]$ aralığının görüntüsü, $y$-ekseni üzerindeki $[0, 4]$ aralığıdır. (b) $y$-ekseni üzerindeki $[1, 4]$ aralığının ters görüntüsü, $x$-ekseninin iki aralığından oluşur.
:::

::: pitfall pit:fun-preimage-notation
$f^{-1}(T)$ simgesi, $f$'nin bir ters fonksiyonu olduğunu söylemez. Kare alma fonksiyonunun $\mathbb{R}$ üzerinde tersi yoktur, çünkü $-2$ ve $2$'nin karesi aynıdır, ama $\mathbb{R}$'nin her alt kümesinin bir ters görüntüsü vardır. $f^{-1}(T)$ simgesini tek bir simge olarak okuyun: “$f$'nin $T$ içine gönderdiği elemanların kümesi”. Parantez içindeki nesne bir kümedir, bir eleman değil. $f$'nin tersi olduğunda iki okumanın aynı kümeyi verdiği @sec:inverse-functions kısmında gösteriliyor.
:::

## Ters görüntüler kümelerin işlemlerini korur

Ters görüntüler, görüntülerden daha iyi davranır. Nedeni “$a \in f^{-1}(T)$ demek $f(a) \in T$ demektir” satırıdır: $f(a)$ hakkındaki bir önermedeki her “ve”, “veya” ve “değil” sözcüğünü, $a$ hakkındaki bir önermeye aynı sözcük olarak taşır.

::: proposition prop:preimage-laws (Ters görüntülerin yasaları)
$f \colon A \to B$ olsun ve $T$ ile $U$, $B$'nin alt kümeleri olsun. O zaman

1. $f^{-1}(T \cup U) = f^{-1}(T) \cup f^{-1}(U)$;
2. $f^{-1}(T \cap U) = f^{-1}(T) \cap f^{-1}(U)$;
3. $f^{-1}(B \setminus T) = A \setminus f^{-1}(T)$;
4. $T \subseteq U$ ise $f^{-1}(T) \subseteq f^{-1}(U)$.
:::

::: proof
Madde 1'i, @sec:set-algebra kısmındaki gibi, iki yönlü koşullu önermelerden oluşan bir zincirle ispatlarız. Her $a \in A$ için
$$ \begin{aligned} a \in f^{-1}(T \cup U) &\iff f(a) \in T \cup U \iff f(a) \in T \text{ veya } f(a) \in U \\ &\iff a \in f^{-1}(T) \text{ veya } a \in f^{-1}(U) . \end{aligned} $$
Son önerme $a \in f^{-1}(T) \cup f^{-1}(U)$ der. Demek ki iki kümenin elemanları aynıdır. Madde 2, “veya” yerine “ve” konarak aynı biçimde ispatlanır. Madde 3 için $a \in f^{-1}(B \setminus T)$ demek $f(a) \notin T$ demektir, bu da $a \notin f^{-1}(T)$ demektir. Madde 4 için $a \in f^{-1}(T)$ olsun. O zaman $f(a) \in T \subseteq U$ olur, dolayısıyla $a \in f^{-1}(U)$ olur.
:::

::: lean prop:preimage-laws
:::

Aynı ispat, kümelerin bütün bir ailesi için de işler: $\bigcup_{i} T_i$ kümesinin ters görüntüsü $\bigcup_{i} f^{-1}(T_i)$ kümesidir ve aynısı kesişimler için de geçerlidir (@exr:fun-preimage-operations).

## Görüntüler kesişimleri korumaz

Görüntüler, aynı argümanla birleşimleri korur: $f(S \cup S') = f(S) \cup f(S')$. Ama kesişimleri korumazlar.

::: example ex:fun-image-intersection (Bir kesişimin görüntüsü)
$\mathbb{R}$ üzerinde $f(x) = x^2$, $S = \{-1\}$ ve $S' = \{1\}$ olsun. O zaman $S \cap S' = \varnothing$ olur, dolayısıyla $f(S \cap S') = \varnothing$ olur. Ama $f(S) = f(S') = \{1\}$ olur, dolayısıyla $f(S) \cap f(S') = \{1\}$ olur.
:::

Sorun, değerleri aynı olan iki elemandan çıkar. Genel olarak yalnızca bir kapsama geçerlidir: $f(S \cap S') \subseteq f(S) \cap f(S')$. Eşitliğin bütün $S$ ve $S'$ kümeleri için geçerli olmasının, $f$'nin @sec:injective-surjective kısmındaki anlamda birebir olmasına denk olduğu @exr:fun-image-intersection alıştırmasında gösteriliyor.

## Gidip gelmek

Önce ters görüntü, sonra görüntü alırsak, ya da tersini yaparsak ne olur?

::: proposition prop:fun-image-preimage (Bir ters görüntünün görüntüsü, bir görüntünün ters görüntüsü)
$f \colon A \to B$, $S \subseteq A$ ve $T \subseteq B$ olsun. O zaman
$$ f(f^{-1}(T)) \subseteq T \qquad\text{ve}\qquad S \subseteq f^{-1}(f(S)) . $$
:::

::: proof
$b \in f(f^{-1}(T))$ olsun. O zaman bir $a \in f^{-1}(T)$ için $b = f(a)$ olur. Bu, $f(a) \in T$ demektir, dolayısıyla $b \in T$ olur. İkinci kapsama için $s \in S$ olsun. O zaman $f(s) \in f(S)$ olur, bu da $s \in f^{-1}(f(S))$ demektir.
:::

::: lean prop:fun-image-preimage
:::

İki kapsama da öz olabilir. $\mathbb{R}$ üzerinde $f(x) = x^2$ için $T = [-1, 1]$ alın. O zaman $f^{-1}(T) = [-1, 1]$ olur ve $f(f^{-1}(T)) = [0, 1] \neq T$ olur: $T$'nin negatif kısmı görüntü kümesinde değildir. $S = [0, 1]$ alın. O zaman $f(S) = [0, 1]$ olur ve $f^{-1}(f(S)) = [-1, 1] \neq S$ olur: ters görüntü, aynı kareleri veren negatif sayıları da geri getirir.

::: check chk:fun-images
1. $f \colon \{1, 2, 3, 4\} \to \{a, b, c\}$ fonksiyonu için $f(1) = a$, $f(2) = b$, $f(3) = a$ ve $f(4) = a$ olsun. $f(\{1, 2\})$, $f^{-1}(\{a\})$, $f^{-1}(\{c\})$ ve $f^{-1}(\{b, c\})$ kümelerini bulun.
2. $\mathbb{R}$ üzerinde $g(x) = 2x + 1$ için $g([0, 1])$ ve $g^{-1}([0, 1])$ kümelerini bulun.
3. Her $f \colon A \to B$ fonksiyonu için $f^{-1}(B) = A$ olduğunu ispatlayın.
:::
