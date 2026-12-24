---
title: Cap kümeleri küçüktür
source: content/D7-extremal-combinatorics/09-polynomial-method/05-capm-cap-sets.md
source_hash: "7cbd50e2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Doğruları gören bir polinom

$x, y, z \in \mathbb{F}_3^n$ olsun. $\mathbb{F}_3$ içinde $1 - t^2$ sayısı $t = 0$ için 1, $t = \pm 1$ için 0'dır. Bu yüzden $3n$ değişkenli
$$ T(x, y, z) = \prod_{i=1}^{n} \big( 1 - (x_i + y_i + z_i)^2 \big) $$ {#eq:capm-line-polynomial}
polinomu $x + y + z = 0$ ise 1, değilse 0'dır. Bir $A$ cap kümesi üzerinde $x + y + z = 0$ denklemi, @eq:capm-all-equal gereğince, yalnızca $x = y = z$ için sağlanır ve $3x = 0$ olduğundan orada gerçekten sağlanır. Demek ki $A \times A \times A$ üzerinde $T$ fonksiyonunun sıfırdan farklı olduğu noktalar tam olarak köşegenin noktalarıdır. @lem:capm-diagonal gereğince dilim rankı $\lvert A \rvert$ olur.

Geriye $T$'yi az sayıda dilimin toplamı olarak yazmak kalır. Bunun yolu $n = 1$ için görülebilir.

::: example ex:capm-one-coordinate (Bir koordinat)
$\mathbb{F}_3$ içinde $-2 = 1$ olduğunu kullanarak açarız:
$$ 1 - (x + y + z)^2 = (1 - y^2 - z^2 + yz) + (xz - x^2) + xy . $$
Birinci parantez $x$'i içermez, ikincisi $y$'yi içermez, son terim de $z$'yi içermez. Demek ki bu, $u$ olarak sabit 1 fonksiyonunun alındığı üç dilimin toplamıdır. Bu neden mümkündür? Her tek terimlinin toplam derecesi üç değişkende en çok 2'dir. Bu yüzden üç değişkenden en az biri eksiktir.
:::

$n$ koordinat için aynı argümanı derecelerle kullanırız.

::: lemma lem:capm-low-degree (Düşük derece az sayıda dilim verir)
$F$ bir cisim, $n \ge 1$, $d \ge 1$ ve $D \ge 0$ olsun. $P$, $F$ üzerinde $3n$ tane $x_i, y_i, z_i$ değişkenine bağlı, toplam derecesi en çok $D$ olan ve her değişkenin yalnızca en çok $d$ olan üslerle geçtiği bir polinom olsun. $N$, bütün $\alpha_i \le d$ ve $\alpha_1 + \dots + \alpha_n \le \frac D3$ olan $x_1^{\alpha_1} \cdots x_n^{\alpha_n}$ tek terimlilerinin sayısı olsun. O zaman bütün sonlu $A, B, C \subseteq F^n$ kümeleri üzerinde $P : A \times B \times C \to F$ fonksiyonunun dilim rankı en çok $3N$'dir.
:::

::: proof
$x^{\alpha} = x_1^{\alpha_1} \cdots x_n^{\alpha_n}$ ve $\lvert \alpha \rvert = \alpha_1 + \dots + \alpha_n$ yazarız. $P$'nin her tek terimlisi, $\lvert \alpha \rvert + \lvert \beta \rvert + \lvert \gamma \rvert \le D$ olmak üzere $x^{\alpha} y^{\beta} z^{\gamma}$ biçimindedir. Bu yüzden $\lvert \alpha \rvert$, $\lvert \beta \rvert$, $\lvert \gamma \rvert$ sayılarından en az biri en çok $\frac D3$'tür. Tek terimliyi $\lvert \alpha \rvert \le \frac D3$ ise birinci gruba, değilse ve $\lvert \beta \rvert \le \frac D3$ ise ikinci gruba, bu da değilse $\lvert \gamma \rvert \le \frac D3$ olan üçüncü gruba koyarız.

Birinci grupta aynı $\alpha$'ya sahip tek terimlileri bir araya toplarız. Bu, en çok $N$ farklı $\alpha$ ile $\sum_{\alpha} x^{\alpha} g_{\alpha}(y, z)$ toplamını, yani en çok $N$ dilimin toplamını verir. Öbür iki grup da aynı şekilde en çok $N$ dilimin toplamıdır.
:::

@fig:capm-monomials bir tek terimliyi üç üs bloğuyla gösteriyor. $T$ için $d = 2$ ve $D = 2n$ olur. Gerçekten de @eq:capm-line-polynomial içindeki her çarpanın derecesi 2'dir ve $x_i$ değişkeni yalnızca bir çarpanda geçer.

::: figure fig:capm-monomials {fig=d7-capm-monomials width=1}
$T(x, y, z)$ polinomunun $n = 6$ için bir tek terimlisi: $x$ satırı ile $i$ sütunundaki sayı $x_i$'nin üssüdür, $y$ ve $z$ için de aynı şekildedir. Toplam derece $5 + 3 + 4 = 12 = 2n$'dir. Boyalı satırın derecesi $3 \le \frac{2n}{3} = 4$ olduğundan tek terimli $y$'nin grubuna gidebilir.
:::

## Ellenberg ve Gijswijt teoremi

$M(n)$, $n$ değişkenli, üsleri en çok 2 ve toplam derecesi en çok $\frac{2n}{3}$ olan tek terimlilerin sayısı olsun:
$$ M(n) = \# \Big\{ \alpha \in \{0, 1, 2\}^n : \alpha_1 + \dots + \alpha_n \le \frac{2n}{3} \Big\} . $$ {#eq:capm-mn}
$n$ sayısının 3'e bölünmesi gerekmez. Derece bir doğal sayıdır, bu yüzden koşul, derecenin en çok $\lfloor \frac{2n}{3} \rfloor$ olduğu anlamına gelir.

::: theorem thm:capm-ellenberg-gijswijt (Ellenberg ve Gijswijt)
$n \ge 1$ olsun ve $A \subseteq \mathbb{F}_3^n$ bir cap kümesi olsun. O zaman şu sağlanır:
$$ \lvert A \rvert \le 3 M(n) \le 3 \cdot 2.7552^n . $$
:::

::: proof
*Birinci eşitsizlik.* Gördüğümüz gibi, @eq:capm-line-polynomial içindeki $T$ fonksiyonunun $A \times A \times A$ üzerinde dilim rankı $\lvert A \rvert$'dir. @lem:capm-low-degree gereğince, $d = 2$ ve $D = 2n$ alınırsa, dilim rankı en çok $3 M(n)$'dir.

*İkinci eşitsizlik.* $0 < u \le 1$ olsun. $\lvert \alpha \rvert \le \frac{2n}{3}$ ise $u^{\lvert \alpha \rvert} \ge u^{2n/3}$ olur. Bu yüzden şu elde edilir:
$$ M(n) \, u^{2n/3} \le \sum_{\alpha \in \{0, 1, 2\}^n} u^{\lvert \alpha \rvert} = (1 + u + u^2)^n , \qquad \text{dolayısıyla} \qquad M(n) \le \Big( \frac{1 + u + u^2}{u^{2/3}} \Big)^n . $$ {#eq:capm-chernoff}
$t = \frac{21}{25} = 0.84$ olmak üzere $u = t^3$ seçeriz. O zaman $u^{2/3} = t^2 = 0.7056$ olur ve şu sağlanır:
$$ 1 + t^3 + t^6 = 1.944002031616 < 1.94406912 = 2.7552 \cdot 0.7056 . $$
Bunlar kesin ondalık sayılardır. Demek ki $\frac{1 + u + u^2}{u^{2/3}} < 2.7552$ ve her $n \ge 1$ için $M(n) \le 2.7552^n$ olur.
:::

İkinci adım, Chernoff türünden bir sınırdır (@fig:capm-distribution). Bütün $3^n$ tek terimlinin ortalama derecesi $n$'dir. $\frac{2n}{3}$ sınırı ortalamadan sabit bir pay kadar küçüktür, bu yüzden tek terimlilerin yalnızca üstel olarak küçük bir payı bu kadar düşük derecelidir.

::: figure fig:capm-distribution {fig=d7-capm-distribution width=1}
12 değişkenli, üsleri en çok 2 olan $k$ dereceli tek terimlilerin sayısı, bin cinsinden. Bunlar $(1 + t + t^2)^{12}$ açılımının katsayılarıdır. $k \le 8$ için dolu sütunların toplamı $M(12) = 57\,720$'dir. Bu, $3^{12} = 531\,441$ tek terimlinin tamamının $\%10.9$'udur.
:::

@eq:capm-chernoff içinde $u$'nun en iyi seçimi $\frac 38 (207 + 33 \sqrt{33})^{1/3} = 2.75510\ldots$ tabanını verir (@exr:capm-optimum). @sec:capm-constructions kısmında 3 çarpanının kaldırılabileceğini, dolayısıyla bütün $n$ için $c(n) \le 2.7552^n$ olduğunu görürüz.

::: example ex:capm-small-n (Sınır ne zaman bir şey söyler?)
Küçük $n$ için sayılar şunlardır:

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $3M(n)$ | 3 | 9 | 30 | 45 | 153 | 504 | 822 | 2781 | 9183 | 15579 |
| $3^n$ | 3 | 9 | 27 | 81 | 243 | 729 | 2187 | 6561 | 19683 | 59049 |

$n = 2$ için derecesi en çok $\lfloor \frac 43 \rfloor = 1$ olan tek terimliler $1$, $x_1$ ve $x_2$'dir, bu yüzden $M(2) = 3$ olur. $n \le 3$ için $3M(n)$ sınırı $3^n$'den küçük değildir. $n = 4$'ten itibaren bir şey söyler: $45 < 81$. Oradaki gerçek değer $c(4) = 20$'dir.
:::

@fig:capm-growth sınırı bilinen değerlerle karşılaştırıyor. $3M(n)$'nin adımları düzensizdir, çünkü $\lfloor \frac{2n}{3} \rfloor$ değeri $n = 3q$'dan $n = 3q + 1$'e geçerken büyümez.

::: figure fig:capm-growth {fig=d7-capm-growth width=1}
Logaritmik ölçekte nokta sayıları. Düz doğrular: $3^n$ noktanın tamamı ve koordinatları 0 ve 1 olan $2^n$ nokta. İçi boş noktalar: $3M(n)$ sınırı. Dolu noktalar: $n \le 6$ için en büyük büyüklükler $c(n) = 2, 4, 9, 20, 45, 112$.
:::

## Croot, Lev ve Pach'ın lemması

Bu sınıra giden ilk adım, $\mathbb{Z}_4^n$ grubu üzerine bir makaledeki, matrislerle ilgili bir lemmaydı [@crootlevpach2017]. Bu lemmada üç yerine iki değişken vardır ve ispatı, @lem:capm-low-degree ispatının üçte birler yerine yarılarla yapılmış hâlidir.

::: lemma lem:capm-croot-lev-pach (Croot-Lev-Pach lemması)
$F$ bir cisim, $n \ge 1$, $d \ge 1$ ve $D \ge 0$ olsun. $P$, $F$ üzerinde $n$ değişkenli, toplam derecesi en çok $D$ ve bütün üsleri en çok $d$ olan bir polinom olsun. $N$, $\lvert \alpha \rvert \le \frac D2$ olan $\alpha \in \{0, 1, \dots, d\}^n$ elemanlarının sayısı olsun. O zaman her sonlu $A \subseteq F^n$ kümesi için, elemanları $a, b \in A$ olmak üzere $P(a + b)$ olan matrisin rankı en çok $2N$'dir.
:::

::: proof
$P(x + y)$ ifadesini $2n$ tane $x_i$ ve $y_i$ değişkenine göre açarız. Her tek terimli, bütün $i$ için $\beta_i + \gamma_i \le d$ ve $\lvert \beta \rvert + \lvert \gamma \rvert \le D$ olmak üzere $x^{\beta} y^{\gamma}$ biçimindedir. Bu yüzden $\lvert \beta \rvert \le \frac D2$ veya $\lvert \gamma \rvert \le \frac D2$ olur. Birinci türden tek terimlileri $\beta$'ya göre, öbürlerini $\gamma$'ya göre bir araya toplarız. Bu, en çok $2N$ tane $u(x) \, g(y)$ çarpımının toplamını verir.
:::

Buna **Croot-Lev-Pach lemması** (Croot-Lev-Pach lemma) denir. J. Ellenberg ve D. Gijswijt onu şöyle kullandı [@ellenberggijswijt2017]. $A$ içindeki bütün $a \ne b$ için $P(a + b) = 0$ ise matris köşegendir. Bu yüzden en çok $2N$ tane $a \in A$ noktası için $P(2a) \ne 0$ olur. Bir $A$ cap kümesi için $a \ne b$ olan $a + b$ toplamları $-A$ içinde değildir. Ellenberg ve Gijswijt, $-A$ dışında 0 olan ve onun birçok noktasında 0 olmayan düşük dereceli bir $P$ polinomu aldı. Dilim rankıyla yapılan ispat böyle bir seçime ihtiyaç duymaz.

Croot, Lev ve Pach şunu ispatladı: $n \ge 1$ için, $x + z = 2y$ olan üç farklı $x, y, z$ noktası içermeyen bir $A \subseteq \mathbb{Z}_4^n$ kümesinin en çok $4^{\gamma n}$ noktası vardır; burada $\gamma < 0.927$ bir sabittir. Burada $4^{0.927} < 3.62$ olur. Bunu ispatsız ifade ediyoruz. Toplamsal grubu $\mathbb{Z}_4$ olan bir cisim yoktur, bu yüzden ispat önce $\mathbb{F}_2^n$'ye geçer.

::: pitfall pit:capm-size-of-field (3 asalına bağlı olan nedir)
$x + y + z = 0$ denklemi doğruları yalnızca $p = 3$ için betimler. Bir $p \ge 5$ asalı için aritmetik dizi oluşturan üç nokta $x - 2y + z = 0$ denklemini sağlar ve polinom, üsleri $p - 1$'e kadar çıkan ve toplam derecesi $(p-1)n$ olan $\prod_i \big( 1 - (x_i - 2y_i + z_i)^{p-1} \big)$ polinomudur. Yöntem, tek terimlilerin başka bir sayımıyla yine işe yarar (@exr:capm-field-five). $\mathbb{F}_2^n$ içinde $x + y = 2z = 0$ denklemi zaten $x = y$ verir ve soru boştur.
:::

::: check chk:capm-cap-sets
1. $(1 + t + t^2)^4 = 1 + 4t + 10t^2 + \dots$ açılımının katsayılarıyla $M(4)$'ü hesaplayın ve $3M(4) = 45$ olduğunu kontrol edin.
2. @thm:capm-ellenberg-gijswijt ispatı, $A$'nın yalnızca bir küme olduğunu değil, bir cap kümesi olduğunu nerede kullanır?
3. Teoremin ikinci eşitsizliği $n = 10$ için ne verir ve bu, $3M(10)$'dan ne kadar uzaktır?
:::
