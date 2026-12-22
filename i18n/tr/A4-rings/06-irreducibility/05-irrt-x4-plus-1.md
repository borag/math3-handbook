---
title: Her asal modülünde çarpanlarına ayrılan bir polinom
source: content/A4-rings/06-irreducibility/05-irrt-x4-plus-1.md
source_hash: "7f3c1868"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:irrt-mod-p gereğince, bir asal modülünde indirgenemez olan monik bir polinom $\mathbb{Q}$ üzerinde indirgenemezdir. Karşıtının da doğru olmasını umabiliriz: indirgenemez bir polinom, bir asal modülünde indirgenemez kalmalıdır. Bu kısım, bu umudun $x^4 + 1$ için bile boşa çıktığını gösterir.

## Önerme

İspat için $\mathbb{F}_p$ içindeki kareler hakkında bir olguya ihtiyaç var.

::: lemma lem:irrt-squares (Kare olmayanların çarpımı)
$p$, tek sayı olan bir asal olsun. $\mathbb{F}_p$ içinde $a$ ve $b$ sıfır değilse ve kare değilse, $ab$ bir karedir.
:::

::: proof
$s(c) = c^2$ dönüşümü, sıfırdan farklı elemanların oluşturduğu $\mathbb{F}_p^\times$ grubundan kendisine bir homomorfizmadır. Çekirdeği $x^2 - 1$ polinomunun kökleridir, bunlar $1$ ve $-1$'dir ve $p$ tek sayı olduğu için birbirinden farklıdır. Bu yüzden görüntü $H$, yani sıfırdan farklı karelerin grubu, $(p - 1)/2$ elemanlıdır ve $\mathbb{F}_p^\times$ içinde indeksi 2'dir. Bu durumda $H$'nin yalnızca bir yan kümesi daha vardır: kare olmayanların kümesi. $a$ ve $b$ ikisi de bu kümede olduğundan, bir $h \in H$ için $b = ah$ olur. O zaman $ab = a^2 h$ iki karenin çarpımıdır, dolayısıyla bir karedir.
:::

::: lean lem:irrt-squares
:::

::: proposition prop:irrt-x4-plus-1 ($x^4 + 1$ polinomu)
$x^4 + 1$ polinomu $\mathbb{Q}$ üzerinde indirgenemezdir. Her $p$ asalı için, $p$ modülündeki indirgemesi $\mathbb{F}_p[x]$ içinde indirgenebilirdir.
:::

İlk iddia bir kaydırma ve Eisenstein ölçütüyle gelir. İkinci iddia @lem:irrt-squares lemmasını kullanır.

::: proof
*$\mathbb{Q}$ üzerinde.* Binom teoremi şunu verir:
$$ (x + 1)^4 + 1 = x^4 + 4x^3 + 6x^2 + 4x + 2 . $$
Bu, 2 asalında bir Eisenstein polinomudur: 2 asalı $4, 6, 4, 2$ sayılarını böler, baş katsayı 1'dir ve $4 \nmid 2$. Bu yüzden @thm:irrt-eisenstein gereğince indirgenemezdir ve @prop:irrt-shift gereğince $x^4 + 1$ de öyledir.

*$2$ modülünde.* Frobenius dönüşümü $\mathbb{F}_2[x]$ içinde $(x + 1)^4 = x^4 + 1$ verir.

*Tek sayı olan bir $p$ asalı modülünde.* @lem:irrt-squares gereğince $-1$, $2$ ve $-2$ elemanlarından biri $\mathbb{F}_p$ içinde bir karedir. Gerçekten, $-1$ ve $2$ ikisi de kare değilse, çarpımları $-2$ bir karedir. Her durumda bir çarpanlara ayırma yazarız:

