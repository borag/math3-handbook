---
title: Veri işleme
source: content/P5-information-theory/02-divergence-information/05-mutu-data-processing.md
source_hash: "12842da2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kamera bir sokağın resmini çeker, bir program resmi sıkıştırır, başka bir program da arabaları sayar. Hiçbir program, sokak hakkında resimde bulunmayan bir bilgi ekleyemez. Şimdi bunu ifade edip ispatlayalım.

::: definition def:mutu-markov-triple (Markov üçlüsü) {lean="none: Mathlib has conditional independence, but this form for three finite variables is new"}
Sonlu sayıda değer alan $X, Y, Z$ rastgele değişkenleri aşağıdaki eşitliği sağlıyorsa bunlara **rastgele değişkenlerin Markov üçlüsü** (Markov triple of random variables) denir ve $X \to Y \to Z$ yazılır:
$$ \mathbb{P}(Z = z \mid X = x, Y = y) = \mathbb{P}(Z = z \mid Y = y) $$ {#eq:mutu-markov}
Eşitlik bütün $x, y, z$ değerleri için, $\mathbb{P}(X = x, Y = y) > 0$ olduğu sürece geçerli olmalıdır.
:::

Yani $Z$, belki yeni bir rastgelelikle, $Y$'den elde edilir ve $X$'e bakmaz. @eq:mutu-markov eşitliğini $\mathbb{P}(X = x \mid Y = y)$ ile çarpın. O zaman tanım, $Y$'nin pozitif olasılıklı her değeri verildiğinde $X$ ile $Z$'nin bağımsız olduğunu söyler. @def:mutu-conditional gereğince şu geçerlidir:
$$ X \to Y \to Z \quad \text{ancak ve ancak şu durumda:} \quad I(X; Z \mid Y) = 0 . $$ {#eq:mutu-markov-information}
Bu koşul $X$ ve $Z$ için aynıdır. Dolayısıyla $X \to Y \to Z$, ancak ve ancak $Z \to Y \to X$ ise geçerlidir. Her $g$ fonksiyonu için $X \to Y \to g(Y)$ üçlüsü Markov'dur.

::: theorem thm:mutu-data-processing (Veri işleme eşitsizliği) {lean="none: Mathlib has the inequality for the divergence, not for the information"}
$X \to Y \to Z$, sonlu sayıda değer alan değişkenlerin bir Markov üçlüsü olsun. Buradaki **veri işleme eşitsizliği** (data processing inequality) şudur:
$$ I(X; Z) \le I(X; Y) . $$ {#eq:mutu-data-processing}
Eşitlik, ancak ve ancak $X \to Z \to Y$ de bir Markov üçlüsü ise geçerlidir.
:::

::: proof
@eq:mutu-two-expansions gereğince şunu elde ederiz:
$$ I(X; Y) + I(X; Z \mid Y) = I(X; Y, Z) = I(X; Z) + I(X; Y \mid Z) . $$
Burada @eq:mutu-markov-information gereğince $I(X; Z \mid Y) = 0$ olur. Dolayısıyla $I(X; Y) - I(X; Z) = I(X; Y \mid Z) \ge 0$. Fark, ancak ve ancak $I(X; Y \mid Z) = 0$ ise $0$'dır ve bu, $X \to Z \to Y$ demektir.
:::

$Z \to Y \to X$ de bir Markov üçlüsü olduğundan $I(X; Z) \le I(Z; Y)$ de geçerlidir. İki uç arasındaki bilgi, en çok iki halkanın her birindeki bilgi kadardır.

::: example ex:mutu-ten-copies (On gürültülü kopya)
$X_0$ hilesiz bir bit olsun. $X_k$ da $X_{k-1}$'in, daha önceki her şeyden bağımsız olarak $p$ olasılıkla yanlış olan bir kopyası olsun. $X_k \ne X_0$ olmasının olasılığı $p_k$, $p_0 = 0$ olmak üzere $p_k = p_{k-1} * p$ eşitliğini sağlar. $*$ işleminin tanımından şunu elde ederiz:
$$ 1 - 2(a * b) = (1 - 2a)(1 - 2b) . $$ {#eq:mutu-star}
Dolayısıyla $1 - 2p_k = (1 - 2p)^k$ olur ve @eq:mutu-noisy-bit gereğince $I(X_0; X_k) = 1 - h(p_k)$ olur.

$p = 0.1$ ve $k = 10$ için bu, $p_{10} = \frac12 (1 - 0.8^{10}) = 0.4463$ ve $I(X_0; X_{10}) = 0.0083$ verir. Bunlar @fig:mutu-processing içindeki sütunlardır. @thm:mutu-data-processing ile söylendiği gibi, her adımda azalırlar. Büyük $k$ için art arda gelen iki sütunun oranı $0.8^2 = 0.64$ sayısına yakındır. @sec:mutu-contraction bu sayıyı açıklar.
:::

## Hiçbir şey kaybetmeyen istatistikler

Verinin bir $T = g(X)$ fonksiyonuna istatistik denir. $X$'in dağılımının bilinmeyen bir $U$'ya bağlı olduğunu varsayalım. @thm:mutu-data-processing gereğince $I(U; T) \le I(U; X)$ olur ve eşitlik ancak ve ancak $U \to T \to X$ ise geçerlidir. Dolayısıyla $T$, ancak ve ancak $T$ verildiğinde verinin dağılımı $U$'ya bağlı değilse hiçbir şey kaybetmez. O zaman $U$'nun her dağılımı için, verinin $U$ hakkında söylediği her şey $T$'nin içindedir.

::: example ex:mutu-number-of-heads (Tura sayısı)
Bir paranın tura olasılığı, her biri $\frac12$ olasılıkla, $0.5$ ya da $0.9$'dur ve bu $U$'dur. Parayı $n$ kez atarız. $U = u$ olduğunda $k$ turalı bir kelimenin olasılığı $u^k (1 - u)^{n - k}$ olur, bu yüzden $k$ turalı bütün kelimelerin olasılığı aynıdır. Tura sayısı $T$ verildiğinde kelime, her iki para için de, $\binom nk$ kelime üzerinde düzgün dağılır. Dolayısıyla $I(U; X^n) = I(U; T)$.

$n = 3$ için bir hesap $I(U; T) = 0.3691$ verir. Üç atışın hepsinin tura olup olmadığı sorusu yalnızca $0.2913$ bit, en az ikisinin tura olup olmadığı sorusu ise $0.2406$ bit korur. $n = 20$ için tura sayısı, $U$'da saklı olan bir bitin $0.9346$ kadarını verir.
:::

## Iraksama için veri işleme

Bir kanal ayrıca iki dağılımı birbirine yaklaştırır.

::: theorem thm:mutu-divergence-processing (Iraksama için veri işleme) {lean="none: Mathlib has it for maps as InformationTheory.klDiv_map_le and for kernels as InformationTheory.klDiv_comp_right_le"}
$p$ ve $q$, $\mathcal{X}$ üzerinde dağılımlar, $W$ da $\mathcal{X}$'ten $\mathcal{Y}$'ye bir kanal olsun. O zaman şu geçerlidir:
$$ D(pW \,\Vert\, qW) \le D(p \,\Vert\, q) . $$ {#eq:mutu-divergence-processing}
Özel olarak, her $A \subseteq \mathcal{X}$ kümesi için $d(p(A) \,\Vert\, q(A)) \le D(p \,\Vert\, q)$ olur.
:::

::: proof
$D(p \,\Vert\, q) = \infty$ ise ispatlanacak bir şey yoktur. Sonlu olsun. $y$'yi sabit tutalım ve @lem:mutu-log-sum sonucunu, her $x$ için bir ikili olmak üzere, $p(x) W_x(y)$ ve $q(x) W_x(y)$ sayılarına uygulayalım:
$$ (pW)(y) \log \frac{(pW)(y)}{(qW)(y)} \le \sum_{x \in \mathcal{X}} p(x) W_x(y) \log \frac{p(x) W_x(y)}{q(x) W_x(y)} . $$ {#eq:mutu-processing-step}
$W_x(y) = 0$ olan bir terim $0$'dır. Diğer her terimde $W_x(y)$ çarpanı bölümde sadeleşir. Dolayısıyla sağ taraf $\sum_x p(x) W_x(y) \log \frac{p(x)}{q(x)}$ olur; burada $p(x) = 0$ olan terimler $0$'dır. Şimdi $y$ üzerinden toplayalım. $\sum_y W_x(y) = 1$ olduğundan sağ tarafların toplamı $D(p \,\Vert\, q)$ olur.

Son iddia için $W$, $x$'i $x \in A$ ise $1$'e, değilse $0$'a göndersin. O zaman $pW$ ve $qW$, olasılıkları $p(A)$ ve $q(A)$ olan paraların dağılımlarıdır.
:::

::: example ex:mutu-die-groups (Hileli bir zar)
$p$, olasılıkları $0.1, 0.1, 0.1, 0.1, 0.1, 0.5$ olan zar, $q$ da hilesiz zar olsun. O zaman $D(p \,\Vert\, q) = 0.4240$. Yalnızca sayının çift olup olmadığını gördüğümüzü varsayalım. O zaman olasılıklar $0.7$ ve $0.5$ olur ve $d(0.7 \,\Vert\, 0.5) = 0.1187$. Yalnızca sayının altı olup olmadığını görürsek $d(0.5 \,\Vert\, \frac16) = 0.4240$ olur ve hiçbir şey kaybolmaz.

Bu, log-toplam eşitsizliğindeki eşitlik durumundan çıkar. $q$ pozitif olduğunda iki $x$ noktası, ancak ve ancak aynı $p(x)/q(x)$ oranına sahipse kayıpsız olarak birleştirilebilir. $1$ ile $5$ arasındaki yüzlerin hepsinin oranı $0.6$'dır.
:::

Teoremin son iddiası, bir ıraksamadan olaylara giden yoldur. Bir olayın olasılığı $p$ altında büyük, $q$ altında küçükse ıraksama büyüktür. @sec:mutu-pinsker ve @sec:mutu-testing bunun üzerine kuruludur.

::: check chk:mutu-data-processing
1. $X \to Y \to Z$ ve $I(X; Y) = 0.2$, $I(Y; Z) = 0.1$ olsun. $I(X; Z)$ hakkında ne söyleyebilirsiniz?
2. $X_0 \to X_1 \to \cdots$, tek bir geçiş olasılıkları matrisi olan bir zincir olsun ve iki farklı başlangıç için $k$ adım sonraki dağılımları $p_k$ ve $q_k$ olsun. $D(p_k \,\Vert\, q_k)$ değerinin $k$ büyürken hiçbir zaman artmadığını gösterin.
3. $g$ birebir olmayan bir fonksiyon olmak üzere $Z = g(Y)$ ve $I(X; Z) = I(X; Y) > 0$ koşullarını sağlayan bir $X \to Y \to Z$ Markov üçlüsü verin.
:::
