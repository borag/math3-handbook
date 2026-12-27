---
title: Özet
source: content/D7-extremal-combinatorics/02-erdos-stone-simonovits/summary.md
source_hash: "4a2e78b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\operatorname{ex}(n, \mathcal{H})/\binom{n}{k}$ oranı $n$ ile artmaz; bu yüzden $\pi(\mathcal{H})$ Turán yoğunluğu vardır ve her $\operatorname{ex}(m, \mathcal{H})$ değeri onun için bir üst sınır verir (@prop:esst-density-exists).
- Aşırı doygunluk: yoğunluğu en az $\pi(\mathcal{H}) + \varepsilon$ olan ve $n$ değeri büyük olan bir hiperçizge, $\mathcal{H}$'nin en az $\delta n^{v(\mathcal{H})}$ kopyasını içerir; burada $\delta > 0$ sayısı $\mathcal{H}$'ye ve $\varepsilon$'a bağlıdır (@thm:esst-supersaturation).
- Büyük $n$ için $n^{k - 1/t^{k-1}}$ sayısından fazla ayrıt, her sınıfında $t$ köşe olan bir tam $k$-parçalı hiperçizgeyi zorunlu kılar (@thm:esst-erdos-partite). Demek ki $k$-parçalı hiperçizgelerin yoğunluğu 0'dır.
- Bir şişirme, hiperçizgenin kendisiyle aynı yoğunluğa sahiptir (@thm:esst-blowup). Bu, Turán teoremiyle birlikte Erdős-Stone teoremini (@thm:esst-erdos-stone) ve en az bir ayrıtı olan her $H$ çizgesi için $\pi(H) = 1 - 1/(\chi(H) - 1)$ eşitliğini verir.
- $(1 - \frac{1}{r} + \varepsilon) \frac{n^2}{2}$ ayrıtla parçaların büyüklüğü $c \log n$ olabilir (@thm:esst-log) ve bir rastgele çizge, $\log n$ mertebesinin en iyisi olduğunu gösterir (@prop:esst-log-sharp).
- $C_4$ içermeyen bir çizge ile bir eşlemenin birleştirmesi hiçbir oktahedron içermez; bu yüzden $\operatorname{ex}(n, K_{2,2,2})$ en az $\frac{n^2}{4}$ artı bir sabit çarpı $n^{3/2}$ kadardır (@thm:esst-octahedron).
- $K_4^{(3)}$ için Turán'ın kuruluşu ve de Caen'in iki yoldan sayması $\frac{5}{9} \le \pi(K_4^{(3)}) \le \frac{2}{3}$ verir (@prop:esst-turan-construction ve @thm:esst-decaen). Kesin değer çözülmemiş bir problemdir.
- Hiçbir $k$-düzgün hiperçizgenin Turán yoğunluğu 0 ile $k!/k^k$ arasında (uçlar hariç) değildir (@cor:esst-jump). Çizgeler için $[0, 1)$ içindeki her sayı bir sıçramadır. $k \ge 3$ için bu yanlıştır ve $\frac{2}{9}$ sayısının $k = 3$ için bir sıçrama olup olmadığı çözülmemiştir.
- Küçük bir $m$ için yapılan bir arama ve yuvarlamalı ortalama (@alg:esst-average), $\pi(K_4^{(3)}) < 0.6260$ sınırını $\operatorname{ex}(7, K_4^{(3)}) = 23$ eşitliğinden verir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{ex}(n, \mathcal{H})$ | $n$ köşeli, $\mathcal{H}$ içermeyen bir $k$-düzgün hiperçizgenin en büyük ayrıt sayısı | @sec:esst-density |
| $\pi(\mathcal{H})$ | bir hiperçizgenin Turán yoğunluğu | @sec:esst-density |
| $K^{(k)}(t)$ | her sınıfında $t$ köşe olan tam $k$-parçalı hiperçizge | @sec:esst-partite |
| $\mathcal{H}(t)$ | $\mathcal{H}$'nin, her köşenin $t$ kopyasıyla elde edilen şişirilmesi | @sec:esst-blowup |
| $K_{r+1}(t)$ | her birinin büyüklüğü $t$ olan $r + 1$ parçadan oluşan tam çok parçalı çizge | @sec:esst-opening |
| $K_s^{(k)}$ | $s$ köşeli, bütün $k$-kümeleri ayrıt olan $k$-düzgün hiperçizge | @sec:esst-tetrahedron |
