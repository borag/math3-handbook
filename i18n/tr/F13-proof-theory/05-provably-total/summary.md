---
title: Özet
source: content/F13-proof-theory/05-provably-total/summary.md
source_hash: "fd3bf4bd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir fonksiyon, onu hesaplayan *bir* program varsa ve $T$ bu programın her girdide durduğunu ispatlıyorsa $T$ teorisinde ispatlanabilir biçimde tamdır (@def:ptot-provably-total). Aynı fonksiyon için başka bir program, $T$'nin güvenmediği bir program olabilir (@prop:ptot-other-program).
- $T$ h.s. ise ve ispatladığı bütün $\mathrm{Tot}(e)$ cümleleri doğruysa, en az bir hesaplanabilir tam fonksiyon $T$ içinde ispatlanabilir biçimde tam değildir (@thm:ptot-diagonal).
- Hızlı büyüyen hiyerarşi ardıllarda yineler, limitlerde bir köşegen alır (@def:ptot-fast-growing). Her fonksiyon, normun verdiği bir argümandan başlayarak kendisinden öncekilere baskındır (@thm:ptot-domination).
- Hardy hiyerarşisi tek tek adımları sayar (@def:ptot-hardy). Normal toplamlar için bir toplam yasası vardır ve bütün argümanlarda $H_{\omega^\alpha} = F_\alpha$'dır (@thm:ptot-hardy).
- Her $\alpha < \varepsilon_0$ için $\mathsf{PA}$ teorisi, $F_\alpha$ için bir programın tam olduğunu ispatlar (@thm:ptot-fast-total). Her $\alpha$ için bir ispat vardır, hepsi için ortak bir ispat yoktur.
- Denetimli bir dizi, bütçesi izin vermeden yeni bir uzun kod alamaz (@def:ptot-controlled). Uzunluğu, Hardy hiyerarşisinin, indisi yalnızca başlangıca ve denetime bağlı olan bir fonksiyonunun altındadır (@thm:ptot-controlled).
- Bölüm 4'ün adları her girdi için bir yanlışlar yolu verir: bu yolun sekuentlerinde $\exists y \, \theta(n, y)$ dışındaki bütün formüller yanlıştır. Ordinalleri düşer ve denetimlidir, sonunda da bir tanık durur (@lem:ptot-false-path).
- Demek ki bir fonksiyon ancak ve ancak en az bir $\alpha < \varepsilon_0$ için, onu $F_\alpha(n + 1)$ süresi içinde hesaplayan bir program varsa $\mathsf{PA}$ içinde ispatlanabilir biçimde tamdır (@thm:ptot-classification). $F_{\varepsilon_0}$ fonksiyonu hesaplanabilir ve tamdır ve $\mathsf{PA}$ onun için hiçbir programın tam olduğunu ispatlamaz (@cor:ptot-epsilon).
- $\mathrm{Rfn}_{\mathsf{PA}}$ yansıma ilkesi, “bu program bu girdide durur” biçimindeki cümlelerden $\mathsf{PA}$'nın yalnızca doğru olanları ispatladığını söyler. Tutarlılıktan daha güçlüdür (@prop:ptot-beyond-consistency) ve gücü $F_{\varepsilon_0}$'ın tam olmasının gücüne eşittir (@thm:ptot-reflection-equivalent).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathrm{Run}(e, x, s)$ | $s$, $e$ programının $x$ girdisi üzerindeki tamamlanmış bir çalışmasının kodudur | @sec:ptot-definition |
| $U(s)$ | $s$ çalışmasının çıktısı | @sec:ptot-definition |
| $\mathrm{Tot}(e)$ | $e$ programı her girdide durur | @sec:ptot-definition |
| $f^{(k)}$ | $k$ kez yinelenen $f$ | @sec:ptot-fast |
| $F_\alpha$ | hızlı büyüyen hiyerarşide indisi $\alpha$ olan fonksiyon | @sec:ptot-fast |
| $\alpha \to_n \beta$ | $n$ sayısıyla yapılan bir yürüyüş $\alpha$'dan $\beta$'ya götürür | @sec:ptot-fast |
| $H_\alpha$ | Hardy hiyerarşisinde indisi $\alpha$ olan fonksiyon | @sec:ptot-hardy |
| $\operatorname{cd}(a, n, i)$, $\operatorname{nb}(a, n, i)$ | $(a, n)$'den başlayan Hardy yürüyüşünde $i$ adım sonraki kod ve sayı | @sec:ptot-lower |
| $\hat{\omega}^a$ | $a$, $\alpha$'nın koduysa $\omega^\alpha$ kuvvetinin kodu | @sec:ptot-lower |
| $D(a)$ | $a$ kodundan başlayan Hardy yürüyüşü her sayı için biter | @sec:ptot-lower |
| $g^{(i)}(n)$ | denetimli bir dizinin $i$ numaralı elemanının normu için bütçe | @sec:ptot-controlled |
| $\hat{\eta}$ | her üssü $k$ kadar yükseltilmiş $\eta$ | @sec:ptot-controlled |
| $\operatorname{next}(h)$ | $h$ adının, yanlışlar yolunun aldığı öncülü | @sec:ptot-classification |
| $F_{\varepsilon_0}$ | $n \mapsto F_{e_n}(n)$ köşegen fonksiyonu | @sec:ptot-classification |
| $\mathrm{Rfn}_T$ | $T$ için yansıma ilkesi | @sec:ptot-reflection |
