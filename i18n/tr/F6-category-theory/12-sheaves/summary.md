---
title: "Özet"
source: content/F6-category-theory/12-sheaves/summary.md
source_hash: "74037f80"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $X$ uzayı üzerindeki bir ön demet, $\mathsf{Open}(X)$ açık kümeler kategorisinin karşıtı üzerinde, $F(U)$ kesitleri ve $s \mapsto s|_V$ kısıtlama dönüşümleri olan bir funktördür (@def:shv-presheaf).
- Demet, her örtü için yerelliği ve yapıştırmayı sağlayan (@def:shv-sheaf), yani her örtü için bir eşitleyici veren (@thm:shv-equalizer) bir ön demettir. Sürekli dönüşümler, türevlenebilir fonksiyonlar ve bir dönüşümün kesitleri demet oluşturur (@prop:shv-continuous). Sınırlı fonksiyonlar ve sabitler oluşturmaz; sabit ön demet, ancak ve ancak boş olmayan açık kümeler bağlantılı ise bir demettir (@prop:shv-constant-connected).
- Ayrık bir uzay üzerindeki demetler küme aileleridir (@prop:shv-discrete), Sierpiński uzayı üzerindeki demetler kümeler arasındaki fonksiyonlardır (@prop:shv-sierpinski). Sonlu bir uzay üzerindeki demetleri, en küçük $U_x$ açık kümeleri üzerindeki değerleri belirler (@prop:shv-finite).
- $F_x$ sapı, $x$'i içeren açık kümeler üzerinden $F(U)$ kümelerinin filtreli kolimitidir ve elemanları filizlerdir (@def:shv-stalk). Bir demette filizler kesitleri belirler (@prop:shv-germs-equal) ve demetlerin bir morfizması, ancak ve ancak saplar üzerinde bir izomorfizma ise bir izomorfizmadır (@thm:shv-stalks-iso).
- $\operatorname{Et}(F)$ étalé uzayı, $X$ üzerinde bir yerel homeomorfizmadır (@def:shv-etale) ve demetler yerel homeomorfizmalara denktir (@thm:shv-etale-equivalence). $\underline{A}$ sabit demeti yerel sabit fonksiyonlardan oluşur (@def:shv-constant); çember üzerindeki helis ise sabit olmayan bir yerel sabit demet verir.
- $F^{\#}$ demetleştirmesi $\operatorname{Et}(F)$'nin sürekli kesitlerinden oluşur, sapları korur ve demetleri yansıtıcı bir alt kategori yapar (@thm:shv-sheafification). $P_A$'yı $\underline{A}$'ya dönüştürür (@prop:shv-constant).
- Değişmeli grup demetleri, çekirdekleri kesit kesit alınan ve koçekirdekleri demetleştirilen bir Abel kategorisi oluşturur (@thm:shv-abelian). Üstel dönüşüm saplar üzerinde örtendir, global kesitler üzerinde değildir (@prop:shv-exponential).
- Sürekli bir $f$ dönüşümü, $f^{-1} \dashv f_\ast$ olmak üzere (@thm:shv-image-adjunction), $f_\ast$ direkt görüntüsünü ve $f^{-1}$ ters görüntüsünü verir (@def:shv-images). Global kesitler, sabit demetler, saplar ve gökdelen demetleri bunların örnekleridir.
- `sheaf` paketi demet koşulunu bütün örtüler üzerinde kontrol eder (@alg:shv-check) ve sonlu uzaylar üzerinde demetleştirir (@alg:shv-sheafify).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathsf{Open}(X)$ | bir $X$ uzayının açık kümelerinin kategorisi; $U$, $V$'nin içinde olduğunda $U$'dan $V$'ye tek bir morfizma vardır | @sec:shv-presheaves |
| $s\vert_V$ | bir ön demetin $s$ kesitinin bir $V$ açık kümesine kısıtlaması | @sec:shv-presheaves |
| $\mathsf{PSh}(X)$ | bir $X$ uzayı üzerindeki küme ön demetlerinin kategorisi | @sec:shv-presheaves |
| $\mathsf{Sh}(X)$ | bir $X$ uzayı üzerindeki küme demetlerinin kategorisi | @sec:shv-sheaves |
| $F_x$ | bir $F$ ön demetinin bir $x$ noktasındaki sapı, yani $x$'i içeren $U$ açık kümeleri üzerinden $F(U)$ kümelerinin kolimiti | @sec:shv-stalks |
| $[s]_x$ | bir ön demetin $s$ kesitinin bir $x$ noktasındaki filizi | @sec:shv-stalks |
| $\operatorname{Et}(F)$ | bir $F$ ön demetinin étalé uzayı, yani kesitlerinden gelen topolojiyle saplarının ayrık birleşimi | @sec:shv-etale |
| $F^{\#}$ | bir $F$ ön demetinin demetleştirmesi | @sec:shv-sheafification |
| $\underline{A}$ | değeri $A$ olan sabit demet, yani $A$'ya giden yerel sabit fonksiyonlar | @sec:shv-etale |
| $x_\ast A$ | bir $x$ noktasında, değeri $A$ olan gökdelen demeti | @sec:shv-sheafification |
| $f_\ast F$ | bir $F$ demetinin sürekli bir $f$ dönüşümü boyunca direkt görüntüsü; $V$ üzerindeki kesitleri $F(f^{-1}(V))$ | @sec:shv-images |
| $f^{-1} G$ | bir $G$ demetinin sürekli bir $f$ dönüşümü boyunca ters görüntüsü | @sec:shv-images |
