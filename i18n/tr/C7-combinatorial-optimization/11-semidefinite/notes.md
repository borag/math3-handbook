---
title: Notlar
source: content/C7-combinatorial-optimization/11-semidefinite/notes.md
source_hash: "c24f4ce1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

En büyük kesim için özdeğerlerden gelen bir sınırı Delorme ve Poljak inceledi. Laplace matrisinin köşegeninde en iyi düzeltmeyi seçerler [@delormepoljak1993]. Bu, başka sözcüklerle, Kısım 11.2'nin dual programıdır.

Sahni ve Gonzalez 1976'da oranı $\frac12$ olan bir yöntem verdi [@sahnigonzalez1976]. Rastgele düzlem Goemans ve Williamson'dandır. Onu 1994'te buldular ve 1995'te, iki literalli tümceler üzerine sonuçla birlikte, tam biçimiyle yayımladılar [@goemanswilliamson1995]. Bu, bir yaklaşıklık algoritmasının oranı için bir yarı tanımlı programın ilk kullanımıydı. Mahajan ve Ramesh, rastgele düzlemin yerine nasıl bir hesap konacağını gösterdi [@mahajanramesh1999].

Elemanların çarpımları üzerine lemma Schur'undur [@schur1911]. Nesterov, bütün pozitif yarı tanımlı matrisler için $\frac2\pi$'yi elde etmek üzere onu arksinüsle birlikte kullandı [@nesterov1998]. Alon ve Naor, en iyi işaretlerin bile limitte daha fazlasını elde etmediği örnekler verdi ve genel matrislere geçti [@alonnaor2006]. Rastgele düzlemin kendisi için bkz. @exr:sdpr-two-over-pi. Rank üzerindeki sınırı Barvinok [@barvinok1995] ve Pataki [@pataki1998] buldu. Vektör boyamalarını Karger, Motwani ve Sudan ortaya koydu [@kargermotwanisudan1998].

Sınırı olabildiğince kötü yapan çizgeler Feige ve Schechtman'dandır [@feigeschechtman2002]. Bütün algoritmalar için sınırlar Håstad'dan [@hastad2001] ve, Khot'un sanısı [@khot2002] altında, Khot, Kindler, Mossel ve O'Donnell'dandır [@khotkindlermosselodonnell2007].

## Buradan nereye

Bölüm 12, gezgin satıcı problemi için doğrusal programlara döner.

OpenAI şirketinin Eylül 2026 tarihli üç metni bu konuya aittir. Onlara 27 Aralık 2026'da baktık. Üçü de hakem incelemesinden geçmemiş iddialardır ve bu bölümün hiçbir teoremi onları kullanmaz. 23 Eylül tarihli bir metin, tek çözümlü oyunlar sanısının bir ispatını iddia eder [@openai2026av]. Aynı tarihli ikinci bir metin, P $\neq$ NP ise, en büyük kesim için hiçbir polinom zamanlı algoritmanın $\alpha_{\mathrm{GW}}$'den daha iyi bir sabiti olmadığını, sanı olmadan, iddia eder [@openai2026ay]. 24 Eylül tarihli bir metin, izin verilen renklerin her sabit sayısı için, üç renkle bir boyaması olan bir çizgeyi boyamanın NP-zor olduğunu iddia eder [@openai2026ax]. Bu, renk sayısı çizgeyle birlikte büyüyen @thm:sdpr-coloring teoremiyle çelişmezdi.

## Başka kitaplar

[@williamsonshmoys2011, Bölüm 6] en büyük kesimi, kuadratik formları, korelasyon kümelemesini ve rastgele düzlemlerle boyamaları ele alır. [@vazirani2001, Bölüm 26] içinde en büyük kesim ve iki literalli tümceler vardır. Dışbükey optimizasyonun bir parçası olarak yarı tanımlı programlar için bkz. [@boyd2004] ve [@vandenberghe1996] derlemesi.

Mathlib'de pozitif yarı tanımlı matrisler `Matrix.PosSemidef`, iç çarpım tabloları `Matrix.gram` ve iki vektör arasındaki açı `InnerProductGeometry.angle` olarak vardır [@mathlib2026]. Schur'un lemması `Matrix.PosSemidef.hadamard`'dır. Görebildiğimiz kadarıyla yarı tanımlı programlar ve rastgele hiperdüzlemler yoktur. @exr:sdpr-lean-gram, @prop:sdpr-gram önermesinin ilk yarısını ispatlar.
