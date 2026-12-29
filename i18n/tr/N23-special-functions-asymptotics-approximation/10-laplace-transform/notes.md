---
title: Notlar
source: content/N23-special-functions-asymptotics-approximation/10-laplace-transform/notes.md
source_hash: "91502a13"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Abel, verilen bir iniş süresine ait eğriyi 1823'te sordu [@oconnor1998ab] ve 1826'da bunu Almanca kısa bir makale izledi. Makale çekirdekte 0 ile 1 arasındaki her kuvvete izin verir, dolayısıyla @eq:lopc-abel denklemi orada bütün genelliğiyle vardır [@abel1826c].

Oliver Heaviside $p = \frac{d}{dt}$ ile bir sayıyla hesaplar gibi hesapladı. 1893'te fizikteki böyle operatörler üzerine, her $m$ için $p^m$ kuvvetleriyle ve ıraksak serilerle, bir makale yayımladı [@heaviside1893]. O zamanın tanıtım yazısı, böyle bir hesabın haklılığının ancak sonradan, sonucun doğruluğundan gelebileceğini söyler. Thomas John I'Anson Bromwich 1917'de bir gerekçe verdi. Başlangıç verileri belli olan doğrusal sistemleri karmaşık düzlemdeki integrallerle çözdü ve yönteminin Heaviside'ın operatörlerine denk olduğunu söyledi. Cauchy'nin böyle çözümleri çok önce önermiş olduğunu ekledi [@bromwich1917]. Dönüşümün çağdaş biçimi sanılabileceğinden daha gençtir. Heaviside'ın hesabından sonra mühendislerin olağan aracı oldu ve Deakin'in makaleleri bunun nasıl olduğunu anlatır [@deakin1982; @deakin1992].

Mathias Lerch 1892'de sürekli bir fonksiyonun dönüşümüyle belirlendiğini ispatladı. 1903'te, 0 olmadıkça dönüşümün pozitif sayıların sonsuz bir aritmetik dizisi üzerinde sıfır olamayacağını gösterdi. Aynı makalede, akıl yürütmenin dayandığı, polinomlar üzerine olan Weierstrass teoreminin yeni bir ispatı vardır [@lerch1903].

Emil Post türevli formülü 1930'da, $D = \frac{d}{dx}$ operatörünün $f(D)$ fonksiyonları üzerine uzun bir makalede buldu. Mertebesi tam sayı olmayan türevler için Leibniz, Liouville, Riemann ve Grünwald'e gönderme yapar ve Heaviside'ın matematiksel kesinlikle değil, fiziksel sezgiyle çalıştığını söyler [@post1930]. David Widder 1932'de koşulları zayıflattı ve @sec:lopc-monotone kısmının yaptığı gibi Bernstein teoremini formülden çıkardı [@widder1932]. Serge Bernstein incelemesini 1929'da yayımlamıştı [@bernstein1929]. Bütün mertebelerden farkları negatif olmayan fonksiyonlarla çalıştı; $s$'yi $-s$ ile değiştirmek bunlardan tümüyle monoton fonksiyonlara götürür. @exr:lopc-hausdorff alıştırmasındaki Hausdorff teoremi 1921'dendir [@hausdorff1921].

Titchmarsh evrişimler üzerine olan teoremini 1926'da, $\int_a^b e^{tz} f(t) \, dt$ fonksiyonlarının sıfırları üzerine bir teoremin uygulaması olarak buldu [@titchmarsh1926].

Talbot ve öğrencisi J. S. Green 1950'lerin ortasında bükülmüş bir kontur kullandı ve John Butcher aynı fikre bağımsız olarak ulaştı. Talbot'un makalesi 1979'da çıktı [@talbot1979]. Weideman ve Trefethen 2007'de en iyi parabolleri ve hiperbolleri hesapladı [@weidemantrefethen2007]. Konturların tarihçesi [@trefethenweideman2014, Kısım 16] içindedir.

## Buradan nereye

Bölüm 11, $x = e^{-t}$ değişken değiştirmesinden sonra 0'ın iki yanındaki Laplace dönüşümü olan Mellin dönüşümünü inceler. 0'daki tekilliğin @thm:lopc-large-time teoreminde yaptığı gibi, onun kutupları açılımlar verir. Bölüm 13 fonksiyonlara pozitif çekirdek dizileriyle yaklaşır ve Post-Widder formülü böyle bir dizinin örneğidir.

Bölüm 4'teki Karamata teoremi, @prop:lopc-limits önermesinin vermediği karşıt yöndür: işaret üzerine bir koşul altında, 0 yakınındaki $F(s)$'den büyük $t$ için $f(t)$'ye.

Olasılıkta, $f(t) \, dt$ yerine bir olasılık ölçüsüyle $F(s)$, bir $X \ge 0$ rastgele değişkeni için $e^{-sX}$'in beklenen değeridir. Bernstein teoremi hangi fonksiyonların böyle beklenen değerler olduğunu söyler. @exr:lopc-stable alıştırmasındaki $e^{-s^a}$ fonksiyonu kararlı bir dağılıma aittir. Evrim denklemleri teorisinde $\frac{1}{s - A}$, bir $A$ operatörü için $e^{tA}$'nın dönüşümüdür ve Post-Widder formülü $e^{tA} = \lim_{n \to \infty} \big( 1 - \frac tn A \big)^{-n-1}$ olur.

## Başka kitaplar

Widder'ın kitabı [@widder1941] klasik anlatımdır. Orada Bölüm 2'de yakınsaklık ve Lerch teoremi, Bölüm 4'te tümüyle monoton fonksiyonlar, Bölüm 7'de türevlerle ters çevirme vardır. Kitap, her sonlu aralıkta sınırlı değişimli bir $\alpha$ fonksiyonu için $\int e^{-st} \, d\alpha(t)$ ile çalışır; bu, bu bölümün fonksiyonlarını ve ölçülerini içerir. [@post1930] ve [@widder1932] makaleleri açık erişimlidir. Hesap için en iyi başlangıç, yamuk kuralı üzerine olan [@trefethenweideman2014] derleme makalesidir.

Mathlib'de [@mathlib2026] bir ters çevirme teoremiyle (`mellinInv_mellin_eq`) Mellin dönüşümü (`mellin`) ve evrişimler (`MeasureTheory.convolution`) vardır. Bütün türevleri negatif olmayan fonksiyonlar (`AbsolutelyMonotoneOn`) vardır, ama ölçüler üzerine olan Bernstein teoremi yoktur. $[0, T]$ üzerinde bir limit olarak Laplace dönüşümü, Lerch teoremi ve $\alpha$ mertebeli integral yoktur.
