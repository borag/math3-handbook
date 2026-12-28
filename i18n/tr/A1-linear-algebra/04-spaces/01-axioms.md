---
title: Aksiyomlar
source: content/A1-linear-algebra/04-spaces/01-axioms.md
source_hash: "f5eebbd7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'de $\mathbb{R}^n$ içindeki vektörleri topladık, sayılarla çarptık ve bu iki işlem için sekiz kural ispatladık (@prop:vector-arithmetic). $\mathbb{R}^n$ içindeki toplamlar ve katlar hakkındaki sonraki her ispat bu kuralları kullandı ve sayı listeleri hakkında başka hiçbir şey kullanmadı. Bu yüzden ispatlar, toplayabildiğimiz ve sayılarla çarpabildiğimiz her tür nesne için işe yarar, yeter ki sekiz kural geçerli olsun. Bu kısım kuralları bir tanıma dönüştürür.

::: definition def:vector-space (Vektör uzayı)
**Vektör uzayı** (vector space), iki işlemi ve iki seçimi olan bir $V$ kümesidir:

- $V$ içindeki her $\mathbf{u}$ ve $\mathbf{v}$ için $V$ içinde bir $\mathbf{u} + \mathbf{v}$ vektörü veren bir toplama;
- her $c$ gerçek sayısı ve $V$ içindeki her $\mathbf{v}$ için $V$ içinde bir $c\mathbf{v}$ vektörü veren bir skaler çarpma;
- $V$ içinde bir $\mathbf{0}$ vektörü, yani sıfır vektörü;
- $V$ içindeki her $\mathbf{v}$ için $V$ içinde bir $-\mathbf{v}$ vektörü, yani $\mathbf{v}$'nin negatifi;

öyle ki $V$ içindeki her $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$ ve her $c$, $d$ gerçek sayısı için:

1. $\mathbf{u} + \mathbf{v} = \mathbf{v} + \mathbf{u}$;
2. $(\mathbf{u} + \mathbf{v}) + \mathbf{w} = \mathbf{u} + (\mathbf{v} + \mathbf{w})$;
3. $\mathbf{v} + \mathbf{0} = \mathbf{v}$;
4. $\mathbf{v} + (-\mathbf{v}) = \mathbf{0}$;
5. $1\mathbf{v} = \mathbf{v}$;
6. $(cd)\mathbf{v} = c(d\mathbf{v})$;
7. $c(\mathbf{u} + \mathbf{v}) = c\mathbf{u} + c\mathbf{v}$;
8. $(c + d)\mathbf{v} = c\mathbf{v} + d\mathbf{v}$.

$V$ içindeki elemanlara vektör, gerçek sayılara skaler denir. Tam olarak söylemek gerekirse $V$ bir gerçek vektör uzayıdır; @sec:other-fields kısmında skalerler başka sayı sistemlerinden alınır.
:::

Sekiz kural, bir vektör uzayının aksiyomlarıdır. Bunlar, @prop:vector-arithmetic içindeki kurallardır ve aynı sıradadır. Dolayısıyla Bölüm 1'deki işlemlerle $\mathbb{R}^n$ bir vektör uzayıdır. Bu önerme artık tanımın bir örneğidir. Sonraki kısım çok daha fazla örnek verir ve her birinde iş, sekiz kuralı kontrol etmektir.

Tanımın ilk iki satırı iki koşulu daha gizler. $V$ içindeki iki vektörün toplamı $V$ içinde olmalıdır, her kat da öyle. $V$'nin toplama ve skaler çarpma altında kapalı olduğunu söyleriz. Bu koşullar, sekiz kuraldan daha sık bozulur. $\mathbb{R}^2$ ya da $\mathbb{R}^3$ içindeki olağan işlemlerle vektör uzayı olmayan üç kümeye bakın.

