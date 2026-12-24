---
title: Özet
source: content/D2-combinatorics/05-partition-identities/summary.md
source_hash: "df583d0a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $1/(1 - q^j)$ ve $1 + q^j$ çarpanlarının çarpımları, parçaları belirli bir kümeden gelen bölüntüleri ve parçaları farklı olan bölüntüleri sayar. $q$-Pochhammer sembolü $(a; q)_n$ bu çarpımları kısa biçimde yazar ve $(-q; q)_\infty = 1/(q; q^2)_\infty$ eşitliği, bütün parçaları tek sayı olan bölüntüler ile parçaları birbirinden farklı olan bölüntülerin aynı sayıda olduğunu söyler.
- En çok $k$ parçalı bölüntülerin serisi, eşlenik alarak, $1/(q)_k$ olur. Bir diyagramı Durfee karesi boyunca kesmek $\sum_d q^{d^2}/(q)_d^2 = 1/(q; q)_\infty$ eşitliğini verir.
- Glaisher'in $G_k$ dönüşümü, hiçbir parçası $k$'ye bölünmeyen bölüntülerden, hiçbir parçası $k$ ya da daha çok kez geçmeyen bölüntülere giden bir eşlemedir. Sylvester'ın, bütün parçaları tek sayı olan bölüntülerden parçaları birbirinden farklı olan bölüntülere giden dönüşümü, farklı parçaların sayısını öbeklerin sayısına götürür.
- Beşgen sayı teoremi: $(q; q)_\infty = \sum_k (-1)^k q^{k(3k-1)/2}$; bu, genelleştirilmiş beşgen sayılar üzerinden alınan bir toplamdır.
- Parçaları birbirinden farklı olan bölüntüler üzerindeki Franklin involüsyonu, en küçük parçayı eğime ya da eğimi yeni bir en küçük parçaya taşır. Parça sayısının paritesini değiştirir ve sabit noktalarının büyüklükleri beşgen sayılardır.
- Euler'in indirgeme bağıntısı: $p(n) = p(n - 1) + p(n - 2) - p(n - 5) - p(n - 7) + \dots$. Terim sayısı yaklaşık $1.6 \sqrt{n}$'dir.
- Aynı çarpım, bölenler toplamı $\sigma(n)$ için aynı işaretlerle bir indirgeme bağıntısı verir. Burada $\sigma(0)$ terimi $n$ diye okunur.
- Jacobi üçlü çarpımı: $\prod (1 - q^{2n})(1 + x q^{2n-1})(1 + x^{-1} q^{2n-1}) = \sum_k x^k q^{k^2}$. Wright'ın eşlemesi, bir diyagramdan bir dikdörtgen keserek bunu ispatlar.
- Beşgen sayı teoremi ve Gauss'un iki özdeşliği, üçlü çarpımın özel durumlarıdır.
- Birinci Rogers-Ramanujan özdeşliği: parçaları arasındaki fark en az 2 olan bölüntülerin sayısı, parçaları 5 modülünde $\pm 1$'e denk olan bölüntülerin sayısına eşittir. İkincisi, parçaların en az 2 olması koşulunu ekler ve 5 modülünde $\pm 2$'ye denk parçaları kullanır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $(a;q)_n$ | $q$-Pochhammer sembolü $(a;q)_n$, $0 \le i < n$ için $1 - a q^i$ biçimindeki $n$ çarpanın çarpımı | @sec:ptid-generating-functions |
