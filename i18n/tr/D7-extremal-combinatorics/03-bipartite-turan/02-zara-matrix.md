---
title: Matrisler için sınır
source: content/D7-extremal-combinatorics/03-bipartite-turan/02-zara-matrix.md
source_hash: "66fc6c7b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sütundaki ikilileri sayma yöntemi bütün $s$ ve $t$ değerleri için işe yarar. Bir sütundaki $s$ tane birden oluşan kümeleri sayarız. @fig:zara-double-count, $s = 2$ durumunu gösteriyor.

::: figure fig:zara-double-count {fig=d7-zara-double-count width=1}
$s = 2$ için iki yoldan sayma. (a) 4 satırlı ve 5 sütunlu bir matris. Sütunlardaki birlerin sayıları 3, 2, 2, 2, 2'dir. (b) Her sütundaki birlerin oluşturduğu ikililer, satırlar arasında yaylar olarak. (c) Satır ikilileri ve her ikiliyi içeren sütunların sayısı. Toplamlar (b)'de $3 + 1 + 1 + 1 + 1 = 7$ ve (c)'de $2 + 1 + 1 + 1 + 1 + 1 = 7$ olur. 12 ikilisi iki kez geçer, bu yüzden 1 ve 2 numaralı satırlarda bir dikdörtgen vardır.
:::

