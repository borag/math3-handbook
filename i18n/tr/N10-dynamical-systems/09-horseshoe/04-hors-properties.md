---
title: Hiperbolik kümelerin özellikleri
source: content/N10-dynamical-systems/09-horseshoe/04-hors-properties.md
source_hash: "23dce9fd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hiperbolik bir sabit noktanın yerel kararlı ve yerel kararsız manifoldu vardır (@thm:stm-unstable-manifold). Hiperbolik bir kümenin her noktasında bunlar vardır ve at nalında bir ızgaranın doğruları gibi birbirine oturur. Bu kısım genel sonucu belirtir, onu at nalı için hesaplar ve bir at nalındaki yakın yörüngelerin birbirinden ayrıldığını ispatlar.

## Yerel kararlı ve kararsız manifoldlar

$\varepsilon > 0$ ve bir $p$ noktası için *yerel kararlı küme* ve *yerel kararsız küme* şunlardır:
$$ \begin{gathered} W^s_\varepsilon(p) = \{ q : d(f^n(q), f^n(p)) \le \varepsilon \text{ şu değerlerin her biri için: } n \ge 0 \} , \\ W^u_\varepsilon(p) = \{ q : d(f^{-n}(q), f^{-n}(p)) \le \varepsilon \text{ şu değerlerin her biri için: } n \ge 0 \} . \end{gathered} $$ {#eq:hors-local-sets}

::: proposition prop:hors-local-manifolds (Hiperbolik bir kümenin yerel manifoldları)
$\Lambda$, $C^1$ sınıfından bir $f$ difeomorfizmasının hiperbolik kümesi olsun. Öyle bir $\varepsilon > 0$ vardır ki her $p \in \Lambda$ için $W^s_\varepsilon(p)$ kümesi $p$ noktasından geçen, $E^s_p$'ye teğet, $C^1$ sınıfından gömülü bir disktir ve bu diskteki her $q$ için $d(f^n(q), f^n(p)) \to 0$ üstel olarak gerçekleşir. Aynısı $W^u_\varepsilon(p)$ için, $E^u_p$ ve $f^{-1}$ ile geçerlidir. Diskler $p$'ye sürekli olarak bağlıdır.
:::

Bu sonuç ispatsız belirtilmiştir; bkz. [@katok1995, Bölüm 6]. Hiperbolik bir sabit nokta için bu sonuç @thm:stm-unstable-manifold ile verilen teoremdir. Bir küme için ispat, Bölüm 3'teki grafik dönüşümünü $p$'nin yörüngesi boyunca çalıştırır ve her noktada farklı bir ayrışım kullanır. $p$'ye sürekli bağlılık, @thm:hors-hyperbolic içindeki ayrışımın sürekliliğinden gelir.

## Yerel çarpım yapısı

::: definition def:hors-local-product (Yerel çarpım yapısı)
Şu koşulu sağlayan $\delta, \varepsilon > 0$ sayıları varsa hiperbolik $\Lambda$ kümesinin bir **yerel çarpım yapısı** (local product structure) vardır denir: $d(p, q) < \delta$ olan her $p, q \in \Lambda$ için $W^s_\varepsilon(p) \cap W^u_\varepsilon(q)$ kümesi $[p, q]$ ile gösterilen tek bir noktadır ve bu nokta $\Lambda$ içindedir.
:::

$[p, q]$ noktasının geleceği $p$'ninki, geçmişi $q$'nunkidir: ileri yörüngesi $p$'ninkini, geri yörüngesi $q$'nunkini izler. At nalı için bunların hepsi açıkça yazılabilir. Maksimum normunu kullanın. $f$ yalnızca $S$ üzerinde tanımlı olduğundan, @eq:hors-local-sets kümelerini, yörüngeleri izlendikleri sürece $S$ içinde kalan noktalar arasında alın.

::: example ex:hors-local-product (At nalının çarpım yapısı)
$0 < \varepsilon < \frac13$ ve $p = (x_p, y_p) \in \Lambda$ olsun. İleri yörüngesi $S$ içinde kalan bir $q = (x_q, y_q)$ noktası için @prop:hors-product-cantor gereğince $x_q \in C$ olur. $x_q \ne x_p$ ise $T^n(x_q)$ ve $T^n(x_p)$ birinci koordinatları $[0, 1]$ aralığının aynı üçte birinde bulundukları sürece, aralarındaki uzaklık her adımda $3$ katına çıkar. Sonra farklı üçte birlerde bulunurlar ve aralarındaki uzaklık en az $\frac13$ olur. Demek ki $q \in W^s_\varepsilon(p)$ olması $x_q = x_p$ olmasını gerektirir. Tersine, $x_q = x_p$ ise iki nokta her zaman aynı şeritlerde bulunur ve ikinci koordinatların uzaklığı her adımda üçte birine iner. Dolayısıyla
$$ W^s_\varepsilon(p) = \{ x_p \} \times \big( [y_p - \varepsilon, y_p + \varepsilon] \cap [0, 1] \big) , \qquad W^u_\varepsilon(q) = \big( [x_q - \varepsilon, x_q + \varepsilon] \cap [0, 1] \big) \times \{ y_q \} , $$
ikincisi aynı argümanın $f^{-1}$ ile uygulanmasından çıkar. $\lVert p - q \rVert \le \varepsilon$ ise iki doğru parçası tek bir noktada kesişir:
$$ [p, q] = (x_p, y_q) \in C \times C = \Lambda . $$
Böylece $\Lambda$ kümesinin $\delta = \varepsilon$ ile bir yerel çarpım yapısı vardır. Kodlarda, @thm:hors-horseshoe-conjugacy gereğince $[p, q]$ noktasının kodu $\ldots q_{-2} q_{-1} . p_0 p_1 \ldots$ olur: $q$'nun geçmişi $p$'nin geleceğine eklenmiştir.
:::

Bir dizinin geçmişini başka bir dizinin geleceğine eklemek $\Sigma_2^{\mathbb{Z}}$ içinde her zaman mümkündür ve at nalının bu yapıya sahip olmasının nedeni budur. Her hiperbolik kümenin bu yapıya sahip olduğu doğru değildir. Hiperbolik bir sabit nokta ile transversal bir homoklinik noktanın yörüngesi birlikte hiperbolik bir küme oluşturur. Ama sabit nokta yakınında, yörüngenin uygun iki noktasının köşeli ayracı kümede olmayan yeni bir homoklinik noktadır. Yerel çarpım yapısı olan hiperbolik kümeler, tam olarak kendilerinin bir komşuluğundaki en büyük değişmez küme olan hiperbolik kümelerdir [@katok1995].

## Ekspansiflik

Bir at nalının noktaları birbirini sonsuza kadar gölgeleyemez: iki farklı yörünge, gelecekte ya da geçmişte, sabit bir miktar kadar birbirinden ayrılır. Bu ekspansifliktir (@def:sst-expansive). Bölüm 4, bunu kedi dönüşümü için $\frac14$ sabitiyle ispatlamıştı (@prop:sst-expansive).

::: proposition prop:hors-expansive (At nalları ekspansiftir)
1. $g$, kompakt bir $X$ metrik uzayının, $\Sigma_N^{\mathbb{Z}}$ üzerindeki iki yönlü kaydırmaya eşlenik bir homeomorfizması olsun. O zaman $g$ ekspansiftir.
2. $\Lambda$ üzerindeki $f$ at nalı, maksimum normunda $c < \frac13$ olan her sabit için ekspansiftir.
:::

::: proof
1. $\Sigma_N^{\mathbb{Z}}$ içinde $s \ne t$ dizileri $i$ yerinde farklıysa $\sigma^i(s)$ ve $\sigma^i(t)$ dizileri $0$ yerinde farklıdır, dolayısıyla $d(\sigma^i(s), \sigma^i(t)) \ge 1$ olur. $h \colon X \to \Sigma_N^{\mathbb{Z}}$ bir eşleniklik olsun, yani $h \circ g = \sigma \circ h$. $X$ kompakt olduğundan $h$ düzgün süreklidir ve $d(x, y) \le c$ olduğunda her zaman $d(h(x), h(y)) < 1$ olacak şekilde bir $c > 0$ vardır. Her $n \in \mathbb{Z}$ için $d(g^n(x), g^n(y)) \le c$ ise her $n$ için $d(\sigma^n(h(x)), \sigma^n(h(y))) < 1$ olur, dolayısıyla $h(x) = h(y)$ ve $x = y$ bulunur.
2. $\Lambda$ içinde $p \ne q$ olsun. $x_p \ne x_q$ ise @ex:hors-local-product örneğindeki argüman, $\lVert f^n(p) - f^n(q) \rVert \ge \frac13$ olan bir $n \ge 0$ bulur. $y_p \ne y_q$ ise aynı argüman $f^{-1}$ ile $n \le 0$ olan bir $n$ bulur.
:::

Önermenin 1. maddesi bir sabit verir, 2. maddesi ise iyi bir sabit bulur. Her hiperbolik küme ekspansiftir. İspat benzer bir argümanla, koordinatların yerine @prop:hors-local-manifolds önermesindeki yerel manifoldları kullanır [@katok1995, Bölüm 6]. Sabit, yerel manifoldların $\varepsilon$ değerine yakındır. Gelecekte $\varepsilon$ içinde kalan iki yörünge aynı yerel kararlı manifold üzerinde bulunur. Geçmişte de böyleyse aynı yerel kararsız manifold üzerinde bulunurlar. İki disk yalnızca bir noktada kesişir.

Hiperbolik kümelerin son özelliği kalıcı olmalarıdır. $g$, $f$'ye $C^1$ anlamında yakınsa, $g$'nin $\Lambda$ yakınında hiperbolik bir kümesi vardır ve $g$ bu küme üzerinde $f$'nin $\Lambda$ üzerindeki hâline eşleniktir [@katok1995, Bölüm 18]. Kısım 9.5 bunu Hénon dönüşümünün at nalı için ispatlar. Orada bunun maliyeti, at nalının var olmasından fazla değildir.

::: check chk:hors-properties
1. $\Lambda$ içinde $p = (0, 0)$ ve $q = (\frac{1}{27}, \frac{2}{27})$ olsun. $[p, q]$ ve $[q, p]$ noktalarını bulun ve ikisinin de $\Lambda$ içinde olduğunu kontrol edin.
2. $\Lambda$ içindeki $p$ ve $q$ noktalarının kodları $-5, \ldots, 5$ yerlerinde aynıdır ve $6$ yerinde farklı sembollere sahiptir. $\lVert p - q \rVert$ için bir sınır bulun ve $\lVert f^6(p) - f^6(q) \rVert \ge \frac13$ olduğunu gösterin.
3. $h$ birim dönüşüm olmak üzere, @prop:hors-expansive önermesinin 1. maddesinin ispatı kaydırmanın kendisi için hangi sabitleri verir?
:::
