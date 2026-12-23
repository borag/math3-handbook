---
title: "Dönüşün zamanı"
source: content/N16-ergodic-theory/02-recurrence/03-prc-return.md
source_hash: "411f415c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $(X, \mathcal{B}, \mu, T)$ bir sistemdir ve $\mu(A) > 0$'dır.

## Dönüş zamanları ve indüklenmiş dönüşüm

::: definition def:prc-return-time (Dönüş zamanı ve indüklenmiş dönüşüm)
$X$ üzerindeki $r_A(x) = \min \{ n \ge 1 : T^n x \in A \}$ fonksiyonuna, böyle bir $n$ yoksa $r_A(x) = \infty$ olmak üzere, $A$ için **kümeye dönüş zamanı** (return time to a set) denir. $\mu_A(E) = \mu(A \cap E) / \mu(A)$ olsun; bu, $A$ üzerinde bir olasılık ölçüsüdür. $A$'nın $r_A(x) < \infty$ olan $x$ noktaları için $T_A x = T^{r_A(x)} x$ dönüşümüne, $T$'nin $A$ üzerindeki **indüklenmiş dönüşüm**ü (induced transformation) denir.
:::

$\{r_A \le n\}$ kümesi $T^{-1}A \cup \dots \cup T^{-n}A$'dır, dolayısıyla $r_A$ ölçülebilirdir. @thm:prc-poincare gereğince $A$'nın sonsuz kez geri dönen noktaları $A$'da tam ölçülüdür ve $T_A$ bu kümeyi kendi içine götürür.

