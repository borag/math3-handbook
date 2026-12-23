---
title: "Sınırsız arama"
source: content/F5-computability/04-partial-recursive/01-murec-minimization.md
source_hash: "52b8c3a0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3'teki sınırlı minimizasyon, bir özelliği sağlayan en küçük $y \le z$ sayısını arar ve böyle bir $y$ yoksa $z + 1$ değerini verir. Her zaman durur. Matematikteki pek çok arama, önceden bilinen bir sınırla gelmez: $y^2 > x$ olan en küçük $y$'nin sınırı $x + 1$'dir ama bir sanıya karşı en küçük karşı örneğin hiçbir sınırı yoktur. Sınırı kaldırırsanız arama sonsuza kadar sürebilir.

::: definition def:murec-minimization (Minimizasyon)
$f \colon \mathbb{N}^{k + 1} \rightharpoonup \mathbb{N}$ bir kısmi fonksiyon olsun. $f$'nin **minimizasyon**u (minimization), $\mathbb{N}^k \rightharpoonup \mathbb{N}$ türünden şu kısmi fonksiyondur:
$$ x \mapsto \mu y \, [\, f(x, y) = 0 \,], $$ {#eq:murec-mu}
bu fonksiyonun $x = (x_1, \dots, x_k)$ noktasındaki değeri, $f(x, y) = 0$ olan ve her $z < y$ için $f(x, z)$ tanımlı ve sıfırdan farklı olan $y$ sayısıdır. Böyle bir $y$ yoksa değer tanımsızdır. Bir $P \subseteq \mathbb{N}^{k + 1}$ bağıntısı için $\mu y \, [\, P(x, y) \,]$ yazarız. Bu, $\mu y \, [\, \overline{\operatorname{sg}}(\chi_P(x, y)) = 0 \,]$ anlamına gelir ve $P(x, y)$ olan en küçük $y$'dir.
:::

::: lean def:murec-minimization
:::

$\mu$ operatörüne μ operatörü ya da sınırsız arama da denir. Değer, açık bir algoritmayla bulunur: sırayla $f(x, 0)$, $f(x, 1)$, $f(x, 2)$ ve devamını hesaplayın, ilk $0$ değerinde durun. Tanım, bu algoritmanın tam olarak ne döndürdüğünü söyler. Değer iki durumda tanımsızdır ve bunlar @fig:murec-search içinde çizilmiştir:

1. her $f(x, y)$ tanımlıdır ve hiçbiri $0$ değildir, bu yüzden arama hiç durmaz;
2. ilk $0$'a ulaşılmadan önce bir $f(x, z)$ tanımsızdır, bu yüzden $f(x, z)$'nin hesabı hiç durmaz ve arama $z$'yi hiçbir zaman geçemez.

İkinci durum teknik bir ayrıntı değildir. Bir algoritma $f(x, z)$'yi atlayamaz, çünkü $f(x, z)$'nin hesabının hiç bitmeyeceğini bilemez. Tanımsız değerlerin ötesine bakan bir $\mu$, bir programın durup durmadığına karar verirdi. $g(e, 0)$, $P_e$ programı $e$ girdisinde durursa $0$, aksi hâlde tanımsız olsun. Bir program bunu $P_e$'yi $e$ üzerinde çalıştırıp sonra $0$ yazarak hesaplar. Ayrıca $g(e, 1) = 0$ olsun. (Bölüm 6, $P_e$'yi çalıştıran evrensel programı kurar.) Tanımsız değerleri atlayan bir arama, $P_e$ programı $e$ girdisinde duruyorsa $0$, durmuyorsa $1$ döndürürdü. Bölüm 6, hiçbir programın bunu yapamayacağını ispatlar.

::: figure fig:murec-search {fig=f5-murec-search width=1.0}
İki arama. Üstte, $x = 10$ için $\mu y \, [\, (x + 1) \mathbin{\dot -} (y + 1)^2 = 0 \,]$: $y = 0, 1, 2, 3$ için değerler $10$, $7$, $2$, $0$'dır, bu yüzden arama $10$'un tam sayı karekökü olan $3$'te durur. Altta, $y = 0$ için $2$, $y = 1$ için tanımsız ve $y = 2$ için $0$ olan bir fonksiyon: arama $y = 1$'de sonsuza kadar bekler ve $f(x, 2) = 0$ olmasına rağmen minimizasyon tanımsızdır.
:::

Birkaç örnek, operatörün kapsamını gösterir.

- Tam sayı karekökü $\lfloor \sqrt{x} \rfloor$, $\mu y \, [\, (y + 1)^2 > x \,]$ ifadesidir; bu, @fig:murec-search içindeki üstteki aramadır. Fonksiyon tamdır ve ilkel özyinelemelidir de, çünkü arama $y \le x$ iken durur (@exr:murec-isqrt).
- $\mu y \, [\, x + y = 3 \,]$, $x \le 3$ için $3 - x$'tir ve $x > 3$ için tanımsızdır.
- $\mu y \, [\, x + 1 = 0 \,]$ her $x$ için tanımsızdır: tanım kümesi boş olan boş fonksiyondur.
- $\mu y \, [\, 2y = x \,]$, $x$ çift sayı ise $x / 2$'dir, $x$ tek sayı ise tanımsızdır. $y \mapsto 2y$ fonksiyonunun tersini alır ve @prop:murec-inverse aynı şeyi her kesin olarak artan fonksiyon için yapar.

$P$ özelliği karar verilebilir olduğunda ve her $x$ için $P(x, y)$ olan bir $y$ bulunduğunda arama her zaman durur ve $x \mapsto \mu y \, [\, P(x, y) \,]$ tamdır. O zaman aramanın önceden yazılmış bir sınıra ihtiyacı yoktur, yalnızca sona ereceğinin bir ispatına ihtiyacı vardır. Bölüm 3'teki Ackermann-Péter fonksiyonu bu türdendir: grafiği ilkel özyinelemeli bir yüklemdir (@exr:prec-ackermann-graph), dolayısıyla ilkel özyinelemeli $G(m, n, v)$ yüklemi için $A(m, n) = \mu v \, [\, G(m, n, v) \,]$ olur. Burada $G(m, n, v)$ “$A(m, n) = v$” demektir. Arama durur, çünkü $A$ tamdır. @thm:prec-ackermann-not-pr gereğince hiçbir ilkel özyinelemeli fonksiyon bu aramayı sınırlayamaz.

::: check chk:murec-minimization
1. $x = 0, 1, 5, 9$ için $\mu y \, [\, y^2 \ge x \,]$ değerini hesaplayın.
2. $y < x$ için $f(x, y) = 1$ olsun ve $y \ge x$ için $f(x, y)$ tanımsız olsun. $\mu y \, [\, f(x, y) = 0 \,]$ nerede tanımlıdır?
3. Tam sayı karekökü neden sınırsız aramaya ihtiyaç duymaz?
:::
