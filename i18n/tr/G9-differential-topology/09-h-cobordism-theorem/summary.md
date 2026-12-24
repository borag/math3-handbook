---
title: Özet
source: content/G9-differential-topology/09-h-cobordism-theorem/summary.md
source_hash: "cbd652f8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir h-kobordizm, $\partial W = V \sqcup V'$ olan ve her iki içermenin de homotopi denkliği olduğu kompakt bir $W$ manifoldudur (@def:hcob-h-cobordism). Basit bağlantılı $W$, $V$ ve $V'$ için $H_*(W, V) = 0$ koşulu yeterlidir (@prop:hcob-homology-form).
- h-kobordizm teoremi: buna ek olarak $\dim W \geq 6$ ise $W$, $V \times [0, 1]$ manifolduna difeomorftur (@thm:hcob-h-cobordism).
- Bir $\lambda$-kulp ile bir $(\lambda+1)$-kulp, ikincinin yapıştırma küresi birincinin kuşak küresiyle tek bir noktada ve transversal olarak kesişirse sadeleşir. Çatılamanın önemi yoktur (@thm:hcob-first-cancellation, @cor:hcob-remove-pair).
- Zıt işaretli iki kesişim noktası, aralarında bir Whitney diski varsa yok olur. Boyut en az $5$ iken, bir ilmek büzülebilirse disk vardır ve işaretler disk üzerindeki çatıyı verir (@lem:hcob-disc-exists, @lem:hcob-frame, @thm:hcob-whitney-trick).
- Böylece $2 \leq \lambda \leq n - 4$, $n \geq 6$ ve $V$ basit bağlantılı ise sadeleşme için $\pm 1$ kesişim sayısı yeterlidir (@thm:hcob-second-cancellation).
- Boyutu en az $5$ olan basit bağlantılı bir $W$ içinde her 1-kulbu bir 3-kulpla değiştirebiliriz (@prop:hcob-index-0-1). Bunun nedeni, boyut en az $4$ iken homotop çemberlerin izotop olmasıdır (@lem:hcob-circles).
- Kaydırmalar ve yönlendirme değişiklikleri, determinantı $\pm 1$ olan her tam sayı matrisini bir taban değişikliği olarak gerçekleştirir (@lem:hcob-elementary, @thm:hcob-basis).
- Boyutu $n \geq 6$ olan ve bir noktanın homolojisine sahip kompakt bir manifold, kendisi ve sınırı basit bağlantılı ise bir disktir (@thm:hcob-disc).
- Boyutu $n \geq 6$ olan bir homotopi küresi, iki diskten ve bir yapıştırma dönüşümünden, yani $S^{n-1}$ küresinin bir difeomorfizmasından oluşur. Bu yüzden $S^n$ küresine homeomorftur ama her zaman difeomorf olması gerekmez (@thm:hcob-poincare).
- Boyutu en az $5$ olan kapalı basit bağlantılı manifoldlar ancak ve ancak difeomorf iseler h-kobordanttır (@cor:hcob-diffeomorphic).
- Başka temel gruplarda engel, $\operatorname{Wh}(\pi)$ içindeki torsiyondur (@thm:hcob-s-cobordism). $\dim W = 5$ için teorem homeomorfizmalar için geçerlidir, difeomorfizmalar için geçerli değildir (@thm:hcob-freedman-donaldson).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $V \sqcup V'$ | bir $W$ kobordizminin alt ve üst sınırı | @sec:hcob-statement |
| $C$, $C'$ | $p$'den $q$'ya giden ve bir Whitney diskini sınırlayan iki yay | @sec:hcob-whitney |
| $D^n \cup_\varphi D^n$ | sınırlarının bir difeomorfizmasıyla yapıştırılmış iki disk | @sec:hcob-spheres |
| $\mathbb{Z}[\pi]$ | temel grubun grup halkası | @sec:hcob-limits |
| $\operatorname{Wh}(\pi)$ | temel grubun Whitehead grubu | @sec:hcob-limits |
| $\tau(W, V)$ | bir h-kobordizmin torsiyonu | @sec:hcob-limits |
