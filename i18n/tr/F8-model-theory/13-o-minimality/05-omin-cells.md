---
title: "Hücreler"
source: content/F8-model-theory/13-o-minimality/05-omin-cells.md
source_hash: "706b92e7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 13.1'deki çemberin parçaları birinci eksenin noktaları ve aralıkları üzerinde durur ve her biri ya bir grafiktir ya da iki grafik arasındadır. Böyle parçaları her seferinde bir koordinat ekleyerek kurarız. $M^0$ tek noktalı bir küme olsun. Bir $f \colon C \to M$ fonksiyonu için $\Gamma(f) = \{(x, f(x)) : x \in C\}$ onun grafiği olsun.

::: definition def:omin-cell (Hücre)
$M^0$ kümesi $M^0$ içindeki tek hücredir ve boyutu $0$'dır. $C \subseteq M^n$, boyutu $d$ olan bir hücre olsun.

1. $f \colon C \to M$ tanımlanabilir ve sürekliyse $\Gamma(f) \subseteq M^{n+1}$ grafiği, boyutu $d$ olan bir hücredir.
2. $f$, tanımlanabilir ve sürekli bir $C \to M$ fonksiyonu ya da $-\infty$ sabiti, $g$ de böyle bir fonksiyon ya da $\infty$ sabiti olsun. Bütün $x \in C$ için $f(x) < g(x)$ ise
$$ (f, g)_C = \{(x, y) \in M^{n+1} : x \in C, \; f(x) < y < g(x)\} $$
*bant*ı, boyutu $d + 1$ olan bir hücredir.

Bu yolla elde edilen bir kümeye **o-minimal yapıda hücre** (cell in an o-minimal structure) denir.
:::

$M$ içindeki hücreler noktalar ve aralıklardır. Açık bir hücre üzerindeki bir bant açıktır, çünkü $f$ ve $g$ süreklidir. Bir grafik hiçbir kutu içermez ve açık kümelerin izdüşümleri açıktır. Demek ki tümevarımla, $M^n$ içindeki bir hücre ancak ve ancak boyutu $n$ ise açıktır. @fig:omin-cells düzlemdeki hücreleri gösterir.

::: figure fig:omin-cells {fig=f8-omin-cells width=0.72}
Düzlemdeki hücreler: bir nokta, uçları olmayan dikey bir doğru parçası, bir fonksiyonun bir aralık üzerindeki grafiği ve bir bant. Boyutları $0$, $1$, $1$ ve $2$'dir. Resim $\infty$'a ya da $-\infty$'a kadar süren bantları göstermez.
:::

::: definition def:omin-decomposition (Ayrışım)
$M^0$'ın tek ayrışımı $\{M^0\}$'dır. $M^{n+1}$'in bir ayrışımı için $M^n$'nin bir ayrışımını alın. Onun her $C$ hücresi için, $C$'den $M$'ye giden sonlu sayıda tanımlanabilir ve sürekli $f_1 < \dots < f_k$ fonksiyonu alın; burada $k \geq 0$, $C$'ye bağlıdır. $\Gamma(f_i)$ grafikleri ve
$$ (-\infty, f_1)_C , \; (f_1, f_2)_C , \; \dots , \; (f_k, \infty)_C $$
bantları, bütün $C$'ler için birlikte, $M^{n+1}$'in bir **hücre ayrışımı**nı (cell decomposition) oluşturur. $k = 0$ için $C$ üzerindeki tek hücre $(-\infty, \infty)_C$'dir. $A$ bir ayrışımın bazı hücrelerinin birleşimiyse ayrışım $A$ kümesiyle *uyumlu*dur.
:::

Her $C$ hücresinin üzerinde $2k + 1$ hücre durur. Çember için $k$ sayıları $0, 1, 2, 1, 0$'dır, dolayısıyla $1 + 3 + 5 + 3 + 1 = 13$ hücre vardır. Koordinatların sırası önemlidir: $M^2$'nin bir hücresi, koordinatların yerleri değiştirildikten sonra bir hücre olmayabilir.

::: theorem thm:omin-cell-decomposition (Hücre ayrışımı)
$\mathfrak{M}$ o-minimal ve $n \geq 0$ olsun.

