---
title: "Tamlama"
source: content/A7-commutative-algebra/08-completion-artin-rees/03-acmp-completion.md
source_hash: "71e71ce7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$M/I^nM$ bölüm modülü, $M$'nin bir elemanını $I^nM$ içindeki bir hata farkıyla kaydeder. Bölüm modülleri, doğal örten dönüşümlerle bir $\cdots \to M/I^3M \to M/I^2M \to M/IM$ kulesi oluşturur (@fig:acmp-inverse-limit). Bu, A5, @def:igal-inverse-limit anlamında, modüllerin ya da halkaların bir ters sistemidir.

::: definition def:acmp-completion ($I$-adik tamlama)
Bir $A$-modülü $M$'nin **$I$-adik tamlama**sı ($I$-adic completion) şu ters limittir:
$$ \hat{M} = \varprojlim M/I^nM = \Big\{ (x_n)_{n \ge 1} : x_n \in M/I^nM , \; x_{n+1} \mapsto x_n \text{, şu değerlerin her biri için: } n \Big\} . $$
$M = A$ için bu, işlemleri her bileşende yapılan bir $\hat{A}$ halkasıdır ve $\hat{M}$, $(a_n)(x_n) = (a_nx_n)$ ile bir $\hat{A}$-modülüdür.
:::

::: lean def:acmp-completion
:::

::: figure fig:acmp-inverse-limit {fig=a7-acmp-inverse-limit width=0.7}
$A/I^n$ halkalarının, aralarındaki doğal örten dönüşümlerle kulesi ve en üstte $\hat{A}$ tamlaması. $\hat{A}$'nın bir elemanı her katta tek bir elemana gider ve bu elemanlar uyumludur.
:::

