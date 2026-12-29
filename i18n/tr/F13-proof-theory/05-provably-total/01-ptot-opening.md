---
title: Kesin olan bir şey ne kadar hızlı büyüyebilir?
source: content/F13-proof-theory/05-provably-total/01-ptot-opening.md
source_hash: "a4312b5d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{N}$'den $\mathbb{N}$'ye, her birinin bir programı olan dört fonksiyon şunlardır.

- *İki kat* $d(x) = 2x$. Program 0 ile başlar, 2 ekler ve bunu $x$ kez yapar.
- *Kuvvet* $p(x) = 2^x$. Program 1 ile başlar, $d$'nin programını çağırır ve bunu $x$ kez yapar.
- *Kule* $t(x)$; burada $t(0) = 1$ ve $t(x + 1) = 2^{t(x)}$. Program 1 ile başlar, $p$'nin programını çağırır ve bunu $x$ kez yapar.
- Köşegen üzerindeki *Ackermann fonksiyonu*, $a(x) = A(x, x)$. Programı, @def:prec-ackermann denklemlerine göre bir yığınla çalışır.

Değerler yalnızca başlangıçta küçüktür. $t$'nin ilk beş değeri $1, 2, 4, 16, 65\,536$'dır ve $t(5) = 2^{65\,536}$ sayısının 19 729 basamağı vardır. $a$'nın ilk dört değeri $1, 3, 7, 61$'dir. Sonraki değer $a(4) = A(4, 4) = t(7) - 3$'tür ve onu kimse yazamaz (@fig:ptot-opening).

## Durmanın dört nedeni

Her program neden her girdide durur? $d$ için $x$ üzerinde bir tümevarım yeter: döngü $x$ tur yaptıysa bir tur daha yapabilir. $p$ için aynı tümevarım işler, ama artık her tur başka bir programı çağırır. Bu yüzden başlamadan önce “$d$'nin programı her girdide durur” cümlesine ihtiyacımız vardır. $t$ için aynı cümleye $p$ hakkında ihtiyacımız vardır ve o cümle, $d$ hakkındaki cümleyle ispatlanmıştı. İspatlar birbirinin omuzlarında durur.

Bu bizi nereye götürür? $f$, programı her girdide duran bir fonksiyon olsun. O zaman “$f$'yi tekrar tekrar, $x$ kez yapın” programı da her girdide durur. Bir döngü $f$'den yeni bir fonksiyona götürür, bir tümevarım da $f$ hakkındaki cümleden yeni fonksiyon hakkındaki cümleye götürür. İç içe $k$ döngüyle, birbiri ardına $k$ tümevarım elde ederiz.

$a$ için bu yetmez. $A(m, m)$'yi hesaplamak için iç içe yaklaşık $m$ döngüye ihtiyacımız vardır ve $m$ girdidir. Bu yüzden şu cümleyi $m$ üzerinde bir tümevarımla ispatlamamız gerekir:
$$ \text{her } n \text{ için } A(m, n) \text{ hesaplaması durur} $$
Bu cümle “her $n$ için” diye başlar ve tümevarım adımı onu $n$'nin birbiri ardına gelen değerleri için kullanır. Tümevarım formülünün kendisi bütün girdilerden söz eder. Bu, tümevarımın öncekinden daha güçlü bir kullanımıdır.

Neden ne kadar güçlüyse fonksiyon o kadar hızlıdır. Bölümün konusu budur ve bu, iki yönde de geçerlidir. Yeterince hızlı büyüyen bir fonksiyon, programının durduğunu ispatlamak için güçlü bir ilke gerektirir. Bir teorinin de yalnızca zayıf ilkeleri varsa, başa çıkabildiği fonksiyonlar yavaş büyür.

## Bir fonksiyonlar sırası

Büyümeyi ölçmek için $d$, $p$ ve $t$'nin yerine basit bir fonksiyonlar sırası kullanırız. İlki 1 ekler. Her fonksiyon bir öncekini yineler ve yineleme sayısı girdiye bağlıdır:
$$ F_0(n) = n + 1 , \qquad F_{k + 1}(n) = \underbrace{F_k(F_k( \cdots F_k}_{n + 1 \text{ kez}}(n) \cdots )) . $$
$F_1(n)$'yi hesaplayalım: $n$ ile başlayın, 1 ekleyin ve bunu $n + 1$ kez yapın. Demek ki $F_1(n) = 2n + 1$. $F_2(1)$ için $F_1$'i, 1'den başlayarak iki kez uygulayın: bu önce $3$'ü, sonra $7$'yi verir. $F_3(1)$ için $F_2$'yi, 1'den başlayarak iki kez uygulayın. Bu önce $7$'yi, sonra şunu verir:
$$ F_3(1) = F_2(7) = 2047 . $$
$F_2$ için bir formülü @exr:ptot-formulas alıştırmasında bulacaksınız. Sonraki değer olan $F_3(2)$, $F_2$'yi üç kez uygular: $2$'ye, $23$'e ve $402\,653\,183$'e. Sonucun $121\,210\,695$ basamağı vardır. Böyle bir kitapta on binlerce sayfa doldururdu.

Sıra, her doğal sayı için bir fonksiyon içerir. @sec:ptot-fast kısmında göreceğimiz gibi, bunların hiçbiri bir argümandan sonra $a(x) = A(x, x)$ kadar hızlı büyümez. Ama devam edilebilir.
$$ F_\omega(n) = F_{n + 1}(n) $$
fonksiyonu sıra boyunca ilerler ve her $F_k$'den daha hızlı büyür. Onu yineleyerek $F_{\omega + 1}$'i elde edebilir ve bunu da yineleyebiliriz. Bölüm 3'te $\varepsilon_0$'dan küçük bütün ordinaller için adlar kurduk ve her limite bir temel dizi verdik. Böylece fonksiyonlar sırası $\varepsilon_0$'a kadar, hatta bir adım daha ileriye sürdürülebilir.

Geriye üç soru kalır.

- $\mathsf{PA}$'nın bir fonksiyonun tam olduğunu ispatlaması kesin olarak ne demektir? Bir teori fonksiyonlardan değil, programlardan söz eder. Sonraki kısmın konusu budur.
- $\mathsf{PA}$ hangi $\alpha$ için $F_\alpha$'nın tam olduğunu ispatlar? Kısım 5.5 bunun bütün $\alpha < \varepsilon_0$ için geçerli olduğunu gösterir.
- $\mathsf{PA}$'nın bir hileyle tam olduğunu ispatladığı başka, belki yavaş ya da tuhaf fonksiyonlar var mıdır? Kısım 5.7, bunların her birinin, çalışma süresi $\alpha < \varepsilon_0$ olan bir $F_\alpha$'nın altında kalan bir programı olduğunu söyler.

::: check chk:ptot-opening

1. $t$ kulesinin programının durduğunun ispatı, $p$ hakkında hangi cümleyi kullanır?
2. $F_1(3)$ ve $F_2(2)$'yi tanımdan, bütün adımlarıyla hesaplayın.
3. $a(x) = A(x, x)$ için, döngü sayısı sabit olan ve her döngünün tur sayısı döngü başlamadan önce belirlenen bir program neden yazılamaz?
:::
