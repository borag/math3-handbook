---
title: "Bir sayı cisminin yerleri"
source: content/T2-algebraic-number-theory/11-p-adic-numbers/07-padl-places.md
source_hash: "1b7821f4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K$, derecesi $n$ olan bir sayı cismi olsun. $K$'nin hangi mutlak değerleri vardır?

## Bir asaldaki tamlama

$\mathfrak{p}$, $K$'nin $p$'nin üstündeki, dallanma indeksi $e$ ve kalan sınıfı derecesi $f$ olan bir asalı olsun. $x \in K^\times$ için $v_{\mathfrak{p}}(x)$, $\mathfrak{p}$'nin $(x)$ idealindeki üssü olsun. Bu bir ayrık değerlemedir ve halkası $\mathcal{O}_K$'nin $\mathfrak{p}$'deki yerelleştirmesidir (A7, @prop:dede-local ve @eq:dede-ideal-valuation). Demek ki
$$ \lvert x \rvert_{\mathfrak{p}} = (\operatorname{N}\mathfrak{p})^{-v_{\mathfrak{p}}(x)} $$ {#eq:padl-prime-value}
$K$ üzerinde Arşimetçi olmayan bir mutlak değerdir. $K_{\mathfrak{p}}$ tamlama olsun; bu, @lem:padl-completion gereğince bir cisimdir. $\mathcal{O}_{\mathfrak{p}}$ de onun kapalı birim yuvarı olsun. $v_{\mathfrak{p}}(\pi) = 1$ olan bir $\pi \in \mathcal{O}_K$'yi sabit tutuyoruz. $\mathbb{Z}_p$ için olduğu gibi, $\mathcal{O}_{\mathfrak{p}}$ halkası, yerel üreteci $\pi$ olan bir ayrık değerleme halkasıdır.

$x \in \mathbb{Q}$ için $v_{\mathfrak{p}}(x) = e\,v_p(x)$ ve $\operatorname{N}\mathfrak{p} = p^f$'dir, dolayısıyla $\lvert x \rvert_{\mathfrak{p}} = \lvert x \rvert_p^{ef}$ olur. Dolayısıyla $\mathbb{Q}$'nun $K_{\mathfrak{p}}$'deki kapanışı $\mathbb{Q}_p$'dir.

::: theorem thm:padl-local-degree (Yerel derece) {lean="none: the local degree as e times f needs the completion at a prime as a field extension of the p-adic numbers, and Mathlib has the adic completion but not this degree"}
$K_{\mathfrak{p}}$ cismi, $\mathbb{Q}_p$'nin derecesi $ef$ olan bir genişlemesidir. $\mathcal{O}_{\mathfrak{p}}$ halkası, rankı $ef$ olan bir serbest $\mathbb{Z}_p$-modüldür ve $\mathbb{Z}_p$'nin $K_{\mathfrak{p}}$'deki tam kapanışıdır.
:::

::: proof
*Kalan sınıfı cismi.* $x \in \mathcal{O}_{\mathfrak{p}}$ olsun. $x - y \in \pi\mathcal{O}_{\mathfrak{p}}$ olan bir $y \in K$ vardır. O zaman $v_{\mathfrak{p}}(y) \geq 0$'dır, dolayısıyla $a, s \in \mathcal{O}_K$ ve $s \notin \mathfrak{p}$ ile $y = a/s$ olur. $\mathfrak{p}$ maksimal olduğundan $st - 1 \in \mathfrak{p}$ olan bir $t \in \mathcal{O}_K$ vardır ve $x - at \in \pi\mathcal{O}_{\mathfrak{p}}$ olur. Demek ki $\mathcal{O}_{\mathfrak{p}}/\pi\mathcal{O}_{\mathfrak{p}} = \mathcal{O}_K/\mathfrak{p}$, $p^f$ elemanlı bir cisimdir. $w_1, \dots, w_f \in \mathcal{O}_K$ onun $\mathbb{F}_p$ üzerinde bir tabanını versin. $0 \leq j < e$ ile $ef$ tane $w_i\pi^j$ çarpımının, $\mathcal{O}_{\mathfrak{p}}$'nin $\mathbb{Z}_p$ üzerinde bir tabanı olduğunu gösteriyoruz.

*Gererler.* Her $x \in \mathcal{O}_{\mathfrak{p}}$, $a_i \in \{0, \dots, p - 1\}$ ve $x' \in \mathcal{O}_{\mathfrak{p}}$ ile $\sum_i a_iw_i + \pi x'$'tür. Aynısını $x'$ ile yapıyor ve $e$ adım boyunca böyle devam ediyoruz. $\pi^e$, $p$ ile bir birimin çarpımı olduğundan $x = y_0 + px_1$ olur; burada $y_0$, çarpımların, katsayıları $\{0, \dots, p - 1\}$ içinde olan bir bileşimidir. Bunu $x_1$ ile yineliyor ve $x = y_0 + py_1 + p^2y_2 + \cdots$ elde ediyoruz. Her çarpımın katsayısı bir $p$-adik açılımdır, dolayısıyla $\mathbb{Z}_p$'dedir.

*Bağımsızdırlar.* $a_{ij} \in \mathbb{Q}_p$, bu $j$ için hepsi birden $0$ olmamak üzere, $s_j = \sum_i a_{ij}w_i$ ve $m = \min_i v_p(a_{ij})$ olsun. $p^{-m}s_j$'nin katsayıları $\mathbb{Z}_p$'dedir ve en az biri $p$'ye bölünmez. Demek ki $p^{-m}s_j$ bir birimdir ve $v_{\mathfrak{p}}(s_j\pi^j) = em + j$ olur. Farklı $j$'ler için bu değerler $e$ modülünde farklıdır. Demek ki böyle terimlerin bir toplamının tam olarak bir en büyük terimi vardır ve @eq:padl-isosceles gereğince toplam $0$ değildir.

*Cisim ve tam kapanış.* Her $x \in K_{\mathfrak{p}}$, bir $k$ için, $p^{-k}$ ile $\mathcal{O}_{\mathfrak{p}}$'nin bir elemanının çarpımıdır. Demek ki çarpımlar $K_{\mathfrak{p}}$'nin $\mathbb{Q}_p$ üzerinde bir tabanıdır. Bu modül sonlu üreteçli olduğundan $\mathcal{O}_{\mathfrak{p}}$'nin elemanları $\mathbb{Z}_p$ üzerinde tamdır. Tersine, $c_i \in \mathbb{Z}_p$ ile $x^k = c_{k - 1}x^{k - 1} + \dots + c_0$ olsun. $\lvert x \rvert_{\mathfrak{p}} > 1$ ise sol taraf sağdaki her terimden büyüktür. Demek ki $\lvert x \rvert_{\mathfrak{p}} \leq 1$'dir.
:::

## $\mathbb{Q}_p$ üzerindeki çarpanlar

Kummer ve Dedekind'in teoremi bir polinomu $p$ modülünde çarpanlarına ayırır ve indeksi bölen asalları dışarıda bırakır. $\mathbb{Q}_p$ üzerinde hiçbir istisna yoktur.

::: theorem thm:padl-factors (Çarpanlar olarak asallar) {lean="none: the proof uses the formula for the local degree, which Mathlib does not have"}
$K = \mathbb{Q}(a)$, $h(x)$, $a$'nın $\mathbb{Q}$ üzerindeki minimal polinomu ve $p$ bir asal sayı olsun. $K$'nin $p$'nin üstündeki her $\mathfrak{p}$ asalı için $h_{\mathfrak{p}}(x)$, $a \in K_{\mathfrak{p}}$'nin $\mathbb{Q}_p$ üzerindeki minimal polinomu olsun. O zaman şu geçerlidir:
$$ h(x) = \prod_{\mathfrak{p} \mid p} h_{\mathfrak{p}}(x) . $$ {#eq:padl-factors}
Çarpanlar farklı ve indirgenemezdir ve $h_{\mathfrak{p}}(x)$'in derecesi $e(\mathfrak{p}/p)f(\mathfrak{p}/p)$'dir.
:::

::: proof
$w_i\pi^j$ tabanı $K = \mathbb{Q}(a)$'nın içindedir. Demek ki $K_{\mathfrak{p}} = \mathbb{Q}_p(a)$'dır ve $h_{\mathfrak{p}}(x)$'in derecesi $ef$'dir. $h(a) = 0$ olduğundan $h_{\mathfrak{p}}(x)$, $h(x)$'i böler.

İki asal için $h_{\mathfrak{p}}(x) = h_{\mathfrak{q}}(x)$ olduğunu varsayın. O zaman $\mathbb{Q}_p$ üzerinde bir $K_{\mathfrak{p}} \to K_{\mathfrak{q}}$ izomorfizması $a$'yı $a$'ya gönderir. $K$ üzerinde birim dönüşümdür ve ikisi de $\mathbb{Z}_p$'nin tam kapanışı olduğundan $\mathcal{O}_{\mathfrak{p}}$'yi $\mathcal{O}_{\mathfrak{q}}$'ya götürür. @prop:dede-crt gereğince $x \equiv 1 \pmod{\mathfrak{p}}$ ve $x \in \mathfrak{q}$ olan bir $x \in \mathcal{O}_K$ vardır. O zaman $1/x$, $\mathcal{O}_{\mathfrak{p}}$'nin içindedir ve $\mathcal{O}_{\mathfrak{q}}$'nun içinde değildir, bu ise bir çelişkidir.

Demek ki $h_{\mathfrak{p}}(x)$'ler $h(x)$'in farklı indirgenemez çarpanlarıdır. @thm:ramk-fundamental gereğince derecelerinin toplamı $\sum ef = n$'dir ve bu, $h(x)$'in derecesidir.
:::

::: example ex:padl-factors (İki kübik cisim)
- $h(x) = x^3 - 2$ ve $p = 5$ olsun. $5$ modülünde $3$ sayısı bir köktür ve $h'(3) = 27$ bir birimdir. Demek ki, basamakları $3, 0, 2, 2, \dots$ olan bir $\xi \in \mathbb{Z}_5$ kökü vardır ve $h(x) = (x - \xi)(x^2 + \xi x + \xi^2)$'dir. İkinci çarpanın diskriminantı $-3\xi^2$'dir ve $-3 \equiv 2$, $5$ modülünde bir kare değildir. Demek ki, @ex:ramk-cbrt2 örneğinde $5$'in üstündeki asallar için olduğu gibi, dereceler $1$ ve $2$'dir.
- $2$'nin tam parçalandığı Dedekind cisminde $h(x) = x^3 - x^2 - 2x - 8$'dir ve her üreteç için indeks çift sayıdır (@prop:ramk-no-power-basis). $2$ modülünde $h(x) \equiv x^2(x + 1)$'dir ve bu, asalları göstermez. $a = 4, 6, 7$ için $\lvert h(a) \rvert_2 < \lvert h'(a) \rvert_2^2$'dir. Demek ki @thm:padl-hensel $\mathbb{Z}_2$'de, $32$ modülünde $20, 22, 23$'e denk olan üç kök verir.
:::

## Bütün yerler

Bir $\sigma \colon K \to \mathbb{C}$ gömmesi $\lvert \sigma(x) \rvert$ mutlak değerini verir ve eşlenik gömme de aynısını verir. Çarpım formülü için, gerçek bir $\sigma$ için $\lvert x \rvert_\sigma = \lvert \sigma(x) \rvert$ ve karmaşık bir $\sigma$ için $\lvert x \rvert_\sigma = \lvert \sigma(x) \rvert^2$ koyuyoruz. Kare bir mutlak değer değildir (@pit:padl-square), ama iki eşlenik gömmeyi de sayar.

::: theorem thm:padl-places ($K$'nin yerleri ve çarpım formülü) {lean="none: this library has the product formula, but not the list of all places"}
1. $K$ üzerindeki aşikâr olmayan her mutlak değer, tek bir $\mathfrak{p}$ asalı için $\lvert x \rvert_{\mathfrak{p}}$'ye ya da eşlenik olma farkıyla biricik olan tek bir $\sigma$ gömmesi için $\lvert \sigma(x) \rvert$'e denktir.
2. $x \in K^\times$ olsun. O zaman sonlu sayıda yer dışında bütün $v$ yerleri için $\lvert x \rvert_v = 1$ ve $\prod_v \lvert x \rvert_v = 1$'dir. Burada $v$, asalları ve eşlenik olma farkıyla gömmeleri dolaşır.
:::

::: proof
1. *Arşimetçi olmayan durum.* $\lVert x \rVert$ mutlak değer olsun. @thm:padl-local-degree teoremindeki tam kapanış için olduğu gibi, $x \in \mathcal{O}_K$ için $\lVert x \rVert \leq 1$'dir. Demek ki $\mathfrak{p} = \{x \in \mathcal{O}_K : \lVert x \rVert < 1\}$ bir asal idealdir. Mutlak değer aşikâr olmadığından $0$ değildir. $v_{\mathfrak{p}}(x) = 0$ ise $a, s \in \mathcal{O}_K \setminus \mathfrak{p}$ ile $x = a/s$ ve $\lVert x \rVert = 1$ olur. Demek ki bütün $x \in K^\times$ için $\lVert x \rVert = \lVert \pi \rVert^{v_{\mathfrak{p}}(x)}$'tir, yani $\lvert x \rvert_{\mathfrak{p}}$'nin bir kuvvetidir. Mutlak değer $\mathfrak{p}$'yi belirler.

    *Arşimetçi durum.* @prop:padl-nonarchimedean gereğince bir $m$ tam sayısı için $\lVert m \rVert > 1$'dir. Demek ki @thm:padl-ostrowski gereğince $\mathbb{Q}$ üzerinde $\lVert x \rVert = \lvert x \rvert_\infty^s$ olur. $K$'nin tamlaması, $\mathbb{Q}$'nun $\mathbb{R}$ kapanışını içerir. $K = \mathbb{Q}(a)$ olsun. $\mathbb{R}(a)$ cismi $\mathbb{R}$ üzerinde cebirseldir, dolayısıyla onu $\mathbb{R}$ ya da $\mathbb{C}$ ile özdeşleştirebiliriz ve bu, $K$'nin bir $\sigma$ gömmesini verir. $z \in \mathbb{R}(a)$ için $\lvert z \rvert = 1$ olsun. Her kuvvet, $\lvert u \rvert, \lvert v \rvert \leq 1$ ile $z^k = u + iv$'dir ve $\lVert i \rVert = 1$'dir. Demek ki bütün $k \in \mathbb{Z}$ için $\lVert z \rVert^k \leq 2$'dir ve $\lVert z \rVert = 1$ olur. Genel bir $z \neq 0$, $\lvert z \rvert$ ile böyle bir sayının çarpımıdır. Dolayısıyla $K$ üzerinde $\lVert x \rVert = \lvert \sigma(x) \rvert^s$ olur.

    *Biriciklik.* Bütün $x \in K$ için $\lvert \sigma(x) \rvert = \lvert \tau(x) \rvert^s$ olsun. $x = 2$ ile $s = 1$ elde ederiz. $\lvert \sigma(a + 1) \rvert^2$ ile $\lvert \tau(a + 1) \rvert^2$'yi karşılaştırıyor ve $\sigma(a)$ ile $\tau(a)$'nın gerçek kısımlarının aynı olduğunu görüyoruz. Demek ki eşit ya da eşleniktirler.
2. $K^\times$'in her elemanı böyle elemanların bir oranı olduğundan $x \in \mathcal{O}_K$ almak yeterlidir. Yalnızca $(x)$'i bölen asallar için $\lvert x \rvert_{\mathfrak{p}} \neq 1$'dir. İdeallerin normu çarpımsaldır (@thm:idfn-norm-multiplicative). Demek ki bütün asallar üzerinden çarpım $1/\operatorname{N}(x\mathcal{O}_K)$'dir ve @prop:idfn-norm-principal gereğince bu, $1/\lvert \operatorname{N}(x) \rvert$'dir. @prop:nrmd-embeddings gereğince gömmeler üzerinden çarpım $\lvert \operatorname{N}(x) \rvert$'dir.
:::

Demek ki $K$'nin yerleri $\mathbb{Q}$'nun yerlerinin üstündedir ve bunların her birinin üstünde yerel derecelerin toplamı $n$'dir (@fig:padl-places). $\infty$ için bu, $r_1$ gerçek gömme ve $r_2$ karmaşık gömme çiftiyle $r_1 + 2r_2 = n$'dir.

::: figure fig:padl-places {fig=t2-padl-places width=0.95}
$\mathbb{Q}$'nun $2, 3, 5, 7, 31, \infty$ yerlerinin üstünde $\mathbb{Q}(\sqrt[3]2)$'nin yerleri. Her kutunun genişliği yerel derecedir, dolayısıyla bütün sütunların genişliği $3$'tür.
:::

::: check chk:padl-places
1. $K = \mathbb{Q}(i)$ ve $x = 2 + i$ olsun. $\lvert x \rvert_v \neq 1$ olan bütün yerleri bulun ve çarpım formülünü kontrol edin.
2. $x^2 + 1$'in $\mathbb{Q}_2$, $\mathbb{Q}_3$, $\mathbb{Q}_5$ üzerinde kaç çarpanı vardır?
3. $x^4 + 1$'in $\mathbb{Q}_3$ ve $\mathbb{Q}_{17}$ üzerindeki indirgenemez çarpanlarının dereceleri nelerdir?
:::
