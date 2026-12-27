---
title: Gürültü ne kadarını yok eder
source: content/P5-information-theory/02-divergence-information/06-mutu-contraction.md
source_hash: "65199f21"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Veri işleme, gürültünün bilgi ekleyemeyeceğini söyler. On kopyalık zincirde her adım bundan fazlasını yaptı: bilginin en az $\%36$'sını götürdü. Bu, gürültünün içinden bir bit gönderen bütün değişkenler için mi doğrudur, yoksa yalnızca bu zincir için mi?

Bu kısım boyunca $p \in [0, 1]$ bir ikili simetrik kanalın gürültüsüdür ve
$$ \eta = (1 - 2p)^2 . $$ {#eq:mutu-eta}
$p = 0.1$ için bu değer $0.64$'tür. $p = \frac12$ için çıktı girdiye bağlı değildir ve $\eta = 0$ olur.

## Gürültüden sonra iki para

Önce iki parayı karşılaştırırız. Kanal, $a$ ve $b$ olasılıklarını $a * p$ ve $b * p$ olasılıklarına dönüştürür. $a = 0.9$, $b = 0.5$ ve $p = 0.1$ için yeni olasılıklar $0.82$ ve $0.5$'tir. Iraksama $0.531$'den $0.320$'ye düşer ve $0.64 \cdot 0.531 = 0.340$ bundan biraz fazladır. Öbür sırada $d(0.5 \,\Vert\, 0.9) = 0.737$ değeri $d(0.5 \,\Vert\, 0.82) = 0.380$ olur ve $0.64 \cdot 0.737 = 0.472$'dir.

::: lemma lem:mutu-two-coins (İki para üzerinde gürültü) {lean="none: not in Mathlib"}
$a, p \in [0, 1]$ ve $0 < b < 1$ olsun. O zaman
$$ d(a * p \,\Vert\, b * p) \le (1 - 2p)^2 \, d(a \,\Vert\, b) . $$ {#eq:mutu-two-coins-noise}
:::

::: proof
$p = 0$ ve $p = 1$ için iki taraf eşittir. $0 < p < 1$ olsun. O zaman $t = b * p$ sayısı $(0, 1)$ aralığındadır, çünkü $p$ ile $1 - p$'nin bir ortalamasıdır. Aynısı $s = a * p$ için de geçerlidir. Farkı $a$'nın bir fonksiyonu olarak inceleriz:
$$ f(a) = (1 - 2p)^2 \, d(a \,\Vert\, b) - d(a * p \,\Vert\, t) , \qquad 0 \le a \le 1 . $$
Bu fonksiyon süreklidir ve $f(b) = 0$'dır. $0 < a < 1$ için $d(a \,\Vert\, b)$'nin $a$'ya göre türevi $\log \frac{a}{1 - a} - \log \frac b{1 - b}$'dir. $a * p$'nin türevi $1 - 2p$'dir. Böylece
$$ f'(a) = (1 - 2p)^2 \Big( \log \frac a{1 - a} - \log \frac b{1 - b} \Big) - (1 - 2p) \Big( \log \frac s{1 - s} - \log \frac t{1 - t} \Big) , $$
ve $f'(b) = 0$ olur, çünkü $a = b$ için $s = t$'dir. İkinci türev şudur:
$$ f''(a) = \frac{(1 - 2p)^2}{\ln 2} \Big( \frac1{a(1 - a)} - \frac1{s(1 - s)} \Big) . $$ {#eq:mutu-second-derivative}

@eq:mutu-star gereğince $\lvert 1 - 2s \rvert = \lvert 1 - 2a \rvert \, \lvert 1 - 2p \rvert \le \lvert 1 - 2a \rvert$ olur. $s(1 - s) = \frac14 (1 - (1 - 2s)^2)$ olduğundan $s(1 - s) \ge a(1 - a)$ elde ederiz. Dolayısıyla $(0, 1)$ üzerinde $f'' \ge 0$'dır. Bu yüzden $f$, @prop:convex-second-derivative gereğince orada dışbükeydir ve grafiği $b$'deki teğet doğrunun, yani $0$ doğrusunun üstünde kalır. Demek ki $(0, 1)$ üzerinde $f \ge 0$'dır ve süreklilik gereği $0$ ile $1$'de de böyledir.
:::

Kaybın nedeni $s(1 - s)$ içeren adımdır: gürültü bir olasılığı $\frac12$'ye doğru iter ve ıraksama en az orada eğrilir.

## Tek bit

::: theorem thm:mutu-contraction (Bir bit üzerinde gürültü) {lean="none: not in Mathlib"}
$U \to X \to Y$ bir Markov üçlüsü olsun; burada $U$ sonlu sayıda değer alır, $X$ bir bittir ve $Y$, gürültüsü $p$ olan ikili simetrik kanalın $X$ girdisi için çıktısıdır. Bu kanal için **güçlü veri işleme eşitsizliği** (strong data processing inequality) şudur:
$$ I(U; Y) \le (1 - 2p)^2 \, I(U; X) . $$ {#eq:mutu-contraction}
:::

::: proof
$b = \mathbb{P}(X = 1)$ ve $\mathbb{P}(U = u) > 0$ olan her $u$ için $a_u = \mathbb{P}(X = 1 \mid U = u)$ diyelim. $b = 0$ ya da $b = 1$ ise $X$ sabittir ve bütün bu $u$'lar için $a_u = b$'dir. O zaman $Y$, $U$'dan bağımsızdır ve her iki taraf $0$'dır.

$0 < b < 1$ olsun. @eq:mutu-mean-divergence gereğince, $X$'in yerine $U$ alınarak,
$$ I(U; X) = \sum_u \mathbb{P}(U = u) \, d(a_u \,\Vert\, b) . $$
Gürültü $U$'ya bakmaz, bu yüzden $\mathbb{P}(Y = 1 \mid U = u) = a_u * p$ ve $\mathbb{P}(Y = 1) = b * p$ olur. Dolayısıyla $I(U; Y) = \sum_u \mathbb{P}(U = u) \, d(a_u * p \,\Vert\, b * p)$ olur. Şimdi her terim için @lem:mutu-two-coins kullanılır.
:::

Demek ki bir bit üzerindeki her gürültülü adım, $U$ ne olursa olsun, bilginin en çok $\eta$ kadarlık kısmını korur. On kopya için $X_0 \to X_{k-1} \to X_k$ üçlüsü $I(X_0; X_k) \le \eta \, I(X_0; X_{k-1})$ verir. Dolayısıyla $I(X_0; X_k) \le \eta^k = (1 - 2p)^{2k}$ olur; bu, @fig:mutu-processing içindeki çizgidir. @exr:mutu-best-constant alıştırmasının gösterdiği gibi, $\eta$ çarpanı bir bit için en iyi çarpandır.

## Birçok bit

Şimdi $X^n = (X_1, \ldots, X_n)$ bitlerden oluşsun ve bunların her biri kendi gürültülü kanalından geçsin: $2$ modülüne göre $Y_i = X_i + Z_i$. $Z_1, \ldots, Z_n$ gürültüleri $\mathbb{P}(Z_i = 1) = p$ olan bağımsız bitlerdir ve $(U, X^n)$'den bağımsızdırlar.

::: theorem thm:mutu-contraction-many (Birçok bağımsız bit üzerinde gürültü) {lean="none: not in Mathlib"}
$X_1, \ldots, X_n$ bağımsızsa ve $U$ sonlu sayıda değer alıyorsa
$$ I(U; Y^n) \le (1 - 2p)^2 \, I(U; X^n) . $$ {#eq:mutu-contraction-many}
:::

Burada $U$ ve $X^n$ birbirine herhangi bir biçimde bağlı olabilir. $X_i$ bitlerinin hilesiz olması gerekmez.

::: proof
$n$ üzerinde tümevarım kullanırız. $n = 1$ durumu @thm:mutu-contraction ile verilir. $n \ge 2$ olsun ve iddia $n - 1$ bit ve bütün $U$ değişkenleri için geçerli olsun.

*Son çıktı.* Zincir kuralı gereğince
$$ I(U; Y^n) = I(U; Y^{n-1}) + I(U; Y_n \mid Y^{n-1}) . $$
$Y^{n-1}$'in pozitif olasılıklı bir $y$ değerini sabit tutalım. $Z_n$ gürültüsü $(U, X_n, Y^{n-1})$'den bağımsızdır. Bu yüzden $Y^{n-1} = y$ verildiğinde, $Z_n$ hâlâ olasılığı $p$ olan ve $(U, X_n)$'den bağımsız olan bir gürültüdür. Bu nedenle @thm:mutu-contraction bu koşul altında geçerlidir. $y$ üzerinden ortalama $I(U; Y_n \mid Y^{n-1}) \le \eta \, I(U; X_n \mid Y^{n-1})$ verir. Yine zincir kuralı gereğince $I(U; X_n \mid Y^{n-1}) = I(U; X_n, Y^{n-1}) - I(U; Y^{n-1})$ olur. İkisi birlikte şunu verir:
$$ I(U; Y^n) \le (1 - \eta) \, I(U; Y^{n-1}) + \eta \, I(U; X_n, Y^{n-1}) . $$ {#eq:mutu-many-one}

*İlk çıktılar.* $J = I(U; X^{n-1} \mid X_n)$ diyelim. $X_n = x$ verildiğinde $X_1, \ldots, X_{n-1}$ bitleri bağımsızdır. Gürültüleri birbirinden ve $(U, X^{n-1})$'den bağımsızdır. Bu yüzden tümevarım hipotezi bu koşul altında geçerlidir ve $x$ üzerinden ortalama $I(U; Y^{n-1} \mid X_n) \le \eta J$ verir. Dolayısıyla
$$ I(U; X_n, Y^{n-1}) = I(U; X_n) + I(U; Y^{n-1} \mid X_n) \le I(U; X_n) + \eta J . $$ {#eq:mutu-many-two}

*Koşul olmadan.* Tümevarım ayrıca $I(U; Y^{n-1}) \le \eta \, I(U; X^{n-1})$ verir. $X_n$ ve $X^{n-1}$ bağımsız olduğundan @eq:mutu-independent-condition bize $I(X^{n-1}; U) \le I(X^{n-1}; U \mid X_n)$ verir. Böylece
$$ I(U; Y^{n-1}) \le \eta J . $$ {#eq:mutu-many-three}

*Toplam.* $1 - \eta \ge 0$'dır. @eq:mutu-many-two ve @eq:mutu-many-three eşitsizliklerini @eq:mutu-many-one içinde yerine koyalım:
$$ I(U; Y^n) \le (1 - \eta) \eta J + \eta \, I(U; X_n) + \eta^2 J = \eta \big( I(U; X_n) + J \big) . $$
Parantez, zincir kuralı gereğince $I(U; X_n) + I(U; X^{n-1} \mid X_n) = I(U; X^n)$'dir.
:::

$X_i$'lerin bağımsızlığı atılamaz. $X$ hilesiz bir bit, $n = 2$ ve $U = X_1 = X_2 = X$ olsun. O zaman $Y_1$ ve $Y_2$ aynı bite iki gürültülü bakıştır. $p = 0.1$ için $0.82$ olasılıkla aynı değeri alırlar ve doğrudan bir sayım $I(X; Y_1, Y_2) = 0.742$ verir. Ama $0.64 \cdot I(X; X_1, X_2) = 0.64$'tür. Bir mesajı tekrarlamak gürültüyle savaşır; bağımsız bitlerde ise tekrar yoktur.

## Gürültüye en iyi hangi soru dayanır?

$X^n$, $n$ bağımsız hilesiz bit olsun ve $f$, $\{0, 1\}^n$'den $\{0, 1\}$'e bir fonksiyon olsun. Bu, kelime hakkında cevapları evet ve hayır olan bir sorudur. Gürültülü $Y^n$ bitleri cevap hakkında ne kadar şey söyler? $U = f(X^n)$ alınca $I(U; X^n) = H(U) \le 1$ olur. Böylece @thm:mutu-contraction-many şunu verir:
$$ I(f(X^n); Y^n) \le (1 - 2p)^2 . $$ {#eq:mutu-boolean-bound}

::: example ex:mutu-three-bits (Üç bit hakkındaki bütün sorular)
$n = 3$ için $2^8 = 256$ fonksiyon vardır. $p = 0.1$ için program bunların hepsinde $I(f(X^3); Y^3)$ değerini hesaplar ve @fig:mutu-functions bu değerleri gösterir. En büyük değer $0.5310$'dur. Bu değer, bir biti soran altı $x_i$ ve $1 - x_i$ fonksiyonuna aittir. Sonraki değer $0.4572$'dir; üç bitin çoğunluğuna ve ondan bazı yerlerde $0$ ile $1$'in değiştirilmesiyle elde edilen fonksiyonlara aittir. $x_1 x_2$ çarpımı $0.3975$ verir. $2$ modülüne göre $x_1 + x_2 + x_3$ paritesi $0.1984 = 1 - h(p_3)$ verir; burada @ex:mutu-ten-copies örneğinden $p_3 = 0.244$'tür.

Parite için bulunan değeri elle kontrol edelim. $Y^3$'ün paritesi $X^3$'ün paritesinden ancak ve ancak hata sayısı tek ise farklıdır ve bunun olasılığı $p * p * p = 0.244$'tür. Simetri gereği $Y^3$'teki başka hiçbir şey yardımcı olmaz.
:::

::: figure fig:mutu-functions {fig=p5-mutu-functions width=1.0}
Gürültü $0.1$ iken üç hilesiz bitin $256$ fonksiyonunun hepsi için $I(f(X^3); Y^3)$ bilgisi. Yatay eksen, $f = 1$ olan kelimelerin sayısıdır. Birçok fonksiyon aynı noktayı paylaşır. Kesikli çizgi $1 - h(0.1) = 0.531$, üstteki çizgi ise $(1 - 2p)^2 = 0.64$ sınırıdır.
:::

Demek ki üç bit hakkındaki hiçbir soru, bir biti soran soruyu geçemez. Bu, bütün $n$'ler için doğru mudur?

::: remark rem:mutu-courtade-kumar (Courtade-Kumar sanısı) {lean="none: a conjecture"}
Thomas Courtade ve Gowtham Kumar şu sanıyı ortaya attı [@courtadekumar2014]. Bütün $n \ge 1$, bütün $p \in [0, 1]$ ve bütün $f : \{0, 1\}^n \to \{0, 1\}$ için, $X^n$ dağılımı $\{0, 1\}^n$ üzerinde düzgün olmak üzere,
$$ I(f(X^n); Y^n) \le 1 - h(p) . $$ {#eq:mutu-courtade-kumar}
$f(x) = x_1$ fonksiyonu sınıra ulaşır. $p = 0.1$ için sanı $0.531$ der, @eq:mutu-boolean-bound ise $0.64$'ü ispatlar.

25 Aralık 2026'daki durum: Eylül 2026'dan bu yana birkaç ön baskı, ispat ya da daha güçlü önermeler öne sürüyor; bunların arasında şunlar var: [@chengohari2026; @kytran2026; @mahdavifar2026; @openai2026ba; @openai2026bb; @ky2026]. Hakem denetiminden geçmiş bir sürüm bilmiyoruz. Birincisinin özeti, Lean'in ispatın tamamını denetlediğini söylüyor. Bu kitapta önerme bir sanı olarak kalır ve hiçbir ispat onu kullanmaz.
:::

@fig:mutu-contraction, $p \le \frac12$ için ispatlanmış sınırı sanının değeriyle karşılaştırır. Her ikisi de $\frac12$ etrafında simetriktir. $p = 0$ ve $p = \frac12$ için aynı değeri alırlar. $p \to \frac12$ iken $1 - h(p)$'nin $(1 - 2p)^2$'ye oranı $\frac1{2 \ln 2} = 0.721$'e yakınsar.

::: figure fig:mutu-contraction {fig=p5-mutu-contraction width=1.0}
$0$ ile $\frac12$ arasındaki $p$ gürültüsü için güçlü veri işleme eşitsizliğinin $(1 - 2p)^2$ çarpanı ve bir gürültülü bitin $1 - h(p)$ değeri. $p = 0.1$'de değerler $0.640$ ve $0.531$'dir.
:::

::: check chk:mutu-contraction
1. Bir bit, önce gürültüsü $0.1$, sonra gürültüsü $0.2$ olan iki ikili simetrik kanaldan geçiyor. Hangi tek kanal aynı işi yapar? Onun $\eta$ değerinin ikisininkinin çarpımı olduğunu kontrol edin.
2. $X_1, \ldots, X_n$ bağımsız hilesiz bitler ve $2$ modülüne göre $U = X_1 + \cdots + X_n$ olsun. $I(U; Y^n)$ değerini hesaplayın ve @thm:mutu-contraction-many ile karşılaştırın.
3. @thm:mutu-contraction-many ispatının hangi adımı $X_1 = X_2$ için geçersiz olur?
:::