1. $-1 = a^2$ ise $x^4 + 1 = x^4 - a^2 = (x^2 - a)(x^2 + a)$;
2. $2 = b^2$ ise $x^4 + 1 = (x^2 + 1)^2 - 2x^2 = (x^2 + bx + 1)(x^2 - bx + 1)$;
3. $-2 = c^2$ ise $x^4 + 1 = (x^2 - 1)^2 + 2x^2 = (x^2 + cx - 1)(x^2 - cx - 1)$.

Her durumda $x^4 + 1$, $\mathbb{F}_p[x]$ içinde ikinci dereceden iki polinomun çarpımıdır, dolayısıyla indirgenebilirdir.
:::

::: lean prop:irrt-x4-plus-1
:::

Örneğin $3$ modülünde $-1 \equiv 2$ olur ve ikisi de kare değildir, ama $-2 \equiv 1 = 1^2$ olur. Yani $c = 1$ ve
$$ x^4 + 1 \equiv (x^2 + x - 1)(x^2 - x - 1) = (x^2 + x + 2)(x^2 + 2x + 2) \pmod 3 . $$
$5$ modülünde $-1 \equiv 4 = 2^2$ ve $x^4 + 1 \equiv (x^2 - 2)(x^2 + 2)$ olur. $7$ modülünde $2 \equiv 9 = 3^2$ ve $x^4 + 1 \equiv (x^2 + 3x + 1)(x^2 - 3x + 1)$ olur. Paketin testleri $x^4 + 1$ polinomunu 100'ün altındaki her asal modülünde çarpanlarına ayırır ve polinomun hiçbir zaman indirgenemez olmadığını doğrular.

## Çarpanlar doğrusal olduğunda

Bazı asal sayılarda ikinci dereceden çarpanlar daha da ayrılır. $17$ modülünde $2$ elemanı için $2^4 = 16 = -1$ olur, yani $2$, $x^4 + 1$ polinomunun bir köküdür ve
$$ x^4 + 1 \equiv (x - 2)(x - 8)(x - 9)(x - 15) \pmod{17} . $$
$17$ modülünde kökler $2, 2^3, 2^5, 2^7$'dir. Sonraki önerme hangi asal sayıların 17 gibi davrandığını söyler.

::: proposition prop:irrt-x4-plus-1-roots ($x^4 + 1$ polinomunun $p$ modülündeki kökleri)
$p$, tek sayı olan bir asal olsun. O zaman $x^4 + 1$ polinomunun $\mathbb{F}_p$ içinde ancak ve ancak $p \equiv 1 \pmod 8$ ise bir kökü vardır ve bu durumda polinom dört farklı doğrusal çarpanın çarpımıdır.
:::

::: proof
$\mathbb{F}_p$ içinde $a^4 = -1$ olsun. O zaman $a^8 = 1$ ve $a^4 \neq 1$ olur, çünkü $p$ tek sayı iken $-1 \neq 1$'dir. Yani $a$'nın mertebesi 8'i böler ama 4'ü bölmez, dolayısıyla 8'dir. Lagrange teoremi gereğince mertebe $p - 1$'i böler, bu yüzden $p \equiv 1 \pmod 8$ olur.

Tersine, $8 \mid p - 1$ olsun. $\mathbb{F}_p^\times$ grubu devirlidir (@prop:fab-field-cyclic), bu yüzden mertebesi 8 olan bir $a$ elemanı vardır. O zaman $(a^4)^2 = 1$ ve $a^4 \neq 1$ olur, yani $a^4 = -1$'dir. $a, a^3, a^5, a^7$ elemanları farklıdır ve her biri bir köktür, çünkü $k$ tek sayı iken $(a^k)^4 = (a^4)^k = (-1)^k = -1$. Dört farklı köke sahip dördüncü dereceden bir polinom, dört doğrusal çarpanın çarpımıdır (@thm:pring-roots).
:::

