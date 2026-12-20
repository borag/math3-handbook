---
title: Hız birimleri
source: content/S9-ratio-and-rate/04-speed/03-units-of-speed.md
source_hash: "9d39c7ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çita kısa bir süre için yaklaşık 30 m/s hızla koşabilir. Bir taşra yolundaki araba 72 km/sa hızla gider. Hangisi daha hızlı? 72 sayısı 30'dan büyük ama birimler farklı. İki hızı karşılaştırmak için ikisini aynı birimle yazın.

## Üç yaygın birim

Hız, bir zaman biriminde alınan yoldur. Bu yüzden hız biriminde bir uzunluk birimi ve bir zaman birimi bulunur. Üç birim yaygındır.

- Saatte kilometre, km/sa: arabalar, trenler ve uzun yolculuklar için.
- Saniyede metre, m/s: koşucular, rüzgâr, ses ve bilim için.
- Dakikada metre, m/dk: yürüyenler ve kısa yolculuklar için.

Bir hızın sayısı birimle değişir ama hızın kendisi değişmez. @sec:how-fast kısmında Mai her dakikada 80 m yürür. 60 dakikada $60 \times 80 = 4800$ m yürür, bu da 4.8 km eder. Yani onun hızı 80 m/dk ve aynı zamanda 4.8 km/sa'tir.

## Saatte kilometreden saniyede metreye

::: proposition prop:spd-kmh-ms (36 km/sa, 10 m/s eder)
36 km/sa hız, 10 m/s hızla aynıdır. Genel olarak, bir hızı km/sa biriminden m/s birimine çevirmek için onu 3.6'ya bölün. Bir hızı m/s biriminden km/sa birimine çevirmek için onu 3.6 ile çarpın.
:::

::: proof
36 km/sa hız, her saatte 36 km demektir. Bir kilometre 1000 m'dir, bu yüzden 36 km, $36 \times 1000 = 36\,000$ m eder. Bir saat, 60 saniyelik 60 dakikadır, bu yüzden 1 saat, $60 \times 60 = 3600$ saniye eder. Demek ki hız, her 3600 saniye için 36 000 m'dir. Sabit hızda eşit zamanlarda eşit yollar alınır, bu yüzden bir saniyede alınan yol $36\,000 \div 3600 = 10$ m'dir. Bu da 10 m/s eder.

Aynı adımlar her hız için işler. $v$ km/sa hız, her 3600 saniye için $1000 \times v$ m'dir. Bir saniyede $1000 \times v \div 3600$ m eder. $3600 \div 1000 = 3.6$ olduğundan bu, her saniyede $v \div 3.6$ m eder. Geri dönersek, $w$ m/s hız, her saniyede $w$ m'dir. Bir saatte $3600 \times w$ m eder, bu da bir saatte $3600 \times w \div 1000 = 3.6 \times w$ km'dir.
:::

@fig:spd-convert, ispatı bir [[ratio-table]] olarak gösteriyor. İlk sütun, 3600 saniye için 36 000 m'dir. İki sayıyı da 60'a bölün, 60 saniye için 600 m bulursunuz: bir dakikalık yol. İkisini yine 60'a bölün, 1 saniye için 10 m bulursunuz: bir saniyelik yol. Metrenin saniyeye oranı her sütunda aynı kalır, çünkü her adım iki satırı da aynı sayıya böler.

::: figure fig:spd-convert {fig=s9-spd-convert width=1}
Metre ve saniyeden oluşan bir oran tablosu olarak 36 km/sa hız. Her ok iki satırı da 60'a böler. Son sütun 1 saniye için 10 m der, yani 36 km/sa, 10 m/s eder.
:::

3.6 sayısı bir dönüşüm çarpanıdır: bir hızın sayısını bir birimden başka bir birime çevirir. Bölüm 5 her türlü dönüşüm çarpanı hakkındadır. @fig:spd-chart, 3.6 çarpanını bir çift sayı doğrusu olarak gösteriyor ve onu bir çizelge gibi kullanabilirsiniz.

