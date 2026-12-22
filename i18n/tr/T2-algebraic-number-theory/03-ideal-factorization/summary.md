---
title: "Özet"
source: content/T2-algebraic-number-theory/03-ideal-factorization/summary.md
source_hash: "47a5b06d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathcal{O}_K$ bir Dedekind bölgesidir, dolayısıyla sıfırdan farklı her ideal tek bir biçimde $K$'nin asallarının bir çarpımıdır. $K$'nin her asalı tek bir asal sayı içerir ve kalan sınıfı cismi sonludur (@prop:idfn-primes).
- İçermek bölmektir (@prop:idfn-divides). Toplam en büyük ortak bölendir, kesişim ise en küçük ortak kattır.
- $\operatorname{N}\mathfrak{a}$, $\mathcal{O}_K/\mathfrak{a}$'nın elemanlarının sayısıdır (@def:idfn-norm). Bir tabanın determinantının mutlak değeridir (@prop:idfn-norm-determinant), $\mathfrak{a} = (\alpha)$ için $\lvert\operatorname{N}(\alpha)\rvert$'dır (@prop:idfn-norm-principal) ve çarpımsaldır (@thm:idfn-norm-multiplicative).
- Yalnızca sonlu sayıda idealin normu verilen bir sınırın altındadır (@prop:idfn-finite).
- Her idealin Hermite normal biçiminde tek bir matrisi vardır (@def:idfn-hermite). Toplam, çarpım, kesişim ve bölüm satır indirgemeleridir (@alg:idfn-ideal). Kuadratik bir cisimde bütün idealler listelenebilir (@prop:idfn-quadratic-ideals).
- $\operatorname{Cl}(K)$, ideallerin esas ideallere göre bölüm grubudur ve birimlerle başlayan bir tam dizinin sonunda bulunur (@prop:idfn-exact). $\mathfrak{a}^m$ esas ise ve $\operatorname{Cl}(K)$'nin mertebesi sonlu ve $m$ ile aralarında asal ise $\mathfrak{a}$ esastır (@lem:idfn-power-principal).
- Sanal kuadratik bir cisim için her sınıfta normu en çok $\sqrt{\lvert d_K\rvert/3}$ olan bir ideal vardır (@prop:idfn-class-bound). $-5$, $-13$ ve $-26$ için sınıf gruplarının mertebeleri $2$, $2$ ve $6$'dır.
- En çok iki sınıf varken, bir tam sayının indirgenemez elemanlara bütün ayrılışlarının uzunluğu aynıdır (@thm:idfn-carlitz).
- Bir $\mathfrak{a}^m = (\alpha)$ kuvveti esas olan bir ideal, daha büyük bir cisimdeki $\sqrt[m]{\alpha}$ sayısının $\mathcal{O}_K$ içindeki katlarından oluşur (@thm:idfn-ideal-numbers).
- $y^2 + 5 = x^3$'ün tam sayı çözümü yoktur. $y^2 + 26 = x^3$ için sınıf grubu, ilk ispatın $(3, \pm 1)$'i neden kaçırdığını açıklar (@prop:idfn-two-equations).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $v_{\mathfrak{p}}(\mathfrak{a})$ | $\mathfrak{p}$ asalının $\mathfrak{a}$ kesirli idealindeki üssü | @sec:idfn-dedekind |
| $\operatorname{N}\mathfrak{a}$ | $\mathfrak{a}$ idealinin normu | @sec:idfn-norm |
| $\operatorname{Cl}(K)$ | $K$'nin ideal sınıf grubu | @sec:idfn-classes |
| $[\mathfrak{a}]$ | $\mathfrak{a}$ kesirli idealinin sınıfı | @sec:idfn-classes |
| $\mathfrak{a}\mathcal{O}_L$ | $\mathfrak{a}$'nın ürettiği $\mathcal{O}_L$ ideali | @sec:idfn-ideal-numbers |
