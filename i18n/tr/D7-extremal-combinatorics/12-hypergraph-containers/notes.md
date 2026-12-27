---
title: Notlar
source: content/D7-extremal-combinatorics/12-hypergraph-containers/notes.md
source_hash: "021ddbda"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

P. Erdős, D. Kleitman ve B. Rothschild üçgensiz çizgeleri 1976'da saydı. D. Kleitman ve K. Winston, 4-döngü içermeyen çizgeler için sınırlarını 1982'de yayımladı [@kleitmanwinston1982]. P. Erdős, P. Frankl ve V. Rödl, @thm:hcon-count ifadesini 1986'da düzenlilik lemmasıyla ispatladı [@erdosfranklrodl1986].

Seyrek rastgele çizgelerdeki üçgenler üzerine erken bir teorem de 1986 tarihlidir. P. Frankl ve V. Rödl bu teoremi, $K_4$ içermeyen ve her üçgensiz alt çizgesi ayrıtların en çok yarısından biraz fazlasını içeren çizgeler bulmak için kullandı [@franklrodl1986]. P. Haxell, Y. Kohayakawa ve T. Łuczak 1995'te rastgele çizgelerde çift döngüleri ele aldı [@haxell1995]. Y. Kohayakawa, T. Łuczak ve V. Rödl 1997'de $K_4$ durumunu ele aldı [@kohayakawa1997]. D. Osthus, H. Prömel ve A. Taraz, ayrıt sayısı verilmiş üçgensiz çizgelerin hemen hemen bütününün hangi yoğunluktan itibaren iki parçalı olduğunu buldu [@osthus2003]. Genel teorem D. Conlon ve W. T. Gowers'a [@conlongowers2016] ve M. Schacht'a [@schacht2016] aittir. Her iki makale de ilk sürümlerden birkaç yıl sonra, 2016'da çıktı.

Hiperçizgeler için kapsayıcı yöntemi J. Balogh, R. Morris ve W. Samotij'e [@baloghmorris2015] ve onlardan bağımsız olarak D. Saxton ve A. Thomason'a [@saxtonthomason2015] aittir. Her iki makale de 2015'te çıktı. W. Samotij, yöntemin çizgeler için olan biçimi üzerine bir derleme yazdı; bu derlemeden çizge durumunun ne kadar çok şey yapabildiği görülür [@samotij2015]. Kapsayıcı lemması için verdiğimiz ispat, 2018 tarihli derlemeyi [@baloghmorris2018] ve [@morrissamotij2024] içindeki tam ispatı kendi sabitlerimizle izler.

P. Cameron ve P. Erdős, $[n]$ kümesinin toplamsız alt kümelerinin sayısını sordu. B. Green soruyu 2004'te yanıtladı [@green2004] ve A. Sapozhenko yaklaşık aynı zamanda başka bir ispat buldu.

## Buradan nereye

D8 Toplamsal Kombinatorik, bir denklemin çözümünü içermeyen doğal sayı kümeleriyle devam eder. D18 rastgele çizgeleri ele alır; orada $n^{-1/m_2(H)}$ yoğunluğu yeniden ortaya çıkar. Bu bölümün kapsayıcıları, eleman sayısı sabit olan yasak örüntüler içindir. Örüntülerin büyüklüğü $n$ ile birlikte büyüyorsa @sec:hcon-computing kısmındaki daha sonraki biçimlere ihtiyaç duyulur.

## Başka kitaplar

Zhao'nun olasılıksal yöntem üzerine ders notlarında kapsayıcılar hakkında bir bölüm vardır [@zhao2024]. Bu bölüm üçgensiz çizgelerin sayılmasını ve rastgele bir çizgede Mantel teoremini ele alır. Balogh, Morris ve Samotij'in derlemesi kısadır ve birçok uygulama içerir [@baloghmorris2018].

Mathlib'de çizgelerin bağımsız kümeleri `SimpleGraph.IsIndepSet` adıyla vardır [@mathlib2026]. Bulabildiğimiz kadarıyla Mathlib, kapsayıcı lemmasını ya da $H$ içermeyen çizgeler için kapsayıcılar teoremini içermez.
