---
title: Özet
source: content/F9-forcing/03-choice-gch-in-l/summary.md
source_hash: "be5fd88d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $<_{\mathbf{L}}$ sıralaması kümeleri önce aşamalarına, sonra ilk formüle, sonra da ilk parametrelere göre karşılaştırır (@def:gchl-order). Bu sıralama $\mathbf{L}$'nin bir iyi sıralamasıdır ve mutlaktır (@prop:gchl-order-absolute).
- $\mathbf{V} = \mathbf{L}$ altında parametresiz bir formül evreni iyi sıralar, bu yüzden seçim aksiyomu doğrudur (@thm:gchl-choice).
- $\sigma$ cümlesi $L_\delta$ içinde doğru olmak üzere, bir $X \preccurlyeq L_\delta$ elemanter alt modelinin çöküşü bir $L_\beta$ aşamasıdır. Bu çöküş, $X$'in geçişken bir alt kümesinin hiçbir elemanını yerinden oynatmaz (@thm:gchl-condensation).
- $\mathbf{V} = \mathbf{L}$ altında sonsuz bir $\kappa$ kardinalinin her alt kümesi $L_{\kappa^+}$ içindedir (@lem:gchl-subsets). Bu yüzden $2^\kappa = \kappa^+$ olur (@thm:gchl-gch).
- ZF tutarlıysa, GCH ve $\mathbf{V} = \mathbf{L}$ ile birlikte ZFC de tutarlıdır (@thm:gchl-consistency).
- Zayıf erişilemez bir kardinal $\mathbf{L}$ içinde erişilemezdir (@prop:gchl-inaccessible).
- $\Diamond$, bir tahminler dizisinin $\omega_1$'in her alt kümesini durağan bir küme üzerinde yakaladığını söyler (@def:gchl-diamond). $\mathbf{V} = \mathbf{L}$ altında doğrudur (@thm:gchl-diamond) ve CH'yi gerektirir (@prop:gchl-diamond-ch).
- ZFC, bir Aronszajn ağacının var olduğunu ispatlar (@thm:gchl-aronszajn). Bir Suslin doğrusu ancak ve ancak bir Suslin ağacı varsa vardır (@thm:gchl-suslin-line) ve $\Diamond$ bir Suslin ağacı verir (@thm:gchl-suslin-tree).
- $A \subseteq \omega_1$ olmak üzere $\mathbf{V} = \mathbf{L}[A]$ ise GCH doğrudur (@thm:gchl-l-of-a).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $<_{\mathbf{L}}$ | $\mathbf{L}$'nin kanonik iyi sıralaması | @sec:gchl-order |
| $\#x$ | $x \in V_\omega$ kümesinin Ackermann sayısı | @sec:gchl-order |
| $\vartheta$ | $<_{\mathbf{L}}$ sıralamasını tanımlayan formül | @sec:gchl-order |
| $\pi$ | bir $X$ alt modelinin çöküşü | @sec:gchl-condensation |
| $\Diamond$ | elmas ilkesi | @sec:gchl-diamond |
| $T_\alpha$ | bir $T$ ağacının $\alpha$ düzeyi | @sec:gchl-suslin |
| $T \restriction \alpha$ | $T$'nin $\alpha$ düzeyinin altındaki parçası | @sec:gchl-suslin |
| $K_x$ | $x$'ten geçen dalların kümesi | @sec:gchl-suslin |
| $\omega_1^{\mathbf{L}[a]}$ | $\mathbf{L}[a]$'nın ilk sayılamaz ordinali | @sec:gchl-relative |