1. ($\mathrm{I}_n$) Tanımlanabilir $A_1, \dots, A_m \subseteq M^n$ kümeleri için $M^n$'nin, her $A_i$ ile uyumlu bir ayrışımı vardır.
2. ($\mathrm{II}_n$) $A \subseteq M^n$ olmak üzere tanımlanabilir bir $f \colon A \to M$ fonksiyonu için $M^n$'nin, $A$ ile uyumlu ve her $C \subseteq A$ hücresi üzerinde $f$'nin sürekli olduğu bir ayrışımı vardır.
:::

::: lemma lem:omin-finiteness (Sonluluk)
($\mathrm{III}_n$) $\mathfrak{M}$ o-minimal olsun ve $A \subseteq M^{n+1}$, her $x \in M^n$ için $A_x$ sonlu olan tanımlanabilir bir küme olsun. O zaman bütün $x \in M^n$ için $\lvert A_x \rvert \leq N$ olan bir $N$ vardır.
:::

Üç ifade, $n$ üzerinde ortak bir tümevarımla ispatlanır. $n = 0$ için hepsi doğrudan doğrudur. $\mathrm{I}_1$ ifadesi o-minimalliğin tanımıdır, $\mathrm{II}_1$ de monotonluk teoremidir. $n \geq 1$ için aşağıdakileri bu sırayla gösteririz:

- $\mathrm{III}_n$, $\mathrm{I}_n$'den, $\mathrm{II}_n$'den ve bütün $d < n$ için $\mathrm{III}_d$'den çıkar;
- $\mathrm{I}_{n+1}$, $\mathrm{I}_n$'den, $\mathrm{II}_n$'den ve $\mathrm{III}_n$'den çıkar;
- $\mathrm{II}_{n+1}$, $\mathrm{I}_{n+1}$'den ve bütün $d \leq n$ için $\mathrm{II}_d$'den çıkar.

Önce dört lemma toplarız.

## Dört lemma

::: lemma lem:omin-open-cell (Hücreler ve açık hücreler)
$C \subseteq M^n$, boyutu $d$ olan bir hücre olsun.

1. Koordinatların $d$ tanesine bir $p_C \colon M^n \to M^d$ izdüşümü, $C$'yi $M^d$ içindeki açık bir hücre üzerine homeomorfizmayla götürür.
2. $C$ tanımlanabilir anlamda bağlantılıdır.
:::

::: proof
1. Grafik alınan her koordinatı atın. Ayrıntılı olarak, $C$, $C'$ üzerinde bir hücre olsun. $C = \Gamma(f)$ ise $p_C(x, y) = p_{C'}(x)$ olsun. $p_{C'}(C')$ üzerindeki ters dönüşüm, $f$ sürekli olduğundan süreklidir. $C = (f, g)_{C'}$ ise $p_C(x, y) = (p_{C'}(x), y)$ olsun. Görüntü, $p_{C'}(C')$ üzerinde $f \circ p_{C'}^{-1}$ ve $g \circ p_{C'}^{-1}$ fonksiyonlarının bandıdır.

