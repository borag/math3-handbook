---
title: Bir anket planlamak
source: content/S13-data-and-chance/01-asking-questions/04-ask-plan.md
source_hash: "9a9d9309"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai, sütun grafiğiyle müdürün yanına geri dönüyor. Müdür grafiği okuyor ve daha fazla soru soruyor. “Sınıfınızda 30 öğrenci var. B sınıfında 20 öğrenci var ve bunların 10'u yürüyerek geliyor. Sizin sınıfta 12 öğrenci yürüyerek geliyor. Peki sizin sınıfta daha mı fazla öğrenci yürüyor?” Mai, cevabın “fazla” sözünün ne anlama geldiğine bağlı olduğunu görüyor. Böyle soruları cevaplamak için Mai'nin, herhangi bir veri toplamadan önce bir plana ihtiyacı var.

## Dört adım

::: definition def:ask-survey (Anket) {lean="none: the school name for collecting data by asking the same questions to the members of a group"}
Bir grubun her üyesine ya da üyelerinden bazılarına aynı soruları sorarak veri toplama yoluna **anket** denir. Cevaplar veri değerleridir.
:::

Anket, veri toplamanın bir yoludur. Öğrencilerin boyları gibi şeyleri ölçebilir ya da okulun önünden on dakikada geçen arabalar gibi şeyleri izleyip sayabiliriz. Her veri araştırması, @fig:ask-steps içindeki dört adımı izler.

::: figure fig:ask-steps {fig=s13-ask-steps width=0.75}
Bir veri araştırmasının dört adımı. Bir sorunun cevabı çoğu zaman yeni bir soru doğurur ve adımlar yeniden başlar.
:::

1. İstatistiksel bir soru sorun, grubu ve veri değerini adlandırın.
2. Veriyi bir anketle, ölçerek ya da sayarak toplayın.
3. Veriyi bir tabloda ve bir grafikte gösterin.
4. Soruyu, cevabı destekleyen sayılarla birlikte sözcüklerle cevaplayın.

Bu bölüm ilk iki adım hakkındadır. Bölüm 2 veriyi grafiklerle gösterir, Bölüm 3 ile 5 arası ise veriyi sayılarla anlatır.

## İyi cevap seçenekleri

Bir ankette, cevapların sayılması kolay olsun diye çoğu zaman cevap seçenekleri veririz. İyi seçeneklerin iki özelliği vardır. Birbiriyle çakışmazlar, yani hiçbir cevap iki seçeneğe birden uymaz. Ayrıca bütün durumları kapsarlar, yani her cevap bir seçeneğe uyar. O zaman her cevap tam olarak bir seçenekte yer alır ve @prop:ask-total geçerli olur: sıklıkların toplamı kişi sayısına eşittir.

::: example ex:ask-options (Okula gidiş dakikaları için seçenekler)
Sam şunu soruyor: “Okula gelmek için kaç dakikaya ihtiyacınız var?” Seçenekler: “10'dan az”, “10 ile 19 arası”, “20 ile 29 arası” ve “30 ya da daha fazla”. Dakika sayısı bir doğal sayı olunca her cevap tam olarak bir seçeneğe uyar. Seçenekler çakışmaz ve son seçenek bütün uzun süreleri yakalar.
:::

::: example ex:ask-bad-options (Örnek olmayan bir durum: çakışan seçenekler)
Eren şu seçenekleri veriyor: “0 ile 10 dakika arası”, “10 ile 20 dakika arası” ve “20 ile 30 dakika arası”. 10 dakikaya ihtiyacı olan bir öğrenci iki seçeneğe uyar, 35 dakikaya ihtiyacı olan bir öğrenci ise hiçbirine uymaz. Bu yüzden bazı öğrenciler iki kutuyu işaretler, bazıları hiçbirini işaretlemez ve Eren'in tablosunun toplamı öğrenci sayısına eşit olmaz.
:::

Sorunun sözcükleri de önemlidir. “Okul gününün çok uzun olduğuna katılmıyor musunuz?” sorusu insanları “evet” cevabına doğru iter. Adil bir soru bir cevabı akla getirmez: “Okul günü çok uzun mu, çok kısa mı, yoksa tam kararında mı?” Bir sorunun tek bir anlamı da olmalıdır. “Sık sık spor yapıyor musunuz?” sorusu farklı kişiler için farklı anlama gelir. “Geçen hafta kaç saat spor yaptınız?” sorusunun tek bir anlamı vardır.

## Farklı büyüklükteki grupları karşılaştırmak

