---
title: Alıştırmalar
source: content/F3-set-theory/07-axiom-of-choice/exercises.md
source_hash: "b1a4a338"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cho-finite-families {level=1}
$\mathcal{F} = \{\{1, 2\}, \{3\}, \{2, 5, 7\}\}$ olsun.

1. $\mathcal{F}$ için bir seçim fonksiyonunu, bir ikili kümesi olarak yazın.
2. $\mathcal{F}$'nin kaç seçim fonksiyonu vardır?
3. $n$ tane ayrık kümeden oluşan bir ailenin kümelerinin eleman sayıları $k_1, \dots, k_n \ge 1$ olsun. Bu ailenin kaç seçim fonksiyonu ve kaç transversali vardır?
:::

::: exercise exr:cho-maximal-small {level=1}
Her kısmi sıralı kümenin maksimal elemanlarını bulun ve en büyük elemanı olup olmadığını söyleyin.

1. Bölünebilmeyle sıralanmış $\{1, 2, \dots, 10\}$.
2. $\{1, 2, 3\}$ kümesinin öz alt kümeleri, kapsamayla sıralanmış olarak.
3. Olağan sıralamasıyla $\mathbb{Z}$.
:::

::: exercise exr:cho-chains-bounds {level=1}
1. Kapsamayla sıralanmış $\mathcal{P}(\omega)$ içinde, $n \in \omega$ için $\{0, 1, \dots, n\}$ kümelerinden oluşan zincirin üst sınırlarını bulun. Hangisi en küçüğüdür?
2. Olağan sıralamasıyla $(0, 1)$ aralığında, $(0, \tfrac{1}{2})$ zincirinin bir üst sınırı var mıdır? $(0, 1)$ zincirinin var mıdır?
3. $(0, 1)$'in neden maksimal elemanı olmadığını ve Zorn lemmasının hangi hipotezinin sağlanmadığını açıklayın.
:::

::: exercise exr:cho-forms-proof {level=2}
ZF içinde, @prop:cho-forms önermesinin madde 2'sinin madde 1'i, madde 3'ünün de madde 2'yi gerektirdiğini doğrudan ispatlayın. İkincisi için, $a \in A_i$ olan $(i, a)$ ikililerinin kümesinden $I$ üzerine tanımlı izdüşümü kullanın.
:::

::: exercise exr:cho-independent-graph {level=2}
1. Her çizgenin maksimal bir bağımsız kümesi olduğunu, Tukey lemmasıyla değil, Zorn lemmasıyla ispatlayın.
2. $G$, $\omega$ üzerinde her $n$ için $n$ ile $n + 1$ arasında bir ayrıt bulunan çizge olsun. Çift sayıların maksimal bir bağımsız küme oluşturduğunu gösterin. $1$ ve $4$'ü içeren maksimal bir bağımsız küme bulun.
:::

::: exercise exr:cho-finite-extension {level=2}
Sonlu bir küme üzerindeki her kısmi sıralamanın bir doğrusal genişlemesi olduğunu, eleman sayısı üzerinden tümevarımla ve seçim aksiyomunu hiç kullanmadan ispatlayın. Sonra, tek bir doğrusal genişlemesi olan sonlu bir kısmi sıralamanın bir tam sıralama olduğunu ispatlayın.
:::

::: exercise exr:cho-count-extensions {level=2 compute=true}
`examples/F3/zorn` paketini kullanın ya da elle sayın.

1. $n$ noktası üzerinde hiçbir karşılaştırılabilir ikilisi olmayan sıralamanın doğrusal genişlemelerini $n = 1, \dots, 5$ için sayın. Formülü verin.
2. $a \le c$ ve $b \le d$ ise $(a, b) \le (c, d)$ olarak tanımlanan sıralamayla $\{0, 1\} \times \{0, 1\}$ kümesinin doğrusal genişlemelerini sayın.
3. $\{1, 2, 3\}$ kümesinin kapsamayla sıralanmış alt kümelerinin doğrusal genişlemelerini sayın.
4. $12$'nin bölenlerinin doğrusal genişlemelerini sayın ve @fig:cho-szpilrajn ile karşılaştırın.
:::

