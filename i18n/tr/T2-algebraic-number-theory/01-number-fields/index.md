---
title: "Sayı cisimleri ve cebirsel tam sayılar"
source: content/T2-algebraic-number-theory/01-number-fields/index.md
source_hash: "a368f787"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hangi kareler bir küpten 26 eksiktir? Bir arama $1 = 27 - 26$ ve $42\,849 = 207^2 = 35^3 - 26$ sayılarını bulur (@fig:nfld-opening). Bunları açıklamak için $y^2 + 26 = (y + \sqrt{-26})(y - \sqrt{-26})$ yazın ve $a + b\sqrt{-26}$ sayılarıyla çalışın. T1'de $y^2 + 2 = x^3$ denklemini çözen yöntem o zaman iki kareden birini bulur ve ötekini kaçırır. Demek ki çarpanlara ayırmadan önce, $\mathbb{Q}(\sqrt{-26})$ gibi bir cismin hangi sayılarının tam sayı diye anılmayı hak ettiğini bilmeliyiz.

::: figure fig:nfld-opening {fig=t2-nfld-opening width=0.95}
Solda: $3 \leq x \leq 38$ için $y = \sqrt{x^3 - 26}$ eğrisi ve üzerindeki, koordinatları tam sayı olan iki nokta. Sağda: bu aralıktaki her $x$ tam sayısı için $\sqrt{x^3 - 26}$'nın en yakın tam sayıya uzaklığı. Uzaklık yalnızca $x = 3$ ve $x = 35$'te $0$'dır.
:::

Bu bölüm kitabın nesnelerini kurar. Bir $K$ sayı cismi $\mathbb{Q}$'nun sonlu bir genişlemesidir ve onun tam sayıları, katsayıları tam sayı olan monik polinomların kökleri olan elemanlardır. Bunlar bir $\mathcal{O}_K$ halkası, rankı $[K : \mathbb{Q}]$ olan bir kafes oluşturur. Bir sayı cismine, $\mathbb{C}$'nin içine bütün gömmeleriyle aynı anda bakarız. Bu, her tam sayıya bir büyüklük, verilen bir büyüklükte yalnızca sonlu sayıda tam sayı ve büyük eşleniği olmayan bir tam sayının $0$ ya da bir birim kök olduğunun bir ispatını verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir sayı cisminde, bir ilkel elemana göre polinomlarla hesap yapmak ve tersleri ve minimal polinomları bulmak;
- bir sayı cisminin bir elemanının tam sayı olup olmadığına, minimal polinomuyla karar vermek;
- bir sayı cisminin $\mathbb{C}$'nin içine bütün gömmelerini, imzasını ve bir elemanın eşleniklerini yazmak;
- tam sayılar halkasının bir tam tabanı olduğunu ispatlamak ve her kuadratik cisim için bir tam taban vermek;
- derecesi verilen ve eşlenikleri sınırlı olan bütün cebirsel tam sayıları listelemek ve Kronecker teoremini ispatlamak;
- derecesi küçük bir sayı cismindeki birim kökleri bulmak.

## Ön koşullar

A5'ten sonlu genişlemeler, [[element-minimal-polynomial|minimal polinom]] ve [[field-trace|cisim izi]] (Bölüm 1), [[resultant|resültant]] ile birlikte [[elementary-symmetric-polynomial|temel simetrik polinomlar]] (Bölüm 2) gerekir. [[primitive-element-theorem|İlkel eleman teoremi]] ile birlikte ayrılabilir genişlemeler (Bölüm 4) ve siklotomik cisimler (Bölüm 7) de gerekir. A7'den [[integral-element|tam elemanlar]] ve [[integral-closure|tam kapanış]] (Bölüm 5), A4'ten ise serbest modüllerin alt modülleri (Bölüm 9) gerekir. T1'den $y^2 = x^3 - 2$ denklemi (Bölüm 9) gerekir.
