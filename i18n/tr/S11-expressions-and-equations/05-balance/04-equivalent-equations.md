---
title: Denk denklemler
source: content/S11-expressions-and-equations/05-balance/04-equivalent-equations.md
source_hash: "f2883f9d"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Terazi, $x + 2 = 5$ denklemini tek hamlede çözdü: her iki kefeden 2 birim alın, geriye $x = 3$ kalır. İki denklem farklı görünür ama aynı soruyu sorar. @fig:bal-same-set, iki denklemi de $0$ ile $6$ arasındaki sayılar için denetler. Aynı sütunda doğru, diğer bütün sütunlarda yanlıştırlar.

::: figure fig:bal-same-set {fig=s11-bal-same-set width=0.75}
$x + 2 = 5$ ve $x = 3$ denklemleri, $x = 0$ ile $6$ arasında. İkisi de $x = 3$ için doğru, tablodaki diğer her sayı için yanlıştır.
:::

Tablo yedi sayıyı denetler. Çözümde yapılan bir hamle, her sayı için çözümleri korumalıdır; bunun da ispatlanması gerekir.

## Aynı çözüm kümesi

::: definition def:bal-equivalent-equations (Denk denklemler)
Aynı çözüm kümesine sahip olan iki denkleme **denk denklemler** denir.
:::

::: lean def:bal-equivalent-equations
:::

Buna göre $x + 2 = 5$ ve $x = 3$ denktir, çünkü ikisinin de çözüm kümesi $\{3\}$'tür. $2x + 3 = 9$, $2x = 6$ ve $x = 3$ denklemleri de denktir. Bir çözüm, denk denklemlerden oluşan bir zincirdir. Zincir, çözüm kümesini okuyabildiğiniz $x = 3$ gibi bir denklemle biter.

Bunu [[equivalent-expressions|denk ifadeler]] ile karşılaştırın. İki ifade, her sayı için aynı değere sahipse denktir. İki denklem ise aynı sayılar için doğruysa denktir.

$x = 2$ ve $x^2 = 4$ denklemleri denk değildir. $-2$ sayısı $x^2 = 4$ denklemini sağlar, çünkü $(-2)^2 = 4$, ama $x = 2$ denklemini sağlamaz. $\{2\}$ ve $\{-2, 2\}$ çözüm kümeleri farklıdır.

## İki hamle de çözümleri korur

Teoremde $A$ ve $B$, bir denklemin iki tarafının yerine geçer. Bunlar, $x$ bilinmeyenine bağlı ifadelerdir.

::: theorem thm:bal-moves (Çözüm kümesini koruyan hamleler)
$A = B$ bir denklem ve $c$ bir sayı olsun.

(a) $A + c = B + c$ denklemi, $A = B$ ile aynı çözüm kümesine sahiptir.

(b) $c \ne 0$ ise, $c \cdot A = c \cdot B$ denklemi $A = B$ ile aynı çözüm kümesine sahiptir.
:::

::: lean thm:bal-moves
:::

$c$ çıkarmak, $-c$ eklemek demektir. Bu yüzden (a) maddesi, her iki taraftan aynı sayıyı çıkarmayı da kapsar. $c$'ye bölmek, $\frac{1}{c}$ ile çarpmak demektir. Bu yüzden (b) maddesi de her iki tarafı $0$ olmayan bir sayıya bölmeyi kapsar.

::: proof
Her madde için, birinci denklemin her çözümünün ikinciyi de sağladığını, ikinci denklemin her çözümünün de birinciyi sağladığını gösteririz.

(a) Bir sayı $A = B$ denklemini sağlasın. Bu sayı için $A$ ve $B$ aynı değere sahiptir. Eşit iki değere $c$ eklerseniz eşit değerler elde edersiniz, bu yüzden $A + c = B + c$ doğrudur. Şimdi bir sayı $A + c = B + c$ denklemini sağlasın. Her iki tarafa $-c$ ekleyelim. O zaman $A + c - c = B + c - c$ doğrudur ve bu da $A = B$ demektir. Böylece iki çözüm kümesi aynıdır.

