---
title: Yoğunluklar ve ortalamalar
source: content/D7-extremal-combinatorics/02-erdos-stone-simonovits/02-esst-density.md
source_hash: "c1301cdf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$k \ge 2$ olsun. Bir çizge 2-düzgün bir hiperçizgedir ve bu kısımdaki hiçbir şey $k = 2$ olmasını kullanmaz. Bu yüzden buradan itibaren [[uniform-hypergraph|k-düzgün hiperçizgeler]]le çalışırız. Ev sahibi hiperçizge için $\mathcal{G}$, yasak hiperçizge için $\mathcal{H}$ yazarız. $\mathcal{H}$'nin köşe sayısı $v(\mathcal{H})$, ayrıt sayısı $e(\mathcal{H})$ olur.

$\mathcal{H}$'nin $\mathcal{G}$ içindeki bir *kopyası*, $\mathcal{H}$'ye izomorf olan, köşeleri $\mathcal{G}$'nin köşeleri ve ayrıtları $\mathcal{G}$'nin ayrıtları olan bir hiperçizgedir. Köşelerinin kümesi $\mathcal{G}$'nin başka ayrıtlarını da içerebilir, bu yüzden bir kopya üretilmiş olmak zorunda değildir. $\mathcal{G}$'de $\mathcal{H}$'nin bir kopyası varsa $\mathcal{G}$, $\mathcal{H}$'yi içerir deriz. Aksi hâlde $\mathcal{G}$, *$\mathcal{H}$ içermeyen* bir hiperçizgedir.

::: definition def:esst-hypergraph-density (Hiperçizgenin Turán yoğunluğu)
$k \ge 2$ olsun ve $\mathcal{H}$, en az bir ayrıtı olan $k$-düzgün bir hiperçizge olsun. $\operatorname{ex}(n, \mathcal{H})$ sayısı, $n$ köşeli ve $\mathcal{H}$ içermeyen $k$-düzgün bir hiperçizgenin en büyük ayrıt sayısıdır. $\mathcal{H}$ için **hiperçizgenin Turán yoğunluğu** (Turán density of a hypergraph) şudur:
$$ \pi(\mathcal{H}) = \lim_{n \to \infty} \frac{\operatorname{ex}(n, \mathcal{H})}{\binom{n}{k}} . $$
Her birinin en az bir ayrıtı olan $k$-düzgün hiperçizgelerin boş olmayan bir $\mathcal{F}$ ailesi için $\operatorname{ex}(n, \mathcal{F})$ ve $\pi(\mathcal{F})$, $\mathcal{F}$'nin hiçbir üyesini içermeyen hiperçizgelerle aynı biçimde tanımlanır.
:::

$n \ge k$ köşeli $k$-düzgün bir hiperçizgenin *yoğunluğu*, ayrıt sayısının $\binom{n}{k}$ ile bölümüdür. $k = 2$ için @def:tur-turan-density tanımını yeniden elde ederiz. Limit, oradakiyle aynı nedenle vardır.

::: proposition prop:esst-density-exists (Oran artmaz)
$\mathcal{F}$, her birinin en az bir ayrıtı olan $k$-düzgün hiperçizgelerin boş olmayan bir ailesi olsun. Her $n \ge k$ için şu geçerlidir:
$$ \frac{\operatorname{ex}(n + 1, \mathcal{F})}{\binom{n+1}{k}} \le \frac{\operatorname{ex}(n, \mathcal{F})}{\binom{n}{k}} . $$
Dolayısıyla $\pi(\mathcal{F})$ limiti vardır ve her $n \ge k$ için $\pi(\mathcal{F}) \le \operatorname{ex}(n, \mathcal{F})/\binom{n}{k}$ olur.
:::

