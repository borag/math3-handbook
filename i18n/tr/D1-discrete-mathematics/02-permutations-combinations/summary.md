---
title: Özet
source: content/D1-discrete-mathematics/02-permutations-combinations/summary.md
source_hash: "0da777e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Sonlu bir kümenin permütasyonu, kümeden kendisine giden birebir örten bir fonksiyondur (@def:permutation) ve $n$ elemanlı bir kümenin $n!$ tane permütasyonu vardır (@thm:count-permutations). $k$ elemanlı bir kümeden $n$ elemanlı bir kümeye giden birebir fonksiyonların ya da $n$ elemandan $k$ tanesinin dizilimlerinin sayısı $n^{\underline{k}} = n (n-1) \cdots (n-k+1)$ olur (@def:falling-factorial, @thm:count-injections).
- Bir program permütasyonları sözlük sırasıyla listeler: son artışı bulun, artışın ilk elemanı ile ondan büyük son elemanın yerini değiştirin, kuyruğu ters çevirin (@alg:next-permutation).
- $n$ elemanlı bir kümenin $k$ elemanlı bir alt kümesi bir $k$-kombinasyondur (@def:combination) ve bunların sayısı $\binom{n}{k} = n^{\underline{k}}/k! = n!/(k!(n-k)!)$ olur (@thm:count-combinations). İspat, (dizilim, harflerinin kümesi) ikililerini iki yoldan sayar. $(m, n)$ noktasına giden kafes yollarının sayısı $\binom{m+n}{m}$ olur.
- Tekrarlı seçimler çoklu kümelerdir (@def:multiset-selection). Yıldızlar ve çubuklar yöntemi, $n$ eleman üzerindeki $k$-çoklu kümeleri ve $x_1 + \dots + x_n = k$ denkleminin negatif olmayan çözümlerini $\binom{n+k-1}{k}$ olarak sayar (@thm:stars-and-bars). Pozitif çözümlerin sayısı $\binom{k-1}{n-1}$ olur.
- $i$ harfinin $k_i$ kopyasını içeren kelimelerin sayısı $\binom{n}{k_1, \dots, k_m} = n!/(k_1! \cdots k_m!)$ olur (@def:multinomial-coefficient, @thm:multinomial-count). Bu sayılar multinom teoreminin katsayılarıdır.
- Bölme kuralı: $N$ nesneli bir küme, her biri $d$ elemanlı sınıflara ayrılırsa $N/d$ sınıf vardır (@prop:sel-division-rule). Böylece $n$ kişi yuvarlak bir masaya $(n-1)!$ farklı biçimde oturur. Sınıfların büyüklükleri farklı olduğunda, kolyelerde olduğu gibi, bölme işe yaramaz ve Burnside lemması bunu onarır.
- On iki katlı yol, $k$ topun $n$ kutuya dağılımının sayılarını üç soruya göre ayırır. Toplar birbirinden farklı mı? Kutular birbirinden farklı mı? Bir kutu istenen sayıda top mu alabilir, en çok bir top mu alabilir, yoksa en az bir top mu almalıdır?

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $n^{\underline{k}}$ | $k$ çarpanlı azalan faktöriyel $n (n-1) \cdots (n-k+1)$ | @sec:arrangements |
| $n!$ | $n$ faktöriyel, 1'den $n$'ye kadar olan sayıların çarpımı, $0! = 1$ | @sec:arrangements |
| $\binom{n}{k}$ | binom katsayısı, $n$ elemanlı bir kümenin $k$ elemanlı alt kümelerinin sayısı | @sec:selections |
| $\binom{n}{k_1, \dots, k_m}$ | $n!/(k_1! \cdots k_m!)$ multinom katsayısı | @sec:multinomial-coefficients |
