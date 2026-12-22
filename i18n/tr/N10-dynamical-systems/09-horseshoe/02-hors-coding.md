---
title: At nalının kodlanması
source: content/N10-dynamical-systems/09-horseshoe/02-hors-coding.md
source_hash: "fa188063"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\Lambda$ kümesinin her noktası $V_0$ ve $V_1$ şeritlerini zamanda ileri ve geri bir sırayla ziyaret eder. Bu kısım, ziyaretlerin sırasının, yani sıfırlardan ve birlerden oluşan iki yönlü bir dizinin, noktayı adlandırdığını ve $f$ dönüşümünün bu adlar üzerinde kaydırma olarak etki ettiğini gösterir.

## Güzergâhlar

::: definition def:hors-itinerary (Bir noktanın kodu)
$p \in \Lambda$ noktasının *kodu*, her $k \in \mathbb{Z}$ için $f^k(p) \in V_{s_k}$ olacak biçimde $\Sigma_2^{\mathbb{Z}}$ içindeki $h(p) = (s_k)_{k \in \mathbb{Z}}$ dizisidir.
:::

Kod iyi tanımlıdır, çünkü $f$ dönüşümü $\Lambda$ üzerinde birebirdir, $\Lambda$ kümesinin her noktası $V_0 \cup V_1$ içindedir ve $V_0$ ile $V_1$ ayrıktır. Kodun iki yarısı iki koordinattan gelir. $t \in C$ için $t \le \frac13$ iken $\tau(t) = 0$, $t \ge \frac23$ iken $\tau(t) = 1$ deyin ve $\tau(t)\,\tau(T(t))\,\tau(T^2(t)) \ldots$ dizisine $t$'nin $T$-güzergâhı deyin.

::: lemma lem:hors-tent-itinerary (Çadır dönüşümünün güzergâhları)
Sıfır ve birlerden oluşan her $w_0 \ldots w_{n-1}$ kelimesi için, $T$-güzergâhı $w_0 \ldots w_{n-1}$ ile başlayan $t \in C$ noktaları $C \cap I$ kümesini oluşturur. Burada $I$, $C_n$ kümesinin $2^n$ aralığından biridir. Farklı kelimeler farklı aralıklar verir. $t \in C$ noktasını $T$-güzergâhına gönderen dönüşüm, $C$ kümesinden $\Sigma_2$ üzerine bir homeomorfizmadır.
:::

::: proof
$n$ üzerinden tümevarım yapalım. $n = 0$ için iddia açıktır. Güzergâhı $w_0 w_1 \ldots w_n$ olan $C$ noktaları, $[0, 1]$ aralığının $J_0 = [0, \frac13]$ ve $J_1 = [\frac23, 1]$ üçte birlerinden $J_{w_0}$ içinde yer alan ve $T(t)$ noktasının güzergâhı $w_1 \ldots w_n$ olan $t$ noktalarıdır. Tümevarım varsayımına göre, $C_n$ kümesinin bir $I'$ aralığı için $T(t) \in C \cap I'$ olur. $T$ dönüşümünün $J_{w_0}$ üzerindeki kolu $[0, 1]$ üzerine afin bir birebir örten dönüşümdür. Bu dönüşüm, önceki kısımdaki $K_{n+1}$ formülü gereğince $C \cap J_{w_0}$ kümesini $C$ üzerine, $C_{n+1} \cap J_{w_0}$ kümesini de $C_n$ üzerine gönderir. Tersi $I'$ aralığını, $C_{n+1}$ kümesinin uzunluğu $3^{-n-1}$ olan bir $I$ aralığına gönderir. Farklı kelimeler ya $w_0$ bakımından farklıdır ve farklı üçte birler verir, ya da sonraki harflerde farklıdır ve farklı $I'$ aralıkları, dolayısıyla farklı $I$ aralıkları verir.

