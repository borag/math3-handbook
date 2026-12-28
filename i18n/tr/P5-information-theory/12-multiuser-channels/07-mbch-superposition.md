---
title: Kod kelimelerinden bulutlar
source: content/P5-information-theory/12-multiuser-channels/07-mbch-superposition.md
source_hash: "25a44b53"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir gönderici aynı sinyalle, zayıf alıcıya kaba bir mesaj, güçlü alıcıya ince bir mesaj verebilir. Bir tepedeki bir tabelayı düşünün. Uzaktan yalnızca rengi görünür. Yakından yazısı da okunur. Renk $m_2$ mesajını, yazı $m_1$'i taşır. Şimdi bu türden kod kelimeleri kuruyoruz.

## Rastgele kodlamanın iki adımı

Kanal, önceki kısımdaki gibi $X \to Y \to Z$ ile, bozunmuş olsun. Sonlu bir küme üzerinde bir $p(u)$ dağılımı ve girdi alfabesi üzerinde $p(x \mid u)$ dağılımları alın. O zaman $U \to X \to Y \to Z$'dir: $X$ verildiğinde çıktılar $U$'ya bağlı değildir. $U$ harfi gönderilmez. Yalnızca kodun bir aracıdır. $\mathcal{D}$, sonlu kümenin, $p(u)$'nun ve $p(x \mid u)$'nun en az bir seçimi için
$$ r_1 \le I(X; Y \mid U) , \qquad r_2 \le I(U; Z) $$ {#eq:mbch-degraded-pairs}
sağlayan, $\ge 0$ sayılardan oluşan bütün $(r_1, r_2)$ çiftlerinin kümesi olsun.

Her $m_2$ mesajı için, harfleri bağımsız ve dağılımları $p(u)$ olan bir $u^n(m_2)$ kelimesi çekin. Bu, bir bulutun merkezidir. Onun çevresinde her $m_1$ için, $i$ harfinin dağılımı $p(x \mid u_i(m_2))$ olan bir $x^n(m_1, m_2)$ kelimesi çekin. Bunun dışında bütün çekilişler bağımsızdır. Gönderici $x^n(m_1, m_2)$'yi iletir. Bu bir **süperpozisyon kodu**dur (superposition code) ve @fig:mbch-clouds küçük bir tanesini gösteriyor.

::: figure fig:mbch-clouds {fig=p5-mbch-clouds width=1.0 panels=2}
Solda: altışar kelimelik dört bulutu olan bir süperpozisyon kodu. Çarpılar $u^n(m_2)$ merkezleri, noktalar $x^n(m_1, m_2)$ kelimeleridir. Sağda: bir bulut. Zayıf alıcının çıktısı, gönderilen kelimenin çevresindeki büyük disktedir ve bu disk bütün bulutu içerir. Güçlü alıcının çıktısı küçük disktedir.
:::

::: theorem thm:mbch-degraded-coding (Bozunmuş bir yayın kanalı için kodlama) {lean="none: not in Mathlib"}
$W$ bozunmuş bir yayın kanalı olsun. $\mathcal{D}$'nin kapanışının her noktası, bütün mesaj çiftleri üzerinden ortalama hata için, kapasite bölgesindedir.
:::

::: proof
Kapasite bölgesi kapalıdır. Bu yüzden $(r_1, r_2) \in \mathcal{D}$ ve $0 < t < 1$ alın. $R_1 = t r_1$ ve $R_2 = t r_2$'nin ulaşılabilir olduğunu göstermek yeterlidir. $R_1 > 0$ ise $R_1 < I(X; Y \mid U)$'dur. $R_2 > 0$ ise $R_2 < I(U; Z)$'dir. $M_j = \lceil 2^{n R_j} \rceil$ ile bir süperpozisyon kodu çekin. Simetri gereğince bütün tablolar üzerinden ortalama hata her mesaj çifti için aynıdır, bu yüzden $(1, 1)$ gönderilsin. O zaman $n$ yerdeki $(U_i, X_i, Y_i, Z_i)$ harfleri $(U, X, Y, Z)$'nin bağımsız çekilişleridir.

*Zayıf alıcı*, $(u^n(m_2), z^n)$'nin @def:ccth-jointly-typical anlamında ortak tipik olduğu tek $m_2$'yi arar. Gerçek çift, 1'e yakınsayan bir olasılıkla tipiktir. $m_2 \ne 1$ için $U^n(m_2)$ kelimesi $Z^n$'den bağımsızdır. Demek ki @thm:ccth-joint-aep gereğince yanlış mesajlar hataya en çok $2^{n R_2} \, 2^{-n (I(U; Z) - 3 \varepsilon)}$ ekler.

*Güçlü alıcı*, $(u^n(m_2), x^n(m_1, m_2), y^n)$ üçlüsünün @eq:mbch-typical anlamında tipik olduğu tek $(m_1, m_2)$ çiftini arar. Gerçek üçlü yine 1'e yakınsayan bir olasılıkla tipiktir. İki tür yanlış çift vardır.

*Doğru bulut, yanlış kelime.* $m_1 \ne 1$ için, $U^n(1)$ ve $Y^n$'nin hangi değerleri verilirse verilsin, $X^n(m_1, 1)$ kelimesinin $i$ harfinin dağılımı $p(x \mid u_i)$'dir. @lem:mbch-conditional-typical gereğince bu kelimeler en çok $2^{n R_1} \, 2^{-n (I(X; Y \mid U) - 4 \varepsilon)}$ ekler.

*Yanlış bulut.* $m_2 \ne 1$ için $(U^n(m_2), X^n(m_1, m_2))$ kelime çifti, her $m_1$ için, $Y^n$'den bağımsızdır. $U$'nun yerine bir sabit, $X$'in yerine $(U, X)$ konunca lemma $I(U, X; Y) - 4 \varepsilon$ üssünü verir. Böyle çiftlerin sayısı en çok $2^{n R_2} M_1 \le 2 \cdot 2^{n (R_1 + R_2)}$'dir. Zincir kuralı (@thm:mutu-chain-rule) ve $U \to Y \to Z$ için veri işleme eşitsizliği (@thm:mutu-data-processing) gereğince
$$ I(U, X; Y) = I(U; Y) + I(X; Y \mid U) \ge I(U; Z) + I(X; Y \mid U) . $$ {#eq:mbch-cloud-exponent}
$R_2 > 0$ ise sağ taraf $R_1 + R_2$'den büyüktür; bu, $R_1 = 0$ iken de geçerlidir. $R_2 = 0$ ise yanlış bulut yoktur.

Demek ki küçük $\varepsilon$ için iki ortalama hata da 0'a yakınsar ve toplamları da öyledir. @eq:mbch-two-errors gereğince her $n$ için en az bir tablonun $e$ ortalama hatası bu toplamın üstünde değildir.
:::

İspat, “bozunmuş” olmanın neye yaradığını gösterir. Zayıf alıcı bulutları birbirinden ayırabilir. Güçlü alıcının kopyası daha iyidir, demek ki o da bulutları ayırabilir ve sonra bulutun içindeki kelimeleri görür. İki mesajı da öğrenir. Hiçbiri ötekinden iyi olmayan iki alıcı için birinci adım başarısız olabilir.

@sec:mbch-gaussian-mac ile bir benzerlik vardır. Güçlü alıcı önce, her yer için $I(U; Y)$ bitle, yalnızca $m_2$'yi, sonra $m_1$'i bulabilirdi. Bu yine ardışık çözmedir. Ama burada iki katmanı da tek bir gönderici yapar.

## İki ikili simetrik kanal için bulutlar

::: example ex:mbch-bsc-clouds (Yarıçapı beta olan bir bulut)
@ex:mbch-two-bsc örneğini $p_1 < p_2$ ile alın. $U$ hilesiz bir bit, $0 \le \beta \le \frac12$ olsun ve $X$, her biti $\beta$ olasılıkla ters çevrilmiş $U$ olsun. Bir bulutun bir kelimesi merkezden yaklaşık $\beta n$ yerde farklıdır.

$U$'dan $Z$'ye arka arkaya iki ikili simetrik kanal vardır ve birlikte gürültüleri $\beta * p_2$'dir. $U$'dan $Y$'ye gürültü $\beta * p_1$'dir. Demek ki $H(Y \mid U) = h(\beta * p_1)$ ve $H(Y \mid U, X) = H(Y \mid X) = h(p_1)$'dir; @eq:mbch-degraded-pairs şu olur:
$$ r_1 \le h(\beta * p_1) - h(p_1) , \qquad r_2 \le 1 - h(\beta * p_2) . $$ {#eq:mbch-bsc-pairs}
$\beta = 0$ için her bulut bir noktadır ve yalnızca zayıf alıcı bit alır. $\beta = \frac12$ için bulutlar her şeyi doldurur ve yalnızca güçlü alıcı bit alır.

$p_1 = 0.05$ ve $p_2 = 0.2$ olsun. İki kapasite 0.7136 ve 0.2781'dir (@prop:cpty-examples). $\beta = 0.1$ için gürültüler $\beta * p_1 = 0.14$ ve $\beta * p_2 = 0.26$'dır. Oranlar $h(0.14) - h(0.05) = 0.298$ ve $1 - h(0.26) = 0.173$'tür. Bu ne kadar iyidir? Zayıf alıcıya 0.173 veren sırayla konuşma, zamanın $0.173 / 0.2781 = 0.623$ parçasını onun için kullanır. Geri kalanında güçlü alıcı $0.377 \cdot 0.7136 = 0.269$ alır. Demek ki bulutlar güçlü alıcıya, zayıf alıcıya hiçbir maliyeti olmadan, $\%11$ daha fazlasını verir.
:::

Bu, olanaklı en iyi sonuç mudur? Zayıf alıcı kaybeder, çünkü bulutun içindeki seçim ona gürültü gibi görünür. Belki daha akıllıca bir bulut daha az zarar verir. Sonraki kısım böyle olmadığını gösteriyor.

::: check chk:mbch-superposition
1. İspattaki çözücüyle zayıf alıcı $m_1$ hakkında ne öğrenir?
2. $p_1 = 0.05$, $p_2 = 0.2$ ve $\beta = 0.3$ için oran çiftini bulun.
3. İspatın hangi adımı kanalın bozunmuş olduğunu kullanır?
4. $p_1 = 0$ ve $p_2 = 0.11$ olsun. $\beta = 0.11$ hangi iki oranı verir?
:::
