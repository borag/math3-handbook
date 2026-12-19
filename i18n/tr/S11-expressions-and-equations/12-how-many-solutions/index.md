---
title: Çözüm yok, tek çözüm, her sayı
source: content/S11-expressions-and-equations/12-how-many-solutions/index.md
source_hash: "73d8cbcc"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Üç kartın her biri bir sayı gizliyor. A kartı şöyle diyor: “Sayımı iki katına çıkarın ve 3 ekleyin, 5 elde edersiniz.” B kartı şöyle diyor: “Sayımı iki katına çıkarın ve 3 ekleyin. Sayımı iki katına çıkarıp 5 eklediğinizde elde ettiğinizle aynı sonucu elde edersiniz.” C kartı şöyle diyor: “Sayıma 3 ekleyin ve sonucu iki katına çıkarın. Sayımı iki katına çıkarıp 6 eklediğinizde elde ettiğinizle aynı sonucu elde edersiniz.” Her kart hangi sayıyı gizliyor? @fig:how-opening bu üç bilmeceyi eşit kollu terazilerle gösteriyor. İlk terazi, kutunun tek bir ağırlık değeri için dengededir. İkinci terazi hiçbir zaman dengeye gelmez. Üçüncü terazi her ağırlık için dengededir.

::: figure fig:how-opening {fig=s11-how-opening width=0.9}
Eşit kollu terazilerle gösterilen üç denklem. (a) $2x + 3 = 5$ denklemi $x = 1$ olduğunda dengededir. (b) $2x + 3 = 2x + 5$ denkleminde her zaman sağ kefe aşağı iner, çünkü sağ kefede iki birim daha fazla vardır. (c) $2(x + 3) = 2x + 6$ denkleminde iki kefede de aynı şeyler vardır, bu yüzden her $x$ için dengededir.
:::

Demek ki A kartı 1 sayısını gizliyor. B kartı hiçbir sayı gizlemiyor, C kartı ise herhangi bir sayıyı gizleyebilir. Bu bölümde her birinci dereceden denklem için bu üç durumu, onu çözmeden önce ve çözdükten sonra ayırt etmeyi öğreneceksiniz. Ayrıca çözüm sırasındaki hangi adımların bir çözümün kaybolmasına ya da yeni bir çözümün eklenmesine yol açabileceğini öğreneceksiniz.

::: note {for=teachers}
Bu bölüm birinci dereceden denklemlerin üç türünü bir araya getirir: tek çözümlü, çözümsüz ve her sayının çözüm olduğu denklemler. $ax = b$ için tam olarak bu üç durumun olduğu ispatlanır ve çözüm kümesini değiştiren adımlar gösterilir. Son kısımda sorunun kendisinde de bir harf yer alır. Sık görülen dört hataya dikkat edin. Öğrenci bir çözümün sonunda $0 = 2$ elde eder ve $x = 0$ ya da “Hata yaptım” yazar. Öğrenci $0 = 0$ elde eder ve $x = 0$ yazar. Öğrenci iki tarafı da $x$'e böler ve $0$ çözümünü kaybeder. Öğrenci iki tarafın da karesini alır ve ilk denklemi sağlamayan bir cevabı çözüm olarak kabul eder. Her çözümün sonunda öğrenciden çözüm kümesini sözcüklerle söylemesini isteyin. Wu [@wu2020], bir denklemi çözmenin ne anlama geldiğini özenle açıklar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir birinci dereceden denklem için tek çözüm, hiç çözüm ya da her sayının çözüm olması durumlarından hangisinin geçerli olduğunu belirlemek;
- iki tarafının denk ifadeler olduğunu göstererek bir denklemin özdeşlik olduğunu ispatlamak;
- bir birinci dereceden denklemi $ax = b$ biçimine getirmek ve çözüm kümesini $a$ ile $b$'den okumak;
- bir çözümü kaybettiren ya da yeni bir çözüm ekleyen adımları bulmak ve cevaplarınızı bunlar açısından kontrol etmek;
- parametre içeren bir denklemde her durumu veren parametre değerlerini bulmak.

## Başlamadan önce

Bölüm 5'ten [[equation|denklem]], [[solution|çözüm]] ve [[solution-set|çözüm kümesi]] sözcüklerini ve $\{\ \}$ boş kümesini bilmeniz gerekir. Bölüm 4'ten [[equivalent-expressions|denk ifadeler]]i, çözüm kümesini koruyan iki hamleyle birlikte de [[equivalent-equations|denk denklemler]]i bilmeniz gerekir. Parantezleri [[expand|açmayı]], [[like-terms|benzer terimler]]i toplamayı ve bilinmeyenin iki tarafta da bulunduğu bir [[linear-equation|birinci dereceden denklem]]i çözmeyi bilmeniz gerekir.
