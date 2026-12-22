---
title: Çözümler
source: content/F3-set-theory/03-well-orders-ordinals/solutions.md
source_hash: "170428ed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:wo-well-orders
1. $\{1 - \tfrac{1}{n} : n \ge 1\} = \{0, \tfrac{1}{2}, \tfrac{2}{3}, \tfrac{3}{4}, \dots\}$ kümesi bir iyi sıralamadır: $n \mapsto 1 - \tfrac{1}{n}$ artandır, bu yüzden küme $\mathbb{N} \setminus \{0\}$ kümesinin bir kopyasıdır. $\{\tfrac{1}{n} : n \ge 1\} = \{1, \tfrac{1}{2}, \tfrac{1}{3}, \dots\}$ kümesi iyi sıralama değildir: bütün kümenin en küçük elemanı yoktur.
2. $(0, 5)$ elemanının hemen sonraki elemanı $(0, 6)$'dır. Hemen önceki elemanı olmayan elemanlar $(0, 0)$ (en küçük eleman) ve $(1, 0)$'dır; $(1, 0)$'ın altında birinci kopyanın tamamı vardır.
3. 1\. turda $2$ en küçük elemandır: $2 \mathrel{R} 0$ ve $2 \mathrel{R} 1$ doğrudur ve hiçbir $x$ için $x \mathrel{R} 2$ doğru değildir. Sonra $\{0, 1\}$ içinde $0$ en küçüktür, sonra $1$. Liste $2, 0, 1$ olur, bu yüzden $R$ bir iyi sıralamadır.
:::

::: answer chk:wo-segments
1. Dört tane vardır: $\varnothing$, $\{0\}$, $\{0, 1\}$ ve $\{0, 1, 2\}$. İlk üçü $W_0$, $W_1$ ve $W_2$'dir. Sonuncusu bütün sıralamadır ve öz değildir.
2. Hayır. Bu dönüşüm $\mathbb{N}$'nin $\{1, 2, 3, \dots\}$ üzerine bir izomorfizmasıdır ve bu küme bir başlangıç dilimi değildir, çünkü $0$'ı dışarıda bırakır. Bu, önermeyle çelişmez: önermenin genel biçimi yalnızca bir $W_a$ dilimine giden dönüşümleri yasaklar.
3. $\infty$'nın altındaki dilim $\mathbb{N}$'dir. Bütün sıralamaya izomorf değildir, çünkü bütün sıralamanın bir en büyük elemanı vardır, $\mathbb{N}$'nin ise yoktur.
:::

