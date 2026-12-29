---
title: Notlar
source: content/F13-proof-theory/10-second-order-arithmetic/notes.md
source_hash: "436f6526"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

D. Hilbert ve P. Bernays, 1939 tarihli kitaplarının Ek IV'ünde, analizin bir parçasını sayıların ve fonksiyonların biçimsel bir teorisinde türetti [@hilbertbernays1939]. E. Specker hesaplanabilir limiti olmayan hesaplanabilir diziyi 1949'da buldu [@specker1949]. Hesaplanabilir yolu olmayan ağaç S. Kleene'ye aittir. C. Jockusch ve R. Soare düşük kümeler taban teoremini 1972'de ispatladı [@jockuschsoare1972].

H. Friedman 1974'teki bir konuşmasında, bir teoremin hangi aksiyomları gerektirdiğini sordu. Beş sistemin hepsi ve onlarla denklikler oradadır [@friedman1975]. Temel teorisinde o sırada bütün formüller için tümevarım vardı. 1976'da daha az tümevarımı olan bir temel teori kullandı ve ona $\mathsf{RCA}_0$ dedi. Bugünkü biçim 1983'te, Friedman, Simpson ve Smith'in bir makalesinde basıldı. “Reverse mathematics” (tersine matematik) adını da Friedman verdi. Bu olgular ile Hilbert, Bernays, Specker ve Kleene hakkındakiler için kaynağımız, Eastaugh'un derleme makalesinin 1. kısmıdır [@eastaugh2024]. Ad, Simpson'ın kitabında Kısım I.9'un notlarında da vardır. S. Simpson ve daha birçok kişi bunu bir araştırma alanı yaptı. L. Harrington, $\mathsf{WKL}_0$ üzerine teoremini yayımlamadı. İspat Simpson'ın kitabındadır [@simpson2009].

İkililer için Ramsey teoremi hakkında P. Cholak, C. Jockusch ve T. Slaman, teoremin $\mathsf{RCA}_0$ ve $\Sigma^0_2$ formülleri için tümevarımla birlikte, bu ikisinin ispatlamadığı hiçbir $\Pi^1_1$ cümlesini ispatlamadığını gösterdi [@cholakjockuschslaman2001]. L. Patey ve K. Yokoyama, yalnızca $\mathsf{RCA}_0$ ile birlikte, $\theta$'sı $\Pi^0_3$'te olan yeni $\forall Z \, \theta$ cümleleri ispatlamadığını gösterdi [@pateyyokoyama2018].

*Ne okuduk.* Simpson'ın kitabının Bölüm I'ini ve içindekiler listesini, yazarın ücretsiz sunduğu nüshada, özgün metinden okuduk. Rathjen ve Sieg'in ve Eastaugh'un derleme makalelerinin bizim teorilerimizle ilgili parçalarını okuduk. arXiv'deki iki makalenin girişlerini okuduk: Patey ve Yokoyama'nınki ile Le Houérou, Levy Patey ve Yokoyama'nınki. İkinci makalenin yazarları orada, dergideki biçimde bir ispatın yanlış olduğunu ve onu düzelttiklerini söyler [@lehouerou2026]. Düzeltilmiş metni arXiv'de, 6 Mayıs 2026 tarihli 3. sürümünden okuduk, dergideki makaleyi okumadık. Bütün öbür çalışmalar için yalnızca kaynakça bilgilerini kontrol ettik (28 Aralık 2026) ve onlar hakkında söylediklerimiz bu derleme makalelerini izler. Kısım 10.1-10.7'deki ispatlar burada tam olarak yazılmıştır. Kısım 10.8'in $\mathsf{ATR}_0$ ve $\Pi^1_1\text{-}\mathsf{CA}_0$ hakkındaki teoremleri ve Harrington teoremi ispatsız ifade edilmiştir.

## Başka gelenekler

König adı Kőnig biçiminde de yazılır. $\mathsf{PA}_2$ için yazarların çoğu $\mathsf{Z}_2$ yazar. Simpson'ın kitabında (Tanım I.8.1) bir gerçek sayının dizisi üzerindeki koşul, $\le$ yerine $<$ ile, bizimkiyle hemen hemen aynıdır. Onun açık küme ve sürekli fonksiyon kodları, @sec:soar-wkl kısmının aralıklarından ve alıştırmalarımızın fonksiyonlarından daha geneldir.

Bir Turing ideali bazen kümelerin değil derecelerin bir ailesi olarak tanımlanır.

## Buradan nereye

Bölüm 11, $\mathsf{ATR}_0$'ın ordinali olan $\Gamma_0$ ile ilgilidir ve @lem:soar-range lemmasını kullanır. Bölüm 12 tümevarımsal tanımlara geçer. Planlanan F20 cildi tersine matematikle ilgilidir.

## Başka kitaplar

Simpson'ın kitabı [@simpson2009] temel kaynaktır. D. Hirschfeldt [@hirschfeldt2014] Ramsey teoreminden başlar, D. Dzhafarov ve C. Mummert [@dzhafarovmummert2022] ise problemleri ve çözümlerini merkeze koyar. Bu ikisinin adını, bakmanız için veriyoruz. Onları okumadık.
