---
title: Bir doğrunun eksenleri kestiği yerler
source: content/S14-linear-functions/03-slope-intercept/01-yeq-intercepts.md
source_hash: "0d4e5bc0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir taksi, bindiğinizde 3, her kilometre için de 2 ücret alır. $x$ km'lik bir yolculuğun ücreti $y = 2x + 3$'tür. 0 km'lik bir yolculuk için ücret 3'tür. Grafikte bu, doğrunun düşey ekseni kestiği $(0, 3)$ noktasıdır. 3 sayısı, hikâyenin başlangıç değeridir. Düşey olmayan bir doğru düşey ekseni tam olarak bir noktada keser ve bu noktanın bir adı vardır.

## İki kesişim

::: definition def:yeq-intercepts (Kesişimler) {lean="none: the school names for the second coordinate of the meeting point with the vertical axis and the first coordinate of the meeting point with the horizontal axis"}
$L$, koordinat düzleminde bir doğru olsun. $L$ düşey ekseni tam olarak bir $(0, b)$ noktasında kesiyorsa, $b$ sayısına $L$ doğrusunun **y-kesişimi** denir. $L$ yatay ekseni tam olarak bir $(a, 0)$ noktasında kesiyorsa, $a$ sayısına $L$ doğrusunun **x-kesişimi** denir.
:::

Kesişim bir sayıdır, bir nokta değildir. Taksi doğrusunun $y$-kesişimi olan 3, $(0, 3)$ noktasına aittir. Düşey eksende birinci koordinat her zaman 0'dır, bu yüzden noktayı adlandırmak için 3 sayısı yeterlidir. Yatay eksende ikinci koordinat her zaman 0'dır.

@fig:yeq-intercepts iki kesişimi de olan bir doğruyu gösteriyor. Çoğu doğrunun ikisi de vardır. $y = 4$ gibi yatay bir doğru yatay ekseni hiç kesmez, bu yüzden $x$-kesişimi yoktur. $x = -2$ gibi düşey bir doğrunun $y$-kesişimi yoktur. Orijinden geçen bir doğrunun $x$-kesişimi 0, $y$-kesişimi de 0'dır.

::: figure fig:yeq-intercepts {fig=s14-yeq-intercepts width=0.55}
$y = -\tfrac{1}{2}x + 2$ doğrusu. Düşey ekseni $(0, 2)$ noktasında keser, bu yüzden $y$-kesişimi 2'dir. Yatay ekseni $(4, 0)$ noktasında keser, bu yüzden $x$-kesişimi 4'tür.
:::

## y = mx + b doğrusunun kesişimleri

Denklemiyle verilen bir doğru için kesişimleri biraz cebirle buluruz. Düşey eksendeki noktalar, birinci koordinatı 0 olan noktalardır. Yatay eksendeki noktalar, ikinci koordinatı 0 olan noktalardır.

::: proposition prop:yeq-y-intercept (y = mx + b doğrusunun y-kesişimi)
$y = mx + b$ doğrusunun $y$-kesişimi $b$'dir.
:::

::: proof
Düşey eksenin bir noktasında birinci koordinat 0'dır. Doğrunun birinci koordinatı 0 olan noktasının ikinci koordinatı $m \times 0 + b = b$'dir. Demek ki doğru düşey ekseni $(0, b)$ noktasında keser ve başka hiçbir noktada kesmez, çünkü doğrusal bir fonksiyonun her girdisinin tek bir çıktısı vardır. Böylece $y$-kesişimi $b$'dir.
:::

Yani $b$, 0 girdisi için çıktıdır, Bölüm 1'deki başlangıç değeridir. Taksi için bu, sabit ücret olan 3'tür. Mum için de başlangıç boyu olan 20'dir.

::: proposition prop:yeq-x-intercept (y = mx + b doğrusunun x-kesişimi)
$m \neq 0$ olsun. $y = mx + b$ doğrusunun $x$-kesişimi, $mx + b = 0$ denkleminin çözümü olan $-\tfrac{b}{m}$ sayısıdır.
:::

::: proof
Yatay eksenin bir noktasında ikinci koordinat 0'dır. Demek ki doğru yatay ekseni, $mx + b = 0$ olan $(x, 0)$ noktalarında keser. Bu, $x$ için bir [[linear-equation|birinci dereceden denklem]]dir. İki taraftan $b$ çıkarın: $mx = -b$. İki tarafı 0 olmayan $m$'ye bölün: $x = -\tfrac{b}{m}$. Denklemin tam olarak bir çözümü vardır, bu yüzden doğru yatay ekseni tam olarak bir noktada keser ve $x$-kesişimi $-\tfrac{b}{m}$'dir.
:::

