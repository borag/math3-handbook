---
title: Elle bulunan kapasiteler
source: content/P5-information-theory/07-channel-capacity/05-cpty-examples.md
source_hash: "d585604e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Test elimizdeyken yalnızca iyi bir tahmine ihtiyacımız vardır. Simetrisi olan kanallar için bu tahmin düzgün dağılımdır. Önce burada simetrinin ne demek olduğunu, silinti kanalını da içerecek biçimde söyleyelim. Silinti kanalının matrisi her çıktıdan bakınca aynı görünmez, çünkü ? işaretinin kendine özgü bir rolü vardır.

::: definition def:cpty-symmetric (Simetrik kanal) {lean="none: not in Mathlib"}
Çıktıları, aşağıdaki özelliği taşıyan sınıflara ayrılabilen bir $W$ kanalına **simetrik kanal** (symmetric channel) denir. Yalnızca bir sınıfın sütunlarını tutun. O zaman bu küçük matrisin satırları birbirinin permütasyonudur ve sütunları da birbirinin permütasyonudur.
:::

İkili simetrik kanalın ve daktilonun tek bir sınıfı vardır. Silinti kanalı için sınıflar $\{0, 1\}$ ve $\{?\}$'dir, küçük matrisler de şunlardır:
$$ \begin{pmatrix} 1 - \alpha & 0 \\ 0 & 1 - \alpha \end{pmatrix} \qquad \text{ve} \qquad \begin{pmatrix} \alpha \\ \alpha \end{pmatrix} . $$
Hatası $0 < \alpha < 1$ olan Z kanalı simetrik değildir. İki sütunu tek bir sınıfsa satırlar birbirinin permütasyonu değildir. İki sınıfsa birinci sınıfın $(1)$ ve $(\alpha)$ satırları koşulu bozar.

