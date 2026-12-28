---
title: "Pisagor özdeşliği"
source: content/S19-trigonometry/08-identities/01-idn-pythagorean.md
source_hash: "d62ab0a1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Aynı sayının sinüsü ile kosinüsü birbirinden bağımsız değildir. Birini biliyorsanız, ötekinin mutlak değerini de bilirsiniz; yalnızca işareti belirsiz kalır. Bu kısımda ikisini birbirine bağlayan denklemi ve ondan çıkan iki denklemi ispatlayacağız.

## Sinüs ve kosinüs birlikte

::: theorem thm:idn-pythagorean (Pisagor özdeşliği)
Her $t$ gerçek sayısı için şu eşitlik geçerlidir:
$$ \sin^2 t + \cos^2 t = 1 . $$ {#eq:idn-pythagorean}
:::

::: proof
@def:rad-trig uyarınca $P(t) = (\cos t, \sin t)$ noktası birim çember üzerindedir. Bu yüzden $O = (0, 0)$ noktasına uzaklığı 1'dir. Uzaklık formülüne (@eq:pyt-distance) göre şu eşitlik geçerlidir:
$$ 1 = OP(t) = \sqrt{(\cos t - 0)^2 + (\sin t - 0)^2} = \sqrt{\cos^2 t + \sin^2 t} . $$
Her iki tarafın karesini alın.
:::

@eq:idn-pythagorean denklemi **Pisagor özdeşliği**dir. Adını ispatından alır. Uzaklık formülü, @fig:idn-opening içindeki dik üçgen için Pisagor bağıntısıdır. Bu üçgenin dik kenarları $|\cos t|$ ve $|\sin t|$, hipotenüsü 1'dir. $0 < t < \frac{\pi}{2}$ için bu, @prop:rtt-basic önermesinin (c) maddesidir. Şimdi ise her gerçek sayı için geçerlidir. Derece cinsinden her $\theta$ açısı için $\sin^2\theta + \cos^2\theta = 1$ biçiminde yazılır.

::: example ex:idn-check (Tam değerlerle bir kontrol)
$t = \frac{5\pi}{6}$ için $\sin t = \frac12$ ve $\cos t = -\frac{\sqrt3}{2}$ olur. O zaman $\sin^2 t + \cos^2 t = \frac14 + \frac34 = 1$ bulunur. Kosinüsün eksi işareti önemli değildir, çünkü negatif bir sayının karesi pozitiftir.
:::

Özdeşliğin üç biçimi işe yarar:
$$ \sin^2 t = 1 - \cos^2 t, \qquad \cos^2 t = 1 - \sin^2 t, \qquad (1 - \cos t)(1 + \cos t) = \sin^2 t . $$
Üçüncü biçimde iki kare farkı (@thm:sp-difference-squares) kullanılır: $(1 - \cos t)(1 + \cos t) = 1 - \cos^2 t$.

## Tanjant

Özdeşliği $\cos^2 t$ ifadesine bölün. Bu, $\cos t \ne 0$ olan yerlerde, yani $\tan t$ tanımlı olan yerlerde yapılabilir.

::: corollary cor:idn-tangent (Tanjant ve kosinüs)
$\cos t \ne 0$ olan her $t$ gerçek sayısı için şu eşitlik geçerlidir:
$$ 1 + \tan^2 t = \frac{1}{\cos^2 t} . $$ {#eq:idn-tangent}
:::

::: proof
@eq:idn-pythagorean denkleminin her iki tarafını $\cos^2 t$ ifadesine bölün:
$$ \frac{\sin^2 t}{\cos^2 t} + 1 = \frac{1}{\cos^2 t} . $$
İlk terim $\left(\frac{\sin t}{\cos t}\right)^2 = \tan^2 t$ olur.
:::

Demek ki büyük bir tanjant, küçük bir kosinüsle birlikte gelir. Örneğin $\tan t = 3$ için $\cos^2 t = \frac{1}{10}$ ve $|\cos t| = \frac{1}{\sqrt{10}} \approx 0.316$ bulunur. Aynı biçimde, $\sin t \ne 0$ olan yerlerde $\sin^2 t$ ifadesine bölmek şunu verir:
$$ \frac{1}{\tan^2 t} + 1 = \frac{1}{\sin^2 t} \quad \text{koşul: } \sin t \ne 0 \text{ ve } \cos t \ne 0 . $$
Okul kitaplarında $\frac{1}{\cos t}$ yerine $\sec t$ (sekant), $\frac{1}{\sin t}$ yerine $\operatorname{cosec} t$ (kosekant), $\frac{\cos t}{\sin t}$ yerine $\cot t$ (kotanjant) da yazılır. Bu dille iki eşitlik $1 + \tan^2 t = \sec^2 t$ ve $1 + \cot^2 t = \operatorname{cosec}^2 t$ olur.

## Çemberin her noktası

Pisagor özdeşliği, $(\cos t, \sin t)$ noktasının birim çember üzerinde olduğunu söyler. Karşıtı da doğrudur: birim çemberin her noktası bu biçimdedir.

::: proposition prop:idn-converse (Kareleri toplamı 1 olan iki sayı)
$a^2 + b^2 = 1$ olacak biçimde $a$ ve $b$ sayıları verilsin. O zaman $\cos t = a$ ve $\sin t = b$ olan bir $t$ sayısı vardır. $0 \le t < 2\pi$ olan böyle tek bir $t$ vardır.
:::

::: proof
$Q = (a, b)$ noktasının $O$ noktasına uzaklığı $\sqrt{a^2 + b^2} = 1$ olduğundan, nokta birim çember üzerindedir. $t$, $(1, 0)$ noktasından $Q$ noktasına saat yönünün tersine giden yayın uzunluğu olsun. O zaman $0 \le t < 2\pi$ ve $P(t) = Q$ olur, yani $\cos t = a$ ve $\sin t = b$ bulunur. $[0, 2\pi)$ aralığındaki iki sayının çember üzerindeki noktaları farklıdır, çünkü bunların esas ölçüleri eşit değildir. Bu yüzden $t$ bu aralıkta tektir.
:::

Örneğin $\left(\frac35\right)^2 + \left(\frac45\right)^2 = 1$ olur. Bu yüzden $\cos t = \frac35$ ve $\sin t = \frac45$ olan bir $t$ sayısı vardır. Bu sayı 0 ile $\frac{\pi}{2}$ arasındadır ve hesap makinesi $t \approx 0.927$ verir. Her $a^2 + b^2 = c^2$ Pisagor üçlüsü, $\left(\frac{a}{c}, \frac{b}{c}\right)$ biçiminde böyle bir nokta verir.

::: example ex:idn-sum-abs (Bir alt sınır)
Her $t$ için $|\sin t| + |\cos t| \ge 1$ olduğunu ispatlayın.

İki taraf da pozitif ya da sıfırdır, bu yüzden karelerini karşılaştırmak yeterlidir. @eq:idn-pythagorean uyarınca şunu buluruz:
$$ \big(|\sin t| + |\cos t|\big)^2 = \sin^2 t + 2|\sin t \cos t| + \cos^2 t = 1 + 2|\sin t\cos t| \ge 1 . $$
Eşitlik ancak ve ancak $\sin t = 0$ ya da $\cos t = 0$ ise, yani $\frac{\pi}{2}$'nin katlarında sağlanır.
:::

::: check chk:idn-pythagorean
1. Pisagor özdeşliğini $t = \frac{4\pi}{3}$ için tam değerlerle kontrol edin.
2. $\tan t = \frac12$ iken $\cos^2 t$ değerini bulun.
3. $\sin t = 0.6$ ve $\cos t = 0.7$ olan bir $t$ sayısı var mıdır? Gerekçesini yazın.
:::
