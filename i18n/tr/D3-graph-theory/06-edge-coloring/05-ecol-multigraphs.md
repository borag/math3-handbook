---
title: Çoklu çizgeler
source: content/D3-graph-theory/06-edge-coloring/05-ecol-multigraphs.md
source_hash: "1f6a5607"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir [[multigraph|çoklu çizgede]] iki köşe birden çok ayrıtla birleştirilebilir. İlmeklere izin vermeyiz, çünkü bir ilmek kendisinden farklı bir renk alamaz. Ayrıt boyama daha önceki gibi tanımlanır: ortak ucu olan ayrıtlar farklı renkler alır ve paralel ayrıtların iki ucu da ortaktır. $\chi'(G) \ge \Delta(G)$ alt sınırı hâlâ geçerlidir. İspatı yalnızca her köşedeki renkleri kullanan Kőnig teoremi de geçerlidir. Vizing teoremi ise geçerli değildir.

## Shannon üçgeni

@fig:ecol-shannon üç köşeyi gösteriyor. Her köşe çiftinin arasında iki paralel ayrıt vardır. Her köşenin derecesi 4'tür ve altı ayrıtın herhangi ikisinin ortak bir ucu vardır. Bu yüzden altı ayrıtın hepsi farklı renkler ister ve $\chi' = 6 = 3\Delta/2$ olur.

::: figure fig:ecol-shannon {fig=d3-ecol-shannon width=0.36}
$\Delta = 4$ olan Shannon üçgeni. Altı ayrıtın herhangi ikisinin ortak bir ucu vardır, bu yüzden boyama için altı renk gerekir. Renkler burada 1'den 6'ya kadar numaralanmıştır.
:::

Genel olarak, en büyük derecesi $\Delta$ olan Shannon üçgeninde üç köşe çifti arasında sırasıyla $\lfloor \Delta/2 \rfloor$, $\lfloor \Delta/2 \rfloor$ ve $\lceil \Delta/2 \rceil$ ayrıt vardır. Derecelerinin hepsi en çok $\Delta$'dır ve ikişer ikişer ortak ucu olan $\lfloor 3\Delta/2 \rfloor$ ayrıtı vardır. C. E. Shannon 1949'da hiçbir çoklu çizgenin bundan fazla renk istemediğini ispatladı [@shannon1949]. Sorusu, bir elektrik şebekesindeki tellerin boyanmasından doğmuştu.

::: theorem thm:ecol-shannon (Shannon teoremi) {lean="none: Mathlib has no edge colorings of multigraphs; the proof is long"}
İlmeği olmayan her $G$ çoklu çizgesi için $\chi'(G) \le \lfloor 3\Delta(G)/2 \rfloor$ olur.
:::

