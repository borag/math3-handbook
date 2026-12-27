---
title: "Hensel halkaları"
source: content/T5-local-fields/03-hensels-lemma/07-lhen-henselian.md
source_hash: "61373cda"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tamlık bu bölümde tek bir amaçla, dizilerin yakınsamasını sağlamak için kullanıldı. Sonuçların kendileri yalnızca köklerden ve çarpanlardan söz eder. Hangi halkalarda, tam olmadıkları hâlde, bu sonuçlar geçerlidir?

::: definition def:lhen-henselian (Hensel halkaları)
$A$, maksimal ideali $\mathfrak{m}$ ve kalan sınıfı cismi $k$ olan bir değişmeli yerel halka olsun. Her monik $f \in A[x]$ için $\bar f$'nin $k$'deki her basit kökü $f$'nin $A$'daki bir kökünün indirgemesiyse $A$'ya bir **Hensel halkası** (henselian ring) denir. Bir $K$ cismi üzerindeki Arşimetçi olmayan bir mutlak değere, $\mathcal{O}_K$ değerleme halkası bir Hensel halkasıysa Hensel mutlak değeri denir.
:::

::: lean def:lhen-henselian
:::

Yükseltilen kök her yerel halkada biriciktir. $h \in \mathfrak{m}$ ile $b$ ve $b + h$ kökse ve $f'(b)$ bir birimse $g \in A$ ile $0 = f(b + h) = h(f'(b) + gh)$ olur ve ikinci çarpan bir birimdir.

A7'deki @prop:acmp-hensel gereğince her tam yerel halka bir Hensel halkasıdır. Tam bir cismin değerleme halkası, yoğun bir değer grubu için de, @prop:lhen-newton gereğince bir Hensel halkasıdır. $\mathbb{Z}_{(p)}$ halkası bir Hensel halkası değildir. $x^2 + x + p$ polinomunun $p$ modülünde $0$ ve $-1$ basit kökleri vardır. Rasyonel kökü ise yoktur, çünkü $1 - 4p$ diskriminantı negatiftir.

::: theorem thm:lhen-henselian (Hensel özelliğinin biçimleri) {lean="none: Mathlib has henselian local rings with the form for simple roots, but not the other forms of the theorem"}
$K$, Arşimetçi olmayan bir mutlak değeri ve $\mathcal{O}$ değerleme halkası olan bir cisim olsun. Aşağıdakiler denktir.

1. $\mathcal{O}$ bir Hensel halkasıdır.
2. $f \in \mathcal{O}[x]$ monik olsun ve monik, aralarında asal $g_1, h_1 \in k[x]$ ile $\bar f = g_1h_1$ olsun. O zaman $f = gh$, $\bar g = g_1$ ve $\bar h = h_1$ olan monik $g, h \in \mathcal{O}[x]$ vardır.
3. $f \in \mathcal{O}[x]$ ve $a \in \mathcal{O}$ için $\lvert f(a) \rvert < \lvert f'(a) \rvert^2$ olsun. O zaman $f$'nin $\lvert \xi - a \rvert < \lvert f'(a) \rvert$ olan bir $\xi \in \mathcal{O}$ kökü vardır.
:::

::: proof
*Plan.* (2)'den ve (3)'ten (1)'i hemen elde ederiz. (1) $\Rightarrow$ (3) için değişken değiştiriyoruz. (1) $\Rightarrow$ (2) için tamlama üzerinde çarpanlara ayırıyor ve çarpanların katsayılarının $K$'de olduğunu gösteriyoruz. Bunun için $f$'den, $\mathfrak{m}$ modülünde basit bir kökü olan polinomlar kuruyoruz.

*(2) $\Rightarrow$ (1).* $\alpha$, $\bar f$'nin basit bir köküyse, çarpanları aralarında asal olmak üzere, $\bar f = (x - \alpha)h_1$'dir. $x - \alpha$'nın üstündeki $g$ çarpanının derecesi $1$'dir ve kökü verir.

*(3) $\Rightarrow$ (1).* $a$ basit bir kökü temsil ediyorsa $\lvert f(a) \rvert < 1 = \lvert f'(a) \rvert^2$'dir.