::: theorem thm:cpty-symmetric (Simetrik kanallar) {lean="none: not in Mathlib"}
Simetrik bir kanal için $\mathcal{X}$ üzerindeki düzgün dağılım en iyi bir girdi dağılımıdır. $q$ onun çıktı dağılımıysa her $x$ için $C = D(W_x \,\Vert\, q)$'dur. Tek bir sınıf varsa $q$ düzgündür ve
$$ C = \log |\mathcal{Y}| - H(W_x) \qquad \text{şunların her biri için: } x . $$ {#eq:cpty-one-class}
:::

::: proof
Düzgün dağılım altında $y$ çıktısının olasılığı $q(y) = \frac1{|\mathcal{X}|} \sum_x W(y \mid x)$'tir. Bir $B$ sınıfında sütunlar birbirinin permütasyonudur, dolayısıyla toplamları aynıdır. Buradan, $B$'deki her $y$ için $q(y)$ aynı $q_B$ sayısıdır. Demek ki
$$ D(W_x \,\Vert\, q) = \sum_B \sum_{y \in B} W(y \mid x) \log \frac{W(y \mid x)}{q_B} . $$
$q_B = 0$ ise sınıfın bütün elemanları 0'dır ve toplama bir şey katmaz. $q_B > 0$ olan bir sınıf için iç toplam yalnızca $y$'nin $B$'de olduğu $W(y \mid x)$ sayılarının listesine bağlıdır, sıralarına bağlı değildir. Bu liste, sıra farkıyla, her $x$ için aynıdır. Demek ki $D(W_x \,\Vert\, q)$ her $x$ için aynı $K$ sayısıdır ve @thm:cpty-kkt iddiayı verir. Tek bir sınıf varken $q$, $\mathcal{Y}$ üzerinde düzgündür ve $D(W_x \,\Vert\, q) = \log |\mathcal{Y}| - H(W_x)$ olur.
:::

::: proposition prop:cpty-examples (Üç kapasite) {lean="none: not in Mathlib"}
1. Gürültüsü $\varepsilon$ olan ikili simetrik kanal için $C = 1 - h(\varepsilon)$'dur.
2. Olasılığı $\alpha$ olan ikili silinti kanalı için $C = 1 - \alpha$'dır.
3. 26 tuşlu daktilo için $C = \log 13$'tür.
:::

::: proof
*Madde 1.* İki çıktılı tek bir sınıf vardır ve her satırın entropisi $h(\varepsilon)$'dur. *Madde 3.* 26 çıktılı tek bir sınıf vardır ve her satırın entropisi 1'dir. Demek ki $C = \log 26 - 1$'dir.

*Madde 2.* Düzgün girdinin çıktı dağılımı $q(0) = q(1) = \frac{1 - \alpha}2$ ve $q(?) = \alpha$'dır. $\alpha < 1$ için 0'ın satırı şunu verir:
$$ D(W_0 \,\Vert\, q) = (1 - \alpha) \log \frac{1 - \alpha}{(1 - \alpha)/2} + \alpha \log \frac\alpha\alpha = 1 - \alpha , $$
burada ikinci terim $\alpha = 0$ için de 0'dır. $\alpha = 1$ için bütün satırlar eşittir ve $C = 0$'dır.
:::

$1 - \alpha$ sayısına inanmak kolaydır. Ortalamada bütün bitlerin $1 - \alpha$ kadarlık kısmı ulaşır, bu yüzden hiçbir yöntem daha fazlasını getiremez. Ama gönderici hangi bitlerin kaybolduğunu bilmez ve bu bilgisizliğin hiçbir maliyeti olmadığı henüz açık değildir.

@fig:cpty-curves iki gürültü türünü karşılaştırıyor. Ters çevrilen bir bit, kaybolan bir bitten çok daha pahalıya gelir. $\varepsilon = 0.11$ iken kapasitenin yaklaşık yarısı gider, $\alpha = 0.11$ ise geriye 0.89 bırakır. Ters çevrilen bir biti okuyan, onun yanlış olduğunu görmez. İkili simetrik kanal $\varepsilon = \frac12$'de işe yaramaz, $\varepsilon = 1$'de ise yine kusursuzdur, çünkü okuyucu her biti geri çevirebilir.

::: figure fig:cpty-curves {fig=p5-cpty-curves width=0.8}
Bir bitin ters çevrilmesi ya da kaybolması olasılığına göre ikili simetrik kanalın kapasitesi, $1 - h(\varepsilon)$, ve silinti kanalının kapasitesi, $1 - \alpha$.
:::

## Simetrisi olmayan bir kanal

::: example ex:cpty-z-half (Hatası $\frac12$ olan Z kanalı)
Satırlar $W_0 = (1, 0)$ ve $W_1 = (\frac12, \frac12)$'dir. 1 girdisinin olasılığı $s$ ve $0 < s < 1$ olsun. Çıktı dağılımı $q = (1 - \frac s2, \frac s2)$'dir. İki harfin de ağırlığı pozitiftir, bu yüzden test eşit ıraksamalar ister:
$$ D(W_0 \,\Vert\, q) = \log \frac2{2 - s} , \qquad D(W_1 \,\Vert\, q) = \frac12 \log \frac1{2 - s} + \frac12 \log \frac1s . $$
Bunlar ancak ve ancak $\frac4{(2 - s)^2} = \frac1{(2 - s) s}$ ise, yani $4s = 2 - s$ ise eşittir. Demek ki $s = \frac25$'tir. Çıktı dağılımı $(\frac45, \frac15)$'tir ve
$$ C = \log \frac54 = 0.3219 . $$
Test sağlandı, bu yüzden başka bir kontrole gerek yoktur. Gürültülü harf, zamanın $\%40$'ında kullanılır.
:::

Aynı yol, iki girdisi olan ve satırları farklı olan her kanal için işler. @thm:cpty-exists teoreminin 3. maddesi gereğince böyle bir kanal için $C > 0$'dır, bu yüzden en iyi bir dağılım iki harfe de ağırlık verir. Daha çok harf için plan şudur: hangi harflerin kullanıldığını tahmin edin, onların ıraksamalarını eşit yapan $q$'yu bulun ve öteki harflerin değerinin daha büyük olmadığını kontrol edin. Bir harfin değeri daha büyükse ya da bir ağırlık negatif çıkarsa tahmin yanlıştı.

::: example ex:cpty-guess (Yanlış bir tahmin)
Satırlar $(1, 0)$, $(0, 1)$ ve $(\frac34, \frac14)$ olsun. Birinci ve üçüncü harfi deneyin. Bu, çıktıları alışılmış sırada ve hatası $\frac34$ olan bir Z kanalıdır. İki ıraksama, çıktısı $q = (0.9046, 0.0954)$ olan bir dağılım için eşittir ve ikisi de 0.1447'dir. Ama ikinci harf için $D(W_2 \,\Vert\, q) = \log \frac1{0.0954} = 3.39$'dur. Demek ki tahmin yanlıştır ve test, kullanılması gereken bir harfin adını verir. Eşit ağırlıklı 1 ve 2 harfleri $q = (\frac12, \frac12)$ ve 1, 1 ve $1 - h(\frac14) = 0.189$ ıraksamalarını verir. Bu dağılım testi geçer.
:::

::: check chk:cpty-examples
1. Satırları $(\frac12, \frac14, \frac14)$ ve $(\frac14, \frac14, \frac12)$ olan kanal simetrik midir? Kapasitesini bulun.
2. Bir kanalın satırları birbirinin permütasyonudur. Bu kanal simetrik midir?
3. Girdileri $\{0, 1\}$ içinde olan bir kanalın çıktısı, $Z$ bağımsız hilesiz bir bit olmak üzere, $Y = X \cdot Z$'dir. Kapasitesi nedir?
:::