::: proof
$\Delta = \Delta(G)$ ve $k = \lfloor 3\Delta/2 \rfloor$ olsun. Ayrıt sayısı üzerine tümevarım yapalım. $e = uv$ bir ayrıt olsun. Tümevarım varsayımına göre $G - e$ çizgesinin $k$ renkli bir ayrıt boyaması vardır. Bu çizgenin en büyük derecesi en çok $\Delta$'dır. Bu boyamada bir $x$ köşesinde boş olan renklerin kümesine $F(x)$ diyelim. $u$ ve $v$ köşelerinin boyanmış ayrıtları en çok $\Delta - 1$ tanedir, diğer her köşenin ise en çok $\Delta$ tanedir. Böylece
$$ |F(u)| \ge k - \Delta + 1, \quad |F(v)| \ge k - \Delta + 1, \quad |F(x)| \ge k - \Delta \text{ şu değerlerin her biri için: } x . $$ {#eq:ecol-shannon-free}
Bir renk hem $u$'da hem $v$'de boşsa onu $e$'ye verin. Öyleyse $F(u) \cap F(v) = \emptyset$ olduğunu varsayalım. $\alpha \in F(u)$ ve $\beta \in F(v)$ seçin. $\beta$ rengi $u$'da boş değildir, bu yüzden $u$'nun $\beta$ renkli bir $uw$ ayrıtı vardır. $\beta$ rengi $v$'de boş olduğu için $w \ne v$ olur.

Birinci olarak, $F(w) \cap F(u) = \emptyset$ olur. Aksi durumda $u$'da ve $w$'de boş olan bir $\gamma$ rengini $uw$'ye verin. O zaman $\beta$ rengi $u$'da ve $v$'de boş olur ve $e$ ayrıtı $\beta$ rengini alır.

İkinci olarak, $F(w) \cap F(v) = \emptyset$ olur. $\gamma$ rengi $w$'de ve $v$'de boş olsun. Birinci iddiaya göre $\alpha$ rengi $w$'de boş değildir, bu yüzden $w$'den başlayan $\alpha\gamma$-yolu $P$ vardır. Uçları $w$ ve bir başka köşedir. $u$ köşesi $P$'nin ucu değilse, $\alpha$ rengi $u$'da boş olduğu için $u$ köşesi $P$ üzerinde değildir. $P$ üzerinde $\alpha$ ile $\gamma$ renklerinin yerini değiştirin. O zaman $\alpha$ rengi $w$'de boş olur ve $u$'da hâlâ boştur. $uw$ ayrıtına $\alpha$ rengini verin. Şimdi $\beta$ rengi $u$'da boştur ve $P$'nin $\beta$ renkli bir ayrıtı olmadığı için $v$'de hâlâ boştur. $e$ ayrıtına $\beta$ rengini verin. $u$ köşesi $P$'nin öbür ucuysa, $v$ köşesi $P$ üzerinde değildir, çünkü $v$ bir uç değildir ve $\gamma$ rengi $v$'de boştur. Bu durumda $v$'den başlayan $\alpha\gamma$-yolu farklı bir yoldur ve $u$'da bitmez. Bu yol üzerinde $\alpha$ ile $\gamma$ renklerinin yerini değiştirin. O zaman $\alpha$ rengi hem $u$'da hem $v$'de boş olur ve $e$ ayrıtı $\alpha$ rengini alır.

Böylece $F(u)$, $F(v)$ ve $F(w)$, $k$ rengin ayrık alt kümeleridir ve @eq:ecol-shannon-free ile
$$ 3k - 3\Delta + 2 \le |F(u)| + |F(v)| + |F(w)| \le k . $$
Bu, $2k \le 3\Delta - 2$ verir. Ama $k = \lfloor 3\Delta/2 \rfloor \ge (3\Delta - 1)/2$ olduğundan $2k \ge 3\Delta - 1$ olur. Bu çelişki, yukarıdaki durumlardan birinin geçerli olduğunu ve $e$ ayrıtının bir renk aldığını gösterir.
:::

## Çoklu çizgeler için Vizing sınırı

Bir çoklu çizgenin [katlılık]{.idx} değeri $\mu(G)$, iki köşeyi birleştiren en çok ayrıt sayısıdır. Vizing, 1964 tarihli aynı makalede ikinci bir sınır ispatladı [@vizing1964]. İspatı, paralel ayrıtlara dikkat ederek @sec:ecol-vizing içindeki gibi yelpazeler kullanır.

::: theorem thm:ecol-vizing-multigraph (Çoklu çizgeler için Vizing teoremi) {lean="none: Mathlib has no edge colorings of multigraphs; the proof is long"}
İlmeği olmayan her $G$ çoklu çizgesi için $\chi'(G) \le \Delta(G) + \mu(G)$ olur.
:::

Basit bir çizge için $\mu = 1$ olur ve sınır @thm:ecol-vizing teoremidir. $\Delta$ çift olan Shannon üçgeninde $\mu = \Delta/2$ olur ve iki sınır da $3\Delta/2$ verir; bu, kesin değerdir. İki sınır birbiriyle karşılaştırılamaz: $\mu$ küçükken Vizing sınırı, $\mu$ büyükken Shannon sınırı daha iyidir. İkisi de en iyi olası sınırdır.

::: check chk:ecol-multigraphs
1. $\Delta = 5$ olan Shannon üçgenini çizin ve ayrıtlarını yedi renkle boyayın.
2. Bir çoklu çizgenin $\Delta = 6$ ve $\mu = 2$ değerleri var. İki sınırdan hangisi daha iyidir?
3. @thm:ecol-konig teoreminin Kőnig ispatı neden iki parçalı çoklu çizgeler için işe yarar, ama @def:ecol-fan içindeki yelpaze neden basit bir çizge ister?
:::
