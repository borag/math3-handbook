---
title: "Alıştırmalar"
source: content/G6-riemann-surfaces/08-algebraic-curves/exercises.md
source_hash: "6b08f7d8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:acrv-p1-field {level=1}
1. $\mathbb{P}^1$ üzerinde $f = z^2 + z^{-2}$ olsun. $[\mathbb{C}(z) : \mathbb{C}(f)]$'yi ve $z$'nin $\mathbb{C}(f)$ üzerindeki bir denklemini bulun.
2. $\mathbb{C}(z)$ cisminin $\mathbb{C}$ üzerindeki bütün otomorfizmalarını bulun.
:::

::: exercise exr:acrv-degree-two {level=1}
$X$ kompakt $y^2 = x^5 - 1$ yüzeyi olsun.

1. $X$ üzerinde, derecesi $2$ olan ve biricik kutbu $(1, 0)$ noktası olan bir fonksiyon bulun.
2. $p, q \in X$ farklı olsun. Kutupları $p$ ve $q$'da olan, derecesi $2$ olan bir fonksiyon ne zaman vardır?
3. Derecesi $1$ olan ya da derecesi $3$ olan bir fonksiyon var mıdır?
:::

::: exercise exr:acrv-quintic {level=1}
$C$, bir doğrunun böleni $H$ olmak üzere, derecesi $5$ olan pürüzsüz bir projektif düzlem eğrisi olsun.

1. $C$'nin cinsini ve $l(2H)$'yi bulun.
2. $C$ üzerindeki her efektif kanonik böleni bir koniğin kestiğini gösterin. @prop:rroc-plane-differentials önermesini kullanın.
:::

::: exercise exr:acrv-genus-table {level=1}
@alg:acrv-genus algoritmasını $d$ derecesine ve $\delta$ sayılarının listesine uygulayın: $(5; 4)$, $(4; 1, 1)$, $(6;)$, $(3; 1)$, $(4; 3, 1)$. Son çıktı ne anlama gelir?
:::

::: exercise exr:acrv-two-functions {level=2}
$f$ ve $w$, kompakt bir $X$ Riemann yüzeyi üzerinde meromorf fonksiyonlar olsun. $R(f, w) = 0$ olan, sıfırdan farklı bir $R \in \mathbb{C}[x, y]$ bulunduğunu @thm:acrv-finite-extension olmadan gösterin: $f, w \in L(D)$ olan, derecesi $d \geq 1$ olan efektif bir $D$ böleni alın ve $0 \leq i, j \leq 2d - 1$ olan $f^i w^j$ tek terimlilerini sayın.
:::

::: exercise exr:acrv-base-points {level=2}
$X$'in cinsi $g$ olsun.

1. $\deg D \geq 2g$ ise $|D|$'nin taban noktasız olduğunu gösterin. Demek ki derecesi $2g + 1$ olan bir bölenin taban noktası yoktur.
2. $g \geq 1$ için, derecesi $2g - 1$ olan ve bir taban noktası olan bir bölen verin.
:::

::: exercise exr:acrv-not-plane {level=2}
1. Hangi $g \leq 10$ için cinsi $g$ olan pürüzsüz bir projektif düzlem eğrisi vardır?
2. $d \geq 4$ olsun. Derecesi $d$ olan pürüzsüz bir projektif düzlem eğrisinin hipereliptik olmadığını gösterin.
:::

::: exercise exr:acrv-cusp {level=2}
$C$, $\mathbb{P}^2$'deki $y^2 z^3 = x^5$ eğrisi olsun.

1. $s \mapsto (s^2 : s^5 : 1)$'in $\mathbb{P}^1$'den $C$ üzerine birebir bir dönüşüme genişlediğini gösterin. Demek ki $\mathbb{P}^1$ normalleştirmedir.
2. Tekil noktaları ve bunların $\delta$ sayılarını bulun.
3. @eq:acrv-delta-genus ile karşılaştırın.
:::

