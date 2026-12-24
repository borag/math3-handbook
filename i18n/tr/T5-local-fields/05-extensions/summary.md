---
title: "Özet"
source: content/T5-local-fields/05-extensions/summary.md
source_hash: "9724a257"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Tam bir cisim üzerinde, sonlu boyutlu bir vektör uzayı üzerindeki herhangi iki norm denktir ve uzay tamdır (@thm:lext-norms). Demek ki tam bir cismin sonlu bir $L$ genişlemesinin, verilmiş mutlak değeri genişleten en çok bir mutlak değeri vardır (@cor:lext-unique).
- Tam ve Arşimetçi olmayan $K$ için bu vardır: $\lvert a \rvert = \lvert N_{L/K}(a) \rvert^{1/n}$ ve $\mathcal{O}_L$, $\mathcal{O}_K$'nin tam kapanışıdır (@thm:lext-extension). Eşlenik elemanların büyüklüğü aynıdır (@cor:lext-conjugates).
- Ayrık bir değerlemesi olan tam bir cisim için $n = ef$'dir ve $w_i\Pi^j$ elemanları $\mathcal{O}_L$'nin $\mathcal{O}_K$ üzerindeki bir tabanıdır (@thm:lext-ef). $e$ indeksi ve $f$ derecesi kulelerde çarpımsaldır (@prop:lext-tower).
- Mutlak değerin genişlemesi biricik ise kusur $\frac n{ef}$'dir. $K$ tam değilse ya da değerleme ayrık değilse $1$'den büyük olabilir (@ex:lext-defect, @ex:lext-defect-complete).
- Newton çokgeninin eğimi $-m$ ve uzunluğu $l$ olan bir kenarı, değerlemesi $m$ olan tam olarak $l$ köke karşılık gelir (@thm:lext-newton-polygon). Tam bir cisim üzerinde her eğim için bir çarpan vardır (@cor:lext-slopes) ve kalan polinomunun basit bir çarpanı, $e$ ve $f$'si bilinen bir indirgenemez çarpan verir (@prop:lext-residual).
- $a$ ayrılabilir ise ve $b$, $a$'ya, $a$'nın öteki bütün eşleniklerinden daha yakınsa $K(a) \subseteq K(b)$'dir (@thm:lext-krasner). Demek ki yakın polinomlar aynı cismi verir (@prop:lext-near-polynomials) ve $\mathbb{Q}_p$'nin her sonlu genişlemesi bir sayı cisminin bir tamlamasıdır (@cor:lext-number-field).
- Bir $v$ yeri olan herhangi bir $K$ cisminin sonlu ayrılabilir bir $L$ genişlemesi için $L \otimes_K K_v$ cebri, $w \mid v$ olan $L_w$ tamlamalarının çarpımıdır (@thm:lext-tensor). Dereceler ve izler yerel olanların toplamıdır, norm ise bir çarpımdır (@cor:lext-local-norm).
- Bir Galois genişlemesinde grup, $v$'nin üstündeki yerleri geçişli olarak permüte eder ve $D_w \cong \operatorname{Gal}(L_w/K_v)$'dir (@thm:lext-decomposition).
- $\bar{\mathbb{Q}}_p$ cismi tam değildir (@prop:lext-not-complete). $\mathbb{C}_p$ tamlaması cebirsel kapalıdır (@thm:lext-complex).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\lVert x \rVert$ | değerlemeli bir cisim üzerindeki bir vektör uzayında bir norm | @sec:lext-norms |
| $e(L/K)$ | dallanma indeksi, $K$'nin değer grubunun $L$'ninkindeki indeksi | @sec:lext-ef |
| $f(L/K)$ | kalan sınıfı derecesi, kalan sınıfı cisimlerinin derecesi | @sec:lext-ef |
| $L_w$ | $L$'nin $w$ yerindeki tamlaması | @sec:lext-several |
| $w \mid v$ | $L$'nin $w$ yeri $K$'nin $v$ yerini genişletir | @sec:lext-several |
| $D_w$ | $w$'nin ayrışma grubu, $w$'nin Galois grubundaki sabitleyeni | @sec:lext-galois |
| $\mathbb{C}_p$ | $p$-adik karmaşık sayılar, $\mathbb{Q}_p$'nin bir cebirsel kapanışının tamlaması | @sec:lext-complex |
