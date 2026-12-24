---
title: Notlar
source: content/G9-differential-topology/05-tubular-neighbourhoods/notes.md
source_hash: "4b3a7d7e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Whitney, $\mathbb{R}^N$ içindeki manifoldların teorisini 1936'da kurdu ve bir altmanifoldun, üzerine bir izdüşümü olan bir komşuluğunu kullandı [@whitney1936, Kesim IV]. Thom, bir altmanifoldun tüpünü bir araç hâline getirdi: 1954 tarihli makalesinde bir küreye giden dönüşümler ile çatılı altmanifoldlar birbirinden elde edilir [@thom1954]. Bu hikâyeyi Bölüm 8 anlatır. İzotopi genişleme teoremi de Thom'a dayanır. Cerf bunu, gömme uzayları üzerine uzun makalesinin girişinde söyler; bu makalede daha genel bir teorem ispatlar [@cerf1961]. Palais ve Cerf disk teoremini birbirinden bağımsız olarak buldular ve Palais'nin notu dört sayfadır [@palais1960].

Ehresmann'ın batırmalar üzerine teoremi, Séminaire Bourbaki'deki bağlantılar üzerine dersinde yer alır [@ehresmann1951]. Onun ifadesi, üstte kompakt bir manifold ya da kompakt bağlantılı lifler ister; ispatın gerek duyduğu şey ise has bir dönüşümdür. Erişim Federer'e aittir [@federer1959]. Federer onu yalnızca altmanifoldlar için değil, kapalı kümeler için tanıttı ve @thm:tubn-reach içindeki 4. maddede yer alan formülü buldu. @exr:tubn-tischler alıştırmasının sonucu Tischler'e aittir [@tischler1970].

## Buradan nereye

Bölüm 6, @thm:tubn-ehresmann için kullanılan yöntemi kompakt bir manifold üzerindeki bir fonksiyona uygular. İki kritik değer arasında hiçbir şey olmaz, çünkü orada fonksiyon has bir batırmadır. Bölüm 7, manifoldları kulplardan kurar. Bir sınırın bir parçası boyunca yapıştırır, bu yüzden @prop:tubn-corners gerekir; @prop:tubn-isotopic-gluing gereğince de yalnızca yapıştırma dönüşümünün izotopi sınıfı önemlidir. Bölüm 9, bir altmanifoldu bir başkasının üzerinden çekip ayırır. Bu hareket önce bir diskin izotopisidir ve @thm:tubn-isotopy-extension onu bütün manifolda taşır. Bölüm 10'da iki diskin yapıştırma dönüşümleri, bir küreye homeomorf olan ama ona difeomorf olmayan manifoldlar verir.

Bir düğüm, çevreleyen uzayın izotopisi farkıyla $S^3$ içindeki bir çemberdir ve @cor:tubn-complements, düğümün tümleyenini bir değişmez yapar. G18 düğümleri bu yolla inceler. Bir içi dolu simidin bir düğümün dışına yapıştırılması orada @ex:tubn-solid-tori örneğinden başlar.

Mathlib'de [@mathlib2026] pürüzsüz gömmeler, birimin ayrışımları, zamana bağlı bir denklemin çözümlerinin biricikliği ve lif demetleri vardır. Tüpler, yakalar, izotopiler ve erişim yoktur.

## Başka kitaplar

Hirsch [@hirsch1976, Bölüm 4 ve 8] tüpleri, yakaları ve izotopileri ele alır ve $C^r$ sınıfından dönüşümlerle çalışır. Kosinski [@kosinski1993, Bölüm 3 ve 6] izotopilerden doğrudan bağlantılı toplamlara ve kulplara geçer. İki manifoldu bir küre yerine delinmiş bir disk boyunca birleştirir, böylece yakaya gerek kalmaz. Lee [@lee2013, Bölüm 6 ve 9], $\mathbb{R}^n$ içindeki tüpleri, zamana bağlı akışları ve yaka teoremini bütün ayrıntılarıyla içerir. Milnor [@milnor1965] bir noktayı bir başkasına bir izotopiyle taşır ve derece için bu lemma yeterlidir.
