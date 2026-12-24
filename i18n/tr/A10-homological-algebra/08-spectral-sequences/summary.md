---
title: "Özet"
source: content/A10-homological-algebra/08-spectral-sequences/summary.md
source_hash: "60293f7f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir spektral dizi, $E_r$ sayfalarının bir listesidir. $d_r$ diferansiyeli $(p, q)$'dan $(p + r, q - r + 1)$'e gider ve $E_{r+1}$, $E_r$'nin kohomolojisidir (@def:spsq-spectral-sequence).
- Bütün sayfalar ilk sayfanın alt bölümleridir. $Z_r$ koçevrimleri küçülür, $B_r$ kosınırları büyür (@prop:spsq-cycles-boundaries). Birinci bölgede her konum bir sayfadan itibaren sabittir (@prop:spsq-first-quadrant).
- Filtrelenmiş bir kompleksin uzun tam dizileri tek bir tam çift oluşturur. Onun türetilmiş çiftleri sayfaları verir (@thm:spsq-derived-couple) ve her sayfa için bir formül vardır (@prop:spsq-explicit).
- Bir cisim üzerinde, sıralı bir tabanla yapılan tek bir eleme bütün sayfaları bulur (@prop:spsq-adapted, @alg:spsq-pages).
- $E_2^{p,q} \Rightarrow H^{p+q}$, limit sayfasında $H$'nin sonlu bir filtrasyonunun katmanlarının bulunduğunu söyler (@def:spsq-convergence). Kenar morfizmaları $E_2^{n,0} \to H^n \to E_2^{0,n}$'dir (@prop:spsq-edge).
- Bir sayfada izomorfizma olan bir morfizma, limitlerin morfizmalarıyla uyumluysa limitler üzerinde bir izomorfizmadır (@thm:spsq-mapping).
- Alt köşe beş terimli tam diziyi verir (@thm:spsq-five-term). İki satır bir uzun tam dizi (@prop:spsq-two-rows), iki sütun kısa tam diziler verir (@prop:spsq-two-columns).
- Limit sayfası limiti yalnızca genişlemeler farkıyla belirler (@ex:spsq-extension). Bir cisim üzerinde ya da mertebeleri aralarında asal olan sonlu katmanlar için limit, katmanların direkt toplamıdır (@prop:spsq-no-extension).
- Çarpımlarla $d_r$, @eq:spsq-leibniz işaret kuralına uyar ve tek bir değer ötekilerin hepsini belirleyebilir (@ex:spsq-leibniz). Limit sayfası çarpımları gizleyebilir (@ex:spsq-two-rings).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $E_r^{p,q}$ | bir spektral dizinin $r$. sayfasının $(p, q)$ konumundaki terimi | @sec:spsq-pages |
| $d_r$ | bir spektral dizinin $r$. sayfasının, çift derecesi $(r, 1 - r)$ olan diferansiyeli | @sec:spsq-pages |
| $Z_r^{p,q}$ | ilk sayfanın $(p, q)$'daki, $r$. sayfaya kadar yaşayan alt nesnesi | @sec:spsq-pages |
| $B_r^{p,q}$ | ilk sayfanın $(p, q)$'daki, $r$. sayfadan önce kosınır olan alt nesnesi | @sec:spsq-pages |
| $E_\infty^{p,q}$ | bir spektral dizinin limit sayfasının $(p, q)$ konumundaki terimi | @sec:spsq-pages |
| $F^pH^n$ | bir spektral dizinin $H^n$ limiti üzerindeki azalan filtrasyonun $p$ adımı | @sec:spsq-convergence |
| $E_2^{p,q} \Rightarrow H^{p+q}$ | bir spektral dizinin limitine yakınsaması | @sec:spsq-convergence |
