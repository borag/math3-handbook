---
title: Özet
source: content/T4-elliptic-curves/10-complex-multiplication/summary.md
source_hash: "ba07b458"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\mathbb{C}/\Lambda_\tau$ eğrisinin ancak ve ancak $\tau$ sanal kuadratik ise $\mathbb{Z}$'nin dışında endomorfizmaları vardır (@lem:cmul-quadratic-tau, @def:cmul-cm).
- Sanal kuadratik bir $K$ cismindeki her düzen $\mathbb{Z} + f\mathcal{O}_K$ biçimindedir, diskriminantı $f^2 d_K$'dir ve her $D$ diskriminantı için tek bir $\mathcal{O}_D$ düzeni vardır. Karmaşık çarpımlı kafesler, homoteti farkıyla ideallerdir (@thm:cmul-orders, @prop:cmul-lattice-ideal).
- Her ilkel pozitif tanımlı form, tek bir indirgenmiş forma denktir. $h(D)$ sınıf sayısı, $D$ diskriminantlı indirgenmiş formları sayar (@thm:cmul-reduced-unique, @def:cmul-class-number).
- $D$ diskriminantlı indirgenmiş formlar, $\mathbb{C}$ üzerinde endomorfizma halkası $\mathcal{O}_D$ olan $h(D)$ eğri ile eşleşir (@prop:cmul-forms-curves).
- $q$-açılımı $j$ değerini hesaplar ve $j(\sqrt{-2}) = 8000$ olur. Sınıf sayısı bir olan diskriminant tam 13 tanedir; bu, ispatsız aktarılan bir teoremdir (@prop:cmul-j-values, @thm:cmul-class-one).
- Hilbert sınıf polinomu $H_D$ tam sayı katsayılıdır; bu, ispatsız aktarılan bir teoremdir. Dolayısıyla $e^{\pi\sqrt{163}}$ sayısının bir tam sayıya uzaklığı $10^{-12}$'den küçüktür (@thm:cmul-integrality, @prop:cmul-163).
- $p \equiv 1 \pmod 4$ için $y^2 = x^3 - x$ eğrisinde $a_p = 2A$ olur. Burada $p = A^2 + B^2$, $B$ çift sayıdır ve $A + B \equiv 1 \pmod 4$'tür. Benzer bir formül $y^2 = x^3 + 1$ için de geçerlidir (@thm:cmul-gaussian-count, @prop:cmul-eisenstein-count).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $[i]$ | $y^2 = x^3 - x$ eğrisinin $(x, y) \mapsto (-x, iy)$ otomorfizması | @sec:cmul-examples |
| $[\omega]$ | $y^2 = x^3 + 1$ eğrisinin $(x, y) \mapsto (\omega x, y)$ otomorfizması | @sec:cmul-examples |
| $\omega$ | $(-1 + \sqrt{-3})/2$ ile verilen 1'in küpkökü | @sec:cmul-examples |
| $R(\Lambda)$ | $c \Lambda$ kümesi $\Lambda$ içinde kalan $c$ çarpanları | @sec:cmul-examples |
| $\mathcal{O}_K$ | sanal kuadratik bir $K$ cisminin tam sayılar halkası | @sec:cmul-orders |
| $d_K$ | sanal kuadratik bir $K$ cisminin diskriminantı | @sec:cmul-orders |
| $\mathcal{O}_D$ | $D$ diskriminantlı düzen | @sec:cmul-orders |
| $[a, b, c]$ | $ax^2 + bxy + cy^2$ ikili kuadratik formu | @sec:cmul-forms |
| $\tau_f$ | bir $f$ formunun üst yarı düzlemdeki kökü | @sec:cmul-forms |
| $h(D)$ | bir $D$ diskriminantının sınıf sayısı | @sec:cmul-forms |
| $q$ | $e^{2 \pi i \tau}$ sayısı | @sec:cmul-j-values |
| $H_D(x)$ | $D$'nin Hilbert sınıf polinomu | @sec:cmul-integrality |
