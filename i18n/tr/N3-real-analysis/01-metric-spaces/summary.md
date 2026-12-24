---
title: Özet
source: content/N3-real-analysis/01-metric-spaces/summary.md
source_hash: "7a0f4c59"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir $X$ kümesi üzerindeki metrik, $d(x, y) \ge 0$ olan, eşitliği yalnızca $x = y$ için sağlayan, $d(x, y) = d(y, x)$ olan ve $d(x, z) \le d(x, y) + d(y, z)$ üçgen eşitsizliğini sağlayan bir $d$ fonksiyonudur (@def:ms-metric-space). Metrik uzay, bir metrikle donatılmış bir kümedir. Ters üçgen eşitsizliği $|d(x, z) - d(y, z)| \le d(x, y)$ bundan çıkar (@prop:ms-reverse-triangle).
- Bir küme birçok metrik taşır. Düzlemde $d_1$, $d_2$ ve $d_\infty$ vardır ve $d_\infty \le d_2 \le d_1 \le 2 d_\infty$ olur. Her kümenin ayrık metriği vardır, bir metrik uzayın her parçası bir alt uzaydır ve kürenin büyük çember uzaklığı vardır.
- Dizilerin $\ell^1$, $\ell^2$ ve $\ell^\infty$ uzayları ile düzgün uzaklıkla donatılmış sınırlı fonksiyonların $B(X)$ uzayı metrik uzaylardır (@thm:ms-cauchy-schwarz-sequences, @thm:ms-uniform-distance). $C[a, b]$ üzerinde iki grafik arasındaki alan da bir metriktir.
- Hamming uzaklığı iki kelimenin farklı olduğu yerleri sayar, düzenleme uzaklığı ise bir dizgiyi başka bir dizgiye çeviren düzenlemeleri sayar (@thm:ms-edit-distance). Bir tablo, düzenleme uzaklığını $mn$ ile orantılı sürede hesaplar (@alg:ms-edit-distance). En küçük uzaklığı $2e + 1$ olan bir kod $e$ hatayı düzeltir ve paketleme sınırı kodun büyüklüğünü sınırlar (@thm:ms-packing-bound).
- $\mathbb{Q}$ üzerindeki $p$-adik uzaklık $|x - y|_p$ bir ultrametriktir. Bir ultrametrik uzayda her üçgen ikizkenardır, bir yuvarın her noktası onun merkezidir ve iki yuvar ya ayrıktır ya da iç içedir (@thm:ms-ultrametric-balls).
- Açık ve kapalı yuvarlar $B(x, r)$ ve $\overline{B}(x, r)$ birçok biçim alır. Bir küme bir yuvarın içinde kalıyorsa sınırlıdır ve bu, ancak ve ancak çapı sonluysa gerçekleşir. Bir noktanın bir kümeye uzaklığı $d(x, A)$, $|d(x, A) - d(y, A)| \le d(x, y)$ eşitsizliğini sağlar (@prop:ms-distance-to-set-lipschitz).
- İzometri, uzaklıkları koruyan örten bir dönüşümdür. $\mathbb{R}$'nin izometrileri $x \mapsto \pm x + c$ dönüşümleridir. $X \times Y$ üzerindeki çarpım metrikleri çarpanlarla karşılaştırılabilir ve karşılaştırılabilir metriklerin sınırlı kümeleri aynıdır (@prop:ms-product-metric).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $d(x, y)$ | bir metrik uzayın iki noktası arasındaki uzaklık, metriğinin değeri; $d(x, A)$, bir $x$ noktasının bir $A$ kümesine uzaklığıdır, yani $A$ içindeki $a$ noktaları üzerinden $d(x, a)$ uzaklıklarının infimumudur | @sec:ms-metric-spaces |
| $\ell^p$ | $\sum_k \lvert x_k \rvert^p$ sonlu olan gerçek $x$ dizilerinin $p$-normuyla donatılmış uzayı; $\ell^\infty$ sınırlı dizilerin uzayıdır | @sec:ms-function-spaces |
| $d_H(u, v)$ | aynı uzunluktaki iki kelimenin Hamming uzaklığı, farklı oldukları yerlerin sayısı | @sec:ms-hamming |
| $d_E(s, t)$ | iki dizginin düzenleme uzaklığı, birini ötekine çeviren en az sayıda ekleme, silme ve değiştirme | @sec:ms-hamming |
| $v_p(x)$ | sıfırdan farklı bir $x$ rasyonel sayısının $p$-adik değerlemesi, $x$ içindeki $p$ asalının üssü | @sec:ms-p-adic |
| $\lvert x\rvert_p$ | bir $x$ rasyonel sayısının $p$-adik mutlak değeri; $x \ne 0$ iken $p^{-v_p(x)}$'e, $x = 0$ iken $0$'a eşittir | @sec:ms-p-adic |
| $B(x, r)$ | bir metrik uzayın $x$ noktası çevresindeki $r$ yarıçaplı açık yuvar; $B(X)$, bir $X$ kümesi üzerindeki sınırlı gerçek fonksiyonların düzgün uzaklıklı uzayıdır | @sec:ms-balls |
| $\overline{B}(x, r)$ | bir metrik uzayın $x$ noktası çevresindeki $r$ yarıçaplı kapalı yuvar | @sec:ms-balls |
| $\operatorname{diam} A$ | bir metrik uzayın $A$ kümesinin çapı, iki noktası arasındaki uzaklıkların supremumu | @sec:ms-balls |
