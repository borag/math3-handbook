---
title: "Üst sınır, ana çizgileriyle"
source: content/F13-proof-theory/12-beyond-predicativity/05-impd-upper.md
source_hash: "51d6af09"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathsf{ID}_1$ hangi ordinallere ulaşamaz? Bu kısım cevabın nasıl bulunduğunu anlatır ve hiçbir üst sınır ispatlamaz. İki teoremi kaynaklarıyla ifade edilir ve kitabın hiçbir ispatı onları kullanmaz. Yöntem Buchholz'a aittir ve Freund'u izleriz [@freund2022, Kısım 5-7].

## Bölüm 4'ün durduğu yer

$\mathsf{ID}_1$'in $\mathrm{TI}_\sqsubset(X)$'i ispatladığını varsayalım. $X$'in yerine $\sqsubset$ bağıntısının $\mathrm{Acc}$ işaretini koyun. @eq:impd-id-closed gereğince $\mathrm{Acc}$ ilerleyicidir, dolayısıyla $\mathsf{ID}_1$ her sayının $\mathrm{Acc}$'de olduğunu ispatlar. @sec:gent-boundedness kısmındaki gibi, bu sayıların aşamaları için bir sınırı sonsuz dallı bir türetimden okumak istiyoruz.

$I_A$ işareti hangi kuralları alır? @eq:impd-id-closed aksiyomu “$A(I_A, t)$'den $I_A(t)$'yi çıkarın” kuralını düşündürür. Şimdi $I_A(t)$ üzerinde bir kesmeye bakın. @lem:gent-reduction yöntemi onun yerine $A(I_A, t)$ üzerinde bir kesme koyar; bu, $I_A$'yı yine içeren *daha uzun* bir formüldür. Rank artar ve tümevarım çöker.

Bu yüzden aşamalara ad veririz. Her $\alpha \le \Omega$ için bir $I^{< \alpha}$ işareti vardır ve $I^{< \Omega}$, $I_A$'yı temsil eder. @prop:impd-stages gereğince iki kural vardır:

1. *bir* $\gamma < \alpha$ için $A(I^{< \gamma}, t)$'den $I^{< \alpha}(t)$'yi çıkarın;
2. *bütün* $\gamma < \alpha$ için $\neg A(I^{< \gamma}, t)$'den $\neg I^{< \alpha}(t)$'yi çıkarın.

$I^{< \alpha}(t)$'nin rankı $\omega \cdot \alpha$ ise bütün öncüllerin rankları daha küçüktür ve $I_A(t)$'nin rankı $\Omega$'dır. Ama şimdi $\neg I_A(t)$'nin bir türetiminin her $\gamma < \Omega$ için bir öncülü vardır. Yüksekliği $\Omega$'dan büyük olabilir ve böyle bir sınır sayılabilir sıralamalar hakkında bir şey söylemez. @eq:impd-id-closed aksiyomu için bir kural daha gerekir:

3. $A(I^{< \Omega}, t)$'den $I^{< \Omega}(t)$'yi çıkarın, ama yalnızca en az $\Omega$ olan bir yükseklikte.

Bu kuralın öncülünün rankı sonucununkinden büyük olabilir. Demek ki eski yöntem kesme rankını $\Omega + 1$'e kadar indirir, daha aşağı indirmez.

## Az öncül gerektiren bir kesme

Böyle bir türetim bu kadar büyük kalmak zorunda mıdır?

::: example ex:impd-collapse-cut (“7 söylentiyi duyar” üzerinde bir kesme)
$A$, @eq:impd-rumor-formula içindeki formül olsun ve $t = 7$ olsun. Sol tarafta $\Gamma, I^{< \Omega}(7)$'nin bir türetimi durur. Bu türetim 1, 2 ve 7'nin tur 0, 1 ve 2'de girdiğini kullanır. Demek ki yalnızca $A(I^{< 2}, 7)$'ye ihtiyacı vardır ve aynı türetim $\Gamma, I^{< 3}(7)$'yi verir.

