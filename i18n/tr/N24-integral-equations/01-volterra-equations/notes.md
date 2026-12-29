---
title: Notlar
source: content/N24-integral-equations/01-volterra-equations/notes.md
source_hash: "dd0bb332"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Vito Volterra teorisini 1896'da dört notta yayımladı. İlki, köşegen üzerinde 0 olmayan sürekli bir çekirdeği olan bir integralin tersini bulmakla başlar. @thm:volt-first-kind teoremindeki gibi birinci tür denklemi ikinci tür bir denkleme dönüştürür. Sonra bu denklemi yinelenmiş çekirdeklerle ve onların toplamıyla çözer. İkinci not, $0 < \lambda < 1$ ile $(x - y)^{-\lambda}$ çarpanı olan çekirdekleri ele alır; son ikisi ise çekirdeğin köşegenin bir noktasında sıfır olmasına izin verir. 1897 tarihli bir makale onları sürdürür [@volterra1897]. Hermann Brunner bu makaleleri anlatır. “Birinci tür Volterra integral denklemi” adının izini Traian Lalesco'nun 1908 tarihli bir eserine kadar sürer [@brunner2017].

Gösta Mittag-Leffler, $E_\alpha(x)$ fonksiyonunu 1903 tarihli bir notta yeni bir fonksiyon olarak sundu. Einar Hille ve Jacob Tamarkin 1930'da onun, çekirdeği $(t - s)^{\beta - 1}$ olan denklemi çözdüğünü buldu [@gorenflomainardi1997].

Raymond Paley ve Norbert Wiener Volterra denklemini, Fourier dönüşümleri üzerine dizilerinin Not VII'sinde ele aldı [@paleywiener1933]. @sec:volt-paley-wiener kısmının teoremi, iki yönüyle birlikte, orada zaten vardır. Sonra onu kitaplarına koydular [@paleywiener1934]. Israel Gelfand'ın normlu halkalar teorisi 1941'de geldi [@gelfand1941]; demek ki @sec:volt-paley-wiener kısmındaki, karakterlerle yapılan ispat daha sonraki bir ispattır.

William Feller yenileme teorisinin integral denklemini 1941'de inceledi [@feller1941]. David Blackwell'in, yoğunluğu olmayan dağılımlar için teoremi 1948'dendir [@blackwell1948].

## Buradan nereye

Bölüm 2, $\int_0^t$'nin yerine sabit bir aralık üzerindeki bir integral koyar. O zaman yinelenmiş çekirdeklerin serisi yalnızca küçük çekirdekler için yakınsar ve rezolvent çekirdeği, $\lambda$'nın iki tam fonksiyonunun bir oranı olur. Bölüm 4, çekirdeği $(t - s)^{-\alpha}$ olan birinci tür denklemi, yani Abel denklemini çözer. Bölüm 9, yarı doğru üzerindeki evrişimi, geleceğe de bakan bir çekirdekle ele alır. @thm:volt-paley-wiener teoreminin koşulu orada bir dolanım sayısıyla geri gelir. Bölüm 12, @alg:volt-trapezoid gibi kuralları inceler.

## Başka kitaplar

[@gripenberg1990] temel başvuru eseridir. Bölüm 2 ve 3'ünde evrişim denklemleri, Paley ve Wiener tipinde birkaç teoremle birlikte vardır; Bölüm 9'unda ise genel çekirdekler vardır. [@brunner2017], tarih üzerine birçok notu olan bir giriştir. [@kress2014], Volterra denklemlerini bu cildin öteki denklemlerinin yanına koyar. [@gorenflo2020], Mittag-Leffler fonksiyonu üzerine bir kitaptır.

Mathlib'de [@mathlib2026] Grönwall eşitsizliği, `gronwallBound` fonksiyonu ve `norm_le_gronwallBound_of_norm_deriv_right_le` teoremiyle, diferansiyel biçiminde vardır. @prop:volt-convolution-resolvent önermesinin arkasındaki seri, tam bir normlu halkanın bir elemanı için `isUnit_one_sub_of_norm_lt_one`'dır. Beta integrali `Complex.betaIntegral`'dir ve @eq:volt-beta-integral, `Complex.Gamma_mul_Gamma_eq_betaIntegral`'den çıkar. Bir grup üzerindeki evrişim `MeasureTheory.convolution`'dır. Mathlib'de Volterra denklemleri, Mittag-Leffler fonksiyonu, Paley ve Wiener'in bunlar üzerine teoremi ve yenileme teorisi yoktur.
