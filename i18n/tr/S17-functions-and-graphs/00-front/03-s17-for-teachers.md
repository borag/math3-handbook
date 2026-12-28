---
title: Aileler ve öğretmenler için bir not
source: content/S17-functions-and-graphs/00-front/03-s17-for-teachers.md
source_hash: "18ae00e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kitap, 10 ve 11. sınıflardaki, yaklaşık 15-17 yaşındaki öğrenciler içindir. S15'ten sonra gelir; bu yüzden öğrenciler ifadeleri açabilir, çarpanlarına ayırabilir, ikinci dereceden denklemleri çözebilir ve bir parabolü tepe noktası biçiminden çizebilir. Fonksiyonlarla S14'te kurallar, tablolar ve doğru grafikleri olarak tanışmışlardır. Ama fonksiyonu henüz taşınabilen, birleştirilebilen ve tersi alınabilen, kendi başına bir nesne olarak ele almamışlardır.

## Kitap ne öğretiyor

Kitap fonksiyonu bir nesne olarak kurar. Bölüm 1 tanımı verir: bir tanım kümesi, bir kural ve her girdi için tek bir değer. Bölüm 2, 3 ve 4 formülleri değiştirerek grafikleri değiştirir ve her değişikliği noktaların koordinatlarıyla ispatlar. Bölüm 5 ve 6 fonksiyonları birleştirir ve onları geriye doğru çalıştırır. Bölüm 7, 8 ve 9 polinomlara döner: kalanlı bölme, kalan teoremi ve çarpan teoremi, rasyonel kök teoremi. Bölüm 10, 11 ve 12 iki yarıyı birleştirir: polinomların cebiri grafiklerinin biçimini verir, grafikler de eşitsizlikleri çözer.

Kitabın sonunda öğrenci, bir polinomun ya da rasyonel fonksiyonun grafiğini formülünden kabaca çizebilir; bu çizimde kökleri, işaretleri, uç davranışı ve asimptotları gösterir. Öğrenci ayrıca bir ters fonksiyonu, var olduğu durumlarda bulabilir ve öbür durumlarda neden var olmadığını söyleyebilir.

## Bu düzeyde ispatlar

Kitaptaki her önermenin tam bir ispatı vardır. Bir grafik hakkındaki önerme, grafiğin noktaları hakkındaki bir önerme olarak ispatlanır: $(a, b)$ noktası, ancak ve ancak $b = f(a)$ olduğunda $f$ fonksiyonunun grafiği üzerindedir. Bu tek cümleyi öğrenen öğrenciler Bölüm 2 ve 3'teki her kuralı kendileri kontrol edebilir. Onlardan bunu yapmalarını isteyin; grafik hareketlerinin kurallarını ezberlemelerini istemeyin.

Kitap hiçbir yerde analiz kullanmaz. Uç davranış ve asimptotlar, büyük $x$ değerleri için terimlerin büyüklüğünden bulunur. Bunun için öğrencilerin sayılarla kontrol edebileceği eşitsizlikler kullanılır. “Limit” sözcüğü yalnızca notlarda, sonraki kitaplara bir yönlendirme olarak geçer.

## Dört sık güçlük

### $f(x + h)$ ifadesini $f(x) + f(h)$ diye yazmak

Dağılma özelliğini yıllardır kullanan öğrenciler her parantezin “açılmasını” bekler. $f(x) = x^2$ için bu hata $(x + h)^2 = x^2 + h^2$ sonucunu verir. Bu, S15'teki hatanın yeni bir biçimidir. Bölüm 1 öğrencilerden $f(x + h)$ değerini, $x + h$ ifadesinin tamamını kuralın içine koyarak hesaplamalarını ve her iddiayı iki sayıyla denemelerini ister. Bir kuralın yanlış olduğunu göstermek için sayılarla verilen tek bir örnek yeter.

### $f^{-1}$ ifadesini $\frac{1}{f}$ diye okumak

$f^{-1}$ gösterimi bir kuvvete benzer ve S15'te $-1$ üssü, 1 bölü o sayı anlamına geliyordu. Bölüm 6 $f(x) = 2x$ için iki fonksiyonu da gösterir: ters fonksiyon $f^{-1}(x) = \frac{x}{2}$ ve çarpmaya göre tersi $\frac{1}{2x}$. Bu ikisi örneğin $x = 4$ için farklıdır: birincisi 2, ikincisi $\frac18$ değerini verir. Ters fonksiyon makinenin yaptığını geri çevirir, çarpmaya göre ters ise yeni bir makinedir. Öğrencilerden bir ters fonksiyonu bileşke alarak kontrol etmelerini isteyin: $f\left(f^{-1}(x)\right)$ ifadesi $x$'i geri vermelidir.

### Yanlış yöne gidiyor gibi görünen bir öteleme

$y = f(x - 2)$ grafiği, $y = f(x)$ grafiğinin sola değil, 2 birim sağa ötelenmiş hâlidir. Bölüm 2 bunu geç yakılan bir lambayla açıklar: yeni fonksiyon her değere eskisinden sonra ulaşır. Bölüm kuralı ayrıca grafiklerin noktalarıyla ispatlar. Bir öğrenci tereddüt ettiğinde, eski grafiğin 0'da aldığı değeri yeni grafiğin nerede aldığını sorun.

### Ortak çarpanı sadeleştirip bir boşluğu kaybetmek

$\frac{x^2 - 1}{x - 1}$ ve $x + 1$ fonksiyonları $x \ne 1$ olan her $x$ için aynı değeri alır. Ama birincisi 1'de tanımsızdır. Grafiği, bir noktası eksik bir doğrudur. Bölüm 11 bu tür boşlukları küçük bir daireyle işaretler ve herhangi bir sadeleştirmeden önce tanım kümesini ister. Aynı özen Bölüm 12'de de görülür; orada bir eşitsizliği işareti bilinmeyen bir ifadeyle çarpmak, yanlış cevapların en sık nedenidir.

## Kitabı sınıfta nasıl kullanmalı

Her bölümde beş kısım vardır ve her kısım iki ya da üç derse uyar. Her kısmın sonundaki “Kendinizi sınayın” soruları, sonraki ders için kısa bir başlangıç olur. Bir ve iki yıldızlı alıştırmalar herkes için pekiştirmedir. Üç yıldızlılar birlikte çalışan bir gruba uygundur. Her bölümün sonundaki “Konuşalım” soruları, ikili ya da sınıf tartışması içindir. Her bölüm, öğrencilerin başkalarına gösterebileceği küçük bir projeyle biter.

Grafik çizen bir program, kabaca çizimden sonra kontrol için yararlıdır, ondan önce değil. Kitap ölçülü, ayrıntılı çizimler değil, ana noktaları işaretlenmiş kabaca çizimler ister.
