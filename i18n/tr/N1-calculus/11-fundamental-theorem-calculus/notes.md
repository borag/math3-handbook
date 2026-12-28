---
title: Notlar
source: content/N1-calculus/11-fundamental-theorem-calculus/notes.md
source_hash: "1ca7454b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Teğetler ile alanlar arasındaki bağ 1660'larda birkaç biçimde ortaya çıktı. Newton'un Cambridge'deki hocası Isaac Barrow, 1670 tarihli geometri derslerinde bunun geometrik bir sürümünü ispatladı. Isaac Newton kuralı 1665 ve 1666 yıllarında buldu ve 1669 tarihli *De analysi* adlı eserinde yazdı: bir alanın büyüme hızı, eğrinin ordinatıdır [@oconnor2000n]. Gottfried Wilhelm Leibniz ise kurala 1675'te kendi gösterimiyle ulaştı. Bu gösterimde $\int$ ince şeritlerin toplamı, $d$ ise bir farktır, öyle ki $d \int y \, dx = y \, dx$ olur [@oconnor1998l]. İkisi için de integral, türevin tersiydi ve teorem, ispatlanacak bir teoremden çok bir hesaplama yöntemiydi [@stillwell2010, Bölüm 9].

Alan olarak logaritma, kalkülüsten daha eskidir. Grégoire de Saint-Vincent 1647'de $y = 1/x$ hiperbolünün altında $[1, b]$ ve $[a, ab]$ aralıkları üzerindeki alanların eşit olduğunu gösterdi. @fig:ftc-log-product bunu gösterir. Alphonse Antonio de Sarasa 1649'da bu alanların bu yüzden logaritma gibi davrandığını belirtti. Sonra Newton ve Nicholas Mercator onları serilerle hesapladı.

Augustin-Louis Cauchy, 1823 tarihli derslerinde sürekli bir fonksiyonun integralini toplamların limiti olarak tanımladı. Sonra teoremin iki biçimini bizim yaptığımıza çok benzer biçimde ispatladı [@grabiner1983]. Birinci biçimi integralin ortalama değer özelliğiyle, ikinci biçimi ise @rem:ftc-second-from-first içindeki gibi birinci biçimden ispatladı. İntegralin kendine ait bir tanımı olunca teorem, varsayımlara ihtiyaç duyan bir önermeye dönüştü. Vito Volterra 1881'de sınırlı bir türevin Riemann integrallenebilir olmak zorunda olmadığını gösterdi [@oconnor2013v]. Bu, @exr:ftc-volterra alıştırmasıdır. Henri Lebesgue 1902 tarihli tezinde, kendi integraliyle ikinci biçimin türevlenebilir ve türevi sınırlı olan her fonksiyon için geçerli olduğunu gösterdi [@lebesgue1902]. [@bressoud2008], bu örneklerin Riemann'dan Lebesgue'e nasıl götürdüğünü anlatır.

## Buradan nereye

Bölüm 12, bir integral tablosu kurmak için ters türevleri, kısmi integrasyonu ve değişken değiştirmeyi kullanır ve integrali sonsuz aralıklara ve sınırsız fonksiyonlara genişletir. Bölüm 13, ters türevi kapalı biçimde olmayan integralleri sayısal kurallarla hesaplar ve @exr:ftc-taylor-integral içindeki Taylor kalanının integral biçimi bunların hata sınırlarını verir. Bölüm 14, bir limitin türevinin ne zaman türevlerin limiti olduğunu sorar ve birinci biçim bunun araçlarından biridir. Bölüm 16, $\exp$ fonksiyonunu serisiyle, $\ln$ fonksiyonunu ise onun tersi olarak tanımlar ve @prop:antiderivatives-differ-by-constant ile $\ln = \ell$ olduğunu ispatlar. N2, eğrisel integraller için temel teoremi ispatlar. Green, Stokes ve Gauss teoremlerini de basit bölgeler, yüzeyler ve cisimler için ispatlar ve genel biçimlerini ifade eder. Bunlar, ikinci biçimin çok değişkenli sürümleridir. Ölçü ve integrasyon cildi, ikinci biçimi Lebesgue integrali için ispatlar ve hangi fonksiyonların kendi türevlerinin integrali olduğunu inceler.

## Başka kitaplar

[@spivak2008, Bölüm 14, 18 ve 19] iki biçimi de ispatlar, logaritmayı bizim yaptığımız gibi bir integral olarak tanımlar ve teknikler üzerine uzun bir bölüm içerir. [@abbott2015, Bölüm 7] iki biçimi de @thm:ftc-first ve @thm:ftc-second ile aynı varsayımlarla ispatlar. [@rudin1976, Bölüm 6] bunları Riemann-Stieltjes integrali için ispatlar. [@hairer2008, Bölüm II] tarihi Newton ve Leibniz'den Cauchy'ye kadar izler ve özgün hesaplamaların çoğunu verir.
