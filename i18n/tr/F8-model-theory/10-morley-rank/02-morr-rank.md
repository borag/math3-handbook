---
title: "Rank"
source: content/F8-model-theory/10-morley-rank/02-morr-rank.md
source_hash: "51d0ab63"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 10.1'in kuralı, $\aleph_0$-doygun bir modelde sayar ve sayımın ordinaller boyunca ilerlemesine izin verirsek bir tanıma dönüşür. Bu bölümde *tanımlanabilir*, parametrelerle tanımlanabilir demektir ve tanımlanabilir bir küme, bir $M^n$'nin bir alt kümesidir.

## Tanım

::: definition def:morr-rank (Morley rankı)
$\mathfrak{M}$, $\aleph_0$-doygun bir yapı ve $X$, $\mathfrak{M}$ içinde tanımlanabilir bir küme olsun. Her $\alpha$ ordinali için, $\operatorname{MR}(X) \geq \alpha$'nın ne zaman geçerli olduğunu $\alpha$ üzerinde özyinelemeyle tanımlarız.

1. $X$ boş değilse $\operatorname{MR}(X) \geq 0$ olur.
2. Her $i \in \mathbb{N}$ için $\operatorname{MR}(X_i) \geq \alpha$ olan, ikişer ikişer ayrık $X_0, X_1, X_2, \dots \subseteq X$ tanımlanabilir kümeleri varsa $\operatorname{MR}(X) \geq \alpha + 1$ olur.
3. Bir $\lambda$ limit ordinali için, her $\alpha < \lambda$ için $\operatorname{MR}(X) \geq \alpha$ ise $\operatorname{MR}(X) \geq \lambda$ olur.

$X$'in $\operatorname{MR}(X)$ **Morley rankı** (Morley rank), $\operatorname{MR}(X) \geq \alpha$ olan ve $\operatorname{MR}(X) \geq \alpha + 1$ olmayan $\alpha$ ordinalidir. Her $\alpha$ ordinali için $\operatorname{MR}(X) \geq \alpha$ ise $\operatorname{MR}(X) = \infty$ olur. Boş küme için $\operatorname{MR}(\emptyset) = -\infty$ koyarız.

$\varphi(x, a)$, herhangi bir $\mathfrak{M}$ yapısında, $a$ parametreleri $M$ içinde olan bir formül olsun. $\operatorname{MR}(\varphi(x, a))$ rankı, formülün $\mathfrak{M}$'nin $\aleph_0$-doygun bir elemanter genişlemesinde tanımladığı kümenin rankıdır (@cor:mtyp-saturated-size).
:::

Bütün $\alpha$ ordinalleri için $-\infty < \alpha < \infty$ sıralamasını kullanırız. $\operatorname{MR}(X) \neq \infty$ ise $X$'in *bir rankı vardır* deriz.

Böyle bir ordinalin var olduğunu kontrol edelim. Birincisi, $X \subseteq Y$ ve $\operatorname{MR}(X) \geq \alpha$ ise $\operatorname{MR}(Y) \geq \alpha$ olur. $\alpha = 0$ için bu 1. maddedir. Bir ardılda aynı $X_i$ kümeleri $Y$ için de işe yarar ve limit durumu bundan çıkar. İkincisi, $\operatorname{MR}(X) \geq \alpha$ ve $\beta \leq \alpha$ ise $\operatorname{MR}(X) \geq \beta$ olur. $\alpha$ üzerinde tümevarım kullanırız. $\alpha = \gamma + 1$ ve $\beta \leq \gamma$ ise $X$, rankı en az $\gamma$ olan bir $X_0$ içerir. Tümevarımla $X_0$'ın rankı en az $\beta$'dır, dolayısıyla $X$'inki de öyledir. Limit durumu 3. maddedir. Demek ki $\operatorname{MR}(X) \geq \alpha$ olan $\alpha$ ordinalleri, limitler altında kapalı bir başlangıç dilimi oluşturur. $X \neq \emptyset$ ise bu dilim ya bütün ordinallerden oluşur ya da bir en büyük elemanı vardır.

@fig:morr-rank, @ex:morr-classes örneğinin hesapladığı, rankı $2$ olan bir kümeyi gösterir.

::: figure fig:morr-rank {fig=f8-morr-rank width=0.72}
Sonsuz sayıda sonsuz sınıfı olan bir denklik bağıntısı taşıyan bir küme. Her satır, rankı $1$ olan bir sınıftır ve sonsuz sayıda ayrık satır vardır. Resim beş satır gösterir ve her birini dokuz noktadan sonra keser.
:::