::: exercise exr:cho-szpilrajn-step {level=3}
$M$, $A$ üzerinde bir kısmi sıralama olsun ve $a, b \in A$ elemanları $M$'de karşılaştırılamaz olsun. $M' = M \cup \{(x, y) : x \mathrel{M} a \text{ ve } b \mathrel{M} y\}$ bağıntısının bir kısmi sıralama olduğunu ispatlayın. Bu, @thm:cho-szpilrajn teoreminin ispatını tamamlar.
:::

::: exercise exr:cho-zorn-from-hausdorff {level=3}
ZF içinde, Hausdorff maksimallik ilkesinin (@prop:cho-hausdorff) Zorn lemmasını gerektirdiğini ispatlayın.
:::

::: exercise exr:cho-comparability-choice {level=3}
ZF içinde, “her kümeden bir ordinale bire bir bir fonksiyon vardır” önermesinin seçim aksiyomunu gerektirdiğini ispatlayın. Sonra @prop:cho-comparability önermesinin karşılaştırılabilirliği bu önermeye nasıl indirgediğini ve ispatının değiştirmeyi nerede kullandığını açıklayın.
:::

::: exercise exr:cho-tukey-choice {level=3}
ZF içinde, Tukey lemmasının seçim aksiyomunu gerektirdiğini ispatlayın. Boş olmayan kümelerden oluşan bir $\mathcal{F}$ ailesinin kısmi seçim fonksiyonlarının, ikili kümeleri olarak, sonlu karakterli bir aile oluşturduğunu gösterin.
:::

::: exercise exr:cho-dc-cc {level=3}
ZF içinde, bağımlı seçimin sayılabilir seçimi gerektirdiğini ispatlayın. $(A_n)_{n \in \omega}$ boş olmayan kümeler olsun. $\mathsf{DC}$'yi, $a_i \in A_i$ olan $(a_0, \dots, a_{n-1})$ sonlu dizilerinin kümesine ve “$t$, $s$'yi bir terim kadar genişletir” bağıntısına uygulayın.
:::

::: exercise exr:cho-total-order {level=3}
1. @thm:cho-szpilrajn teoreminden, her kümenin bir tam sıralaması olduğunu ispatlayın.
2. $\le$ tam sıralamasına sahip ve boş olmayan her alt kümenin en küçük elemanını seçen bir fonksiyonu bulunan her $A$ kümesinin $\le$ ile iyi sıralı olduğunu ispatlayın.
3. Madde 1'in neden iyi sıralama teoremini vermediğini açıklayın.
:::

::: exercise exr:cho-zermelo-proofs {level=4 source=zermelo1908b}
Zermelo'nun 1904 tarihli ispatını [@zermelo1904] ve 1908 tarihli ikinci ispatını [@zermelo1908b], van Heijenoort'un çevirisinden okuyun. Her ispat seçim fonksiyonunu nasıl kullanıyor ve her ispat listenin bütün kümeyi kapladığını nasıl gösteriyor? İkisini de ordinalleri ve Hartogs teoremini kullanan @thm:cho-well-ordering ispatıyla karşılaştırın.
:::

::: exercise exr:cho-zorn-paper {level=4 source=zorn1935}
Zorn'un 1935 tarihli makalesini [@zorn1935] okuyun. Onun maksimum ilkesini bu bölümün sözcükleriyle ifade edin. Bu ilkeyle cebirin hangi teoremlerini ispatlıyor ve her ispatın hangi adımı bir zincirin üst sınırı olduğunu kontrol ediyor?
:::

::: exercise exr:cho-kuratowski-paper {level=4 source=kuratowski1922}
Kuratowski'nin 1922 tarihli makalesinin [@kuratowski1922], küme aileleri için maksimum ilkesini ifade eden kısmını okuyun. Bu ilkeyi Zorn lemmasıyla ve Tukey lemmasıyla karşılaştırın. İlke aileye hangi hipotezi koyuyor ve makale onu nasıl ispatlıyor?
:::

::: exercise exr:cho-szpilrajn-paper {level=4 source=szpilrajn1930}
Szpilrajn'in 1930 tarihli makalesini [@szpilrajn1930] okuyun. Bir kısmi sıralamayı genişletmek için hangi seçim ilkesini kullanıyor ve onun bir kısmi sıralamadan daha büyük birine geçiş adımı, @thm:cho-szpilrajn teoremindeki $M'$ sıralamasıyla nasıl karşılaştırılır?
:::