Demek ki güzergâh dönüşümü birebirdir: aynı güzergâha sahip iki nokta her $C_n$ kümesinin uzunluğu $3^{-n}$ olan ortak bir aralığındadır. Dönüşüm örtendir, çünkü her dizi için ilk $n$ sembolüne karşılık gelen $C \cap I$ kapalı kümeleri boş değildir ve iç içedir, kesişimleri de kompaktlık gereğince boş değildir. Dönüşüm süreklidir, çünkü ilk $n$ sembolü verilen $C$ noktaları $C \cap I$ kümesini oluşturur ve $C_n$ aralıkları boşluklarla ayrıldığı için bu küme $C$ içinde açıktır. Kompakt bir uzaydan bir metrik uzay üzerine sürekli birebir örten dönüşüm homeomorfizmadır.
:::

Güzergâh, üçlü tabandaki basamak dizisi değildir. $[\frac23, 1]$ üzerindeki kol sırayı tersine çevirir, bu yüzden $C_2$ kümesinin aralıkları soldan sağa $00$, $01$, $11$ ve $10$ kelimelerini taşır.

$p = (x, y) \in \Lambda$ için $f^k(p)$ noktasının birinci koordinatı $k \ge 0$ iken $T^k(x)$ olur, yani $s_0 s_1 s_2 \ldots$ dizisi $x$'in $T$-güzergâhıdır. Geçmiş de aynı biçimde işler. $p$ noktası $f(V_{s_{-1}}) \cap S = H_{s_{-1}}$ kümesindedir ve @eq:hors-inverse gereğince $f^{-1}(p)$ noktasının ikinci koordinatı $T(y)$ olur. Dolayısıyla $s_{-1} s_{-2} s_{-3} \ldots$ dizisi, $s_{-1}$'den geriye doğru okunduğunda, $y$'nin $T$-güzergâhıdır. @fig:hors-nested sonucu gösteriyor: $s_{-n}, \ldots, s_{n-1}$ sembollerini sabitlemek, $\Lambda$ kümesinin kenarı $3^{-n}$ olan tek bir karedeki noktalarını seçer.

::: figure fig:hors-nested {fig=n10-hors-nested panels=2 width=1.0}
$\Lambda$ kümesinin kareleri ve kodları. (a) $s_{-1} = j$ ve $s_0 = i$ olmak üzere $s_{-1} s_0$ ile etiketlenmiş dört $V_i \cap H_j$ karesi. (b) Sonraki aşamanın on altı karesi. Sütunlar soldan sağa $s_0 s_1$ değerlerini taşır: $00$, $01$, $11$ ve $10$. Satırlar alttan üste $s_{-2} s_{-1}$ değerlerini taşır: $00$, $10$, $11$ ve $01$.
:::

## Eşleniklik

::: theorem thm:hors-horseshoe-conjugacy (At nalı, iki yönlü kaydırmadır)
$h \colon \Lambda \to \Sigma_2^{\mathbb{Z}}$ kodu bir homeomorfizmadır ve $\Lambda$ üzerinde $h \circ f = \sigma \circ h$ olur. Böylece $\Lambda$ üzerinde $f$, iki sembollü iki yönlü kaydırmaya eşleniktir.
:::

::: proof
$f^k(f(p)) = f^{k+1}(p)$ noktası $V_{s_{k+1}}$ içindedir, dolayısıyla $f(p)$ noktasının kodu $\sigma(h(p))$ olur.

$\iota \colon C \to \Sigma_2$, @lem:hors-tent-itinerary içindeki güzergâh dönüşümü olsun ve $s \in \Sigma_2^{\mathbb{Z}}$ için $s^+ = (s_0, s_1, \ldots)$ ve $s^- = (s_{-1}, s_{-2}, \ldots)$ alalım. Yukarıdaki tartışma $h(x, y)^+ = \iota(x)$ ve $h(x, y)^- = \iota(y)$ olduğunu gösterir. $s \mapsto (s^+, s^-)$ dönüşümü $\Sigma_2^{\mathbb{Z}}$ kümesinden $\Sigma_2 \times \Sigma_2$ üzerine bir homeomorfizmadır, çünkü bir dizi, ancak ve ancak $0$ çevresindeki uzun bir yer bloğunda $s$ ile uyuşuyorsa $s$'ye yakındır. Böylece $h$, $\Lambda = C \times C$ kümesinden $\Sigma_2 \times \Sigma_2$ üzerine giden $\iota \times \iota$ homeomorfizması ile bu dönüşümün tersinin bileşkesidir ve bir homeomorfizmadır.
:::

