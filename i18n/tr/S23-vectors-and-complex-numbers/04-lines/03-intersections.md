---
title: İki doğrunun kesiştiği yer
source: content/S23-vectors-and-complex-numbers/04-lines/03-intersections.md
source_hash: "d1dc8c81"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki yol bir kavşakta kesişir ve harita yapan kişinin kavşağın yerini bilmesi gerekir. İki demir yolu yan yana uzanır ve hiç kesişmez. Bir yol ile bir patika bir süre aynı şeridi paylaşabilir. Düzlemde iki doğru yalnızca şu üç durumu gösterir: bir ortak nokta, hiç ortak nokta yok ya da bütün noktalar ortak. Bu kısımda bunu vektörlerle ispatlayacağız ve ortak noktayı bulacağız.

## Üç durum

Bir nokta, hem $\mathbf{r} = \mathbf{a} + t\mathbf{d}$ hem de $\mathbf{r} = \mathbf{b} + s\mathbf{e}$ doğrusu üzerindeyse, yer vektörü bir $t$ için $\mathbf{a} + t\mathbf{d}$, bir $s$ için de $\mathbf{b} + s\mathbf{e}$ olur. Bu yüzden şu denklemi çözmeliyiz:
$$ \mathbf{a} + t\mathbf{d} = \mathbf{b} + s\mathbf{e} $$ {#eq:lines-meet}
Bilinmeyenler $t$ ve $s$ sayılarıdır. Her çözüm bir ortak nokta verir.

::: theorem thm:lines-meet-plane (Düzlemde iki doğru)
Düzlemde $\ell$, $\mathbf{r} = \mathbf{a} + t\mathbf{d}$ doğrusu ve $m$, $\mathbf{r} = \mathbf{b} + s\mathbf{e}$ doğrusu olsun.

(a) $\mathbf{d}$ ve $\mathbf{e}$ paralel değilse, doğrular tek bir noktada kesişir.

(b) $\mathbf{d}$ ve $\mathbf{e}$ paralelse, doğrular aynı doğrudur ya da hiç ortak noktaları yoktur.
:::

::: proof
(a) @eq:lines-meet denklemini $t\mathbf{d} + (-s)\mathbf{e} = \mathbf{b} - \mathbf{a}$ diye yazın. $\mathbf{d}$ ve $\mathbf{e}$ paralel olmadığı için, @thm:two-directions uyarınca bu özelliği sağlayan tek bir $t$ ve $-s$ sayı çifti vardır. Yani tek bir $(t, s)$ çözümü vardır ve iki doğrunun tek bir ortak noktası vardır.

(b) $B$ noktası $\ell$ üzerindeyse, iki doğru @prop:line-same-line uyarınca aynıdır. $B$ noktasının $\ell$ üzerinde olmadığını ve $\mathbf{e} = k\mathbf{d}$ olduğunu varsayın. @eq:lines-meet denkleminin bir $(t, s)$ çözümü olsaydı, $\mathbf{b} = \mathbf{a} + t\mathbf{d} - sk\mathbf{d} = \mathbf{a} + (t - sk)\mathbf{d}$ olurdu ve $B$ noktası $\ell$ üzerinde bulunurdu. Bu yüzden çözüm yoktur ve doğruların ortak noktası yoktur.
:::

::: lean thm:lines-meet-plane
:::

Yukarıdaki kutu, teoremi Lean ispat asistanının ifade ettiği biçimde gösterir. Bu ifade, bu kitabın bir bilgisayarın denetlediği kütüphanesindendir. Okumaya devam etmek için ona ihtiyacınız yok.

@fig:line-three-cases içindeki resim üç durumu gösteriyor. (b) durumunda, doğrular aynı olsun ya da olmasın, onlara paralel diyoruz.

::: figure fig:line-three-cases {fig=s23-line-three-cases width=0.95}
Düzlemde iki doğru. (a) Doğrultular paralel değildir ve doğrular tek bir noktada kesişir. (b) Doğrultular paraleldir ve doğruların ortak noktası yoktur. (c) Doğrultular paraleldir ve iki denklem tek bir doğru verir.
:::

## Buluşma noktasını bulmak

Bileşenlerle yazıldığında @eq:lines-meet, $t$ ve $s$ bilinmeyenli iki denklemdir: biri $x$ için, biri $y$ için. Bunları cebir ciltlerindeki gibi çözün. Sonra $t$ değerini birinci doğruda yerine koyun ve $s$ ile ikinci doğruda kontrol edin.

::: example ex:line-meet
$\ell_1$: $\mathbf{r} = (1, 1) + t(2, 1)$ ve $\ell_2$: $\mathbf{r} = (7, 1) + s(-1, 1)$ doğrularının kesişme noktasını bulun.

$(2, 1)$ ve $(-1, 1)$ doğrultuları paralel değildir, bu yüzden doğrular tek bir noktada kesişir. @eq:lines-meet denklemi bileşenlerle şöyledir:
$$ 1 + 2t = 7 - s, \qquad 1 + t = 1 + s. $$
İkinci denklem $s = t$ verir. Sonra birinci denklem $1 + 2t = 7 - t$ verir, yani $t = 2$ ve $s = 2$. Nokta $(1, 1) + 2(2, 1) = (5, 3)$ olur. Kontrol: $(7, 1) + 2(-1, 1) = (5, 3)$. @fig:line-meet içindeki resim iki doğruyu gösteriyor. İkisi de kesişme noktasına parametre değeri 2 ile ulaşır.
:::

::: figure fig:line-meet {fig=s23-line-meet width=0.55}
$\ell_1$ ve $\ell_2$ doğruları $(5, 3)$ noktasında kesişir. Her doğru bu noktaya $t = s = 2$ parametre değeriyle ulaşır.
:::

Bir doğrunun vektör denklemi, öbürünün $n_1 x + n_2 y = c$ denklemi varsa iş daha kısadır. Birinci doğrunun parametrik denklemlerini ikinci doğrunun denkleminde yerine koyun. Bir bilinmeyenli tek bir denklem elde edersiniz.

::: example ex:line-meet-normal
Geminin yolu $\mathbf{r} = (1, 1) + t(2, 1)$, $3x + 4y = 12$ doğrusuyla nerede kesişir? $x = 1 + 2t$ ve $y = 1 + t$ değerlerini denklemde yerine koyun:
$$ 3(1 + 2t) + 4(1 + t) = 12, \qquad 7 + 10t = 12, \qquad t = \tfrac{1}{2}. $$
Buluşma noktası $(1, 1) + \tfrac{1}{2}(2, 1) = (2, 1.5)$ olur. Bu, @fig:line-normal-equation içindeki noktadır. Gemi saat 12:00'de yola çıkarsa bu doğruyu 12:05'te keser.

$t$ için denklemin çözümü yoksa doğrular kesişmez. Örneğin aynı yol ile $x - 2y = 3$ doğrusu $(1 + 2t) - 2(1 + t) = 3$ verir, yani $-1 = 3$. Hiçbir $t$ değeri bunu sağlamaz, bu yüzden doğrular paraleldir ve farklıdır. Denklem her $t$ için doğruysa yol doğrunun üzerindedir.
:::

::: pitfall pit:line-same-parameter (İki doğru için iki harf kullanın)
İki doğru için farklı adlı iki parametre gerekir. @ex:line-meet örneğindeki doğrularda ikisini de $t$ ile yazarsanız $1 + 2t = 7 - t$ ve $1 + t = 1 + t$ denklemlerini çözmeniz gerekir. Birinci denklem $t = 2$ verir ve burada şanslısınız. Bunun yerine $\mathbf{r} = (7, 1) + t(-1, 2)$ doğrusuyla aynı hata $1 + 2t = 7 - t$ ve $1 + t = 1 + 2t$ verir, yani $t = 2$ ve $t = 0$ çıkar ve doğruların kesişmediğine yanlış olarak karar verirsiniz. İki parametre iki ayrı doğruya aittir ve ortak noktada farklı değerler alabilir.
:::

İki gemi için aynı harf anlamlıdır: orada $t$ ikisi için de zamandır. İki yol kesişebilir ama gemiler hiç buluşmayabilir, çünkü kesişme noktasından farklı zamanlarda geçerler. @exr:line-two-ships alıştırması böyle bir durum soruyor.

::: check chk:intersections
1. $\mathbf{r} = (0, 0) + t(1, 1)$ ve $\mathbf{r} = (4, 0) + s(-1, 1)$ doğrularının kesişme noktasını bulun.
2. $\mathbf{r} = (1, 0) + t(2, -1)$ ve $\mathbf{r} = (0, 3) + s(-4, 2)$ doğruları kesişir mi?
3. $\mathbf{r} = (0, 2) + t(1, 1)$ doğrusu $x + 3y = 10$ doğrusuyla nerede kesişir?
:::