## Rank modele bağlı değildir

::: proposition prop:morr-rank-invariant (Rankın değişmezliği)
$\mathfrak{M}$ ve $\mathfrak{N}$, $\aleph_0$-doygun $\mathcal{L}$-yapıları, $M$ içinde $a$ ve $N$ içinde $b$ de aynı $\mathcal{L}$-formüllerini sağlayan sonlu sıralılar olsun. O zaman her $\varphi(x, y)$ $\mathcal{L}$-formülü için şu geçerlidir:
$$ \operatorname{MR}(\varphi(\mathfrak{M}, a)) = \operatorname{MR}(\varphi(\mathfrak{N}, b)) . $$
Özel olarak, parametreleri bir $\mathfrak{K}$ yapısında olan bir formülün rankı $\mathfrak{K}$'nin bütün $\aleph_0$-doygun elemanter genişlemelerinde aynıdır.
:::

::: proof
Simetri gereğince şunu $\alpha$ üzerinde tümevarımla, bütün $\varphi$, $a$ ve $b$ için aynı anda göstermek yeter: $\operatorname{MR}(\varphi(\mathfrak{M}, a)) \geq \alpha$ ise $\operatorname{MR}(\varphi(\mathfrak{N}, b)) \geq \alpha$ olur.

$\alpha = 0$ için $a$ sıralısı $\exists x \, \varphi(x, y)$'yi sağlar, dolayısıyla $b$ de sağlar. Bir limitte iddia daha küçük ordinallerden çıkar. $\operatorname{MR}(\varphi(\mathfrak{M}, a)) \geq \alpha + 1$ olsun. $\varphi_i(\mathfrak{M}, c_i)$ kümeleri $\varphi(\mathfrak{M}, a)$'nın, rankı en az $\alpha$ olan, ikişer ikişer ayrık alt kümeleri olacak biçimde $\varphi_i(x, y_i)$ formülleri ve $M$ içinde $c_i$ sıralıları vardır. $a \mapsto b$ dönüşümü kısmi elemanterdir. @lem:mtyp-extend-one ile onu $c_0$'ın elemanlarına, sonra $c_1$'inkilere genişletiriz ve böyle süreriz. Tanım kümesi her adımda sonlu olduğundan lemma $\kappa = \aleph_0$ ile uygulanır. Bu, $N$ içinde, her $k$ için $(a, c_0, \dots, c_k)$ ve $(b, d_0, \dots, d_k)$ aynı $\mathcal{L}$-formüllerini sağlayacak biçimde $d_0, d_1, \dots$ sıralılarını verir. Demek ki $\varphi_i(\mathfrak{N}, d_i)$ kümeleri $\varphi(\mathfrak{N}, b)$'nin ikişer ikişer ayrık alt kümeleridir. $\varphi_i$, $c_i$ ve $d_i$ için tümevarım hipotezi gereğince rankları en az $\alpha$'dır. Dolayısıyla $\operatorname{MR}(\varphi(\mathfrak{N}, b)) \geq \alpha + 1$ olur. İkinci ifade için $\mathfrak{K}$ içinde $a = b$ alın.
:::

::: pitfall pit:morr-saturated (Rank küçük bir modelde sayılmaz)
Kısım 10.1'in, her sonlu büyüklükte bir sınıfı olan örneğinde, ayrık iki tanımlanabilir kümenin ikisi birden sonsuz olamaz, ama rank en az $2$'dir. Gerçekten de $k \geq 0$ olmak üzere $c_1, \dots, c_k$, $\aleph_0$-doygun bir genişlemede olsun. $m \geq 1$ için “$x$, $c_1, \dots, c_k$'nin hiçbiriyle $E$ bağıntısında değildir ve sınıfının $m$'den çok elemanı vardır” koşulları bir kısmi tip oluşturur. Demek ki bunların hepsini sağlayan bir eleman vardır. Bu yolla sonsuz sayıda sonsuz sınıf buluruz.
:::

## Kurallar

::: proposition prop:morr-rank-rules (Rank için kurallar)
$X$ ve $Y$, $\aleph_0$-doygun bir $\mathfrak{M}$ yapısında tanımlanabilir kümeler olsun.