Demek ki @prop:symb-two-sided kaydırma için ne diyorsa at nalı için de geçerlidir.

::: proposition prop:hors-periodic (At nalının periyodik noktaları)
Her $n \ge 1$ için at nalının $f^n(p) = p$ olan tam olarak $2^n$ noktası vardır ve hepsi $\Lambda$ içindedir. Periyodik noktalar $\Lambda$ içinde yoğundur ve $\Lambda$ yoğun bir yörünge içerir.
:::

::: proof
$f$ dönüşümü $S$ üzerinde tanımlıdır, bu yüzden $f^n(p) = p$ olan bir noktanın bütün yörüngesi $S$ içindedir ve nokta $\Lambda$ içindedir. Gerisi, $h$ eşlenikliğiyle taşınan @prop:symb-two-sided sonucudur.
:::

Periyodik bir nokta kodundan bulunur. Kod $s_0 \ldots s_{n-1}$ bloğunu tekrarlıyorsa, $x$, $T_{s_{n-1}} \circ \cdots \circ T_{s_0}$ afin dönüşümünün sabit noktasıdır. Burada $T_0(t) = 3t$ ve $T_1(t) = 3 - 3t$ iki koldur. Geçmiş ters çevrilmiş bloğu tekrarlar, bu yüzden $y$, $T_{s_0} \circ \cdots \circ T_{s_{n-1}}$ dönüşümünün sabit noktasıdır.

::: example ex:hors-period-three (Periyodu üç olan bir nokta)
$001$ bloğunu alın. O zaman $x$, $T_1(T_0(T_0(x))) = 3 - 27x = x$ denklemini sağlar, yani $x = \frac{3}{28}$ olur. Ters çevrilmiş blok $100$'dür ve $y$, $T_0(T_0(T_1(y))) = 27 - 27y = y$ denklemini sağlar, yani $y = \frac{27}{28}$ olur. Yörünge şudur:
$$ \big( \tfrac{3}{28}, \tfrac{27}{28} \big) \mapsto \big( \tfrac{9}{28}, \tfrac{9}{28} \big) \mapsto \big( \tfrac{27}{28}, \tfrac{3}{28} \big) \mapsto \big( \tfrac{3}{28}, \tfrac{27}{28} \big) , $$
ve kodun söylediği gibi üç nokta sırasıyla $V_0$, $V_0$ ve $V_1$ içindedir. $011$ bloğu da aynı biçimde $(\frac{3}{13}, \frac{9}{13})$ noktasını verir. Bu iki yörünge ve iki sabit nokta, $f^3(p) = p$ olan $2^3 = 8$ noktayı oluşturur.
:::

Go paketinin `Point` fonksiyonu, $3$ çarpanıyla büzülen ters kolları yineleyerek verilen periyodik koda sahip noktayı bulur. $001$ için $(0.10714, 0.96429)$, $011$ için $(0.23077, 0.69231)$ değerini döndürür.

::: check chk:hors-coding
1. $(\frac34, \frac34)$ sabit noktasının ve $(\frac{3}{10}, \frac{9}{10})$ noktasının kodunu bulun.
2. @fig:hors-nested (b) içindeki karelerden hangisi $(\frac{3}{28}, \frac{27}{28})$ noktasını içerir? $s_0 s_1$ ve $s_{-2} s_{-1}$ etiketlerini yazın.
3. $\Lambda$ kümesi neden periyodik olmayan sayılamaz çoklukta nokta içerir?
:::
