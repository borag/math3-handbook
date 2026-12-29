---
title: "Veblen fonksiyonları"
source: content/F13-proof-theory/11-predicativity/02-pdic-veblen.md
source_hash: "d95322b4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:pdic-opening kısmındaki tabloda her sayı için bir fonksiyon vardır: Her biri, kendisinden bir öncekinin yerinden oynatmadığı ordinalleri listeler. Şimdi her $\alpha$ *ordinali* için bir $\varphi_{\alpha}$ fonksiyonu istiyoruz. Doğrudan önünde bir fonksiyon yokken $\varphi_{\omega}$ neyi listelemelidir?

## Bütün fonksiyonlar birden

Ordinaller üzerindeki bir $f$ fonksiyonunun, kesin artan ve sürekli ise *normal* olduğunu (@def:tfr-normal), $f(\xi) = \xi$ olan bir $\xi$ ordinalinin ise $f$'nin bir *sabit noktası* olduğunu anımsayın. Cevap, önceki bütün fonksiyonların ortak sabit noktalarını istemektir.

::: definition def:pdic-veblen ($\varphi_{\alpha}$ fonksiyonları) {lean="none: planned as a tie to Ordinal.veblen of Mathlib"}
$\varphi_0(\beta) = \omega^{\beta}$ olsun. $\alpha > 0$ için $C_{\alpha}$, *bütün* $\gamma < \alpha$ için $\varphi_{\gamma}(\xi) = \xi$ olan bütün $\xi$'lerin sınıfı olsun. O zaman $\varphi_{\alpha}(\beta)$, $C_{\alpha}$'nın, bütün $\beta' < \beta$ için $\varphi_{\alpha}(\beta')$'den büyük olan en küçük elemanıdır. $\varphi_{\alpha}$'lara **Veblen fonksiyonu** (Veblen function) denir.
:::

Demek ki $\varphi_{\alpha}(0), \varphi_{\alpha}(1), \dots$, $C_{\alpha}$'nın sırasıyla listesidir. $C_1$, $\omega$'nın kuvvetini alan fonksiyonun sabit noktalarının sınıfıdır, dolayısıyla $\varphi_1(\beta) = \varepsilon_{\beta}$'dır. $C_2$'de $\varphi_0$ ile $\varphi_1$'in ortak sabit noktaları vardır. $\varphi_1$'e bakmak yeterlidir, çünkü $\varphi_1$'in bir sabit noktası $\varphi_1$'in bir değeridir ve $\varphi_0$ bu değerleri yerinden oynatmaz. $C_{\omega}$ için tek başına hiçbir fonksiyon yeterli değildir.

Tanım, listenin hiç bitmediğinin bir ispatını gerektirir. Her ordinalin üstünde $C_{\alpha}$'nın elemanlarına ihtiyacımız vardır.

::: theorem thm:pdic-veblen-normal (Fonksiyonlar vardır ve normaldir) {lean="none: planned as a tie to Ordinal.isNormal_veblen of Mathlib"}
Her $\alpha$ için $\varphi_{\alpha}$ fonksiyonu bütün ordinaller için tanımlıdır ve normaldir. $\alpha > 0$ için değerleri tam olarak $C_{\alpha}$'nın elemanlarıdır.
:::

::: proof
$\alpha$ üzerinde tümevarımla. $\alpha = 0$ için bu, @prop:oar-exp-laws önermesidir. $\alpha > 0$ olsun ve teorem bütün $\gamma < \alpha$ için geçerli olsun.

1. *Her $\xi$'nin üstünde $C_{\alpha}$'nın bir elemanı vardır.* Şöyle tanımlayalım:
$$ \delta_0 = \xi + 1 , \qquad \delta_{n + 1} = \sup_{\gamma < \alpha} \varphi_{\gamma}(\delta_n) , \qquad \delta = \sup_n \delta_n . $$
Normal bir fonksiyon için $\zeta \le \varphi_{\gamma}(\zeta)$'dır (@ex:tfr-increasing), dolayısıyla $\delta_0 \le \delta_1 \le \dots$ olur. $\gamma < \alpha$ olsun. $\varphi_{\gamma}(\delta) = \delta$ olduğunu gösteririz. Bir $n$ için $\delta_{n + 1} = \delta_n$ ise dizi orada kalır ve $\delta = \delta_n \le \varphi_{\gamma}(\delta_n) \le \delta_{n + 1} = \delta$ olur. Değilse dizi kesin artar, dolayısıyla $\delta$ bir limittir. $\varphi_{\gamma}$ sürekli olduğundan
$$ \delta \le \varphi_{\gamma}(\delta) = \sup_n \varphi_{\gamma}(\delta_n) \le \sup_n \delta_{n + 1} = \delta . $$

