---
title: Primer ayrışım
source: content/A4-rings/11-noetherian-rings/07-noeth-primary.md
source_hash: "eaf07880"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Primer idealler

$\mathbb{Z}$ içinde $360 = 2^3 \cdot 3^2 \cdot 5$ çarpanlara ayrılışı, $(360)$ idealini bir kesişim olarak verir:
$$ (360) = (8) \cap (9) \cap (5) , $$
çünkü bir sayı ancak ve ancak $8$'in, $9$'un ve $5$'in katı ise $360$'ın katıdır. Sağdaki idealler asal ideallerin kuvvetleridir. UFD olmayan bir halkada elemanların çarpanlara ayrılışı bozulabilir, ama kesişim yeni bir biçimde korunur. Parçalar primer ideallerdir.

::: definition def:noeth-primary (Primer ideal)
Bir $R$ halkasının $Q \neq R$ ideali için $ab \in Q$ ve $a \notin Q$ olması bir $n \geq 1$ için $b^n \in Q$ olmasını gerektiriyorsa $Q$'ya **primer ideal** (primary ideal) denir.
:::

::: lean def:noeth-primary
:::

Her asal ideal primerdir ($n = 1$ ile). Başka bir deyişle, $Q$ ancak ve ancak $Q \neq R$ ise ve $R/Q$ halkasının her sıfır böleni nilpotent ise primerdir. Bir $a \notin Q$ için $ab \in Q$ ise $b$'nin sınıfı $R/Q$ içinde bir sıfır bölendir. $b^n \in Q$ ise bu sınıf nilpotenttir.

Bir $I$ idealinin *radikali*, şu kümedir:
$$ \sqrt{I} = \{ a \in R : a^n \in I \text{, şu tam sayılardan biri için: } n \geq 1 \} . $$
Bu küme $I$'yı içerir. Örneğin $\mathbb{Z}$ içinde $\sqrt{(12)} = (6)$, $F[x, y]$ içinde $\sqrt{(x^2, y)} = (x, y)$ olur.

::: proposition prop:noeth-primary-radical (Primer bir idealin radikali)
$Q$ primer bir ideal ise $\sqrt{Q}$ bir asal idealdir ve $Q$'yu içeren en küçük asal idealdir.
:::

::: proof
$P = \sqrt{Q}$ olsun. $a^m \in Q$ ve $b^n \in Q$ ise $(a + b)^{m+n}$ açılımının her $\binom{m+n}{k} a^k b^{m+n-k}$ terimi için $k \geq m$ ya da $m + n - k \geq n$ olur, bu yüzden terim $Q$ içindedir. Dolayısıyla $a + b \in P$ olur ve $(ra)^m = r^m a^m \in Q$ eşitliği $ra \in P$ verir. Ayrıca $-a \in P$ olduğundan $P$ bir idealdir. $1 \notin Q$ olduğundan $P \neq R$ elde edilir. $ab \in P$ ve $a \notin P$ olsun. O zaman bir $n$ için $a^n b^n \in Q$ olur ve $a^n \notin Q$ olur. $Q$ primer olduğundan bir $k$ için $(b^n)^k \in Q$ olur, yani $b \in P$ olur. Demek ki $P$ asaldır. $Q$'yu içeren bir $P'$ asal ideali $P$'yi de içerir: $a^n \in Q \subseteq P'$ ise $a \in P'$ olur.
:::

::: lean prop:noeth-primary-radical
:::

$\sqrt{Q} = P$ ise $Q$'ya *$P$-primer* deriz. $\mathbb{Z}$ içindeki primer idealler, açılıştaki örnekteki ideallerdir.

::: proposition prop:noeth-primary-z (Tam sayıların primer idealleri)
$\mathbb{Z}$'nin primer idealleri $(0)$ ve $p$ asal, $k \geq 1$ olmak üzere $(p^k)$ idealleridir. $(p^k)$'nin radikali $(p)$'dir.
:::

