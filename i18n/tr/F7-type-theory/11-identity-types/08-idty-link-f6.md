---
title: "Bağlantı: kategorilerin denkliği"
source: content/F7-type-theory/11-identity-types/08-idty-link-f6.md
source_hash: "81c7e2cd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım F6 ile buluşur. Grupoit modelini ve univalence aksiyomunu kategoriler diliyle okur ve univalence'ın kategoriler için aldığı biçimi söyler. Sonraki bölümler ona dayanmaz.

## Denk kategoriler {#sec:idty-f6-link link=F6}

Kısım 11.4'teki grupoit modeli bir tipi bir [[groupoid|grupoit]] olarak yorumlar. Grupoit, her morfizmasının bir izomorfizma olduğu bir kategoridir. Bu modelin $\mathrm{Bool}$ çevresindeki evreni, iki elemanlı kümelerin ve birebir örten fonksiyonların grupoididir. F6, bu grupoit ile tek nesneli bir kategori arasında bir [[equivalence-of-categories|kategorilerin denkliği]] verdi. Bu kategorinin morfizmaları, iki elemanın iki permütasyonudur (@def:eqv-equivalence, @ex:eqv-bijections). Bir denklik, nesneleri izomorfizma farkıyla, morfizmaları ise kesin olarak korur. Bu yüzden @fig:idty-groupoid-model içindeki $\mathrm{Bool}$ üzerindeki iki döngü, iki permütasyondur.

Küme teorisinde denk kategoriler nadiren eşittir ve denklik altında değişen kategori ifadeleri kötü kurulmuş sayılır. Univalent temeller bu uygulamayı bir teoreme dönüştürür. Homotopi tip teorisinde bir kategorinin bir nesneler tipi vardır ve herhangi iki nesne arasında bir morfizmalar kümesi vardır. Herhangi iki $a$ ve $b$ nesnesi için $\mathrm{Id}(a, b)$ tipinden $a$'dan $b$'ye giden izomorfizmalara giden dönüşüm bir denklikse kategoriye univalent denir. Bu dönüşüm, $\mathrm{idtoeqv}$ gibi yol tümevarımıyla tanımlanır. Ahrens, Kapulkin ve Shulman, $\mathcal{C}$ ve $\mathcal{D}$ univalent kategorileri için $\mathrm{Id}(\mathcal{C}, \mathcal{D})$ tipinden $\mathcal{C}$'den $\mathcal{D}$'ye kategorilerin denkliklerine giden dönüşümün bir tip denkliği olduğunu ispatladı [@ahrens2015; @hottbook2013, Bölüm 9]. Yani denk univalent kategoriler eşittir ve kategoriler üzerindeki her inşa, taşıma yoluyla denkliğe saygı gösterir. Aynı makale her kategoriye bir univalent tamlama verir: Rezk tamlaması. Kategoriden bu tamlamaya, tam sadık olan ve nesneler üzerinde izomorfizma farkıyla örten bir funktör vardır.
