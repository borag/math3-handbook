---
title: Uzunluk, açı ve iç çarpım
source: content/A1-linear-algebra/01-vectors/04-dot-length-angle.md
source_hash: "2648dc5b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$(3, 4)$ okunun uzunluğu nedir? Bu ok, dik kenarları 3 ve 4 olan bir dik üçgenin en uzun kenarıdır, bu yüzden Pisagor teoremine göre uzunluğu $\sqrt{3^2 + 4^2} = 5$ olur. Uzayda teoremi iki kez kullanırız. @fig:arrow-in-space içindeki $\mathbf{a} = (1, 2, 2)$ oku, ayrıtları 1, 2 ve 2 olan bir kutunun köşegenidir. Kutunun tabanındaki köşegenin karesi $1^2 + 2^2 = 5$ olur ve bu köşegen dikey ayrıtla dik açıyla buluşur. Böylece $\mathbf{a}$ vektörünün uzunluğu $\sqrt{5 + 2^2} = 3$ olur.

::: figure fig:arrow-in-space {fig=a1-arrow-in-space width=0.6}
$\mathbf{a} = (1, 2, 2)$ oku, ayrıtları 1, 2 ve 2 olan bir kutunun köşegenidir. Kesikli çizgiler, kutunun kenarları 1 ve 2 olan bir dikdörtgen biçimindeki tabanını, tabanın köşegenini ve $\mathbf{a}$'nın ucuna kadar çıkan 2 uzunluğundaki düşey ayrıtı gösterir. Pisagor teoremini iki kez kullanmak uzunluğunu 3 olarak verir.
:::

Her durumda uzunluğun karesi, elemanların karelerinin toplamıdır. Bu toplam, iki vektörün, bu kısmın konusu olan çarpımının $\mathbf{u} = \mathbf{v}$ durumudur.

::: definition def:dot-product (İç çarpım)
$\mathbf{u} = (u_1, \dots, u_n)$ ve $\mathbf{v} = (v_1, \dots, v_n)$, $\mathbb{R}^n$ içinde vektörler olsun. Bunların **iç çarpım**ı (dot product) şu sayıdır:
$$ \mathbf{u} \cdot \mathbf{v} = u_1 v_1 + u_2 v_2 + \dots + u_n v_n . $$
:::

::: lean def:dot-product
:::

$\mathbf{u} = (2, 1)$ ve $\mathbf{v} = (1, 3)$ için $\mathbf{u} \cdot \mathbf{v} = 2 + 3 = 5$ buluruz. $(1, 2, 2)$ ve $(2, 1, 2)$ için $2 + 2 + 4 = 8$ buluruz. İki vektörün iç çarpımı bir sayıdır, vektör değildir.

::: proposition prop:dot-product-rules (İç çarpımın kuralları)
$\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$, $\mathbb{R}^n$ içinde vektörler ve $c$ bir gerçek sayı olsun. O zaman:

1. $\mathbf{u} \cdot \mathbf{v} = \mathbf{v} \cdot \mathbf{u}$;
2. $(\mathbf{u} + \mathbf{v}) \cdot \mathbf{w} = \mathbf{u} \cdot \mathbf{w} + \mathbf{v} \cdot \mathbf{w}$ ve $(c\mathbf{u}) \cdot \mathbf{v} = c(\mathbf{u} \cdot \mathbf{v})$;
3. $\mathbf{v} \cdot \mathbf{v} \geq 0$ olur ve ancak ve ancak $\mathbf{v} = \mathbf{0}$ ise $\mathbf{v} \cdot \mathbf{v} = 0$ olur.
:::

