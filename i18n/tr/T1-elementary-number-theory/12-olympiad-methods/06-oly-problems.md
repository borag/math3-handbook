---
title: Bir problem derlemesi
source: content/T1-elementary-number-theory/12-olympiad-methods/06-oly-problems.md
source_hash: "92d71deb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım Uluslararası Matematik Olimpiyatı'ndan dokuz problemi çözer. @sec:oly-vieta kısmındaki IMO 1988 Problem 6 ile alıştırmalardaki IMO 1990 Problem 3 ve IMO 2007 Problem 5 de eklenince toplam on iki problem olur. @fig:oly-method-map içindeki resim her problemin hangi yöntemleri kullandığını gösterir. Çözümü okumadan önce her problemi deneyin.

::: figure fig:oly-method-map {fig=t1-oly-method-map width=0.9}
Bölümün on iki olimpiyat problemi (satırlar) ve bu kitaptaki çözümlerinin kullandığı yöntemler (sütunlar). En sık kullanılan yöntem mertebelerdir ve beş problemde yer alır. On iki problemin onu en az iki yöntem ister.
:::

::: example ex:oly-imo1964 (IMO 1964, Problem 1)
$7 \mid 2^n - 1$ olacak şekildeki bütün pozitif $n$ tam sayılarını bulun ve her $n$ için $7 \nmid 2^n + 1$ olduğunu gösterin [@imo1964].

2'nin 7 modülündeki mertebesi 3'tür. Bu yüzden ancak ve ancak $3 \mid n$ ise $7 \mid 2^n - 1$ olur (@prop:ord-divides). $2^n$ kuvvetleri 7 modülünde sırayla $1, 2, 4$ olur ve hiçbiri $-1$ değildir.
:::

::: example ex:oly-imo1978 (IMO 1978, Problem 1)
$1978^m$ ve $1978^n$ sayılarının son üç basamağı eşittir ve $1 \leq m < n$ olur. $m + n$ en küçük olacak şekilde $m$ ve $n$'yi bulun [@imo1978].

$k = n - m$ için $1000 \mid 1978^m (1978^k - 1)$ olmalıdır. İkinci çarpan tek sayıdır, bu yüzden $8 \mid 1978^m$ olur ve bu da $m \geq 3$ demektir. Ayrıca $125 \mid 1978^k - 1$ olmalıdır. 5 modülünde $1978 \equiv 3$ sayısının mertebesi 4'tür, dolayısıyla $4 \mid k$ olur. @thm:oly-lte gereğince $v_5(1978^{4j} - 1) = v_5(1978^4 - 1) + v_5(j) = 1 + v_5(j)$ bulunur. Bu yüzden $25 \mid j$ ve $100 \mid k$ olur. En küçük $m + n = 2m + k$ değeri $6 + 100$'dür ve $m = 3$, $n = 103$ için elde edilir.
:::

::: example ex:oly-imo1981 (IMO 1981, Problem 3)
$(n^2 - mn - m^2)^2 = 1$ koşulunu sağlayan, $\{1, 2, \dots, 1981\}$ kümesinden alınan $m, n$ tam sayıları için $m^3 + n^3$ ifadesinin maksimumunu bulun [@imo1981].

$n < m$ ise $|n^2 - mn - m^2| \geq m^2 > 1$ olur. $m = n$ ise $m = n = 1$ olmak zorundadır. $n > m$ için $(m, n) \mapsto (n - m, m)$ dönüşümü $n^2 - mn - m^2$ ifadesinin işaretini değiştirir ve ikiliyi küçültür. Bu yüzden her çözüm $(1, 1)$'e iner ve çözümler ardışık Fibonacci sayılarından oluşan ikililerdir. $n \leq 1981$ olan en büyük ikili $(987, 1597)$'dir ve maksimum $987^3 + 1597^3 = 5\,034\,507\,976$ olur.
:::

::: example ex:oly-imo1986 (IMO 1986, Problem 1)
$d$, 2, 5 ve 13'ten farklı bir pozitif tam sayı olsun. $\{2, 5, 13, d\}$ kümesinde, $ab - 1$ sayısı kare olmayan farklı $a, b$ elemanları bulunduğunu gösterin [@imo1986].

$2d - 1$, $5d - 1$ ve $13d - 1$ sayılarının hepsinin kare olduğunu varsayalım. Tek sayı olan $2d - 1$ karesi $1 \pmod 8$ olur, dolayısıyla $d$ tek sayıdır. O zaman $5d - 1$ ve $13d - 1$ çift karelerdir: $4u^2$ ve $4w^2$. Farkları $8d$ olduğundan $w^2 - u^2 = 2d \equiv 2 \pmod 4$ bulunur. Ama iki karenin farkı hiçbir zaman $2 \pmod 4$ olamaz.
:::

::: example ex:oly-imo1999 (IMO 1999, Problem 4)
$p$ asal, $1 \leq n \leq 2p$ ve $n^{p-1} \mid (p - 1)^n + 1$ olacak şekildeki bütün $(n, p)$ ikililerini bulun [@imo1999].

