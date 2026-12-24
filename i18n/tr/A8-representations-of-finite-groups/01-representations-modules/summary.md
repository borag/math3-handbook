---
title: "Özet"
source: content/A8-representations-of-finite-groups/01-representations-modules/summary.md
source_hash: "823eb0d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $G$'nin $k$ üzerinde bir temsili, bir $\rho: G \to \mathrm{GL}(V)$ homomorfizmasıdır ve derecesi $\dim V$'dir (@def:rgal-representation). Üçgen, $S_3$'e dereceleri $2$ ve $3$ olan iki temsil verir ve bir taban değişikliği izleri korur.
- Aşikâr temsil, işaret temsili, permütasyon temsilleri (@def:rgal-permutation) ve düzenli temsil (@def:rgal-regular) birçok grup için vardır. Bir permütasyon matrisinin izi sabit noktaları sayar. $C_n$ birim kökleriyle, $D_4$ ve $Q_8$ $2 \times 2$ matrislerle, $S_n$ toplamı $0$ olan vektörler üzerinde, $A_4$ ve $S_4$ dönmelerle etki eder.
- Örgüleyen dönüşümler temsilleri karşılaştırır (@def:rgal-intertwining); çekirdekleri ve görüntüleri alt temsillerdir (@prop:rgal-kernel-image). Üçgenin düzlemi indirgenemezdir (@prop:rgal-s3-irreducible) ve indirgenemezlik cisme bağlıdır.
- $G$'nin $k$ üzerindeki temsilleri $k[G]$-modülleridir; örgüleyen dönüşümler homomorfizmalar, indirgenemez temsiller basit modüllerdir (@thm:rgal-modules). Schur lemması gereğince sonlu bir değişmeli grubun $\mathbb{C}$ üzerindeki indirgenemez temsillerinin derecesi $1$'dir (@thm:rgal-abelian-degree-one) ve merkez skalerlerle etki eder.
- Dual, $\rho(g^{-1})^{\mathsf{T}}$ ile (@def:rgal-dual), tensör çarpımı Kronecker çarpımlarıyla (@def:rgal-tensor) etki eder ve $\operatorname{Hom}(V, W) \cong V^{*} \otimes W$ olur (@prop:rgal-dual-tensor-hom).
- $\operatorname{Hom}_G(V, W) = \operatorname{Hom}(V, W)^G$ olur (@thm:rgal-hom-invariants). Doğrusal karakterler $G/G'$ üzerinden çarpanlara ayrılır (@prop:rgal-linear-abelianization) ve $S_n$'nin doğrusal karakterleri tam olarak aşikâr temsil ile işaret temsilidir (@prop:rgal-sign-standard).
- $S_3$'ün indirgenemez temsillerinin dereceleri $1, 1, 2$, $D_4$'ünkilerin dereceleri $1, 1, 1, 1, 2$'dir. $\mathbb{F}_2$ üzerinde $C_2$'nin kaymasının, değişmez tümleyeni olmayan değişmez bir doğrusu vardır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\rho(g)$ | bir $G$ grubunun bir $V$ vektör uzayı üzerindeki temsili | @sec:rgal-opening |
| $\mathrm{GL}(V)$ | bir $V$ vektör uzayının tersinir doğrusal dönüşümlerinin grubu | @sec:rgal-opening |
| $\operatorname{Hom}_G(V, W)$ | $V$'den $W$'ye örgüleyen dönüşümler | @sec:rgal-intertwiners |
| $V^{*}$ | $V$'nin, dual temsille birlikte dual uzayı | @sec:rgal-constructions |
| $V^G$ | $G$'nin bir $V$ temsilinin değişmez vektörleri | @sec:rgal-invariants |
| $\chi(g)$ | $G$'nin bir karakteri; bu bölümde bir doğrusal karakter | @sec:rgal-invariants |
