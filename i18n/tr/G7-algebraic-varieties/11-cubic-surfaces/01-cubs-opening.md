---
title: "Fermat kübiğinin doğruları"
source: content/G7-algebraic-varieties/11-cubic-surfaces/01-cubs-opening.md
source_hash: "45caf225"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Çok sayıda doğrusu olan bir yüzey

$\mathbb{P}^3$ içindeki şu yüzeyin üzerinde hangi doğrular vardır?
$$ x^3 + y^3 + z^3 + w^3 = 0 $$ {#eq:cubs-fermat}
Birini görmek kolaydır. $y = -x$ ve $w = -z$ ise küpler ikişer ikişer birbirini götürür. Demek ki $[s : -s : t : -t]$ noktalarının doğrusu yüzeyin üzerindedir. Küpleri götürmenin başka yolları da vardır. $x$'i $z$ ile ya da $w$ ile eşleyebiliriz. Başka küpkökler de kullanabiliriz: $\omega^3 = 1$ ve $x = -\omega y$ ise yine $x^3 + y^3 = 0$ olur.

$\operatorname{char} k \ne 3$ olsun. O zaman $\omega^3 = 1$ denkleminin $k$ içinde üç çözümü vardır. $x$'in $y$ ile ve $z$'nin $w$ ile eşlenmesi için şu doğruları elde ederiz:
$$ x + \omega y = z + \omega' w = 0 , \qquad \omega^3 = \omega'^3 = 1 . $$ {#eq:cubs-fermat-lines}
Bunlar $3 \cdot 3 = 9$ doğrudur. Öteki iki eşlemenin her biri $9$ doğru verir (@fig:cubs-opening). Bir eşlemenin bir doğrusu başka bir eşlemenin doğrusu değildir: @eq:cubs-fermat-lines doğrusu üzerinde $x$ ve $z$ koordinatları bağımsızdır, $x$ ve $w$ de öyledir. Toplam $27$ doğru bulmuş olduk.

::: figure fig:cubs-opening {fig=g7-cubs-opening width=0.95}
Dört değişkeni eşlemenin üç yolu ve her biri için dokuz doğru. Bir hücre, verilen $\omega$ ve $\omega'$ için olan doğruyu temsil eder; burada $\zeta$, $1$'in $1$'den farklı bir küpköküdür. İşaretlenmiş üç hücre gerçek doğrulardır.
:::

::: proposition prop:cubs-fermat (Fermat kübiğinin doğruları) {lean="none: the 27 lines of the Fermat cubic need the solution of the equations of a line in the surface over k with char k not 3, a computation that Mathlib does not give as a short proof"}
$\operatorname{char} k \ne 3$ olsun. $x^3 + y^3 + z^3 + w^3 = 0$ yüzeyi tam $27$ doğru içerir: @eq:cubs-fermat-lines doğruları ve öteki iki eşlemenin doğruları.
:::

::: proof
$L$ yüzey üzerinde bir doğru olsun. $L$ üzerinde koordinatlar, bütün doğrusal formların iki boyutlu uzayını geren $x, y, z, w \in k[s, t]$ doğrusal formlarıdır ve $x^3 + y^3 = -(z^3 + w^3)$'tür.

*Birinci durum: $L$ üzerinde $x^3 + y^3 = 0$.* Bu form, üç $x + \omega y$ çarpanının çarpımıdır. Demek ki bunlardan biri $L$ üzerinde $0$'dır. Aynısı $z^3 + w^3$ için de geçerlidir. Demek ki $L$, @eq:cubs-fermat-lines doğrularından biridir.

*İkinci durum: $L$ üzerinde $x^3 + y^3 \ne 0$.* Önce $x$ ve $y$'nin bağımsız olduğunu gösterelim. Değillerse ikisi de aynı $g$ doğrusal formunun katıdır. O zaman üç $z + \omega' w$ çarpanı $g^3$'ün bir katını böler, dolayısıyla bunlar $g$'nin katlarıdır. O zaman $z$ ve $w$ de $g$'nin katlarıdır ve dört koordinat uzayı germez. Bu bir çelişkidir.

Demek ki sabitlerle $z = \alpha x + \beta y$ ve $w = \gamma x + \delta y$ olur. $x^3 + y^3 + z^3 + w^3 = 0$'daki katsayıları karşılaştıralım ve bölebildiğimiz yerde $3$'e bölelim:
$$ \alpha^3 + \gamma^3 = -1 , \quad \alpha^2\beta + \gamma^2\delta = 0 , \quad \alpha\beta^2 + \gamma\delta^2 = 0 , \quad \beta^3 + \delta^3 = -1 . $$ {#eq:cubs-fermat-system}
Dört sabitten hiçbirinin $0$ olmadığını varsayalım. Ortadaki iki denklem $\alpha/\beta = \gamma/\delta$ verir. Demek ki $z$ ve $w$ orantılıdır ve $z^3 + w^3$, bir sabit ile bir küpün çarpımıdır. Ama $x^3 + y^3$'ün üç farklı çarpanı vardır. Demek ki bir sabit $0$'dır. $\beta = 0$ ise $\delta^3 = -1$'dir, dolayısıyla $\gamma = 0$ ve $\alpha^3 = -1$ olur. O zaman $z = \alpha x$ ve $w = \delta y$'dir ve $L$, $x$'in $z$ ile eşlenmesinin bir doğrusudur. $\gamma = 0$ durumu aynıdır. $\alpha = 0$ ya da $\delta = 0$ ise aynı biçimde $\alpha = \delta = 0$ ve $\beta^3 = \gamma^3 = -1$ olur. Demek ki $L$, $x$'in $w$ ile eşlenmesinin bir doğrusudur.
:::

$\mathbb{R}$ üzerinde $1$'in biricik küpkökü $1$'dir. Demek ki $27$ doğrunun yalnızca üçü gerçektir, her eşleme için bir tane. Ama örüntünün bir kısmını yine de görürüz: bu üç doğrunun herhangi ikisi kesişir. Örneğin $x + y = z + w = 0$ ile $x + z = y + w = 0$, $[1 : -1 : -1 : 1]$'de kesişir. Üçü de $x + y + z + w = 0$ düzlemindedir.

İspat özel denklemi kullandı. Başka bir kübik yüzey için elimizde doğruların bir formülü yoktur. $27$ sayısı bu denklemin bir özelliği midir? Sonraki kısımlar öyle olmadığını gösterir.

::: check chk:cubs-opening
1. Üç gerçek doğrunun üzerindeki noktaların koordinatlarını verin.
2. Yüzeyin hangi doğruları $[1 : -1 : 0 : 0]$ noktasından geçer? Bunlar hangi düzlemdedir?
3. Karakteristik $3$'te @eq:cubs-fermat yüzeyi nedir ve kaç doğru içerir?
:::
