---
title: "Kareler toplamı için iki ispat"
source: content/S20-sequences-and-series/09-squares-and-cubes/02-sqc-squares-proof.md
source_hash: "7123d0fd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tabanı kare olan bir top yığınının bir adı vardır. Manavlar bu yığını portakallarla kurar, eski kalelerde de top gülleleriyle kurulurdu.

::: definition def:sqc-pyramidal (Kare piramit sayısı)
$n \ge 1$ bir doğal sayı olsun. $n$. **kare piramit sayısı** şudur:

$$ P_n = 1^2 + 2^2 + \dots + n^2 = \sum_{k=1}^{n} k^2. $$

Bu sayı, $n$ katlı bir piramitteki top sayısıdır. Bu piramitte üstten $k$. kat, $k$'ye $k$'lik bir top karesidir.
:::

@fig:sqc-layers içindeki resim, 4 katlı bir piramidin katlarını gösteriyor.

::: figure fig:sqc-layers {fig=s20-sqc-layers width=0.6}
4 katlı bir piramidin dört katı, yukarıdan görünüş. Katlarda 1, 4, 9 ve 16 top var, bu yüzden piramitte $P_4 = 30$ top vardır.
:::

İlk kare piramit sayıları 1, 5, 14, 30, 55, 91'dir. Üçgensel sayılar doğal sayıların toplamlarıdır. Bunun gibi, her kare piramit sayısı da belli bir yere kadar olan [[square-number|kare sayıların]] toplamıdır.

## Tümevarımla bir ispat

::: theorem thm:sqc-squares (İlk n karenin toplamı)
Her $n \ge 1$ doğal sayısı için şu eşitlik geçerlidir:

$$ 1^2 + 2^2 + \dots + n^2 = \frac{n(n + 1)(2n + 1)}{6}. $$
:::

::: proof
@thm:dmn-principle teoremindeki gibi [[mathematical-induction|tümevarımla ispat]] kullanırız. $P(n)$, teoremin ifadesi olsun.

[[induction-base|Başlangıç adımı]]. $n = 1$ için sol taraf $1^2 = 1$, sağ taraf $\frac{1 \cdot 2 \cdot 3}{6} = 1$'dir.

[[induction-step|Tümevarım adımı]]. $n \ge 1$ olsun ve $1^2 + \dots + n^2 = \frac{n(n + 1)(2n + 1)}{6}$ olduğunu varsayalım. Bu, [[induction-assumption|tümevarım hipotezidir]]. $1^2 + \dots + n^2 + (n + 1)^2 = \frac{(n + 1)(n + 2)(2n + 3)}{6}$ olduğunu göstermeliyiz. Tümevarım hipotezine göre sol taraf şudur:

$$ \frac{n(n + 1)(2n + 1)}{6} + (n + 1)^2 = \frac{(n + 1)\left(n(2n + 1) + 6(n + 1)\right)}{6} = \frac{(n + 1)(2n^2 + 7n + 6)}{6}. $$

$(n + 2)(2n + 3) = 2n^2 + 7n + 6$ olduğundan bu, sağ taraftır.

Tümevarımla, $P(n)$ her $n \ge 1$ için doğrudur.
:::

Adımda, çarpmadan önce $n + 1$ ortak çarpanını dışarı aldık. Bu, sayıları küçük tutar ve sağ tarafın gerektirdiği $n + 1$ çarpanını gösterir. Parantezleri açmadan önce yeni terimin ve eski toplamın ortak çarpanlarını arayın.

Tümevarımla ispat formülü doğrular. Formülün nereden geldiğini söylemez. Sonraki ispat, $2n + 1$ çarpanının neden ortaya çıktığını gösterir.

## Üç sayı üçgeni

Bir üçgenin $k$. satırına $k$ sayısını $k$ kez yazın. $n = 4$ için satırlar $1$; $2, 2$; $3, 3, 3$; $4, 4, 4, 4$ olur. $k$. satırdaki sayıların toplamı $k \cdot k = k^2$'dir, bu yüzden bütün üçgenin toplamı $P_n$'dir. Şimdi üçgeni başka bir kenarı altta olacak biçimde çevirin, sonra bir kez daha çevirin (@fig:sqc-triangles).

::: figure fig:sqc-triangles {fig=s20-sqc-triangles width=0.95}
$n = 4$ için üç sayı üçgeni. (a) üçgeninde $k$. satırda $k$ sayısı $k$ kez yazılıdır. (b) ve (c) üçgenleri, (a) üçgeninin çevrilmiş hâlleridir, bu yüzden her birinin toplamı da $1 + 4 + 9 + 16 = 30$'dur. (d) üçgeninde her yerde, üç üçgenin o yerdeki sayılarının toplamı yazılıdır ve bu toplam her zaman 9'dur.
:::