*(1) $\Rightarrow$ (3).* $\delta = f'(a)$ ve $\lvert c \rvert < 1$ ile $f(a) = c\delta^2$ koyun. $c = 0$ ise $\xi = a$ alın. Aksi hâlde $f(a + \delta y)$'yi $y$'nin kuvvetlerine göre açıyoruz. $y^i$'nin katsayısı $\delta^i\mathcal{O}$'dadır, dolayısıyla şu geçerlidir:
$$ f(a + \delta y) = \delta^2\Bigl( c + y + \sum_{i = 2}^{n} e_iy^i \Bigr) , \qquad e_i \in \mathcal{O} , \quad n \geq 2 . $$
$y = c/w$ koyuyor, ayracı $w^n/c$ ile çarpıyor ve şu monik polinomu elde ediyoruz:
$$ G(w) = w^n + w^{n - 1} + \sum_{i = 2}^{n} e_ic^{i - 1}w^{n - i} \in \mathcal{O}[w] . $$ {#eq:lhen-reversed}
İndirgemesi, basit kökü $-1$ olan $w^{n - 1}(w + 1)$'dir. (1) gereğince bir $w \equiv -1$ kökü vardır ve $w$ bir birimdir. Demek ki $\xi = a + \delta c/w$, $f$'nin $\lvert \xi - a \rvert = \lvert \delta c \rvert < \lvert \delta \rvert$ olan bir köküdür.

*(1) $\Rightarrow$ (2).* Mutlak değer aşikârsa $\mathcal{O} = k$'dir ve ispatlanacak bir şey yoktur. Mutlak değer aşikâr olmasın. O zaman $\mathfrak{m}$ sonsuzdur. $\hat K$, değerleme halkası $\hat{\mathcal{O}}$ olmak üzere tamlama olsun. @prop:lcmp-invariants gereğince kalan sınıfı cismi aynı $k$'dir. @thm:lhen-factorization gereğince $f = gh$, $\bar g = g_1$ ve $\bar h = h_1$ olan monik $g, h \in \hat{\mathcal{O}}[x]$ vardır. $g \in K[x]$ olduğunu gösteriyoruz.

$d = \deg f$, $m = \deg g$ ve $\alpha_1, \dots, \alpha_d$, $f$'nin $\hat K$'nin bir cebirsel kapanışındaki kökleri olsun. $w \in \mathcal{O}[x]$ için şunu koyun:
$$ F_w(T) = \prod_{S} \Bigl( T - \prod_{i \in S} w(\alpha_i) \Bigr) , $$ {#eq:lhen-resolvent}
burada $S$, $\{1, \dots, d\}$'nin $m$ elemanlı alt kümelerini dolaşır. $F_w$'nin katsayıları $\alpha_i$'lere göre simetriktir. Demek ki bunlar, $f$ ve $w$'nin katsayılarının tam sayı katsayılı polinomlarıdır ve $F_w \in \mathcal{O}[T]$ olur. $\bar f$'nin kökleriyle aynı formül $\bar F_w$ indirgemesini verir.

$g_1$ ve $h_1$ polinomları aralarında asaldır. Demek ki $g_1$ modülünde $\bar u \equiv 1$ ve $h_1$ modülünde $\bar u \equiv 0$ olan bir $u \in \mathcal{O}[x]$ vardır. $c \in \mathfrak{m}$ için $w = u \cdot (1 + cx)$ olsun. O zaman $\bar w = \bar u$'nun değeri $g_1$'in $m$ kökünde $1$, $h_1$'in $d - m$ kökünde $0$'dır. $S$ üzerinden bir çarpım, $S$, $g_1$'in köklerinden oluşuyorsa $1$, öteki bütün $S$'ler için $0$'dır. Demek ki şu geçerlidir:
$$ \bar F_w(T) = (T - 1)\,T^{N - 1} , \qquad N = \binom dm . $$
(1) gereğince $F_w$'nin $\theta \equiv 1$ olan bir $\theta \in \mathcal{O}$ kökü vardır. $\hat{\mathcal{O}}$'da $F_w$'nin indirgemesi $1$ olan bir başka kökünü biliyoruz: $g$'nin kökleri üzerinden çarpım, yani $\operatorname{Res}(g, w)$. Basit bir kökün yalnız bir yükseltmesi vardır, dolayısıyla şu geçerlidir:
$$ \rho(c) := \operatorname{Res}(g, w) = \operatorname{Res}(g, u)\prod_{g(\alpha) = 0}(1 + c\alpha) \in \mathcal{O} . $$ {#eq:lhen-rho}

$c = 0$ için bu, $\rho(0) = \operatorname{Res}(g, u)$'nun $\mathcal{O}$'da olduğunu söyler ve $\rho(0)$ bir birimdir. Demek ki şu geçerlidir:
$$ \frac{\rho(c)}{\rho(0)} = 1 + s_1c + s_2c^2 + \dots + s_mc^m \in \mathcal{O} \qquad \text{şunların her biri için: } c \in \mathfrak{m} , $$
burada $s_i$'ler $g$'nin köklerinin temel simetrik fonksiyonlarıdır. $m + 1$ farklı $c \in \mathfrak{m}$ elemanı alıyoruz. $1, s_1, \dots, s_m$ katsayıları için Vandermonde sisteminin bütün elemanları $K$'dedir, dolayısıyla bütün $s_i$'ler $K$'dedir. Bunlar işaret farkıyla $g$'nin katsayılarıdır, dolayısıyla $g \in K[x]$ olur. Bölmeyle $h \in K[x]$ olur. Katsayılar $\hat{\mathcal{O}} \cap K = \mathcal{O}$'dadır.
:::

Demek ki bu bölümün, bir bilinmeyen için Newton'ın koşulundan çıkan her sonucu Hensel mutlak değerleri için geçerlidir: sonlu bir kalan sınıfı cismi için @prop:lhen-roots-of-unity, ayrıca @prop:lhen-powers ve @prop:lhen-smooth önermesinin 1. maddesi.

## Tam olmayan bir Hensel halkası

::: proposition prop:lhen-algebraic (Cebirsel $p$-adik tam sayılar) {lean="none: the proof is long and is left to a later pass"}
$A$, $\mathbb{Z}_p$'nin $\mathbb{Q}$ üzerinde cebirsel olan bütün elemanlarının kümesi olsun. O zaman $A$, maksimal ideali $pA$ ve kalan sınıfı cismi $\mathbb{F}_p$ olan bir ayrık değerleme halkası ve Hensel halkasıdır ve $A$ tam değildir.
:::

::: proof
$\mathbb{Q}_p$'nin $\mathbb{Q}$ üzerinde cebirsel olan elemanları bir $K_0$ cismi oluşturur ve $A = K_0 \cap \mathbb{Z}_p$, kısıtlanmış mutlak değer için onun değerleme halkasıdır. $p \in K_0$ olduğundan değer grubu $\mathbb{Q}_p$'ninkidir. $\mathbb{Z} \subseteq A$ olduğundan kalan sınıfı cismi $\mathbb{F}_p$'dir.

$f \in A[x]$ monik olsun ve $p$ modülünde basit bir kökü olsun. @thm:padl-hensel gereğince bu kök bir $\xi \in \mathbb{Z}_p$ köküne yükselir. $\xi$ elemanı $K_0$ üzerinde cebirseldir ve $K_0$, $\mathbb{Q}$ üzerinde cebirseldir, dolayısıyla $\xi$, $\mathbb{Q}$ üzerinde cebirseldir ve $A$'dadır. Demek ki $A$ bir Hensel halkasıdır.

Yalnızca sayılabilir çoklukta cebirsel eleman vardır ve $\mathbb{Z}_p$ sayılabilir değildir. Demek ki $A \neq \mathbb{Z}_p$'dir. $A$ kümesi, $\mathbb{Z}_p$'de yoğun olan $\mathbb{Z}$'yi içerir. $\mathbb{Z}$'yi içeren tam bir alt küme kapalı ve $\mathbb{Z}_p$'ye eşit olurdu, dolayısıyla $A$ tam değildir.
:::

@fig:lhen-henselian, $p = 7$ için üç halkayı karşılaştırır. $\mathbb{Z}_{(7)}$ halkası $3x - 1$'in kökünü içerir; $x^2 - 2$'nin köklerini yalnızca $A$ ve $\mathbb{Z}_7$ içerir. $\sum_n 7^{n!}$ sayısı $\mathbb{Z}_7$'dedir. Liouville'in akıl yürütmesi gereğince cebirsel değildir (@exr:lhen-liouville). Demek ki $A$ onu içermez.

::: figure fig:lhen-henselian {fig=t5-lhen-henselian width=0.95}
Kalan sınıfı cismi aynı $\mathbb{F}_7$ olan üç halka: $\mathbb{Z}$'nin $7$'deki yerelleştirmesi, $\mathbb{Z}_7$'nin cebirsel elemanlarının $A$ halkası ve $\mathbb{Z}_7$. Her satır, bu halkada bulunan ve üçünün daha küçük olan hiçbirinde bulunmayan bir kökü olan bir polinomu verir. İki sütun, halkanın Hensel halkası olup olmadığını ve tam olup olmadığını söyler.
:::

$\mathbb{Z}_{(p)}$ ile $\mathbb{Z}_p$ arasındaki her Hensel halkası $A$'yı içerir. Bu bir teoremdir [@nagata1962] ve ona gereksinim duymuyoruz. $A$ halkasına $\mathbb{Z}_{(p)}$'nin Henselleştirmesi denir. Cebirsel geometri Henselleştirmeleri kullanır, çünkü bunların elemanları cebirseldir, dolayısıyla sonlu genişlemelerden gelirler; tamlamalar ise bunu kaybeder.

::: pitfall pit:lhen-monic-needed (Tam kökler ve bütün kökler)
@thm:lhen-henselian teoreminin (2) ifadesi monik polinomlar hakkındadır, @thm:lhen-factorization ise $\bar f \neq 0$ olan bütün $f$'ler hakkındadır. (1)'i her kök üzerine bir iddia olarak okumayın. $\mathbb{Z}_5$ üzerindeki $(x - 1)(x^2 - 5)$ polinomunun indirgemesi $(x - 1)x^2$'dir. $1$ basit kökü yükselir, ama çift katlı $0$ kökü $\mathbb{Z}_5$'teki bir kökün indirgemesi değildir.
:::

::: check chk:lhen-henselian
1. Bir cisim bir Hensel halkası mıdır?
2. $\mathbb{Z}_{(2)}$'nin @thm:lhen-henselian teoremindeki (3)'ü sağlamadığını bir $x^2 - c$ polinomuyla gösterin.
3. @prop:lhen-algebraic önermesindeki $A$ halkası $p = 7$ için $2$'nin, $3$'ün ve $15$'in bir karekökünü içerir mi?
:::
