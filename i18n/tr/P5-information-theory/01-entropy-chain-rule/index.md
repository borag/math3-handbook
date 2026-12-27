---
title: Entropi ve zincir kuralı
source: content/P5-information-theory/01-entropy-chain-rule/index.md
source_hash: "66a03f76"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir yarış bitti ve siz orada değildiniz. Bir arkadaşınız kazananı biliyor ve sorularınızı evet ya da hayır diye yanıtlıyor. Kaç soruya ihtiyacınız var? Sekiz at varsa üç soru her zaman yeter: her yanıt aday listesini yarıya indirebilir. Ama bir atın yarışların yarısını kazandığını, dört atın ise neredeyse hiç kazanmadığını varsayın. O zaman önce favoriyi sormalısınız. @fig:entr-questions soruların iyi bir sırasını gösteriyor. Bu sıra ortalama olarak iki soru gerektirir ve hiçbir sıra daha azını gerektirmez.

::: figure fig:entr-questions {fig=p5-entr-questions width=1}
Kazanma olasılıkları $\frac12$, $\frac14$, $\frac18$, $\frac1{16}$ ve dört kez $\frac1{64}$ olan sekiz at için sorular. Yuvarlak düğüm bir sorudur, kutu ise olasılığıyla birlikte bir attır. Favori bir sorudan sonra, şansı az olan bir at altı sorudan sonra bulunur.
:::

İki sayısı yarıştaki olasılıklara aittir, başka hiçbir şeye değil. 1948'de Claude Shannon, her olasılık listesi için böyle bir sayı veren bir formül buldu ve bu sayıya entropi adını verdi [@shannon1948]. Bu bölüm bir rastgele değişkenin entropisini tanımlar ve sonraki bütün bölümlerin kullandığı birkaç kuralı ispatlar. Bunların merkezinde zincir kuralı vardır: bir ikili hakkındaki belirsizlik, birinci parça hakkındaki belirsizlik ile birinciyi bildiğinizde ikinci parça hakkında kalan ortalama belirsizliğin toplamıdır.

Bölüm daha sonra formülün kendisine döner. Shannon, birim seçimi farkıyla yalnızca bu formülü bırakan kısa bir doğal koşullar listesi buldu. Son kısım formülü bir deneyde test eder. Hilesiz bir madenî paranın atışlarından, olasılıkları verilmiş rastgele bir harfi olabildiğince ucuza üretiriz. Ortalama atış sayısı en az entropi kadardır ve en iyi yöntem entropi artı 2'nin altında kalır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sonlu bir dağılımın, bir ortak tablonun ve doğal sayılar üzerindeki basit dağılımların entropisini hesaplamak;
- Gibbs eşitsizliğini ispatlamak ve ondan $0 \le H(X) \le \log |\mathcal{X}|$ sınırlarını eşitlik durumlarıyla birlikte türetmek;
- zincir kuralını ikililer için, $n$ değişken için ve bir koşul altında kullanmak;
- koşullamanın entropiyi artıramayacağını ispatlamak ve tek bir gözlemin sizi yine de daha az emin kılabilmesinin nedenini açıklamak;
- Shannon teoreminin dört koşulunu ifade etmek ve bunların formülü bir çarpan farkıyla belirlediğini ispatlamak;
- bir karışımın entropisini iki taraftan sınırlamak;
- verilen bir dağılım için en iyi yazı tura atışı ağacını kurmak ve ortalama atış sayısını hesaplamak.

## Ön koşullar

P1'den kesikli rastgele değişkenler ile bunların ortak ve koşullu dağılımları (@def:rv-discrete, @def:jd-joint-pmf, @def:conditional-pmf), bağımsızlık (@def:independent-random-variables) ve bir değişkenin fonksiyonunun beklenen değeri (@thm:lotus) gerekir. N1'den logaritma (@prop:log-rules), negatif olmayan terimli seriler (@prop:ser-nonneg-bounded, @thm:comparison-test) ve sürekli fonksiyonlar gerekir. $\ln$ yazdığımız yerler dışında bütün logaritmalar 2 tabanındadır. Bölümün programları `examples/P5/entropy/` klasöründedir.
