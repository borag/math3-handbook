---
title: "Özet"
source: content/F6-category-theory/09-abelian-categories/summary.md
source_hash: "153ee416"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir sıfır nesnesi hem başlangıç hem son nesnedir ve herhangi iki nesne arasında bir $X \to 0 \to Y$ sıfır morfizması verir (@def:abc-zero). Noktalı kümelerin, grupların ve modüllerin sıfır nesneleri vardır, kümelerin yoktur.
- Ön toplamsal bir kategorinin morfizmaları değişmeli gruplar oluşturur ve bileşkesi bilineerdir (@def:abc-preadditive). Bir $A \oplus B$ biçarpımı beş eşitliği sağlar, bir çarpım ve bir koçarpımdır (@thm:abc-biproduct).
- Bir toplamsal kategori, bir sıfır nesnesi ve biçarpımları olan ön toplamsal bir kategoridir (@def:abc-additive). Biçarpımlar arasındaki morfizmaları matristir ve bileşke matris çarpımıdır (@prop:abc-matrices).
- Bir $\ker f$ çekirdeği, $f k = 0$ olan evrensel bir $k$ morfizmasıdır; bir $\operatorname{coker} f$ koçekirdeği bunun dualidir (@def:abc-kernel). Ön toplamsal bir kategoride $f$, ancak ve ancak $f g = 0$, $g = 0$ olmasını gerektiriyorsa monodur (@prop:abc-mono-kernel).
- Bir Abel kategorisi toplamsaldır, çekirdekleri ve koçekirdekleri vardır; her mono bir çekirdek, her epi bir koçekirdektir (@def:abc-abelian). Çekirdekleri ve koçekirdekleri olan bir toplamsal kategori, ancak ve ancak her $\bar f \colon \operatorname{coim} f \to \operatorname{im} f$ dönüşümü bir izomorfizma ise bir Abel kategorisidir (@thm:abc-coimage-image).
- Modüller, sonlu değişmeli gruplar ve bir Abel kategorisine giden funktör kategorileri Abel kategorileridir (@prop:abc-functor-category). Sonlu ranklı serbest Abel grupları, çekirdekleri ve koçekirdekleri olan bir toplamsal kategoridir, ama bir Abel kategorisi değildir (@prop:abc-free-not-abelian).
- Bir toplamsal funktör, her kısa tam diziyi solda tam olan bir diziye gönderdiğinde soldan tamdır; sonuç sağda tam olduğunda sağdan tamdır (@def:abc-exact-functor). $\operatorname{Hom}(A, -)$ funktörü soldan tamdır (@thm:abc-hom-left-exact). Bir sağ eşlenik soldan tamdır, bir sol eşlenik sağdan tamdır (@prop:abc-adjoint-exact).
- Beş lemması (@thm:abc-five) ve yılan lemması (@thm:abc-snake), modüllerde elemanlarla yapılan diyagram takiplerinden çıkar. Yılan lemması bir $\delta \colon \ker c \to \operatorname{coker} a$ bağlantı dönüşümü ve altı terimli bir tam dizi verir.
- Freyd-Mitchell teoremi her küçük Abel kategorisini, tam sadık ve iki yandan tam bir funktörle bir modüller kategorisine gömer (@thm:abc-freyd-mitchell). Demek ki eleman takipleri, diyagram lemmalarını her Abel kategorisinde ispatlar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $A \oplus B$ | ön toplamsal bir kategorinin iki nesnesinin biçarpımı | @sec:abc-additive |
| $\ker f$ | bir $f$ morfizmasının çekirdeği, $f k = 0$ olan evrensel bir $k$ morfizması | @sec:abc-kernels |
| $\operatorname{coker} f$ | bir $f$ morfizmasının koçekirdeği, $c f = 0$ olan evrensel bir $c$ morfizması | @sec:abc-kernels |
| $\operatorname{coim} f$ | bir $f$ morfizmasının koimgesi, çekirdeğinin koçekirdeği | @sec:abc-abelian |
| $\operatorname{im} f$ | bir $f$ morfizmasının görüntüsü, koçekirdeğinin çekirdeği | @sec:abc-abelian |
