---
title: Bir doğrunun eksenleri kestiği noktalar
source: content/S14-linear-functions/03-slope-intercept/01-yeq-intercepts.md
source_hash: "0d4e5bc0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir taksi, bindiğinizde 3 lira, her kilometre için de 2 lira ücret alır. $x$ km'lik bir yolculuğun ücreti $y = 2x + 3$'tür. 0 km'lik bir yolculuk için ücret 3 liradır. Grafikte bu, doğrunun düşey ekseni kestiği $(0, 3)$ noktasıdır. 3 sayısı, hikâyenin başlangıç değeridir. Düşey olmayan bir doğru düşey ekseni tam olarak bir noktada keser ve bu noktanın bir adı vardır.

## Doğrunun eksenleri kestiği iki nokta

::: definition def:yeq-intercepts (y-keseni ve x-keseni) {lean="none: the school names for the second coordinate of the meeting point with the vertical axis and the first coordinate of the meeting point with the horizontal axis"}
$L$, koordinat düzleminde bir doğru olsun. $L$ doğrusunun $y$ eksenini kestiği nokta $(0, b)$ ise $b$ sayısına $L$ doğrusunun **y-keseni** denir. $L$ doğrusunun $x$ eksenini kestiği nokta $(a, 0)$ ise $a$ sayısına $L$ doğrusunun **x-keseni** denir.
:::

$y$-keseni bir sayıdır, bir nokta değildir. Taksi doğrusunun $y$-keseni olan 3, $(0, 3)$ noktasına aittir. Düşey eksende birinci koordinat her zaman 0'dır, bu yüzden noktayı adlandırmak için 3 sayısı yeterlidir. Yatay eksende ikinci koordinat her zaman 0'dır.

@fig:yeq-intercepts hem $y$-keseni hem de $x$-keseni olan bir doğruyu gösteriyor. Çoğu doğrunun ikisi de vardır. $y = 4$ gibi yatay bir doğru yatay ekseni hiç kesmez, bu yüzden $x$-keseni yoktur. $x = -2$ gibi düşey bir doğrunun $y$-keseni yoktur. Orijinden geçen bir doğrunun $x$-keseni 0, $y$-keseni de 0'dır.

::: figure fig:yeq-intercepts {fig=s14-yeq-intercepts width=0.55}
$y = -\tfrac{1}{2}x + 2$ doğrusu. Düşey ekseni $(0, 2)$ noktasında keser, bu yüzden $y$-keseni 2'dir. Yatay ekseni $(4, 0)$ noktasında keser, bu yüzden $x$-keseni 4'tür.
:::

## y = mx + b doğrusunun eksenleri kestiği noktalar

Denklemiyle verilen bir doğrunun eksenleri kestiği noktaları biraz cebirle buluruz. Düşey eksendeki noktalar, birinci koordinatı 0 olan noktalardır. Yatay eksendeki noktalar, ikinci koordinatı 0 olan noktalardır.

::: proposition prop:yeq-y-intercept (y = mx + b doğrusunun y-keseni)
$y = mx + b$ doğrusunun $y$-keseni $b$'dir.
:::

::: proof
Düşey eksenin bir noktasında birinci koordinat 0'dır. Doğrunun birinci koordinatı 0 olan noktasının ikinci koordinatı $m \times 0 + b = b$'dir. Demek ki doğru düşey ekseni $(0, b)$ noktasında keser ve başka hiçbir noktada kesmez, çünkü doğrusal bir fonksiyonun her girdisinin tek bir çıktısı vardır. Böylece $y$-keseni $b$'dir.
:::

Yani $b$, 0 girdisi için çıktıdır, Bölüm 1'deki başlangıç değeridir. Taksi için bu, sabit ücret olan 3 liradır. Mum için de başlangıç boyu olan 20'dir.

::: proposition prop:yeq-x-intercept (y = mx + b doğrusunun x-keseni)
$m \neq 0$ olsun. $y = mx + b$ doğrusunun $x$-keseni, $mx + b = 0$ denkleminin çözümü olan $-\tfrac{b}{m}$ sayısıdır.
:::

::: proof
Yatay eksenin bir noktasında ikinci koordinat 0'dır. Demek ki doğru yatay ekseni, $mx + b = 0$ olan $(x, 0)$ noktalarında keser. Bu, $x$ için bir [[linear-equation|birinci dereceden denklemdir]]. İki taraftan $b$ çıkarın: $mx = -b$. İki tarafı 0 olmayan $m$'ye bölün: $x = -\tfrac{b}{m}$. Denklemin tam olarak bir çözümü vardır, bu yüzden doğru yatay ekseni tam olarak bir noktada keser ve $x$-keseni $-\tfrac{b}{m}$'dir.
:::

