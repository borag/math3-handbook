---
title: Notlar
source: content/C7-combinatorial-optimization/12-travelling-salesman/notes.md
source_hash: "686071fd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

1930 dolaylarında Viyana'da Karl Menger, verilen noktaları ziyaret etmek zorunda olan bir ulağın probleminden söz etti ve 1940'larda Merrill Flood problemi Amerika Birleşik Devletleri'nde tanıttı [@schrijver2005]. 1954'te Dantzig, Fulkerson ve Johnson onu 49 kent için bir doğrusal programla çözdü ve yalnızca ihtiyaç duydukları eşitsizlikleri ekledi [@dantzigfulkersonjohnson1954]. Bu makale, kesme düzlemi yönteminin başlangıcıdır. 1-ağaçlarla sınır Held ve Karp'tandır [@heldkarp1970; @heldkarp1971]; Held, Wolfe ve Crowder adımlar için kuralları denedi [@heldwolfecrowder1974].

Christofides raporunu 1976'da yazdı. Rapor 2022'de bir dergide yeniden basıldı [@christofides1976]. Van Bevern ve Slugina tarihe baktı: Christofides algoritmayı 1976'da sundu, Serdyukov ise onu Sovyetler Birliği'nde 1978'de bağımsız olarak yayımladı [@vanbevernslugina2020; @serdyukov1978]. Algoritma bu nedenle iki adı da taşır. Basit kuralların çözümlemesi Rosenkrantz, Stearns ve Lewis'tendir [@rosenkrantzstearnslewis1977].

Wolsey 1980'de algoritmayı alt tur eleme gevşetmesiyle karşılaştırdı [@wolsey1980]. Shmoys ve Williamson 1990'da Held ve Karp'ın sınırıyla başka bir ispat verdi [@shmoyswilliamson1990]. Kısım 12.5'teki ispat, iki çokyüzlüyle, bugün alışılmış olan biçimi izler [@williamsonshmoys2011, Bölüm 11]. $\frac32$'nin altına adım Karlin, Klein ve Oveis Gharan'dandır [@karlinkleinoveisgharan2021].

## Buradan nereye

C33 cildi tam sayılı programları inceler ve dal ve kesme yöntemi onun ana yöntemlerinden biridir. D14'te yaklaşıklığın sınırlarının teorisi vardır; D15 ise Kısım 12.9'dakiler gibi şans kullanan algoritmaları inceler. Tam sayılılık aralığı hakkındaki soru hâlâ açıktır. Cook, Hougardy ve Petrich, 2026 tarihli bir ön baskıda 16'ya kadar kasaba için onun kesin değerlerini iddia eder [@cookhougardypetrich2026]. Kaydına 27 Aralık 2026'da baktık. Hakem incelemesinden geçmemişti ve bu bölümde hiçbir şey onu kullanmaz.

## Başka kitaplar

[@traubvygen2024], bütünüyle bu problem ve varyantları için yaklaşıklık algoritmaları üzerine bir kitaptır. Yalnızca ifade ettiğimiz sonuçların çoğunun, yönlü maliyetler için sabit oranın da, ispatlarını içerir. [@williamsonshmoys2011] kitabında 2 ve $\frac32$ oranlı algoritmalar Bölüm 2'de, gevşetme Bölüm 11'dedir. [@applegate2006], binlerce kasabalı örneklerin nasıl çözüldüğünü tarihinin birçok ayrıntısıyla anlatır. [@schrijver2003] turların çokyüzlü teorisini içerir.

Mathlib'de bir çizgedeki turlar `SimpleGraph.Walk.IsHamiltonianCycle`, Euler patikaları `SimpleGraph.Walk.IsEulerian` olarak vardır [@mathlib2026]. Görebildiğimiz kadarıyla maliyetli en ucuz kapsayan ağaçlar ya da eşlemeler ve bu bölümün oranlarının hiçbiri yoktur. @exr:trsp-lean-shortcut kestirmelerle adımı ispatlar.
