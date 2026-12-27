---
title: Bir hikâyedeki iki bilgi
source: content/S14-linear-functions/04-two-points/03-tpt-stories.md
source_hash: "d44a31aa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Thu, 2 kg'lık bir torbayı bir yaya asıyor ve yayın uzunluğu 14 cm oluyor. 5 kg'lık bir torbayla uzunluk 20 cm oluyor. Çok büyük olmayan yükler için bir yayın uzunluğu, yükün doğrusal fonksiyonudur. Bu yüzden bu iki bilgi kuralın tamamını verir. Yük hiç yokken yay kaç cm uzunluğundadır? 3 kg yükle kaç cm olur? Bu kısımda bir hikâyenin iki bilgisini doğrusal bir kurala çevireceğiz ve kuraldaki sayıların anlamını okuyacağız.

## İki değer bir doğrusal fonksiyonu belirler

$f(x) = mx + b$ doğrusal fonksiyonunda iki sayı vardır: $m$ ve $b$. Bu yüzden iki bilginin onları bulmaya yeteceğini bekleriz. Aşağıdaki önerme bunu fonksiyonların diliyle söyler. @thm:tpt-two-points sonucundan çıkar.

::: proposition prop:tpt-two-values (İki değer bir doğrusal fonksiyonu belirler)
$x_1 \neq x_2$ olsun ve $y_1$ ile $y_2$ herhangi iki sayı olsun. $f(x_1) = y_1$ ve $f(x_2) = y_2$ koşullarını sağlayan tam olarak bir tane $f(x) = mx + b$ doğrusal fonksiyonu vardır. Özellikle, iki farklı girdide aynı değerleri alan iki doğrusal fonksiyon aynı fonksiyondur.
:::

::: proof
$f(x_1) = y_1$ koşulu, $(x_1, y_1)$ noktasının $y = mx + b$ grafiğinin üzerinde olduğunu söyler. $f(x_2) = y_2$ koşulu aynısını $(x_2, y_2)$ için söyler. @thm:tpt-two-points sonucuna göre, grafiği iki noktayı da içeren tam olarak bir tane $y = mx + b$ denklemi vardır. Yani böyle bir fonksiyon tam olarak bir tanedir.

Şimdi $f$ ve $g$, $f(x_1) = g(x_1)$ ve $f(x_2) = g(x_2)$ olan iki doğrusal fonksiyon olsun. Bu değerlere $y_1$ ve $y_2$ deyin. O zaman hem $f$ hem $g$, $x_1$ ve $x_2$ girdilerinde $y_1$ ve $y_2$ değerlerini alır. Böyle bir doğrusal fonksiyon yalnızca bir tanedir, bu yüzden $f = g$.
:::

İkinci madde bir kontrol olarak işe yarar. İki kişi aynı hikâye için iki formül bulursa ve formüller iki girdide aynı değeri veriyorsa, formüller aynıdır. Tek değer yetmez: $y = x + 1$ ve $y = 2x$ doğruları $x = 1$ için aynı değeri verir ama farklıdır.

## Yay

::: example ex:tpt-spring (Bir yayın uzunluğu)
Yay, 2 kg yükle 14 cm, 5 kg yükle 20 cm uzunluğundadır. $w$ kg yük için cm cinsinden $L$ uzunluğunun kuralını bulun. @fig:tpt-spring iki bilgiyi ve doğruyu gösteriyor.

Adım 1. Bilgileri $(w, L)$ noktaları olarak yazın: $(2, 14)$ ve $(5, 20)$.

Adım 2. Eğim $\frac{20 - 14}{5 - 2} = \frac{6}{3} = 2$ olur.

Adım 3. $b$'yi bir noktadan bulun: $14 = 2 \times 2 + b$, yani $b = 10$.

Adım 4. Kural $L = 2w + 10$ olur.

Adım 5. Diğer bilgiyle kontrol edin: $2 \times 5 + 10 = 20$.
:::

::: figure fig:tpt-spring {fig=s14-tpt-spring width=0.55}
Yayın uzunluğu: 2 kg ile 14 cm ve 5 kg ile 20 cm. İki noktadan geçen doğru düşey ekseni 10'da keser, bu da yük yokken uzunluktur. Eğimi 2, her kilogramın yayı 2 cm uzattığını söyler.
:::

Şimdi kuraldaki sayıları okuyalım. 2 eğiminin birimi “her kg için cm”dir: fazladan her kilogram yayı 2 cm uzatır. $L$-keseni olan 10, $w = 0$ iken uzunluktur: yük yokken yay 10 cm uzunluğundadır. 3 kg yükle yay $2 \times 3 + 10 = 16$ cm uzunluğunda olur.

Kural yalnızca $w \geq 0$ için anlamlıdır ve gerçek bir yayın biçimi büyük bir yük altında bozulur. Bu tür sınırlara Kısım 4'te döneceğiz.

