---
title: "Özet"
source: content/A9-lie-algebras/08-weyl-group/summary.md
source_hash: "70e7e7f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $W$ Weyl grubunu $s_\alpha$ yansımaları üretir. $\Phi$'nin permütasyonlarından oluşan sonlu bir gruptur ve $ws_\alpha w^{-1} = s_{w\alpha}$'dır (@prop:wgrp-finite).
- $W(A_n)$, $S_{n+1}$'dir. $W(B_n) = W(C_n)$'nin $2^nn!$, $n \geq 2$ olan $W(D_n)$'nin $2^{n-1}n!$ elemanı vardır (@prop:wgrp-classical).
- $s_i$, $\alpha_i$ dışındaki pozitif kökleri permüte eder (@lem:wgrp-simple-permutes). Basit yansımalar $W$'yi üretir ve her kök, bir basit kökün görüntüsüdür (@thm:wgrp-generated).
- $\ell(w)$ uzunluğu, $w$'nin negatif yaptığı pozitif köklerin sayısıdır. $\ell(ws_i)$, $w\alpha_i$'nin işaretine göre, $\ell(w) + 1$ ya da $\ell(w) - 1$'dir (@prop:wgrp-length-inversions). Uzunluğu en küçük olmayan bir kelime iki harf kaybedebilir (@lem:wgrp-deletion).
- Herhangi iki oda için tam olarak bir $w \in W$ birincisini ikincisine gönderir. Aynısı tabanlar için de geçerlidir (@thm:wgrp-regular).
- $E$'deki her yörüngenin kapalı temel odada tam olarak bir noktası vardır (@prop:wgrp-fundamental-domain). Bu noktanın sabitleyenini, onu sabit bırakan basit yansımalar üretir (@prop:wgrp-stabilizer).
- $w_0$ en uzun elemanı $\Phi^+$'yı $\Phi^-$'ye gönderir, uzunluğu $N$'dir ve $w_0^2 = e$'dir (@prop:wgrp-longest).
- $m_{ii} = 1$ ve $m_{ij} \in \{2, 3, 4, 6\}$ olan $(s_is_j)^{m_{ij}} = e$ bağıntıları $W$'nin bir sunumunu verir (@thm:wgrp-presentation).
- $W$'nin mertebesi, $\ell$ yörünge büyüklüğünün çarpımıdır (@alg:wgrp-order). Her indirgenemez tipte $2N = \ell h_W$'dir (@prop:wgrp-coxeter-table).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $W$, $W(\Phi)$ | $\Phi$ kök sisteminin Weyl grubu | @sec:wgrp-definition |
| $s_i$ | $\alpha_i$ basit kökünün basit yansıması | @sec:wgrp-simple |
| $a_{ij}$ | iki basit kökün $2(\alpha_i, \alpha_j)/(\alpha_j, \alpha_j)$ tam sayısı | @sec:wgrp-simple |
| $\ell(w)$ | $w$'nin uzunluğu, çarpımı $w$ olan basit yansımaların en küçük sayısı | @sec:wgrp-length |
| $\operatorname{Inv}(w)$ | $w$'nin negatif köklere gönderdiği pozitif köklerin kümesi | @sec:wgrp-length |
| $n(w)$ | $\operatorname{Inv}(w)$'nin eleman sayısı, $w$'nin uzunluğuna eşit | @sec:wgrp-length |
| $C$, $\overline{C}$ | temel oda ve kapalı temel oda | @sec:wgrp-chambers |
| $w_0$ | $W$'nin en uzun elemanı | @sec:wgrp-longest |
| $N$ | pozitif köklerin sayısı | @sec:wgrp-longest |
| $m_{ij}$ | $s_i$ ve $s_j$ basit yansımalarının çarpımının mertebesi | @sec:wgrp-presentation |
| $c$ | bütün basit yansımaların, numaralarının sırasıyla çarpımı | @sec:wgrp-orders |
| $h_W$ | Coxeter sayısı, $c$'nin mertebesi | @sec:wgrp-orders |
