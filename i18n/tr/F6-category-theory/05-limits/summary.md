---
title: Özet
source: content/F6-category-theory/05-limits/summary.md
source_hash: "257c57a4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir son nesneye her nesneden tek bir morfizma gider, bir başlangıç nesnesinden ise her nesneye tek bir morfizma gider. Herhangi iki son nesne tek bir izomorfizmayla izomorftur (@prop:lim-terminal-unique).
- $X$ ile $Y$'nin çarpımı, her morfizma çiftinin tek bir biçimde üzerinden geçtiği iki izdüşümü olan bir nesnedir. Koçarpım bunun dualidir (@def:lim-product). Çarpımlar; kümelerin, grupların, halkaların ve uzayların direkt çarpımlarıdır. Koçarpımlar ayrık birleşim, değişmeli grupların direkt toplamı ve grupların serbest çarpımıdır (@ex:lim-coproducts).
- $f, g \colon X \to Y$ morfizmalarının eşitleyicisi, $f \circ e = g \circ e$ koşulunu sağlayan evrensel $e$ morfizmasıdır. Koeşitleyici bunun dualidir (@def:lim-equalizer). Bir homomorfizmanın çekirdeği bir eşitleyicidir (@prop:lim-kernel-equalizer). Bölüm kümeleri, bölüm grupları ve bölüm uzayları koeşitleyicilerdir (@ex:lim-coequalizers).
- Bir geri çekme karesi, $X \times_Z Y$ lif çarpımını evrensel yapar. Bir ileri itme karesi ise iki nesneyi üçüncü bir nesne boyunca yapıştırır (@def:lim-pullback). Geri çekme kareleri yapıştırılabilir (@prop:lim-pasting). Bir monomorfizmanın geri çekmesi bir monomorfizmadır (@prop:lim-mono-pullback). Kama toplamları, yapıştırma uzayları ve birleştirilmiş serbest çarpımlar ileri itmelerdir (@ex:lim-pushouts).
- Bir diyagram, küçük bir kategoriden çıkan bir $D \colon J \to \mathcal{C}$ funktörüdür (@def:lim-diagram). Onun üzerindeki bir koni, $D$ ile değişmeli olan bir morfizma ailesidir (@def:lim-cone) ve bir limit, son nesne olan bir konidir (@def:lim-limit). Limitler, tek bir izomorfizma farkıyla tektir (@thm:lim-unique). $\mathsf{Set}$ içinde limit uyumlu ailelerin kümesidir ve kolimit ayrık birleşimin bir bölüm kümesidir (@prop:lim-set). $p$-adik tam sayılar, $\mathbb{Z}/p^n$ halkalarının limitidir.
- Her limit, çarpımlar arasındaki iki morfizmanın eşitleyicisidir (@thm:lim-products-equalizers). Bu yüzden $\mathsf{Set}$, $\mathsf{Grp}$, $\mathsf{Ab}$, $\mathsf{Mod}_R$, $\mathsf{Ring}$ ve $\mathsf{Top}$ tamdır. $\mathsf{Top}$ başlangıç ve varış topolojilerini alır (@thm:lim-top). Bir kısmi sıralı küme ancak ve ancak tam bir kafes ise tamdır (@prop:lim-complete-lattice). Cisimler kategorisinde $\mathbb{F}_2$ ile $\mathbb{F}_3$'ün çarpımı yoktur (@prop:lim-fields).
- Bir funktör limitleri koruyabilir, yansıtabilir ya da yaratabilir (@def:lim-preserves). Hom-funktörleri limitleri korur (@thm:lim-hom-preserves). $\mathsf{Grp} \to \mathsf{Set}$ unutkan funktörü limitleri yaratır (@prop:lim-grp-creates) ama koçarpımları korumaz. $\mathsf{Top} \to \mathsf{Set}$ unutkan funktörü limitleri ve kolimitleri korur, ama ne limitleri ne de kolimitleri yaratır. Bir funktör kategorisinde limitler her nesnede ayrı ayrı hesaplanır (@thm:lim-pointwise) ve limitler limitlerle yer değiştirir (@cor:lim-commute).
- Filtreli bir kategoride nesneler ve paralel morfizmalar için üst sınırlar vardır (@def:lim-filtered). Kümelerin filtreli bir kolimitinde iki eleman, daha sonraki bir aşamada eşit olurlarsa eşittir (@prop:lim-filtered-set). Rasyonel sayılar ve Prüfer grubu filtreli kolimitlerdir. Kümelerin filtreli kolimitleri sonlu limitlerle yer değiştirir (@thm:lim-filtered-commute) ve varsayımlar gereklidir.
- `finlim` paketi, sonlu kümelerin sonlu diyagramlarının limitlerini uyumlu aileler olarak, kolimitlerini ise birleştir-bul ile hesaplar. Bir koninin evrensel özelliğini, verilen bir tepe nesnesine sahip bütün konileri test ederek kontrol eder.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\langle f, g \rangle$ | bir çarpımın içine giden, bileşenleri $f$ ve $g$ olan morfizma | @sec:lim-products |
| $[f, g]$ | bir koçarpımdan çıkan, bileşenleri $f$ ve $g$ olan morfizma | @sec:lim-products |
| $X \times_Z Y$ | $X$'ten $Z$'ye $f$ ve $Y$'den $Z$'ye $g$ dönüşümlerinin lif çarpımı, bir geri çekme karesinin tepe nesnesi | @sec:lim-pullbacks |
| $B \sqcup_A C$ | $A$'dan $B$'ye $f$ ve $A$'dan $C$'ye $g$ dönüşümlerinin ileri itmesi, $B$ ile $C$'nin $A$ boyunca yapıştırılması | @sec:lim-pullbacks |
| $\lim D$ | bir $D$ diyagramının limiti | @sec:lim-general |
| $\operatorname{colim} D$ | bir $D$ diyagramının kolimiti | @sec:lim-general |