::: proposition prop:sqc-three (Üç üçgen)
Her $n \ge 1$ doğal sayısı için $3P_n = (2n + 1)\,T_n$ olur.
:::

::: proof
Üçgendeki her yeri iki sayıyla adlandırın: yukarıdan sayılan satır numarası $i$ ve satırdaki sıra numarası $j$; burada $1 \le j \le i \le n$ olur. Toplam $1 + 2 + \dots + n = T_n$ yer vardır. Üç üçgeni şöyle doldurun:

$$ A(i, j) = i, \qquad B(i, j) = n - (i - j), \qquad C(i, j) = n - (j - 1). $$

$A$ üçgeninde $k$ sayısı $k$. satırı doldurur, yani $k$ kez yazılır. $B$ üçgeninde $k$ sayısı, $i - j = n - k$ olan yerleri doldurur. Bunlar $j = 1, \dots, k$ için $(n - k + j, j)$ yerleridir, yani $k$ yine $k$ kez yazılır. $C$ üçgeninde $k$ sayısı, $j = n - k + 1$ olan yerleri doldurur. Bunlar $i = n - k + 1, \dots, n$ satırlarındadır: yine $k$ yer. Böylece her üçgenin toplamı $\sum_{k=1}^{n} k \cdot k = P_n$ olur.

Her yerde $A + B + C = i + n - i + j + n - j + 1 = 2n + 1$ olur. Yani üç üçgen birlikte $T_n$ yer içerir, her yerde toplam $2n + 1$'dir ve $3P_n = (2n + 1)T_n$ olur.
:::

3'e bölün ve $T_n = \frac{n(n + 1)}{2}$ yazın: $P_n = \frac{(2n + 1)n(n + 1)}{6}$ buluruz. Bu, bir kez daha @thm:sqc-squares teoremidir. Bu ispat, @fig:sqc-ratio içindeki resimde gördüğümüz $\frac{P_n}{T_n} = \frac{2n + 1}{3}$ oranını da açıklar.

## Aralığın bir parçası üzerinden toplamlar

Formül ve @prop:sig-split içindeki bölme kuralıyla, doğal sayıların herhangi bir aralığındaki kareleri toplayabiliriz.

::: example ex:sqc-part-range (11'den 20'ye kadar kareler)
@prop:sig-split önermesine göre şu eşitlik geçerlidir:

$$ \sum_{k=11}^{20} k^2 = P_{20} - P_{10} = 2870 - 385 = 2485. $$

İkinci toplam, aralığın başlangıcından bir önce, 10'da durur.
:::

::: example ex:sqc-pile-top (Tepesi olmayan bir yığın)
Canan'ın bir portakal yığını var. Yığının en alt katı $12 \times 12$, en üst katı $5 \times 5$ portakaldan oluşan bir kare. Piramidin tepesi, yani $1 \times 1$'den $4 \times 4$'e kadar olan katlar eksik. Yığında $P_{12} - P_4 = \frac{12 \cdot 13 \cdot 25}{6} - 30 = 650 - 30 = 620$ portakal var.
:::

## Kare olan bir piramit

Bir kare piramidin topları yeniden dizilip tek bir düz kare yapılabilir mi? $n = 1$ için evet: bir top. $n = 24$ için şu eşitlik geçerlidir:

$$ P_{24} = \frac{24 \cdot 25 \cdot 49}{6} = 4 \cdot 25 \cdot 49 = 4900 = 70^2. $$

Yani 24 katlı bir piramitte, $70 \times 70$ boyutlarında bir karedeki kadar top var. @fig:sqc-cannonball içindeki resim, 30'a kadar başka hiçbir $n$ değerinin bunu sağlamadığını gösteriyor. Édouard Lucas 1875'te başka $n$ değerleri olup olmadığını sordu ve cevap hayırdır. İspatı bu kitabın çok ötesindedir: ilk eksiksiz ispatı 1918'de G. N. Watson verdi [@pletser2014].

::: figure fig:sqc-cannonball {fig=s20-sqc-cannonball width=0.8}
$n = 1$ ile $30$ arasında $\sqrt{P_n}$ sayısının noktadan sonraki kısmı. Örneğin $\sqrt{P_2} = \sqrt5 = 2.236\dots$ olduğundan $n = 2$ için sütunun yüksekliği $0.236\dots$'dir. Bu kısım yalnızca $n = 1$ ve $n = 24$ için 0'dır, bu değerlerde $P_n$ bir tam karedir.
:::

::: check chk:sqc-squares-proof
1. @thm:sqc-squares teoremiyle $P_{30}$'u hesaplayın.
2. $\sum_{k=21}^{30} k^2$ toplamını hesaplayın.
3. $n = 5$ için @prop:sqc-three önermesinin ispatındaki $B$ üçgeninde, $i = 5$, $j = 2$ yerinde hangi sayı var?
4. $3P_6 = 13 \cdot T_6$ eşitliğini sayılarla kontrol edin.
:::
