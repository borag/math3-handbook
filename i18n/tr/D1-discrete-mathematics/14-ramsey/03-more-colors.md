---
title: Daha fazla renk
source: content/D1-discrete-mathematics/14-ramsey/03-more-colors.md
source_hash: "7d87dd43"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tam bir çizgenin ayrıtlarını iki renk yerine üç renkle boyayın. Yine tek renkli bir üçgeni zorunlu kılan bir büyüklük var mıdır? Püf noktası, iki rengi tek renkte birleştirmek ve daha az renk için teoremi kullanmaktır.

## $r$ renk için Ramsey sayıları

::: definition def:ram-multicolor (Daha fazla renk için Ramsey sayıları)
$r \ge 1$ ve $k_1, \dots, k_r \ge 1$ olsun. $R(k_1, \dots, k_r)$ Ramsey sayısı, $K_n$ çizgesinin ayrıtlarının $1, \dots, r$ renkleriyle yapılan her boyamasında, bir $i$ için $i$ renginde bir $K_{k_i}$ bulunmasını sağlayan en küçük $n$ sayısıdır. $r$ bileşenli $R(3, \dots, 3)$ için $R_r(3)$ yazarız.
:::

::: lean def:ram-multicolor
:::

$r = 2$ için bu, kırmızı 1. renk, mavi 2. renk olmak üzere @def:ramsey-number ile aynıdır. $r = 1$ için tek renk vardır, her ayrıt o renktedir ve $R(k_1) = k_1$ olur.

::: theorem thm:ram-multicolor ($r$ renk için Ramsey teoremi)
Her $r \ge 1$ ve $k_1, \dots, k_r \ge 1$ için $R(k_1, \dots, k_r)$ sayısı vardır. $r \ge 3$ için,
$$ R(k_1, \dots, k_r) \le R\bigl(k_1, \dots, k_{r-2}, R(k_{r-1}, k_r)\bigr) . $$ {#eq:ram-merge}
:::

::: proof
$r$ üzerinde tümevarım kullanırız. $r = 1$ ve $r = 2$ durumları yukarıdaki not ve @thm:ramsey-finite ile doğrudur. $r \ge 3$ olsun ve $m = R(k_{r-1}, k_r)$ olsun. Tümevarım hipotezine göre, $r - 1$ renk için $n = R(k_1, \dots, k_{r-2}, m)$ vardır.

$K_n$ çizgesinin ayrıtlarının $r$ renkle bir boyamasını alın. $r - 1$ ve $r$ renklerini, $r - 1$ adlı tek bir yeni renkte birleştirin. Sonuç, $r - 1$ renkli bir boyamadır. $n$'nin seçimine göre bu boyamada, bir $i \le r - 2$ için $i$ renginde bir $K_{k_i}$ vardır ya da birleşik renkte bir $K_m$ vardır. İlk durumda işimiz biter, çünkü $1, \dots, r - 2$ renkleri değişmedi. İkinci durumda bu $K_m$'nin ayrıtları yalnızca eski $r - 1$ ve $r$ renklerindedir. $m = R(k_{r-1}, k_r)$ olduğundan bu çizge, $r - 1$ renginde bir $K_{k_{r-1}}$ ya da $r$ renginde bir $K_{k_r}$ içerir.
:::

::: lean thm:ram-multicolor
:::

Birleştirme yöntemi varlığı ispatlar ama zayıf sınırlar verir. Üçgenler için bir köşede yapılan ayırma daha iyi sonuç verir.

## Üç renk ve üçgenler

::: proposition prop:ram-r333 (Üç renk)
$R(3, 3, 3) \le 17$.
:::

::: proof
$K_{17}$ çizgesinin ayrıtlarını üç renkle boyayın ve bir $v$ köşesi seçin. Bu köşenin 16 ayrıtı vardır. Genelleştirilmiş güvercin yuvası ilkesi (@thm:pigeonhole-general) gereğince bunların en az $\lceil 16/3 \rceil = 6$ tanesi aynı renktedir, örneğin 1. renk, ve bunlar $|A| \ge 6$ olan bir $A$ kümesinin köşelerine gider. $A$ içindeki bir ayrıt 1. renkteyse $v$ ile birlikte 1. renkte bir üçgen oluşturur. Değilse $A$ içindeki ayrıtlar yalnızca 2 ve 3 renklerindedir. $|A| \ge 6 = R(3, 3)$ olduğundan $A$ kümesi, 2. renkte ya da 3. renkte bir üçgen içerir.
:::

::: lean prop:ram-r333
:::

Sınır kesindir: R. E. Greenwood ve A. M. Gleason 1955'te, $K_{16}$ çizgesinin tek renkli üçgen içermeyen bir üç renkli boyamasını verdiler [@greenwood1955]. Yani $R(3, 3, 3) = 17$ olur (@exr:ram-r333). Bu, ikiden fazla renkli bir Ramsey sayısının, aşikâr durumlar dışında bilinen tek kesin değeridir.

Aynı ayırma $r$ renk için de işler. $K_n$ çizgesinin bir köşesinin $n - 1$ ayrıtı vardır. $n - 1 > r (R_{r-1}(3) - 1)$ ise güvercin yuvası ilkesi, en az $R_{r-1}(3)$ ayrıtı olan bir renk verir ve ispat yukarıdaki gibi biter. Bu şunu verir:
$$ R_r(3) \le r \bigl(R_{r-1}(3) - 1\bigr) + 2 , $$ {#eq:ram-triangle-colors}
ve @exr:ram-multicolor-bound bunu $R_r(3) \le 3 \cdot r!$ sınırına çevirir. Kısım 5, bir denklemi tam sayılarda çözmek için $R_r(3)$ sayılarını kullanır.

::: example ex:ram-r333-bound (İki renkten üç renge)
$r = 2$ için @eq:ram-triangle-colors, $R(3, 3) \le 2 (R_1(3) - 1) + 2 = 2 \cdot 2 + 2 = 6$ verir, yani yine parti problemi. $r = 3$ için $R_3(3) \le 3 \cdot 5 + 2 = 17$ verir, bu da @prop:ram-r333 ile aynıdır. $r = 4$ için $R_4(3) \le 4 \cdot 16 + 2 = 66$ verir. $R_4(3)$ sayısının gerçek değeri bilinmiyor; 51 ile 62 arasındadır.
:::

::: check chk:ram-colors
1. $R(3, 3, 2)$ kaçtır? (3. renkte bir $K_2$, 3. renkte tek bir ayrıttır.)
2. $R(3, 3, 3)$ için bir sınır bulmak üzere @eq:ram-merge kullanın ve sonucu @prop:ram-r333 ile karşılaştırın.
3. @prop:ram-r333 ispatı $K_{16}$ için neden başarısız olur?
:::
