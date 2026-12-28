---
title: Her şey yarım açının tanjantından
source: content/S19-trigonometry/10-double-half-angles/04-dha-tangent-half.md
source_hash: "56fe7771"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir açının sinüsü ile kosinüsü $\sin^2 x + \cos^2 x = 1$ ile birbirine bağlıdır ve birini ötekinden bulmak için bir karekök alırız. Bu kısımda ikisini de karekök kullanmadan tek bir $t$ sayısıyla yazacağız. Sonra bununla, kenar uzunlukları doğal sayı olan her dik üçgenin benzerini veren bir kural bulacağız.

## Sinüs ve kosinüs, $t$ cinsinden kesirler olarak

::: theorem thm:dha-t ($t$ cinsinden sinüs ve kosinüs)
$x$, $\cos\frac{x}{2} \ne 0$ olan bir açı olsun ve $t = \tan\frac{x}{2}$ olsun. O zaman şu eşitlikler geçerlidir:
$$ \sin x = \frac{2t}{1 + t^2} , \qquad \cos x = \frac{1 - t^2}{1 + t^2} , $$ {#eq:dha-t}
ve ayrıca $\cos x \ne 0$ ise $\tan x = \frac{2t}{1 - t^2}$ olur.
:::

::: proof
$b = \frac{x}{2}$ yazalım. @eq:dha-double ile ve $\cos^2 b + \sin^2 b = 1$ olduğundan şunu yazabiliriz:
$$ \sin x = \frac{2\sin b \cos b}{\cos^2 b + \sin^2 b} , \qquad \cos x = \frac{\cos^2 b - \sin^2 b}{\cos^2 b + \sin^2 b} . $$
Her kesrin payını ve paydasını 0 olmayan $\cos^2 b$ ile bölün. O zaman $\frac{\sin b}{\cos b} = t$ olduğundan iki formül elde edilir. $\tan x$ formülü, $a = b$ alınarak @eq:dha-tan-double ile bulunur.
:::

Bunlar **yarım açının tanjantı formülleri**dir. $\cos\frac{x}{2} = 0$ olan $x$ açıları, $\pi$ ve $-\pi$ gibi, $\pi$'nin tek sayı katlarıdır. Diğer bütün açılar için $x$'in üç fonksiyonu, pay ve paydasında $t$ cinsinden polinomlar bulunan kesirlerdir. Bölüm 12, bunu bazı trigonometrik denklemleri $t$ için denklemlere dönüştürmekte kullanır.

::: example ex:dha-t-2 ($t$'den üç fonksiyona)
$\tan\frac{x}{2} = 2$ olsun. O zaman şunlar bulunur:
$$ \sin x = \frac{4}{5} , \qquad \cos x = \frac{1 - 4}{5} = -\frac35 , \qquad \tan x = \frac{4}{1 - 4} = -\frac43 . $$
Hiç karekök gerekmedi ve hiçbir işaret seçmek gerekmedi.
:::

::: pitfall pit:dha-lost-pi ($t$'nin kaçırdığı açı)
$t = \tan\frac{x}{2}$ değeri $x = \pi$ için tanımsızdır. Bu yüzden $t$ ile çalışan bir yöntem, bir denklemin $x = \pi$ çözümünü bulamaz. Örneğin $\sin x + \cos x = -1$ denklemi $2t + 1 - t^2 = -1 - t^2$ olur, yani $t = -1$ ve $x = -\frac{\pi}{2}$ bulunur. Ama $x = \pi$ da bir çözümdür. $x = \pi$ değerini her zaman ayrıca deneyin.
:::

## Koordinatları rasyonel olan çember noktaları

$\left(\frac35, \frac45\right)$ noktası birim çember üzerindedir, çünkü $\frac{9}{25} + \frac{16}{25} = 1$. İki koordinatı da kesirdir. Şimdi böyle bütün noktaları bulacağız. Fikir @fig:dha-rational içindedir: $A = (-1, 0)$ noktasından, eğimleri kesir olan doğrular çizin.

::: figure fig:dha-rational {fig=s19-dha-rational width=0.7}
$A = (-1, 0)$ noktasından geçen, eğimleri $t = \frac13$, $\frac12$ ve $\frac23$ olan doğrular, birim çemberi koordinatları kesir olan noktalarda yeniden keser.
:::

::: proposition prop:dha-rational-points (Birim çemberin rasyonel noktaları)
Her rasyonel $t$ sayısı için
$$ P_t = \left( \frac{1 - t^2}{1 + t^2} , \frac{2t}{1 + t^2} \right) $$
noktası birim çember üzerindedir ve koordinatları rasyoneldir. Birim çemberin koordinatları rasyonel olan ve $A = (-1, 0)$ dışındaki her noktası, bir rasyonel $t$ sayısı için $P_t$'dir.
:::

::: proof
$P_t$'nin koordinatları rasyonel sayıların kesirleridir, bu yüzden rasyoneldir. Nokta çember üzerindedir, çünkü $\left(1 - t^2\right)^2 + (2t)^2 = 1 + 2t^2 + t^4 = \left(1 + t^2\right)^2$.

Şimdi $(x, y)$, çemberin koordinatları rasyonel olan ve $A$ dışındaki bir noktası olsun. O zaman $x \ne -1$ olur, çünkü $A$ çemberin $x = -1$ olan tek noktasıdır. Rasyonel bir sayı olan $t = \frac{y}{x + 1}$ alın. O zaman $y = t(x + 1)$ olur ve $x^2 + y^2 = 1$ denklemi $x^2 + t^2(x + 1)^2 = 1$ olur. 1'i sola atın ve çarpanlarına ayırın:
$$ (x + 1)\left( \left(1 + t^2\right)x - \left(1 - t^2\right) \right) = 0 . $$
İlk çarpan 0 değildir, bu yüzden $x = \frac{1 - t^2}{1 + t^2}$ olur ve sonra $y = t(x + 1) = \frac{2t}{1 + t^2}$ bulunur. Yani $(x, y) = P_t$.
:::

İspat, $t$'yi $AP$ doğrusunun eğimi olarak buldu. @fig:dha-half içindeki resme göre bu eğim, $P$ noktası $x$ açısının noktası olduğunda $\tan\frac{x}{2}$'dir. $x$, $\pi$'nin tek sayı katı olmayan bir açı olsun. O zaman @prop:dha-rational-points şunu söyler: $\cos x$ ve $\sin x$, ancak ve ancak $\tan\frac{x}{2}$ rasyonel ise ikisi birden rasyoneldir. Bu, @thm:dha-t teoreminin çemberde okunuşudur.

## Pisagor üçlüleri

Bir Pisagor üçlüsü (@def:pyth-triple), $a^2 + b^2 = c^2$ olan $a$, $b$, $c$ doğal sayılarının listesidir. $c^2$'ye bölün: o zaman $\left(\frac{a}{c}, \frac{b}{c}\right)$, birim çemberin koordinatları rasyonel olan bir noktasıdır. Demek ki üçlüler ile rasyonel noktalar aynı şeyin iki biçimidir.

::: example ex:dha-triples (Kesirlerden üçlüler)
$m$ ve $n$, $0 < n < m$ olan doğal sayılar olsun ve $t = \frac{n}{m}$ alın. $P_t$'nin iki koordinatının pay ve paydasını $m^2$ ile çarpın:
$$ P_t = \left( \frac{m^2 - n^2}{m^2 + n^2} , \frac{2mn}{m^2 + n^2} \right) , \qquad \text{yani} \qquad \left(m^2 - n^2\right)^2 + (2mn)^2 = \left(m^2 + n^2\right)^2 . $$
Böylece $m^2 - n^2$, $2mn$, $m^2 + n^2$, böyle her $m$ ve $n$ için bir Pisagor üçlüsüdür:

| $m$, $n$ | 2, 1 | 3, 2 | 4, 1 | 4, 3 | 5, 2 | 5, 4 |
| --- | --- | --- | --- | --- | --- | --- |
| üçlü | 3, 4, 5 | 5, 12, 13 | 15, 8, 17 | 7, 24, 25 | 21, 20, 29 | 9, 40, 41 |

S12'deki 8, 15, 17 üçlüsü burada dik kenarları ters sırayla görünür.
:::

Her $a$, $b$, $c$ üçlüsü birinci bölgede rasyonel bir $\left(\frac{a}{c}, \frac{b}{c}\right)$ noktası verir ve @prop:dha-rational-points gereğince bu nokta, 0 ile 1 arasında bir $t = \frac{n}{m}$ kesri için $P_t$'dir. Yani kenar uzunlukları doğal sayı olan her dik üçgen, tablodaki kuralın verdiği bir üçgene benzerdir. Kenarları 3, 4, 5 olan ve 4 uzunluğundaki kenarın karşısındaki açısı $x$ olan üçgen için $\tan\frac{x}{2} = \frac{4/5}{1 + 3/5} = \frac12$ buluruz.

::: check chk:dha-tangent-half
1. $\tan\frac{x}{2} = \frac13$ olsun. $\sin x$, $\cos x$ ve $\tan x$ değerlerini bulun.
2. $m = 6$ ve $n = 1$ için üçlüyü bulun ve kontrol edin.
3. Hangi $t$ değeri $\left(\frac{5}{13}, \frac{12}{13}\right)$ noktasını verir?
:::
