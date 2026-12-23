---
title: "Notlar"
source: content/T5-local-fields/08-different-discriminant/notes.md
source_hash: "bc155842"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Dedekind, sayı cisimleri için diferenti 1882'de tanıttı. Ona *Grundideal* adını verdi ve normunun diskriminant olduğunu gösterdi [@dedekind1882]. Bir uysal asal için $e - 1$ üssünü buldu. Vahşi asallar direndi. Hensel, bir asalın bir diskriminanttaki kesin kuvvetini aradı ve bu soru, onun $p$'nin kuvvetlerine göre açılımlarının nedenlerinden biriydi [@hensel1897]. @thm:ldif-exponent teoremindeki üst sınır ona dayanır.

Hilbert'in 1897 tarihli raporunda, dallanma gruplarının mertebeleriyle yazılan formül vardır [@hilbert1897]. Bu, tam cisimlerin genel teorisinden daha eskidir. Hilbert tamlamalarla değil, sayı cisimlerinin idealleriyle çalıştı.

Ore, hangi üslerin ortaya çıktığını 1926'da buldu [@ore1926]. $K$, $\mathbb{Q}_p$'nin sonlu bir genişlemesi olsun. Derecesi $n$ olan tam dallanan bir genişlemenin üssünü $d = n - 1 + j$ olarak yazıyoruz ve kalanlı bölme yapıyoruz: $0 \leq b < n$ ile $j = an + b$. O zaman $j$, ancak ve ancak
$$ \min(v_L(b), v_L(n)) \leq j \leq v_L(n) , $$
ise ortaya çıkar; burada $v_L(b) = n\,v_K(b)$ ve $v_L(0) = \infty$'dur. $K = \mathbb{Q}_2$ ve $n = 4$ için bu, $j = 2$ ve $j = 4$'ü, dolayısıyla @ex:ldif-exponents örneğindeki gibi $d = 5$ ve $d = 7$'yi dışlar. Bir yön @eq:ldif-eisenstein eşitliğinden kolayca okunur: $i$ olan terim ancak ve ancak $n\,v_K(ia_i) + i = n + j$ ise $n - 1 + j$'dir.

## Buradan nereye

Bölüm 10, diferentin üssünün sınırı olmadığı, $p$ karakteristikli yerel cisimlere döner. T6'da değişmeli bir Galois grubunun her $\chi$ homomorfizmasının, üssü @exr:ldif-conductors alıştırmasındaki $c(\chi)$ olan bir kondüktörü vardır. Diskriminant, yerel cisimler için de sayı cisimleri için de kondüktörlerin çarpımıdır. T20'de @sec:ldif-finite kısmının sorusu bir sayma sorusu olur: derecesi $n$ olan kaç cisim için $\lvert d_E \rvert \leq X$'tir?

Mathlib, diferenti Dedekind bölgelerinin bir genişlemesi için tanımlar (`differentIdeal`). Kuleler için formül (`differentIdeal_eq_differentIdeal_mul_differentIdeal`), @prop:ldif-derivative önermesinin iki maddesi (`aeval_derivative_mem_differentIdeal`, `conductor_mul_differentIdeal`) ve diferenti bölen asalların tam olarak dallanan asallar olduğu teoremi (`dvd_differentIdeal_iff`) onda vardır [@mathlib2026]. Hilbert formülü, bu el kitabının Lean metni için yapılacak bir iştir.

## Başka kitaplar

[@serre1979, Bölüm III ve IV] Dedekind bölgeleri için diferenti ve dallanma gruplarıyla Hilbert formülünü içerir. [@neukirch1999, Bölüm III, Kısım 2] diferenti diferansiyellerle birlikte ele alır ve diskriminanta geometrik bir anlam verir. [@cohen1993, Bölüm 6] kübik cisimlerin tabloları için algoritmalar içerir.
