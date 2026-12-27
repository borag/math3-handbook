---
title: Neden bu formül
source: content/P5-information-theory/01-entropy-chain-rule/06-entr-axioms.md
source_hash: "5b6fc7cc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kesin bir dağılım için küçük, düzgün bir dağılım için büyük olan başka sayılar da vardır: destekteki harflerin sayısı, ya da $1 - \max p(x)$, ya da $1 - \sum p(x)^2$. Belirsizliği neden $\sum p(x) \log(1/p(x))$ ile ölçüyoruz? Shannon 1948 tarihli makalesinde bir cevap verdi. Bir ölçünün neleri sağlaması gerektiğini yazdı ve bunları yalnızca entropinin sağladığını ispatladı. Asıl istek, iki adımda yapılan bir seçimle ilgilidir.

## İki adımda seçimler

$p$, $\mathcal{X}$ üzerinde bir dağılım olsun ve $\mathcal{X}$'i boş olmayan ayrık $G_1, \ldots, G_k$ gruplarına ayırın. $P_j = \sum_{x \in G_j} p(x)$, $j$ grubunun toplamı olsun. O zaman $P = (P_1, \ldots, P_k)$, $k$ harf üzerinde bir dağılımdır. $P_j > 0$ ise $p_j(x) = p(x)/P_j$, $G_j$ üzerinde bir dağılımdır. Böylece $x$'in seçimi iki adımda yapılabilir: önce $P$ ile grup, sonra $p_j$ ile grubun içinden bir harf seçilir. Entropinin her iki adımı da saydığını söyleyen kurala **entropi için gruplama kuralı** (grouping rule for entropy) denir.

::: proposition prop:entr-grouping (Gruplama kuralı) {lean="none: planned"}
Bu gösterimle, sonlu bir alfabe üzerindeki her dağılım ve gruplara her ayırma için şu geçerlidir:
$$ H(p) = H(P) + \sum_{j : P_j > 0} P_j \, H(p_j) . $$
Toplamı 0 olan bir grup hiçbir şey eklemez.
:::

::: proof
$X$'in dağılımı $p$ olsun ve $J$, $X$'in grubunun numarası olsun. O zaman $H(X, J) = H(X)$ olur, çünkü olasılığı pozitif olan $(x, j)$ ikilileri, her biri kendi grubuyla birlikte, desteğin $x$ harfleridir. Zincir kuralı (@thm:entr-chain-rule) $H(X) = H(J) + H(X \mid J)$ verir. $J$'nin dağılımı $P$'dir ve $P_j > 0$ için, $J = j$ verildiğinde $X$'in koşullu dağılımı $p_j$'dir.
:::

