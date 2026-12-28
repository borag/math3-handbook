---
title: Neler biliniyor, neler açık
source: content/P5-information-theory/12-multiuser-channels/09-mbch-open.md
source_hash: "711b991a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir gönderici ve bir alıcı için teori tek bir sayı verir: kapasite. Üç ya da daha çok taraf için bilinen bölge azdır. Bu son kısım çözülmüş bir durum, bir sürpriz ve üç açık soru ekliyor.

## Normal gürültülü iki alıcı

Gönderici $x_1, \ldots, x_n$ gerçek sayılarını iletir. Yakındaki alıcı $Y_i = x_i + A_i$'yi, uzaktaki $Z_i = x_i + B_i$'yi görür. $A_i$'ler bağımsızdır ve dağılımları $\mathcal{N}(0, N_1)$'dir, $B_i$'ler bağımsızdır ve dağılımları $\mathcal{N}(0, N_2)$'dir ve $0 < N_1 < N_2$'dir. Gürültü mesajlara bağlı değildir. Kod, her mesaj çifti için $\sum_i x_i(m_1, m_2)^2 \le nP$ sağlamalıdır. Bu, her kelimenin bütünü için bir kısıttır. Daha önceki gibi $C(t) = \frac12 \log(1 + t)$'dir.

Bu, @sec:mbch-broadcast kısmındaki gibi, ama gerçek harfli bir yayın kanalıdır. @sec:mbch-superposition kısmının bulutları burada bir toplamdır. Gönderici, uzaktaki alıcı için güçlü bir sinyal ile yakındaki alıcı için zayıf bir sinyali, gücün $1 - \alpha$ ve $\alpha$ paylarıyla toplar.

