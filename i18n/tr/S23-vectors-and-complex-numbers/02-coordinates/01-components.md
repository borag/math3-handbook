---
title: Bileşenler
source: content/S23-vectors-and-complex-numbers/02-coordinates/01-components.md
source_hash: "8baec5dd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzleme bir koordinat sistemi yerleştirin: bir orijin $O$, birbirine dik bir $x$ ekseni ve bir $y$ ekseni, iki eksende de aynı uzunluk birimi. Şimdi iki vektörün özel bir rolü var. $\mathbf{e}_1$, her noktayı $x$ ekseni yönünde bir birim taşıyan vektör olsun. $\mathbf{e}_2$, her noktayı $y$ ekseni yönünde bir birim taşıyan vektör olsun. İkisinin de uzunluğu 1'dir ve ikisi paralel değildir.

Bölüm 1'deki @thm:two-directions gereğince düzlemin her $\mathbf{v}$ vektörü $\mathbf{e}_1$ ve $\mathbf{e}_2$'nin bir bileşimidir ve bu bileşim tektir:
$$ \mathbf{v} = a\,\mathbf{e}_1 + b\,\mathbf{e}_2. $$ {#eq:coord-split}
Yani $a$ ve $b$ sayıları vektörü belirler, vektör de bu iki sayıyı belirler.

::: definition def:coord-components (Bileşenler)
$\mathbf{v} = a\,\mathbf{e}_1 + b\,\mathbf{e}_2$ olsun. $a$ ve $b$ sayıları $\mathbf{v}$'nin **bileşen**leridir: $a$ birinci bileşen, $b$ ikinci bileşendir. Şöyle yazarız:
$$ \mathbf{v} = \begin{bmatrix} a \\ b \end{bmatrix}. $$
:::

::: lean def:coord-components
:::

Bu biçimde yazılan bir vektör, iki sayıdan oluşan bir sütundur. Bir metin satırında sütun çok yer kaplar, bu yüzden $\mathbf{v} = (a, b)$ de yazarız. İki biçim de aynı vektörü anlatır. Sütun, A1 Doğrusal Cebir'in kullandığı biçimdir ve uzun hesaplar için uygun biçimdir.

Bir ızgara üzerindeki okun bileşenlerini okumak için adımları sayın. Okun başlangıcından ucuna gidin: birinci bileşen sağa atılan adım sayısıdır, ikinci bileşen yukarı atılan adım sayısıdır. Sola ya da aşağı atılan her adım $-1$ sayılır. @fig:coord-components içindeki resimde $\mathbf{v}$ vektörü 4 adım sağa ve 3 adım yukarı gider, yani $\mathbf{v} = 4\mathbf{e}_1 + 3\mathbf{e}_2 = (4, 3)$.

::: figure fig:coord-components {fig=s23-coord-components width=0.9}
Üç adımda bileşenler. (a) $\mathbf{v}$ vektörü ve iki birim vektör $\mathbf{e}_1$ ile $\mathbf{e}_2$. (b) $\mathbf{e}_1$'in dört kopyası uç uca eklenince $4\mathbf{e}_1$ olur. (c) Sonra $\mathbf{e}_2$'nin üç kopyası $3\mathbf{e}_2$ olur ve $4\mathbf{e}_1 + 3\mathbf{e}_2 = \mathbf{v}$ elde edilir.
:::

Özel olarak $\mathbf{e}_1 = (1, 0)$, $\mathbf{e}_2 = (0, 1)$ ve [[zero-vector>]] de $\mathbf{0} = (0, 0)$ olur.

::: remark rem:coord-ij
Birçok okul kitabı ve fizik kitabı $\mathbf{e}_1$ ve $\mathbf{e}_2$ yerine $\mathbf{i}$ ve $\mathbf{j}$ yazar. Bu kitap, Bölüm 6'dan itibaren, $i$ harfini karesi $-1$ olan sayı için ayırır. $\mathbf{e}_1$ ve $\mathbf{e}_2$ adları ayrıca kolayca genişler: uzayda üçüncü bir $\mathbf{e}_3$ vektörü vardır, A1 Doğrusal Cebir'de ise ihtiyaç duyduğumuz kadar vektör vardır.
:::

## Eşit vektörler

@eq:coord-split ayrışımı tek olduğundan, bir vektörün yalnızca bir bileşen çifti vardır. Bu, eşit vektörler için resim kullanmayan bir test verir.

::: proposition prop:coord-equal (Eşit vektörlerin bileşenleri eşittir)
$\mathbf{u} = (u_1, u_2)$ ve $\mathbf{v} = (v_1, v_2)$ olsun. O zaman ancak ve ancak $u_1 = v_1$ ve $u_2 = v_2$ ise $\mathbf{u} = \mathbf{v}$ olur.
:::

::: proof
Bileşenler eşitse $\mathbf{u} = u_1\mathbf{e}_1 + u_2\mathbf{e}_2 = v_1\mathbf{e}_1 + v_2\mathbf{e}_2 = \mathbf{v}$ olur. $\mathbf{u} = \mathbf{v}$ ise $u_1\mathbf{e}_1 + u_2\mathbf{e}_2$ ve $v_1\mathbf{e}_1 + v_2\mathbf{e}_2$ aynı vektörün iki ayrışımıdır. @thm:two-directions teoremindeki teklikten $u_1 = v_1$ ve $u_2 = v_2$ bulunur.
:::

::: lean prop:coord-equal
:::

Yani düzlemde bir vektör denklemi, iki sayı denklemiyle aynıdır. Vektörlerin emekten tasarruf sağlamasının nedeni budur: bir vektör satırı iki sayı satırını taşır.

## Bileşenlerle toplam ve katlar

Girişteki robot emirleri sayı sayı topluyordu. Sıradaki önerme bunun her zaman doğru olduğunu söyler.

::: proposition prop:coord-rules (Bileşenler için kurallar)
$\mathbf{u} = (u_1, u_2)$ ve $\mathbf{v} = (v_1, v_2)$ olsun ve $t$ bir sayı olsun. O zaman
$$ \begin{bmatrix} u_1 \\ u_2 \end{bmatrix} + \begin{bmatrix} v_1 \\ v_2 \end{bmatrix} = \begin{bmatrix} u_1 + v_1 \\ u_2 + v_2 \end{bmatrix}, \qquad t\begin{bmatrix} v_1 \\ v_2 \end{bmatrix} = \begin{bmatrix} t v_1 \\ t v_2 \end{bmatrix}. $$ {#eq:coord-rules}
:::

::: proof
Bölüm 1'deki toplama ve katlar kurallarını kullanırız (@thm:addition-rules ve @prop:multiple-rules). Bu kurallar terimlerin sırasını değiştirmemize ve onları toplamamıza izin verir:
$$ \mathbf{u} + \mathbf{v} = (u_1\mathbf{e}_1 + u_2\mathbf{e}_2) + (v_1\mathbf{e}_1 + v_2\mathbf{e}_2) = (u_1 + v_1)\mathbf{e}_1 + (u_2 + v_2)\mathbf{e}_2. $$
Yani $\mathbf{u} + \mathbf{v}$'nin bileşenleri $u_1 + v_1$ ve $u_2 + v_2$'dir. Aynı biçimde $t\mathbf{v} = t(v_1\mathbf{e}_1 + v_2\mathbf{e}_2) = (t v_1)\mathbf{e}_1 + (t v_2)\mathbf{e}_2$ olur.
:::

::: lean prop:coord-rules
:::

@fig:coord-sum içindeki resim birinci kuralı bir ızgara üzerinde gösteriyor. $\mathbf{u}$ ve $\mathbf{v}$'nin sağa doğru adımları $\mathbf{u} + \mathbf{v}$'nin sağa doğru adımlarına toplanır, yukarı doğru adımlar da aynı biçimde toplanır.

::: figure fig:coord-sum {fig=s23-coord-sum width=0.6}
Bir ızgara üzerinde $(4, 1) + (1, 3) = (5, 4)$ toplamı. Sağa doğru adımlar toplanır, $4 + 1 = 5$, yukarı doğru adımlar da toplanır, $1 + 3 = 4$.
:::

Bu iki kuraldan ters vektörü ve farkı elde ederiz: $-\mathbf{v} = (-1)\mathbf{v} = (-v_1, -v_2)$ ve $\mathbf{u} - \mathbf{v} = (u_1 - v_1, u_2 - v_2)$.

::: example ex:coord-combination
$\mathbf{u} = (2, -1)$ ve $\mathbf{v} = (-3, 4)$ olsun. O zaman
$$ 2\mathbf{u} - 3\mathbf{v} = \begin{bmatrix} 4 \\ -2 \end{bmatrix} - \begin{bmatrix} -9 \\ 12 \end{bmatrix} = \begin{bmatrix} 13 \\ -14 \end{bmatrix}. $$
Vektörleri sütun olarak yazın ve işaretleri parantez içinde tutun. Bu tür toplamlardaki hataların çoğu işaret hatasıdır.
:::

## Bir vektörü başka iki vektörle yazmak

Bölüm 1'deki @thm:two-directions teoremi, paralel olmayan iki vektörün düzlemin her vektörüne ulaştığını söylüyordu. Sayıların nasıl bulunacağını söylemiyordu. Bileşenlerle onları iki denklem çözerek buluruz.

::: example ex:coord-decompose
$\mathbf{w} = (7, 0)$ vektörünü $\mathbf{u} = (1, 2)$ ve $\mathbf{v} = (3, -1)$ vektörlerinin bir bileşimi olarak yazın.

$a\mathbf{u} + b\mathbf{v} = \mathbf{w}$ olacak şekilde $a$ ve $b$ sayılarını arıyoruz. @prop:coord-rules ve @prop:coord-equal önermelerine göre bu vektör denklemi şu denklem çiftidir:
$$ a + 3b = 7, \qquad 2a - b = 0. $$
İkinci denklem $b = 2a$ verir. O zaman birinci denklem $a + 6a = 7$ verir, yani $a = 1$ ve $b = 2$. Kontrol edin: $(1, 2) + 2(3, -1) = (1 + 6, 2 - 2) = (7, 0)$. @fig:coord-decompose içindeki resim sonucu ızgara üzerinde bir yol olarak gösteriyor.
:::

::: figure fig:coord-decompose {fig=s23-coord-decompose width=0.6}
$\mathbf{w} = (7, 0)$ vektörü, $\mathbf{u} = (1, 2)$ ve $\mathbf{v} = (3, -1)$ ile $\mathbf{u} + 2\mathbf{v}$ olarak: önce $\mathbf{u}$'nun bir oku, sonra $\mathbf{v}$'nin iki oku, uç uca.
:::

@ex:coord-decompose örneğindeki denklem çifti [[linear-system>|iki doğrusal denklemden oluşan bir sistem]]dir. A1 Doğrusal Cebir'de aynı soru, daha çok vektör ve daha çok bileşenle, yok etme yöntemine götürür.

::: pitfall pit:coord-order (Bileşenlerin sırası)
$(4, 3)$ vektörü $(3, 4)$ vektörü değildir. Birinci bileşen her zaman $x$ ekseni boyunca $\mathbf{e}_1$ ile, ikinci bileşen $\mathbf{e}_2$ ile gider. Bir okun adımlarını bu sırayla okuyun: önce sağa ya da sola, sonra yukarı ya da aşağı.
:::

::: check chk:coord-components
1. $(1, 5)$ ızgara noktasından $(4, 2)$ ızgara noktasına giden okun bileşenlerini okuyun.
2. $\mathbf{u} = (3, -2)$ ve $\mathbf{v} = (-1, 5)$ olsun. $\mathbf{u} + 2\mathbf{v}$ ve $3\mathbf{u} - \mathbf{v}$ vektörlerini hesaplayın.
3. $(x + 1, 4) = (3, 2y)$ olacak şekilde $x$ ve $y$ değerlerini bulun.
:::