::: proof
1\. kural, her $i$ için $u_i v_i = v_i u_i$ olduğu için doğrudur. 2. kural için $(\mathbf{u} + \mathbf{v}) \cdot \mathbf{w} = \sum_i (u_i + v_i) w_i = \sum_i u_i w_i + \sum_i v_i w_i$ ve $(c\mathbf{u}) \cdot \mathbf{v} = \sum_i c u_i v_i = c \sum_i u_i v_i$ olur. 3. kural için $\mathbf{v} \cdot \mathbf{v} = v_1^2 + \dots + v_n^2$ bir kareler toplamıdır, bu yüzden en az 0'dır. Hepsi en az 0 olan sayıların toplamı ancak her biri 0 olduğunda 0 olur ve $v_i^2 = 0$ ancak $v_i = 0$ olduğunda doğrudur. Böylece ancak ve ancak $\mathbf{v}$ vektörünün her elemanı 0 ise $\mathbf{v} \cdot \mathbf{v} = 0$ olur.
:::

::: lean prop:dot-product-rules
:::

1\. ve 2. kurallara göre iç çarpım, iki yerinin her birinde doğrusaldır. Özellikle, her $\mathbf{u}$ ve $\mathbf{v}$ vektörü için
$$ (\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} + \mathbf{v}) = \mathbf{u} \cdot \mathbf{u} + 2\, \mathbf{u} \cdot \mathbf{v} + \mathbf{v} \cdot \mathbf{v} , $$ {#eq:expand-square}
olur. Bu, sayılar için $(a + b)^2 = a^2 + 2ab + b^2$ örüntüsünün aynısıdır.

## Uzunluk

::: definition def:length (Uzunluk)
$\mathbb{R}^n$ içindeki bir $\mathbf{v}$ vektörünün **uzunluk**u (length), $\lVert \mathbf{v} \rVert = \sqrt{\mathbf{v} \cdot \mathbf{v}} = \sqrt{v_1^2 + \dots + v_n^2}$ sayısıdır. Uzunluğu 1 olan bir vektöre **birim vektör** (unit vector) denir.
:::

::: lean def:length
:::

$\mathbf{v} \cdot \mathbf{v} \geq 0$ olduğu için karekök vardır. $\mathbb{R}^2$ ve $\mathbb{R}^3$ içinde uzunluk, bu kısmın başındaki hesaba göre okun uzunluğudur. $\mathbb{R}^n$ içinde ölçülecek bir ok yoktur ve sözcüğün anlamını tanım verir.

::: proposition prop:length-rules (Uzunluğun kuralları)
$\mathbf{v}$, $\mathbb{R}^n$ içinde bir vektör ve $c$ bir gerçek sayı olsun. O zaman $\lVert c\mathbf{v} \rVert = |c| \, \lVert \mathbf{v} \rVert$ olur ve ancak ve ancak $\mathbf{v} = \mathbf{0}$ ise $\lVert \mathbf{v} \rVert = 0$ olur.
:::

::: proof
@prop:dot-product-rules gereğince $(c\mathbf{v}) \cdot (c\mathbf{v}) = c^2 (\mathbf{v} \cdot \mathbf{v})$ olur. Karekök alın: $\sqrt{c^2} = |c|$ olduğu için $\lVert c\mathbf{v} \rVert = |c| \, \lVert \mathbf{v} \rVert$ bulunur. İkinci iddia, @prop:dot-product-rules içindeki 3. kuraldır, çünkü ancak ve ancak $x = 0$ ise $\sqrt{x} = 0$ olur.
:::

::: lean prop:length-rules
:::

$\mathbf{v} \neq \mathbf{0}$ ise, $c = 1 / \lVert \mathbf{v} \rVert$ ile birinci kurala göre $\mathbf{v} / \lVert \mathbf{v} \rVert$, $\mathbf{v}$ yönünde bir birim vektördür. $\mathbf{v} = (3, 4)$ için bu vektör $(\tfrac35, \tfrac45)$ olur. @sec:linear-combinations kısmındaki standart birim vektörler $\mathbf{e}_i$ birim vektörlerdir.

## Ortogonal vektörler ve gölge

::: definition def:orthogonal (Ortogonal vektörler)
$\mathbb{R}^n$ içindeki iki $\mathbf{u}$ ve $\mathbf{v}$ vektörü, $\mathbf{u} \cdot \mathbf{v} = 0$ olduğunda **ortogonal** (orthogonal) olur.
:::

::: lean def:orthogonal
:::

Sözcük “birbirine dik” demektir ve sıradaki önerme tanımın bu resme neden uyduğunu gösterir: ortogonal vektörler için Pisagor teoremi geçerlidir.

::: proposition prop:pythagoras (Vektörler için Pisagor teoremi)
$\mathbf{u}$ ve $\mathbf{v}$, $\mathbb{R}^n$ içinde ortogonal vektörler olsun. O zaman $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2$ olur.
:::

::: proof
@eq:expand-square gereğince $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + 2\, \mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2$ olur ve ortadaki terim 0'dır.
:::

::: lean prop:pythagoras
:::

Sıfır vektörü her vektöre ortogonaldir. $(2, 1)$ ve $(-1, 2)$ vektörleri ortogonaldir, çünkü $-2 + 2 = 0$. $(1, 1, 0)$ ve $(1, -1, 5)$ vektörleri de öyledir.

Şimdi ortogonal olmayan iki vektör alın: @fig:dot-shadow içindeki gibi $\mathbf{u} = (4, 2)$ ve $\mathbf{v} = (1, 3)$. $\mathbf{u}$ vektörünün doğrusu üzerine tam yukarıdan bir ışık tutun. $\mathbf{v}$ vektörünün gölgesi, bu doğru üzerinde bir $\mathbf{p} = t\mathbf{u}$ vektörüdür ve ışığın kestiği $\mathbf{v} - \mathbf{p}$ parçası $\mathbf{u}$ vektörüne ortogonal olmalıdır. Bu koşul $t$ değerini belirler:
$$ \mathbf{u} \cdot (\mathbf{v} - t\mathbf{u}) = 0 \quad\Longleftrightarrow\quad t = \frac{\mathbf{u} \cdot \mathbf{v}}{\mathbf{u} \cdot \mathbf{u}} . $$
Burada $\mathbf{u} \cdot \mathbf{v} = 4 + 6 = 10$ ve $\mathbf{u} \cdot \mathbf{u} = 20$ olduğu için $t = \tfrac12$ ve $\mathbf{p} = (2, 1)$ olur. Kesilen parça $\mathbf{v} - \mathbf{p} = (-1, 2)$ vektörüdür ve $\mathbf{u} \cdot (-1, 2) = -4 + 4 = 0$ olur. $\mathbf{p}$ vektörü, $\mathbf{v}$ vektörünün $\mathbf{u}$ doğrusu üzerine [izdüşüm]{.idx}üdür.

::: figure fig:dot-shadow {fig=a1-dot-projection width=0.7}
Gölge olarak iç çarpım. $\mathbf{v} = (1, 3)$ vektörünün $\mathbf{u} = (4, 2)$ vektörünün doğrusu üzerine $\mathbf{p} = (2, 1)$ izdüşümünün uzunluğu $\sqrt5$'tir ve $\mathbf{u} \cdot \mathbf{v} = 10 = \lVert \mathbf{u} \rVert \cdot \sqrt5$ olur: $\mathbf{u}$ vektörünün uzunluğu çarpı gölgenin uzunluğu.
:::

Resim, iç çarpımın neyi ölçtüğünü gösterir. $\mathbf{u}$ vektörünün uzunluğu $\sqrt{20}$, gölgenin uzunluğu $\lVert \mathbf{p} \rVert = \sqrt5$ ve bunların çarpımı $\sqrt{100} = 10 = \mathbf{u} \cdot \mathbf{v}$ olur. Genel olarak $\mathbf{u} \cdot \mathbf{v}$, $\mathbf{u}$ vektörünün uzunluğu çarpı $\mathbf{v}$ vektörünün $\mathbf{u}$ üzerindeki gölgesinin uzunluğudur. Gölge $\mathbf{u}$ vektöründen uzağa bakıyorsa çarpım eksi işareti alır.

## Cauchy-Schwarz eşitsizliği

Bir gölge, onu düşüren nesneden asla daha uzun olmaz. Vektörler dilinde bu, iç çarpım ile iki uzunluk arasında bir eşitsizliğe dönüşür ve her $n$ için $\mathbb{R}^n$ içinde geçerlidir.

::: theorem thm:cauchy-schwarz (Cauchy-Schwarz eşitsizliği)
$\mathbf{u}$ ve $\mathbf{v}$, $\mathbb{R}^n$ içinde vektörler olsun. O zaman
$$ |\mathbf{u} \cdot \mathbf{v}| \leq \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert , $$
olur ve eşitlik ancak ve ancak iki vektörden biri ötekinin skaler katı olduğunda geçerlidir.
:::

::: proof
$\mathbf{u} = \mathbf{0}$ ise iki taraf da 0'dır ve $\mathbf{u} = 0\mathbf{v}$, $\mathbf{v}$ vektörünün bir katıdır; yani iddia doğrudur. $\mathbf{u} \neq \mathbf{0}$ olsun. $t = (\mathbf{u} \cdot \mathbf{v}) / (\mathbf{u} \cdot \mathbf{u})$, $\mathbf{p} = t\mathbf{u}$ ve $\mathbf{r} = \mathbf{v} - \mathbf{p}$ alın. O zaman $\mathbf{u} \cdot \mathbf{r} = \mathbf{u} \cdot \mathbf{v} - t\, \mathbf{u} \cdot \mathbf{u} = 0$ olur, dolayısıyla $\mathbf{p} \cdot \mathbf{r} = t\, (\mathbf{u} \cdot \mathbf{r}) = 0$ olur. @prop:pythagoras önermesini $\mathbf{v} = \mathbf{p} + \mathbf{r}$ üzerine uygularsak şunu buluruz:
$$ \lVert \mathbf{v} \rVert^2 = \lVert \mathbf{p} \rVert^2 + \lVert \mathbf{r} \rVert^2 \geq \lVert \mathbf{p} \rVert^2 = t^2 \lVert \mathbf{u} \rVert^2 = \frac{(\mathbf{u} \cdot \mathbf{v})^2}{\lVert \mathbf{u} \rVert^2} . $$
$\lVert \mathbf{u} \rVert^2$ ile çarpın ve karekök alın: $|\mathbf{u} \cdot \mathbf{v}| \leq \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$ elde edilir.

Eşitlik ancak ve ancak $\lVert \mathbf{r} \rVert = 0$ olduğunda, yani $\mathbf{v} = t\mathbf{u}$ olduğunda geçerlidir. Demek ki eşitlik varsa $\mathbf{v}$, $\mathbf{u}$ vektörünün bir katıdır. Tersine, vektörlerden biri ötekinin katı olsun. $\mathbf{v} = c\mathbf{u}$ ise @prop:length-rules gereğince $|\mathbf{u} \cdot \mathbf{v}| = |c| \, \lVert \mathbf{u} \rVert^2 = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$ olur. $\mathbf{u} \neq \mathbf{0}$ iken $\mathbf{u} = c\mathbf{v}$ ise $c \neq 0$ ve $\mathbf{v} = c^{-1}\mathbf{u}$ olur; bu da önceki durumdur.
:::

@fig:cauchy-schwarz ispatın iki durumunu da gösteriyor. $\mathbf{v}$ vektörü $\mathbf{u}$ doğrusunun dışındaysa kesilen $\mathbf{r}$ parçası sıfır değildir ve gölge $\mathbf{v}$ vektöründen kısadır. $\mathbf{v}$ doğrunun üzerindeyse gölge $\mathbf{v}$ vektörünün kendisidir.

::: figure fig:cauchy-schwarz {fig=a1-cauchy-schwarz width=0.9}
$\mathbf{u} = (3, 1)$ için Cauchy-Schwarz eşitsizliğinin iki durumu. (a)'da $\mathbf{v}$, $\mathbf{u}$ doğrusunun dışındadır ve $\mathbf{p}$ izdüşümü (renkli parça) $\mathbf{v}$ vektöründen kısadır: eşitsizlik kesindir. (b)'de $\mathbf{v}$, $\mathbf{u}$ doğrusunun üzerindedir, bu yüzden $\mathbf{p} = \mathbf{v}$ olur ve eşitlik geçerlidir.
:::

Lean bu teoremi math3-lean kütüphanesinde kontrol eder ve aşağıdaki kutu kontrol ettiği önermeyi gösterir. F1, Kısım 1.6 böyle bir önermenin parçalarını, F1, Kısım 2.6 ise ∃ işaretini açıklar; metnin geri kalanından bir şey kaybetmeden her kutuyu atlayabilirsiniz.

::: lean thm:cauchy-schwarz
:::

## İki vektör arasındaki açı

Kenarları $a$ ve $b$ olan ve aralarındaki açı $\theta$ olan bir üçgende üçüncü kenar $c$, kosinüs teoremi $c^2 = a^2 + b^2 - 2ab\cos\theta$ bağıntısını sağlar. Bunu @fig:angle-cosine içindeki, kenarları $\mathbf{u}$, $\mathbf{v}$ ve $\mathbf{u} - \mathbf{v}$ olan üçgene uygulayın. @eq:expand-square bağıntısında $\mathbf{v}$ yerine $-\mathbf{v}$ alırsak şunu buluruz:
$$ \lVert \mathbf{u} - \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 - 2\, \mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2 . $$
İki formülü karşılaştırın: $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$. Düzlemde ve uzayda bu, üçgenlerle ilgili bir olgudur. $\mathbb{R}^n$ içinde bunu tersine çevirir ve açıyı tanımlamak için kullanırız.

::: figure fig:angle-cosine {fig=a1-angle-cosine width=0.65}
Kenarları $\mathbf{u} = (4, 1)$, $\mathbf{v} = (1, 3)$ ve $\mathbf{u} - \mathbf{v}$ olan, uzunlukları $a$, $b$ ve $c$ olan üçgen. Bu üçgene uygulanan $c^2 = a^2 + b^2 - 2ab\cos\theta$ kosinüs teoremi $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$ sonucunu verir.
:::

::: definition def:angle (Açı)
$\mathbf{u}$ ve $\mathbf{v}$, $\mathbb{R}^n$ içinde ikisi de $\mathbf{0}$'dan farklı vektörler olsun. Aralarındaki **açı** (angle), $0 \leq \theta \leq \pi$ olan ve şu eşitliği sağlayan $\theta$ sayısıdır:
$$ \cos\theta = \frac{\mathbf{u} \cdot \mathbf{v}}{\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert} . $$
:::

::: lean def:angle
:::

Tanım @thm:cauchy-schwarz teoremine ihtiyaç duyar: bu oran $-1$ ile $1$ arasındadır, bu yüzden böyle tek bir $\theta$ vardır. Açı ancak ve ancak $\mathbf{u} \cdot \mathbf{v} = 0$ olduğunda $\pi/2$ olur; bu yüzden $\mathbf{0}$'dan farklı vektörler için ortogonal, “$\pi/2$ açısıyla” demektir. $\mathbf{v}$ vektörü $\mathbf{u}$ vektörünün pozitif bir katıysa açı 0, negatif bir katıysa $\pi$ olur.

::: example ex:angles (İki açı)
$\mathbf{u} = (2, 1)$ ve $\mathbf{v} = (1, 3)$ için: $\mathbf{u} \cdot \mathbf{v} = 5$, $\lVert \mathbf{u} \rVert = \sqrt5$ ve $\lVert \mathbf{v} \rVert = \sqrt{10}$ olduğundan $\cos\theta = 5 / \sqrt{50} = 1/\sqrt2$ ve $\theta = \pi/4$, yani 45 derece olur. @fig:angle-cosine içindeki üçgen için $\cos\theta = 7 / \sqrt{170} \approx 0.537$ ve $\theta \approx 57.5$ derece olur.
:::

## Üçgen eşitsizliği

Bir üçgenin düz kenarı, öbür iki kenar boyunca giden yoldan asla daha uzun olmaz. @fig:triangle-inequality içinde yol önce $\mathbf{u}$, sonra $\mathbf{v}$ ve düz kenar $\mathbf{u} + \mathbf{v}$ vektörüdür.

::: figure fig:triangle-inequality {fig=a1-triangle-inequality width=0.6}
Üçgen eşitsizliği: $\mathbf{u} + \mathbf{v}$ oku, önce $\mathbf{u}$ sonra $\mathbf{v}$ yolundan asla daha uzun olmaz. İki uzunluk, ancak $\mathbf{u}$ ve $\mathbf{v}$ aynı yöne bakarsa eşit olur.
:::

::: theorem thm:triangle-inequality (Üçgen eşitsizliği)
$\mathbf{u}$ ve $\mathbf{v}$, $\mathbb{R}^n$ içinde vektörler olsun. O zaman $\lVert \mathbf{u} + \mathbf{v} \rVert \leq \lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$ olur.
:::

::: proof
@eq:expand-square ve @thm:cauchy-schwarz gereğince
$$ \lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + 2\, \mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2 \leq \lVert \mathbf{u} \rVert^2 + 2 \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert + \lVert \mathbf{v} \rVert^2 = \left( \lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert \right)^2 . $$
$\lVert \mathbf{u} + \mathbf{v} \rVert$ ve $\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$ sayılarının ikisi de en az 0'dır, bu yüzden karekök alıp eşitsizliği koruyabiliriz.
:::

::: lean thm:triangle-inequality
:::

Aynı açılım bir özdeşlik daha verir. Bu özdeşlik, @fig:parallelogram-law içindeki gibi bir paralelkenarın iki köşegenini kenarlarıyla karşılaştırır.

::: proposition prop:parallelogram-law (Paralelkenar özdeşliği)
$\mathbf{u}$ ve $\mathbf{v}$, $\mathbb{R}^n$ içinde vektörler olsun. O zaman
$$ \lVert \mathbf{u} + \mathbf{v} \rVert^2 + \lVert \mathbf{u} - \mathbf{v} \rVert^2 = 2\lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{v} \rVert^2 . $$
:::

::: proof
$\lVert \mathbf{u} + \mathbf{v} \rVert^2$ için @eq:expand-square açılımını ve yukarıdaki $\lVert \mathbf{u} - \mathbf{v} \rVert^2$ açılımını toplayın. $2\, \mathbf{u} \cdot \mathbf{v}$ ve $-2\, \mathbf{u} \cdot \mathbf{v}$ terimleri birbirini götürür.
:::

::: lean prop:parallelogram-law
:::

::: figure fig:parallelogram-law {fig=a1-parallelogram-law width=0.65}
Paralelkenar özdeşliği. $\mathbf{u} + \mathbf{v}$ ve $\mathbf{u} - \mathbf{v}$ köşegenlerinin kareleri toplamı, dört kenarın kareleri toplamına eşittir.
:::

::: pitfall
Bir toplamın uzunluğu, uzunlukların toplamı değildir. $\mathbf{u} = (3, 0)$ ve $\mathbf{v} = (0, 4)$ için $\lVert \mathbf{u} + \mathbf{v} \rVert = 5$ olur ama $\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert = 7$ olur. @exr:triangle-equality-case, iki sayının ne zaman eşit olduğunu sorar.
:::

::: pitfall
Açı formülü, iki vektörün de $\mathbf{0}$'dan farklı olmasını ister. Sıfır vektörünün bir yönü yoktur ve her vektöre ortogonal olsa da hiçbir vektörle açısı yoktur.
:::

::: check chk:dot-product
1. $(1, -2, 2) \cdot (3, 0, 4)$ değerini ve iki vektörün uzunluklarını hesaplayın.
2. $(1, -2, 2)$ yönündeki birim vektörü bulun.
3. $(1, 0)$ ve $(-1, 1)$ arasındaki açıyı bulun.
4. Hangi $h$ değerleri için $(h, 2)$ ve $(3, -6)$ ortogonaldir?
:::
