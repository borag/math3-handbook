---
title: Bu kitap nasıl kullanılır
source: content/N3-real-analysis/00-front/01-n3-how-to-use.md
source_hash: "97d82d5e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sürekli fonksiyonlardan oluşan bir dizi, her noktada bir limite yakınsar. Limit sürekli midir? Terim terim integralini alabilir misiniz? $y' = f(t, y)$ denkleminin bütün bir aralıkta çözümü var mıdır ve bu çözüm tek midir? N1 Analiz böyle soruları tek tek yanıtladı ve her biri için yeni bir akıl yürütme kullandı. Bu kitap, o akıl yürütmelerin arkasındaki ortak dili verir. Bir fonksiyon, fonksiyonlar uzayının bir noktasıdır. İki fonksiyon arasındaki uzaklık, grafiklerinin arasındaki en büyük açıklıktır. Bu durumda limit, kapalı küme, tam uzay ve kompakt küme, sayılar, düzlemin noktaları, diziler, harf dizgileri ve fonksiyonlar için aynı anlama gelir. @fig:n3-chapter-graph içindeki resim, kitabın beş kesimini ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:n3-chapter-graph {fig=n3-front-chapter-graph width=0.95}
Bu kitabın on dört bölümü, beş kesimde. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. İki okun art arda gelmesinden çıkan bir ok çizilmez. Bu yüzden Kesim III, Kesim I'i de kullanır; Kesim IV ve V de Kesim I ve II'yi kullanır. Kesim IV ve V birbirini kullanmaz.
:::

## Neden okumalı

N1, gerçek sayılarla ve aralıklar üzerindeki gerçek fonksiyonlarla çalıştı. Bu kitap, bir uzaklığın verildiği her uzayda çalışır. Bu uzaylar arasında doğru ve düzlem, dizi uzayları, bir aralık üzerindeki sürekli fonksiyonlar, bir kodun kelimeleri ve sayılar kuramının p-adik sayıları vardır. O zaman aynı birkaç teorem, farklı görünen problemleri çözer. Bir sabit nokta teoremi, N1'deki $x_{n+1} = g(x_n)$ yinelemelerini, diferansiyel denklemlerin ve integral denklemlerinin çözümlerini ve yinelenen dönüşümlerin fraktal resimlerini verir. Bir kompaktlık teoremi, hangi fonksiyon ailelerinin düzgün yakınsak bir alt dizisi olduğunu söyler. Bir yoğunluk teoremi, hangi fonksiyon cebirlerinin her sürekli fonksiyona yaklaşabileceğini söyler.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- açık ve kapalı kümeler, limitler, tamlık, kompaktlık ve bağlantılılık ile her metrik uzayda çalışmak;
- kompaktlığın üç biçiminin metrik uzaylarda aynı olduğunu ispatlamak ve kompaktlığı maksimumlar, düzgün süreklilik ve sonlu örtüler elde etmek için kullanmak;
- kompakt bir uzay üzerindeki sürekli fonksiyonları tam bir normlu uzay olarak ele almak ve bu uzayın hangi alt kümelerinin kompakt olduğuna (Arzelà-Ascoli) ve hangi alt cebirlerinin yoğun olduğuna (Stone-Weierstrass) karar vermek;
- denklemleri büzülme ilkesiyle çözmek ve Picard-Lindelöf teoremini bütün bir aralıkta ispatlamak;
- Baire kategori teoremini kullanmak ve çoğu sürekli fonksiyonun hiçbir noktada türevinin olmadığını göstermek;
- normlu uzaylar arasındaki dönüşümlerin türevini almak ve ters fonksiyon ve kapalı fonksiyon teoremlerini bir büzülme dönüşümüyle ispatlamak;
- sınırlı değişimli bir fonksiyona göre integralini almak ve hangi sınırlı fonksiyonların Riemann integrallenebilir olduğuna karar vermek (Lebesgue ölçütü);
- basamak fonksiyonlarından bir aralık üzerinde ilk Lebesgue integralini kurmak.

## Bu kitap kimler için

Kitap, N1 Analiz kitabını bitirmiş ikinci sınıf üniversite öğrencileri içindir. Kendi başına öğrenen ve matematiğin geri kalanının kullandığı analizi öğrenmek isteyen yetişkinler için de yazılmıştır. İkinci yılın ilk kitabıdır. N4 Adi Diferansiyel Denklemler, N5 Karmaşık Analiz ve G1 Topoloji bu kitaptan başlar. N6 Ölçü ve İntegral ile N7 Fonksiyonel Analiz ise onu sürekli kullanır.

N1'in tamamına ve F1 İspatlar kitabındaki şu konulara ihtiyacınız var: niceleyiciler, kümeler ve fonksiyonlar, denklik bağıntıları ve sayılabilir kümeler. Çoğu okuyucu N2 Çok Değişkenli Analiz ve A1 Doğrusal Cebir kitaplarını de bilir. Bunlar yardımcı olur ama kitap onlara gerek duymaz. Başlığında N2 ya da A1 adı geçen bir kısım iki kitabı birbirine bağlar ve onu atlayabilirsiniz. Bu kısımların dışında metin, neyi kullandığını sade sözlerle söyler. Örneğin vektör uzayı, bir toplama ve gerçek sayılarla bir ölçeklemesi olan ve olağan kurallara uyan bir kümedir. Önce @sec:n3-are-you-ready kısmındaki testi çözün. Yaklaşık 40 dakika sürer. Her cevap, o becerinin öğretildiği N1 ya da F1 kısmının adını verir. Böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölüm aynı parçalardan oluşur.