Sağ tarafta $\Gamma, \neg I^{< \Omega}(7)$'nin bir türetimi durur ve son adımı kural 2'dir. Her $\gamma < \Omega$ için bir $\Gamma, \neg A(I^{< \gamma}, 7)$ öncülü vardır. $\gamma = 0, 1, 2$ öncüllerini tutar, öbürlerinin hepsini atarız. Kalan üçü $\Gamma, \neg I^{< 3}(7)$'yi verir. Şimdi $I^{< 3}(7)$ üzerinde bir kesme $\Gamma$'yı verir (@fig:impd-operator). Kesme formülünün rankı $\Omega$'ydı, şimdi $\omega \cdot 3$'tür.
:::

::: figure fig:impd-operator {fig=f13-impd-operator width=0.95}
Solda, her $\gamma < \Omega$ için bir öncülü olan, $I^{< \Omega}(7)$ üzerindeki kesme, sağda onun yerini alan, $I^{< 3}(7)$ üzerindeki kesme. Sol öncül, sağdaki öncüllerden kaçının gerektiğini söyler.
:::

İspatın tamamı bu yolla gider. Soldaki $I^{< \Omega}(t)$ formülü pozitiftir, dolayısıyla içinde hiçbir şey $\alpha = \Omega$ ile kural 2'yi istemez. Demek ki bu türetim sayılabilir yapılabilir; yüksekliği $\delta < \Omega$ olsun. Kural 1 için tanıkları $\delta$'dan küçükse $I^{< \delta}(t)$'yi ispatlar. Ondan sonra sağ tarafın yalnızca $\delta$'nın altındaki öncüllere ihtiyacı vardır. $\neg I^{< \Omega}(t)$ formülü gitmiştir ve bu tarafla sürdürebiliriz.

## Denetim altındaki ordinaller

$\delta$ ne kadar büyüktür? Yükseklikleri sayılabilir yüksekliklere götüren ve sıralarını koruyan bir fonksiyon yoktur, çünkü çok fazla yükseklik vardır. Ama $\psi$, *kurulan* ordinallerin sırasını korur: $\xi < \alpha$ ordinali $C(\alpha)$'daysa $\psi(\xi) < \psi(\alpha)$'dır. Bu yüzden yalnızca, her ordinalin, bulunduğu yerde bilinenlerden kurulduğu türetimlere izin verilir.

Bir $\mathcal{H}$ *operatörü*, bir $X$ ordinal kümesini bir $\mathcal{H}(X)$ kümesine, yani $X$'ten belirli bir yolla kurulabilen ordinallere götürür. Yüksekliği $\alpha$, kesme rankı $\rho$ olan ve $\mathcal{H}$ ile *denetimli* bir türetim için $\mathcal{H} \vdash^{\alpha}_{\rho} \Gamma$ yazarız. Bu, $\alpha$'nın ve $\Gamma$'nın $I^{< \gamma}$ işaretlerindeki bütün $\gamma$'ların $\mathcal{H}(\emptyset)$'da olduğu anlamına gelir. Öncüllerde de, bir değişiklikle, aynısı geçerlidir. Çok sayıda öncülü olan bir kuralın $\gamma$ numaralı öncülünde $\gamma$ da bilinir ve ordinaller $\mathcal{H}(\{ \gamma \})$'da olmalıdır. Kural 1'de $\gamma$ tanığı $\mathcal{H}(\emptyset)$'da ve yükseklikten küçük olmalıdır.

Freund'un $\vartheta$ fonksiyonunun değerleri sayılabilirdir ve görevi bizim $\psi$'mizinkiyle aynıdır, ama başka bir fonksiyondur. Onun $\mathcal{H}_\eta(X)$ kümesi, $X$'ten ve $\Omega$'dan toplamlarla, $\omega$'nın kuvvetleriyle ve $\xi \le \eta$ için $\vartheta(\xi)$ ile kurulabilen her şeyi içerir [@freund2022, Tanım 3.10]. Buradaki bütün ordinaller $\varepsilon_{\Omega + 1}$'in altındaki gösterimlerdir.

