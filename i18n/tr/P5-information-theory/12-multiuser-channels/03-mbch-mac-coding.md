---
title: İki gönderici için kodlama
source: content/P5-information-theory/12-multiuser-channels/03-mbch-mac-coding.md
source_hash: "86859037"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek gönderici için rastgele bir kod işe yarar, çünkü yanlış bir kod kelimesinin çıktıyla hiçbir ilgisi yoktur. İki göndericiyle yanılmanın üç yolu vardır. Alıcı Anna'nın mesajını, Eren'in mesajını ya da ikisini birden kaçırabilir. Her durumda girdinin başka bir parçasının çıktıyla hiçbir ilgisi yoktur. Bu, beşgenin üç kenarını verir.

## Gerçeğin bir parçasını bilen bir yabancı

Üç harf için tipik kelimelere ihtiyacımız var. $(U, X, Y)$'nin sonlu alfabeler üzerinde $p(u, x, y)$ ortak dağılımı olsun ve $\varepsilon > 0$ olsun. @rem:ccth-many içindeki gibi, $p(u^n, x^n, y^n) > 0$ ise ve
$$ \Big| \frac1n \log \frac1{p(\cdot)} - H(\cdot) \Big| \le \varepsilon $$ {#eq:mbch-typical}
$U$, $X$, $Y$, $(U, X)$, $(U, Y)$, $(X, Y)$ ve $(U, X, Y)$ yedi grubunun her biri için geçerliyse $(u^n, x^n, y^n)$ kelime üçlüsüne *tipik* denir. Dağılımı $p$ olan $n$ bağımsız üçlü için yedi koşulun her biri, @thm:ccth-joint-aep içindeki gibi Chebyshev eşitsizliği gereğince, 1'e yakınsayan bir olasılıkla geçerlidir. Birleşim sınırı (@thm:union-bound) gereğince yedisi birden 1'e yakınsayan bir olasılıkla geçerlidir.

@thm:ccth-joint-aep teoreminin üçüncü maddesi bağımsız iki kelime hakkındadır. Burada yanlış $x^n$ kelimesi gerçek $u^n$ kelimesinden üretilir ve $y^n$'den yalnızca $u^n$ verildiğinde bağımsızdır.

::: lemma lem:mbch-conditional-typical (Gerçek bir kelimenin yanında yanlış bir kelime) {lean="none: not in Mathlib"}
$u^n$ ve $y^n$, $p(u^n) > 0$ olan sabit kelimeler olsun. $X'^n$'nin harfleri bağımsız olsun ve $X'_i$'nin dağılımı $p(x \mid u_i)$ olsun. O zaman
$$ \mathbb{P}\big( (u^n, X'^n, y^n) \text{ tipiktir} \big) \le 2^{-n (I(X; Y \mid U) - 4 \varepsilon)} . $$ {#eq:mbch-conditional-typical}
$U^n$ ve $Y^n$'nin hangi değerleri verilirse verilsin $X'^n$ bu dağılıma sahipse aynı sınır rastgele $U^n$, $Y^n$ ve $X'^n$ kelimeleri için de geçerlidir.
:::

::: proof
$T$, $(u^n, x^n, y^n)$'nin tipik olduğu $x^n$ kelimelerinin kümesi olsun. $T$ boşsa olasılık 0'dır. Boş değilse bir $x^n \in T$ alın. $(U, X)$ ve $U$ için olan koşullar gereğince
$$ p(x^n \mid u^n) = \frac{p(u^n, x^n)}{p(u^n)} \le \frac{2^{-n (H(U, X) - \varepsilon)}}{2^{-n (H(U) + \varepsilon)}} = 2^{-n (H(X \mid U) - 2 \varepsilon)} . $$
$(U, X, Y)$ ve $(U, Y)$ için olan koşullar gereğince de
$$ p(x^n \mid u^n, y^n) \ge \frac{2^{-n (H(U, X, Y) + \varepsilon)}}{2^{-n (H(U, Y) - \varepsilon)}} = 2^{-n (H(X \mid U, Y) + 2 \varepsilon)} . $$
Bu sayıların $T$ üzerinden toplamı en çok 1'dir, demek ki $T$'de en çok $2^{n (H(X \mid U, Y) + 2 \varepsilon)}$ kelime vardır. Olasılık en çok, kelimelerin sayısı çarpı en büyük $p(x^n \mid u^n)$'dir. Üssü, $-n$ çarpı $H(X \mid U) - H(X \mid U, Y) - 4 \varepsilon = I(X; Y \mid U) - 4 \varepsilon$'dur; bu, @eq:mutu-conditional-forms sonucudur. Rastgele kelimeler için $(U^n, Y^n)$'nin değerleri üzerinden ortalama alın.
:::

$U$ sabitse $X'^n$ kelimesi $Y^n$'den bağımsızdır ve üs $I(X; Y) - 4 \varepsilon$'dur. Bu, 3 yerine 4 ile, @thm:ccth-joint-aep içindeki yabancılar için olan sınırdır.

## Teorem

::: theorem thm:mbch-mac-coding (İki gönderici için kodlama) {lean="none: not in Mathlib"}
$W$, iki göndericili ayrık belleksiz bir kanal olsun. $\mathcal{R}$'nin her noktası, bütün mesaj çiftleri üzerinden ortalama hata için, kapasite bölgesindedir.
:::

Planın dört adımı vardır. Her gönderici için bir tane olmak üzere rastgele iki kod kitabı çekin. Alıcı, çıktıyla birlikte tipik olan tek kelime çiftini arar. Yanlış bir çift üç türden biridir ve her tür bir beşgenin bir kenarını verir. Sonra zaman paylaşımı dışbükey örtüyü doldurur.

::: proof
*Madde 1: bir beşgenin altında.* $X_1$ ve $X_2$ bağımsız ve dağılımları $p_1$ ve $p_2$ olsun; $a, b, c$ de @eq:mbch-three-bounds içindeki sayılar olsun. $(R_1, R_2)$'nin şu durumların her birinde ulaşılabilir olduğunu gösteriyoruz:
$$ \begin{cases} 0 < R_1 < a , \; 0 < R_2 < b , \; R_1 + R_2 < c , \\ 0 < R_1 < a , \; R_2 = 0 , \\ R_1 = 0 , \; 0 < R_2 < b . \end{cases} $$ {#eq:mbch-strict}
$M_j = \lceil 2^{n R_j} \rceil$ olsun. O zaman $M_j - 1 \le 2^{n R_j}$'dir ve $R_j = 0$ için $M_j = 1$'dir. Harfleri bağımsız ve dağılımları $p_1$ olan $M_1$ tane $X_1^n(m_1)$ kelimesi ile harfleri bağımsız ve dağılımları $p_2$ olan $M_2$ tane $X_2^n(m_2)$ kelimesi çekin. Her şey bağımsızdır. $\big( X_1^n(m_1), X_2^n(m_2), y^n \big)$ tam olarak bir $(m_1, m_2)$ çifti için tipikse çözücü bu çifti alır. Değilse vazgeçer.

Simetri gereğince hatanın bütün tablolar üzerinden ortalaması her mesaj çifti için aynıdır. Bu yüzden gerçek çift $(1, 1)$, çıktı da $Y^n$ olsun. Bir hatanın dört olanaklı nedeni vardır.

*Gerçek çift tipik değildir.* Üç kelime, $(X_1, X_2, Y)$'nin $n$ bağımsız çekilişidir. Bu olayın olasılığı 0'a yakınsar.

*Yalnızca $m_1$ yanlıştır.* $m_1 \ne 1$ için $X_1^n(m_1)$ kelimesi $\big( X_2^n(1), Y^n \big)$'den bağımsızdır. @lem:mbch-conditional-typical lemmasını sabit bir $U$, $X = X_1$ ve çıktı olarak $(X_2, Y)$ çifti ile kullanırız. Onun tipik kümesinin koşulları bizimkinden azdır. Olasılık en çok $2^{-n (a - 4 \varepsilon)}$'dur, çünkü @eq:mutu-independent-condition gereğince $I(X_1; X_2, Y) = I(X_1; Y \mid X_2) = a$'dır. $M_1 - 1$ yanlış kelime birlikte en çok $2^{-n (a - R_1 - 4 \varepsilon)}$ ekler.

*Yalnızca $m_2$ yanlıştır.* Bu, aynı biçimde en çok $2^{-n (b - R_2 - 4 \varepsilon)}$ ekler.

*İkisi de yanlıştır.* $m_1 \ne 1$ ve $m_2 \ne 1$ için kelime çifti $Y^n$'den bağımsızdır. $X = (X_1, X_2)$ ile lemma, sayısı en çok $2^{n (R_1 + R_2)}$ olan çiftlerin her biri için en çok $2^{-n (c - 4 \varepsilon)}$ verir.

$R_1 = 0$ ise yanlış bir $m_1$ yoktur ve yalnızca birinci ve üçüncü neden vardır. Demek ki $R_2 < b$ koşulu yeterlidir. $R_2 = 0$ durumu, roller değiştirilince aynıdır. Bütün durumlarda $\varepsilon$'u, ortaya çıkan üsler negatif olacak kadar küçük seçin. O zaman bütün tablolar üzerinden ortalama hata 0'a yakınsar ve her $n$ için en az bir kod kitabı çifti ortalamadan daha kötü değildir.

*Madde 2: zaman paylaşımı.* $r = \sum_{i=1}^k \lambda_i q_i$, $q_i$ noktaları beşgenlerde, $\lambda_i > 0$ ve $\sum_i \lambda_i = 1$ olmak üzere $\mathcal{R}$'nin bir noktası olsun. $0 < t < 1$ olsun. $(0, 0)$ çifti, her gönderici için bir mesajla ulaşılabilirdir. Öteki her $t q_i$ noktası @eq:mbch-strict koşullarından birini sağlar: $q_i$'nin iki koordinatı da pozitifse $a$, $b$ ve $c$ pozitiftir ve $t$ çarpanı bütün sınırları kesin yapar. Demek ki $t q_i$ ulaşılabilirdir. $n_i = \lfloor \lambda_i n \rfloor$ olsun. $n$ uzunluğundaki bir kelimede, $i = 1, \ldots, k$ için birbiri ardınca, $n_i$ yerde $t q_i$ için bir kod kullanın. Geriye kalan en çok $k$ yerde iki gönderici de sabit bir harf gönderir. Bir mesaj şimdi $k$ mesajlık bir listedir. Hataların toplamı en çok $k$ ortalama hatanın toplamıdır ve bu 0'a yakınsar, çünkü $n_i \to \infty$'dur.

$r_j$ ve $q_{ij}$, gönderici $j$ için olan koordinatlar olsun. O zaman
$$ \log M_j \ge \sum_{i=1}^k n_i \, t \, q_{ij} \ge n t \, r_j - t \sum_{i=1}^k q_{ij} . $$ {#eq:mbch-rounding}
Son toplam $n$'ye bağlı değildir. Demek ki her $t' < t$ için $t' r_1$ ve $t' r_2$ oranlarına bütün büyük $n$'lerde ulaşılır ve $t' r$ ulaşılabilirdir. $t'$'yü 1'e istediğimiz kadar yakın alabiliriz, demek ki $r$ kapanıştadır.
:::

@fig:mbch-errors, yanlış çiftlerin üç türünü bütün çiftlerin karesinde gösteriyor. İki şerit incedir, $M_1 - 1$ ve $M_2 - 1$ hücreleri vardır. Geri kalanı büyüktür.

::: figure fig:mbch-errors {fig=p5-mbch-errors width=0.8}
$M_1 = M_2 = 8$ için bütün mesaj çiftleri. Siyah hücre gerçek çifttir. Onun satırında yalnızca $m_1$, sütununda yalnızca $m_2$ yanlıştır. Öteki 49 hücrede ikisi de yanlıştır.
:::

::: example ex:mbch-adder-exponents (Toplayıcı için iki eşit oran)
Hilesiz bitlerle toplayıcıyı ve $R_1 = R_2 = 0.7$'yi alın. Sınırlar $1$, $1$ ve $1.5$'tir. Hatanın ilk iki türünün üssü, $4 \varepsilon$ farkıyla, $1 - 0.7 = 0.3$'tür. Üçüncü türün üssü $1.5 - 1.4 = 0.1$'dir. Demek ki uzun kelimeler için sınırı, iki mesajın da yanlış olduğu çiftler belirler. $R_1 = 0.95$ ve $R_2 = 0.4$ için üsler 0.05, 0.6 ve 0.15'tir ve şimdi en önemlileri $m_1$'i yanlış olan çiftlerdir.
:::

::: remark rem:mbch-maximal (Ortalama hata ve en büyük hata)
Tek gönderici için mesajların kötü yarısını atıp küçük bir en büyük hataya geçebiliyorduk. Bu burada olmaz. Kötü bir mesaj *çifti* atılamaz, çünkü her gönderici yalnızca kendi mesajını bilir. Gunter Dueck 1978'de, bazı kanallar için en büyük hataya göre bölgenin daha küçük olduğunu gösterdi [@dueck1978; @elgamalkim2010]. Demek ki teoremdeki “ortalama hata” sözleri önemlidir.
:::

::: check chk:mbch-mac-coding
1. İspat, $X_1^n$ ve $X_2^n$'nin bağımsız olarak çekildiğini nerede kullanır?
2. Hilesiz bitlerle toplayıcı için $(1, \frac12)$ noktasında üç üsten hangisi 0'dır?
3. İki gönderici zamanı $\lambda = \frac13$ ve $n = 100$ ile paylaşıyor. Her kod kaç yer alır ve kaç yer artar?
4. Lemmada $X = Y$ olsun ve $U$ sabit olsun. Sınır ne der?
:::