Şimdi Mai'ye ve müdüre dönelim. @fig:ask-two-classes içinde (a) kısmındaki sayılar, A sınıfında daha fazla öğrencinin yürüdüğünü söyler. (b) kısmındaki yüzdeler ise B sınıfının daha büyük bir kısmının yürüdüğünü söyler. İkisi de doğrudur. Sayılar “kaç tane” sorusunu, yüzdeler “ne kadarı” sorusunu cevaplar. İki grubun büyüklüğü farklı olduğunda “yürümek nerede daha yaygın?” sorusu için oranlara ihtiyaç vardır.

::: figure fig:ask-two-classes {fig=s13-ask-two-classes width=0.95}
Farklı büyüklükte iki sınıf. (a) Sayılar: A sınıfının 30 öğrencisinden 12'si, B sınıfının 20 öğrencisinden 10'u yürüyor. (b) Yüzdeler: A sınıfının $\%40$'ı, B sınıfının $\%50$'si yürüyor.
:::

İki oranı karşılaştırmak için ikisini de yüzde olarak yazabiliriz ya da yalnızca doğal sayılarla çalışan bir kural kullanabiliriz.

::: proposition prop:ask-compare (İki oranı karşılaştırmak)
Bir grubun $m$ üyesinden $a$ tanesi, başka bir grubun $n$ üyesinden $b$ tanesi bir cevap versin ve $m$ ile $n$, 0'dan büyük olsun. O zaman $\tfrac{a}{m} < \tfrac{b}{n}$ olması için gerek ve yeter koşul $a \times n < b \times m$ olmasıdır.
:::

::: proof
İki kesri ortak payda olan $m \times n$ ile yazalım: $\tfrac{a}{m} = \tfrac{a \times n}{m \times n}$ ve $\tfrac{b}{n} = \tfrac{b \times m}{m \times n}$. Paydaları aynı ve pozitif olan iki kesir, paylarına göre karşılaştırılır. Böylece $\tfrac{a}{m} < \tfrac{b}{n}$ olması için gerek ve yeter koşul $a \times n < b \times m$ olmasıdır.
:::

İki sınıf için $a = 12$, $m = 30$, $b = 10$ ve $n = 20$ olur. O zaman $a \times n = 240$ ve $b \times m = 300$ bulunur. $240 < 300$ olduğu için A sınıfında yürüyenlerin oranı daha küçüktür.

::: example ex:ask-compare (İki kulüp)
Satranç kulübünün 24 üyesinden 9'u kızdır. Müzik kulübünün 32 üyesinden 13'ü kızdır. Hangi kulüpte kızların oranı daha büyüktür?

Adım 1. Sayılara ad verin: $a = 9$, $m = 24$, $b = 13$, $n = 32$.

Adım 2. Çapraz çarpın: $a \times n = 9 \times 32 = 288$ ve $b \times m = 13 \times 24 = 312$.

Adım 3. $288 < 312$ olduğu için @prop:ask-compare ile $\tfrac{9}{24} < \tfrac{13}{32}$ bulunur. Kızların oranı müzik kulübünde daha büyüktür.

Adım 4. Yüzdelerle kontrol edin: $\tfrac{9}{24} = \%37.5$ ve $\tfrac{13}{32}$ yaklaşık $\%40.6$'dır.
:::

::: pitfall pit:ask-counts (Farklı büyüklükteki grupların sayıları)
Kim şunu okuyor: “A kasabasında geçen yıl 300 trafik kazası oldu, B kasabasında 150. Demek ki A kasabasının yolları daha tehlikeli.” Ama A kasabasında B kasabasının dört katı kadar insan ve araba var. Trafik dört katı olunca aynı yollar yaklaşık 600 kaza verirdi. Sayıları karşılaştırmadan önce şunu sorun: “Kaçta kaç?”
:::

::: check chk:ask-plan
1. Bir veri araştırmasının dört adımını söyleyin.
2. “1 ya da 2 evcil hayvan”, “2 ya da 3 evcil hayvan” ve “3'ten fazla evcil hayvan” seçeneklerinde ne yanlış? Daha iyi seçenekler yazın.
3. “Kantin yemeklerinin kötü olduğunu düşünmüyor musunuz?” sorusunu adil bir soru olarak yeniden yazın.
4. C sınıfında 25 öğrencinin 7'si gözlük takıyor. D sınıfında 30 öğrencinin 8'i gözlük takıyor. Hangi sınıfta gözlüklülerin oranı daha büyüktür?
:::
