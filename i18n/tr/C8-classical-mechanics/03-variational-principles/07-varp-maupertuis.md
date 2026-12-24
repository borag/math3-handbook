---
title: "Maupertuis ve Fermat ilkeleri"
source: content/C8-classical-mechanics/03-variational-principles/07-varp-maupertuis.md
source_hash: "689b9c50"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hamilton ilkesi hareketin süresini sabit tutar. Daha eski bir ilke ise enerjiyi sabit tutar ve süreyi serbest bırakır. Onu, zamana bağlı olmayan her Lagranjiyen için ispatlıyor ve optikteki Fermat ilkesiyle karşılaştırıyoruz.

## İndirgenmiş etki

::: definition def:varp-reduced-action (İndirgenmiş etki)
$L$, $TQ$ üzerinde zamana bağlı olmayan pürüzsüz bir Lagranjiyen olsun ve $p_i = \partial L/\partial v^i$ olsun. Pürüzsüz bir $\gamma \colon [a, b] \to Q$ eğrisinin indirgenmiş etkisi şudur:
$$ S_0(\gamma) = \int_a^b \sum_i p_i \, (q^i)' \, dt = \int_\gamma \sum_i p_i \, dq^i , $$ {#eq:varp-reduced-action}
Burada $p_i$, $(\gamma, \gamma')$ noktasında alınır.
:::

::: lean def:varp-reduced-action
:::

$\sum_i p_i v^i$ sayısı, $L$'nin $v$'de, lif içindeki $v$ yönündeki türevidir, dolayısıyla haritaya bağlı değildir. Burada $H_L = \sum_i p_i v^i - L$ diye yazılan enerji fonksiyonuyla (@def:lagm-energy-function) bu sayı $L + H_L$'dir. Doğal bir sistem için $\lvert v \rvert_g^2$'dir, yani kinetik enerjinin iki katıdır.

::: theorem thm:varp-maupertuis (Maupertuis ilkesi) {lean="none: the proof varies the time interval together with the curve on a manifold, which is not done in Lean"}
$\gamma \colon [a, b] \to Q$, enerjisi $E$ olan bir hareket olsun. $\lvert s \rvert < \varepsilon$ için $\gamma_s \colon [a_s, b_s] \to Q$, $\gamma_0 = \gamma$ olan, hepsi $\gamma(a)$'da başlayan, $\gamma(b)$'de biten ve her anda enerjisi $E$ olan eğriler olsun. $a_s$ ve $b_s$, $s$'ye göre pürüzsüz ve $a_s < b_s$ olsun; $\gamma_s(a_s + u(b_s - a_s))$ de $0 \le u \le 1$ için $(s, u)$'ya göre pürüzsüz olsun. O zaman $S_0(\gamma_s)$'nin $s = 0$'daki türevi $0$'dır.
:::

::: proof
$\theta(s) = b_s - a_s$ ve $\beta_s(u) = \gamma_s(a_s + u\,\theta(s))$ yazın. Her $\gamma_s$ üzerinde $S_0$'ın integrandı $L + E$'dir. Demek ki
$$ S_0(\gamma_s) = A(s, \theta(s)) + E\,\theta(s) , \qquad A(s, \theta) = \int_0^1 L\big(\beta_s, \tfrac1\theta \beta_s'\big) \, \theta \, du . $$ {#eq:varp-maupertuis-split}
Sabit tutulan $\theta = \theta(0) = b - a$ için $A(s, \theta)$ sayısı, $[a, b]$ üzerindeki $t \mapsto \beta_s((t - a)/\theta)$ eğrisinin etkisidir. Bu eğriler $\gamma$'nın uçları sabit bir varyasyonudur. Demek ki @thm:varp-hamilton-principle gereğince $s = 0$'da $\partial_s A = 0$'dır. Sabit tutulan $s = 0$ için, $v = \beta_0'/\theta$ ile,
$$ \frac{\partial}{\partial\theta} \big( L(\beta_0, \tfrac1\theta \beta_0')\,\theta \big) = L - \sum_i p_i v^i = -E . $$
Demek ki $\theta = b - a$'da $\partial_\theta A = -E$'dir. $S_0(\gamma_s)$'nin $s = 0$'daki türevi $0 - E\theta'(0) + E\theta'(0) = 0$'dır.
:::

Bu, **Maupertuis ilkesi**dir (Maupertuis's principle). Notların anlattığı gibi, adı doğru ifadesinden daha eskidir. Jacobi, zamanı integralden kaldırmak için enerji yasasının kullanılmasını istedi [@jacobi1866, Ders 6]; aşağıdaki sonuç bunu yapar.

::: corollary cor:varp-maupertuis-jacobi (İndirgenmiş etki bir uzunluktur) {lean="none: it follows from the principle of Maupertuis, which is not in Lean"}
$\gamma$, bir doğal sistemde, $Q_E$ içinde, enerjisi $E$ olan pürüzsüz bir eğri olsun. O zaman $S_0(\gamma)$, $\gamma$'nın $g_E$ Jacobi metriği için uzunluğudur. $\gamma$ eğrisi, ancak ve ancak @thm:varp-maupertuis teoremindeki bütün aileler için $S_0(\gamma_s)$'nin $s = 0$'daki türevi $0$ ise bir harekettir.
:::

::: proof
Enerji $\lvert\gamma'\rvert_g = \sqrt{2(E - U)}$ verir. Demek ki $S_0(\gamma) = \int \lvert\gamma'\rvert_g^2 \, dt = \int \sqrt{2(E - U)}\,\lvert\gamma'\rvert_g \, dt$, yani $g_E$ için uzunluktur. $\gamma$ bir hareketse teoremi kullanın. Tersine, $S_0$, $\gamma$'da durağan olsun ve $\sigma_s$, $\gamma$'nın uçları sabit bir varyasyonu olsun. Küçük $\lvert s \rvert$ için $\sigma_s$ regülerdir ve $Q_E$ içinde kalır. $\sigma_s$'ye yeni $\tau = \int_a^t \lvert\sigma_s'\rvert_g/\sqrt{2(E - U(\sigma_s))} \, dt$ zamanını verin. Bu, $(s, t)$'ye göre pürüzsüzdür, $t$'ye göre türevi pozitiftir ve onunla $\sigma_s$'nin enerjisi $E$'dir. Demek ki yeni eğriler, zamanın bir kaydırması farkıyla, teoremdeki ailelerden biridir. İndirgenmiş etkileri, $\sigma_s$'nin $g_E$ için uzunluğudur. Dolayısıyla $\gamma$ bu uzunluk için durağandır ve @thm:varp-jacobi-metric iddiayı verir.
:::

## Fermat ilkesi

Fermat ilkesi, ışığın en kısa süreli yolu izlediğini söyler. Bu ilke kırılma yasasını verir. Işığın hızı $y > 0$ için $v_1$, $y < 0$ için $v_2$ olsun. Her ortamın içinde en hızlı yol bir doğru parçasıdır.

::: proposition prop:varp-snell (Kırılma yasası)
$a, b, d > 0$ olmak üzere $A = (0, a)$ ve $B = (d, -b)$ olsun. $A$'dan bir $(x, 0)$ noktası üzerinden $B$'ye giden, iki doğru parçasından oluşan yollar arasında, süresi en kısa olan tek bir yol vardır. Bu yol için $0 < x < d$'dir ve düşeyle yaptığı $\alpha_1$, $\alpha_2$ açıları şunu sağlar:
$$ \frac{\sin\alpha_1}{v_1} = \frac{\sin\alpha_2}{v_2} . $$ {#eq:varp-snell}
:::

::: lean prop:varp-snell
:::

İspat @exr:varp-snell alıştırmasıdır. $a = b = 1$, $d = 2$, $v_1 = 1$ ve $v_2 = 0.75$ için ışık $x = 1.270505$'te karşıya geçer (@fig:varp-refraction). Sinüsler $0.785794$ ve $0.589345$, oranları $4/3$'tür. Süre $3.267251$'dir, düz çizgi üzerinde ise $3.299832$'dir.

::: figure fig:varp-refraction {fig=c8-varp-refraction width=0.65}
Hız doğrunun üstünde $1$, altında $0.75$ olduğunda $A$'dan $B$'ye en hızlı yol. Yol, yavaş ortamda normale doğru bükülür. Kesikli doğru parçası daha kısadır, ama daha uzun sürer.
:::

Hızın $v(\mathbf{x})$ olduğu bir ortamda, ışığın bir eğri boyunca süresi $\int \lvert d\mathbf{x}\rvert/v$'dir. Düzlemde birim kütle için indirgenmiş etki $\int \sqrt{2(E - U)}\,\lvert d\mathbf{x}\rvert$'tir. Demek ki enerjisi $E$ olan yörüngeler, ışık hızının $1/\sqrt{2(E - U)}$ ile orantılı olduğu bir ortamın ışınlarıdır. Kütlenin hızlı olduğu yerde ışık yavaştır. Maupertuis kırılma yasasını $v\,\lvert d\mathbf{x}\rvert$'in toplamından türetti ve bu yüzden ışığı daha yoğun ortamda daha hızlı kabul etmek zorunda kaldı [@maupertuis1744].

Johann Bernoulli 1697'de aynı benzetmeyi brakistokron için kullandı [@bernoulli1697]. $y$ derinliğindeki boncuğun hızı $\sqrt{2gy}$'dir. Işığın bu hıza sahip olduğu, ince katmanlardan oluşan bir ortam alın. @eq:varp-snell gereğince $\sin\alpha/\sqrt y$ oranı bütün katmanlarda aynıdır. $\sin\alpha = 1/\sqrt{1 + y'^2}$ ile bu, $y(1 + y'^2) = \text{sabit}$ ilk integralidir. @exr:varp-bernoulli onun yolunu izler.

::: pitfall pit:varp-fixed (Neyin sabit kaldığı)
İlkeler, karşılaştırdıkları eğriler bakımından farklıdır. Süresi sabit, enerjisi serbest olan bir aile Hamilton'ın etkisini test eder, indirgenmiş etkiyi değil.

| İlke | Sabit olan | Durağan olan |
| --- | --- | --- |
| Hamilton | uçlar ve zamanlar | $\int L \, dt$ |
| Maupertuis | uçlar ve enerji | $\int \sum_i p_i \, dq^i$ |
| Fermat | uçlar | $\int \lvert d\mathbf{x}\rvert/v$ |
:::

::: check chk:varp-maupertuis
1. $d$ uzaklığı boyunca $v$ hızıyla hareket eden, kütlesi $m$ olan serbest bir nokta için $S_0$'ı ve $S$'yi bulun. Her ikisini $d$, $m$, $E$ enerjisi ve $T$ süresi cinsinden ifade edin.
2. Enerjisi $E$ olan serbest bir nokta $A$'dan $B$'ye gider. @thm:varp-maupertuis teoreminde hangi oynatılmış eğrilere izin verilir ve süreleri nedir?
3. Işık, hızının $0.75$ olduğu sudan, hızının $1$ olduğu havaya geçer. Sudaki hangi $\alpha_1$ açıları için @eq:varp-snell eşitliğinin $\alpha_2$ çözümü yoktur?
:::