::: proposition prop:mbch-gaussian-broadcast (Normal gürültülü iki alıcı) {lean="none: not in Mathlib"}
$0 \le \alpha \le 1$ için, aşağıdaki koşulu sağlayan her $R_1, R_2 \ge 0$ sayı çifti
$$ R_1 \le C\Big( \frac{\alpha P}{N_1} \Big) , \qquad R_2 \le C\Big( \frac{(1 - \alpha) P}{\alpha P + N_2} \Big) $$ {#eq:mbch-power-split}
ortalama hata için kapasite bölgesindedir.
:::

::: proof
Bölge kapalıdır ve sınırlar $\alpha$'ya göre süreklidir. Bu yüzden $0 < \alpha < 1$ olsun ve iki eşitsizlik de kesin olsun. Küçük bir $\delta > 0$ için $U$ ve $V$ bağımsız olsun; her biri @eq:gchn-sign-sum içindeki gibi $k$ hilesiz işaretten yapılsın ve kareler ortalamaları $(1 - \alpha) P - \delta$ ve $\alpha P - \delta$ olsun. $X = U + V$ koyun. $A$ ve $B$, $(U, V)$'den bağımsız ve yukarıdaki gibi gürültü olsun. @lem:mbch-normal-sums gereğince
$$ \begin{aligned} I_1 &= h(V + A) - h(A) , \\ I_2 &= h(X + B) - h(V + B) , \\ I_3 &= h(X + A) - h(A) \end{aligned} $$ {#eq:mbch-three-numbers}
üç sayısı, küçük $\delta$ ve büyük $k$ için, $C(\frac{\alpha P}{N_1})$'e, $C(\frac P{N_2}) - C(\frac{\alpha P}{N_2})$'ye ve $C(\frac P{N_1})$'e istediğimiz kadar yaklaşır. İkinci limit, @eq:mbch-power-split içindeki $R_2$ sınırıdır. Üçüncüsü
$$ C\Big( \frac P{N_1} \Big) = C\Big( \frac{\alpha P}{N_1} \Big) + C\Big( \frac{(1 - \alpha) P}{\alpha P + N_1} \Big) , $$
sayısıdır ve $N_1 < N_2$ olduğundan $R_1 + R_2$'den büyüktür. Demek ki $I_1 > R_1$, $I_2 > R_2$ ve $I_3 > R_1 + R_2$ olan $\delta$ ve $k$ sabitleyebiliriz.

*Kod.* $M_j = \lceil 2^{n R_j} \rceil$ olsun. Harfleri bağımsız ve $U$'nun dağılımına sahip $u^n(m_2)$ kelimeleri ile harfleri bağımsız ve $V$'nin dağılımına sahip $v^n(m_1, m_2)$ kelimeleri çekin. Kod kelimeleri $x^n(m_1, m_2) = u^n(m_2) + v^n(m_1, m_2)$'dir.

*Uzaktaki alıcı.* $g_2$ ve $q_2$, $V + B$ ve $X + B$'nin yoğunlukları olsun. Uzaktaki alıcı, aşağıdaki koşulu sağlayan ilk $m_2$'yi alır:
$$ \sum_{i=1}^n \log \frac{g_2(z_i - u_i(m_2))}{q_2(z_i)} > \log M_2 + n \varepsilon . $$ {#eq:mbch-far-test}
Gerçek $m_2$ için terimler bağımsızdır, ortalamaları $I_2$'dir ve varyansları sonludur. Yanlış bir $u^n(m_2)$ kelimesi $Z^n$'den bağımsızdır. @eq:mbch-mean-one içindeki gibi her $g_2 / q_2$ çarpanının ortalaması 1'dir, demek ki bütün yanlış kelimeler birlikte en çok $2^{-n \varepsilon}$ olasılıkla geçer.

*Yakındaki alıcı.* $g_1$ ve $q_1$, $V + A$ ve $X + A$'nın yoğunlukları olsun. Yakındaki alıcı, aşağıdaki koşulları sağlayan ilk $(m_1, m_2)$ çiftini alır:
$$ \sum_i \log \frac{\varphi_{N_1}(y_i - x_i)}{g_1(y_i - u_i)} > \log M_1 + n \varepsilon , \qquad \sum_i \log \frac{\varphi_{N_1}(y_i - x_i)}{q_1(y_i)} > \log (M_1 M_2) + n \varepsilon . $$ {#eq:mbch-near-tests}
Gerçek çift 1'e yakınsayan bir olasılıkla geçer, çünkü $I_1 > R_1$ ve $I_3 > R_1 + R_2$'dir. Yalnızca $m_1$ yanlışsa $v^n$ kelimesi $(u^n, y^n)$'den bağımsızdır ve onu birinci test durdurur. $m_2$ yanlışsa $x^n$ kelimesi $y^n$'den bağımsızdır ve onu ikinci test durdurur. Bu, @thm:mbch-gaussian-mac içindeki sayımdır.

*Güç.* $x^n$'nin bir harfinin kareler ortalaması $P - 2 \delta$'dır. Demek ki bir kelime kısıtı 0'a yakınsayan bir olasılıkla çiğner. @sec:mbch-gaussian-mac kısmındaki gibi, böyle mesaj çiftlerini hata sayar, ortalamadan daha kötü olmayan bir tablo seçer ve kısıtı aşan kelimelerin yerine 0 kelimesini koyarız. Alıcılar testlerinde eski kelimeleri korur.
:::

::: example ex:mbch-power-split (Yakındaki ve uzaktaki telefon)
$P = 10$, $N_1 = 1$ ve $N_2 = 5$ olsun. İki kapasite $C(10) = 1.730$ ve $C(2) = 0.792$'dir. $\alpha = 0.2$ ile yakındaki telefon $C(2) = 0.792$, uzaktaki $C(\frac87) = 0.550$ alır. Her adımda 10 gücüyle sırayla konuşmak, yakındaki 0.792 alırsa uzaktaki telefona yalnızca 0.429 verir. @ex:mbch-two-phones içindeki gibi her sıra ötekinin tasarruf ettiği gücü kullanırsa uzaktaki telefon en çok 0.443 alır.
:::

Önermenin çiftleri bütün bölgedir [@bergmans1974; @elgamalkim2010]. Bunu ispatsız ifade ediyoruz. Karşıtın ispatı, bu ciltte bulunmayan, vektörler için entropi gücü eşitsizliğini kullanır.

## Geri besleme iki göndericiye yardım eder

Tek gönderici için geri besleme kapasiteyi yükseltmez (@thm:cnvs-feedback). Gaarder ve Wolf 1975'te bunun iki gönderici için geçerli olmadığını buldu [@gaarderwolf1975]. Toplayıcı için planları şudur.

::: example ex:mbch-feedback (Geri beslemeli toplayıcı)
İki gönderici de her adımdan sonra çıktıyı görsün. Her birinin $k$ hilesiz biti vardır. İlk $k$ adımda bitlerini olduğu gibi gönderirler. Toplam 0 ya da 2 ise alıcı iki biti de bilir. $S$, toplamı 1 olan adımların sayısı olsun. Bu yerlerde alıcı yalnızca bitlerin farklı olduğunu bilir.

Her gönderici, geri beslemeden ötekinin bitlerini bulur. Demek ki şimdi ikisi de $S$ yerdeki Anna'nın bitlerini bilir. 0, 1 ve 2 toplamlarının her birini istediği gibi oluşturabilen tek bir gönderici gibi davranırlar ve bu $S$ biti, her adımda $\log 3 = 1.585$ bitle ve hatasız gönderirler.

Küçük bir $\varepsilon > 0$ sabitleyin ve bunun için $\lceil (\frac12 + \varepsilon) k / \log 3 \rceil$ adım kullanın. $S$'nin ortalaması $\frac k2$'dir, demek ki @thm:chebyshev-inequality gereğince $S > (\frac12 + \varepsilon) k$ olasılığı 0'a yakınsar. $k \to \infty$ ve $\varepsilon \to 0$ için her oran şu sayıya yaklaşır:
$$ \frac1{1 + \frac1{2 \log 3}} = 0.760 . $$ {#eq:mbch-feedback-rate}
1.520 toplamı, geri beslemesiz en büyük toplam olan 1.5'in üstündedir (@ex:mbch-adder-region).
:::

Geri besleme kanalı daha iyi yapmaz. Göndericilerin birlikte çalışmasını sağlar. İki alıcı için de yardımcı olabilir [@elgamalkim2010], ama kanal fiziksel olarak bozunmuşsa olamaz (@exr:mbch-feedback-degraded).

## Üç açık soru

Buradaki bütün cümleler 27 Aralık 2026'daki durumu betimler. Aşağıda adı geçen ön baskılar hakem incelemesinden geçmemiştir ve onları kullanmıyoruz.

*Genel olarak iki alıcı.* Kitaplarda herhangi bir yayın kanalının bölgesi için ispatlanmış bir formül yoktur. Katalin Marton 1979'da, bulutları içeren bir ulaşılabilir çiftler kümesi verdi [@marton1979] ve 2011 tarihli bir kitap bunun bütün bölge olup olmadığını açık bırakır [@elgamalkim2011]. Ağustos 2026 tarihli bir ön baskı, bazı kanallar için bölgenin kesin olarak daha büyük olduğunu iddia ediyor [@huangliu2026]. Aralık 2026 tarihli bir ön baskı, herhangi bir yayın kanalının bölgesi için bir formül iddia ediyor [@saleksmith2026].

*Yolda bir yardımcı.* Aktarma kanalında üçüncü bir istasyon göndericiyi duyar ve alıcıya yardım eder. Edward van der Meulen bu kanalı 1971'de ortaya koydu [@vandermeulen1971]. Thomas Cover ve Abbas El Gamal 1979'da bozunmuş aktarma kanalları için kapasiteyi buldu ve genel sınırlar verdi [@covergamal1979]. Kapasite genel olarak bilinmiyor. Eylül 2026 tarihli bir ön baskı, önerilen bir formüle bir karşıörnek veriyor [@shiu2026].

*Birbirini rahatsız eden iki çift.* Girişim kanalında iki göndericinin her birinin kendi alıcısı vardır ve her alıcı yanlış göndericiyi de duyar. Bilinen en iyi genel kodlama yöntemi, Te Sun Han ve Kingo Kobayashi'nin 1981 tarihli yöntemidir [@hankobayashi1981; @elgamalkim2010]. Chandra Nair, Lingxiao Xia ve Mehdi Yazdanpanah 2015'te, bazı kanallar için bunun bütün bölgeye ulaşmadığını gösterdi [@nairxia2015]. Normal gürültü için, ilk kez Ocak 2025'te yayımlanan ve son kez Kasım 2026'da değiştirilen bir ön baskı, rahatsız edici sinyal zayıfsa bu yöntemin en iyi olduğunu iddia ediyor [@khandani2025].

::: check chk:mbch-open
1. $P = 10$, $N_1 = 1$, $N_2 = 5$ ve $\alpha = 0.5$ olsun. @prop:mbch-gaussian-broadcast hangi oran çiftini verir?
2. @eq:mbch-far-test içinde $g_2$ neden normal bir yoğunluk değildir?
3. @ex:mbch-feedback içinde alıcı ilk $k$ adımdan sonra neyi bilir ve ne eksiktir?
4. İki normal alıcı için karşıt bu bölümde ispatlanıyor mu?
:::