::: figure fig:spd-chart {fig=s9-spd-chart width=1}
Hızların bir çizelgesi: üst doğruda saniyede metre, alt doğruda saatte kilometre. Alt doğrudaki her sayı, üstündeki sayının 3.6 katıdır. 10 m/s ve 36 km/sa ikilisi işaretlenmiştir.
:::

::: example ex:spd-units (İki birimle hızlar)
- Çita yaklaşık 30 m/s hızla koşar. Bu, $30 \times 3.6 = 108$ km/sa eder. 72 km/sa giden araba $72 \div 3.6 = 20$ m/s hızla gider. Yani çita daha hızlıdır.
- İyi bir koşucu 100 m'yi yaklaşık 10 saniyede koşar. Bu yaklaşık 10 m/s eder ve $10 \times 3.6 = 36$ km/sa'tir.
- Leo 250 m/dk hızla bisiklet sürer. Bir saatte $60 \times 250 = 15\,000$ m gider, bu da 15 km eder. Hızı 15 km/sa'tir.
- 54 km/sa rüzgâr, $54 \div 3.6 = 15$ m/s eder.
:::

::: example ex:spd-not-speed (Hız olmayan bir birimli oran)
Bir araba her 15 km için 1 litre yakıt harcar. Bunu 15 km/L diye yazarlar, “litrede 15 kilometre”. Birimde bir eğik çizgi vardır ve bu bir birimli orandır ama bir hız değildir. İkinci birimi bir zaman değil, bir hacimdir. Araba, hangi hızda olursa olsun her litre yakıt için 15 km gider. 15 km/L'yi km/sa'e çeviremezsiniz, çünkü bu oran zaman hakkında hiçbir şey söylemez. Bir hız biriminde eğik çizgiden sonra her zaman bir zaman birimi bulunur.
:::

## Her hız birimini çevirmek

Her birim çifti için bir çarpan hatırlamanız gerekmez. Hızı bir zamanda alınan yol olarak yazın, her birimi çevirin ve bir zaman birimi elde etmek için bölün.

::: example ex:spd-change-units (m/dk ve km/sa ile bir yürüyücü)
Bir yürüyücü 5.4 km/sa hızla gidiyor. Hızı m/dk ve m/s olarak bulun.

Adım 1. Hızı bir zamanda alınan yol olarak yazın. Yürüyücü 1 saatte 5.4 km gider.

Adım 2. Her birimi çevirin. 5.4 km, $5.4 \times 1000 = 5400$ m eder ve 1 saat, 60 dakika eder. Yani yürüyücü 60 dakikada 5400 m gider.

Adım 3. Bir zaman birimi elde etmek için bölün. Yürüyücü bir dakikada $5400 \div 60 = 90$ m gider, yani hız 90 m/dk'dır. Bir dakika 60 saniye olduğundan yürüyücü bir saniyede $90 \div 60 = 1.5$ m gider ve hız 1.5 m/s'dir.

Adım 4. Çarpanla kontrol edin. $5.4 \div 3.6 = 1.5$, yani 5.4 km/sa, 1.5 m/s eder.
:::

::: pitfall pit:spd-wrong-way (Bölmeniz gereken yerde çarpmak)
Leo 36 km/sa hızı m/s birimine çeviriyor. 3.6 sayısını hatırlıyor ve $36 \times 3.6 = 129.6$ m/s buluyor. Bu, bir yarış arabasından bile hızlıdır, yani bir yanlışlık var. Bir saniyede fazla yol gidilmez, bu yüzden m/s cinsinden sayı her zaman km/sa cinsinden sayıdan küçüktür: 3.6'ya bölün. Her cevabı sağduyuyla deneyin. Bir yürüyücü yaklaşık 1 ya da 2 m/s, bir bisikletli yaklaşık 5 m/s, otoyoldaki bir araba yaklaşık 30 m/s hızla gider.
:::

::: check chk:spd-units
1. 90 km/sa hızı m/s birimine çevirin.
2. 25 m/s hızı km/sa birimine çevirin.
3. Bir yüzücü 1.2 m/s hızla yüzüyor. Bir tekne 4 km/sa hızla gidiyor. Hangisi daha hızlı?
4. 3 km/sa hızı m/dk birimine çevirin.
:::