::: proof
$\mathcal{G}$, $n + 1$ köşeli, $\mathcal{F}$ içermeyen ve $e = \operatorname{ex}(n + 1, \mathcal{F})$ ayrıtlı bir hiperçizge olsun. Her köşeyi sırayla çıkaralım. Bu, $n$ köşeli $n + 1$ hiperçizge verir. Her biri $\mathcal{F}$ içermez, bu yüzden en çok $\operatorname{ex}(n, \mathcal{F})$ ayrıtı vardır. $\mathcal{G}$'nin bir ayrıtı, çıkarılan köşe onun $k$ köşesinden biri olmadığında kalır, bu yüzden $n + 1 - k$ kez kalır. Buradan şunu elde ederiz:
$$ (n + 1 - k) \, e \le (n + 1) \operatorname{ex}(n, \mathcal{F}) . $$ {#eq:esst-average}
$(n + 1 - k) \binom{n+1}{k} = (n + 1) \binom{n}{k}$ olduğundan bölme işlemi eşitsizliği verir. $[0, 1]$ içindeki sayılardan oluşan ve artmayan bir dizinin limiti vardır ve bu limit her terimden küçük ya da ona eşittir.
:::

Bütün $n$-kümelerden bütüne geçiş adımı bir ortalamadır: $\mathcal{G}$'nin yoğunluğu, $n$ köşeli üretilmiş alt hiperçizgelerinin yoğunluklarının ortalamasıdır. Daha genel olarak $k \le m \le n$ olsun ve $\mathcal{G}[M]$, $\mathcal{G}$'nin $m$ köşeli bir $M$ kümesi içindeki ayrıtlarının hiperçizgesi olsun. Her ayrıt, $\binom{n-k}{m-k}$ kümede bulunur; kümelerin toplam sayısı $\binom{n}{m}$'dir. Buradan şu çıkar:
$$ \frac{e(\mathcal{G})}{\binom{n}{k}} = \frac{1}{\binom{n}{m}} \sum_{\lvert M \rvert = m} \frac{e(\mathcal{G}[M])}{\binom{m}{k}} . $$ {#eq:esst-mean}

::: example ex:esst-k4 (Küçük durumlardan $K_4$ için sınırlar)
$K_4$ içermeyen bir çizgenin 5 köşede en çok $t_3(5) = 8$ ayrıtı, 8 köşede en çok $t_3(8) = 21$ ayrıtı vardır. Buradan şu sınırlar çıkar:
$$ \pi(K_4) \le \frac{8}{10} = \frac{4}{5} \qquad \text{ve} \qquad \pi(K_4) \le \frac{21}{28} = \frac{3}{4} . $$
Gerçek değer $\frac{2}{3}$'dir. Bu sınırlar büyük çizgeler hakkında hiçbir bilgi gerektirmez: 8 köşe üzerinde sonlu bir kontrol, bütün $n \ge 8$ için bir önerme verir.
:::

@fig:esst-average, oranın üç çizge için nasıl indiğini gösterir. $K_3$ ve $K_4$ için oran pozitif bir limite iner. $K_{1,3}$ yıldızı için ekstremal bir çizgenin bütün dereceleri 2'dir, bu yüzden $n \ge 3$ için $\operatorname{ex}(n, K_{1,3}) = n$ olur ve $2/(n-1)$ oranı 0'a iner.

::: figure fig:esst-average {fig=d7-esst-average width=1}
$\operatorname{ex}(n, H)/\binom{n}{2}$ oranı, $4 \le n \le 30$ ve $H = K_4$, $K_3$ ve $K_{1,3}$ yıldızı için. Değerler $t_3(n)$, $\lfloor n^2/4 \rfloor$ ve $n$ sayılarının $\binom{n}{2}$ ile bölümüdür. Kesikli doğrular $2/3$ ve $1/2$ limitleridir. Yıldız için limit $0$'dır, yani eksendir.
:::

::: pitfall pit:esst-below-limit (Ekstremal bir çizgenin yoğunluğu limitin üstündedir)
Oran $\pi(\mathcal{H})$'ye yukarıdan iner. Bu yüzden her $n \ge k$ için $\operatorname{ex}(n, \mathcal{H}) \ge \pi(\mathcal{H}) \binom{n}{k}$ olur ve hiçbir zaman daha küçük olmaz. Örneğin $\operatorname{ex}(8, K_4) = 21 > \frac{2}{3} \cdot 28 \approx 18.7$. Yoğunluğu $\pi(\mathcal{H})$'nin biraz üstünde olan bir hiperçizge, $n$ küçükken $\mathcal{H}$'yi içermek zorunda değildir.
:::

## Aşırı doygunluk

Tanım gereğince, yoğunluğu $\pi(\mathcal{H}) + \varepsilon$ olan ve $n$'si büyük olan bir hiperçizgede $\mathcal{H}$'nin bir kopyası vardır. Gerçekte böyle bir hiperçizge, olası bütün kopyaların pozitif bir oranını içerir. Bu etkiye **aşırı doygunluk** (supersaturation) denir. İspatın tek bir fikri vardır: sabit bir $m$ için birçok $m$-küme fazla yoğundur ve bunların her biri bir kopya verir.

::: theorem thm:esst-supersaturation (Aşırı doygunluk)
$k \ge 2$ olsun, $\mathcal{H}$, $v$ köşeli ve en az bir ayrıtı olan $k$-düzgün bir hiperçizge olsun ve $\varepsilon > 0$ olsun. $\mathcal{H}$'ye ve $\varepsilon$'a bağlı öyle $\delta > 0$ ve $n_0$ vardır ki $n \ge n_0$ köşeli ve en az $(\pi(\mathcal{H}) + \varepsilon) \binom{n}{k}$ ayrıtlı her $k$-düzgün $\mathcal{G}$ hiperçizgesinde $\mathcal{H}$'nin en az $\delta n^v$ kopyası vardır.
:::

::: proof
$\pi = \pi(\mathcal{H})$ yazalım. Limitin tanımı gereğince $\operatorname{ex}(m, \mathcal{H}) \le (\pi + \frac{\varepsilon}{2}) \binom{m}{k}$ olacak biçimde bir $m \ge v$ vardır. Böyle en küçük $m$'yi sabit tutalım; böylece $m$ yalnızca $\mathcal{H}$'ye ve $\varepsilon$'a bağlıdır. $n \ge n_0 = m$ olsun.

*Birçok yoğun küme.* $m$ köşeli bir $M$ kümesine, $\mathcal{G}[M]$'nin yoğunluğu $\pi + \frac{\varepsilon}{2}$'den büyükse *zengin* diyelim ve $\alpha$, $m$-kümeler içinde zengin olanların oranı olsun. Zengin bir kümenin yoğunluğu en çok 1, diğer her kümenin yoğunluğu en çok $\pi + \frac{\varepsilon}{2}$'dir. @eq:esst-mean eşitliğinden şunu elde ederiz:
$$ \pi + \varepsilon \le \alpha \cdot 1 + (1 - \alpha) \left( \pi + \frac{\varepsilon}{2} \right) \le \alpha + \pi + \frac{\varepsilon}{2} . $$
Dolayısıyla $\alpha \ge \frac{\varepsilon}{2}$ olur.

*Birçok kopya.* Zengin bir $M$ kümesinin içinde $\operatorname{ex}(m, \mathcal{H})$'den fazla ayrıt vardır, bu yüzden $\mathcal{G}[M]$, $\mathcal{H}$'nin bir kopyasını içerir. Bir kopyanın $v$ köşesi vardır, bu yüzden kopya, $m$ elemanlı kümelerden tam $\binom{n-v}{m-v}$ tanesinin içinde bulunur. Kopyaların sayısı en az şu kadardır:
$$ \frac{\varepsilon}{2} \cdot \frac{\binom{n}{m}}{\binom{n-v}{m-v}} = \frac{\varepsilon}{2} \cdot \frac{\binom{n}{v}}{\binom{m}{v}} \ge \frac{\varepsilon}{2 \, v^v \binom{m}{v}} \, n^v , $$
çünkü $\binom{n}{m} \binom{m}{v} = \binom{n}{v} \binom{n-v}{m-v}$ olur ve $\binom{n}{v} \ge (n/v)^v$ eşitsizliği $n \ge v$ için geçerlidir. $\delta = \varepsilon / (2 \, v^v \binom{m}{v})$ alalım.
:::

::: example ex:esst-rich (8 köşeli bir çizgede zengin kümeler)
@fig:esst-supersaturation içindeki çizgenin 8 köşesi ve 19 ayrıtı vardır, bu yüzden yoğunluğu $19/28 \approx 0.679$ olur. $\mathcal{H} = K_3$ ve $m = 4$ olsun; burada $\operatorname{ex}(4, K_3) = 4$ olur. 5 ya da 6 ayrıtı olan 4 köşeli bir küme bir üçgen içerir. @eq:esst-mean eşitliğinden, bir 4-kümedeki ortalama ayrıt sayısı $6 \cdot 19/28 \approx 4.07$ olur, bu yüzden bazı 4-kümelerin en az 5 ayrıtı vardır. Şekil bunları sayar.
:::

::: figure fig:esst-supersaturation {fig=d7-esst-supersaturation width=1}
4 köşeli zengin kümeler. (a) 8 köşeli ve 19 ayrıtlı bir çizge: parçaları $\{1, 2, 3, 4\}$ ve $\{5, 6, 7, 8\}$ olan $K_{4,4}$ ile $12$, $23$ ve $56$ ayrıtları. (b) 4 köşeli 70 kümenin her biri için, ayrıt sayısının sütununda bir nokta. Ortalama $57/14 \approx 4.07$ olur. 5 ya da 6 ayrıtı olan 20 küme işaretlenmiştir ve bunların her biri bir üçgen içerir.
:::

İspattaki $\delta$ sayısı küçüktür. Üçgen için @prop:tur-triangle-count çok daha iyidir ve @exr:esst-delta-triangle bu ikisini karşılaştırır. Daha sonra ihtiyaç duyacağımız tek şey $\delta$'nın pozitif olmasıdır.

::: check chk:esst-density
1. 3-düzgün bir $\mathcal{H}$ hiperçizgesi için $\operatorname{ex}(7, \mathcal{H}) = 20$ olsun. $\operatorname{ex}(8, \mathcal{H})$ ve $\pi(\mathcal{H})$ için hangi sınırları elde edersiniz?
2. @thm:esst-supersaturation teoreminin ispatı neden $m \ge v$ olmasını gerektirir?
3. $n$ köşeli bir çizgenin yoğunluğu $\pi(H) + \varepsilon$ olsun. Yalnızca $H$'ye bağlı bir $c$ sabiti için, bu çizgede $H$'nin neden en çok $c \, n^{v(H)}$ kopyası vardır?
:::