::: example ex:not-spaces (Vektör uzayı olmayan üç küme)
1. $\mathbb{R}^3$ içindeki $z = 1$ düzlemi. $(0, 0, 1) + (0, 0, 1) = (0, 0, 2)$ toplamı düzlemde değildir, bu yüzden düzlem toplama altında kapalı değildir.
2. $\mathbb{R}^2$ içindeki, elemanları tam sayı olan vektörler. Bunlardan ikisinin toplamının elemanları tam sayıdır ama $\tfrac12 (1, 0)$ vektörününkiler değildir. Küme skaler çarpma altında kapalı değildir.
3. Olağan toplama ve yeni bir $c \odot (x, y) = (cx, 0)$ çarpmasıyla $\mathbb{R}^2$ kümesi. İki işlem de $\mathbb{R}^2$ içinde kalır ve 1 ile 4 arasındaki ve 6 ile 8 arasındaki kuralların geçerli olduğunu kontrol edebilirsiniz. 5. kural bozulur: $1 \odot (1, 1) = (1, 0)$ ve bu $(1, 1)$ değildir.
:::

Üçüncü küme, 5. kuralın gerekli olduğunu gösterir. Çarpmanın bilgiyi yok etmesini engelleyen tek kural odur.

## İlk sonuçlar

$\mathbb{R}^n$ içinde $0\mathbf{v} = \mathbf{0}$ ve $(-1)\mathbf{v} = -\mathbf{v}$ eşitlikleri açıktır, çünkü bunları eleman eleman hesaplayabiliriz. Genel bir vektör uzayında vektörler hakkında sekiz kuraldan başka hiçbir şey bilmeyiz, bu yüzden böyle olguları kurallardan ispatlamamız gerekir. Aşağıdaki ispatların her adımı, kullandığı kuralı belirtir.

::: proposition prop:zero-unique (Tek sıfır ve tek negatif)
$V$ bir vektör uzayı olsun.

1. $V$ içindeki bir $\mathbf{z}$ vektörü, $V$ içindeki her $\mathbf{v}$ için $\mathbf{v} + \mathbf{z} = \mathbf{v}$ eşitliğini sağlıyorsa $\mathbf{z} = \mathbf{0}$ olur.
2. $\mathbf{v} + \mathbf{w} = \mathbf{0}$ ise $\mathbf{w} = -\mathbf{v}$ olur.
:::

::: proof
1\. madde için $\mathbf{z}$ üzerindeki koşulda $\mathbf{v} = \mathbf{0}$ alın: bu $\mathbf{0} + \mathbf{z} = \mathbf{0}$ verir. O zaman
$$ \mathbf{z} \overset{3}{=} \mathbf{z} + \mathbf{0} \overset{1}{=} \mathbf{0} + \mathbf{z} = \mathbf{0} , $$
burada her işaretin üstündeki sayı, kullandığımız kuraldır. 2. madde için,
$$ \mathbf{w} \overset{3}{=} \mathbf{w} + \mathbf{0} \overset{4}{=} \mathbf{w} + (\mathbf{v} + (-\mathbf{v})) \overset{2}{=} (\mathbf{w} + \mathbf{v}) + (-\mathbf{v}) \overset{1}{=} (\mathbf{v} + \mathbf{w}) + (-\mathbf{v}) = \mathbf{0} + (-\mathbf{v}) \overset{1}{=} -\mathbf{v} + \mathbf{0} \overset{3}{=} -\mathbf{v} . $$
:::

::: lean prop:zero-unique
:::

Demek ki sıfır vektörünü ve negatifleri toplama belirler. Bir vektör uzayının iki sıfırı olamaz ve bir vektörün iki negatifi olamaz. 2. madde negatifi tanımanın bir yolunu verir: $\mathbf{v}$ ile toplandığında $\mathbf{0}$ veren her vektör $-\mathbf{v}$'dir. $\mathbf{u} + (-\mathbf{v})$ yerine $\mathbf{u} - \mathbf{v}$ yazarız.

