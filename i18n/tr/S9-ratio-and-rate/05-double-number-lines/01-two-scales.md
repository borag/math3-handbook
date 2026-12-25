---
title: Tek resimde iki ölçek
source: content/S9-ratio-and-rate/05-double-number-lines/01-two-scales.md
source_hash: "23a11c5d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bisikletli sabit bir hızla gidiyor. Her 2 saatte 10 km yol alıyor. Bir oran tablosu bu ikilileri sıralar: 2 saat ve 10 km, 4 saat ve 20 km, 6 saat ve 30 km. Çift sayı doğrusu aynı ikilileri, alt alta duran iki doğru üzerinde işaretler olarak gösterir.

## 0'ın altında 0 olan iki doğru

::: definition def:dnl-double-number-line (Çift sayı doğrusu) {lean="none: the name of a picture; the proposition of this section states the fact about the numbers"}
**Çift sayı doğrusu**, doğru orantılı iki niceliğin resmidir. Her nicelik için bir tane olmak üzere iki paralel sayı doğrusu vardır. Üstteki doğrudaki 0, alttaki doğrudaki 0'ın tam üstündedir. Üstteki doğrudaki her çentik, alttaki doğruda karşılık gelen değerin çentiğinin tam üstündedir. Her doğrunun kendi ölçeği vardır ve her doğruda çentikler değerleriyle orantılı aralıklarla yerleştirilir.
:::

Son cümle, resmi işleten kuraldır. Bisikletlinin üstteki doğrusunda 4 saat, 0'dan 2 saatin iki katı kadar uzaktadır. O hâlde alttaki doğruda 20 km de 0'dan 10 km'nin iki katı kadar uzakta olmalıdır. @fig:dnl-uneven içindeki (a) resmi bu kurala uyar. (b) resmi bu kuralı bozar.

::: figure fig:dnl-uneven {fig=s9-dnl-uneven width=1}
(a) Her 2 saatte 10 km için bir çift sayı doğrusu. Üstteki doğrudaki her 2 saatlik adım, alttaki doğrudaki 10 km'lik bir adımın üstündedir ve 4 saat, 20 km'nin üstündedir. (b) Aynı sayılar kötü çizilmiş. Kilometrelerin 0'ı saatlerin 0'ının altında değildir ve adımlar eşit değildir, bu yüzden resim bir oran göstermez.
:::

\(b) resminde 10 sayısı 2'nin biraz sağında, 20 sayısı ise 4'ün solunda duruyor. Resimde hiçbir şey 4 saatin 20 km ile eşleştiğini söylemiyor. 4 saatten dik aşağı okuyan biri 20 ile 30 arasında bir sayı bulur ve bu yanlıştır. Çift sayı doğrusu özenle çizilmelidir, yoksa yanlış cevaplar verir.

## Nasıl çizilir

@fig:dnl-build, 6 m kumaşın 9 lira tuttuğu bir hikâye için üç adımı gösteriyor.

::: figure fig:dnl-build {fig=s9-dnl-build width=1}
6 m kumaşın 9 lira tuttuğu bir hikâye için çift sayı doğrusunu çizmenin üç adımı. (1) İki doğru çizin ve 0'ı 0'ın altına koyun. (2) Bildiğiniz ikiliyi işaretleyin: 6 m, 9 liranın üstünde. (3) 0'dan 6 m'ye kadar olan uzunluğu eşit adımlara bölün ve 0'dan 9 liraya kadar olan uzunluğu aynı yerlerden bölün.
:::

1. Alt alta iki aynı uzunlukta doğru çizin. Her niceliğin adını sol ucuna yazın. İki doğrunun da sol ucuna 0 koyun.
2. Bildiğiniz ikiliyi işaretleyin. Burada 6 m'nin fiyatı 9 liradır, bu yüzden 6'yı üstteki doğruya, 9'u alttaki doğruya aynı yere koyun.
3. 0'dan bildiğiniz ikiliye kadar olan uzunluğu eşit adımlara bölün. Yaptığınız her çentik iki doğruda da vardır. @fig:dnl-build içinde 3 eşit adım var, bu yüzden her adım üstteki doğruda $6 \div 3 = 2$ m, alttaki doğruda $9 \div 3 = 3$ lira eder.

3\. adımdan sonra yeni ikilileri okuyabilirsiniz: 2 m, 3 lira tutar ve 4 m, 6 lira tutar. 3 adım seçtiniz, çünkü 6 ve 9'un ikisi de 3'ün katıdır. 2 eşit adımda 3 m'nin altındaki fiyat 9'un yarısı olurdu ve bu bir doğal sayı değildir. Bu yüzden 3 adım bu hikâyeye daha uygundur.

::: example ex:dnl-juice (Portakaldan meyve suyu)
On portakal 750 mL meyve suyu veriyor. Bir çift sayı doğrusu çizin ve 2, 4 ve 6 portakaldan elde edilen meyve suyunu bulun.

0'ı 0'ın altına koyun. 10 portakalı 750 mL'nin üstüne işaretleyin. Uzunluğu 5 eşit adıma bölün, çünkü 10 portakal, 2 portakallık 5 adımdır. Alttaki doğruda bir adım $750 \div 5 = 150$ mL eder. Demek ki 2 portakal 150 mL, 4 portakal 300 mL ve 6 portakal 450 mL verir. Kontrol edin: $6 \times 75 = 450$ ve $10 \times 75 = 750$, yani her iki ikilide de her portakal 75 mL verir.
:::

