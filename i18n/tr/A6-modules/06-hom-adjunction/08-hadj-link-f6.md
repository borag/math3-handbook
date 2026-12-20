---
title: Kategoriler ve funktörler
source: content/A6-modules/06-hom-adjunction/08-hadj-link-f6.md
source_hash: "4b833da5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Eşlenik funktörler {#sec:hadj-f6-link link=F6}

Bu isteğe bağlı kısım F6'ya bağlanır. F6'nın dilinde $\operatorname{Hom}_R(M, -)$ ve $\operatorname{Hom}_R(-, N)$, sol $R$-modüllerin kategorisinin [[hom-functor|hom-funktörleri]]dir (@def:fnt-hom-functors). @sec:hadj-hom kısmındaki $u^*$ ve $v_*$ kuralları bunların funktör olduğunu söyler, @thm:hadj-left-exact ise bunların soldan tam olduğunu söyler. @prop:hadj-double-dual önermesinin 1. maddesindeki kural, $\mathrm{ev}$ dönüşümünün bir doğal dönüşüm olduğunu söyler (@def:fnt-natural). @thm:fnt-double-dual teoremi de vektör uzayları için aynısını söyler.

$F$ ve $G$ funktörleri arasındaki bir eşleniklik, $X$'te ve $Y$'de doğal olan $\operatorname{Hom}(FX, Y) \cong \operatorname{Hom}(X, GY)$ bire bir ve örten dönüşümlerinden oluşan bir ailedir. O zaman $F$ sol eşlenik, $G$ ise sağ eşlenik olur. @thm:hadj-adjunction teoremi, $M \otimes_R -$ funktörünün $\operatorname{Hom}_S(M, -)$ funktörünün bir sol eşleniği olduğunu söyler ve bu teoremin 3. maddesi doğallığı ifade eder. @thm:hadj-scalars teoremi, skalerlerin genişletilmesinin kısıtlamanın bir sol eşleniği olduğunu söyler. @prop:hadj-frobenius-reciprocity önermesi de indükleme için aynısını söyler.

@prop:hadj-left-adjoint önermesinin ispatı yalnızca bire bir ve örten dönüşümleri ve onların doğallığını kullandı. Bu yüzden her sol eşleniğin eş çekirdekleri ve direkt toplamları koruduğunu gösterir. F6'ya göre sol eşlenikler kolimitleri, sağ eşlenikler limitleri korur. Çekirdekler ve çarpımlar da limittir. @prop:hadj-left-adjoint önermesinin 2. maddesi, @cor:yon-iso sonucunun okları ters çevrilmiş biçimidir. Aynı argüman, bir funktörün sol eşleniğinin izomorfizmaya kadar tek olduğunu gösterir (@exr:hadj-kan1958).
