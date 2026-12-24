---
title: "Özet"
source: content/N12-spectral-theory/11-trace-ideals-weyl-law/summary.md
source_hash: "ae2c4fe2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir karenin ısı izi, alanını ve çevresini duyar (@ex:trid-square-trace).
- $\mathcal{S}_p$, $\sum_n s_n^p < \infty$ olan kompakt operatörlerin kümesidir (@def:trid-schatten). Ky Fan eşitsizliği onu normlu bir ideal yapar (@thm:trid-ideal), Horn eşitsizliği ise Hölder eşitsizliğini verir (@thm:trid-holder).
- İz tabana bağlı değildir (@prop:trid-trace) ve $\mathcal{S}_p$'nin, $\mathcal{S}_1$'in ve kompakt operatörlerin dualleri $\mathcal{S}_q$, $B(\mathcal{H})$ ve $\mathcal{S}_1$'dir (@thm:trid-duality).
- $\lVert f(x) T_g \rVert_{\mathcal{S}_2} = \lVert f \rVert_2 \lVert g \rVert_2$'dir (@prop:trid-kss-two) ve Kato-Seiler-Simon eşitsizliği bunu $p \ge 2$'ye genişletir (@thm:trid-kss).
- Birman-Schwinger ilkesi (@thm:trid-birman-schwinger), $\mathbb{R}^3$'teki bağlı durumların sayısını $\lVert V \rVert_R^2/(16\pi^2)$ ile sınırlar (@cor:trid-bs-bound).
- $(4\pi t)^{n/2} \operatorname{tr} e^{t\Delta_U} \le |U|$'dur (@prop:trid-heat-upper) ve sınır tabakası ince olduğunda hata $O(\sqrt t)$'dir (@thm:trid-heat-trace).
- Karamata teoremi (@thm:trid-karamata) bunu, sonlu ölçülü her açık küme için Weyl yasasına çevirir (@thm:trid-weyl-law).
- Küvet lemması Berezin-Li-Yau eşitsizliğini verir (@thm:trid-li-yau).
- Diskin ısı izine yapılan bir uydurma, diskin alanını ve çevresini geri verir (@alg:trid-heat-fit).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $s_n(A)$ | $A$'nın $n$-inci tekil değeri | @sec:trid-schatten |
| $\mathcal{S}_p$ | normuyla birlikte Schatten sınıfı | @sec:trid-schatten |
| $\operatorname{tr} A$ | $A \in \mathcal{S}_1$'in izi | @sec:trid-trace |
| $T_g$ | sembolü $g$ olan Fourier çarpanı | @sec:trid-kss |
| $W$, $K_E$ | $\lvert V \rvert^{1/2}$ fonksiyonu ve $W R_E W$ operatörü | @sec:trid-birman-schwinger |
| $\lVert V \rVert_R$ | $V$'nin Rollnik normu | @sec:trid-birman-schwinger |
| $N(\lambda)$ | Bölüm 9'un $N(\lambda, -\Delta_U)$ özdeğer sayma fonksiyonu | @sec:trid-heat-trace |
| $p_I(t, x, y)$ | $I$ aralığının Dirichlet ısı çekirdeği | @sec:trid-heat-trace |
| $d(x)$ | $x$'in $U$'nun tümleyenine uzaklığı | @sec:trid-heat-trace |
| $\omega_n$ | $\mathbb{R}^n$'deki birim yuvarın hacmi | @sec:trid-weyl |
| $j_{m,k}$ | $J_m$'nin $k$-ıncı pozitif sıfırı | @sec:trid-computing |
