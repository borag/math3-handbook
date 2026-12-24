---
title: "Özet"
source: content/A9-lie-algebras/06-root-space-decomposition/summary.md
source_hash: "338b8d25"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathbb{C}$ üzerinde yarı basit bir $L$'nin bir toral alt cebiri yarı basit elemanlardan oluşur. Değişmelidir (@prop:rtsp-toral-abelian) ve maksimal olanlar $0$ değildir (@lem:rtsp-toral-exists).
- Her $L$-modülü, bir toral alt cebir için ağırlık uzaylarının direkt toplamıdır (@prop:rtsp-weight-decomposition) ve $L_\alpha V_\mu \subseteq V_{\mu + \alpha}$'dır (@prop:rtsp-additive).
- Maksimal bir $H$ toral alt cebiri kendi merkezleyenine eşittir (@thm:rtsp-centralizer). Demek ki bir Cartan alt cebiridir ve $\kappa$, $H$ üzerinde dejenere değildir (@cor:rtsp-form-on-h).
- $L = H \oplus \bigoplus_{\alpha \in \Phi} L_\alpha$'dır ve $\kappa$, $L_\alpha$'yı yalnızca $L_{-\alpha}$ ile eşler (@prop:rtsp-decomposition).
- Her $\alpha$ kökünün bir $e_\alpha, h_\alpha, f_\alpha$ üçlüsü ve bir $\mathfrak{sl}_2$ kopyası vardır (@thm:rtsp-sl2-of-root). Kök uzaylarının boyutu $1$'dir ve $\alpha$'nın $\Phi$'deki katları yalnızca $\pm\alpha$'dır (@thm:rtsp-dim-one).
- $\beta$'nın $\alpha$ boyunca dizisinde boşluk yoktur, $\beta(h_\alpha) = r - q$'dur ve $\alpha + \beta$ bir kök olduğunda $[L_\alpha, L_\beta] = L_{\alpha + \beta}$'dır (@prop:rtsp-string).
- Köklerin $E$ gerçek germesi, gerçek boyutu $\dim_{\mathbb{C}} H$ olan bir Öklid uzayıdır ve köklere göre yansımalar $\Phi$'yi $\Phi$'ye götürür (@thm:rtsp-euclidean).
- $\mathfrak{sl}_{n+1}$, $\mathfrak{so}_{2n+1}$, $\mathfrak{sp}_{2n}$ ve $\mathfrak{so}_{2n}$'nin kökleri @prop:rtsp-classical-roots önermesinin tablosundadır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\varepsilon_i$ | bir köşegen matrisin $i$. elemanını veren fonksiyon, köşegen matrislerin bir ağırlığı | @sec:rtsp-weights |
| $V_\mu$ | bir $H$ toral alt cebiri için, bir $V$ modülünde $\mu$'nün ağırlık uzayı | @sec:rtsp-weights |
| $L_\alpha$ | adjoint modülde $\alpha$'nın ağırlık uzayı; $\alpha$ bir kök olduğunda kök uzayı | @sec:rtsp-weights |
| $C_L(K)$ | bir $L$ Lie cebirinin bir $K$ alt kümesinin merkezleyeni | @sec:rtsp-cartan |
| $N_L(K)$ | bir $L$ Lie cebirinin bir $K$ alt cebirinin normalleyeni | @sec:rtsp-cartan |
| $t_\lambda$ | $H$ üzerindeki bir $\lambda$ doğrusal fonksiyonunu Killing formu altında temsil eden $H$ elemanı | @sec:rtsp-cartan |
| $\Phi$ | yarı basit bir Lie cebirinin $H$'ye göre köklerinin kümesi | @sec:rtsp-decomposition |
| $h_\alpha$ | bir $\alpha$ kökünün eş kökü; $t_{\alpha}$'nın, $\alpha(h_{\alpha}) = 2$ olan katı | @sec:rtsp-sl2 |
| $S_\alpha$ | bir $\alpha$ köküne ait $\mathfrak{sl}_2$ kopyası | @sec:rtsp-sl2 |
| $\langle \beta, \alpha \rangle$ | iki kök için $\beta(h_{\alpha}) = 2(\beta, \alpha)/(\alpha, \alpha)$ tam sayısı | @sec:rtsp-euclidean |
| $E$ | köklerin gerçek germesi, Killing formundan gelen iç çarpımla | @sec:rtsp-euclidean |
