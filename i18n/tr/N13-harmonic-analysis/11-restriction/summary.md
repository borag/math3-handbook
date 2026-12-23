---
title: "Özet"
source: content/N13-harmonic-analysis/11-restriction/summary.md
source_hash: "a27a0640"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $\lVert \hat f \rVert_{L^q(\mu)} \le C \lVert f \rVert_p$ sınırı, $\hat f$'nin bir yüzey üzerindeki değerlerini verir (@def:hrs-restriction). Bir hiperdüzlem için yalnızca $p = 1$ için geçerlidir (@prop:hrs-hyperplane).
- $q = 2$ için $R$, $E$ ve $f \mapsto f * \check\mu$ için olan sınırlar denktir (@lem:hrs-tt-star).
- Küre üzerindeki $1$ sabiti $p < \frac{2n}{n+1}$ koşulunu verir. Küçük bir takke ve dual tüpü $\frac{n+1}{p'} \le \frac{n-1}{q}$ verir (@prop:hrs-knapp).
- Gauss eğriliği $0$'dan farklı olan bir yüzey ve $q = 2$ için sınır tam olarak $1 \le p \le \frac{2(n+1)}{n+3}$ için geçerlidir (@thm:hrs-stein-tomas). İspat çekirdeği tek bir değişken boyunca keser, her dilimde interpolasyon yapar ve dilimleri Hardy-Littlewood-Sobolev eşitsizliğiyle toplar.
- $\partial_t u = i\Delta u$ için $u$'nun, $q = \frac{2(n+2)}{n}$ olmak üzere, $L^q(\mathbb{R}^{n+1})$'deki normu en çok $C \lVert f \rVert_2$'dir (@thm:hrs-strichartz). En iyi sabitler $n = 1$ için $12^{-1/12}$ ve $n = 2$ için $2^{-1/2}$'dir.
- Düzlemde eğriliği olan eğriler için sınır $p < \frac43$ ve $q \le \frac{p'}{3}$ için geçerlidir (@thm:hrs-plane).
- $p \le \frac{2(n+1)}{n+3}$ için ve eşlenik üsler için, $a > a(p)$ mertebeli Bochner-Riesz ortalamaları $L^p$ üzerinde sınırlıdır (@thm:hrs-bochner-riesz).
- $P$'nin frekansları tek bir çember üzerindeki tam sayı noktalarıysa $\lVert P \rVert_4 \le 3^{1/4} \lVert P \rVert_2$'dir (@thm:hrs-zygmund).
- @alg:hrs-extension çember üzerindeki $Eg$'yi bir toplamla, @alg:hrs-energy ise $L^4$ normunun dördüncü kuvvetini sayarak hesaplar.

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $Rf$ | $\hat f$'nin bir yüzeye kısıtlaması | @sec:hrs-tt-star |
| $Eg$ | bir yüzey üzerindeki $g$ fonksiyonunun genişletilmişi | @sec:hrs-tt-star |
| $\check\mu$ | bir $\mu$ ölçüsünün ters dönüşümü | @sec:hrs-tt-star |
| $S_\delta$ | birim küre üzerinde yarıçapı $\delta$ olan bir takke | @sec:hrs-necessary |
| $B_R^a f$ | $R$ yarıçaplı, $a$ mertebeli Bochner-Riesz ortalaması | @sec:hrs-bochner-riesz |
| $m_a$, $K_a$ | birim yuvar üzerindeki $(1 - \lvert \xi \rvert^2)^a$ çarpanı ve çekirdeği | @sec:hrs-bochner-riesz |
