---
title: Rasyonel kök teoremi
source: content/S17-functions-and-graphs/09-rational-roots/02-rrt-theorem.md
source_hash: "7bf1895c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılıştaki $f(x) = 2x^3 + 3x^2 - 8x + 3$ polinomunun $\frac{1}{2}$ kökü vardır ve bu kök bir tam sayı değildir. Böyle bir kök hakkında ne söyleyebiliriz? $\frac{p}{q}$ kesrinin bir kök olduğunu varsayın. Bu kesri $f$'de yerine koyun ve $q^3$ ile çarpın:
$$ 2p^3 + 3p^2q - 8pq^2 + 3q^3 = 0. $$
Sonuncu dışındaki her terimde $p$ çarpanı vardır, ilki dışındaki her terimde de $q$ çarpanı vardır. O hâlde
$$ 3q^3 = -p\left(2p^2 + 3pq - 8q^2\right), \qquad 2p^3 = -q\left(3p^2 - 8pq + 3q^2\right). $$
Demek ki $p$, $3q^3$'ü böler ve $q$, $2p^3$'ü böler. Kesir en sade biçimdeyse $p$ ile $q$'nun ortak asal çarpanı yoktur. Bu yüzden $q^3$ ve $p^3$ çarpanları bölmelerde bir işe yaramaz ve $p$'nin 3'ü, $q$'nun 2'yi böleceğini bekleriz. Aşağıdaki lemma bu adımı kesin hâle getirir.

## Aralarında asal sayılar üzerine bir lemma

S10'dan hatırlayın: iki tam sayının tek pozitif ortak böleni 1 ise bu sayılar aralarında asaldır. Bölünebilirlik işaretlere bağlı değildir: “$b$, $m$'yi böler”, “$-b$, $m$'yi böler” ve “$b$, $-m$'yi böler” ifadelerinden biri doğruysa diğerleri de doğrudur.

::: lemma lem:rrt-coprime (Aralarında asal bir çarpan işe yaramaz)
$b$, $c$ ve $m$ tam sayılar olsun ve $b \ne 0$ olsun. $b$ ile $c$ aralarında asalsa ve $b$, $cm$'yi bölüyorsa $b$, $m$'yi böler.
:::

::: proof
İşaretler önemli değildir, bu yüzden $b > 0$ alabiliriz. $b$'nin tekrarlarıyla birlikte sayılan asal çarpanlarının sayısı $k$ üzerinden tümevarım kullanırız. Örneğin $12 = 2 \cdot 2 \cdot 3$ için $k = 3$'tür.

$k = 0$ ise $b = 1$'dir ve 1, $m$'yi böler.

Şimdi $k \ge 1$ olsun ve lemmanın $k - 1$ asal çarpanı olan her pozitif sayı için doğru olduğunu varsayın. $P$, $b$'nin bir asal çarpanı olsun ve $b = Pb'$ yazın. O zaman $b'$'nün $k - 1$ asal çarpanı vardır. $P$, $b$'yi böldüğü ve $b$, $cm$'yi böldüğü için $P$ asalı $cm$'yi böler. @prop:prm-euclid, $|c|$ ve $|m|$ doğal sayıları için kullanılırsa, $P$ asalı $c$'yi ya da $m$'yi böler. $c$'yi bölmez: aksi hâlde $P$, $b$ ile $c$'nin 1'den büyük bir ortak böleni olurdu. Demek ki $P$, $m$'yi böler ve $m = Pm'$ yazabiliriz.

Şimdi $Pb'$, $cPm'$'yü böler, yani bir $e$ tam sayısı için $cPm' = Pb'e$ olur. $P \ne 0$ sadeleştirilirse $cm' = b'e$ elde edilir, yani $b'$, $cm'$'yü böler. $b'$ ile $c$'nin her ortak böleni $b$ ile $c$'yi de böler, bu yüzden $b'$ ile $c$ aralarında asaldır. Tümevarım varsayımına göre $b'$, $m'$'yü böler. O zaman $b = Pb'$, $Pm' = m$'yi böler.
:::