1. Bir şekil ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Her kısım tanımlar, tam ispatlı teoremler ve örnekler verir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Bazı kısımlar, Go dilinde bir programla birlikte bir algoritma verir. Programlar kitabın kaynağındaki `examples/N3` klasöründedir ve onları denetleyen testlerle birlikte gelir.
6. “Lean'de” adlı kutular. Kitabın teoremlerinin çoğu, bir ispatın her adımını denetleyen bir bilgisayar programı olan Lean'de de ispatlanmıştır. Kutu, teoremin Lean'deki adını ve Lean'in okuduğu biçimiyle ifadesini verir. Bu kutuları atlayabilirsiniz. F1, Bölüm 12 bunları nasıl okuyacağınızı öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular ve cevapları bölümün sonunda.
8. Notlar: fikirlerin tarihi, daha sonraki matematikte nereye gittikleri ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir ve bazıları araştırma makalelerinden ve klasik kitaplardan alınmıştır. Her alıştırmanın çözümü ya da ipucu, bölümünün sonundadır.

## Nasıl okunur

Bu kitabın asıl içeriği ispatlardır. Her ispatı elinizde kalemle okuyun. Bir ispatı okumadan önce birkaç dakika fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Her tanımı birden fazla uzayda deneyin. Doğru üzerinde geçerli olan bir önerme, dizi ya da fonksiyon uzaylarında yanlış olabilir. Her yeni fikir için doğruya, taksi uzaklığıyla düzleme, ayrık metrikli bir uzaya ve $[0, 1]$ üzerindeki sürekli fonksiyonlara bakın. Ayrık metrik her kümeyi hem açık hem kapalı yapar. Fonksiyon uzayı, boyut sonlu olmadığında nelerin değiştiğini gösterir.

Resim çizin. Taksi uzaklığında bir yuvar, köşesi üzerinde duran bir karedir. Fonksiyonlardan oluşan bir yuvar, bir grafiğin çevresinde genişliği $2r$ olan bir banttır. Bu kitaptaki ispatların çoğu böyle bir resimden başlar.

Kitabın Go programlarının olduğu bir bilgisayar, hesapları denetlemek ve bir büzülmenin yinelemelerinin yakınsadığını görmek için yararlıdır. Önce küçük durumları elle yapın.

## Gösterim

$d$ harfi bir metriktir ve $(X, d)$ bir metrik uzaydır. Merkezi $x$, yarıçapı $r$ olan açık yuvar $B(x, r)$, kapalı yuvar $\overline{B}(x, r)$ ile gösterilir. Kompakt bir metrik uzay $K$ için $C(K)$ uzayı, $K$ üzerindeki sürekli gerçek fonksiyonları içerir. Bir $X$ kümesi için $B(X)$ uzayı, $X$ üzerindeki sınırlı gerçek fonksiyonları içerir. İkisinin de normu $\|f\|_\infty = \sup_x |f(x)|$ düzgün normudur. Dizi uzayları $\ell^1$, $\ell^2$ ve $\ell^\infty$'dir. $X$ ve $Y$ normlu uzayları için $L(X, Y)$ uzayı, $X$'ten $Y$'ye sınırlı doğrusal dönüşümleri içerir ve $Df(x)$, bir $f$ dönüşümünün $x$ noktasındaki türevidir. Bir $f$ fonksiyonunun $[a, b]$ üzerindeki değişimi $V(f)$, Riemann-Stieltjes integrali $\int f \, d\alpha$ ve $f$'nin $x$ noktasındaki salınımı $\omega_f(x)$ ile gösterilir. “N1, Teorem 6.4” gibi bir gönderme, N1'deki numaralı bir önermeyi gösterir.

## Beş kısım

Kesim I, Bölüm 1 ile 3 arası, uzaklıkların dilini verir. Metrik uzay örnekleriyle başlar, açık ve kapalı kümeleri ve limitleri tanımlar. Sonra bir metrik uzayın tamlamasını kurar. Gerçek sayılar ve p-adik sayılar, rasyonel sayıların tamlamalarıdır. Kesim II, Bölüm 4 ile 6 arası, kompakt kümeler, sürekli dönüşümler ve bağlantılı kümeler hakkındaki ana olguları ispatlar. Kesim III, Bölüm 7 ile 10 arası, fonksiyon uzaylarını inceler: normlu uzaylar ve düzgün yakınsaklık, büzülme ilkesi, Baire kategori teoremi ve Arzelà-Ascoli teoremi. Kesim IV, Bölüm 11 ile 13 arası, N1'in türevine ve integraline döner. Normlu uzaylar arasındaki dönüşümlerin türevini alır, sınırlı değişimli fonksiyonlara göre integral alır ve Riemann integrali için Lebesgue ölçütünü ispatlar. Kesim V, Bölüm 14, kitabın dönüm noktası olan Stone-Weierstrass teoremini ispatlar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Bölüm 1 ile 7 arası çekirdektir ve her yol onlarla başlar. Aşağıdaki yollar, sonra okuyacağınız kitap için bölümler ekler.

- N4 Adi Diferansiyel Denklemler kitabına: çekirdek, sonra Bölüm 8, 10 ve 11.
- N5 Karmaşık Analiz kitabına: çekirdek, sonra Bölüm 10 ve 14.
- G1 Topoloji kitabına: çekirdek, sonra Bölüm 9, 10 ve 14.
- N6 Ölçü ve İntegral ile N7 Fonksiyonel Analiz kitaplarına: çekirdek, sonra Bölüm 8, 9, 12 ve 13.
- Bir dönemlik ders: Bölüm 1 ile 8 arası, 10 ve 14.
