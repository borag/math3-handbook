---
title: "Özet"
source: content/F13-proof-theory/12-beyond-predicativity/summary.md
source_hash: "7804ebae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Monoton bir operatörün bir en küçük sabit noktası vardır. Bu, aşamaların birleşimi ve bütün kapalı kümelerin kesişimidir (@prop:impd-stages). İkinci bakış yüklemsel değildir.
- $\mathsf{ID}_1$'de, pozitif bir formülün her sabit noktası için bir işaret vardır. Erişilebilir kısım için şema, bütün formüller için sonlu ötesi tümevarımdır (@def:impd-id1).
- $\psi(\alpha)$, $\Omega$ ile, toplamlarla, $\omega$'nın kuvvetleriyle ve zaten kurulmuş olan $\xi < \alpha$'lar için $\psi(\xi)$ ile kurulamayan ilk ordinaldir (@def:impd-psi). Her zaman sayılabilirdir.
- $\psi$ epsilon sayılarını sayar, sonra her $\Omega$ ile $\varphi_2$'nin bir değerini, her $\Omega^2$ ile $\varphi_3$'ün bir değerini sayar ve bu böyle sürer. $\psi(\Omega^{\Omega}) = \Gamma_0$'dır (@thm:impd-psi-values).
- Adlar ilkel özyinelemeli bir sıralama oluşturur (@thm:impd-notation). Bir programın sayılamaz bir ordinale ihtiyacı yoktur (@alg:impd-compare).
- $\mathsf{ID}_1$, $\Omega$'nın üstünde Gentzen sıçramalarıyla, altında erişilebilir kısımla, $\psi(\varepsilon_{\Omega + 1})$'in altındaki her ordinale kadar sonlu ötesi tümevarımı ispatlar (@thm:impd-lower).
- Daha fazlasını ispatlamaz, çünkü pozitif formüllerin türetimleri sayılabilir yüksekliklere çöker (@thm:impd-collapsing ve @thm:impd-upper, burada ispatlanmadı).
- $\Pi^1_1\text{-}\mathsf{CA}_0$'da böyle tanımların bütün sonlu yinelemeleri vardır (@thm:impd-pi11, burada ispatlanmadı). Friedman'ın boşluklu ağaçlar üzerine teoremini ispatlamaz.
- Bir ordinal, bir teorinin bir yanını ölçer. Tam ikinci mertebeden aritmetik için yalnızca ön baskılarda iddialar vardır (@sec:impd-table).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $I^{< \alpha}$ | $\beta < \alpha$ için $I^{\beta}$ aşamalarının birleşimi | @sec:impd-inductive |
| $I_A$, $\mathsf{ID}_1$ | $A$'nın en küçük sabit noktasının işareti, bu işaretleri olan teori | @sec:impd-inductive |
| $\Omega$ | ilk sayılamaz ordinal; gösterim olarak bir işaret | @sec:impd-collapsing |
| $C(\alpha)$, $\psi(\alpha)$ | $\alpha$ için kurulan ordinallerin kümesi, bu kümede olmayan en küçük ordinal | @sec:impd-collapsing |
| $D_{\zeta}$ | $\Omega$'nın ve $\zeta$'nın altındaki ordinallerin toplamlar ve kuvvetlerle verdikleri | @sec:impd-collapsing |
| $E_{\gamma}$ | $\delta < \gamma$ için $\varphi_{1 + \delta}$ altında kapalı olan $\varepsilon_{\beta}$'ların sınıfı | @sec:impd-collapsing |
| $K(a)$ | $a$'nın dıştaki $\psi(b)$ terimlerinin kümesi | @sec:impd-notation |
| $W$, $M$ | $\Omega$'nın altındaki gösterimlerin erişilebilir kısmı, dıştaki bütün $\psi(b)$ terimleri $W$'de olan gösterimler | @sec:impd-lower |
| $\mathcal{H} \vdash^{\alpha}_{\rho} \Gamma$ | bir operatörle denetimli türetim | @sec:impd-upper |
| $S \trianglelefteq T$ | $S$, boşluk koşuluyla $T$'ye gömülebilirdir | @sec:impd-pi11 |
