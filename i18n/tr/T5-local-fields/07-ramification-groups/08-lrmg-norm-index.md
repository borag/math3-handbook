---
title: "Norm grubunun indeksi"
source: content/T5-local-fields/07-ramification-groups/08-lrmg-norm-index.md
source_hash: "b3a7b219"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$L/K$, yerel cisimlerin sonlu bir genişlemesi olsun. $L^\times$'in elemanlarının normları $K^\times$'in bir $N_{L/K}(L^\times)$ alt grubunu, yani norm grubunu oluşturur. Bu grup ne kadar büyüktür? Derecesi $n$ olan dallanmamış bir genişleme için indeks $n$'dir (@prop:lunr-norm-units). İspat, birimlerin düzeylerinden geçiyordu. Şimdi bunu derecesi asal olan bütün devirli genişlemeler için yapıyoruz.

::: theorem thm:lrmg-norm-index (Asal derecede norm indeksi) {lean="none: the proof is long and is left to a later pass"}
$L/K$, yerel cisimlerin, derecesi bir $r$ asalı olan bir Galois genişlemesi olsun. O zaman
$$ [K^\times : N_{L/K}(L^\times)] = r . $$ {#eq:lrmg-norm-index}
$L/K$, sıçraması $t \geq 0$ olmak üzere tam dallanıyorsa $N_{L/K}(L^\times)$, $U_K^{(t + 1)}$'i içerir ve $U_K^{(t)}$'yi içermez.
:::

$e f = r$'dir, dolayısıyla $L/K$ dallanmamıştır ya da tam dallanır. Birinci durum tamamlandı. İkinci durumda $\ell = k$'dir ve $q$ elemanı vardır. $L/K$'nin normu ve izi için $N$ ve $\operatorname{Tr}$ yazıyoruz. $L = K(\Pi)$ tam dallandığından $\pi = N(\Pi)$, $K$'nin bir yerel üretecidir. $K^\times$'in her elemanı, $u$ bir birim olmak üzere $\pi^mu$'dur, $L^\times$'in her elemanı ise $w$ bir birim olmak üzere $\Pi^mw$'dir. Demek ki
$$ [K^\times : N(L^\times)] = [U_K : N(U_L)] . $$ {#eq:lrmg-units-index}

*Uysal durum.* $r$, kalan sınıfı cisminin $p$ karakteristiğinden farklı olsun. O zaman $G_1 = 1$, dolayısıyla $t = 0$'dır ve @cor:lrmg-structure gereğince $r$, $q - 1$'i böler. $L$'nin bir $w$ birimi bütün $\sigma$'lar için $\sigma(w) \equiv w \pmod \Pi$ koşulunu sağlar, dolayısıyla $N(w) \equiv w^r$'dir. O hâlde $N(w)$'nin $k^\times$'deki sınıfı bir $r$-inci kuvvettir. Tersine $u$, $K$'nin, sınıfı bir $r$-inci kuvvet olan bir birimi olsun. $x^r - \bar u$ polinomunun $k$'de bir basit kökü vardır, dolayısıyla @prop:lhen-newton gereğince $y \in U_K$ ile $u = y^r$'dir. Demek ki $u = N(y)$'dir. Böylece $N(U_L)$, $k^{\times r}$'nin ters görüntüsüdür. $k^\times$ grubu devirlidir ve mertebesi $q - 1$'dir, dolayısıyla $k^{\times r}$'nin indeksi $r$'dir. Bu, teoremi uysal durumda ispatlar, çünkü $U_K^{(1)}$, $N(U_L)$'nin içindedir ve $U_K$ değildir.

## $\Pi$'nin kuvvetlerinin izi

Şimdi $r = p$ olsun. $G$ grubu bir $p$-gruptur, dolayısıyla $G = G_1$ ve $t \geq 1$'dir. Bütün $\sigma \neq 1$'ler için $i_G(\sigma) = t + 1$'dir. İzin ne kadar büyük olduğunu bilmemiz gerekir.

::: lemma lem:lrmg-trace ($\Pi^m\mathcal{O}_L$'nin izi) {lean="none: the proof needs the different of a totally ramified extension of degree p, which this library has not stated yet"}
$m \geq 0$ için $\operatorname{Tr}(\Pi^m\mathcal{O}_L) = \pi^{s(m)}\mathcal{O}_K$'dir; burada
$$ s(m) = \Bigl\lfloor \frac{m + (p - 1)(t + 1)}p \Bigr\rfloor = t + \Bigl\lceil \frac{m - t}p \Bigr\rceil . $$ {#eq:lrmg-trace}
:::

::: proof
$g(x)$, $\Pi$'nin $K$ üzerindeki minimal polinomu olsun. O zaman $g'(\Pi) = \prod_{\sigma \neq 1}(\Pi - \sigma(\Pi))$'nin değerlemesi $d = (p - 1)(t + 1)$'dir. Euler'in @eq:ramk-euler formülü $\frac1{g(x)}$'in basit kesirlerinden gelir, dolayısıyla $K$ üzerinde de geçerlidir: $\frac{\Pi^j}{g'(\Pi)}$'nin izi, $0 \leq j \leq p - 2$ için $0$ ve $j = p - 1$ için $1$'dir. Aynı basit kesirler $x = 0$'da şunu verir:
$$ \operatorname{Tr}\Bigl( \frac1{\Pi\,g'(\Pi)} \Bigr) = -\frac1{g(0)} , $$ {#eq:lrmg-euler-zero}
bu, değerlemesi $-1$ olan bir elemandır. $0 \leq j < p$ olmak üzere $\Pi^j$ kuvvetleri, $\mathcal{O}_L$'nin $\mathcal{O}_K$ üzerinde bir tabanıdır. Demek ki
$$ \operatorname{Tr}\bigl( g'(\Pi)^{-1}\mathcal{O}_L \bigr) = \mathcal{O}_K , \qquad \operatorname{Tr}\bigl( \Pi^{-1}g'(\Pi)^{-1}\mathcal{O}_L \bigr) \not\subseteq \mathcal{O}_K . $$

$s = \lfloor \frac{m + d}p \rfloor$ olsun. O zaman $\Pi^m\mathcal{O}_L = \Pi^{m + d}g'(\Pi)^{-1}\mathcal{O}_L$, $\pi^sg'(\Pi)^{-1}\mathcal{O}_L$'nin içindedir, dolayısıyla izi $\pi^s\mathcal{O}_K$'dedir. Öte yandan $m + d \leq p(s + 1) - 1$'dir. Demek ki $\Pi^m\mathcal{O}_L$, $\pi^{s + 1}\Pi^{-1}g'(\Pi)^{-1}\mathcal{O}_L$'yi içerir ve izi $\pi^{s + 1}\mathcal{O}_K$'nin içinde değildir. İz, $K$'nin bir $\mathcal{O}_K$-alt modülüdür, dolayısıyla $\pi^s\mathcal{O}_K$'dir. $s(m)$'nin ikinci biçimi, $x$ tam sayıları için $\lfloor \frac{x + p - 1}p \rfloor = \lceil \frac xp \rceil$'den çıkar.
:::

Gereken değerler şunlardır: $m < t$ için $s(m) > m$, sonra $s(t) = t$ ve $m \geq t$ için $s(t + p(m - t)) = m$.

## Düzey düzey norm

$\psi = \psi_{L/K}$ olsun. $\varphi_{L/K}$ fonksiyonunun eğimi $t$'ye kadar $1$, sonra $\frac1p$'dir. Demek ki $m$ tam sayıları için
$$ \psi(m) = m \quad (0 \leq m \leq t) , \qquad \psi(m) = t + p(m - t) \quad (m \geq t) . $$ {#eq:lrmg-psi-prime}

::: lemma lem:lrmg-norm-filtration (Düzeylerde norm) {lean="none: the proof needs the trace of the powers of the maximal ideal, which this library has not stated yet"}
$L/K$, derecesi $p$ ve sıçraması $t$ olan, tam dallanan devirli bir genişleme ve $\pi = N(\Pi)$ olsun. Her $m \geq 0$ için norm, $U_L^{(\psi(m))}$'yi $U_K^{(m)}$'nin içine ve $U_L^{(\psi(m) + 1)}$'i $U_K^{(m + 1)}$'in içine gönderir. Demek ki bölüm gruplarının bir $N_m$ homomorfizmasını verir. $m = 0$ için bu, $k^\times$ üzerindeki $x \mapsto x^p$ dönüşümüdür. $m \geq 1$ için $1 + a\Pi^{\psi(m)}$'nin sınıfını ve $1 + a\pi^m$'nin sınıfını $\bar a \in k$ ile özdeşleştiriyoruz. O zaman şu geçerlidir:
$$ N_m(x) = \begin{cases} x^p & \text{şunun için: } 1 \leq m < t , \\ x^p - \beta x & \text{şunun için: } m = t , \\ \beta_mx & \text{şunun için: } m > t , \end{cases} $$ {#eq:lrmg-norm-levels}
burada $\beta, \beta_m \in k^\times$'dir. $N_m$ dönüşümü $m \neq t$ için birebir ve örtendir. $m = t$ için çekirdeğinin ve koçekirdeğinin $p$'şer elemanı vardır.
:::

::: proof
$n \geq 1$ ile $y \in \Pi^n\mathcal{O}_L$ olsun. $1 + y$'nin normu, $1 + \sigma(y)$'lerin çarpımıdır. Onu, $G$'nin $S$ alt kümeleri üzerinden $\prod_{\sigma \in S} \sigma(y)$ çarpımlarının toplamına açıyoruz. Boş küme $1$'i, tek elemanlı kümeler $\operatorname{Tr}(y)$'yi ve $S = G$, $N(y)$'yi verir. $S$'nin, $1 < j < p$ olmak üzere $j$ elemanı olsun. Mertebesi $p$ olan $G$ grubu bu alt kümeler üzerinde ötelemeyle etki eder ve hiçbir alt küme sabit kalmaz. Demek ki alt kümeler $p$ elemanlı yörüngeler oluşturur ve bir yörünge üzerindeki toplam, $\Pi^{jn}\mathcal{O}_L \subseteq \Pi^{2n}\mathcal{O}_L$'nin bir elemanının izidir. O hâlde
$$ N(1 + y) \equiv 1 + \operatorname{Tr}(y) + N(y) \pmod{\pi^{s(2n)}} . $$ {#eq:lrmg-norm-expansion}
Burada $\operatorname{Tr}(y) \in \pi^{s(n)}\mathcal{O}_K$ ve $N(y) \in \pi^n\mathcal{O}_K$'dir. $a \in \mathcal{O}_K$ ile $y = a\Pi^n$ için $N(y) = a^p\pi^n$ ve $\operatorname{Tr}(y) = a\operatorname{Tr}(\Pi^n)$'dir.

*$0$ düzeyi.* Bir $w$ birimi $N(w) \equiv w^p \pmod \Pi$ koşulunu sağlar ve $n = 1$ ile @eq:lrmg-norm-expansion, $U_L^{(1)}$'in $U_K^{(1)}$'in içine gittiğini gösterir. $x \mapsto x^p$ dönüşümü sonlu $k$ cismi üzerinde birebir ve örtendir.

*$1 \leq m < t$ düzeyleri.* $n = m$ alın. O zaman $s(2m) \geq s(m) \geq m + 1$'dir. Demek ki $N(1 + a\Pi^m) \equiv 1 + a^p\pi^m \pmod{\pi^{m + 1}}$'dir.

*$t$ düzeyi.* Burada $s(t) = t$ ve $s(2t) \geq s(t + 1) = t + 1$'dir. $\Pi^t\mathcal{O}_L$'nin her elemanı, $a \in \mathcal{O}_K$ olan bir $a\Pi^t$ ile $\Pi^{t + 1}\mathcal{O}_L$'nin bir elemanının toplamıdır. $\Pi^{t + 1}\mathcal{O}_L$'nin izi $\pi^{t + 1}\mathcal{O}_K$'dir, ama $\Pi^t\mathcal{O}_L$'nin izi $\pi^t\mathcal{O}_K$'dir. Demek ki $K$'nin bir $b$ birimiyle $\operatorname{Tr}(\Pi^t) = -b\pi^t$'dir. $\beta = \bar b$ ile $x^p - \beta x$ formülünü elde ederiz.

*$m > t$ düzeyleri.* $n = \psi(m) = t + p(m - t)$ alın. O zaman $n > m$'dir, dolayısıyla $N(y) \in \pi^{m + 1}\mathcal{O}_K$'dir. Ayrıca $s(n) = m$ ve $s(2n) \geq s(n + 1) = m + 1$'dir. $t$ düzeyindeki gibi $\Pi^n$'nin izinin değerlemesi tam olarak $m$'dir ve bu, $\beta_mx$'i verir.

Bütün durumlarda, $s(n)$'nin aynı kestirimleri gereğince, $y \in \Pi^{\psi(m) + 1}\mathcal{O}_L$ için $N(1 + y) \in U_K^{(m + 1)}$'dir. Demek ki $N_m$ iyi tanımlıdır.

*$m = t$ için çekirdek.* Bu, $x^p - \beta x$'in $k$'deki köklerinin kümesidir, dolayısıyla en çok $p$ elemanı vardır. $\sigma \in G$ için $\frac{\sigma(\Pi)}\Pi$ elemanı $U_L^{(t)}$'dedir ve normu $1$'dir. Demek ki $\theta_t(\sigma)$ çekirdektedir. @thm:lrmg-quotients gereğince $\theta_t$, $G = G_t$ üzerinde birebirdir ve bu, $p$ eleman verir. $N_t$ dönüşümü $k$'den $k$'ye bir homomorfizmadır, dolayısıyla görüntüsünün indeksi $p$'dir.
:::

Çekirdek $\theta_t(G)$ grubudur. Demek ki @fig:lrmg-norm ile gösterildiği gibi, Galois grubunun kendisi, normun bir $p$ çarpanı yitirdiği düzeyde oturur.

::: figure fig:lrmg-norm {fig=t5-lrmg-norm width=0.95}
$\mathbb{Q}_2(\sqrt2)$'deki gibi $t = 2$ sıçraması ve $p = 2$ için birimlerin düzeylerinde norm. $L$'nin $\psi(m)$ düzeyi $K$'nin $m$ düzeyine gider. Dönüşüm, $m = t$ dışında her düzeyde birebir ve örtendir. Orada çekirdeğin ve koçekirdeğin $p$'şer elemanı vardır.
:::

::: proof of=thm:lrmg-norm-index
$r = p$ olan tam dallanan bir genişleme durumu kalır.

*$U_K^{(t + 1)}$ grubu normlardan oluşur.* $m > t$ ile $u \in U_K^{(m)}$ olsun. $N_m$ örten olduğundan $u \cdot N(w_m)^{-1} \in U_K^{(m + 1)}$ olan bir $w_m \in U_L^{(\psi(m))}$ vardır. Bu oranla devam ediyoruz. $w = w_mw_{m + 1} \cdots$ çarpımı @prop:lcdv-filtration gereğince yakınsar. Norm süreklidir, çünkü sürekli $\sigma$ dönüşümlerinin bir çarpımıdır. Demek ki $N(w) = u$'dur.

*İndeks.* $m < t$ olan $N_m$ dönüşümleri örtendir. Demek ki her $u \in U_K$, bir norm ile $U_K^{(t)}$'nin bir elemanının çarpımıdır ve
$$ [U_K : N(U_L)] = [U_K^{(t)} : U_K^{(t)} \cap N(U_L)] . $$
$w \in U_L$, $N(w) \in U_K^{(t)}$ olacak biçimde olsun. $m < t$ olan $N_m$ dönüşümleri birebirdir, dolayısıyla $w \in U_L^{(t)}$'dir. O hâlde $U_K^{(t)} \cap N(U_L) = N(U_L^{(t)})$'dir. Bu grup $U_K^{(t + 1)}$'i içerir ve $U_K^{(t)}/U_K^{(t + 1)}$'deki görüntüsü $N_t$'nin görüntüsüdür. Demek ki indeks $p$'dir. @eq:lrmg-units-index ile bu, teoremi ispatlar.
:::

::: example ex:lrmg-norms-three ($\mathbb{Q}_2(\sqrt3)$'ten gelen normlar)
Sıçrama $t = 1$'dir. Demek ki norm grubu $U^{(2)} = 1 + 4\mathbb{Z}_2$'yi içerir ve $\mathbb{Q}_2^\times$ içindeki indeksi $2$'dir. Kareleri içerir. $\sqrt3$, $1 + \sqrt3$ ve $3 + \sqrt3$'ün normları $-3$, $-2$ ve $6$'dır. @ex:lcdv-square-classes-two örneğinin gösterimiyle bunlar $5$, $14$ ve $6$ sınıflarıdır. Demek ki norm grubu şu sınıfların birleşimidir:
$$ 1, 5, 6, 14 . $$
$-1$, $2$ ve $3$ sayıları norm değildir: $x^2 - 3y^2 = -1$ denkleminin $\mathbb{Q}_2$'de çözümü yoktur. $\mathbb{Q}_2(\sqrt3)$ cismi dallanır ve yine de birimlerin yarısı normdur.
:::

::: example ex:lrmg-norms-two ($\mathbb{Q}_2(\sqrt2)$'den gelen normlar)
Burada $t = 2$'dir. Demek ki $1 + 8\mathbb{Z}_2$ normlardan oluşur, $1 + 4\mathbb{Z}_2$ oluşmaz. O hâlde $5$ bir norm değildir. $1 + \sqrt2$'nin $-1$ normu ve $2 + \sqrt2$'nin $2$ normu, sınıfların $1, 2, 7, 14$ olduğunu gösterir. $3 \equiv -5 \pmod 8$ olduğundan $3$ sayısı $-5$ ile bir karenin çarpımıdır, dolayısıyla o da bir norm değildir.
:::

$\mathbb{Q}_2$'nin iki farklı kuadratik genişlemesinin norm grupları farklıdır. Bu bir rastlantı değildir. Bir $K$ yerel cismi için $L \mapsto N_{L/K}(L^\times)$ dönüşümü, $K$'nin sonlu değişmeli genişlemeleri ile $K^\times$'in sonlu indeksli açık alt grupları arasında birebir bir eşlemedir ve indeks $[L : K]$'dir. Bu, yerel sınıf cismi teorisinin ana teoremidir ve T6 onu ispatlar. Değişmeli olmayan bir grup için norm grubunun indeksi dereceden küçüktür. Bölüm 11, Hilbert sembolü için kuadratik durumu kullanır.

::: check chk:lrmg-norm-index
1. $\mathbb{Q}_3(\sqrt3)$'ün $\mathbb{Q}_3^\times$ içindeki norm grubunu bulun.
2. $p = 3$, $t = 1$ ve $m = 0, 1, 2, 3, 4$ için $s(m)$'yi hesaplayın.
3. İspat, $k$'nin sonlu olduğunu nerede kullanır?
:::