Lemmayı art arda birkaç kez kullanırız. $b$ ile $c$ aralarında asalsa ve $b$, $c^km$'yi bölüyorsa lemma önce $b$'nin $c^{k-1}m$'yi, sonra $c^{k-2}m$'yi böldüğünü verir ve $k$ adımdan sonra $b$'nin $m$'yi böldüğü sonucuna varılır.

## Teorem

::: theorem thm:rrt-rational-root (Rasyonel kök teoremi)
$f(x) = a_nx^n + a_{n-1}x^{n-1} + \cdots + a_1x + a_0$, tam sayı katsayılı bir polinom olsun; $n \ge 1$ ve $a_n \ne 0$ olsun. $p$ ve $q$, $q > 0$ olan aralarında asal tam sayılar olsun. $\frac{p}{q}$, $f$'nin bir kökü ise $p$, sabit terim $a_0$'ı böler ve $q$, baş katsayı $a_n$'yi böler. Bu ifadeye **rasyonel kök teoremi** denir.
:::

::: proof
$f\left(\frac{p}{q}\right) = 0$ eşitliğini $q^n$ ile çarpın. $a_k\left(\frac{p}{q}\right)^k$ terimi $a_kp^kq^{n-k}$ olur, yani
$$ a_np^n + a_{n-1}p^{n-1}q + \cdots + a_1pq^{n-1} + a_0q^n = 0. $$
Sonuncu dışındaki bütün terimlerde $p$ çarpanı vardır. O hâlde
$$ a_0q^n = -p\left(a_np^{n-1} + a_{n-1}p^{n-2}q + \cdots + a_1q^{n-1}\right). $$
Parantez bir tam sayıdır, bu yüzden $p$, $a_0q^n$'yi böler. $p = 0$ ise bu eşitlikten $a_0 = 0$ çıkar ve 0, 0'ı böler. $p \ne 0$ ise $p$ ile $q$ aralarında asaldır ve @lem:rrt-coprime, $n$ kez kullanılırsa $p$'nin $a_0$'ı böldüğünü verir.

Aynı biçimde, ilki dışındaki bütün terimlerde $q$ çarpanı vardır:
$$ a_np^n = -q\left(a_{n-1}p^{n-1} + a_{n-2}p^{n-2}q + \cdots + a_0q^{n-1}\right). $$
Demek ki $q$, $a_np^n$'yi böler. $q$ ile $p$ aralarında asal olduğu için @lem:rrt-coprime, $n$ kez kullanılırsa $q$'nun $a_n$'yi böldüğünü verir.
:::

Her rasyonel sayı, $q > 0$ olmak üzere en sade biçimde bir $\frac{p}{q}$ kesri olarak yazılabilir (@prop:gcl-simplest). Bu yüzden teorem, her rasyonel kökü içeren sonlu bir liste verir: $p$, $a_0$'ın pozitif bir böleni ve $q$, $a_n$'nin pozitif bir böleni olmak üzere $\pm\frac{p}{q}$ kesirleri. Burada $a_0 \ne 0$ gerekir. $a_0 = 0$ ise önce Kısım 1'deki gibi $x$ çarpanını ayırırız.

::: example ex:rrt-opening-list (Açılıştaki denklem)
$f(x) = 2x^3 + 3x^2 - 8x + 3$ için pay $p$, 3'ü böler ve payda $q$, 2'yi böler. $p \in \{1, 3\}$, $q \in \{1, 2\}$ ve iki işaretle sekiz aday elde ederiz, bunlar @fig:rrt-candidates içinde düzenlenmiştir:
$$ \pm 1, \quad \pm 3, \quad \pm\tfrac{1}{2}, \quad \pm\tfrac{3}{2}. $$
Bunları deneriz. $f(1) = 2 + 3 - 8 + 3 = 0$ ve $f(-3) = -54 + 27 + 24 + 3 = 0$. Ayrıca
$$ f\left(\tfrac{1}{2}\right) = \tfrac{2}{8} + \tfrac{3}{4} - 4 + 3 = 0. $$
Demek ki kökler 1, $-3$ ve $\frac{1}{2}$'dir ve $f(x) = (x - 1)(x + 3)(2x - 1)$ olur. Katsayılar tam sayı kalsın ve baş katsayı 2 olsun diye çarpan $x - \frac{1}{2}$ değil, $2x - 1$'dir.
:::

