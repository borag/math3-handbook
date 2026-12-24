---
title: "Özet"
source: content/N11-elliptic-equations/09-de-giorgi-nash-moser/summary.md
source_hash: "387c3bef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Yalnızca sınırlı, ölçülebilir ve eliptik olan bir $A$ matrisi için bir çözüm, $\alpha = \sqrt{a_0 / a_1}$ ile $r^\alpha \cos \theta$ ölçüsünde pürüzlü olabilir (@prop:edg-sharp-exponent). Hiçbir üs bütün $A$'lar için birden doğru olamaz.
- Caccioppoli eşitsizliği her $k$ yüksekliğinde $(u - k)_+$ için geçerlidir (@lem:edg-caccioppoli). Sobolev eşitsizliğiyle birlikte $y_{j+1} \le K b^j y_j^{1+\beta}$ indirgeme bağıntısını verir ve $y_0$ küçükse $y_j \to 0$'dır (@lem:edg-fast-convergence). Demek ki bir alt çözüm, $2$ mertebeli ortalamasının bir katıyla sınırlıdır (@thm:edg-bounded).
- Enerjisi sonlu olan bir fonksiyon, bir düzeyden ötekine her basamak için bedel öder (@lem:edg-isoperimetric). Demek ki bir $w$ alt çözümü için $w \le 1$ ise ve belirli büyüklükte bir parça üzerinde $w \le 0$ ise daha küçük yuvarda $w \le 1 - \eta$'dır (@lem:edg-oscillation).
- Her zayıf çözüm Hölder süreklidir ve üs yalnızca $n$, $q$, $a_0$ ve $a_1$'e bağlıdır (@thm:edg-holder). Salınım, yuvardan yuvara sabit bir parçasını yitirir.
- Bir $u \ge 0$ üst çözümü, $0 < p < \frac{n}{n-2}$ için $m_p(u, B_{R/2}) \le C \inf_{B_{R/2}} u$'yu (@thm:edg-weak-harnack), bir $u \ge 0$ çözümü $\max_K u \le C \min_K u$'yu sağlar (@thm:edg-harnack). $\mathbb{R}^n$ üzerinde alttan sınırlı bir çözüm sabittir (@cor:edg-liouville).
- $U$'nun tümleyeni, her sınır noktası çevresindeki her küçük yuvarın sabit bir parçasını dolduruyorsa sınır değerleri Hölder sürekli olan çözümler $\bar U$ üzerinde Hölder süreklidir (@thm:edg-boundary). Özfonksiyonlar her sınırlı bölgede sınırlıdır (@prop:edg-eigenfunctions).
- $a_0 I \le D^2 G \le a_1 I$ olan pürüzsüz $G$ için $\operatorname{div} \nabla G(\nabla u) = 0$'ın zayıf çözümleri pürüzsüzdür (@thm:edg-smooth).
- Her $A$ için Green fonksiyonu $|x - y|^{2-n}$'nin bir katı ile bir başka katı arasındadır ve düzenli sınır noktaları $\Delta$'nınkilerdir (@sec:edg-green kısmında ifade edildi).
- Küçük ölçekli periyodik bir karışım, tek bir sabit $\bar A$ matrisi gibi davranır (@prop:edg-homogenization). Harmonik ortalama ile aritmetik ortalama arasındadır ve $a$ ile $b$'nin dama tahtası $\sqrt{ab}$ verir (@prop:edg-checkerboard).
- Yüzlerde harmonik ortalamayla ısıyı dengeleyen bir çözücü her desen için işe yarar (@alg:edg-oscillation, @alg:edg-cell).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $m_p(v, E)$ | bir $v$ fonksiyonunun $E$ kümesi üzerindeki $p$ mertebeli ortalaması | @eq:edg-mean |
| $\delta$ | $1 - n/q$ sayısı; burada $q$ verilerin üssüdür | @sec:edg-bounded |
| $N_R$ | $f - \operatorname{div} F$ sağ tarafının $R$ yarıçaplı yuvar üzerindeki, ölçekten bağımsız büyüklüğü | @sec:edg-bounded |
| $\omega(r)$ | bir fonksiyonun $r$ yarıçaplı yuvardaki salınımı, supremumu eksi infimumu | @sec:edg-oscillation |
| $\chi$ | Moser yinelemesinde iki kuvvet arasındaki $n/(n - 2)$ çarpanı, $n = 2$ için 1'in üstünde herhangi bir sayı | @sec:edg-harnack |
| $\Phi_A$ | sabit simetrik bir $A$ matrisi için $-\operatorname{div}(A \nabla u)$'nun temel çözümü | @sec:edg-green |
| $G_A(x, y)$ | $-\operatorname{div}(A \nabla u)$ operatörünün Green fonksiyonu | @sec:edg-green |
| $\operatorname{cap}_A(E)$ | kompakt $E$ kümesinin $A$ matrisi için kapasitesi, $E$ üzerinde en az 1 olan bir fonksiyonun en küçük enerjisi | @sec:edg-green |
| $p_t(x, y)$ | $\operatorname{div}(A \nabla u)$ operatörünün ısı çekirdeği | @sec:edg-green |
| $H_{\mathrm{per}}^1$ | her değişkende periyodu 1 olan ve her yuvarın $H^1$'inde olan fonksiyonlar | @sec:edg-homogenization |
| $\chi_e$ | bir karışımın bir hücresinde $e \cdot y$ doğrusal fonksiyonunun periyodik düzeltmesi | @sec:edg-homogenization |
| $\bar A$ | periyodik bir $A$ matrisinin homojenleştirilmiş katsayısı | @sec:edg-homogenization |
