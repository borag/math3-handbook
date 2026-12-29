---
title: "Özet"
source: content/G14-cohomology-of-schemes/06-riemann-roch-curves/summary.md
source_hash: "8d6ba7a2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Rankı $r$ olan bir vektör demetinin derecesi $\deg\mathcal{E} = \chi(\mathcal{E}) - r\chi(\mathcal{O}_C)$'dir. Toplamsaldır ve $\deg\mathcal{O}_C(D) = \dim_k\Gamma(D, \mathcal{O}_D)$'dir (@thm:rrcv-degree). Sonlu bir morfizma onu kendi derecesiyle çarpar (@prop:rrcv-pullback). Bir doğru demeti ancak ve ancak her bileşen üzerindeki derecesi pozitif ise boldur (@prop:rrcv-ample).
- Her projektif eğri üzerinde $h^0(\mathcal{E}) - \dim_k\operatorname{Hom}(\mathcal{E}, \omega^\circ) = \deg\mathcal{E} + r(1 - p_a)$'dır. $\omega^\circ$ tersinir ise derecesi $2p_a - 2$'dir (@thm:rrcv-riemann-roch). Cinsi $g$ olan pürüzsüz bir eğri için bu, $h^0(D) - h^0(K - D) = \deg D + 1 - g$'dir.
- Cinsi $g$ olan pürüzsüz bir eğri üzerinde derecesi en az $2g$ olan bir doğru demeti global üreteçlidir ve $2g + 1$ derecesinden başlayarak çok boldur (@thm:rrcv-embedding).
- Cinsi $0$ olan pürüzsüz bir eğri bir koniktir. Bir rasyonel noktası varsa $\mathbb{P}^1$'dir (@prop:rrcv-genus-zero). Cinsi $1$ olan ve bir rasyonel noktası olan bir eğri pürüzsüz bir düzlem kübiğidir ve noktaları $\operatorname{Pic}^0(E)$ grubunu oluşturur (@prop:rrcv-genus-one).
- Tekil bir nokta aritmetik cinse $\delta_P$ ekler (@prop:rrcv-singular-genus). Bir düğüm Picard grubuna $k^\times$, bir sivri nokta ise $k$ ekler (@thm:rrcv-singular-picard). Bir düğümde $\omega^\circ$'nin kesitlerinin basit kutupları vardır ve bunların rezidüleri birbirinin ters işaretlisidir (@prop:rrcv-nodal-dualizing).
- Mükemmel bir cisim üzerindeki pürüzsüz ve geometrik olarak bağlantılı eğriler arasında, derecesi $n$ olan sonlu ayrılabilir bir morfizma için $2g_C - 2 = n(2g_D - 2) + \sum_P d_P\deg P$'dir (@thm:rrcv-hurwitz). Burada dallanma uysal ise $d_P = e_P - 1$, vahşi ise $d_P \geq e_P$'dir (@prop:rrcv-different). $m$, $p$ karakteristiği ile aralarında asal ise $y^p - y = x^m$ eğrisinin cinsi $(p-1)(m-1)/2$'dir (@ex:rrcv-artin-schreier).
- Bir özel bölen için $h^0(D) - 1 \leq \frac{1}{2}\deg D$'dir. Eşitlik yalnızca $0$, $K$ ve bir boyutlu hipereliptik doğrusal sistemin katları için geçerlidir (@thm:rrcv-clifford).
- $g \geq 2$ için $\Omega_C$'nin kesitleri $C$'yi ancak ve ancak $C$ hipereliptik değilse $\mathbb{P}^{g-1}$'e gömer (@thm:rrcv-canonical). $g = 3$ ve $g = 4$ için kanonik eğriler, tipleri $(4)$ ve $(2, 3)$ olan pürüzsüz tam kesişimlerdir (@prop:rrcv-low-genus).
- Düzenli bir eğri üzerindeki her vektör demetinin, doğru demetleriyle bir filtrasyonu vardır (@prop:rrcv-filtration). Cinsi $1$ olan bir eğri üzerinde, rankı $2$ ve derecesi $0$ olan, doğru demetlerinin bir toplamı olmayan bir $\mathcal{F}_2$ vektör demeti vardır (@prop:rrcv-elliptic-extension).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\deg\mathcal{E}$ | bir eğri üzerindeki yerel serbest bir demetin derecesi | @sec:rrcv-degree |
| $e_P$ | bir morfizmanın $P$'deki dallanma indeksi | @sec:rrcv-degree |
| $K$ | bir kanonik bölen | @sec:rrcv-riemann-roch |
| $h^i(D)$ | $H^i(C, \mathcal{O}_C(D))$'nin boyutu | @sec:rrcv-riemann-roch |
| $D \sim E$ | doğrusal denklik, $\mathcal{O}_C(D) \cong \mathcal{O}_C(E)$ | @sec:rrcv-riemann-roch |
| $\operatorname{Pic}^0(E)$ | cinsi $1$ olan bir eğri üzerinde, derecesi $0$ olan sınıfların grubu | @sec:rrcv-embedding |
| $\widetilde{C}$ | indirgenmiş bir $C$ eğrisinin normalleştirmesi | @sec:rrcv-singular |
| $\delta_P$ | $\widetilde{\mathcal{O}}_P/\mathcal{O}_{C, P}$'nin boyutu | @sec:rrcv-singular |
| $d_P$ | $P$'deki diferentin üssü | @sec:rrcv-hurwitz |
| $R$ | $\sum_P d_PP$ dallanma böleni | @sec:rrcv-hurwitz |
| $\varphi_K$ | $\Omega_C$'nin kesitleriyle verilen, $\mathbb{P}^{g-1}$'e giden morfizma | @sec:rrcv-canonical |
| $\mathcal{F}_2$ | $\mathcal{O}_E$'nin $\mathcal{O}_E$ ile parçalanmayan genişlemesi | @sec:rrcv-bundles |