::: example ex:entr-grouping (Shannon'ın örneği)
Bir seçimin olasılıkları $\frac12$, $\frac13$ ve $\frac16$'dir. Son ikisini gruplayın: toplamları $\frac12$'dir ve grubun içinde olasılıkları $\frac23$ ve $\frac13$'dir. Kural şunu verir:
$$ H\big(\tfrac12, \tfrac13, \tfrac16\big) = H\big(\tfrac12, \tfrac12\big) + \tfrac12 H\big(\tfrac23, \tfrac13\big) = 1 + \tfrac12 \cdot 0.918 = 1.459 . $$
$\frac12$ çarpanı orada durur, çünkü ikinci seçim yalnızca zamanın yarısında gereklidir. @fig:entr-grouping iki yolu gösteriyor.
:::

::: figure fig:entr-grouping {fig=p5-entr-grouping width=0.9}
Olasılıkları $\frac12$, $\frac13$, $\frac16$ olan bir seçim (solda) ve aynı seçimin iki adımda yapılışı (sağda). Sağdaki yollar boyunca çarpımlar, soldaki olasılıklardır. Bu resim Shannon'ın makalesinde vardır.
:::

Başka ölçüler bu testi geçemez. Örneğin $R(p) = \log \big(1/\sum p(x)^2\big)$ de $m$ harf üzerindeki düzgün dağılım için $\log m$ değerini alır. $(\frac12, \frac14, \frac14)$ dağılımı için $R = \log \frac83 = 1.415$ buluruz. Ama son iki harf bir grup olarak alınınca iki adım $R(\frac12, \frac12) + \frac12 R(\frac12, \frac12) = 1.5$ verir.

## Shannon'ın teoremi

::: theorem thm:entr-uniqueness (Shannon'ın karakterizasyonu) {lean="none: planned"}
$F$, boş olmayan her sonlu küme üzerindeki her $p$ dağılımına bir $F(p)$ gerçek sayısı versin. Şunları varsayalım:

1. (Adlar) $\sigma : \mathcal{X} \to \mathcal{X}'$ birebir ve örten ise ve her $x$ için $p'(\sigma(x)) = p(x)$ ise $F(p') = F(p)$ olur.
2. (Süreklilik) Her $m \ge 1$ için $F(p_1, \ldots, p_m)$, $p_i \ge 0$ ve $p_1 + \cdots + p_m = 1$ koşullarını sağlayan bütün $(p_1, \ldots, p_m)$'lerin kümesi üzerinde sürekli bir fonksiyondur.
3. (Daha çok seçenek) $A(m)$, $F$'nin $m$ harf üzerindeki düzgün dağılım için değeri olsun. O zaman her $m \ge 1$ için $A(m) < A(m + 1)$ olur.
4. (Gruplama) Yukarıdaki gösterimle, boş olmayan gruplara her ayırma için $F(p) = F(P) + \displaystyle\sum_{j : P_j > 0} P_j F(p_j)$ olur.

O zaman her $p$ dağılımı için $F(p) = c \, H(p)$ olur; buradaki sabit $c = A(2) > 0$'dır.
:::

Koşul 1 gereğince değer yalnızca olasılıkların listesine bağlıdır, bu yüzden koşul 2'deki $F(p_1, \ldots, p_m)$ gösterimi anlamlıdır. Shannon koşul 1'i yazmaz. Tersine, $c > 0$ olmak üzere $c H$ dört koşulun hepsini sağlar: @eq:entr-small gereğince süreklidir ve $A(m) = c \log m$ artar.

İspatın fikri, düzgün dağılımlarla başlamaktır. Bir $mn$ çarpımı üzerindeki düzgün dağılım, iki adımda yapılan düzgün bir seçimdir; bu yüzden $A$, bir logaritmanın yaptığı gibi çarpımları toplamlara dönüştürür. Sonra olasılıkları rasyonel olan her dağılım, düzgün bir dağılımın gruplanmasından elde edilir.

::: proof
*Adım 1: düzgün dağılımlar.* $mn$ harfli bir kümeyi $n$ harflik $m$ gruba ayırın. Düzgün dağılım için her grubun toplamı $\frac1m$'dir ve bir grubun içinde dağılım düzgündür. Koşul 4 gereğince
$$ A(mn) = A(m) + A(n) . $$
$m = n = 1$ için bu, $A(1) = 0$ verir ve tümevarımla $a \ge 0$ için $A(m^a) = a A(m)$ olur. Koşul 3 gereğince $A(2) > A(1) = 0$ olur.

$n \ge 2$ sayısını sabit tutalım. Her $a \ge 1$ için $2^b \le n^a < 2^{b+1}$ olacak şekilde bir $b \ge 0$ doğal sayısı vardır. $A$ fonksiyonu artandır, bu yüzden $b A(2) \le a A(n) < (b + 1) A(2)$ olur. Logaritma da artandır, bu yüzden $b \le a \log n < b + 1$ olur. Birinci zinciri $a A(2)$'ye, ikincisini $a$'ya bölün. $A(n)/A(2)$ ve $\log n$ sayılarının her ikisi de $\frac ba$ ile $\frac{b+1}a$ arasındaki aralıktadır ve böylece
$$ \Big| \frac{A(n)}{A(2)} - \log n \Big| \le \frac1a . $$
Bu, her $a$ için geçerlidir, bu yüzden $c = A(2)$ olmak üzere $A(n) = c \log n$ olur. $n = 1$ için iki taraf da 0'dır.

*Adım 2: 0'dan büyük rasyonel olasılıklar.* $m_i \ge 1$ doğal sayıları ve $m_1 + \cdots + m_k = M$ ile $p = (m_1/M, \ldots, m_k/M)$ olsun. $M$ harf üzerindeki düzgün dağılımı alın ve harfleri, büyüklükleri $m_1, \ldots, m_k$ olan gruplara ayırın. Grupların toplamları $m_i/M$ sayılarıdır ve grupların içinde dağılımlar düzgündür. Bu yüzden $A(M) = F(p) + \sum_i \frac{m_i}{M} A(m_i)$ olur ve adım 1 gereğince
$$ F(p) = c \sum_{i=1}^k \frac{m_i}M \big( \log M - \log m_i \big) = c \sum_{i=1}^k p_i \log \frac1{p_i} = c \, H(p) . $$

*Adım 3: bütün dağılımlar.* $p = (p_1, \ldots, p_k)$ bir dağılım olsun; burada olasılıkların bazıları 0 olabilir. $n \ge 1$ için $m_i = \lfloor n p_i \rfloor + 1$ ve $M = m_1 + \cdots + m_k$ olsun. O zaman $n p_i < m_i \le n p_i + 1$ olur ve toplayınca $n < M \le n + k$ elde edilir. Bu yüzden her $i$ için, $n \to \infty$ iken $m_i / M \to p_i$ olur. Adım 2 gereğince $(m_1/M, \ldots, m_k/M)$ dağılımlarında $F = c H$ olur. Koşul 2 ve @eq:entr-small gereğince $F$ ve $H$ fonksiyonlarının her ikisi de $p$'de süreklidir. Bu yüzden $F(p) = c \, H(p)$ olur.
:::

$c$ sabiti, birimin seçimidir. $c = 1$ koşulu, hilesiz bir para atışının bir bit taşıdığını söyler. Shannon'ın kendisi teorisini bu teoreme dayandırmadı. Koşulların teori için gerekli olmadığını ve tanımların gerçek gerekçesinin onlardan çıkan sonuçlarda yattığını yazdı. Bizim için bu, @sec:entr-coins kısmında başlar.

::: check chk:entr-axioms
1. Bir harf üzerinde olasılığı $\frac12$ olan ve diğer sekiz harf üzerinde toplamı $\frac12$ olacak şekilde düzgün olan bir dağılımın entropisini gruplama kuralıyla hesaplayın.
2. Bir harf üzerindeki kesin dağılım için koşul 4'ü tek bir grupla kullanın. Bu dağılımın $F$ değeri için ne bulursunuz?
3. $F(p)$, destekteki harf sayısının logaritması olsun. Hangi koşullar sağlanmaz?
:::
