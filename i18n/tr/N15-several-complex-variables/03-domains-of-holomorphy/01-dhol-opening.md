---
title: "Bir fonksiyon nerede durur?"
source: content/N15-several-complex-variables/03-domains-of-holomorphy/01-dhol-opening.md
source_hash: "3176a3e8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:dhol-gap içindeki $h$ fonksiyonu birim çemberde durur. Her açık küme için böyle bir fonksiyon kurabilir miyiz? Bunu önce her defasında bir sınır noktasıyla deneriz.

## Her defasında bir nokta

$\Omega \subset \mathbb{C}$ açık ve $p$, sınırının bir noktası olsun. O zaman $\frac{1}{z - p}$, $\Omega$ üzerinde holomorftur ve $p$ yakınında sınırlı değildir. Demek ki $p$'ye genişlemez. Bir fonksiyon bir nokta için iş görür. $h$ fonksiyonu ise çemberin bütün noktaları için aynı anda iş görür.

$\mathbb{C}^n$'de $B_n$ yuvarı iyi bir ilk denemedir. $\langle z, p \rangle = \sum_j z_j \bar p_j$ yazın ve $\lvert p \rvert = 1$ olsun. Cauchy-Schwarz eşitsizliği gereğince $z \in B_n$ için $\lvert \langle z, p \rangle \rvert < 1$'dir, dolayısıyla
$$ f_p(z) = \frac{1}{1 - \langle z, p \rangle} $$ {#eq:dhol-pole}
yuvar üzerinde holomorftur. $t < 1$ ile $z = tp$'deki değeri $\frac{1}{1 - t}$'dir. Demek ki $f_p$, $p$'ye genişlemez. $f_p$'nin kutupları $\langle z, p \rangle = 1$ karmaşık hiperdüzlemini doldurur. Bu hiperdüzlem yuvara yalnızca $p$'de değer: $\lvert z \rvert \le 1$ için $\langle z, p \rangle = 1$ denklemi Cauchy-Schwarz eşitsizliğinde eşitlik verir ve bu yüzden $z = p$'dir.

İki soru açık kalır. Yuvar üzerinde, kürenin bütün noktalarında duran bir fonksiyon var mıdır? Ve başka hangi kümelerin her sınır noktasının $f_p$ gibi bir fonksiyonu vardır?

## Böyle bir fonksiyonu olmayan kümeler

@eq:dhol-pole içindeki karmaşık hiperdüzlem $\Omega$'nın dışında kalmalıdır, çünkü kutuplar dışarıda kalmalıdır. İçi boş bir küme için bu daha zordur. $\mathbb{C}^2$'de $\frac12 < \lvert z \rvert < 1$ kabuğunu ve iç kürenin bir $p$ noktasını alın. $p$'den geçen her karmaşık doğru kabukla kesişir. Demek ki $\frac{1}{1 - \langle z, q \rangle}$ biçiminde, hem $p$'de kutbu olan hem de kabuk üzerinde holomorf olan hiçbir fonksiyon yoktur. @cor:hart-isolated daha fazlasını söyler: kabuk üzerindeki her fonksiyon yuvara genişler. $p$'de hiçbir formül yardım edemez.

İkinci örnek
$$ H = \{ (z, w) \in \Delta^2 : \lvert z \rvert < a \text{ veya } \lvert w \rvert > b \} , \qquad 0 < a, b < 1 , $$ {#eq:dhol-figure}
Hartogs şeklidir. @thm:hart-figure gereğince bütün fonksiyonları $\Delta^2$'ye genişler.

Bu iki küme aynı biçimde başarısız olur. Bütün fonksiyonlar birlikte ve aynı daha büyük kümeye genişler. Üçüncü bir tür küme düşünebiliriz: her fonksiyon tek başına bir yere genişler, ama bu yer fonksiyona bağlıdır. Bu bölümün ana teoremi bunun olmadığını söyler. Ya bir fonksiyon sınırın tamamında durur ya da bütün fonksiyonlar bir sınır noktasının yakınında birlikte genişler.

## Ne aramalı

$\Omega$ için bir test, $\Omega$ üzerindeki bütün fonksiyonlara ihtiyaç duymamalı, bütün sınır noktalarına da ihtiyaç duymamalıdır. @cor:hart-isolated sonucunun ispatı bir ipucu verir. Orada $f$'nin bir çember üzerindeki değerleri içerideki değerleri belirler. Özel olarak, maksimum ilkesi gereğince,
$$ \lvert f(z, w) \rvert \le \max_{\lvert \zeta \rvert = c} \lvert f(z, \zeta) \rvert , \qquad \lvert w \rvert < c , $$
eşitsizliği genişletilmiş $f$ fonksiyonu için geçerlidir. Çember $\Omega$'nın içinde, sınırdan uzaktadır. Çemberin içindeki $(z, w)$ noktaları ise sınıra yaklaşabilir ya da $\Omega$'dan çıkabilir. Kompakt bir küme, fonksiyonları kompakt olmayan bir küme üzerinde denetler. Bu daha büyük kümeye örtü deriz. Kısım 3.3 onu tanımlar, Kısım 3.4 fonksiyonları ondan genişletir ve Kısım 3.5 başka hiçbir şeyin ters gidemeyeceğini ispatlar.

::: check chk:dhol-opening
1. $\Delta^2$ bidiski üzerinde, $(1, \frac12)$ sınır noktasının yakınında sınırlı olmayan bir fonksiyon ve $(i, -1)$ sınır noktası için bir fonksiyon verin.
2. $p = (1, 0)$ noktasından geçen hangi karmaşık doğruların $B_2$ açık yuvarıyla kesişimi boştur?
3. @eq:dhol-gap içindeki $h$ ile $h(z) + h(w)$ fonksiyonu $\Delta^2$ üzerinde holomorftur. $(1, 0)$ yakınında sınırlı mıdır?
:::
