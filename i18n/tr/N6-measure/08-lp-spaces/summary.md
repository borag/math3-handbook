---
title: Özet
source: content/N6-measure/08-lp-spaces/summary.md
source_hash: "3bfa5ce2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $1 \le p < \infty$ için $f$'nin büyüklüğü $\lVert f \rVert_p = (\int |f|^p \, d\mu)^{1/p}$ ile verilir ve $\lVert f \rVert_\infty$, $|f|$'nin esas supremumudur (@def:lsp-norm, @def:lsp-ess-sup). $L^p(\mu)$ uzayı, $\lVert f \rVert_p < \infty$ olan fonksiyonları içerir. Hemen her yerde eşit olan iki fonksiyon eşit sayılır (@def:lsp-space). Sayma ölçüsü için bu uzay $\ell^p$'dir.
- $1 < p < \infty$ olmak üzere $p$ ve $q$ eşlenik ise Young eşitsizliği $ab \le \frac{a^p}{p} + \frac{b^q}{q}$, Hölder eşitsizliğini $\int |fg| \le \lVert f \rVert_p \lVert g \rVert_q$ verir. Bundan da Minkowski eşitsizliği $\lVert f + g \rVert_p \le \lVert f \rVert_p + \lVert g \rVert_p$ çıkar (@prop:lsp-young-ab, @thm:lsp-holder, @thm:lsp-minkowski). Jensen eşitsizliği bir olasılık ölçüsü için geçerlidir (@prop:lsp-jensen). Sonlu bir ölçü uzayında $p < r$ için $L^r \subseteq L^p$ olur ve $\ell^p \subseteq \ell^r$ olur (@prop:lsp-inclusions).
- Her $L^p$ tamdır ve $L^p$ içinde yakınsayan bir dizinin hemen her yerde yakınsayan bir alt dizisi vardır (@thm:lsp-riesz-fischer). $p < \infty$ için basit fonksiyonlar, basamak fonksiyonları ve kompakt destekli sürekli fonksiyonlar $L^p(\mathbb{R}^n)$ içinde yoğundur ve öteleme süreklidir (@thm:lsp-dense, @prop:lsp-translation).
- $L^p$ içinde yakınsama ölçüde yakınsamayı verir. Sonlu bir ölçü uzayında hemen her yerde yakınsama da ölçüde yakınsamayı verir. Ölçüde yakınsama, hemen her yerde yakınsayan bir alt dizi verir. $L^p$ içinde bir baskın fonksiyonla birlikte hemen her yerde yakınsama ise $L^p$ içinde yakınsamayı verir. Daktilo, iğneler, platolar ve kaçan tümsekler, başka hiçbir okun genel olarak geçerli olmadığını gösterir (@def:lsp-in-measure, @prop:lsp-modes, @prop:lsp-riesz-subsequence).
- $\lVert f * g \rVert_p \le \lVert f \rVert_1 \lVert g \rVert_p$ olur (@prop:lsp-young-convolution). Bir $\varphi_\varepsilon$ yumuşatıcısı $g$'yi yumuşatır ve $p < \infty$ için $L^p$ içinde $g * \varphi_\varepsilon \to g$ olur (@def:lsp-mollifier, @prop:lsp-mollify, @alg:lsp-mollify).
- $L^2$ bir Hilbert uzayıdır. Boş olmayan kapalı bir dışbükey kümede her noktanın kendisine en yakın tek bir noktası vardır (@thm:lsp-projection) ve $L^2$ üzerindeki her sınırlı doğrusal fonksiyonel $f \mapsto \langle f, g \rangle$ biçimindedir (@prop:lsp-l2-functional).
- $p < \infty$ için $L^p(\mathbb{R}^n)$'nin bir kümesi, ancak ve ancak sınırlıysa, ötelemeleri düzgün biçimde yakınsa ve kuyrukları düzgün biçimde küçükse tümüyle sınırlıdır (@thm:lsp-kolmogorov-riesz).
- Bir olasılık için $\lVert X \rVert_p$ normları $p$ ile artar, olasılıkta yakınsama ölçüde yakınsamadır ve büyük sayılar zayıf yasası $L^2$ içinde yakınsamadır (@sec:lsp-link-p1).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\lVert f \rVert_p$ | $1 \le p \le \infty$ için $f$'nin $L^p$ normu | @sec:lsp-norms |
| $\operatorname*{ess\,sup} \lvert f \rvert$ | $\lvert f \rvert$'nin esas supremumu | @sec:lsp-norms |
| $L^p(\mu)$ | $\lVert f \rVert_p < \infty$ olan fonksiyonların, hemen her yerde eşit olanlar bir sayılarak oluşturduğu uzay | @sec:lsp-norms |
| $\tau_h f$ | $x \mapsto f(x + h)$ ötelemesi | @sec:lsp-dense |
| $\varphi_\varepsilon$ | $\varepsilon^{-n} \varphi(x / \varepsilon)$ yumuşatıcısı | @sec:lsp-convolution |
| $\langle f, g \rangle$ | $L^2(\mu)$'nün $\int f g \, d\mu$ iç çarpımı | @sec:lsp-hilbert |
