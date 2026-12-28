---
title: Notlar
source: content/S18-exponentials-and-logarithms/07-logarithms/notes.md
source_hash: "517d1d72"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Logaritma, işi kolaylaştırmak için icat edildi. 16. yüzyılın gökbilimcileri ve denizcileri her gün uzun sayıları elle çarpıyordu. İskoç toprak sahibi John Napier, çarpımı toplama çeviren bir yöntem için yaklaşık yirmi yılını harcadı [@hobson1914]. 1614'te bu yöntemi Latince olarak, *Mirifici logarithmorum canonis descriptio* adıyla, yani “logaritmaların harika kuralının betimlemesi” adıyla yayımladı ve kitaba kendi sayılarının bir tablosunu ekledi [@napier1614]. Sözcüğü Yunanca *logos* (oran) ve *arithmos* (sayı) sözcüklerinden türetti [@miller2026l]. Napier'in logaritmaları bizimkiler değildi: bizim anladığımız anlamda bir tabanları yoktu ve gökbilimde kullanılan sinüsler için kurulmuşlardı.

Londra'daki Gresham College'da geometri profesörü olan Henry Briggs kitabı okudu ve Napier ile görüşmek için 1615'te Edinburgh'a gitti. Briggs 10 tabanlı logaritmaları önerdi, Napier ise 1'in logaritmasının 0 olmasını önerdi. Bu, @sec:logd-common-natural kısmındaki onluk logaritmayı verdi. 1624'te Briggs, 1'den 20 000'e ve 90 000'den 100 000'e kadar olan doğal sayıların onluk logaritmalarını 14 ondalık basamakla yayımladı [@oconnor1999bg]. Üç yüzyıldan uzun bir süre boyunca onluk logaritma tabloları ve @fig:logd-common içindeki ölçeğe sahip iki cetvelden oluşan hesap cetveli (@fig:logd-slide-rule), mühendislerin araçları oldu [@smithsonian2026b].

::: figure fig:logd-slide-rule {fig=s18-logd-slide-rule width=1}
Hesap cetveli, uzunlukları toplayarak çarpar. Her ölçek $y$ sayısını başlangıcından $\log y$ uzaklığa koyar. Üst ölçek, 1'i alt ölçeğin 2'sinin üstüne gelecek biçimde kaydırılır. O zaman üst ölçeğin 3'ü, $2 \cdot 3$ çarpımı olan 6'nın üstüne gelir. Bunun nedeni, Bölüm 8'deki $\log 2 + \log 3 = \log 6$ kuralıdır.
:::

Napier ve Briggs logaritmayı bir üs olarak düşünmedi, çünkü kesirli ve gerçek sayı üsler henüz kullanımda değildi. Modern tanımı Euler, 1748 tarihli Introductio adlı eserinde verdi [@euler1748, Bölüm 6; @euler1748bruce, Kısım 102]: $a^z = y$ ise $z$, $y$'nin $a$ tabanına göre logaritmasıdır. Euler her pozitif sayının bir logaritması olduğunu, @thm:logd-exists teoremindeki gibi, gösterdi ve doğal logaritma için $e$ tabanını kullandı. “log” kısaltması 17. yüzyılın başında, “ln” ise 19. yüzyılda ortaya çıktı. Bugün de kitaplar “log” ile aynı tabanı kastetmez: kimi kitapta $\log x$, doğal logaritmadır [@cajori1928].

## Buradan nereye

Bölüm 8, $\log_b (xy) = \log_b x + \log_b y$ gibi logaritmanın özelliklerini ispatlar. Bu kural, Napier'in logaritmayı icat etme nedenidir: çarpımı toplama çevirir. Bölüm 8 ayrıca, herhangi bir logaritmayı $\log$ tuşuyla bulmayı sağlayan $\log_b y = \frac{\log y}{\log b}$ kuralını da ispatlar. Bölüm 9 üstel denklemleri logaritmayla çözer, Bölüm 10 yarı ömürleri ve ikiye katlanma sürelerini hesaplar, Bölüm 11 ise ses, deprem ve asitlik için onluk logaritma ölçeklerini inceler.

N1 Analiz, doğal logaritmayı $e^x$ fonksiyonunun tersi olarak tanımlar. $\ln x$ değerinin aynı zamanda $y = \frac{1}{t}$ eğrisinin altında 1'den $x$'e kadar olan alan olduğunu gösterir ve $\ln x$ fonksiyonunun $x$ noktasındaki eğiminin $\frac{1}{x}$ olduğunu ispatlar. Böylece $y = b^x$ eğrisinin $(0, 1)$ noktasındaki eğiminin $\ln b$ olduğu, yalnızca @prop:logd-slope önermesindeki kirişlerle değil, $h$ sayısı 0'a nasıl yaklaşırsa yaklaşsın bütün kirişlerle ispatlanmış olur. @sec:logd-estimate kısmında $\log_2 3$'ü yakalayan kesirler, bir sayı teorisi konusu olan $\log_2 3$ sayısının sürekli kesrinden gelir.

## Başka kitaplar

Axler [@axler2012], logaritmaları ters fonksiyonlar olarak tanımlar ve grafiklerini çizer. Simmons [@simmons1981], analize hazırlık dersi için onluk ve doğal logaritmayı anlatır. Maor [@maor1994], Napier'in, Briggs'in ve hesap cetvelinin hikâyesini anlatır ve onu $e$ sayısına bağlar.
