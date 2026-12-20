---
title: Özet
source: content/A6-modules/07-injective-flat/summary.md
source_hash: "7ac4425a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Her bire bir $A \to B$ dönüşümü boyunca her $A \to E$ dönüşümü genişletilebiliyorsa $E$ modülüne injektif denir. O zaman $\operatorname{Hom}_R(-, E)$ tamdır ve $E$, onu içeren her modülün bir toplam terimidir (@prop:injf-injective-forms).
- Baer ölçütü gereğince, dönüşümleri sol ideallerden $R$'ye genişletmek yeter (@thm:injf-baer). Bir esas ideal bölgesi üzerinde injektif, bölünebilir demektir (@thm:injf-pid-divisible). Bu yüzden $\mathbb{Q}$, $\mathbb{Q}/\mathbb{Z}$ ve Prüfer grupları $\mathbb{Z}(p^\infty)$ injektiftir, $\mathbb{Z}$ ve $\mathbb{Z}/n$ ise değildir.
- $\mathbb{Q}/\mathbb{Z}$, $\mathbb{Z}(p^\infty)$ gruplarının direkt toplamıdır. Bu grupların has alt grupları sonlu devirli $H_k$ gruplarıdır (@prop:injf-prufer). $\mathbb{Z}(p^\infty)$ içinde $n$'ye bölmenin $p^j$ çözümü vardır. Burada $p^j$, $n$ içindeki $p$ kuvvetidir (@alg:injf-prufer).
- $M \to \mathbb{Q}/\mathbb{Z}$ karakterleri $M$'nin elemanlarını ayırır (@prop:injf-character). Bu yüzden her modül, $\mathbb{Q}/\mathbb{Z}$ kopyalarının bir $D$ çarpımı için, injektif $\operatorname{Hom}_{\mathbb{Z}}(R, D)$ modülünün bir alt modülüdür (@thm:injf-enough-injectives).
- $- \otimes_R N$ bire bir dönüşümleri bire bir bırakıyorsa $N$ modülüne düz denir. Projektif modüller düzdür (@prop:injf-projective-flat) ve bir esas ideal bölgesi üzerinde düz, burulmasız demektir (@thm:injf-flat-torsion-free). Bu yüzden $\mathbb{Q}$, $\mathbb{Z}_{(p)}$ ve $\mathbb{Z}^{\mathbb{N}}$ düzdür ama projektif değildir. Değişmeli bir halka üzerinde $N$ ancak ve ancak $N^+$ injektif ise düzdür (@prop:injf-lambek).
- Yerelleştirilmiş modül $S^{-1}M$, $m/s$ kesirlerinden oluşur. Bir $u \in S$ için $u(s'm - sm') = 0$ ise $m/s = m'/s'$ olur (@def:injf-localized-module). Bu modül $S^{-1}R \otimes_R M$'dir (@thm:injf-localization-tensor). $n$ içindeki $p$ kuvveti $p^e$ ise $\mathbb{Z}_{(p)} \otimes \mathbb{Z}/n \cong \mathbb{Z}/p^e$ olur (@eq:injf-zp-zn).
- Yerelleştirme tamdır, bu yüzden $S^{-1}R$ düzdür (@prop:injf-localization-exact). Bir modül ancak ve ancak her maksimal idealde $0$ ise $0$'dır. Bir dönüşüm de ancak ve ancak her maksimal idealde bire bir (örten) ise bire birdir (örtendir) (@thm:injf-local-global).
- $\mathbb{Z}$ üzerinde serbest ile projektif aynıdır, düz burulmasızdır ve injektif bölünebilirdir. @fig:injf-table içinde bu özelliklere sahip sekiz grup işaretlenmiştir.
