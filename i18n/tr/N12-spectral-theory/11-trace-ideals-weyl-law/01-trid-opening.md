---
title: "Bir davulun alanını duymak"
source: content/N12-spectral-theory/11-trace-ideals-weyl-law/01-trid-opening.md
source_hash: "2490d4cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$Q = (0, \pi)^2$ karesinin Dirichlet özdeğerleri, $j, k \ge 1$ olan $j^2 + k^2$ sayılarıdır (@ex:qfrm-box). Bunlardan $\lambda$'nın altında olanları saymak, bir çeyrek diskteki kafes noktalarını saymaktır ve bu sayının kapalı bir formülü yoktur. Yumuşatılmış bir sayının ise vardır.

::: example ex:trid-square-trace (Karenin ısı izi)
$0 < t \le 1$ için şu geçerlidir:
$$ \sum_{j, k \ge 1} e^{-t(j^2 + k^2)} = \frac{\pi}{4t} - \frac12 \sqrt{\frac{\pi}{t}} + \frac14 + r(t) , \qquad 0 < r(t) \le \frac{2\pi}{t} \, e^{-\pi^2/t} . $$ {#eq:trid-square-trace}
Toplam, $S(t) = \sum_{j \ge 1} e^{-tj^2}$ olmak üzere $S(t)^2$'dir. @thm:psum-theta teoreminin gösterimiyle $2S(t) + 1 = \vartheta(t/\pi) = \sqrt{\pi/t} \, \vartheta(\pi/t)$'dir, dolayısıyla $a = \frac12 \sqrt{\pi/t} - \frac12$ ve $\delta = \sqrt{\pi/t} \sum_{m \ge 1} e^{-\pi^2 m^2/t}$ olmak üzere $S(t) = a + \delta$ olur. O zaman $a^2$ üç terimi verir ve $r = \delta (2a + \delta)$'dır. $t \le 1$ için $\delta$'daki toplam en çok $1.01 \, e^{-\pi^2/t}$'dir ve bu, sınırı verir.
:::

Karenin alanı $|Q| = \pi^2$, çevresi $|\partial Q| = 4\pi$'dir. Demek ki birinci terim $|Q| / (4\pi t)$, ikincisi $-|\partial Q| / (8\sqrt{\pi t})$'dir ve $\frac14$ sabiti dört köşeden gelir (@exr:trid-polygon). Demek ki özdeğerler alanı ve çevreyi belirler. Kac 1966'da, Dirichlet özdeğerlerinin bir düzlem bölgesinin ne kadarını belirlediğini sordu [@kac1966]. Gordon, Webb ve Wolpert 1992'de aynı özdeğerlere sahip iki farklı çokgen buldu [@gordonwebbwolpert1992].

$|U| < \infty$ olan genel bir $U$ açık kümesi için formül yoktur, ama birinci terim ayakta kalır (@sec:trid-heat-trace) ve bu, Weyl yasası için yeterlidir (@sec:trid-weyl). Kısım 2-4 iz ideallerini kurar, Kısım 5 ise onları bağlı durumları saymak için kullanır.

::: check chk:trid-opening
1. @eq:trid-square-trace içindeki üç terimin değerini $t = 0.1$'de bulun.
2. Kenarı $a$ olan karenin özdeğerleri $(\pi/a)^2 (j^2 + k^2)$'dir. Üç terimini bulun ve sabitin $a$'ya bağlı olmadığını kontrol edin.
:::
