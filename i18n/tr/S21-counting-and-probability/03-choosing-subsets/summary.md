---
title: Özet
source: content/S21-counting-and-probability/03-choosing-subsets/summary.md
source_hash: "c61017be"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Bu bölümün başında 10 kişilik bir kulüp, 3 kişilik bir kurulu 120 yolla, üç görevliyi ise 720 yolla seçebiliyordu. Her kurul, $3! = 6$ görevli listesi verir.
2. Saymadan önce, aynı üyelere sahip iki nesneyi farklı sırayla yazın. İkisi aynı nesne ise sıra önemli değildir.
3. $n$ nesneli bir kümeden $k$ nesnenin kombinasyonu, $k$ elemanlı bir alt kümedir. Bunlardan $\binom{n}{k} = \frac{n!}{k! \, (n - k)!}$ tane vardır (@thm:cmb-formula). 5 kartlık $\binom{52}{5} = 2\,598\,960$ el vardır.
4. $k$ elemanlı alt kümeler, $k$ tane E ve $n - k$ tane H harfinden oluşan dizgilerle eşleşir. $k$ tane E harfi olan $n$ harfli bir dizgi, E'lerin yerleriyle belirlenir.
5. $k$ nesne seçmek, $n - k$ nesneyi dışarıda bırakmaktır. Bu yüzden $\binom{n}{k} = \binom{n}{n - k}$ olur (@thm:cmb-symmetry). Ayrıca $\binom{n}{0} + \dots + \binom{n}{n} = 2^n$ olur (@cor:cmb-sum).
6. Seçimleri çarpma yoluyla sayma ilkesi ve toplama yoluyla sayma ilkesi ile birleştirin. Bir özdeşliği ispatlamak için @prop:cmb-chair önermesindeki gibi aynı kümeyi iki yolla sayın.
7. Yıldızlar ve çubuklar: $n$ eş nesne $k$ kişiye $\binom{n + k - 1}{k - 1}$ yolla dağıtılır (@thm:cmb-stars). Her kişi en az bir nesne alırsa $\binom{n - 1}{k - 1}$ yolla dağıtılır (@cor:cmb-stars-positive).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\binom{n}{k}$ | “$n$'nin $k$'lı kombinasyonu” diye okunan binom katsayısı; $n$ elemanlı bir kümenin $k$ elemanlı alt kümelerinin sayısı | @sec:cmb-formula |