Tek sayı olan diğer asallar için @prop:irrt-x4-plus-1 ikinci dereceden iki polinom verir ve bunların kökü yoktur. Böylece $x^4 + 1$ polinomunun $p$ modülündeki çarpan dereceleri, $p = 2$ ya da $p \equiv 1 \pmod 8$ olduğunda $1, 1, 1, 1$, diğer bütün asal sayılar için $2, 2$'dir. @fig:irrt-x4-plus-1 içindeki resim, 50'nin altındaki asal sayılar için iki örüntüyü gösteriyor.

::: figure fig:irrt-x4-plus-1 {fig=a4-irrt-x4-plus-1 width=0.95}
$x^4 + 1$ polinomunun $p < 50$ asalları modülünde çarpanlarına ayrılması. Her asal sayı bir doğru üzerinde bir kutudur ve $p \bmod 8$ ile etiketlenmiştir. Dört küçük kareli bir kutu dört doğrusal çarpan, iki uzun çubuklu bir kutu iki indirgenemez ikinci dereceden polinom demektir. 2, 17 ve 41 asal sayılarında dört doğrusal çarpan vardır; $2$ için $1$ kökü dört kez gelir. Diğer asal sayılarda ikinci dereceden iki çarpan vardır. Hiçbir asal sayı $x^4 + 1$ polinomunu indirgenemez bırakmaz.
:::

## Bu örnek ne öğretir

@prop:irrt-mod-p-degrees içindeki derece testi, $x^4 + 1$ polinomunun indirgenemez olduğunu ispatlayamaz. Her asal sayı 2. dereceden bir çarpana izin verir ve iki örüntü de $\mathbb{Q}$ üzerinde ikinci dereceden iki polinoma ayrılmayla uyumludur. Bir kaydırmadan sonra Eisenstein ölçütüne ihtiyaç vardır.

İspattaki üç çarpanlara ayırma, ikinci dereceden polinomların nereden geldiğini de açıklar. $\mathbb{C}$ üzerinde $x^4 + 1$ polinomunun kökleri $(\pm 1 \pm i)/\sqrt 2$'dir. Bunları üç olası biçimde ikişer ikişer gruplamak şu üç çarpanlara ayırmayı verir:
$$ (x^2 - i)(x^2 + i) , \qquad (x^2 + \sqrt 2 x + 1)(x^2 - \sqrt 2 x + 1) , \qquad (x^2 + \sqrt{-2} x - 1)(x^2 - \sqrt{-2} x - 1) . $$
Bunlar $\sqrt{-1}$, $\sqrt 2$ ya da $\sqrt{-2}$ ister. Bunların hiçbiri rasyonel değildir, bu yüzden $x^4 + 1$ polinomu $\mathbb{Q}$ üzerinde indirgenemezdir. Ama her asal modülünde bunlardan biri vardır. A5, Galois teorisiyle genel bir biçimini ispatlar: Galois grubu bütün köklerden geçen bir devir içermeyen, $\mathbb{Q}$ üzerindeki bir polinom, diskriminantını bölmeyen her asal modülünde indirgenebilirdir. $x^4 + 1$ için Galois grubunun dört elemanı vardır ve mertebesi 4 olan hiçbir eleman yoktur.

Aynısı, $\sqrt 2 + \sqrt 3$ kökünü taşıyan $x^4 - 10x^2 + 1$ polinomu için de olur (@exr:irrt-biquadratic). Buna karşılık $x^5 - x - 1$ polinomu $3$ modülünde indirgenemezdir, yani bu polinom için tek bir asal sayı yeter.

::: check chk:irrt-x4-plus-1
1. $x^4 + 1$ polinomunun $11$ modülünde, ispatın verdiği çarpanlara ayrılışını bulun.
2. $x^4 + 1$ polinomunun $41$ modülündeki dört kökünü bulun.
3. $x^4 + 1$ polinomu bir asal modülünde $x^2 + 1$ ile bölünür mü?
4. $x^4 + 64$ polinomunun $\mathbb{Q}$ üzerinde indirgenebilir olduğunu gösterin. Aynı özdeşlik $x^4 + 1$ polinomunu neden çarpanlarına ayırmaz?
:::
