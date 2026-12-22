---
title: "İkinci moment yöntemi"
source: content/D4-probabilistic-method/03-second-moment/index.md
source_hash: "344bdda1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rastgele bir çizgedeki $K_4$ kopyalarının beklenen sayısı büyük olsun. Bu çizgede 1'e yakın olasılıkla bir $K_4$ kopyası var mıdır? @sec:fmm-limits kısmı, büyük bir beklenen değerin buna karar vermediğini gösterdi, çünkü bir sayım seyrek bir olay üzerinde devasa olabilir.

@fig:smm-opening, $X$'i $G(100, p)$'nin 1000 örneğinde gösteriyor. Beklenen değer $2.51$ iken yaklaşık her on çizgeden birinde $K_4$ yoktur. Beklenen değer $28.59$ iken her çizgede vardır.

::: figure fig:smm-opening {fig=d4-smm-opening width=1}
$G(100, p)$'nin 1000 örneğindeki $K_4$ kopyalarının sayısı $X$. (a) $p = 2 \cdot 100^{-2/3}$ için beklenen değer $2.51$'dir ve 105 örnekte $X = 0$'dır. (b) $p = 3 \cdot 100^{-2/3}$ için beklenen değer $28.59$'dur, sayılar 5 ile 66 arasındadır ve hiçbir örnekte $X = 0$ değildir. Kesikli çizgiler beklenen değerleri gösterir (Python tohumu 3).
:::

Chebyshev eşitsizliği, $X$'in beklenen değerinden uzak olması olasılığını sınırlar ve 0'ın beklenen değere uzaklığı $\mathbb{E} X$'tir. Dolayısıyla $\mathbb{P}(X = 0) \le \operatorname{Var} X / (\mathbb{E} X)^2$. Varyans, beklenen değerin karesinin yanında küçük olduğunda sayım yüksek olasılıkla pozitiftir. Bölüm bunu asal çarpanlara, farklı alt küme toplamlarına, $K_4$'ün eşiğine ve $G(n, 1/2)$'nin klik sayısına uygular ve yöntemin nerede başarısız olduğunu gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{P}(X = 0)$'ı $\operatorname{Var} X / (\mathbb{E} X)^2$ ile ve bir sayımın varyansını $\Delta$ toplamıyla sınırlamak;
- bir $X \ge 0$ değişkeni için Paley ve Zygmund eşitsizliğini kullanmak;
- hemen hemen bütün $n \le N$ tam sayılarının yaklaşık $\ln \ln N$ asal çarpanı olduğunu ispatlamak;
- $[n]$ içindeki $k$ tam sayıdan oluşan, alt küme toplamları farklı bir küme için $k \le \log_2 n + \frac12 \log_2 \log_2 n + O(1)$ olduğunu ispatlamak;
- $n^{-2/3}$'ün, $G(n, p)$ içinde bir $K_4$ kopyası bulunmasının eşiği olduğunu ispatlamak;
- $G(n, 1/2)$'nin klik sayısının yüksek olasılıkla iki değerden birini aldığını ispatlamak;
- kopyalarının beklenen sayısı sonsuza ıraksarken bir kopyasının bulunması olasılığı 0'a yakınsayan bir $H$ çizgesi vermek.

## Ön koşullar

Bölüm 1'den birinci moment yöntemi (@eq:fmm-first-moment) ve bir sayımın beklenen değeri (@eq:fmm-mean-count) gerekir. P1'den [[variance|varyans]] ve [[covariance|kovaryans]] (@def:variance, @def:covariance) gerekir. Ayrıca bir toplamın varyansı (@thm:variance-of-sum), Chebyshev eşitsizliği (@thm:chebyshev-inequality) ve Cauchy ve Schwarz eşitsizliği (@thm:cauchy-schwarz-expectation) gerekir. P3'ten, [[pairwise-independent|ikişerli bağımsız]] değişkenlerin varyanslarının toplandığı (@prop:indep-variance-pairwise) gerekir. D1'den [[clique|klikler]] (@def:col-clique-independent) ve [[derangement|düzensiz sıralamalar]] (@thm:derangement-count), F1'den bir tam sayıyı [[prime-factorization|asal çarpanlara ayırma]] gerekir. @sec:smm-k4 ve @sec:smm-clique kısımları, kitabın ön kısmında tanıtılan $G(n, p)$ rastgele çizgesini kullanır.