::: theorem thm:impd-collapsing (Çökertme) {lean="none: stated without proof"}
$\Gamma$, hiçbir formülünde $\neg I^{< \Omega}(t)$ geçmeyen bir sekuent olsun. $\mathcal{H}_0 \vdash^{\beta}_{\Omega + 1} \Gamma$ ise şu geçerlidir:
$$ \mathcal{H}_{\eta} \vdash^{\vartheta(\eta)}_{\vartheta(\eta)} \Gamma \qquad \text{burada } \eta = \omega^{\beta} . $$ {#eq:impd-collapsing}
:::

Teorem burada ispatlanmaz. [@freund2022, Teorem 6.7] teoreminin $\alpha = 0$, $X = \emptyset$ durumudur. Oradaki ispat, genel durum için $\beta$ üzerinde bir tümevarımdır ve ana adımı örneğimizdeki adımdır.

## Sınır

Adımları bir araya getirelim. $\mathsf{ID}_1$ her sayının $\mathrm{Acc}$'de olduğunu ispatlasın. İspatı, yüksekliği $\varepsilon_{\Omega + 1}$'in altında ve kesme rankı $\Omega + m$ olan bir türetime dönüşür. Eski yöntem kesme rankını $\Omega + 1$'e indirir ve yükseklik $\varepsilon_{\Omega + 1}$'in altında kalır. Sonra @thm:impd-collapsing, sayılabilir $\delta = \vartheta(\eta)$ yüksekliğinde bir türetim verir. Demek ki bütün sayıların aşamaları $\delta$'nın altındadır ve $\sqsubset$'nin tipi en çok $\delta$'dır. Bütün bu $\delta$'lar [[bachmann-howard-ordinal|Bachmann-Howard ordinalinin]] altındadır.

::: theorem thm:impd-upper ($\mathsf{ID}_1$'in ordinali) {lean="none: stated without proof"}
$\mathsf{ID}_1$'in ispat teorisi ordinali, $\psi(\varepsilon_{\Omega + 1})$ Bachmann-Howard ordinalidir.
:::

@sec:impd-lower bir yarısını ispatlar; bu, @thm:impd-lower teoremidir. Öbür yarısı ordinalin daha büyük olmadığını söyler ve burada ispatlanmaz. Derleme makalesi teoremi bir $\psi_{\Omega_1}$ fonksiyonuyla ifade eder [@rathjensieg2024, Tanım 5.11 ve Teorem 5.12]. Onun tanımında daha çok işaret, $\Omega_2, \Omega_3, \dots$, vardır, ama bunların verdiği her şey en az $\varepsilon_{\Omega + 1}$'dir ve daha küçük bir ordinal kurmaya yardım etmez. Demek ki bütün $\alpha \le \varepsilon_{\Omega + 1}$ için $\psi_{\Omega_1}(\alpha) = \psi(\alpha)$'dır. İlk çözümleme 1972'de Howard'a dayanır. Freund üst yarının şu biçimini ispatlar [@freund2022, Teorem 7.3]: Teori, onun $\Omega$'nın altındaki gösterimlerinin iyi sıralı olduğunu ispatlamaz. Teoremi parametresiz Π¹₁ kavraması hakkındadır ve Teorem 4.5'i onu $\mathsf{ID}_1$'den oraya taşır. İki kaynak da $\mathsf{ID}_1$'i $X$ işareti olmadan tanımlar. Bu kısmın başındaki yerine koyma, bizim tanımımızdan onlarınkine geçiş adımıdır.

::: check chk:impd-upper

1. Kural 3, @thm:impd-collapsing teoreminin verdiği türetimlerde neden geçmez?
2. Örneği $t = 28$ için yeniden yapın. $I^{< \Omega}(28)$'in yerini hangi kesme formülü alır ve sağdaki öncüllerin kaçı tutulur?
3. @thm:impd-collapsing içindeki $\Gamma$'da neden $\neg I^{< \Omega}(t)$ geçmemelidir?
:::