$-\tfrac{b}{m}$ formülünü ezberlemek gerekmez. $y = 0$ koyup çözmek yeterlidir. $m = 0$ olduğunda $y = b$ doğrusu yataydır. $b \neq 0$ ise $x$-keseni yoktur, $b = 0$ ise doğru yatay eksenin kendisidir.

::: example ex:yeq-find-intercepts (y-kesenini ve x-kesenini bulmak)
1. $y = 3x - 6$ için: $y$-keseni $-6$'dır. $y = 0$ koyun: $3x - 6 = 0$, yani $x = 2$. $x$-keseni 2'dir.
2. $y = -\tfrac{1}{2}x + 2$ için: $y$-keseni 2'dir. $y = 0$ koyun: $-\tfrac{1}{2}x + 2 = 0$, yani $\tfrac{1}{2}x = 2$ ve $x = 4$. Bu, @fig:yeq-intercepts içindeki doğrudur.
3. $y = 5x$ için: $y$-keseni de $x$-keseni de 0'dır. Doğru orijinden geçer.
4. $y = -7$ için: $y$-keseni $-7$'dir ve $x$-keseni yoktur.
:::

## Bir hikâyede grafiğin eksenleri kestiği noktalar

Bir hikâyede grafiğin eksenleri kestiği iki nokta çoğu zaman iki doğal soruyu cevaplar: nereden başlıyoruz ve sıfıra ne zaman ulaşıyoruz?

::: example ex:yeq-story (Boşalan bir depo)
Bir depoda 600 litre su var. Bir pompa her dakika 40 litre su çekiyor. Grafiğin eksenleri kestiği noktaları bulun ve ne anlama geldiklerini söyleyin.

Adım 1. Kuralı yazın. $t$ dakika sonra depoda $w = 600 - 40t$ litre su vardır, yani $w = -40t + 600$.

Adım 2. $w$-keseni 600'dür. Bu, $t = 0$ için başlangıçtaki sudur.

Adım 3. $w = 0$ koyun: $-40t + 600 = 0$, yani $40t = 600$ ve $t = 15$. $t$-keseni 15'tir. 15 dakika sonra depo boştur.

Adım 4. Kontrol edin: $600 - 40 \times 15 = 600 - 600 = 0$.
:::

Bir hikâyede harfler çoğu zaman $x$ ve $y$ değildir. Grafiğin bir ekseni kestiği noktayı o eksenin harfiyle adlandırırız: $w$-keseni $w$'nin düşey ekseni üzerindedir, $t$-keseni de $t$'nin yatay ekseni üzerindedir.

Doğrunun bir ekseni kestiği her nokta hikâyede anlamlı olmaz. $y = 2x + 3$ taksi doğrusunun $x$-keseni $-\tfrac{3}{2}$'tür, çünkü $2 \times (-\tfrac{3}{2}) + 3 = 0$. Ama $-\tfrac{3}{2}$ km'lik bir yolculuğun anlamı yoktur. Hikâyenin grafiği $x = 0$'da başlar ve doğrunun yalnızca düşey eksenin sağındaki kısmı hikâyeye aittir.

::: pitfall pit:yeq-swap (y-keseni ile x-keseninin karıştırılması)
Leo, $y = 3x - 6$ doğrusunun $x$-kesenini $x = 0$ koyarak buluyor ve $-6$ elde ediyor. Bu, $y$-kesenidir. Bir doğrunun bir ekseni nerede kestiğini bulmak için öbür koordinatı 0 yapın. $x$-keseni yatay eksendedir, orada $y = 0$'dır. $y$-keseni düşey eksendedir, orada $x = 0$'dır. Doğrunun kabaca çizilmiş grafiği hangi noktanın hangisi olduğunu gösterir.
:::

::: check chk:yeq-intercepts
1. $y = 4x + 8$ ve $y = -x + 5$ doğrularının her birinin $y$-kesenini ve $x$-kesenini bulun.
2. Hangi doğrunun $y$-keseni var ama $x$-keseni yok: $y = 2x$, $y = 3$, $x = 3$?
3. Bir telefonun şarjı $\%90$ ve her saat 6 puan azalıyor. Şarjın zamana göre grafiğinin eksenleri kestiği iki noktayı da bulun ve ne anlama geldiklerini söyleyin.
4. $y = mx + 4$ doğrusunun $x$-keseni 2'dir. $m$'yi bulun.
:::
