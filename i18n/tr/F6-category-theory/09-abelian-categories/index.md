---
title: "Toplamsal kategoriler ve Abel kategorileri"
source: content/F6-category-theory/09-abelian-categories/index.md
source_hash: "796b1902"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Değişmeli grupların $\mathsf{Ab}$ kategorisinde iki nesne arasındaki morfizmalar bir değişmeli grup oluşturur. $f, g \colon A \to B$ homomorfizmalarının $f + g$ toplamı vardır ve bileşke bu toplam üzerine dağılır. Her homomorfizmanın bir çekirdeği ve bir koçekirdeği vardır; birinci izomorfizma teoremi de $A / \ker f$'yi $f$'nin görüntüsüyle özdeşleştirir. Modüllerin $\mathsf{Mod}_R$ kategorileri aynı yapıyı taşır. Bir Abel kategorisi, yalnızca morfizmalar diliyle yazılmış bu yapıyı taşıyan bir kategoridir. Bir Abel kategorisinde tam diziler anlamlıdır ve @fig:abc-exact içindeki resim, sonlu değişmeli grupların iki kısa tam dizisini gösterir.

::: figure fig:abc-exact {fig=f6-abc-exact width=0.9}
Sonlu değişmeli grupların kısa tam dizileri; ortadaki grubun mertebesi, uçlardaki grupların mertebelerinin çarpımıdır. Solda: birinci dönüşümü $x \mapsto 3x$, ikincisi $3$ modülünde indirgeme olan $0 \to \mathbb{Z}/4 \to \mathbb{Z}/12 \to \mathbb{Z}/3 \to 0$ dizisi. Mertebeler $4$, $12$ ve $3$'tür ve $12 = 4 \cdot 3$ olur. Sağda: $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ ve $0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \oplus \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$ dizilerinin mertebeleri aynıdır: $2$, $4$ ve $2$. Ama $\mathbb{Z}/4$'ün mertebesi $4$ olan bir elemanı vardır, $\mathbb{Z}/2 \oplus \mathbb{Z}/2$'nin ise yoktur. Program, çekirdekleri ve görüntüleri listeleyerek her yerdeki tamlığı kontrol eder ve elemanların mertebelerini bulur.
:::

Bu bölüm tanımı adım adım kurar. Bir sıfır nesnesi sıfır morfizmalarını verir. Morfizmaların değişmeli grupları ön toplamsal kategorileri, biçarpımlar da toplamsal kategorileri verir; bunlarda direkt toplamlar arasındaki bir morfizma, morfizmalardan oluşan bir matristir. Çekirdekler ve koçekirdekler, özel bir biçimdeki limitler ve kolimitlerdir. Bir Abel kategorisi, çekirdekleri ve koçekirdekleri olan ve her morfizmanın koimgesi ile görüntüsünün uyuştuğu bir toplamsal kategoridir. Bundan sonra Abel kategorileri arasındaki funktörler tamlığı solda, sağda ya da iki yanda koruyabilir; hom-funktörleri ve eşlenikler ilk örneklerdir.

Bölümün son kısmı, beş lemmasını ve yılan lemmasını modüllerde diyagram takipleriyle ispatlar. Freyd-Mitchell gömme teoremi, her küçük Abel kategorisinin, tam sadık ve iki yandan tam bir funktörle bir modüller kategorisine gömüldüğünü söyler. Dolayısıyla bu takipler lemmaları her Abel kategorisinde ispatlar.

Bir Go paketi olan `abelian`, tam sayı matrisleriyle verilen, $\mathbb{Z}/n_1 \oplus \dots \oplus \mathbb{Z}/n_k$ sonlu değişmeli grupları arasındaki homomorfizmalarla hesap yapar. Çekirdekleri ve görüntüleri bulur ve tamlığı kontrol eder. Bir tam sayı matrisinin çekirdeğini ve koçekirdeğini Smith normal biçimiyle hesaplar. Ayrıca yılan lemmasının bağlantı dönüşümünü hesaplar ve beş lemmasını sonlu örnekler üzerinde kontrol eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sıfır nesnelerini ve sıfır morfizmalarını tanımlamak, onları noktalı kümelerde, gruplarda ve modüllerde bulmak;
- ön toplamsal ve toplamsal kategorileri ve biçarpımları tanımlamak, biçarpımlar arasındaki morfizmalarla matris olarak hesap yapmak;
- çekirdekleri ve koçekirdekleri evrensel özelliklerle tanımlamak, onları tam sayı matrisleri için Smith normal biçimiyle hesaplamak ve monomorfizmaları çekirdeklerle test etmek;
- Abel kategorilerini tanımlamak, çekirdekleri ve koçekirdekleri olan toplamsal bir kategorinin ancak ve ancak koimgeler ile görüntüler uyuşuyorsa bir Abel kategorisi olduğunu ispatlamak ve bazı toplamsal kategorilerin Abel kategorisi olmadığını göstermek;
- soldan tam, sağdan tam ve iki yandan tam funktörleri tanımlamak, hom-funktörlerinin soldan tam olduğunu ve eşleniklerin tamlığı bir yanda koruduğunu ispatlamak;
- beş lemmasını, yılan lemmasını ve üçe üç lemmasını diyagram takipleriyle ispatlamak;
- Freyd-Mitchell gömme teoremini ifade etmek ve modüllerdeki takiplerin lemmaları neden her Abel kategorisinde ispatladığını açıklamak.

## Ön koşullar

Bu bölüm [[category|kategorileri]], [[functor|funktörleri]], [[monomorphism|monomorfizmaları]] ve [[epimorphism|epimorfizmaları]] (@def:cat-mono-epi), [[categorical-product|çarpımları]] ve [[coproduct|koçarpımları]] (@def:lim-product), [[equalizer|eşitleyicileri]] ve [[coequalizer|koeşitleyicileri]] (@def:lim-equalizer) ve [[adjunction|eşleniklikleri]] (@def:adj-adjunction) kullanır. Örnekler [[abelian-group|değişmeli gruplardan]] ve [[module|modüllerden]] gelir (A3 ve A4). Bölüm ayrıca vektör uzaylarının [[exact-sequence|tam dizilerini]] (@def:quo-exact-sequence), modüllerin [[split-exact-sequence|parçalanan tam dizilerini]] (@def:modh-split) ve [[smith-normal-form|Smith normal biçimini]] (@thm:snf-smith) kullanır.
