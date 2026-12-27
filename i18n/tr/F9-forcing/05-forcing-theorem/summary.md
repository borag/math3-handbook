---
title: Özet
source: content/F9-forcing/05-forcing-theorem/summary.md
source_hash: "cbdc7ebf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $\mathbb{P}$-adı, bir ad ile bir koşuldan oluşan $(\sigma, p)$ ikililerinin bir kümesidir (@def:fnam-name). Değeri $\tau_G$, bir $(\sigma, p)$ girdisi bulunan ve $p \in G$ olan $\sigma_G$'lerin kümesidir (@def:fnam-value).
- $M[G]$, $M$'deki adların değerlerinin kümesidir. Sayılabilir ve geçişkendir, ordinalleri $M$'nin ordinalleridir ve $M$ ile $G$'yi içeren en küçük geçişken ZF modelidir (@thm:fnam-extension).
- $p \Vdash \varphi$, $p \in G$ olan her jenerik $G$ için $\varphi$'nin $M[G]$'de doğru olduğu anlamına gelir (@def:fnam-forces). $\Vdash^*$ bağıntısı yalnızca adlardan ve koşullardan söz eder (@def:fnam-star).
- $p$'nin altındaki koşulların yoğun bir kümesi için geçerli olan, $p$ için de geçerlidir ve her koşulun $\varphi$'ye karar veren bir genişlemesi vardır (@lem:fnam-star-rules, @cor:fnam-rules).
- Zorlama teoremi: $M[G]$'de doğru olan, bir $p \in G$ tarafından zorlanır (@thm:fnam-truth) ve her formül için $\Vdash$ bağıntısı $M$'de tanımlanabilirdir (@thm:fnam-definability).
- $M[G]$ bir ZFC modelidir. $M[G]$'deki her sonlu aksiyom listesi için $M$'de sonlu bir liste yeterlidir (@thm:fnam-zfc). Bir yoğun gömme genişlemeleri değiştirmez (@prop:fnam-dense-embedding).
- Adlar bir antizincir üzerinde birbirine yapıştırılabilir (@lem:fnam-mixing). Bu yüzden zorlanan bir varlık önermesinin tanığı olan bir ad vardır (@lem:fnam-maximum) ve $A \in M$ kümesinin $M[G]$'deki her alt kümesinin bir güzel adı vardır (@prop:fnam-nice-names).
- Bir zorlama argümanı şunu ispatlar: ZFC tutarlıysa, ZFC'ye $\psi$ eklenerek elde edilen teori de tutarlıdır. Bunun için bir ZFC modeli gerekmez (@thm:fnam-consistency).
- $\varphi$'yi zorlayan koşullar, tamlamanın bir $\lVert \varphi \rVert$ elemanını oluşturur ve mantıksal işaretler cebirin işlemlerine dönüşür (@def:fnam-boolean-value, @prop:fnam-boolean-rules).
- Sonlu kısmi sıralı kümeler, sonlu adlar ve sınırlı formüller için bir program değerleri ve zorlama bağıntısını hesaplar (@alg:fnam-evaluate, @alg:fnam-force).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $M^{\mathbb{P}}$ | $M$'deki $\mathbb{P}$-adlarının sınıfı | @sec:fnam-names |
| $\operatorname{level}(\tau)$ | $\tau$ adı için özyinelemenin adım sayısı, bir ordinal | @sec:fnam-names |
| $\tau_G$ | $\tau$ adının $G$ filtresi için değeri | @sec:fnam-names |
| $M[G]$ | $M$'nin $G$ ile jenerik genişlemesi | @sec:fnam-names |
| $\check{x}$ | $x$'in kanonik adı | @sec:fnam-names |
| $\dot{G}$ | jenerik filtrenin adı | @sec:fnam-names |
| $\operatorname{up}(\sigma, \tau)$, $\operatorname{op}(\sigma, \tau)$ | değerlerin ikilisi ve sıralı ikilisi için adlar | @sec:fnam-names |
| $p \Vdash \varphi$ | $p$ koşulu $\varphi$'yi zorlar | @sec:fnam-forcing |
| $p \Vdash^* \varphi$ | $M$'de yalnızca adlar ve koşullarla tanımlanan bağıntı | @sec:fnam-star |
| $\lVert \varphi \rVert$ | $\varphi$'nin Boole değeri | @sec:fnam-metatheory |