$-\tfrac{b}{m}$ formülünü ezberlemek gerekmez. $y = 0$ koyup çözmek yeterlidir. $m = 0$ olduğunda $y = b$ doğrusu yataydır. $b \neq 0$ ise $x$-kesişimi yoktur, $b = 0$ ise doğru yatay eksenin kendisidir.

::: example ex:yeq-find-intercepts (Kesişimleri bulmak)
1. $y = 3x - 6$ için: $y$-kesişimi $-6$'dır. $y = 0$ koyun: $3x - 6 = 0$, yani $x = 2$. $x$-kesişimi 2'dir.
2. $y = -\tfrac{1}{2}x + 2$ için: $y$-kesişimi 2'dir. $y = 0$ koyun: $-\tfrac{1}{2}x + 2 = 0$, yani $\tfrac{1}{2}x = 2$ ve $x = 4$. Bu, @fig:yeq-intercepts içindeki doğrudur.
3. $y = 5x$ için: iki kesişim de 0'dır. Doğru orijinden geçer.
4. $y = -7$ için: $y$-kesişimi $-7$'dir ve $x$-kesişimi yoktur.
:::

## Bir hikâyede kesişimler

Bir hikâyede iki kesişim çoğu zaman iki doğal soruyu cevaplar: nereden başlıyoruz ve sıfıra ne zaman ulaşıyoruz?

::: example ex:yeq-story (Boşalan bir depo)
Bir depoda 600 litre su var. Bir pompa her dakika 40 litre su çekiyor. Grafiğin kesişimlerini bulun ve ne anlama geldiklerini söyleyin.

Adım 1. Kuralı yazın. $t$ dakika sonra depoda $w = 600 - 40t$ litre su vardır, yani $w = -40t + 600$.

Adım 2. $w$-kesişimi 600'dür. Bu, $t = 0$ için başlangıçtaki sudur.

Adım 3. $w = 0$ koyun: $-40t + 600 = 0$, yani $40t = 600$ ve $t = 15$. $t$-kesişimi 15'tir. 15 dakika sonra depo boştur.

Adım 4. Kontrol edin: $600 - 40 \times 15 = 600 - 600 = 0$.
:::

Bir hikâyede harfler çoğu zaman $x$ ve $y$ değildir. Her kesişime, ekseninin harfiyle ad veririz: $w$-kesişimi $w$'nin düşey ekseni üzerindedir, $t$-kesişimi de $t$'nin yatay ekseni üzerindedir.

Her kesişim bir hikâyede anlamlı olmaz. $y = 2x + 3$ taksi doğrusunun $x$-kesişimi $-\tfrac{3}{2}$'tür, çünkü $2 \times (-\tfrac{3}{2}) + 3 = 0$. Ama $-\tfrac{3}{2}$ km'lik bir yolculuğun anlamı yoktur. Hikâyenin grafiği $x = 0$'da başlar ve doğrunun yalnızca düşey eksenin sağındaki kısmı hikâyeye aittir.

::: pitfall pit:yeq-swap (Birbirine karıştırılan iki kesişim)
Leo, $y = 3x - 6$ doğrusunun $x$-kesişimini $x = 0$ koyarak buluyor ve $-6$ elde ediyor. Bu, $y$-kesişimidir. Bir doğrunun bir ekseni nerede kestiğini bulmak için öbür koordinatı 0 yapın. $x$-kesişimi yatay eksendedir, orada $y = 0$'dır. $y$-kesişimi düşey eksendedir, orada $x = 0$'dır. Doğrunun kabaca çizilmiş grafiği hangi noktanın hangisi olduğunu gösterir.
:::

::: check chk:yeq-intercepts
1. $y = 4x + 8$ ve $y = -x + 5$ doğrularının iki kesişimini de bulun.
2. Hangi doğrunun $y$-kesişimi var ama $x$-kesişimi yok: $y = 2x$, $y = 3$, $x = 3$?
3. Bir telefonun şarjı $\%90$ ve şarj her saat $\%6$ azalıyor. Şarjın zamana göre grafiğinin iki kesişimini de bulun ve ne anlama geldiklerini söyleyin.
4. $y = mx + 4$ doğrusunun $x$-kesişimi 2'dir. $m$'yi bulun.
:::
