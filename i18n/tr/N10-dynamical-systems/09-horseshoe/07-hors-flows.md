---
title: Akışlarda at nalları
source: content/N10-dynamical-systems/09-horseshoe/07-hors-flows.md
source_hash: "41b9c738"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

At nalı bir dönüşümdür, ama kaynağı bir diferansiyel denklemdi. Bu kısım at nallarını akışlara geri koyar: süspansiyonla ve Poincaré dönüşümleriyle. Ayrıca $\mathbb{R}^3$ içindeki akışların özel yörüngelerinin yakınında at nallarını bulan iki teoremi verir.

## Süspansiyon

Kısım 1.7, $X$ üzerindeki bir $f$ homeomorfizmasının süspansiyonunu kurdu: $X \times [0, 1]$ içindeki noktaları birim hızla yukarı taşıyan ve $(x, 1)$ noktasını $(f(x), 0)$ noktasına yapıştıran akış. Bu akışın $X \times \{ 0 \}$ üzerindeki dönüş dönüşümü $f$'dir ve dönüş zamanı $1$'dir. Bu yüzden süspansiyonun $n$ periyotlu bir kapalı yörüngesi, $f$'nin asal periyodu $n$ olan bir yörüngesiyle aynı şeydir.

$\Lambda$ üzerindeki at nalı için asal periyodu $n$ olan noktalar, Kısım 1.3'te ikiye katlama dönüşümü için yapıldığı gibi, $f^n(p) = p$ olan $2^n$ noktadan daha küçük periyotlu olanlar çıkarılarak sayılır. $n$'ye bölmek süspansiyonun kapalı yörünge sayısını verir:

| periyot $n$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
|---|---|---|---|---|---|---|
| $f^n(p) = p$ olan noktalar | $2$ | $4$ | $8$ | $16$ | $32$ | $64$ |
| asal periyodu $n$ olan noktalar | $2$ | $2$ | $6$ | $12$ | $30$ | $54$ |
| periyodu $n$ olan kapalı yörüngeler | $2$ | $1$ | $2$ | $3$ | $6$ | $9$ |

At nalı, yönlendirmeyi koruyan bir düzlem difeomorfizmasına genişletilebilir. Bu durumda süspansiyonu, $\mathbb{R}^3$ içinde yer alan açık bir dolu simit üzerinde bir akıştır. Yani at nalı üç boyutlu bir akışın içinde yaşar.

## Neden üç boyut

Düzlemde, sonlu sayıda denge noktası olan otonom bir akış alın. Akışın sınırlı bir yörüngesinin limit kümesi bir denge noktası, bir periyodik yörünge ya da denge noktalarının ve onları birleştiren yörüngelerin birleşimidir (@cor:pbt-general). Böyle hiçbir akışın, kaydırma gibi davrandığı değişmez bir Cantor kümesi yoktur. Periyodik bir kuvvet bunu bozar. $g$, $t$ değişkenine göre $T$ periyotluysa $x'' = g(x, x', t)$ denklemi, $t$, $T$ modülünde alınarak, $(x, x', t)$ üç değişkenli otonom bir sistemdir. Bu sistemin $0, T, 2T, \ldots$ zamanlarındaki Poincaré dönüşümü düzlemin bir difeomorfizmasıdır ve Kısım 9.6 orada at nalları bulmuştu. Duffing denklemi için at nalları, @eq:stm-duffing-threshold koşulunda zorlama sönümü aşar aşmaz ortaya çıkar.

$\mathbb{R}^3$ içindeki otonom bir akış için kuvvete gerek yoktur. Akışa transversal bir kesit bir yüzeyin Poincaré dönüşümünü taşır ve bu dönüşümün transversal bir homoklinik noktası @thm:hors-smale-birkhoff gereğince bir at nalı verir. İki sonuç, bir denge noktasına dönen yörüngelerin yakınında bu tür noktaları bulur.

## Shilnikov teoremi

::: proposition prop:hors-shilnikov (Shilnikov teoremi)
$p$, $\mathbb{R}^3$ içindeki $C^2$ sınıfından bir akışın denge noktası olsun. Doğrusal kısmının özdeğerleri $\lambda > 0$ ve $-\rho \pm i \omega$ olsun, $\omega \ne 0$ olsun ve
$$ 0 < \rho < \lambda , $$ {#eq:hors-shilnikov}
sağlansın. Ayrıca bir $\Gamma$ yörüngesi $t \to \infty$ ve $t \to -\infty$ için $p$'ye yakınsasın. O zaman $\Gamma \cup \{ p \}$ kümesinin her komşuluğu, $\Gamma$'yı kesen kesitler üzerindeki Poincaré dönüşümlerinin sonsuz sayıda at nalını ve dolayısıyla sonsuz sayıda periyodik yörüngeyi içerir.
:::

Bu teorem ispatsız verilmiştir; bkz. [@guckenheimer1983]. Arkasındaki resim şudur. $\Gamma$ boyunca $p$'nin yakınından ayrılan bir yörünge, karmaşık özdeğerlerin düzleminde spiral çizerek $p$'ye geri döner. $W^s(p)$'ye ne kadar yaklaştığına bağlı bir zaman sonra $\lambda$ yönü boyunca yeniden ayrılır. Gelen spirali kesen bir kesitin ince bir şeridi bu yüzden, birçok kez dolanan bir spiral olarak geri döner. @eq:hors-shilnikov koşulu, $\lambda$ ile uzamanın $\rho$ ile büzülmeyi yendiğini söyler. Böylece spiralin her turu şeridi yeniden bir at nalı olarak keser.

## Lorenz sistemi

$\sigma = 10$ ve $\beta = \frac83$ için @eq:dep-lorenz Lorenz sisteminde, $\rho > 1$ iken orijin, iki boyutlu bir kararlı manifoldu olan bir eyerdir. Kararsız manifoldunun iki dalı diğer iki denge noktasının çevresini dolanır. $\rho \approx 13.926$ değerinde iki dal da bir çift homoklinik yörünge olarak orijine geri döner. $\rho$ biraz daha büyükse homoklinik olan yörüngeler açılır ve akışın bunların yakınında, üzerinde bir Poincaré dönüşümünün bir kaydırmaya eşlenik olduğu değişmez bir kümesi olur [@guckenheimer1983]. Bu küme çeken bir küme değildir: yakınında başlayan yörüngeler bir süre düzensiz dolaşır, sonra diğer iki denge noktasından birine yerleşir.

$\rho$ büyüdükçe bu küme değişir ve $\rho \approx 24.06$ civarında bir çekici olur: N4 içindeki @sec:dep-sensitive kısmının Lorenz çekicisi [@guckenheimer1983]. Bölüm 10 Lorenz çekicisini ardışık maksimumlarının dönüşümü üzerinden anlatır ve çekicinin $\rho = 28$ için var olduğunu gösteren bilgisayar destekli ispatın sonucunu ifade eder.

::: check chk:hors-flows
1. At nalının asal periyodu $7$ ve $8$ olan noktalarının sayısını ve süspansiyonun bu periyotlu kapalı yörüngelerinin sayısını bulun.
2. At nalının hangi periyodik yörüngeleri, süspansiyonun periyodu $3$ olan iki kapalı yörüngesini verir? Kodlarını yazın.
3. $\mathbb{R}^3$ içindeki bir denge noktasının özdeğerleri $1$ ve $-2 \pm i$ olsun. @prop:hors-shilnikov bunun bir homoklinik yörüngesine uygulanır mı? Özdeğerler $2$ ve $-1 \pm i$ ise ne olur?
:::
