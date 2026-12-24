---
title: "Özet"
source: content/N12-spectral-theory/06-quadratic-forms/summary.md
source_hash: "fe7cea61"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- L biçimli bölgede Dirichlet özfonksiyonları iç köşede $r^{2/3} \sin \frac{2\theta}3$ gibi davranır: $H^2$'de değildir, ama enerjileri sonludur (@sec:qfrm-opening).
- Alttan sınırlı bir form, tanım kümesi form normunda tamsa kapalıdır (@def:qfrm-closed), yani alttan yarı sürekliyse kapalıdır (@prop:qfrm-lower-semicontinuous). $|u(0)|^2$ formu $L^2(\mathbb{R})$'de kapatılabilir değildir (@ex:qfrm-point-form).
- Kapalı bir $q \ge m$ formu, tek bir öz-eşlenik $A \ge m$'nin formudur ve $Q(q) = D((A - m)^{1/2})$'dir (@thm:qfrm-representation).
- Simetrik bir $S \ge m$'nin $A_F$ Friedrichs genişlemesi, $\bar q_S$'nin operatörüdür. Alt sınırı korur ve tanım kümesi $Q(\bar q_S)$ içinde olan biricik öz-eşlenik genişlemedir (@thm:qfrm-friedrichs).
- $-\Delta_U$ Dirichlet Laplasyeni, $C_c^\infty(U)$ üzerindeki $-\Delta$'nın Friedrichs genişlemesidir (@def:qfrm-dirichlet-laplacian). Sınırlı $U$ için rezolventi kompakttır (@thm:qfrm-dirichlet-compact) ve $U$ büyüdükçe $\lambda_1$ azalır (@prop:qfrm-domain-inclusion).
- $e^{-tA}$, ancak ve ancak $q(|u|) \le q(u)$ ise pozitif fonksiyonları korur (@thm:qfrm-beurling-deny) ve $U \subset V$ için $|e^{t\Delta_U} f| \le e^{t\Delta_V} |f| \le K_t * |f|$'dir (@prop:qfrm-domination).
- Dirichlet, Neumann ve Robin formları üç operatör verir; son ikisinin koşulları doğaldır (@ex:qfrm-interval-forms). Krein genişlemesi, negatif olmayan genişlemelerin en küçüğüdür (@thm:qfrm-krein).
- Sonlu elemanlar azalan üst sınırlar verir (@alg:qfrm-fem-eigen); L biçimli bölgede köşe, hızı $\frac43$'e düşürür.
- N11'de $Q_U = H_0^1(U)$'dur ve iyi sınırlar için $D(-\Delta_U) = H^2(U) \cap H_0^1(U)$'dur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $Q(q)$ | bir $q$ formunun form tanım kümesi | @sec:qfrm-forms |
| $q(u)$ | $q(u, u)$ değeri | @sec:qfrm-forms |
| $\lVert u \rVert_q$ | form normu | @sec:qfrm-forms |
| $q_S$ | yarı sınırlı bir $S$ operatörünün formu | @sec:qfrm-forms |
| $\bar q$ | kapatılabilir bir $q$ formunun kapanışı | @sec:qfrm-forms |
| $A_F$ | Friedrichs genişlemesi | @sec:qfrm-friedrichs |
| $-\Delta_U$ | $U$'nun Dirichlet Laplasyeni | @sec:qfrm-dirichlet |
| $Q_U$ | Dirichlet Laplasyeninin form tanım kümesi | @sec:qfrm-dirichlet |
| $q_U$ | Dirichlet Laplasyeninin formu | @sec:qfrm-dirichlet |
| $-\Delta_R^N$ | bir $R$ kutusunun Neumann Laplasyeni | @sec:qfrm-dirichlet |
| $q_D$ | (0, 1) üzerindeki Dirichlet formu | @sec:qfrm-extensions |
| $q_N$ | (0, 1) üzerindeki Neumann formu | @sec:qfrm-extensions |
| $q_h$ | (0, 1) üzerindeki Robin formu | @sec:qfrm-extensions |
| $A_K$ | Krein genişlemesi | @sec:qfrm-extensions |
| $V_\ell$ | aralığı $\ell$ olan bir ağ üzerindeki parçalı doğrusal fonksiyonlar | @sec:qfrm-computing |
| $\lambda_\ell$ | o ağ üzerindeki sonlu elemanlar özdeğeri | @sec:qfrm-computing |
