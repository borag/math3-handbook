---
title: "Fonksiyon bir makinedir: tanım kümesi ve görüntü kümesi"
source: content/S17-functions-and-graphs/01-function-machine/index.md
source_hash: "4d8ea625"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her iki yanında bir açıklık olan bir makine düşünün. Soldan bir sayı girer. Makine onu iki katına çıkarır, 3 ekler ve sonuç sağdan çıkar. 5'i koyarsanız 13 çıkar. $-2$'yi koyarsanız $-1$ çıkar. Aynı sayıyı iki kez koyarsanız aynı sonuç iki kez çıkar. @fig:dom-opening makineyi ve yanında (girdi, çıktı) ikililerini düzlemde noktalar olarak gösteriyor.

::: figure fig:dom-opening {fig=s17-dom-opening width=1}
(a) Girdisini iki katına çıkarıp 3 ekleyen bir makine. 5 ve $-2$ girdileri 13 ve $-1$ çıktılarını verir. (b) (girdi, çıktı) ikilileri nokta olarak. Hepsi makinenin grafiği olan $y = 2x + 3$ doğrusu üzerindedir.
:::

Bu türden her makineyle birlikte üç soru gelir. Hangi girdileri kabul eder? Hangi çıktılar çıkabilir? Bütün işini tek bir resimde görebilir miyiz? Resimdeki makine için cevaplar kısadır. Her sayıyı kabul eder. Her sayı çıkabilir: 7'yi elde etmek için 2'yi koyun. Resmi bir doğrudur. “1'i girdiye bölün” makinesi için cevaplar farklıdır. 0 girdisini reddeder ve 0 çıktısı hiçbir zaman çıkmaz.

Bu türden bir makine bir fonksiyondur. Fonksiyonlar bilimin dilidir. Düşen bir taşın aldığı yol zamana bağlıdır. Bir telefon görüşmesinin ücreti süresine, bir karenin alanı kenarına bağlıdır. Bu bölümde bir fonksiyonu girdilerinin kümesiyle, yani tanım kümesiyle, ve çıktılarının kümesiyle, yani görüntü kümesiyle birlikte tam olarak tanımlarız. $f(x)$ gösterimini okuyup yazarız ve bir fonksiyonun grafiğini çizeriz. Kitabın sonraki bütün bölümleri bu fikirleri kullanır.

::: note {for=teachers}
Kısım 1, bir fonksiyonu, tanım kümesini, değer kümesini ve görüntü kümesini ok diyagramları ve tablolarla tanımlar ve iki fonksiyonun ne zaman eşit olduğuna karar verir. Kısım 2, girdinin bir ifade olduğu örneklerle $f(x)$ gösterimini alıştırır; “Dikkat” kutusundaki hata, yani $f(a + b)$ yerine $f(a) + f(b)$ yazmak, bütün kitabın en yaygın hatasıdır. Kısım 3 grafiği tanımlar ve düşey doğru testini ispatlar. Kısım 4 aralık gösterimini ve en geniş tanım kümesini tanıtır. Kısım 5 görüntü kümelerini iki adımda bulur: “her değer $R$ içindedir” ve “$R$'nin her elemanı bir değerdir”. İki adımda ısrar edin; öğrenciler çoğunlukla yalnızca birincisini verir. Kısım 5'teki diskriminantla görüntü kümesi bulma, daha zayıf bir sınıf için isteğe bağlıdır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir kuralın, tablonun ya da ok diyagramının fonksiyon olup olmadığına karar vermek ve tanım kümesini, değer kümesini ve görüntü kümesini adlandırmak;
2. $f(3)$, $f(a + 1)$ ve $f(x + h)$ gibi değerleri hesaplamak ve $f(a + b) = f(a) + f(b)$ hatasından kaçınmak;
3. bir eğrinin bir fonksiyonun grafiği olup olmadığına düşey doğru testiyle karar vermek ve bir grafikten değerleri, tanım kümesini ve görüntü kümesini okumak;
4. sayı kümelerini aralık olarak yazmak ve bir formülün en geniş tanım kümesini bulmak;
5. bir fonksiyonun görüntü kümesini bulmak ve cevabın eksiksiz olduğunu ispatlamak.

## Başlamadan önce

S14, Bölüm 1'den tablo ve grafikle verilen bir kural fikrine, S14, Bölüm 2'den bir doğrunun eğimine ihtiyacınız var. S15'ten karekökü (Bölüm 2), çarpanlarına ayırmayı (Bölüm 5), sıfır çarpım özelliğini (@thm:zp-zero-product), kök formülünü ve diskriminantı (@thm:qf-formula ve @thm:qf-discriminant) ve bir parabolün tepe noktası biçimini (@def:par-vertex-form) bilmeniz gerekir. S11, Bölüm 10'dan birinci dereceden eşitsizlikleri çözmeyi bilmeniz gerekir.