::: exercise exr:acrv-two-branches {level=2}
$q$'nun üzerinde normalleştirmenin iki noktası bulunsun. $q$ merkezli uygun $a, b$ afin koordinatlarında bunların komşuluklarının görüntüleri $b = \beta_1(a)$ ve $b = \beta_2(a)$ grafikleri olsun; burada $\beta_1 - \beta_2$'nin $0$'da mertebesi $m \geq 1$ olan bir sıfırı vardır.

1. $\delta_q = m$ olduğunu gösterin.
2. $y^2 = x^4 - 1$'in kapanışının $(0 : 1 : 0)$ noktasında $\delta$'yı bulun ve cinsi @prop:brc-hyperelliptic-genus ile karşılaştırın.
:::

::: exercise exr:acrv-origin {level=2}
$C$ pürüzsüz bir düzlem kübiği olsun. $P, Q \in C$ için $P \ast Q$, $P$ ve $Q$'dan geçen doğru ($P = Q$ ise teğet) üzerindeki üçüncü nokta olsun. $O \in C$ herhangi bir nokta olsun.

1. $P + Q = O \ast (P \ast Q)$'nun, $A$'nın başlangıç noktası $O$ olmak üzere, $A$'nın $\mathbb{C}/\Lambda$'dan $C$'ye taşıdığı toplama olduğunu gösterin.
2. Farklı iki bükümden geçen doğrunun $C$ ile, ikisinden de farklı üçüncü bir bükümde karşılaştığını gösterin.
:::

::: exercise exr:acrv-prove-extension {level=3}
@thm:acrv-finite-extension teoremini @lem:acrv-symmetric ve @lem:acrv-values lemmalarından başka bir yolla ispatlayın.

1. $w$, $t_1 \in \mathbb{C}$'nin üzerindeki bir lif üzerinde $n$ farklı sonlu değer alsın. $w$'nin @eq:acrv-characteristic denkleminin $\mathbb{C}(f)$ üzerinde indirgenemez olduğunu ve $\mathbb{C}(f, w)$'nin $\mathbb{C}(f)$ üzerindeki derecesinin $n$ olduğunu gösterin.
2. $h \in \mathcal{M}(X)$ olsun. Sonlu sayıda $c \in \mathbb{C}$ dışında bütün $c$'ler için $w + c h$'nin üzerinde $n$ farklı sonlu değer aldığı bir lif bulunduğunu ve $\mathbb{C}(f, w, h)$'nin $\mathbb{C}(f)$'nin sonlu bir genişlemesi olduğunu gösterin.
3. Bu genişlemenin ilkel elemanıyla sonuca varın: genişlemeyi, sonlu sayıda $c \in \mathbb{C}$ dışında bütün $c$'ler için $w + c h$'nin ürettiğini kullanabilirsiniz.
:::

::: exercise exr:acrv-prove-embedding {level=3}
@thm:acrv-very-ample teoremini doğrudan ispatlayın. $\deg D \geq 2g + 1$ olsun.

1. $l(D - p)$ ve $l(D - p - q)$'yu @thm:rroc-riemann-roch teoreminden hesaplayın.
2. $\varphi_D$'nin birebir olduğunu ve türevinin hiçbir yerde $0$ olmadığını gösterin.
:::

