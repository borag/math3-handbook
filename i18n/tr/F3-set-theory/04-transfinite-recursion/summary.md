---
title: Özet
source: content/F3-set-theory/04-transfinite-recursion/summary.md
source_hash: "7a9f5990"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Sonlu ötesi tümevarım, tek bir adımdan yola çıkarak bir önermeyi bir iyi sıralamanın her noktası için ve her ordinal için ispatlar: önerme $\alpha$'nın altında doğruysa $\alpha$'da da doğrudur (@thm:tfr-induction). Adım, $0$, ardıl ve limit durumlarına ayrılır (@prop:tfr-induction-three). $\omega$'yı geçmek için limit durumu gerekir.
- Boş olmayan her alt kümesinin bir minimal elemanı varsa bir bağıntı iyi temellidir (@def:tfr-well-founded). Tümevarım her iyi temelli bağıntı üzerinde işe yarar (@prop:tfr-well-founded-induction). Temel aksiyomu sayesinde elemanlık bağıntısı her küme üzerinde iyi temellidir ve boş olmayan her sınıfın bir $\in$-minimal elemanı vardır (@prop:tfr-epsilon-well-founded).
- Sonlu bir iyi temelli bağıntıda bir noktanın rankı, o noktadan başlayan en uzun azalan zincirin uzunluğudur. @alg:tfr-rank bunu özyinelemeyle hesaplar ve döngüleri bulur.
- Bir sınıf fonksiyonu bir formülle verilir (@def:tfr-class-function). Her $G$ sınıf fonksiyonu için, ordinaller üzerinde $F(\alpha) = G(F \restriction \alpha)$ koşulunu sağlayan tek bir $F$ sınıf fonksiyonu vardır (@thm:tfr-recursion, @prop:tfr-recursion-unique). İspat yaklaşımları birleştirir ve bir limitte onları toplamak için değiştirmeyi kullanır. Aynısı iyi temelli bir bağıntı üzerinde de geçerlidir (@thm:tfr-recursion-wf).
- Üç durumlu özyineleme $F(0)$'ı, $F(\alpha)$'dan $F(\alpha + 1)$'i ve önceki değerlerden $F(\lambda)$'yı verir (@prop:tfr-three-cases). Örnekler bir fonksiyonun yinelemeleri, $1 + \omega = \omega \ne \omega + 1$ olan $\alpha + \beta$ toplamı ve $V_\alpha$ aşamalarıdır.
- Bir normal fonksiyon kesin artandır ve limitlerde süreklidir (@def:tfr-normal). Bu fonksiyon için $f(\alpha) \ge \alpha$ olur ve $\sup_n f^n(\alpha)$, $\alpha$'ya eşit ya da ondan büyük en küçük sabit noktasıdır (@thm:tfr-fixed-point). $\alpha \mapsto \omega + \alpha$ fonksiyonunun en küçük sabit noktası $\omega^2$'dir.
- Bir küme üzerindeki iyi temelli ve genişlemeli bir bağıntı, $\pi(x) = \{\pi(y) : y \mathrel{R} x\}$ çöküşüyle, tek bir geçişken küme üzerindeki $\in$ ile izomorftur (@def:tfr-extensional, @thm:tfr-mostowski). Bir iyi sıralamanın çöküşü onun sıra tipidir. @alg:tfr-collapse, sonlu bir bağıntının çöküşünü Ackermann kodları olarak hesaplar.
- Mathlib'de `WellFounded.fix` iyi temelli bir bağıntı üzerinde özyinelemedir, `Ordinal.limitRecOn` üç durumlu özyinelemedir, `Order.IsNormal` bir normal fonksiyondur ve `Ordinal.nfp` bir sonraki sabit noktadır. Mathlib'de Mostowski çöküşü yoktur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{pred}_{R}(x)$ | bir $R$ bağıntısı altında $x$'in öncüllerinin kümesi | @sec:tfr-well-founded |
| $\operatorname{rk}_{R}(x)$ | iyi temelli bir $R$ bağıntısında $x$'in rankı | @sec:tfr-well-founded |
| $\pi$ | iyi temelli ve genişlemeli bir bağıntının Mostowski çöküşü | @sec:tfr-mostowski |
