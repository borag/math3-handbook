---
title: Karmaşık özdeğerler
source: content/A1-linear-algebra/08-eigenvalues/06-complex-eigenvalues.md
source_hash: "0ead0427"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$Q = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ dönmesi düzlemin her vektörünü $90^\circ$ çevirir, bu yüzden hiçbir gerçek vektör yönünü korumaz. Karakteristik polinomu $p_Q(\lambda) = \lambda^2 + 1$'dir ve gerçek kökü yoktur. Ama $\lambda^2 + 1$ polinomunun iki [karmaşık]{.idx} kökü vardır: $i$ ve $-i$. $\lambda = i$ değerini karmaşık vektörlerle deneyin:
$$ Q\begin{bmatrix} 1 \\ -i \end{bmatrix} = \begin{bmatrix} i \\ 1 \end{bmatrix} = i\begin{bmatrix} 1 \\ -i \end{bmatrix} . $$
Demek ki $(1, -i)$, karmaşık sayı ikililerinin $\mathbb{C}^2$ uzayında $Q$'nun $i$ özdeğeri için bir özvektörüdür. Bu kısım, karmaşık özdeğerlerin her zaman bulunduğunu ve dönmeyi anlattığını gösteriyor.

## Karmaşık vektörler ve matrisler

Bölüm 2-7 içindeki yöntemler, elemanlar üzerinde yalnızca aritmetiğin dört işlemini kullanır. Bu yöntemler gerçek sayıların yerine karmaşık sayılarla da çalışır. $\mathbb{C}^n$ uzayı, $n$ karmaşık sayıdan oluşan listelerin kümesidir ve karmaşık [[scalar-multiple|skaler kat]]lar içerir. Karmaşık bir matris bu vektörleri öncekiyle aynı kuralla çarpar. Yok etme, rank, sıfır uzayları, tersler ve determinantlar aynı biçimde çalışır, bunlarla ilgili teoremler de öyle. Bölüm 4'ün diliyle, $\mathbb{C}$ bir [[field|cisim]]dir ve önceki bölümlerin doğrusal cebiri her cisim üzerinde geçerlidir.

Bu yüzden @def:eigenvector ve @def:eigenvalue, karmaşık bir $n \times n$ matrisi $A$ için anlamlıdır: özvektörler $\mathbb{C}^n$ içinde, özdeğerler $\mathbb{C}$ içindedir. @thm:eigenvalue-root aynı ispatla geçerlidir. Gerçek bir matris, elemanları gerçek olan bir karmaşık matristir. Karmaşık özdeğerleri $p_A$'nın bütün karmaşık kökleridir ve bunların arasındaki gerçek olanlar önceki kısımlardaki özdeğerlerdir.

