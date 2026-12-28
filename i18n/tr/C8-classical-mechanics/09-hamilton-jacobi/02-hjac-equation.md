---
title: "Hamilton ve Jacobi denklemi"
source: content/C8-classical-mechanics/09-hamilton-jacobi/02-hjac-equation.md
source_hash: "b9ed638c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$H$'yi bir $K(P)$ fonksiyonuna dönüştüren bir $S(q, P)$ fonksiyonu istiyoruz. $p = \partial S/\partial q$ olduğundan bu, $S$ için bir kısmi diferansiyel denklemdir [@arnold1989, §47], [@landau1976, Bölüm VII].

## Denklem

::: definition def:hjac-equation (Hamilton-Jacobi denklemi)
$H(q, p, t)$ bir Hamilton fonksiyonu olsun. Bir $S(q, t)$ fonksiyonu için **Hamilton-Jacobi denklemi** (Hamilton-Jacobi equation) şudur:
$$ \frac{\partial S}{\partial t} + H\Bigl( q, \frac{\partial S}{\partial q}, t \Bigr) = 0 . $$ {#eq:hjac-time}
$H$, $t$'ye bağlı değilse bir $S(q)$ fonksiyonu ve bir $E$ sayısı için durağan denklem şudur:
$$ H\Bigl( q, \frac{\partial S}{\partial q} \Bigr) = E . $$ {#eq:hjac-stationary}
:::

::: lean def:hjac-equation
:::

$S(q)$, @eq:hjac-stationary denklemini çözüyorsa $S(q) - Et$, @eq:hjac-time denklemini çözer. Mekanikte momentumlar $H$'de genellikle kareleriyle bulunur; o zaman denklem doğrusal değildir. Yalnızca $S$'nin türevleri bulunur. Demek ki $S$ bir çözümse, her $c$ sabiti için $S + c$ de bir çözümdür.

$\mathbb{R}^3$'te $H = \frac1{2m}\lvert p \rvert^2 + U(q)$ için durağan denklem $\lvert \nabla S \rvert^2 = 2m(E - U)$ der.

## Tam integraller

::: definition def:hjac-complete-integral (Tam integral)
@eq:hjac-time denkleminin bir **tam integral**i (complete integral), $\mathbb{R}^n \times \mathbb{R}^n \times \mathbb{R}$'nin bir açık kümesi üzerinde, sabit tutulan her $P$ için @eq:hjac-time denklemini çözen ve şunu sağlayan pürüzsüz bir $S(q, P, t)$ fonksiyonudur:
$$ \det\Bigl( \frac{\partial^2S}{\partial q^i\,\partial P_j} \Bigr) \ne 0 . $$ {#eq:hjac-complete}
Durağan denklemin bir tam integrali, @eq:hjac-complete koşulunu sağlayan ve bir $K$ fonksiyonuyla şu eşitliği gerçekleyen pürüzsüz bir $S(q, P)$ fonksiyonudur:
$$ H\Bigl( q, \frac{\partial S}{\partial q}(q, P) \Bigr) = K(P) . $$ {#eq:hjac-kp}
:::

::: lean def:hjac-complete-integral
:::

- Eklenen sabit, $n$ parametreden biri değildir. $S_0$, $P_n$'ye bağlı olmamak üzere $S = S_0 + P_n$ ise matrisin bir sütunu $0$'dır.
- @eq:hjac-kp içinde $E = K(P)$ enerjisi parametrelerin bir fonksiyonudur. Çoğu zaman $E$'nin kendisi bunlardan biridir, diyelim $P_1 = E$. O zaman $K(P) = P_1$'dir.
- $S(q, P)$ durağan denklemin bir tam integraliyse $S(q, P) - K(P)t$, @eq:hjac-time denkleminin bir tam integralidir. İkisinin @eq:hjac-complete matrisi aynıdır.

Bir tam integral, genel çözüm değildir. Genel çözüm yalnızca $n$ sayıya değil, bir fonksiyona bağlıdır. Ama mekanik için $n$ sayı yeter.

## Jacobi teoremi

::: theorem thm:hjac-jacobi (Jacobi teoremi)
1. $S(q, P, t)$, @eq:hjac-time denkleminin bir tam integrali olsun. $P$ ve $Q$ sabit olsun ve $q(t)$ şu koşulu sağlayan bir $C^1$ eğrisi olsun:
$$ \frac{\partial S}{\partial P_i}(q(t), P, t) = Q^i , \qquad i = 1, \dots, n . $$ {#eq:hjac-jacobi}
O zaman $q(t)$ ve $p(t) = \frac{\partial S}{\partial q}(q(t), P, t)$ Hamilton denklemlerini çözer.
2. $(q_0, P, t_0)$, $S$'nin tanımlı olduğu bir nokta olsun ve $p_0 = \frac{\partial S}{\partial q}(q_0, P, t_0)$ olsun. O zaman $q(t_0) = q_0$ ve $p(t_0) = p_0$ olan hareket, $t_0$'ın yakınındaki $t$'ler için, $Q^i$ sabitleriyle @eq:hjac-jacobi denklemlerini sağlar.
3. $S(q, P)$, $K(P)$ ile durağan denklemin bir tam integrali olsun. O zaman $S$'nin ürettiği kanonik dönüşümler $H$'yi $K(P)$'ye götürür. Her hareket boyunca $P$ sabittir ve
$$ \frac{\partial S}{\partial P_i}(q(t), P) = Q^i(0) + \frac{\partial K}{\partial P_i}(P)\,t . $$ {#eq:hjac-jacobi-stationary}
:::

::: lean thm:hjac-jacobi
:::

Bunu @exr:hjac-jacobi alıştırmasında ispatlarsınız. Düşünce @prop:hjac-time önermesidir: yeni Hamilton fonksiyonu $H + \partial S/\partial t = 0$'dır, dolayısıyla yeni koordinatların hepsi sabittir. 3\. maddede bu $K(P)$'dir. O zaman yeni denklemler $P' = 0$ ve $Q' = \partial K/\partial P$'dir.

Demek ki bir tam integral, $\partial S/\partial q$ biçiminde bir momentumla başlayan bütün hareketleri içerir. @eq:hjac-complete gereğince $n$ tane @eq:hjac-jacobi denklemi, $q(t)$'yi noktalarından her birinin yakınında belirler.

::: example ex:hjac-free (Serbest parçacık)
$\mathbb{R}^n$ üzerinde $H = \frac1{2m}\lvert p \rvert^2$ için $S = q \cdot P - \frac1{2m}\lvert P \rvert^2t$ fonksiyonu bir tam integraldir ve matrisi $I$'dır. @eq:hjac-jacobi denklemi $q - \frac1mPt = Q$ biçimindedir. Demek ki $q(t) = Q + \frac1mPt$'dir: $P$ parametresi momentum, $Q$ ise $t = 0$'daki konumdur.
:::

## Bir serbestlik derecesi

$n = 1$ ve $H = \frac12p^2 + U(q)$ için durağan denklem $\frac12S'(q)^2 + U(q) = E$'dir. Çözümü bir integraldir:
$$ S(q, E) = \int_{q_0}^q\sqrt{2(E - U(s))}\,ds , \qquad \frac{\partial S}{\partial E} = \int_{q_0}^q\frac{ds}{\sqrt{2(E - U(s))}} . $$ {#eq:hjac-one-degree}
Burada integral aralığının tamamında $U < E$'dir ve $q_0$, $E$'ye bağlı değildir. $S$'nin $q$'ya göre türevi analizin temel teoremidir (@exr:hjac-lean). Karışık türev $1/\sqrt{2(E - U)} \ne 0$'dır. $P = E$ ve $K(E) = E$ ile @eq:hjac-jacobi-stationary, $\partial S/\partial E = t + \text{sabit}$ der; bu, @prop:nwtn-period önermesine götüren zaman formülüdür.

::: example ex:hjac-oscillator (Osilatör)
$\nu > 0$ ile $H = \frac12(p^2 + \nu^2q^2)$ olsun. $p > 0$ ve $\nu\lvert q \rvert < \sqrt{2E}$ için
$$ S(q, E) = \int_0^q\sqrt{2E - \nu^2s^2}\,ds , \qquad \frac{\partial S}{\partial E} = \int_0^q\frac{ds}{\sqrt{2E - \nu^2s^2}} = \frac1\nu\arcsin\frac{\nu q}{\sqrt{2E}} . $$
@eq:hjac-jacobi-stationary gereğince son değer, bir $t_0$ sabitiyle $t - t_0$'dır. Demek ki
$$ q(t) = \frac{\sqrt{2E}}{\nu}\sin\nu(t - t_0) , \qquad p(t) = \sqrt{2E}\cos\nu(t - t_0) . $$
Bu türetme, hareketin $p > 0$ olan yarısını kapsar. Öteki yarı $-S$'yi kullanır. @exr:hjac-oscillator içinde, $E$ yerine başka bir parametre @ex:cano-polar örneğindeki $(\varphi, I)$ çiftini verir.
:::

::: example ex:hjac-falling (Düşen cisim)
$q$ yüksekliğindeki bir birim kütle için, bir $b > 0$ sabitiyle, $U = bq$'dur. Cisim yükselirken $S(q, E) = -(2(E - bq))^{3/2}/(3b)$'dir ve $t < t_0$ için $\partial S/\partial E = -\sqrt{2(E - bq)}/b = t - t_0$'dır. $q$'ya göre çözer ve $q(t) = \frac Eb - \frac b2(t - t_0)^2$ buluruz. Cisim $E/b$ en yüksek noktasına $t_0$ anında ulaşır. $t > t_0$ için $-S$ fonksiyonu aynı formülü verir.
:::

::: pitfall pit:hjac-branch (Karekökün işareti)
Denklem $p$'yi değil, $p^2$'yi belirler. İşaretin her seçimi, $U < E$ bölgesi üzerinde, kendine ait bir $S$ çözümü verir. Bir $U = E$ dönüş noktasında iki çözüm birleşir ve orada ikisi de $q$'nun bir fonksiyonu olarak pürüzsüz değildir.
:::

Genel olarak Hamilton denklemlerini çözmek, bir kısmi diferansiyel denklemi çözmekten kolaydır. Hamilton-Jacobi denklemi, @sec:hjac-separation kısmındaki gibi, elle bir tam integral bulabildiğimizde yardımcı olur.

::: check chk:hjac-equation
1. Düzlemde $U = -1/r$ ile bir birim kütle için durağan Hamilton-Jacobi denklemini $x$, $y$ koordinatlarında yazın.
2. $P_1$ ve $P_2$ parametreleriyle $S(q, P) = P_1q^1 + P_1q^2$, düzlemdeki serbest parçacık için bir tam integral midir?
3. $H = \frac12p^2$ ve $n = 1$ olsun. $K(P) = P$ ve $K(P) = \frac12P^2$ olan tam integralleri bulun. Her durumda $Q$'nun anlamı nedir?
:::
