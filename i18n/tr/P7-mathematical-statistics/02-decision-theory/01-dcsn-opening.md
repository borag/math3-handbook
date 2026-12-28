---
title: Bir oranın iki kestirimi
source: content/P7-mathematical-statistics/02-decision-theory/01-dcsn-opening.md
source_hash: "59661fb6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X$, tura olasılığı $p$ olan bir madenî paranın $n = 10$ atışındaki tura sayısı olsun. $X/10$'un ortalaması $p$'dir ve hata kareler ortalaması, varyansı olan $\frac{p(1 - p)}{10}$'dur. Bu, $p = 0$ ve $p = 1$ için $0$, $p = \frac12$ için $0.025$'tir.

İkinci kestirim için verilere $\frac12 \sqrt{10} = 1.58$ tura ve aynı sayıda yazı ekleyin; bu, $(X + \frac12 \sqrt{10})/(10 + \sqrt{10})$ verir. Yedi turadan sonra birinci kestirim $0.7$, ikincisi $0.652$'dir. İkinci kestirim yanlıdır. Yanlılığın karesi ile varyansın toplamı şudur:
$$ \frac{10 \, p(1 - p) + 10 \, (\frac12 - p)^2}{(10 + \sqrt{10})^2} = \frac{10 \cdot \frac14}{(10 + \sqrt{10})^2} = 0.01443 , $$ {#eq:dcsn-ten-tosses}
çünkü $p(1 - p) + (\frac12 - p)^2 = \frac14$'tür. Hata $p$'ye bağlı değildir. $\frac12 \sqrt{10}$ sayısı bunun için seçilmiştir.

Birinci kestirimin hatası $p < 0.1749$ ve $p > 0.8251$ için, ikincininki bu değerler arasında daha küçüktür. Seçim, deneyden önce $p$ hakkında ne bildiğimize ve neden çekindiğimize bağlıdır.

## Seçmenin üç yolu

1. Her $p$ için başka bir kestirime yenilen kestirimleri atın. $\frac{X + 1}{10}$ kestirimi bunlardan biridir: hatası, $\frac{X}{10}$'un hatası artı $0.01$'dir.
2. Hatanın ağırlıklı ortalamasını alın. $[0, 1]$ üzerinde eşit ağırlıklar için $p(1 - p)/10$'un ortalaması $\frac{1}{60} = 0.0167$'dir ve ikinci kestirimin ortalaması daha küçüktür.
3. En büyük hataya bakın. En büyük hatalar $0.025$ ve $0.01443$'tür. @sec:dcsn-minimax kısmında, hiçbir kestirimin en büyük hatasının $0.01443$'ün altında olmadığını ve başka hiçbir kestirimin bu değere ulaşmadığını ispatlayacağız.

## On ortalamayla bir sürpriz

On laboratuvar, birbiriyle hiçbir ilgisi olmayan on $\theta_1, \ldots, \theta_{10}$ niceliğini ölçüyor. Her biri $N(\theta_i, 1)$ dağılımlı bir $X_i$ değeri elde ediyor ve değerler bağımsız. $\theta_i$'nin kestirimi olarak $X_i$'yi alın. $\sum_i (X_i - \theta_i)^2$ toplam kare hatasının ortalaması $10$'dur.

Şimdi on değerin hepsini, onların tümünden yapılan $1 - \frac{8}{X_1^2 + \cdots + X_{10}^2}$ çarpanıyla çarpın. Bu on sayının toplam kare hatasının ortalaması, $\theta_1, \ldots, \theta_{10}$'un bütün değerleri için $10$'dan küçüktür. Bütün $\theta_i$'ler $0$ ise $2$'dir. $\sum_i \theta_i^2 = 20$ ise $7.59$'dur. Bunu @sec:dcsn-stein kısmında ispatlayacağız. Tek bir laboratuvar için yeni kestirim $X_i$'den daha kötü olabilir.

::: check chk:dcsn-opening
1. On atış için $(X + 1)/12$ kestiriminin $p = \frac12$ ve $p = 0$ noktalarındaki hata kareler ortalamasını hesaplayın.
2. 1\. yolda sabit $\frac12$ kestirimini neden atamayız?
3. $n = 100$ atış için ikinci kestirim $(X + 5)/110$'dur. Hata kareler ortalaması nedir?
:::
