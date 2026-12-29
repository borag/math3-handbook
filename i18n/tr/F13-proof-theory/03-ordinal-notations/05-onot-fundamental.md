---
title: Aşağıya adımlar
source: content/F13-proof-theory/03-ordinal-notations/05-onot-fundamental.md
source_hash: "0af6b022"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Serbest oyunda oyuncu seçer. Bir program ya da oyunu betimleyen bir formül için sabit bir kural daha iyidir: $\alpha$ durumu ve bir $n$ sayısı bir sonraki durumu belirler. Durum bir $\alpha + 1$ ardılıysa sonraki durum $\alpha$'dır. $\omega^\omega$ gibi bir limitten küçük ordinallerin en büyüğü yoktur, bu yüzden her $n$ için birini belirlemeliyiz. Bu kısım, $\varepsilon_0$'ın altındaki bütün limitler için bir seçim yapar ve kitabın geri kalanı bu seçimi kullanır. Sonra bir soruyu cevaplar: Aşağı inerken hangi kodlara uğranır?

## Her limit için bir dizi

Her $\alpha \ne 0$ kodunun bir son terimi vardır. $\omega^\delta$ son terim ve $\gamma$ ötekilerin toplamı olmak üzere $\alpha = \gamma + \omega^\delta$ yazın. $\delta = 0$ ise son terim $1$'dir ve $\alpha = \gamma + 1$ bir ardıldır. $\delta > 0$ ise $\alpha$ bir limittir.

