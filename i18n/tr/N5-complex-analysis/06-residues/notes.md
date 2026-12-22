---
title: Notlar
source: content/N5-complex-analysis/06-residues/notes.md
source_hash: "51a83c7f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Leonhard Euler, $\sum \frac{1}{n^2} = \frac{\pi^2}{6}$ toplamını 1740'ta basılan bir makalede buldu [@euler1740b]. $\sin x$ fonksiyonunun köklerini bir polinomun kökleriyle karşılaştırdı ve çarpımın yakınsadığını ispatlamadan $1 - \frac{x^2}{n^2 \pi^2}$ çarpanlarını çarptı. @prop:res-basel aynı değeri $\frac{\pi \cot \pi z}{z^2}$ fonksiyonunun rezidülerinden verir. Bölüm 11 ise sinüsün çarpımını ispatlar.

Augustin-Louis Cauchy, rezidü sözcüğünü ve rezidü hesabını 1826 tarihli *Exercices de mathématiques* adlı eserinin birinci cildinde ortaya koydu [@cauchy1826]. Bunu gerçek integralleri ve serilerin toplamlarını hesaplamak için, ayrıca rasyonel fonksiyonları basit kesirlere ayırmak için kullandı. Onun rezidüsü, $f(a + \varepsilon)$ açılımında $\frac{1}{\varepsilon}$'nun katsayısıydı. Bu da @def:res-residue ile verilen tanımdır.

Camille Jordan, @thm:res-jordan-lemma ile verilen kestirimi *Cours d'analyse* adlı eserinin ikinci basımında ispatladı [@jordan1894]. Lemma o zamandan beri onun adını taşır. Dragoslav Mitrinović ile Jovan Kečkić'in kitabı [@mitrinovic1984] bu bölümün yöntemlerini ve çok daha fazlasını, her birinin tarihiyle birlikte, rezidülerle hesaplanmış geniş bir integral ve toplam listesiyle derler.

## Buradan nereye

Bölüm 7, rezidü teoremini $\frac{f'}{f}$ logaritmik türevine uygular ve argüman ilkesini ve Rouché teoremini elde eder. Bölüm 11, $\pi \cot \pi z$ ifadesini basit kesirlerin toplamı olarak yazar. Bölüm 12, gama fonksiyonunun yansıma formülü için @prop:res-keyhole ile verilen anahtar deliği integralini, zeta fonksiyonunun değerleri için de @sec:res-sums içindeki toplamları kullanır. @sec:res-fourier içindeki Fourier integralleri, Fourier dönüşümünün genel olarak incelendiği N8'de yeniden karşımıza çıkar. P1'de @ex:res-cauchy-fourier ile verilen integral, Cauchy dağılımının karakteristik fonksiyonudur.

## Başka kitaplar

[@ahlfors1979, Bölüm 4], rezidü teoremini döngüler için ispatlar ve kuvvetler ile logaritmalar için anahtar deliğiyle aynı integral sınıflarını hesaplar. [@steinshakarchi2003, Bölüm 3], teoremi oyuncak konturlarla ispatlar, $\frac{\pi}{\sin \pi a}$ değerini bir dikdörtgenle hesaplar ve bundan gama fonksiyonunun yansıma formülünü türetir. [@needham2023], rezidüleri $\bar f$ vektör alanının resimleriyle açıklar. Mathlib'de $n = -1$ için @prop:cint-circle-powers, `circleIntegral.integral_sub_inv_of_mem_ball` olarak bulunur. Gauss integrali ve Fourier dönüşümü `integral_gaussian` ve `fourierIntegral_gaussian` olarak, Basel toplamı `hasSum_zeta_two` ve `riemannZeta_two` olarak, $\pi \cot \pi z$ ifadesinin basit kesirleri ise `cot_series_rep` olarak bulunur [@mathlib2026]. Rezidü teoreminin kendisi, @thm:res-residue-theorem biçiminde Mathlib'de yoktur.
