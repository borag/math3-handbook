---
title: "Hiç ortaya çıkmayan bir merdiven"
source: content/F8-model-theory/12-stability-forking/01-stbl-opening.md
source_hash: "dd60ea65"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde $T$, bir $\mathcal{L}$ dilinde, sonsuz modelleri olan bir [[complete-theory|tam teoridir]]. $x, y, z$ harfleri değişken sıralılarının, $a, b, c$ harfleri eleman sıralılarının yerini tutar. Bunu gösterimde belirtmeyiz. Bir $\varphi(x, y)$ formülünde $x$ sıralısı bir nesnenin, $y$ sıralısı bir parametrenin yerini tutar. Demek ki $\varphi(x, b)$ her $b$ için bir küme tanımlar.

$\mathfrak{M}$ bir yapı olsun. $\mathfrak{M}$ içinde $\varphi(x, y)$ için *uzunluğu* $n$ olan bir *merdiven*, $\mathfrak{M}$ içindeki öyle $a_1, \dots, a_n$ ve $b_1, \dots, b_n$ sıralılarından oluşur ki $1$'den $n$'ye kadar olan bütün $i, j$ için
$$ \mathfrak{M} \models \varphi(a_i, b_j) \quad \text{ancak ve ancak} \quad i < j . $$
$\varphi$'nin bu sıralılar üzerindeki tablosunda köşegenin üstünde birler, köşegende ve onun altında sıfırlar vardır. Uzunluğu $n$ olan bir merdiven varsa, daha küçük her uzunlukta bir merdiven vardır: son sıralıları atın.

::: example ex:stbl-first-staircases (Sıra, eşitlik ve vektörler)
$(\mathbb{Z}, <)$ içinde $x < y$ formülünün her uzunlukta merdiveni vardır. $a_i = b_i = i$ alın.

$E$ bir denklik bağıntısı olsun ve $\varphi(x, y)$, $x$'in $y$ ile $E$ bağıntısında olduğunu söylesin. Üç sınıf, uzunluğu $2$ olan bir merdiven verir: $a_1$ ile $b_2$'yi bir sınıfa, $b_1$'i ikinci bir sınıfa ve $a_2$'yi üçüncü bir sınıfa koyun. Hiçbir merdivenin uzunluğu $3$ değildir. Öyle bir merdivende $a_1 \mathrel{E} b_2$, $a_1 \mathrel{E} b_3$ ve $a_2 \mathrel{E} b_3$ geçerli olurdu. O zaman $a_2$ ve $b_2$, $a_1$'in sınıfındadır ve $a_2 \mathrel{E} b_2$ de geçerlidir. Oysa tablonun bu yerinde bir $0$ vardır.

Bu, eşitliği kapsar. Vektörleri de kapsar. Bir vektör uzayında bir $c$ vektörünü sabit tutun ve $\varphi(x, y)$, $x - y$'nin $c$'nin bir katı olduğunu söylesin. Bu, sınıfları $c$'den geçen doğrunun yan kümeleri olan bir denklik bağıntısıdır. Demek ki uzayda böyle en az üç yan küme varsa en uzun merdivenin uzunluğu $2$'dir.
:::

Noktalar ve doğrular için sınır $3$'tür. Doğruyu, noktası $(x_1, x_2)$ ve parametresi $(y_1, y_2)$ olmak üzere $x_2 = y_1 x_1 + y_2$ biçiminde yazın. Uzunluğu $4$ olan bir merdiven olduğunu varsayalım. $a_1$ ve $a_2$ noktalarının ikisi de $b_3$ ve $b_4$ doğrularının üzerindedir. Bunlar farklı noktalardır, çünkü $a_1$, $b_2$'nin üzerindedir ve $a_2$ değildir. İki farklı nokta en çok bir doğrunun üzerindedir, dolayısıyla $b_3 = b_4$ olur. Ama $a_3$, $b_4$'ün üzerindedir ve $b_3$'ün üzerinde değildir. Bu bir çelişkidir.

Bu akıl yürütme doğrularla ilgili bir olgu kullanır. Bir sonraki her denklemde işler. Bir matrisin [[rank-of-matrix|rankını]] sayar.

::: proposition prop:stbl-polynomial (Bir denklemin merdivenleri)
$K$ bir cisim olsun; $g_1, \dots, g_N$ ve $h_1, \dots, h_N$, $X$ ve $Y$ kümelerinden $K$'ye fonksiyonlar olsun. O zaman $X$ ile $Y$ arasındaki
$$ g_1(x) h_1(y) + \dots + g_N(x) h_N(y) = 0 $$
bağıntısı için bir merdivenin uzunluğu en çok $N$'dir.
:::