::: answer chk:wo-comparison
1. Madde 2'deki durum. Eşleştirme $n \mapsto (0, n)$ ve $\infty \mapsto (1, 0)$ biçimindedir ve $A$, $B$'nin $b = (1, 1)$ altındaki dilimine izomorftur.
2. Adım 2 gereğince: $a \in D$ ve $a' < a$ ise $A_a$'nın $B_{f(a)}$ üzerine izomorfizması, $A_{a'}$'nın $B$'nin bir dilimi üzerine izomorfizmasına kısıtlanır, bu yüzden $a' \in D$.
3. Listeler $2, 0, 1$ ve $1, 3, 0, 2$'dir. Eşleştirme $f(2) = 1$, $f(0) = 3$, $f(1) = 0$ biçimindedir. $3 < 4$ olduğundan cevap $A \cong B_2$'dir, yani $B$'nin $\{1, 3, 0\}$ dilimi.
:::

::: answer chk:wo-ordinals
1. $\{0, 1, 3\}$ ordinal değildir, çünkü $2 \in 3$ ve $2$ kümede yoktur. $\{0, 1, 2, 3\} = 4$ bir ordinaldir. $\{0, \{0\}, \{\{0\}\}\}$ geçişken bir kümedir, ama $0$ ve $\{\{0\}\}$ elemanları $\in$ ile karşılaştırılamaz, bu yüzden ordinal değildir. $\omega \setminus \{0\}$ geçişken değildir, çünkü $0 \in 1$.
2. $\sup \{1, 4\} = 4$, $\sup \omega = \bigcup \omega = \omega$ ve $\sup(\omega + 1) = \omega$.
3. $\alpha \cap \beta$ bir ordinaller kümesidir ve geçişken kümelerin kesişimi olarak geçişkendir. Bu yüzden @prop:wo-sup gereğince bir ordinaldir. @prop:wo-ordinal-trichotomy gereğince $\alpha \subseteq \beta$ ya da $\beta \subseteq \alpha$ olur, bu yüzden $\alpha \cap \beta$ ikisinden küçük olandır.
:::

::: answer chk:wo-order-types
1. Tipler $4$ ve $\omega + 1$'dir. $\{-n : n \in \mathbb{N}\}$ kümesi iyi sıralı değildir, bu yüzden sıra tipi yoktur.
2. Dilim, $\{0\} \times \mathbb{N}$ ve ardından $(1, 0)$, $(1, 1)$ ile $(1, 2)$'dir. Tipi $\omega + 3$'tür.
3. $F(a)$ değerleri ordinaldir ve önceden verilmiş bir kümede yer almaz: onları ayıklayacağımız bütün ordinallerin kümesi yoktur. Değiştirme, $F$'nin $D$ kümesindeki değerlerini bir kümede toplar.
:::

::: answer chk:wo-burali-forti
1. $\omega + 3$, $\omega + 2$'nin ardılıdır. $\omega \cdot 2$ bir limittir. $0$ ikisi de değildir.
2. $\sup S = \bigcup S = \omega \cdot 2$; bu, her $\omega + n$'nin üstündedir ve $S$'de değildir. $\omega \cdot 2$'ye eşit ya da ondan büyük her ordinal de işe yarar.
3. $\Omega$ kümesinden $\mathrm{On} = \{x \in \Omega : x \text{ bir ordinaldir}\}$ kümesini oluşturan adımda.
:::

::: answer chk:wo-countable
1. $f(3) = 0$. $a_1 = 0$ için yalnızca $U = \{0\}$ boş değildir, bu yüzden $f(0) = -1$. $a_2 = 1$ için $L = \{-1\}$ ve $U = \{0\}$ olur, bu yüzden $f(1) = -\tfrac{1}{2}$. $a_3 = 4$ için $L = \{0, -1, -\tfrac{1}{2}\}$ ve $U$ boştur, bu yüzden $f(4) = 1$. $a_4 = 2$ için $L = \{-1, -\tfrac{1}{2}\}$ ve $U = \{0, 1\}$ olur, bu yüzden $f(2) = -\tfrac{1}{4}$.
2. $(2, 1)$ noktası, $I_2 = [\tfrac{3}{4}, \tfrac{7}{8})$ içindeki kopyanın 1. noktasıdır ve $\tfrac{3}{4} + (1 - 2^{-1}) \cdot \tfrac{1}{8} = \tfrac{13}{16}$ konumundadır.
3. Evet: $\omega + 5$ sayılabilirdir, bu yüzden $\omega_1$'in elemanıdır. Evet: $\omega_1 + 1 = \omega_1 \cup \{\omega_1\}$.
:::

## Alıştırmalar

::: solution exr:wo-which-orders
1. Evet, $\mathbb{N}$'nin bir alt kümesidir; tipi $\omega$'dır.
2. Evet: $-1 < -\tfrac{1}{2} < -\tfrac{1}{3} < \dots$, $\omega$'nın bir kopyasıdır.
3. Evet, tipi $\omega \cdot 2$'dir. Boş olmayan bir alt kümenin çift sayı olan bir elemanı varsa en küçük elemanı, çift sayı olan elemanlarının en küçüğüdür; çift sayı olan hiç elemanı yoksa tek sayı olan elemanlarının en küçüğüdür.
4. Evet. Her ikilinin altında yalnızca sonlu sayıda ikili vardır, bu yüzden boş olmayan her alt kümenin bir en küçük elemanı vardır: bir eleman alın ve altındaki sonlu sayıdaki elemana bakın. Tipi $\omega$'dır.
5. Evet. Bu, yeni bir biçimde listelenmiş $\mathbb{N}$'dir ve tipi $\omega$'dır: her elemandan önce sonlu sayıda eleman vardır.
6. Hayır. $\{\mathrm{b}, \mathrm{ab}, \mathrm{aab}, \dots\}$ kümesinin en küçük elemanı yoktur, çünkü $\mathrm{a}^{k+1}\mathrm{b}$, $\mathrm{a}^k\mathrm{b}$'den önce gelir.
:::

::: solution exr:wo-finite-types
1. Tipler $3$, $4$ (sıralama $\varnothing, \{1\}, \{2\}, \{1, 2\}$ biçimindedir) ve $0$'dır.
2. $n \ge 1$ için $n \mapsto n - 1$ ve $0 \mapsto \omega$ dönüşümünü alın. Bu, $\omega \cup \{\omega\}$ üzerine bir birebir örten dönüşümdür ve artandır: pozitif sayıların sırasını korur ve en büyük eleman olan $0$'ı en büyük eleman $\omega$'ya gönderir.
3. Madde 2'deki sıralamanın bir en büyük elemanı vardır, olağan sıralamanın ise yoktur.
:::

::: solution exr:wo-successor-limit
1. $4$'ün ardılı.
2. Limit.
3. $\omega$'nın ardılı.
4. Limit.
5. $\omega \cdot 2$'nin ardılı.
6. Limit.
7. $\sup \{2, 4, 6\} = 6$, $5$'in ardılıdır. $\sup \{2n : n \in \omega\} = \omega$, bir limittir.
:::

::: solution exr:wo-segments-small
1. Başlangıç dilimleri $\varnothing$, her $n = \{0, \dots, n - 1\}$, $\omega$ ve $\omega + 1$'dir. $\omega + 1$ dışındakilerin hepsi özdür. @prop:wo-segments-are-wa gereğince her öz dilim bir noktanın altındaki dilimdir: $n = (\omega + 1)_n$ ve $\omega = (\omega + 1)_\omega$.
2. $(i, m) < (0, n)$ ise $i = 0$ olur, bu yüzden küme aşağıya doğru kapalıdır. Bu küme $(1, 0)$'ın altındaki dilimdir.
3. $y$ birleşimdeyse ve $x < y$ ise $y$ dilimlerden birindedir, bu yüzden $x$ de oradadır. $y$ kesişimdeyse ve $x < y$ ise $x$ dilimlerin her birindedir.
:::

::: solution exr:wo-increasing
$f(x) < x$ ise $f$ artan olduğundan $f(f(x)) < f(x)$ olur ve tümevarımla her $n$ için $f^{n+1}(x) < f^n(x)$ elde edilir. Böylece $x > f(x) > f(f(x)) > \dots$ sonsuz bir azalan dizidir ve @prop:wo-basic-facts içindeki madde 4 buna izin vermez. $[0, 1]$ içindeki rasyonel sayılarda $f(x) = x / 2$ dönüşümü artandır ve $f(\tfrac{1}{2}) = \tfrac{1}{4} < \tfrac{1}{2}$.
:::

::: solution exr:wo-iso-unique
$f(a) \ne g(a)$ olacak şekilde $a$ en küçük eleman olsun ve $f(a) < g(a)$ diyelim. $f(a) = g(c)$ olsun. $c < a$ ise $g(c) = f(c)$ olur, bu yüzden $f(c) = f(a)$ ve $c = a$ çıkar; bu yanlıştır. $c = a$ ise $f(a) = g(a)$ olur; bu yanlıştır. $c > a$ ise $g(c) > g(a) > f(a)$ olur; bu da yanlıştır. Demek ki $f(a)$, $g$'nin görüntü kümesinde değildir, ama $g$, $B$ üzerine örtendir. Bu yüzden $f = g$.
:::

::: solution exr:wo-lex-not-iso
1. $\omega \times 2$ içinde sıralama $(0, 0) < (0, 1) < (1, 0) < (1, 1) < \dots$ biçimindedir ve $(n, i) \mapsto 2n + i$, $\omega$ üzerine bir izomorfizmadır.
2. $2 \times \omega$ içinde $(1, 0)$ elemanının altında sonsuz sayıda eleman vardır. $\omega$ içinde her elemanın altında sonlu sayıda eleman vardır ve bir izomorfizma, $x$'in altındaki kümeyi görüntüsünün altındaki küme üzerine gönderir. Bu yüzden sıralamalar izomorf değildir. $2 \times \omega$'nın tipi $\omega \cdot 2$'dir.
3. Birincisi $\omega$ tipinde tek bir satırdır; ikincisi, @fig:wo-opening içindeki üçüncü satır gibi, art arda gelen iki böyle satırdır.
:::

::: solution exr:wo-transitive-ordinals
1. $\{0, 1, 2, \omega\}$ geçişken değildir, çünkü $3 \in \omega$. $\omega \cup \{\omega, \omega + 1\}$ kümesi geçişkendir, çünkü $\omega + 1 = \omega \cup \{\omega\}$ onun bir alt kümesidir; bu yüzden bir ordinaldir, yani $\omega + 2$. Üçüncü küme geçişken değildir: $3 \in 4$ ve $3$ kümede yoktur.
2. İkisi de ordinaller kümesidir. $y \in x \in \alpha \cap \beta$ ise $y \in \alpha$ ve $y \in \beta$ olur. $y \in x \in \alpha \cup \beta$ ise $y$, $\alpha$'dadır ya da $\beta$'dadır. Bu yüzden iki küme de geçişkendir ve @prop:wo-sup gereğince ikisi de ordinaldir.
3. $\{0, 1, \{1\}\}$ kümesi geçişkendir ve $0$ ile $\{1\}$ elemanları $\in$ ile karşılaştırılamaz.
:::

::: solution exr:wo-descending
$S \subseteq L$ boş olmayan ve en küçük elemanı olmayan bir küme olsun. O zaman her $x \in S$ için $y < x$ olan bir $y \in S$ vardır: karşılaştırılabilirlik gereğince, altında $S$'den hiçbir eleman bulunmayan bir eleman en küçük olurdu. İlkedeki gibi $g$'yi ve $x_0 \in S$'yi alın ve $n$ üzerinde özyinelemeyle $x_{n+1} = g(x_n)$ yazın. O zaman $x_0 > x_1 > x_2 > \dots$ olur ve bu dışlanmıştır. Bu yüzden $L$ bir iyi sıralamadır.
:::

::: solution exr:wo-compute-type
1. $x = 0, \dots, 4$ için $3x \bmod 5$ değerleri $0, 3, 1, 4, 2$'dir. Liste $0, 2, 4, 1, 3$'tür ve bu elemanların altındaki dilimlerin tipleri $0, 1, 2, 3, 4$'tür.
2. Şimdi $4 \mathrel{R} 0$ ve $0 \mathrel{R} 4$ olur. 1. turda hiçbir eleman en küçük değildir: $0$, $4 \mathrel{R} 0$ olduğu için olmaz; diğer her eleman, $0$ ile ilişkili olmadığı için olmaz; yalnızca $4$ hariçtir, o da $2$ ile ilişkili değildir.
3. Listeler $0, 2, 4, 1, 3$ ve $2, 0, 1$'dir. Eşleştirme $0 \mapsto 2$, $2 \mapsto 0$, $4 \mapsto 1$ biçimindedir ve ikinci sıralama önce biter. Yani durum $+1$'dir: ikinci sıralama, birincinin $\{0, 2, 4\}$ dilimine, yani $1$'in altındaki dilime izomorftur.
:::

::: solution exr:wo-comparison
1. @exr:wo-transitive-ordinals gereğince $\gamma = \alpha \cap \beta$ kümesi bir ordinaldir. $\gamma \ne \alpha$ olsun ve $\delta$, $\alpha \setminus \gamma$ kümesinin en küçük elemanı olsun. $\varepsilon \in \delta$ ise $\varepsilon \in \alpha$ olur ve $\delta$'nın seçimi gereğince $\varepsilon \in \gamma$ olur. $\varepsilon \in \gamma$ ise $\varepsilon$ ve $\delta$, $\alpha$'nın elemanlarıdır, bu yüzden karşılaştırılabilirler; $\varepsilon = \delta$ ve $\delta \in \varepsilon$ durumları, $\gamma$ geçişken olduğundan $\delta$'yı $\gamma$ içine koyardı. Bu yüzden $\varepsilon \in \delta$ olur. Dolayısıyla $\gamma = \delta \in \alpha$. Aynı biçimde $\gamma \ne \beta$ ise $\gamma \in \beta$ olur. İkisi birden doğru olsaydı $\gamma \in \alpha \cap \beta = \gamma$ olurdu; bu yanlıştır. Bu yüzden $\gamma = \alpha$, yani $\alpha \subseteq \beta$, ya da $\gamma = \beta$. @prop:wo-ordinal-trichotomy ispatının ikinci kısmıyla birlikte bu, üçlü karşılaştırılabilirliği verir.
2. @prop:wo-ordinal-elements yalnızca tanımları kullanır. @prop:wo-sup ve @thm:wo-ordinal-type, ordinallerin karşılaştırılabilirliğini, yani @prop:wo-ordinal-trichotomy önermesini ve @sec:wo-segments kısmındaki olguları kullanır.
3. @thm:wo-ordinal-type gereğince $A \cong \alpha$ ve $B \cong \beta$ olsun. $\alpha = \beta$ ise $A \cong B$ olur. $\alpha \in \beta$ ise $\alpha = \beta_\alpha$ olur ve $\beta$'nın $B$ üzerine izomorfizması onu bir $B_b$ dilimi üzerine gönderir, bu yüzden $A \cong B_b$. $\beta \in \alpha$ durumu aynıdır.
:::

::: solution exr:wo-embed-in-q
$A$'nın ve $B$'nin sonlu alt kümeleri arasında, $f_0 = \varnothing$ olacak şekilde, $f_0 \subseteq f_1 \subseteq \dots$ sonlu artan birebir örten dönüşümler kurun. $2k + 1$. adımda $a$, $A$'nın listesindeki, $f_{2k}$'nin tanım kümesinde olmayan ilk eleman olsun. Tanım kümesinin $a$'nın altındaki elemanları $B$'nin sonlu bir $L$ alt kümesine, üstündekiler sonlu bir $U$ kümesine gider ve $L$, $U$'nun altındadır. $B$ yoğun olduğundan ve uç noktaları bulunmadığından $L$'nin üstünde ve $U$'nun altında bir $b \in B$ vardır; $B$'nin listesindeki bu özellikteki ilk $b$'yi alın ve $(a, b)$ ikilisini ekleyin. $2k + 2$. adım aynısını $B$'den $A$'ya yapar. $f_n$'lerin birleşimi artandır, tek numaralı adımlarla $A$'nın tamamında tanımlıdır ve çift numaralı adımlarla $B$ üzerine örtendir. $\mathbb{Q}$ ve $\mathbb{Q} \cap (0, 1)$ sıralamalarının ikisi de sayılabilirdir, yoğundur ve uç noktaları yoktur, bu yüzden izomorftur.
:::

::: solution exr:wo-bounded
1. $\sup S + 1$ ordinali $S$'de değildir, bu yüzden $(\sup S + 2) \setminus S$ kümesi boş değildir. Bu kümenin en küçük elemanı $\mu$, $S$'de değildir. $\gamma < \mu$ olan bir ordinal $\sup S + 2$ içindedir, bu yüzden $S$'dedir. Böylece $\mu$, $S$'de olmayan en küçük ordinaldir.
2. Küme geçişkendir: $\beta \in \alpha \in S$ ise $\beta < \alpha$ olur, bu yüzden $\beta \in S$. @prop:wo-sup gereğince bir ordinaldir.
3. $\gamma$, $\alpha + 1$ sıralamasının ardından $\mathbb{N}$'nin bir kopyasının gelmesiyle oluşan sıralamanın tipi olsun. Bu sıralamanın en büyük elemanı yoktur, bu yüzden @prop:wo-three-kinds gereğince $\gamma$ bir limittir. $\alpha + 1$ sıralaması öz bir başlangıç dilimidir, bu yüzden @thm:wo-comparison gereğince $\alpha + 1 < \gamma$ olur. Limitler bir $L$ kümesi oluştursaydı, $\sup L$'nin üstündeki limit hem $L$'de hem de $\sup L$'nin üstünde olurdu.
4. Ardıllar bir küme oluştursaydı, bu küme her $\alpha$ için $\alpha + 1 > \alpha$ elemanını içerirdi, bu yüzden üst sınırı olmazdı; bu da @prop:wo-bounded ile çelişir.
:::

::: solution exr:wo-real-countable
$\mathbb{Q}$'nun bir $r_0, r_1, \dots$ listesini sabitleyin ve $q_x$, listedeki $x$ ile $x'$ arasındaki ilk rasyonel sayı olsun. $W$ içinde $x < y$ ise $x' \le y$ olur, bu yüzden $q_x < x' \le y < q_y$. Böylece $x \mapsto q_x$ dönüşümü, varsa en büyük eleman çıkarılmış $W$ üzerinde birebirdir ve $W$ sayılabilirdir. $\omega_1$ ordinali sayılabilir değildir, bu yüzden $\mathbb{R}$'nin bir alt kümesinin tipi olamaz.
:::

::: solution exr:wo-order-preserving-type
$\operatorname{type}(A) > \operatorname{type}(B)$ ise @thm:wo-comparison gereğince bir $a \in A$ için $h : B \to A_a$ izomorfizması vardır. O zaman $h \circ f : A \to A$ artandır ve değerleri $A_a$ içindedir; bu, @prop:wo-no-segment-iso ile çelişir. $\alpha$'nın bir $X$ alt kümesi için içerme dönüşümü artandır, bu yüzden $\operatorname{type}(X) \le \alpha$.
:::

::: solution exr:wo-burali-forti-paper
Bir taslak. Burali-Forti, kendisinin Cantor'un iyi sıralı kümeleri sandığı ama aslında bunlardan farklı olan, mükemmel sıralı sınıflar dediği nesnelerle çalıştı [@moore1981]. Bu sınıfların sıra tiplerinin hepsinin karşılaştırılabilir olmadığını, yani @prop:wo-ordinal-trichotomy önermesinin benzerinin geçersiz olduğunu savundu. Amacı bir paradoks değil, tipler hakkında bir teorem bulmaktı. Sonraki okurlar onun akıl yürütmesini, karşılaştırılabilirliğin geçerli olduğu Cantor'un iyi sıralamalarına uyguladılar ve bu, naif küme teorisinde bir çelişki verdi. Moore ve Garciadiego bu anlam değişimini izler. ZFC içinde bu akıl yürütme @thm:wo-burali-forti sonucunu ispatlar: ordinaller bir küme oluşturmaz.
:::

::: solution exr:wo-von-neumann-paper
Bir taslak. Von Neumann'ın ordinalleri, her elemanın kendisinden öncekilerin kümesi olduğu iyi sıralı kümelerdir [@vonneumann1923]. Bu, @prop:wo-ordinal-elements içindeki madde 1'dir ve bununla her ordinal, daha küçük ordinallerin kümesidir. Her iyi sıralı kümenin bir ordinale izomorf olduğunu @thm:wo-ordinal-type söyler. Bu teoremin ispatı, $W_a$ dilimlerinin ordinallerini tek bir kümede toplamalıdır ve hepsini içeren, önceden verilmiş bir küme yoktur. Bu yüzden ayırma yetmez ve @sec:wo-order-types kısmının açıkladığı gibi değiştirmenin bir biçimi gerekir.
:::
