---
title: Yamuğun alanı
source: content/S7-shapes-area-and-volume/07-cut-and-move/04-cutm-trapezoid.md
source_hash: "32557375"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yamuğun bir çift paralel kenarı vardır. Bu kitapta bu kenarlara yamuğun iki tabanı diyoruz. Yüksekliği, tabanlar arasındaki dik uzaklıktır. Üçgendeki yöntem yamukta da işe yarar: iki kopya bir paralelkenar oluşturur.

## İki yamuk bir paralelkenar oluşturur

@fig:cutm-trap-double içindeki (a) resmine bakın. ABCD yamuğunun paralel kenarları 7 cm ve 3 cm, yüksekliği 4 cm'dir. Kâğıttan iki tane kesin. Kopyayı yarım dönüş çevirin ve (b) resmindeki gibi eğik BC kenarına dayayın. İki yamuk bir paralelkenar oluşturur.

::: figure fig:cutm-trap-double {fig=s7-cutm-trap-double width=0.95}
(a) Paralel kenarları 7 cm ve 3 cm, yüksekliği 4 cm olan bir yamuk. (b) M noktası çevresinde yarım dönüş çevrilen bir kopya, yamukla birlikte bir paralelkenar oluşturur.
:::

Paralelkenarın alt kenarında birinci yamuğun uzun kenarı ile kopyanın kısa kenarı vardır: $7 + 3 = 10$ cm. Üst kenarında kısa kenar ile uzun kenar vardır: $3 + 7 = 10$ cm. Yükseklik hâlâ 4 cm'dir. Demek ki paralelkenarın alanı $10 \times 4 = 40\ \text{cm}^2$, yamuğun alanı da bunun yarısıdır: $40 \div 2 = 20\ \text{cm}^2$.

::: proposition prop:cutm-trapezoid (Yamuğun alanı)
Bir yamuğun paralel kenarları $a$ ve $b$, yüksekliği de bu kenarlar arasındaki uzaklık olan $h$ olsun. Alanı, paralel kenarların toplamının yükseklikle çarpımının 2'ye bölümüdür:
$$\text{alan} = (a + b) \times h \div 2.$$
:::

::: proof (Neden işe yarar)
Yamuğun bir kopyasını, @fig:cutm-trap-double içindeki gibi, bir eğik kenarın orta noktası çevresinde yarım dönüş çevirin. Kopya bu kenara oturur. Yeni şeklin tabanı $a + b$, üst kenarı da $a + b$'dir. Alt ve üst kenarı paralel ve eşit uzunlukta olduğu için bu şekil, tabanı $a + b$ ve yüksekliği $h$ olan bir paralelkenardır. @prop:cutm-para ile alanı $(a + b) \times h$ olur. Bu şekil alanları eşit iki yamuktan oluşur, bu yüzden her yamuğun alanı $(a + b) \times h \div 2$'dir.
:::

Paralelkenar da $a$ ile $b$ eşit uzunlukta olan bir yamuktur. O zaman kural $(a + a) \times h \div 2 = a \times h$ verir. Bu, paralelkenarın kuralıdır. Üçgen, üst kenarı bir noktaya küçülmüş bir yamuk gibidir, yani $b = 0$. O zaman kural $a \times h \div 2$ verir. Bu da üçgenin kuralıdır. Tek bir kural üçünü de kapsar.

## İki yol daha

Kuralı başka kesimlerle kontrol edebilirsiniz. @fig:cutm-trap-split içindeki (a) resminde DB köşegeni yamuğu iki üçgene böler. İkisinin de yüksekliği 4 cm'dir, çünkü tabanları iki paralel kenar üzerindedir. Alttaki üçgenin tabanı 7 cm, üsttekinin tabanı 3 cm'dir. Alan $7 \times 4 \div 2 + 3 \times 4 \div 2 = 14 + 6 = 20\ \text{cm}^2$ olur.

::: figure fig:cutm-trap-split {fig=s7-cutm-trap-split width=0.95}
(a) Bir köşegen yamuğu iki üçgene böler. (b) Yamuğu yarı yüksekliğinden kesin, üst parçayı çevirip sağ uca koyun: parçalar 10 cm uzunluğunda ve 2 cm yüksekliğinde bir paralelkenar oluşturur.
:::

\(b) resminde yamuğu yarı yüksekliğinden, tabanın 2 cm yukarısından kesin. Üst parçayı kesiğin sağ ucu çevresinde yarım dönüş çevirin. Üst parça, alt parçanın sağ ucuna oturur. Yeni şekil, tabanı $7 + 3 = 10$ cm ve yüksekliği eski yüksekliğin yarısı olan 2 cm olan bir paralelkenardır. Alanı $10 \times 2 = 20\ \text{cm}^2$ olur. Bu yol yalnızca bir yamuk ister ve kuralı $(a + b) \times (h \div 2)$ olarak gösterir.

::: example ex:cutm-bed-c (C tarhı)
@fig:cutm-opening içindeki C tarhının paralel kenarları 5 m ve 3 m, yüksekliği 3 m'dir. Alanı $(5 + 3) \times 3 \div 2 = 8 \times 3 \div 2 = 12\ \text{m}^2$ olur. Böylece üç tarh için $12 + 6 + 12 = 30$ torba kompost gerekir.
:::

::: example ex:cutm-field (Bir tarla)
Bir tarla, paralel kenarları 120 m ve 80 m olan bir yamuktur. Bu kenarlar birbirinden 50 m uzaktadır. Alanı $(120 + 80) \times 50 \div 2 = 200 \times 50 \div 2 = 5000\ \text{m}^2$ olur. Bu, yarım hektardır, çünkü $1\ \text{ha} = 10\,000\ \text{m}^2$ (Bölüm 6).
:::

::: pitfall pit:cutm-trap-sides (Paralel kenarları kullanın)
Kuralda $a$ ve $b$ iki paralel kenardır, $h$ de aralarındaki uzaklıktır. Eğik kenarları kullanmayın. Yamuk yan yatmışsa sayfayı paralel kenarlar yatay olacak biçimde çevirin, sonra yüksekliği bulun.
:::

::: check chk:cutm-trapezoid
1. Paralel kenarları 6 cm ve 10 cm, yüksekliği 5 cm olan bir yamuğun alanını bulun.
2. 1\. sorunun cevabını kontrol edin: yamuğu bir köşegen boyunca iki üçgene kesin ve alanlarını toplayın.
3. Bir yamuğun alanı $36\ \text{cm}^2$, yüksekliği 4 cm'dir. Paralel kenarlardan biri 7 cm'dir. Öbürü kaç cm'dir?
:::
