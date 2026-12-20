---
title: Notlar
source: content/N1-calculus/12-techniques/notes.md
source_hash: "0bb9dc26"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Gottfried Wilhelm Leibniz ve Johann Bernoulli, 1702 ve 1703 yıllarında rasyonel fonksiyonların integrali üzerine yazdılar. Paydayı çarpanlara, kesri de basit parçalara ayırdılar, tıpkı @thm:partial-fractions içindeki gibi. Leibniz, $x^4 + a^4$ ifadesinin gerçek ikinci dereceden çarpanlara ayrıldığından kuşku duydu ve bunu, bazı rasyonel fonksiyonların yeni aşkın fonksiyonlara ihtiyaç duyduğunun bir işareti saydı. Oysa $x^4 + a^4 = (x^2 + \sqrt 2 a x + a^2)(x^2 - \sqrt 2 a x + a^2)$ olur. Soru, Euler'in ve daha sonra Gauss'un her gerçek polinomun birinci ve ikinci dereceden gerçek çarpanlara ayrıldığını ispatlamasıyla çözüldü.

John Wallis çarpımını 1656'da *Arithmetica Infinitorum* adlı eserinde buldu [@wallis1656]. Tam sayı $n$ değerleri için $(1 - x^2)^n$ eğrisinin altındaki alanları biliyordu. Bunlar bizim $W_{2n+1}$ sayılarımızdır. Dörtte bir dairenin alanını, yani $n = \frac12$ durumunu istiyordu. Değeri, bilinen durumlar arasında ara değer bularak tahmin etti ve bizim anladığımız anlamda bir ispat vermedi. Onun çarpımı, yalnızca rasyonel sayılarla çalışan, $\pi$ için bulunmuş ilk sonsuz çarpımdır.

Leonhard Euler, 1734'te yazdığı bir makalede $H_n - \ln n$ ifadesinin bir sabite yöneldiğini gösterdi ve bu sabiti beş ondalık basamağa kadar hesapladı [@euler1740]. Daha sonra bir toplamı bir integralle karşılaştırma yöntemini, bu tür birçok sabiti hesaplamak için kullandı. $\gamma$ sayısının rasyonel olup olmadığı hâlâ bilinmiyor. [@havil2003], $\gamma$ sayısının hikâyesini anlatır. Colin Maclaurin integral testini 1742 tarihli *Treatise of Fluxions* adlı eserinde ifade etti ve Augustin-Louis Cauchy ona @thm:integral-test içindeki biçimi verdi.

Euler gama fonksiyonunu Christian Goldbach'a yazdığı 1729 ve 1730 tarihli iki mektupta buldu. Önce onu bir sonsuz çarpım olarak, sonra @eq:tech-gamma eşitliğindekine yakın bir integral olarak yazdı [@davis1959]. Adrien-Marie Legendre ona 19. yüzyılın başlarında adını ve $\Gamma$ harfini verdi.

Abraham de Moivre, binom katsayılarını şans soruları için inceledi. 1730 dolaylarında $n!$ sayısının, bir sayı olarak hesapladığı bir $C$ sabiti için $C \, n^{n + 1/2} e^{-n}$ değerine yakın olduğunu buldu [@oconnor2004m]. James Stirling aynı yıllarda, 1730 tarihli *Methodus Differentialis* adlı eserinde $C = \sqrt{2\pi}$ olduğunu buldu [@stirling1730]. De Moivre sonra bu formülü, binom dağılımını $e^{-x^2/2}$ eğrisiyle yaklaşık olarak göstermek için kullandı. Pierre-Simon Laplace, 1774 tarihli bir olasılık makalesinde $\int e^{-x^2} \, dx = \sqrt \pi$ sonucunu hesapladı [@laplace1986] ve normal dağılım olasılığın merkezî bir nesnesi oldu.

## Buradan nereye

Bölüm 13, $\int_0^1 e^{-x^2} \, dx$ gibi kapalı biçimde ters türevi olmayan integralleri sayısal kurallarla ve hata sınırlarıyla hesaplar. @thm:stirling ispatındaki yamuklar orada yamuk kuralı olarak geri döner. Bölüm 14, integral işareti altında türev almayı daha genel aileler için düzgün yakınsaklıkla ispatlar. Bölüm 15, $H_n$ ve $\ln n!$ için asimptotik serileri üreten Taylor serilerini verir ve Euler-Maclaurin formülü @thm:integral-test sonucunu bir açılıma dönüştürerek inceltir. Karmaşık analiz cildi, $\int_0^\infty \frac{\sin x}{x} \, dx = \frac\pi2$ gibi integralleri rezidülerle hesaplar ve $\Gamma$ fonksiyonunu karmaşık değişkenli bir fonksiyon olarak inceler. Olasılık cildi, normal dağılım için @thm:gaussian-integral sonucunu, binom dağılımının merkezî limit teoremi için de Stirling formülünü kullanır. Ölçü ve integrasyon cildi, has olmayan integrallerin çoğunu Lebesgue integralleriyle değiştirir ve bu bölümün limitlerini genel bir teoremin bir durumu hâline getirir.

## Başka kitaplar

[@spivak2008, Bölüm 19], integrasyonu basit kavramlarla ele alır; kısmi kesirler, birçok değişken değiştirme ve alıştırmalarda Wallis çarpımı vardır. [@abbott2015, Kısım 8.3 ve 8.4], bu bölümün tarzında gama fonksiyonunu kurar ve Stirling formülünü ispatlar. [@rudin1976, Bölüm 8], $\Gamma$ fonksiyonunun ana özelliklerini ve Stirling formülünü ispatlar. [@hairer2008, Bölüm II], Wallis'i, Euler'i ve Stirling'i özgün hesaplarıyla izler. [@graham1994, Bölüm 9], toplamları integrallerle @sec:tech-integral-test tarzında karşılaştırır ve $H_n$ ile $n!$ için asimptotik serileri verir. [@stillwell2010], Wallis çarpımını ve Euler'in çalışmalarını tarihsel bağlamlarına yerleştirir.
