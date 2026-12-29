---
title: "Notlar"
source: content/N15-several-complex-variables/08-analytic-sets/notes.md
source_hash: "1e3473c3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Rückert @thm:aset-nullstellensatz teoremini 1933'te, filizler halkasının cebiriyle ispatladı [@ruckert1933]. Chow, projektif uzaydaki kompakt analitik kümeler üzerine teoremini 1949'da yayımladı [@chow1949].

Remmert ve Stein, bir analitik kümenin kapanışının ne zaman analitik olduğunu sordu. Analitik kümelerin esaslı tekil noktaları üzerine 1953 tarihli makalelerinde, @sec:aset-remmert kısmında ifade ettiğimiz genişletme teoremi vardır [@remmertstein1953]. Remmert'in holomorf dönüşümler üzerine 1957 tarihli makalesinde, has dönüşümler altındaki görüntüler üzerine teorem vardır [@remmert1957].

1971'de Zariski, çevreleyen uzayın bir homeomorfizması birini ötekine götürüyorsa, indirgenmiş iki hiperyüzey filizinin katlılığının aynı olup olmadığını sordu [@zariski1971]. OpenAI'ın 24 Eylül 2026 tarihli bir ön baskısı, $8$'e bölünen bir $N$ için $\mathbb{C}^N$'de, $2$ ve $3$ katlılıklarıyla, olumsuz bir cevap iddia eder [@openai2026multtwo]. 27 Eylül 2026 tarihli ikincisi, $\mathbb{C}^4$'te, $4$ ve $5$ katlılıklarıyla, olumsuz bir cevap iddia eder [@openai2026multfour]. İki ön baskı hakem denetiminden geçmemiştir ve ispatlarını denetlemedik.

## Buradan nereye

Bölüm 9, bir kümenin idealinin, yalnızca bir noktada değil, o noktanın yakınında da sonlu sayıda üretecini arar. @sec:aset-parametrization kısmındaki polinomları ve onların diskriminantlarını kullanır. Bölüm 10 ve 12 boyutu ve indirgenemez bileşenleri kullanır.

@thm:aset-chow gereğince projektif uzaydaki analitik kümeler G7'deki projektif varyetelerdir. G6'daki eğri örtüleri @thm:aset-parametrization teoreminin $d = 1$ durumudur. G29 tekil noktaların kendilerini inceler.

## Başka kitaplar

Demailly'nin ikinci bölümünde yerel parametreleme, Remmert ve Stein teoremleri ve Chow teoremi, karmaşık uzaylar için de, vardır [@demailly2012]. Gunning ve Rossi analitik kümeleri kitaplarının birkaç bölümünde ele alır [@gunningrossi2009]. Grauert ve Remmert sonlu holomorf dönüşümlerden başlar [@grauertremmert1984].

## Lean

Mathlib'de bu bölümün çevresindeki cebir vardır [@mathlib2026]. Bir halkanın boyutu `ringKrullDim`'dir. Resültant ve diskriminant `Polynomial.resultant` ve `Polynomial.discr`, örtüler `IsCoveringMap`'tir. Polinomlar için idealler ve sıfır kümeleri üzerine teorem `MvPolynomial.vanishingIdeal_zeroLocus_eq_radical`'dir. Bildiğimiz kadarıyla orada teoremin holomorf fonksiyon filizleri için bir biçimi ve analitik kümeler yoktur.
