---
title: "Özet"
source: content/G12-lie-groups/06-representations-su2/summary.md
source_hash: "173f5098"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $SU(2)$'nin her $m \ge 0$ için, iki değişkenli $m$ dereceli homojen polinomlar üzerinde, boyutu $m + 1$ olan yalnız bir $V_m$ indirgenemez temsili vardır. $V_m$ ancak ve ancak $m$ çift sayıysa $SO(3)$'ün bir temsilidir (@thm:sutw-irreducible).
- $V_m$'nin $d(t)$'deki karakteri $\sin((m+1)t)/\sin t$'dir ve $d(t)$, $2t$ açılı dönmedir. Bir sınıf fonksiyonunun ortalaması $\frac2\pi\int_0^\pi f(t)\sin^2 t \, dt$'dir (@thm:sutw-integration).
- $\chi_m$'ler ortonormal ve tamdır (@thm:sutw-complete). Karakter temsili belirler.
- $V_m \otimes V_n = V_{m+n} \oplus V_{m+n-2} \oplus \dots \oplus V_{|m-n|}$'dir ve açık dönüşümler $T_r$'lerdir (@thm:sutw-clebsch-gordan).
- $\mathcal{P}_l = \mathcal{H}_l \oplus |v|^2\mathcal{H}_{l-2} \oplus \cdots$ ve $\mathcal{H}_l \cong V_{2l}$'dir. Bunların toplamı ortogonaldir ve $L^2(S^2)$'de yoğundur (@thm:sutw-harmonics).
- Casimir elemanı $V_m$ üzerinde $-\frac14m(m+2)$'dir. Küre üzerindeki fonksiyonlar üzerinde Laplace-Beltrami operatörüdür ve $\mathcal{H}_l$ üzerindeki değeri $-l(l+1)$'dir (@prop:sutw-casimir).
- Wigner matrislerinin açık bir formülü vardır (@thm:sutw-wigner-formula) ve ortadaki elemanları Legendre polinomlarıdır (@prop:sutw-middle).
- $V_m$, $m$ çift sayıysa gerçek tipli, $m$ tek sayıysa kuaterniyonik tiplidir. $\chi(g^2)$'nin integrali $1$, $0$ ya da $-1$'dir ve tipi söyler (@thm:sutw-indicator).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\chi_V$, $\chi_m$ | $V$'nin ve $V_m$'nin karakterleri | @sec:sutw-representations |
| $V_m$, $p_j$ | $z_1, z_2$'nin $m$ dereceli polinomları ve onların tabanı | @sec:sutw-irreducible |
| $d(t)$ | $SU(2)$'nin, $z$ ekseni çevresinde $2t$ açılı dönmenin üzerindeki elemanı | @sec:sutw-irreducible |
| $r(\beta)$ | $SU(2)$'nin, $y$ ekseni çevresinde $\beta$ açılı dönmenin üzerindeki elemanı | @sec:sutw-irreducible |
| $\Omega$, $T_r$ | $z, w$'nin polinomları üzerindeki operatör ve $V_m \otimes V_n \to V_{m+n-2r}$ dönüşümleri | @sec:sutw-clebsch-gordan |
| $L$, $L_S$ | $\mathbb{R}^3$'ün Laplasyeni ve $S^2$'nin Laplace-Beltrami operatörü | @sec:sutw-harmonics |
| $\mathcal{P}_l$, $\mathcal{H}_l$ | $l$ dereceli homojen ve harmonik polinomlar | @sec:sutw-harmonics |
| $C$ | $X_1^2 + X_2^2 + X_3^2$ Casimir elemanı | @sec:sutw-harmonics |
| $D^m(g)$ | $g$'nin $V_m$ üzerindeki Wigner matrisi | @sec:sutw-wigner |
| $P_l$ | $l$ dereceli Legendre polinomu | @sec:sutw-wigner |