::: proof
$(0)$ ideali asaldır. $p$ asal ve $k \geq 1$ olsun. $a \in \mathbb{Z}$ sayısı $p$ ile aralarında asal ise $a$'nın sınıfı $\mathbb{Z}/p^k$ içinde tersinirdir. Bu yüzden $\mathbb{Z}/p^k$ halkasının bir sıfır böleni, $p$'nin bir katının sınıfıdır ve onun $k$. kuvveti $0$'dır. Dolayısıyla $(p^k)$ primerdir ve radikali $(p)$'dir. $n > 1$ iki farklı asal çarpana sahipse $n = p^k m$ yazın; burada $p \nmid m$ ve $m > 1$ olsun. O zaman $p^k m \in (n)$ olur, ama $p^k \notin (n)$ olur ve $m$'nin hiçbir kuvveti $(n)$ içinde değildir, çünkü $p$ onu bölmez. Dolayısıyla $(n)$ primer değildir. $(1)$ ideali tanım gereği primer değildir.
:::

@fig:noeth-primary-z içindeki resim bu idealleri her asal için bir sütun olacak biçimde gösterir ve üç sütunun her birinden bir ideal alarak $(360)$'ı bulur.

::: figure fig:noeth-primary-z {fig=a4-noeth-primary-z width=0.75}
$p = 2, 3, 5, 7$ için $\mathbb{Z}$'nin $(p^k)$ primer idealleri. Her sütun $(p) \supsetneq (p^2) \supsetneq (p^3) \supsetneq \cdots$ zinciridir ve içindeki her idealin radikali en üstteki $(p)$'dir. $(8)$, $(9)$ ve $(5)$ idealleri işaretlidir: kesişimleri $(360)$'tır.
:::

## Primer, bir asalın kuvveti demek değildir

$F[x, y]$ içinde $Q = (x^2, y)$ ideali primerdir. $F[x, y]/Q$ bölüm halkası $F[x]/(x^2)$'dir ve elemanları $c, d \in F$ için $c + dx$ biçimindedir. $c \neq 0$ ise $c + dx$ tersinirdir ve tersi $c^{-1} - c^{-2} d x$'tir. Bu yüzden her sıfır böleninde $c = 0$ olur ve $(dx)^2 = 0$ olur. $Q$'nun radikali maksimal ideal $(x, y)$'dir. Ama $Q$ bir asal idealin kuvveti değildir. $\sqrt{P^k} = (x, y)$ olan bir $P^k$ kuvvetinde $P = (x, y)$ olur ve şu kapsamalar geçerlidir:
$$ (x, y)^2 = (x^2, xy, y^2) \subsetneq (x^2, y) \subsetneq (x, y) , $$
bu yüzden $Q$, iki ardışık kuvvetin kesin olarak arasında yer alır.

::: pitfall pit:noeth-prime-power (Bir asalın kuvveti primer olmak zorunda değildir)
Karşıtı da geçersizdir. $R = F[x, y, z]/(xy - z^2)$ olsun ve $P$, $x$ ile $z$'nin sınıfları tarafından üretilen asal ideal olsun; $R/P \cong F[y]$ olur. O zaman $xy = z^2 \in P^2$ olur. Ama $x \notin P^2$ ve $y$'nin hiçbir kuvveti $P$ içinde değildir, bu yüzden $P^2$ primer değildir. Fakat maksimal bir idealin kuvveti her zaman primerdir ve @exr:noeth-two-decompositions bunu $(x, y)^2$ için ispatlar.
:::

## Lasker ve Noether teoremi

::: theorem thm:noeth-lasker-noether (Primer ayrışım)
$R$ bir Noether halkası olsun. Her $I \neq R$ ideali, sonlu sayıda primer idealin kesişimidir:
$$ I = Q_1 \cap Q_2 \cap \cdots \cap Q_r . $$
:::

::: proof
Her $K$ ve $L$ idealleri için $J = K \cap L$ olması $J = K$ ya da $J = L$ olmasını gerektiriyorsa $J \neq R$ idealine *indirgenemez* diyelim. İki iddiayı ispatlıyoruz.

Birincisi, her $I \neq R$ ideali sonlu sayıda indirgenemez idealin kesişimidir. $\mathcal{S}$, böyle olmayan $I \neq R$ ideallerinin kümesi olsun ve boş olmadığını varsayalım. @thm:noeth-equivalent gereğince bu kümenin bir maksimal elemanı $I$ vardır. O zaman $I$ indirgenemez değildir, yani $K \neq I$ ve $L \neq I$ olmak üzere $I = K \cap L$ olur. İkisi de $I$'yı kesin olarak içerir ve hiçbiri $R$ değildir, çünkü $I = K \cap R$ olsaydı $I = K$ olurdu. Maksimallik gereği $K$ ve $L$, $\mathcal{S}$ içinde değildir. Yani her biri sonlu sayıda indirgenemez idealin kesişimidir ve $I$ de öyledir. Bu bir çelişkidir.

