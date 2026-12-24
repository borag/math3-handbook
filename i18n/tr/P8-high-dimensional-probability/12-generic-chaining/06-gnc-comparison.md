---
title: Bir Gauss süreciyle karşılaştırma
source: content/P8-high-dimensional-probability/12-generic-chaining/06-gnc-comparison.md
source_hash: "bfa31f55"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üst sınır alt Gauss artışlar için, alt sınır ise Gauss süreçleri için geçerlidir. Bu iki sınır birlikte, $\gamma_2$ için hiçbir hesap yapmadan iki süreci karşılaştırır.

::: theorem thm:gnc-comparison (Karşılaştırma) {lean="none: it rests on thm:gnc-majorizing"}
$(X_t)_{t \in T}$ merkezlenmiş bir süreç, $(Y_t)_{t \in T}$ merkezlenmiş bir Gauss süreci olsun ve $K \ge 0$ şunu sağlayan bir sayı olsun:
$$ \lVert X_s - X_t \rVert_{\psi_2} \le K \, \big( \mathbb{E} (Y_s - Y_t)^2 \big)^{1/2} \qquad (s, t \in T) . $$ {#eq:gnc-comparison-increments}
O hâlde evrensel bir $C$ sabitiyle şu geçerlidir:
$$ \mathbb{E} \sup_{t \in T} X_t \le C K \, \mathbb{E} \sup_{t \in T} Y_t . $$ {#eq:gnc-comparison}
$(X_t)$ merkezlenmiş değilse $\mathbb{E} \sup_{s, t \in T} \lvert X_s - X_t \rvert \le C K \, \mathbb{E} \sup_{t \in T} Y_t$ yine doğrudur.
:::

::: proof
$d$, $(Y_t)$ sürecinin kanonik metriği olsun. @eq:gnc-comparison-increments gereğince $(X_t)$, $d$ için $K$ sabitiyle alt Gauss artışlıdır. Böylece @thm:gnc-upper ve @thm:gnc-majorizing içindeki alt sınır $\mathbb{E} \sup_t X_t \le 3.5 \, K \, \gamma_2(T, d) \le (3.5/c) \, K \, \mathbb{E} \sup_t Y_t$ verir. Merkezlenmiş olmayan bir süreç için @eq:gnc-upper-pairs eşitsizliğini kullanın.
:::

Bir $(X_t)$ Gauss süreci için Sudakov ve Fernique'in teoremi aynı şeyi $1$ sabitiyle söyler.

::: example ex:gnc-signs (İşaretler ve Gauss değişkenleri)
$T \subseteq \mathbb{R}^n$ sınırlı olsun, $\varepsilon_1, \ldots, \varepsilon_n$ bağımsız rastgele işaretler olsun, $X_t = \sum_i \varepsilon_i t_i$ ve $Y_t = \sum_i g_i t_i$ olsun. @prop:sgv-sum gereğince artışlar @eq:gnc-comparison-increments koşulunu evrensel bir $K$ ile sağlar. Dolayısıyla @eq:gnc-comparison geçerlidir. Kayıp ne kadar büyüktür?

*Küre.* $T = S^{n-1}$ için supremumlar iki vektörün uzunluklarıdır. İşaretler $\sqrt n$ verir, Gauss beklenen değeri ise $\sqrt{n - 1}$ ile $\sqrt n$ arasındadır. Kayıp yoktur.

*Koordinat vektörleri.* $T = \{e_1, \ldots, e_n\}$ için işaretlerin maksimumunun beklenen değeri $1 - 2^{1-n} < 1$ olur. Gauss maksimumu $\sqrt{2 \log n}$ gibi büyür. Dolayısıyla @eq:gnc-comparison eşitsizliğinin karşıtı yoktur.
:::

@fig:gnc-comparison her iki kümeyi gösteriyor.

::: figure fig:gnc-comparison {fig=p8-gnc-comparison width=1.0 panels=2}
İşaretler (kesikli) ve Gauss değişkenleri (düz) için supremumun beklenen değeri, $n$ boyutuna karşı. (a) Birim küre; burada iki eğri neredeyse eşittir. (b) Koordinat vektörleri; burada işaretler $1$ değerinin altında kalır. (b) panelinin yatay ekseni logaritmiktir.
:::

## Alt Gauss matrisler için Chevet eşitsizliği

@thm:gcp-chevet teoreminin ispatı, bir Gauss matrisinin kesin kovaryanslarını kullanır. Karşılaştırma teoremi artışlar için yalnızca bir üst sınıra ihtiyaç duyar, bu yüzden başka elemanları da kapsar. Bölüm 8'deki gibi $r(T) = \sup_{x \in T} \lvert x \rvert$ olsun.

::: corollary cor:gnc-chevet (Alt Gauss matrisler için Chevet eşitsizliği) {lean="none: it rests on thm:gnc-comparison"}
$A$, beklenen değeri $0$ olan ve $\lVert a_{ij} \rVert_{\psi_2} \le K$ koşulunu sağlayan bağımsız $a_{ij}$ elemanlarına sahip bir $m \times n$ matris olsun. $T \subseteq \mathbb{R}^n$ ve $S \subseteq \mathbb{R}^m$ sınırlı ve boş olmayan kümeler olsun. O hâlde şu geçerlidir:
$$ \mathbb{E} \sup_{x \in T, \, y \in S} \langle Ax, y \rangle \le C K \big( r(S) \, w(T) + r(T) \, w(S) \big) . $$ {#eq:gnc-chevet}
:::

İspat için $Y_{x,y} = r(S) \langle g, x \rangle + r(T) \langle h, y \rangle$ ile karşılaştırın; burada $g$ ve $h$ bağımsız standart Gauss vektörleridir (@exr:gnc-chevet). @thm:gcp-chevet teoreminden farklı olarak, $0$ noktası ya da küreler üzerine hiçbir koşul gerekmez. İki birim küre için @eq:gnc-chevet yine $\mathbb{E} \lVert A \rVert \le CK(\sqrt n + \sqrt m)$ olur.

::: example ex:gnc-sparse (Seyrek vektörler üzerinde norm)
$n = 10\,000$ ve $m = 100$ olsun, $T$, $\mathbb{R}^n$ içinde $0$ olmayan en çok $s = 5$ elemanı bulunan birim vektörlerin kümesi olsun ve $S = S^{m-1}$ olsun. @prop:gcp-width-table gereğince $w(T) \le \sqrt s + \sqrt{2 s \log(en/s)} < 11.6$ olur. Dolayısıyla rastgele işaretlerden oluşan bir matris için $\mathbb{E} \sup_{x \in T} \lvert Ax \rvert \le CK (11.6 + 10)$ olur, oysa $\mathbb{E} \lVert A \rVert$ değerinin mertebesi $\sqrt n + \sqrt m = 110$ kadardır.
:::

## Küçük değişkenlerin dışbükey örtüleri

Kısım 12.1'de süreç, standart sapmaları $1/\sqrt{\log k}$ gibi azalan bir değişken dizisidir. Her sınırlı Gauss süreci böyle bir diziden gelir.

::: proposition prop:gnc-hull (Bir dizinin dışbükey örtüsü) {lean="none: it rests on thm:gnc-majorizing"}
$(X_t)_{t \in T}$, bir $t_0$ noktası için $X_{t_0} = 0$ olan ve $M = \mathbb{E} \sup_t X_t < \infty$ koşulunu sağlayan merkezlenmiş bir Gauss süreci olsun. Süreçle birlikte ortak Gauss dağılımlı olan ve beklenen değeri $0$ olan öyle $Y_1, Y_2, \ldots$ değişkenleri vardır ki şu geçerlidir:
$$ \lVert Y_k \rVert_{L^2} \le \frac{CM}{\sqrt{1 + \log k}} \qquad (k \ge 1) , $$ {#eq:gnc-hull}
ve her $X_t$, $L^2$ içinde $0, Y_1, Y_2, \ldots$ değişkenlerinin dışbükey bileşimlerinin limitidir.
:::

$t_0$ üzerindeki varsayım olmadan önerme $X_t - X_{t_0}$ farkları için geçerlidir. $Y_k$ değişkenleri bir zincirin ölçeklenmiş halkalarıdır ve $X_t$, kendi halkalarının toplamıdır (@exr:gnc-hull). Tersine, @eq:gnc-hull geçerli olsun. Bir dışbükey örtü üzerindeki supremum, dizi üzerindeki supremumdur; bu yüzden @prop:chn-gap içindeki birleşim sınırı gereğince $\mathbb{E} \sup_t X_t \le \mathbb{E} \sup_k \lvert Y_k \rvert \le 2.1 \, CM$ olur.

::: check chk:gnc-comparison
1. @thm:gnc-comparison içinde $T$ iki noktalı olsun. Bu durumda @eq:gnc-comparison hangi eşitsizliktir?
2. @thm:gnc-comparison, $\mathbb{E}(X_s - X_t)^2 \le \mathbb{E}(Y_s - Y_t)^2$ koşulunu sağlayan ve başka hiçbir koşulu olmayan bir $(X_t)$ süreci için doğru mudur? $\mathbb{P}(X_i = \sqrt n) = \frac1n$ ve diğer durumlarda $X_i = 0$ olan $n$ bağımsız değişkeni, beklenen değerlerini çıkararak deneyin.
:::
