---
title: Özet
source: content/G1-topology/08-filters-nets/summary.md
source_hash: "627b2202"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Sayılabilir tümleyenler doğrusunda ve $[0, \omega_1]$ içinde diziler kapanışı bulamaz: $\omega_1$, $[0, \omega_1)$ kümesinin kapanışındadır ve sayılabilir ordinallerden oluşan hiçbir dizi ona yakınsamaz (@prop:fil-omega-one). Bir dizisel uzayda dizisel kapalı kümeler kapalıdır (@def:fil-sequential-space) ve her birinci sayılabilir uzay diziseldir (@prop:fil-first-countable-sequential).
- Ağ, yönlendirilmiş bir küme üzerinde tanımlı bir fonksiyondur (@def:fil-directed-set, @def:fil-net). Bir ağ, $x$ noktasının her komşuluğunda sonunda bulunuyorsa $x$'e yakınsar (@def:fil-net-limit). Ağlar her uzayda kapanışı bulur, sürekliliği ve Hausdorff özelliğini test eder (@thm:fil-closure-nets, @thm:fil-continuity-nets, @thm:fil-hausdorff-nets).
- Alt ağ, indislerini yeni bir yönlendirilmiş kümeden alır (@def:fil-subnet). Bir nokta ancak ve ancak ağın bir alt ağı ona yakınsıyorsa bu ağın bir kümelenme noktasıdır (@def:fil-cluster-point, @thm:fil-cluster-subnet).
- Bir filtre tabanı bir filtre üretir (@def:fil-filter-base). $x$ noktasının komşulukları $\mathcal{N}(x)$ komşuluk filtresini oluşturur (@def:fil-neighbourhood-filter) ve bir filtre, $\mathcal{N}(x)$'i içeriyorsa $x$'e yakınsar (@def:fil-filter-limit). Bir filtrenin kümelenme noktası, ondan daha ince bir filtrenin limitidir (@lem:fil-cluster-finer). Filtreler seçim kullanmadan kapanışı bulur, sürekliliği ve Hausdorff özelliğini test eder (@thm:fil-closure-filters).
- Bir ağ kuyruklarının filtresini verir, bir filtre de ağını verir. İkisinin limitleri ve kümelenme noktaları aynıdır (@thm:fil-nets-filters). Mathlib bütün limitler için filtreleri kullanır; bunun için `Filter.Tendsto` ve `nhds` vardır.
- Bir ultrafiltre, kümelenme noktalarının her birine yakınsar (@lem:fil-ultra-cluster) ve bir dönüşüm altındaki görüntüsü bir ultrafiltredir (@prop:fil-image-ultrafilter). Evrensel ağlar ultrafiltrelerle eşleşir (@def:fil-universal-net).
- Bir uzay ancak ve ancak üzerindeki her ultrafiltre yakınsıyorsa kompakttır (@thm:fil-compact-ultrafilters); bu da ancak ve ancak içindeki her ağın yakınsak bir alt ağı varsa doğrudur (@thm:fil-compact-nets).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{N}(x)$ | bir $x$ noktasının komşuluk filtresi | @sec:fil-filters |
