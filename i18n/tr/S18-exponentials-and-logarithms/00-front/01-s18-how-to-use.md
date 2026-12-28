---
title: Bu kitap nasıl kullanılır
source: content/S18-exponentials-and-logarithms/00-front/01-s18-how-to-use.md
source_hash: "a4b209c7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kâğıdı ikiye katlayın: kalınlığı iki kat olur. Bir kez daha katlayın: dört kat olur. On katlamadan sonra 1024 kat olur. Her katlama kalınlığı 2 ile çarpar ve tekrar tekrar çarpılan bir nicelik beklediğinizden daha hızlı büyür. Bankadaki para, bir bakteri kültürü ve radyoaktif bir kayadaki atomlar böyle değişir. Bunların matematiği bu kitabın matematiğidir.

## İki soru

Kitap, birbirinin tersi olan iki soruyu cevaplar. İlk soru şudur: $2^x$ nedir? $x$ bir doğal sayı olduğunda cevabı S15'ten biliyorsunuz. Burada $2^{1/2}$, $2^{-0.7}$ ve $2^{\sqrt{2}}$ ifadelerine bir anlam veriyoruz. Böylece $y = 2^x$ bütün gerçek sayılar üzerinde bir fonksiyon olur. İkinci soru geriye gider: 10, 2'nin kaçıncı kuvvetidir? Cevap bir logaritmadır ve $\log_2 10$ diye yazılır. @fig:s18-front-curves iki fonksiyonu gösteriyor.

::: figure fig:s18-front-curves {fig=s18-front-curves width=0.95}
Kitabın iki sorusu. (a) $y = 2^x$ grafiği. Sağa doğru 1 birimlik bir adım yüksekliği iki katına çıkarır. (b) $y = \log_2 x$ grafiği, $y = 2^x$ grafiğinin $y = x$ doğrusuna göre yansımasıdır. $(10, \log_2 10)$ noktası “10, 2'nin kaçıncı kuvvetidir?” sorusunu cevaplar.
:::

## Kitapta izlenecek yol

On bir bölüm dört grup oluşturur. Her bölüm kendinden öncekileri kullandığı için bölümleri bu sırayla okuyun.

1. Kuvvetler. Bölüm 1 ikiye katlar ve yarıya böler, toplayarak büyümeyi çarparak büyümeyle karşılaştırır. Bölüm 2 kökleri ve kesirli üsleri tanımlar. Bölüm 3 ise herhangi bir gerçek sayı üssü olan kuvvetleri tanımlar.
2. Büyüme. Bölüm 4, $y = a \cdot b^x$ üstel fonksiyonlarının grafiğini çizer. Bölüm 5 bunları faiz kazanan para için kullanır. Bölüm 6 ise faiz giderek daha sık eklendiğinde ortaya çıkan $e$ sayısını bulur.
3. Logaritmalar. Bölüm 7 logaritmayı tanımlar, Bölüm 8 logaritmanın özelliklerini ispatlar, Bölüm 9 ise bu özellikleri $3 \cdot 2^x = 50$ gibi denklemleri çözmek için kullanır.
4. Uygulamalar. Bölüm 10 ikiye katlanma sürelerini ve yarı ömürleri bulur. Bölüm 11, logaritmik ölçekleri ele alır: desibel, pH ve depremlerin büyüklükleri.

## Bir bölüm nasıl ilerler

Her bölüm bir soru ve bir resimle başlar, bölüm de bu soruyu cevaplar. Sonra öğretmenler için bir not, hedefler ve önceki kitaplardan neye ihtiyacınız olduğunu gösteren bir liste gelir. Her kısım bir fikri örneklerle, tanımlarla, önermelerle ve bunların ispatlarıyla öğretir. “Dikkat” kutusu, birçok öğrencinin yaptığı bir hatayı gösterir. Her kısmın sonunda, devam etmeden önce “Kendinizi sınayın” başlığı altındaki soruları deneyin. Bölüm sonundaki notlar fikirlerin tarihini ve sonraki kitaplarda nereye vardıklarını anlatır.

Alıştırmalar yıldızlıdır. Bir yıldız ★ rutin bir alıştırmayı, iki yıldız ★★ biraz düşünmeyi gerektiren bir alıştırmayı, üç yıldız ★★★ ise bir fikir gerektiren bir problemi gösterir. ★ ve ★★ alıştırmalarının çözümleri kitabın sonundadır, ★★★ alıştırmalarının ise ipuçları vardır. Alıştırmalar “Konuşalım” ile biter: bir arkadaşınız ya da bir sınıf için sorular ve küçük bir proje.

## İspatlar

Bu kitaptaki önermelerin ispatları da verilir; ispatsız kabul ettiğimiz birkaç sonucu açıkça söyleriz. Kitaptaki bazı kurallar, örneğin “logaritma bir çarpımı toplama çevirir” kuralı, sihir gibi görünebilir. İspatlar bunların hile olmadığını gösterir: her biri S15'teki bir üs kuralının yeni bir biçimde okunmasıdır. Bir alıştırmayı çözerken gerekçelerinizi de yazın.

## Hesap makinesi

$x^y$, $\log$ ve $\ln$ tuşları olan bir hesap makinesine ihtiyacınız var. Onu cevaplarınızı kontrol etmek ve gerçek verilerle hesap yapmak için kullanın. Bir gerekçenin yerine kullanmayın. Bu kitaptaki çoğu cevap $\log_2 10 = 1 + \log_2 5$ gibi tam değerdir. Hesap makinesi ise yalnızca $3.3219$ gibi bir ondalık gösterim verir.

## Başlamadan önce

Sonraki sayfalardaki “Hazır mısınız?” testini çözün. Bu test, önceki kitapların hangi kısımlarını yeniden okumanız gerektiğini söyler. Kitabın sonunda @sec:s18-milestone-check bulunur. Cevapları @sec:s18-answers içindedir. Kitap sonu değerlendirmesini geçerseniz S20 Diziler ve Seriler kitabına hazırsınız demektir.
