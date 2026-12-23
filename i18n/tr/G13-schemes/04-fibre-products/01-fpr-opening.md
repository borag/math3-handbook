---
title: "Üç halka üzerinde tek bir çember"
source: content/G13-schemes/04-fibre-products/01-fpr-opening.md
source_hash: "08647433"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## m modülünde çözümler

$C = \operatorname{Spec}\mathbb{Z}[x, y]/(x^2 + y^2 - 1)$ olsun. Bir $A$ halkası için $A$ değerli noktaların $C(A)$ kümesi, $A$'daki çözümlerin kümesidir (@ex:schm-solutions). Demek ki $C(\mathbb{R})$ birim çemberdir ve $C(\mathbb{Z}/m)$ sonlu bir kümedir. Bir program elemanlarını sayar.

| $m$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ | $10$ | $11$ | $12$ | $13$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $m$ modülündeki çözümler | $2$ | $4$ | $8$ | $4$ | $8$ | $8$ | $16$ | $12$ | $8$ | $12$ | $32$ | $12$ |

Tek sayı olan bir $p$ asalı için bu sayı $p - 1$ ya da $p + 1$'dir. Bunu görmek için $(-1, 0)$ noktasından geçen doğruları alın. $y = t(x + 1)$ doğrusu çemberi,
$$ x = \frac{1 - t^2}{1 + t^2} , \qquad y = \frac{2t}{1 + t^2} , $$ {#eq:fpr-circle-lines}
olan bir noktada daha keser, eğer $1 + t^2 \ne 0$ ise. $t = 0$ için bu $(1, 0)$'dır. $1 + t^2 = 0$ ise ikinci bir nokta yoktur. $x \ne -1$ olan her çözüm bu doğruların yalnız birinin üzerindedir. $x = -1$ için $y = 0$'dır. Demek ki çözümlerin sayısı, $p + 1$'den, $t^2 = -1$ olan $t \in \mathbb{F}_p$'lerin sayısının çıkarılmışıdır. Bu sayı, $4$ modülünde $p \equiv 1$ için $2$, $4$ modülünde $p \equiv 3$ için $0$'dır.

## Tek bir şema, birçok eğri

Bir $A$ halkası için $C_A = \operatorname{Spec} A[x, y]/(x^2 + y^2 - 1)$ olsun. $C_A$'nın halkası, $A$'nın $C$'nin halkasıyla $\mathbb{Z}$ üzerindeki tensör çarpımıdır. $C_A$ şeması hakkında denklem olmadan ne söyleyebiliriz? @thm:tnsm-algebra gereğince bu tensör çarpımından bir $B$ halkasına giden bir homomorfizma, her çarpandan bir tane olmak üzere, bir homomorfizmalar ikilisidir. Demek ki $C_A$'nın $B$ değerli bir noktası bir ikilidir: $C$'nin $B$ değerli bir noktası ve bir $\operatorname{Spec} B \to \operatorname{Spec} A$ morfizması. Bu özellik $C_A$'yı izomorfizma farkıyla betimler. Yalnızca $C$, $\operatorname{Spec} A$ ve $\operatorname{Spec}\mathbb{Z}$ şemalarını kullanır ve afin olmayan şemalar için de anlamlıdır. Sonraki kısımda tanım olur.

Üç $A = \mathbb{R}$, $\mathbb{F}_7$ ve $\mathbb{F}_2$ halkası üç tür davranış gösterir.

::: example ex:fpr-three-circles (Üç cisim üzerinde çember)
1. *$\mathbb{R}$ üzerinde.* $C_{\mathbb{R}}$ şemasının, kalan sınıfı cismi $\mathbb{R}$ olan, çemberin noktaları vardır. Kalan sınıfı cismi $\mathbb{C}$ olan kapalı noktaları da vardır. Bunlardan biri, $(2, \pm i\sqrt{3})$ çözüm çiftine ait olan $(x - 2, y^2 + 3)$'tür. Bir de jenerik noktası vardır.
2. *$\mathbb{F}_7$ üzerinde.* $C_{\mathbb{F}_7}$ şemasının, kalan sınıfı cismi $\mathbb{F}_7$ olan $8$ noktası vardır. Öteki kapalı noktaların kalan sınıfı cisimleri daha büyüktür.
3. *$\mathbb{F}_2$ üzerinde.* $2$ modülünde şu geçerlidir:
$$ x^2 + y^2 - 1 = (x + y + 1)^2 . $$ {#eq:fpr-circle-two}
Demek ki $C_{\mathbb{F}_2}$'nin noktaları $x + y + 1 = 0$ doğrusunun noktalarıdır. $x + y + 1$ fonksiyonu $0$ değildir, ama karesi $0$'dır. Eğri, @ex:aff-embedded örneğindeki gibi, her yerde kalınlaştırılmış bir doğrudur.
:::

## Bir lifin bir noktası ve m modülünde bir çözüm

$\mathbb{Z}/4$ halkası bir cisim değildir. Demek ki $4$ modülündeki $8$ çözüm, bir cisim üzerindeki bir şemanın $8$ noktası değildir. Bunlar $8$ tane $\operatorname{Spec}\mathbb{Z}/4 \to C$ morfizmasıdır. $\operatorname{Spec}\mathbb{Z}/4$ şemasının yalnız bir noktası vardır ve bu nokta, $2$ üzerindeki, kalan sınıfı cismi $\mathbb{F}_2$ olan bir noktaya gider. Böyle yalnızca iki nokta vardır: $(1, 0)$ ve $(0, 1)$. Bunların her biri $4$ morfizmanın görüntüsüdür. $(1, 0)$ için bunlar, $x$'in tek sayı, $y$'nin çift sayı olduğu çözümlerdir, çünkü böyle bütün $x$ ve $y$ için $\mathbb{Z}/4$'te $x^2 = 1$ ve $y^2 = 0$'dır.

::: pitfall pit:fpr-solutions-points (m modülündeki çözümler m üzerindeki noktalar değildir)
$C \to \operatorname{Spec}\mathbb{Z}$'nin lifleri asal sayılara ve $(0)$'a aittir. Bir $p$ asalı için $p$ modülündeki çözümler, $p$ üzerindeki lifin, kalan sınıfı cismi $\mathbb{F}_p$ olan noktalarıdır. $m = 4$ ya da $m = 6$ için $m$ üzerinde bir lif yoktur. Yalnızca değerleri bir halkada olan noktaların $C(\mathbb{Z}/m)$ kümesi vardır.
:::

Tek sayı olan $p$ için $p$ modülündeki her çözüm, $p^2$ modülündeki tam olarak $p$ çözümden gelir. Tablo bunu $p = 3$ için $12 = 3 \cdot 4$ ile gösterir. $p = 2$ için ise $2 \cdot 2$ yerine $8 = 4 \cdot 2$ bulduk. @eq:fpr-circle-two içindeki nilpotent fonksiyon bu farkın bir işaretidir. Bölüm 10 bunu pürüzsüz morfizmalarla açıklar.

::: check chk:fpr-opening
1. $x^2 + y^2 = 1$'in $5$ modülündeki ve $3$ modülündeki çözümlerini listeleyin. $15$ modülündeki $4 \cdot 4$ çözümü nasıl elde edersiniz?
2. $8$ modülündeki hangi çözümler $2$ üzerindeki lifin $(1, 0)$ noktasına gider?
3. $17$ modülünde ve $19$ modülünde kaçar çözüm vardır?
4. Bir $\operatorname{Spec}\mathbb{Z} \to C$ morfizmasını bir tam sayı ikilisi olarak yazın. Kaç tane vardır? Kaç $\operatorname{Spec}\mathbb{Q} \to C$ morfizması vardır?
:::
