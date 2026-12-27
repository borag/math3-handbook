---
title: Stepanov teoremi
source: content/N20-geometric-measure-theory/02-lipschitz-functions/04-lipf-stepanov.md
source_hash: "80f26c6b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir fonksiyon hiçbir noktanın yakınında Lipschitz olmayabilir ve yine de birçok noktada türevlenebilir olabilir. Rademacher teoreminin her seferinde tek bir noktaya bakan bir biçimi var mıdır?

$U \subseteq \mathbb{R}^n$ açık olsun ve $f \colon U \to \mathbb{R}^N$ herhangi bir dönüşüm olsun. Sürekli ya da ölçülebilir olduğunu varsaymıyoruz. Şu küme verilsin:
$$ S = \Big\{ x \in U : \limsup_{y \to x} \frac{|f(y) - f(x)|}{|y - x|} < \infty \Big\} . $$ {#eq:lipf-stepanov-set}
$f$, $x$ noktasında türevlenebilirse $x \in S$ olur. Teorem, karşıtının bir sıfır ölçülü küme farkıyla doğru olduğunu söyler.

::: lemma lem:lipf-stepanov-set (S kümesi bir Borel kümesidir)
$k \in \mathbb{N}$ için $S_k$, şu koşulu sağlayan $x \in U$ noktalarının kümesi olsun:
$$ |f(y) - f(x)| \le k|y - x| \qquad \text{şu noktaların her biri için: } y \in U \text{ ve } |y - x| < \tfrac1k . $$ {#eq:lipf-stepanov-k}
Her $S_k$, $U$ içinde kapalıdır ve $S = \bigcup_k S_k$ olur. Dolayısıyla $S$ bir Borel kümesidir.
:::

::: proof
İkinci önerme, üst limitin tanımıdır. $x_i \in S_k$ noktaları $x \in U$ noktasına yakınsasın. Büyük $i$ için $|x - x_i| < \frac1k$ olur, bu yüzden $|f(x) - f(x_i)| \le k|x - x_i|$ ve $f(x_i) \to f(x)$ olur. $y \in U$ noktası $|y - x| < \frac1k$ koşulunu sağlasın. O zaman büyük $i$ için $|y - x_i| < \frac1k$ ve $|f(y) - f(x_i)| \le k|y - x_i|$ olur. $i \to \infty$ limiti, $x$ için @eq:lipf-stepanov-k koşulunu verir.
:::

::: theorem thm:lipf-stepanov (Stepanov)
$U \subseteq \mathbb{R}^n$ açık ve $f \colon U \to \mathbb{R}^N$ herhangi bir dönüşüm olsun. O zaman $f$, @eq:lipf-stepanov-set içindeki $S$ kümesinin hemen her noktasında türevlenebilirdir.
:::

Bu teoreme **Stepanov teoremi** (Stepanov's theorem) denir. İspat Malý'ye aittir [@maly1999]. $S$'nin bir noktasının yakınında $f$'nin grafiği, @fig:lipf-stepanov içindeki gibi, ona bu noktada dokunan iki Lipschitz fonksiyonunun grafikleri arasında kalır.

::: proof
$f$'nin $S$ kümesi, her $f_i$ koordinatının $S$ kümesinin içindedir. Bu yüzden $N = 1$ varsayabiliriz.

$k \in \mathbb{N}$ olmak üzere ve $B \subseteq U$, yarıçapı rasyonel, merkezinin koordinatları rasyonel ve üzerinde $f$'nin sınırlı olduğu bir açık yuvar olmak üzere bütün $(B, k)$ ikililerini ele alalım. Bu ikililer sayılabilir çokluktadır. Her ikili için şunları tanımlayalım:
$$ u(x) = \sup_{y \in B} \big( f(y) - k|x - y| \big) , \qquad v(x) = \inf_{y \in B} \big( f(y) + k|x - y| \big) , \qquad x \in B . $$ {#eq:lipf-envelopes}
Her ikisi de gerçek değerlidir, çünkü $f$, $B$ üzerinde sınırlıdır. @thm:lipf-mcshane içindeki gibi her ikisinin de sabiti $k$'dir ve $y = x$ almak, $B$ üzerinde $v \le f \le u$ olduğunu gösterir. @thm:lipf-rademacher gereğince öyle bir $Z_{B, k} \subset B$ sıfır ölçülü kümesi vardır ki $u$ ve $v$, $B \setminus Z_{B, k}$ kümesinin her noktasında türevlenebilirdir. Bütün bu sıfır ölçülü kümelerin $Z$ birleşimi de sıfır ölçülü bir kümedir.

$x \in S \setminus Z$ olsun. En az bir $k$ için $x \in S_k$ olur. Yukarıdaki gibi, $x$'i içeren ve çapı $\frac1k$'den küçük olan bir $B$ yuvarı seçelim. O zaman $y \in B$ için $|f(y) - f(x)| \le k|y - x| \le 1$ olur. Dolayısıyla $f$, $B$ üzerinde sınırlıdır ve $(B, k)$ bu ikililerden biridir. Ayrıca bütün $y \in B$ için $f(y) - k|x - y| \le f(x)$ olur, bu yüzden $u(x) = f(x)$ olur. Aynı şekilde $v(x) = f(x)$ olur.

$u - v \ge 0$ fonksiyonu $x$ noktasında $0$'dır ve orada türevlenebilirdir. Bu yüzden $D(u - v)(x) = 0$ olur ve $u$ ile $v$, $x$ noktasında aynı $M$ türevine sahiptir. $B$ üzerinde $v \le f \le u$ olmasından şunu elde ederiz:
$$ v(y) - v(x) - M(y - x) \le f(y) - f(x) - M(y - x) \le u(y) - u(x) - M(y - x) . $$
Dıştaki her iki terim de $|y - x|$ ile bölündüğünde $y \to x$ için $0$'a yakınsar. Dolayısıyla $f$, $x$ noktasında türevlenebilirdir ve türevi $M$'dir.
:::

::: figure fig:lipf-stepanov {fig=n20-lipf-stepanov width=0.85}
$B = (-1, 1)$ üzerinde sıçramaları olan bir $f$ fonksiyonu. Fonksiyon, $0$'a doğru küçülen aralıklar üzerinde sırayla $\frac12 y^2$ ya da $-\frac12 y^2$ olur (kalın). İspattaki $u$ ve $v$ fonksiyonları $k = 1$ için (ince) $f$'yi arasına alır ve ona $0$ noktasında dokunur. Bu yüzden $f$'nin oradaki türevi $0$'dır.
:::

::: example ex:lipf-wild (Kapalı bir kümenin dışında vahşi olan bir fonksiyon)
$K \subset \mathbb{R}$ kapalı ve boş olmayan bir küme olsun, $E \subset \mathbb{R}$ hem kendisi hem de tümleyeni yoğun olan bir küme olsun ve $x \in E$ için $f(x) = d(x, K)^2$, $x \notin E$ için $f(x) = 0$ olsun. $x \in K$ noktasında $|f(y) - f(x)| \le |y - x|^2$ olur, bu yüzden $f'(x) = 0$ ve $x \in S$ olur. $x \notin K$ ise fonksiyon $x$'in yakınında hem $0$ değerini hem de sabit bir pozitif sayının üstünde kalan değerleri, her ikisini de yoğun kümeler üzerinde alır. Bu yüzden $f$, $x$ noktasında sürekli değildir ve $x \notin S$ olur. Dolayısıyla $S = K$ olur ve $f$, $S$'nin her noktasında türevlenebilirdir. $K$ bir şişman Cantor kümesi ise $S$'nin ölçüsü pozitiftir, oysa üzerinde $f$'nin Lipschitz olduğu hiçbir açık aralık yoktur.
:::

$f$, $U$'nun kompakt alt kümeleri üzerinde Lipschitz ise $S = U$ olur ve @thm:lipf-rademacher yeniden elde edilir. Doğru üzerinde monoton bir fonksiyon için teorem, hemen her yerde bir türev verir (@exr:lipf-monotone).

::: check chk:lipf-stepanov
1. Rasyonel sayılar üzerinde $f = 1$, başka yerlerde $f = 0$ olsun. $S$ nedir?
2. $f(x) = \sqrt{|x|}$ için $0 \in S$ midir? $f(0) = 0$ olmak üzere $f(x) = x \sin \frac1x$ için $0 \in S$ midir? $f$ bu iki durumun hangisinde $0$ noktasında türevlenebilirdir?
3. İspat neden yalnızca sayılabilir çoklukta $B$ yuvarı kullanır?
:::