::: definition def:onot-fundamental-sequence (Temel dizi) {lean="none: planned in math3-lean with an own type of codes"}
$\lambda = \gamma + \omega^\delta$, son terimi $\omega^\delta$ olan bir kod olsun ve $\delta > 0$ olsun. $\lambda$'nın **temel dizi**si (fundamental sequence), kodlardan oluşan şu $\lambda[0], \lambda[1], \lambda[2], \dots$ dizisidir:
$$ \lambda[n] = \gamma + \omega^\delta[n], \qquad \omega^{\eta + 1}[n] = \omega^\eta \cdot (n + 1), \qquad \omega^\delta[n] = \omega^{\delta[n]} \; \text{ eğer } \delta \text{ limitse.} $$ {#eq:onot-fundamental}
$n$ *sayısıyla bir adım*, $\alpha + 1$'den $\alpha$'ya ve bir $\lambda$ limitinden $\lambda[n]$'ye gider. $0$'dan adım yoktur. $\alpha$'dan $n$ sayısıyla *yürüyüş*, $\alpha$ ile başlayan ve $n$ sayısıyla adımlarla süren kod dizisidir.
:::

Üçüncü kural, daha az $\omega$ sembolü içeren üs üzerinde bir özyinelemedir. Tanımdaki toplamlar koddur: $\gamma$'nın her üssü en az $\delta$'dır ve @lem:onot-norm-step içindeki madde 1'in gösterdiği gibi $\omega^\delta[n]$'nin üsleri $\delta$'nın altındadır. $\alpha[n]$'nin her kod için bir anlamı olsun diye $(\alpha + 1)[n] = \alpha$ ve $0[n] = 0$ da yazarız. @fig:onot-fundamental içinde dört örnek vardır.

::: figure fig:onot-fundamental {fig=f13-onot-fundamental width=1.0}
$\omega^2$, $\omega^2 + \omega$, $\omega^\omega$ ve $\omega^{\omega + 1}$ için dört temel dizinin ilk elemanları. Bir kodun yalnızca son terimi değişir. Üssü bir ardılsa dizi, bir küçük kuvveti yineler. Üssü bir limitse dizi üssün içinde sürer.
:::

::: example ex:onot-fundamental (Birkaç eleman)
$\omega = \omega^{0 + 1}$, bu yüzden $\omega[n] = \omega^0 \cdot (n + 1) = n + 1$. O zaman $\omega^\omega[n] = \omega^{\omega[n]} = \omega^{n + 1}$ ve $\omega^{\omega^\omega}[2] = \omega^{\omega^3}$. Daha çok terimli bir kod için $(\omega^\omega + \omega^2 \cdot 2)[1] = \omega^\omega + \omega^2 + \omega \cdot 2$.
:::

Başka kitaplar $\omega^{\eta + 1}[n] = \omega^\eta \cdot n$ alır. O zaman $\omega[0] = 0$ olur. Bizim seçimimizle her dizi bir yer sonradan başlar. Bu, Bölüm 5'in bazı formüllerini kısaltır ve oradaki fonksiyonların değerlerini değiştirir. Bu yüzden iki kitaptaki sayıları karşılaştırmadan önce anlaşmaları karşılaştırın.

## Bir yürüyüş nelere uğrar?

$\omega^2$ ve $n = 2$ alın. Yürüyüş $\omega^2$, $\omega \cdot 3$, $\omega \cdot 2 + 3$, $\omega \cdot 2 + 2$ diye başlar ve böyle sürer: Bu, @eq:onot-thirteen ile verilen dizidir. $\omega \cdot 2 + 7$'nin üzerinden atlar ve $\omega + 3$'e uğrar. Atladığı kodlar uzun olanlardır.

::: lemma lem:onot-norm-step (Yürüyüşler bütün kısa kodlara uğrar) {lean="none: planned in math3-lean with an own type of codes"}
$\lambda$ bir limit kod, $\alpha$ ve $\beta$ kod ve $n \in \mathbb{N}$ olsun.

1. $\lambda[n] < \lambda[n + 1] < \lambda$.
2. $\beta < \lambda$ ve $N(\beta) \le n$ ise $\beta < \lambda[n]$ olur.
3. $\alpha$'dan her yürüyüş sonludur ve $0$ ile biter. $\beta < \alpha$ ve $N(\beta) \le n$ ise, $\alpha$'dan $n$ sayısıyla yürüyüş $\beta$'ya uğrar.
:::

::: proof
$\lambda = \gamma + \omega^\delta$ olsun ve son terimi $\omega^\delta$ olsun.

*Madde 1.* $N(\lambda)$ üzerinde tümevarım kullanırız. $\delta = \eta + 1$ ise @def:onot-code gereğince $\omega^\eta \cdot (n + 1) < \omega^\eta \cdot (n + 2) < \omega^{\eta + 1}$ olur. $\delta$ bir limitse hipotez $\delta[n] < \delta[n + 1] < \delta$ verir ve $\omega$'nın kuvvetleri de aynı sıradadır. Her iki durumda da $\gamma$'yı öne koyun. $\gamma$'nın terimleri aynıdır ve sıra korunur.

*Madde 2.* Yine $N(\lambda)$ üzerinde tümevarım kullanırız. $\beta < \lambda$ ve $N(\beta) \le n$ olsun.

$\beta \le \gamma$ ise $\beta \le \gamma < \gamma + \omega^\delta[n] = \lambda[n]$ olur, çünkü $\omega^\delta[n] > 0$.

$\beta > \gamma$ olsun. $\beta$ kodunun, $\gamma$'nın bütün terimleriyle başladığını iddia ediyoruz. Böyle değilse $\beta$ ile $\gamma$, ilk kez $\gamma$'nın hâlâ bir teriminin bulunduğu bir yerde ayrılır ve $\beta > \gamma$ olduğu için orada $\beta$'nın üssü daha büyüktür. O zaman aynı yer $\beta > \gamma + \omega^\delta = \lambda$ olduğunu gösterir; bu bir çelişkidir. Demek ki $\beta = \gamma + \rho$; burada $\rho \ne 0$, kodun geri kalanıdır. $\xi$, $\rho$'nun birinci üssü olsun. $\xi \ge \delta$ ise $\beta \ge \lambda$ olur. Bu yüzden $\xi < \delta$. $\rho$'nun bütün terimlerinin üsleri en çok $\xi$'dir. En çok $n$ terim vardır, çünkü her terimde bir $\omega$ sembolü bulunur ve $N(\rho) \le N(\beta) \le n$. Ayrıca $N(\xi) < N(\rho) \le n$.

- $\delta = \eta + 1$ olsun. O zaman $\xi \le \eta$ olur ve $\rho$'nun, üsleri en çok $\eta$ olan en çok $n$ terimi vardır. Bu yüzden $\rho \le \omega^\eta \cdot n < \omega^\eta \cdot (n + 1) = \omega^\delta[n]$.
- $\delta$ bir limit olsun. Normu $\lambda$'nınkinden küçüktür ve $\xi < \delta$ ile $N(\xi) \le n$ geçerlidir. Hipotez $\xi < \delta[n]$ verir. $\rho$'nun birinci üssü $\delta[n]$'den küçüktür, bu yüzden $\rho < \omega^{\delta[n]} = \omega^\delta[n]$.

Her iki durumda da $\beta = \gamma + \rho < \gamma + \omega^\delta[n] = \lambda[n]$.

*Madde 3.* Madde 1 gereğince her adım daha küçük bir koda gider. Sonsuz azalan bir kod dizisi yoktur (@thm:onot-order-type), bu yüzden yürüyüş biter ve yalnızca $0$'da bitebilir. $\beta < \alpha$ ve $N(\beta) \le n$ olsun. Yürüyüş bir $\zeta > \beta$ kodundaysa bir sonraki kod yine en az $\beta$'dır. $\zeta = \zeta' + 1$ için bu, $\beta \le \zeta'$ olduğundan geçerlidir. Bir $\zeta$ limiti için madde 2 gereğince geçerlidir. Demek ki yürüyüş, $\beta$'nın üstünden $\beta$'nın altına hiçbir zaman atlamaz. $\beta$'nın üstünde başlar ve $0 \le \beta$'da biter, dolayısıyla $\beta$'ya uğrar.
:::

Madde 2, $\lambda[n]$ kodlarının $\lambda$'ya istediğimiz kadar yaklaştığını söyler: Her $\beta < \lambda$, $\lambda[N(\beta)]$'nın altındadır. Demek ki $\lambda$, temel dizisinin supremumudur. Lemmadaki sınır neredeyse en iyi sınırdır. $N(\beta) \le n + 1$ ise $\rho$'nun en çok $n + 1$ terimi vardır ve $N(\xi) \le n$ olur. Aynı ispat $\beta \le \lambda[n]$ verir ve yürüyüş yine $\beta$'ya uğrar. $N(\beta) = n + 2$ ise bu geçerli olmayabilir: $\omega$'dan yürüyüş $n + 1$'e gider ve $n + 2$'ye hiç uğramaz. Bir program madde 2'yi, $\lambda$ limit olmak üzere, normu en çok 5 olan kodların 447 $\beta < \lambda$ çiftinin hepsi için, $N(\beta)$'dan 8'e kadar her $n$ ile test etti.

Daha büyük bir sayı, en az o kadar uzun olan ve en az o kadar çok koda uğrayan bir yürüyüş verir. $\alpha$'dan $n + 1$ sayısıyla yürüyüş, $n$ sayısıyla yürüyüşün uğradığı her koda uğrar. Bu, lemmadan çıkmaz, çünkü bir yürüyüşteki kodlar uzun olabilir. @exr:onot-walks bunu ispatlar ve Bölüm 5 bunu kullanır.

## $\omega^\omega$'dan yürüyüş

::: example ex:onot-walk ($\omega^\omega$'dan $n = 2$ ile)
Birinci adım, üsteki $\omega$'nın yerine $3$ koyar. Bundan sonra yalnızca sonlu üsler vardır. O zaman bir adım, son $\omega^{i + 1}$ terimini kaldırır ve $\omega^i \cdot 3$ koyar. Bu, oyuncu hep en küçük düzeydeki bir kutuyu kaldırdığında, @sec:onot-opening kısmındaki üç yeni kutulu oyundur. Demek ki yürüyüşün $1 + M_3(3) = 1 + (1 + 3 \cdot 13) = 41$ adımı vardır. Şöyle başlar:
$$ \omega^\omega, \quad \omega^3, \quad \omega^2 \cdot 3, \quad \omega^2 \cdot 2 + \omega \cdot 3, \quad \omega^2 \cdot 2 + \omega \cdot 2 + 3, \quad \omega^2 \cdot 2 + \omega \cdot 2 + 2, \quad \dots $$
@lem:onot-norm-step gereğince, normu en çok 2 olan bütün kodlara uğrar; bunlar $\omega$, $2$, $1$ ve $0$'dır. Daha fazlasına da uğrar, örneğin 27 adımdan sonra $\omega^2 + 1$'e ve 28 adımdan sonra $\omega^2$'ye (@fig:onot-walk). Normu 7 olan $\omega \cdot 3 + 1$'e uğramaz.
:::

::: figure fig:onot-walk {fig=f13-onot-walk width=1.0}
$\omega^\omega$'dan $2$ sayısıyla yürüyüş: soldan sağa okunan satırlarda 41 adım. Kalın bir çerçeve, normu en çok $2$ olan kodları işaretler. @lem:onot-norm-step yürüyüşün bunlara uğrayacağını güvence altına alır.
:::

$\omega^\omega$'dan yürüyüşün $0$, $1$, $2$ ve $3$ sayılarıyla $3$, $8$, $41$ ve $342$ adımı vardır. $\omega^{\omega^\omega}$'dan $n = 2$ ile yürüyüşün $11\,732\,075\,878\,616$ adımı vardır. Bir program bu sayıyı, o uzunlukta bir yürüyüş yapmadan buldu: Her $\omega^\delta$ terimi, nerede durursa dursun, aynı sayıda adım gerektirir, bu yüzden terimlerin uzunlukları birbiri ardından hesaplanabilir. Bu, $n$ sayısının da yürüyüş sırasında büyüdüğü Bölüm 5'in başlangıcıdır. Bölüm 6, Goodstein dizilerinin ve hidrayla savaşların böyle yürüyüşler olduğunu gösterir.

::: check chk:onot-fundamental

1. $(\omega^{\omega^2} + \omega^\omega)[3]$ ve $\omega^{\omega^2 \cdot 2}[1]$ kodlarını hesaplayın.
2. Normu en çok $3$ olan hangi kodlar $\omega^2$'nin altındadır? Bunları $\omega^2$'den $n = 3$ ile yürüyüşte arayın.
3. Madde 3'ün ispatı, her adımın daha küçük bir koda gittiğini nerede kullanır?
:::
