---
title: Özet
source: content/T8-diophantine-approximation/04-lindemann-weierstrass/summary.md
source_hash: "b090b0e8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Birbirinden farklı cebirsel $\alpha_i$ sayıları için $e^{\alpha_i}$ sayıları $\overline{\mathbb{Q}}$ üzerinde doğrusal bağımsızdır (@thm:dlwt-linear). $\mathbb{Q}$ üzerinde doğrusal bağımsız olan cebirsel $\alpha_i$ sayıları için bunlar cebirsel bağımsızdır (@thm:dlwt-independence). Bu iki biçim denktir (@prop:dlwt-equivalent).
- Üstellerin biçimsel toplamları, sıfır böleni olmayan bir halka oluşturur (@lem:dlwt-no-zero-divisors); bu, $\mathbb{C}$'nin toplama ile uyumlu bir sıralamasından çıkar (@lem:dlwt-order).
- Eşlenikler üzerinden alınan iki çarpım, bir bağıntıyı tam bir bağıntıya dönüştürür; bu bağıntının katsayıları tam sayıdır ve eşlenik üslerde eşittir (@prop:dlwt-reduction).
- Hermite'in integralleri küçük $J_i$ sayıları verir (@lem:dlwt-small). Bir bağıntı altında bunların çarpımı, $((p-1)!)^n$ ile bölünen bir tam sayıdır ve büyük bir $p$ asalı için sıfır değildir (@prop:dlwt-product).
- Cebirsel verili bir üstel toplam, ancak $0$ dışında hiçbir üs kalmadığında cebirsel olabilir (@prop:dlwt-decide). Bu yüzden $\exp$, $\sin$, $\cos$, $\tan$ ve $\log$, $0$ ve $1$ istisnaları dışında, cebirsel noktalarda aşkın değerler alır (@cor:dlwt-functions).
- Burada ifade edilen Siegel ve Shidlovskii teoremi, aynısını $E$-fonksiyonları için yapar (@thm:dlwt-siegel-shidlovskii).
- Schanuel sanısı (@rem:dlwt-schanuel) teoremi içerir. Bu sanı, $e$ ile $\pi$'nin cebirsel bağımsızlığını verirdi (@prop:dlwt-conditional).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $[\alpha]$ | üssü $\alpha$ olan biçimsel üstel | @sec:dlwt-ring |
| $\mathcal{E}$ | $\sum\beta_i[\alpha_i]$ biçimsel toplamlarının halkası | @sec:dlwt-ring |
| $\operatorname{ev}$ | $\operatorname{ev}(A) = \sum\beta_ie^{\alpha_i}$ değeri; burada $A$ bir biçimsel toplamdır | @sec:dlwt-ring |
| $z \prec w$ | $\mathbb{C}$'nin önce gerçek kısma, sonra sanal kısma göre sıralaması | @sec:dlwt-ring |
| $A^\sigma$, $B_\rho$ | $A$'nın katsayılarına uygulanan bir otomorfizma, $B$'nin üslerine uygulanan bir otomorfizma | @sec:dlwt-reduction |
| $f_i$, $F_i$ | $\alpha_i$'nin yardımcı polinomu ve bu polinomun türevlerinin toplamı | @sec:dlwt-integrals |
| $I_i(t)$, $J_i$ | $f_i$'nin Hermite integrali ve $\sum_k\beta_kI_i(\alpha_k)$ | @sec:dlwt-integrals |
| $D_i$, $D$ | $l\alpha_i - l\alpha_k$ farklarının $k \neq i$ üzerinden çarpımı ve bütün $D_i$'lerin çarpımı | @sec:dlwt-integrals |