::: figure fig:rrt-candidates {fig=s17-rrt-candidates width=0.8}
$2x^3 + 3x^2 - 8x + 3$ için adaylar. Üst satırın paydası 1, alt satırın paydası 2'dir. Paylar iki işaretle 1 ve 3'tür. $-3$, 1 ve $\frac{1}{2}$ kökleri dolu gösterilmiştir.
:::

## Monik polinomlar

Baş katsayısı 1 olan polinoma [[monic-polynomial|monik]] polinom denir. O zaman bir kökün paydası 1'i bölmelidir.

::: corollary cor:rrt-monic (Monik bir polinomun rasyonel kökleri)
$f$, tam sayı katsayılı monik bir polinom olsun. O zaman $f$'nin her rasyonel kökü bir tam sayıdır ve sabit terim 0 değilse sabit terimi böler.
:::

::: proof
Bir rasyonel kökü, $q > 0$ olmak üzere en sade biçimde $\frac{p}{q}$ diye yazın. @thm:rrt-rational-root gereğince $q$, baş katsayı 1'i böler. Demek ki $q = 1$'dir ve kök $p$ tam sayısıdır. $a_0 \ne 0$ ise aynı teoreme göre $p$, $a_0$'ı böler.
:::

::: example ex:rrt-monic (Rasyonel kökü olmayan monik üçüncü dereceden bir polinom)
$f(x) = x^3 - 3x + 1$ olsun. @cor:rrt-monic gereğince bir rasyonel kök, 1'i bölen bir tam sayıdır, yani 1 ya da $-1$'dir. Ama $f(1) = 1 - 3 + 1 = -1$ ve $f(-1) = -1 + 3 + 1 = 3$. Demek ki $f$'nin rasyonel kökü yoktur.

@fig:rrt-monic, $f$'nin yine de üç gerçek kökü olduğunu gösterir. Bunlar yaklaşık $-1.88$, $0.35$ ve $1.53$'tür ve üçü de irrasyoneldir. $f(0) = 1$, $f(1) = -1$ ve $f(2) = 3$ değerlerinden 0 ile 1 arasında ve 1 ile 2 arasında işaret değişimi görürüz. Kısım 5'te olağan formüllerin bu kökleri neden sade bir biçimde vermediğini göreceğiz.
:::

::: figure fig:rrt-monic {fig=s17-rrt-monic width=0.8}
$f(x) = x^3 - 3x + 1$ fonksiyonunun grafiği. Tek adaylar $\pm 1$'dir ve değerler $f(-1) = 3$, $f(1) = -1$'dir. Grafik $x$ eksenini irrasyonel sayılarda üç kez keser.
:::

## En sade biçim

::: example ex:rrt-lowest-terms (Teorem ne zaman kullanılamaz: en sade biçimde olmayan bir kesir)
$\frac{2}{4}$ sayısı $f(x) = 2x - 1$ polinomunun bir köküdür. Ama pay 2, sabit terim $-1$'i bölmez ve payda 4, baş katsayı 2'yi bölmez. Bu teoremle çelişmez, çünkü $\frac{2}{4}$ en sade biçimde değildir. En sade biçimi $\frac{1}{2}$'dir ve 1, $-1$'i, 2 de 2'yi böler.
:::

::: pitfall pit:rrt-candidates-not-roots (Aday, kök demek değildir)
Teorem, kök olabilecek sayıların bir listesini verir. Bunlardan herhangi birinin kök olduğunu söylemez. $x^3 - 3x + 1$ için liste $\pm 1$'dir ve hiçbiri kök değildir. Her aday denenmelidir. Hiçbir aday denemeyi geçmezse polinomun rasyonel kökü yoktur. Yine de irrasyonel kökleri olabilir.
:::

::: check chk:rrt-theorem
1. $3x^3 - x^2 + 6x - 2$ için adayları listeleyin ve rasyonel kökü bulun.
2. Tam sayı katsayılı bir polinomun baş katsayısı 6 ve sabit terimi 10'dur. $\frac{5}{3}$, $\frac{2}{5}$, $\frac{5}{6}$ ve $\frac{1}{4}$ sayılarından hangileri kök olabilir?
3. $x^4 + 3x^2 + 7x - 1$ polinomunun rasyonel kökü olmadığını gösterin.
:::