[Cebirin temel teoremi]{.idx} (@thm:fta-fundamental), karmaşık katsayılı ve derecesi $n \ge 1$ olan her polinomun birinci dereceden $n$ çarpanın çarpımı olduğunu söyler (@cor:fta-linear-factors). Baş katsayısı 1 olan $p_A$ için
$$ p_A(\lambda) = (\lambda - \lambda_1)(\lambda - \lambda_2) \cdots (\lambda - \lambda_n) $$ {#eq:eig-factor-complex}
yazılır. Burada $\lambda_1, \dots, \lambda_n$ karmaşık sayılardır ve cebirsel katlılıklarıyla birlikte sıralanmıştır. Yani her $n \times n$ matrisin, katlılıkla sayıldığında, tam olarak $n$ karmaşık özdeğeri vardır. Sıradaki teorem, @ex:eig-three-by-three içindeki kontrolleri genelleştirir.

::: theorem thm:trace-det-eigenvalues (Özdeğerlerden iz ve determinant)
$A$, karmaşık özdeğerleri $\lambda_1, \dots, \lambda_n$ olan bir $n \times n$ matris olsun. Özdeğerler cebirsel katlılıklarıyla birlikte sıralanmıştır. O zaman
$$ \lambda_1 + \lambda_2 + \dots + \lambda_n = \operatorname{tr} A \qquad\text{ve}\qquad \lambda_1\lambda_2 \cdots \lambda_n = \det A . $$ {#eq:eig-trace-det}
:::

::: proof
@eq:eig-factor-complex çarpımını açın. $\lambda^{n-1}$ içeren terim, $n - 1$ parantezde $\lambda$'yı, geri kalan parantezde $-\lambda_j$'yi seçerek elde edilir. Bu yüzden katsayısı $-(\lambda_1 + \dots + \lambda_n)$'dir. Sabit terim her parantezde $-\lambda_j$'yi seçerek elde edilir, yani $(-1)^n\lambda_1 \cdots \lambda_n$'dir. Bunlar Vieta formülleridir (@thm:fta-vieta). İspatı karmaşık matrislerde de geçerli olan @prop:eig-charpoly-coefficients önermesine göre aynı katsayılar $-\operatorname{tr} A$ ve $(-1)^n\det A$'dır. Karşılaştırın.
:::

::: lean thm:trace-det-eigenvalues
:::

$Q$ dönmesi için $i$ ve $-i$ özdeğerlerinin toplamı $0 = \operatorname{tr} Q$, çarpımı $1 = \det Q$'dur.

## Eşlenik çiftler

Bir karmaşık $\mathbf{v}$ vektörünün [eşlenik]{.idx}i, elemanlarının eşleniklerinden oluşan $\bar{\mathbf{v}}$ vektörüdür. Gerçek bir $A$ matrisi için $\overline{zw} = \bar{z}\bar{w}$ ve $\overline{z + w} = \bar{z} + \bar{w}$ kuralları $\overline{A\mathbf{v}} = A\bar{\mathbf{v}}$ eşitliğini verir.

::: proposition prop:eig-conjugate (Eşlenik çiftler)
$A$ gerçek bir $n \times n$ matris olsun. $\mathbf{v} \neq \mathbf{0}$ için $A\mathbf{v} = \lambda\mathbf{v}$ ise $A\bar{\mathbf{v}} = \bar{\lambda}\bar{\mathbf{v}}$ olur. Yani $A$'nın gerçek olmayan özdeğerleri, eşlenik özvektörlerle birlikte $\lambda, \bar{\lambda}$ çiftleri hâlinde gelir.
:::

::: proof
$A\mathbf{v} = \lambda\mathbf{v}$ eşitliğinin iki tarafının eşleniğini alın. $A$ gerçek olduğu için sol taraf $\overline{A\mathbf{v}} = A\bar{\mathbf{v}}$ verir. Sağ taraf $\bar{\lambda}\bar{\mathbf{v}}$ verir. Ayrıca $\bar{\mathbf{v}} \neq \mathbf{0}$'dır.
:::

::: lean prop:eig-conjugate
:::

@thm:fta-conjugate-roots teoremine göre bu çiftlerin cebirsel katlılıkları da aynıdır. Gerçek bir $3 \times 3$ matrisin ya üç gerçek özdeğeri vardır ya da bir gerçek özdeğeri ve bir eşlenik çifti vardır. İki durumda da en az bir gerçek özdeğeri, dolayısıyla bir gerçek özvektörü vardır. Uzayın gerçek bir dönüşümünün her zaman koruduğu bir ekseni vardır ve uzayın bir dönmesi böyle bir eksen etrafında döner.

## Dönme ve ölçekleme

Gerçek bir $2 \times 2$ matrisin karmaşık özdeğerlerinin bir resmi vardır. Şu matrislerle başlayın:
$$ C = \begin{bmatrix} a & -b \\ b & a \end{bmatrix} = r\begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix} , $$ {#eq:eig-rotation-scaling}
burada $r = \sqrt{a^2 + b^2}$ ve $(a, b) = (r\cos\theta, r\sin\theta)$'dır. $C$ matrisi her vektörü $\theta$ açısı kadar çevirir ve uzunluğunu $r$ ile çarpar. Bu bir [dönme-ölçekleme matrisi]{.idx}dir. İzi $2a$, determinantı $a^2 + b^2$'dir. Bu yüzden $p_C(\lambda) = \lambda^2 - 2a\lambda + a^2 + b^2$ olur ve kökleri $\lambda = a \pm bi$'dir. Her özdeğerin [modül]{.idx}ü ölçekleme çarpanı $r$'dir, [argüman]{.idx}ı ise dönme açısı $\pm\theta$'dır. $(x, y)$ vektörünü $x + iy$ karmaşık sayısıyla özdeşleştirirseniz $C$, $a + bi$ ile çarpmadır.

Sıradaki önerme, gerçek ve özdeğerleri gerçek olmayan her $2 \times 2$ matrisin uygun bir tabanda bir dönme-ölçekleme matrisi olduğunu gösterir.

::: proposition prop:eig-real-form (Gerçek biçim)
$A$, $\lambda = a - bi$ özdeğerine sahip gerçek bir $2 \times 2$ matris olsun; burada $a, b$ gerçektir ve $b \neq 0$'dır. $\mathbf{v} = \mathbf{x} + i\mathbf{y}$, $\lambda$ için bir özvektör olsun ve $\mathbf{x}, \mathbf{y}$ vektörleri $\mathbb{R}^2$ içinde olsun. O zaman gerçek $P = [\mathbf{x} \; \mathbf{y}]$ matrisi tersinirdir ve
$$ A = PCP^{-1} , \qquad C = \begin{bmatrix} a & -b \\ b & a \end{bmatrix} . $$
:::

::: proof
$A\mathbf{v} = \lambda\mathbf{v}$ eşitliğini gerçek ve sanal kısımlara açın:
$$ A\mathbf{x} + iA\mathbf{y} = (a - bi)(\mathbf{x} + i\mathbf{y}) = (a\mathbf{x} + b\mathbf{y}) + i(-b\mathbf{x} + a\mathbf{y}) . $$
$A\mathbf{x}$ ve $A\mathbf{y}$ gerçek olduğundan $A\mathbf{x} = a\mathbf{x} + b\mathbf{y}$ ve $A\mathbf{y} = -b\mathbf{x} + a\mathbf{y}$ olur. $PC$'nin sütunları $a\mathbf{x} + b\mathbf{y}$ ve $-b\mathbf{x} + a\mathbf{y}$'dir, yani $AP = PC$.

Geriye $\mathbf{x}$ ile $\mathbf{y}$'nin bağımsız olduğunu göstermek kalıyor. Öyle olmadığını varsayın. O zaman ikisi de gerçek bir $\mathbf{u} \neq \mathbf{0}$ vektörünün katıdır, diyelim $\mathbf{x} = s\mathbf{u}$ ve $\mathbf{y} = t\mathbf{u}$. Bu durumda $\mathbf{v} = (s + it)\mathbf{u}$ ve $s + it \neq 0$'dır. $A\mathbf{v} = \lambda\mathbf{v}$ eşitliğini $s + it$ ile bölün: $A\mathbf{u} = \lambda\mathbf{u}$ bulursunuz. Sol taraf gerçektir. Sağ tarafın sanal kısmı $-b\mathbf{u} \neq \mathbf{0}$'dır. Bu bir çelişkidir, dolayısıyla $P$ tersinirdir ve $A = PCP^{-1}$ olur.
:::

::: lean prop:eig-real-form
:::

::: example ex:eig-real-form (Bir spiral)
$A = \begin{bmatrix} 3 & -2 \\ 4 & -1 \end{bmatrix}$ olsun. İzi 2, determinantı $-3 + 8 = 5$'tir. Bu yüzden $p_A(\lambda) = \lambda^2 - 2\lambda + 5$ ve $\lambda = 1 \pm 2i$'dir. $\lambda = 1 - 2i$ için
$$ A - \lambda I = \begin{bmatrix} 2 + 2i & -2 \\ 4 & -2 + 2i \end{bmatrix} . $$
İlk satır $(2 + 2i)v_1 = 2v_2$ verir, yani $\mathbf{v} = (1, 1 + i)$. İkinci satır da uyar: $4 + (-2 + 2i)(1 + i) = 4 - 4 = 0$. Böylece $\mathbf{x} = (1, 1)$ ve $\mathbf{y} = (0, 1)$ olur ve $a = 1$, $b = 2$ ile
$$ \begin{bmatrix} 3 & -2 \\ 4 & -1 \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix} \begin{bmatrix} 1 & -2 \\ 2 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 \\ -1 & 1 \end{bmatrix} . $$
$AP = PC$ eşitliğini kontrol edin: iki taraf da $\begin{bmatrix} 1 & -2 \\ 3 & -1 \end{bmatrix}$'dir. $\mathbf{x}, \mathbf{y}$ tabanında $A$ matrisi $\theta = \arctan 2 \approx 63.4^\circ$ kadar çevirir ve $r = |1 + 2i| = \sqrt{5}$ çarpanıyla uzatır. Olağan tabanda bu dönmenin çemberleri elipslere dönüşür ve $A^k\mathbf{x}_0$ noktaları bir spiral boyunca hareket eder. @fig:rotation-scaling, $0.42A$ matrisini kullanıyor; burada $r = 0.42\sqrt{5} \approx 0.94 < 1$ olduğundan spiral içe doğru sarılır.
:::

::: figure fig:rotation-scaling {fig=a1-rotation-scaling}
$A = \begin{bmatrix} 3 & -2 \\ 4 & -1 \end{bmatrix}$, $\mathbf{x}_0 = (1, 0)$ ve $k = 0, \dots, 30$ için $\mathbf{x}_k = (0.42A)^k\mathbf{x}_0$ noktaları. (a) Olağan koordinatlarda noktalar küçülen elipsler dizisi üzerinde döner. (b) $\mathbf{x} = (1, 1)$, $\mathbf{y} = (0, 1)$ tabanının koordinatlarında aynı noktalar her adımda $63.4^\circ$ döner ve küçülen çemberler üzerinde $0.94$ çarpanıyla küçülür.
:::

::: pitfall pit:eig-complex-not-none
“Gerçek özdeğer yok” demek “özdeğer yok” demek değildir. Her kare matrisin karmaşık özdeğerleri vardır. Gerçek özdeğeri olmayan gerçek bir matrisin gerçek özvektörü yoktur ve etkisi her yöne bir dönme karıştırır.
:::

::: pitfall pit:eig-real-form-order
@prop:eig-real-form içinde işaret önemlidir. $a - bi$ yerine $a + bi$ için özvektörü alırsanız aynı yapı, $b$'nin yerine $-b$ konmuş bir $C$ verir; bu, $-\theta$ kadar bir dönmedir. İki cevap da kendi tabanı için doğrudur ama birinin özdeğerini ötekinin özvektörüyle karıştırmamalısınız.
:::

::: check chk:eig-complex
1. $\begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix}$ matrisinin karmaşık özdeğerlerini, modüllerini ve argümanlarını bulun.
2. Gerçek bir $3 \times 3$ matrisin özdeğerleri $2$ ve $1 + i$'dir. Üçüncü özdeğerini, izini ve determinantını bulun.
3. $\det A < 0$ olan gerçek bir $2 \times 2$ matrisin neden iki gerçek özdeğeri olduğunu açıklayın.
:::