::: exercise exr:acrv-prove-canonical {level=3}
$X$'in cinsi $g \geq 2$ olsun. @thm:acrv-canonical teoremini diferansiyellerle ispatlayın: $p$'de sıfırı olan bütün $\omega \in \Omega(X)$'lerin $q$'da da bir sıfırı ($p = q$ ise $p$'de çift katlı bir sıfırı) olduğunu varsayın ve derecesi $2$ olan bir fonksiyon bulun. Sonra karşıtı ispatlayın.
:::

::: exercise exr:acrv-genus-three-quartic {level=3}
$X$'in cinsi $3$ olsun ve hipereliptik olmadığını varsayın. $\omega_1, \omega_2, \omega_3$, $x = \omega_1/\omega_3$ ve $y = \omega_2/\omega_3$ ile, $\Omega(X)$'in bir tabanı olsun. Bu, @prop:acrv-genus-three önermesinin bir sayımla ispatıdır.

1. $x, y, 1$'in $4$. dereceden $15$ tek terimlisinin $K = \operatorname{div} \omega_3$ için $L(4K)$'de bulunduğunu ve bunların, $F$'nin derecesi $4$ olmak üzere, bir $F(x, y, 1) = 0$ doğrusal bağıntısını sağladığını gösterin.
2. Derecesi $4$'ten küçük olan, sıfırdan farklı hiçbir homojen polinomun $(x, y, 1)$'de sıfır olmadığını gösterin. Genel bir doğrunun kanonik eğriyle $4$ farklı noktada karşılaştığını kullanın.
3. $F$'nin indirgenemez olduğunu ve kanonik eğrinin $F = 0$ olduğunu çıkarın.
:::

::: exercise exr:acrv-noether {level=4 source=noether1880}
$X$, cinsi $g \geq 3$ olan ve hipereliptik olmayan bir yüzey olsun. Noether teoremi, her $k \geq 1$ için $k$ holomorf diferansiyelin çarpımlarının, $K = \operatorname{div} \omega$ olmak üzere, $k$. mertebeden holomorf diferansiyellerin $L(kK) \, \omega^k$ uzayını gerdiğini söyler.

1. $g = 3$, $k = 2$ durumunu doğrulayın.
2. $g = 4$ olsun. $C \subset \mathbb{P}^3$ kanonik eğrisinin derecesinin $6$ olduğunu, indirgenemez bir $Q = 0$ kuadriği üzerinde bulunduğunu ve $C$ üzerinde sıfır olan ve $Q$'nun bir katı olmayan bir kübik form olduğunu gösterin.
3. Her $g \geq 3$ için kanonik eğriden geçen bağımsız kuadriklerin sayısını bulmak için Noether teoremini kullanın.
:::

::: exercise exr:acrv-chow {level=4 source=chow1949}
Kapalı bir $A \subseteq \mathbb{P}^n$ kümesine, $A$'nın her noktasının, içinde $A$'nın sonlu sayıda holomorf fonksiyonun ortak sıfırlarının kümesi olduğu bir komşuluğu varsa, analitik deyin.

1. Chow teoremini $n = 1$ için ispatlayın: $A$ sonlu bir kümedir (boş olabilir) ya da $\mathbb{P}^1$'dir.
2. $A \subset \mathbb{P}^n$, kompakt bir Riemann yüzeyinin bir gömmesinin görüntüsü olsun. Bu bölümün hangi sonucu $A$ için Chow teoremidir?
3. $\mathbb{C}^2$'de $w = e^z$ grafiği üzerinde sıfırdan farklı hiçbir polinomun sıfır olmadığını gösterin. $\mathbb{P}^2$'deki $(z : e^z : 1)$ noktalarının kümesi Chow teoreminin hangi koşuluna aykırıdır?
:::

::: exercise exr:acrv-compute {level=2 compute=true}
`curves` paketinin `Relations` fonksiyonunu kullanın.

1. $G_4 = \frac{1}{15}$ ve $G_6 = 0$ ile $\wp$ ve $\wp'$ için $N = 6$ alın. $y^2 = x^5 - 1$ üzerindeki $x$ ve $y$ için $N = 10$ alın. Metinle karşılaştırın.
2. $x$ ve $y$ için $N = 12$ alın. Kaç tek terimli ve kaç bağımsız bağıntı vardır? İkinci sayıyı açıklayın.
3. 1\. maddedeki sayılar için $\wp$ ve $\wp''$'nün bağıntısını bulun.
:::

::: exercise exr:acrv-lean {level=2 lean=true}
Pürüzsüz bir düzlem kuartiği ve $y^2 = x^5 - 1$'in kapanışı için cins hesaplarını Lean'de ispatlayın.

```lean
import Mathlib.Tactic.NormNum

example : (4 - 1) * (4 - 2) / 2 = 3 ∧ (5 - 1) * (5 - 2) / 2 - 4 = 2 := by
  sorry
```
:::
