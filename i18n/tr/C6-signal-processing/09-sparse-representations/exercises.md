---
title: "Alıştırmalar"
source: content/C6-signal-processing/09-sparse-representations/exercises.md
source_hash: "b79fb517"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:sprs-two-entries {level=1}
$x = (5, -1, 0, 3, 2)$'nin, sıfırdan farklı iki elemanı olan en iyi yaklaşımını ve hatasını bulun. Hatayı @thm:sprs-stechkin teoreminin sınırıyla karşılaştırın.
:::

::: exercise exr:sprs-soft {level=1}
$c = (3, -0.5, -2, 1.2)$'ye $1$ düzeyinde yumuşak eşikleme uygulayın. $\frac12 \lVert u - c \rVert^2 + \lVert u \rVert_1$, $u = c$'den sonuca giderken ne kadar düşer?
:::

::: exercise exr:sprs-three-vectors {level=1}
Düzlemde üç birim vektörün herhangi ikisi arasındaki açı $120$ derecedir. Bu üç vektörün karşılıklı eşevreliliğini ve sparkını bulun. Eşevreliliği @eq:sprs-welch ile, sparkı @thm:sprs-uniqueness teoreminin 3. maddesiyle karşılaştırın.
:::

::: exercise exr:sprs-equality {level=2}
$x$'in $2k$ elemanının büyüklüğü aynı $a > 0$ sayısı, öteki bütün elemanları $0$ olsun. @eq:sprs-stechkin bağıntısının bu $k$ için bir eşitlik olduğunu gösterin. Başka hangi $x$'ler için bir eşitliktir?
:::

::: exercise exr:sprs-vandermonde {level=2}
$t_1, \dots, t_N$, $N > 3$ ile, birbirinden farklı gerçek sayılar ve $A$, sütunları $(1, t_j, t_j^2)$ olan matris olsun. $\operatorname{spark}(A)$'yı bulun. $m$ elemanlı sütunlara genelleştirin.
:::

::: exercise exr:sprs-sum {level=2}
@thm:sprs-uncertainty teoreminin ispatını tamamlayın: $pq \ge \frac1{\mu^2}$'den $p + q \ge \frac2\mu$ sonucunu çıkarın. İki eşitsizliğin ikisi de ne zaman eşitliktir?
:::

::: exercise exr:sprs-two-steps {level=2}
$A$'nın sütunları $(1,0,0)$, $(0,1,0)$, $(0,0,1)$ ve $\frac13(2,1,2)$ olsun ve $y = (2, 1, 4)$ olsun. Dik eşleme takibinin iki adımını elle yapın. Artıklar nelerdir?
:::

::: exercise exr:sprs-lp {level=2}
@eq:sprs-lp problemini @def:lpsx-standard-form tanımının standart biçiminde yazın. Her $(u, v)$ çözümü için $x = u - v$'nin taban takibinin bir çözümü olduğunu ve taban takibinin her çözümünün böyle bir çözümden geldiğini gösterin. Sıfırdan farklı en çok $m$ elemanı olan bir çözüm neden vardır?
:::

::: exercise exr:sprs-risk-limit {level=2}
$w$ standart normal bir değişken olmak üzere $R(\theta) = \mathbb{E}(S_\lambda(\theta + w) - \theta)^2$ olsun. $\theta \to \infty$ iken $R(\theta) \to 1 + \lambda^2$ olduğunu gösterin. Bu, @eq:sprs-risk-large sınırı hakkında ne söyler?
:::

::: exercise exr:sprs-symmetry {level=2}
$(D, X)$, @eq:sprs-learning probleminin, elemanları gerçek olan bir çözümü olsun ve $D$'nin sütunlarından hiçbir ikisi eşit ya da birbirinin ters işaretlisi olmasın. En az $2^N N!$ çözüm olduğunu gösterin. $N = 8$ için bu kaç çözümdür?
:::

::: exercise exr:sprs-welch {level=3}
@prop:sprs-welch önermesini orada verilen planla ispatlayın. Eşitliğin, ancak ve ancak $i \ne j$ olan bütün $|\langle a_i, a_j \rangle|$ çarpımları eşitse ve $AA^* = \frac Nm I$ ise geçerli olduğunu gösterin.
:::

::: exercise exr:sprs-largest-noise {level=3}
$w$ standart normal bir değişken ve $t > 0$ olsun. $s \ge t$ için yoğunluğu, yoğunluğun $\frac st$ katıyla karşılaştırarak $\mathbb{P}(w > t) \le \frac{1}{t\sqrt{2\pi}} e^{-t^2/2}$ olduğunu gösterin. Sonra @prop:sprs-largest-noise önermesini ispatlayın.
:::

