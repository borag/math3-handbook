---
title: Özet
source: content/F7-type-theory/02-simple-types/summary.md
source_hash: "dd2ccce7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Kendine uygulama, tipsiz hesabı bir mantık için uygunsuz kılar (@sec:stlc-why); basit tipler bunu engeller.
- Basit tipler, atomlardan $\to$ ile kurulur (@def:stlc-type). var, ${\to}\mathrm{I}$ ve ${\to}\mathrm{E}$ kuralları $\Gamma \vdash M : A$ biçimindeki yargıları türetir (@def:stlc-context, @def:stlc-typing, @fig:stlc-rules). Bu, Church ya da Curry biçiminde yapılabilir (@fig:stlc-church-curry) ve `Check` türetimleri kurar (@alg:stlc-check).
- Tipleme zayıflatma ve üretim özelliklerini, Church biçiminde de tiplerin tekliği özelliğini taşır (@prop:stlc-weakening, @prop:stlc-generation, @prop:stlc-unique-type). Tiplenebilir hiçbir terim $x x$ içermez (@prop:stlc-no-omega). β-adımları tipleri korur (@prop:stlc-substitution, @thm:stlc-subject-reduction); β-genişlemeleri korumak zorunda değildir.
- Saf bir terimin tipleri, tip denklemlerinin çözümleridir (@prop:stlc-equations). Robinson birleştirmesi bu denklemleri çözer ya da bulunma kontrolünde başarısız olur (@alg:stlc-infer, @prop:stlc-unification, @fig:stlc-unification). Bu yüzden her tiplenebilir terimin bir esas tipi vardır (@def:stlc-unifier, @thm:stlc-principal).
- Bir adım yalnızca daha küçük dereceli redeksler oluşturur (@def:stlc-degree, @lem:stlc-created). Bu yüzden her tipli terimin bir normal biçimi vardır (@thm:stlc-weak-normalization, @alg:stlc-normalize, @fig:stlc-degrees). Bu, belki üsteller kulesi kadar çok adımdan sonra gerçekleşir (@eq:stlc-tower-lower, @fig:stlc-tower).
- Tait'in indirgenebilir terimleri CR1'den CR3'e kadar olan özellikleri sağlar (@def:stlc-reducible, @fig:stlc-reducibility, @prop:stlc-reducible-sn). @lem:stlc-abstraction ile birlikte her tipli terim indirgenebilirdir (@thm:stlc-tait). Dolayısıyla her tipli terim güçlü normalleşendir (@thm:stlc-strong-normalization).
- $N$ tipinde kapalı normal terimler Church sayıları ve $\lambda f.f$'tir (@lem:stlc-closed-normal). Tanımlanabilen fonksiyonlar genişletilmiş polinomlardır (@fig:stlc-numerals, @thm:stlc-schwichtenberg). Bu yüzden öncel fonksiyonu tanımlanamaz (@prop:stlc-no-predecessor) ve hesap, kendisini $N$ tipinde yorumlayamaz (@prop:stlc-no-interpreter).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $o$, $o'$ | temel tipler | @sec:stlc-rules |
| $A \to B$ | $A$'dan $B$'ye fonksiyonların tipi | @sec:stlc-rules |
| $\Gamma \vdash M : A$ | $M$ terimi, $\Gamma$ bağlamında $A$ tipindedir | @sec:stlc-rules |
| $\operatorname{dom}(\Gamma)$ | $\Gamma$ bağlamının değişkenleri | @sec:stlc-rules |
| $\lvert M \rvert$ | Church biçimindeki bir terimin silmesi, yani saf terimi | @sec:stlc-rules |
| $A \times B$, $A + B$ | iki tipin çarpımı ve toplamı | @sec:stlc-rules |
| $\tau(M)$, $E(M)$ | saf bir terimin değişkenli tipi ve denklemleri | @sec:stlc-inference |
| $\delta(A)$ | bir tipin derecesi, yani yüksekliği | @sec:stlc-weak |
| $N_A$ | $A$ tipindeki Church sayılarının $(A \to A) \to A \to A$ tipi; $N$, $N_o$'dur | @sec:stlc-weak |
| $2 \uparrow\uparrow k$ | $k$ tane ikiden oluşan kule | @sec:stlc-weak |
| $\mathrm{Red}_A$ | $A$ tipinin indirgenebilir terimleri | @sec:stlc-tait |
| $M[\vec{x} := \vec{N}]$ | eşzamanlı yerine koyma | @sec:stlc-tait |
| $\overline{n}_A$ | $n$'nin $A$ tipindeki Church sayısı | @sec:stlc-expressive |
