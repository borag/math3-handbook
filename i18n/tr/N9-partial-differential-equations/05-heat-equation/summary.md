---
title: "Özet"
source: content/N9-partial-differential-equations/05-heat-equation/summary.md
source_hash: "5d09b15f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $u(x, t)$, $u_t = \Delta u$ denklemini çözüyorsa $u(\lambda x, \lambda^2 t)$ de çözer. $K_t$ ısı çekirdeği, integrali $1$ olan benzerlik çözümüdür (@def:pht-similarity, @prop:pht-kernel).
- $|g| \le Ae^{a|x|^2}$ olan veriler için $K_t * g$ fonksiyonu $0 < t < \frac{1}{4a}$ için, $g$ sınırlı ise bütün $t > 0$ için, pürüzsüz bir çözümdür. $g$ sürekli ise yerel düzgün olarak $g$'ye yakınsar (@thm:pht-cauchy).
- Sınırlı bir kümenin dışında $0$ olan bir başlangıç her yerde hemen etki eder, ama etkisi $\sqrt t$'den çok daha büyük uzaklıklarda çok küçüktür (@def:pht-infinite-speed). İntegrallenebilir veriler için sonunda yalnızca toplam miktar önemlidir (@prop:pht-decay).
- Bir $f$ kaynağı, $s$ anında $f(\cdot, s)$ ile başlayan çözümlerin $s$ üzerinden integralini ekler. $f$ ve $x$'e göre birinci türevleri sürekli ve sınırlı ise bu bir çözümdür (@thm:pht-duhamel).
- Bir yarı doğru üzerinde tek ya da çift fonksiyona genişletme kullanılır. Sabit sıcaklıkta bir duvar $\operatorname{erf}\big( \frac{x}{\sqrt{4kt}} \big)$ verir (@prop:pht-half-line), periyodik bir yüzey sıcaklığı ise geciken, sönümlü bir dalga verir (@prop:pht-cellar).
- Sınırlı bir küme üzerinde bir çözümün en büyük değeri parabolik sınır üzerindedir (@thm:pht-maximum). Demek ki çözümler biriciktir ve karşılaştırılabilir (@cor:pht-uniqueness-bounded).
- $\mathbb{R}^n$ üzerinde aynısı, $u \le Ae^{a|x|^2}$ olan fonksiyonlar için geçerlidir (@thm:pht-growth). $|u|$ için böyle bir sınırı olan çözümler sınıfında Cauchy problemi iyi konulmuştur (@cor:pht-well-posed). Bir sınır olmadan sonsuz çoklukta çözümü vardır (@thm:pht-tychonoff).
- Her çözüm, içeride, $(x, t)$'ye göre pürüzsüz ve $x$'e göre analitiktir (@prop:pht-interior). Demek ki verilerin çoğunun zamanda geriye doğru çözümü yoktur.
- Açık şema bir uzay boyutunda $\tau \le \frac{h^2}{2}$ için (@prop:pht-explicit), kapalı şema ise bütün $\tau$'lar için (@prop:pht-implicit) kararlıdır. Pürüzsüz çözümler için ikisinin de maksimum normundaki hatası $\tau + h^2$ mertebesindedir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $K_t$ | $\mathbb{R}^n$ üzerinde $t$ anındaki ısı çekirdeği | @sec:pht-opening |
| $T_a$ | büyüme sabiti $a$ olan verilerin bir çözümünün olduğu zamanların sonu, $1/(4a)$ | @sec:pht-cauchy |
| $\operatorname{erf}$ | hata fonksiyonu | @sec:pht-cauchy |
| $U_T$ | $U \times (0, T]$ uzay-zaman silindiri | @sec:pht-maximum |
| $\Gamma_T$ | silindirin parabolik sınırı | @sec:pht-maximum |
| $\Phi_S$ | $S$ anında sonsuz olan karşılaştırma fonksiyonu | @sec:pht-growth |
| $\mathcal{E}_T$ | $[0, T]$ üzerinde, $B e^{b \lvert x \rvert^2}$ biçiminde bir sınırı olan çözümler | @sec:pht-growth |
| $\varphi$ | düz fonksiyon: $t > 0$ için $\exp(-1/t^2)$, $t \le 0$ için 0 | @sec:pht-tychonoff |
| $\lambda$ | zamandaki adımın, uzaydaki adımın karesine oranı | @sec:pht-schemes |
| $U_j^k$ | şemanın $x = jh$'de, zamandaki adımın $k$ katı olan anda hesapladığı değer | @sec:pht-schemes |
