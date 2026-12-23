---
title: "Kapasiteye doğru"
source: content/D5-coding-theory/13-list-decoding/08-ldec-limits.md
source_hash: "72aea341"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:ldec-capacity gereğince büyük alfabeler üzerinde, konumların $1 - R$'ye yakın bir kesrine kadar hataya izin veren kodlar vardır. Guruswami-Sudan algoritması $1 - \sqrt{R}$'ye ulaşır. $R = 1/4$'te bunlar $0.75$ ve $0.5$'tir. Bu kısım, aradaki boşluk hakkında bilinenleri ispatsız olarak ifade eder.

## Daha iyi iki aile

::: proposition prop:ldec-parvaresh-vardy (Parvaresh ve Vardy, ispatsız) {lean="none: the codes of Parvaresh and Vardy are not in Mathlib; the book gives no proof"}
Her $m \ge 1$ tam sayısı için, büyüyen alfabeler üzerinde, $0 < R < 1/m$ olmak üzere oranı $R$ olan ve konumların, şu sayının altındaki her kesrine kadar hata için polinom zamanda listeyle çözülen kod aileleri vardır:
$$ 1 - (mR)^{m/(m+1)} . $$ {#eq:ldec-parvaresh-vardy}
:::

Bir kod kelimesi her noktada, birbirine bağlı $m$ polinomun değerlerini verir. $m = 2$ için kesir yalnızca $R < 1/16$ için $1 - \sqrt{R}$'den büyüktür. Demek ki bu kodlar [@parvaresh2005] düşük oranlarda yarar sağlar.

Guruswami ve Rudra, Reed-Solomon kodunu değiştirir. $\gamma$, $\mathbb{F}_q$'nun bir ilkel elemanı olsun ve $m$, $n = q - 1$'i bölsün. $m$ parametreli *katlanmış* kodun iletileri aynıdır, yani $\deg f < k$ olan $f$'lerdir. Harfleri şu sütunlardır:
$$ \bigl( f(\gamma^{jm}), f(\gamma^{jm+1}), \dots, f(\gamma^{jm+m-1}) \bigr) , \qquad 0 \le j < n/m , $$ {#eq:ldec-folded}
burada alfabe $\mathbb{F}_q^m$'dir (@fig:ldec-folded).

::: figure fig:ldec-folded {fig=d5-ldec-folded width=0.8}
$\mathbb{F}_{17}$ üzerinde $m = 4$ ve $n = 16$ ile katlama. Ardışık dört değer tek bir harf olur. Aynı sütundaki dört hata şimdi yalnız bir yanlış harftir.
:::

Oran değişmez. Bir çözücü, aynı sütundaki değerlerin birbiriyle ilişkili olmasını kullanabilir: bunlar $f(x), f(\gamma x), f(\gamma^2 x), \dots$'in aynı noktadaki değerleridir.

::: proposition prop:ldec-folded (Guruswami ve Rudra, ispatsız) {lean="none: the theorem of Guruswami and Rudra on folded codes is not in Mathlib; the book gives no proof"}
$0 < R < 1$ ve $\varepsilon > 0$ olsun. Oranı en az $R$ olan ve konumların $1 - R - \varepsilon$ kesrine kadar hatadan listeyle çözülen bir katlanmış Reed-Solomon kodları ailesi vardır. Süre, listenin büyüklüğü ve alfabenin büyüklüğü uzunluğa göre polinomdur.
:::

$\varepsilon$ küçüldükçe bu polinomların dereceleri büyür [@guruswamirudra2008]. P19 (Modern Kodlama Teorisi) cildi bu kodları ele alır.

## Reed-Solomon kodlarının kendisi

Reed-Solomon kodları $1 - \sqrt{R}$'den iyi midir? Bu, $\alpha_i$ noktalarına bağlıdır. $\mathbb{F}_{2^h}$'nin $n = 2^h$ noktasının hepsini ve $k = n^{1 - \varepsilon}$ boyutunu alın; böylece $R$ oranı 0'a yakınsar. O zaman, sonsuz çoklukta $n$ ve bazı $y$'ler için, $y$ ile en az $n R^{1/2 + \varepsilon}$ yerde uyuşan kod kelimelerinin listesi $n$'nin her polinomundan uzundur [@kumarronzewi2026]. Johnson yarıçapı $n R^{1/2}$ yere karşılık gelir. Büyüklüğü $n$'ye göre doğrusal olan bir cisimdeki rastgele noktalar için kod, yüksek olasılıkla kapasiteye ulaşır [@alrabiah2025]. Bu sonuç listeleri sınırlar ve bir algoritma vermez. 2026 tarihli bir ön baskı, asal cisimler üzerinde, her sabit oran ve noktaların bütün seçimleri için kapasiteye yaklaşan polinom zamanlı bir algoritma verir [@brakensiek2026].

## Listelerin başka kullanımları

- *Yumuşak bilgi.* Bir alıcı çoğu zaman her harften ne kadar emin olduğunu bilir. Koetter ve Vardy, bir konuma, katlılıkları $\beta$'nın olasılığıyla büyüyen birkaç $(\alpha_i, \beta)$ noktası verir [@koettervardy2003]. @thm:ldec-multiplicity teoreminin ispatı aynı kalır: $y = f(x)$ eğrisi üzerindeki katlılıkların toplamı $D$'yi aşmalıdır.
- *Liste kurtarma.* Her konumun, örneğin bir iç çözücüden (Kısım 7.6) gelen, kısa bir olası harfler listesi olsun. Toplam $N$ tane $(\alpha_i, \beta)$ noktasıyla, denklemlerin sayımında $n$ yerine $N$ koyun. O zaman @alg:ldec-gs, $r$ yeterince büyükse, noktaların $t > \sqrt{N(k - 1)}$ tanesinden geçen bütün $f$'leri bulur. D16 (Sözderastgelelik) bunu rastgelelik çıkarıcıları kurmak için kullanır.
- *Hadamard kodları.* $\operatorname{RM}(1, m)$ kodunun göreli uzaklığı $1/2$'dir ve $J_2(1/2) = 1/2$'dir. Goldreich ve Levin'in algoritması, alınan kelimeden farklı olduğu konumların kesri en çok $1/2 - \varepsilon$ olan bütün kod kelimelerini listeler (Kısım 9.7) [@goldreichlevin1989].

## Ele almadıklarımız

Hızlı interpolasyonu, iki değişkende genel çarpanlara ayırmayı, cebirsel geometri kodlarını listeyle çözmeyi ve listelerin büyüklüğü için alt sınırları dışarıda bıraktık.

İkili kodlar için bir soru açık kalır. @thm:ldec-capacity gereğince oranı $1 - h(\rho)$'ya yakın olan ve listeleri kısa olan kodlar vardır. Bu kapasiteye ulaşan, listeyle verimli bir çözücüsü olan hiçbir açık aile bilinmiyor [@kumarronzewi2026].

::: check chk:ldec-limits
1. $R = 1/64$ için hataların kesirlerini karşılaştırın: tek türlü çözme, Guruswami-Sudan ve $m = 2$ ile @eq:ldec-parvaresh-vardy.
2. @fig:ldec-folded içinde, 0, 1, 2 ve 3 konumlarındaki hatalardan katlanmış kodun hangi yanlış harfleri gelir? Ya 0, 4, 8 ve 12'deki hatalardan?
3. 32 konumun her birinin iki olası harfi vardır, dolayısıyla $N = 64$'tür. $k = 4$ olsun ve $r$ büyük olsun. $f$, 64 noktanın kaçından geçmelidir?
:::
