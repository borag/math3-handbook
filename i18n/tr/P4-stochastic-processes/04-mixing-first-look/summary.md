---
title: "Özet"
source: content/P4-stochastic-processes/04-mixing-first-look/summary.md
source_hash: "6e872f27"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $d(t)$ uzaklığı, başlangıçlar üzerinden, $\pi$'ye en büyük toplam varyasyon uzaklığıdır. İki başlangıç arasındaki $\bar d(t)$ uzaklığı alt çarpımsaldır, dolayısıyla $\frac12$'nin altındaki bir düzey daha alçak bütün düzeyleri denetler (@prop:mixt-submultiplicative, @eq:mixt-levels).
- Bir zincirin tembel biçimi en az $\frac12$ olasılıkla yerinde kalır. Aperiyodiktir ve tersinir olanının negatif özdeğeri yoktur (@def:mixt-lazy, @lem:mixt-eigenvalues-range).
- Zincirin iki kopyası $T_{x, y}$ anından itibaren uyuşuyorsa $d(t) \le \max \mathbb{P}(T_{x, y} > t)$'dir (@thm:mixt-coupling-bound). Döngü üzerindeki tembel yürüyüş $n^2$ mertebesinde adıma, hiperküp üzerindeki ise en çok $n \log n + O(n)$ adıma ihtiyaç duyar (@prop:mixt-cycle, @prop:mixt-hypercube).
- Bir güçlü durağanlık zamanında durum durağandır ve zamandan bağımsızdır. Bu zamanın kuyruk olasılığı ayrılma uzaklığını ve onunla birlikte $d(t)$'yi sınırlar (@thm:mixt-sst-bound).
- Üstten rastgele yere karma yaklaşık $n \log n$ adıma ihtiyaç duyar (@prop:mixt-top-to-random). Bir iki desteli karma ve tersi aynı hızla karışır ve doğum günü sınırı gereğince 52 kart için 13 iki desteli karma yeter (@lem:mixt-inverse, @prop:mixt-riffle-sst).
- Bayer ve Diaconis'in formülü kesin uzaklığı verir: 8 iki desteli karma onu $\frac14$'ün altına indirir (@prop:mixt-bayer-diaconis).
- Tersinir ve aperiyodik bir zincir için $t_{\mathrm{mix}}(\varepsilon)$, $\log \frac{1}{2 \varepsilon}$ ve $\log \frac{1}{\varepsilon \pi_{\min}}$ çarpanları dışında, $t_{\mathrm{rel}} - 1$ ile $t_{\mathrm{rel}}$ arasındadır (@thm:mixt-spectral-bounds).
- Zincirin nadiren terk ettiği bir küme onu yavaşlatır ve tersinir bir zincir için $\frac12 \Phi_*^2 \le \gamma \le 2 \Phi_*$'dır (@prop:mixt-bottleneck, @thm:mixt-cheeger). Birbirinden ayrı iki tepesi olan bir Metropolis zinciri buna bir örnektir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $d(t)$ | $X_t$'nin dağılımının $\pi$'ye en büyük uzaklığı | @sec:mixt-distance |
| $\bar d(t)$ | iki başlangıçtan dağılımlar arasındaki en büyük uzaklık | @sec:mixt-distance |
| $t_{\mathrm{mix}}(\varepsilon)$ | $\varepsilon$ düzeyindeki karışma zamanı | @sec:mixt-distance |
| $T_{x, y}$ | iki kopyanın ondan itibaren uyuştuğu an | @sec:mixt-coupling |
| $\tau$ | bir güçlü durağanlık zamanı | @sec:mixt-sst |
| $s(t)$ | ayrılma uzaklığı | @sec:mixt-sst |
| $a(n, r)$ | $n$ kartın $r$ yükselen dizisi olan sıralarının sayısı | @sec:mixt-riffle |
| $\langle f, g \rangle_\pi$ | fonksiyonların $\pi$ ağırlıklı iç çarpımı | @sec:mixt-spectral |
| $\lambda_j$ | $P$'nin azalan sıradaki özdeğerleri | @sec:mixt-spectral |
| $\gamma, \gamma_*$ | spektral aralık ve mutlak spektral aralık | @sec:mixt-spectral |
| $t_{\mathrm{rel}}$ | $1/\gamma_*$ gevşeme zamanı | @sec:mixt-spectral |
| $\pi_{\min}$ | $\pi$'nin en küçük değeri | @sec:mixt-spectral |
| $Q(A, B)$ | $A$'dan $B$'ye durağan akış | @sec:mixt-conductance |
| $\Phi(A)$ | bir durum kümesinin iletkenliği | @sec:mixt-conductance |
| $\Phi_*$ | bir zincirin iletkenliği | @sec:mixt-conductance |
| $\mathcal{E}(f)$ | $f$'nin durağan bir adımdaki değişiminin karesinin ortalamasının yarısı | @sec:mixt-conductance |
