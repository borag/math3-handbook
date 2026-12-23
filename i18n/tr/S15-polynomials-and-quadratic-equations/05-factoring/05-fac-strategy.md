---
title: Çarpanlara ayırma planı
source: content/S15-polynomials-and-quadratic-equations/05-factoring/05-fac-strategy.md
source_hash: "91ac4bf6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$2x^3 - 18x$ ifadesini çarpanlarına ayırın. Bir öğrenci ortak çarpan $2x$'i görür ve $2x\left(x^2 - 9\right)$ yazar. İş bitti mi? Hayır: parantez bir iki kare farkıdır, bu yüzden
$$ 2x^3 - 18x = 2x(x + 3)(x - 3). $$
Şimdi hiçbir çarpan daha fazla ayrılamaz. Çarpanlara ayırma ancak her çarpan yeniden kontrol edildiğinde biter.

::: definition def:fac-complete (Tamamen çarpanlarına ayrılmış)
Tam sayı katsayılı bir polinom, bir tam sayının ve tam sayı katsayılı polinomların çarpımı olarak yazıldığında ve iki koşul sağlandığında **tamamen çarpanlarına ayrılmış** olur. Her polinom çarpanın katsayılarının 1'den büyük bir ortak böleni yoktur. Hiçbir polinom çarpan, tam sayı katsayılı ve daha düşük dereceli iki polinomun çarpımı değildir.
:::

Demek ki $x^2 - 9 = (x + 3)(x - 3)$ olduğu için $2x\left(x^2 - 9\right)$ tamamen çarpanlarına ayrılmış değildir. $2x(x + 3)(x - 3)$ çarpımı tamamen çarpanlarına ayrılmıştır: 1. dereceden bir çarpan, daha düşük dereceli çarpanlara ayrılamaz. Sayı çarpanı olan 2 dışarı alınmıştır. Sayıların asal çarpanlara ayrılması ise başka bir sorudur.

## Plan

@fig:fac-plan ile gösterilen plan, bu bölümün yöntemlerini bir sıraya koyar.

1. Bütün terimlerin en büyük ortak bölenini dışarı alın. Baş katsayı negatifse negatif bir çarpanı dışarı alın.
2. Parantezdeki terimleri sayın. İki terim: iki kare farkını ve iki küp toplamını ya da farkını deneyin. Üç terim: önce tam kareyi, sonra toplam ve çarpım kuralını ya da orta terimi ayırmayı deneyin. Dört terim: gruplandırmayı deneyin.
3. Her yeni çarpana yeniden bakın ve onun için 2. adıma dönün.
4. Açarak kontrol edin.

::: figure fig:fac-plan {fig=s15-fac-plan width=1}
Çarpanlara ayırma planı. Önce ortak çarpanı dışarı alın. Sonra terim sayısı yöntemi seçer: iki terim, üç terim ya da dört terim. Her yeni çarpan yeniden plana girer ve sonuç açarak kontrol edilir.
:::

::: example ex:fac-plan
(a) $3x^3 - 3x^2 - 18x = 3x\left(x^2 - x - 6\right) = 3x(x - 3)(x + 2)$. 1. adım $3x$'i dışarı alır. Parantezde üç terim vardır ve $-3$, $2$ çiftinin çarpımı $-6$, toplamı $-1$'dir.

(b) $x^4 - 13x^2 + 36$. $t = x^2$ ile bu ifade $t^2 - 13t + 36 = (t - 4)(t - 9)$ olur. Böylece $x^4 - 13x^2 + 36 = \left(x^2 - 4\right)\left(x^2 - 9\right) = (x - 2)(x + 2)(x - 3)(x + 3)$.

(c) $x^3 - x^2 - 4x + 4 = x^2(x - 1) - 4(x - 1) = (x - 1)\left(x^2 - 4\right) = (x - 1)(x - 2)(x + 2)$. Gruplandırma bir iki kare farkı verir ve 3. adım onu bulur.

(d) $-4a^2 + 24ab - 36b^2 = -4\left(a^2 - 6ab + 9b^2\right) = -4(a - 3b)^2$.

(e) $x^6 - 64$. Bir iki kare farkı olarak $\left(x^3 - 8\right)\left(x^3 + 8\right)$, sonra iki küp:
$$ x^6 - 64 = (x - 2)\left(x^2 + 2x + 4\right)(x + 2)\left(x^2 - 2x + 4\right). $$
:::

(e)'de karelerle başladık. Küplerle de başlayabilirdik: $x^6 - 64 = \left(x^2\right)^3 - 4^3 = \left(x^2 - 4\right)\left(x^4 + 4x^2 + 16\right)$. Bu çarpım doğrudur ama tam değildir: ikinci parantez $\left(x^2 + 2x + 4\right)\left(x^2 - 2x + 4\right)$ diye ayrılır ve bunu görmek zordur. Bu yüzden iki kural da uygulanabiliyorsa önce iki kare farkını kullanın.

::: pitfall pit:fac-not-complete
$x^4 + 3x^2 - 4$ için $\left(x^2 - 1\right)\left(x^2 + 4\right)$ gibi bir cevap doğru bir çarpımdır ama tam değildir: $x^2 - 1 = (x - 1)(x + 1)$. Durmadan önce her çarpana yeniden bakın.
:::

