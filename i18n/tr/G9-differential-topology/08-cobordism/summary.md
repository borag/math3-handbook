---
title: Özet
source: content/G9-differential-topology/08-cobordism/summary.md
source_hash: "d8bb2cc5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- İki kapalı $n$-manifold, birlikte kompakt bir manifoldun sınırıysa kobordanttır (@def:cobd-cobordism). Sınıflar, içinde $2x = 0$ olan $\mathfrak{N}_n$ gruplarını ve yönlendirmeyle $\Omega_n$ gruplarını oluşturur. Çarpımla birlikte dereceli halkalar oluştururlar (@thm:cobd-group). Bir bağlantılı toplamın sınıfı, toplamın sınıfıdır (@eq:cobd-sum).
- $\mathfrak{N}_0 = \mathbb{Z}/2$, $\mathfrak{N}_1 = 0$, üreteci $[\mathbb{R}P^2]$ olmak üzere $\mathfrak{N}_2 = \mathbb{Z}/2$, $\Omega_0 = \mathbb{Z}$ ve $\Omega_1 = \Omega_2 = 0$ (@prop:cobd-low).
- İki manifold, ancak ve ancak sonlu sayıda cerrahi birinden öbürüne götürüyorsa kobordanttır (@thm:cobd-surgery). $m \geq 4$ boyutunda her yönlendirilmiş sınıf basit bağlantılı bir manifold içerir (@prop:cobd-simply-connected).
- $M \to S^k$ dönüşümlerinin homotopi sınıfları, koboyutu $k$ olan çatılı altmanifoldların çatılı kobordizm sınıflarıdır (@thm:cobd-pontryagin). Bir dönüşümün sınıfı, bir regüler değerin çatısıyla birlikte ters görüntüsüdür. Çatılı bir altmanifoldun dönüşümü, bir tüpün tümleyenini çökertir.
- $f \colon S^{2n-1} \to S^n$ dönüşümünün Hopf değişmezi, iki lifin kenetlenme sayısıdır (@prop:cobd-hopf-linking).
- $\operatorname{lk}(K, K^+)$ kenetlenme sayısı ile $\pi_3(S^2) = \mathbb{Z}$ olur ve Hopf dönüşümü bir üreteçtir. Çatının dönüşleri ile $n \geq 3$ için $\pi_{n+1}(S^n) = \mathbb{Z}/2$ olur (@thm:cobd-hopf-classes).
- $k \geq n + 2$ ve $N \geq n + k + 1$ için $S^{n+k}$'den $\mathbb{R}^N$ içindeki $k$-düzlemlerin Thom uzayına giden dönüşümlerin homotopi sınıfları $\mathfrak{N}_n$'dir (@thm:cobd-thom).
- İspatsız ifade edildi: $\mathfrak{N}_*$, $\mathbb{F}_2$ üzerinde, $2^j - 1$ biçiminde olmayan her derecede bir üreteci olan bir polinom halkasıdır. $\Omega_* \otimes \mathbb{Q}$, $[\mathbb{C}P^{2k}]$ sınıfları üzerindeki polinom halkasıdır (@thm:cobd-ring).
- $M$ bir sınırsa $\chi(M)$ çifttir (@prop:cobd-euler). $M$ yönlendirmeyle birlikte bir sınırsa $\sigma(M) = 0$ olur, çünkü $W$ üzerine genişleyen sınıflar, yarı boyutlu izotropik bir alt uzaydır (@lem:cobd-half). İmza toplamsal ve çarpımsaldır (@thm:cobd-signature).
- İspatsız ifade edildi: Stiefel-Whitney sayıları $\mathfrak{N}_n$ içindeki sınıfı belirler, Pontryagin sayılarıyla birlikte ise $\Omega_n$ içindeki sınıfı belirler (@thm:cobd-numbers).
- Bir tam sayı katsayılı formun imzası, rasyonel pivotlarla yapılan kesin bir indirgemeden elde edilir (@alg:cobd-signature). Grupların büyüklüğü, tek terimlilerin sayılmasından elde edilir (@alg:cobd-ranks).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathfrak{N}_n$ | kobordizm farkıyla kapalı $n$-manifoldların grubu | @sec:cobd-groups |
| $\Omega_n$ | yönlendirilmiş kobordizm farkıyla kapalı yönlendirilmiş $n$-manifoldların grubu | @sec:cobd-groups |
| $\mathfrak{N}_*$ | yönlendirmesiz kobordizm halkası | @sec:cobd-groups |
| $\Omega_*$ | yönlendirilmiş kobordizm halkası | @sec:cobd-groups |
| $H(f)$ | bir $f \colon S^{2n-1} \to S^n$ dönüşümünün Hopf değişmezi | @sec:cobd-framed |
| $\pi_n(X)$ | $S^n \to X$ dönüşümlerinin homotopi sınıfları, burada $X$ küreleri için | @sec:cobd-framed |
| $\delta(K, v)$ | çatılı bir $K$ kenetinin $v$ çatısıyla $\mathbb{Z}/2$ içindeki sayısı | @sec:cobd-framed |
| $\mathrm{Th}(E)$ | bir $E$ vektör demetinin Thom uzayı | @sec:cobd-thom |
| $T_{k,N}$ | $\mathbb{R}^N$ içindeki $k$-düzlemlerin Thom uzayı | @sec:cobd-thom |
| $c_M$ | bir $M$ altmanifoldundan gelen, Thom uzayına giden dönüşüm | @sec:cobd-thom |
| $Q_M$ | kapalı yönlendirilmiş bir $M$ manifoldunun orta kohomolojisi üzerindeki form | @sec:cobd-numbers |
| $\sigma(M)$ | kapalı yönlendirilmiş bir $M$ manifoldunun imzası | @sec:cobd-numbers |