1. $X \subseteq Y$ ise $\operatorname{MR}(X) \leq \operatorname{MR}(Y)$.
2. $\operatorname{MR}(X) = 0$, ancak ve ancak $X$ sonluysa ve boş değilse geçerlidir.
3. $\operatorname{MR}(X \cup Y) = \max(\operatorname{MR}(X), \operatorname{MR}(Y))$.
4. $k \geq 1$ olsun ve $Y_0, Y_1, \dots \subseteq Y$, rankı en az $\alpha$ olan ve hiçbir noktanın $k$'den çoğunun içinde olmadığı tanımlanabilir kümeler olsun. O zaman $\operatorname{MR}(Y) \geq \alpha + 1$.
5. $f \colon X \to Y$ tanımlanabilir ve örtense $\operatorname{MR}(X) \geq \operatorname{MR}(Y)$.
6. $f \colon X \to Y$ tanımlanabilir ve örtense ve her $f^{-1}(y)$ lifi sonluysa $\operatorname{MR}(X) = \operatorname{MR}(Y)$. Özel olarak tanımlanabilir, birebir örten bir dönüşüm rankı korur.
:::

::: proof
*Madde 1* tanımdan sonra gösterildi.

*Madde 2.* Sonlu bir küme, boş olmayan sonsuz sayıda ayrık küme içermez. Sonsuz bir küme sonsuz sayıda tek noktalı küme içerir ve bunlar tanımlanabilirdir.

*Madde 3.* Madde 1 gereğince $\alpha$ üzerinde tümevarımla şunu göstermek yeter: $\operatorname{MR}(X \cup Y) \geq \alpha$ ise $X$'in ya da $Y$'nin rankı en az $\alpha$'dır. Bu $\alpha = 0$ için geçerlidir. $\operatorname{MR}(X \cup Y) \geq \alpha + 1$ olsun ve $Z_i \subseteq X \cup Y$, rankı en az $\alpha$ olan ayrık kümeler olsun. Tümevarımla $Z_i \cap X$'in ya da $Z_i \cap Y$'nin rankı en az $\alpha$'dır. İki durumdan biri, diyelim birincisi, sonsuz sayıda $i$ için geçerlidir. O zaman bu $i$'ler için $Z_i \cap X$ kümeleri $\operatorname{MR}(X) \geq \alpha + 1$ olduğunu gösterir. $\alpha$ bir limit olsun. Her $\beta < \alpha$ için $X$ kümesinin ya da $Y$ kümesinin rankı en az $\beta$'dır. Bunlardan biri için bu, $\alpha$'nın altında üst sınırı olmayan bir $\beta$ ordinalleri kümesi için, dolayısıyla bütün $\beta < \alpha$ için geçerlidir.

*Madde 4.* $k$ üzerinde tümevarım kullanırız. $k = 1$ için kümeler ayrıktır. $k \geq 2$ olsun. Önce, bir $Y_i$ için $\operatorname{MR}(Y_i \cap Y_j) \geq \alpha$ olan $j \neq i$ indislerinin sonsuz bir $J$ kümesi olduğunu varsayalım. $Y_i$'nin bir noktası, $j \in J$ olan $Y_j$ kümelerinden en çok $k - 1$ tanesinin içindedir. $Y_i$ içindeki $Y_i \cap Y_j$ kümelerine uygulanan tümevarımla $\operatorname{MR}(Y_i) \geq \alpha + 1$ elde ederiz.

Değilse her $i$ için böyle sonlu sayıda $j$ vardır. O zaman $i_0 < i_1 < \cdots$ indislerini, hiçbir $r < s$ için $\operatorname{MR}(Y_{i_r} \cap Y_{i_s}) \geq \alpha$ olmayacak biçimde art arda seçeriz. $Z_s = Y_{i_s} \setminus (Y_{i_0} \cup \dots \cup Y_{i_{s-1}})$ koyun. $Y_{i_s}$ kümesi, $Z_s$ ile rankı en az $\alpha$ olmayan $s$ kümenin birleşimidir. Madde 3 gereğince $\operatorname{MR}(Z_s) \geq \alpha$ olur. $Z_s$ kümeleri ayrıktır, dolayısıyla $\operatorname{MR}(Y) \geq \alpha + 1$ olur.

*Madde 5.* $\alpha$ üzerinde tümevarımla $\operatorname{MR}(Y) \geq \alpha$'nın $\operatorname{MR}(X) \geq \alpha$ verdiğini gösteririz. $\alpha = 0$ için ve limitler için bu doğrudan görülür. Ayrık $Y_i \subseteq Y$ kümelerinin rankı en az $\alpha$ ise, tümevarımla ayrık $f^{-1}(Y_i)$ kümelerinin rankı en az $\alpha$'dır. Demek ki $\operatorname{MR}(X) \geq \alpha + 1$ olur.

