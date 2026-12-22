---
title: Lean'in çekirdeği ve üç aksiyomu
source: content/F7-type-theory/12-lean-kernel/index.md
source_hash: "dd8273af"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F4, Lean'e küçük bir çekirdek ve üç aksiyom aracılığıyla güvenmişti, Bölüm 9 ise tümevarımsal yapılar hesabı için bir çekirdek kurmuştu. Bu bölüm Lean 4'ün çekirdeğinin kendisini okur: ifadelerini, tanımsal eşitlik denetimini ve bölüm tiplerini. Sonra üç aksiyomu okur, Diaconescu teoremini ve `#print axioms` komutunun anlamını ispatlar ve Lean tarafından denetlenmiş bir ispatın bizden hâlâ neye güvenmemizi istediğini listeler. @fig:lkern-opening, bir bildirimin Lean içindeki yolunu gösterir.

::: figure fig:lkern-opening {fig=f7-lkern-opening width=1.0}
Bir bildirimin kaynak metinden ortama kadar izlediği yol. Ayrıştırıcı ve ayrıntılandırıcı, taktikler ve tip sınıflarıyla birlikte, metadeğişkensiz bir bildirim kurar. Boyalı gösterilen çekirdek bu bildirimi denetler. Bağımsız denetleyiciler onun dışa aktarımını yeniden denetler. Yalnızca boyalı kısma güvenmek gerekir.
:::

`examples/F7/lkern` Go paketi Lean 4'ün dışa aktarım biçimini okur, `#print axioms` sonucunu hesaplar ve bir dışa aktarım parçasını Bölüm 9'un çekirdeğiyle denetler. Bu bölümde Lean hakkında yapılan her iddia Lean 4.36.0 ile, Mathlib hakkındaki iddialar ise math3-lean'in kullandığı sürümle kontrol edildi.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir çekirdek ifadesinin kurucularını ve Lean'in sabit türlerini adlandırmak;
- Lean'in tanımsal eşitlik denetimini, yüksekliğe göre tembel açma ile birlikte izlemek;
- yapılar için η'yı ve ispat ilgisizliğini çekirdeğin kuralları olarak ifade etmek ve literallerin neyin yerine geçtiğini söylemek;
- bölüm tiplerinin dört sabitini vermek ve fonksiyon genişlemesini çekirdekte izlemek;
- Diaconescu teoremini ispatlamak ve `Classical.em` ispatını satır satır okumak;
- `#print axioms` komutunun neyi hesapladığını söylemek ve aksiyom listesinin yeterli olduğunu ispatlamak;
- dışa aktarım biçimini okumak ve Lean tarafından denetlenmiş bir ispatın bizden hâlâ neye güvenmemizi istediğini söylemek.

## Ön koşullar

F4'ten çekirdek ve ayrıntılandırıcıyı (@def:tac-proof-kernel, @def:tac-elaboration), standart aksiyomları (@def:tac-standard-axioms) ve fonksiyon genişlemesiyle birlikte bölüm tiplerini (@def:sfq-quotient-type, @prop:sfq-funext-from-quot) bilmeniz gerekir. Bölüm 1'den de Bruijn indislerini (@def:ulc-de-bruijn), Bölüm 8'den özyineleyicileri (@def:indt-recursor) bilmeniz gerekir. Bölüm 9'dan global ortamı (@def:cic-environment) ve çekirdeği, zayıf baş normal biçimi ve çevrimiyle birlikte (@alg:cic-kernel, @alg:cic-whnf, @alg:cic-defeq) bilmeniz gerekir. Bölüm 10'dan ispat ilgisizliğini (@prop:univ-irrelevance), Bölüm 11'den Lean'de özdeşlik ispatlarının neden tek olduğunu (@prop:idty-lean-uip) bilmeniz gerekir.