$(1, p)$ ikilileri koşulu sağlar. $p = 2$ için $n = 2$ de sağlar. $p$ tek sayı ve $n > 1$ olsun. O zaman $(p - 1)^n + 1$ tek sayıdır, dolayısıyla $n$ tek sayıdır. $q$, $n$'nin en küçük asal çarpanı olsun. $p - 1$'in $q$ modülündeki mertebesi $2n$'yi ve $q - 1$'i böler, yani $\gcd(2n, q - 1) = 2$'yi böler. O zaman $(p - 1)^n \equiv p - 1$ olur, dolayısıyla $p \equiv 0 \pmod q$ ve $q = p$ bulunur. Yani $p \mid n$ olur ve $n \leq 2p$ tek sayı olduğundan $n = p$ çıkar. @thm:oly-lte gereğince $v_p((p - 1)^p + 1) = 2$ olur, bu yüzden $p - 1 \leq 2$ bulunur. Cevap $(1, p)$, $(2, 2)$ ve $(3, 3)$'tür.
:::

::: example ex:oly-imo2000 (IMO 2000, Problem 5)
Tam olarak 2000 farklı asal çarpanı olan ve $N \mid 2^N + 1$ koşulunu sağlayan bir $N$ var mıdır [@imo2000]?

Evet. @thm:oly-lte gereğince $v_3(2^{3^k} + 1) = 1 + k$ olur, dolayısıyla $n = 9$ için $n \mid 2^n + 1$ sağlanır. $n \geq 9$ tek sayı ve $n \mid 2^n + 1$ olsun. @thm:oly-zsigmondy gereğince $2^{2n} - 1$ sayısının bir ilkel asal böleni $p$ vardır. $p$ sayısı $2^n - 1$'i bölmez, bu yüzden $p \mid 2^n + 1$ olur ve $p \equiv 1 \pmod{2n}$ olduğundan $p \nmid n$ bulunur. Hem $n$ hem $p$, $2^{np} + 1$'i bölen $2^n + 1$'i böler. Böylece $np$ bir asal çarpan daha kazanır ve $np \mid 2^{np} + 1$ olur. $9$'dan başlayıp 1999 kez tekrar edin. İlk adım $p = 19$ verir ve $171 \mid 2^{171} + 1$ olur.
:::

::: example ex:oly-imo2003 (IMO 2003, Problem 6)
Her $p$ asalı için, $q \nmid n^p - p$ koşulunu her $n$ tam sayısı için sağlayan bir $q$ asalı olduğunu gösterin [@imo2003].

$S = 1 + p + \dots + p^{p-1} = (p^p - 1)/(p - 1)$ sayısı $p^2$ modülünde $1 + p$'ye denktir. Bu yüzden $S$'nin bir $q$ asal çarpanı için $q \not\equiv 1 \pmod{p^2}$ olur. $n^p \equiv p \pmod q$ olduğunu varsayalım. O zaman $n^{p^2} \equiv p^p \equiv 1 \pmod q$ olur ve Fermat'nın küçük teoremiyle $n^{q-1} \equiv 1$ bulunur. $n$'nin mertebesi $\gcd(p^2, q - 1)$'i böler, o da $p$'yi böler. Dolayısıyla $p \equiv n^p \equiv 1 \pmod q$ olur ve sonra $S \equiv p \equiv 1 \pmod q$ çıkar. Bu bir çelişkidir.
:::

::: example ex:oly-imo2005 (IMO 2005, Problem 4)
$n \geq 1$ için $a_n = 2^n + 3^n + 6^n - 1$ dizisinin her terimiyle aralarında asal olan bütün pozitif tam sayıları bulun [@imo2005].

Yalnızca 1. $a_2 = 48$ terimi 2'ye ve 3'e bölünür. $p \geq 5$ asalı için Fermat'nın küçük teoremi şunu verir:
$$
6 a_{p-2} = 3 \cdot 2^{p-1} + 2 \cdot 3^{p-1} + 6^{p-1} - 6 \equiv 3 + 2 + 1 - 6 = 0 \pmod p ,
$$
yani $p \mid a_{p-2}$ olur. Her asal bir terimi böler.
:::

::: example ex:oly-imo2006 (IMO 2006, Problem 4)
$1 + 2^x + 2^{2x+1} = y^2$ denklemini sağlayan bütün $(x, y)$ tam sayı ikililerini bulun [@imo2006].

$x < 0$ için sol taraf bir kare tam sayı değildir ve $x = 0$ için $y = \pm 2$ bulunur. $x = 1, 2$ durumları 11 ve 37 verir. $x \geq 3$ ve $y > 0$ olsun. O zaman $(y - 1)(y + 1) = 2^x(1 + 2^{x+1})$ olur ve çift çarpanlardan biri $2 \pmod 4$'tür. Bu yüzden $m$ tek sayı ve $\epsilon = \pm 1$ olmak üzere $y = 2^{x-1} m + \epsilon$ yazılır. Bunu yerine koyup $2^x$'e bölün:
$$
1 - \epsilon m = 2^{x-2} (m^2 - 8) .
$$
$\epsilon = 1$ için iki tarafın işareti zıttır. $\epsilon = -1$ için $1 + m \geq 2(m^2 - 8)$ eşitsizliği $m = 3$ olmasını gerektirir, sonra $x = 4$ ve $y = 23$ bulunur. Cevap $(0, \pm 2)$ ve $(4, \pm 23)$'tür.
:::