## Çarpanlarına ayrılmayan üç terimliler

Bir üç terimlinin çarpanlarına ayrılmadığını nasıl biliriz? Başarısız bir arama, bütün durumları kapsamıyorsa bir ispat değildir. Tam sayılar için durumlar sonludur.

::: proposition prop:fac-no-integer-factors
$x^2 + x + 1 = (x + p)(x + q)$ eşitliğini her $x$ için sağlayan $p$ ve $q$ tam sayıları yoktur.
:::

::: proof
Böyle $p$ ve $q$ tam sayılarının var olduğunu varsayalım. @prop:fac-monic ile $p + q = 1$ ve $pq = 1$ olur. Çarpımı 1 olan tam sayılar yalnızca $p = q = 1$ ve $p = q = -1$'dir. Toplamları $2$ ve $-2$'dir ve hiçbiri 1 değildir. Bu, $p + q = 1$ ile çelişir, bu yüzden $p$ ve $q$ yoktur.
:::

@fig:fac-fail aynı gerçeği karolarla gösterir. Yalnızca bir $x$ şeridi vardır, bu yüzden karenin yalnızca bir kenarı boyunca durabilir.

::: figure fig:fac-fail {fig=s15-fac-fail width=0.9}
$x^2 + x + 1$ ifadesinin karolarını bir dikdörtgen olarak dizmek için iki deneme. (a) Kare ve şerit $x$ çarpı $x + 1$ bir dikdörtgen oluşturur ve birim kare artar. (b) Birim kare köşedeyken ikinci bir şerit eksiktir (kesik çizgili): bunlar $(x + 1)^2 = x^2 + 2x + 1$ karoları olurdu.
:::

@prop:fac-split-converse ile aynısı, tam sayılarla her $(px + q)(rx + s)$ çarpanlara ayırma için de geçerlidir: çarpımı $ac$ olan çiftler üzerindeki arama sonludur. Aslında $x^2 + x + 1$, herhangi bir $r$ sayısı için, kesir ya da kareköklü ifade bile olsa, $x - r$ biçiminde bir çarpanı yoktur. Böyle bir çarpan, $x = r$ için değeri 0 yapardı. Ama açınca $x^2 + x + 1 = \left(x + \frac{1}{2}\right)^2 + \frac{3}{4}$ olur ve bir kare hiçbir zaman negatif değildir, bu yüzden değer her zaman en az $\frac{3}{4}$'tür. Bölüm 7 böyle bir biçimin nasıl bulunacağını gösterir, Bölüm 8 ise bütün üç terimliler için bir test verir.

Neyin çarpanlarına ayrılmış sayıldığı, izin verdiğimiz sayılara bağlıdır. Tam sayılarla $x^2 - 2$ çarpanlarına ayrılmaz: çarpımı $-2$ olan çiftler $1, -2$ ve $-1, 2$'dir, toplamları $-1$ ve $1$'dir, 0 değildir. Kareköklü ifadelerle ayrılır: $x^2 - 2 = \left(x + \sqrt{2}\right)\left(x - \sqrt{2}\right)$. Bu bölümde, başka türlü söylemedikçe “çarpanlarına ayırmak”, “tam sayılarla çarpanlarına ayırmak” demektir.

## Çarpanlara ayırmanın kullanımları

Bir çarpımı okumak, bir toplamı okumaktan kolaydır. Sonraki bölümlerde geri gelen üç kullanım şunlardır.

::: example ex:fac-uses
(a) Kesirler. $x \ne 3$ ve $x \ne -3$ için
$$ \frac{x^2 - 5x + 6}{x^2 - 9} = \frac{(x - 2)(x - 3)}{(x + 3)(x - 3)} = \frac{x - 2}{x + 3}. $$
$x - 3$'ü yalnızca 0 olmadığı yerde sadeleştirebiliriz.

(b) Değerler. $x^2 + 5x + 6 = (x + 2)(x + 3)$ ifadesi $x = -2$ ve $x = -3$ için 0'dır. Bölüm 6, başka böyle $x$ olmadığını gösterir.

(c) İşaretler. $x^2 - 4 = (x + 2)(x - 2)$ ifadesi, ancak ve ancak iki çarpan ters işaretliyse, yani $-2 < x < 2$ ise negatiftir.
:::

::: check chk:fac-strategy
1. Tamamen çarpanlarına ayırın: $5x^3 - 20x$, $2x^3 + 4x^2 - 30x$ ve $x^4 - 1$.
2. Tamamen çarpanlarına ayırın: $x^3 + 2x^2 - 9x - 18$.
3. Bir öğrenci $x^4 - 16$ ifadesini $\left(x^2 - 4\right)\left(x^2 + 4\right)$ diye çarpanlarına ayırıyor. Cevap tam mı?
4. $x^2 + 5$ ifadesinin, $p$ ve $q$ tam sayıları için $(x + p)(x + q)$ diye çarpanlarına ayrılmadığını ispatlayın.
:::