*Madde 6.* Liflerin büyüklüklerinin sonlu bir $k$ sınırı vardır. Yoksa $m \geq 1$ için “$y$'nin $f$ altında en az $m$ ters görüntüsü vardır” formülleri sonlu bir küme üzerinde bir kısmi tip oluşturur. @lem:mtyp-one-variable gereğince $\mathfrak{M}$ içindeki bir sıralı onu gerçekler ve lifi sonsuz olurdu. Madde 5 gereğince, $\alpha$ üzerinde tümevarımla, her tanımlanabilir $X' \subseteq X$ için $\operatorname{MR}(X') \geq \alpha$'nın $\operatorname{MR}(f(X')) \geq \alpha$ verdiğini göstermek yeter. $\alpha = 0$ için ve limitler için bu doğrudan görülür. $X_0, X_1, \dots \subseteq X'$, rankı en az $\alpha$ olan ayrık kümeler olsun. Tümevarımla $f(X_i)$ kümelerinin rankı en az $\alpha$'dır. Bir $y$ noktası bunlardan en çok $k$ tanesinin içindedir, çünkü en çok $k$ ters görüntüsü vardır. Madde 4 gereğince $\operatorname{MR}(f(X')) \geq \alpha + 1$ olur.
:::

## Üç hesap

::: example ex:morr-plane (Eğriler ve düzlem)
$\mathbb{C}$ cismi $\aleph_0$-doygundur. Gerçekten de $A \subseteq \mathbb{C}$ sonlu olsun. Sayılabilir bir $k$ cismi üretir ve $A$ üzerindeki her tip $k$ üzerinde bir tipe genişler. @prop:mtyp-prime-ideals gereğince $S_1(k)$'deki bir tip, $k[x]$'in bir asal idealiyle verilir. İdealin indirgenemez bir üretecinin bir kökü onu gerçekler; $0$ ideali için ise $k$ üzerinde aşkın olan bir sayı onu gerçekler.

*Doğru.* $\mathbb{C}$ sonsuzdur ve tanımlanabilir alt kümeleri sonlu ya da sonlu tümleyenlidir (@cor:acfm-line). Demek ki ayrık iki sonsuz tanımlanabilir alt küme yoktur ve $\operatorname{MR}(\mathbb{C}) = 1$ olur.

*Eğriler.* $f \in \mathbb{C}[x, y]$ sabit olmayan bir polinom ve $V(f)$, sıfırlarının $\mathbb{C}^2$ içindeki kümesi olsun. $f = \sum_j c_j(x) y^j$ yazın. $a \in \mathbb{C}$ bütün $c_j$'lerin ortak bir kökü değilse $f(a, y)$ polinomu $0$ değildir ve $V(f)$'nin $a$ üzerinde sonlu sayıda noktası vardır. Sonlu sayıda ortak $a$ kökü vardır ve bunlar için $V(f)$, $\{a\} \times \mathbb{C}$ doğrusunu içerir. Demek ki $V(f)$, rankı $1$ olan sonlu sayıda doğrunun ve $\mathbb{C}$'nin bir alt kümesi üzerinde lifleri sonlu olan bir kümenin birleşimidir. Madde 3 ve 6 gereğince rankı en çok $1$'dir. $\mathbb{C}$ cebirsel kapalı olduğundan $V(f)$ kümesi sonsuzdur. Demek ki $\operatorname{MR}(V(f)) = 1$ olur.

*Düzlem.* Ayrık $\{a\} \times \mathbb{C}$ doğruları $\operatorname{MR}(\mathbb{C}^2) \geq 2$ verir. @thm:acfm-elimination gereğince $\mathbb{C}^2$'nin tanımlanabilir bir alt kümesi, $f_1 = \dots = f_m = 0$ denklemleriyle ve bir $g \neq 0$ koşuluyla verilen kümelerin sonlu bir birleşimidir. $f_i$'lerden biri $0$ polinomu değilse böyle bir küme bir eğrinin içindedir ya da boştur, dolayısıyla rankı en çok $1$'dir. Böyle bir $f_i$ yoksa küme boştur ya da bir eğrinin veya boş kümenin tümleyenidir. Demek ki her tanımlanabilir $X \subseteq \mathbb{C}^2$'nin rankı en çok $1$'dir ya da $X$, $g$ $0$ polinomu olmamak üzere bir $\{g \neq 0\}$ kümesi içerir. $\{g \neq 0\}$ ve $\{h \neq 0\}$ biçimindeki iki küme kesişir, çünkü sıfırdan farklı $gh$ polinomunun sıfır olmadığı bir nokta vardır. Demek ki ayrık iki tanımlanabilir kümenin ikisinin de rankı en az $2$ olamaz ve $\operatorname{MR}(\mathbb{C}^2) = 2$ olur.
:::

::: example ex:morr-classes (Sonsuz sayıda sonsuz sınıf)
$E$, sayılabilir bir $M$ kümesi üzerinde, hepsi sonsuz olan sonsuz sayıda sınıflı bir denklik bağıntısı olsun. Bu yapı $\aleph_0$-doygundur. Gerçekten de $A \subseteq M$ sonlu olmak üzere $p \in S_1(A)$ olsun. @prop:mtyp-realize gereğince sayılabilir bir $\mathfrak{N}$ elemanter genişlemesi $p$'yi gerçekler. Onun da hepsi sonsuz olan sonsuz sayıda sınıfı vardır. Demek ki sınıfları sınıfların üzerine götürebilir ve $\mathfrak{N}$'den $M$'ye, $A$'nın her noktasını sabit bırakan bir izomorfizma bulabiliriz. Bu izomorfizma, tipi gerçekleyen elemanı $M$ içine taşır.

*Bir sınıfın rankı 1'dir.* $C$ bir sınıf ve $X \subseteq C$, sonlu bir $A$ kümesi üzerinde tanımlanabilir olsun. $C \setminus A$'nın herhangi iki elemanının yerlerini, bütün öbür elemanları sabit bırakan bir otomorfizma değiştirir. Demek ki $X$, $C \setminus A$'nın tamamını içerir ya da hiçbir elemanını içermez ve $X$ sonludur ya da $C$ içinde sonlu tümleyenlidir. O hâlde $\operatorname{MR}(C) = 1$ olur.

*$M$ kümesinin rankı 2'dir.* Sınıflar, rankı $1$ olan sonsuz sayıda ayrık kümedir, dolayısıyla $\operatorname{MR}(M) \geq 2$ olur. $X$ ve $Y$, ikisi de sonlu bir $A$ kümesi üzerinde tanımlanabilir olan ayrık kümeler olsun. $O$, $A$ ile kesişmeyen sınıfların birleşimi olsun. $O$'nun herhangi iki elemanı için, $A$'nın her noktasını sabit bırakan ve birini öbürüne götüren bir otomorfizma vardır. Demek ki $O$, $X$'in içindedir ya da $X$'ten ayrıktır ve aynısı $Y$ için de geçerlidir. $X$ ile $Y$'den biri, diyelim $X$, $O$'dan ayrıktır. O zaman $X$ sonlu sayıda sınıfın içindedir ve $\operatorname{MR}(X) \leq 1$ olur. Demek ki $\operatorname{MR}(M) = 2$'dir.
:::

::: example ex:morr-dense-order (Yoğun bir sıralamanın rankı yoktur)
$\mathfrak{M}$, $\aleph_0$-doygun, uç noktasız, yoğun bir doğrusal sıralama olsun. $a < b$ olan her $(a, b)$ aralığının rankının en az $\alpha$ olduğunu $\alpha$ üzerinde tümevarımla gösteririz. Aralık boş değildir ve limitler doğrudan görülür. Aralık $c_0 < c_1 < c_2 < \cdots$ elemanlarını içerir ve tümevarımla ayrık $(c_i, c_{i+1})$ aralıklarının rankı en az $\alpha$'dır. Demek ki $\operatorname{MR}((a, b)) \geq \alpha + 1$ olur. O hâlde her aralığın rankı $\infty$'dur. Madde 3 gereğince $M$'nin tanımlanabilir bir alt kümesi ya sonludur ya da rankı $\infty$'dur, çünkü noktaların ve aralıkların sonlu bir birleşimidir (@thm:dfn-dlo-qe).
:::

::: check chk:morr-rank

1. $X \subseteq Y$ ve $\operatorname{MR}(Y) = \alpha$ bir ordinal olsun. $X$'in ya da $Y \setminus X$'in rankının $\alpha$ olduğunu gösterin. İkisinin de rankı $\alpha$ olabilir mi?
2. $\{(x, y) \in \mathbb{C}^2 : xy = 1 \text{ ya da } x = 0\}$ kümesinin rankını bulun.
3. $\operatorname{MR}(X) = \alpha$ bir ordinal ve $\beta < \alpha$ olsun. $X$'in, rankı $\beta$ olan tanımlanabilir bir küme içerdiğini gösterin. İpucu: içermezse, $X$'in rankı en az $\beta$ olan her tanımlanabilir alt kümesinin rankı en az $\beta + 1$'dir.
:::
