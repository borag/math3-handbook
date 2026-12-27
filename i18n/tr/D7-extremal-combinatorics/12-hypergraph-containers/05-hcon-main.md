---
title: H içermeyen çizgeler için kapsayıcılar
source: content/D7-extremal-combinatorics/12-hypergraph-containers/05-hcon-main.md
source_hash: "621186f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Lemma, tekrar tekrar

Kapsayıcı lemması $V$'yi küçük bir parça kadar küçültür. Onu kapsayıcının içindeki hiperçizgeye yeniden uygularız ve yeterince ayrıt olduğu sürece böyle devam ederiz. Sıradaki sonuç bunu yapar. Burada $E$, sonda kabul ettiğimiz ayrıt sayısıdır.

::: corollary cor:hcon-iterate (Az ayrıtlı kapsayıcılar)
$k \ge 2$ olsun, $\mathcal{H}$, köşe kümesi $N \ge 1$ elemanlı bir $V$ kümesi olan bir $k$-düzgün hiperçizge olsun ve $E > 0$ bir gerçek sayı olsun. $b$ ve $r$ şu koşulu sağlayan pozitif tam sayılar olsun:
$$ \Delta_\ell(\mathcal{H}) \le \Big( \frac bN \Big)^{\ell - 1} \frac Er \qquad \text{şu değerler için: } \ell = 1, 2, \dots, k . $$ {#eq:hcon-iterate-condition}
O zaman $V$'nin alt kümelerinden $V$'nin alt kümelerine öyle bir $f$ fonksiyonu vardır ki $\mathcal{H}$'nin her bağımsız kümesi $I$'nın, şunları sağlayan bir $S$ alt kümesi vardır:
$$ \lvert S \rvert \le 2^{k(k+1)} (k-1)\, \frac{b N}{r} \qquad \text{ve} \qquad S \subseteq I \subseteq f(S) , $$
ve $\mathcal{H}[f(S)]$'nin ayrıt sayısı $E$'den azdır.
:::

::: proof
$I$'yı içeren $A_0 \supseteq A_1 \supseteq \dots$ kümelerini tanımlarız. $A_0 = V$ olsun. $A_j$'nin verildiğini varsayalım. $\mathcal{H}[A_j]$'nin ayrıt sayısı $E$'den azsa durun. Değilse $N_j = \lvert A_j \rvert$ olsun. $N_j \le N$ ve $e(\mathcal{H}[A_j]) \ge E$ olduğundan şunu elde ederiz:
$$ \Delta_\ell(\mathcal{H}[A_j]) \le \Delta_\ell(\mathcal{H}) \le \Big( \frac bN \Big)^{\ell-1} \frac Er \le \Big( \frac{b}{N_j} \Big)^{\ell-1} \frac{e(\mathcal{H}[A_j])}{r} . $$
Demek ki @lem:hcon-container, $\mathcal{H}[A_j]$ için aynı $b$ ve $r$ sayılarıyla geçerlidir. $V$'nin sıralamasını onun alt kümeleri için de kullanırız. $I$ kümesi $\mathcal{H}[A_j]$'de bağımsızdır. Lemma onun parmak izi $S_j$'yi ve kapsayıcısı $A_{j+1} \subseteq A_j$'yi verir.

Her adım en az $\delta r$ köşe çıkarır; burada $\delta = 2^{-k(k+1)}$. Demek ki en çok $N/(\delta r)$ adım vardır. $S$, bütün $S_j$ kümelerinin birleşimi olsun. O zaman $S \subseteq I$ olur ve
$$ \lvert S \rvert \le (k-1) b \cdot \frac{N}{\delta r} . $$

Geriye son $A_j$ kümesinin yalnızca $S$'ye bağlı olduğunu göstermek kalır. Aynı adımları $I$ yerine $S$ ile yaparız. $A_j$ kümelerinin aynı olduğunu iddia ediyoruz. Bu, $A_0$ için doğrudur. $A_j$ için doğru olduğunu varsayalım. $S_j \subseteq S \subseteq I$ olur. Buna göre @lem:hcon-container içindeki özellik 3, $S$'nin de $\mathcal{H}[A_j]$'deki parmak izinin $S_j$ olduğunu söyler. O zaman kapsayıcısı da aynı $A_{j+1}$ kümesidir. Demek ki son küme, yalnızca $S$'yi kullanan bir sürecin sonucudur ve ona $f(S)$ deriz. Diğer bütün $S$ kümeleri için $f(S) = \emptyset$ koyarız.
:::

İspat, “bir parmak izi dizisi vardır” önermesinden fazlasını söyler. $S$ birleşiminde, hangi elemanın hangi adıma ait olduğunu söyleyen bir işaret yoktur. Özellik 3, böyle işaretlere ihtiyacımız olmadığını gösterir.

## 2-yoğunluk

Sonucu, bir $H$ çizgesinin $K_n$ içindeki kopyalarının hiperçizgesi için kullanmak istiyoruz. O zaman verilen bir $\ell$ ayrıtlı kümeyi kaç kopyanın içerdiğini bilmemiz gerekir. Bu, $H$'nin $\ell$ ayrıtının örtmek zorunda olduğu köşe sayısına bağlıdır.

::: definition def:hcon-two-density (2-yoğunluk)
$H$, $v(H) \ge 3$ olan ve en az bir ayrıtı bulunan bir çizge olsun. $H$ çizgesi için **2-yoğunluk** (2-density) şudur:
$$ m_2(H) = \max \Big\{ \frac{e(F) - 1}{v(F) - 2} : F \text{ şunun bir alt çizgesi: } H, \ v(F) \ge 3 \Big\} . $$ {#eq:hcon-two-density}
:::

::: example ex:hcon-two-densities (Dört 2-yoğunluk)
*Üçgen.* Çizgenin kendisi $\frac{3-1}{3-2} = 2$ verir. Üç köşeli diğer alt çizgelerinin ayrıtları daha azdır. Demek ki $m_2(K_3) = 2$.

*4-döngü.* Çizgenin kendisi $\frac{4-1}{4-2} = \frac32$ verir. Üç köşeli bir alt çizgenin en çok iki ayrıtı vardır ve en çok 1 verir. Demek ki $m_2(C_4) = \frac32$.

*$K_4$ çizgesi.* Kendisi $\frac{6-1}{4-2} = \frac52$ verir, içindeki üçgenler ise 2 verir. Demek ki $m_2(K_4) = \frac52$.

*6-döngü.* Kendisi $\frac{6-1}{6-2} = \frac54$ verir. $v$ köşeli daha küçük bir alt çizgenin en çok $v - 1$ ayrıtı vardır ve en çok $\frac{v-2}{v-2} = 1$ verir. Demek ki $m_2(C_6) = \frac54$.
:::

@fig:hcon-two-density bu çizgeleri ve bir çizgeyi daha, dördüncüyü gösterir. Onda maksimum bir öz alt çizgeden gelir.

::: figure fig:hcon-two-density {fig=d7-hcon-two-density width=1}
Beş çizge ve 2-yoğunlukları. Kalın ayrıtlar, @eq:hcon-two-density içindeki maksimuma ulaşan bir alt çizge oluşturur. Dördüncü çizgede bu yalnızca üçgendir. Son satır $n^{-1/m_2(H)}$ kuvvetini verir; bu, @thm:hcon-containers içindeki parmak izlerinin yoğunluğudur.
:::

$H$'nin bir köşesinin derecesi en az 2 ise iki ayrıtlı bir yol $m_2(H) \ge \frac{2-1}{3-2} = 1$ verir. En büyük derece 1 ise $s \ge 1$ ayrıtlı bir alt çizgenin en az $2s$ köşesi vardır. Demek ki onun bölümü en çok $\frac12$ olur. Sıradaki lemma, tanımın nedenidir.

::: lemma lem:hcon-codegrees (Verilen ayrıtları içeren kopyalar)
$H$, yalıtılmış köşesi olmayan ve derecesi en az 2 olan bir köşesi bulunan bir çizge olsun. $h = v(H)$, $k = e(H)$ ve $m = m_2(H)$ olsun. $n \ge 1$ için $\mathcal{H}_n$, köşeleri $[n]$ içindeki ikililer, ayrıtları da $H$'nin $K_n$ içindeki kopyalarının ayrıt kümeleri olan $k$-düzgün hiperçizge olsun. O zaman
$$ \Delta_\ell(\mathcal{H}_n) \le h^h\, n^{h - 2 - (\ell-1)/m} \qquad \text{şu değerler için: } 1 \le \ell \le k . $$
:::

::: proof
$T$, $H$'nin bir kopyasının içinde bulunan $\ell$ ikiliden oluşan bir küme olsun. $T$'deki ikililer, yalıtılmış köşesi olmayan bir $F$ çizgesi oluşturur ve bu çizge $H$'nin bir alt çizgesine izomorftur. Şunu iddia ediyoruz:
$$ v(F) \ge 2 + \frac{\ell - 1}{m} . $$ {#eq:hcon-span}
$\ell = 1$ için her iki taraf 2'dir. $\ell \ge 2$ için $v(F) \ge 3$ olur, dolayısıyla $m$'nin tanımı gereğince $\frac{\ell - 1}{v(F) - 2} \le m$. Bu, @eq:hcon-span eşitsizliğidir.

$H$'nin $T$'yi içeren her kopyası, görüntüsü $V(F)$'yi içeren birebir bir $V(H) \to [n]$ dönüşümü altında $H$'nin görüntüsüdür. $F$'nin her köşesi için, $H$'nin ona gönderilen köşesini seçeriz. En çok $h^{v(F)} \le h^h$ seçim vardır. $H$'nin diğer $h - v(F)$ köşesi için görüntülerin en çok $n^{h - v(F)}$ seçimi vardır. Demek ki en çok $h^h n^{h - v(F)}$ kopya vardır ve @eq:hcon-span sınırı verir.
:::

## Kapsayıcı teoremi

::: theorem thm:hcon-containers ($H$ içermeyen çizgeler için kapsayıcılar)
$H$, derecesi en az 2 olan bir köşesi bulunan bir çizge olsun ve $\varepsilon > 0$ olsun. Yalnızca $H$ ve $\varepsilon$'a bağlı bir $C$ sabiti vardır. Her $n \ge 1$ için, $[n]$ üzerindeki çizgelerden $[n]$ üzerindeki çizgelere, iki özelliği olan bir $f$ fonksiyonu vardır.

1. $[n]$ üzerindeki, $H$ içermeyen her $G$ çizgesinin, $[n]$ üzerinde en çok $C n^{2 - 1/m_2(H)}$ ayrıtlı ve $S \subseteq G \subseteq f(S)$ olan bir $S$ alt çizgesi vardır.
2. $[n]$ üzerindeki her $S$ çizgesi için $f(S)$ çizgesinde $H$'nin $\varepsilon n^{v(H)}$'den az kopyası vardır.
:::

::: proof
*Yalıtılmış köşeler.* $H'$, $H$ çizgesinin yalıtılmış köşeleri çıkarılmış hâli olsun ve $h' = v(H')$ olsun. $[n]$ üzerindeki bir çizgede $H$'nin bir kopyası, $H'$'nin bir kopyasından ve $v(H) - h'$ başka köşeden oluşur. Demek ki $H'$'nin $\varepsilon n^{h'}$'den az kopyasını içeren bir çizge, $H$'nin $\varepsilon n^{v(H)}$'den az kopyasını içerir. $n \ge v(H)$ ise $[n]$ üzerindeki bir çizge ancak ve ancak $H'$ içermiyorsa $H$ içermez. $n < v(H)$ ise $[n]$ üzerinde $H$'nin hiç kopyası yoktur. O zaman $C \ge v(H)^2$ ise $S = G$ ve $f(S) = S$ iki özelliği sağlar. @eq:hcon-two-density içindeki maksimum en az 1'dir, bu yüzden ona en az iki ayrıtlı bir alt çizge ulaşır. Bu alt çizgenin yalıtılmış köşelerini çıkarırsak bölüm küçülmez. Demek ki $m_2(H') = m_2(H)$. Dolayısıyla teoremi yalıtılmış köşesi olmayan çizgeler için ispatlamak yeterlidir.

*Sayılar.* $H$'nin yalıtılmış köşesi olmasın ve $h = v(H)$, $k = e(H) \ge 2$, $m = m_2(H) \ge 1$ ve $c = h^h$ olsun. $\mathcal{H}_n$, @lem:hcon-codegrees içindeki hiperçizge olsun. Onun $N = \binom n2$ köşesi vardır.

Önce $\varepsilon n^2 < c$ olsun. $S = G$ alırız ve $S$, $H$ içermiyorsa $f(S) = S$ alırız. Bu durumda $e(S) \le \frac12 n^2 \le \frac{c}{2\varepsilon}$. Diğer bütün $S$ çizgeleri için $f(S)$ ayrıtsız çizge olsun. $C \ge \frac{c}{2 \varepsilon}$ ise her iki özellik geçerlidir, çünkü $n^{2 - 1/m} \ge 1$.

Şimdi $\varepsilon n^2 \ge c$ olsun. $\varepsilon < 1$ alırsak, ki alabiliriz, $n \ge 2$ olur. Şunları koyarız:
$$ E = \varepsilon n^h , \qquad r = \Big\lfloor \frac{\varepsilon n^2}{c} \Big\rfloor , \qquad b = \big\lceil n^{2 - 1/m} \big\rceil . $$ {#eq:hcon-choice}
O zaman $\frac Er \ge c\, n^{h-2}$ ve $\frac bN \ge \frac{2 b}{n^2} \ge n^{-1/m}$ olur. @lem:hcon-codegrees gereğince
$$ \Delta_\ell(\mathcal{H}_n) \le c\, n^{h-2} \big( n^{-1/m} \big)^{\ell - 1} \le \Big( \frac bN \Big)^{\ell - 1} \frac Er \qquad (1 \le \ell \le k) . $$
Demek ki @cor:hcon-iterate, $\mathcal{H}_n$'ye uygulanır. $[n]$ üzerindeki, $H$ içermeyen bir $G$ çizgesi $\mathcal{H}_n$'nin bir bağımsız kümesidir. Sonuç $S \subseteq G \subseteq f(S)$ verir; burada $f(S)$, $\mathcal{H}_n$'nin $E = \varepsilon n^h$'den az ayrıtını, yani $H$'nin bu sayıdan az kopyasını içerir. Parmak izi olmayan $S$ kümeleri için $f(S)$ boştur ve hiç kopya içermez.

*$S$'nin büyüklüğü.* $r \ge \frac{\varepsilon n^2}{2c}$, $b \le 2 n^{2-1/m}$ ve $N \le \frac12 n^2$ olur. Demek ki
$$ \lvert S \rvert \le 2^{k(k+1)} (k-1) \cdot \frac{2 n^{2 - 1/m} \cdot \frac12 n^2 \cdot 2c}{\varepsilon n^2} = 2^{k(k+1) + 1} (k-1)\, \frac{c}{\varepsilon}\, n^{2 - 1/m} . $$
Bu, küçük $n$ durumunu da kapsar, çünkü $\frac{c}{2\varepsilon}$ bu sınırdaki çarpandan küçüktür.
:::

Yinelemeyi yürüten nedir? Her adımda eldeki kapsayıcı $H$'nin en az $\varepsilon n^h$ kopyasını içerir ve lemmanın bütün ihtiyacı budur. Ekstremal sayılar üzerine hiçbir teorem kullanılmadı. Adım sayısı en çok $N/(\delta r) \le 2^{k(k+1)} c/\varepsilon$ olur ve bu $n$'ye bağlı değildir. @fig:hcon-iteration küçük bir örnek gösterir.

::: figure fig:hcon-iteration {fig=d7-hcon-iteration width=1}
$[7]$ içindeki dokuz $\{x, y, x + y\}$ üçlüsü (@ex:hcon-link) için @cor:hcon-iterate ile elde edilen, $b = 4$, $r = 1$ ve $E = 5$ değerleriyle bir programın bulduğu kapsayıcılar. Bir noktanın yüksekliği kapsayıcıdaki üçlü sayısıdır ve kesikli doğrunun yüksekliği $E = 5$'tir. Lemmanın ilk kullanımı $[7]$ yerine yedi kapsayıcı verir. Bunların ikisinde hâlâ 5 üçlü vardır (içi boş noktalar), bu yüzden lemma her birinde bir kez daha kullanılır. Son on kapsayıcıda (dolu noktalar) 5'ten az üçlü vardır ve bu kapsayıcılar 61 bağımsız kümenin hepsini içerir.
:::

## İki sonuç

::: corollary cor:hcon-number (Kapsayıcıların sayısı)
$H$ ve $\varepsilon$, @thm:hcon-containers içindeki gibi olsun. Şu özelliği taşıyan bir $C'$ sabiti vardır. Her $n \ge 2$ için, $[n]$ üzerindeki en çok $n^{C' n^{2 - 1/m_2(H)}}$ çizgeden oluşan ve her birinde $H$'nin $\varepsilon n^{v(H)}$'den az kopyası bulunan bir liste vardır. $[n]$ üzerindeki, $H$ içermeyen her çizge, listedeki bir çizgenin alt çizgesidir.
:::

::: proof
$[n]$ üzerindeki en çok $s = C n^{2-1/m_2(H)}$ ayrıtlı bütün $S$ çizgeleri için $f(S)$ çizgelerini alın. @eq:hcon-number-of-containers gereğince bunların sayısı en çok $\big( \binom n2 + 1 \big)^s \le n^{2s}$ olur. Demek ki $C' = 2C$ yeterlidir.
:::

Üçgenler için $2 - \frac{1}{m_2} = \frac32$. Bu, @sec:hcon-opening kısmında istediğimiz kısa listeyi verir.

Kapsayıcılarda $H$'nin az sayıda kopyası vardır. Ayrıtları da az mıdır? [[supersaturation|Aşırı doygunluk]] kavramına ihtiyaç duyduğumuz yer burasıdır. $H$'nin [[turan-density|Turán yoğunluğu]] için $\pi(H)$ yazarız (@def:tur-turan-density).

::: corollary cor:hcon-few-edges (Kapsayıcıların ayrıtları azdır)
$H$, derecesi en az 2 olan bir köşesi bulunan bir çizge olsun ve $\varepsilon > 0$ olsun. Öyle $C$ ve $n_0$ sabitleri vardır ki her $n \ge n_0$ için, $[n]$ üzerindeki çizgelerden $[n]$ üzerindeki çizgelere, @thm:hcon-containers içindeki özellik 1'i ve şunu sağlayan bir $f$ fonksiyonu vardır:
$$ e(f(S)) \le (\pi(H) + \varepsilon) \binom n2 \qquad \text{her çizge için: } S . $$
:::

::: proof
$k = 2$ için @thm:esst-supersaturation gereğince öyle $\delta > 0$ ve $n_0$ vardır ki $n \ge n_0$ köşeli ve en az $(\pi(H) + \varepsilon) \binom n2$ ayrıtlı her çizgede $H$'nin en az $\delta n^{v(H)}$ kopyası vardır. @thm:hcon-containers teoremini $\varepsilon$ yerine $\delta$ ile kullanırız. O zaman $f(S)$'de $\delta n^{v(H)}$'den az kopya vardır, dolayısıyla $(\pi(H) + \varepsilon) \binom n2$'den az ayrıt vardır.
:::

::: pitfall pit:hcon-large-constant ($C$ sabiti büyüktür)
Üçgen için $k = 3$ ve $c = 27$ olur. İspat $C = 2^{13} \cdot 2 \cdot 27/\varepsilon$ verir ve bu, $400\,000/\varepsilon$'dan büyüktür. $[n]$ üzerindeki bir çizgenin $\frac12 n^2$'den az ayrıtı vardır ve $\sqrt n < 2C$ olduğu sürece bu, $C n^{3/2}$'den küçüktür. Demek ki teorem $n < 10^{11}$ için hiçbir şey söylemez. Bu, sayıların büyümesi üzerine bir teoremdir, küçük $n$ için liste yapma yöntemi değildir.
:::

::: check chk:hcon-main
1. Bir 4-döngüden ve onun köşegenlerinden birinden oluşan çizgenin $m_2$ değerini hesaplayın.
2. @cor:hcon-iterate içinde, $\mathcal{H}$'nin ayrıt sayısı $E$'den azsa $S$ ve $f(S)$ nedir?
3. $H = C_4$ olsun. @thm:hcon-containers içindeki parmak izlerini $n$'nin hangi kuvveti sınırlar? Bunu, $[n]$ üzerindeki 4-döngü içermeyen bir çizgenin sahip olabileceği ayrıt sayısıyla karşılaştırın.
:::
