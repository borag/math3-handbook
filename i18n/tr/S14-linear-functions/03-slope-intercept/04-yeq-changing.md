---
title: m'yi ve b'yi değiştirmek
source: content/S14-linear-functions/03-slope-intercept/04-yeq-changing.md
source_hash: "a49b8990"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kentte üç taksi şirketi çalışıyor. A şirketi başlangıçta 3 lira, her kilometre için 2 lira alıyor: $y = 2x + 3$. B şirketi başlangıçta 5 lira, her kilometre için yine 2 lira alıyor: $y = 2x + 5$. C şirketi başlangıçta 3 lira, her kilometre için 3 lira alıyor: $y = 3x + 3$. Grafikleri nasıl ayrılıyor? Her şirket çifti yalnızca bir sayıyla ayrılıyor. Bu kısımda $y = mx + b$ denkleminin sayılarından birini değiştirip doğruyu izleyeceğiz.

## Aynı b, farklı m

$y = mx + 2$ biçimindeki bütün doğrular, $m$ eğimi ne olursa olsun $(0, 2)$ noktasından geçer. @fig:yeq-same-b bunlardan dördünü gösteriyor.

::: figure fig:yeq-same-b {fig=s14-yeq-same-b width=0.55}
$y = 2x + 2$, $y = \tfrac{1}{2}x + 2$, $y = 2$ ve $y = -x + 2$ doğruları. Hepsi $(0, 2)$ noktasından geçer. Pozitif eğim büyüdükçe doğru düşeye yaklaşır.
:::

Eğim büyüdüğünde doğru $(0, b)$ noktası çevresinde döner. Düşey eksenin sağında yükselir, solunda alçalır. A ve C şirketlerinin başlangıç ücreti aynıdır, bu yüzden doğruları $(0, 3)$ noktasında kesişir. 0 km'den uzun her yolculukta C şirketi daha pahalıdır, çünkü doğrusu daha diktir: $x$ km'lik bir yolculukta ücret farkı $(3x + 3) - (2x + 3) = x$ olur.

## Aynı m, farklı b

$y = \tfrac{1}{2}x + b$ doğrularının hepsinin eğimi $\tfrac{1}{2}$'dir. @fig:yeq-same-m bunlardan dördünü, $b = -3$, $-1$, 1 ve 3 için gösteriyor.

::: figure fig:yeq-same-m {fig=s14-yeq-same-m width=0.55}
$y = \tfrac{1}{2}x - 3$, $y = \tfrac{1}{2}x - 1$, $y = \tfrac{1}{2}x + 1$ ve $y = \tfrac{1}{2}x + 3$ doğruları. Eğimleri aynıdır. Her biri, $y = \tfrac{1}{2}x$ doğrusunun yukarı ya da aşağı ötelenmiş hâlidir. Hiç kesişmezler.
:::

