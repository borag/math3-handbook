---
title: Normal gürültülü iki gönderici
source: content/P5-information-theory/12-multiuser-channels/05-mbch-gaussian-mac.md
source_hash: "e506fce1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki telefon aynı anda ve aynı bantta tek bir antene gönderir. Anten, iki sinyalin toplamı artı gürültüyü alır. @exr:gchn-time-slots içinde telefonlar sırayla konuşuyordu. Şimdi ikisi de her zaman konuşabilir.

$N, P_1, P_2 > 0$ olsun. Bu kısımda girdiler ve çıktı gerçek sayılardır ve
$$ Y_i = x_{1i}(m_1) + x_{2i}(m_2) + Z_i , \qquad i = 1, \ldots, n , $$ {#eq:mbch-gaussian-channel}
burada $Z_i$'ler bağımsızdır, dağılımları $\mathcal{N}(0, N)$'dir ve mesajlardan da bağımsızdırlar. Kodlar, ortalama hatalar ve kapasite bölgesi @def:mbch-mac içindeki gibi tanımlanır. Çözücünün bir çifti seçtiği çıktı kümeleri @sec:gchn-channel kısmındaki türdendir. Ayrıca her kelime, göndericisinin güç kısıtını sağlamalıdır; bütün $m_1$ ve $m_2$'ler için
$$ \sum_{i=1}^n x_{1i}(m_1)^2 \le n P_1 , \qquad \sum_{i=1}^n x_{2i}(m_2)^2 \le n P_2 $$ {#eq:mbch-gaussian-power}
olmalıdır. Kısıt tek bir yer için değil, bütün bir kelime içindir.

$C(t) = \frac12 \log(1 + t)$ koyun. Bu, gücü gürültü gücünün $t$ katı olan tek bir gönderici için kapasitedir.

::: theorem thm:mbch-gaussian-mac (Normal gürültülü iki gönderici) {lean="none: not in Mathlib"}
Kapasite bölgesi, aşağıdaki sayılarla $\mathcal{P}(a, b, c)$ beşgenidir:
$$ a = C\Big( \frac{P_1}N \Big) , \qquad b = C\Big( \frac{P_2}N \Big) , \qquad c = C\Big( \frac{P_1 + P_2}N \Big) . $$ {#eq:mbch-gaussian-region}
:::

Burada $\max(a, b) \le c \le a + b$'dir, çünkü $s, t \ge 0$ için $1 + s + t \le (1 + s)(1 + t)$'dir. Tek bir beşgen bütün bölgedir ve zaman paylaşımı gerekmez. İspat, hilesiz işaretlerin toplamları hakkında bir olguya ihtiyaç duyar. Bu, @lem:gchn-levels lemmasının biraz daha geniş bir biçimidir.

::: lemma lem:mbch-normal-sums (Çok sayıda küçük adımın toplamları) {lean="none: not in Mathlib"}
$D_1, D_2, \ldots$ bağımsız ve aynı dağılımlı olsun; bu dağılımın sonlu sayıda değeri, 0 ortalaması ve $v > 0$ varyansı olsun. $T_k = \frac1{\sqrt k} (D_1 + \cdots + D_k)$ olsun ve $Z$, $T_k$'den bağımsız ve dağılımı $\mathcal{N}(0, N)$ olsun. O zaman
$$ h(T_k + Z) - h(Z) \to C\Big( \frac vN \Big) \qquad \text{şu limitte: } k \to \infty . $$ {#eq:mbch-normal-sums}
:::

::: proof
@lem:gchn-levels içinde adımlar $\pm \sqrt v$'dir. İspatı yalnızca $T_k$'nin sonlu sayıda değeri, kareler ortalaması $v$ ve $\mathcal{N}(0, v)$'ninkine düzgün yakınsayan bir dağılım fonksiyonu olduğunu kullanır. Bunların hepsi, @thm:clt-mgf gereğince, burada da geçerlidir. Demek ki $T_k + Z$'nin yoğunlukları $\mathcal{N}(0, v + N)$'nin yoğunluğuna düzgün yakınsar ve entropileri bu dağılımın entropisine yakınsar.
:::

::: proof (İki normal göndericinin bölgesi)
*Kodlama, seçimler.* $R_1, R_2 > 0$; $R_1 < a$, $R_2 < b$ ve $R_1 + R_2 < c$ olsun. $0 < \delta < \min(P_1, P_2)$ için $X_1$ ve $X_2$ bağımsız olsun; her biri @eq:gchn-sign-sum içindeki gibi $k$ hilesiz işaretten yapılsın ve kareler ortalamaları $P_1 - \delta$ ve $P_2 - \delta$ olsun. $X_1 + X_2$ toplamı lemmadaki $T_k$ biçimindedir: bir adım, $X_1$'in bir adımı ile $X_2$'nin bir adımının toplamıdır ve varyansı $P_1 + P_2 - 2 \delta$'dır. Demek ki küçük $\delta$ ve büyük $k$ için
$$ J_1 = h(X_1 + Z) - h(Z) , \quad J_2 = h(X_2 + Z) - h(Z) , \quad J_3 = h(X_1 + X_2 + Z) - h(Z) $$
üç sayısı $J_1 > R_1$, $J_2 > R_2$ ve $J_3 > R_1 + R_2$ sağlar. Böyle bir $\delta$ ve $k$ sabitleyin. Bunlar $n$'ye bağlı değildir.

*Üç test.* $q_1$, $q_2$ ve $q$; $X_1 + Z$, $X_2 + Z$ ve $X_1 + X_2 + Z$'nin yoğunlukları olsun (@lem:gchn-output). $j = 1, 2$ için, harfleri bağımsız ve $X_j$'nin dağılımına sahip $M_j = \lceil 2^{n R_j} \rceil$ kelime çekin. Alıcı, çiftlerin sabit bir sırasında, şu üç testin hepsini geçen ilk kelime çiftini alır:
$$ \begin{aligned} \sum_i \log \frac{\varphi_N(y_i - x_{1i} - x_{2i})}{q_1(y_i - x_{2i})} &> \log M_1 + n \varepsilon , \\ \sum_i \log \frac{\varphi_N(y_i - x_{1i} - x_{2i})}{q_2(y_i - x_{1i})} &> \log M_2 + n \varepsilon , \\ \sum_i \log \frac{\varphi_N(y_i - x_{1i} - x_{2i})}{q(y_i)} &> \log (M_1 M_2) + n \varepsilon . \end{aligned} $$ {#eq:mbch-three-tests}
Hiçbir çift geçmezse vazgeçer.

*Gerçek çift.* Gerçek çift için üç toplamın terimleri, @thm:gchn-coding ispatındaki gibi, bağımsızdır; ortalamaları $J_1$, $J_2$ ve $J_3$'tür, varyansları sonludur. Küçük $\varepsilon$ için sağ taraflar, $l = 1, 2, 3$ ve büyük $n$ için, en çok $n (J_l - \varepsilon)$'dur. Demek ki @thm:chebyshev-inequality gereğince gerçek çiftin bir testi geçememesi olasılığı 0'a yakınsar.

*Yalnızca $m_1$ yanlıştır.* Yanlış $X_1'^n$ kelimesi $(X_2^n, Y^n)$'den bağımsızdır. $X_{2i} = x_2$ verildiğinde $Y_i$ çıktısının yoğunluğu $q_1(y - x_2)$'dir. Demek ki $\varphi_N(Y_i - X_{1i}' - x_2) / q_1(Y_i - x_2)$'nin ortalaması şudur:
$$ \sum_x \mathbb{P}(X_1 = x) \int \varphi_N(y - x - x_2) \, dy = 1 . $$ {#eq:mbch-mean-one}
$n$ çarpan bağımsızdır. @thm:markov-inequality gereğince yanlış bir kelime birinci testi en çok $2^{-n \varepsilon} / M_1$ olasılıkla, bütün yanlış kelimeler birlikte en çok $2^{-n \varepsilon}$ olasılıkla geçer. Aynı biçimde ikinci test yanlış $m_2$'leri durdurur. İkisi de yanlışsa çift $Y^n$'den bağımsızdır ve $\varphi_N(Y_i - X_{1i}' - X_{2i}') / q(Y_i)$'nin ortalaması 1'dir. Demek ki üçüncü test bu çiftleri durdurur. Bütün tablolar üzerinden ortalama hata 0'a yakınsar.

*Güç.* $\sum_i x_{ji}^2 > n P_j$ olan bir kelime kısıtı çiğner. Böyle bir kelimesi olan bütün mesaj çiftlerini hata sayarız. Karelerin ortalaması $P_j - \delta$'dır ve varyansları sonludur. Demek ki @thm:chebyshev-inequality gereğince bu, yine 0'a yakınsayan bir olasılık ekler. Yeni ortalama hatanın kendi ortalamasının üstünde olmadığı bir tablo çifti seçin. Kısıtı çiğneyen her kelimenin yerine 0 kelimesini koyun. Alıcı eski kelimelerle test etmeye devam eder, demek ki kuralı değişmez. Bu kelimeyi içeren çiftler zaten hata sayılmıştı ve ötekiler için hiçbir şey değişmez. Demek ki ortalama hata artmaz ve bütün kelimeler @eq:mbch-gaussian-power koşulunu sağlar. Buradan $(R_1, R_2)$ ulaşılabilirdir. Bu çiftler beşgenin her noktasına yaklaşır.

*Karşıt.* Bir kodun ortalama hatası $e$ olsun ve kod güç kısıtlarını sağlasın. $m_1$ ve $m_2$ düzgün dağılsın; $v_{1i}$ ve $v_{2i}$, $x_{1i}(m_1)$ ve $x_{2i}(m_2)$'nin varyansları olsun. O zaman $\sum_i v_{1i} \le n P_1$ ve $\sum_i v_{2i} \le n P_2$'dir.

*$R_1$ için sınır.* $M_1 \ge 2$ olsun. $m_2$'yi sabitleyin ve $e(m_2)$, bu durumda $m_1$ için ortalama hata olsun. $M_1$ tane $x_1^n(m_1) + x_2^n(m_2)$ kelimesi için @lem:gchn-product-bound lemmasını kullanın. $Q_i$, ortalaması ve varyansı $Y_i$'ninki olan normal dağılım olsun, demek ki varyansı $v_{1i} + N$'dir. İki dağılımı birden kaydırmak bir ıraksamayı değiştirmez. @eq:gchn-normal-divergence gereğince $D( \mathcal{N}(x_{1i} + x_{2i}, N) \,\Vert\, Q_i )$'nin $m_1$ üzerinden ortalaması
$$ \frac12 \log \frac{v_{1i} + N}N = C\Big( \frac{v_{1i}}N \Big) , $$ {#eq:mbch-divergence-mean}
sayısıdır, çünkü o formülün ikinci teriminin ortalaması 0'dır. Demek ki $(1 - e(m_2)) \log M_1 - 1 \le \sum_i C(v_{1i} / N)$'dir. $C$ içbükey ve artan olduğundan @prop:jensen-finite, $\sum_i C(v_{1i} / N) \le n \, C(P_1 / N)$ verir. Şimdi $m_2$ üzerinden ortalama alın. $e(m_2)$'nin ortalaması en çok $e$'dir, buradan $(1 - e) \log M_1 - 1 \le n a$ olur. $R_2$ için sınır aynıdır.

*Toplam.* $M_1 M_2 = 1$ ise ispatlanacak bir şey yoktur. Değilse lemmayı bir kez daha, $M_1 M_2$ tane $x_1^n(m_1) + x_2^n(m_2)$ kelimesi için kullanın. Mesajlar bağımsızdır, demek ki $x_{1i}(m_1) + x_{2i}(m_2)$'nin varyansı $v_{1i} + v_{2i}$'dir. Ortalaması ve varyansı $Y_i$'ninki olan normal $Q_i$'lerle şunu elde ederiz:
$$ (1 - e) \log (M_1 M_2) - 1 \le \sum_{i=1}^n C\Big( \frac{v_{1i} + v_{2i}}N \Big) \le n \, C\Big( \frac{P_1 + P_2}N \Big) . $$ {#eq:mbch-gaussian-sum}
0'a yakınsayan hatalar için her ulaşılabilir çift üç sınırı sağlar.
:::

Karşıt yalnızca $\sum_i v_{ji} \le n P_j$ olmasını kullanır. Demek ki her gönderici yalnızca gücünün mesajları üzerinden ortalamasını sınırlıyorsa da geçerlidir. Kodlama yarısı, hepsi katı kısıtı sağlayan kelimeler verir. Buradan kısıtın iki biçiminin bölgesi aynıdır.

## Birbiri ardınca

Beşgenin bir köşesinde daha basit bir alıcı yeterlidir. $(c - b, b)$ köşesinin birinci koordinatı
$$ c - b = C\Big( \frac{P_1 + P_2}N \Big) - C\Big( \frac{P_2}N \Big) = C\Big( \frac{P_1}{P_2 + N} \Big) . $$ {#eq:mbch-successive}
sayısıdır. Bu, gönderici 2'nin sinyali yalnızca fazladan gürültü olduğunda gönderici 1 için kapasitedir. Demek ki alıcı önce $m_1$'i bulur ve $x_2^n$'yi gürültü sayar. O zaman $x_1^n(m_1)$'i bilir, onu çıkarır ve $m_2$'yi gönderici 1 yokmuş gibi bulur. Buna **ardışık çözme** (successive decoding) denir.

Bu, ispattaki rastgele kodlar için, $R_1 < c - b$ ve $R_2 < b$ olan bütün oranlarda işe yarar. Birinci adım $q_2(y_i - x_{1i})$ ile $q(y_i)$'yi karşılaştırır. Gerçek kelime için $\log \frac{q_2(y_i - x_{1i})}{q(y_i)}$ toplamının ortalaması $n (J_3 - J_2)$'dir ve yanlış bir kelime için @eq:mbch-mean-one bu iki yoğunlukla geçerlidir. İkinci adım, ispatın ikinci testidir. İki köşe arasındaki noktalar, ispattaki ortak çözücüyü ya da köşeler arasında zaman paylaşımını gerektirir.

::: example ex:mbch-two-phones (İki telefon)
@fig:mbch-gaussian içindeki gibi $P_1 = P_2 = 10$ ve $N = 1$ olsun. O zaman $a = b = C(10) = 1.730$ ve $c = C(20) = 2.196$'dır. Köşeler $(1.730, 0.466)$ ve $(0.466, 1.730)$'dur, çünkü $C(\frac{10}{11}) = 0.466$'dır.

Telefonlar, her biri zamanın yarısını alarak sırayla konuşursa bir telefon kendi sırasında 20 gücünü kullanabilir, çünkü kısıt bütün kelime içindir. Her biri $\frac12 C(20) = 1.098$ alır ve toplam 2.196'dır. Bu, beşgenin en büyük toplamıdır. Donanım her adımda yalnızca 10 gücüne izin veriyorsa her telefon $\frac12 C(10) = 0.865$ alır.
:::

::: figure fig:mbch-gaussian {fig=p5-mbch-gaussian width=0.8}
$P_1 = P_2 = 10$ ve $N = 1$ için bölge. Eğri, zamanın $\lambda$ payı gönderici 1'in olmak üzere, sırayla konuşmanın verdiği çiftleri gösterir. Üst kenara bir noktada değer. Kesikli doğru, her adımda 10 gücüyle sırayla konuşmayı gösterir.
:::

Sırayla konuşmak ne zaman hiçbir şey kaybettirmez? Zamanın $\lambda \in (0, 1)$ payıyla gönderici 1'in kendi sırasındaki gücü $\frac{P_1}\lambda$'dır ve oranların toplamı şunu sağlar:
$$ \lambda \, C\Big( \frac{P_1}{\lambda N} \Big) + (1 - \lambda) \, C\Big( \frac{P_2}{(1 - \lambda) N} \Big) \le C\Big( \frac{P_1 + P_2}N \Big) $$ {#eq:mbch-turns}
Bu, @prop:jensen-finite sonucudur. $C$ fonksiyonu kesin içbükeydir, demek ki eşitlik $\frac{P_1}\lambda = \frac{P_2}{1 - \lambda}$, yani $\lambda = \frac{P_1}{P_1 + P_2}$ gerektirir. Demek ki sırayla konuşmak en büyük toplama tam olarak bir noktada ulaşır. Bu noktada zayıf telefon, zamanın ve bitlerin küçük payını alır. Mesajının en son bulunduğu köşe ise, aynı toplamla, ona tam oranını verir.

::: check chk:mbch-gaussian-mac
1. $N = 1$, $P_1 = 3$ ve $P_2 = 12$ olsun. Üç sınırı ve iki köşeyi bulun.
2. @ex:mbch-two-phones içinde bir telefon kendi sırasında gücünün iki katını neden kullanabilir?
3. Karşıt, mesajların bağımsız olduğunu nerede kullanır?
4. Soru 1'in değerleri için hangi $\lambda$ payı sırayla konuşmayı en büyük toplama ulaştırır? Göndericiler hangi oranları alır?
:::
