---
title: Metrekare, hektar ve kilometrekare
source: content/S7-shapes-area-and-volume/06-area-of-rectangles/02-arect-square-metres.md
source_hash: "5f151cad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir santimetrekare bir kartpostal için iyidir ama bir zemin için çok küçüktür. Bu kısımda alanın daha büyük birimleriyle tanışacak ve bir birimden diğerine geçmeyi öğreneceksiniz.

## Metrekare

Kenarları 1 m olan bir karenin alanına **metrekare** denir. Bunu $1\ \text{m}^2$ diye yazarız. Metrekareyle S3'te bir zemin için tanışmıştınız. Yere bantla 1 m'ye 1 m'lik bir kare çizin. İçinde yaklaşık dört çocuk durabilir.

Bir metrekarede kaç santimetrekare var? Birçok çocuk 100 der, çünkü 1 m, 100 cm'dir. Bunun neden yanlış olduğunu görmek için @fig:arect-square-metre içindeki resme bakın.

::: figure fig:arect-square-metre {fig=s7-arect-square-metre width=0.6}
Kenarları 100 cm olan bir metrekare, 10 satırda onar tane 10 cm'ye 10 cm'lik bloğa bölünmüş. Köşedeki blok 100 santimetrekareye bölünmüş.
:::

::: proposition prop:arect-square-metre (Metrekare ve santimetrekare)
$$1\ \text{m}^2 = 10\,000\ \text{cm}^2.$$
:::

::: proof (Neden işe yarar)
Bir metrekare, kenarları 100 cm olan bir karedir. @prop:arect-area gereği, santimetrekare cinsinden alanı $100 \times 100 = 10\,000$ olur. Resim de aynı sayımı gösterir. Metrekarede her satırda 10 blok olan 10 satır vardır, yani 100 blok. Her blok 10 cm'ye 10 cm olduğu için 100 santimetrekaredir. Toplamda $100 \times 100 = 10\,000$ santimetrekare vardır.
:::

Aynı biçimde, 1 cm, 10 mm olduğu için $1\ \text{cm}^2 = 10 \times 10 = 100\ \text{mm}^2$ olur. @fig:arect-decimal içindeki (c) resmi bunu gösterir. Kural şudur: bir uzunluk birimi başka bir birimin $k$ katıysa, bir kare birim diğer kare birimin $k \times k$ katıdır.

::: example ex:arect-cloth (Kumaşa dönelim)
@pit:arect-units içindeki kumaş parçasının alanı $1\ \text{m}^2$, yani $10\,000\ \text{cm}^2$'dir. Bunlar aynı alandır: $1\ \text{m}^2 = 10\,000\ \text{cm}^2$.
:::

::: example ex:arect-change-units (Birimi değiştirin)
Bir masanın üstü $1.5\ \text{m}^2$'dir. Santimetrekare cinsinden $1.5 \times 10\,000 = 15\,000\ \text{cm}^2$ olur. Bir afiş $2500\ \text{cm}^2$'dir. Metrekare cinsinden $2500 \div 10\,000 = 0.25\ \text{m}^2$ olur, yani bir metrekarenin dörtte biri.
:::

## Hektar ve kilometrekare

Tarlalar, çiftlikler ve parklar odalardan çok daha büyüktür. Bunlar için hektar kullanırız. Kenarları 100 m olan bir karenin alanına **hektar** denir. Bunu 1 ha diye yazarız. Uzunluk çarpı genişlik ile $1\ \text{ha} = 100 \times 100 = 10\,000\ \text{m}^2$ olur. Büyük bir futbol sahası bir hektardan biraz küçüktür. @fig:arect-hectare içindeki (a) resmine bakın.

::: figure fig:arect-hectare {fig=s7-arect-hectare width=0.85}
(a) Bir hektar: 100 m'ye 100 m'lik bir kare, 10 m'ye 10 m'lik 100 kareden oluşur. (b) Bir kilometrekare: 1 km'ye 1 km'lik bir kare, 100 hektardan oluşur.
:::

Kentler, göller ve ülkeler için kilometrekare kullanırız. Kenarları 1 km olan bir karenin alanına **kilometrekare** denir. Bunu $1\ \text{km}^2$ diye yazarız. Kenarları 1000 m olduğu için $1000 \times 1000 = 1\,000\,000\ \text{m}^2$ eder. @fig:arect-hectare içindeki (b) resmi, kilometrekarenin her satırda 10 hektar olan 10 satır olduğunu da gösterir: $1\ \text{km}^2 = 100\ \text{ha}$.

::: example ex:arect-field (Hektar cinsinden bir tarla)
Bir çeltik tarlası 250 m uzunluğunda ve 120 m genişliğindedir. Alanı $250 \times 120 = 30\,000\ \text{m}^2$ olur. Bir hektar $10\,000\ \text{m}^2$ olduğu için tarla $30\,000 \div 10\,000 = 3$ ha'dır.
:::

## Birim merdiveni

@fig:arect-ladder içindeki resim, bütün alan birimlerini en büyükten en küçüğe doğru yan yana dizer. Bir sonraki küçük birime geçmek için çarpın. Bir sonraki büyük birime geçmek için bölün.

::: figure fig:arect-ladder {fig=s7-arect-ladder width=0.95}
Alan birimleri ve her adımda çarpılacak ya da bölünecek sayı.
:::

Bir birimi değiştirmeden önce şunu sorun: sayı büyümeli mi, küçülmeli mi? Küçük bir birim daha çok kez sığar, bu yüzden sayı büyür. $3\ \text{m}^2$'lik bir alan $30\,000\ \text{cm}^2$ eder, $0.0003\ \text{cm}^2$ değil.

::: pitfall pit:arect-100 (Alan birimleri uzunluk birimleri gibi çevrilmez)
Kim $4\ \text{m}^2 = 400\ \text{cm}^2$ yazıyor. Uzunluklar için olan adımı kullanmış: 1 m = 100 cm. Alanlarda adım $100 \times 100$ olur, yani $4\ \text{m}^2 = 40\,000\ \text{cm}^2$. Küçük karelere bölünmüş bir metrekare resmi hatayı hemen gösterir.
:::

## İyi bir birim seçin

Sayı ne çok büyük ne çok küçük olsun diye bir birim seçin:

- bir posta pulu, bir madenî para ya da bir sayfa: milimetrekare ya da santimetrekare;
- bir çalışma masası, bir oda ya da bir ev: metrekare;
- bir bahçe, bir park ya da bir çiftlik: metrekare ya da hektar;
- bir kent, bir göl ya da bir ülke: kilometrekare.

::: check chk:arect-units
1. $2\ \text{m}^2$ alanı santimetrekareye, $35\,000\ \text{cm}^2$ alanı metrekareye çevirin.
2. Bir park 400 m uzunluğunda ve 300 m genişliğindedir. Alanını metrekare ve hektar cinsinden bulun.
3. Bir gölün alanı $12\ \text{km}^2$'dir. Bu kaç hektardır?
4. Bir futbol sahasının, bir telefon ekranının ve bir adanın alanı için hangi birimi kullanırsınız?
:::