$M \to \hat{M}$ doğal dönüşümü $x$'i, sınıflarının dizisine gönderir. Çekirdeği şudur:
$$ \ker(M \to \hat{M}) = \bigcap_{n \ge 1} I^nM , $$ {#eq:acmp-kernel}
dolayısıyla dönüşüm ancak ve ancak $M$'nin $I$-adik topolojisi Hausdorff ise birebirdir. $\hat{M} \to M/I^nM$ izdüşümü örtendir, çünkü $M$ zaten $M/I^nM$ üzerine gider. $\hat{M}$'nin bir elemanı, $M$'nin elemanlarından oluşan ve $m_{n+1} - m_n \in I^nM$ olan bir $m_1, m_2, \dots$ dizisiyle verilir; böyle iki dizi, her $n$ için $m_n - m'_n \in I^nM$ olduğunda aynı elemanı verir. Özel olarak $y_n \in I^nM$ olan bir $\sum_{n \ge 0} y_n$ sonsuz toplamı, $\hat{M}$'nin bir elemanını tanımlar.

İki uç durum yararlıdır. Bir $n$ için $I^n = 0$ ise kule oradan sonra sabittir ve $\hat{M} = M$ olur. $I = A$ ise her bölüm modülü $0$'dır ve $\hat{M} = 0$ olur.

::: lemma lem:acmp-compare (Başka bir filtrasyonla tamlama)
$(M_n)$, $M$'nin, her $n$ için $I^nM \subseteq M_n$ ve $M_{n+c} \subseteq I^nM$ olan bir $c \ge 0$'ın var olduğu bir filtrasyonu olsun. O zaman $\hat{M} \to \varprojlim M/M_n$ doğal dönüşümü bir izomorfizmadır.
:::

::: proof
$I^nM \subseteq M_n$ kapsamaları $(x_n) \mapsto (x_n \bmod M_n)$ dönüşümünü verir. Öteki yönde $M_{n+c} \subseteq I^nM$, $M/M_{n+c} \to M/I^nM$ dönüşümlerini verir. Bunlar $(y_n)$'yi, bileşenleri $y_{n+c} \bmod I^nM$ olan diziye gönderir. Bileşenleri uyumlu olduğundan iki bileşke de bir diziyi kendisine gönderir.
:::

::: lean lem:acmp-compare
:::

@prop:acmp-same-topology önermesinin ispatı gereğince her kararlı $I$-filtrasyonu bu koşulu sağlar.

## Kuvvet serileri ve $p$-adik tam sayılar

::: proposition prop:acmp-power-series (Bir tamlama olarak kuvvet serileri)
Her $A$ halkası için $A[x_1, \dots, x_n]$'nin $(x_1, \dots, x_n)$'deki tamlaması, formal kuvvet serilerinin $A[[x_1, \dots, x_n]]$ halkasıdır.
:::

::: proof
$\mathfrak{a} = (x_1, \dots, x_n)$ olsun. $\mathfrak{a}^m$ ideali, terimlerinin hepsinin derecesi en az $m$ olan polinomlardan oluşur. Demek ki $\mathfrak{a}^m$ modülündeki her sınıfın, derecesi $m$'den küçük olan tek bir temsilcisi vardır. Uyumlu bir dizi, dereceleri $m$'den küçük olan $s_m$ polinomlarının bir dizisidir; burada $s_m$, derecesi $m$ olan terimleri atılmış $s_{m+1}$'dir. Bu, terimlerin tek bir formal toplamıyla, yani kesilmişleri $s_m$ olan bir $f$ kuvvet serisiyle aynı şeydir (@fig:acmp-power-series). Bir toplamın ya da çarpımın derecesi $m$'den küçük olan terimleri yalnızca çarpanların böyle terimlerine bağlıdır, dolayısıyla işlemler uyuşur.
:::

::: lean prop:acmp-power-series
:::

::: figure fig:acmp-power-series {fig=a7-acmp-power-series width=0.75}
$k[[x]]$ içindeki $1/(1 - x) = 1 + x + x^2 + \cdots$ kuvvet serisi. Kesilmişleri, kulenin her $k[x]/(x^n)$ katında tek bir noktadır. Her ok en yüksek terimi siler.
:::

Bir kuvvet serisiyle sabit bir dereceye kadar hesap yaparız. $f = f_0 + f_1x + \cdots$'in tersi, ancak ve ancak $f_0$ tersinir ise vardır. Katsayıları $f g = 1$'den, birbiri ardınca gelir.

::: algorithm alg:acmp-power-series (Kesilmiş bir kuvvet serisinin tersi)
Girdi: bir $p$ asalı, bir $m \ge 1$ tam sayısı ve $\mathbb{F}_p$ cismi üzerinde, $f_0 \neq 0$ olan, $x^m$ modülünde $f$. Çıktı: $fg = 1$ olan, $x^m$ modülünde $g$.

1. $g_0 = f_0^{-1}$ koyun.
2. $n = 1, \dots, m - 1$ için $g_n = -g_0(f_1g_{n-1} + f_2g_{n-2} + \dots + f_ng_0)$ koyun.
:::

```go file=examples/A7/completion/completion.go region=power-series
g[0] = inv
for n := 1; n < len(f); n++ {
    var s int64 // the coefficient of x^n in f*g without the term f_0*g_n
    for i := 1; i <= n; i++ {
        s = (s + f[i]*g[n-i]) % p
    }
    g[n] = (p - s) % p * inv % p // so that the coefficient of x^n in f*g is 0
}
```

$\mathbb{Z}$ ve $I = (p)$ için tamlama, A5'teki tanımı gereğince, $p$-adik tam sayıların $\mathbb{Z}_p$ halkasıdır. Her $x_n \in \mathbb{Z}/p^n$'nin, basamakları $0 \le c_j < p$ olan tek bir $c_0 + c_1p + \dots + c_{n-1}p^{n-1}$ temsilcisi vardır ve $x_{n+1}$, $x_n$'nin basamaklarını korur. Demek ki bir $p$-adik tam sayı bir basamak dizisidir ve $c_0 + c_1p + c_2p^2 + \cdots$ olarak yazılır. $p$ ile aralarında asal bir $b$ tam sayısı her $p^n$ modülünde tersinirdir, dolayısıyla $\mathbb{Z}_p$, $\mathbb{Z}_{(p)}$ yerelleştirmesini, yani $p \nmid b$ olan $a/b$ kesirlerini içerir.

::: algorithm alg:acmp-digits (Bir kesrin $p$-adik basamakları)
Girdi: bir $p$ asalı, $p \nmid b$ olan $a$ ve $b$ tam sayıları ve $n \ge 0$. Çıktı: $a/b$'nin $\mathbb{Z}_p$ içindeki ilk $n$ basamağı. Şunları $n$ kez yineleyin:

1. $0 \le c < p$ ve $bc \equiv a \pmod p$ olan $c$ basamağını çıktı olarak verin.
2. $a$'nın yerine $(a - bc)/p$ koyun.
:::

Adım doğrudur, çünkü $a' = (a - bc)/p$ ile $a/b = c + p\,a'/b$ olur. $\mathbb{Z}_5$ içinde $1/3$ için $a$'nın değerleri $1, -1, -2, -1, -2, \dots$, basamaklar ise $2, 3, 1, 3, 1, \dots$'dir. Bir kesrin basamakları bir noktadan sonra periyodiktir: $|a'| \le \max(|a|, |b|)$ olduğundan $a$ sayısı yalnızca sonlu sayıda değer alır. Tersine, bir noktadan sonra periyodik olan basamaklar bir kesir verir. Değeri $u$ olan, $l$ basamaklı bir blok yinelenirse toplamı $u(1 + p^l + p^{2l} + \cdots) = u/(1 - p^l)$ olur ve ondan önceki basamaklar yalnızca bir tam sayı ile bir $p^j$ çarpanı ekler. $\mathbb{Z}_5$ içinde $-1$'in bir karekökü rasyonel değildir, dolayısıyla $2, 1, 2, 1, 3, 4, \dots$ basamakları hiçbir zaman periyodik hâle gelmez.

## Tamlama tamdır

::: definition def:acmp-complete-local (Tam yerel halka)
Bir $A$-modülü $M$'ye, $M \to \hat{M}$ bir izomorfizma olduğunda $I$-adik tam denir. Maksimal ideali $\mathfrak{m}$ olan ve $\mathfrak{m}$-adik tam olan bir $A$ yerel halkasına **tam yerel halka** (complete local ring) denir.
:::

::: lean def:acmp-complete-local
:::

Demek ki tam bir modül Hausdorff'tur ve $y_n \in I^nM$ olan her $\sum y_n$ toplamının $M$ içinde tek bir değeri vardır. $\hat{M}$'nin kendisi tam mıdır? Topolojisi $I^n\hat{M}$ alt modülleriyle verilir. Bunları $\hat{M} \to M/I^nM$ dönüşümlerinin çekirdekleriyle karşılaştırmalıyız ve burada idealin sonlu üreteçli olması gerekir.

::: proposition prop:acmp-complete (Tamlama tamdır)
$I$, $A$'nın sonlu üreteçli bir ideali, $M$ ise herhangi bir $A$-modülü olsun. Her $n \ge 1$ için $\hat{M} \to M/I^nM$'nin çekirdeği $I^n\hat{M}$'dir, dolayısıyla
$$ \hat{M}/I^n\hat{M} \cong M/I^nM . $$ {#eq:acmp-same-quotients}
$\hat{M}$ modülü $I$-adik tamdır. $\hat{A}$ halkası $I\hat{A}$-adik tamdır.
:::

::: proof
$I^n\hat{M}$'nin $M/I^nM$ içindeki görüntüsü $0$'dır. Tersine, $\xi$ çekirdeğin içinde olsun ve $m_{j+1} - m_j \in I^jM$ olan $m_1, m_2, \dots$ ile verilsin. $m_n = 0$ alabiliriz. $I^n = (b_1, \dots, b_s)$ olsun. $j \ge n$ için $I^jM = I^nI^{j-n}M$'dir, dolayısıyla
$$ m_{j+1} - m_j = \sum_{i=1}^{s} b_i\, y_{ij} \qquad \text{burada } y_{ij} \in I^{j-n}M . $$
$\eta_i = \sum_{j \ge n} y_{ij}$ toplamı $\hat{M}$'nin bir elemanını tanımlar. O zaman $\sum_i b_i\eta_i$ ile $\xi$ her $M/I^mM$ içinde uyuşur, çünkü ikisi de büyük $l$ için $\sum_{n \le j < l} (m_{j+1} - m_j) = m_l$'nin sınıfıdır. Demek ki $\xi = \sum_i b_i\eta_i \in I^n\hat{M}$ olur.

@eq:acmp-same-quotients gereğince $M$'nin ve $\hat{M}$'nin kuleleri aynıdır ve $\hat{M}$, kendi kulesinin limitine izomorf olarak gider. $\hat{A}$ için $I^n\hat{A} = (I\hat{A})^n$ olduğuna dikkat edin.
:::

::: lean prop:acmp-complete
:::

Bir Noether halkasında her ideal sonlu üreteçlidir, dolayısıyla orada önerme her zaman uygulanır. Sonlu üreteçli olmayan bir ideal için $\hat{M}$ tam olmayabilir. Bunu burada ispatlamıyoruz.

::: proposition prop:acmp-local (Bir maksimal idealde tamlama)
$\mathfrak{m}$, bir $A$ halkasının bir maksimal ideali, $\hat{A}$ ise $\mathfrak{m}$-adik tamlama olsun.

1. $\hat{A}$ halkası yereldir. Maksimal ideali $\hat{A} \to A/\mathfrak{m}$'nin çekirdeğidir, kalan sınıfı cismi ise $A/\mathfrak{m}$'dir.
2. $\mathfrak{m}$ sonlu üreteçli ise maksimal ideal $\mathfrak{m}\hat{A}$'dır ve $\hat{A}$ bir tam yerel halkadır.
:::

::: proof
$\mathfrak{n}$, $\hat{A} \to A/\mathfrak{m}$ örten dönüşümünün çekirdeği olsun. Bu bir has idealdir ve $\hat{A}/\mathfrak{n} \cong A/\mathfrak{m}$ olur. $a = (a_n)$, $\mathfrak{n}$'nin dışında bir eleman olsun. $A/\mathfrak{m}^n$'nin biricik asal ideali $\mathfrak{m}/\mathfrak{m}^n$'dir ve $a_n$ onun içinde değildir. Demek ki $a_n$, tersi $b_n$ olan tersinir bir elemandır. Tersler biriciktir, dolayısıyla $b_n$'ler uyumludur ve $(b_n)$, $a$'nın tersidir. O hâlde $\mathfrak{n}$'nin dışındaki her eleman tersinirdir ve $\hat{A}$, maksimal ideali $\mathfrak{n}$ olan bir yerel halkadır (A6, @prop:flen-local-ideal). 2. madde, $\mathfrak{n} = \mathfrak{m}\hat{A}$ ideali için $n = 1$ ile, @prop:acmp-complete önermesidir.
:::

::: lean prop:acmp-local
:::

Demek ki $\mathbb{Z}_p$, maksimal ideali $(p)$ ve kalan sınıfı cismi $\mathbb{F}_p$ olan bir tam yerel halkadır, $k[[x_1, \dots, x_n]]$ ise kalan sınıfı cismi $k$ olan bir tam yerel halkadır. Herhangi bir $\mathfrak{m}$ maksimal ideali için $A \to A_{\mathfrak{m}}$ yerelleştirmesi $A/\mathfrak{m}^n \cong A_{\mathfrak{m}}/\mathfrak{m}^nA_{\mathfrak{m}}$ izomorfizmalarını verir, çünkü $A/\mathfrak{m}^n$ zaten yereldir. Demek ki $A$ ile $A_{\mathfrak{m}}$'nin tamlaması aynıdır.

::: check chk:acmp-completion
1. $\mathbb{Z}_5$ içinde $1/3$'ün dizisinin ilk üç bileşenini verin ve bunları kontrol edin.
2. $\mathbb{F}_3[[x]]$ içinde $1 + 2x + x^2$'nin tersini $x^4$ modülünde bulun.
3. $k[x]$'in $I = (x^2)$'deki ve $I = (1)$'deki tamlamasını bulun.
:::
