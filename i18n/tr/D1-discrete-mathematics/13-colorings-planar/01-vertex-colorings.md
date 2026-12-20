---
title: Köşe boyamaları ve kromatik sayı
source: content/D1-discrete-mathematics/13-colorings-planar/01-vertex-colorings.md
source_hash: "a95e23ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir okul bir hafta içinde altı sınav yapıyor: matematik, fizik, kimya, biyoloji, tarih ve sanat. Ortak öğrencisi olan iki sınav aynı anda yapılamaz. Matematiğin diğer beş sınavın her biriyle ortak bir öğrencisi var. Diğer beş sınavın çevresinde bir çatışma halkası var: fizik ile kimya, kimya ile biyoloji, biyoloji ile tarih, tarih ile sanat ve sanat ile fizik. Okulun kaç zaman dilimine ihtiyacı var?

Her sınav için bir köşe ve her çatışma için bir ayrıt içeren bir çizge yapın. Haftanın bir planı her köşeye bir dilim verir ve her ayrıtın iki ucu farklı dilimler almalıdır. Bu, dilimlerin renk olduğu bir çizge boyamasıdır. Soruyu @ex:col-wheel örneğinde yanıtlıyoruz.

## Boyamalar

::: definition def:coloring (Boyama)
$G$, köşe kümesi $V$ olan bir çizge olsun ve $k \ge 1$ bir tam sayı olsun. $G$ çizgesinin $k$ renkli bir **boyama**sı (coloring), ya da $k$-boyaması, $G$'nin her $uv$ ayrıtı için $c(u) \ne c(v)$ olacak biçimde bir $c \colon V \to \{1, \dots, k\}$ fonksiyonudur. $G$ çizgesinin bir $k$-boyaması varsa $G$'ye $k$-boyanabilir denir. Her $i$ rengi için, $i$ renginde olan köşelerin $c^{-1}(i)$ kümesine bir renk sınıfı denir.
:::

Bazı kitaplar bizim anlamımızdaki boyamaya uygun boyama der ve boyama olarak herhangi bir $V \to \{1, \dots, k\}$ fonksiyonuna izin verir. Bu bölümde her boyama uygundur. Bir $k$-boyaması $k$ rengin hepsini kullanmak zorunda değildir, bu yüzden $k$-boyanabilir bir çizge aynı zamanda $(k+1)$-boyanabilirdir.

$n$ köşeli bir çizge $n$-boyanabilirdir, çünkü her köşeye kendine ait bir renk verebiliriz. Bu yüzden bir sonraki tanımdaki en küçük $k$ vardır.

::: definition def:chromatic-number (Kromatik sayı)
En az bir köşesi olan bir $G$ çizgesinin $k$-boyanabilir olduğu en küçük $k$ sayısına $G$'nin **kromatik sayı**sı (chromatic number) denir ve bu sayı $\chi(G)$ ile gösterilir.
:::

$\chi(G) = k$ olduğunu ispatlamak için iki şey yapmanız gerekir. $k$ renkli bir boyama verirsiniz, bu $\chi(G) \le k$ olduğunu gösterir. Sonra $k - 1$ renkli hiçbir boyamanın olmadığını ispatlarsınız, bu da $\chi(G) \ge k$ olduğunu gösterir. İlk yarı tek bir örnektir. İkinci yarı bütün boyamalar hakkında bir önermedir ve bir akıl yürütme gerektirir.

::: example ex:col-first-values (İlk kromatik sayılar)
1. $K_n$ tam çizgesi için $\chi(K_n) = n$ olur. Herhangi iki köşe bir ayrıtla bağlıdır, bu yüzden farklı renkler almaları gerekir ve $n$ renk yeterlidir.
2. En az bir köşesi olan ve hiç ayrıtı olmayan bir çizgenin kromatik sayısı 1'dir: bütün köşeler için tek renk yeter.
3. En az bir ayrıtı olan bir çizgenin kromatik sayısı en az 2'dir, çünkü ayrıtın iki ucu farklıdır.
4. @fig:map-coloring ile gösterilen haritanın kromatik sayısı 4'tür. Resim dört renkli bir boyama verir ve resmin açıklaması üç renge bir engel gösterir; bunu @ex:col-wheel örneğinde açıklıyoruz.
:::

::: example ex:col-not-coloring (Boyama olmayan bir fonksiyon)
$C_4$ döngü çizgesinin köşelerini çevresinde $1, 2, 3, 4$ diye numaralandırın ve onlara $1, 1, 2, 2$ renklerini verin. Bu, köşelerden $\{1, 2\}$ kümesine bir fonksiyondur ama bir boyama değildir: 1 numaralı köşeden 2 numaralı köşeye giden ayrıtın iki ucu da 1 renginde. $1, 2, 1, 2$ renkleri bir 2-boyaması verir, bu yüzden $\chi(C_4) = 2$.
:::

## Klikler ve bağımsız kümeler

Aşağıdaki iki tür köşe kümesi, kromatik sayı için ilk alt sınırları verir.