::: proof
$f(x, y)$ soldaki toplam olsun ve $a_1, \dots, a_n$ ile $b_1, \dots, b_n$ bir merdiven olsun. Elemanları $f(a_i, b_j)$ olan $n \times n$ $F$ matrisini ele alın. Köşegenin üstündeki elemanları $0$'dır, köşegendeki elemanları ise $0$ değildir. Demek ki $F$ alt üçgendir ve determinantı köşegen elemanlarının çarpımıdır; bu çarpım $0$ değildir (@prop:triangular-det). Demek ki $F$'nin $n$ sütunu bağımsızdır.

$v_k$, elemanları $g_k(a_1), \dots, g_k(a_n)$ olan sütun olsun. $F$'nin $j$ numaralı sütunu $h_1(b_j) v_1 + \dots + h_N(b_j) v_N$'dir. Demek ki $F$'nin bütün sütunları $v_1, \dots, v_N$'nin gerdiği uzayın içindedir. Bu uzayın boyutu en çok $N$'dir. Dolayısıyla $n \leq N$ olur.
:::

$K$ üzerindeki her $f(x, y)$ polinomu bu biçimdedir: $x$'e göre aynı monomu içeren terimleri toplayın. Demek ki $N$, $f$ içinde geçen $x$ monomlarının sayısı olabilir. $x_2 - y_1 x_1 - y_2 = 0$ doğrusu için bunlar $x_2$, $x_1$ ve $1$'dir. Önerme $3$ sınırını verir ve @exr:stbl-half-graph bu sınıra ulaşan bir merdiven ister.

::: example ex:stbl-circles (Noktalar ve çemberler)
Merkezi $(y_1, y_2)$ ve yarıçapının karesi $y_3$ olan çemberin denklemi şudur:
$$ (x_1^2 + x_2^2) - 2 y_1 x_1 - 2 y_2 x_2 + (y_1^2 + y_2^2 - y_3) = 0 . $$
Burada, noktanın $x_1^2 + x_2^2$, $x_1$, $x_2$ ve $1$ fonksiyonlarıyla $N = 4$'tür. Demek ki noktaların ve çemberlerin bir tablosunda uzunluğu $5$ olan bir merdiven yoktur. $\mathbb{R}$ üzerinde uzunluğu $4$ olan bir merdiven vardır. Bir doğru üzerinde olmayan üç nokta alın. Sonra bunların hiçbirinden, birinden, ikisinden ve üçünden geçen çemberler ile dört çemberden hiçbirinin üzerinde olmayan dördüncü bir nokta alın.
:::

Bir $g(x) = h(y)$ denklemi, $g(x) \cdot 1 - 1 \cdot h(y) = 0$ ile $N = 2$ durumudur. Demek ki uzunluğu $3$ olan bir merdiveni yoktur.

Denklemler için bir sınır, henüz bütün formüller için bir sınır değildir, çünkü bir formül “ya da”, “değil” ve niceleyiciler de kullanabilir. Niceleyiciler zarar verebilir. $\mathbb{R}$ cisminde
$$ \exists z \, (z \neq 0 \wedge x + z^2 = y) $$
formülü $x < y$ der, dolayısıyla her uzunlukta merdiveni vardır. Cisimlerin dilinde hiçbir sıralama yoktur, yine de bir sıralama ortaya çıkar. $\mathbb{C}$ cisminde aynı formül yalnızca $x \neq y$ der. @cor:stbl-first-stable, $\mathbb{C}$ içinde her uzunlukta merdiveni olan hiçbir formül bulunmadığını gösterir.

::: pitfall pit:stbl-both-directions
Bir merdiven, birler kadar sıfırlar da ister. $x = x$ formülü bütün ikililer için doğrudur, dolayısıyla tablosunun her yerinde $1$ vardır ve uzunluğu $1$ olan bir merdiveni yoktur: $i = j = 1$ için tablodaki değer $0$ olmak zorundadır. Birlerle dolu büyük bir tablo, bir sıralamanın işareti değildir.
:::

::: check chk:stbl-opening

1. Sonsuz bir kümede $x \neq y$ formülü için en uzun merdivenleri bulun.
2. $K$ bir cisim ve $\varphi(x, y)$, $x_1 y_1 + x_2 y_2 = 1$ olsun. @prop:stbl-polynomial hangi sınırı verir?
3. Bir çizgede $\varphi(x, y)$, $x$ ile $y$ arasında bir ayrıt olduğunu söylesin. Uzunluğu $3$ olan bir merdiveni altı köşeli bir çizge olarak betimleyin.
:::
