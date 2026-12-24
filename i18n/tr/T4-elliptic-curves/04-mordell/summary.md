---
title: Özet
source: content/T4-elliptic-curves/04-mordell/summary.md
source_hash: "202e2311"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Mordell teoremi: $E(\mathbb{Q}) \cong \mathbb{Z}^r \times E(\mathbb{Q})_{\mathrm{tors}}$ (@thm:mord-mordell, @def:mord-rank).
- Sınırlı yüksekliğe sahip yalnızca sonlu sayıda rasyonel sayı vardır ve bir noktanın naif yüksekliği $h(x)$'tir (@prop:mord-finite-height, @def:mord-naive-height).
- Üç yükseklik özelliği ve sonlu bir $\Gamma/2\Gamma$, $\Gamma$'yı sonlu üreteçli yapar (@thm:mord-descent). Naif yükseklik bu özelliklere $\Phi$ ve $\Psi$'nin resültantı sayesinde sahiptir (@thm:mord-height-lemmas).
- $y^2 = x^3 + ax^2 + bx$ eğrisinde 2-izojeni ile dualinin bileşkesi 2'dir (@prop:mord-two-isogeny). $\alpha$ dönüşümü değerlerini $b$'nin bölenleri arasından alır ve $2^r = |\alpha(\Gamma)|\,|\bar{\alpha}(\bar{\Gamma})|/4$ olur (@prop:mord-alpha-image, @thm:mord-weak, @prop:mord-index-formula).
- Genel durum parçalanma cismine geçilerek ele alınır (@lem:mord-kernel) ve Weil teoremi sayı cisimlerini kapsar (@thm:mord-weil).
- $\lim h(2^nP)/4^n$ ile verilen kanonik yükseklik, burulma noktalarında ve yalnızca onlarda sıfır olan bir kuadratik formdur. $y^2 + y = x^3 - x$ eğrisinde $(0, 0)$ için değeri $0.0511114$'tür (@prop:mord-canonical-quadratic).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $r$ | $\mathbb{Q}$ üzerindeki bir eliptik eğrinin $E(\mathbb{Q})$ grubunun rankı | @sec:mord-statement |
| $H(x)$ | en sade biçimde yazılmış $p/q$ rasyonel sayısının $\max(\lvert p \rvert, \lvert q \rvert)$ yüksekliği | @sec:mord-heights |
| $h(x)$ | bir rasyonel sayının logaritmik yüksekliği $\log H(x)$ ve bir noktanın naif yüksekliği $h(x(P))$ | @sec:mord-heights |
| $T$ | $y^2 = x^3 + ax^2 + bx$ eğrisi üzerindeki, mertebesi 2 olan $(0, 0)$ noktası | @sec:mord-weak |
| $\bar{E}$ | 2-izojeni ile $y^2 = x^3 + ax^2 + bx$ eğrisine eşlenen $y^2 = x^3 - 2ax^2 + (a^2 - 4b)x$ eğrisi | @sec:mord-weak |
| $\phi$ | $y^2 = x^3 + ax^2 + bx$ eğrisinden $y^2 = x^3 - 2ax^2 + (a^2 - 4b)x$ eğrisine giden 2-izojeni | @sec:mord-weak |
| $\psi$ | $y^2 = x^3 - 2ax^2 + (a^2 - 4b)x$ eğrisinden $y^2 = x^3 + ax^2 + bx$ eğrisine geri dönen 2-izojeni | @sec:mord-weak |
| $\alpha(P)$ | $E(\mathbb{Q})$ grubundan $\mathbb{Q}^\times/\mathbb{Q}^{\times 2}$ grubuna giden ve bir noktayı $x$-koordinatının sınıfına gönderen dönüşüm | @sec:mord-weak |
| $\hat{h}(P)$ | bir $P$ noktasının kanonik yüksekliği, $h(2^n P)/4^n$ dizisinin limiti | @sec:mord-canonical |
