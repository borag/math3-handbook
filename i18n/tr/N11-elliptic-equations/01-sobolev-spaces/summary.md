---
title: "Özet"
source: content/N11-elliptic-equations/01-sobolev-spaces/summary.md
source_hash: "23bc3b2a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Yerel integrallenebilir bir $g$ fonksiyonu, bütün $\varphi$ test fonksiyonları için $\int_U u \, \partial^\alpha \varphi \, dx = (-1)^{|\alpha|} \int_U g \varphi \, dx$ ise $\partial^\alpha u$ zayıf türevidir (@def:esb-weak-derivative). Biriciktir. Bağlantılı bir küme üzerinde gradyan yalnızca sabitler için $0$'dır (@prop:esb-constant).
- $W^{k,p}(U)$ tamdır. $p < \infty$ için ayrılabilir, $1 < p < \infty$ için refleksiftir (@thm:esb-complete).
- $a \ne 0$ olan $|x|^{-a}$ fonksiyonu, ancak ve ancak $(a + 1)p < n$ ise $W^{1,p}(B_1)$'dedir (@prop:esb-powers). Düzlemde $\log \log \frac{e}{|x|}$'in enerjisi sonludur ve fonksiyon sınırlı değildir (@ex:esb-loglog).
- $p < \infty$ için pürüzsüz fonksiyonlar her $U$ açık kümesi için $W^{k,p}(U)$'da yoğundur (@thm:esb-meyers-serrin). Bir Lipschitz bölgesi üzerinde, sınıra kadar pürüzsüz olan fonksiyonlar yoğundur (@thm:esb-density-boundary).
- $u \in W^{1,p}(U)$ ise $\nabla u_+ = \mathbf{1}_{\{u > 0\}} \nabla u$ ile $u_+ \in W^{1,p}(U)$'dur ve her düzey kümesi üzerinde hemen her yerde $\nabla u = 0$'dır (@lem:esb-truncation).
- Diverjans teoremi Lipschitz bölgelerinde geçerlidir (@thm:esb-divergence).
- Bir Lipschitz bölgesinin $W^{1,p}(U)$'dan $W^{1,p}(\mathbb{R}^n)$'ye giden sınırlı bir genişletme operatörü vardır (@thm:esb-extension). Bir sivri noktanınki olmayabilir (@ex:esb-cusp).
- Bir Lipschitz bölgesi üzerinde $W^{1,p}(U)$'daki fonksiyonların $L^p(\partial U)$'da sınır değerleri vardır (@thm:esb-trace), kısmi integrasyon bunlarla geçerlidir (@cor:esb-green) ve $W_0^{1,p}(U)$ izin çekirdeğidir (@thm:esb-trace-kernel).
- $H^1(\mathbb{R}^n_+)$'nın izleri $H^{1/2}(\mathbb{R}^{n-1})$'deki fonksiyonlardır (@prop:esb-half-trace). Çember üzerinde bunlar $\sum_k k (a_k^2 + b_k^2) < \infty$ olan fonksiyonlardır (@prop:esb-disc-energy).
- N9'un $V(U)$ enerji uzayı $H_0^1(U)$'dur (@prop:esb-energy-space). Sınırlı $U$ için, $H^1(U)$'da olan, $\bar U$ üzerinde sürekli ve $\partial U$ üzerinde $0$ olan her fonksiyonu içerir (@prop:esb-zero-boundary).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $V \Subset U$ | $V$'nin kapanışı kompakttır ve $U$'nun içindedir | @sec:esb-weak |
| $W^{k,p}(U)$ | mertebesi en çok $k$ olan zayıf türevleri $L^p(U)$'da olan $L^p(U)$ fonksiyonlarının Sobolev uzayı | @sec:esb-spaces |
| $H^k(U)$ | bir $U$ açık kümesinin $W^{k,2}(U)$ Sobolev uzayı | @sec:esb-spaces |
| $W_0^{k,p}(U)$ | $U$ üzerindeki test fonksiyonlarının $W^{k,p}(U)$ Sobolev uzayındaki kapanışı | @sec:esb-spaces |
| $H_0^k(U)$ | $U$ üzerindeki test fonksiyonlarının $H^k(U)$ Sobolev uzayındaki kapanışı | @sec:esb-spaces |
| $u_+$ | bir $u$ fonksiyonunun $\max(u, 0)$ pozitif kısmı | @sec:esb-calculus |
| $u_-$ | bir $u$ fonksiyonunun $\max(-u, 0)$ negatif kısmı | @sec:esb-calculus |
| $T$ | bir Sobolev fonksiyonunun sınır değerlerini veren iz operatörü | @sec:esb-traces |