İkincisi, her indirgenemez $Q$ ideali primerdir. $\bar R = R/Q$ halkasının idealleri, $R$'nin $Q$'yu içeren ideallerine karşılık gelir ve @thm:rquo-correspondence içindeki karşılık gelme kapsamaları korur, dolayısıyla kesişimleri de korur. Böylece $\bar R$'nin sıfır ideali indirgenemezdir ve @prop:noeth-quotient gereğince $\bar R$ Noether halkasıdır. $\bar R$'nin her $b$ sıfır böleninin nilpotent olduğunu gösteriyoruz. $a \neq 0$ için $ab = 0$ olsun. $\operatorname{Ann}(b^k) = \{ r : r b^k = 0 \}$ sıfırlayanları idealdir ve artan bir zincir oluşturur. Zincir durur, yani bir $n$ için $\operatorname{Ann}(b^n) = \operatorname{Ann}(b^{n+1})$ olur. $y \in (a) \cap (b^n)$ olsun ve $y = ra = s b^n$ yazalım. O zaman $yb = rab = 0$ olur, yani $s b^{n+1} = 0$ ve $s \in \operatorname{Ann}(b^{n+1}) = \operatorname{Ann}(b^n)$ olur. Böylece $y = s b^n = 0$ ve $(a) \cap (b^n) = 0$ olur. $0$ indirgenemez ve $(a) \neq 0$ olduğundan $(b^n) = 0$ elde ederiz. Demek ki $b$ nilpotenttir ve $Q$ primerdir.
:::

::: lean thm:noeth-lasker-noether
:::

Lasker teoremi 1905'te polinom halkaları için ispatladı [@lasker1905]. Noether bu ispatı 1921'de zincir koşulunu sağlayan her halka için buldu [@noether1921].

$\mathbb{Z}$ içinde ayrışım, açılıştaki örnekte olduğu gibi üretecin çarpanlara ayrılışıdır. $F[x, y]$ içinde ise bir çarpanlara ayırmadan daha fazlasını söyleyebilir. $I = (x^2, xy)$ ideali için şu eşitlik geçerlidir:
$$ (x^2, xy) = (x) \cap (x^2, y) , $$
ve @fig:noeth-primary-xy içindeki resim bunu merdivenlerle doğrular. $(x)$ ideali asaldır ve $(x^2, y)$ ideali $(x, y)$-primerdir. Bir tek terimli, ancak ve ancak $x^2$'nin ya da $xy$'nin katı ise iki idealde birden bulunur.

::: figure fig:noeth-primary-xy {fig=a4-noeth-primary-xy width=0.9}
$F[x, y]$ içinde $(x^2, xy) = (x) \cap (x^2, y)$ ayrışımı; $x^a y^b$ tek terimlisi $(a, b)$ noktası olarak gösterilmiştir. Solda $(x)$'in tek terimlileri. Ortada $(x^2, y)$'nin tek terimlileri. Sağda $(x^2, xy)$'nin tek terimlileri; bunlar, iki boyalı bölgede birden bulunan noktalardır.
:::

Ayrışım tek türlü değildir. Aynı ideal, @exr:noeth-two-decompositions gereğince $(x) \cap (x^2, xy, y^2)$ olarak da yazılır. İkisinde de radikaller $(x)$ ve $(x, y)$'dir. A7, en kısa bir ayrışımda radikallerin yalnızca $I$'ya bağlı olduğunu, primer ideallerin ise bağlı olmak zorunda olmadığını ispatlar.

Varyeteler bunun bir gölgesini gösterir. @prop:noeth-variety-operations gereğince $V(x^2, xy) = V(x) \cup V(x^2, y)$ olur; bu, $y$-ekseni ile orijindir. Orijin $y$-ekseni üzerinde yer aldığından varyete ikinci ideali göremez. İdealin ayrışımı, sıfır kümesinden daha fazlasını kaydeder.

::: check chk:noeth-primary
1. $(12)$, $\mathbb{Z}$'nin bir primer ideali midir? Ya $(49)$?
2. $(72)$'yi $\mathbb{Z}$'nin primer ideallerinin kesişimi olarak yazın.
3. $F[x, y]$ içinde $(x^3, y^2)$'nin radikalini bulun ve idealin primer olup olmadığına karar verin.
:::
