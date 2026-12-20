---
title: Vektör biçiminde doğrular
source: content/S23-vectors-and-complex-numbers/04-lines/index.md
source_hash: "4c2cdd2a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir radar istasyonu bir gemiyi izliyor. Her 10 dakikada bir geminin yerini bir ızgara üzerinde işaretliyor ve ızgaranın bir adımı 1 km'yi gösteriyor. @fig:line-opening içindeki resim 12:00 ile 12:40 arasındaki işaretleri gösteriyor. Her işaret, bir önceki işaretin 2 km doğusunda ve 1 km kuzeyindedir. Yani gemi her 10 dakikada aynı hareketi yapar: bileşenleri 2 ve 1 olan $\mathbf{d}$ vektörü. $L$ noktasında, bir kayanın üzerinde bir deniz feneri duruyor. Gemi kayanın yakınından geçecek mi? Kayaya en çok ne zaman yaklaşır ve ne kadar yaklaşır?

::: figure fig:line-opening {fig=s23-line-opening width=0.7}
Geminin her 10 dakikadaki yeri. Her işaret, bir önceki işaretin üzerine aynı $\mathbf{d}$ vektörünün eklenmesiyle bulunur, bu yüzden işaretler tek bir doğru üzerinde durur. $L$ deniz feneri doğrunun yakınındadır.
:::

İşaretler tek bir doğru üzerinde durur ve bir işaret ile $\mathbf{d}$ vektörü birlikte bu doğruyu belirler. 12:00 işaretinden başlayın ve $\mathbf{d}$'nin $t$ katını ekleyin. $t = 1, 2, 3$ için sonraki işaretleri, $t$'nin bütün gerçek değerleri için de doğrunun tamamını elde edersiniz. Bu, bir doğrunun vektör biçimidir. Doğruyu bir nokta ve bir doğrultu ile anlatır, aynı zamanda geminin her anda nerede olduğunu da söyler.

Bu bölümde doğruları hem bu biçimde hem de doğruya dik bir vektör kullanan ikinci bir biçimde yazacağız. İki biçimle iki doğrunun nerede kesiştiğini, aralarındaki açıyı ve bir noktanın bir doğruya uzaklığını buluruz. @sec:distance kısmında gemiyle ilgili soruları cevaplarız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. verilen bir doğrultuda bir noktadan geçen ya da iki noktadan geçen bir doğrunun vektör denklemini ve parametrik denklemlerini yazmak;
2. bir doğruyu vektör biçiminden, bir normal vektör içeren $n_1 x + n_2 y = c$ denklemine ve tersine dönüştürmek;
3. iki doğru arasındaki açıyı bulmak ve iki doğrunun paralel ya da dik olup olmadığına karar vermek;
4. iki doğrunun kesiştiği noktayı bulmak ya da kesişmediklerini göstermek;
5. bir doğrunun verilen bir noktaya en yakın noktasını ve bir noktanın bir doğruya uzaklığını bulmak.

## Başlamadan önce

Bölüm 1'den vektörlerin toplamlarını ve katlarını, ayrıca noktaların tek bir doğru üzerinde olup olmadığını gösteren testi bilmeniz gerekir. Bölüm 2'den bileşenleri ve yer vektörlerini bilmeniz gerekir. Bölüm 3'ten iç çarpımı, dik vektörler için testi ve iki vektör arasındaki açıyı bilmeniz gerekir. Ayrıca cebir ciltlerinden bir doğrunun $y = mx + k$ denklemini de bilmeniz gerekir.

::: note {for=teachers}
Öğrenciler doğruları $y = mx + k$ grafikleri olarak tanır. Bu bölüm iki başka tarif verir: bir nokta ve bir doğrultu vektörü ile, bir nokta ve bir normal vektör ile. Vektör biçimi düşey doğruları da kapsar ve Bölüm 5'te uzaya taşınan biçim budur. En sık yapılan hata, $3x + 4y = 12$ denklemindeki sayıları normal yerine doğrultu olarak okumaktır (@pit:line-normal-not-direction). İkinci sık hata, iki farklı doğrunun parametreleri için aynı harfi kullanmaktır (@pit:line-same-parameter). Açılıştaki gemi her kısımda geri döner; sınıf onu kareli kâğıt üzerinde izleyebilir. Kısım 1 ve 2 birer derse sığar. Kısım 4 uzaklık formülünü ispatlar; Bölüm 5 ispatı uzayda tekrarladığı için tam bir derse değer.
:::