Skalerler için bir olgu daha işe yarar. Bir $\mathbf{u}$ vektörü için $\mathbf{u} + \mathbf{u} = \mathbf{u}$ ise $\mathbf{u} = \mathbf{0}$ olur. Gerçekten, iki tarafın sağına $-\mathbf{u}$ ekleyin ve 2, 4 ve 3. kuralları kullanın:
$$ \mathbf{u} \overset{3}{=} \mathbf{u} + \mathbf{0} \overset{4}{=} \mathbf{u} + (\mathbf{u} + (-\mathbf{u})) \overset{2}{=} (\mathbf{u} + \mathbf{u}) + (-\mathbf{u}) = \mathbf{u} + (-\mathbf{u}) \overset{4}{=} \mathbf{0} . $$ {#eq:self-sum}

::: proposition prop:scalar-rules (Sıfır ve eksi bir)
$V$ bir vektör uzayı, $\mathbf{v}$ de $V$ içinde bir vektör ve $c$ bir gerçek sayı olsun. O zaman
$$ 0\mathbf{v} = \mathbf{0}, \qquad c\mathbf{0} = \mathbf{0}, \qquad (-1)\mathbf{v} = -\mathbf{v} . $$
:::

::: proof
8\. kurala göre $0\mathbf{v} = (0 + 0)\mathbf{v} = 0\mathbf{v} + 0\mathbf{v}$, bu yüzden @eq:self-sum ile $0\mathbf{v} = \mathbf{0}$ olur. 3 ve 7. kurallara göre $c\mathbf{0} = c(\mathbf{0} + \mathbf{0}) = c\mathbf{0} + c\mathbf{0}$, bu yüzden yine @eq:self-sum ile $c\mathbf{0} = \mathbf{0}$ olur. Son olarak,
$$ \mathbf{v} + (-1)\mathbf{v} \overset{5}{=} 1\mathbf{v} + (-1)\mathbf{v} \overset{8}{=} (1 + (-1))\mathbf{v} = 0\mathbf{v} = \mathbf{0} , $$
bu yüzden @prop:zero-unique önermesinin 2. maddesiyle $(-1)\mathbf{v} = -\mathbf{v}$ olur.
:::

::: lean prop:scalar-rules
:::

$(-1)\mathbf{v} = -\mathbf{v}$ ispatı, 5. kuralın ilk kez kullanıldığı yerdir. 5. kuralın bozulduğu @ex:not-spaces içindeki üçüncü kümede $(-1) \odot (1, 1) = (-1, 0)$ olur ve bu, negatif olan $(-1, -1)$ değildir.

Bu kitabın Lean kütüphanesi tanımı, iki işlemi, iki seçimi ve sekiz kuralı metindeki sırayla içeren bir yapı olarak yazar. İki önermeyi sekiz kuraldan ve başka hiçbir şeyden yararlanmadan ispatlar. Sonra sekiz kuralın, Mathlib anlamında $\mathbb{R}$ üzerinde bir modül verdiğini ve böyle her modülün sekiz kurala uyduğunu gösterir. Bu bölümden sonra kütüphane, aynı içeriğe ve geniş bir sonuç kütüphanesine sahip olan Mathlib biçimini kullanır.

::: lean def:vector-space
:::

::: pitfall pit:zero-of-space
Bir vektör uzayının sıfır vektörü, 3. kuraldaki $\mathbf{0}$ vektörüdür ve 0 sayısına benzemesi gerekmez. @sec:examples kısmındaki fonksiyonlar uzayında sıfır vektörü, her noktada değeri 0 olan fonksiyondur. @exr:axioms-check içinde sıfır vektörü 1 sayısı olan bir vektör uzayı vardır. Sıfır vektörünü adından değil, 3. kuraldan bulun.
:::

::: pitfall pit:exact-degree
Derecesi tam olarak 2 olan polinomlar, olağan işlemlerle bir vektör uzayı oluşturmaz. $(x^2 + x) + (-x^2) = x$ toplamının derecesi 1'dir, bu yüzden küme toplama altında kapalı değildir ve sıfır polinomunu da içermez. Derecesi en çok 2 olan polinomlar ise @sec:examples kısmında gösterildiği gibi bir vektör uzayı oluşturur.
:::

::: check chk:axioms
1. $\mathbb{R}^2$ içindeki $y = 2x$ doğrusu toplama ve skaler çarpma altında kapalı mıdır? $y = 2x + 1$ doğrusu kapalı mıdır?
2. Sekiz kuraldan $-(-\mathbf{v}) = \mathbf{v}$ olduğunu ispatlayın. @prop:zero-unique önermesinin hangi maddesini kullanıyorsunuz?
3. $\mathbb{R}^2$ içinde olağan skaler çarpmayı koruyun ve yeni bir toplama tanımlayın: $(x, y) \oplus (x', y') = (x + x', 0)$. Sekiz kuraldan hangileri bozulur?
:::