2. *$C_{\alpha}$'nın elemanlarından oluşan boş olmayan bir kümenin supremumu $C_{\alpha}$'nın bir elemanıdır.* Tek tek her $\varphi_{\gamma}$ için bu, @thm:tfr-fixed-point içindeki madde 2'dir.
3. *$\varphi_{\alpha}$ tanımlıdır ve normaldir.* Adım 1 gereğince tanımın istediği en küçük eleman vardır ve $\varphi_{\alpha}$ kesin artandır. $\lambda$ bir limit olsun. Adım 2 gereğince $\sigma = \sup_{\beta < \lambda} \varphi_{\alpha}(\beta)$, $C_{\alpha}$'dadır. $\beta < \lambda$ olan her $\varphi_{\alpha}(\beta)$'dan büyüktür ve daha küçük hiçbir ordinal öyle değildir. Demek ki $\varphi_{\alpha}(\lambda) = \sigma$'dır.
4. *$C_{\alpha}$'daki her $\xi$ bir değerdir.* $\xi \le \varphi_{\alpha}(\xi)$ olduğundan $\xi \le \varphi_{\alpha}(\beta)$ olan en küçük bir $\beta$ vardır. O zaman $\xi$, bütün $\beta' < \beta$ için $\varphi_{\alpha}(\beta')$'den büyüktür, dolayısıyla tanım $\varphi_{\alpha}(\beta) \le \xi$ verir.
:::

Adım 1, @thm:tfr-fixed-point ispatının aynı anda birçok fonksiyon için yapılmış biçimidir. $\alpha$'nın bir limit olup olmadığını sormaz. @fig:pdic-veblen ilk üç fonksiyonu gösterir.

::: figure fig:pdic-veblen {fig=f13-pdic-veblen width=0.98}
$\varphi_0$, $\varphi_1$ ve $\varphi_2$ fonksiyonlarının değerleriyle üç doğru. Resim ölçekli değildir. Her doğru, üstündeki doğrunun yalnızca bazı noktalarını, üstündeki fonksiyonun yerinden oynatmadıklarını tutar. Kesikli bir çizgi iki sıradaki aynı ordinali birleştirir. Her noktanın altında, gri renkle, argümanı yazar.
:::

Şu üç olguyu sürekli kullanacağız.

$$ \varphi_{\gamma}(\varphi_{\alpha}(\beta)) = \varphi_{\alpha}(\beta) \quad \text{şunlar için: } \gamma < \alpha , \qquad \alpha \le \varphi_{\alpha}(0) , \quad \beta \le \varphi_{\alpha}(\beta) . $$ {#eq:pdic-two-facts}

Birincisi tanımın kendisidir, sonuncusu ise her normal fonksiyon için geçerlidir. Ortadaki için $\gamma < \alpha$ olsun. Tümevarımla $\gamma \le \varphi_{\gamma}(0)$'dır ve $0 < \varphi_{\alpha}(0)$'dır, dolayısıyla $\gamma \le \varphi_{\gamma}(0) < \varphi_{\gamma}(\varphi_{\alpha}(0)) = \varphi_{\alpha}(0)$ olur. $\alpha$'nın altındaki bütün ordinaller $\varphi_{\alpha}(0)$'ın altındadır ve bu, $\alpha \le \varphi_{\alpha}(0)$ verir.

Özellikle her $\varphi_{\alpha}(\beta)$ değeri $\omega$'nın bir kuvvetidir, çünkü $\alpha > 0$ ise $\varphi_0$ onu yerinden oynatmaz. Demek ki $\varphi_{\alpha}(\beta)$'nın altındaki ordinallerin sonlu bir toplamı $\varphi_{\alpha}(\beta)$'nın altındadır. Aşağıdaki tabloda ilk değerler vardır. Sonraki kısımlar bu tabloya geri döner.

| | $0$'da | $1$'de | $2$'de | $\omega$'da |
| --- | --- | --- | --- | --- |
| $\varphi_0$ | $1$ | $\omega$ | $\omega^2$ | $\omega^{\omega}$ |
| $\varphi_1$ | $\varepsilon_0$ | $\varepsilon_1$ | $\varepsilon_2$ | $\varepsilon_{\omega} = \sup_n \varepsilon_n$ |
| $\varphi_2$ | $\varepsilon_0, \varepsilon_{\varepsilon_0}, \dots$ dizisinin limiti | $\xi = \varphi_2(0) + 1$ için $\xi, \varepsilon_{\xi}, \varepsilon_{\varepsilon_{\xi}}, \dots$ dizisinin limiti | $\xi = \varphi_2(1) + 1$ için aynısı | $\sup_n \varphi_2(n)$ |

## İki değeri karşılaştırma

$\varphi_{\alpha}(\beta)$ ile $\varphi_{\gamma}(\delta)$'dan hangisi daha büyüktür? İndisler farklıysa, indisi küçük olan fonksiyon öbür değeri yerinden oynatmaz. Demek ki onu iki yandan da kaldırabiliriz.

::: proposition prop:pdic-compare (Üç durum) {lean="none: planned as a tie to Ordinal.veblen_lt_veblen_iff of Mathlib"}
Bütün ordinaller için, $\varphi_{\alpha}(\beta) < \varphi_{\gamma}(\delta)$ ancak ve ancak şunlardan biri geçerliyse geçerlidir:

1. $\alpha = \gamma$ ve $\beta < \delta$, ya da
2. $\alpha < \gamma$ ve $\beta < \varphi_{\gamma}(\delta)$, ya da
3. $\alpha > \gamma$ ve $\varphi_{\alpha}(\beta) < \delta$.

Değerleri ve argümanları karşılaştırdığı dört yerde $<$ yerine $=$ konursa ifade yine doğrudur.
:::

::: proof

1. $\varphi_{\alpha}$ fonksiyonu kesin artandır.
2. $\alpha < \gamma$ olsun. @eq:pdic-two-facts gereğince $\varphi_{\gamma}(\delta) = \varphi_{\alpha}(\varphi_{\gamma}(\delta))$'dır. Demek ki $\varphi_{\alpha}(\beta)$'yı $\varphi_{\alpha}(\varphi_{\gamma}(\delta))$ ile karşılaştırırız ve bu, $\beta$ ve $\varphi_{\gamma}(\delta)$ argümanları için durum 1'dir.
3. $\alpha > \gamma$ olsun. O zaman $\varphi_{\alpha}(\beta) = \varphi_{\gamma}(\varphi_{\alpha}(\beta))$'dır ve $\varphi_{\alpha}(\beta)$'yı $\delta$ ile karşılaştırırız.
:::

@fig:pdic-compare içinde üç durum yan yanadır.

::: figure fig:pdic-compare {fig=f13-pdic-compare width=0.95}
İndisler eşitse argümanlar belirler. Farklıysa, indisi büyük olan değer olduğu gibi kalır ve öbürünün argümanıyla karşılaştırılır. Her durumun altında bir örnek vardır.
:::

::: example ex:pdic-compare-two (İki karşılaştırma)

1. $\varphi_1(\varphi_2(0) + 1)$ ile $\varphi_2(1)$'i karşılaştırın. Soldaki indis daha küçüktür, bu yüzden durum 2, $\varphi_2(0) + 1$ ile $\varphi_2(1)$'i karşılaştırır. İkincisi $\varphi_2(0)$'ın üstünde bir limittir, dolayısıyla daha büyüktür. Demek ki $\varphi_1(\varphi_2(0) + 1) < \varphi_2(1)$ olur.
2. $\varphi_1(\varphi_2(0))$ ile $\varphi_2(0)$'ı karşılaştırın. Durum 2, $\varphi_2(0)$ ile $\varphi_2(0)$'ı karşılaştırır. Bunlar eşittir, dolayısıyla iki değer de eşittir.
:::

Daha büyük bir indis hiçbir zaman daha küçük bir değer vermez: $\alpha \le \gamma$ ise, $\alpha < \gamma$ için $\beta \le \varphi_{\gamma}(\beta)$'dan $\varphi_{\alpha}(\beta) \le \varphi_{\alpha}(\varphi_{\gamma}(\beta)) = \varphi_{\gamma}(\beta)$ elde edilir. İkinci örneğin gösterdiği gibi iki değer eşit olabilir.

## Kendisine ihtiyaç duyan ilk ordinal

::: definition def:pdic-gamma-zero ($\Gamma_0$ ordinali) {lean="none: planned as a tie to Ordinal.gamma of Mathlib"}
$\varphi_{\alpha}(0) = \alpha$ olan en küçük $\alpha$ ordinaline **Γ₀** denir; formüllerde $\Gamma_0$ yazılır.
:::

::: proposition prop:pdic-gamma-closed ($\Gamma_0$'a nasıl ulaşılır) {lean="none: planned as a tie to Ordinal.veblen_gamma_zero and Ordinal.lt_gamma_zero of Mathlib"}

1. $\gamma_0 = 0$ ve $\gamma_{n + 1} = \varphi_{\gamma_n}(0)$ olsun. O zaman $\Gamma_0$ vardır ve $\gamma_0 < \gamma_1 < \gamma_2 < \dots$ dizisinin limitidir.
2. $\alpha$ ve $\beta$, $\Gamma_0$'ın altındaysa $\alpha + \beta$ ve $\varphi_{\alpha}(\beta)$ da öyledir.
:::

::: proof

1. $\alpha < \alpha'$ ise $\varphi_{\alpha}(0) < \varphi_{\alpha}(\varphi_{\alpha'}(0)) = \varphi_{\alpha'}(0)$ olur. $\gamma_0 = 0 < 1 = \gamma_1$ olduğundan dizi kesin artar. $\Gamma$ onun limiti olsun. Önce $\Gamma$'nın $C_{\Gamma}$'da olduğunu gösterelim. $\alpha < \Gamma$, örneğin $\alpha < \gamma_n$ olsun. $m \ge n$ için $\varphi_{\alpha}$, $\gamma_{m + 1} = \varphi_{\gamma_m}(0)$ ordinalini yerinden oynatmaz. Demek ki süreklilik gereğince $\varphi_{\alpha}(\Gamma) = \sup_m \gamma_{m + 1} = \Gamma$'dır. Dolayısıyla $\varphi_{\Gamma}(0) \le \Gamma$ olur, çünkü $\varphi_{\Gamma}(0)$, $C_{\Gamma}$'nın en küçük elemanıdır. @eq:pdic-two-facts gereğince $\Gamma \le \varphi_{\Gamma}(0)$'dır. Hiçbir $\alpha < \Gamma$ bu özelliği taşımaz: $\gamma_n \le \alpha < \gamma_{n + 1}$ olan $n$'yi alın; o zaman $\alpha < \gamma_{n + 1} = \varphi_{\gamma_n}(0) \le \varphi_{\alpha}(0)$ olur. Demek ki $\Gamma = \Gamma_0$'dır.
2. Madde 1 gereğince $\Gamma_0 = \varphi_{\Gamma_0}(0)$'dır, dolayısıyla $\varphi_{\alpha}$, $\Gamma_0$'ı yerinden oynatmaz. Bu yüzden $\varphi_{\alpha}(\beta) < \varphi_{\alpha}(\Gamma_0) = \Gamma_0$ olur. $\Gamma_0$, $\omega$'nın bir kuvveti olduğundan toplamlar onun altında kalır.
:::

Dizi $0$, $1$, $\varepsilon_0$, $\varphi_{\varepsilon_0}(0)$ ile başlar, ardından $\varphi_{\varphi_{\varepsilon_0}(0)}(0)$ gelir. Madde 2, @sec:pdic-opening kısmındaki sözün kesin biçimidir: 0'dan başlayan ve toplamları ve zaten elde olan herhangi bir indisle $\varphi_{\alpha}$ fonksiyonlarını kullanan biri, $\Gamma_0$'ın altındaki ordinallerin dışına hiç çıkmaz. Sonraki kısım, bunların her birine ulaşıldığını gösterir.

$\Gamma_0$ işareti her zaman bu ordinaldir. İndissiz $\Gamma$ harfi, önceki bölümlerdeki gibi, bir formül listesidir.

::: check chk:pdic-veblen

1. $\varphi_2(3)$, $\varphi_1(\varphi_2(3) + 1)$ ve $\varphi_0(\varphi_2(3))$'ü sıralayın.
2. $\varphi_3(0)$'ın altındaki hangi ordinaller $\varphi_1(\varphi_2(\beta))$ biçimindedir?
3. $\Gamma_0$ neden $\varphi_{\varepsilon_{\omega}}(\varepsilon_{\omega} + 5)$'ten büyüktür?
:::
