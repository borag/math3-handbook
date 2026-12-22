---
title: Özet
source: content/G4-manifolds/06-vector-bundles/summary.md
source_hash: "b7f85eaa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Silindir $E_0$ ve Möbius şeridi $E_1$, $S^1$ üzerinde doğru demetleridir. Silindirin hiç sıfırı olmayan bir kesiti vardır, şeridin her kesitinin ise bir sıfırı vardır (@ex:vbd-mobius-section). $TS^1$ teğet demeti silindirdir.
- $k$ ranklı bir vektör demeti, lifleri $k$ boyutlu vektör uzayları olan ve yerel aşikârlaştırmalarla küçük açık kümeler üzerinde bir çarpım olan pürüzsüz bir $\pi \colon E \to M$ dönüşümüdür (@def:vbd-vector-bundle, @def:vbd-trivialization).
- İki aşikârlaştırma arasındaki fark, değerlerini $\mathrm{GL}(k, \mathbb{R})$ içinde alan bir geçiş fonksiyonudur (@def:vbd-transition). Geçiş fonksiyonları koçevrim koşulunu sağlar ve her koçevrim bir demetten gelir (@thm:vbd-cocycle). Möbius şeridi, iki yay üzerindeki $\pm 1$ koçevriminden gelir (@prop:vbd-mobius). $TM$ için geçiş fonksiyonları, harita değişimlerinin Jacobi matrisleridir.
- Her lifte izomorfizma olan bir demet homomorfizması, demetlerin izomorfizmasıdır (@lem:vbd-fibrewise-iso).
- Yerel çatı, her lifin tabanı olan $k$ kesitlik bir ailedir (@def:vbd-frame). Bir demet, ancak ve ancak bir global çatısı varsa aşikârdır (@thm:vbd-frame-trivial). Çember, simit ve $S^3$ paralelleştirilebilirdir (@prop:vbd-ts3-trivial), $S^2$ ise değildir (@thm:vbd-ts2-nontrivial).
- Whitney toplamları, dualler, tensör çarpımları, Hom demetleri ve geri çekme demetleri lif lif kurulur ve geçiş fonksiyonları üzerinde karşılık gelen işlemler uygulanır (@def:vbd-whitney-sum, @def:vbd-pullback). Her demetin bir demet metriği vardır @eq:vbd-bundle-metric. $TS^2$ aşikâr olmadığı hâlde $TS^2 \oplus \varepsilon^1$ demeti aşikârdır (@prop:vbd-ts2-sum).
- $\mathbb{R}^n$ içindeki bir altmanifoldun normal demeti, $TM \oplus NM$ aşikâr olan bir altdemettir (@def:vbd-normal-bundle, @prop:vbd-normal-subbundle). $S^2$'nin normal demeti aşikârdır, bir Möbius yüzeyinin orta çemberinin normal demeti ise Möbius şerididir (@ex:vbd-mobius-core).
- $\mathbb{R}^n$ içindeki kompakt bir $M$ altmanifoldu ve küçük bir $\varepsilon$ için $(p, v) \mapsto p + v$ dönüşümü, uzunluğu $\varepsilon$'dan küçük normal vektörlerden $M$'nin $\varepsilon$-komşuluğu üzerine bir difeomorfizmadır (@thm:vbd-tubular). $\mathbb{R}^3$ içinde kapalı bir eğrinin çevresindeki tüp bir dolu simittir.
- $\mathbb{R}P^n$ üzerindeki totolojik demet $\gamma^1_n$, $[\mathbf{x}]$ üzerindeki lif olarak $[\mathbf{x}]$ doğrusunu alır (@def:vbd-tautological). Aşikâr değildir (@prop:vbd-tautological-nontrivial) ve $\gamma^1_1$ Möbius şerididir (@prop:vbd-tautological-mobius).
- $S^2$ üzerindeki bir demet, iki çarpımdan bir yapıştırma fonksiyonu ile yapıştırılır. Bu fonksiyon, ekvator üzerinde tersinir matrislerden oluşan bir döngüdür (@def:vbd-clutching). İlk sütunun dolanım sayısı deformasyonla değişmez (@lem:vbd-winding-homotopy). $TS^2$'nin yapıştırma fonksiyonu iki kez döner (@prop:vbd-clutching-degree) ve bu, $TS^2$'nin aşikâr olmadığını ispatlar.
- $S^1$ üzerindeki her doğru demeti silindirdir ya da Möbius şerididir ve ikisi, geçiş fonksiyonlarının işaretlerinin çarpımıyla birbirinden ayrılır (@thm:vbd-line-bundles-circle).
- Bilgisayarla, $TS^2$ için koçevrim koşulu rastgele noktalarda yaklaşık $10^{-14}$ hassasiyetle sağlanır (@alg:vbd-cocycle) ve açı adımlarının toplamı, $TS^2$'nin yapıştırma fonksiyonunun dolanım sayısını $2$ bulur (@alg:vbd-clutching).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $g_{\alpha\beta}$ | bir vektör demetinin iki yerel aşikârlaştırmasının geçiş fonksiyonu | @sec:vbd-definition |
| $\Gamma(E)$ | bir $E$ vektör demetinin pürüzsüz kesitlerinin vektör uzayı | @sec:vbd-sections |
| $\varepsilon^k$ | $M \times \mathbb{R}^k$ aşikâr demeti | @sec:vbd-sections |
| $f^*E$ | bir $E$ vektör demetinin pürüzsüz bir $f$ dönüşümüyle geri çekme demeti | @sec:vbd-constructions |
| $NM$ | $\mathbb{R}^n$ içindeki bir $M$ altmanifoldunun normal demeti | @sec:vbd-normal |
| $N_pM$ | $M$'nin $p$ noktasındaki normal uzayı, $T_pM$'nin ortogonal tümleyeni | @sec:vbd-normal |
| $\gamma^1_n$ | $\mathbb{R}P^n$ üzerindeki totolojik doğru demeti | @sec:vbd-tautological |
| $\gamma^k(\mathbb{R}^n)$ | $\mathrm{Gr}(k, \mathbb{R}^n)$ Grassmann manifoldu üzerindeki totolojik demet | @sec:vbd-tautological |
| $E_c$ | $c$ yapıştırma fonksiyonuyla $S^2$ üzerinde kurulan demet | @sec:vbd-clutching |