::: exercise exr:sprs-certificate {level=3}
@prop:sprs-dual-certificate önermesini ispatlayın. Sonra, bir $j \notin S$ için $|\langle a_j, \nu \rangle| = 1$ olduğu ve taban takibinin birden çok çözümünün bulunduğu bir örnek verin.
:::

::: exercise exr:sprs-greedy-fails {level=3}
$a_1 = (1, 0, 0)$, $a_2 = (0, 1, 0)$, $a_3 = \frac13(2, 2, 1)$, $a_4 = \frac13(1, -2, -2)$ ve $y = a_1 + a_2$ olsun.

1. Dik eşleme takibini artık $0$ olana kadar yapın. Hangi gösterimi döndürür?
2. $x = (1, 1, 0, 0)$ için bir dual sertifika bulun ve taban takibinin $x$'i döndürdüğü sonucunu çıkarın.
:::

::: exercise exr:sprs-exact-recovery {level=4 source=tropp2004}
$A_S$'nin sütunları bağımsız, $A_S^+ = (A_S^* A_S)^{-1} A_S^*$ olsun ve şunu varsayın:
$$ \max_{j \notin S} \lVert A_S^+ a_j \rVert_1 < 1 . $$

1. Dik eşleme takibinin, desteği $S$ olan her $x$'i $|S|$ adımda bulduğunu gösterin.
2. Böyle bir $x$'in taban takibinin biricik çözümü olduğunu gösterin.
3. Koşulun, $|S| < \frac12 (1 + \frac1\mu)$ olan her $S$ için sağlandığını gösterin.
:::

::: exercise exr:sprs-donoho-elad {level=4 source=donohoelad2003}
Eşevrelilik yalnızca en büyük çarpımı görür. Çarpımları $g_{ij} = \langle a_i, a_j \rangle$ olan bir sözlük için $M(k)$, tek bir $i$ ve birbirinden farklı $j \ne i$'ler ile $k$ tane $|g_{ij}|$ sayısının en büyük toplamı olsun.

1. $M(k) + M(k-1) < 1$ olduğunu varsayın. $\lVert x \rVert_0 \le k$ olan her $x$'in, $y = Ax$ için taban takibinin biricik çözümü olduğunu gösterin.
2. Bundan @thm:sprs-basis-pursuit teoremini çıkarın.
3. Donoho ve Elad, bir satırdaki $k$ büyüklüğün her toplamının $\frac12$'den küçük olmasını ister. Bunun 1. maddenin koşulunu gerektirdiğini gösterin.
:::

::: exercise exr:sprs-compute {level=2 compute=true}
@fig:sprs-recovery deneyini $k = 1, \dots, 30$ için yineleyin. Dik eşleme takibinin ve taban takibinin geri kazandığı oranları yazdırın. Her oran hangi $k$ için yarının altına düşer? Sonra büyüklükleri $1, \frac45, (\frac45)^2, \dots$ olan elemanlar alın ve karşılaştırın.
:::

::: exercise exr:sprs-lean {level=2 lean=true}
Gerçek sayılar için $\big( \sum_{i=1}^n x_i \big)^2 \le n \sum_{i=1}^n x_i^2$ olduğunu Lean'de ispatlayın. Bu bölüm eşitsizliği nerede kullanır?
:::

::: lean exr:sprs-lean
:::

## Konuşalım

- Bir el çırpma kaydının ve bir flüt kaydının neden farklı tabanlar gerektirdiğini ve tek bir sözlüğün ikisine birden nasıl hizmet edebileceğini bir arkadaşınıza açıklayın.
- “Rastgele vektörlerin neredeyse hepsi geri kazanılır” ve “bütün vektörler geri kazanılır” sözlerinin, yöntemin bir kullanıcısı için ne anlama geldiğini grubunuzla tartışın. Tıbbi bir görüntü için hangi ifadeyi isterdiniz?
- @fig:sprs-balls içindeki resmi birine öğretin. Köşeli yuvar ne zaman $0$ olan bir eleman vermez?
- Proje: gri tonlu bir fotoğraf alın, iki boyutlu Haar katsayılarını hesaplayın ve bunların en büyük $\%1$, $\%5$ ve $\%10$'unu tutun. Hataları ilk nerede görürsünüz?
