---
title: "Alt harmonik fonksiyonlar"
source: content/G6-riemann-surfaces/09-uniformization/02-unfm-subharmonic.md
source_hash: "b7dc8b4d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek gerçek değişkenli sürekli bir fonksiyon, grafiği her kirişinin altında kalıyorsa dışbükeydir. Kirişler, $u'' = 0$'ın çözümlerinin grafikleridir. İki boyutta doğrusal fonksiyonların yerini harmonik fonksiyonlar, aralıkların yerini diskler alır.

## Tanım

$X$ bir Riemann yüzeyi olsun. $X$'teki bir *kapalı koordinat diski*, $B$'nin bir komşuluğunda tanımlı bir $z$ haritasının kapalı bir $\{ |z| \leq \rho \}$ diski üzerine gönderdiği bir $B$ kümesidir. $\{ |z| < \rho \}$ için $\operatorname{int} B$, $\{ |z| = \rho \}$ çemberi için $\partial B$ yazarız. $u$, $\partial B$ üzerinde sürekli bir gerçek fonksiyon olsun. @thm:harm-dirichlet-disc gereğince $B$ üzerinde, $\operatorname{int} B$'de harmonik olan ve $\partial B$ üzerinde $u$'ya eşit olan yalnız bir sürekli fonksiyon vardır. Ona $u_B$ deriz. Merkezde
$$ u_B(0) = \frac{1}{2 \pi} \int_0^{2 \pi} u(\rho e^{it}) \, dt , $$ {#eq:unfm-mean}
olur; burada $u(\rho e^{it})$, $z = \rho e^{it}$ olan noktadaki değerdir.

::: definition def:unfm-subharmonic (Riemann yüzeyi üzerinde alt harmonik fonksiyon)
$W \subseteq X$ açık olsun. Her $B \subset W$ kapalı koordinat diski için $B$ üzerinde $u \leq u_B$ olan sürekli bir $u \colon W \to \mathbb{R}$ fonksiyonuna **Riemann yüzeyi üzerinde alt harmonik fonksiyon** (subharmonic function on a Riemann surface) denir.
:::

::: lean def:unfm-subharmonic
:::

Harmonik bir $u$ fonksiyonu $u_B = u$'yu sağlar, dolayısıyla alt harmoniktir; bir $u$ fonksiyonu da ancak ve ancak $u$ ve $-u$ alt harmonik ise harmoniktir. Tanım belirli bir haritadan söz etmez. Bir sonraki sonuç, onu test etmek için her noktada tek bir haritanın yettiğini gösterir.

::: proposition prop:unfm-maximum (Yerel test ve maksimum ilkesi) {lean="none: the proof compares the function with Poisson integrals on each disc by a maximum principle, a long argument that is not in Mathlib"}
$u$, bir $W \subseteq X$ açık kümesi üzerinde sürekli bir gerçek fonksiyon olsun. Her $p \in W$ için $z(p) = 0$ olan öyle bir $z$ haritası bulunsun ki bütün küçük $\rho > 0$'lar için şu sağlansın:
$$ u(p) \leq \frac{1}{2 \pi} \int_0^{2 \pi} u(\rho e^{it}) \, dt . $$ {#eq:unfm-local-test}

1. $W$ bağlantılıysa ve $u$'nun $W$ üzerinde bir maksimumu varsa $u$ sabittir.
2. $u$ fonksiyonu alt harmoniktir. Tersine, $W$ üzerindeki her alt harmonik fonksiyon @eq:unfm-local-test eşitsizliğini sağlar.
3. $W$'nin kapanışı kompakt ve $W \neq X$ olsun; $h$, $W$ üzerinde harmonik olsun. Her $y \in \partial W$ için $\limsup_{x \to y} (u(x) - h(x)) \leq 0$ ise $W$ üzerinde $u \leq h$'dir.
:::

::: proof
1. $m$ maksimum olsun. $\{ u = m \}$ kümesi $W$'de kapalıdır. $p$ bu kümenin bir noktası olsun. @eq:unfm-local-test eşitsizliğinde sağ taraf en çok $m$'dir ve çemberin bir yerinde $u < m$ ise $m$'den küçüktür. Demek ki $p$'nin çevresindeki bütün küçük çemberler üzerinde $u = m$'dir ve $\{ u = m \}$ açıktır. $W$ bağlantılı olduğundan $W$ üzerinde $u = m$'dir.
2. $B \subset W$ kapalı bir koordinat diski ve $B$ üzerinde $v = u - u_B$ olsun. $u_B$ harmonik fonksiyonunun her haritada ortalama değer özelliği vardır (@thm:harm-mean-value). Demek ki $v$, $\operatorname{int} B$ üzerinde @eq:unfm-local-test eşitsizliğini sağlar ve $\partial B$ üzerinde $v = 0$'dır. $v$'nin $B$ üzerinde bir $m > 0$ maksimumu olduğunu varsayalım. Bu maksimuma $\operatorname{int} B$'de ulaşılır, dolayısıyla madde 1 gereğince $\operatorname{int} B$ üzerinde $v = m$'dir. Süreklilik gereğince $\partial B$ üzerinde $v = m$ olur; bu bir çelişkidir. Demek ki $u \leq u_B$'dir. Karşıt iddia @eq:unfm-mean eşitliğidir.
3. $v = u - h$ olsun ve $m = \sup_W v > 0$ olduğunu varsayalım. $v(x_n) \to m$ olan $x_n \in W$ alın. $W$'nin kapanışı kompakttır, dolayısıyla $x_n \to x$ olduğunu varsayabiliriz. Varsayım gereğince $x \notin \partial W$'dir, dolayısıyla $x \in W$'dir ve $m = v(x)$ bir maksimumdur. Madde 1 gereğince $W$'nin $x$'i içeren $W'$ bileşeni üzerinde $v = m$'dir. $X$ bağlantılı ve $W' \neq X$ olduğundan bir $y \in \partial W'$ noktası vardır ve $y \in \partial W$'dir. $y$'de varsayım bozulur.
:::

Madde 3'e *karşılaştırma ilkesi* deriz. Harmonik bir $u$ için madde 1'i $-u$'ya uygulayabiliriz, dolayısıyla bağlantılı bir $W$ üzerinde minimumu olan bir harmonik fonksiyon sabittir.

Kompakt bir yüzey üzerinde her sürekli fonksiyonun bir maksimumu vardır, dolayısıyla böyle bir yüzey üzerindeki her alt harmonik fonksiyon sabittir.

## Eskilerden yeni alt harmonik fonksiyonlar

::: proposition prop:unfm-max-subharmonic (Maksimumlar ve toplamlar)
$u$ ve $v$, $W$ üzerinde alt harmonik, $h$, $W$ üzerinde harmonik ve $c \geq 0$ olsun. O zaman $\max(u, v)$, $u + v$, $c u$ ve $u + h$, $W$ üzerinde alt harmoniktir.
:::

::: proof
Yerel testi kullanırız. $p \in W$ olsun ve diyelim ki $\max(u, v)(p) = u(p)$ olsun. O zaman $u(p)$, en çok $u$'nun küçük bir çember üzerindeki ortalaması kadardır; bu ortalama da en çok $\max(u, v)$'nin ortalaması kadardır. Öteki durumlar ortalamanın doğrusallığından çıkar.
:::

::: lean prop:unfm-max-subharmonic
:::

Demek ki $\max(x, -x) = |x|$, $\mathbb{C}$ üzerinde alt harmoniktir; $\max(0, \log(R/|z|))$ da $\mathbb{C} \setminus \{ 0 \}$ üzerinde öyledir. İki alt harmonik fonksiyonun minimumu alt harmonik olmayabilir: $\min(x, -x) = - |x|$'in $0$'daki değeri $0$'dır ve $0$'ın çevresindeki her çember üzerindeki ortalaması negatiftir.

::: proposition prop:unfm-poisson-modification (Poisson modifikasyonu) {lean="none: the proof needs that the Poisson integral of continuous boundary values is harmonic and continuous up to the circle, which Mathlib does not have"}
$u$, $W$ üzerinde alt harmonik ve $B \subset W$ kapalı bir koordinat diski olsun. $u_B$'yi, $B$'nin dışında $u_B = u$ alarak $W$'ye genişletin. O zaman $u_B$, $W$ üzerinde alt harmonik, $\operatorname{int} B$ üzerinde harmoniktir ve $u_B \geq u$'dur. $v$ de $W$ üzerinde alt harmonikse ve $u \leq v$ ise $u_B \leq v_B$'dir.
:::

::: proof
İki tanım $\partial B$ üzerinde uyuştuğundan $u_B$ fonksiyonu süreklidir. @def:unfm-subharmonic gereğince $u \leq u_B$'dir. $\operatorname{int} B$'nin bir noktasında $u_B$ için @eq:unfm-local-test eşitlikle sağlanır. Bir $p \in W \setminus \operatorname{int} B$ noktasında $u_B(p) = u(p)$, en çok $u$'nun küçük bir çember üzerindeki ortalaması, dolayısıyla en çok $u_B$'nin ortalaması kadardır. Demek ki @prop:unfm-maximum gereğince $u_B$ alt harmoniktir. $u_B - v_B$ fonksiyonu $\operatorname{int} B$ üzerinde harmoniktir ve $\partial B$ üzerinde en çok $0$'dır. Karşılaştırma ilkesi gereğince $B$ üzerinde en çok $0$'dır.
:::

$u_B$ fonksiyonuna $u$'nun $B$'deki *Poisson modifikasyonu* denir. @fig:unfm-poisson onu $u = |x|$ ve birim disk için gösterir.

::: figure fig:unfm-poisson {fig=g6-unfm-poisson width=0.95}
$u = |x|$'in $B = \{ |z| \leq 1 \}$ diskindeki Poisson modifikasyonu. (a) Gerçek eksen üzerindeki değerler: $u$, $B$'nin içinde kesikli çizilmiştir, $u_B$ ise düz çizgili eğridir. (b) $u_B$'nin seviye eğrileri. $B$'nin dışında bunlar $u$'nun düşey doğrularıdır.
:::

::: example ex:unfm-abs-x ($|x|$'in modifikasyonu)
Birim çember üzerinde $|x| = |\cos \theta|$'dır. Bu fonksiyonun Fourier serisi $\frac{2}{\pi} + \frac{4}{\pi} \sum_{k \geq 1} \frac{(-1)^{k + 1}}{4 k^2 - 1} \cos 2 k \theta$'dır. Demek ki
$$ u_B(r e^{i \theta}) = \frac{2}{\pi} + \frac{4}{\pi} \sum_{k \geq 1} \frac{(-1)^{k + 1}}{4 k^2 - 1} \, r^{2k} \cos 2 k \theta . $$
Merkezde $u = 0$ ve $u_B = \frac{2}{\pi} \approx 0.637$'dir. Modifikasyon, $|x|$'in $B$ içindeki kırığını gidermiş ve çember üzerinde yeni bir kırık oluşturmuştur.
:::

::: check chk:unfm-subharmonic
1. $u = |z|^2$'nin $\mathbb{C}$ üzerinde alt harmonik olduğunu gösterin ve $B = \{ |z| \leq \rho \}$ için $u_B$'yi bulun.
2. $f$, $X$ üzerinde holomorf olsun. $|f|$'nin alt harmonik olduğunu gösterin.
3. @prop:unfm-maximum önermesinin 3. maddesinin ispatı, $W \neq X$ olmasını nerede kullanır?
:::
