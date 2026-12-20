---
title: Özet
source: content/F4-formal-mathematics/10-large-projects/summary.md
source_hash: "f9544f48"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Büyük biçimsel ispatlar Automath ve Landau'nun *Grundlagen* çalışmasıyla (1977) başladı. Sonra Coq'ta dört renk teoremi (2005) ve tek mertebe teoremi (2012), HOL Light ve Isabelle'da Kepler sanısı (2014) geldi. Bu çalışmalar, büyük bir ispat için büyük bir kütüphanenin, çok sayıda insanın ve bir planın gerektiğini öğretti.
- Bir blueprint (@def:blue-blueprint), bir ispatı etiketli düğümlere böler. Her düğümün Lean adı ve kullandığı düğümler bellidir. Bağımlılık çizgesinde (@def:blue-dependency-graph) hiç döngü bulunmamalıdır ve topolojik bir sıra, her düğümü kullandığı düğümlerden sonra yazar.
- Bir düğüm ispatlı, yazılı, hazır ya da bekler durumdadır. Döngüsüz sonlu bir çizgede hazır düğümler birbirini asla kullanmaz ve iş kaldıkça hazır bir düğüm her zaman vardır (@prop:blue-ready-nodes). Bu yüzden sağlam bir blueprint hiçbir zaman tıkanmaz.
- `leanblueprint` aracı, blueprint'i `\lean`, `\leanok` ve `\uses` içeren LaTeX'ten üretir. Lean, ispatı `sorry` olan bir lemmayı kullanabildiği için, bir ispatı kullandığı düğümlerin önermeleri yazılınca hazır sayar.
- @alg:blue-frontier ile yapılan planlama, her gün her çalışana hazır bir düğüm verir ve en uzun zincirden başlar. Hiçbir plan, en uzun yoldan ya da $\lceil n/k \rceil$ günden daha kısa sürede bitmez.
- Liquid Tensor Experiment (2020 ile 2022 arası), Scholze'nin yeni bir teoremini kontrol etti ve biçimsel önermelerin soyutlama sınırları olarak değerini gösterdi. PFR projesi (2023), 20'den fazla kişiyle yeni bir ispatı üç haftada kontrol etti. FLT projesi (2024'ten itibaren), Fermat'nın son teoremini 1980'lerin sonuçlarına indirger ve modern sayılar teorisini Mathlib'e taşır.
- Bir projeye katılmak için blueprint'i okuyun, hazır bir düğümü üstlenin, onu bir dalda ispatlayın, `lake build` ve `#print axioms` ile kontrol edin ve küçük bir pull request'i incelemeden geçirin.