## Celsius ve Fahrenheit

Sıcaklık iki farklı ölçekle ölçülebilir. Su 0 santigrat derecede, yani 32 Fahrenheit derecede donar. Su 100 santigrat derecede, yani 212 Fahrenheit derecede kaynar. Bir ölçekten ötekine geçiş doğrusal bir fonksiyondur, bu yüzden bu iki bilgi kuralı verir.

::: example ex:tpt-temperature (Celsius'tan Fahrenheit'e)
$C$ santigrat derece sıcaklık için $F = mC + b$ kuralını bulun.

Adım 1. Bilgiler $(C, F) = (0, 32)$ ve $(100, 212)$ noktalarıdır.

Adım 2. Eğim $\frac{212 - 32}{100 - 0} = \frac{180}{100} = \tfrac{9}{5}$ olur.

Adım 3. İlk nokta düşey eksen üzerindedir, bu yüzden $b = 32$.

Adım 4. Kural $F = \tfrac{9}{5}C + 32$ olur.

Adım 5. Kontrol edin: $\tfrac{9}{5} \times 100 + 32 = 180 + 32 = 212$.
:::

$\tfrac{9}{5}$ eğimi, Celsius ölçeğinde 5 derecelik bir artışın Fahrenheit ölçeğinde 9 derecelik bir artış olduğunu söyler.

## Tablodaki bilgiler

Bazen bir hikâye iki bilgiden fazlasını bir tabloda verir. O zaman önce bilgilerin bir doğruya uyup uymadığını sormalıyız. Bölüm 2'deki test buna cevap verir: noktalar, ancak ve ancak ilk noktadan diğer her noktaya eğim aynıysa bir doğru üzerindedir. İşte kullanım süresini ve ücreti gösteren bir bisiklet kiralama tablosu.

| Saat $x$ | 1 | 3 | 4 | 6 |
|---|---|---|---|---|
| Ücret $y$ | 9 | 17 | 21 | 29 |

$(1, 9)$ noktasından diğer üç noktaya eğimler $\frac{17 - 9}{3 - 1} = 4$, $\frac{21 - 9}{4 - 1} = 4$ ve $\frac{29 - 9}{6 - 1} = 4$ olur. Hepsi eşittir, bu yüzden dört nokta bir doğru üzerindedir. Eğim 4'tür ve $9 = 4 \times 1 + b$ denkleminden $b = 5$ bulunur. Kural $y = 4x + 5$ olur: 5 lira sabit ücret ve her saat için 4 lira.

::: example ex:tpt-not-line (Örnek olmayan bir durum)
Bir ağaç 1 yıl sonra 3 m, 2 yıl sonra 5 m ve 4 yıl sonra 11 m boyundadır. $(1, 3)$ noktasından $(2, 5)$ noktasına eğim 2'dir ama $(1, 3)$ noktasından $(4, 11)$ noktasına eğim $\frac{8}{3}$ olur. Eğimler farklıdır, bu yüzden üç nokta bir doğru üzerinde değildir ve üç bilgiye de uyan doğrusal bir kural yoktur. Yalnızca ilk iki bilgiyi kullansaydık $y = 2x + 1$ kuralını bulurduk ve bu kural 4 yıl sonra 11 m değil, $2 \times 4 + 1 = 9$ m verirdi. İki bilgi doğrusal bir kuralı belirler ama hikâyenin doğrusal olup olmadığını bize söyleyemez.
:::

::: pitfall pit:tpt-first-value (İlk değer başlangıç değeri değildir)
Canan bisiklet tablosunu okuyor ve şöyle diyor: “Sabit ücret 9 lira, çünkü ilk ücret 9 lira.” Ama 9 lira, 0 saatin değil 1 saatin ücretidir. Sabit ücret $y$-kesenidir, yani $x = 0$ iken değerdir ve burada 5 liradır. Bir tablonun ilk sütunu çoğu zaman 0 için olan sütun değildir. $b$'yi denklemden bulun ya da tabloda bir adım geriye gidin: bir saat az, 4 lira eksik demektir.
:::

::: check chk:tpt-stories
1. Bir tesisatçı 2 saatlik bir iş için 70 lira, 5 saatlik bir iş için 130 lira alıyor. Ücretin kuralını bulun ve eğimin ve $y$-keseninin ne anlama geldiğini söyleyin.
2. Bir mum 2 saat sonra 16 cm, 5 saat sonra 10 cm boyundadır. Boyunun kuralını bulun ve mum yakıldığında boyunu bulun.
3. Bu tablonun noktaları bir doğru üzerinde mi? $x$: 2, 4, 7; $y$: 1, 6, 13.
4. $y = 3(x - 2) + 5$ ve $y = 3x - 1$ formülleri $x = 0$ ve $x = 1$ için aynı değeri veriyor. Birincisini açmadan ne söyleyebilirsiniz?
:::
