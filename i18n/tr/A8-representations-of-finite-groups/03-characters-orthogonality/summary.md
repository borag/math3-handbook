---
title: "Özet"
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/summary.md
source_hash: "3951a23d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\chi_\rho(g) = \operatorname{tr}\rho(g)$ karakteri, $\chi(1) = \dim V$ ve $\chi(g^{-1}) = \overline{\chi(g)}$ olan bir sınıf fonksiyonudur ve değerleri birim köklerinin toplamlarıdır (@prop:chor-basic).
- Karakterler toplamları, dualleri, tensör çarpımlarını ve dönüşüm uzaylarını toplamlara, karmaşık eşleniklere ve çarpımlara dönüştürür; simetrik ve dış kareler $(\chi(g)^2 \pm \chi(g^2))/2$ verir (@prop:chor-constructions, @prop:chor-sym-alt).
- İndirgenemez karakterler $\langle \varphi, \psi \rangle = \frac{1}{|G|}\sum_g \varphi(g)\overline{\psi(g)}$ için ortonormaldir (@thm:chor-orthogonality).
- Katlılıklar iç çarpımlardır, bir temsil karakteriyle belirlidir ve $\langle \chi, \chi \rangle = 1$ indirgenemezliği test eder (@cor:chor-multiplicity, @cor:chor-determines, @thm:chor-irreducibility).
- İndirgenemez karakterler sınıf fonksiyonlarının bir tabanıdır; bu yüzden sayıları sınıf sayısıdır ve $|G| = \sum \chi(1)^2$ olur (@thm:chor-basis, @cor:chor-sum-squares).
- $G$ üzerindeki bir fonksiyon, $\hat{f}(\rho)$ Fourier katsayılarından geri elde edilir (@thm:chor-fourier-inversion).
- Sınıf toplamları $\mathbb{C}[G]$'nin merkezinin bir tabanıdır ve $e_\chi$ merkezî idempotentleri izotipik bileşenlerin üzerine izdüşüm yapar (@prop:chor-class-sums, @thm:chor-central-idempotents).
- Normu $1$ ve derecesi pozitif olan bir sanal karakter indirgenemezdir (@prop:chor-virtual-irreducible).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\chi_V$ | bir $V$ ya da $\rho$ temsilinin karakteri, $\chi_V(g) = \operatorname{tr} \rho(g)$ | @sec:chor-opening |
| $\operatorname{Irr}(G)$ | $G$'nin indirgenemez karakterlerinin kümesi | @sec:chor-opening |
| $\mathcal{C}(G)$ | $G$ üzerindeki sınıf fonksiyonlarının uzayı | @sec:chor-constructions |
| $\langle \varphi, \psi \rangle$ | sınıf fonksiyonlarının, birinci değişkende doğrusal iç çarpımı | @sec:chor-orthogonality |
| $\chi_{\mathrm{reg}}$ | düzenli temsilin karakteri | @sec:chor-decompose |
| $\hat{f}$ | $f$'nin $\rho$'daki Fourier katsayısı, $\hat f(\rho)$, yani $f(g) \rho(g)$ toplamı | @sec:chor-basis |
| $z_C$ | bir $C$ sınıfının grup cebirindeki sınıf toplamı | @sec:chor-centre |
| $Z(\mathbb{C}[G])$ | grup cebirinin merkezi | @sec:chor-centre |
| $e_\chi$ | indirgenemez bir $\chi$ karakterinin merkezî idempotenti | @sec:chor-centre |
| $\omega_\chi$ | indirgenemez bir $\chi$ karakterinin merkezî karakteri | @sec:chor-centre |
| $R(G)$ | $G$'nin sanal karakterlerinin halkası | @sec:chor-virtual |
