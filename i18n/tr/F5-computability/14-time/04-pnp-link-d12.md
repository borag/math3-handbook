---
title: "Bağlantı: D12'de P ve NP"
source: content/F5-computability/14-time/04-pnp-link-d12.md
source_hash: "00246139"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## D12'nin sınıfları {#sec:pnp-link-classes link=D12}

Bu kısım D12'nin Bölüm 11 ve 12'sine bağlanır. P, D12'nin [[complexity-class-p|P sınıfıdır]] (@def:npc-class-p). @def:pnp-np içindeki bir doğrulayıcı, girdisi $x \# y$ olan D12 [[np-verifier|doğrulayıcısıdır]] (@def:npc-verifier), bu yüzden NP, [[complexity-class-np|NP sınıfıdır]] (@def:npc-class-np). $\le_p$, @def:npc-reduction içindeki [[polynomial-time-reduction|polinom zamanlı indirgemedir]] ve [[np-complete|NP-tam]] kavramının anlamı @def:npc-complete tanımındaki gibidir.

@fig:pnp-opening içindeki tabloda P, karar verilebilir kümelere karşılık gelir. @prop:pnp-np-sigma-one gereğince NP h.s. kümelere, [[complexity-class-conp|coNP]] ise ko-h.s. kümelere karşılık gelir. [[cook-levin-theorem|Cook-Levin teoremi]] (@thm:ckl-cook-levin), $K$'nın tamlığına (@exr:rice-k-complete) karşılık gelir. Ancak köşegen yöntemi $K$'nın karar verilebilir olmadığını ispatlar, [[p-versus-np|P-NP problemi]] ise açıktır.

Fischer ve Rabin'in sınırı tahmin eden makineler için de geçerlidir [@fischer1974]. Bu yüzden Presburger aritmetiği NP içinde değildir (@fig:pnp-classes).

::: figure fig:pnp-classes {fig=f5-pnp-classes width=1.0}
P, NP içindedir. NP, karar verilebilir kümeler içindedir. Karar verilebilir kümeler, h.s. kümeler içindedir. Palindromlar ve $\mathrm{BH}$ P içindedir. SAT, NP-tamdır. Presburger aritmetiği karar verilebilirdir ve NP içinde değildir. $K$ h.s. bir kümedir ve karar verilebilir değildir, tümleyeni ise h.s. değildir.
:::