2. $n$ üzerinde tümevarım kullanın. $C'$ üzerindeki bir grafik $C'$'ye homeomorftur. $C = (f, g)_{C'}$ olsun ve $U \subseteq C$ tanımlanabilir, $C$ içinde açık ve kapalı olsun. $C$'nin lifleri aralıklardır, dolayısıyla bunların her biri $U$ içindedir ya da $U$ ile kesişmez (@prop:omin-supremum). O hâlde $U$'nun ve $C \setminus U$'nun $C'$'ye izdüşümleri ayrıktır ve birleşimleri $C'$'dir. Bunlar $C'$ içinde açıktır: $(x, y) \in C$ ise $x$'in yakınındaki bütün $x' \in C'$ için $f(x') < y < g(x')$ olur. Tümevarım gereğince bunlardan biri boştur.
:::

::: lemma lem:omin-boxes (Kutular)

1. $\mathcal{D}$, $M^n$'nin bir ayrışımı olsun. Her $B \subseteq M^n$ kutusu, $\mathcal{D}$'nin açık bir hücresinin içinde bulunan bir kutu içerir.
2. $\mathrm{I}_n$'nin geçerli olduğunu varsayalım. Bir kutu, $A_i$'ler tanımlanabilir olmak üzere $A_1 \cup \dots \cup A_m$ içindeyse $A_i$'lerden en az biri bir kutu içerir.
:::

::: proof
1. $n$ üzerinde tümevarım kullanın. $B = B' \times J$ olsun. $B'$ kutusu, $M^{n-1}$'in ayrışımının açık bir $C$ hücresinin içinde bulunan bir $B''$ kutusu içerir. $f_1 < \dots < f_k$, $C$ üzerindeki fonksiyonlar olsun. Bir $x \in B''$ ve kapanışı hiçbir $f_i(x)$'i içermeyen bir $(u, v) \subseteq J$ aralığı alın. Süreklilik gereğince, $x$'in çevresinde daha küçük bir kutu üzerinde hiçbir $f_i$, $(u, v)$ içinde bir değer almaz. Bu kutunun $(u, v)$ ile çarpımı bir bandın içindedir.

2. Bütün $A_i$'lerle uyumlu bir ayrışım alın. 1 gereğince verilen kutu, bir hücrenin içinde bulunan bir kutu içerir ve bu hücre bir $A_i$ içindedir.
:::

::: lemma lem:omin-joint (Ortak süreklilik)
$B \subseteq M^n$ bir kutu, $J$ bir aralık ve $f \colon B \times J \to M$ olsun. Her $t \in J$ için $x \mapsto f(x, t)$'nin sürekli olduğunu, her $x \in B$ için de $t \mapsto f(x, t)$'nin sürekli ve sabit ya da kesin monoton olduğunu varsayalım. O zaman $f$ süreklidir.
:::

::: proof
$u < f(x_0, t_0) < v$ olsun. $J$ içinde, $f(x_0, t_1)$ ve $f(x_0, t_2)$ değerleri $(u, v)$ içinde olacak biçimde $t_1 < t_0 < t_2$ vardır. $x_0$'ın çevresindeki bir $V$ kutusunun bütün $x$'leri için $f(x, t_1)$ ve $f(x, t_2)$ değerleri $(u, v)$ içindedir. $t_1 < t < t_2$ için $f(x, t)$ değeri bu ikisinin arasındadır ya da birine eşittir. Demek ki $f$, $V \times (t_1, t_2)$'yi $(u, v)$ içine gönderir.
:::

$A \subseteq M^{n+1}$, $A_x$ lifleri sonlu olan tanımlanabilir bir küme olsun. $x$'in çevresinde bir $V$ kutusu ve $r$'nin çevresinde bir $J$ aralığı, $A \cap (V \times J)$ boş ya da $V$ üzerinde sürekli bir fonksiyonun grafiği olacak biçimde varsa $(x, r) \in M^n \times M_\infty$ ikilisine *normal* deyin. $r = \infty$ için $r$'nin çevresindeki bir aralık bir $(c, \infty) \cup \{\infty\}$ kümesidir; $r = -\infty$ için de benzerdir. Bütün $r \in M_\infty$ için $(x, r)$ normalse $x \in M^n$ noktasına *iyi* deyin. İyi noktaların kümesi tanımlanabilirdir, çünkü bütün bunlar $M$ üzerindeki niceleyicilerle söylenebilir. $(x, r)$, $J$ ile normalse her $r' \in J$ için $(x, r')$ normaldir.

::: lemma lem:omin-fiber-count (Bir parametre)
$I$ bir aralık ve $A \subseteq I \times M$, lifleri sonlu olan tanımlanabilir bir küme olsun.

1. Sonlu sayıda $t$ dışında bütün $t \in I$'lar iyidir.
2. Bütün $t \in I$'lar iyiyse öyle bir $k \geq 0$ ve $I$ üzerinde öyle tanımlanabilir ve sürekli $f_1 < \dots < f_k$ fonksiyonları vardır ki $A$ onların grafiklerinin birleşimidir.
:::

::: proof
1. Aksi hâlde bir aralık hiçbir iyi $t$ içermez ve $I$ yerine onu koyarız. $\beta(t)$, $(t, r)$ normal olmayan en küçük $r \in M_\infty$ olsun. Vardır, çünkü bu $r$'lerin kümesi $M_\infty$ içinde kapalı, tanımlanabilir ve boş değildir. Böyle elemanlar varsa $\beta_-(t)$, $A_t$'nin $\beta(t)$'den küçük olan en büyük elemanı, $\beta_+(t)$ de $\beta(t)$'den büyük olan en küçük elemanı olsun. @lem:omin-germs ve @thm:omin-monotonicity gereğince $I$'yı, aşağıdakiler geçerli olacak biçimde küçültebiliriz. $\beta, \beta_-, \beta_+$'nın her biri sürekli bir $I \to M$ fonksiyonudur ya da sabit bir $\pm\infty$ değeri vardır ya da $I$'nın hiçbir yerinde tanımlı değildir. Ayrıca ya bütün $t \in I$ için $\beta(t) \in A_t$'dir ya da hiçbir $t \in I$ için değildir.

Bir $t_0 \in I$ sabitleyin. $\beta(t_0)$'ın çevresinde, $\beta_-(t_0)$ ve $\beta_+(t_0)$, $J$'nin dışında kalacak ve $J$'nin uçları olmayacak biçimde bir $J$ aralığı seçin. Süreklilik gereğince $t_0$'ın çevresinde öyle bir $V$ aralığı vardır ki $t \in V$ için $\beta(t) \in J$'dir ve $\beta_-(t)$ ile $\beta_+(t)$, $J$ içinde değildir. Demek ki $A \cap (V \times J)$ boştur ya da $\beta$'nın $V$ üzerindeki grafiğidir ve $(t_0, \beta(t_0))$ normaldir. Bu bir çelişkidir.

2. $t_0 \in I$ ve $A_{t_0} = \{r_1 < \dots < r_k\}$ olsun. $(t_0, r_i)$ ikilileri normaldir. Süreklilik gereğince ayrık $J_i$ aralıkları ve bütün $i$'ler için $t_0$'ın çevresinde aynı $V$ aralığını alabiliriz. Demek ki $V$ üzerinde, grafikleri $A$ içinde olan ve $h_i(t_0) = r_i$ koşulunu sağlayan sürekli $h_1 < \dots < h_k$ fonksiyonları vardır. $t_0$'ın yakınındaki bütün $t$'ler için $\lvert A_t \rvert = k$ olduğunu öne sürüyoruz.

Bunun yanlış olduğunu varsayalım; örneğin sağda. @lem:omin-germs gereğince bir $(t_0, q)$ aralığında $\lvert A_t \rvert \geq k + 1$ olur. $g_1(t) < \dots < g_{k+1}(t)$, $A_t$'nin ilk $k + 1$ elemanı olsun. @cor:omin-limits gereğince her $g_j(t)$'nin $t \to t_0$ için bir $s_j \in M_\infty$ limiti vardır. $(t_0, s_j)$ ikilisi normaldir ve onun çevresindeki her $V' \times J'$, $A$'nın noktalarını içerir. Demek ki onun yakınında $A$, sürekli bir $h$ fonksiyonunun grafiğidir ve $t_0$'ın yakınındaki $t$'ler için $g_j(t) = h(t)$'dir. O hâlde $s_j = h(t_0) \in A_{t_0}$ olur. $k = 0$ için bu zaten bir çelişkidir. $k \geq 1$ için $A_{t_0}$ kümesinin $k$ elemanı vardır, dolayısıyla iki komşu limit eşittir: $s_j = s_{j+1}$. O zaman $t_0$'ın yakınında $g_j(t) = h(t) = g_{j+1}(t)$ olur; bu bir çelişkidir.

Demek ki $\lvert A_t \rvert$ sayısı her noktanın yakınında sabittir ve $I$ tanımlanabilir anlamda bağlantılı olduğundan sabit bir $k$'dir. $f_i(t)$, $A_t$'nin $i$. elemanı olsun. $t_0$'ın yakınında $f_i = h_i$'dir, dolayısıyla $f_i$ süreklidir.
:::

## Tümevarım

::: proof ($n$ için @lem:omin-finiteness ispatı; $\mathrm{I}_n$, $\mathrm{II}_n$ ve $d < n$ olan $\mathrm{III}_d$'lerden)
$G \subseteq M^n$, iyi noktaların tanımlanabilir kümesi olsun.

*1. adım: her $B \subseteq M^n$ kutusu, $G$ içinde bulunan bir kutu içerir.* $B' \subseteq M^{n-1}$ olmak üzere $B = B' \times I$ yazın. $p \in B'$ için $A_p = \{(t, r) \in I \times M : (p, t, r) \in A\}$ olsun. $T$, $t$'nin $A_p$ için iyi olmadığı bütün $(p, t) \in B$'lerin kümesi olsun. @lem:omin-fiber-count lemmasının 1. maddesi gereğince her $T_p$ lifi sonludur, dolayısıyla $T$ hiçbir kutu içermez. @lem:omin-boxes gereğince $B \setminus T$ kümesi bir kutu içerir ve $B$ yerine onu koyarız. Şimdi 2. madde gereğince $\lvert A_{(p, t)} \rvert$ sayısı $t \in I$'ya bağlı değildir. Bir $t_0 \in I$ sabitleyin. $\mathrm{III}_{n-1}$ gereğince $p \in B'$ için $\lvert A_{(p, t_0)} \rvert$ sayılarının ortak bir sınırı vardır.

Demek ki $B$, üzerlerinde $\lvert A_x \rvert$'nin sabit olduğu sonlu sayıda tanımlanabilir kümenin birleşimidir. @lem:omin-boxes gereğince $B$'yi, bütün $x \in B$ için $\lvert A_x \rvert = k$ olacak biçimde küçültebiliriz. $f_i(x)$, $A_x$'in $i$. elemanı olsun. $\mathrm{II}_n$ ve @lem:omin-boxes gereğince, üzerinde $f_1, \dots, f_k$'nin sürekli olduğu daha küçük bir kutu vardır. Onun üzerinde $A$, $f_1 < \dots < f_k$'nin grafiklerinin birleşimidir, dolayısıyla bütün noktaları iyidir.

*2. adım: $\lvert A_x \rvert$ sayısı her $C \subseteq G$ açık hücresi üzerinde sabittir.* $W \subseteq C$ bir kutu olsun. $x$'in bir koordinatı $W$ içinde hareket etsin, ötekileri sabitleyin. Bütün noktalar kısıtlanmış küme için de iyi kalır. Demek ki @lem:omin-fiber-count lemmasının 2. maddesi gereğince $\lvert A_x \rvert$ değişmez. $W$'nin iki noktası böyle $n$ hareketle birleştirilir. Demek ki $\lvert A_x \rvert$, $W$ üzerinde sabittir. Her $k$ için, $\lvert A_x \rvert = k$ olan bütün $x \in C$'lerin kümesi tanımlanabilirdir ve $C$ içinde açık ve kapalıdır. $C$ tanımlanabilir anlamda bağlantılı olduğundan bu kümelerden biri $C$'dir.

*3. adım.* $M^n$'nin $G$ ile uyumlu bir ayrışımını alın. Onun açık bir $C$ hücresi bir kutu içerir, dolayısıyla 1. adım gereğince $G$ ile kesişir ve $G$ içindedir. 2. adım gereğince sayı $C$ üzerinde sabittir. $C$'nin boyutu $d < n$ ise $p_C$ dönüşümünü kullanın. $x \in C$ ve $r \in A_x$ olan bütün $(p_C(x), r)$'lerin kümesi, $M^{d+1}$'in lifleri sonlu olan tanımlanabilir bir alt kümesidir. $\mathrm{III}_d$ gereğince bir sınır vardır. Sonlu sayıda hücrenin ortak bir sınırı vardır.
:::

::: proof ($\mathrm{I}_n$, $\mathrm{II}_n$ ve $\mathrm{III}_n$'den $\mathrm{I}_{n+1}$'in ispatı)
$A_1, \dots, A_m \subseteq M^{n+1}$ tanımlanabilir olsun. $Y$ şu özellikteki bütün $(x, r)$'lerin kümesi olsun: öyle bir $i$ vardır ki $r$'nin çevresindeki her aralık hem $(A_i)_x$ ile hem de onun tümleyeniyle kesişir. O-minimallik gereğince her $Y_x$ lifi sonludur, dolayısıyla bir $N$ için $\lvert Y_x \rvert \leq N$'dir. $E_k$, $\lvert Y_x \rvert = k$ olan bütün $x$'lerin kümesi ve $f_{k,1} < \dots < f_{k,k}$, $E_k$ üzerinde $Y_x$'i listeleyen fonksiyonlar olsun. $Y_x$'in noktaları $M$'yi $k + 1$ aralığa ayırır. Bunların her biri $(A_i)_x$ içindedir ya da onunla kesişmez, çünkü tanımlanabilir anlamda bağlantılıdır.

Demek ki $x \in E_k$ için sonlu sayıda durum vardır: her $i$ için, $f_{k,j}(x)$ noktalarından hangilerinin ve aralıklardan hangilerinin $(A_i)_x$ içinde olduğu. $E_k$'yi bu durumlara göre tanımlanabilir kümelere ayırırız. $\mathrm{II}_n$ gereğince her $f_{k,j}$ için $M^n$'nin, hücreleri üzerinde $f_{k,j}$'nin sürekli olduğu bir ayrışımı vardır. $\mathrm{I}_n$ gereğince $M^n$'nin, bu ayrışımların bütün hücreleriyle ve bütün durumlarla uyumlu ortak bir ayrışımı vardır. Onun her $C$ hücresi üzerinde, $C$'ye ait olan $f_{k,1}, \dots, f_{k,k}$ fonksiyonlarını alın. Bütün $C$'ler üzerindeki grafikler ve bantlar, $M^{n+1}$'in her $A_i$ ile uyumlu bir ayrışımını oluşturur.
:::

::: proof ($\mathrm{I}_{n+1}$'den ve $d \leq n$ olan $\mathrm{II}_d$'lerden $\mathrm{II}_{n+1}$'in ispatı)
$A \subseteq M^{n+1}$ olmak üzere $f \colon A \to M$ tanımlanabilir olsun. $A$'yı, üzerlerinde $f$'nin sürekli olduğu sonlu sayıda tanımlanabilir kümenin birleşimi olarak yazmak yeterlidir, çünkü o zaman $\mathrm{I}_{n+1}$ bunlarla uyumlu bir ayrışım verir. $A$ ile uyumlu bir ayrışımın hücrelerini birer birer ele alabiliriz. Boyutu $d \leq n$ olan bir $C$ hücresi üzerinde, $p_C(C) \subseteq M^d$ açık hücresi üzerindeki $f \circ p_C^{-1}$ fonksiyonu için $\mathrm{II}_d$'yi kullanın. O hâlde $C \subseteq A$ açık bir hücre olsun.

$A^*$, $C$'nin $f$'nin sürekli olduğu noktalarının tanımlanabilir kümesi olsun. Her $B \subseteq C$ kutusunun $A^*$ ile kesiştiğini öne sürüyoruz. $B = B' \times I$ yazın. $p \in B'$ için, @thm:omin-monotonicity ispatındaki anlamda, sonlu sayıda $t$ dışında bütün $t \in I$'lar $f(p, \cdot)$ fonksiyonu için iyidir. Demek ki bunun geçerli olmadığı $(p, t) \in B$'lerin kümesi hiçbir kutu içermez. @lem:omin-boxes gereğince $B$'yi, her $p \in B'$ için $f(p, \cdot)$ fonksiyonu $I$ üzerinde sürekli ve sabit ya da kesin monoton olacak biçimde küçültebiliriz.

$S$, $f(\cdot, t)$'nin $p$'de sürekli olmadığı bütün $(p, t) \in B$'lerin kümesi olsun. $\mathrm{II}_n$ ve @lem:omin-boxes gereğince $B'$ içindeki her kutu, sabit $t$ için, üzerinde $f(\cdot, t)$'nin sürekli olduğu bir kutu içerir. Demek ki $S$ hiçbir kutu içermez. $B$'yi yeniden küçültür ve $S \cap B = \emptyset$ elde ederiz. @lem:omin-joint gereğince $f$ fonksiyonu $B$ üzerinde süreklidir. Bu, iddiayı ispatlar.

$C$ ve $A^*$ ile uyumlu bir ayrışım alın. Onun $C$ içindeki her açık hücresi bir kutu içerir, dolayısıyla $A^*$ ile kesişir ve onun içindedir; orada $f$ süreklidir. Öteki hücrelerin boyutu $\leq n$'dir ve yukarıda ele alınmıştır.
:::

Tümevarım tamamlanmıştır; onunla birlikte @thm:omin-cell-decomposition ve @lem:omin-finiteness de ispatlanmış olur.

::: check chk:omin-cells

1. Köşeleri $(0, 0)$, $(1, 0)$ ve $(0, 1)$ olan açık üçgeni, bir aralık üzerinde bir bant olarak yazın.
2. $M^2$'nin, verilen bir $(a, b)$ noktasıyla uyumlu bir ayrışımının, hücre sayısı olabildiğince azsa kaç hücresi vardır?
3. $\mathrm{I}_{n+1}$'in ispatı sonluluk lemmasını nerede kullanır? Lemma olmadan ne ters gidebilirdi?
:::