::: theorem thm:zara-kst-matrix (Kővári, Sós ve Turán)
Bütün $m, n, s, t \ge 1$ doğal sayıları için şu eşitsizlik geçerlidir:
$$ z(m, n; s, t) \le (t - 1)^{1/s} \, m \, n^{1 - 1/s} + (s - 1) \, n . $$ {#eq:zara-kst}
:::

Bu, **Kővári-Sós-Turán teoremi**nin (Kővári-Sós-Turán theorem) matris biçimidir [@kovari1954]. İspatın iki adımı vardır. Önce bir sütundan ve o sütundaki birlerin $s$ tanesinden oluşan ikilileri sayarız. Sonra, $s$. kuvvetlerin toplamının bütün terimler eşit olduğunda en küçük olduğunu kullanırız.

::: proof
Birlerden oluşan $s$'ye $t$ bir blok içermeyen bir matris alalım ve $c_j$, $j$ sütunundaki birlerin sayısı olsun. $S$, $s$ satırdan oluşan bir küme olmak ve $j$ sütununda $S$'nin bütün satırlarında bir bulunmak üzere $(S, j)$ ikililerini sayalım. $j$ sütunu $\binom{c_j}{s}$ ikilide bulunur. Bir $S$ kümesi en çok $t - 1$ ikilide bulunur, çünkü $t$ sütun bir blok verirdi. Buradan şunu elde ederiz:
$$ \sum_{j=1}^{n} \binom{c_j}{s} \le (t - 1) \binom{m}{s} \le \frac{(t - 1) \, m^s}{s!} . $$ {#eq:zara-count}
$y_j = \max(c_j - s + 1, 0)$ olsun. $c_j \ge s$ ise $c_j (c_j - 1) \cdots (c_j - s + 1)$ çarpımının $s$ çarpanından her biri en az $y_j$'dir. $c_j < s$ ise $y_j = 0$ olur. Böylece her iki durumda da $\binom{c_j}{s} \ge y_j^s/s!$ olur ve @eq:zara-count eşitsizliği $\sum_j y_j^s \le (t - 1) \, m^s$ verir.

$\bar y$, $n$ tane $y_j$ sayısının aritmetik ortalaması olsun. $y \mapsto y^s$ fonksiyonu $y \ge 0$ için dışbükeydir, bu yüzden $\bar y^s \le \frac{1}{n} \sum_j y_j^s$ olur. Dolayısıyla şu elde edilir:
$$ \bar y \le \left( \frac{(t - 1) \, m^s}{n} \right)^{1/s} = (t - 1)^{1/s} \, m \, n^{-1/s} . $$
Son olarak, her $j$ için $c_j \le y_j + s - 1$ olur. Böylece birlerin sayısı $\sum_j c_j \le n \bar y + (s - 1) n$ olur ve bu, en çok @eq:zara-kst eşitsizliğinin sağ tarafı kadardır.
:::

::: example ex:zara-kst-numbers (Sınır ne kadar iyi?)
$s = t = 2$ ve $m = n$ için sınır $n^{3/2} + n$ olur. $n = 7$ için bu $7 \sqrt 7 + 7 \approx 25.52$ eder, yani 25 tane bire izin verir. Gerçek değer 21'dir. Kayıp, $\binom{m}{s} \le m^s/s!$ adımından ve $y_j$ sayılarından gelir. Sonraki kısım $s = 2$ için ikisinden de kaçınır.

Matrisin iki tarafı farklı roller oynar. $m = 3$ ve $n = 12$ için sınır $3 \sqrt{12} + 12 \approx 22.39$, yani 22 verir. $z(3, 12; 2, 2) = z(12, 3; 2, 2)$ olduğundan sınırı 12 satır ve 3 sütunla da kullanabiliriz. Bu, $12 \sqrt 3 + 3 \approx 23.78$, yani 23 verir. @prop:zara-wide gereğince kesin değer $12 + 3 = 15$'tir.

$s = 1$ için sınır $(t - 1) m$ olur ve $t \le n + 1$ için kesindir: her satıra $t - 1$ tane bir koyun.
:::

## Çizgeler için ne söyler

$G$, köşeleri $v_1, \dots, v_n$ olan bir çizge olsun. $G$'nin [[adjacency-matrix|komşuluk matrisi]], $v_i v_j$ bir ayrıt ise $i$ satırında ve $j$ sütununda bir içerir. Matris simetriktir, köşegeninde sıfırlar vardır ve $2 e(G)$ tane bir içerir.

::: proposition prop:zara-graphs (Çizgeler ve matrisler)
$n, s, t \ge 1$ olsun. O zaman $2 \operatorname{ex}(n, K_{s,t}) \le z(n, n; s, t)$ ve $z(n, n; t, t) \le \operatorname{ex}(2n, K_{t,t})$ olur.
:::

::: proof
$G$, $K_{s,t}$ içermeyen, $n$ köşeli ve en çok sayıda ayrıtı olan bir çizge olsun. Komşuluk matrisinin, bir $S$ kümesinin satırlarında ve bir $T$ kümesinin sütunlarında birlerden oluşan bir bloku olduğunu varsayalım; burada $\lvert S \rvert = s$ ve $\lvert T \rvert = t$ olsun. Köşegen sıfırdır, bu yüzden hiçbir indis hem $S$'de hem $T$'de bulunmaz. O zaman $S$ ve $T$'nin köşeleri $G$'de bir $K_{s,t}$ oluşturur ve bu, $G$'nin seçimiyle çelişir. Demek ki matriste en çok $z(n, n; s, t)$ tane bir vardır. İkinci iddia için: $z(n, n; t, t)$ tane bir içeren ve $t$'ye $t$ bloku olmayan bir matris, $2n$ köşeli ve $K_{t,t}$ içermeyen iki parçalı bir çizgedir.
:::

$m = n$ alınınca birinci eşitsizlik ve @thm:zara-kst-matrix, tam olarak @thm:tur-kst içindeki $\operatorname{ex}(n, K_{s,t})$ sınırını verir. O teoremde $s \le t$ varsayılır. Bir matris için buna ihtiyacımız yoktur, ama bir kare matris için hangi tarafa $s$ deneceğini seçebiliriz. Sabit $s < t$ ve büyük $n$ için $2 - 1/s$ üssü $2 - 1/t$ üssünden daha iyidir.

::: example ex:zara-seven-graph (Yedi köşe)
$n = 7$ ve $s = t = 2$ için önerme $\operatorname{ex}(7, C_4) \le 21/2$, yani en çok 10 verir. Gerçek değer 9'dur (@exr:esst-c4-quotient). Bir çizgenin komşuluk matrisi özel bir matristir: simetriktir ve köşegeninde bir yoktur. @exr:zara-equality-graph, bir çizgenin matrisler için en iyi sınıra yalnızca $n = 3$ için ulaştığını gösterir.
:::

Sınıflarının büyüklükleri $s \le t$ olan her iki parçalı $H$ çizgesi, $K_{s,t}$'nin bir alt çizgesidir. Bu yüzden, $s$ ve $t$'ye bağlı bir $c$ sabitiyle $\operatorname{ex}(n, H) \le \operatorname{ex}(n, K_{s,t}) \le c \, n^{2 - 1/s}$ olur. @thm:drch-turan-bipartite gereğince, bir sınıfın bütün köşelerinin en çok $r$ komşusu olması $2 - 1/r$ üssünün geçerli olması için yeterlidir. Örneğin küp çizgesinin sınıflarının büyüklüğü 4'tür, ama bütün dereceler 3'tür; bu yüzden üssü en çok $5/3$'tür, $7/4$ değil.

::: check chk:zara-matrix
1. @thm:zara-kst-matrix, $z(16, 16; 2, 2)$ için ne verir?
2. $s$'ye $t$ bir blok olmadığını ispatın hangi adımında kullanırız?
3. $z(100, 100; 2, 3)$ ve $z(100, 100; 3, 2)$ için sınırları karşılaştırın. Hangisi daha küçüktür? $z(100, 100; 3, 2)$ en çok ne kadar büyüktür?
:::