$T_A$, $\mu_A$ ölçüsünü korur mu? $T$ tersinirse $A$'nın $\{r_A = n\}$ parçalarının $T^n$ altındaki görüntüleri ayrıktır ve $A$'yı sıfır ölçülü bir küme farkıyla doldurur. Ters dönüşüm yoksa görüntüler örtüşebilir. Bu yüzden noktaları $A$'ya girmeden *önce* sayarız. $n \ge 0$ ve $C \subseteq A$ için şunları tanımlayın:
$$ E_n(C) = \{ x : T^n x \in C , \; T^j x \notin A \text{, şu değerler için: } 0 \le j < n \} , \qquad E_n = E_n(A) . $$ {#eq:prc-entry-sets}
Demek ki $E_n$, $0$ anı da sayılmak üzere, $A$'ya ilk kez $n$ anında giren noktaların kümesidir. $E_0 = A, E_1, E_2, \dots$ kümeleri ikişer ikişer ayrıktır ve $E_0(C) = C$'dir.

::: lemma lem:prc-entry (Girişten bir adım önce)
$n \ge 0$ ve $C \subseteq A$ için $T^{-1}E_n(C)$ kümesi, $E_{n+1}(C)$ ile $\{ x \in A : r_A(x) = n + 1, \; T_A x \in C \}$'nin ayrık birleşimidir. Buradan
$$ \mu(E_n(C)) = \mu(E_{n+1}(C)) + \mu( \{ x \in A : r_A(x) = n + 1, \; T_A x \in C \} ) . $$ {#eq:prc-entry}
:::

::: proof
$Tx$ noktası, ancak ve ancak $T^{n+1} x \in C$ ise ve $1 \le j \le n$ için $T^j x \notin A$ ise $E_n(C)$'dedir. $x \notin A$ ise bu, $x \in E_{n+1}(C)$ olduğunu söyler. $x \in A$ ise $x$'in $A$'ya ilk kez $n + 1$ anında ve $C$'nin bir noktasında geri döndüğünü söyler. $T$, $\mu$'yü koruduğundan eşitlik, $\mu(X) = \infty$ olsa bile, bundan çıkar.
:::

::: proposition prop:prc-induced (İndüklenmiş dönüşüm ölçüyü korur)
$(X, \mathcal{B}, \mu, T)$ bir sistem ve $\mu(A) > 0$ olsun. O zaman her $C \subseteq A$ için $\mu_A(T_A^{-1} C) = \mu_A(C)$'dir.
:::

::: proof
@eq:prc-entry eşitliğini $n = 0, 1, \dots, N - 1$ için toplayın. Bu şunu verir:
$$ \mu(C) = \mu(E_N(C)) + \mu( \{ x \in A : r_A(x) \le N, \; T_A x \in C \} ) . $$ {#eq:prc-entry-sum}
$E_N$ kümeleri ölçüsü $1$ olan bir uzayda ayrıktır, dolayısıyla $\mu(E_N(C)) \le \mu(E_N) \to 0$'dır. Ölçünün sürekliliği gereğince son terim $\mu(T_A^{-1}C)$'ye yakınsar.
:::

## Kac teoremi

::: theorem thm:prc-kac (Kac)
$(X, \mathcal{B}, \mu, T)$ bir sistem ve $\mu(A) > 0$ olsun. O zaman
$$ \int_A r_A \, d\mu = \mu\Big( \bigcup_{n \ge 0} T^{-n}A \Big) , $$ {#eq:prc-kac}
yani integral, $A$'ya herhangi bir anda giren noktaların kümesinin ölçüsüdür. Sistem ergodikse integral $1$'dir ve $r_A$'nın $\mu_A$ ölçüsüne göre ortalaması $1/\mu(A)$'dır.
:::

Buna **Kac dönüş zamanı teoremi** (Kac's return time theorem) denir. Tersinir bir $T$ için bunun bir resmi vardır. Her $x \in A$'nın üzerine $r_A(x)$ katlı bir sütun koyun; katlarda $x, Tx, \dots, T^{r_A(x) - 1}x$ noktaları bulunsun (@fig:prc-kac). Sıfır ölçülü bir küme farkıyla sütunlar, $A$'ya herhangi bir anda giren her noktayı tam olarak bir kez içerir.

::: figure fig:prc-kac {fig=n16-prc-kac width=0.85}
$\frac{\sqrt5 - 1}{2}$ kadar dönme için $A = [0, 0.1)$ üzerindeki sütunlar. Dönüşüm her adımda bir kat yukarı, en üst kattan ise $A$'ya geri gider. Bütün katların alanlarının toplamı $1$'dir.
:::

::: proof
@eq:prc-entry içinde $C = A$ alın ve $n = m, m + 1, \dots$ için eşitlikleri toplayın. $\mu(E_N) \to 0$ olduğundan ve $A$'nın hemen hemen her noktası geri döndüğünden
$$ \mu(E_m) = \sum_{n \ge m} \mu( A \cap \{r_A = n + 1\} ) = \mu( A \cap \{r_A > m\} ) , \qquad m \ge 0 . $$ {#eq:prc-kac-tail}
Sol tarafların $m \ge 0$ üzerinden toplamı, $\bigcup_m E_m = \bigcup_m T^{-m}A$'nın ölçüsüdür. $A$ üzerinde $r_A = \sum_{m \ge 0} 1_{\{r_A > m\}}$'dir, dolayısıyla sağ tarafların toplamı $\int_A r_A \, d\mu$'dür (@prop:mct-series). Ergodik bir sistemde @thm:mps-ergodic-forms gereğince birleşimin ölçüsü $1$'dir.
:::

## İki örnek

::: example ex:prc-golden (Altın dönme)
$\alpha = \frac{\sqrt5 - 1}{2} = 0.6180\dots$, $Tx = x + \alpha \bmod 1$ ve $A = [0, 0.1)$ olsun. $\alpha, 2\alpha, \dots, 13\alpha$ sayılarından yalnızca $5\alpha = 3 + 0.0902$, $8\alpha = 5 - 0.0557$ ve $13\alpha = 8 + 0.0344$ bir tam sayıya $0.1$'den yakındır. Demek ki $x < 0.0098$ için $r_A = 5$, $x \ge 0.0557$ için $r_A = 8$ ve $x + 0.0344 < 0.1$ olan aradaki bölgede $r_A = 13$'tür. Bu parçaların $A$ içindeki oranları $0.0983$, $0.4427$ ve $0.4590$'dır. Ortalama, yuvarlama farkıyla, $5 \cdot 0.0983 + 8 \cdot 0.4427 + 13 \cdot 0.4590 = 10 = 1 / m(A)$'dır. Bu, Kac teoremidir, çünkü dönme ergodiktir (@thm:mps-rotation). $T_A$ dönüşümü üç aralığı ters sıraya koyar (@fig:prc-golden).
:::

::: figure fig:prc-golden {fig=n16-prc-golden width=0.9}
Altın dönmenin $A = [0, 0.1)$ üzerindeki indüklenmiş dönüşümü. Üst şerit: $A$'nın, dönüş zamanları $5$, $13$ ve $8$ olan parçaları. Alt şerit: bunların $T_A$ altındaki görüntüleri.
:::

::: example ex:prc-coin (Para atışlarında iki kelime)
$T$, hilesiz para atışlarının dizileri üzerindeki kaydırma ve $A$, üç harfli bir kelimenin silindiri olsun. Sistem ergodiktir (@prop:mps-bernoulli-ergodic) ve $\mu(A) = \frac18$'dir. Demek ki $000$ kelimesinden sonra bir sonraki $000$'ı ortalama $8$ atış bekleriz, $001$'den sonra da bir sonraki $001$'i ortalama $8$ atış.

Hiç atış yapılmamışken başlarsak kelime tamamlanana kadar ortalama kaç atış geçer? Bu ortalama sonludur, çünkü her üç atışlık blok $\frac18$ olasılıkla bu kelimedir. $000$ için $e_j$, son $j$ atış $0$ iken daha yapılacak atışların ortalama sayısı olsun. O zaman $e_0 = 1 + \frac12 e_1 + \frac12 e_0$, $e_1 = 1 + \frac12 e_2 + \frac12 e_0$ ve $e_2 = 1 + \frac12 e_0$'dır, dolayısıyla $e_0 = 14$'tür. $001$ için art arda üçüncü bir sıfır hiçbir şey kaybettirmez, dolayısıyla son denklem $e_2 = 1 + \frac12 e_2$ olur ve $e_0 = 8$'dir.
:::

$14$ ile $8$ neden farklıdır? $000$ kelimeleri gruplar hâlinde gelir: bir sonraki atış $\frac12$ olasılıkla bir $000$ daha tamamlar ve bunu dengelemek için öteki bekleyişler uzundur. Rastgele bir andaki bir başlangıç büyük olasılıkla uzun bir boşluktadır. @exr:prc-waiting bunu kesinleştirir: $r_A$'nın $X$ üzerindeki ortalaması $\frac12 \int_A r_A (r_A + 1) \, d\mu$'dür.

Kac teoremi dönüş zamanının dağılımını vermez. $000$ için $1, 2, \dots, 8$ dönüş zamanlarının olasılıkları şunlardır:
$$ \tfrac12, \; 0, \; 0, \; \tfrac{1}{16}, \; \tfrac{1}{32}, \; \tfrac{1}{32}, \; \tfrac{1}{32}, \; \tfrac{7}{256} , $$ {#eq:prc-law}
bunları @alg:prc-returns hesaplar (@fig:prc-geometric).

::: figure fig:prc-geometric {fig=n16-prc-geometric width=1.0}
$000$ kelimesine $r$ dönüş zamanının dağılımı. (a) Olasılıklar ve ortalaması $8$ olan üstel dağılımın $\frac18 e^{-t/8}$ yoğunluğu (kesikli). (b) $P(r > n)$ kuyruğu ve $e^{-t/8}$ (kesikli).
:::

::: pitfall pit:prc-kac (Hangi ortalama?)
$1/\mu(A)$ ortalaması $A$'nın noktaları üzerinden alınır. $X$'in rastgele bir noktasından ortalama bekleme süresi değildir. Ayrıca hemen hemen her noktanın $A$'ya girmesini gerektirir. Birim dönüşüm için $A$ üzerinde $r_A = 1$'dir.
:::

Şimdi gaza dönelim. $100$ molekülün her birinin, ötekilerden bağımsız olarak, $\frac12$ olasılıkla sol yarıda olduğunu varsayın. Hepsinin solda olduğu $A$ kümesinin ölçüsü $2^{-100}$'dür. Sistem ergodikse ortalama dönüş zamanı $2^{100} = 1.27 \cdot 10^{30}$ adımdır. Her saniyede bir adımla bu, $4 \cdot 10^{22}$ yıldır.

::: check chk:prc-return
1. $T$, $\frac14$ kadar dönme ve $A = [0, \frac18)$ olsun. $A$ üzerinde $r_A$'yı, @eq:prc-kac içindeki integrali ve $A$'ya herhangi bir anda giren noktaların kümesini bulun.
2. $00$ ve $01$ kelimelerinden hangisinin, hiç atış yapılmamışken başlandığında, ortalama bekleme süresi daha büyüktür? Hangisinin ortalama dönüş zamanı daha büyüktür?
3. Sistem ergodik olsun ve $A$ üzerinde $r_A \le 1/\mu(A)$ olsun. $r_A$'nın $A$ üzerinde hemen her yerde sabit olduğunu gösterin.
:::