## İkililer neden aynı orandadır

@fig:dnl-steps, bölüm girişindeki pirinci daha uzun bir çift sayı doğrusunda gösteriyor. Üstteki doğruda 0'dan 3 kg'a kadar olan adım, alttaki doğruda 0'dan 8 liraya kadar olan adımla eşleşir.

::: figure fig:dnl-steps {fig=s9-dnl-steps width=1}
İki doğruda da eşit adımlar. Üstteki doğrudaki her 3 kg'lık adım, alttaki doğrudaki 8 liralık bir adımın üstündedir, bu yüzden 6 kg, 16 liranın ve 9 kg, 24 liranın üstündedir. Yarım adım, 4 liranın üstündeki 1.5 kg'dır.
:::

Üstteki doğrudaki her 3 kg'lık sıçrama, alttaki doğrudaki 8 liralık bir sıçramayla eşleşir. 2 sıçramadan sonra 6 kg ve 16 liradasınız. 3 sıçramadan sonra 9 kg ve 24 liradasınız. Yarım sıçrama 1.5 kg ve 4 liradır. Okuyabileceğiniz her ikili tam sıçramalardan ve yarım sıçramalardan oluşur, bu yüzden her ikili $3 : 8$ oranındadır.

::: proposition prop:dnl-same-ratio (Çift sayı doğrusunun ikilileri)
Bir çift sayı doğrusunda bilinen ikili üstte $a$, altta $b$ olsun; $a$ ve $b$ sıfırdan büyük olsun. O hâlde resimde üstte $x$, altta $y$ olan her ikili aynı $a : b$ oranındadır: $y = \tfrac{b}{a} \times x$.
:::

::: proof
Üstteki doğrunun 0'dan $a$'ya kadar uzunluğu $L$ olsun, yani $a$ değeri $L$ yerinde dursun. Üstteki doğrudaki çentikler değerleriyle orantılı aralıklarla yerleştirildiği için $x$ değeri $\tfrac{x}{a} \times L$ yerinde durur. Alttaki doğruda $b$ değeri aynı $L$ yerindedir, bu yüzden $y$ değeri $\tfrac{y}{b} \times L$ yerinde durur. Bir ikili, aynı yerdeki iki değerdir, bu yüzden $\tfrac{x}{a} \times L = \tfrac{y}{b} \times L$ olur. İki tarafı $L$'ye bölerek $\tfrac{x}{a} = \tfrac{y}{b}$ elde ederiz. Sonra iki tarafı $b$ ile çarparak $y = \tfrac{b}{a} \times x$ buluruz. $\tfrac{x}{a}$ sayısı, $x$'i elde etmek için gereken bilinen ikili kopyalarının sayısıdır ve aynı sayıda $b$ kopyası $y$'yi verir.
:::

İspat, tanımın iki kuralını da kullanır: 0'ın altında 0 olması ve çentiklerin değerlerle orantılı aralıklarla yerleştirilmesi. @fig:dnl-uneven içindeki (b) resminde olduğu gibi bir kural bozulursa ispat çöker ve ikililer aynı oranda olmaz.

$\tfrac{b}{a}$ sayısı, üstteki doğruda 1 birim için alttaki doğrudaki miktardır. @fig:dnl-uneven içindeki bisikletli için bu sayı $\tfrac{10}{2} = 5$'tir, yani her saatte 5 km yol alır. Resimde bu sayı, üstteki doğrudaki 1 çentiğinin altındaki değerdir.

::: pitfall pit:dnl-not-zero (Çift sayı doğrusu iki doğruda da 0'dan başlar)
Mai bir taksi için çift sayı doğrusu çiziyor. Ücret, binince 5 lira, sonra her kilometre için 2 lira. 0 km'yi 0 liranın, 4 km'yi 13 liranın üstüne koyuyor. Sonra 8 km'nin 26 liranın üstünde olduğunu okuyor. 8 km için gerçek ücret $5 + 8 \times 2 = 21$ liradır. Resmi yanlıştı, çünkü 0 km'nin ücreti 0 lira değildir: 0 km için ücret 5 liradır. Ücret ile uzaklık orantılı değildir, bu yüzden hiçbir çift sayı doğrusu onlara uymaz. Bir tane çizmeden önce şunu sorun: birinci niceliğin 0'ı ikincinin 0'ıyla mı eşleşiyor ve birincinin iki katı ikincinin iki katıyla mı eşleşiyor?
:::

::: check chk:dnl-two-scales
1. Bir tarif her 6 yumurta için 4 su bardağı süt kullanıyor. Üstteki doğruda 0, 2 ve 4 su bardağı olan bir çift sayı doğrusu çizin. Çentiklerin altına hangi yumurta sayıları gelir?
2. Leo, sabit hızla yürüyen biri için 0 km'yi 0 dakikanın, 5 km'yi 20 dakikanın ve 10 km'yi 30 dakikanın üstüne çiziyor. Neresi yanlış?
3. Bir musluk 3 dakikada 18 L su veriyor. 1 dakikadaki suyu bulmak için bir çift sayı doğrusu kullanın.
:::
