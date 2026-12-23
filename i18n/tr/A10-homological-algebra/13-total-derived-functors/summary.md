---
title: "Özet"
source: content/A10-homological-algebra/13-total-derived-functors/summary.md
source_hash: "adb1e6db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathbf{R}F$, türetilmiş kategori üzerinde $F$'ye en yakın funktördür (@def:tdrf-right). Uyarlanmış bir sınıf onu $\mathbf{R}F(A) = F(L)$ ile verir (@thm:tdrf-existence).
- $F$ uyarlanmış bir sınıfı $G$'ye uyarlanmış bir sınıfın içine gönderiyorsa $\mathbf{R}(GF) \cong \mathbf{R}G \circ \mathbf{R}F$'dir (@thm:tdrf-composite). Kesmeler, $2$. sayfası ve limiti Grothendieck'inki olan bir spektral dizi verir (@thm:tdrf-spectral).
- $H^n(\mathbf{R}\operatorname{Hom}_R(A, B)) = \operatorname{Hom}_{\mathsf{D}(R)}(A, B[n])$'dir ve $M \otimes^{\mathbf{L}}_R -$, $\mathbf{R}\operatorname{Hom}_S(M, -)$'nin sol eşleniğidir (@thm:tdrf-adjunction).
- Mükemmel $P$ için $P \cong P^{\vee\vee}$ ve $P^\vee \otimes^{\mathbf{L}}_R X \cong \mathbf{R}\operatorname{Hom}_R(P, X)$'tir (@thm:tdrf-perfect-dual).
- $\mathbf{R}(gf)_\ast \cong \mathbf{R}g_\ast \circ \mathbf{R}f_\ast$ (@cor:tdrf-leray).
- Bir $T$ eğme modülü bir $\mathsf{D}(R) \simeq \mathsf{D}(\operatorname{End}_R(T)^{\mathrm{op}})$ denkliği verir (@thm:tdrf-tilting).
- $\mathsf{D}(\mathcal{A})$'daki morfizmalar yapıştırılamaz (@ex:tdrf-gluing). Bir zenginleştirme homotopileri saklar (@def:tdrf-enhancement).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbf{R}F$, $\mathbf{L}F$ | $F$'nin sağdan ve soldan toplam türetilmiş funktörleri | @sec:tdrf-universal |
| $\mathbf{R}\operatorname{Hom}_R(A, B)$ | türetilmiş Hom | @sec:tdrf-hom-tensor |
| $A \otimes^{\mathbf{L}}_R B$ | türetilmiş tensör çarpımı | @sec:tdrf-hom-tensor |
| $P^\vee$ | $\mathbf{R}\operatorname{Hom}_R(P, R)$ dual kompleksi | @sec:tdrf-duality |
| $\mathbf{R}\Gamma$, $\mathbf{R}f_\ast$ | kesitlerin ve direkt görüntünün türetilmiş funktörleri | @sec:tdrf-sheaves |
| $\operatorname{add} T$ | $T$'nin kopyalarının sonlu toplamlarının direkt toplam terimleri | @sec:tdrf-tilting |
| $H^0(\mathcal{C})$ | bir dg kategorisinin homotopi kategorisi | @sec:tdrf-beyond |