::: definition def:col-clique-independent (Klikler ve bağımsız kümeler)
$G$ bir çizge olsun. Bir $S$ köşe kümesinin herhangi iki köşesi bir ayrıtla bağlıysa $S$'ye **klik** (clique) denir. $S$'nin hiçbir iki köşesi bir ayrıtla bağlı değilse $S$'ye **bağımsız küme** (independent set) denir. Bir kliğin en büyük eleman sayısına **klik sayısı** denir ve $\omega(G)$ ile gösterilir; bir bağımsız kümenin en büyük eleman sayısına **bağımsızlık sayısı** denir ve $\alpha(G)$ ile gösterilir.
:::

Bir boyamanın her renk sınıfı bir bağımsız kümedir, çünkü bir sınıfın içindeki bir ayrıtın iki ucu aynı renkte olurdu. Yani $k$ renkli bir boyama, köşelerin $k$ bağımsız kümeye bölüntüsüyle aynı şeydir; burada boş parçalara izin veriyoruz.

::: proposition prop:col-lower-bounds (İki alt sınır)
$G$, $n \ge 1$ köşeli bir çizge olsun. O zaman
$$ \chi(G) \ge \omega(G) \qquad \text{ve} \qquad \chi(G) \ge \frac{n}{\alpha(G)} . $$ {#eq:col-lower-bounds}
:::

::: proof
$c$, $k = \chi(G)$ renkli bir boyama olsun. Bir $S$ kliğinin köşeleri ikişer ikişer farklı renktedir, bu yüzden $c$ fonksiyonu $S$ üzerinde bire birdir ve $\lvert S \rvert \le k$ olur. Bu, en büyük bir klik için de geçerlidir, yani $\omega(G) \le k$. İkinci sınır için, $k$ renk sınıfı bağımsız kümelerdir, bu yüzden her birinde en çok $\alpha(G)$ köşe vardır. Bunlar köşe kümesini bölüntülediği için $n \le k \, \alpha(G)$ olur.
:::

::: lean prop:col-lower-bounds
:::

::: example ex:col-wheel (Okulun sınavları)
Sınavların çizgesi $W_5$ tekerleğidir: matematik olan bir merkez, bir $C_5$ döngüsünün beş köşesine bağlıdır. Bir üçgen bir kliktir ve $W_5$ çizgesinde 4 elemanlı bir klik yoktur. Böylece $\omega(W_5) = 3$ olur ve ilk sınır $\chi(W_5) \ge 3$ verir.

Daha iyisini yapabiliriz. $C_5$ içinde bir bağımsız küme en çok 2 köşe içerir, çünkü bir 5-döngüsünün herhangi üç köşesi arasında her zaman iki komşu köşe vardır. Yani $\alpha(C_5) = 2$ olur ve @eq:col-lower-bounds ile $C_5$ döngüsü en az $5/2$, yani 3 renk ister. Merkez döngünün beş köşesinin hepsine bağlıdır, bu yüzden döngünün kullanmadığı bir renge ihtiyaç duyar. Dolayısıyla $\chi(W_5) \ge 4$ olur. Dört renk yeterlidir: döngüyü $1, 2, 1, 2, 3$ ile, merkezi 4 ile boyayın. Okulun dört zaman dilimine ihtiyacı var.
:::

@fig:map-coloring içindeki 4 renkli ülke, aynı biçimde bir $W_5$ tekerleğinin merkezidir. Beş komşusu bir 5-döngüsü oluşturur ve bu yüzden haritanın dört renge ihtiyacı vardır.

$G$ çizgesinin bir alt çizgesi olan bir $H$ çizgesi, $G$'den daha çok renk istemez: $G$'nin bir boyaması, $H$'nin köşelerine kısıtlandığında $H$'nin bir boyaması olur. Yani $\chi(H) \le \chi(G)$ olur. Tekerleğin içindeki döngüyü bu biçimde kullandık. Lean'de Mathlib ile `SimpleGraph.Colorable.mono` bunu boyanabilirlik için söyler.

::: pitfall pit:col-clique-not-enough (Büyük kromatik sayı büyük klik gerektirmez)
Bir çizgenin çok renge yalnızca büyük bir kliği olduğu için ihtiyaç duyduğunu düşünmek akla yatkın gelebilir. $W_5$ tekerleği bunun yanlış olduğunu gösterir: $\omega(W_5) = 3$ ama $\chi(W_5) = 4$. Aradaki fark istediğiniz kadar büyük olabilir. @exr:col-mycielski alıştırmasında hiç üçgeni olmayan, yani $\omega = 2$ olan ve istediğiniz kromatik sayıya sahip çizgeler kuracaksınız.
:::

::: check chk:col-colorings
1. $\chi(C_6)$ değerini bulun; bir boyama ve alt sınır için bir akıl yürütme verin.
2. $K_{3,4}$ tam iki parçalı çizgesinin $\omega$ ve $\alpha$ değerlerini bulun.
3. Bir çizgenin 10 köşesi ve bağımsızlık sayısı 3'tür. @prop:col-lower-bounds bu çizgenin kromatik sayısı hakkında ne söylüyor?
:::