(b) Bir sayı $A = B$ denklemini sağlasın. O zaman $A$ ve $B$ aynı değere sahiptir; eşit değerlerin $c$ katı da eşittir. Bu yüzden $c \cdot A = c \cdot B$ doğrudur. Şimdi bir sayı $c \cdot A = c \cdot B$ denklemini sağlasın. $c \ne 0$ olduğu için $\frac{1}{c}$ sayısı vardır. Her iki tarafı da bu sayıyla çarpalım. O zaman $\frac{1}{c} \cdot c \cdot A = \frac{1}{c} \cdot c \cdot B$ doğrudur ve bu da $A = B$ demektir. Böylece iki çözüm kümesi aynıdır.
:::

İspatın önemli kısmı geri dönüş yoludur. Yalnızca ileri yönde işleyen bir hamle çözümler ekleyebilir. O zaman son denklem, ilk denklemi sağlamayan bir cevap içerir.

## Sayı neden $0$ olmamalıdır

$x = 3$ denkleminin her iki tarafını $0$ ile çarpın. $0 \cdot x = 0 \cdot 3$ elde edersiniz, bu da $0x = 0$ demektir. Her sayı bu denklemi sağlar. @fig:bal-times-zero iki denklemi karşılaştırır: $0$ ile çarpma hamlesi, $\{3\}$ çözüm kümesini bütün sayıların kümesine dönüştürür.

::: figure fig:bal-times-zero {fig=s11-bal-times-zero width=0.75}
$x = 3$ denklemi tek bir sütunda doğrudur. Her iki taraf $0$ ile çarpıldıktan sonra $0x = 0$ denklemi her sütunda doğrudur.
:::

İspat, hamlenin nerede bozulduğunu gösterir. $0x = 0$ denkleminden $x = 3$ denklemine geri dönmek için $\frac{1}{0}$ ile çarpmamız gerekir, böyle bir sayı yoktur. İleri yöndeki hamle çözümleri korur ama geri dönüş yolu kaybolur. Terazide her iki kefeyi $0$ ile çarpmak iki kefeyi de boşaltır. Kutu hangi ağırlıkta olursa olsun, boş bir terazi dengededir.

::: example ex:bal-solve (Denk denklemler zinciriyle bir çözüm)
$5x - 4 = 11$ denklemini çözün.

Adım 1. Her iki tarafa $4$ ekleyin: $5x - 4 + 4 = 11 + 4$, böylece $5x = 15$.

Adım 2. Her iki tarafı $\frac{1}{5}$ ile çarpın: $x = 3$.

Her adım teoremdeki bir hamledir, bu yüzden üç denklemin de çözüm kümesi aynıdır. Son denklemin çözüm kümesi $\{3\}$ olduğundan ilk denklemin çözüm kümesi de budur. Kontrol: $5 \cdot 3 - 4 = 11$.
:::

::: pitfall pit:bal-divide-by-x ($0$ olabilen bir ifadeye bölmeyin)
Bir öğrenci $x^2 = 3x$ denkleminin her iki tarafını $x$'e böler ve $x = 3$ elde eder. Ama $x = 0$ da $x^2 = 3x$ denklemini sağlar, çünkü $0 = 0$. Hamle, iki tarafı $x$'e bölmüştür; $x = 0$ için bu, $0$'a bölmedir. Teorem yalnızca $0$ olmayan bir $c$ sayısına izin verir. $x^2 = 3x$ denkleminin çözüm kümesi $\{0, 3\}$'tür.
:::

::: check chk:bal-equivalent
1. $x + 6 = 10$ ve $x = 4$ denk denklemler midir? Hamleyi söyleyin.
2. $3x = 12$ ve $x = 4$ denk denklemler midir? Hamleyi söyleyin.
3. $x = 5$ ve $0 \cdot x = 0 \cdot 5$ denk denklemler midir?
4. $4x + 7 = 31$ denklemini denk denklemler zinciriyle çözün.
:::
