---
title: "Bağlantı: bölenler ve demetler"
source: content/G6-riemann-surfaces/05-divisors-line-bundles/07-divl-link-f6.md
source_hash: "60d62229"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

F6 demetleri (sheaf), sapları ve tam dizileri kurdu. Bu kısım $L(D)$'yi o dille yeniden ifade eder. Sonraki bölümler ona bağlı değildir.

## Bir bölenin demeti (sheaf) {#sec:divl-link-sheaf link=F6}

$D$, kompakt $X$ yüzeyi üzerinde bir bölen olsun. Bir $U \subseteq X$ açık kümesi için $\mathcal{O}(D)(U)$, $U$ üzerinde her $p \in U$ için $\operatorname{ord}_p f \geq - D(p)$ olan meromorf $f$ fonksiyonlarının vektör uzayı olsun; burada $p$ yakınında $0$ olan fonksiyonun oradaki mertebesi $\infty$'dur. Koşul yereldir, dolayısıyla bu uzaylar kısıtlama dönüşümleriyle bir demet oluşturur (@def:shv-sheaf). @thm:divl-bundle-divisor gereğince bu, $O(D)$ doğru demetinin holomorf kesitlerinin demetidir. $D = 0$ için holomorf fonksiyonların $\mathcal{O}$ demetidir. Bütün $X$ üzerindeki kesitleri $L(D)$'dir.

$D \leq E$ ise $\mathcal{O}(D)$, $\mathcal{O}(E)$'nin bir alt demetidir. $E = D + p$ için @thm:divl-dimension-bound teoreminin ispatındaki $c$ dönüşümü bir fonksiyonu $z^{-D(p) - 1}$'deki katsayısına gönderir. Bu, demetlerin bir tam dizisini verir:
$$ 0 \to \mathcal{O}(D) \to \mathcal{O}(D + p) \to S_p \to 0 , $$ {#eq:divl-sheaf-sequence}
burada $S_p$, $p$'de $\mathbb{C}$ grubu olan gökdelen demetidir (@def:shv-skyscraper). Dizi $S_p$'de tamdır, çünkü $p$ yakınında $z^{-D(p) - 1}$ fonksiyonunun katsayısı $1$'dir. $X$ üzerindeki kesitlerde son dönüşüm örten olmayabilir. Bir simit üzerinde $D = 0$ ile $L([0]) = L(0)$'dır, dolayısıyla hiçbir global fonksiyonun katsayısı $1$ değildir. Aynısı @prop:shv-exponential önermesinde de olur: $\mathbb{C} \setminus \{ 0 \}$ üzerinde sıfırı olmayan sürekli bir fonksiyonun her noktanın yakınında sürekli bir logaritması vardır, ama global bir logaritması olmayabilir. Eksik kısmı bir kohomoloji grubu ölçer. Bölüm 6'da bu rolü $H^1(D)$ uzayı oynar ve bu uzay demetler kullanılmadan kurulur.

Bir doğru demetinin geçiş fonksiyonları, sıfırı olmayan holomorf fonksiyonların $\mathcal{O}^*$ demetinin $U_i \cap U_j$ kümeleri üzerindeki kesitleridir ve @eq:divl-cocycle ile @eq:divl-isomorphic hangi ailelerin aynı sayıldığını söyler. Demet kohomolojisinin dilinde, izomorfizma farkıyla doğru demetleri $\mathcal{O}^*$'ın birinci kohomoloji grubunun elemanlarıdır.