::: proposition prop:yeq-shift ($b$'yi değiştirmek doğruyu yukarı ya da aşağı öteler)
$k$ bir sayı olsun. $y = mx + b + k$ doğrusunun grafiği, $y = mx + b$ doğrusunun grafiğinin $k$ birim yukarı ötelenmiş hâlidir. $k$ negatifse $|k|$ birim aşağı ötelenir.
:::

::: proof
Her $x$ girdisi için birinci doğrunun noktası $(x, mx + b)$, ikinci doğrunun noktası $(x, mx + b + k)$ olur. İkinci nokta, birinci noktanın $k$ birim yukarı ötelenmiş hâlidir. Yani birinci doğrunun her noktasını $k$ birim yukarı ötelemek, ikinci doğrunun her noktasını verir.
:::

::: proposition prop:yeq-never-meet (Aynı eğim, farklı $y$-kesenleri)
$b \neq c$ olsun. $y = mx + b$ ve $y = mx + c$ doğrularının ortak noktası yoktur.
:::

::: proof
Bir $(x, y)$ noktasının iki doğru üzerinde de olduğunu varsayalım. O zaman $y = mx + b$ ve $y = mx + c$ olur, yani $mx + b = mx + c$. İki taraftan $mx$ çıkarırsak $b = c$ buluruz. Bu yanlıştır. Demek ki iki doğru üzerinde de olan bir nokta yoktur.
:::

A ve B şirketlerinin doğrularının eğimi aynı ve 2'dir, $y$-kesenleri 3 ve 5'tir. @prop:yeq-shift uyarınca B'nin doğrusu, A'nın doğrusunun 2 birim yukarı ötelenmiş hâlidir: B şirketi her yolculukta 2 lira daha pahalıdır. @prop:yeq-never-meet uyarınca iki doğru hiç kesişmez, yani iki şirket hiçbir zaman aynı ücreti almaz. Bölüm 5 böyle doğrulara paralel der ve karşıtını ispatlar: hiç kesişmeyen iki doğrunun eğimi aynıdır.

::: example ex:yeq-moves (Bir doğruyu ötelemek)
1. $y = 3x - 2$ doğrusunun 5 birim yukarı ötelenmişi $y = 3x - 2 + 5$, yani $y = 3x + 3$ olur.
2. $y = 3x - 2$ doğrusunun 2 birim aşağı ötelenmişi $y = 3x - 4$ olur.
3. Eğimi $y = -4x + 1$ doğrusununkiyle aynı olan ve $y$-keseni 6 olan doğru $y = -4x + 6$'dır. Bu, birinci doğrunun 5 birim yukarı ötelenmiş hâlidir.
4. $y = 2x + 1$ ve $y = 1 + 2x$ aynı doğrudur. İki denklem yalnızca terimlerin sırasıyla ayrılır, yani $m$ ve $b$ aynıdır.
:::

## Bir hikâyede m ve b ne anlama gelir

Bir doğru bir hikâyeyi anlattığında her sayının kendi anlamı vardır. $y$-keseni $b$ başlangıç değeridir: girdi 0 olduğunda çıktı. Eğim $m$ değişim oranıdır: girdinin her birimi için çıktıdaki değişim.

::: example ex:yeq-gym (İki spor salonu tarifesi)
P salonu üyelik için 40 lira, her ay için 15 lira alıyor. Q salonu üyelik için hiçbir şey almıyor, her ay için 20 lira alıyor. Her salon için $x$ ayın tutarını yazın ve eğimin ve $y$-keseninin ne anlama geldiğini söyleyin.

Adım 1. P salonu: $y = 15x + 40$. Eğim 15, bir ayın tutarıdır. $y$-keseni 40, üyelik ücretidir.

Adım 2. Q salonu: $y = 20x$. Eğim 20, bir ayın tutarıdır. $y$-keseni 0, üyelik ücreti olmadığı anlamına gelir.

Adım 3. Q'nun doğrusu daha diktir, P'nin doğrusu ise daha yukarıdan başlar. Bu yüzden başta Q daha ucuzdur, uzun süreli üyelikte ise P daha ucuzdur.

Adım 4. İkisinin nerede eşitlendiğini bulun: $15x + 40 = 20x$ denkleminden $40 = 5x$, yani $x = 8$ çıkar. İki tarife de 8 ay için 160 lira tutar.
:::

Bölüm 10 bu türden tarifeleri ayrıntılı karşılaştırır, Bölüm 6, 7 ve 8 ise iki denklemi aynı anda çözer.

::: pitfall pit:yeq-b-steep (Daha büyük $b$ daha dik demek değildir)
Mai, $y = 2x + 9$ doğrusunun $y = 2x + 1$ doğrusundan daha dik olduğunu söylüyor, çünkü doğrusu daha yukarıda. Oysa diklik eğimdir ve iki eğim de 2'dir. İkinci doğru, @fig:yeq-same-m içindeki gibi, birinci doğrunun 8 birim aşağı ötelenmiş hâlidir. $b$ sayısı bir doğruyu yukarı ve aşağı öteler, diklik yalnızca $m$ ile değişir.
:::

::: check chk:yeq-changing
1. Şu doğrulardan hangileri düşey eksenin aynı noktasından geçer: $y = 4x - 1$, $y = -1 + x$, $y = x + 1$, $y = -1$?
2. $y = -2x + 7$ doğrusunun 3 birim aşağı ötelenmişinin denklemini yazın.
3. $y = 5x - 3$ ve $y = 5x + 2$ doğruları kesişir mi? Açıklayın.
4. Bir tesisatçı gelmek için 30 lira, her saat için 25 lira alıyor. Kuralı yazın, eğimin ve $y$-keseninin ne anlama geldiğini söyleyin.
:::
